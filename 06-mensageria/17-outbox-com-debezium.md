# Outbox com Debezium: o log do Postgres publica, não o dispatcher

> **Em uma frase:** a mensagem continua nascendo na tabela `outbox`, na mesma transação do pedido. Mas quem a leva ao Kafka agora é o **Debezium**, lendo o **WAL** do Postgres, e não mais o `OutboxDispatcher` consultando a tabela de minuto em minuto. Como o WAL já guarda o INSERT, a linha é **apagada na mesma transação** em que nasce, e a tabela fica sempre vazia.

⬅️ Anterior: [Dashboard de visão geral no Metabase](../08-relatorios/22-dashboard-de-visao-geral-no-metabase.md) · ➡️ Próximo: [Segredos nos conectores e health check do LocalStack](../08-relatorios/23-segredos-nos-conectores-e-health-check-do-localstack.md) · 📓 [Diário de bordo](./99-diario-de-bordo.md) · 🧭 Trilha: [README](../README.md#trilha-de-leitura)

> **Leia antes:** [Outbox](./08-outbox.md) (o porquê da tabela), [CDC: capturar as mudanças](../08-relatorios/06-cdc-captura-de-mudancas.md) (por que ler o log) e [Extraindo pedidos com Debezium](../08-relatorios/10-extraindo-pedidos-com-debezium.md) (publication, slot e snapshot).

---

## O problema

A [outbox](./08-outbox.md) resolveu o *dual-write*: pedido e mensagem entram no **mesmo commit**. Faltava a segunda metade, levar a linha ao Kafka. Quem fazia isso era o `OutboxDispatcher`, por **polling**:

- **Latência:** a mensagem esperava até o próximo `poll-interval` (1 minuto) para sair.
- **Carga à toa:** o dispatcher lia a tabela a cada ciclo, mesmo sem nada para enviar.
- **Código de infraestrutura no serviço:** lock entre instâncias (`batch-deadline`), retry com `attempts` e `next_attempt_at`, `failed_at`, bloqueio por aggregate para manter a ordem e a consulta contra *starvation* ([doc 08](./08-outbox.md)).
- **Limpeza:** a linha só saía da tabela depois de enviada. Uma falha prolongada fazia a tabela crescer.

Tudo isso é código que o ordering mantém e que não tem nada a ver com pedido.

## A ideia: ler o log em vez da tabela (*transaction log tailing*)

O Postgres já escreve **toda** mudança commitada no **WAL**, na ordem do commit. É dele que o banco se recupera de uma queda. O Debezium já lê esse log para copiar dados ao `insights` ([doc 10 de relatórios](../08-relatorios/10-extraindo-pedidos-com-debezium.md)). A mesma peça pode ler as linhas da `outbox`.

Na frente do conector entra o SMT **EventRouter** do Debezium, feito exatamente para outbox. Ele transforma a **linha** numa **mensagem**:
- o tópico vem de `channel_name`;
- a key vem de `aggregate_id`;
- o valor vem de `payload`;
- os headers vêm das outras colunas.

### Por que apagar a linha logo depois de gravar

O Debezium não lê a tabela; lê o **log**. Quando o INSERT foi commitado, ele já está no WAL, e o **slot de replicação** garante que o Postgres não descarta esse trecho até o conector confirmar a leitura. Então:

- a linha não precisa ficar na tabela para ser publicada;
- **gravar e apagar na mesma transação** deixa a tabela sempre vazia, sem job de limpeza e sem índice crescendo;
- o DELETE também vai para o WAL, mas o EventRouter **ignora** delete (e o `tombstones.on.delete: false` impede que ele vire uma mensagem vazia).

É isso que o `delete-after-record: true` liga.

## O fluxo

```mermaid
sequenceDiagram
    participant C as Checkout (ordering)
    participant DB as Postgres (ordering)
    participant W as WAL + slot cdc_ordering_outbox
    participant D as Debezium (cdc.source.ordering.outbox)
    participant K as Kafka
    C->>DB: BEGIN; INSERT pedido; INSERT outbox; DELETE outbox; COMMIT
    DB->>W: o commit grava INSERT e DELETE no log, na ordem
    D->>W: lê pela publication cdc_ordering_outbox (só public.outbox)
    D->>D: EventRouter: INSERT → mensagem; DELETE → ignorado
    D->>K: tópico = channel_name, key = aggregate_id, headers das colunas
    D->>W: confirma o LSN; o Postgres pode descartar o trecho
```

## Como funciona no AlgaShop

### 1. O ordering: gravar e apagar

`OutboxRecorder.record()` continua igual até o `save`. Depois:

```java
repository.save(outboxMessage);
if (outboxProperties.isDeleteAfterRecord()) {
    repository.deleteMessage(outboxMessage.getId());
}
```

- O `save` de um `Persistable` novo é um *persist*: o INSERT fica pendente no Hibernate.
- O `deleteMessage` é JPQL `@Modifying`. Antes de rodar uma consulta, o Hibernate faz **flush** do que está pendente. Por isso o INSERT chega ao banco **antes** do DELETE, e os dois ficam no WAL nessa ordem.
- Tudo dentro da transação do checkout (`Propagation.MANDATORY`). Se o pedido fizer rollback, nem o INSERT nem o DELETE existem no log.

No `application-development-env.yaml`:

```yaml
outbox:
  enabled: true              # continua gravando na tabela
  delete-after-record: true  # o Debezium publica: apaga na mesma transacao
  dispatcher:
    enabled: false           # o polling sai de cena
```

### 2. A trava: uma forma de publicar, nunca as duas

Com `delete-after-record` ligado, a linha some antes de o dispatcher conseguir lê-la. Ligar os dois juntos não dá erro nenhum: o dispatcher só fica girando em vão, e quem parece estar garantindo o envio, na verdade, não está. Por isso o `OutboxProperties` ganhou uma validação:

```java
@AssertTrue(message = "... delete-after-record ... e dispatcher.enabled ... nao podem estar ligados juntos ...")
public boolean isConfigurationConsistent() {
    return !(deleteAfterRecord && dispatcher != null && dispatcher.isEnabled());
}
```

Como a classe já é `@Validated`, o serviço **não sobe** com essa combinação, e o erro diz o motivo.

| `delete-after-record` | `dispatcher.enabled` | Quem publica | Vale? |
|---|---|---|---|
| `false` | `false` | ninguém (grava e para; é o caso dos testes) | ✅ |
| `false` | `true` | o dispatcher, por polling | ✅ |
| `true` | `false` | o Debezium, pelo WAL | ✅ |
| `true` | `true` | — | ❌ não sobe |

### 3. O conector `cdc.source.ordering.outbox`

Fica em `etc/kafka-connect/cdc.source.ordering.outbox.json` (meta) e é aplicado pelo `apply-connectors.sh`, junto com os outros ([doc 13 de relatórios](../08-relatorios/13-automatizando-a-criacao-dos-conectores.md)).

| Chave | Valor | Por quê |
|---|---|---|
| `table.include.list` | `public.outbox` | só a outbox; o resto do banco não interessa a este conector |
| `slot.name` / `publication.name` | `cdc_ordering_outbox` | slot e publication **próprios**: este conector anda no seu ritmo, sem depender dos conectores do `insights` |
| `publication.autocreate.mode` | `filtered` | a publication nasce só com a tabela da lista |
| `snapshot.mode` | `no_data` | **não** reenvia o que já estava na tabela ao criar o conector: só o que for commitado a partir dali |
| `tombstones.on.delete` | `false` | o DELETE da mesma transação não vira uma mensagem vazia no tópico |
| `transforms.outbox.type` | `io.debezium.transforms.outbox.EventRouter` | o SMT que transforma a linha em mensagem |
| `table.field.event.id` | `id` | o id da linha (UUIDv7) |
| `table.field.event.key` | `aggregate_id` | key = aggregate: **mesma partição, mesma ordem** por pedido, como no dispatcher |
| `table.field.event.payload` | `payload` | o JSON já serializado pelo `OutboxRecorder` vira o valor |
| `route.by.field` + `route.topic.replacement` | `channel_name` + `${routedByValue}` | o tópico é o próprio `channel_name`. O padrão do Debezium seria `outbox.event.<valor>` |
| `table.fields.additional.placement` | `message_type:header:__TypeId__, id:header:idempotency-key, correlation_id:header:kafka_correlationId, reply_topic:header:kafka_replyTopic` | recria os **mesmos headers** que o `OutboxKafkaSender` montava: os consumidores não percebem a troca |
| `key.converter` / `value.converter` | `StringConverter` | key e payload vão como texto puro. O JSON da coluna (`json`) sai como estava, sem envelope de schema |
| `extended.headers.enabled` | `false` | não acrescenta os headers `__debezium.context.*` em cada mensagem |

### 4. Dispatcher × Debezium

| | Dispatcher (polling) | Debezium (log) |
|---|---|---|
| Quando a mensagem sai | no próximo `poll-interval` (até 1 min) | quase na hora do commit |
| Carga no banco | um `SELECT` por ciclo, com ou sem mensagem | lê o log que o banco já escreve |
| Ordem | garantida em código (envio serial por id, bloqueio por aggregate) | a ordem do commit no WAL + key = aggregate |
| Retry | `attempts`, `next_attempt_at`, `failed_at` na tabela | o conector e o slot: se o Kafka cai, a task falha e o WAL espera no slot |
| Limpeza da tabela | depois do envio | não existe: a linha morre na própria transação |
| Garantia | *at-least-once* | *at-least-once* |
| Código no serviço | dispatcher, sender, lock, retry | só gravar e apagar |

**As duas são *at-least-once*.** Depois de uma queda, o Debezium pode reenviar mensagens que já tinha publicado: ele retoma do último LSN confirmado. Por isso o `idempotency-key` continua sendo o **id da linha**, estável entre reenvios. É ele que os consumidores usam para descartar a duplicata.

## Como aplicar

1. Crie o conector com slot e publication próprios, `snapshot.mode: no_data` e o EventRouter, com `route.by.field` e os headers em `additional.placement`.
2. Aplique (`apply-connectors.sh` ou o container init) e confira o conector `RUNNING` e o slot ativo em `pg_replication_slots`.
3. **Só depois** ligue no serviço `delete-after-record: true` e `dispatcher.enabled: false`.
4. Faça um checkout e confira: a `outbox` com 0 linhas e a mensagem no tópico com a key e os headers de sempre.

## Para lembrar

- O Debezium lê o **log**, não a tabela. Por isso a linha pode morrer na mesma transação.
- Quem guarda a mensagem enquanto o conector está fora é o **slot de replicação**.
- O EventRouter faz da linha uma mensagem: tópico = `channel_name`, key = `aggregate_id`, headers = colunas.
- Uma forma de publicar por vez: `delete-after-record` e `dispatcher` nunca ligados juntos.
- Continua *at-least-once*: o `idempotency-key` estável é o que protege o consumidor.

## Cuidados

- **Nunca ligue `delete-after-record` sem o conector criado.** Sem slot, o Postgres não guarda o WAL para ninguém: a linha é apagada, e a mensagem **se perde sem erro**. A trava cobre só a combinação com o dispatcher; esta ordem é sua.
- **Um slot parado segura o WAL.** Se o conector ficar fora do ar (ou for apagado sem apagar o slot), o Postgres não descarta o log, e o disco cresce. Apagou o conector? Apague o slot (`pg_drop_replication_slot`).
- **`snapshot.mode: no_data`** quer dizer que o que já estava na tabela ao criar o conector **não** é enviado. Se houver linhas antigas que o dispatcher não mandou, envie com ele antes de trocar.
- **Headers com valor nulo.** Em mensagem sem saga (eventos e o `SendEmail`), o EventRouter manda `kafka_correlationId` e `kafka_replyTopic` com valor **nulo**; o dispatcher simplesmente não os mandava. Hoje isso não quebra nada: só o billing lê esses headers, só nos comandos da saga (que sempre têm valor), com `required = false` e o `requireHeader` conferindo.
- **O header `id`.** O EventRouter sempre coloca o id da linha num header `id`, além do `idempotency-key`. Os consumidores não o usam.

## Pendências

- **Heartbeat do conector** (`heartbeat.interval.ms` + `heartbeat.action.query`). A outbox fica sempre vazia e só recebe escrita no checkout. Num período sem pedido, mas com escrita em outras tabelas do `ordering`, o slot pode demorar a confirmar o LSN e segurar WAL à toa.
- **Colunas de retry sem uso** no caminho Debezium: `attempts`, `next_attempt_at`, `last_error` e `failed_at` só servem ao dispatcher.
- **Senha do Postgres em texto** no JSON do conector (a mesma pendência dos outros conectores).
- **Sem DLQ do lado do source:** se o EventRouter não conseguir rotear uma linha (por exemplo, `channel_name` nulo), a task falha e a fila inteira para. A coluna é `not null`, o que hoje evita o caso.
- **Dois pedidos de teste presos em `RUNNING / INVOICING`** (`0SBPNJK6K28YT` e `0SBPPVGNRKWVY`): o `IssueInvoice` deles foi para a DLT do billing por causa dos dois bugs abaixo (já corrigidos). A saga não tem prazo nem reprocessamento da DLT, então eles ficam parados até alguém agir.
- **O nome `orderItemId`** no item do snapshot carrega o id do **pedido**, nos dois assemblers e no billing. Funciona, mas o nome engana; mudar mexe no contrato.

## Testes

26/11/2026:

| Verificação | Resultado |
|---|---|
| `OutboxPropertiesTest` (novo, sem Spring) | **4 testes, 0 falhas**: as 3 combinações válidas passam; `delete-after-record` + `dispatcher` dá a violação em `configurationConsistent` |
| `./gradlew check` (ordering) | **verde**: 331 unitários, 12 de contrato, 185 de integração, 0 falhas |
| Subida com `delete-after-record` + `dispatcher.enabled=true` | **não sobe**: `APPLICATION FAILED TO START`, `Property: algashop.messaging.outbox.configurationConsistent`, com a mensagem da trava |
| Subida com a configuração do `development-env` | `Started AlgashopApplication in 7.065 seconds`, health `UP`, nenhum `OutboxDispatcher` no log |
| `./gradlew check` (ordering, depois da correção do assembler) | **verde**: 334 unitários (+3 do `OrderSnapshotAssemblerTest`), 12 de contrato, 185 de integração |
| `./gradlew check` (billing, depois da correção do `Address`) | **verde**: 61 unitários (+2 do `AddressTest`), 20 de integração |

### O teste completo: checkout real com o Debezium publicando

Os seis serviços no ar (registry, authorization-server, catálogo, billing, notifications e ordering) e um token de cliente (`john.doe`, papel CUSTOMER) pelo authorization code. Checkout v1 de 1 AuraBook RAM com `GATEWAY_BALANCE`.

| Tentativa | O que aconteceu | Causa |
|---|---|---|
| 1ª | `201`, outbox vazia, 3 mensagens publicadas pelo Debezium; **o `IssueInvoice` foi para a DLT do billing** e a saga parou em `INVOICING` | bug no ordering: o `OrderSnapshotAssembler` passava os argumentos fora de ordem (telefone no `email`, complemento no `number`). O billing rejeitou por Bean Validation |
| 2ª (assembler corrigido) | comando com os campos certos; **o billing tentou 4 vezes e mandou para a DLT** | bug no billing: o `Address` exigia `complement`, que é opcional no contrato. `NullPointerException` |
| 3ª (com complemento, para isolar) | **saga `SUCCEEDED / APPROVING_ORDER`, pedido `READY`** | — |
| 4ª (billing corrigido, **sem** complemento) | **saga `SUCCEEDED / APPROVING_ORDER`, pedido `READY`**, nada novo nas DLTs | — |

Na tentativa que passou, tudo conferido:
- `outbox` com **0 linhas** logo depois do `201` e depois da saga;
- `billing.invoice.commands`: `Billing.IssueInvoiceIntegrationCommand`, key = id do pedido, `idempotency-key` = id da linha, `kafka_correlationId` = `saga_id` da `saga_instance`, `kafka_replyTopic` = `ordering.saga.replies`;
- `product-catalog.stock.commands`: `Stock.ReserveStockIntegrationCommand` com os mesmos headers de correlação;
- `ordering.saga.replies`: `Billing.InvoicePaidIntegrationReply` e `Stock.StockReservationConfirmedIntegrationReply`, com o mesmo `kafka_correlationId`;
- `ordering.order.events`: `OrderPlaced`, `OrderPaid` e `OrderReady` do pedido;
- `notifications.email.commands`: `Notifications.SendEmailCommand`, e o e-mail "Order … received" chegou no Mailpit para `johndoe@email.com`;
- fatura no billing: `PAID`, 335,00, `payer_email` e `payer_address_number` certos.

**Os dois bugs já existiam antes do Debezium.** Eles nunca tinham aparecido porque os testes de integração não comparavam os campos do snapshot um a um, e os roteiros manuais usavam endereço com complemento.
| Conector `cdc.source.ordering.outbox` | `RUNNING`, task `RUNNING`; slot `cdc_ordering_outbox` ativo; publication só com `outbox` |
| Transação no formato do `OutboxRecorder` (2 × INSERT + DELETE num commit, tópico de teste `outbox.debezium.smoke`) | 2 mensagens, **na ordem**, na mesma partição; key `order-smoke-1`; valor = o JSON da coluna; headers `__TypeId__`, `idempotency-key` (= id da linha), `kafka_correlationId` e `kafka_replyTopic` com o valor da linha (e nulos na mensagem sem saga); `outbox` com **0 linhas** no fim |

## Onde ver no código

- `OutboxRecorder` (ordering, `infrastructure.adapters.out.messaging.outbox`): o `deleteMessage` logo depois do `save`.
- `OutboxProperties` (mesmo pacote): `deleteAfterRecord` e a trava `isConfigurationConsistent()`.
- `OutboxPropertiesTest` (ordering, testes, mesmo pacote).
- `application-development-env.yaml` (ordering): `delete-after-record` e `dispatcher.enabled`.
- `etc/kafka-connect/cdc.source.ordering.outbox.json` (meta): o conector.
- `OutboxDispatcher` e `OutboxKafkaSender` (ordering): o caminho antigo, ainda disponível com `dispatcher.enabled: true`.
