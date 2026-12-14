# Awesome-Custom-Telemetry-Dashboards

## Top Custom Telemetry & Dashboards Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Custom Observability Dashboards, Real-Time Time-Series Visualization, OpenTelemetry Analytics, Metrics-Logs-Traces Correlation & Dashboard-as-Code*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Custom Telemetry & Dashboards**. These tools ingest custom application metrics, OpenTelemetry signals, structured logs, and distributed traces to render real-time operational dashboards, SLO burn-rate scorecards, high-cardinality heatmaps, and version-controlled Dashboards-as-Code.



**Examples** include Dynatrace Custom Metrics and Dashboards, Grafana Cloud, Datadog, New Relic, Honeycomb, Chronosphere, Kibana, Splunk, Lightstep (ServiceNow Cloud Observability), and Axiom (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source dashboarding & visualization (`Grafana`, `Perses`, `OpenSearch Dashboards`, `Kibana`, `Netdata`), high-scale time-series & telemetry storage backends (`Prometheus`, `VictoriaMetrics`, `Grafana Mimir`, `ClickHouse`), full-stack OTel observability suites (`SigNoz`, `HyperDX`, `Uptrace`, `OpenObserve`), and Dashboards-as-Code toolkits (`Grafonnet`, `Grafana Foundation SDK`) — ideal for SREs, platform engineers, and DevOps teams building sovereign telemetry visualization stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)** | Distributed tracing and metric observability platform correlating custom telemetry dashboards directly with service dependencies and change intelligence. | Starts ~$275/mo (low-tier usage estimates; enterprise quote-based by ATS & trace volume) | Trial access for logs: up to 1 GB/day per org, 3-day retention, shared query pool | ~$15B+ annualized subscription revenue (parent ServiceNow; Lightstep acquired for $512M) |
| **[Datadog Dashboards & Custom Metrics](https://datadoghq.com)** | Real-time cloud monitoring and custom telemetry visualization platform offering drag-and-drop Screenboards/Timeboards, SLO widgets, and unified APM/log correlation. | $15/host/mo (Infrastructure Pro, billed annually; APM starts at $31–$36/host/mo) | Free forever: up to 5 hosts, 1-day metric retention (excludes APM, Logs, RUM) | ~$4.3B–$4.5B TTM revenue (~$63B market cap) |
| **[Splunk Observability Cloud & Enterprise](https://splunk.com)** | Real-time streaming telemetry and enterprise analytics suite supporting custom SPL/SignalFlow dashboards, infrastructure monitoring, and incident alerting. | $15/host/mo (Infrastructure, billed annually; APM $55/host/mo; Full-Stack $75/host/mo) | Free forever Edition: up to 15 hosts; 14–60 day full-stack enterprise free trial | ~$4.0B+ ARR (acquired by Cisco for $28B) |
| **[Dynatrace Custom Metrics & Dashboards](https://dynatrace.com)** | AI-powered enterprise observability platform featuring customizable interactive dashboards, DQL (Dynatrace Query Language) analytics, and unified topology-aware telemetry. | ~$7/host/mo (Foundation & Discovery); $29/host/mo (Infrastructure); $58/8 GiB host/mo (Full-Stack) | 15-day free trial (full platform access, time- and volume-bounded; no permanent free tier) | ~$2.0B+ ARR (NYSE: DT) |
| **[Elastic Cloud (Hosted Kibana)](https://elastic.co)** | Managed Elasticsearch and Kibana service delivering customizable Lens visualizations, Canvas infographics, APM service maps, and custom telemetry dashboards. | ~$99/mo (Standard hosted tier; Gold ~$114/mo; Platinum ~$131/mo) | 14-day free trial (8 GB RAM, 240 GB storage across 2 AZs, up to 3 Serverless projects) | ~$1.74B FY26 revenue (~$8.1B–$8.8B market cap) |
| **[New Relic One Dashboards](https://newrelic.com)** | Full-stack telemetry platform enabling engineers to build custom NRQL-powered dashboards, cross-account visualizations, and interactive workload views. | $10/mo first full user ($99/mo additional full users; $0.40/GB data overage) | Free forever: 100 GB/mo data ingest, 1 Full Platform User, unlimited Basic Users, 8-day retention, 500 synthetic checks/mo | ~$850M+ annual revenue ($6.5B private equity buyout) |
| **[Grafana Cloud](https://grafana.com)** | Fully managed observability stack uniting hosted Grafana dashboards, Prometheus/Mimir metrics, Loki logs, Tempo traces, and Pyroscope continuous profiles. | $19/mo platform base fee (Pro tier) + pay-as-you-go usage | Free forever: 10k active metric series, 50 GB logs/mo, 50 GB traces/mo, 3 users, 14-day retention, 1 stack | ~$600M+ ARR (~$9B valuation) |
| **[Chronosphere](https://chronosphere.io)** | Cloud-native observability platform engineered for massive Prometheus/OpenTelemetry metric scale, cardinality control, and low-latency custom dashboards. | Enterprise quote-based by persisted writes (DPPS); no public self-serve tier | Free PoC/pilot with production data (no public self-serve free tier or trial) | ~$160M ARR (acquired by Palo Alto Networks for $3.4B) |
| **[Honeycomb](https://honeycomb.io)** | High-cardinality observability platform built for wide structured events, BubbleUp anomaly heatmaps, and collaborative telemetry investigation boards. | $150/mo (Pro tier: 50M events & 250M time-series data points/mo) | Free forever: 20M events/mo, 100M time-series data points/mo, unlimited seats & queries, 60-day retention | ~$27M–$43.6M est. ARR (~$480M last publicized valuation) |
| **[Axiom](https://axiom.co)** | Serverless event and telemetry analytics platform enabling fast APL (Axiom Processing Language) queries, live streaming dashboards, and petabyte-scale log/trace retention. | $25/mo (Axiom Cloud base fee; includes 1 TB ingest, 100 GB-hrs query, 100 GB storage) | Free forever Personal Plan: 500 GB/mo ingest, 10 GB-hrs query, 25 GB storage, 30-day retention, 3 datasets, 1 user | ~$10M–$25M est. ARR ($41.4M total funding) |



## Open-Source GitHub Projects



- **[Grafana](https://github.com)**  

  The industry-standard open-source observability and data visualization platform supporting 150+ data sources, unified alerting, mixed-query panels, and rich plugin extensibility.



- **[Prometheus](https://github.com)**  

  CNCF-graduated time-series database and monitoring system with PromQL, custom instrumentation client libraries, and built-in expression graphing.



- **[Perses](https://github.com)**  

  CNCF sandbox open-source dashboarding and visualization tool designed specifically for cloud-native Prometheus/OpenTelemetry environments with GitOps-friendly JSON/YAML schemas.



- **[VictoriaMetrics](https://github.com)**  

  Fast, cost-effective, Prometheus-compatible open-source time-series database and monitoring solution featuring `vmui` built-in telemetry graphing and cluster scalability.



- **[SigNoz](https://github.com)**  

  OpenTelemetry-native open-source APM and observability platform backed by ClickHouse for custom metrics dashboards, distributed trace flamegraphs, and log analytics.



- **[OpenObserve](https://github.com)**  

  Rust-based, cloud-native observability platform built on Parquet and object storage providing unified dashboards for custom metrics, logs, and traces.



- **[OpenSearch Dashboards](https://github.com)**  

  Community-driven, Apache 2.0-licensed visualization and exploration UI for OpenSearch supporting custom telemetry panels, PPL/DQL queries, and observability notebooks.



- **[Kibana](https://github.com)**  

  Interactive visualization and telemetry analytics interface for the Elastic Stack featuring drag-and-drop Lens charts, custom Vega visualizations, and Canvas boards.



- **[Netdata](https://github.com)**  

  High-resolution, per-second real-time infrastructure and application telemetry engine featuring zero-configuration algorithmic dashboards and custom chart builders.



- **[HyperDX](https://github.com)**  

  ClickHouse-powered open-source observability platform uniting custom telemetry dashboards, centralized logs, APM traces, and session replay.



- **[Uptrace](https://github.com)**  

  Open-source OpenTelemetry APM and metrics backend built on ClickHouse and PostgreSQL offering fast custom dashboards, SQL-like query builders, and alerting.



- **[Grafana Mimir](https://github.com)**  

  Horizontally scalable, multi-tenant open-source time-series database providing long-term storage and global PromQL querying for high-volume custom telemetry.



- **[Thanos](https://github.com)**  

  CNCF-incubating highly available Prometheus setup with long-term object storage retention and global federated querying across multiple Kubernetes clusters.



- **[Apache Superset](https://github.com)**  

  Enterprise-ready open-source BI and data visualization platform frequently paired with ClickHouse, Druid, or Pinot for high-cardinality business and product telemetry dashboards.



- **[Grafana Foundation SDK](https://github.com)** & **[Grafonnet](https://github.com)**  

  Official code-generation SDKs (Go, TypeScript, Python) and Jsonnet libraries for defining, testing, and version-controlling Grafana dashboards as code.



- **[Zabbix](https://github.com)**  

  Mature enterprise open-source monitoring platform offering customizable multi-widget dashboards, network topology maps, custom item preprocessing, and SLA tracking.



- **[Cortex](https://github.com)**  

  CNCF-incubating horizontally scalable, multi-tenant Prometheus-as-a-Service engine powering large-scale custom metrics ingestion and dashboard querying.



- **[Nightingale (n9e)](https://github.com)**  

  Cloud-native open-source monitoring and alerting system combining Prometheus/VictoriaMetrics querying with rich built-in telemetry dashboards and multi-channel alert routing.



### Additional Strong Open-Source Options



- **[OpenTelemetry SDKs & Collector](https://github.com)** for standardized custom metrics, histograms, exemplars, and trace context propagation.

- **[ClickHouse](https://github.com)** and **[Apache Pinot](https://github.com)** for ultra-fast analytical queries over high-cardinality wide telemetry events.

- **[Prometheus Pushgateway](https://github.com)** and **[StatsD Exporter](https://github.com)** for capturing custom ephemeral batch-job and application metrics.

- **[Sloth](https://github.com)** and **[Pyrra](https://github.com)** for automatically generating Prometheus SLO recording rules, burn-rate alerts, and Grafana SLO dashboards.

- Many community **Awesome Prometheus Alerts & Grafana Dashboard JSON** repositories for instant Kubernetes, database, and cloud infrastructure templates.



**Frameworks for building custom systems**: Combine **OpenTelemetry SDKs + Collector** (custom telemetry emission), **VictoriaMetrics / Prometheus / ClickHouse** (high-scale storage), **Grafana / Perses** (visualization & Dashboards-as-Code), and **Pyrra / Sloth** (SLO dashboards) for a sovereign Custom Telemetry & Dashboards stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
