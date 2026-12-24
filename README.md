# achryrn

I build tools that collect evidence and make it inspectable: OSINT scanners,
endpoint security, backup software, and small-model agent labs. I also work on
a Firefox-based browser and self-host the services I use.

## Featured work

### [OASIP](https://github.com/achryrn/oasip)

A passive attack surface platform. It maps subdomains, certificates, leaked
credentials, employee identities, and running technologies, then correlates
the evidence into a risk score and a report. Python, FastAPI, React, SQLite,
and STIX 2.1 output.

### [Sentinel](https://github.com/achryrn/sentinel)

A read-only Windows endpoint scanner in C# and .NET 10. It inspects files,
processes, memory, network sockets, and persistence, then turns the evidence
into risk-scored findings with MITRE ATT&CK tags. WPF dashboard, CLI, service,
and 155 xUnit tests.

### [Stratus](https://github.com/achryrn/stratus)

A minimalist browser built on the Firefox engine through the Floorp overlay.
Privacy controls, per-mode DNS and VPN routing, network activity views, and a
release pipeline for Windows. TypeScript and MPL 2.0.

### [bewok-minecraft-bot](https://github.com/achryrn/bewok-minecraft-bot)

A Mineflayer bot that plans, executes, and reflects on tasks in an offline
Minecraft server. It mines, builds, fights, follows, and remembers what went
wrong. JavaScript, 288 tests, CI on Node 20, 22, and 24.

### [agent-lab](https://github.com/achryrn/agent-lab)

A small-model lab: QLoRA training on free Kaggle T4 GPUs, a tool-calling agent
harness, and fixed behavior and security evals. The reports include the failed
cases and the reason for each failure.

## More

- [daily-backup-software](https://github.com/achryrn/daily-backup-software) -
  PySide6 backup manager with job history, checksums, and local targets.
- [system-report](https://github.com/achryrn/system-report) - cross-platform
  startup report with disk, memory, battery, and autostart checks.
- [Archive](https://github.com/achryrn/Archive) - write-ups and screenshots
  from HomeNode and Lyricryn, two retired personal projects.

## Stack

Python, C#, TypeScript, JavaScript, Rust, SQL, Bash, PowerShell. FastAPI,
SQLAlchemy, PySide6, WPF, .NET, React, Flask, llama.cpp, Docker, Nginx,
Cloudflare Tunnel, and Tailscale.

## How I work

I write down what works and what does not. If a project has no public binary,
the README says so. If a test suite is small, the README gives the count. I
prefer a working local tool over a demo that only looks finished.

## Contact

Open an issue on the repository that fits your question. I read GitHub issues
more often than direct messages.
