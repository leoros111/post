# Research Sources and Method

## What the screenshots can and cannot prove
The Windows Startup Apps page records whether an item is configured to launch at sign-in and displays Windows' estimated startup impact. It does not identify all network traffic or prove what information is transmitted. Task Manager's Processes page is a point-in-time view of resource use, not a record of all activity since boot.

## Official documentation to consult
These are starting points for research. Read the relevant sections and record the date accessed when preparing the final submission.

- Microsoft Support – Configure startup applications in Windows: https://support.microsoft.com/windows/configure-startup-applications-in-windows
- Microsoft Privacy Statement: https://privacy.microsoft.com/privacystatement
- Google Privacy Policy: https://policies.google.com/privacy
- Grammarly Privacy Policy: https://www.grammarly.com/privacy-policy
- Apple Privacy Policy: https://www.apple.com/legal/privacy/
- GitHub Privacy Statement: https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement

## Research questions
1. What does each selected application do?
2. What categories of information does its publisher say may be collected?
3. Does the publisher describe diagnostics, analytics, synchronization, or personalization?
4. What network connections are visible while the application is in use?
5. Can a connection be tied to a particular process and explained using reliable documentation?

## Suggested evidence method
For a deeper network investigation, Windows Resource Monitor (`resmon`) can show processes with network activity and their remote addresses. Record the process name, time, remote address/domain if available, and what the application was doing. A remote connection alone does not reveal the contents of encrypted traffic. Do not intercept other people's traffic or attempt to bypass encryption or access controls.

## Classification rules used in this project
- **Needed / security-related:** components connected to system security or core functionality. Confirm the exact role before deciding whether disabling them is safe.
- **Optional:** user applications that do not need to launch automatically for Windows to operate.
- **Telemetry:** use this label only when reliable documentation or technical evidence supports collection/transmission of diagnostics or usage data.
- **Suspicious / needs investigation:** use this only for an unexplained or untrusted item that warrants further identification. An unfamiliar name alone is not proof of malware.

## Research limitation
The current evidence consists of screenshots supplied for the project. No packet capture or verified per-process network log was supplied. Therefore this project does not claim to have confirmed specific data leaving the computer.
