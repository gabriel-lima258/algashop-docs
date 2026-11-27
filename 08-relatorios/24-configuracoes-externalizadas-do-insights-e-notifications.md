# Configurações externalizadas do insights e do notifications (desafio)

> **Em uma frase:** o insights e o notifications deixam de ter senha, URL do banco e servidor de e-mail fixos no `application-development-env.yml`. Como o ordering e o billing, eles leem a **senha** do Secrets Manager, **o que muda por ambiente** do Parameter Store e **o que é igual para todos** dos parâmetros compartilhados, pelo Spring Cloud AWS.

⬅️ Anterior: [Segredos nos conectores e health check do LocalStack](./23-segredos-nos-conectores-e-health-check-do-localstack.md) · ➡️ Próximo: — · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

O [doc 23](./23-segredos-nos-conectores-e-health-check-do-localstack.md) tirou a senha dos conectores. Sobraram dois serviços com tudo fixo no yml:

```yaml
datasource:
  url: jdbc:postgresql://localhost:5434/insights
  username: postgres
  password: postgres
```

Eles também eram os únicos sem importar nada da AWS além do compartilhado. A senha ia para o Git, e trocar de ambiente exigia editar o arquivo.

## A ideia: três importações, cada uma com um papel

```mermaid
flowchart LR
    SH["/config/algashop/shared<br/>(Parameter Store)"] -->|shared.params| A[insights / notifications]
    SE["/secret/algashop/&lt;svc&gt;/database<br/>(Secrets Manager)"] -->|&lt;svc&gt;.secrets.datasource.| A
    PA["/config/algashop/&lt;svc&gt;<br/>(Parameter Store)"] -->|&lt;svc&gt;.params| A
```

| Onde | O quê | Critério |
|---|---|---|
| **Secrets Manager**, `/secret/algashop/<svc>/database` | `username` e `password` | é **sensível** |
| **Parameter Store**, `/config/algashop/<svc>` | a URL do banco; no notifications, também `mail/host`, `mail/port`, `mail/from` e `jpa/show-sql` | **muda por ambiente** e não é segredo |
| **Parameter Store**, `/config/algashop/shared` | `auth-server-url` e `service-registry-url` | é **igual para todos**: fica num lugar só, e não repetido em cada serviço |

## Como funciona no AlgaShop

### O `spring.config.import`

```yaml
spring:
  config:
    import:
      - aws-parameterstore:/config/algashop/shared?prefix=shared.params
      - aws-secretsmanager:/secret/algashop/insights/database?prefix=insights.secrets.datasource.
      - aws-parameterstore:/config/algashop/insights?prefix=insights.params
  datasource:
    url: ${insights.params.datasource.url}
    username: ${insights.secrets.datasource.username}
    password: ${insights.secrets.datasource.password}
```

- **Os prefixos seguem o ordering.** O parâmetro `/config/algashop/insights/datasource/url` vira a propriedade `insights.params.datasource.url`; as barras viram pontos.
- **No segredo, o prefixo termina com ponto.** As chaves do JSON (`username` e `password`) são grudadas no prefixo. Sem o ponto, sairia `insights.secrets.datasourceusername`.
- **Nenhum import é `optional:`.** Se o segredo ou o parâmetro não existir, o serviço **não sobe**. É melhor falhar na largada do que subir com o banco errado ou sem senha.

O cliente da AWS aponta para o LocalStack com a mesma configuração dos outros serviços: região `us-east-1`, endpoint `http://algashop-localstack:4566` e a chave `LSIAQ…`. É a mesma chave do `init.sh`, que define a conta ([doc 23](./23-segredos-nos-conectores-e-health-check-do-localstack.md#a-chave-define-a-conta-no-localstack)).

### Um segredo por serviço

O insights tem o **próprio** segredo (`/secret/algashop/insights/database`) e não lê o `/secret/algashop/kafka-connect/insights-database`, embora os valores hoje sejam iguais. São donos diferentes: no dia em que o Connect ganhar um usuário só de escrita, ou o insights um só de leitura, cada um troca o seu sem quebrar o outro.

### O que continua no yml

A porta do serviço, as localizações do Flyway, os endereços do Kafka (como no ordering) e a configuração do próprio LocalStack. Não é segredo, e o Spring precisa de parte disso antes de conseguir falar com a AWS.

### Os testes não dependem do LocalStack

O `spring.config.import` também roda nos testes que sobem o contexto do Spring. O `InsightsControllerTest` usa `@ActiveProfiles("base")`, que **substitui** o `development` do `application.yml`. O `development-env` (onde estão os imports) não é carregado, e o teste não chama a AWS. O notifications tem o próprio `application.yml` de teste, com o profile `test-env`. É a mesma ideia do billing.

### Os valores

| Parâmetro | Valor (development-env) |
|---|---|
| `insights/datasource/url` | `jdbc:postgresql://localhost:5434/insights`: o reporting database, na **5434** do host. O enunciado fala em 5433, mas no AlgaShop a 5433 é o Postgres dos serviços |
| `notifications/datasource/url` | `jdbc:postgresql://localhost:5433/notifications` |
| `notifications/mail/host` e `/port` | `localhost` e `1025` (o Mailpit) |
| `notifications/mail/from` | `no-reply@algashop.local` |
| `notifications/jpa/show-sql` | `true` |

## Como aplicar

1. Separe: o sensível vai para o Secrets Manager; o que muda por ambiente, para o Parameter Store; o que é igual para todos, para o `shared`.
2. Dependências: os dois starters do Spring Cloud AWS (`parameter-store` e `secrets-manager`), com o BOM `4.0.0`.
3. Três imports no `development-env`, sem `optional:`, com os prefixos do ordering.
4. Troque os valores do yml por `${...}`.
5. Os testes ativam um profile que não importa nada da AWS.
6. Editou os CSV: reinicie o LocalStack.

## Para lembrar

- Senha no Secrets Manager; o que muda por ambiente no Parameter Store; o que é igual para todos no `shared`.
- Um segredo por dono, mesmo com valores iguais.
- No segredo, o prefixo termina com ponto.
- Sem `optional:`, faltar configuração derruba o serviço na largada. É de propósito.
- `@ActiveProfiles` troca os profiles ativos: o teste não importa a AWS.

## Cuidados

O que chegou errado e foi corrigido:

| O que | Consequência | Correção |
|---|---|---|
| `notifications/mail/host` = `algashop-mailpit` | o serviço roda no host, e esse nome não está no `/etc/hosts`: o e-mail não sairia | `localhost`, o valor de antes |
| `dockerBuild` do insights com a tag `gabriel58221/authorization-server:dev` | o `--push` **sobrescreveria a imagem do auth server** | `gabriel58221/insights:dev`, a que o `docker-compose.services.yml` usa |
| indentação com espaços no `build.gradle` | fora do padrão do arquivo | tab |

Outros cuidados:
- **O `awslocal` dentro do container usa a chave `test`.** Para conferir o que o `init.sh` cadastrou, passe a chave `LSIAQ…` (`docker exec -e AWS_ACCESS_KEY_ID=LSIAQAAAAAAVNCBMPNSG ...`). Com a `test`, não aparece nada.
- **Entraram junto**, a pedido do usuário, mudanças fora do desafio:
  - o `application-docker-env.yml` do insights, com a URL da rede do compose (`algashop-insights-postgres:5432`);
  - o serviço `algashop-insights` no `docker-compose.services.yml`;
  - comentários removidos no docker-env do ordering e do billing.

## Pendências

- Pela pilha completa, conferir o ranking passando pelo gateway-admin e o e-mail de um pedido no Mailpit, com o remetente `no-reply@algashop.local`. No teste, o gateway-admin e o billing não estavam no ar.

## Testes

27/11/2026:

| Verificação | Resultado |
|---|---|
| LocalStack reiniciado | os 2 segredos (`username` e `password`), o parâmetro do insights, os 5 do notifications e os 2 compartilhados, cada um no seu caminho |
| `./gradlew test` com o LocalStack no ar | insights: **8 testes, 0 falhas**; notifications: **139 testes, 0 falhas** |
| Eureka | `INSIGHTS` e `NOTIFICATIONS` com a instância `UP` (e também o auth server, o ordering e o product-catalog) |
| Ranking com `metrics:read` (`algashop-test`) | **200**, direto na 8086, com o mesmo ranking: 13 produtos; 1º Notebook X11, 18 un., 18.000,00. **Pelo gateway-admin não foi testado**: ele não estava no ar |
| E-mail do pedido | **não testado**: o Mailpit estava vazio, e o billing não estava no ar |
| Insights **sem o LocalStack** | não sobe: `APPLICATION FAILED TO START` — `Could not import properties from AWS Parameter Store ... Connect to algashop-localstack:4566 ... Connection refused` |
| `./gradlew test` do insights **sem o LocalStack** | **8 testes, 0 falhas** |
| Kafka Connect depois do LocalStack voltar | 9 de 9 `RUNNING` |

## Dados de teste

- **Conferir o LocalStack:** `docker exec -e AWS_ACCESS_KEY_ID=LSIAQAAAAAAVNCBMPNSG -e AWS_SECRET_ACCESS_KEY=test algashop-meta-algashop-localstack-1 awslocal ssm get-parameters-by-path --path /config/algashop/notifications --recursive`
- **Token:** `POST http://auth.algashop.local:9000/oauth2/token`, Basic `algashop-test` / `123456`, com `grant_type=client_credentials` e `scope=metrics:read`.
- **Ranking:** `GET http://localhost:9998/api/v1/insights/top-selling-products?yearMonth=2026-09`.

## Onde ver

- `etc/aws/secrets.csv` e `parameters.csv` (meta).
- `build.gradle` e `application-development-env.yml` (insights e notifications).
- `application-docker-env.yml` (insights) e `docker-compose.services.yml` (meta).
