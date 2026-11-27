# Segredos nos conectores e health check do LocalStack (com o desafio)

> **Em uma frase:** os JSON dos conectores do Postgres deixam de ter host, porta, usuário e senha escritos. No lugar entram **referências**: `${ssm::...}` para o endereço (Parameter Store) e `${secretsmanager:...}` para a credencial (Secrets Manager), que o Kafka Connect resolve ao iniciar cada task. O LocalStack só fica *healthy* quando esses parâmetros e segredos já estão cadastrados.

⬅️ Anterior: [Outbox com Debezium](../06-mensageria/17-outbox-com-debezium.md) · ➡️ Próximo: [Configurações externalizadas do insights e do notifications](./24-configuracoes-externalizadas-do-insights-e-notifications.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

Até aqui, cada conector levava no próprio JSON:

```json
"database.hostname": "algashop-postgres",
"database.user": "postgres",
"database.password": "postgres"
```

Isso tem três custos:

- **A senha vai para o Git.** Os arquivos de `etc/kafka-connect` são versionados.
- **A senha aparece na API.** O `GET /connectors/{nome}/config` devolve a configuração inteira para qualquer um que alcance a porta do Connect.
- **O endereço se repete em vários arquivos.** Trocar o host do banco obriga a editar todos eles.

Os microsserviços já resolveram isso no [módulo de segurança](../05-seguranca/13-segredos-centralizados-e-chave-rsa.md): segredos no Secrets Manager e endereços no Parameter Store, os dois no LocalStack. Faltava o Kafka Connect usar o mesmo lugar.

## A ideia: referências que o worker resolve

O Kafka Connect tem **config providers**: plugins que buscam um valor fora do JSON. No arquivo fica só a referência. O worker troca a referência pelo valor real **na hora de iniciar a task**, e esse valor fica só na memória.

```mermaid
sequenceDiagram
    participant F as cdc.source.ordering.customer.json
    participant C as Kafka Connect (worker)
    participant P as Parameter Store (LocalStack)
    participant S as Secrets Manager (LocalStack)
    participant DB as Postgres do ordering
    F->>C: database.hostname = ${ssm::/config/.../hostname}
    F->>C: database.password = ${secretsmanager:/secret/...:password}
    C->>P: ler /config/algashop/kafka-connect/ordering-database/hostname
    C->>S: ler /secret/algashop/kafka-connect/ordering-database (chave password)
    C->>DB: conecta com os valores reais (só em memória)
```

### A sintaxe

| Provider | Formato | Exemplo |
|---|---|---|
| Parameter Store | `${ssm::<nome do parâmetro>}` | `${ssm::/config/algashop/kafka-connect/ordering-database/hostname}` |
| Secrets Manager | `${secretsmanager:<nome do segredo>:<chave do JSON>}` | `${secretsmanager:/secret/algashop/kafka-connect/ordering-database:password}` |

O segredo é um JSON (`{"username":"postgres","password":"postgres"}`), e a última parte da referência escolhe a chave.

**A referência pode ficar no meio de um texto.** O sink de produtos usa `${ssm::.../connection-url}?stringtype=unspecified`, e o worker troca só o `${...}`.

**Só é placeholder do worker o `${...}` que tem o nome de um provider e dois-pontos.** O `${routedByValue}` da outbox não é: quem o resolve é o `EventRouter`, mensagem por mensagem. Ele continua no JSON e aparece igual no `GET /config`.

### O critério: segredo × parâmetro

| Onde | O quê | Critério |
|---|---|---|
| **Secrets Manager** | usuário e senha | é **sensível**: o acesso é controlado e a rotação é possível |
| **Parameter Store** | host, porta, URL de conexão | **muda de um ambiente para outro**, mas não é segredo |

É a mesma divisão dos microsserviços.

## Como funciona no AlgaShop

### O plugin e o registro no worker

O Kafka Connect não traz providers da AWS. O plugin `msk-config-providers-0.5.0-all.jar` (da AWS, feito para o MSK Connect) entra pela pasta de plugins, como o `uuid-smt` ([doc 07](./07-kafka-connect.md#de-onde-vêm-os-conectores-plugins)):

```
etc/kafka-connect/plugins/
  aws-config-providers/msk-config-providers-0.5.0-all.jar
  uuid-smt/uuid-smt.jar
```

No `docker-compose.tools.yml`, o worker registra os dois providers com variáveis de ambiente. A imagem do Debezium converte cada `CONNECT_*` numa propriedade do worker.

| Variável | Vira | Para quê |
|---|---|---|
| `CONNECT_CONFIG_PROVIDERS=secretsmanager,ssm` | `config.providers` | os nomes usados no `${nome:...}` |
| `CONNECT_CONFIG_PROVIDERS_SECRETSMANAGER_CLASS` | `config.providers.secretsmanager.class` | a classe do provider |
| `CONNECT_CONFIG_PROVIDERS_SSM_CLASS` | `config.providers.ssm.class` | idem |
| `..._PARAM_REGION` e `..._PARAM_ENDPOINT` | a região e o endereço | apontam para o LocalStack (`http://algashop-localstack:4566`) |
| `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY` | as credenciais do SDK | **a mesma chave do LocalStack** (`LSIAQ…`), veja abaixo |

### A chave define a conta no LocalStack

No LocalStack, **cada access key enxerga uma conta**:
- a chave `LSIAQAAAAAAVNCBMPNSG` é a conta `000000000042`, com a qual o `init.sh` cadastra tudo;
- a chave `test` é a conta `000000000000`.

O Connect estava com `test`. O resultado real no ambiente:

| O que aconteceu | Por quê |
|---|---|
| os 5 sources → **HTTP 400** no init | a validação do PUT tenta resolver o `${...}` e não acha o parâmetro |
| os 4 sinks → HTTP 200, mas as tasks ficaram **FAILED** (`Error configuring an instance of JdbcSinkConnectorConfig`) | o sink só resolve o `${...}` quando a task inicia |
| `awslocal ssm get-parameters-by-path` com a chave `test` | lista vazia; com a `LSIAQ…`, os 3 parâmetros e os 2 segredos |

**A correção:** no Connect, `AWS_ACCESS_KEY_ID: LSIAQAAAAAAVNCBMPNSG`, a mesma do `LS_ACCESS_KEY_ID` do LocalStack. É o mesmo "não acha nada" do [doc 07 das notificações](../07-notificacoes/07-seguranca-resource-server.md#cuidados).

### Um segredo por banco, e não por conector

Os conectores que leem o mesmo banco usam **as mesmas** referências. Nenhum parâmetro ou segredo novo foi preciso para o desafio.

| Conectores | Banco | Referências |
|---|---|---|
| `cdc.source.ordering.order`, `.customer`, `.order_item`, `.outbox` | ordering | `ordering-database/hostname` e `/port` (SSM); segredo `ordering-database` |
| `cdc.sink.insights.order`, `.customer`, `.order_item` | insights | `insights-database/connection-url` (SSM); segredo `insights-database` |
| `cdc.sink.insights.product` | insights (o source é o MongoDB, mas o sink grava no insights) | idem, com `?stringtype=unspecified` depois do placeholder ([doc 17](./17-replicando-os-produtos-do-mongodb.md#5-o-dinheiro-chega-como-texto-stringtypeunspecified)) |
| `cdc.source.product-catalog.products` | MongoDB | **continua no arquivo**; veja a decisão abaixo |

Nos 6 arquivos do desafio, o diff mostra só as linhas da conexão. O nome, o slot, a publicação, os tópicos e os transforms ficaram iguais.

### A decisão do MongoDB

A `mongodb.connection.string` é `mongodb://algashop-mongodb-1:27017,algashop-mongodb-2:27017,algashop-mongodb-3:27017/?replicaSet=rs0`.

- **Ela não tem usuário nem senha.** Não há nada sensível, então o **Secrets Manager não se aplica**.
- **Pelo critério da aula, ela seria um parâmetro:** os hosts mudam de um ambiente para outro.
- **A decisão foi deixá-la no arquivo,** porque o desafio não permite linha nova nos CSV nem recriar o LocalStack.
- **Em produção, o lugar dela é o Parameter Store.** No dia em que o Mongo tiver usuário e senha, eles vão para o Secrets Manager, num segredo próprio do banco.

### Aplicar sem perder o estado

O Connect guarda o ponto de leitura (offset) **pelo nome do conector**. Por isso a troca é feita com o mesmo nome e um `PUT /connectors/{nome}/config`, que **atualiza** a configuração (200) e mantém o offset. Um nome novo seria outro conector: offset vazio e um snapshot novo das tabelas.

O init faz exatamente isso. A chave do Connect é variável de ambiente, e só vale num container novo. Por isso **só o Connect** foi recriado, com `up -d --no-deps`. A configuração, os offsets e o status vivem nos tópicos internos do Kafka, e nada disso se perdeu. O Kafka e o LocalStack ficaram como estavam.

**O `cdc.source.ordering.order` voltou 201.** Ele não existia neste cluster: o init anterior tinha recebido 400 ao tentar criá-lo, por causa da chave errada. Sem offset, ele fez o snapshot: o tópico `cdc.ordering.public.order` nasceu com 6 mensagens, uma para cada pedido do ordering. Os outros 8 voltaram 200.

**A senha antiga continua no tópico de configs.** O `algashop_connect_configs` guarda **cada versão** da configuração. A mais recente tem os placeholders, mas as anteriores, com a senha, ficam lá até a compactação do tópico. Para sumir de vez, é preciso trocar a senha do banco.

### O health check que espera o seed

Os providers só funcionam se os parâmetros e segredos **já existem** quando a task inicia. Antes, "LocalStack healthy" queria dizer só "porta aberta", e o Connect podia subir antes de o `init.sh` terminar.

```yaml
healthcheck:
  test: [ "CMD-SHELL", "test -f /run/algashop/ready && curl -sf http://localhost:4566/_localstack/health" ]
tmpfs:
  - /run/algashop
```

1. **O `init.sh` (em `ready.d`) cadastra tudo** e conta as falhas num arquivo.
2. **Só com zero falhas** ele cria o `/run/algashop/ready`.
3. **O healthcheck exige** o arquivo e o `/_localstack/health`.
4. **O `tmpfs`** guarda a pasta na memória, e o arquivo some a cada restart. Assim, um container recriado nunca nasce "pronto" por engano.
5. **O `depends_on` com `service_healthy`** segura o Connect e o init dos conectores até esse ponto.

**O cadastro é em paralelo.** Cada `awslocal` é um processo Python novo, e cadastrar um por um demorava. A função `run` dispara até 10 cadastros ao mesmo tempo (`MAX_JOBS=10`) e anota cada falha numa linha de `/tmp/algashop-failures`. A contagem usa um arquivo porque os cadastros rodam em *subshells*, que não conseguem alterar uma variável do script principal. O `wait` espera todos terminarem antes da contagem.

O S3 (bucket, CORS e imagens) roda **depois** do arquivo de pronto, porque ele não trava o startup dos serviços.

## Como aplicar

1. Instale o plugin dos providers na pasta de plugins do worker.
2. Registre os providers no worker (`CONNECT_CONFIG_PROVIDERS_*`), com a **mesma chave** que cadastra os valores.
3. Endereço no Parameter Store, credencial no Secrets Manager: **um por banco**.
4. Troque, nos JSON, os valores por `${ssm::...}` e `${secretsmanager:...:chave}`, sem mudar o nome do conector.
5. Aplique com o init (PUT): 200, o mesmo offset e nenhum snapshot novo.
6. Faça o LocalStack só ficar *healthy* depois do seed, e o Connect depender disso.

## Para lembrar

- No JSON fica a referência; o valor real só existe na memória do worker.
- `${ssm::nome}` para o que muda por ambiente; `${secretsmanager:nome:chave}` para o que é sensível.
- O placeholder pode ter texto depois (`...}?stringtype=unspecified`).
- `${routedByValue}` não é placeholder do worker: não tem provider.
- O mesmo nome mantém o offset. Um nome novo faz o snapshot de novo.
- No LocalStack, a chave define a conta. Quem lê precisa da mesma chave de quem cadastrou.
- Healthy quer dizer seed cadastrado, e não só porta aberta.

## Cuidados

- **A chave do Connect** era `test`, uma conta diferente da do `init.sh`. Isso foi corrigido; o sintoma está na tabela acima.
- **A senha antiga no `algashop_connect_configs`** fica até a compactação. Tirar a senha do JSON não apaga o histórico.
- **Parâmetro ou segredo novo exige recriar o LocalStack,** porque o CSV só é lido quando ele sobe.
- **O plugin é da AWS, de outro projeto** (MSK Connect). Confira a versão e a licença quando atualizar.
- **As credenciais do compose são as do LocalStack,** e não segredo de verdade. Em produção, o worker usaria a identidade da máquina (IAM role), sem chave no arquivo.
- **O bucket sem `|| true`:** numa recriação, o `s3 mb` só imprime "bucket já existe". Sem `set -e`, o script segue, e o arquivo de pronto já foi criado antes.
- **O `uuid-smt` mudou para `plugins/uuid-smt/`,** e isso resolveu a divergência entre o volume e o jar do [doc 17](./17-replicando-os-produtos-do-mongodb.md#cuidados).
- **O meu primeiro rascunho errou o MongoDB:** ele punha a connection string num parâmetro novo. Como o desafio não permite linha nova nem recriar o LocalStack, voltou para o arquivo.

## Testes

27/11/2026:

| Verificação | Resultado |
|---|---|
| Diff dos 6 conectores | só as linhas da conexão (3 ou 4 por arquivo); o `${routedByValue}` e o MongoDB sem mudança |
| Chave do Connect | `AWS_ACCESS_KEY_ID=LSIAQAAAAAAVNCBMPNSG` no container recriado |
| Init | `cdc.source.ordering.order` → **201** (ele não existia, explicado acima); os outros 8 → **200** |
| Estado | os 9 conectores e as 9 tasks `RUNNING` |
| `GET /config` dos 6 | só `${ssm::...}` e `${secretsmanager:...}` na conexão; o sink de produtos com `}?stringtype=unspecified` |
| `algashop_connect_configs` | a mensagem mais recente de cada conector tem os placeholders; customer, order_item e outbox (sources) e customer, order_item e product (sinks) ainda têm **1** versão antiga com a senha |
| Sem snapshot novo | `cdc.ordering.public.customer` **66 → 66** e `cdc.ordering.public.order_item` **18 → 18**, antes e depois do init |
| Pedidos no insights | os 6 pedidos do ordering estão no insights; os itens têm 6 = 6 e os clientes 22 = 22 |
| Saga pela outbox, cliente e produto | **não rodados**: os serviços da Saga e os fronts estavam desligados (só o Mailpit no ar); o roteiro está abaixo |

## Dados de teste

**Com os serviços da Saga no ar:**
1. Ecommerce: entre com o John Doe, finalize uma compra e pague com o cartão final **1022**. Confira o e-mail no Mailpit (<http://localhost:8025>) e o pedido `READY`.
2. Banco do insights (`psql -h localhost -p 5434 -U postgres insights`):
   ```sql
   select id, status, paid_at from "order" order by placed_at desc limit 1;
   select product_name, quantity from order_item where order_id = '<id do pedido>';
   ```
3. Ecommerce → *My account* → *Your Address*: altere a cidade e o estado. Depois rode `select address_city, address_state from customer where id = '<id do John Doe>';`. A réplica não tem e-mail: o id vem do ordering.
4. Admin: altere o nome de um produto. Depois rode `select name from product where id = '<id>';`.

## Onde ver

- `docker-compose.tools.yml` (meta):
  - no LocalStack, o healthcheck e o `tmpfs`;
  - no Connect, as variáveis `CONNECT_CONFIG_PROVIDERS_*`, a chave e o volume do plugin.
- `etc/aws/init.sh` (meta): o cadastro em paralelo e o arquivo de pronto.
- `etc/aws/parameters.csv` e `secrets.csv` (meta): os parâmetros e os segredos `kafka-connect/*`.
- `etc/kafka-connect/*.json` (meta): as referências.
- `etc/kafka-connect/plugins/` (meta): `aws-config-providers` e `uuid-smt`.
