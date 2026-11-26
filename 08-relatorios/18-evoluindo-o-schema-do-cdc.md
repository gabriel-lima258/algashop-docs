# Evoluindo o schema do CDC: uma coluna nova sem quebrar

> **Em uma frase:** para levar uma coluna nova do ordering ao insights (aqui, o `shipping_cost` do pedido), primeiro o **destino** ganha a coluna, depois o **conector** passa a enviá-la, e por fim os registros antigos são **recarregados** por um snapshot novo. O conector continua o mesmo, com o mesmo nome, o mesmo tópico e o mesmo slot; só a configuração muda.

⬅️ Anterior: [Replicando os produtos do MongoDB](./17-replicando-os-produtos-do-mongodb.md) · ➡️ Próximo: [Produtos mais vendidos](./19-produtos-mais-vendidos.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

Com CDC, a tabela de origem vira um **contrato** ([doc 06](./06-cdc-captura-de-mudancas.md#o-resumo-do-caminho)). O conector diz quais colunas saem (`column.include.list`), e a migration do insights diz quais colunas existem no destino. Mudar um lado sem o outro, em produção, quebra a cópia:

| Mudança errada | O que acontece |
|---|---|
| O source manda a coluna nova **antes** de o destino tê-la | o sink tenta gravar uma coluna que não existe; com `schema.evolution: none`, a task vai a `FAILED` |
| O destino tem a coluna, mas o source não a manda | não quebra, mas a coluna fica **nula** em silêncio |
| O source passa a mandar a coluna, mas os registros antigos não mudam | só os pedidos **alterados depois** ganham o valor; os antigos ficam nulos |

## A ideia: expandir, mudar a config, recarregar

```mermaid
flowchart LR
    A[1. Destino ganha a coluna<br/>V005, nullable] --> B[2. Conector passa a enviar<br/>column.include.list + init]
    B --> C[3. Registros antigos recarregados<br/>novo snapshot]
    C --> D[4. Conferir<br/>contagem e soma]
```

1. **Expandir o destino primeiro.** A `V005__alter-table-order-add-shipping-cost.sql` acrescenta `shipping_cost numeric(38,2)`, **aceitando nulo**. O sink continua funcionando do jeito antigo, porque não manda a coluna e ela fica nula.
2. **Mudar a config do mesmo conector.** No `cdc.source.ordering.order.json`, o `shipping_cost` entra no `column.include.list`. O init aplica com PUT ([doc 13](./13-automatizando-a-criacao-dos-conectores.md)). O nome, o tópico (`cdc.ordering.public.order`), o slot e a publication são **os mesmos**. O sink não muda nada: ele grava cada campo na coluna de mesmo nome, e a coluna já existe.
3. **Recarregar os registros antigos.** A config nova vale só para as mudanças **novas**. Para os 606 pedidos que já estavam lá ganharem o `shipping_cost`, o conector refaz o snapshot (veja abaixo).
4. **Conferir.** Contagem e soma da coluna nova iguais nos dois bancos.

## Como funciona no AlgaShop

### Por que o mesmo conector, e não um "v2"

O caminho foi testado das duas formas. A versão com um conector paralelo (`cdc.source.ordering.order.v2`, com tópico, slot e publication novos) funciona, mas **duplica** tudo durante a troca e exige apagar a versão antiga depois. Mudar a config do conector original mantém:
- **um tópico por tabela** (`cdc.ordering.public.order`), com o nome que os outros docs e consumidores já conhecem;
- **um slot por tabela** no Postgres, sem um segundo slot segurando WAL;
- **os arquivos com o mesmo nome**.

O `apply-connectors.sh` tira o nome do conector **do nome do arquivo**. Renomear o arquivo para `...order.v2.json` cria um conector **novo**, chamado `...v2`, e não uma versão nova do mesmo. Para evoluir o conector, mude o conteúdo do arquivo, não o nome dele.

### Recarregar: zerar os offsets e refazer o snapshot

O conector guarda **até onde já leu** (os offsets, [doc 07](./07-kafka-connect.md#como-ele-lembra-onde-parou)). Com `snapshot.mode: initial`, ele só tira a foto quando **não tem** offset. Para refazer a foto:

1. `PUT /connectors/cdc.source.ordering.order/stop`: para o conector, sem apagá-lo;
2. `DELETE /connectors/cdc.source.ordering.order/offsets`: zera os offsets (Kafka Connect 3.6 ou mais novo; o conector precisa estar parado);
3. `PUT /connectors/cdc.source.ordering.order/resume`: ele volta sem offset e refaz o snapshot, agora com a coluna nova.

O snapshot reenvia **todos** os pedidos. O sink faz upsert pela chave, então cada linha só é sobrescrita com os valores completos, sem duplicar nada ([doc 12](./12-carregando-pedidos-no-reporting-database.md#upsert-por-que-repetir-não-estraga)).

> Numa tabela muito grande, refazer o snapshot inteiro pesa. O Debezium tem o **snapshot incremental** (por sinal, em pedaços, sem parar o streaming) para isso. No volume do AlgaShop, o snapshot inicial basta.

### O offset preso a um slot apagado

No teste, o conector original foi recriado depois de o slot dele (`cdc_ordering_order`) ter sido apagado. O Connect ainda guardava o offset antigo, uma posição no WAL que o slot novo não cobria mais. O Debezium recusou-se a continuar, com `The connector is trying to read change stream starting at ...`, porque perderia mudanças. Zerar os offsets (os mesmos três passos acima) resolveu: sem offset, ele refez o snapshot.

**Regra:** slot e offset andam juntos. Apagar um e manter o outro deixa o conector inconsistente.

### Cada tipo de mudança de coluna

| Mudança na origem | Ordem segura |
|---|---|
| **Coluna nova** | 1) migration no destino (nullable); 2) coluna no `column.include.list`; 3) novo snapshot para os registros antigos |
| **Remover uma coluna** | 1) tirar do `column.include.list` (o source para de mandar); 2) só então a migration que remove a coluna no destino. Ao contrário, o sink receberia uma coluna que não existe mais |
| **Renomear na origem** | tratar como coluna nova + coluna removida, ou manter o nome antigo no destino com um `rename` no source ([doc 11](./11-simplificando-e-renomeando-com-transforms.md)), que protege o relatório da mudança |
| **Mudar o tipo** | coluna nova com o tipo novo, recarregar, e depois remover a antiga, como numa mudança de nome |

O padrão é sempre o mesmo: **quem recebe aceita a mudança antes de quem envia começar a enviá-la**. Para remover, a ordem se inverte: quem envia para primeiro.

## Como aplicar

1. Migration no destino primeiro, com a coluna aceitando nulo.
2. A coluna no `column.include.list` do **mesmo** arquivo do conector; nada de renomear o arquivo.
3. Aplicar com o init (PUT).
4. Parar, zerar os offsets e retomar o source para recarregar os registros antigos.
5. Conferir a contagem e a soma da coluna nova nos dois bancos.

## Para lembrar

- Coluna nova: destino → conector → snapshot.
- Remover coluna: conector → destino.
- Mesmo conector, mesmo tópico, mesmo slot; só a config muda.
- O arquivo dá o nome ao conector: renomear o arquivo cria outro conector.
- `stop` + `DELETE offsets` + `resume` refaz o snapshot.
- Slot e offset andam juntos.

## Cuidados

- **A config nova não preenche o passado.** Sem o snapshot novo, os registros antigos ficam com a coluna nula.
- **Não apague o slot de um conector que você vai reutilizar.** O offset fica apontando para um WAL que não existe mais.
- **Snapshot inteiro em tabela grande** pesa no banco de origem; prefira o snapshot incremental.
- **O desvio pelo v2.** Antes de voltar ao original, os conectores `.v2` chegaram a rodar e foram apagados por completo: os conectores (e os offsets deles), o slot, a publication, o tópico `cdc.ordering.v2.public.order`, a DLT `dlt.cdc.sink.insights.order.v2` e o grupo de consumo. Nada do v2 ficou no ambiente.
- **A pasta vazia `etc/kafka-connect/plugins/`.** O Docker a criou ao recriar o Connect com o volume `plugins/uuid-smt`, que não existia. Ela está vazia (o jar continua em `uuid-smt/`), e por isso o conector de produtos está `FAILED` (ver o [doc 17](./17-replicando-os-produtos-do-mongodb.md#cuidados)). Isso não tem relação com esta mudança.
- **A V005 entrou vazia no stage**, como os arquivos novos anteriores; foi preciso dar `git add` de novo.

## Pendências

- Resolver o caminho do plugin `uuid-smt` (o conector de produtos está `FAILED`).
- Avaliar o snapshot incremental para tabelas grandes.

## Testes

14/11/2026:

| Verificação | Resultado |
|---|---|
| V005 | aplicada (migrations 001–005); o sink antigo seguiu `RUNNING` com a coluna nula |
| Init com a config nova | `cdc.source.ordering.order` e `cdc.sink.insights.order` → 201 (eles tinham sido apagados no desvio pelo v2) |
| Primeiro status | source `FAILED`: offset antigo apontando para o WAL do slot apagado |
| `stop` → `DELETE offsets` (200) → `resume` | `RUNNING`; snapshot novo: 606 mensagens no tópico `cdc.ordering.public.order`, com `shipping_cost` |
| Sink | offset 606 de 606, lag 0 |
| `shipping_cost` | 606 preenchidos e soma **18.165,00** nos dois bancos |
| Update ao vivo (`shipping_cost = 77.77`) | chegou ao insights; o valor original (25.00) foi restaurado e voltou |
| Insert e delete de uma cópia de teste | apareceu e sumiu do insights |
| Limpeza do v2 | conectores, offsets, slot, publication, tópico e DLT removidos; slots finais: customer, order e order_item |
| Contagens | 606 pedidos, 1.206 itens, 22 clientes, iguais nos dois lados; 13 produtos no insights |

## Onde ver

- `etc/kafka-connect/cdc.source.ordering.order.json` (meta): o `shipping_cost` no `column.include.list`.
- `V005__alter-table-order-add-shipping-cost.sql` (insights, `db/migration`).
- [`openapi/apache-kafka-connect.yml`](../openapi/apache-kafka-connect.yml): `stop`, `resume` e `offsets`.
