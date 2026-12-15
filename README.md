# SOC Log Investigation Labs

A practical cybersecurity portfolio documenting my learning and hands-on exercises in Security Operations Centre (SOC) analysis, security log investigation, incident detection, and incident response.

**Author:** SikSec  
**Programme:** TechBiz Academy — SOC Analyst Internship, Batch B-504  
**Focus:** Blue Team | SOC Operations | Log Analysis | Incident Investigation

> This repository is a learning portfolio. Reports describe the work and evidence available at the time of writing. Screenshots and completion claims will be added only after they are verified.

## Objectives

- Practise reading and interpreting server and authentication logs.
- Identify suspicious web requests and authentication activity.
- Correlate events across multiple log sources.
- Document investigation methodology, findings, and limitations.
- Apply incident response concepts to realistic scenarios.

## Repository structure

```text
soc-log-investigation-labs/
├── README.md
├── 01-log-analysis/
│   └── README.md
├── 02-incident-investigations/
│   └── stolen-data-investigation/
│       └── report.md
├── 03-incident-response/
│   └── nist-incident-response/
│       └── report.md
└── evidence/
    ├── log-analysis/
    └── tryhackme/
```

## Labs and investigations

| Project | What it covers | Status |
|---|---|---|
| Stolen Data — server log investigation | Web access logs, SQL injection indicators, FTP downloads, SSH authentication, event correlation | Investigation documented; add verified screenshots |
| NIST incident response walkthrough | Six incident response phases, malware scenario, containment, L1-to-L2 escalation | Learning notes drafted; add practical/room evidence when completed |

## Tools and concepts

- Linux/server logs: `access.log`, `auth.log`, `vsftpd.log`
- TryHackMe learning labs
- SIEM concepts and security event analysis
- NIST Computer Security Incident Handling guidance

## Evidence policy

- Screenshots must be my own and must show the relevant task, command, output, or completion status.
- Do not upload passwords, tokens, private keys, personal data, or confidential organisational information.
- Do not publish raw logs if they contain sensitive information. Use sanitised excerpts and explain any redactions.
- Do not claim a TryHackMe room or practical task is completed unless the evidence confirms completion.
- Training lab data and simulated findings must be clearly identified as such.

## How to use this repository

Each investigation folder contains a report describing the objective, data sources, methodology, findings, limitations, and lessons learned. Supporting screenshots belong in the matching folder under `evidence/`.

## Disclaimer

These materials are for education and defensive security learning. All investigations should be performed only on systems and datasets that I am authorised to examine.
