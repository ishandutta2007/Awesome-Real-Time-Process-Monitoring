# Awesome-Real-Time-Process-Monitoring

# Top Real-Time Process Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Live Process Visibility, Resource Attribution & System Observability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Process Monitoring**. These tools show what is running on a system right now—CPU, memory, disk I/O, and network usage per process—so operators can identify resource hogs, debug performance issues, and detect anomalous behavior as it happens.

**Examples** include Datadog Live Processes, Netdata, Sysdig, New Relic Infrastructure, Dynatrace OneAgent, Grafana Agent, Checkmk, LogicMonitor, htop, Glances, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is one of the **strongest categories for open-source tooling** in the entire series. The terminal process viewer space is mature and crowded: **htop** remains the de facto interactive process inspector, **btop** adds visual resource graphs, **Glances** offers broad cross-platform monitoring with remote modes, and **atop** provides historical process accounting for post-mortem analysis . **Netdata** and **Checkmk** are full open-source observability platforms with real-time dashboards and alerting . The gap versus SaaS is correlation depth—Datadog and Dynatrace connect process metrics to distributed traces and application topology, while open-source tools focus on host-level visibility.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Live Processes](https://www.datadoghq.com/)**  
  Real-time process-level visibility within Datadog's observability platform; correlates process metrics with infrastructure, APM traces, and logs for full-stack debugging.

- **[Sysdig Monitor](https://sysdig.com/)**  
  Container and Kubernetes-native monitoring with process-level visibility, system call capture, and runtime security; strong for cloud-native environments where process activity needs forensic depth .

- **[New Relic Infrastructure](https://newrelic.com/)**  
  Host and process monitoring integrated with New Relic's APM and distributed tracing; correlates process resource usage with application performance.

- **[Dynatrace OneAgent](https://www.dynatrace.com/)**  
  Automatic process discovery and deep monitoring via OneAgent; maps process dependencies and resource consumption to the broader Smartscape topology.

- **[Grafana Cloud](https://grafana.com/)**  
  Managed observability with process metrics via Grafana Alloy/Agent and integrations; combines Prometheus metrics, Loki logs, and Tempo traces in unified dashboards .

- **[Checkmk](https://checkmk.com/)**  
  Unified infrastructure monitoring with process checks, real-time dashboards, and alerting; open-source edition available, with managed cloud and enterprise tiers .

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  Agentless and agent-based monitoring with process-level visibility across hybrid infrastructure; AI-powered alerting and topology mapping.

- **[Sematext](https://sematext.com/)**  
  Monitoring and logging platform with process metrics, container visibility, and anomaly detection; positioned for DevOps teams wanting integrated observability.

## Open-Source GitHub Projects

- **[htop](https://github.com/htop-dev/htop)**  
  The de facto interactive process viewer for Unix systems; scrollable process list, full command lines, tree view, sorting/filtering, and process actions (kill, renice) without memorizing PIDs. Written in C with ncurses; available in nearly every distribution repository . **Best for**: direct process inspection and control during live troubleshooting.

- **[btop](https://github.com/aristocratos/btop)**  
  Visual all-in-one TUI successor to bashtop/bpytop; combines process management with CPU, memory, disk, and network graphs, themes, and optional GPU information . **Caveat**: Unicode/Braille graph characters can render poorly in some terminals or SSH sessions .

- **[Glances](https://github.com/nicolargo/glances)**  
  Cross-platform system monitor with a compact interface covering CPU, memory, disks, network, sensors, and processes. Supports curses UI, web interface, client/server mode, API access, and export to files or databases . **Trade-off**: Python dependencies and more visual noise than htop . **Best for**: broad visibility across multiple resource dimensions and remote monitoring.

- **[atop](https://github.com/Atoptool/atop)**  
  TUI performance monitor with **long-term process accounting**: logs all process activity (even processes that have finished) and can replay historical moments for post-mortem analysis . Daemon mode runs with ~5MB RAM footprint . **Best for**: forensic analysis of intermittent issues and server crashes.

- **[Netdata](https://github.com/netdata/netdata)**  
  Real-time infrastructure observability platform (GPL-3.0, 81k+ stars) with per-second granularity, automated anomaly detection, and dashboards for systems, containers, applications, and Kubernetes . **Best for**: high-resolution real-time monitoring with minimal configuration.

- **[Checkmk (open-source edition)](https://github.com/Checkmk/checkmk)**  
  Complete IT infrastructure monitoring (GPL-2.0, 2.6k+ stars) covering servers, networks, applications, databases, and containers; unified dashboards and alerting with a free tier for smaller environments .

### Additional Strong Open-Source Options

- **denet** — Streaming process monitor for a single running process and its children; tracks CPU, memory, I/O, and threads with adaptive sampling, optional GPU/eBPF support, and JSONL export for reports . **Best for**: profiling a specific workload rather than whole-system monitoring.
- **bottom (btm)** — Cross-platform Rust-based graphical process/system monitor with process and system views .
- **nmon** — Traditional performance monitor covering CPU, memory, disks, filesystems, network, and processes; closer to performance analysis than an htop clone .
- **procs** — Modern replacement for `ps` written in Rust; useful for scriptable process inspection .

**Frameworks for building custom systems**: For **interactive process troubleshooting**, **htop** is the default choice—fast, ubiquitous, and process-first . For **visual resource overview**, **btop** combines process management with graphs . For **remote or multi-metric monitoring**, **Glances** offers client/server and API modes . For **historical process accounting**, **atop** is uniquely capable of replaying past activity . For **platform-level observability**, **Netdata** provides real-time dashboards with anomaly detection out of the box . For **enterprise infrastructure monitoring**, **Checkmk's open-source edition** covers broad coverage without licensing fees . None of these match Datadog or Dynatrace's ability to correlate process metrics with distributed traces and application topology.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Scope varies significantly**: htop, btop, and bottom are **interactive process viewers**; atop adds **historical accounting**; Glances and Netdata are **system monitors**; Checkmk and Datadog are **infrastructure platforms**. These are not interchangeable—a process viewer does not provide alerting, and a platform does not necessarily give you htop's keystroke-level process control.
- **CPU percentage semantics differ**: Some tools show a process above 100% when it uses multiple logical CPUs; others normalize against total capacity . Verify how your tool reports multi-core usage before drawing conclusions.
- **Container and namespace views matter**: A monitor run on the host, inside Docker, in Kubernetes, or within an LXC scope may see different processes and resource limits. Record where the monitor was executed .
- **Historical data requires preparation**: atop, sysstat, and similar tools cannot reconstruct detailed history that was never collected—enable logging before you need it .
- **Licensing varies**: htop is GPL, btop is GPL, Glances is LGPL, Netdata is GPL-3.0, Checkmk open-source is GPL-2.0, denet is GPL-3 . Verify compatibility with your distribution model.

---

**Made for system administrators, SREs, and developers evaluating real-time process visibility and system monitoring options.**  
Let's make process monitoring more open, granular, and operationally honest.
