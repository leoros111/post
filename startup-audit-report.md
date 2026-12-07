# Windows Startup Program Audit

## Introduction

For this project, I explored the programs that automatically start when Windows turns on. I wanted to find out which programs run in the background, which ones are necessary, and which ones could be turned off to improve computer performance. I also wanted to learn more about what information these programs might collect.

## Setup and Method

I used my Windows PC and two built-in tools: Windows Settings and Task Manager. First, I opened Settings, went to Apps, and selected Startup. I looked through the list and recorded which applications were turned on and which were turned off. I also recorded the startup impact ratings when Windows displayed them.

After that, I opened Task Manager and checked the computer's CPU, memory, disk, and network usage. I took screenshots of both the startup list and Task Manager so I could use them as evidence.

I chose this topic because most people have programs that automatically open when they turn on their computers, but they might not realize how many are running.

## Startup Program Findings

Here are some of the results from my audit:

| Program | Startup Status | Impact |
|---------|----------------|--------|
| Google Chrome | On | Not measured |
| Grammarly | On | Not measured |
| Microsoft OneDrive | On | High |
| Microsoft Teams | On | Not measured |
| GitHub Update | On | Not measured |
| Windows Security notification icon | On | Low |
| Steam | Off | Disabled |
| SteelSeries GG | Off | Disabled |
| Epic Games Launcher | Off | Disabled |
| Xbox | Off | Disabled |

## Task Manager Results

When I checked Task Manager, these were the resource usage numbers:

| Resource | Usage |
|----------|-------|
| CPU | 4% |
| Memory | 42% |
| Disk | 0% |
| Network | 0% |

I also noticed that Google Chrome was using approximately 2,838.1 MB of memory. Discord was using approximately 397.3 MB.

## Evidence

### Windows Settings: Startup Apps

![Startup apps list, part 1](startup-settings-1.png)

![Startup apps list, part 2](startup-settings-2.png)

### Task Manager: Processes

![Task Manager showing CPU, memory, disk, and network usage](task-manager.png)

## Patterns I Found

One pattern I noticed was that several programs were already turned off. Steam, SteelSeries GG, Epic Games Launcher, and Xbox were not set to open automatically. This makes sense because these programs do not need to run every time the computer starts.

Microsoft OneDrive stood out because Windows gave it a high startup impact rating. This means it may have a bigger effect on startup performance than some of the other programs. However, someone who uses OneDrive to save and synchronize files may still want it enabled.

I also noticed that several programs did not have an impact rating. This means Windows did not provide a rating in the list, not that those programs have no effect.

## Privacy and Security

Another part of this topic is understanding what information applications collect. Companies such as Microsoft, Google, Apple, and Grammarly have privacy policies explaining how their services handle information.

However, looking at the startup list does not show exactly what information leaves the computer. My Task Manager screenshot showed 0% network usage at that moment, but that does not prove that applications never send information. To investigate that further, I would need to use network monitoring tools and examine the connections made by individual programs.

I also cannot say that any program in my screenshots is suspicious just because it starts automatically.

## Conclusion

Overall, this project helped me understand how many different programs can be configured to start automatically. I found that some applications are useful to have running, while others can be left off until they are needed. I also learned that startup impact and privacy are two different things. A program using more resources does not automatically mean it is unsafe, and a program with low impact is not automatically private. Checking startup applications is a simple way for computer users to better understand their computers and potentially improve performance.

## Sources

- [Microsoft Startup Applications](https://support.microsoft.com/windows/configure-startup-applications-in-windows)
- [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)
- [Google Privacy Policy](https://policies.google.com/privacy)
- [Grammarly Privacy Policy](https://www.grammarly.com/privacy-policy)
- [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)
