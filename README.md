# Simulador de Carteira

Simulador **educacional** de carteira de investimentos com estatística e probabilidades: risco, retorno, correlação, índice de Sharpe e simulação de Monte Carlo.

> ⚠️ Projeto de estudo e simulação. Nada aqui é recomendação de investimento. Ninguém prevê a bolsa com certeza — o objetivo é estimar probabilidades e riscos a partir do histórico, e mostrar cenários possíveis em vez de um número mágico. Recomendação de investimento para terceiros no Brasil é atividade regulada pela CVM.

## O que ele faz (MVP)

1. **Perfil do usuário** — questionário rápido (objetivo, prazo, aporte mensal, tolerância a queda) que classifica o perfil em conservador, moderado ou arrojado.
2. **Análise de ativos** — retorno histórico, volatilidade, maior queda registrada e dividendos de cada ativo.
3. **Montador de carteira** — o usuário escolhe ativos e pesos; o sistema calcula retorno esperado, risco total, Sharpe e concentração.
4. **Simulação de futuro** — Monte Carlo com cenários pessimista, provável e otimista, cada um com sua probabilidade.

## Stack

Escolhida pelo que funciona melhor para este projeto — cálculo estatístico sério no back-end e gráficos interativos no front:

- **Back-end:** Python 3.12 + FastAPI, com `numpy`/`pandas` para a matemática
- **Front-end:** React + Vite + TypeScript, gráficos com Recharts
- **Banco:** PostgreSQL (via Docker Compose), SQLAlchemy + Alembic
- **Dados:** API [brapi.dev](https://brapi.dev) para cotações da B3, com cache no banco; `yfinance` para dados internacionais numa fase posterior
- **Qualidade:** pytest no back, Vitest no front, Ruff para lint/format, CI no GitHub Actions

## Estrutura prevista

```text
backend/    API FastAPI + módulo de estatística (puro, testável)
frontend/   React + Vite + TypeScript
docs/       Plano, decisões e matemática
docker-compose.yml
```

## Roadmap

- [ ] **Fase 0 — Fundação:** monorepo, Docker Compose, CI, esqueleto da API e do front
- [ ] **Fase 1 — Dados:** cotação histórica de ~10 ativos da B3 salvas no PostgreSQL
- [ ] **Fase 2 — Estatística:** retorno, volatilidade, drawdown e correlação, com testes
- [ ] **Fase 3 — Carteira:** montador com risco, retorno esperado e Sharpe
- [ ] **Fase 4 — Monte Carlo:** gráfico de cenários com probabilidades
- [ ] **Fase 5 — Perfil:** questionário com carteira-modelo educacional por perfil

Detalhes, matemática e critérios de aceite em [`docs/PLANO.md`](docs/PLANO.md). Instruções para agentes de código em [`CLAUDE.md`](CLAUDE.md).

## Autor

Dhiego Rodrigues das Neves — estudante de Análise e Desenvolvimento de Sistemas (USJT).
