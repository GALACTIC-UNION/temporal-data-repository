# Temporal Data Repository

![CI](https://github.com/GALACTIC-UNION/temporal-data-repository/actions/workflows/ci.yml/badge.svg)  ![Python](https://img.shields.io/badge/python-3.11+-blue)  ![License](https://img.shields.io/badge/license-MIT-green)

> High-throughput time-series data store and analytics platform for OCN temporal systems

The **Temporal Data Repository** is the centralised time-series data platform for all OCN
temporal-systems projects. It provides an ingestion layer, a queryable store, and analytics
APIs that serve as the shared data backbone for `temporal-field-generator`,
`rapid-materials-aging-chamber`, `predictive-maintenance-arena`, and
`chronon-energy-converter`.

## Core Features

| Feature | Detail |
|---|---|
| **High-throughput Ingestion** | 10 M events/s via Apache Arrow Flight |
| **Columnar Storage** | Parquet + Delta Lake for efficient time-range scans |
| **Query API** | SQL (DuckDB), Python SDK, REST |
| **Retention Policies** | Tiered hot / warm / cold storage with configurable TTL |
| **Streaming Analytics** | Apache Flink jobs for sliding-window aggregations |
| **Access Control** | Row-level security, field-level encryption (AES-256-GCM) |

## Quick Start

```bash
git clone https://github.com/GALACTIC-UNION/temporal-data-repository.git
cd temporal-data-repository
pip install -r config/requirements.txt
docker compose -f config/docker-compose.dev.yml up -d
python src/ingest.py --source config/sources/local_demo.yaml
```

## Project Structure

```
temporal-data-repository/
├── src/
│   ├── ingestion/        # Arrow Flight, Kafka, REST ingest adapters
│   ├── storage/          # Parquet / Delta Lake writers & compaction
│   ├── query/            # DuckDB engine + REST API layer
│   ├── streaming/        # Flink pipeline definitions
│   └── ingest.py         # CLI entry point
├── docs/
│   ├── schema-registry.md
│   ├── query-guide.md
│   └── ops/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── config/
│   ├── sources/
│   ├── docker-compose.dev.yml
│   └── requirements.txt
└── .github/workflows/ci.yml
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Part of the [GALACTIC-UNION](https://github.com/GALACTIC-UNION) · Omniscient Civilization Nexus (OCN) ecosystem.*
