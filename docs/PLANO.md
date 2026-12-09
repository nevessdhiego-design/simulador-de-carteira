# Plano do projeto — Simulador de Carteira

Revisão do plano original de 07/12/2026, feita em 08/12/2026 para dar início ao repositório e às primeiras tarefas. Stack escolhida pelo melhor para este projeto, sem obrigação de repetir os outros repositórios do Dhiego.

## Conceito

Simulador inteligente de carteira, educacional: usa estatística e probabilidades para ajudar o usuário a entender risco, retorno e cenários possíveis ao montar uma carteira. Nunca promete ganho nem "prevê" a bolsa; apresenta probabilidades e riscos estimados a partir do histórico.

## Decisões de arquitetura

1. **Back-end Python + FastAPI:** a matemática (numpy/pandas, Monte Carlo, otimização) vive em Python. O módulo de estatística é puro e separado da API, para ser testado sem web nem banco.
2. **Front-end React + Vite + TypeScript:** o coração do produto é visualização interativa (gráficos de cenários, sliders de pesos, matriz de correlação). React com Recharts entrega isso melhor que JS puro e ainda valoriza o portfólio.
3. **PostgreSQL via Docker Compose:** séries históricas de cotações são dados relacionais clássicos; Postgres aguenta o crescimento (mais ativos, mais anos, usuários) sem migração depois. SQLAlchemy + Alembic para esquema versionado.
4. **Cache de dados no banco:** a brapi.dev é fonte de ingestão, não dependência em tempo de execução. A API lê do Postgres; um job/comando atualiza as cotações.
5. **Qualidade desde o início:** pytest (back), Vitest (front), Ruff, CI no GitHub Actions rodando testes e lint em todo PR.
6. **Aviso educacional desde o dia 1:** README e telas deixam claro que é simulação/estudo, não recomendação (CVM).

## Matemática (ordem de estudo e implementação)

1. **Retorno e volatilidade** — média e desvio-padrão dos retornos históricos (log-retornos diários, anualizados).
2. **Correlação e covariância** — diversificação é misturar ativos que se movem de forma diferente.
3. **Índice de Sharpe** — retorno excedente dividido pelo risco. Definir a taxa livre de risco usada (ex.: CDI/Selic aproximada) e documentar.
4. **Monte Carlo** — milhares de futuros sorteando retornos (começar com distribuição normal a partir de média/volatilidade da carteira; depois avaliar bootstrap dos retornos históricos). Saída: percentis e probabilidade de atingir metas.
5. **Fronteira eficiente (Markowitz)** — combinação de maior retorno para o menor risco; avaliar `PyPortfolioOpt` só nesta fase.
6. **Backtest** — testar no passado com cuidado contra autoengano: sempre fora do período usado para criar a regra.

## Fases e critérios de aceite

### Fase 0 — Fundação
- Monorepo `backend/` + `frontend/`, Docker Compose subindo Postgres + API + front.
- Endpoint de health check; página inicial simples no front consumindo a API.
- CI no GitHub Actions: lint + testes do back e do front em todo PR.
- README com instruções de como rodar localmente.

### Fase 1 — Dados
- Ingestão de cotação histórica (pelo menos 2 anos, diária) de ~10 ativos conhecidos da B3 via brapi.dev.
- Esquema: ativos e cotações (data, abertura, máxima, mínima, fechamento ajustado, volume), com migração Alembic.
- Comando/job de atualização idempotente (rodar de novo não duplica).
- Testes com fixtures, sem depender da API ao vivo.

### Fase 2 — Estatística
- Módulo Python puro: retorno médio anualizado, volatilidade anualizada, maior queda (drawdown) e matriz de correlação.
- Testes unitários com séries sintéticas de resultado conhecido.
- Tela de análise de ativos com métricas e gráfico de preço normalizado.

### Fase 3 — Carteira
- Montador: escolher ativos e pesos (somando 100%), com sliders.
- Retorno esperado, volatilidade da carteira (via covariância), Sharpe e alerta de concentração.
- Testes das fórmulas com carteira de 2 ativos calculada à mão.

### Fase 4 — Monte Carlo
- Simulação com aporte mensal opcional, prazo em anos e N caminhos configurável.
- Gráfico com faixas de percentis (ex.: 10/50/90) e probabilidade de atingir um valor-alvo.
- Semente fixa opcional para resultado reproduzível nos testes.

### Fase 5 — Perfil
- Questionário curto → perfil conservador/moderado/arrojado.
- Carteira-modelo educacional por perfil, com aviso claro de simulação.
- Nenhuma linguagem de recomendação personalizada.

## Fora do escopo do MVP

- Login/contas de usuário, dinheiro real, ordens de compra/venda.
- Machine learning (`scikit-learn`) — só depois do MVP funcionando.
- Dados internacionais (`yfinance`) — fase posterior.
- App mobile nativo — web responsiva basta.

## Referências de produto

Status Invest e Fundamentus (indicadores), TradingView (gráficos). Diferencial: simulação probabilística simples de entender.
