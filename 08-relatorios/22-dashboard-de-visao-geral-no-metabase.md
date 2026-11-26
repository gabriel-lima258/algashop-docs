# Dashboard de visão geral no Metabase (desafio)

> **Em uma frase:** doze perguntas do Metabase, quatro indicadores, sete gráficos e uma tabela de estoque, respondem numa tela só quanto a loja vendeu, o que vendeu, para onde, quanto cancelou e o que vai acabar. Um filtro de data recorta tudo pela data que faz sentido para cada pergunta.

⬅️ Anterior: [Metabase](./21-metabase-dashboards-sobre-o-reporting-database.md) · ➡️ Próximo: [Outbox com Debezium](../06-mensageria/17-outbox-com-debezium.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

---

## O problema

O primeiro dashboard, *Algashop Sales*, respondia uma pergunta só: **quanto a loja vendeu por mês**. Os gestores querem mais, numa tela só:
- **quanto** vendeu (receita, número de vendas, ticket médio);
- **o que** vendeu (categorias e produtos);
- **para onde** vendeu (estados);
- **quanto cancelou**;
- **o que corre risco de acabar** no estoque.

## A ideia: pergunta de negócio → pergunta do Metabase

Cada pergunta de negócio vira uma *question* do Metabase. Para cada uma, duas escolhas:

**1. Qual editor?**

| Editor | Quando usar | Por quê |
|---|---|---|
| **Visual** | a pergunta usa **uma tabela só** (`order`) | é clicar em Filter, Summarize e Sort; não tem SQL para manter |
| **SQL** | a pergunta **junta tabelas** (`order_item` + `order` + `product`) ou faz uma conta que o editor visual não faz | o insights **não declara chave estrangeira** (os itens podem chegar antes do pedido, ver [doc 16](./16-replicando-os-itens-dos-pedidos.md)), então o editor visual não oferece a junção |

**2. Qual visualização?** A que deixa a comparação fácil de ler:
- **número** para um indicador;
- **linhas** para o tempo;
- **pizza ou rosca** para participação no todo;
- **barras** para ranking.

**A regra que vale para todas as perguntas de venda:** venda é um pedido **pago e não cancelado**, ou seja, `Paid At` preenchido **e** `Canceled At` vazio. O status **não** define venda. Hoje são 510 vendas, mas só 2 pedidos com status `PAID`, porque a maioria já avançou para `READY`. No resto deste doc, isso se chama **"filtro de venda"**.

## Como funciona no AlgaShop

### 1. As doze perguntas

Todas estão na coleção **Algashop Insights**. Os números são **com o filtro vazio**, conferidos com SQL direto no banco `insights` em 26/11/2026.

| # | Pergunta | Editor | Visualização | Como foi montada | Esperado |
|---|---|---|---|---|---|
| 1 | **Total revenue** | visual | número | filtro de venda; `Sum of Total Amount` | **6.142.392,43** |
| 2 | **Paid orders** | visual | número | filtro de venda; `Count of rows` | **510** |
| 3 | **Average order value** | visual | número | filtro de venda; `Average of Total Amount` | **12.043,91** |
| 4 | **Cancellation rate (%)** | SQL | número | `period` → Placed At | **14,9** |
| 5 | **Revenue by month** | visual | linhas | reaproveitada da aula de exploração: filtro de venda; soma por `Paid At: Month` | 13 meses, pico em 2026-01 (566.720,89) |
| 6 | **Cancellation rate by month** | SQL | linhas | `period` → Placed At | 14 meses, de 0,0 (2025-09) a 20,0 (2026-07) |
| 7 | **Revenue by category** | SQL | pizza | `period` → Paid At | Desktops 3.860.198,43 · Laptops 1.429.029,00 · Cell Phones 582.591,00 · Hardware 255.724,00 |
| 8 | **Top products by revenue** | SQL | barras horizontais (*Row*) | `period` → Paid At; `limit 8` | 1º StellarMatrix Tower Server 1.580.000,00 · 8º Matrix T3 Andruuid 8 3G 206.976,00 |
| 9 | **Payment methods** | visual | pizza | filtro de venda; contagem por `Payment Method` | CREDIT_CARD 340 · GATEWAY_BALANCE 170 |
| 10 | **Revenue by state** | visual | barras | filtro de venda; soma por `Shipping State`; Sort desc; limite 10 | 1º Florida 1.191.922,73 · 10º Ohio 232.997,93 |
| 11 | **Orders by status** | visual | barras | **sem** filtro de venda (todos os pedidos); contagem por `Status` | READY 508 · CANCELED 90 · PLACED 6 · PAID 2 (total 606) |
| 12 | **Stock coverage** | SQL | tabela | sem variável: sempre os últimos 90 dias | 13 produtos; primeiro com 0,0 dia, último com 2.493,0 |

### 2. Os SQLs e o porquê de cada detalhe

**Percentual de cancelamento** (perguntas 4 e 6):

```sql
select round(100.0 * count(*) filter (where canceled_at is not null) / count(*), 1)
           as cancellation_rate
from "order"
where true
    [[and {{period}}]]
```

- `count(*) filter (where ...)` conta só as linhas que passam na condição, **dentro** da mesma consulta. Assim, o numerador (cancelados) e o denominador (todos) saem de uma leitura só, sem subconsulta.
- `100.0` e não `100`: com dois inteiros, o Postgres faz divisão inteira e o resultado seria `0`.
- **Por que não tem filtro de venda?** Um pedido pode ser cancelado **sem nunca ter sido pago**. Se filtrasse por `Paid At`, esses cancelamentos sumiriam da conta. Por isso a data aqui é a de **realização** (`Placed At`).
- `where true` existe para o `[[and ...]]` sempre ter um `where` em que se pendurar.

**Receita pelos itens** (perguntas 7 e 8):

```sql
select p.category_name as category, sum(i.total_amount) as revenue
from order_item i
    join "order" on "order".id = i.order_id
    join product p on p.id = i.product_id
where "order".paid_at is not null
    and "order".canceled_at is null
    [[and {{period}}]]
group by 1
order by 2 desc
```

- O pedido não tem categoria. Para chegar nela, o caminho é **pedido → itens → produto**.
- A tabela `"order"` está **sem apelido de propósito**. O Field Filter gera o nome completo da coluna (`"order"."paid_at"`); com apelido (`o`), esse nome não existiria na consulta e o SQL quebraria.
- `"order"` vai entre aspas porque `order` é palavra reservada do SQL (o mesmo cuidado do [doc 12](./12-carregando-pedidos-no-reporting-database.md)).

**Cobertura de estoque** (pergunta 12):

```sql
with sales as (
    select i.product_id, sum(i.quantity) as units
    from order_item i
        join "order" o on o.id = i.order_id
    where o.paid_at >= now() - interval '90 days'
        and o.canceled_at is null
    group by 1
)
select p.name as product, p.category_name as category, p.enabled,
       p.quantity_in_stock as stock,
       coalesce(s.units, 0) as units_sold_90d,
       round(p.quantity_in_stock / nullif(s.units / 90.0, 0), 1) as days_of_stock
from product p
    left join sales s on s.product_id = p.id
order by days_of_stock nulls last
```

- **Cobertura** = estoque ÷ média diária de vendas = "quantos dias o estoque dura neste ritmo".
- `left join`: todo produto aparece, mesmo sem nenhuma venda.
- `nullif(x, 0)`: quando a média é zero, ela vira `null`. Dividir por `null` dá `null`, e não **erro de divisão por zero**.
- `nulls last`: o produto sem venda (cobertura `null`) vai para o fim, e os de menor cobertura (os urgentes) ficam em cima.
- `coalesce(s.units, 0)`: mostra `0` em vez de vazio na coluna de unidades vendidas.
- Esta pergunta **não** tem `{{period}}`: ela sempre olha os últimos 90 dias a partir de agora.

### 3. O Field Filter: como o filtro do dashboard entra no SQL

Num SQL, o filtro do dashboard só chega se a pergunta tiver uma **variável do tipo Field Filter**. Nas quatro perguntas com `[[and {{period}}]]`:

| Configuração | Valor |
|---|---|
| Variable type | **Field Filter** |
| Field to map to | **Order → Placed At** (perguntas 4 e 6) · **Order → Paid At** (7 e 8) |
| Filter widget type | **All Options** |
| Filter widget label | **Period** |

Os colchetes `[[ ... ]]` dizem: **"se o filtro estiver vazio, apague este trecho"**. Com o filtro vazio, a consulta roda sem recorte. Com um período escolhido, o Metabase troca `{{period}}` por algo como `"order"."paid_at" >= ... and "order"."paid_at" < ...`.

### 4. O dashboard e a ligação do filtro

O layout pedido:
- os **quatro indicadores** lado a lado, no topo;
- os **gráficos** no meio, agrupados por assunto (tempo, produto e região);
- a tabela **Stock coverage** na base, com a largura toda.

```
| Total revenue | Paid orders | Average order value | Cancellation rate (%) |  ← indicadores
| Revenue by month                 | Cancellation rate by month              |  ← tempo
| Orders by status                 | Payment methods                         |
| Revenue by category              | Top products by revenue                 |  ← produto
| Revenue by state (largura toda)                                            |  ← região
| Stock coverage (largura toda)                                              |  ← estoque
```

O filtro de data é ligado card a card, cada um à **data que faz sentido para ele**:

| Card | Ligado em | Por quê |
|---|---|---|
| Total revenue, Paid orders, Average order value, Revenue by month, Payment methods, Revenue by state | `Paid At` (campo) | é venda: conta quando o dinheiro entrou |
| Revenue by category, Top products by revenue | variável `period` (→ Paid At) | é venda, em SQL |
| Cancellation rate (%), Cancellation rate by month | variável `period` (→ Placed At) | cancelamento conta pela data em que o pedido foi feito |
| Orders by status | `Placed At` (campo) | conta todos os pedidos, inclusive os nunca pagos |
| Stock coverage | **nada** | sempre olha os últimos 90 dias |

As ligações foram conferidas uma a uma no banco interno do Metabase (`report_dashboardcard.parameter_mappings`): **todas estão certas**.

### 5. O entregável

Com o filtro **vazio**: ícone de compartilhar (no alto, à direita) → **Export as PDF**.

## Como aplicar

1. Monte as perguntas de uma tabela no editor visual (1, 2, 3, 5, 9, 10, 11), sempre com o filtro de venda, menos a 11.
2. Monte as de SQL (4, 6, 7, 8, 12) em **+ New → SQL query**, com o banco *Algashop Insights*. Nas quatro com `{{period}}`, configure o Field Filter.
3. Salve tudo na coleção *Algashop Insights*, com os nomes em inglês.
4. Crie o dashboard **AlgaShop - Business Overview** na mesma coleção e organize os cards.
5. Crie o filtro de data **Period** (*Date picker → All Options*) e ligue card a card pela tabela da seção 4.
6. Teste com um mês (veja a seção Testes) e volte para o filtro vazio.
7. Exporte o PDF.

## Para lembrar

- **Uma tabela → editor visual. Junção → SQL**, porque sem FK declarada o editor visual não junta.
- O **Field Filter** é a ponte entre o filtro do dashboard e o SQL. O `[[...]]` faz o trecho sumir quando o filtro está vazio.
- **A data escolhida muda o número.** Venda filtra por *Paid At*; cancelamento, por *Placed At*.
- `count(*) filter (where ...)` calcula um percentual numa leitura só. `nullif` + `nulls last` resolvem a divisão por zero.
- Visualização é escolha de leitura: número, linha, pizza, barra.

## Cuidados

| O que | Consequência | O que fazer |
|---|---|---|
| A soma das categorias (**6.127.542,43**) é menor que o Total revenue (**6.142.392,43**) | parece que falta dinheiro | não é erro. A diferença é **14.850,00**, exatamente o **frete** (`shipping_cost`) das vendas. O `total_amount` do pedido inclui o frete; o do item, não. São duas perguntas diferentes: "quanto entrou" × "quanto cada categoria vendeu" |
| Pizza com muitas fatias | o Metabase junta as menores em **Other** | aumente o limite de fatias nas configurações da visualização |
| Gráfico de linhas em SQL | o Metabase pode pôr colunas de escala diferente no mesmo eixo | informe o eixo X (`month`) e deixe só `cancellation_rate` no eixo Y |
| Field Filter com a tabela apelidada | o SQL quebra, porque o nome gerado é `"order"."paid_at"` | deixe `"order"` sem apelido nas perguntas com `{{period}}` |
| `now()` no Stock coverage | os números mudam a cada dia | esperado: a pergunta é "como está **agora**" |
| Nenhum produto sem venda nos últimos 90 dias | o caso de "cobertura vazia, no fim da lista" não aparece hoje | a proteção (`nullif` + `nulls last`) está no SQL; só os dados atuais não a mostram |

## Pendências

Encontrado ao conferir o banco interno do Metabase em 26/11/2026:

- **As 12 perguntas estão no dashboard *Algashop Sales*, e não num dashboard novo.** O *AlgaShop - Business Overview* existe, mas está **vazio e na lixeira** (arquivado). Para atender o enunciado:
  - restaure o Business Overview da lixeira, ou crie um novo, na coleção *Algashop Insights*;
  - mova os cards para ele (ou duplique o *Algashop Sales* com esse nome);
  - deixe o *Algashop Sales* só com a pergunta de vendas por mês, como era.
- **O filtro se chama "Date", e não "Period".** E há um segundo filtro, **"Date 1"**, sem nenhum card ligado. Renomeie o primeiro para **Period** e apague o "Date 1".
- **Os grupos do meio estão misturados.** Hoje, Revenue by category está ao lado de Payment methods, Revenue by state ao lado de Paid Orders By Month, e Top products ao lado de Orders by status. Reorganize por assunto, como na seção 4: tempo, produto, região.
- **A *Paid Orders By Month*** (da aula anterior) também está no dashboard. Não faz parte das 12 do desafio; tire do Business Overview ou mantenha de propósito, no bloco de tempo.
- **O nome *Revenue By Month*** está com "By" maiúsculo; o enunciado usa *Revenue by month*.
- **O PDF entregável** ainda não foi exportado nem guardado.
- **Nada disso está versionado:** perguntas e dashboards moram só no banco `metabase` (mesma pendência do [doc 21](./21-metabase-dashboards-sobre-o-reporting-database.md)).

## Testes

26/11/2026. Não há código nem config alterados neste desafio.

| Verificação | Resultado |
|---|---|
| As 12 perguntas na coleção *Algashop Insights* | ✅ todas existem (ids 40, 42 a 52 no banco `metabase`), com os editores e as visualizações da tabela da seção 1 |
| Filtro de venda nas perguntas visuais | ✅ `not-null` em `paid_at` (campo 98) + `is-null` em `canceled_at` (campo 100) nas perguntas 1, 2, 3, 5, 9 e 10; nenhum filtro na 11 |
| Revenue by state | ✅ ordenada pela soma, descendente, com limite 10 |
| Variáveis `period` | ✅ Field Filter, *All Options*, rótulo *Period*; 4 e 6 em `placed_at` (campo 97); 7 e 8 em `paid_at` (campo 98) |
| Ligação do filtro no dashboard | ✅ todas certas: vendas → `paid_at`; cancelamentos → `period` (Placed At); Orders by status → `placed_at`; Stock coverage sem ligação |
| Números esperados | conferidos com SQL direto no `insights` (tabela da seção 1) |
| Dashboard *AlgaShop - Business Overview* | ⚠️ vazio e na lixeira; os cards estão no *Algashop Sales* (ver Pendências) |
| Teste do filtro com 2026-01 | a fazer no Metabase. Esperado: Total revenue **566.720,89**, Cancellation rate **7,7**, Stock coverage sem mudar |

## Onde ver

- O dashboard e a coleção *Algashop Insights*: <http://localhost:3000>.
- As tabelas `order`, `order_item` e `product` do insights: as V001 a V005 do Flyway do serviço `insights`.
- [Doc 21](./21-metabase-dashboards-sobre-o-reporting-database.md): como o Metabase sobe e por que ele lê com o `metabase_reader`.
