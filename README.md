# TryHackMe Cybersecurity Labs

A personal research and training project documenting **10 beginner-level [TryHackMe](https://tryhackme.com) rooms** completed in July 2026. Each lab is documented with the room objective, three screenshots (start, mid-room progress or terminal session, completion) and the key findings from the room questions.

| | |
|---|---|
| **Author** | Shihab |
| **Platform** | TryHackMe (browser-based labs) |
| **Scope** | 10 rooms · 71 tasks · 1,088 points |
| **Completed** | July 2026 |
| **Full report** | [`report/tryhackme-cybersecurity-labs-report.pdf`](report/tryhackme-cybersecurity-labs-report.pdf) |

## Contents

- [Results](#results)
- [Skills covered](#skills-covered)
- [Featured screenshots](#featured-screenshots)
- [Tools and platforms](#tools-and-platforms)
- [Repository structure](#repository-structure)
- [Notes](#notes)

## Results

| # | Room | Focus | Tasks | Points | Screenshots |
|---|------|-------|------:|-------:|-------------|
| 1 | [Introductory to Researching](https://tryhackme.com/room/introtoresearch) | Research skills, hash lookup | 5 | 104 | [`lab-01-introductory-researching`](screenshots/lab-01-introductory-researching/) |
| 2 | [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1) | Linux command line basics | 9 | 88 | [`lab-02-linux-fundamentals-part-1`](screenshots/lab-02-linux-fundamentals-part-1/) |
| 3 | [What is Networking?](https://tryhackme.com/room/whatisnetworking) | Networking fundamentals (IP, OSI) | 5 | 80 | [`lab-03-what-is-networking`](screenshots/lab-03-what-is-networking/) |
| 4 | [Nmap](https://tryhackme.com/room/furthernmap) | Port scanning with Nmap | 15 | 328 | [`lab-04-nmap`](screenshots/lab-04-nmap/) |
| 5 | [HTTP in Detail](https://tryhackme.com/room/httpindetail) | HTTP requests and methods | 7 | 176 | [`lab-05-http-in-detail`](screenshots/lab-05-http-in-detail/) |
| 6 | [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintro) | SOC and defensive security | 5 | 40 | [`lab-06-defensive-security-intro`](screenshots/lab-06-defensive-security-intro/) |
| 7 | [Junior Security Analyst Intro](https://tryhackme.com/room/jrsecanalystintrouxo) | Junior analyst workflow | 3 | 32 | [`lab-07-junior-security-analyst-intro`](screenshots/lab-07-junior-security-analyst-intro/) |
| 8 | [Network Traffic Basics](https://tryhackme.com/room/networktrafficbasics) | Network traffic analysis | 6 | 72 | [`lab-08-network-traffic-basics`](screenshots/lab-08-network-traffic-basics/) |
| 9 | [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe) | Email and phishing analysis | 7 | 112 | [`lab-09-phishing-analysis-fundamentals`](screenshots/lab-09-phishing-analysis-fundamentals/) |
| 10 | [Security Principles](https://tryhackme.com/room/securityprinciples) | CIA triad, security models | 9 | 56 | [`lab-10-security-principles`](screenshots/lab-10-security-principles/) |
| | **Total** | | **71** | **1,088** | |

*Tasks and points are taken from each room's completion card.*

## Skills covered

- **Research:** finding technical answers and looking up hash formats using online references.
- **Linux:** command-line navigation and basic file and text commands on a deployed machine.
- **Networking:** IP addressing, the OSI model, ports, and how traffic reaches the right service.
- **Scanning:** network and port scanning concepts with Nmap, including scan types.
- **Web:** how HTTP works — requests, methods and browser–server communication.
- **Blue team:** SOC operations, alert triage and escalation, and the basics of network traffic analysis.
- **Phishing:** analysing the components of an email to judge whether it is malicious.
- **Security principles:** the CIA triad, security models and defence in depth.

## Featured screenshots

**Linux Fundamentals Part 1 — terminal session on the deployed Linux machine**

![Lab 2 - Linux machine terminal](screenshots/lab-02-linux-fundamentals-part-1/lab-02-linux-machine-terminal.png)

**Nmap — AttackBox terminal session**

![Lab 4 - AttackBox terminal](screenshots/lab-04-nmap/lab-04-attackbox-terminal.png)

**Nmap — room completed**

![Lab 4 - Nmap room completed](screenshots/lab-04-nmap/lab-04-room-completed.png)

**Defensive Security Intro — mid-room progress**

![Lab 6 - Defensive Security Intro progress](screenshots/lab-06-defensive-security-intro/lab-06-room-progress.png)

**Phishing Analysis Fundamentals — lab VM terminal session**

![Lab 9 - Phishing lab VM terminal](screenshots/lab-09-phishing-analysis-fundamentals/lab-09-phishing-vm-terminal.png)

> Personal identifiers visible in terminal sessions have been redacted (black boxes). Screenshots are otherwise unmodified.

## Tools and platforms

| Tool / platform | Purpose | Appears in |
|-----------------|---------|------------|
| TryHackMe | Guided, browser-based cybersecurity learning rooms | All labs |
| TryHackMe AttackBox | In-browser Linux attack machine with a terminal | Labs 1, 4 |
| Linux terminal (deployed machine) | Command-line practice: `echo`, `whoami`, `ls`, `cd`, `cat`, `pwd`, `grep` | Lab 2 |
| Nmap | Network and port scanning concepts, scan types | Lab 4 |
| Phishing lab VM | Inspecting sample emails | Lab 9 |
| Web browser | Accessing rooms, walkthrough videos and online references | All labs |

## Repository structure

<details>
<summary>Show the full tree</summary>

```text
tryhackme-cybersecurity-labs/
├── README.md
├── .gitignore
├── report/
│   └── tryhackme-cybersecurity-labs-report.pdf
└── screenshots/
    ├── 00-profile/
    │   └── profile-before-labs.png
    ├── lab-01-introductory-researching/
    │   ├── lab-01-room-start.png
    │   ├── lab-01-attackbox-terminal.png
    │   └── lab-01-room-completed.png
    ├── lab-02-linux-fundamentals-part-1/
    │   ├── lab-02-room-start.png
    │   ├── lab-02-linux-machine-terminal.png
    │   └── lab-02-room-completed.png
    ├── lab-03-what-is-networking/
    │   ├── lab-03-room-start.png
    │   ├── lab-03-room-progress.png
    │   └── lab-03-room-completed.png
    ├── lab-04-nmap/
    │   ├── lab-04-room-start.png
    │   ├── lab-04-attackbox-terminal.png
    │   └── lab-04-room-completed.png
    ├── lab-05-http-in-detail/
    │   ├── lab-05-room-start.png
    │   ├── lab-05-room-progress.png
    │   └── lab-05-room-completed.png
    ├── lab-06-defensive-security-intro/
    │   ├── lab-06-room-start.png
    │   ├── lab-06-room-progress.png
    │   └── lab-06-room-completed.png
    ├── lab-07-junior-security-analyst-intro/
    │   ├── lab-07-room-start.png
    │   ├── lab-07-room-progress.png
    │   └── lab-07-room-completed.png
    ├── lab-08-network-traffic-basics/
    │   ├── lab-08-room-start.png
    │   ├── lab-08-room-progress.png
    │   └── lab-08-room-completed.png
    ├── lab-09-phishing-analysis-fundamentals/
    │   ├── lab-09-room-start.png
    │   ├── lab-09-phishing-vm-terminal.png
    │   └── lab-09-room-completed.png
    └── lab-10-security-principles/
        ├── lab-10-room-start.png
        ├── lab-10-room-progress.png
        └── lab-10-room-completed.png
```

</details>

## Notes

- Everything here was done inside TryHackMe's own authorised lab environments, for learning purposes only.
- This project is an independent learning portfolio and is not affiliated with or endorsed by TryHackMe.
- Room questions and answers are included in the PDF report only; this README intentionally lists skills rather than answers.
