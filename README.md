# Windows Security Auditor

A Windows desktop tool for auditing **Scheduled Tasks**, **Group Policy / local security settings**, and **registry persistence** from a cybersecurity and IT operations perspective.

**Author:** [ScriptedBits](https://github.com/scriptedbits)

This repository contains the pre-built executable. No Python or additional dependencies are required.

## Download

Grab the latest `WindowsSecurityAuditor.exe` from the [Releases](https://github.com/scriptedbits/windows-security-auditor/releases) page (or the repository root).

## Requirements

- Windows 10 / 11 or Windows Server
- Administrator rights (the tool will prompt for UAC on launch)

## How to Run

1. Download `WindowsSecurityAuditor.exe`
2. Right-click → **Run as administrator** (or just double-click and approve the UAC prompt)
3. Click **Run New Scan**

## Features

- **Scheduled Tasks** — Full list with trigger/schedule, next run, actions, and risk level
- **Risk scoring** with hover tooltips explaining why each item was flagged
- **Persistence / Registry** tab — Common Run keys, Winlogon, and other persistence locations
- **GPO & Local Security** — Domain GPOs (when available) + local policy via secedit (works on non-domain PCs)
- **Baseline compliance** — Optional checks against CIS Benchmarks and Microsoft Security Compliance Toolkit
- **Scan history & change tracking** — Save scans and compare two results
- **Dark / Light mode**
- **AI-ready export** — Copy findings or generate a prompt for Grok / ChatGPT
- OS banner showing Windows version, Workstation/Server, and domain name when joined

## How Risk Levels Are Determined

| Level | Conditions |
|-------|------------|
| **HIGH** | Runs as SYSTEM on a non-Microsoft path, points to a user-writable location (Temp, AppData, ProgramData, Downloads…), or uses an encoded LOLBin |
| **MEDIUM** | Hidden non-Microsoft, Highest privileges, non-Microsoft path, or other suspicious indicators |
| **LOW** | No major red flags detected |

Hover any Risk cell for the exact reasons.

## Baseline Checks

In **Settings** you can enable:

- CIS Benchmarks
- Microsoft Security Compliance Toolkit

The tool compares password policy, account lockout, and key audit settings and reports deviations in the Recommendations tab.

## Saved Scans

Scans are saved as JSON files next to the executable (in a `scans` folder). Each file contains the full task list, registry persistence entries, GPO data, local security summary, and recommendations. Use **Compare Two Scans** to see what changed.

## Code Signing

The executable may be signed. You can verify the signature with:

```powershell
signtool verify /pa WindowsSecurityAuditor.exe
```

## License

MIT License — see [LICENSE](LICENSE) file.

## Support / Issues

Report issues at: https://github.com/scriptedbits/windows-security-auditor/issues
