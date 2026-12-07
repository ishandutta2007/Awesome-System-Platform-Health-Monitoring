![Awesome System & Platform Health Monitoring Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome System & Platform Health Monitoring

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Infrastructure & Server Health, Uptime & Synthetic Checks, Full-Stack Observability, Incident Alerting & Status Pages*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **System & Platform Health Monitoring**. These tools continuously monitor server vitals, Kubernetes clusters, network availability, application health endpoints, SLO burn rates, and incident escalations to ensure platform reliability and uptime.

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 🌐 Sector Overview & Market Dynamics

The **IT Infrastructure Monitoring (ITIM) and Observability** market is valued at roughly **$6.9B–$11.9B in 2026** (depending on whether broader cloud-native observability suites are included), growing at a steady **7%–15% CAGR** driven by cloud-native migrations, OpenTelemetry adoption, and AI workload monitoring. The sector is **moderately fragmented** across specialized point solutions and open-source utilities, yet **increasingly concentrated at the enterprise top**—where major platforms (such as Datadog, Dynatrace, Cisco/Splunk, and New Relic) capture a disproportionate share of enterprise budgets as buyers consolidate tools to reduce sprawl.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Foundry](https://palantir.com)** | Built-in operational telemetry and system health suite monitoring pipeline execution, compute utilization, and data SLAs. | ~$150,000/yr+ (Enterprise contract) | No self-serve free tier; evaluated via guided AIP Bootcamp PoC workshops | ~$380B–$460B market cap; ~$4.48B FY25 revenue |
| **[Datadog](https://datadoghq.com)** | Cloud-scale observability and infrastructure monitoring uniting server health metrics, APM, logs, and synthetic checks. | $15/host/mo (Infrastructure Pro) | Free forever up to 5 hosts with 1-day metric retention (no APM/logs) | ~$35B–$45B+ market cap; $2.4B+ annual revenue |
| **[Splunk Infrastructure Monitoring](https://splunk.com)** | Real-time streaming metrics and cloud infrastructure health platform for high-cardinality microservice environments. | $150/GB/day/mo (Enterprise/Cloud) | 14-day free trial (Splunk Cloud) or 500 MB/day free developer license | $28B acquisition by Cisco; $3.5B+ annual revenue |
| **[Dynatrace](https://dynatrace.com)** | AI-powered full-stack observability offering automated infrastructure discovery, Davis AI root-cause analysis, and health scoring. | $0.08/GiB-hour (Full-Stack) | 14-day free trial (full-stack SaaS evaluation, no permanent free tier) | ~$13B–$16B market cap; $1.4B+ annual revenue |
| **[New Relic](https://newrelic.com)** | All-in-one observability platform providing host monitoring, Kubernetes cluster health, and AI-assisted anomaly alerting. | $49/user/mo (Core) + $0.30/GB ingest | Free forever: 100 GB/month data ingest + 1 Full Platform user | $6.5B acquisition valuation; ~$1B annual revenue |
| **[Grafana Cloud](https://grafana.com)** | Managed observability stack built around Prometheus, Loki, Tempo, and Grafana for unified dashboards and IRM. | $19/mo (Pro base) + usage | Free forever: 10k active metric series, 50 GB logs, 50 GB traces | ~$3B–$4B valuation; $250M+ ARR |
| **[PagerDuty](https://pagerduty.com)** | Enterprise digital operations and incident response platform automating on-call schedules, alert routing, and escalations. | $21/user/mo (Professional) | Free forever up to 5 users with basic alerting and on-call scheduling | ~$1.5B–$3B valuation; $400M+ annual revenue |
| **[LogicMonitor](https://logicmonitor.com)** | Hybrid infrastructure monitoring delivering automated discovery and health visibility across cloud, storage, and networks. | ~$22/device/mo (Pro) | 14-day free trial (no permanent free tier) | $2B+ private valuation |
| **[SolarWinds Observability](https://solarwinds.com)** | Comprehensive IT infrastructure, network, database, and server health monitoring suite for hybrid enterprise environments. | $1,638/yr (NPM) / ~$6/node/mo | 14-day to 30-day free trial depending on module (no permanent free tier) | ~$1.5B–$2.5B market cap; ~$700M–$750M annual revenue |
| **[Better Stack](https://betterstack.com)** | Modern uptime monitoring, incident management, status page, and log aggregation platform engineered for fast triage. | $25/mo (Pay-as-you-go / Responder) | Free forever: 10 monitors with 3-min checks, 1 status page, 3 GB logs/mo | Sub-$1B private valuation |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Self-hosted, user-friendly uptime monitoring tool and status page generator supporting HTTP(s), TCP, Ping, DNS, Docker containers, and 90+ alert integrations.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, zero-configuration infrastructure and system health monitoring agent delivering per-second granularity, eBPF collectors, and out-of-the-box anomaly detection.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Industry-standard open-source visualization and operational dashboarding platform supporting unified system health views and multi-channel alerting across 100+ data sources.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  CNCF graduated systems monitoring and alerting toolkit featuring a multi-dimensional time-series model, PromQL query language, and pull-based service discovery.

- **[Glances](https://github.com/nicolargo/glances)** [![GitHub_Stars](https://img.shields.io/github/stars/nicolargo/glances?style=social&color=white)](https://github.com/nicolargo/glances/stargazers)  
  Cross-platform open-source system monitoring tool written in Python offering CLI, web UI, and REST/Prometheus export modes for CPU, memory, disk, and GPU health.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native observability platform unifying host/cluster health metrics, distributed traces, logs, and alerts in one interface.

- **[Beszel](https://github.com/henrygd/beszel)** [![GitHub_Stars](https://img.shields.io/github/stars/henrygd/beszel?style=social&color=white)](https://github.com/henrygd/beszel/stargazers)  
  Lightweight, modern server resource monitoring hub featuring Docker container statistics, historical charts, multi-user support, and configurable health alerts.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective open-source time-series database and monitoring solution compatible with Prometheus for long-term platform health metrics.

- **[Telegraf](https://github.com/influxdata/telegraf)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  
  Plugin-driven server agent for collecting and reporting system, database, IoT, and container health metrics with minimal memory footprint.

- **[Gatus](https://github.com/TwiN/gatus)** [![GitHub_Stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Developer-oriented open-source health dashboard that monitors endpoints and infrastructure services using HTTP, ICMP, TCP, and DNS health assertions.

- **[Alertmanager](https://github.com/prometheus/alertmanager)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Handles deduplication, grouping, silencing, and multi-channel routing of Prometheus health alerts to email, Slack, PagerDuty, and webhooks.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  Vendor-agnostic proxy that receives, processes, and exports telemetry data (metrics, logs, traces) for unified platform health monitoring.

- **[Zabbix](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  Enterprise-grade open-source monitoring solution for tracking server health, network devices, VMs, cloud services, SNMP telemetry, and SLA compliance.

- **[LibreNMS](https://github.com/librenms/librenms)** [![GitHub_Stars](https://img.shields.io/github/stars/librenms/librenms?style=social&color=white)](https://github.com/librenms/librenms/stargazers)  
  Community-driven, auto-discovering PHP/MySQL/SNMP network and server health monitoring platform with alerting, billing, and hardware sensor tracking.

- **[Grafana OnCall](https://github.com/grafana/oncall)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers)  
  Developer-friendly open-source incident response and on-call management tool with Slack/Teams workflows, escalation chains, and alert grouping.

- **[GoAlert](https://github.com/target/goalert)** [![GitHub_Stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  Open-source on-call scheduling, automated escalation, and incident notification platform built by Target for 24/7 platform reliability teams.

- **[Checkmk (Raw Edition)](https://github.com/Checkmk/checkmk)** [![GitHub_Stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers)  
  Comprehensive open-source IT infrastructure, server, container, and network monitoring system featuring auto-discovery and 2,000+ official check plugins.

- **[Icinga 2](https://github.com/Icinga/icinga2)** [![GitHub_Stars](https://img.shields.io/github/stars/Icinga/icinga2?style=social&color=white)](https://github.com/Icinga/icinga2/stargazers)  
  Scalable, distributed open-source infrastructure and service availability monitoring system with flexible rule-based alerting and configuration management.

- **[Statping-ng](https://github.com/statping-ng/statping-ng)** [![GitHub_Stars](https://img.shields.io/github/stars/statping-ng/statping-ng?style=social&color=white)](https://github.com/statping-ng/statping-ng/stargazers)  
  Lightweight open-source status page and external service availability monitor for websites, APIs, and microservices.

- **[OpenNMS](https://github.com/OpenNMS/opennms)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenNMS/opennms?style=social&color=white)](https://github.com/OpenNMS/opennms/stargazers)  
  Carrier-grade open-source network management, fault correlation, and platform performance monitoring suite built for large-scale distributed environments.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-System-Platform-Health-Monitoring&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-System-Platform-Health-Monitoring&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-System-Platform-Health-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-System-Platform-Health-Monitoring&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome-System-Platform-Health-Monitoring**! 🙌  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and sharing it with your DevOps/SRE community
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- System and platform health monitoring agents require privileged host/kernel access and expose infrastructure topology; deployments must enforce TLS/mTLS encryption, strict RBAC, and secrets protection.
