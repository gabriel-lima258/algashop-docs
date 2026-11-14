# Replicando os produtos do MongoDB

> **Em uma frase:** os produtos saem do **MongoDB** do product-catalog e chegam ao **Postgres** do insights. No caminho, três diferenças entre os dois bancos precisam ser resolvidas: documentos aninhados viram colunas, nomes em camelCase viram snake_case, e o UUID, que no Mongo é **binário**, vira o `uuid` do Postgres por um transform próprio (`BytesToUuid`).

⬅️ Anterior: [Replicando os itens dos pedidos](./16-replicando-os-itens-dos-pedidos.md) · ➡️ Próximo: [Evoluindo o schema do CDC](./18-evoluindo-o-schema-do-cdc.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

O relatório estratégico do [doc 05](./05-relatorios-estrategicos-e-reporting-database.md) junta **itens vendidos** (ordering) com **produtos e categorias** (product-catalog). Os itens já estão no insights. Os produtos estão num banco de outro tipo, e um documento do Mongo não é uma linha do Postgres:

| No MongoDB | No Postgres do insights |
|---|---|
| documento com subdocumentos (`category: { _id, name }`) | colunas planas (`category_id`, `category_name`) |
| nomes em camelCase (`regularPrice`) | nomes em snake_case (`regular_price`) |
| chave `_id` | chave `id` |
| UUID como **binário** de 16 bytes | tipo `uuid` |
| dinheiro como `Decimal128` | `numeric(38,2)` |

## A ideia

```mermaid
flowchart LR
    M[(MongoDB<br/>product_catalog.products)] -->|change stream| S[source MongoDB]
    S --> U[unwrap + flatten<br/>category → category_*]
    U --> RN[rename<br/>_id → id]
    RN --> B[BytesToUuid<br/>bytes → uuid]
    B --> T[(cdc.product_catalog.products)]
    T --> SN[snake_case<br/>regularPrice → regular_price]
    SN --> SK[sink JDBC]
    SK --> P[(insights.product)]
```

Cada diferença é resolvida por uma peça, numa ordem que importa.

## Como funciona no AlgaShop

### 1. O MongoDB como origem

- **Change streams:** no Mongo, o CDC lê o *change stream*, o equivalente do WAL do Postgres. Ele só existe em **replica set**, e o AlgaShop já roda o `rs0` com 3 nós.
- **`capture.mode: change_streams_update_full`:** num update, o Mongo manda só o que mudou. Com esse modo, o Debezium busca o **documento inteiro**, e o sink sempre recebe a linha completa.
- **`field.exclude.list` no source:** descrição, imagens, `_class`, auditoria e versão não saem do product-catalog.

### 2. Documento aninhado vira colunas: `flatten.struct`

```json
"transforms.unwrap.type": "io.debezium.connector.mongodb.transforms.ExtractNewDocumentState",
"transforms.unwrap.flatten.struct": "true",
"transforms.unwrap.flatten.struct.delimiter": "_"
```

O `unwrap` do Mongo é o primo do `ExtractNewRecordState` ([doc 11](./11-simplificando-e-renomeando-com-transforms.md)): tira o envelope. Com o `flatten`, o subdocumento `category: { _id, name, enabled }` vira `category__id`, `category_name` e `category_enabled`. O `_id` de dentro gera os **dois** sublinhados.

### 3. Os nomes: `rename` na origem, `snake_case` no destino

- **Source:** `ReplaceField` troca `_id → id`, `category__id → category_id` e `mainImage__id → mainImage_id`.
- **Sink:** `FieldNameTransformation` com `snake_case` (do JDBC sink do Debezium) troca `regularPrice → regular_price`, `addedAt → added_at` e assim por diante, já na hora de gravar.

O tópico fica com os nomes do Mongo, e a tabela, com os do Postgres. Cada lado no seu padrão.

### 4. O UUID em bytes: o `BytesToUuid`

No Mongo, o `_id` do produto é um UUID **binário** (BSON *subtipo 4*, 16 bytes). O conector o entrega como bytes, e o sink não tem como gravar bytes numa coluna `uuid`.

O transform `BytesToUuid`, do material do curso, resolve isso **na origem**:

```json
"transforms.uuidValue.type": "com.algaworks.connect.transforms.BytesToUuid$Value",
"transforms.uuidValue.fields": "id,category_id,mainImage_id",
"transforms.uuidKey.type": "com.algaworks.connect.transforms.BytesToUuid$Key",
"transforms.uuidKey.fields": "id"
```

- Ele lê os 16 bytes na ordem normal (dois `long`, *big-endian*) e escreve o UUID em texto (`946cea3b-…`).
- Ele marca o campo com o tipo lógico `io.debezium.data.Uuid`, o mesmo que o Debezium do Postgres usa. Por isso o sink grava em `uuid` sem nenhuma configuração a mais.
- **`$Value` e `$Key`:** o id está no valor **e** na chave. A chave importa porque o sink usa `record_key`; ela precisa ser um UUID também.
- Tombstones (valor nulo) passam direto.

**Plugin próprio no Connect.** O jar entra na pasta de plugins do worker por um volume do compose ([doc 07](./07-kafka-connect.md#de-onde-vêm-os-conectores-plugins)). Depois de mudar o volume, é preciso **recriar** o container do Connect, porque ele só lê a pasta de plugins ao subir.

#### Por que um SMT, e não outra saída

| Opção | Por que não |
|---|---|
| Gravar o UUID como texto no Mongo | muda o product-catalog, e os dados dele, por causa do relatório: o acoplamento ao contrário |
| Guardar os bytes (`bytea`) no insights e converter na consulta | todo `join` com `order_item.product_id` (`uuid`) teria de converter |
| Transform de script do Debezium (Groovy/JS) | exige jars extras na imagem, e a lógica vira texto dentro do JSON, sem teste |
| Converter só no sink | é o mesmo transform, mais tarde, e o tópico continuaria com os bytes ilegíveis |

Na origem, o tópico já sai legível e com o tipo certo.

#### A ordem dos bytes

O SMT só acerta porque o product-catalog grava os UUIDs com `UuidRepresentation.STANDARD` (no `MongoConfig`), que é o subtipo 4, com os bytes na ordem normal. O formato antigo do driver Java (`JAVA_LEGACY`, subtipo 3) inverte as duas metades. Com ele, o SMT geraria ids **errados sem nenhum erro**, e os itens não encontrariam mais os produtos.

### 5. O dinheiro chega como texto: `stringtype=unspecified`

O conector do Mongo entrega o `Decimal128` (`regularPrice`, `salePrice`) como **string** (`"3000.00"`), e não como o `Decimal` do Postgres. O sink manda essa string para uma coluna `numeric`.

O `?stringtype=unspecified` na URL do JDBC faz o driver enviar os textos **sem tipo**, e o Postgres converte para o tipo da coluna (`numeric`). Sem ele, o Postgres recusaria gravar `varchar` em `numeric`. É por isso que só o sink de produtos precisa dele.

### A tabela (`V004__create-table-product.sql`)

`id uuid` (PK), `name`, `brand`, `regular_price` e `sale_price` (`numeric(38,2)`), `quantity_in_stock`, `enabled`, `category_id` (`uuid`), `category_name`, `added_at` e `updated_at` (`timestamptz`), e um índice em `category_id` para agrupar por categoria.

O tópico ainda leva `category_enabled`, `discountPercentageRounded`, `mainImage_id` e `mainImage_name`. O `field.exclude.list` do sink os ignora, porque a tabela não tem essas colunas e o `schema.evolution` está em `none`.

## Como aplicar

1. Origem MongoDB: replica set, `change_streams_update_full`, e o `field.exclude.list` com o que não interessa.
2. `ExtractNewDocumentState` com `flatten.struct` para achatar os subdocumentos.
3. Renomeie as chaves (`_id`) na origem e converta o estilo dos nomes no sink (`snake_case`).
4. UUID binário: um SMT na origem, no valor **e** na chave; confira a `UuidRepresentation`.
5. Decimal que chega como texto: `stringtype=unspecified` no sink.
6. Plugin novo: volume no compose e Connect recriado.

## Para lembrar

- Change stream é o WAL do Mongo; exige replica set.
- `flatten.struct`: o subdocumento vira colunas (`category_id`, `category_name`).
- `BytesToUuid`: 16 bytes → UUID em texto com o tipo `io.debezium.data.Uuid`.
- O SMT depende da `UuidRepresentation.STANDARD`.
- Decimal128 vem como texto; o `stringtype=unspecified` deixa o Postgres converter.
- A prova de que deu certo: os itens dos pedidos encontram os produtos pelo `product_id`.

## Cuidados

- **O caminho do plugin no compose.** O volume aponta para `./etc/kafka-connect/plugins/uuid-smt`, mas o jar está em `./etc/kafka-connect/uuid-smt/`. O Connect que está no ar foi recriado durante a validação com o caminho `uuid-smt/`, por isso o plugin está carregado. **Na próxima recriação**, com o compose atual, ele sobe sem o `BytesToUuid`, e o conector de produtos falha. O jar e o volume precisam apontar para o mesmo lugar.
- **`JAVA_LEGACY` quebra em silêncio.** Se o product-catalog trocar a `UuidRepresentation`, os ids mudam sem erro. O sinal é a consulta de itens sem produto deixar de dar 0.
- **O SMT descarta os headers.** O transform cria a mensagem nova sem copiar os headers da original. Para estes conectores, não faz diferença.
- **O jar é do curso.** O fonte foi conferido (compila contra o Kafka Connect 4.3.1 e as assinaturas batem com o jar), mas não está no repositório.
- **Os arquivos novos entraram vazios no stage** (os dois JSON e a V004), como nos desafios anteriores; foi preciso dar `git add` de novo.

## Pendências

- Alinhar o volume do compose com a pasta do jar.
- O relatório estratégico no insights: vendas por categoria, cruzando `order`, `order_item` e `product`.

## Testes

14/11/2026, com o product-catalog no ar (13 produtos no seed):

| Verificação | Resultado |
|---|---|
| Validação das configs pela API do Connect | 0 erros no source e no sink |
| Plugin | `BytesToUuid$Key` e `$Value` registrados como transformation |
| Init | os 2 conectores de produto → 201; os 6 outros → 200; os 8 `RUNNING` |
| MongoDB | 13 produtos; `_id` com **subtipo 4** |
| Insights | **13** produtos; os 13 ids são **iguais** aos do Mongo; nenhuma coluna nula |
| Produto `946cea3b…` | `HyperNova Pro X11…`, `QuantumTech`, 3000.00 / 2789.00, categoria `e0c4271d…` `Laptops`: igual ao Mongo |
| Itens × produtos | os **1.206 itens** encontram produto; 13 produtos distintos, **0** sem produto (os UUIDs do Postgres e do Mongo batem) |
| Mensagem do tópico | chave `{"id": "946cea3b-…"}` com tipo `io.debezium.data.Uuid`; `id`, `category_id` e `mainImage_id` como Uuid; sem descrição, imagens nem auditoria; `regularPrice` como string `"3000.00"` |
| Update do nome no Mongo | o insights recebeu o nome novo; o original foi restaurado e voltou |
| Insert e delete de uma cópia de teste (`00000000-…-c0de`) | apareceu e sumiu do insights (tombstone); 13 = 13 no fim |
| Pedidos, itens, clientes | 606, 1.206 e 22, iguais nos dois lados |

## Onde ver

- `etc/kafka-connect/cdc.source.product-catalog.products.json` e `cdc.sink.insights.product.json` (meta).
- `etc/kafka-connect/uuid-smt/uuid-smt.jar` (meta) e o volume em `docker-compose.tools.yml`.
- `V004__create-table-product.sql` (insights, `db/migration`).
- `MongoConfig` (product-catalog, `infrastructure.persistence`): a `UuidRepresentation.STANDARD`.
