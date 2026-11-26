# Disponibilizando o insights: Eureka, gateway-admin e OAuth2 (desafio)

> **Em uma frase:** o insights deixa de responder para qualquer um na 8086. Ele vira um **resource server** que exige o escopo `metrics:read` (a mesma regra das métricas do ordering e do billing), se registra no **Eureka** como `INSIGHTS` e é exposto pelo **gateway-admin** em `/api/v1/insights`, para o dashboard do painel admin.

⬅️ Anterior: [Produtos mais vendidos](./19-produtos-mais-vendidos.md) · ➡️ Próximo: [Metabase](./21-metabase-dashboards-sobre-o-reporting-database.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

Depois do [doc 19](./19-produtos-mais-vendidos.md), o ranking de vendas respondia **sem token**, direto na 8086, e nenhum gateway sabia que o insights existia. É informação de gestão (quanto cada produto vende) aberta para qualquer um que alcançasse a porta.

## A ideia: as mesmas três pontas dos outros serviços

É o caminho que o notifications já fez ([docs 07](../07-notificacoes/07-seguranca-resource-server.md) e [08](../07-notificacoes/08-eureka-e-gateway-admin.md) do módulo 07):

```mermaid
sequenceDiagram
    participant A as Painel admin / Postman
    participant G as gateway-admin :9998
    participant E as Eureka :8761
    participant I as insights :8086
    participant AS as authorization-server :9000
    I->>E: registro INSIGHTS (IP, porta, id aleatório)
    A->>G: GET /api/v1/insights/top-selling-products (Bearer)
    G->>G: token válido? (só autenticação) → senão 401
    G->>E: onde está "insights"?
    G->>I: lb://insights
    I->>AS: (1ª vez) chave pública do issuer
    I->>I: SCOPE_metrics:read e não CUSTOMER? → senão 403
    I-->>A: 200 com o ranking
```

| Ponta | O que faz |
|---|---|
| **Eureka** | o insights se anuncia como `INSIGHTS`; o gateway o acha pelo nome |
| **Resource server** | o insights valida o JWT (assinatura, emissor, validade) e aplica a regra por método |
| **gateway-admin** | roteia `/api/v1/insights` para `lb://insights`; só exige estar autenticado |

## Como funciona no AlgaShop

### 1. O resource server

- **Dependência:** `spring-boot-starter-security-oauth2-resource-server`.
- **Issuer:** `issuer-uri: ${algashop.integrations.authorization-server.url}`, que vem do parâmetro compartilhado `shared.params.auth-server-url` (`http://auth.algashop.local:9000`). É a mesma fonte dos outros serviços. O enunciado fala em 8081, mas no AlgaShop o auth server está na 9000, e o `iss` do token precisa bater letra por letra.
- **Filtro (`InsightsSecurityConfig`):** stateless, sem CSRF e sem CORS; toda requisição exige JWT, exceto `/actuator/health/**` e `/actuator/info/**`. O insights ainda não tem Actuator, mas a regra já fica pronta.
- **Papel → autoridade:** o `JwtGrantedAuthoritiesDelegatingConverter` mantém os `SCOPE_<escopo>` do conversor padrão e acrescenta `ROLE_<papel>` a partir da claim `role`. O `JwtAuthenticationConverterConfig` liga esse conversor ao resource server. É uma cópia do billing, porque os serviços não compartilham jar.

### 2. A mesma regra das métricas: `@CanReadMetrics`

```java
@PreAuthorize("hasAuthority('SCOPE_metrics:read') and not hasRole('CUSTOMER')")
public @interface CanReadMetrics {}
```

O ranking é um relatório como as métricas: **quem lê uma lê a outra**. Por isso a meta-anotação tem o mesmo nome e a mesma regra do ordering ([doc 03](./03-totais-de-clientes-e-carrinhos.md#quem-pode-ver-a-regra-mudou)) e do billing:

| Quem | Resultado |
|---|---|
| token de máquina (`algashop-test`, sem papel) com `metrics:read` | 200 |
| MANAGER do painel admin (o único papel que recebe `metrics:read`) | 200 |
| qualquer um sem `metrics:read` | 403 |
| CUSTOMER, mesmo que um dia receba o escopo | 403 |

O `@EnableMethodSecurity` é o que liga o `@PreAuthorize`; sem ele, a anotação fica no código sem efeito nenhum.

### 3. 401 × 403: quem responde e como

| Status | Quando | Quem responde | Corpo |
|---|---|---|---|
| **401** | sem token, token inválido ou expirado | o **gateway** (se a chamada vem por ele) ou o Spring Security do insights (direto) | **sem corpo**, com `WWW-Authenticate: Bearer` |
| **403** | token válido sem `metrics:read`, ou de um CUSTOMER | o **insights** (o gateway não olha escopo) | `application/problem+json` (`/errors/forbidden`) |

**O 403 não pode virar 500.** O `@PreAuthorize` nega o acesso **dentro** do controller, lançando uma `AccessDeniedException`. O `ApiExceptionHandler` do insights tinha um handler para `Exception`, que pegaria essa exceção e responderia 500. O handler específico de `AccessDeniedException` (como no billing) a transforma no 403 do contrato.

### 4. O Eureka

- **Dependência:** `spring-cloud-starter-netflix-eureka-client`. A versão vem do BOM do Spring Cloud (`2025.1.0`), que o esqueleto do insights não trazia.
- **Nome:** `INSIGHTS`, a partir do `spring.application.name: insights`.
- **`defaultZone`:** o parâmetro compartilhado `shared.params.service-registry-url`.
- **`instanceId: ${random.uuid}`** e **`prefer-ip-address: true`**: o mesmo padrão dos outros serviços.
- Sem `healthcheck.enabled`, porque não há Actuator.

### 5. A rota no gateway-admin

```yaml
- id: insights-route
  uri: lb://insights
  predicates:
    - Path=/api/v1/insights,/api/v1/insights/**
    - Method=GET,OPTIONS
```

- **A raiz e tudo abaixo:** `/api/v1/insights/**` sozinho não casa `/api/v1/insights` (a mesma lição do notifications).
- **Só GET e OPTIONS:** o insights só tem leitura; o OPTIONS é o preflight de CORS do painel. Um POST não casa a rota, e o gateway responde 404 sem chamar o insights.

## Como aplicar

1. Dependências: resource server, eureka-client (com o BOM do Spring Cloud) e o Parameter Store (para o `config.import`).
2. `issuer-uri` lido da mesma fonte dos outros serviços.
3. `SecurityFilterChain` stateless + `@EnableMethodSecurity` + a meta-anotação no endpoint.
4. Conversor do papel → `ROLE_` ligado ao resource server.
5. `AccessDeniedException` → 403 `problem+json` no `ApiExceptionHandler`.
6. Eureka com id aleatório e IP; rota no gateway com a raiz e o `/**`, só os métodos do contrato.
7. Reinicie o gateway-admin (o refresh de rotas está desligado).

## Para lembrar

- Gateway = autenticação (401); serviço = escopo e papel (403).
- `@CanReadMetrics`: o mesmo nome e a mesma regra das métricas.
- Sem o handler de `AccessDeniedException`, o 403 sai como 500.
- O `iss` do token precisa bater com o `issuer-uri` (aqui, 9000).
- `/x/**` não casa `/x`: a rota leva os dois.

## Cuidados

O que chegou faltando ou errado e foi corrigido:

| O que | Consequência | Correção |
|---|---|---|
| eureka-client sem o BOM do Spring Cloud | o build não resolve a versão | `springCloudVersion = 2025.1.0` + `dependencyManagement` |
| `config.import: aws-parameterstore:` sem a dependência | o serviço nem sobe | `spring-cloud-aws-starter-parameter-store` (4.0.0) |
| `issuer-uri` apontando para uma propriedade inexistente | o issuer fica sem valor | `algashop.integrations.authorization-server.url: ${shared.params.auth-server-url}` |
| o controller **sem** `@CanReadMetrics` | qualquer token autenticado leria o ranking | a anotação no endpoint |
| `ApiExceptionHandler` sem `AccessDeniedException` | o 403 sairia como 500 | handler para 403 `problem+json` |
| `Path=/api/v1/insights/**` | a raiz `/api/v1/insights` não seria roteada | `Path=/api/v1/insights,/api/v1/insights/**` |

Outros cuidados:
- **Os testes precisaram mudar.** Com a segurança ligada, o `@WebMvcTest` passou a importar a config real, a mockar o `JwtDecoder` e a mandar tokens com `jwt()`. Ele roda com o perfil `base`, para não tentar ler o Parameter Store do LocalStack.
- **Os arquivos novos entraram vazios no stage** (as 4 classes de segurança); foi preciso dar `git add` de novo.

## Pendências

- O Actuator no insights (e então o `healthcheck.enabled` do Eureka).
- O dashboard do painel admin chamando o endpoint com o token do gestor.

## Testes

26/11/2026:

| Verificação | Resultado |
|---|---|
| `./gradlew check` (insights) | **8 testes, 0 falhas**. O `InsightsControllerTest` passou a cobrir: 401 sem token (sem corpo, com `WWW-Authenticate`); 403 `problem+json` com `products:read`; 403 com CUSTOMER e `metrics:read`; 200 com `metrics:read` (máquina) e com MANAGER; e os 400 e o `[]` de antes |
| `api-gateway-admin` | compila |
| Eureka | `INSIGHTS` com a instância `UP`, registrada pelo IP |
| `/actuator/gateway/routes` | `insights-route` → `lb://insights`, paths `[/api/v1/insights, /api/v1/insights/**]`, métodos `[GET, OPTIONS]` |
| Sem token, direto (8086) | **401**, sem corpo, `WWW-Authenticate: Bearer resource_metadata=...` |
| Sem token, pelo gateway (9998) | **401** `WWW-Authenticate: Bearer` (o gateway recusa; o insights nem é chamado) |
| Token só com `products:read`, pelo gateway | **403** `application/problem+json`, `type: /errors/forbidden` (vem do insights) |
| Token com `metrics:read`, pelo gateway | **200** com 13 produtos; 1º Notebook X11, 18 un., 18.000,00, igual ao doc 19 |
| `POST` pelo gateway | **404** (fora da rota) |
| `/api/v1/insights` (raiz), pelo gateway | roteado: o 404 veio do insights (`No static resource`), não do gateway |

## Dados de teste (Postman)

- **Token:** `POST http://auth.algashop.local:9000/oauth2/token`, Basic Auth `algashop-test` / `123456`, body `grant_type=client_credentials` e `scope=metrics:read` (ou `products:read` para o 403).
- **Chamada:** `GET http://localhost:9998/api/v1/insights/top-selling-products?yearMonth=2026-09` com `Authorization: Bearer <token>`.
- **Conferir:** <http://localhost:8761> (Eureka) e <http://localhost:9998/actuator/gateway/routes>.

## Onde ver no código

- `build.gradle` e `application-development-env.yml` (insights): dependências, issuer e Eureka.
- `InsightsSecurityConfig` (insights, `infrastructure.security`): o filtro.
- `SecurityAnnotations.CanReadMetrics` (insights, `infrastructure.security.check`).
- `JwtGrantedAuthoritiesDelegatingConverter` e `JwtAuthenticationConverterConfig` (insights, `infrastructure.security.token`).
- `ApiExceptionHandler` (insights, `presentation`): o 403.
- `application-base.yml` (api-gateway-admin): `insights-route`.
- [`openapi/insights.yml`](../openapi/insights.yml): `security`, 401 e 403.
