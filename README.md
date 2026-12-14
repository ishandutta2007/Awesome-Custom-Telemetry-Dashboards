# Awesome-Custom-Telemetry-Dashboards

# Top Custom Telemetry & Dashboards Ecosystem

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

- **[Dynatrace Custom Metrics & Dashboards](https://dynatrace.com)**  
  AI-powered enterprise observability platform featuring customizable interactive dashboards, DQL (Dynatrace Query Language) analytics, and unified topology-aware telemetry.

- **[Grafana Cloud](https://grafana.com)**  
  Fully managed observability stack uniting hosted Grafana dashboards, Prometheus/Mimir metrics, Loki logs, Tempo traces, and Pyroscope continuous profiles.

- **[Datadog Dashboards & Custom Metrics](https://datadoghq.com)**  
  Real-time cloud monitoring and custom telemetry visualization platform offering drag-and-drop Screenboards/Timeboards, SLO widgets, and unified APM/log correlation.

- **[New Relic One Dashboards](https://newrelic.com)**  
  Full-stack telemetry platform enabling engineers to build custom NRQL-powered dashboards, cross-account visualizations, and interactive workload views.

- **[Honeycomb](https://honeycomb.io)**  
  High-cardinality observability platform built for wide structured events, BubbleUp anomaly heatmaps, and collaborative telemetry investigation boards.

- **[Chronosphere](https://chronosphere.io)**  
  Cloud-native observability platform engineered for massive Prometheus/OpenTelemetry metric scale, cardinality control, and low-latency custom dashboards.

- **[Splunk Observability Cloud & Enterprise](https://splunk.com)**  
  Real-time streaming telemetry and enterprise analytics suite supporting custom SPL/SignalFlow dashboards, infrastructure monitoring, and incident alerting.

- **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)**  
  Distributed tracing and metric observability platform correlating custom telemetry dashboards directly with service dependencies and change intelligence.

- **[Axiom](https://axiom.co)**  
  Serverless event and telemetry analytics platform enabling fast APL (Axiom Processing Language) queries, live streaming dashboards, and petabyte-scale log/trace retention.

- **[Elastic Cloud (Hosted Kibana)](https://elastic.co)**  
  Managed Elasticsearch and Kibana service delivering customizable Lens visualizations, Canvas infographics, APM service maps, and custom telemetry dashboards.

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
