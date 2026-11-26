# Produtos mais vendidos (desafio)

> **Em uma frase:** o insights ganha o primeiro relatório que **nenhum serviço responde sozinho**: o ranking dos 15 produtos mais vendidos num mês, com a categoria de cada um. Ele cruza os itens vendidos (do ordering) com o nome e a categoria dos produtos (do product-catalog), que só estão juntos no reporting database.

⬅️ Anterior: [Evoluindo o schema do CDC](./18-evoluindo-o-schema-do-cdc.md) · ➡️ Próximo: [Disponibilizando o insights](./20-disponibilizando-o-insights.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

O gerente quer saber: **quais produtos mais venderam em setembro, e de que categoria são?**

- O **ordering** sabe o que foi vendido, quanto e quando foi pago, mas não sabe a categoria do produto.
- O **product-catalog** sabe o nome e a categoria de cada produto, mas não sabe o que foi vendido.

Os dois estão em bancos diferentes (Postgres e MongoDB), e não existe `join` entre eles. Toda a trilha dos [docs 05 a 18](./05-relatorios-estrategicos-e-reporting-database.md) existe para este momento: com o CDC, as tabelas `order`, `order_item` e `product` estão no **mesmo banco**, o do insights.

## A ideia

### Tático ou estratégico?

Pelo [doc 01](./01-relatorios-e-metricas-conceito.md#a-ideia-três-tipos-de-relatório):
- **tático** responde "como foi um **período fechado**?", com totais;
- **estratégico** responde "para onde estamos indo?", comparando períodos.

O ranking **de um mês** é **tático**: ele fecha um período (setembro) e soma o que aconteceu nele. É por isso que o `yearMonth` é **obrigatório**: sem ele, a pergunta não tem período e não tem resposta. Ele viraria **estratégico** se comparasse vários meses para mostrar a tendência ("o Notebook X11 está subindo ou caindo?").

### Por que o insights, e não o ordering?

Não é o tipo do relatório que decide onde ele mora; é **de onde vêm os dados**. O resumo de vendas por mês ([doc 02](./02-primeira-metrica-vendas-por-mes.md)) também é tático e mora no ordering, porque tudo de que ele precisa está lá. Este ranking precisa do **catálogo** (nome e categoria), e só o reporting database tem as vendas e o catálogo juntos.

## Como funciona no AlgaShop

```mermaid
flowchart LR
    C[GET /api/v1/insights/top-selling-products?yearMonth=2026-09] --> IC[InsightsController]
    IC --> IQ[InsightsQueryService]
    IQ --> SQL[(order_item ⋈ order ⋈ product<br/>no banco do insights)]
    SQL --> R[até 15 produtos, do mais vendido ao menos vendido]
```

### A definição de venda

| Regra | Na consulta | Por quê |
|---|---|---|
| **Venda** = item de pedido **pago e não cancelado** | `o.paid_at is not null and o.canceled_at is null` | pedido não pago não é venda; o pago e depois cancelado devolveu o dinheiro |
| Não usar o `status` | — | depois de pago, o pedido vira `READY`: filtrar por `PAID` perderia vendas (a mesma lição do [doc 02](./02-primeira-metrica-vendas-por-mes.md#as-regras-do-número)) |
| **Mês** = o do **pagamento** | `o.paid_at >= dia 1 and o.paid_at < dia 1 do mês seguinte` | o intervalo semiaberto pega o último dia inteiro, até o último instante ([doc 04](./04-pagamentos-por-mes-no-billing.md#o-último-dia-inteiro)) |
| **Nome e categoria** = os do **catálogo** | `p.name`, `p.category_name` (tabela `product`) | o nome gravado no item é o da hora da compra; o relatório mostra o produto como ele é hoje no catálogo |
| **quantity** | `sum(oi.quantity)` | unidades vendidas (o `sum` de `integer` vira `bigint`, por isso `Long` no Java) |
| **revenue** | `sum(oi.total_amount)` | soma do valor dos itens vendidos |
| **Ordem** | `quantity desc, revenue desc, p.name` | o desempate pela receita e depois pelo nome deixa a ordem **sempre igual** entre duas chamadas |
| **Limite** | `limit 15` | o top 15 |

Tudo numa **única consulta**: o banco já devolve os produtos somados e ordenados.

O `inner join` com `"order"` e com `product` também deixa de fora o item que ainda não encontrou o pedido ou o produto (o "órfão" passageiro do [doc 16](./16-replicando-os-itens-dos-pedidos.md#o-item-sem-pedido-é-passageiro)).

### A estrutura

O mesmo padrão das métricas do billing ([doc 04](./04-pagamentos-por-mes-no-billing.md#mesma-ideia-outra-arquitetura)):

| Peça | Onde | O que faz |
|---|---|---|
| `InsightsQueryService` | `application.insights` | a interface da consulta |
| `TopSellingProductOutput` | `application.insights` | uma linha do ranking, com os nomes do contrato |
| `InsightsQueryServiceImpl` | `infrastructure.persistence` | o SQL com `NamedParameterJdbcTemplate` (o insights não usa JPA) |
| `InsightsController` | `presentation` | `GET /api/v1/insights/top-selling-products` |

### O endpoint

| Chamada | Resposta |
|---|---|
| `?yearMonth=2026-09` | 200 com até 15 produtos |
| mês sem venda | 200 com `[]` |
| sem `yearMonth` | 400 |
| `yearMonth` fora do formato (`2026-13`, `2026-9`) | 400 |

O contrato está em [`openapi/insights.yml`](../openapi/insights.yml).

## Como aplicar

1. Escreva a definição de venda antes da consulta.
2. Filtre pela **data** do fato (`paid_at`), não pelo status.
3. Pegue os atributos descritivos (nome, categoria) da fonte que é dona deles.
4. Ordene com desempate, para o resultado ser estável.
5. Tudo numa consulta, com o banco somando e ordenando.

## Para lembrar

- Ranking de **um mês** = tático; a tendência entre meses = estratégico.
- `yearMonth` obrigatório: sem período, não há pergunta.
- O relatório mora onde os dados se encontram: aqui, o insights.
- Venda = pago e não cancelado, pelo mês do pagamento.
- Nome e categoria vêm do catálogo, não do item.

## Cuidados

- **O nome do item × o nome do catálogo.** Contar pelo `order_item.product_name` agrupa errado se o produto mudar de nome (vira dois produtos) e não traz a categoria. A chave do agrupamento é o `product_id`. Na carga isso já acontece: o item grava "NebulaLink Desktop M7 Intel Core i7, 16GB **RAM RGB**", e o catálogo diz "…16GB **RGB RAM**". O ranking mostra o nome do catálogo.
- **O relatório é tão atual quanto o CDC.** Um pedido pago há segundos pode ainda não estar no insights (consistência eventual, [doc 05](./05-relatorios-estrategicos-e-reporting-database.md#o-preço-consistência-eventual)).
- **O conector de produtos.** Se o `cdc.source.product-catalog.products` estiver `FAILED` (o caminho do plugin `uuid-smt`, [doc 17](./17-replicando-os-produtos-do-mongodb.md#cuidados)), a tabela `product` para de atualizar, e o ranking mostra o catálogo antigo.
- **O contrato chegou sem a `description` da resposta 200**, que o OpenAPI 3 exige; foi acrescentada.
- **Os arquivos novos entraram vazios no stage** (as classes e o contrato), como nos desafios anteriores; foi preciso dar `git add` de novo.

## Pendências

- ~~Segurança, Eureka e rota no gateway-admin para o insights~~ — feito no [doc 20](./20-disponibilizando-o-insights.md).

## Testes

26/11/2026:

| Verificação | Resultado |
|---|---|
| `./gradlew check` (insights) | **4 testes, 0 falhas**. Novo: `InsightsControllerTest` (`@WebMvcTest`): o JSON com os 5 campos do contrato; mês sem venda → `[]`; sem `yearMonth` → 400; `2026-13` e `2026-9` → 400 |
| Insights em dia com as origens | 606 pedidos, 1.206 itens e 13 produtos iguais; 0 itens sem pedido e 0 sem produto |
| `?yearMonth=2026-09` | 200 com **13** produtos (menos de 15 venderam no mês). 1º: **Notebook X11**, Laptops, **18** un., **18.000,00**, `fffe6ec2-7103-48b3-8e4f-3b58e43fb75a`, igual ao enunciado |
| Desempates | 18 un.: Notebook X11 (18.000,00) antes de QuantumBlade … White (8.190,00); 12 un.: StellarMatrix (120.000) → StellarForge (60.000) → AuraBook (3.600), pela receita |
| Soma das unidades do ranking | 166 = as unidades vendidas em setembro pelo SQL direto |
| Sem `yearMonth` / `2026-13` / `2026-9` | 400 (`Required parameter 'yearMonth' is not present.` / `Failed to convert 'yearMonth'...`) |
| `?yearMonth=2030-01` | 200 com `[]` |
| SQL de conferência | 2.412 unidades no total × **2.040** vendidas (pagas e não canceladas); top 3 de todos os meses pelo nome do item: StellarForge D7 (164), HyperNova Pro X11 (161), Notebook X11 (160) |

## Dados de teste

- `GET http://localhost:8086/api/v1/insights/top-selling-products?yearMonth=2026-09`
- `GET http://localhost:8086/api/v1/insights/top-selling-products` (400)
- `GET http://localhost:8086/api/v1/insights/top-selling-products?yearMonth=2026-13` (400)

**SQL de conferência** (banco `insights`, porta 5434):
```sql
-- todas as unidades, de qualquer pedido
select sum(quantity) from order_item;

-- unidades vendidas: itens de pedidos pagos e não cancelados
select sum(oi.quantity)
from order_item oi
inner join "order" o on o.id = oi.order_id
where o.paid_at is not null and o.canceled_at is null;

-- top 3 pelo nome gravado no item, sem a tabela product
select oi.product_name, sum(oi.quantity) as quantity
from order_item oi
inner join "order" o on o.id = oi.order_id
where o.paid_at is not null and o.canceled_at is null
group by oi.product_name
order by quantity desc
limit 3;
```

## Onde ver no código

- `InsightsQueryService` e `TopSellingProductOutput` (insights, `application.insights`).
- `InsightsQueryServiceImpl` (insights, `infrastructure.persistence`): a consulta e a definição de venda nos comentários.
- `InsightsController` (insights, `presentation`).
- [`openapi/insights.yml`](../openapi/insights.yml): o contrato.
