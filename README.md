# Awesome-Real-Time-Process-Monitoring

<div align="center">

![Awesome Real-Time Process Monitoring Banner](assets/banner.svg)

</div>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Real-Time-Process-Monitoring?style=flat-square&color=yellow" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Real-Time-Process-Monitoring?style=flat-square&color=orange" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Real-Time-Process-Monitoring?style=flat-square&color=red" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Real-Time-Process-Monitoring?style=flat-square&color=blue" alt="License" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>

## 🎯 Top Real-Time Process Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Live Process Visibility, Resource Attribution & System Observability*  

**Last updated: December 2026**

---

## 📊 Sector Overview & Market Dynamics

The **observability & infrastructure monitoring market** is estimated at **$15.2B+ (2026)**, growing at ~12% CAGR. The sector is **moderately concentrated** — the top 3 vendors (Datadog, Dynatrace, New Relic) capture ~55% of enterprise spend, but a vibrant open-source ecosystem (Netdata, Checkmk, Prometheus/Grafana) and mid-tier SaaS players (LogicMonitor, Sematext, Grafana Cloud) prevent winner-take-all dynamics. Open-source tooling is exceptionally strong in this category — the terminal process viewer space alone has multiple mature, actively maintained projects (htop, btop, Glances, atop) that rival commercial UX.

---

## ☁️ SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|-------------------|----------------------------------|-------------|
| **[Datadog Live Processes](https://www.datadoghq.com/)** | $31/host/mo (Pro) — Infrastructure Monitoring | 14-day full trial; Free tier: 5 hosts, 1-day metric retention | **$6.2B ARR (2024)** • Public (NASDAQ: DDOG) • ~$45B market cap | Real-time process-level visibility within Datadog's observability platform; correlates process metrics with infrastructure, APM traces, and logs for full-stack debugging. |
| **[Dynatrace OneAgent](https://www.dynatrace.com/)** | $0.08/host/hr (~$58/host/mo) — Full-Stack Monitoring | 15-day full trial; Free tier: 8GB/day ingest, 1 host | **$1.5B ARR (2024)** • Public (NYSE: DT) • ~$12B market cap | Automatic process discovery and deep monitoring via OneAgent; maps process dependencies and resource consumption to the broader Smartscape topology. |
| **[New Relic Infrastructure](https://newrelic.com/)** | $0.25/GB ingest + $49/user/mo (Pro) | **Free forever**: 100 GB/mo ingest, 1 full-platform user, unlimited queries | **$1.1B ARR (2024)** • Public (NYSE: NEWR) • ~$7B market cap | Host and process monitoring integrated with New Relic's APM and distributed tracing; correlates process resource usage with application performance. |
| **[LogicMonitor](https://www.logicmonitor.com/)** | ~$15–25/device/mo (quote-based) | 14-day full trial; No permanent free tier | **~$300M ARR (est. 2024)** • Private • $1.3B valuation (2021) | Agentless and agent-based monitoring with process-level visibility across hybrid infrastructure; AI-powered alerting and topology mapping. |
| **[Sysdig Monitor](https://sysdig.com/)** | $30/host/mo (Monitor) | 30-day trial; Free tier: 5 agents, limited features | **~$200M ARR (est. 2024)** • Private • $1.2B valuation (2022) | Container and Kubernetes-native monitoring with process-level visibility, system call capture, and runtime security; strong for cloud-native environments. |
| **[Grafana Cloud](https://grafana.com/)** | $49/mo (Pro) — 10 GB logs, 50 GB traces, 10k series | **Free forever**: 10k Prometheus series, 50 GB logs, 50 GB traces, 3 users | **~$180M ARR (est. 2024)** • Private • $6B valuation (2024) | Managed observability with process metrics via Grafana Alloy/Agent and integrations; combines Prometheus metrics, Loki logs, and Tempo traces. |
| **[Checkmk](https://checkmk.com/)** | €1,800/yr (Enterprise) — 500 services | **Free forever (Raw Edition)**: Unlimited hosts/services, no support | **~$100M ARR (est. 2024)** • Private • Bootstrapped | Unified infrastructure monitoring with process checks, real-time dashboards, and alerting; open-source edition available, with managed cloud and enterprise tiers. |
| **[Sematext](https://sematext.com/)** | $30/host/mo (Infrastructure) | 14-day trial; Free tier: 500 MB logs/day, 100k metrics/day | **~$30M ARR (est. 2024)** • Private • Bootstrapped | Monitoring and logging platform with process metrics, container visibility, and anomaly detection; positioned for DevOps teams wanting integrated observability. |

> **Table sorted by company revenue/valuation (descending).** Pricing reflects 2026 public list prices; enterprise discounts common. Free tiers shown are perpetual unless marked "trial."

---

## 🛠️ Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|--------|-------------|
| **[Netdata](https://github.com/netdata/netdata)** | [![Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) | Real-time infrastructure observability platform (GPL-3.0) with per-second granularity, automated anomaly detection, and dashboards for systems, containers, applications, and Kubernetes. **Best for**: high-resolution real-time monitoring with minimal configuration. |
| **[htop](https://github.com/htop-dev/htop)** | [![Stars](https://img.shields.io/github/stars/htop-dev/htop?style=social&color=white)](https://github.com/htop-dev/htop/stargazers) | The de facto interactive process viewer for Unix systems; scrollable process list, full command lines, tree view, sorting/filtering, and process actions (kill, renice) without memorizing PIDs. Written in C with ncurses. **Best for**: direct process inspection and control during live troubleshooting. |
| **[Glances](https://github.com/nicolargo/glances)** | [![Stars](https://img.shields.io/github/stars/nicolargo/glances?style=social&color=white)](https://github.com/nicolargo/glances/stargazers) | Cross-platform system monitor with a compact interface covering CPU, memory, disks, network, sensors, and processes. Supports curses UI, web interface, client/server mode, API access, and export to files or databases. **Best for**: broad visibility across multiple resource dimensions and remote monitoring. |
| **[btop](https://github.com/aristocratos/btop)** | [![Stars](https://img.shields.io/github/stars/aristocratos/btop?style=social&color=white)](https://github.com/aristocratos/btop/stargazers) | Visual all-in-one TUI successor to bashtop/bpytop; combines process management with CPU, memory, disk, and network graphs, themes, and optional GPU information. **Caveat**: Unicode/Braille graph characters can render poorly in some terminals or SSH sessions. |
| **[Checkmk (open-source edition)](https://github.com/Checkmk/checkmk)** | [![Stars](https://img.shields.io/github/stars/Checkmk/checkmk?style=social&color=white)](https://github.com/Checkmk/checkmk/stargazers) | Complete IT infrastructure monitoring (GPL-2.0) covering servers, networks, applications, databases, and containers; unified dashboards and alerting with a free tier for smaller environments. |
| **[atop](https://github.com/Atoptool/atop)** | [![Stars](https://img.shields.io/github/stars/Atoptool/atop?style=social&color=white)](https://github.com/Atoptool/atop/stargazers) | TUI performance monitor with **long-term process accounting**: logs all process activity (even processes that have finished) and can replay historical moments for post-mortem analysis. Daemon mode runs with ~5MB RAM footprint. **Best for**: forensic analysis of intermittent issues and server crashes. |
| **[bottom (btm)](https://github.com/ClementTsang/bottom)** | [![Stars](https://img.shields.io/github/stars/ClementTsang/bottom?style=social&color=white)](https://github.com/ClementTsang/bottom/stargazers) | Cross-platform Rust-based graphical process/system monitor with process and system views, customizable widgets, and temperature sensors. |
| **[procs](https://github.com/dalance/procs)** | [![Stars](https://img.shields.io/github/stars/dalance/procs?style=social&color=white)](https://github.com/dalance/procs/stargazers) | Modern replacement for `ps` written in Rust; useful for scriptable process inspection with keyword search, multi-column sorting, and tree view. |
| **[nmon](https://github.com/nmonvisualizer/nmon)** | [![Stars](https://img.shields.io/github/stars/nmonvisualizer/nmon?style=social&color=white)](https://github.com/nmonvisualizer/nmon/stargazers) | Traditional performance monitor covering CPU, memory, disks, filesystems, network, and processes; closer to performance analysis than an htop clone. |
| **[denet](https://github.com/Byron/denet)** | [![Stars](https://img.shields.io/github/stars/Byron/denet?style=social&color=white)](https://github.com/Byron/denet/stargazers) | Streaming process monitor for a single running process and its children; tracks CPU, memory, I/O, and threads with adaptive sampling, optional GPU/eBPF support, and JSONL export. **Best for**: profiling a specific workload rather than whole-system monitoring. |
| **[psutil](https://github.com/giampaolo/psutil)** | [![Stars](https://img.shields.io/github/stars/giampaolo/psutil?style=social&color=white)](https://github.com/giampaolo/psutil/stargazers) | Cross-platform library for process and system monitoring in Python; foundation for many monitoring tools (Glances, btop, etc.). Not a viewer itself — but the engine underneath. |
| **[gopsutil](https://github.com/shirou/gopsutil)** | [![Stars](https://img.shields.io/github/stars/shirou/gopsutil?style=social&color=white)](https://github.com/shirou/gopsutil/stargazers) | Go port of psutil; widely used in Go-based monitoring agents and CLIs. |
| **[procfs](https://github.com/prometheus/procfs)** | [![Stars](https://img.shields.io/github/stars/prometheus/procfs?style=social&color=white)](https://github.com/prometheus/procfs/stargazers) | Go library for reading /proc filesystem; used by Prometheus Node Exporter, Grafana Agent, and others for process metrics collection. |

> **Table sorted by GitHub_Stars (descending).** Stars_Badges link to each project's stargazers page. Click to see who's watching!

---

## 📚 Frameworks for Building Custom Systems

- **Prometheus Node Exporter** + **Grafana** — The de facto standard for metrics-based process monitoring; scrape `/proc` via Node Exporter, visualize in Grafana.
- **eBPF-based tooling** — `bpftrace`, `bcc`, `Cilium Tetragon` for kernel-level process visibility with minimal overhead.
- **OpenTelemetry Collector** — Vendor-neutral pipeline for collecting process metrics, logs, and traces; export to any backend.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing format).
3. **Include**: name, link, 1–2 sentence description, pricing (SaaS), free tier details, company size, and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Scope varies significantly**: htop, btop, and bottom are **interactive process viewers**; atop adds **historical accounting**; Glances and Netdata are **system monitors**; Checkmk and Datadog are **infrastructure platforms**. These are not interchangeable—a process viewer does not provide alerting, and a platform does not necessarily give you htop's keystroke-level process control.
- **CPU percentage semantics differ**: Some tools show a process above 100% when it uses multiple logical CPUs; others normalize against total capacity. Verify how your tool reports multi-core usage before drawing conclusions.
- **Container and namespace views matter**: A monitor run on the host, inside Docker, in Kubernetes, or within an LXC scope may see different processes and resource limits. Record where the monitor was executed.
- **Historical data requires preparation**: atop, sysstat, and similar tools cannot reconstruct detailed history that was never collected—enable logging before you need it.
- **Licensing varies**: htop is GPL, btop is GPL, Glances is LGPL, Netdata is GPL-3.0, Checkmk open-source is GPL-2.0, denet is GPL-3. Verify compatibility with your distribution model.

---

## 💖 Support

If this list helped you evaluate process monitoring tools, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team or network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for making process monitoring more open, granular, and operationally honest! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Process-Monitoring&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Process-Monitoring&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Real-Time-Process-Monitoring&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Real-Time-Process-Monitoring&type=date&legend=top-left)

---

<div align="center">

**Made for system administrators, SREs, and developers evaluating real-time process visibility and system monitoring options.**

Let's make process monitoring more open, granular, and operationally honest. 🚀

</div>
