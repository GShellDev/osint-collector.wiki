# Integração com outros sistemas

> Espelho de leitura de `docs/INTEGRATION.md` no repositório principal, que é a fonte de verdade. Exemplos em `examples/`.

## 1. API programática (recomendada)
Superfície pública tipada em `src/index.ts`: `createCollectorSystem({ userAgent, sinks, collectors })` devolve `collect`, `collectAll`, `registerCollector` e `listCollectors`. Sem `sinks`, o destino é memória e os registros voltam em `resultado.records`. `collectAll` interrompe no primeiro erro; para erro por alvo, chame `collect` alvo a alvo.

## 2. CLI com saída para pipe (stdout)
Um registro JSON por linha no stdout; relatório no stderr. Sem memória entre execuções — o consumidor deduplica pelo `id`.

## 3. Webhook
POST JSON de cada registro novo, `Authorization: Bearer` quando `authEnv` informado, timeout de 10s. Receptor idempotente pelo `id`. Falha de entrega é erro visível; retry/fila são do receptor nesta fase.

## 4. Arquivo JSONL
Destino padrão da CLI (`data/records.jsonl`), deduplicado entre execuções. Formato: [[Arquitetura]].

## O que não existe (ainda)
Servidor HTTP/MCP (gatilho: consumidor que não pode importar a biblioteca nem receber webhook, ADR 0005), agendamento embutido (use cron/systemd) e retry/fila de entrega.