# Ethereum Anomaly Intelligence Pipeline — Fase 2 (Go + Kafka + TimescaleDB)

Repositório correspondente à **Fase 2** do estudo de caso **Ethereum Anomaly Intelligence Pipeline**, explorando coleta de eventos públicos de mempool em **Go**, streaming via **Apache Kafka** e persistência temporal em **TimescaleDB / PostgreSQL**.

> **Aviso de Segurança e Escopo:** Projeto arquitetural em modo somente leitura para estudo de ingestão de dados. Não executa transações reais, flash loans ou operações com carteiras em mainnet. Nunca versione arquivos `.env` ou chaves privadas.

## Arquitetura da Fase 2

```text
Public RPC Stream (read-only) ──► Go Collector (sniper-bot/) ──► Apache Kafka ──► Go Consumer (data-consumer/) ──► TimescaleDB / PostgreSQL
```

## Configuração Local

1. Copie `.env.example` para `.env` e preencha apenas credenciais locais de desenvolvimento.
2. Suba a infraestrutura local com Docker Compose:
   ```bash
   docker compose up -d
   ```

## Continuidade do Estudo de Caso

- **Fase 1 (Protótipo Python + Kafka + Solidity):** [arbitragem-kafka-ia](https://github.com/AlfredoBsantos/arbitragem-kafka-ia)
- **Fases 3–6 (Pipeline JSONL + Isolation Forest + API):** [Projeto_Final_ML](https://github.com/AlfredoBsantos/Projeto_Final_ML)
- **Fase 7 (Dashboard interativo Streamlit):** [alfredo-ml-lab](https://github.com/AlfredoBsantos/alfredo-ml-lab)
