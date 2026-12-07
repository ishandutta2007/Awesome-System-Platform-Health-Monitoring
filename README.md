# Awesome-System-Platform-Health-Monitoring

# Top System & Platform Health Monitoring Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Infrastructure & Server Health, Uptime & Synthetic Checks, Full-Stack Observability, Incident Alerting & Status Pages*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **System & Platform Health Monitoring**. These tools continuously monitor server vitals, Kubernetes clusters, network availability, application health endpoints, SLO burn rates, and incident escalations to ensure platform reliability and uptime.

**Examples** include Palantir Health Monitoring, Datadog, New Relic, Dynatrace, Grafana Cloud, Prometheus, Better Stack, PagerDuty, LogicMonitor, and SolarWinds (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for metrics & time-series monitoring, real-time system health agents, enterprise network/server monitoring, uptime & status page dashboards, and open-source on-call incident management — ideal for SREs, DevOps engineers, sysadmins, and platform teams building resilient monitoring stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Foundry (Platform Health & Monitoring)](https://palantir.com)**  
  Built-in operational telemetry and system health suite monitoring pipeline execution, compute resource utilization, data freshness SLAs, and platform reliability.

- **[Datadog](https://datadoghq.com)**  
  Cloud-scale observability and infrastructure monitoring platform uniting server health metrics, APM, logs, synthetic checks, and real-time alerting.

- **[New Relic](https://newrelic.com)**  
  All-in-one observability platform providing host monitoring, Kubernetes cluster health, digital experience tracking, and AI-assisted anomaly alerting.

- **[Dynatrace](https://dynatrace.com)**  
  AI-powered full-stack observability platform offering automated infrastructure discovery, Davis AI root-cause analysis, and platform health scoring.

- **[Grafana Cloud](https://grafana.com)**  
  Managed observability stack built around Prometheus, Loki, Tempo, and Grafana for unified infrastructure health dashboards, synthetic monitoring, and IRM.

- **[Better Stack (Uptime & Logs)](https://betterstack.com)**  
  Modern uptime monitoring, incident management, status page, and log aggregation platform engineered for fast incident triage and on-call alerting.

- **[PagerDuty](https://pagerduty.com)**  
  Enterprise digital operations and incident response platform automating on-call schedules, alert routing, noise reduction, and major incident workflows.

- **[LogicMonitor](https://logicmonitor.com)**  
  Hybrid infrastructure monitoring platform delivering automated discovery and health visibility across cloud workloads, data centers, storage, and networks.

- **[SolarWinds Observability](https://solarwinds.com)**  
  Comprehensive IT infrastructure, network, database, and server health monitoring suite built for hybrid and on-premise enterprise environments.

- **[Splunk Infrastructure Monitoring](https://splunk.com)**  
  Real-time streaming metrics and cloud infrastructure health platform designed for high-cardinality microservice and container environments.

## Open-Source GitHub Projects

- **[Prometheus](https://github.com)**  
  CNCF graduated systems monitoring and alerting toolkit featuring a multi-dimensional time-series model, PromQL query language, and pull-based service discovery.

- **[Grafana](https://github.com)**  
  Industry-standard open-source visualization and operational dashboarding platform supporting unified system health views and multi-channel alerting across 100+ data sources.

- **[Netdata](https://github.com)**  
  Real-time, zero-configuration infrastructure and system health monitoring agent delivering per-second granularity, eBPF collectors, and out-of-the-box anomaly detection.

- **[Zabbix](https://github.com)**  
  Enterprise-grade open-source monitoring solution for tracking server health, network devices, VMs, cloud services, SNMP telemetry, and SLA compliance.

- **[VictoriaMetrics](https://github.com)**  
  Fast, cost-effective open-source time-series database and monitoring solution compatible with Prometheus for long-term platform health metrics.

- **[Uptime Kuma](https://github.com)**  
  Self-hosted, user-friendly uptime monitoring tool and status page generator supporting HTTP(s), TCP, Ping, DNS, Docker containers, and 90+ alert integrations.

- **[Gatus](https://github.com)**  
  Developer-oriented open-source health dashboard that monitors endpoints and infrastructure services using HTTP, ICMP, TCP, and DNS health assertions.

- **[Checkmk (Raw Edition)](https://github.com)**  
  Comprehensive open-source IT infrastructure, server, container, and network monitoring system featuring auto-discovery and 2,000+ official check plugins.

- **[Icinga 2](https://github.com)**  
  Scalable, distributed open-source infrastructure and service availability monitoring system with flexible rule-based alerting and configuration management.

- **[LibreNMS](https://github.com)**  
  Community-driven, auto-discovering PHP/MySQL/SNMP network and server health monitoring platform with alerting, billing, and hardware sensor tracking.

- **[OpenNMS](https://github.com)**  
  Carrier-grade open-source network management, fault correlation, and platform performance monitoring suite built for large-scale distributed environments.

- **[Beszel](https://github.com)**  
  Lightweight, modern server resource monitoring hub featuring Docker container statistics, historical charts, multi-user support, and configurable health alerts.

- **[Glances](https://github.com)**  
  Cross-platform open-source system monitoring tool written in Python offering CLI, web UI, and REST/Prometheus export modes for CPU, memory, disk, and GPU health.

- **[Grafana OnCall](https://github.com)**  
  Developer-friendly open-source incident response and on-call management tool (PagerDuty alternative) with Slack/Teams workflows, escalation chains, and alert grouping.

- **[GoAlert](https://github.com)**  
  Open-source on-call scheduling, automated escalation, and incident notification platform built by Target for 24/7 platform reliability teams.

- **[Keep](https://github.com)**  
  Open-source alert management and AIOps platform acting as a single pane of glass to deduplicate, correlate, and automate alerts across 50+ monitoring tools.

- **[SigNoz](https://github.com)**  
  Open-source OpenTelemetry-native observability platform unifying host/cluster health metrics, distributed traces, logs, and alerts in one interface.

- **[OpenObserve](https://github.com)**  
  High-performance, Rust-based open-source observability platform providing unified system metrics, log search, traces, and health alerting.

- **[Coroot](https://github.com)**  
  Open-source eBPF-powered observability and platform health tool featuring automated service maps, SLO tracking, and root-cause diagnostics.

- **[OneUptime](https://github.com)**  
  Complete open-source observability and reliability platform combining uptime monitoring, public status pages, incident management, on-call rotations, and logs.

### Additional Strong Open-Source Options

- **[Prometheus Node Exporter](https://github.com)** for exposing granular Linux/UNIX hardware, kernel, filesystem, and network interface health metrics.
- **[cAdvisor](https://github.com)** for analyzing real-time resource usage and performance characteristics of running Docker and Kubernetes containers.
- **[Alertmanager](https://github.com)** for handling deduplication, grouping, silencing, and multi-channel routing of Prometheus health alerts.
- **[Statping-ng](https://github.com)** for a lightweight open-source status page and external service availability monitor.
- **[n8n](https://github.com)** for automating self-healing remediation runbooks, server restart webhooks, and incident war-room creation when health checks fail.

**Frameworks for building custom systems**: Combine **Prometheus + Node Exporter** or **Netdata** (real-time system & container health collection), **VictoriaMetrics + Grafana** (long-term metric storage & dashboards), **Uptime Kuma** or **Gatus** (external endpoint & status page checks), and **Grafana OnCall + Keep** (alert correlation & 24/7 on-call escalation) for a complete open-source System & Platform Health Monitoring stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- System and platform health monitoring agents require privileged host/kernel access and expose infrastructure topology; deployments must enforce TLS/mTLS encryption, strict RBAC, and secrets protection.
