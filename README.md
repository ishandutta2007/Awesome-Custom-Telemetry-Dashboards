![Awesome Custom Telemetry & Dashboards Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Custom-Telemetry-Dashboards/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Custom-Telemetry-Dashboards?style=flat-square&color=gold" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Custom-Telemetry-Dashboards/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Custom-Telemetry-Dashboards?style=flat-square&color=blue" alt="GitHub Forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome Custom Telemetry & Dashboards

## 🚀 Top Custom Telemetry & Observability Dashboards Ecosystem

**Curated List of SaaS Observability Platforms & Open-Source GitHub Projects**

*Focused on Custom Observability Dashboards, Real-Time Time-Series Visualization, OpenTelemetry Analytics, Metrics-Logs-Traces Correlation & Dashboard-as-Code*

**Last updated: December 2026**

This repository tracks the leading **SaaS observability platforms** and **open-source telemetry projects** for **Custom Telemetry & Dashboards**. These tools ingest custom application metrics, OpenTelemetry signals, structured logs, and distributed traces to render real-time operational dashboards, SLO burn-rate scorecards, high-cardinality heatmaps, and version-controlled Dashboards-as-Code.

**Examples** include Dynatrace, Grafana Cloud, Datadog, New Relic, Honeycomb, Chronosphere, Kibana, Splunk, ServiceNow Cloud Observability (Lightstep), and Axiom.

**Open-source emphasis**: Heavily expanded with major active projects for open-source dashboarding & visualization (`Grafana`, `Perses`, `OpenSearch Dashboards`, `Kibana`, `Netdata`, `Uptime Kuma`), high-scale time-series & telemetry storage backends (`Prometheus`, `VictoriaMetrics`, `Grafana Mimir`, `ClickHouse`), full-stack OpenTelemetry observability suites (`SigNoz`, `HyperDX`, `Uptrace`, `OpenObserve`, `Apache SkyWalking`, `Jaeger`), and Dashboards-as-Code toolkits (`Grafana Foundation SDK`, `Grafonnet`). Ideal for SREs, platform engineers, and DevOps teams building sovereign telemetry visualization stacks.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📈 Sector Overview & Market Dynamics

The global observability and custom telemetry dashboards market is estimated at **$25B–$35B+ annually** (spanning APM, infrastructure monitoring, log analytics, and AIOps) and continues to grow rapidly with cloud-native and AI workload adoption. The sector is **moderately fragmented**, featuring a few dominant multi-billion-dollar enterprise platforms (Datadog, Dynatrace, Splunk, New Relic) alongside a vibrant ecosystem of specialized SaaS challengers (Honeycomb, Axiom) and open-source/OpenTelemetry-native alternatives (Grafana, Prometheus, SigNoz, ClickHouse) preventing a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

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

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Self-hosted, easy-to-use monitoring tool and status dashboard supporting HTTP(s), TCP, Ping, DNS, and Docker containers with multi-channel notifications.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  High-resolution, per-second real-time infrastructure and application telemetry engine featuring zero-configuration algorithmic dashboards and custom chart builders.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  The industry-standard open-source observability and data visualization platform supporting 150+ data sources, unified alerting, mixed-query panels, and rich plugin extensibility.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-ready open-source BI and data visualization platform frequently paired with ClickHouse, Druid, or Pinot for high-cardinality business and product telemetry dashboards.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  CNCF-graduated time-series database and monitoring system with PromQL, custom instrumentation client libraries, and built-in expression graphing.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-performance columnar SQL database management system widely used as the analytical backend for high-cardinality logs, traces, and custom telemetry dashboards.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  OpenTelemetry-native open-source APM and observability platform backed by ClickHouse for custom metrics dashboards, distributed trace flamegraphs, and log analytics.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, highly available, multi-tenant log aggregation system inspired by Prometheus, designed for cost-effective log dashboards in Grafana.

- **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Open-source APM and observability analysis platform for distributed systems, especially microservices, cloud-native, and container-based architectures.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF-graduated distributed tracing platform for monitoring and troubleshooting microservices-based distributed systems with native OpenTelemetry support.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Rust-based, cloud-native observability platform built on Parquet and object storage providing unified dashboards for custom metrics, logs, and traces.

- **[Kibana](https://github.com/elastic/kibana)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/kibana?style=social&color=white)](https://github.com/elastic/kibana/stargazers)  
  Interactive visualization and telemetry analytics interface for the Elastic Stack featuring drag-and-drop Lens charts, custom Vega visualizations, and Canvas boards.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective, Prometheus-compatible open-source time-series database and monitoring solution featuring `vmui` built-in telemetry graphing and cluster scalability.

- **[Thanos](https://github.com/thanos-io/thanos)** [![GitHub_Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers)  
  CNCF-incubating highly available Prometheus setup with long-term object storage retention and global federated querying across multiple Kubernetes clusters.

- **[Nightingale (n9e)](https://github.com/ccfos/nightingale)** [![GitHub_Stars](https://img.shields.io/github/stars/ccfos/nightingale?style=social&color=white)](https://github.com/ccfos/nightingale/stargazers)  
  Cloud-native open-source monitoring and alerting system combining Prometheus/VictoriaMetrics querying with rich built-in telemetry dashboards and multi-channel alert routing.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub_Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  ClickHouse-powered open-source observability platform uniting custom telemetry dashboards, centralized logs, APM traces, and session replay.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-agnostic telemetry pipeline for receiving, processing, and exporting standardized custom metrics, logs, and traces to any dashboarding backend.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  Mature enterprise open-source monitoring platform offering customizable multi-widget dashboards, network topology maps, custom item preprocessing, and SLA tracking.

- **[Cortex](https://github.com/cortexproject/cortex)** [![GitHub_Stars](https://img.shields.io/github/stars/cortexproject/cortex?style=social&color=white)](https://github.com/cortexproject/cortex/stargazers)  
  CNCF-incubating horizontally scalable, multi-tenant Prometheus-as-a-Service engine powering large-scale custom metrics ingestion and dashboard querying.

- **[Grafana Tempo](https://github.com/grafana/tempo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-scale, minimal-dependency distributed tracing backend built to integrate seamlessly with Grafana, Prometheus exemplars, and Loki logs.

- **[Grafana Mimir](https://github.com/grafana/mimir)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/mimir?style=social&color=white)](https://github.com/grafana/mimir/stargazers)  
  Horizontally scalable, multi-tenant open-source time-series database providing long-term storage and global PromQL querying for high-volume custom telemetry.

- **[Uptrace](https://github.com/uptrace/uptrace)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  Open-source OpenTelemetry APM and metrics backend built on ClickHouse and PostgreSQL offering fast custom dashboards, SQL-like query builders, and alerting.

- **[Perses](https://github.com/perses/perses)** [![GitHub_Stars](https://img.shields.io/github/stars/perses/perses?style=social&color=white)](https://github.com/perses/perses/stargazers)  
  CNCF sandbox open-source dashboarding and visualization tool designed specifically for cloud-native Prometheus/OpenTelemetry environments with GitOps-friendly JSON/YAML schemas.

- **[OpenSearch Dashboards](https://github.com/opensearch-project/OpenSearch-Dashboards)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch-Dashboards?style=social&color=white)](https://github.com/opensearch-project/OpenSearch-Dashboards/stargazers)  
  Community-driven, Apache 2.0-licensed visualization and exploration UI for OpenSearch supporting custom telemetry panels, PPL/DQL queries, and observability notebooks.

- **[Grafana Foundation SDK](https://github.com/grafana/grafana-foundation-sdk)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana-foundation-sdk?style=social&color=white)](https://github.com/grafana/grafana-foundation-sdk/stargazers)  
  Official code-generation SDKs (Go, TypeScript, Python) for defining, testing, and version-controlling Grafana dashboards as code.

**Frameworks for building custom systems**: Combine **OpenTelemetry SDKs + Collector** (custom telemetry emission), **VictoriaMetrics / Prometheus / ClickHouse** (high-scale storage), **Grafana / Perses** (visualization & Dashboards-as-Code), and **Pyrra / Sloth** (SLO dashboards) for a sovereign Custom Telemetry & Dashboards stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Custom-Telemetry-Dashboards&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Custom-Telemetry-Dashboards&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Custom Telemetry & Dashboards**! 🙏 If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your SRE, DevOps, and platform engineering peers
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
