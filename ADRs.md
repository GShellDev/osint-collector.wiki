# ADRs — registros de decisão arquitetural

> Índice e resumo. A fonte de verdade são os arquivos em `docs/adr/` no repositório principal.

| ADR | Decisão | Resumo |
|---|---|---|
| 0001 | Arquitetura modular com coletores plugáveis | Núcleo único e coletores atrás de interface comum; coletor novo é aditivo e não contorna proveniência/salvaguardas. |
| 0002 | Armazenamento local em JSONL | Registros acrescentados fora do Git, deduplicação por `id`, nunca editados. Gatilhos para banco: leitura lenta, consultas ad-hoc, escrita paralela. |
| 0003 | Salvaguardas responsáveis de coleta | robots.txt, rate limiting, User-Agent identificável, só hosts públicos, nenhum bypass, chaves só via ambiente. |
| 0004 | Coleta via browser com Playwright | Chromium headless para páginas com JavaScript, só páginas públicas, robots.txt antes de navegar, bloqueio anti-bot encerra sem contorno. |
| 0005 | Portas e adaptadores e integração | Hexagonal explícita, três portas com uso real, API/stdout/webhook como integração. |

Ver [[Arquitetura]] e [[Metodologia-OSINT]].