# Startup Audit – Initial Findings

## 1. Method
I used **Windows Settings → Apps → Startup** to record startup entries, their On/Off state, publisher where visible, and the startup-impact label displayed by Windows. I also captured **Task Manager → Processes** as a snapshot of resource usage.

## 2. Startup inventory

| Startup entry | Status | Publisher shown | Windows startup impact | Initial classification / note |
|---|---|---|---|---|
| Calendar | Off | Microsoft Corporation | No impact | Optional |
| Copilot | Off | Microsoft Corporation | No impact | Optional |
| EpicGamesLauncher | Off | Epic Games, Inc. | No impact | Optional |
| Files | Off | Microsoft Corporation | No impact | Optional; exact app identity can be checked if needed |
| G HUB | Off | Logitech, Inc. | No impact | Optional peripheral software |
| Google Chrome | On | Google LLC | Not measured | Optional |
| Grammarly | On | Grammarly Inc. | Not measured | Optional |
| Hamachi Client Application | Off | LogMeIn Inc. | No impact | Optional networking/VPN-related software |
| Microsoft 365 Copilot | Off | Microsoft Corporation | No impact | Optional |
| Microsoft Defender | Off | Microsoft Corporation | No impact | Security-related entry; this status alone does not show whether Defender protection is off |
| Microsoft Edge | Off | Microsoft Corporation | No impact | Optional |
| Microsoft OneDrive | On | Microsoft Corporation | High impact | Optional sync application; highest reported impact in the screenshots |
| Microsoft Teams | On | Microsoft Corporation | Not measured | Optional communication application |
| Steam | Off | Valve Corporation | No impact | Optional |
| SteelSeries GG | Off | SteelSeries A/S | No impact | Optional peripheral software |
| Update | On | GitHub | Not measured | Needs identification; publisher shown as GitHub |
| Voicemod | Off | Voicemod | No impact | Optional audio software |
| Windows Security notification icon | On | Microsoft Corporation | Low impact | Security-related notification component |
| Xbox | Off | Microsoft Corporation | No impact | Optional |
| iCloud | Off | Apple Inc. | No impact | Optional Apple services |
| iCloud Drive | Off | Apple Inc. | No impact | Optional file synchronization |
| iCloud Keychain | Off | Apple Inc. | No impact | Optional password/keychain integration |
| iCloud Photos | Off | Apple Inc. | No impact | Optional photo synchronization |
| iCloud Shared Albums | Off | Apple Inc. | No impact | Optional photo-sharing integration |
| ms-teams | On | Not shown | Not measured | Likely Teams-related based on its name, but needs verification |
| stats.cc | Off | Not fully visible | Not measured | Needs identification; screenshot cuts off the entry |

**Inventory note:** The screenshots show 26 entries in total, including the partially visible `stats.cc` row. Some entries are not fully identifiable from the screenshots, so they are marked for follow-up rather than assigned a definitive purpose.

## 3. Initial observations
- Several applications were enabled: Google Chrome, Grammarly, Microsoft OneDrive, Microsoft Teams, GitHub's `Update` entry, Windows Security notification icon, and `ms-teams`.
- Windows labels OneDrive as **High impact** and Windows Security notification icon as **Low impact**.
- Other enabled entries show **Not measured**. This is not the same as having no impact.
- Most listed applications were disabled.
- No item can be called suspicious based on these screenshots alone.

## 4. Task Manager snapshot
At the time of the screenshot, Task Manager displayed:
- CPU: 4%
- Memory: 42%
- Disk: 0%
- Network: 0%

Visible application memory use:
- Google Chrome: 2,838.1 MB
- Discord: 397.3 MB
- Settings: 50.0 MB
- SteelSeries GG Client: 56.5 MB
- Task Manager: 72.6 MB

This is only a single moment in time. It does not prove that startup settings caused the displayed memory use. Chrome's memory use can vary with the number of tabs, extensions, and browser processes.

## 5. Privacy and data leaving the computer
The startup screenshots do **not** show what data an application transmits. A program being enabled at startup, or appearing in Task Manager, is not proof that it sends telemetry or personal information.

For each application selected for deeper research, the next step is to:
1. Identify the exact application and publisher.
2. Read the publisher's official privacy documentation.
3. Record the types of information the publisher says it may collect.
4. If practical, observe network connections while the application is running.
5. Avoid claiming that a specific data field was transmitted unless packet-level or other reliable evidence supports that conclusion.

Priority entries for follow-up are Chrome, Grammarly, OneDrive, Teams, and the unidentified `Update` and `stats.cc` entries. These are research priorities, not accusations.

## 6. Preliminary conclusion
The audit identified a number of applications configured to launch automatically, with OneDrive receiving the highest Windows startup-impact rating in the screenshots. The Task Manager snapshot showed 42% memory use and 4% CPU use at that moment. The evidence provides a useful starting point for discussing startup performance, but it does not yet establish which applications transmit data. Further research using official privacy documentation and carefully collected network evidence is needed before making conclusions about telemetry or suspicious activity.

## 7. Evidence
- `../screenshots/startup-apps-top.png`
- `../screenshots/startup-apps-bottom.png`
- `../screenshots/task-manager-processes.png`
