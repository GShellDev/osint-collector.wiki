# Arquitetura — portas e adaptadores

> Espelho de leitura de `docs/ARCHITECTURE.md` no repositório principal, que é a fonte de verdade.

O sistema segue a arquitetura de **portas e adaptadores** (hexagonal): um núcleo de domínio isolado define interfaces (portas); tudo que toca o mundo externo é um adaptador que implementa uma porta. O núcleo não importa nenhum adaptador; quem liga as peças é a raiz de composição (`src/composition.ts`). Decisão: ADR 0005 (ver [[ADRs]]).

Um único pipeline serve todos os adaptadores: **coleta → normalização/proveniência → deduplicação → saída**. O que muda por fonte é só o adaptador coletor; normalização, proveniência, deduplicação e salvaguardas são do núcleo e da porta HTTP — um adaptador novo não consegue contorná-los.

## Núcleo (`src/core/`, sem I/O concreto)
- `types.ts` — tipos de domínio: `RawItem`, `NormalizedRecord`, `CollectionTarget`, `Reliability`
- `ports.ts` — portas: `CollectorPort`, `RecordSinkPort`, `HttpPort`
- `pipeline.ts` — normalização com proveniência, hash, deduplicação
- `hash.ts` — SHA-256 e normalização de conteúdo

## Portas
- `CollectorPort` (entrada): `collect(target, ctx): AsyncIterable<RawItem>`
- `RecordSinkPort` (saída): `knownIds()` + `append(record)`
- `HttpPort` (saída): `get(url, init?)` com salvaguardas, entregue aos coletores via `ctx.http`

Só existem portas com uso real. CLI e API são chamadores do sistema montado pela composição.

## Adaptadores (`src/adapters/`)
- Coletores `rss`, `http-json`, `web-page`, `browser` — uma fonte por diretório, com README próprio
- `http/` — cliente único: robots.txt, rate limiting, timeout, User-Agent, recusa de hosts privados
- `storage/jsonl/` — arquivo JSONL com deduplicação entre execuções
- `output/` — `MemorySink`, `StdoutSink`, `WebhookSink`, `CompositeSink`
- `cli/` e `config/` — entrada e configuração de fontes

Guia: [[Adaptadores]]. API pública: [[Integração]].

## Registro normalizado
Cada registro carrega `id` estável (hash de fonte + URL + conteúdo), fonte, coletor com versão, `collectedAt`, título, conteúdo normalizado, `contentHash` e avaliação Admiralty opcional (ver [[Metodologia-OSINT]]). Conteúdo alterado gera registro novo; o histórico fica preservado.

## Escala e evolução
Decisões mínimas com gatilho de evolução em ADR: JSONL em vez de banco (0002), sem servidor HTTP/MCP nem agendador embutido (0005), parsers próprios sem dependências, Playwright só no adaptador browser com import dinâmico.