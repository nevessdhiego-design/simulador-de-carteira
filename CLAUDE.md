# Instruções para agentes de código (Claude Code e similares)

Projeto pessoal do Dhiego: simulador educacional de carteira de investimentos. Leia `README.md` e `docs/PLANO.md` antes de começar qualquer tarefa.

## Regras do projeto

- **Educacional, sempre.** Nada de linguagem de recomendação de investimento, promessa de ganho ou "previsão" da bolsa. Toda tela e texto fala em simulação, cenários e probabilidades, com aviso visível.
- **Uma fase por vez**, na ordem do roadmap em `docs/PLANO.md`. Não pule fases nem adicione escopo fora do MVP sem o Dhiego pedir.
- **Stack:** Python 3.12 + FastAPI (`numpy`/`pandas`) no back, React + Vite + TypeScript (Recharts) no front, PostgreSQL via Docker Compose, SQLAlchemy + Alembic. Não troque a stack sem o Dhiego aprovar; dependência nova precisa de justificativa no PR.
- **Matemática com teste:** toda fórmula (retorno, volatilidade, correlação, Sharpe, Monte Carlo) nasce com teste unitário usando série sintética de resultado conhecido. Monte Carlo com semente fixa nos testes. Módulo de estatística puro, sem depender de API ou banco.
- **Dados:** brapi.dev é fonte de ingestão; a API lê do Postgres. Testes não dependem da API ao vivo — use fixtures. Chave de API, se houver, só via variável de ambiente, nunca no código.
- **Qualidade:** pytest, Vitest, Ruff e CI verdes antes de pedir merge. PR pequeno e revisável, descrevendo o que foi feito e como testar.
- **Português** em README, docs, issues e textos da interface. Código e nomes de variáveis em inglês, como de costume.

## Fluxo de trabalho

1. Pegue a issue da fase atual; se não houver, crie a partir de `docs/PLANO.md`.
2. Branch a partir da `main`, commits pequenos e descritivos.
3. Rode testes e lint antes de abrir o PR.
4. Merge só com aprovação do Dhiego (ou do Astolfo revisando a pedido dele).
