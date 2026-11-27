# Linha do tempo

> A jornada de aprendizado em ordem cronológica — **o que** foi construído e, principalmente, **por que** naquele momento.
> Reconstruída a partir do histórico Git dos cinco repositórios.

---

## Fase 1 — DDD tático no `ordering` (fev/2026)

O projeto começa pelo domínio mais rico, e de dentro para fora: **nada de banco, nada de HTTP** nas primeiras semanas.

| Data | Marco | O que se aprende |
|---|---|---|
| 11/02 | Entity model pattern | Entidade tem **identidade**, não é struct de dados |
| 12–15/02 | Value objects + testes unitários | `Money`, `Email`, `Quantity`… objetos imutáveis definidos pelo **valor** |
| 16/02 | Aggregate root e factories | Quem é a fronteira de consistência; quem pode ser referenciado de fora |

**A lição da fase:** modelar o domínio antes de escolher tecnologia. O agregado `Order` foi escrito, testado e validado sem que existisse uma linha de JPA. Se o domínio só faz sentido com o banco por perto, o modelo provavelmente é anêmico.

---

## Fase 2 — Persistência e serviços (fev/2026)

Só depois de o domínio estar de pé é que a infraestrutura entra.

| Data | Marco | O que se aprende |
|---|---|---|
| 21/02 | Repositórios JPA de `Order` e `Customer` | Repositório é abstração **de domínio**, implementada na infra |
| 22/02 | Persistência do `ShoppingCart` | Cobertura completa antes de seguir |
| 22/02 | Domain services | Onde mora a regra que não pertence a **nenhum** agregado |
| 26–27/02 | Application services + testes de integração | Caso de uso orquestra; não contém regra de negócio |
| 27/02 | Domain events no `Order` | Desacoplar efeitos colaterais do fluxo principal |

**A lição da fase:** a distinção entre *application service* (orquestra, abre transação, converte DTO) e *domain service* (regra que envolve mais de um agregado). Misturar os dois é o começo do domínio anêmico.

---

## Fase 3 — Padrões de leitura e consulta (mar/2026)

| Data | Marco | O que se aprende |
|---|---|---|
| 01/03 | Specification pattern | Regra de negócio como objeto combinável, em vez de `if` aninhado |
| 02/03 | CQRS com Criteria API | Consulta não passa pelo agregado — projeta direto |
| 02/03 | Paginação + `PageModel` | Nunca devolver lista inteira; contrato de página próprio |

**A lição da fase:** carregar um agregado inteiro para exibir uma lista é desperdício. Escrita precisa do agregado (para proteger invariantes); leitura não precisa de nada além dos campos que a tela mostra.

> [`03-specification.md`](../01-arquitetura-design/03-specification.md) · [`02-cqrs.md`](../01-arquitetura-design/02-cqrs.md) · [`02-paginacao.md`](../02-persistencia/02-paginacao.md)

---

## Fase 4 — A API REST e os contratos (mar/2026)

| Data | Marco | O que se aprende |
|---|---|---|
| 08/03 | `CustomerController` + contract tests | Contrato **antes** da implementação |
| 08–09/03 | Nasce o `product-catalog` | Segundo serviço; contract-driven desde o dia um |
| 03/03 | Nasce o `billing` | Terceiro serviço |
| 04/03 | Correções de validação no `billing` | Test data builders com bug encontrado pelos testes |
| 20/03 | REST Docs, WireMock, stubs | Documentação gerada **a partir dos testes** |

**A lição da fase:** com mais de um serviço, testar integração subindo tudo vira inviável. O contrato publicado por um serviço vira o stub que o outro consome nos testes — cada um roda isolado, e o contrato quebrado aparece no CI.

> [`01-stubs-contract-tests.md`](../03-testes-integracao/01-stubs-contract-tests.md)

---

## Fase 5 — Banco de verdade e ambiente (mar/2026)

| Data | Marco | O que se aprende |
|---|---|---|
| 22/03 | Flyway no `ordering` e no `billing` | Schema versionado como código |
| 22/03 | PostgreSQL + isolamento de dados de teste | Bancos `*_test` separados |
| 22/03 | Infra de gateway de pagamento no `billing` | Abstração antes da integração real |

**A lição da fase:** `ddl-auto: update` funciona no seu notebook e falha em produção. Migration versionada é a única forma de o schema evoluir de maneira previsível em todos os ambientes.

> [`01-flyway.md`](../02-persistencia/01-flyway.md)

---

## Fase 6 — Integração externa e containers (abr/2026)

| Data | Marco | O que se aprende |
|---|---|---|
| 15/04 | Integração FastPay no `billing` | Chamar API externa de verdade: timeout, erro, recusa |
| 15/04 | Cartão de crédito no checkout do `ordering` | Fluxo ponta a ponta atravessando dois serviços |
| 15/04 | Dockerfiles + configuração por perfil | Mesma imagem, ambientes diferentes |
| 15/04 | Nasce o `billing-scheduler` | Job agendado separado da API |

**A lição da fase:** o que passa pela rede falha. Integração externa fica atrás de uma abstração, com implementação fake para desenvolvimento e testes.

> [`02-docker.md`](../04-infraestrutura/02-docker.md) · [`04-scheduled-jobs.md`](../04-infraestrutura/04-scheduled-jobs.md)

---

## Fase 7 — Refatoração arquitetural (jun/2026)

| Data | Marco | O que se aprende |
|---|---|---|
| 22/06 | `ordering` reestruturado para hexagonal | `core/ports/in` e `core/ports/out`, adapters na infra |
| 22/06 | Testcontainers no `billing` | Banco real e efêmero nos testes, sem infra compartilhada |
| 22/06 | `billing-scheduler` implementado | Cancelamento de faturas expiradas |

**A lição da fase:** a refatoração veio **depois** de o domínio estar consolidado e coberto por testes. Arquitetura hexagonal aplicada cedo demais vira cerimônia sem propósito; aplicada quando as dependências já incomodam, resolve um problema real. Os testes é que tornaram a reestruturação segura.

> [`01-ports-hexagonal.md`](../01-arquitetura-design/01-ports-hexagonal.md)

---

## Fase 8 — NoSQL no `product-catalog` (jul/2026)

| Data | Marco | O que se aprende |
|---|---|---|
| 14/07 | `MongoConfig` — UUID e conversores | Representação de UUID, `OffsetDateTime` ↔ `Date` |
| — | Agregado `Product` com `@Document` | Modelagem documental vs. relacional |
| — | `@DocumentReference` para categoria | Embutir vs. referenciar *(revertido na Fase 12)* |
| — | Auditoria + `@Version` | `@CreatedDate`/`@CreatedBy`, lock otimista |
| — | Hierarquia de exceções de domínio | Domínio não conhece HTTP; 404 vs. 422 |
| — | `ProductSummaryOutput` + conversores do ModelMapper | Projeção de listagem, slug, descrição abreviada |

**A lição da fase:** persistência poliglota escolhida pelo padrão de acesso, não por preferência. E a percepção de que o **mesmo desenho de domínio** — agregado protegendo invariantes, regra no setter, campo derivado calculado — funciona igual em documento e em tabela. O que muda é só o adapter.

> [`04-product-catalog-mongo.md`](../02-persistencia/04-product-catalog-mongo.md) · [`02-tratamento-erros-api.md`](../03-testes-integracao/02-tratamento-erros-api.md)

---

## Fase 9 — Consultas dinâmicas e carga de dados (jul/2026)

Com o agregado persistindo, o problema vira **ler**: uma listagem com nove filtros opcionais, e um banco de desenvolvimento que nasce vazio.

| Marco | O que se aprende |
|---|---|
| `Query` + `Criteria` no `ProductQueryServiceImpl` | Montar a consulta em tempo de execução, em vez de um método de repositório por combinação |
| Hierarquia `PageFilter` → `SortablePageFilter<T>` → `ProductFilter` | Genérico amarrado a enum torna a ordenação type-safe |
| `ProductFilter` como command object | O Spring binda a query string inteira num objeto — filtro novo não muda assinatura nenhuma |
| `$expr` no filtro `hasDiscount` | Comparar dois campos do **mesmo** documento; e por que isso não usa índice |
| Busca textual por regex com `$or` | Uma alternativa ao índice de texto, com os trade-offs explícitos |
| `count` antes de `skip`/`limit` | A ordem que faz o `totalPages` sair certo |
| `ProductNameProjection` + `fields` | Projeção no servidor, não na aplicação |
| `DataLoader` + Extended JSON | Substituto do Flyway num banco sem migration |
| Tasks `test` / `contractTest` / `integrationTest` | Teste rápido não pode depender de container de pé |

**A lição da fase:** o filtro dinâmico é o mesmo padrão da Criteria API do `ordering` — muda a sintaxe, não a ideia. E surgiu de novo a pergunta de sempre: calcular na consulta (`$expr`, flexível, sem índice) ou gravar o campo já calculado na escrita (rápido, mas duplica estado). O agregado já tinha escolhido o segundo caminho para o `discountPercentageRounded`; o filtro escolheu o primeiro para o `hasDiscount`. Vale saber que a incoerência existe.

> [`05-consultas-mongo-criteria.md`](../02-persistencia/05-consultas-mongo-criteria.md) · [`03-carga-de-dados-mongo.md`](../04-infraestrutura/03-carga-de-dados-mongo.md)

---

## Fase 10 — Índices e busca textual (jul/2026)

A fase anterior terminou com uma pendência escrita em letras grandes: *nenhum índice foi criado para os campos filtrados*. Esta fase é a resposta — e começa por um problema de método: **com dezenas de documentos não há o que medir**.

| Marco | O que se aprende |
|---|---|
| `products-large.json` com 560 mil documentos | Otimização sem massa é palpite; primeiro se cria o cenário onde a diferença aparece *(o arquivo foi removido do repositório na Fase 19)* |
| `explain("executionStats")` | `COLLSCAN` vs. `IXSCAN`, e os números que dizem se o índice foi mesmo usado |
| `@CompoundIndex` e a regra **ESR** | A ordem dos campos no índice não é estética — igualdade, ordenação, faixa |
| Dois índices compostos, não um | Um índice serve bem **uma** ponta por consulta; a outra cairia em ordenação em memória |
| `partialFilter: {enabled: true}` | Índice menor, em troca de só ser usado quando a consulta traz o predicado explícito |
| `@TextIndexed` + `$text` no lugar do `$or` de regex | Índice de texto é único por coleção, faz stemming e casa palavra inteira |
| `@TextScore` e `Sort.by("score")` | Ordenar por relevância; um campo que não existe no documento |
| `drop()` → `deleteMany({})` no `DataLoader` | Ordem dos eventos na subida: os índices já existiam quando a carga rodava |
| `CategoryQueryServiceImpl` implementado | O filtro dinâmico da fase 9 aplicado uma segunda vez, quase de graça |

**A lição da fase:** índice não é melhoria, é **troca** — acelera leitura, encarece escrita e ocupa memória, e índice que ninguém usa é só custo (o `brand` desta fase é justamente esse caso). A outra lição é mais desconfortável: quase todo ganho veio com uma perda ao lado. O `$text` trouxe velocidade e tirou a busca por substring e por marca; o `partialFilter` encolheu o índice e o tornou inútil para quem não filtra por ativo. Escolher bem depende de saber qual consulta realmente acontece — e disso o `explain` é a única fonte honesta.

> [`06-indices-mongo.md`](../02-persistencia/06-indices-mongo.md)

---

## Fase 11 — Aggregation pipeline (jul/2026)

A listagem estava rápida, mas ainda mentia sobre o custo: para mostrar o nome da categoria, cada produto disparava uma leitura extra. Era o **N+1** registrado como pendência desde a Fase 8 — e resolvê-lo, *pela ferramenta de consulta*, exigiu trocar `find()` por pipeline. A Fase 12 mostraria que o problema era outro.

| Marco | O que se aprende |
|---|---|
| `find()` → `aggregate()` na listagem | Pipeline como esteira de estágios, cada um alimentando o próximo |
| `$lookup` + `$unwind` | O join que acaba com o N+1 — e que `unwind` sem flag é **inner join** *(aposentados na Fase 12)* |
| `$project` com `andExpression` | `hasDiscount`, `inStock` e `shortDescription` calculados no banco, não no ModelMapper |
| DTO como destino do `aggregate` | O `$project` devolve no formato do DTO, e o `TypeMap` do ModelMapper some |
| `$addFields` com `$meta: textScore` | `@TextScore` **não** funciona em pipeline; o campo tem que ser criado à mão |
| `AggregationOperation` como lambda | Escapatória para qualquer estágio que o Spring Data não embrulhou |
| `Criteria` acumulado em lista + `andOperator` | Um `$match` recebe **um** criteria, não uma coleção deles |
| `$expr` escrito como criteria comum | `AggregationExpressionCriteria` é `CriteriaDefinition`, mas não `Criteria` |
| A ordem dos estágios | Só o primeiro `$match` usa índice; tudo depois é memória |

**A lição da fase:** a mesma pergunta das fases anteriores voltou de outro jeito — **calcular onde?** Antes era "no banco ou na escrita"; aqui é "no banco ou na aplicação". A resposta acabou sendo *depende do campo*: `hasDiscount` e `inStock` foram para o `$project` porque são comparações triviais que o Mongo faz de graça; o `slug` ficou em Java porque tirar acento com operador do Mongo custaria uma cadeia de `$replaceAll`. Poder empurrar tudo para o banco não é motivo para empurrar.

A segunda lição é sobre controle: no `find()` o Mongo decide como executar; num pipeline **a ordem escrita é a ordem executada**, sem otimizador reescrevendo nada. Ganha-se precisão e herda-se a responsabilidade — o pipeline juntava e projetava antes de paginar, e isso ficou documentado como o que ainda faltava arrumar.

> [`07-agregacoes-mongo.md`](../02-persistencia/07-agregacoes-mongo.md)

---

## Fase 12 — Desnormalização e eventos (ago/2026)

A Fase 11 tinha resolvido o N+1 com um `$lookup`. Esta fase pergunta por que ele existia: se **toda** listagem precisa do nome da categoria, esse nome deveria estar no documento. A categoria virou uma cópia embutida, o join sumiu — e apareceu um problema novo, que é o assunto da segunda metade da fase: **cópia envelhece**.

| Marco | O que se aprende |
|---|---|
| `@DocumentReference` → `ProductCategory` embutido | Normalizado × desnormalizado, e que a decisão da Fase 8 estava do lado errado da própria regra |
| `$lookup` + `$unwind` aposentados | A justificativa de uma ferramenta pode evaporar sem o código quebrar |
| `'category.id'` virando `category._id` | Propriedade chamada `id`, mesmo embutida, vira `_id` — e só o `getIndexes()` conta a verdade |
| `Product extends AbstractAggregateRoot` | `registerEvent` **enfileira**; quem publica é o `save()` do repositório |
| Cinco eventos de domínio | Fato só é fato quando o estado muda — daí as guardas do `setEnabled` e do `changePrice` |
| `ApplicationMessagePublisher` | Porta de saída: a `application` publica sem conhecer o Spring |
| `@EventListener` + `@Async` + `updateMulti` | Consistência eventual na prática, e tudo que falta para virar mensageria |
| `validatePrices` no construtor e no `changePrice` | Invariante que depende de dois campos não cabe num setter |
| `_class` apontando para pacote inexistente | Falha silenciosa: o Spring Data engole e cai no tipo alvo |

**A lição da fase:** as Fases 8, 11 e 12 são três respostas para a **mesma** pergunta — como mostrar o nome da categoria numa listagem — e a terceira só apareceu quando a pergunta mudou de camada. A Fase 11 otimizou a consulta; a Fase 12 mudou a modelagem e a consulta ficou trivial. **Otimizar uma consulta é, às vezes, adiar a decisão de modelagem.**

A segunda lição é que desnormalizar não é atalho, é dívida com prazo: a leitura ficou barata às custas da escrita, e a diferença entre "cópia" e "bagunça" é ter um dono declarado e um mecanismo explícito de propagação. Aqui o dono é a coleção `categories` e o mecanismo é um evento assíncrono — com todas as garantias que ele **não** dá registradas em letras grandes.

E a terceira, involuntária: mover um invariante é onde ele se perde. A regra de preço saiu dos setters para o `changePrice` e chegou lá comparando o valor novo com o antigo, aceitando promoção mais cara que o preço cheio. Um teste de agregado puro pegou o que a leitura não pegou.

> [`08-desnormalizacao-mongo.md`](../02-persistencia/08-desnormalizacao-mongo.md) · [`04-eventos-e-listeners.md`](../01-arquitetura-design/04-eventos-e-listeners.md)

---

## Fase 13 — Concorrência e atomicidade no estoque (ago/2026)

Uma pendência aberta desde a Fase 8 dizia que `quantityInStock` não tinha operação pública de entrada ou saída — produto criado pela API ficava travado em `0`. Resolvê-la parecia trivial: um `withdraw()` no agregado. A fase escolheu o caminho difícil, e é aí que está a lição: **carregar o agregado para alterar estoque é exatamente o que não se pode fazer**, porque entre ler, conferir e gravar cabe a requisição inteira de outra pessoa.

| Marco | O que se aprende |
|---|---|
| `findAndModify` com a regra no filtro | Atualização condicional atômica — o banco previne o conflito em vez de detectá-lo |
| `$inc` em vez de `set` | Delta compõe, valor absoluto sobrescreve: dois `$inc` concorrentes somam, dois `set` se atropelam |
| `gte(quantity)` no filtro | `$inc` sozinho não impede estoque negativo; quem impede é a condição de casamento |
| `returnNew(false)` | "Atômico" não basta se o valor anterior vier de outra ida ao banco |
| `Result` com antes **e** depois | Evento nasce de **transição**, não de estado — daí `isOutOfStock` exigir `previous != 0` |
| `StockService` como serviço de domínio | Comportamento de negócio que não cabe em um agregado, porque não passa por ele |
| `DomainEventPublisher` | Sem `save()`, o `AbstractAggregateRoot` não publica nada — o evento precisa de outra porta |
| `@Version` incrementado à mão | O Spring Data faria sozinho; a linha explícita é o que o faz pular a dele |
| Banco `product_catalog_test` | `auto-drop: true` apaga coleções — a suíte não pode apontar para o banco de desenvolvimento |

**A lição da fase:** as três estratégias de concorrência resolvem problemas diferentes, e a escolha não é sobre qual é mais forte. Lock otimista **detecta** o conflito e devolve a decisão para alguém; atualização condicional **previne**, e não há decisão a devolver. Saque de estoque é "subtraia 2", não "passe a valer 40" — e operações que compõem não precisam de ninguém para arbitrar. Escolher a estratégia é escolher quem fica com o problema.

A segunda lição é sobre o que um teste prova. Os testes sequenciais do ajuste passavam em qualquer implementação, inclusive na errada; só um teste com threads de verdade — soltas juntas por um `CountDownLatch` — distingue "a conta fecha" de "a conta fecha sob concorrência". **Teste que não expõe a condição de corrida não testa a garantia que interessa.**

E a terceira, que voltou pela segunda vez seguida: mover uma responsabilidade é onde ela se perde. A leitura do valor anterior estava *fora* da operação atômica, e o resultado era evento duplicado — a operação estava certa, o entorno dela não.

> [`09-concorrencia-e-atomicidade.md`](../02-persistencia/09-concorrencia-e-atomicidade.md) · [`04-eventos-e-listeners.md`](../01-arquitetura-design/04-eventos-e-listeners.md)

---

## Fase 14 — Replica set, transações e histórico (ago/2026)

A Fase 13 deixou o saldo correto e **sem memória**: o estoque dizia `40` e nada explicava como saiu de `50`. A resposta — uma coleção de movimentações — criou um problema que não existia: agora são **duas** escritas, em coleções diferentes, e o Mongo só garante atomicidade de uma por vez.

| Marco | O que se aprende |
|---|---|
| Mongo de nó único → replica set `rs0` | Transação no Mongo **não existe** fora de um replica set — é o oplog que a sustenta |
| `MongoTransactionManager` | Sem o bean, `@Transactional` não falha: ele não faz nada |
| `@Transactional` só em `restock`/`withdraw` | Escrita de **um** documento já é atômica; transação ali seria custo sem benefício |
| `findAndModify` entrando na transação sem mudar de código | Depender de `MongoOperations`, e não do driver, fez o comportamento novo chegar por baixo |
| `StockMovement` sem `@Version` nem `AbstractAggregateRoot` | Registro imutável de fato consumado não tem invariante para proteger |
| Listeners síncronos dentro do commit | O evento deixou de ser um "depois" — e um `@Async` o tiraria do rollback em silêncio |
| `priority: 0` nos secundários | Failover desligado **de propósito**: aqui o cluster existe para habilitar transação, não para disponibilidade |
| `withReplicaSet()` no Testcontainers | No 1.x era padrão; no 2.x virou opt-in, e sem ele o teste de transação nem sobe |
| Três testes de concorrência mortos por uma mudança de compose | Infraestrutura que muda invalida configuração de teste **sem avisar** |
| `response` aninhado dentro de `request` | Dois contratos verdes que não verificavam resposta nenhuma |

**A lição da fase:** um requisito de domínio atravessou o sistema inteiro até a infraestrutura. "Quero saber como o estoque chegou aqui" virou uma coleção nova, virou transação, e transação virou três containers no `docker-compose`. Não foi escolha de tecnologia procurando problema — foi a única forma de atender o requisito, e o caminho inverso do que se costuma ver. **Às vezes a camada mais baixa muda porque a mais alta pediu.**

A segunda lição é sobre falha silenciosa, e ela apareceu três vezes na mesma leva: `@Transactional` sem gerenciador não avisa; `@Async` saindo do rollback não avisa; `response` dentro de `request` não avisa. As três passam em revisão de código porque **o código está sintaticamente perfeito** — o que falta é uma garantia que nada declara e nada verifica. Só teste que já foi visto falhando distingue esses casos de código correto.

E a terceira: as credenciais que sumiram do compose mataram os três testes de concorrência da fase anterior, e ninguém notou porque a suíte de integração não chegou a ser executada depois da mudança. **A rede de testes só protege se rodar.**

> [`10-transacoes-mongo.md`](../02-persistencia/10-transacoes-mongo.md) · [`01-ambiente-local.md`](../04-infraestrutura/01-ambiente-local.md) · [`01-stubs-contract-tests.md`](../03-testes-integracao/01-stubs-contract-tests.md)

---

## Fase 15 — Cache com Redis, dos dois lados (ago/2026)

Até aqui o catálogo respondia sempre indo ao Mongo. Esta fase põe cache — e o que a torna interessante é que ele entrou nos **dois lados da mesma chamada**: o `product-catalog` cacheia as próprias respostas, e o `ordering` cacheia o que recebe do `product-catalog`. Somando os cabeçalhos HTTP, o mesmo produto passa a existir em quatro lugares.

| Marco | O que se aprende |
|---|---|
| `@Cacheable` × `@CachePut` | Cache-aside popula na leitura; write-through popula na escrita |
| `create` devolvendo `ProductDetailOutput` | `@CachePut` cacheia o **retorno** — uma decisão de cache mudou a assinatura de um método |
| `@Cacheable` na interface do `@HttpExchange` | O proxy do cache envelopa o proxy HTTP: dá para cachear uma chamada de rede sem tocar em quem a faz |
| Client-side sem `@CacheEvict` | Quem cacheia dado dos outros não fica sabendo quando ele muda — sobra o TTL, e não por escolha |
| `ETag` derivado do `@Version` | O validador certo já existia no documento; hash do corpo daria o mesmo por mais trabalho |
| `checkNotModified` → `304` | Resposta sem corpo, e a consulta ao banco nem acontece |
| `isCacheable()` só no filtro default | Cachear filtro livre é armadilha de cardinalidade: chaves demais, reuso nenhum |
| `implements Serializable` transitivo | O serializador default é o do Java, não JSON — e a exigência contamina todos os campos |
| `CacheErrorHandler` fail-open | Cache fora do ar tem que significar "vou à origem", não "desisti" |
| `--requirepass ${REDIS_PASSWORD}` vazio | `${VAR}` no compose vem do `.env`, nunca do `environment:` do próprio serviço |
| `--appendonly no` + `allkeys-lru` | É cache, não banco: perder tudo custa misses, não dado |

**A lição da fase:** cache mal configurado **não quebra nada**. O Redis subiu sem senha, as duas aplicações mandavam senha, a conexão falhava, o `CacheErrorHandler` engolia — e tudo respondia certo, o tempo todo, indo ao banco. O `DBSIZE` ficou em zero por horas sem um alerta. É o oposto de um banco mal configurado, que falha alto e imediatamente. **A evidência de que um cache funciona não é o serviço responder; é haver chave nele.**

A segunda lição é sobre a soma das camadas. Cada TTL parece uma decisão local — um minuto aqui, cinco ali —, mas o dado que chega ao usuário tem a idade **somada**: Redis do catálogo, mais Redis do ordering, mais o `max-age` do navegador. Quem configura uma camada sem olhar as outras acha que está entregando frescor de um minuto e está entregando o de sete.

E a terceira, que veio de graça: `restock` e `withdraw` não carregam nem salvam o produto — ajustam o estoque direto no banco. Nada neles *parece* mexer no agregado, e por isso foram os últimos a receber `@CacheEvict`. **O método que muda estado sem tocar no objeto é o que mais facilmente esquece o cache.**

> [`05-cache.md`](../01-arquitetura-design/05-cache.md) · [`05-redis.md`](../04-infraestrutura/05-redis.md)

---

## Fase 16 — Resiliência entre serviços (ago/2026)

Até aqui as chamadas entre serviços eram otimistas: nenhuma tinha timeout, e uma dependência lenta prendia a thread até desistir — o que nunca acontecia. Esta fase coloca as cinco proteções clássicas. O que a torna rica é que **o `ordering` e o `billing` chegaram a decisões opostas** com a mesma biblioteca, na mesma leva.

| Marco | O que se aprende |
|---|---|
| Timeout no `RestClient` | É o padrão que **habilita** os outros: sem ele o circuito nunca abre, porque só reage a falhas que terminaram |
| `RetryPolicy.includes(...)` | Retentar 4xx é desperdício garantido; a lista do que repetir é decisão de negócio |
| Backoff exponencial | Retentar imediatamente soma carga a quem já está mal |
| `@ConcurrencyLimit` | Bulkhead **bloqueante**: a thread excedente espera, não falha rápido |
| Circuito **programático**, sem anotação | E sem limiar de falhas: **uma** exceção leva CLOSED → OPEN |
| Fallback no frete, nenhum no produto | A pergunta não é "dá para ter fallback", é "existe resposta aproximada **aceitável**" |
| `fastpayCB` × `fastpayWriteCB` | Dois circuitos para o **mesmo host**, separados por idempotência |
| `maxRetries(0)` no `capture` | Timeout num POST de cobrança não cancela nada do outro lado — repetir é cobrança dupla |
| `InvoicePaymentTransactions` | Chamada HTTP fora de transação: nenhum breaker corrige pool de conexões esgotado |
| Clients movidos para `adapters/out` | O doc de hexagonal sempre descreveu assim; agora o código concorda |
| `fault: EMPTY_RESPONSE` no WireMock | Caos no stub, não no controller — o stub roda em CI |

**A lição da fase:** os cinco padrões não são cinco escolhas independentes — eles se aninham, e a ordem é o que os torna úteis. Timeout por dentro de retry, retry por dentro do circuito, circuito por dentro do bulkhead. Cada um sozinho protege pouco: **timeout sem circuito faz o serviço morrer devagar em vez de rápido; circuito sem timeout nunca abre.**

A segunda lição é a assimetria dos dois clients. O mesmo desenvolvedor, na mesma tarde, deu fallback ao frete e negou ao produto — e estava certo nas duas vezes. Frete estimado por baixo custa margem; preço de produto inventado custa a venda e a confiança. **A pergunta que decide um fallback é do negócio, não da engenharia** — e o custo de acertar essa pergunta é que o sistema passa a mentir em silêncio quando a resposta é "sim".

E a terceira, que veio de graça e é a mais transferível: a mudança mais importante do `billing` **não é nenhum dos cinco padrões**. É ter tirado a chamada HTTP de dentro da transação. Nenhum circuit breaker corrige um pool de conexões esgotado, porque quando a chamada chega ao breaker o recurso já foi tomado acima dele. **Resiliência não é uma camada que se adiciona por cima — é uma propriedade de como recursos escassos são adquiridos.**

> [`06-resiliencia.md`](../01-arquitetura-design/06-resiliencia.md) · [`06-resiliencia-config.md`](../04-infraestrutura/06-resiliencia-config.md)

---

## Fase 17 — Health check, readiness e degradação (ago/2026)

A Fase 16 protegeu as chamadas e deixou uma pendência: **ninguém sabia se um circuito tinha aberto** — o estado só existia em `log.info`. Esta fase expõe isso, e no caminho descobre que a pergunta "o serviço está bem?" é mal formulada.

| Marco | O que se aprende |
|---|---|
| Liveness × readiness | Reiniciar não conserta dependência externa; tirar de rotação, sim |
| Status `DEGRADED` inventado | `Status` não é enum — qualquer string vira status, e o `status.order` é que lhe dá significado |
| `readiness` só com o banco | Cache e circuito fora **não** tiram a instância de rotação; foi verificado |
| Indicador nativo do Redis desligado | Ele reportaria `DOWN`; para cache isso é grave demais |
| `@Component("cache")` | O nome do bean é o nome no endpoint — renomear a classe muda o contrato |
| `discovery.client.health-indicator: false` | Uma dependência transitiva registrava um indicador `UNKNOWN` eterno que envenenava o agregado. 🔄 Desde a Fase 33 há Eureka de verdade — a linha passou a esconder sinal ([detalhes](../04-infraestrutura/09-service-discovery.md)) |
| `DEGRADED` devolvendo **HTTP 200** | Só `DOWN` e `OUT_OF_SERVICE` viram 503 — para um probe, degradado e saudável são iguais |
| Dockerfile do `product-catalog` | O último serviço sem imagem passou a ter uma, e entrou no compose |

**A lição da fase:** o vocabulário de estados é uma decisão de arquitetura, não de configuração. `UP` e `DOWN` só têm dois valores porque a maioria dos sistemas nunca precisou de um terceiro — e o terceiro é justamente o caso mais comum em microsserviços: **uma dependência caiu e o serviço continua útil**. Inventar `DEGRADED` foi barato; o difícil foi decidir o que entra no `readiness`, porque essa lista é a definição operacional de "essencial".

A segunda lição veio da verificação, e é sobre confiança. Os dois indicadores foram escritos no mesmo dia, com a mesma estrutura, e **um funciona e o outro não**. O de circuitos reporta o estado real — provado abrindo um circuito e vendo o endpoint virar `DEGRADED`. O de cache reporta `UP` **sem abrir conexão com o Redis** — provado por `CLIENT LIST` e por contagem de comandos no servidor. Os dois parecem igualmente corretos lendo o código. **Health check é a única categoria de código em que "parece certo" não vale nada: ele existe justamente para ser acreditado.**

E a terceira: `DEGRADED` devolve 200. O status foi criado, ordenado e reportado com esmero — e, para qualquer probe que olhe o código HTTP, ele não existe. **Boa parte do trabalho de observabilidade se perde no último centímetro**, entre o que o sistema sabe e o que ele consegue contar a quem pergunta.

> [`07-health-checks.md`](../04-infraestrutura/07-health-checks.md)

---

## Fase 18 — Teste de carga e o teto de threads (ago/2026)

Dezessete fases mediram **correção**. Esta é a primeira a medir **capacidade** — e a primeira em que a medição contrariou a expectativa três vezes seguidas.

| Marco | O que se aprende |
|---|---|
| k6 com cenários e executores | VU é **concorrência**, arrival rate é **taxa**. Só o segundo mede capacidade |
| `sleep()` em `constant-arrival-rate` | Não segura nada — só multiplica a demanda de VUs e faz o k6 descartar iterações em silêncio |
| `check()` × threshold | `check` só conta; **só threshold reprova**. O teste de compra passava com a API errando 100% |
| Thresholds por `{scenario:...}` | Sem o filtro, o smoke de 1 VU dilui o percentil do teste de carga |
| Perfil `volume` sem threshold | Num teste que existe para achar o ponto de quebra, um limite de latência não mede nada |
| **OOM antes do gargalo de thread** | Com 256M o container morria (exit 137) por volta de 1600 req/s |
| Lei de Little, medida | 10 threads ÷ 8,6ms ≈ **1156 req/s** — foi exatamente a vazão observada |
| **Threads virtuais pioraram 9×** | 1156 → 127 req/s, e o serviço travou de vez |
| `server.tomcat.threads.max` ignorado | Ligar threads virtuais faz a linha virar letra morta, sem aviso nenhum |

**A lição da fase:** o pool de threads era o único **controle de admissão** do sistema. Enquanto ele existia, o excesso de carga esperava *fora* da aplicação, na fila do TCP — e a saturação era bem-comportada: `p(95)` de 2,44s e **zero erros**. Threads virtuais removeram esse teto, milhares de requisições entraram de uma vez, e cada uma passou a segurar uma conexão do Hikari enquanto bloqueava num `@ConcurrencyLimit(10)` que não rejeita ninguém. A fila mudou de lugar — de barata para cara.

**Threads virtuais não deixam nada mais rápido. Elas deixam mais coisas esperarem ao mesmo tempo.** Se o que está adiante tem capacidade 10, deixar 5.000 requisições chegarem lá não é ganho, é dano.

A segunda lição é sobre o sistema, não sobre a tecnologia: havia **quatro limitadores de valor 10** — threads do Tomcat, pool do Hikari (default, nunca declarado), e os dois bulkheads da Fase 16 — configurados em três fases diferentes, por três motivos diferentes, sem que ninguém tivesse olhado os quatro juntos. Os bulkheads eram **código morto** enquanto o Tomcat tinha 10 threads: não existiam 11 threads para limitar. A primeira vez que dispararam, derrubaram o serviço.

A terceira fecha o ciclo com a fase anterior: o serviço travado continuava `Up` para o Docker, e o `/actuator/health` **também não respondia** — ele depende das mesmas threads. Um health check que compartilha o pool da aplicação não consegue reportar a exaustão desse pool. **Quando a resposta mais importa, ela não chega.**

> [`04-testes-de-carga-k6.md`](../03-testes-integracao/04-testes-de-carga-k6.md) · [`08-threads-e-concorrencia.md`](../04-infraestrutura/08-threads-e-concorrencia.md)

---

## Fase 19 — Imagens em S3 com URL pré-assinada (ago/2026)

O catálogo ganhou imagens. A decisão que organiza tudo é uma só, e é a resposta direta ao que a Fase 18 mediu: **nenhum byte passa pelo backend**.

| Marco | O que se aprende |
|---|---|
| Upload em duas fases | O serviço **autoriza**; o cliente envia direto ao S3. O `remoteFileName` é o que amarra as duas pontas |
| URL pré-assinada | Amarra método, bucket, chave, content-type e prazo — **e nada além disso** |
| `fileExists` antes de anexar | Como o arquivo não passou por aqui, o catálogo precisa **perguntar** se ele chegou |
| Nome do cliente descartado | O objeto vira um UUID: resolve colisão, *path traversal* e vazamento pelo nome |
| Porta em `application/`, adapters em `infrastructure/` | E `@ConditionalOnProperty` como **requisito de inicialização**, não estilo: duas `@Component` na mesma interface e o Spring não sobe |
| `mainImage` como invariante | A primeira imagem vira principal sozinha; remover a principal promove outra |
| URL de leitura derivada, não persistida | Endereço não é identidade — trocar de bucket vira configuração, não migração |
| LocalStack com `ready.d` | Bucket, CORS e massa carregados sozinhos no `docker compose up` |
| **O tamanho declarado não é imposto** | 391 KB entregues sob autorização de 100 bytes, aceitos sem reclamação |

**A lição da fase:** a arquitetura está declarada na assinatura da porta. `StorageProvider` não tem um único método que receba ou devolva bytes — e é isso, não um comentário, que impede alguém de "só passar o arquivo pelo controller" seis meses depois. **Quando a decisão importante cabe no tipo, ela para de depender de disciplina.**

A segunda lição é sobre o que se perde junto. Sem ver os bytes, o serviço **não pode** validar conteúdo: a checagem de tipo é por extensão do nome, e um executável renomeado para `.png` passa. Não é descuido — é o preço, e ele precisa estar escrito ao lado do benefício.

A terceira é a que só apareceu medindo: a URL assinada **carrega o nome do host** e vai para o navegador. `algashop-localstack` é nome de container, e a máquina de quem desenvolve não resolve — daí três linhas no arquivo `hosts`. É a consequência literal de tirar o backend do caminho: **o cliente precisa alcançar o mesmo endereço que o servidor usou para assinar.**

E uma quarta, de contabilidade: trazer o `mainImage` para a listagem custou o `$project` do pipeline. O documento inteiro voltou a trafegar do Mongo, e o `shortDescription` mudou de 50 para 15 caracteres **sem que nenhum contrato ou teste notasse** — o mesmo tipo de mudança silenciosa que já tinha feito o `score` sumir na Fase 15.

> [`11-armazenamento-de-arquivos.md`](../02-persistencia/11-armazenamento-de-arquivos.md)

---

## Fase 20 — Identidade, OAuth 2.1 e o Authorization Server (ago/2026)

Dezenove fases construíram um sistema que **não sabe quem está do outro lado**. Nasce o sexto repositório — e ele é quase só configuração: uma dependência, uma classe vazia e dois clientes em YAML.

| Marco | O que se aprende |
|---|---|
| Senha × certificado × token | Três credenciais, três respostas para "quem valida, quanto dura, e o que acontece se vazar" |
| Autenticar × autorizar | "Quem é você" e "o que você pode" são perguntas diferentes, e terceirizar a segunda quase nunca é certo |
| Os quatro papéis do OAuth 2 | E que *client* não é "o app do usuário" — é **quem pede o token** |
| Emitir × verificar | Quem valida **nunca vê a senha**: o segredo mora num lugar só |
| `client_credentials` primeiro | Sem usuário no fluxo, é o grant que ensina o vocabulário inteiro sem o ruído do redirecionamento |
| Escopo é **teto**, não papel | Limita o que o token pode; não substitui a regra de negócio, que decide depois |
| **Opaco × JWT** | Opaco é referência (valida por introspecção, revoga na hora); JWT é auto-contido (valida local, **não revoga**) |
| TTL de 5m no JWT | Não é arbitrário: sem revogação, **o tempo de vida é a janela de exposição** |
| `/oauth2/jwks` e o `kid` | Publicar a chave pública é o que torna a rotação possível sem deploy coordenado |
| OAuth 2.1 | As mudanças quase todas **retiram** opções — `implicit` e `password` foram removidos |

**A lição da fase:** a mesma propriedade aparece três vezes com nomes diferentes. No certificado, no JWT e no desenho todo do OAuth, **quem valida nunca precisa do segredo**. É isso que permite ter cinco serviços verificando credenciais sem que nenhum deles guarde uma — e é a razão de emitir e verificar serem papéis separados, não uma escolha de arquitetura entre outras.

A segunda lição é o formato do token, que parece detalhe e decide o resto. JWT compra independência (o resource server valida sozinho, e continua funcionando com o emissor fora do ar) e **paga em revogação** — um token vazado vale até expirar. Opaco compra controle e paga uma ida à rede por requisição. Os dois clientes registrados existem para tornar essa troca visível, e os TTLs de 15m e 5m são a consequência aritmética dela.

E a terceira, que precisa ser dita com clareza: **isto ainda não protege nada.** Emitir token não protege recurso enquanto ninguém exigir o token, e nenhum serviço tem uma linha de configuração de resource server. A ordem está certa — não dá para verificar o que não existe —, mas o ciclo está aberto.

O `product-catalog` já ganhou a **dependência** de resource server, sem configuração, e isso bastou para derrubar 4 testes com `401`. Vale como quarta lição: **o starter de segurança tranca a aplicação inteira só por estar no classpath.** É o único starter que faz algo drástico sem ser configurado — e é proposital, porque falhar fechado é a escolha certa quando o assunto é segurança.

> [`01-fundamentos-identidade-oauth2.md`](../05-seguranca/01-fundamentos-identidade-oauth2.md) · [`02-authorization-server.md`](../05-seguranca/02-authorization-server.md)

---

## Fase 21 — Resource servers, escopos e a matriz de autorização (ago/2026)

A fase anterior terminou com "isto ainda não protege nada". Esta constrói **quem verifica** — e mostra que fechar metade de um ciclo pode ser pior que não ter começado.

| Marco | O que se aprende |
|---|---|
| `issuer-uri` nos três serviços | Uma linha configura tudo: dela o Spring descobre o `jwks_uri` pelo `.well-known` |
| O issuer fixado dos **dois** lados | Ele viaja no claim `iss` e quem valida **compara** — é o que barra token de outro emissor |
| `@EnableMethodSecurity` | Sem ele as anotações ficam decorativas: compila, sobe, e **toda rota fica aberta** |
| CSRF desligado — e por que está certo | O ataque depende de credencial que o **navegador envia sozinho**; um header `Authorization` não é |
| `permitAll` de caminho literal | `/actuator/health` não cobre `/readiness` — o probe levava **401** e a instância nunca entrava em rotação |
| **`@Valid` roda antes do `@PreAuthorize`** | Corpo inválido responde **400 antes de 403**: a autorização é a última camada, não a primeira |
| `SCOPE_` e a meta-anotação | O prefixo vem do `JwtGrantedAuthoritiesConverter`; e um typo na string **nega para sempre**, em silêncio |
| `products:stock:write` separado | Quem integra estoque não ganha de brinde o direito de reescrever preço |
| A matriz como teste | 43 rotas × 3 casos = **142 testes**, contra 2 que existiam antes |
| **O `ordering` chama o catálogo sem token** | E o 401 vira `Optional.empty()` → `ProductNotFound` → **422** |

**A lição da fase** é sobre ordem, e é desconfortável: **um ciclo de segurança fechado pela metade é pior que um ciclo aberto**. Antes, o catálogo não exigia token e tudo funcionava, inseguro e honesto. Agora ele exige, o `ordering` não manda, e o erro resultante — 422, "produto não encontrado" — aponta para o lugar errado. Segurança introduzida sem a ponta correspondente não deixa o sistema meio protegido: deixa o sistema quebrado com um sintoma enganoso.

A segunda lição é sobre **onde a decisão de autorização mora**. Ela parece vir primeiro e vem por último: filtro (401) → validação do corpo (400) → `@PreAuthorize` (403). Descobrir isso não foi leitura de documentação — foi a matriz falhando em 6 de 18 casos e obrigando a entender por quê.

E a terceira é o velho tema deste caderno em roupa nova: `hasAuthority('SCOPE_orders:raed')` **compila**. A segurança de um sistema inteiro apoiada numa string sem verificação de tipo é o mesmo problema do nome de cache da Fase 15 e do `project(Class)` errado da Fase 12 — **o que não é verificado em compilação precisa ser verificado por teste, ou não é verificado.**

> [`03-resource-server-e-escopos.md`](../05-seguranca/03-resource-server-e-escopos.md)

---

## Fase 22 — O `ordering` como OAuth2 client (ago/2026)

A fase anterior deixou o ciclo fechado pela metade, e um sintoma enganoso: 422 "produto não encontrado" onde a causa era 401. Esta fecha a outra ponta — e desfaz um acoplamento que tinha entrado junto.

| Marco | O que se aprende |
|---|---|
| Papel duplo | Ser resource server **não** torna um serviço capaz de chamar outro serviço protegido — são configurações independentes |
| As três peças | O `registration` diz **como**, o manager **executa**, o interceptor **anexa**. Sem a terceira, tudo parece configurado e nenhuma chamada leva header |
| `AuthorizedClientService...` × `Default...` | O segundo espera uma requisição HTTP em curso; máquina-para-máquina precisa funcionar em job e pool assíncrono |
| **Principal sintético** | O cache indexa por `(registrationId, principal)`; o principal padrão é o **usuário da requisição**, e cachear token de máquina por usuário fragmenta o cache |
| **`token-uri` × `issuer-uri`** | `issuer-uri` no lado *client* faz descoberta na **subida do contexto** — e acopla a inicialização ao authorization server |
| Uma fonte para o endereço | Os dois papéis interpolam do mesmo valor: divergir faz o serviço recusar o token que ele mesmo pediu |
| `catch` estreitado para `NotFound` | 401 e 403 deixaram de virar "produto não encontrado": agora são **502** |
| `unless = "#result == null"` | O Spring desembrulha o `Optional` antes do cache — o `unless` vê o valor, não o container |

**A lição da fase** é sobre acoplamento invisível: a configuração que parecia mais conveniente — `issuer-uri`, que descobre tudo sozinho — era a que amarrava a **subida** de um serviço à disponibilidade de outro. E o sintoma não dizia isso: dava um serviço que "não inicia", sem menção a segurança. **Conveniência de configuração e independência de deploy costumam estar em lados opostos**, e o lado certo depende do que se paga quando o outro serviço cai.

A segunda é sobre identidade em cache. O `principalResolver` só nomeia o dono da entrada de cache — misturá-lo com a autenticação da requisição faz um token **que não pertence a ninguém** ser guardado como se pertencesse a alguém, e o custo aparece como carga extra no authorization server, não como erro.

E a terceira já é um padrão, terceira vez seguida: **toda propriedade obrigatória acrescentada ao `development-env` quebra a suíte**, porque `src/test/resources` é uma árvore separada. Fase 19, Fase 21, Fase 22 — e o sintoma nunca aponta para a causa: o erro fala de um bean que falta, não de uma linha de YAML que ninguém copiou.

> [`04-oauth2-client-e-token.md`](../05-seguranca/04-oauth2-client-e-token.md)

---

## Fase 23 — Authorization code, consentimento e o estado que sobrou (ago/2026)

Todo o OAuth anterior foi **sem usuário**. Esta fase traz a pessoa para dentro do fluxo — e, com ela, a primeira coisa neste servidor que não pode sumir num restart.

| Marco | O que se aprende |
|---|---|
| `authorization_code` | `client_credentials` responde "este **serviço** pode"; só este responde "esta **pessoa** autorizou" |
| Por que existe um *código* no meio | O que volta no redirect viaja pela URL — histórico, `Referer`, log de proxy. Token ali estaria exposto; código sozinho não vale nada |
| O `state` | Vai e volta idêntico: é o que permite ao cliente recusar um retorno que ele não começou |
| Consentimento ≠ autenticação | Login pergunta *quem é você*; consentimento pergunta *o que eu deixo este app fazer por mim* |
| Escopo concedido × pedido | Pedi dois, consenti um, e o token saiu com **um** — o escopo é a interseção |
| Consentimento acumulativo | Uma linha por `(cliente, pessoa)`; escopo já consentido **não pergunta de novo** |
| **`reuse-refresh-token` no singular** | Propriedade ignorada em silêncio, default = reusar: **a rotação estava desligada** |
| O servidor ganhou banco | Não por escala — por consentimento: decisão de usuário que some no deploy nunca foi decisão |
| O schema vem da biblioteca | A migration não versiona a **nossa** modelagem; versiona a do Spring Authorization Server |

**A lição da fase** é a mais repetida deste caderno, com roupa nova: **a configuração afirmava uma propriedade de segurança que o sistema não tinha.** `reuse-refresh-token` (singular) é desconhecido para o Spring, propriedade desconhecida não gera erro, e o default é *reusar*. O fluxo funcionava, o comentário no YAML dizia "sempre revoga um refresh token antigo", e reusar um refresh rotacionado devolvia **200**. Uma letra depois — o plural —, o mesmo teste devolve `400 invalid_grant`.

É o mesmo mecanismo do nome de cache da Fase 15, do `project(Class)` da Fase 12 e do `hasAuthority('SCOPE_...')` da Fase 21. **O que não é verificado em compilação precisa ser verificado por comportamento** — e configuração *nunca* é verificada em compilação.

A segunda lição é sobre o que obriga um sistema a ter estado. Não foi volume nem performance: foi o fato de que **consentimento é uma decisão de uma pessoa**, e uma decisão que o deploy apaga não é uma decisão. Token em memória era aceitável enquanto ninguém precisava lembrar de nada.

E a terceira veio de um erro cometido ao documentar: **não se edita migration já aplicada.** Acrescentar um comentário no topo do `.sql` mudou o checksum e o Flyway recusou subir. O comentário virou documentação — que é onde ele deveria estar desde o começo.

> [`05-authorization-code-e-consentimento.md`](../05-seguranca/05-authorization-code-e-consentimento.md)

---

## Fase 24 — OpenID Connect: identidade, sessão e logout (ago/2026)

A fase anterior soube **o que a pessoa autorizou**. Esta sabe **quem ela é** — e descobre que identidade traz estado junto.

| Marco | O que se aprende |
|---|---|
| OIDC sobre OAuth2 | Access token responde *"pode fazer isto"*; ID token responde *"é esta pessoa"*. Públicos diferentes |
| O erro clássico | Mandar ID token para a API. Ele identifica, não autoriza |
| `openid` não vai ao consentimento | Consentimento é sobre **permissão em recurso**; pedir identidade não é |
| Usuário no banco | `auth_user`, `UserDetailsService`, e o fim do usuário em memória |
| `{noop}` e `{bcrypt}` juntos | O **prefixo** é o que permite migrar de algoritmo sem invalidar senha |
| Duas filter chains | A do protocolo antes da do `formLogin`; e o entry point escolhido por **negociação de conteúdo** |
| `sub` vira UUID | Identificador estável atravessa a fronteira — e é **mudança de contrato** |
| Logout revoga autorizações | O padrão encerra a **sessão**; revogar token é decisão da aplicação |
| **Logout não invalida JWT emitido** | `/userinfo` recusa, refresh recusa — e o resource server aceita até o `exp` |
| Sessão em banco | Sem ela, deploy desloga todo mundo e a segunda instância não reconhece ninguém |

**A lição da fase** é sobre onde a revogação chega: o logout apagou as autorizações, `/userinfo` passou a responder **401** e o refresh **400** — e o mesmo access token continuou sendo aceito por qualquer resource server, porque ele valida **localmente** pela assinatura e não pergunta nada a ninguém. **Os 5 minutos de TTL *são* a janela de logout incompleto.** É o preço do JWT, escolhido lá na Fase 20, chegando à conta.

A segunda é sobre um rename. `PersistenceConfig` virou `OAuth2PersistenceConfig`, mudou de pacote e **perdeu o `@Configuration`**. Sozinho, isso teria desfeito a Fase 23 em silêncio — tokens e consentimentos de volta à memória, sem erro, com o sintoma aparecendo semanas depois. O que salvou foi o código novo **injetar** `OAuth2AuthorizationService`: a dependência explícita transformou uma regressão invisível numa falha de inicialização. **Depender de um bean por injeção falha alto; depender dele por efeito colateral falha baixo.**

E a terceira, terceira vez seguida: `spring.session.timeout: 30m` está **inerte**, porque `@EnableJdbcHttpSession` faz a auto-configuração recuar. Os dois valores coincidem, então nada quebra — que é exatamente o que torna esse tipo de erro difícil de encontrar.

> [`07-openid-connect-e-sessao.md`](../05-seguranca/07-openid-connect-e-sessao.md)

---

## Fase 25 — Gestão de usuários, `/me` e auditoria com identidade real (ago/2026)

A Fase 24 pôs o UUID do usuário no `sub` do token. Esta **usa** esse `sub` — e ao usá-lo fecha a pendência mais antiga do caderno, aberta na Fase 8.

| Marco | O que se aprende |
|---|---|
| API de usuários no authorization server | O serviço de protocolo ganhou domínio próprio: listar, criar, atualizar, anonimizar |
| `SecurityCheckApplicationService` | A aplicação pergunta "quem está chamando?"; só a infraestrutura sabe que existe JWT |
| Auditoria com autor real | `created_by_user_id` = `sub` do token. **Dezessete fases depois** |
| `Optional.empty()` para máquina | "Criado por ninguém" é mais honesto que "criado por um UUID aleatório" |
| `/me` | O id que o **cliente não escolhe** elimina a classe de bug que `/{userId}` obriga a proteger |
| Máquina em `/me` → **403** | Não é falta de permissão, é ausência de sujeito |
| `@PreAuthorize("@securityCheck…")` | O SpEL resolve **bean por nome**, em runtime. Renomear quebra sem erro de compilação |
| `DELETE` anonimiza | A linha sobrevive porque o id dela pode estar gravado como autor em outros serviços |
| `aud` × `sub` como heurística | Distingue máquina de pessoa por **coincidência estrutural**, não por afirmação |

**A lição da fase** veio de três bugs encadeados que só um deles se via. `getAudience()` devolve `null` quando o token não traz `aud` — e como o `AuditorAware` consulta a segurança **antes de cada persistência**, o NPE derrubava todo `POST`/`PUT`/`DELETE` de todos os serviços. Atrás dele, um `catch (IllegalAccessError)` protegendo um `UUID.fromString` que lança `IllegalArgumentException`: código morto, escrito com a melhor das intenções, esperando o dia em que o bug da frente fosse corrigido. E os dois estavam nas **quatro** cópias idênticas do arquivo — a duplicação entre serviços cobrando quatro edições para um conserto.

A quarta, no authorization server, é a mesma família do rename da Fase 24: `TestSecurityConfig` declarava exatamente o bean que faltava, estava versionado, compilava — e **ninguém o importava**. `@TestConfiguration` não entra por component scan.

E a terceira asserção que envelheceu: `assertThat(createdByUserId).isNotNull()` passava **sempre** enquanto o autor era `UUID.randomUUID()`. Nunca teve chance de falhar, e por isso nunca provou nada. No `ordering` ela foi **fortalecida** para `isEqualTo(TEST_USER_ID)` — com `isNotNull()` o teste passaria igual se a auditoria regredisse ao UUID aleatório.

> [`08-gestao-de-usuarios-e-auditoria.md`](../05-seguranca/08-gestao-de-usuarios-e-auditoria.md)

---

## Fase 26 — PKCE, clientes públicos e silent refresh (ago/2026)

Todos os clientes até aqui guardavam um segredo. Esta fase acrescenta o primeiro que **não pode guardar nada** — uma SPA — e descobre quanta coisa isso arrasta junto.

| Marco | O que se aprende |
|---|---|
| O problema do cliente público | Segredo embutido em bundle JavaScript está a um *view-source* de distância. Não é segredo, é string |
| PKCE | Em vez de segredo permanente, um **descartável por requisição**: `S256(verifier)` vai no `/authorize`, o verifier vai no `/token` |
| O que ele protege | **Continuidade**, não identidade: quem pediu o código é quem o troca. Não substitui redirect URI registrada |
| `plain` anula o mecanismo | Se o challenge é o próprio verifier, interceptar o `/authorize` entrega tudo |
| Sem `code_verifier` → **`invalid_client`** | Não `invalid_grant`. Para cliente público, o verifier **é** a autenticação |
| Sem `refresh_token` no admin | Credencial longa no navegador reproduz o problema do segredo — daí o silent refresh |
| `prompt=none` + iframe | Renova o token pela **sessão**, sem tela. O access token curto é projeção da sessão |
| O domínio comum não é cosmético | Cookie com `Domain=algashop.local` é o que faz `auth.` e `admin.` compartilharem sessão |
| same-**site** ≠ same-**origin** | O iframe é cross-origin (precisa de CORS) e same-site (o `SameSite=Lax` deixa passar) |
| CORS ≠ `frame-ancestors` | Uma deixa a SPA **chamar**; a outra deixa o AS ser **embutido**. Confundir é o erro clássico |

**A lição da fase** veio de tentar quebrar o PKCE, que é o único jeito de prová-lo. Verifier errado devolve `invalid_grant`, como esperado. Mas **omitir o verifier devolve `invalid_client`** — e esse erro diz, com precisão, o que o PKCE é: para um cliente sem segredo, o verifier ocupa exatamente o lugar que o `client_secret` ocuparia. O servidor não reclama de um parâmetro faltando; reclama de que o cliente não se identificou.

A segunda veio do `prompt=none`. Sem sessão, a spec do OIDC manda devolver `login_required` para a `redirect_uri`. O que acontece é um **302 para `/login`**: o `/oauth2/authorize` exige autenticação na filter chain, o `ExceptionTranslationFilter` intercepta, e o endpoint onde o `prompt=none` seria lido nunca é alcançado. Mesma lição de ordem de camadas da Fase 21 — **a camada de fora decide primeiro, e não conhece as regras da de dentro** — com o agravante de que, dentro de um iframe escondido, o sintoma é silêncio.

E a terceira, pela quarta vez: propriedade obrigatória nova no `development-env` derruba o perfil de teste (Fases 19, 21, 22, 26). Desta vez, porém, a mensagem apontou **exatamente** para a causa (`BindValidationException ... algashop.security.cors: must not be null`), em vez de aparecer quatro beans adiante como na fase anterior. `@ConfigurationProperties` + `@Validated` falha cedo e no lugar certo — e foi por isso que a correção declarou os valores no `test-env` em vez de dar defaults à classe: o default faria o servidor subir sem CSP em silêncio.

> [`10-pkce-e-clientes-publicos.md`](../05-seguranca/10-pkce-e-clientes-publicos.md)

---

## Fase 27 — RBAC: papéis, permissões e o filtro que roda antes do código (ago/2026)

A autorização respondia uma pergunta só — *este token tem o escopo?*. Esta fase acrescenta a segunda — *quem é esta pessoa?* — e descobre que a resposta muda **onde** a autorização acontece.

| Marco | O que se aprende |
|---|---|
| Escopo × papel | Escopo é teto do **client**; papel é quem é a **pessoa**. Nenhum substitui o outro |
| `role` no access token | Só em fluxo com pessoa; `client_credentials` não tem papel — e isso vira regra |
| `ROLE_` como prefixo | `hasRole('X')` monta `"ROLE_X"` sozinho. Gravar `"X"` falha em silêncio |
| Autorização como **critério de emissão** | O `/oauth2/authorize` recusa antes de existir código — e token assinado não se revoga |
| Duas tabelas de política | `allowed` responde "pode abrir?"; `scope` responde "pode levar o quê?" |
| Ausência de linha = negado | Client novo não fica disponível para ninguém até alguém decidir |
| `andThen`, não substituir | `setAuthenticationValidator()` **troca** o validador padrão — encadear preserva a checagem de redirect URI |
| Máquina como permissão | Quem cadastra cliente é a loja, não o back-office. `isMachineAuthenticated()` vira requisito |
| Filtrar × negar | Listagem se filtra (200 com menos dados); recurso único se nega (403) |
| O id que atravessa serviços | `auth_user.id` = `customer.id` = `invoice.customer_id` — sem isso, "só o dono" é decorativo |

**A lição da fase** veio de um buraco que nenhum teste pegava. O `CUSTOMER` estava listado como permitido no client da loja e **sem uma única linha** de escopo — "pode entrar e não pode fazer nada". Todo pedido dele voltava `invalid_scope`, um erro que aponta para a requisição e não para a configuração que falta. Cada tabela, isolada, estava correta; o defeito só existe na relação entre as duas. **Política espalhada em duas tabelas precisa de uma verificação que olhe as duas juntas.**

A segunda é sobre quem verifica o quê. Renomear `canAccessOwnProfile()` para `isCustomer()` quebrou a compilação na hora, no lugar certo — e foi ótimo. Mudanças equivalentes feitas por string (nome de bean em SpEL, escopo em `hasAuthority`) passam pela compilação e negam todo mundo em runtime. **A diferença não é de risco intrínseco, é de quem verifica.**

E a terceira, repetindo uma lição já documentada: comentar `V5` e `V6` — migrations já aplicadas — derrubou o servidor com `FlywayValidateException`. Migration aplicada não se edita, nem para acrescentar comentário.

> [`11-rbac-e-controle-de-acesso.md`](../05-seguranca/11-rbac-e-controle-de-acesso.md)

---

## Fase 28 — As telas do authorization server (ago/2026)

A tela de login era a do Spring Security: cinza, sem marca, e denunciando qual biblioteca guarda as senhas. Esta fase põe páginas próprias — e o assunto acaba não sendo HTML, e sim **onde a apresentação encosta na segurança**.

| Marco | O que se aprende |
|---|---|
| O contrato invisível do `formLogin` | `username`, `password`, `POST /login`, `_csrf` — quatro strings que sustentam a autenticação, e nenhuma verificada em compilação |
| O `_csrf` que ninguém escreve | O Thymeleaf o injeta em formulários com `th:action`. Trocar por `action` devolve **403** em todo login |
| `loginPage()` liga duas coisas | Onde renderizar **e** para onde mandar quem não tem sessão — por isso a rota precisa de `permitAll`, sob pena de loop |
| Estático também é rota | CSS fora do `permitAll` (ou fora do commit) = página sem estilo, e **nada reclama** |
| `defaultSuccessUrl` × `SavedRequest` | O destino após o login depende de **como** você chegou nele — e é isso que faz o fluxo OAuth2 funcionar |
| Consentimento próprio | `consentPage()`, escopo virando frase, e o `state` interno que não é o do client |
| Logout em duas etapas | `GET` confirma, `POST` executa — porque logout por GET é CSRF |

**A lição da fase** apareceu ao testar a própria suíte nova. Quebrando `name="username"` no template, exatamente um teste ficou vermelho — o que lê o HTML. E o teste que faz **login de verdade continuou verde**, porque o `formLogin()` do `spring-security-test` monta o POST sozinho e nunca lê a página. **Um teste de login que não lê o HTML não testa o formulário** — ele testa o filtro, que já funcionava. Quando o defeito mora na *ligação* entre duas peças, testar cada peça isolada não encontra nada.

E a quinta repetição do mesmo padrão: `defaultRedirectUri`, obrigatória e declarada só no `development-env`, derrubou o perfil de teste (fases 19, 21, 22, 26, 28). Virou item de checklist.

> [`06-telas-e-formularios-de-login.md`](../05-seguranca/06-telas-e-formularios-de-login.md)

---

## Fase 29 — Testar segurança: identidade declarativa e o que o mock esconde (ago/2026)

As fases 27 e 28 encheram o `ordering` de regras que dependem de **quem está chamando**. Testá-las trouxe um problema que não é de segurança, é de teste: como pôr identidade no contexto sem que o teste vire tautologia.

| Marco | O que se aprende |
|---|---|
| Três formas de autenticar em teste | Mockar a porta (tautologia), montar a autenticação (imperativo), `@WithSecurityContext` (declarativo) |
| `@WithMockJwt` | Anotação própria: `subject`, `scopes`, `role` e `audiences` na assinatura do teste, herdando e sobrescrevendo pela hierarquia |
| O converter **injetado** | A factory usa o bean do contexto, não um `new` — é isso que faz o teste passar pelo caminho de produção |
| Declarativo × imperativo | O critério é temporal: a identidade existe **antes** do teste ou é criada **por** ele? |
| O que o mock esconde | Assinatura, `iss`, `exp` e `aud` nunca são verificados. A suíte cobre **autorização**, não autenticação |
| Testabilidade é desenho | Dependência criada dentro de um método não tem como ser substituída — extrair o interceptor foi o que destravou os ITs de apresentação |
| `canOrderFor(UUID)` | A regra duplicada em `BuyNow` e `Checkout` virou uma pergunta só na porta |

**A lição da fase** veio de uma refatoração de teste que passou verde. Ao trocar o `TestSecurityCheckConfig` por um `@MockitoBean`, o stub passou a devolver `UUID.randomUUID()` e a asserção de auditoria voltou de `isEqualTo` para `isNotNull()` — enquanto **o comentário logo acima continuava dizendo** que `isNotNull()` passaria igual se a auditoria regredisse ao UUID aleatório. O teste passou a fazer exatamente aquilo contra o que ele avisa. **Refatoração de teste carrega um risco que refatoração de produção não carrega: quando um teste enfraquece, nada fica vermelho.** E o sinal de alerta foi o comentário sobrevivendo à mudança que descrevia.

A segunda veio da mutação. Apagando o claim `role` do mock, dois testes ficaram vermelhos — e **todos os de asserção negativa continuaram verdes**, porque sem papel `isCustomer()` é falso, que é o que eles afirmam. Eles passam pelo motivo errado. **Teste de asserção negativa não detecta mecanismo quebrado** — é a mesma lição da Fase 28, onde o teste de login continuou verde com o formulário quebrado.

E uma terceira, pequena: o `compileTestJava` passou com **dois imports de uma classe deletada**. Só com `clean` o erro apareceu.

> [`05-testando-seguranca.md`](../03-testes-integracao/05-testando-seguranca.md)

---

## Fase 30 — Verificação de e-mail e troca de senha (ago/2026)

A Fase 25 deixou uma pendência constrangedora: o cadastro gerava senha aleatória, **imprimia no stdout** e não entregava a ninguém — o usuário criado pela API nunca conseguia logar. Esta fase fecha isso, e o caminho revela que **definir a primeira senha e recuperar a senha esquecida são a mesma operação**.

| Marco | O que se aprende |
|---|---|
| Token em texto puro só no e-mail | No banco fica o **hash**. Quem lê a tabela não reconstrói link nenhum — mesma forma do PKCE |
| SHA-256, não BCrypt | O salt aleatório do BCrypt impediria a busca `findByVerificationToken(hash)` |
| `MessageDigest.isEqual` | Comparação em tempo constante, contra ataque de temporização |
| O agregado orquestra | Valida token, troca senha, consome o link e verifica o e-mail — a aplicação só busca, chama e salva |
| Portas **no domínio** | `AuthUserPasswordManager` e `VerificationTokenHasher` passadas como argumento, não injetadas na entidade |
| Senha inicial que ninguém sabe | Existe só para a coluna não nascer nula. Foi assim que o `System.out.println` morreu |
| `isDisabled()` | Conta pode existir, estar habilitada, ter senha — e ainda assim não servir para entrar |
| Não dizer quem existe | `/forgot-password` responde igual para e-mail cadastrado e não cadastrado |

**A lição da fase** está em dois erros com a mesma forma. O e-mail de troca de senha formatava o prazo com `getActivationTtl()` — o TTL do *outro* fluxo: o link morria em 2 horas e a mensagem prometia 24. E o `catch (AccessDeniedException)` do controller, que existe para mostrar "Invalid token.", **quase nunca era alcançado**: token inválido nem chega a ser encontrado, escapava como `AuthUserNotFoundException` e virava um `404 application/problem+json` numa tela de navegador. **Copiar um método e trocar metade das linhas produz uma mentira consistente; um tratamento de erro pode existir, parecer completo, e cobrir só o caminho menos provável.**

E um achado que não deu para observar, mas é estrutural: `@Async` dentro de `@Transactional` **despacha o e-mail antes do commit**. Entre o envio e a gravação existe uma janela em que o link já está na caixa de entrada e o token ainda não está no banco.

> [`09-verificacao-de-email-e-troca-de-senha.md`](../05-seguranca/09-verificacao-de-email-e-troca-de-senha.md)

---

## Fase 31 — Recursos `/me` e o fim do IDOR (ago/2026)

O padrão que a Fase 25 inaugurou no authorization server chegou a todos os recursos de cliente: carrinho (`ordering`), perfil (`PUT`/`DELETE /users/me`), cartões e fatura (`billing`). O `customerId` saiu de todo path e body — o dono do recurso vem do `sub` do token, e a busca filtra por dono **na própria consulta**, tornando o recurso alheio indistinguível de inexistente.

| Marco | O que se aprende |
|---|---|
| Controllers `My*` nos três serviços | O id que o cliente não escolhe não pode ser o de outra pessoa |
| `findByCustomerId` / `findByOrderIdAndCustomerId` | O filtro de dono no `WHERE`, nunca num `if` depois do fetch — 403 seria oráculo |
| Três públicos nas anotações | `hasRole('CUSTOMER')` nos `/me`, `not hasRole` no administrativo, `@securityCheck.isMachineAuthenticated()` no m2m |
| `@JsonIgnore` no campo que o controller preenche | E **sem** `@NotNull`: o `@Valid` roda antes do set — um `POST` que respondia 400 para sempre provou |
| A SpEL quebrada do billing | Parêntese extra + nome de bean errado = 500 em todo POST de fatura; só a matriz percebe antes |
| Catálogo endurecido | Escrita exige não-CUSTOMER; estoque, só MANAGER humano — máquina fica fora por não ter claim `role` |

**A lição da fase:** eliminar a classe de bug vale mais que proteger contra ela — e o que não é verificado em compilação (SpEL, nome de bean) precisa de um teste que o perceba quebrar.

> [`12-recursos-me-e-idor.md`](../05-seguranca/12-recursos-me-e-idor.md)

---

## Fase 32 — Segredos centralizados na AWS (ago/2026)

A configuração dos cinco serviços saiu do YAML versionado: Parameter Store para config (`/config/...`), Secrets Manager para segredo (`/secret/...`, JSON multi-chave), tudo emulado no LocalStack e semeado por CSV num init hook — fim dos comandos manuais. E a pendência mais antiga da segurança caiu pela metade: a chave que assina os JWT agora vem do cofre via `JWKSource` explícito, em vez de nascer nova a cada subida.

| Marco | O que se aprende |
|---|---|
| `spring.config.import` | Dependência de **bootstrap**: sem o cofre de pé, o serviço nem monta o `Environment` |
| Namespace `shared` | A URL do issuer vive uma vez e todos importam — fonte única virou infraestrutura |
| Seed por CSV + `ready.d` | Comando manual é conhecimento que evapora; CSV com script é conhecimento que executa |
| `{bcrypt}` × texto | O mesmo segredo em duas representações: quem verifica guarda hash, quem envia precisa do texto |
| `JwkSourceConfig` | O comportamento indesejado vinha de **não ter escrito nada** — a autoconfig gerava par novo por ausência de bean |
| A pendência mudou de dono | A chave sobrevive ao restart do auth server, mas o seed a regenera com o LocalStack |

> [`13-segredos-centralizados-e-chave-rsa.md`](../05-seguranca/13-segredos-centralizados-e-chave-rsa.md)

---

## Fase 33 — Service discovery com Eureka (ago/2026)

O endereço saiu da configuração: um `service-registry` (Eureka, 8761) virou o sexto serviço, quatro serviços se registram nele, e a chamada `ordering → product-catalog` resolve o destino por **service ID** com balanceamento — `http://product-catalog`, não mais `http://localhost:8083`.

| Marco | O que se aprende |
|---|---|
| `registerWithEureka/fetchRegistry: false` no servidor | Todo Eureka Server embute um client; standalone precisa desligá-lo |
| `${shared.params.service-registry-url}` | O segundo parâmetro compartilhado, depois do issuer — o padrão `shared` pagou de novo |
| Dois `RestClient.Builder` | `@LoadBalanced` para quem mora no registry; `@Primary` cru para o Rapidex externo — declarar um remove o default de todos |
| A porta hexagonal não percebeu | `HttpServiceProxyFactory`, OAuth2 e timeouts intactos — o discovery entrou por baixo do builder |
| `catch` alargado para `Exception` | Sem instância registrada, o LB falha **antes** do HTTP, fora de `RestClientException` — discovery é um jeito novo de falhar |
| O override que quase quebrou o docker | O `docker-env` reintroduzia endereço fixo com nome errado — override de perfil vence o Parameter Store |

**A lição da fase:** endereço deixou de ser configuração e virou estado de runtime — e cada camada que já existia (contrato, cache, resiliência) continuou no lugar, porque o endereçamento mudou na camada certa.

> [`09-service-discovery.md`](../04-infraestrutura/09-service-discovery.md)

---

## Fase 34 — API Gateway (ago/2026)

O discovery resolveu o endereço *entre* serviços; faltava a borda. Um Spring Cloud Gateway (porta 9999) virou a porta única de entrada: rotas declaradas à mão com `lb://<service-id>` resolvidas no Eureka, CORS global, e o token validado antes de a requisição tocar qualquer serviço — com a autorização fina continuando onde sempre esteve.

| Marco | O que se aprende |
|---|---|
| Rotas à mão, não `discovery.locator` | Rota automática exporia `/SERVICE-ID/**` de tudo que está no registry — superfície de exposição se declara |
| A ordem das rotas é regra de negócio | Billing antes de ordering em `/api/v1/customers/**` — invertê-las manda fatura e cartão para o serviço errado |
| `fetchRegistry` sem `registerWithEureka` | O gateway descobre todo mundo e ninguém o descobre — o espelho invertido do Eureka server |
| Resource server na borda | Assinatura/`iss`/`exp` no gateway; escopo, papel e dono seguem nos serviços — o token é validado duas vezes, de propósito |
| `denyAll` matou uma rota | `/products/**` com RewritePath nunca funcionou: a security decide **antes** do roteamento — 403 que parece bug de rota |
| CORS num lugar só (quase) | `globalcors` + `DedupeResponseHeader RETAIN_FIRST`; o authorization server mantém o dele porque o SPA fala com ele direto |
| `issuer-uri` reacopla a subida | O que a Fase 22 desfez no ordering, a borda reintroduz sabendo: gateway sem AS de pé não serve a ninguém |
| O índice do git guardava outro serviço | Dockerfile staged com `service-registry.jar` — o que vai no commit é o índice, não o editor |

**A lição da fase:** a borda concentra o que é de borda — endereço, CORS, anonimato — e devolve o resto para dentro. Um gateway que tentasse concentrar *toda* a segurança desfaria três fases de autorização fina nos serviços.

> [`10-api-gateway.md`](../04-infraestrutura/10-api-gateway.md)

---

## Fase 35 — Resiliência na borda (ago/2026)

A Fase 16 blindou as três integrações de saída; a borda estava nua — e a borda multiplica: uma dependência lenta atrás do gateway pendura o tráfego de todos. Esta fase leva os padrões ao gateway com **outra biblioteca**: o Resilience4j (reactor) entra no projeto pela primeira vez, e um padrão novo chega junto — rate limit por usuário, com token bucket no Redis.

| Marco | O que se aprende |
|---|---|
| Duas bibliotecas convivendo | framework-retry nos serviços (bloqueante), Resilience4j reactor na borda — a tabela "não é Resilience4j" ganhou os dois lados |
| Retry em `default-filters` | `methods: GET,PUT` é idempotência declarada em YAML — POST nunca é retentado, a decisão do `capture` virou config |
| Retry por FORA do breaker | Cada tentativa conta na janela: 1 requisição pode preencher 4 das 8 posições — a janela mede tentativas, não requisições |
| `statusCodes` no breaker | 500 é sucesso de transporte; sem a lista, o circuito só enxergaria exceção |
| Sem `fallbackUri`, por escolha | 503 honesto > resposta inventada — o "fallback que mente" da Fase 16, decidido de novo na borda |
| Cache local sobre cache remoto | Caffeine in-process na borda + Redis no catálogo + max-age no cliente: a idade do dado é a SOMA das camadas |
| Token bucket em Lua no Redis | Um balde por `sub` do JWT; `deny-empty-key` e o fallback `anonymous`; estourou = 429 com `X-RateLimit-*` |
| Rate limit falha ABERTO | Redis fora → passa sem limitar: certo para limite, oposto do instinto de segurança — por isso está escrito |
| A ordem, segunda temporada | O `permitAll` do webhook ficou atrás do `authenticated` de `/api/**` e o FastPay tomaria 401 — a lição das rotas, cobrada na security |

**A lição da fase:** resiliência na borda não substitui a dos serviços — soma. E cada peça nova (retry, cache, limite) muda a **unidade de medida** das outras: a janela do breaker passa a contar tentativas, o limite passa a contar misses. Empilhar padrões exige reler o que cada um enxerga.

> [`11-resiliencia-no-gateway.md`](../04-infraestrutura/11-resiliencia-no-gateway.md)

---

## Fase 36 — BFF: a borda por cliente, e o front no repositório (ago/2026)

A "porta única" durou duas fases — e a divisão não foi acidente. A borda virou **duas, uma por público** (`api-gateway-ecommerce` 9999, `api-gateway-admin` 9998), e os frontends entraram como submódulos: a SPA Angular do admin e o app server-side do e-commerce — o **BFF de verdade**, que guarda o token em sessão no Redis e nunca o entrega ao navegador.

| Marco | O que se aprende |
|---|---|
| Dois gateways por público | Rotas do tamanho do uso real de cada cliente — rota que ninguém chama é superfície de ataque de graça |
| Cache por necessidade, não por endpoint | O admin perdeu o cache local (quem escreve lê a própria escrita) e o catálogo trocou `max-age` por `no-cache` — a política de cache é do PÚBLICO |
| API composition na borda | `Mono.zip` + unwrap do envelope + `Map` sem DTO; o token repassado; a primeira autorização por ESCOPO no gateway |
| O timeout que não cobria | O `response-timeout` do gateway é do proxy — o `WebClient` da composição precisou do próprio `.timeout()` e de degradação por ramo |
| JSON por cliente, duas técnicas | Composição (e-commerce) e `RemoveJsonAttributesResponseBody` recursivo em rota dedicada (admin) — que escapou do rate limit por ordem, terceira temporada da lição |
| BFF ≠ gateway | Client confidencial + sessão server-side dispensam PKCE; a SPA pública precisa dele — o modelo de token segue o modelo do cliente |
| Consent é para terceiros | `require-authorization-consent: false` no client first-party — a tela continua para quem não for da casa |
| Healthy ≠ pronto | O LocalStack só fica healthy com o seed COMPLETO (`init/ready` completed: true) — o catálogo chegou a subir antes de o secret existir |
| Produção fail-fast | `production-env` lê env vars SEM default: faltou variável, o boot morre cedo com nome de propriedade |

**A lição da fase:** a borda certa tem o formato do cliente que a usa. Generalizar a borda foi útil por duas fases; especializá-la é o que permitiu dar a cada público o cache, o CORS, o JSON e o modelo de token que ele precisa — sem contorcer o outro.

> [`12-bff-e-gateways-por-cliente.md`](../04-infraestrutura/12-bff-e-gateways-por-cliente.md)

---

## Fase 37 — Fundamentos de EDA (ago/2026)

Fase de **estudo**, não de implementação: antes do primeiro broker, o mapa conceitual da mensageria — e a descoberta de que o projeto já pratica metade dela sem saber. Os eventos in-process das Fases 8-12 são o vocabulário; a categoria desnormalizada é event-carried state transfer sem canal; o `SKIP LOCKED` do scheduler é uma work queue em Postgres.

| Marco | O que se aprende |
|---|---|
| Os 4 pilares | Evento (fato imutável, no passado), produtor (esquece), canal, consumidor — e a inversão: quem quiser saber, que escute |
| Domain × integration event | Dentro do contexto, a língua do agregado; entre serviços, contrato público versionado — o Spring Cloud Contract da mensageria |
| Notification × ECST × Sourcing | Do evento magro ao evento-como-verdade — e por que "usar Kafka" não é event sourcing |
| Fila × log | RabbitMQ remove no ack; Kafka retém e o consumidor carrega o offset — no log, a expansão de consumidores é RETROATIVA |
| Coreografia × orquestração | Fluxo que emerge das assinaturas × maestro que rege — e a regra: compensação pede orquestração |
| Kafka por dentro | Record × message; a partição como unidade de ordem E de paralelismo; leader/follower e KRaft — reter tudo é barato porque o broker faz quase nada |

> [`01-fundamentos-eda.md`](../06-mensageria/01-fundamentos-eda.md) · [`02-kafka-fundamentos.md`](../06-mensageria/02-kafka-fundamentos.md)

---

## Fase 38 — Kafka na prática (set/2026)

O broker sai do papel: cluster de **3 nós KRaft** (modo combinado) no compose, e o primeiro evento de integração atravessa a fronteira — o catálogo publica produto adicionado/listado/deslistado em `product-catalog.product.events` (3 partições, replicação 3, `min.insync.replicas=2`, key = id do produto) e o `ordering` consome com dispatch por tipo e handler default para o desconhecido.

| Marco | O que se aprende |
|---|---|
| Segunda porta de saída | `LocalEventPublisher` (in-process) × `ProductIntegrationEventPublisher` (broker) — nem todo evento de domínio merece atravessar |
| Key = id do agregado | Cronologia por produto, não global — a decisão mais importante do tópico mora no próprio evento (`getAggregateId()`) |
| `__TypeId__` lógico | `type.mapping` dos dois lados: o contrato é um nome + a forma do JSON, nunca classe compartilhada |
| Handler default | Evento não mapeado degrada para `ObjectNode` + log — `ProductAdded` fora do mapping DE PROPÓSITO, como prova viva |
| Dois advertised listeners | `PLAINTEXT` interno (9090) × `EXTERNAL` (`localhost:9092-9094`) — e por que o perfil docker sobrescreve o bootstrap |
| O que falta, com nome | Outbox (o dual-write está exposto), DLQ/retry, efeito de negócio no consumidor, testes, métrica de lag |

**A lição da fase:** o evento atravessou, mas atravessa **no fio da navalha** — sem outbox, o `save()` commita e o `send()` pode falhar em silêncio. Subir o broker é a parte fácil; mensageria confiável é o que as pendências agora nomeiam uma a uma.

> [`03-kafka-na-pratica.md`](../06-mensageria/03-kafka-na-pratica.md)

---

## Fase 39 — ECST e validação de eventos (set/2026)

O consumidor deixa de logar e passa a **reagir**: Listed/Delisted flipam a disponibilidade do item nos carrinhos (notification), e o novo `ProductPriceChangedV2IntegrationEvent` carrega os preços para o `ordering` atualizar os carrinhos **sem consultar o catálogo** (ECST). Bean Validation entra nos dois lados do fio, e o cache client-side de produto ganha invalidação por evento.

| Marco | O que se aprende |
|---|---|
| Notification × ECST em código | No mesmo listener: evento magro (fato + id) × evento que carrega o estado — e por que preço pediu ECST |
| V2 sem V1 | A versão do contrato viaja no nome lógico (`__TypeId__`) — versionar ANTES de precisar é o que permite a V3 conviver depois |
| Validação nos dois lados | Produtor barra antes do `send()` (`BeanValidationUtil`); consumidor precisa plugar validator (`KafkaListenerConfigurer`) ou o `@Valid` no payload não faz NADA |
| O destino do evento que falha | O default do spring-kafka NÃO é retry infinito: 10 tentativas sem intervalo e **descarte silencioso** com offset commitado — pior que loop |
| Cache invalidado por evento | A premissa "só resta o TTL" caiu; e a API programática do cache passa por FORA do `CacheErrorHandler` |
| Agregado × bulk | O caminho novo via agregado convive com o bulk pronto e testado que ficou no banco — trade-off documentado, não acidente |

**A lição da fase:** validar o evento nos dois lados é barato e local — o caro é o que acontece com o evento **depois** que ele falha: sem DLQ, o default do framework descarta em silêncio, e "não quebrar" vira "perder dados sem avisar".

> [`04-ecst-e-validacao-de-eventos.md`](../06-mensageria/04-ecst-e-validacao-de-eventos.md)

---

## Fase 40 — Contratos AsyncAPI (set/2026)

O contrato da mensageria sai da memória e vira documento: `docs/asyncapi/` descreve os eventos do tópico em **AsyncAPI 3.1.0** — um documento por serviço e por perspectiva (catálogo `send`, ordering `receive`), mensagens compartilhadas via `$ref`, bindings Kafka com a topologia real, `__TypeId__` como `const` e a key como trait. Validado com `asyncapi validate`.

| Marco | O que se aprende |
|---|---|
| AsyncAPI = OpenAPI da mensageria | O que ele descreve (canais, operações, mensagens, servidores) — e o que NÃO faz sozinho (nada liga o YAML ao código) |
| Canal × operação (3.x) | O tópico é o substantivo; `send`/`receive` são o verbo que cada serviço conjuga — um documento por perspectiva |
| `messages.yml` via `$ref` | O primeiro artefato ÚNICO do contrato — os POJOs são cópias, o arquivo de mensagens é um só |
| `__TypeId__` como `const` | O fio invisível entre os `type.mapping` virou contrato escrito e legível |
| `deprecated` + V2 no mesmo canal | Como um contrato envelhece no documento (V1 ilustrativo — o evento nasceu V2) |
| O contrato que mente | O primeiro YAML saiu com o `__TypeId__` do V2 errado e sem Listed/Delisted — e o `validate` não pega, porque só valida estrutura |

**A lição da fase:** escrever o contrato é fácil — o difícil, e ainda pendente, é impedi-lo de mentir. O primeiro YAML nasceu com o header errado e mensagens faltando, estruturalmente perfeito, e nada acusou: contrato sem teste que o trave é documentação com data de validade.

> [`05-contratos-asyncapi.md`](../06-mensageria/05-contratos-asyncapi.md)

---

## Fase 41 — Resiliência em Kafka (set/2026)

O maior módulo de mensageria: 33 aulas em três frentes, documentadas em três partes. O **producer** aprende a não mentir (acks=all + min.insync=2, idempotência de transporte, e a transação estendida: `send().get()` dentro do `@Transactional` — falha no Kafka = rollback no Mongo = 503). O **consumer** aprende a não perder nem repetir (backoff exponencial, DLT com partição preservada, idempotência de negócio por INSERT-first em PK). E o checkout vira **assíncrono**: 202 Accepted, Command Message com snapshot congelado, Listen to Yourself — e a **outbox**, a pendência mais antiga do módulo, finalmente paga (recorder MANDATORY + polling publisher com ordem por aggregate e ShedLock).

| Marco | O que se aprende |
|---|---|
| acks e a cadeia de timeouts | O que o produtor pode AFIRMAR — e por que cada timeout engloba o de dentro, até o gateway (60s) |
| Transação estendida × outbox | Os DOIS desenhos de consistência, lado a lado no projeto: catálogo estende a transação; ordering grava outbox |
| Retryable × não-retryable + DLT | Retry de BusinessException é inútil; a mensagem que esgota vai ao DLT na MESMA partição, por 30 dias |
| Idempotência de negócio | INSERT-first na PK, na mesma transação do efeito — marca e efeito commitam juntos ou nenhum |
| Command Message + Listen to Yourself | O 202 que aceita rápido e o processamento que acontece do outro lado do tópico, no mesmo serviço |
| A starvation do findBatch | Sem WHERE, as mensagens mortas monopolizam o batch e o outbox trava — e o filtro certo é por AGGREGATE, não por linha |
| Cluster com portas por nó | 9081/9082/9083: derrubar um broker e SABER qual caiu pelo número no log |

**A lição da fase:** resiliência não é uma feature que se liga — é a soma de decisões pequenas em todas as camadas (ack, timeout, retry, guarda, lock, WHERE), e a corrente vale o elo mais fraco: a outbox inteira estava a um WHERE de travar para sempre.

> [`06-resiliencia-no-producer.md`](../06-mensageria/06-resiliencia-no-producer.md) · [`07-resiliencia-no-consumer.md`](../06-mensageria/07-resiliencia-no-consumer.md) · [`08-outbox.md`](../06-mensageria/08-outbox.md)

---

## Fase 42 — Workflow coreografado (out/2026)

Os eventos deixam de ser avisos isolados e viram um **processo de negócio** sem nenhum serviço no comando: cada um escuta o fato anterior e publica o seu (Event Collaboration). O módulo fechou quatro elos: o ordering publica `OrderPlaced`; o billing gera a fatura e publica `InvoiceIssued`; o próprio billing consome esse evento para cobrar e publica `InvoicePaid` (pela cobrança síncrona ou pelo webhook); o ordering marca o pedido como pago e publica `OrderPaid` pela outbox, com os itens para o catálogo reservar estoque, elo que ainda não tem consumidor.

| Marco | O que se aprende |
|---|---|
| O mapa do workflow | Faixas de fato × reação, e compensação como **evento**, não rollback: a semente da saga |
| Event Collaboration | O receptor decide o próximo passo; correlação pelo `orderId` no payload, key pelo agregado de quem publica |
| Billing consome `OrderPlaced` | Handler tipado + default que ignora, assembler anticorrupção, fatura única por constraint |
| Domínio → integração no billing | Porta/adaptador do publisher, `Mapper` e `@TransactionalEventListener`: nenhum evento fantasma |
| Listen to Yourself no workflow | Emitir (Postgres) e cobrar (gateway) separados por um tópico, cada um com retry e DLT próprios |
| Webhook anônimo | `isAuthenticated()` é true para `AnonymousAuthenticationToken`; a auditoria precisa tratar anônimo, máquina e pessoa |
| Ordering reage à fatura paga | Dois consumer groups no mesmo tópico; `OrderPaid` gravado na outbox na MESMA transação do `markAsPaid` |

**A lição da fase:** o projeto agora tem duas estratégias de publicação convivendo, e o workflow mostra a diferença na prática. After-commit (catálogo e billing) nunca publica o que não foi commitado, mas pode perder o que foi: a exceção depois do commit é só logada e a coreografia trava em silêncio. A outbox (ordering) não perde. E a idempotência, nos dois lados, ainda significa "duplicata vai para o DLT", ou, no pagamento, "cobra de novo".

> [`09-workflow-coreografado.md`](../06-mensageria/09-workflow-coreografado.md)

---

## Fase 43 — Saga coreografada (out–nov/2026)

O workflow aprende a andar para trás. Sem transação que abrace três bancos, cada passo commitado ganha um passo contrário, também local e também disparado por evento: a **saga**. O módulo fechou o fluxo inteiro. O catálogo virou consumidor do `OrderPaid` e grava a decisão da reserva (confirmada ou rejeitada) como fato; a confirmação deixa o pedido pronto; a rejeição dispara o estorno no billing, que cancela a fatura, que cancela o pedido pela cadeia que já existia. De quebra, os eventos de esgotamento e reposição de produto chegaram ao Kafka e ao carrinho.

| Marco | O que se aprende |
|---|---|
| Saga | Transações locais + compensações semânticas; passo pivô (a cobrança); sem isolamento, os estados intermediários ficam visíveis |
| Pedido cancelado pela fatura | `InvoiceCanceled` → `markAsCanceled` → `OrderCanceled`; `CANCELED` aceita vir de quase todo status porque a compensação pode chegar em qualquer ponto |
| `StockReservation` + `reserveForOrder` | Falta de estoque não é exceção: vira um documento `REJECT` e um evento, com índice único por `orderId` como idempotência |
| Catálogo consumidor | O kit de consumo (type id, deserializer, DLT, não-retryable) replicado no terceiro serviço; dois grupos lendo o mesmo tópico do ordering |
| Pedido pronto | `StockReservationConfirmed` → `OrderReady` pela outbox; o ordering ignora a rejeição de propósito, porque a compensação tem dono único |
| Estorno | A compensação do pivô reaproveita a cadeia fatura cancelada → pedido cancelado |
| Eventos de produto | `ProductSoldOut`/`Restocked` no Kafka, carrinho reagindo, cache invalidado por qualquer movimento de estoque |

**A lição da fase:** a coreografia entregou o que prometia (passo novo = assinante novo, compensação que se reaproveita) e cobrou o que avisava: o fluxo só existe no mapa, cada serviço carrega a mesma infraestrutura copiada, e a saga é tão confiável quanto o elo que publica pior. O elo mais importante, o estorno, ficou sem publicar o `InvoiceCanceled` porque faltou um `save`, e nada no sistema acusa: a saga não falha, ela só para.

> [`10-saga-coreografada.md`](../06-mensageria/10-saga-coreografada.md)

---

## Fase 44 — Saga orquestrada (nov/2026)

O módulo começa apagando código, em duas demolições. Primeiro sai o checkout assíncrono v2 da Fase 41 (202 Accepted, comando para o próprio serviço, Listen to Yourself, tópico `ordering.order.commands`), porque a saga orquestrada vai começar **na mesma transação que grava o pedido**, e esse ponto só existe no checkout síncrono v1. A corrente de eventos não muda: o v1 já publica `OrderPlaced` pela outbox. Depois sai a **saga coreografada inteira**: os consumidores que faziam o pedido andar nos três serviços, porque na orquestração quem decide o próximo passo é o ordering, e dois mecanismos conduzindo o mesmo pedido gerariam fatura e reserva em dobro. Entre a demolição e a construção, o pedido para em `PLACED`, de propósito.

| Marco | O que se aprende |
|---|---|
| Remover o checkout assíncrono | Um padrão bom (202 + Listen to Yourself) vira obstáculo quando o próximo desenho precisa de um ponto de início atômico |
| O que fica | `IntegrationCommand`, `CommandPublishingException` e `toSnapshot(Order)` sem uso, de propósito: voltam nos comandos da saga |
| Remover com lista | O compilador só acusa quem usa a classe apagada, não lê YAML, e remover o `NewTopic` não apaga o tópico |
| Contrato junto | Canais, operações e mensagens do comando saem do AsyncAPI na mesma etapa |
| Remover a coreografia | Sai quem reage e quem anuncia para outro serviço reagir; fica quem faz o trabalho (`generate`, `refundByOrderId`, `reserveForOrder`), que vira alvo de comando |
| Pedido parado em `PLACED` | O estado intermediário esperado prova que nenhum consumidor esquecido continua empurrando o fluxo |
| Modelar a saga | `PlaceOrderSaga` com duas máquinas de estado (status genérico × passo do pedido), cada estado declarando de onde vem; `start`/`existing` e `version` prontos para persistir |
| Persistir a saga | Entidade abstrata com herança `SINGLE_TABLE` e discriminador `saga_type`: uma tabela para todas as sagas, uma saga por pedido, índice parcial só nas ativas |
| Iniciar a saga | Dois `@EventListener` síncronos no `OrderPlacedEvent`: pedido, outbox e saga commitam na mesma transação do checkout |
| Entrada × saída | `Outbound`/`Inbound` IntegrationEvent e `OutboundIntegrationCommand`: quem publica escolhe a key, quem consome não precisa dela |
| Contrato da orquestração | Comandos, respostas e request-reply com `kafka_replyTopic`/`kafka_correlationId` escritos no AsyncAPI antes do código |
| Outbox para comandos | O comando da saga sai pela outbox pelo mesmo motivo do evento (sem dual-write); `OutboxDraft` como parâmetro-objeto, `message_type`, `correlation_id` e `reply_topic` viram headers do request-reply |
| Primeiro comando | `IssueInvoice` sai pela outbox na transação do checkout, com `correlationId = sagaId`; a saga já nasce em `INVOICING`; quem consome o tópico é quem o cria |
| Billing executa o comando | O mesmo `generate` de sempre, acionado por comando; comando desconhecido vai ao DLT (evento desconhecido é ignorado); prefixo do `__TypeId__` de comando = quem executa |
| Reply pendente | O resultado da fatura só existe depois do pagamento: correlação e tópico de resposta são guardados em `pending_reply`, na mesma transação da fatura (Correlation Identifier + Return Address persistidos) |
| Reply manual | Fatura paga/cancelada → acha o pendente → reply no `kafka_replyTopic` com o `kafka_correlationId` → apaga; `REQUIRES_NEW` no after-commit; enviar antes de apagar (at-least-once) |
| Orquestrador avança | `InvoicePaidReply` → pedido PAID + saga RESERVING_STOCK + `ReserveStock` na outbox, numa transação; correlação pelo `sagaId`; `createdAt updatable=false` resolve o update da saga |
| Reply automático | O catálogo reserva e responde com `@SendTo`: quando o resultado existe no fim do listener, o framework responde no `kafka_replyTopic` com o mesmo `kafka_correlationId`, sem tabela de pendentes |
| Caminho feliz completo | `StockReservationConfirmedReply` → pedido READY + saga APPROVING_ORDER → SUCCEEDED numa transação; três transações locais no ordering levam o pedido de PLACED a READY |
| Compensação: pagamento recusado | `InvoiceCanceledReply` → saga COMPENSATING (motivo em `failure`) → pedido CANCELED → COMPENSATED; um guard invertido mais a falta de `@Transactional` deixavam o pedido cancelado e a saga parada |
| Compensação: falta de estoque | `StockReservationRejectedReply` → saga COMPENSATING/CANCELLING_INVOICE (OUT_OF_STOCK) → `CancelInvoice` ao billing; a volta reaproveita o `onInvoiceCanceled`. Falta o billing executar o comando |
| Billing estorna com `@SendTo` | `CancelInvoice` → estorno síncrono → `InvoiceCanceledReply` automático: o mesmo serviço usa reply manual (IssueInvoice) e `@SendTo` (CancelInvoice), conforme a resposta já existir ou não no fim do listener |
| Validar antes da saga | Quantidade conferida na compra (`InsufficientQuantityException`, 422): evita cobrar e estornar; é pré-validação, a compensação `OUT_OF_STOCK` continua necessária |
| Comandos sem outbox | `KafkaPlaceOrderSagaIntegrationCommandPublisher` ativo com o outbox desligado: mesmo tópico, key e headers do outbox; envio bloqueante dentro da transação, com o dual-write que a outbox evita como troca explícita |
| Validar no consumidor | `KafkaBeanValidationConfigurer` no billing e no catálogo: o `@Valid` dos `@KafkaHandler` passa a valer, e o payload inválido vai à DLT sem chegar ao handler e sem retry |

> [`11-saga-orquestrada-conceito-e-mapa.md`](../06-mensageria/11-saga-orquestrada-conceito-e-mapa.md)

---

## Fase 45 — Serviço de notificações (nov/2026)

Nasce um serviço novo, `notifications`, para entregar e-mail aos clientes. A divisão é a que guia o módulo inteiro: o `ordering` decide **quando** notificar, o `notifications` decide **como** entregar (template, envio, retentativa). O e-mail fica **fora da saga**, porque não tem compensação, e o comando `SendEmail` vai sair pela outbox com um id derivado do evento, para o consumidor descartar duplicados. A primeira peça construída é a porta de entrada dos templates: o HTML só é salvo se passar pela validação.

| Marco | O que se aprende |
|---|---|
| Contratos primeiro | OpenAPI (e-mails e templates, 422 para HTML inválido) e AsyncAPI (`notifications.email.commands` + DLT, header `idempotency-key`) escritos antes do código |
| Esqueleto do serviço | Portas na aplicação (`EmailTemplateHtmlValidator`, `EmailTemplateRenderer`, `EmailSender`) e stubs na infraestrutura, prontos para as próximas aulas |
| Quando × como | O serviço dono do fato manda um comando com tudo que o e-mail precisa; o notificador não chama ninguém |
| E-mail fora da saga | Efeito colateral sem compensação: só sai depois do confirmado, e a saga não espera por ele |
| Validação do HTML com jsoup | `setTrackErrors` revela o que o parser consertaria em silêncio; lista de bloqueio de tags, eventos e esquemas de URL, com normalização contra ofuscação e os `th:*` do Thymeleaf incluídos; 79 testes e jacoco no build |
| Render com Thymeleaf | Template do banco com `StringTemplateResolver`; assunto em `TEXT` e corpo em `HTML` com escape automático; no cadastro, render sem variáveis reprova sintaxe e tolera falta de valor — checando assunto e corpo separados, para um não esconder o outro |
| Envio por SMTP | Porta `EmailSender` com adapter JavaMail; `spring.mail` do Boot × remetente próprio validado na subida; falha ao montar (não retentável) × falha ao enviar (retentável); teste de integração contra o Mailpit |
| API de templates (desafio) | CRUD no PostgreSQL que valida antes de gravar (renderer + validator → 422), 404 antes de 422 no update, UUIDv7 gerado no construtor com `version` nulo decidindo persist × merge, `PagedModel` no formato do contrato e `afterMigrate.sql` só em dev |
| API de envio (desafio) | `POST /api/v1/emails` com o corpo modelado como comando (reutilizável no Kafka), `@Valid` aninhado, `recipient` colocado por último para o cliente não trocar o destinatário, ordem template → render → envio sem capturar exceção (404/422/502) e log só com o `templateId` |
| Resource server (desafio) | Cliente `algashop-notifications-service` (client_credentials, JWT de 1h) com secret `{bcrypt}` no Parameter Store; notifications stateless com `issuer-uri` do parâmetro compartilhado (9000, não 8081); escopo por meta-anotação; 401/403 sem corpo pelo Spring Security; perfil `test` para os testes não dependerem do LocalStack |
| Eureka e gateway-admin (desafio) | Registro como `NOTIFICATIONS` (id aleatório, IP, desligado nos testes); `emails-route` e `email-templates-route` por `lb://notifications` com os métodos do contrato + OPTIONS; 401/404/503 no gateway e 403 no serviço; 5 e 5 entre duas instâncias |
| Comandos pelo Kafka (desafio) | `notifications.email.commands` entregue ao mesmo `SendEmailApplicationService`; `__TypeId__` lógico, `ErrorHandlingDeserializer`, `earliest`, `@Valid` com validator no registrar; só `MailSendException` é retentada (2/4/8 s), o resto vai direto para a DLT na mesma partição |
| Comando a partir do ordering (desafio) | `OrderPlacedEvent` → `SendEmailIntegrationCommand` na outbox, na transação do checkout, para `notifications.email.commands`; chave = id do pedido, `idempotency-key` = id da outbox, sem reply; template e tópico em propriedades validadas; par Kafka para o outbox desligado |

> [`01-servico-de-notificacoes-conceito.md`](../07-notificacoes/01-servico-de-notificacoes-conceito.md)

---

## Fase 46 — Relatórios e streaming de dados (nov/2026) ← etapa atual

Até aqui o sistema aprendeu a **fazer**. Agora o negócio quer **entender** o que aconteceu. Relatório é uma pergunta aos dados, e o tipo dela decide o caminho: **operacional** (agora, item por item), **tático** (período fechado, totais) ou **estratégico** (tendência). Com um banco por serviço não existe `join` entre eles. O que cabe num serviço, ele mesmo responde; o que cruza serviços vai por streaming até um banco e um serviço dedicados.

| Marco | O que se aprende |
|---|---|
| Três tipos de relatório | Pergunta, público, janela de tempo e frequência de cada um; os dois caminhos (o próprio serviço × streaming para um banco de relatórios) |
| Vendas por mês no ordering | `GET /api/v1/metrics/sales-overview`: receita pela data do pagamento, cancelado fora, mês vazio com zero; escopo `metrics:read` **e** papel MANAGER; rota no gateway-admin; massa de 600 pedidos em 12 meses |
| Totais de clientes e carrinhos (desafio) | `GET /api/v1/metrics/total-overview` numa consulta só: cliente ativo = não arquivado (com ou sem carrinho), carrinho ativo = com item e de cliente ativo; `left join` com o filtro na junção e `count(coluna)`; `@CanReadMetrics` vira escopo + `not hasRole('CUSTOMER')` para o token de máquina passar |
| Pagamentos no billing (desafio) | `GET /api/v1/metrics/payments-overview`: o número mora com o dono do fato (fatura, não a cópia no pedido); pagas e não canceladas, pelo mês do `paid_at`, por forma de pagamento, sem linhas zeradas; intervalo até o dia 1 do mês seguinte; `@CanReadMetrics` no billing; `billing-metrics-route` com caminho exato |
| Relatórios estratégicos: reporting database e ETL (conceito) | Pergunta que cruza ordering e product-catalog; ETL copia de tempos em tempos para um banco só de leitura, onde o `join` volta; consistência eventual como preço; reporting database × API composition × ECST |
| CDC por log como captura (conceito) | O **E** do ETL lê o registro de transações (WAL) em vez de consultar as tabelas: vê inserir, alterar e apagar, na ordem e quase na hora, sem tocar no serviço; por consulta × por trigger × por log; CDC (cópia de linhas) × evento de integração (contrato de negócio) |
| Kafka Connect (conceito) | O ETL por configuração: conectores criados por JSON na API REST, plugins (Debezium, Confluent Hub), source × sink com o tópico no meio, tasks (`tasks.max`; 1 para CDC), workers standalone × distribuído, configs/offsets/status em tópicos internos, converters (JSON com schema embutido) e transforms (SMTs) |
| Kafka Connect no Docker | `quay.io/debezium/connect:3.7.0.Final` no `docker-compose.tools.yml`: modo distribuído (`GROUP_ID`), tópicos internos `algashop_connect_*` com réplica 3, API REST na 8086 do host, Kafka UI ligado ao worker; 17 plugins conferidos e o contrato da API em OpenAPI |
| Serviço insights e bancos preparados | Submódulo `insights` (Spring Boot 4, JDBC, Flyway, porta 8086); `wal_level=logical` no Postgres dos serviços (o banco preparado do CDC); reporting database num Postgres separado (5434); Kafka Connect vai para a 8087 |
| Extraindo pedidos com Debezium | Conector `cdc.source.ordering.order` (pgoutput, publication filtrada, slot, snapshot inicial) publicando `public.order` em `cdc.ordering.public.order`, só com 12 colunas sem dado pessoal; validate × POST × PUT; `op` r/c/u/d |
| Transforms no conector | `unwrap` (ExtractNewRecordState) entrega só a linha; `rename` (ReplaceField$Value) troca `shipping_address_*` por `shipping_*`; a ordem da cadeia importa; `decimal.handling.mode=precise` para o sink ler o `numeric` exato |
| Sink no reporting database | `cdc.sink.insights.order` (JDBC sink, upsert por `record_key`, `schema.evolution: none`) gravando na tabela `order` criada pela `V001` do insights; `quote.identifiers: true` resolve o `order` reservado; 606 pedidos copiados com lag 0 |
| Conectores automatizados | `apply-connectors.sh` aplica os JSON planos com PUT `/config` (sources antes de sinks, restart só do que falhou); `algashop-kafka-connect-init` (curl, pasta `ro`) roda no `compose up`; a corrida com o Flyway pede rodar o init de novo |
| Deletes, tombstones e tipos | `delete.tombstone.handling.mode=tombstone` no unwrap + `delete.enabled` no sink: pedido apagado some do relatório; `field.exclude.list` protege contra nomes antigos; Decimal → `numeric`, Uuid → `uuid`, ZonedTimestamp → `timestamptz` conferidos |
| Replicando os clientes (desafio) | `cdc.source.ordering.customer` + `cdc.sink.insights.customer` + V002: 9 de 23 colunas, escolhidas pelas perguntas e sem dado pessoal; slot, publication e `custom.metric.tags` próprios; 22 = 22 clientes; DLQ (`errors.tolerance`) no sink de pedidos |
| Replicando os itens (desafio) | `cdc.source.ordering.order_item` + sink + V003 sem FK para `order` (o item pode chegar antes do pedido), índices em `order_id` e `product_id`; órfãos monitorados por `left join`; 1.206 = 1.206; stop/resume do sink de pedidos mostrou 2 órfãos que viraram 0 |
| DLQ nos três sinks | `errors.tolerance=all` + `dlt.cdc.sink.insights.{order,customer,order_item}` com headers de contexto; uma mensagem que não é JSON foi para a DLT e o sink seguiu `RUNNING` |
| Produtos do MongoDB | Source MongoDB (change streams, `flatten.struct`) + sink com `snake_case` e `stringtype=unspecified`; SMT `BytesToUuid` (plugin próprio) converte o UUID binário; V004; 13 = 13 produtos e os 1.206 itens encontram os produtos |
| Evolução de schema (`shipping_cost`) | V005 nullable no insights → `shipping_cost` no `column.include.list` do mesmo conector → `stop`/`DELETE offsets`/`resume` para refazer o snapshot; 606 com soma 18.165,00 nos dois lados; o desvio por conectores v2 foi desfeito |
| Produtos mais vendidos (desafio) | `GET /api/v1/insights/top-selling-products?yearMonth=`: uma consulta cruzando `order_item`, `order` e `product`; venda = pago e não cancelado pelo mês do pagamento; nome e categoria do catálogo; top 15 com desempate estável; relatório tático (yearMonth obrigatório) |
| Insights disponível (desafio) | Resource server com issuer compartilhado, papel → `ROLE_`, `@CanReadMetrics` e o 403 `problem+json`; Eureka como `INSIGHTS`; `insights-route` (GET/OPTIONS, raiz e `/**`); 401 no gateway, 403 no insights, 200 com `metrics:read` |
| Metabase sobre o reporting database | `algashop-metabase` (porta 3000) com o próprio estado no banco `metabase`; fonte "Algashop Insights" com o `metabase_reader`: só `SELECT`, `default_transaction_read_only`, `default privileges` para as tabelas do Flyway e sem `CONNECT` no banco do Metabase; init do zero conferido (o `.sh` precisa ser executável) |
| Dashboard de visão geral (desafio) | 12 perguntas na coleção *Algashop Insights*: 4 indicadores (receita 6.142.392,43, 510 vendas, ticket 12.043,91, cancelamento 14,9%), gráficos de tempo, produto e região, e a cobertura de estoque em 90 dias; editor visual × SQL (sem FK no insights), Field Filter e o filtro de data ligado em Paid At ou Placed At conforme a pergunta |
| Outbox com Debezium | `cdc.source.ordering.outbox` (slot e publication próprios, `snapshot.mode: no_data`) + EventRouter: tópico = `channel_name`, key = `aggregate_id`, colunas → `__TypeId__`, `idempotency-key`, `kafka_correlationId`, `kafka_replyTopic`; `delete-after-record` apaga a linha na mesma transação e o dispatcher sai de cena; trava `@AssertTrue` contra ligar os dois |
| Segredos nos conectores | Config providers do MSK (`${ssm::...}`, `${secretsmanager:...:chave}`) nos 8 conectores do Postgres (o MongoDB fica no arquivo, sem segredo); um segredo e um parâmetro por banco; a chave do Connect igual à do LocalStack (com `test`, outra conta, nada resolvia); healthcheck do LocalStack só passa com o seed cadastrado (arquivo de pronto no tmpfs, cadastro em paralelo); `uuid-smt` na pasta `plugins/` |
| Configurações externalizadas do insights e do notifications | Segredos `/secret/algashop/{insights,notifications}/database` e parâmetros por serviço (URL do banco; e-mail e `show-sql` no notifications); auth server e Eureka do `shared`; imports sem `optional:` (sem o LocalStack o insights não sobe); testes passam sem o LocalStack |

> [`01-relatorios-e-metricas-conceito.md`](../08-relatorios/01-relatorios-e-metricas-conceito.md)

---

## Onde o projeto está

**Consolidado:**
- DDD tático completo no `ordering` (agregados, VOs, eventos, specifications)
- CQRS com projeções e paginação
- Contract-driven development entre serviços
- Flyway, Docker, perfis por ambiente
- Arquitetura hexagonal no `ordering`
- Modelagem documental no `product-catalog`
- Consulta dinâmica paginada no `product-catalog`
- Índices e busca textual no `product-catalog`
- Aggregation pipeline na listagem — campos derivados no servidor
- Categoria desnormalizada no produto, com propagação por evento assíncrono
- Eventos de domínio no `Product` via `AbstractAggregateRoot`
- Estoque com atualização condicional atômica, coberto por teste de concorrência
- Replica set local e transação multi-coleção, coberta por teste de rollback
- Histórico de movimentação de estoque (`stock_movements`)
- Suíte de integração sobre Testcontainers — não depende mais de infraestrutura de pé
- Cache Redis server-side no catálogo e client-side no `ordering`, com cabeçalhos HTTP e `304`
- Timeout, retry, bulkhead, circuit breaker e fallback nas três integrações de saída
- Health check com Actuator, readiness por dependência essencial e status `DEGRADED`
- Ambiente de teste de carga com k6 — smoke, load e volume, com o compose subindo os quatro serviços
- Imagens de produto em S3 (LocalStack local), com upload direto por URL pré-assinada
- Authorization server emitindo token JWT por `client_credentials`, com 16 escopos granulares
- Os três serviços como resource servers, com escopo por rota e 142 testes travando a matriz
- O `ordering` como OAuth2 client: token por `client_credentials`, cacheado e anexado por interceptor
- Fluxo `authorization_code` com usuário, consentimento granular e refresh token com rotação, persistidos em Postgres
- OpenID Connect: ID token com claims de identidade, `/userinfo`, logout com revogação e sessão em banco
- API de usuários com filtros, paginação, `/me` e anonimização — e auditoria com o autor real, vindo do token
- Cliente público com PKCE, silent refresh por `prompt=none`, e os cinco serviços rodando no compose
- RBAC completo: papel no token, política de client e escopo por papel, e regras de dono do recurso
- Telas próprias de login, logout e consentimento em Thymeleaf, com suíte de fumaça sobre o HTML
- Identidade declarativa em teste (`@WithMockJwt`) e as três camadas de teste de segurança do `ordering`
- Verificação de e-mail e troca de senha por token com hash em banco, orquestrada pelo agregado
- Recursos `/me` em todos os serviços de negócio, com filtro de dono na consulta e anotações por público
- Configuração e segredos no Parameter Store/Secrets Manager (LocalStack), com seed por CSV e chave RSA no cofre
- Service registry Eureka com quatro clients e balanceamento na chamada `ordering → product-catalog`
- API Gateway como porta única (9999): rotas por service ID, CORS global e token validado na borda
- Timeout, retry, circuit breaker (Resilience4j), cache local e rate limit por usuário na ENTRADA, no gateway
- A borda dividida por público: dois gateways com rotas, cache e CORS por cliente, config no Parameter Store
- Os dois frontends no repositório: SPA Angular (PKCE) e BFF server-side (sessão em Redis), com composição na borda
- Cluster Kafka de 3 nós no compose e o primeiro evento de integração real: catálogo → ordering, com key por agregado e `__TypeId__` lógico
- O consumidor reagindo: notification e ECST no mesmo listener, Bean Validation nos dois lados e cache invalidado por evento
- Contratos AsyncAPI dos eventos Kafka: perspectivas send/receive, mensagens compartilhadas e topologia documentada
- Producer resiliente no catálogo: acks=all, idempotência e rollback transacional quando o broker não confirma
- Consumer resiliente no ordering: backoff exponencial, DLT por tópico e idempotência de negócio em tabela
- Outbox com polling publisher no ordering (o checkout assíncrono com 202 e Listen to Yourself da Fase 41 foi removido na Fase 44)
- Workflow coreografado pedido → fatura → pagamento → pedido pago entre ordering e billing, com `OrderPaid` publicado para o catálogo
- Saga coreografada completa entre ordering, billing e catálogo na Fase 43 — removida do código na Fase 44 para a orquestração; ficaram as operações de trabalho (fatura, estorno, reserva) e os eventos de produto no carrinho
- Serviço `notifications` iniciado na Fase 45: contratos, esqueleto em portas e validação do HTML do template com jsoup, render com Thymeleaf, envio por SMTP e as APIs de cadastro de templates e de envio, protegidas por JWT e escopo, registrado no Eureka e roteado pelo gateway-admin, consumindo o `SendEmail` pelo Kafka com retry e DLT e recebendo do ordering, pela outbox, o e-mail de cada pedido realizado (idempotência ainda não existe)
- Módulo de relatórios iniciado na Fase 46: os três tipos de relatório e as primeiras métricas respondidas por cada serviço dono do dado (vendas e totais no ordering, pagamentos no billing); o serviço insights e o reporting database preparados para os estratégicos; o banco de relatórios por streaming ainda não existe

**Próximos passos naturais:**
- **Outbox no billing** — hoje `InvoiceIssued` e `InvoicePaid` saem after-commit; falha no Kafka depois do commit é só logada e o workflow trava em silêncio
- **Guardar o `capture()` contra reentrega** — `processPayment` não checa o status antes de cobrar; retry de timeout ou duplicata do `InvoiceIssued` cobra de novo
- ~~**Publicar `InvoiceCanceled`**~~ — feito na Fase 43; pagamento recusado agora cancela o pedido
- **Cancelar fatura vencida pelo domínio** — o `billing-scheduler` faz `UPDATE` direto e não publica `InvoiceCanceled`; o pedido da fatura expirada nunca é cancelado
- ~~**Anotar o `StockMovementEventListener`**~~ e ~~**voltar o `equals` do `Product` para `callSuper = false`**~~ — corrigidos durante o módulo, junto com o `StockServiceTest`
- **Salvar a fatura no `refundByOrderId`** — sem `save`, o `InvoiceCanceledEvent` não é publicado e o pedido estornado fica `PAID` para sempre
- **Tirar o estorno de dentro da transação e torná-lo idempotente** — hoje é HTTP dentro de `@Transactional`, e um `StockReservationRejected` duplicado estorna duas vezes
- **Testar a corrida na reserva** — dois pedidos pela última unidade caem num `UnexpectedRollbackException` que hoje acerta por acidente
- **Alinhar a key dos eventos de reserva** — o contrato diz `reservationId`, o código publica `orderId`
- **Duplicata como sucesso, não DLT** — `UNIQUE (order_id)` no billing e `OrderStatusCannotBeChanged` no ordering mandam reentregas legítimas ao DLT
- **Entregar a senha temporária** — hoje ela vai para o stdout por `System.out.println` e não chega a ninguém; o usuário criado pela API não consegue logar
- **Ligar o PKCE também no client confidencial** — o admin já usa; o `algashop-ecommerce-web` segue com `require-proof-key: false`
- **Enviar o e-mail depois do commit** — hoje o `@Async` dispara antes, e o link pode chegar antes do token existir
- **Testar o fluxo de senha** — token, expiração, reuso e ativação foram provados só por `curl`
- **Levar o `@WithMockJwt` para catálogo e billing** — hoje só o `ordering` tem identidade declarativa em teste
- **Tirar o Font Awesome do CDN** — dependência de terceiro na tela de login
- **Um teste que valide as duas tabelas de política em conjunto** — foi a lacuna entre elas que quebrou a loja
- **Permitir back-office fazer pedido em nome do cliente** — hoje `verifyCanOrderFor` exige ser o próprio
- **Fazer `prompt=none` responder `login_required`** — hoje ele redireciona para `/login` e o iframe da SPA fica em silêncio
- **Claim explícito de tipo de token** — hoje "máquina ou pessoa?" é deduzido comparando `aud` e `sub`
- ~~**Pôr o authorization server no compose** — no perfil `docker` o `ordering` não alcança o issuer~~ — no compose desde a Fase 26; com healthcheck desde a Fase 36
- **Validar audiência (`aud`)** — hoje um token vale em qualquer um dos três serviços
- **Verificar a origem do webhook do FastPay** — ele muda estado de fatura sem autenticação nenhuma
- ~~**Persistir a chave de assinatura** — hoje cada reinício invalida todo JWT emitido~~ — resolvido pela metade no módulo de segredos centralizados: a chave vem do Secrets Manager e sobrevive ao restart do auth server, mas ainda é regenerada quando o LocalStack é recriado ([detalhes](../05-seguranca/13-segredos-centralizados-e-chave-rsa.md))
- ~~**`authorization_code` + PKCE e um usuário de verdade** — o fluxo com pessoa ainda não existe~~ — existe desde as Fases 23-28, e a Fase 36 pôs os dois modelos lado a lado: SPA pública com PKCE e BFF confidencial com sessão
- **Testes para imagens e storage** — hoje são zero, e o `StorageProviderFakeImpl` existe exatamente para isso sem ser usado por nenhum
- **Recolher objetos órfãos no bucket** — entre autorizar e reivindicar, o arquivo pode ficar sem dono
- **Tirar as duas chamadas HTTP de dentro da `@Transactional` do `buyNow`** — o `billing` já fez o equivalente na Fase 16
- **Declarar o pool do Hikari** e redimensionar os `@ConcurrencyLimit` a partir de medição, não do default
- **Teste automatizado do cache** — hoje nenhum `*IT` exercita `@Cacheable`/`@CacheEvict`, e a corretude depende de leitura de código
- Métrica de taxa de acerto do cache (`keyspace_hits`/`keyspace_misses` existem e ninguém coleta)
- Cache nos perfis `docker` e `production`, que hoje rodam sem nenhum
- ~~Mensageria real entre serviços~~ — parcialmente resolvida na Fase 38: os eventos de produto atravessam via Kafka (catálogo → ordering); a categoria, o estoque e tudo no `ordering` seguem internos ao processo
- Retentativa, dead letter e reconciliação para a propagação da categoria e para os eventos de estoque
- ~~**Outbox para o evento que precisar sair do serviço**~~ — paga na Fase 41: outbox completa no `ordering` (comando de checkout e OrderPlaced saem por ela); o catálogo escolheu transação estendida como desenho alternativo consciente. Pendências novas da própria outbox: replay do `failedAt`, notificação dos pedidos V2, ~~consumidor para `ordering.order.events`~~ (o billing passou a consumir na Fase 42)
- Endpoint de histórico de movimentação (a coleção existe e ninguém a lê)
- Contratos Spring Cloud Contract para `/restock` e `/withdraw`
- Perfis `docker-env` e `production-env`, hoje referenciados e inexistentes
- Reordenar os estágios do pipeline: paginar **antes** do `$project`
- Índices na coleção `categories` (hoje a busca por nome é varredura com regex)
- Devolver `brand` à busca por termo (`@TextIndexed`) e tirar o índice que ficou órfão
- Testes do pipeline e um que afirme `IXSCAN` no `explain` (o agregado `Product` já tem o seu)
- ~~Autenticação~~ — começou na Fase 20, chegou aos resource servers na 21 e à auditoria na 25: o `UUID` aleatório deu lugar ao `sub` do token
- Observabilidade — tracing distribuído, métricas (a começar por `hikaricp.connections.pending` e `tomcat.threads.busy`), log estruturado

---

## O padrão que se repete

Olhando as trinta fases em conjunto, a ordem foi sempre a mesma:

```
domínio → testes → persistência → API → contrato → infraestrutura → refatoração
```

Nunca o contrário. A tecnologia entrou depois que o problema estava entendido, e cada refatoração grande só aconteceu com rede de testes por baixo.

A Fase 14 é a primeira em que a seta chegou até o fim da linha: o requisito de domínio não parou na persistência, foi até o `docker-compose`. E foi lá que a segunda metade da frase cobrou o preço — a rede de testes existia, mas a mudança de infraestrutura a desligou sem avisar. **Ter teste e rodar teste são coisas diferentes**, e a diferença só aparece quando o chão se move.
