<h1 align="center">Sophos Central Endpoint - Cloud-Managed Endpoint Security for Windows 10/11</h1>

<p align="center"><i>Sophos Central Endpoint is a cloud-managed endpoint protection suite from Sophos that combines deep learning malware detection, exploit prevention, web control and ransomware rollback in a single agent. It is built for IT security teams who administer many Windows machines from one web console rather than configuring each PC by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Sophos Central Endpoint on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://lucia-web63.github.io/sophos-central-endpoint/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Sophos Central Endpoint

Sophos Central Endpoint is an endpoint protection platform made by Sophos, a long-established security vendor. Unlike antivirus tools that live entirely on the local machine and rely on a periodically updated signature file, this product keeps its policy, threat intelligence and reporting in the Sophos Central cloud console, so a change made once reaches every enrolled computer. Deep learning models run locally on the endpoint to catch never-seen malware, which separates it from older signature-only scanners that miss new variants until a definition update arrives.

The agent is built for Windows 10 and 11 desktops and laptops in organizations where somebody has to answer the question "are all our machines protected right now?" It inspects executables, scripts, documents and browser traffic, and it sits alongside the operating system's built-in Defender rather than fighting it, registering itself as the primary antivirus so the two do not scan the same file twice. Administrators enroll machines, group them into policies and watch alerts from a browser, while end users mostly notice only the occasional blocked download or phishing page.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | 1.5 GHz dual-core | 2.5 GHz quad-core or faster |
| RAM | 2 GB | 8 GB or more |
| Network | Outbound HTTPS to Sophos Central | Always-on broadband connection |
| Storage | 4 GB free disk space | 10 GB free on an SSD |
| Console access | Modern browser for Sophos Central | Current Chrome, Edge or Firefox |

## What It Does

* Scans files, scripts and memory using deep learning models trained on hundreds of millions of malware samples.
* Blocks exploits that target known vulnerabilities in browsers, Office documents and the Windows kernel before code can run.
* Filters web traffic by category and URL so administrators can stop access to phishing, malware and policy-restricted sites.
* Records changes to protected documents and rolls them back if ransomware encrypts them.
* Quarantines suspicious files and reports each detection to the Sophos Central console for review.
* Enforces device and application rules, including blocking unauthorized USB storage and unwanted programs.
* Applies policy changes from the cloud console to every enrolled machine without a restart.

## Why It's Useful

If a finance team member opens an invoice attachment that a traditional antivirus has never seen, the deep learning engine is what catches it. Signature-based tools need a sample to be reported and a definition to ship, which can take hours; the model on the endpoint makes a judgment immediately. That gap is exactly where most modern ransomware and phishing payloads land, and it is the reason security teams move away from definition-only scanning.

Ransomware rollback is the feature people appreciate after the fact. When a protected document is encrypted, the agent keeps a local record of the change and can restore the file to its prior state, so a single infected laptop does not turn into an afternoon of restoring from backups. For a small IT team without a dedicated incident responder, that difference matters.

The single console is what makes it practical at scale. Instead of remoting into fifty laptops to check whether protection is on, an administrator opens Sophos Central, sees which machines are out of policy, and fixes them in one place. Alerts arrive by email or in the dashboard, so a suspicious detection on a remote worker's machine does not go unnoticed until the next site visit.

## Getting Started

1. Download the Sophos Central Endpoint installer from your Sophos Central console under Protect Devices, and run the `.exe` on the target Windows 10/11 machine.
2. Accept the license and let the installer register the agent with your Sophos Central tenant using the token embedded in the download.
3. Open the Sophos Central console in a browser, find the newly enrolled device under Devices, and assign it to the correct user or group.
4. Review the default policy on the Policies tab and enable ransomware protection and web control if your organization needs them.
5. Run a full scan from the agent's local interface, then confirm the result appears under Logs and Reports in the console.
6. Test detection with a harmless sample from the EICAR test file and verify that the alert reaches the dashboard.

## Common Tasks

**Enroll a new laptop.** Download the installer from Protect Devices in Sophos Central, run it on the Windows machine, and let the agent register. The device appears in the console within a minute and inherits the policy for its group.

**Roll back an encrypted document.** Open the Sophos Endpoint agent, go to Ransomware Protection, and choose Restore to see the protected file versions. Pick the point before the encryption event and confirm the restore.

**Block a website category.** In Sophos Central, open Web > Policies, edit the policy assigned to the group, and add the category to the blocked list. Save the change and it pushes to endpoints automatically.

**Investigate a detection.** Open Threat Analysis Center in the console and search by device or threat name. The entry shows the file path, the user, the time and the action taken, with an option to allow or clean.

## FAQ

### Does the agent replace Windows Defender or run beside it?

Sophos Central Endpoint registers as the primary antivirus and turns off Windows Defender's real-time protection to avoid duplicate scanning. Defender remains installed and can be re-enabled automatically if the Sophos agent is removed.

### What happens to a machine that goes offline for a while?

The endpoint keeps its last policy and local deep learning models, so protection continues without a cloud connection. It syncs detections and configuration changes once it reconnects to Sophos Central.

### Can administrators see file contents from the console?

No. Sophos Central receives metadata about detections, file paths, hashes and policy state. Document contents stay on the endpoint unless an administrator explicitly requests a sample for analysis.

### How is ransomware rollback different from a backup?

Rollback restores individual protected documents to their pre-encryption state using a local change journal on the endpoint. It is a fast recovery layer, not a replacement for an offsite backup, so keep both in place.

## Notes

Sophos and Sophos Central are trademarks of Sophos Ltd. This page describes the Windows endpoint agent for informational purposes and is not affiliated with or endorsed by Sophos. Product behavior and system requirements may change between releases.