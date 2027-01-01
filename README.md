![Awesome Infrastructure & Log Monitoring Banner](assets/banner.svg)

# Awesome Infrastructure & Log Monitoring

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🌐 Curated Infrastructure Monitoring, Log Management & Observability Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Host Metrics, Log Aggregation, Kubernetes Monitoring & Self-Hosted Observability*  
**Last updated: March 2026**

This repository tracks the leading **SaaS observability platforms** and **open-source infrastructure & log monitoring tools** on GitHub. These solutions collect, store, and query high-volume telemetry—combining server and Kubernetes host metrics with application and system log aggregation—so SREs, DevOps engineers, and IT operations teams can detect capacity bottlenecks, troubleshoot outages, and correlate metric spikes with root-cause log lines.

**Examples** include Elastic Observability, Datadog, New Relic, Dynatrace, Grafana Cloud, LogicMonitor, SolarWinds Observability, Sumo Logic, Sematext, Checkmk, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the collection and platform layers**. **Checkmk Community** is the standout—**free forever**, with **2,000+ pre-built integrations**, scalable to **~100 hosts**, and service-based pricing that scales with monitoring depth rather than host count [citation:10]. **Elasticsearch** and **OpenSearch** provide the open-source search and analytics core beneath Elastic Observability [citation:1]. **Prometheus** and **Grafana** provide the metrics and visualization layers. The gap versus SaaS is **managed operations and AI-assisted investigation**—Dynatrace's Davis AI, Datadog's Watchdog, and New Relic's AIOps provide automated root-cause analysis that open-source platforms approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global infrastructure and log monitoring market is valued at approximately **$30B–$35B+**, driven by cloud-native adoption, Kubernetes sprawl, and AI-assisted observability. The sector is **moderately fragmented**, with a handful of large multi-billion-dollar platform leaders (Datadog, Dynatrace, Elastic) alongside specialized log analytics, hybrid IT, and open-source alternatives competing on cost predictability and deployment flexibility.

## ☁️ SaaS/Hosted Platforms

| Platform | Best For & Key Capabilities | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog](https://www.datadoghq.com/)** | Cloud-native teams wanting broad modular observability across host metrics, logs ($0.10/GB ingested + $1.70/M indexed), and APM. | $15/host/mo (Infrastructure Pro, annual) | Free forever up to 5 hosts with 1-day metric retention | ~$40B+ market cap (~$2.7B ARR) |
| **[Dynatrace](https://www.dynatrace.com/pricing/)** | Enterprise full-stack observability with Davis AI root-cause analysis, Kubernetes monitoring, and transparent rate-card drawdowns. | $0.01/hr/host (Foundation) or $0.04/hr/host (Infra) | 15-day free trial, full platform access, no CC required | ~$15B+ market cap (~$1.7B ARR) |
| **[Elastic Observability](https://www.elastic.co/observability)** | Unified logs, metrics, and traces on one backend with ES\|QL, Streams, Lens, ML anomaly detection, and managed OTLP endpoint. | $95/mo (Elastic Cloud Standard) | 14-day free trial, full Elastic Cloud features, no CC required | ~$10B+ market cap (~$1.4B ARR) |
| **[New Relic](https://newrelic.com/pricing)** | One telemetry data platform and one ingest meter for logs, traces, metrics, and events with NRQL and rollover savings plans. | $0.40/GB ingest + $49/user/mo (Core) | Free forever: 100 GB/mo ingest, 1 full-platform user, unlimited basic users | $6.5B valuation |
| **[Grafana Cloud](https://grafana.com/pricing/)** | Open-source-rooted LGTM stack with Adaptive Metrics (up to 80% optimization) and Adaptive Logs (up to 50% optimization). | $19/mo + $6.50/1k metric series (Pro) | Free forever: 10k active series, 50 GB logs/mo, 14-day retention | $6B+ valuation (~$250M+ ARR) |
| **[SolarWinds Observability](https://www.solarwinds.com/observability)** | Hybrid enterprise observability with both SaaS and self-hosted node-based deployment options. | $471.99/mo (App Obs) or $5,914.99/yr (Self-Hosted A25) | 30-day free trial, full observability features | ~$2.5B+ market cap (~$800M rev) |
| **[LogicMonitor](https://www.logicmonitor.com/)** | Hybrid Unit (HU) licensing across on-prem, cloud IaaS/PaaS, Kubernetes, and OTel metrics with AI-assisted alerting. | ~$22/resource/mo (LM Essentials, annual) | 14-day free trial, full platform access | ~$2.4B valuation (~$200M+ ARR) |
| **[Sumo Logic](https://www.sumologic.com/pricing/)** | Cloud-native SIEM and log analytics using Flex Credits with $0 ingest fees and no overage penalties. | $3.14/TB scanned (Flex Credits) | Free forever up to 500 MB/day logs, 7-day retention | $1.7B valuation |
| **[Checkmk](https://checkmk.com/pricing)** | Service-based infrastructure monitoring with 2,000+ integrations, automatic discovery, and distributed monitoring. | €190/mo (Pro, annual, ~€1.90/host) | Free forever Community edition up to ~100 hosts, 2,000+ integrations | ~$50M+ est. rev |
| **[Sematext](https://sematext.com/)** | Predictable log management with fixed receive rate ($0.10/GB) and pipeline processors to filter noise before storage. | $0.10/GB received + $1.45/GB-mo storage | Free forever: 500 MB/day logs (7-day retention), 3 hosts | ~$10M+ est. rev |

## 🛠️ Open-Source GitHub Projects

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  **Real-time, per-second infrastructure monitoring and troubleshooting**—zero-configuration auto-discovery for systems, containers, and applications with low-overhead local dashboards.

- **[Elasticsearch](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Distributed search and analytics engine**—the open-source core beneath Elastic Observability. Stores and queries logs, metrics, and traces with **ES|QL** piped query language for fast investigations.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  **Visualization and dashboarding layer for metrics and logs**—connects to Prometheus/Mimir, Loki, Elasticsearch, and dozens of other data sources.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  **Cloud-native metrics and alerting toolkit**—CNCF graduated, Apache 2.0. Pull-based `/metrics` scraping with local TSDB (~1–2 bytes/sample) and PromQL.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  **Horizontally scalable, Prometheus-inspired log aggregation system**—indexes only metadata labels rather than full-text log lines for cost-effective storage.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  **OpenTelemetry-native observability platform**—backed by ClickHouse to unify logs, metrics, traces, and exceptions in one open-source store.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance observability data pipeline**—built in Rust by Datadog to collect, transform, and route logs and metrics at massive scale.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  **Single-binary observability platform**—uses Parquet columnar storage and object storage for significantly lower log and metric storage costs.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven, Apache-2.0 search and analytics suite**—forked from Elasticsearch 7.10.2 for permissive open-source log analytics and observability.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **Lightweight, high-speed telemetry agent**—CNCF graduated log, metric, and trace processor and forwarder written in C for edge and Kubernetes environments.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  **Enterprise-class open-source monitoring**—tracks servers, network devices, VMs, and cloud services with flexible alerting and auto-remediation.

- **[Checkmk Community](https://github.com/Checkmk/checkmk)** [![GitHub_Stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers)  
  **Free forever open-source infrastructure monitoring**—2,000+ pre-built integrations, scalable to ~100 hosts, with automatic service discovery.

**Frameworks for building custom systems**: For **free infrastructure monitoring with 2,000+ integrations**, **Checkmk Community** is genuinely free forever—scalable to ~100 hosts with service-based pricing [citation:10]. For **logs and metrics in one backend**, **Elasticsearch** provides the open-source core beneath Elastic Observability—with ES|QL for investigations [citation:1][citation:12]. For **cloud-native metrics with PromQL**, **Prometheus** is the standard—accepting that long-term retention requires remote storage. For **visualization on top of collected telemetry**, **Grafana** connects to Prometheus/Mimir and Loki—accepting that you assemble and operate the backend. **No open-source project matches Dynatrace's Davis AI root-cause analysis** or **Datadog's broad product range**—those are commercial platform capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Infrastructure monitoring vs. log management are converging but priced differently**: Datadog charges **per host** for infrastructure and **per GB ingested plus per million indexed events** for logs [citation:2][citation:13]. New Relic charges **one ingest meter** for logs, metrics, and traces—turning on log collection adds gigabytes to the same bill, not a new line item [citation:14]. Dynatrace charges **per host-hour** for infrastructure and **per GiB** for log analytics [citation:4][citation:15]. Choose based on whether you want one meter or separate signal pricing.
- **Datadog on-demand overages cost 50% more**: Exceeding committed volumes typically costs **50% more than your contracted rate** [citation:2]. **Custom metrics** are allotted per host—**100 for Pro, 200 for Enterprise**—with overages billed separately [citation:2]. **High-cardinality tags** and **container sprawl** are common cost drivers [citation:13].
- **New Relic's free tier stops ingest at 100 GB**: Data ingest **stops** when the 100 GB free limit is exceeded until upgrade or the first day of the following month [citation:3]. **Savings plans** allow annual or multi-year pool of funds with **automatic rollover of unused funds for up to 12 months**—unique among observability vendors [citation:3].
- **Dynatrace's rate card is transparent but commitment-based**: One annual commitment at the platform level—usage draws down at rate-card rates [citation:4]. **On-demand usage** above commitment is billed at rates on your order form [citation:4]. **Log retention** can extend to **10 years** with Pay-per-Query [citation:4].
- **Grafana Cloud's Adaptive Telemetry optimizes cost**: **Adaptive Metrics** eliminates unused time series—**up to 80% optimization**; **Adaptive Logs** recommends dropping unused telemetry—**up to 50% ingest optimization** [citation:5]. **Enterprise** starts at **$25,000/year spend commit** [citation:5].
- **Sematext's daily volume selection directly impacts per-GB cost**: Selecting the right Daily Volume tier ensures the most cost-effective $/GB rate—**$0.1/GB received** is fixed, but storage rates vary by plan and retention [citation:9]. **Max Daily Volume** can reject logs above a specified limit [citation:9].
- **Checkmk Community is genuinely free forever**: **2,000+ pre-built integrations**, scalable to **~100 hosts**, community support—no feature held back for a paid edition [citation:10]. **Pro** adds up to **80% more resource efficiency**, distributed monitoring, and 8×5 support [citation:10].

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Infrastructure-Log-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Infrastructure-Log-Monitoring&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Infrastructure & Log Monitoring**! If you found this curated list helpful, please **star**, **fork**, and **share** the repository with your team.

[![Buy me a coffee / Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)

---

**Made for infrastructure engineers, SREs, and IT operations teams evaluating infrastructure and log monitoring infrastructure.**  
Let's make monitoring choices more open, pricing-aware, and honestly scoped.
