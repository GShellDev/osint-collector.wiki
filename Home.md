# osint-collector — Wiki

Sistema de coleta **OSINT** (Open Source Intelligence) de fontes públicas — web, APIs e feeds — em TypeScript, em arquitetura de **portas e adaptadores** (hexagonal), sem framework web. Cada registro coletado carrega **proveniência obrigatória**: fonte, URL, instante da coleta, hash do conteúdo e coletor com versão.

> **Fonte de verdade:** esta Wiki é um espelho de leitura. A documentação oficial vive em `docs/` no repositório principal; em caso de divergência, vale o repositório.

## Navegação
- [[Arquitetura]] — portas, adaptadores, pipeline e formato do registro
- [[Metodologia-OSINT]] — ciclo de inteligência, escala Admiralty, limites legais/éticos
- [[Adaptadores]] — guia para criar coletor, saída ou adaptador HTTP
- [[Integração]] — API programática, stdout, webhook e JSONL
- [[ADRs]] — índice das decisões arquiteturais

## O que ele faz
- Coletores plugáveis: `rss`, `http-json`, `web-page` e `browser` (Playwright).
- Pipeline único: **coleta → normalização → saída**, com deduplicação por hash e proveniência obrigatória.
- Salvaguardas: respeito a `robots.txt`, rate limiting por host, User-Agent identificável, recusa de hosts privados e **nenhum bypass** de paywall, login, CAPTCHA ou bloqueio anti-bot.
- Integração: API programática tipada, stdout JSON, webhook HTTP POST e arquivo JSONL.

## Estado do projeto
Versão inicial (0.1.0), Node.js ≥ 20. Testes unitários com fixtures locais e testes de integração do coletor browser com Playwright Test.

## Limites desta fase
- Sem banco de dados nem servidor; sem agendamento embutido (use cron/systemd).
- Coleta apenas de fontes públicas, dentro dos termos de uso de cada fonte e da LGPD.