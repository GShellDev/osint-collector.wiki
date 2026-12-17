# Adaptadores — guia

> Espelho de leitura de `docs/ADAPTERS.md` no repositório principal, que é a fonte de verdade. Visão geral em [[Arquitetura]]; consumo em [[Integração]].

Prefira o coletor mais simples que resolve: feed ou API antes de página; página antes de browser.

## Criar um adaptador coletor
1. Justifique a fonte: pergunta que responde, é pública, termos permitem coleta automatizada? Registre a avaliação Admiralty inicial ([[Metodologia-OSINT]]).
2. Implemente `CollectorPort` (`name`, `version`, `description`, `async *collect(target, ctx)`).
3. Use só `ctx.http` para requisições — é onde vivem robots.txt, rate limiting, timeout e User-Agent. Nunca `fetch` direto num coletor (exceção documentada: adaptador `browser`, ADR 0004).
4. Sem bypass: 401/403/429 e bloqueios anti-bot são erros reportados.
5. Segredos por ambiente: receba o nome da variável em `options.authEnv`; a chave nunca aparece em código ou registro.
6. Registre via `createCollectorSystem({ collectors: [...] })` ou `registerCollector`. Nome duplicado é erro.
7. Documente opções, exemplo, limites e termos da fonte.
8. Teste sem rede, com fixtures locais.
9. Versione: mudou a extração, suba a `version` (vai gravada em cada registro).

Exemplo executável: `examples/coletor-customizado.mjs`.

## Criar um adaptador de saída
Implemente `RecordSinkPort` (`knownIds()` + `append(record)`): `append` idempotente pelo `id`, falha de entrega é erro propagado, segredo só via ambiente.

## Substituir o adaptador HTTP
Implemente `HttpPort` mantendo as salvaguardas (ADR 0003). Relaxar alguma exige ADR novo.