# Metodologia OSINT

> Espelho de leitura de `docs/METHODOLOGY.md` no repositório principal, que é a fonte de verdade.

Este sistema implementa a etapa de **coleta** de um processo de inteligência de fontes abertas.

## Ciclo de inteligência
1. **Direção e planejamento** — defina a pergunta, as fontes públicas e a frequência. Fonte sem pergunta não entra.
2. **Coleta** — execução dos coletores com salvaguardas. É a etapa automatizada aqui.
3. **Processamento** — normalização, deduplicação e proveniência (automático).
4. **Análise** — interpretação sobre os registros, sempre voltando à proveniência.
5. **Disseminação** — entrega citando fonte e data de coleta.
6. **Feedback** — fontes que não respondem à pergunta saem; lacunas viram novas fontes.

## Escala Admiralty
Dois eixos independentes: **confiabilidade da fonte** (A totalmente confiável … F não avaliável) e **credibilidade da informação** (1 confirmada … 6 não avaliável). Ex.: `{ "source": "C", "information": 3 }`. A avaliação é do operador; o sistema apenas a transporta.

## Proveniência e cadeia de custódia
Todo registro carrega fonte, URL, instante da coleta (UTC), hash SHA-256 e coletor com versão. Registros são **acrescentados**, nunca editados.

## Limites legais e éticos
- Só fontes públicas, sem login/paywall e sem contornar barreiras. Bloqueio anti-bot encerra a coleta.
- Respeitar termos de uso e `robots.txt`. Na dúvida, não colete.
- LGPD: não coletar dados pessoais sensíveis, minimizar dados pessoais, sem perfilamento de pessoas.
- Direitos autorais: acervo para análise interna; republicar exige licença/base legal.
- Rate limiting por host e User-Agent identificável com contato são obrigatórios.

## OPSEC básico do coletor
User-Agent honesto; chaves só em variáveis de ambiente; acervo (`data/`) fora do Git; registrar decisões de inclusão/exclusão de fontes.