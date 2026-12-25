# RFC-0004: Limite entre telemetria e eventos, e versionamento do DTL

**Status:** PROPOSED
**Data:** 25 de Dezembro de 2026
**Versão:** v1.0
**Altera:** RFC-0001 (passa a v2.1)
**License:** CC BY 4.0

---

## 1. Decisão

Telemetria e eventos DTL seguem caminhos separados e não se substituem.

- **Telemetria** (métricas, traces e logs técnicos) usa OpenTelemetry e pode perder dados.
- **Eventos DTL** usam o SDK OCA e um publicador, e têm valor de registro.

O DTL ganha dois campos opcionais, `schemaVersion` e `spanId`, e uma regra de compatibilidade.

## 2. Qual canal usar

| Pergunta | Canal |
|---|---|
| Quanto, com que frequência? | Métrica |
| Onde o tempo foi gasto? | Trace |
| O que o processo disse, para depurar? | Log técnico |
| O que aconteceu no domínio, e com que desfecho? | `EVENT` |
| Uma narrativa de domínio começou ou terminou? | `LOG` |
| Qual a condição observada de um componente? | `INFRA_STATE` |

Regras:

1. O DTL não tem dialeto de métricas. Contagem e latência são métricas, não eventos.
2. O dialeto `LOG` não substitui o log técnico do serviço.
3. O mesmo fato pode ter um span e um evento. O span mede, o evento registra.
4. Um evento DTL pode ser copiado para o OpenTelemetry (RFC-0001, seção 8). A cópia nunca é o destino que garante o registro.

## 3. Garantia de entrega

| Classe | Exemplo | Garantia |
|---|---|---|
| Evidência | Desfecho de uma operação | Pelo menos uma vez **depois de gravada** na outbox. Uma queda antes da gravação perde o evento |
| Fato crítico | Uso cobrado, ação administrativa | Gravado na mesma transação do domínio, em armazenamento próprio do serviço |

Consumidores devem ser idempotentes pelo `id` do envelope.

Um ambiente pode operar sem publicador de propósito. Nesse caso, a configuração do serviço deve declarar isso, para que a ausência de eventos não pareça falha.

## 4. Correlação

- `traceId` vem do trace ativo, no formato W3C Trace Context. Um valor novo só é gerado quando não há trace.
- `spanId` é opcional e identifica o span ativo no momento do fato.
- `tenantId` identifica a conta dona da operação. No GeoSentinel, é a conta dona da API Key, não o workspace.

## 5. Dados que não entram em eventos

Por padrão, um evento não carrega:

- API Keys, tokens, senhas ou chaves;
- corpo de requisição ou resposta;
- mensagem de exceção;
- geometrias enviadas pelo cliente;
- nome, e-mail ou documento de pessoas.

Use identificadores internos e códigos de erro.

## 6. Versionamento

`schemaVersion` tem a forma `maior.menor`. Ausente equivale a `2.0`.

- **Menor:** inclui campo opcional. Leitores antigos continuam funcionando.
- **Maior:** remove, renomeia ou muda o tipo ou o significado de um campo, ou inclui valor novo em enumeração. Um leitor tipado não sabe interpretar um valor de enumeração que não conhece.

Leitores **devem** ignorar campos desconhecidos em qualquer nível: envelope, payload e contexto.

### Ordem de adoção no SDK de referência

O `gonexar-oca-sdk` 0.2.1 ignora campos desconhecidos no payload, mas recusa os do envelope e do contexto. Um teste com `schemaVersion` e `spanId` falha com `UnrecognizedPropertyException`. A adoção precisa de duas versões:

1. uma versão que aceita campos desconhecidos em todos os níveis;
2. depois de todos os serviços estarem nela, a versão que grava os campos novos.

Sem essa ordem, itens gravados na outbox por uma versão nova seriam recusados pela antiga durante um deploy ou rollback.

## 7. Esquemas

`schemas/v2/` contém um esquema por dialeto, o contexto e o envelope. Eles aceitam eventos 2.0 no formato do SDK 0.2.1 e eventos 2.1. Os arquivos em `schemas/events/` e `schemas/patterns/` descrevem o formato v1 e ficam só como histórico.
