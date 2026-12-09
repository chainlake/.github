# Chainlake

**An Open Data & AI Platform**  
From raw data to intelligent insights.

Chainlake is the umbrella for two independent open-source projects:
**RPCStream** and **SemaQuery**. Use either on its own; together they sketch a
broader open data platform. They are not presented here as a single integrated
runtime.

Blockchain is an important initial use case, not the definition of the platform.

## Projects

| Project | Category | What it does | Status | Source |
|---|---|---|---|---|
| **RPCStream** | RPC-native real-time blockchain data ingestion engine | Streams EVM-compatible blockchain data directly from RPC providers into Kafka, Parquet/S3, or Databricks Unity Catalog. | Available · self-hosted | [chainlake/rpcstream](https://github.com/chainlake/rpcstream) |
| **SemaQuery** | Semantic-layer-driven Agentic BI platform | Turns natural-language questions into semantically grounded SQL, charts and interactive dashboards. | Available · self-hosted; hosted app in private beta | [chainlake/semaquery](https://github.com/chainlake/semaquery) |

### RPCStream

- Direct ingestion through EVM RPC providers
- EVM-compatible networks — EVM adapters only today
- Real-time blocks, transactions, logs and traces
- Historical backfill over block or date ranges
- Kafka with Avro and Schema Registry
- Parquet directly into S3-compatible storage
- Databricks Unity Catalog delivery
- Checkpoints, watermarks, DLQ, retry and replay
- Kubernetes deployment and operational telemetry

Low-latency ingestion is the design target. In a tested environment, validated
end-to-end latency was approximately **5 seconds**; sub-second latency is not
claimed as a demonstrated result.

### SemaQuery

- Natural language → AI Agent → SLayer semantic compilation → SQL → query execution → charts → dashboards
- Semantic models, measures, dimensions and relationships
- PostgreSQL, MySQL and ClickHouse connectivity
- Automated chart generation and interactive dashboards
- Inspectable semantic plans, tool calls and compiled SQL

The defining idea is the semantic compilation layer: SLayer sits between the
AI Agent and SQL generation, so answers are grounded in reusable business
definitions rather than prompt-generated SQL alone.

## How the pieces fit

```mermaid
flowchart LR
    subgraph RPC["RPCStream · Available"]
        R1[EVM RPC providers] --> R2[RPCStream runtime]
        R2 --> R3[Kafka + Avro]
        R2 --> R4[Parquet / S3]
        R2 --> R5[Databricks Unity Catalog]
    end

    subgraph SQ["SemaQuery · Available"]
        S1[Natural-language question] --> S2[AI Agent]
        S2 --> S3[SLayer semantic compilation]
        S3 --> S4[SQL generation]
        S4 --> S5[Query execution]
        S5 --> S6[Charts / interactive dashboards]
    end
```

RPCStream and SemaQuery are independent today. A native RPCStream → SemaQuery
hand-off is **planned**, not shipped.

## Platform direction

The broader Chainlake architecture is:

```mermaid
flowchart LR
    A[Data Sources] --> B[Ingestion & Integration]
    B --> C[Data Storage]
    C --> D[Semantic Understanding]
    D --> E[AI-powered Analytics]
```

Status by area:

| Area | Status |
|---|---|
| EVM RPC ingestion, Kafka, Parquet/S3, Databricks | Available |
| PostgreSQL / MySQL / ClickHouse connectivity | Available |
| SLayer semantic compilation and AI Agent analytics | Available |
| Additional EVM networks | Planned |
| Non-EVM adapters | Planned |
| Data preparation, notebooks, pipeline authoring | In Development |
| Native RPCStream → SemaQuery hand-off | Planned |

## Philosophy

Raw data is abundant.

Semantic understanding is scarce.

Chainlake exists to close that gap: reliable ingestion, understandable data
models, and AI-powered analytics that can show their work. The goal is to make
the line between **available**, **in development**, and **planned** as clear as
the architecture itself.

## Long-term vision

> Extractor → Semantic Layer → Semantic State → Intelligence Layer

The long-term goal is a reusable data substrate for analytics, AI and
machine-learning systems — built on open-source components, not a single
locked-in runtime.

## License

RPCStream and SemaQuery are MIT-licensed. See each repository for details.
