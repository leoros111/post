# Startup Program Audit
### A Windows startup review focused on performance, privacy, and security

**Topic:** #1 – Startup Program Audit

## Project overview
This project examines applications configured to launch automatically when Windows starts. It uses Windows Settings' Startup Apps page and Task Manager screenshots to build an inventory, review reported startup impact, and identify programs that need further privacy or security research.

## Abstract
This project audits the programs configured to run when my Windows computer starts. I focus on three related areas: computer performance, privacy, and basic security awareness. First, I recorded the applications shown in Windows Settings under Apps → Startup, including whether each entry was enabled and the startup-impact label displayed by Windows. I then used Task Manager to take a snapshot of system resource use and visible running applications. The audit separates ordinary optional applications from security-related entries and items whose identity or purpose needs more research. A key part of the project is distinguishing what can be observed locally from what still needs verification. A startup listing can show that an application is configured to launch, but it does not prove that the application sends personal information over the internet. To investigate that question responsibly, I will consult official privacy documentation and, where possible, use network-monitoring evidence to identify connections and determine what data is transmitted. The goal is to understand which applications may affect startup performance, what their stated privacy practices are, and what additional evidence is needed before calling a program suspicious.

## Project goals
- Record startup applications and their enabled/disabled status.
- Preserve Windows' reported startup-impact labels.
- Distinguish optional applications from security-related components.
- Identify entries that need more research instead of guessing.
- Investigate privacy disclosures and possible network activity.
- Explain the limits of the evidence collected.

## Repository contents
- `screenshots/` — screenshots captured during the audit.
- `findings/startup-audit.md` — inventory and initial analysis.
- `research/sources-and-method.md` — research sources and verification plan.

## Current status
**Initial inventory completed; privacy/network verification remains in progress.**

## How to reproduce the audit
1. Open **Settings → Apps → Startup**.
2. Record each listed item, its On/Off status, publisher, and Windows startup-impact label.
3. Open **Task Manager → Processes** and record CPU, memory, disk, and network usage at the time of observation.
4. Research unclear entries using their publisher and official documentation.
5. Use a network monitor only with care; record the process, destination, time, and evidence. A connection alone does not establish exactly what data was sent.

## Important limitation
The screenshots are a snapshot, not a complete forensic network capture. They do not establish what information leaves the computer. The project does not label an application as malicious or as telemetry solely because it appears in the startup list.
