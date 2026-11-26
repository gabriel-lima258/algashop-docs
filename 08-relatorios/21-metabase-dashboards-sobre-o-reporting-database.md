# Metabase: dashboards sobre o reporting database

> **Em uma frase:** o **Metabase** sobe no compose (porta **3000**) e lê o banco `insights` com um usuário **só de leitura** (`metabase_reader`). Assim, a pessoa de negócio monta gráficos e dashboards sem escrever código e sem conseguir estragar a cópia do CDC.

⬅️ Anterior: [Disponibilizando o insights](./20-disponibilizando-o-insights.md) · ➡️ Próximo: [Dashboard de visão geral](./22-dashboard-de-visao-geral-no-metabase.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

O reporting database já recebe os pedidos, os itens, os clientes e os produtos (docs [12](./12-carregando-pedidos-no-reporting-database.md) a [18](./18-evoluindo-o-schema-do-cdc.md)). Mas, até aqui, cada pergunta nova exigia um **endpoint novo** no insights, como foi o ranking do [doc 19](./19-produtos-mais-vendidos.md).

Relatório estratégico muda o tempo todo: "e por categoria?", "e só no Sul?". Se cada pergunta virar uma tarefa de programação, o time de negócio fica esperando o time de dev.

## A ideia: uma ferramenta de BI lendo o banco de relatórios

Uma ferramenta de **BI** (*business intelligence*) se conecta direto no banco e deixa a pessoa montar perguntas com cliques (ou SQL), gráficos e dashboards.

É o banco **certo** para isso: o reporting database existe justamente para ser lido à vontade, longe dos bancos dos serviços ([doc 05](./05-relatorios-estrategicos-e-reporting-database.md)). A ferramenta nunca toca no `ordering` nem no `product-catalog`.

```mermaid
flowchart LR
    O[(ordering<br/>Postgres 5433)] -- CDC --> K[Kafka Connect]
    P[(product-catalog<br/>MongoDB)] -- CDC --> K
    K -- sinks --> I[(insights<br/>Postgres 5434)]
    I -- endpoint fixo --> S[serviço insights :8086]
    I -- metabase_reader<br/>só leitura --> M[Metabase :3000]
    M -. estado do Metabase .-> MB[(banco metabase<br/>mesmo Postgres)]
```

São dois caminhos que convivem:
- **Endpoint no insights:** a pergunta é fixa, tem contrato e regras de segurança (escopo `metrics:read`). Serve para o painel admin.
- **Metabase:** a pergunta é livre, para explorar e montar dashboards.

## Como funciona no AlgaShop

### 1. O container

O `algashop-metabase` está no `docker-compose.tools.yml`, com a imagem `metabase/metabase:v0.64.2.7`:
- porta **3000**: <http://localhost:3000>;
- sobe **depois** do Postgres do insights estar saudável (`depends_on: service_healthy`);
- healthcheck em `/api/health`;
- memória limitada a 1536M, com `-Xmx768m` para a JVM.

### 2. Dois bancos, dois papéis

O Metabase precisa guardar o **próprio estado**: usuários, perguntas, dashboards e as fontes cadastradas. Por padrão ele usa um arquivo H2 dentro do container, que some quando o container é recriado. Por isso ele ganhou um banco Postgres próprio:

| Banco | Para que serve | Quem usa |
|---|---|---|
| `metabase` | o estado do Metabase | o próprio Metabase, pelas variáveis `MB_DB_*` (usuário `postgres`) |
| `insights` | os dados dos relatórios | a fonte "Algashop Insights", cadastrada na UI com o `metabase_reader` |

Os dois moram no mesmo container `algashop-insights-postgres`.

### 3. O init do Postgres

Dois arquivos em `etc/postgres`:
- `init-insights-db.sh`, montado em `/docker-entrypoint-initdb.d`: cria o banco `metabase`, tira o `CONNECT` do `PUBLIC` nele e chama o SQL.
- `metabase-readonly-user.sql`, montado **fora** do `initdb.d`, em `/etc/postgres`: cria o usuário leitor.

**Por que o SQL fica fora do `initdb.d`?** O entrypoint roda tudo o que está lá em ordem alfabética, sem controle. O SQL precisa rodar **depois** do banco `metabase` criado e usa `\connect insights` para trocar de banco. Quem decide a ordem é o `.sh`.

### 4. O usuário só de leitura

```sql
create role metabase_reader login password 'metabase_reader';
alter role metabase_reader set default_transaction_read_only = on;
grant connect on database insights to metabase_reader;
\connect insights
grant usage on schema public to metabase_reader;
grant select on all tables in schema public to metabase_reader;
alter default privileges in schema public grant select on tables to metabase_reader;
```

São três camadas de proteção:

| Camada | O que garante |
|---|---|
| Só `SELECT` (e `USAGE` no schema) | o leitor não recebe permissão de escrita |
| `default_transaction_read_only = on` | rede de segurança: mesmo com um grant errado, o `INSERT`/`UPDATE`/`DELETE` é recusado |
| `REVOKE CONNECT ON DATABASE metabase FROM PUBLIC` | o leitor nem entra no banco interno do Metabase |

**O detalhe do `default privileges`.** Na primeira subida, as tabelas **ainda não existem**: quem as cria é o Flyway do insights, depois. Então o `grant select on all tables` não pega nada. Quem faz o trabalho é o `alter default privileges`: toda tabela criada **depois** já nasce com `SELECT` para o leitor. Mas atenção: ele só vale para tabelas criadas pelo papel que rodou o comando, que aqui é o `postgres`. No AlgaShop dá certo porque o Flyway e os sinks do Kafka Connect usam o `postgres`.

### 5. A fonte no Metabase

Na UI (Admin → Databases), a fonte "Algashop Insights" aponta para:
- host `algashop-insights-postgres`, porta `5432` (a da rede do compose, não a 5434 do host);
- banco `insights`;
- usuário `metabase_reader`.

## Como aplicar

1. Crie o script de init e o SQL do leitor em `etc/postgres`. O `.sh` precisa estar **executável** (`chmod +x`).
2. Monte os dois no Postgres do insights: o `.sh` no `initdb.d` e o `.sql` fora dele.
3. Adicione o serviço do Metabase com `MB_DB_*` apontando para o banco `metabase`.
4. **Recrie o volume** do Postgres do insights, porque o init só roda com o volume vazio. Depois, rode o init do Kafka Connect de novo para os conectores recarregarem a cópia.
5. Abra <http://localhost:3000>, crie o admin e cadastre a fonte com o `metabase_reader`.

## Para lembrar

- BI lê o **reporting database**, nunca o banco de um serviço.
- Usuário de ferramenta de BI é **só de leitura**, e com rede de segurança (`default_transaction_read_only`).
- O `docker-entrypoint-initdb.d` **só roda com o volume vazio**.
- `default privileges` só vale para tabelas criadas pelo papel que rodou o comando.
- O estado do Metabase (dashboards, fontes) fica num banco, não no container.

## Cuidados

O que chegou faltando ou errado e foi corrigido:

| O que | Consequência | Correção |
|---|---|---|
| `init-insights-db.sh` sem permissão de execução (`644`) | com o volume vazio, o Postgres **não sobe**: `bad interpreter: Permission denied`. O Docker Desktop diz ao `[ -x ]` que o arquivo é executável, o entrypoint tenta executar e o kernel recusa | `chmod +x`, igual ao `init-user-db.sh` (`100755` no git) |
| o leitor conseguia **conectar** no banco `metabase` | ler as tabelas ele não lia (`permission denied`), mas não deveria nem entrar | `REVOKE CONNECT ON DATABASE metabase FROM PUBLIC` no init, e aplicado na mão no banco que já estava de pé |
| os dois scripts entraram **vazios** no stage | o commit levaria arquivos vazios | `git add` de novo |

Outros cuidados:
- **Recriar o volume apaga a cópia do CDC.** Os conectores precisam refazer o snapshot (rode o `algashop-kafka-connect-init` de novo).
- **Mudar o init não muda o banco que já existe.** Para um banco de pé, rode o SQL na mão com `docker exec ... psql -U postgres`.
- **Tabela criada por outro usuário** não recebe o `SELECT` automático. Se um dia o Flyway do insights usar outro usuário, rode o `alter default privileges` com esse usuário (`for role ...`).

## Pendências

- A senha do `metabase_reader` está fixa no SQL e no compose. Os serviços usam o Secrets Manager do LocalStack.
- A fonte e os dashboards ficam só no banco `metabase`: não estão versionados, e recriar o volume apaga tudo.
- O Metabase usa o superusuário `postgres` no banco interno. O ideal é um usuário dono só do banco `metabase`.

## Testes

26/11/2026. Não há serviço Gradle alterado, então não há `./gradlew check`. As verificações foram feitas no banco e no container:

| Verificação | Resultado |
|---|---|
| `curl localhost:3000/api/health` | `{"status":"ok"}`, container `healthy` |
| Fonte cadastrada no Metabase | "Algashop Insights", engine `postgres`, usuário `metabase_reader`, banco `insights` |
| `metabase_reader` lendo o insights | `order=606`, `product=13`, `customer=22`, `order_item=1206`, os mesmos números dos docs 12 a 18 |
| `metabase_reader` tentando `DELETE` | `cannot execute DELETE in a read-only transaction` |
| `metabase_reader` no banco `metabase` (depois do `REVOKE`) | `User does not have CONNECT privilege` |
| Init do zero (container descartável `postgres:17-alpine`, volume vazio) | antes do `chmod +x`: falha com `bad interpreter`. Depois: `CREATE DATABASE`, `REVOKE`, `CREATE ROLE`, `GRANT`s e `ALTER DEFAULT PRIVILEGES` sem erro |
| Tabela criada **depois** do init (no container descartável) | o leitor lê (`default privileges` funcionando) e o `INSERT` é recusado |
| `docker compose -f docker-compose.tools.yml config -q` | válido |

## Onde ver no código

- `docker-compose.tools.yml` (meta): o serviço `algashop-metabase` e os volumes do `algashop-insights-postgres`.
- `etc/postgres/init-insights-db.sh` (meta): o banco `metabase` e o `REVOKE`.
- `etc/postgres/metabase-readonly-user.sql` (meta): o usuário leitor.
