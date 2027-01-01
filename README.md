# Awesome-Infrastructure-Log-Monitoring

## Top Infrastructure & Log Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Host Metrics, Log Aggregation & Self-Hosted Observability Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Infrastructure & Log Monitoring**. These tools collect, store, and query the two highest-volume telemetry signals—host and network metrics alongside application and system logs—so operators can detect capacity issues, troubleshoot outages, and correlate a metric spike with the log lines that explain it.

**Examples** include Elastic Observability, Datadog, New Relic, Dynatrace, Grafana Cloud, LogicMonitor, SolarWinds Observability, Sumo Logic, Sematext, Checkmk, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the collection and platform layers**. **Checkmk Community** is the standout—**free forever**, with **2,000+ pre-built integrations**, scalable to **~100 hosts**, and service-based pricing that scales with monitoring depth rather than host count [citation:10]. **Elasticsearch** and **OpenSearch** provide the open-source search and analytics core beneath Elastic Observability [citation:1]. **Prometheus** and **Grafana** provide the metrics and visualization layers. The gap versus SaaS is **managed operations and AI-assisted investigation**—Dynatrace's Davis AI, Datadog's Watchdog, and New Relic's AIOps provide automated root-cause analysis that open-source platforms approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Observability](https://www.elastic.co/observability)**  
  **Unified logs, metrics, and traces on one backend**—ingests all operational and business telemetry and correlates for faster root cause detection [citation:1]. **Logs**: Streams provides a simple way to organize, parse, and manage logs at ingest—send all logs to a single stream and let Streams handle partitioning, parsing, retention, and data quality [citation:12]. **Metrics**: Lens provides a metrics-driven view of hosts and services [citation:1]. **Query**: **ES|QL** transforms, enriches, and simplifies data investigations; **TS source command** enables time series semantics with `STATS` aggregations [citation:12]. **ML**: anomaly detection and spike detection in time series data [citation:1]. **OpenTelemetry**: managed OTLP endpoint for zero-management observability—one endpoint for all signals [citation:12]. **Best for**: teams wanting logs and metrics in one backend with native PromQL and AI-assisted log parsing—accepting that some features require Platinum/Enterprise subscriptions.

- **[Datadog](https://www.datadoghq.com/)**  
  **Modular observability with host-based infrastructure and ingest-plus-index log pricing**—**Infrastructure Monitoring starts at $15/host/month** (annual) or **$18 on-demand**; includes 15-month metric retention and **100 custom metrics per host** on Pro [citation:2][citation:13]. **Log Management**: **$0.10/GB ingested**, plus **$1.70 per million indexed events** at 15-day retention (**$1.27 at 7-day**); **Flex Storage $0.05/million events stored/month** for long-term retention without rehydration [citation:2][citation:13]. **Critical cost drivers**: **on-demand overages cost 50% more** than contracted rates; **high-cardinality tags** generate large volumes of billable data; **container sprawl** leads to unexpected increases as hourly usage tracking scales [citation:2][citation:13]. **Free tier**: up to **5 hosts** with **1-day metric retention**—Infrastructure Monitoring only [citation:2]. **Best for**: cloud-native teams wanting the broadest product range—accepting that costs climb fastest on add-ons, custom metrics, and extended retention.

- **[New Relic](https://newrelic.com/pricing)**  
  **Usage-based pricing with no per-host charges**—**100 GB/month free ingest**, one full-platform user, unlimited free basic users, no credit card required [citation:3][citation:14]. **Ingest beyond free allowance**: **$0.40/GB original** or **$0.60/GB Data Plus**; EU data center adds **$0.05/GB** [citation:3][citation:14]. **User pricing**: Basic **$0**; Core **$49/user**; Full platform **$99/user on Standard** (after $10 first user) or **$349/user annually on Pro**; **Pro and Enterprise can choose full consumption pricing with no user licenses** [citation:3][citation:14]. **What's included**: logs, traces, metrics, events, and errors all land in **one telemetry data platform**, queryable with **one language**, covered by the same ingest-based pricing—turning on log collection adds gigabytes to the same bill, not a new line item [citation:14]. **Savings plans**: annual or multi-year pool of funds with **automatic rollover of unused funds for up to 12 months**—unique among observability vendors [citation:3]. **Best for**: teams wanting one meter for all telemetry with a generous free tier—accepting that ingest dominates at high volume and user fees dominate at low volume with full-platform users.

- **[Dynatrace](https://www.dynatrace.com/pricing/)**  
  **Platform Subscription with annual commitment and transparent rate card**—make one annual commitment at the platform level and draw down at rate-card pricing [citation:4]. **Infrastructure Monitoring**: **$0.01/hour for any size host** (Foundation & Discovery—basic health, filesystem, OS services) and **$0.04/hour for any size host** (process, disk, memory, network analysis; **4.4M custom metric data points included**) [citation:4][citation:15]. **Full-Stack Monitoring**: **$0.01 per memory-GiB-hour** adds APM, root-cause analysis, code-level profiling, Kubernetes Platform Monitoring; includes **67 GiB trace volume** and **21M custom metric data points** [citation:4]. **Containers**: **$0.002/hour per pod** [citation:4]. **Log Analytics**: **$0.20/GiB ingest**, **$0.0007/GiB-day retain**, **$0.0035/GiB-scanned** query; retention extendable to **10 years** [citation:15]. **On-demand usage**: if you exceed commitment, continue on demand at rates on your order form [citation:4]. **Best for**: enterprises wanting infrastructure observability integrated with full-stack APM under a single annual commitment—accepting commitment-based consumption.

- **[Grafana Cloud](https://grafana.com/pricing/)**  
  **Managed LGTM stack with $19/month platform fee**—**Free tier**: **10k active series** (metrics), **50 GB ingested** (logs), **14-day retention**, community support [citation:5]. **Pro**: **Metrics $6.50/1k series** (as low as **$3/1k** with annual commit), **Logs $0.050/GB process + $0.400/GB write + $0.100/GB retain**, **13 months metrics retention**, **30 days logs retention**, 8×5 email support [citation:5]. **Adaptive Telemetry**: **Adaptive Metrics** eliminates unused time series—**up to 80% optimization**; **Adaptive Logs** identifies commonly ingested patterns and recommends dropping unused telemetry—**up to 50% ingest optimization** [citation:5]. **Enterprise**: starts at **$25,000/year spend commit** with custom retention, premium support, and deployment flexibility (Public Cloud, Federal Cloud, or Bring Your Own Cloud) [citation:5]. **Best for**: teams wanting a fully open-source-rooted stack with published per-GB and per-series rates—accepting 14-day retention on free tier.

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  **Hybrid Unit (HU) licensing across three packages**—**On-prem resource**: 1 resource = 1 HU; **Cloud PaaS**: **7 resources = 1 HU**; **OpenTelemetry metrics**: **100 GB = 1 HU**; **Cloud cost analysis**: **$6,000 analyzed = 1 HU** [citation:6]. **Packages**: **LM Essentials**, **LM Advanced**, **LM Signature**—each bundles a unified platform under a single license, with AI credit allowances scaling by package [citation:6]. **Example**: 120 on-prem devices + 120 cloud IaaS + 10 PaaS + 20 K8s pods + 10 APs + 200 GB OTel metrics + $12,000 cloud cost analysis = **274 HUs** [citation:6]. **Best for**: organizations wanting flexible hybrid resource units across on-prem, cloud, and Kubernetes—accepting that HU calculation requires careful resource inventory.

- **[SolarWinds Observability](https://www.solarwinds.com/observability)**  
  **Hybrid observability with SaaS and self-hosted options**—**Self-Hosted Advanced A25** (up to 25 nodes) listed at **$5,914.99** for 1-year subscription . **CDW listings**: Application Observability **$471.99** for 1 application instance/month; larger self-hosted deployments range from **$10,763.99** to **$964,429.99** depending on node count and tier . **Best for**: organizations wanting a proven enterprise vendor with broad monitoring module coverage—accepting that self-hosted licensing requires careful sizing.

- **[Sumo Logic](https://www.sumologic.com/pricing/)**  
  **Cloud-native SIEM and observability with Flex Credits**—**$0 ingest**, unlimited users, cloud-scale, **100% indexed data immediately available** [citation:8]. **Pricing model**: credits as a flexible value pool across platform features—**no overage penalties from ingest spikes** [citation:8]. **Example**: **$3.14 per TB scanned** at 500–750 GB ingested per scan [citation:8]. **Best for**: security operations teams wanting SIEM with predictable credit-based pricing—accepting that scanned-data pricing rewards query efficiency.

- **[Sematext](https://sematext.com/)**  
  **Log management with fixed receive rate and tiered storage pricing**—**$0.1/GB received** regardless of plan, daily volume, or retention [citation:9]. **Storage prices vary** across plans, daily log volumes, and retention periods [citation:9]. **Daily Volume plan** is a benchmark for cost per GB, not a strict limit—exceeding it adds to monthly cost at the selected tier's $/GB rate; **Max Daily Volume** can reject logs above a specified limit [citation:9]. **Example**: 10 GB/day plan at **$1.45/GB-month** = **$500.01/month**; suggested 5 GB/day plan at **$1.67/GB-month** = **$320.22/month** (35.96% cheaper) [citation:9]. **Best for**: teams wanting predictable log management with pipeline processors to filter noise before storage—accepting that daily volume selection directly impacts per-GB cost.

- **[Checkmk](https://checkmk.com/pricing)**  
  **Service-based pricing with Community, Pro, and Ultimate editions**—**Community free forever**: **2,000+ pre-built integrations**, scalable to **~100 hosts**, community support [citation:10]. **Pro €190/month** (billed annually, ~€1.90/host): up to **80% more resource efficient**, advanced analytics and reporting, distributed monitoring, 8×5 professional support, synthetic monitoring [citation:10]. **Ultimate €275/month** (~€2.75/host): full-stack observability, advanced security compliance, advanced cloud integrations, automated mass rollouts, 10×5 support [citation:10]. **Pricing units**: **Services** for Infrastructure Monitoring (any individual aspect of a host—file system, hardware sensor, switch port, CPU metric); **Custom metrics** for Application Observability (unique data series via OpenTelemetry); **Synthetic tests** for Synthetic Monitoring [citation:10]. **Hosts average ~30 services each**—pricing scales with monitoring depth, not host count [citation:10]. **Best for**: teams wanting service-based pricing that aligns cost with monitoring depth—Community edition is genuinely free forever with 2,000+ integrations.

## Open-Source GitHub Projects

- **[Checkmk Community](https://github.com/Checkmk/checkmk)**  
  **Free forever open-source infrastructure monitoring**—**2,000+ pre-built integrations**, scalable to **~100 hosts**, community support [citation:10]. **Service-based model**: a service is any individual aspect of a host—file system, hardware sensor, switch port, or CPU metric [citation:10]. **Best for**: small to mid-sized infrastructures wanting automatic discovery without per-host pricing—accepting that Pro and Ultimate editions add advanced analytics, distributed monitoring, and professional support.

- **[Elasticsearch (open source)](https://github.com/elastic/elasticsearch)**  
  **Distributed search and analytics engine**—the open-source core beneath Elastic Observability [citation:1]. **Logs and metrics**: stores and queries logs, metrics, and traces; **ES|QL** provides a piped query language for investigations [citation:12]. **Best for**: teams wanting logs and metrics in one engine—accepting that the fastest metrics features and managed OTLP endpoint are in Elastic Cloud.

- **[Prometheus (open source)](https://github.com/prometheus/prometheus)**  
  **Cloud-native metrics and alerting toolkit**—CNCF graduated, Apache 2.0. **Pull-based model**: scrapes `/metrics` endpoints; local TSDB with ~1–2 bytes per sample; 15-day default retention. **Best for**: Kubernetes and microservices environments where dynamic workloads change constantly—accepting that long-term retention requires remote storage.

- **[Grafana (open source)](https://github.com/grafana/grafana)**  
  **Visualization layer for metrics and logs**—connects to Prometheus/Mimir, Loki, and dozens of other sources. **Best for**: teams wanting dashboards on top of collected telemetry—accepting that you assemble and operate the backend.

### Additional Strong Open-Source Options

- **OpenSearch** — Community-driven, Apache-2.0 search and analytics suite—forked from Elasticsearch 7.10.2. **Best for**: teams requiring permissive open-source licensing with Elasticsearch-compatible query DSL.
- **OpenObserve** — Single-binary observability platform with Parquet columnar storage—claimed **140× lower storage cost than Elasticsearch**. **Best for**: teams wanting logs, metrics, and traces in one binary—accepting AGPL licensing.
- **SigNoz** — OpenTelemetry-native APM with ClickHouse backing—logs, metrics, traces, and exceptions in one store. **Best for**: teams wanting a unified OTel-native backend—accepting ClickHouse operational ownership.

**Frameworks for building custom systems**: For **free infrastructure monitoring with 2,000+ integrations**, **Checkmk Community** is genuinely free forever—scalable to ~100 hosts with service-based pricing [citation:10]. For **logs and metrics in one backend**, **Elasticsearch** provides the open-source core beneath Elastic Observability—with ES|QL for investigations [citation:1][citation:12]. For **cloud-native metrics with PromQL**, **Prometheus** is the standard—accepting that long-term retention requires remote storage. For **visualization on top of collected telemetry**, **Grafana** connects to Prometheus/Mimir and Loki—accepting that you assemble and operate the backend. **No open-source project matches Dynatrace's Davis AI root-cause analysis** or **Datadog's broad product range**—those are commercial platform capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Infrastructure monitoring vs. log management are converging but priced differently**: Datadog charges **per host** for infrastructure and **per GB ingested plus per million indexed events** for logs [citation:2][citation:13]. New Relic charges **one ingest meter** for logs, metrics, and traces—turning on log collection adds gigabytes to the same bill, not a new line item [citation:14]. Dynatrace charges **per host-hour** for infrastructure and **per GiB** for log analytics [citation:4][citation:15]. Choose based on whether you want one meter or separate signal pricing.
- **Datadog on-demand overages cost 50% more**: Exceeding committed volumes typically costs **50% more than your contracted rate** [citation:2]. **Custom metrics** are allotted per host—**100 for Pro, 200 for Enterprise**—with overages billed separately [citation:2]. **High-cardinality tags** and **container sprawl** are common cost drivers [citation:13].
- **New Relic's free tier stops ingest at 100 GB**: Data ingest **stops** when the 100 GB free limit is exceeded until upgrade or the first day of the following month [citation:3]. **Savings plans** allow annual or multi-year pool of funds with **automatic rollover of unused funds for up to 12 months**—unique among observability vendors [citation:3].
- **Dynatrace's rate card is transparent but commitment-based**: One annual commitment at the platform level—usage draws down at rate-card rates [citation:4]. **On-demand usage** above commitment is billed at rates on your order form [citation:4]. **Log retention** can extend to **10 years** with Pay-per-Query [citation:4].
- **Grafana Cloud's Adaptive Telemetry optimizes cost**: **Adaptive Metrics** eliminates unused time series—**up to 80% optimization**; **Adaptive Logs** recommends dropping unused telemetry—**up to 50% ingest optimization** [citation:5]. **Enterprise** starts at **$25,000/year spend commit** [citation:5].
- **Sematext's daily volume selection directly impacts per-GB cost**: Selecting the right Daily Volume tier ensures the most cost-effective $/GB rate—**$0.1/GB received** is fixed, but storage rates vary by plan and retention [citation:9]. **Max Daily Volume** can reject logs above a specified limit [citation:9].
- **Checkmk Community is genuinely free forever**: **2,000+ pre-built integrations**, scalable to **~100 hosts**, community support—no feature held back for a paid edition [citation:10]. **Pro** adds up to **80% more resource efficiency**, distributed monitoring, and 8×5 support [citation:10].

---

**Made for infrastructure engineers, SREs, and IT operations teams evaluating infrastructure and log monitoring infrastructure.**  
Let's make monitoring choices more open, pricing-aware, and honestly scoped.
