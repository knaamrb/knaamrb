<div align="center">

# Ken Aryo Bramantyo

**Cyber Security Student @ BINUS University**
DevSecOps · Reverse Engineering & Binary Exploitation · Web & Network Security · Threat Modeling

<a href="https://www.linkedin.com/in/ken-aryo/"><img src="https://img.shields.io/badge/LinkedIn-Ken%20Aryo%20Bramantyo-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:knabramantyo@gmail.com"><img src="https://img.shields.io/badge/Email-knabramantyo%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://github.com/knaamrb"><img src="https://img.shields.io/badge/GitHub-knaamrb-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>

<br>

<a href="#profile-summary">Profile</a> &nbsp;|&nbsp;
<a href="#education">Education</a> &nbsp;|&nbsp;
<a href="#skills">Skills</a> &nbsp;|&nbsp;
<a href="#achievements--certifications">Achievements & Certifications</a> &nbsp;|&nbsp;
<a href="#projects">Projects</a> &nbsp;|&nbsp;
<a href="#experience">Experience</a>

</div>

---

## Profile Summary

Cyber Security undergraduate at BINUS University (Expected Graduation: 2028) focused on DevSecOps, reverse engineering & binary exploitation, web/network security, and secure infrastructure. Built a containerized Flask/Nginx service with a 3-stage GitHub Actions DevSecOps pipeline (`pip-audit`, `CodeQL`, `Trivy`), documented x86-64 binary analysis and `pwntools` stack overflow writeups, deployed a Solidity asset-logging dApp on Ethereum Sepolia, and designed a multi-subnet Cisco routing topology using VLSM/FLSM. Placed **6th (Top 20% of 30 teams)** in the IT Festival 2026 CTF, completed **25+ labs** on CyLab Security Academy, and finished the Deloitte Australia Cyber Job Simulation (Forage). Experienced in leadership, having led a 27-person committee with an IDR 28M budget for 130+ beneficiaries.

<div align="right"><a href="#ken-aryo-bramantyo">↑ Back to top</a></div>

---

## Education

| Degree | Institution | Period | GPA |
| --- | --- | --- | --- |
| **Bachelor of Computer Science (S.Kom.) in Cyber Security** | BINUS University (Jakarta, Indonesia) | Expected Graduation: 2028 | 3.37 / 4.00 |

**Relevant Coursework:** Cyber Security Fundamentals, Computer Networks, Network Penetration Testing, Mobile Penetration Testing, Server and Network Administration, Software Security, Database Technology, Operating Systems, Reverse Engineering and Binary Exploitation, Computer Forensics, Blockchain Fundamentals, Secure Programming

<div align="right"><a href="#ken-aryo-bramantyo">↑ Back to top</a></div>

---

## Skills

| Category | Skills | Evidence |
| --- | --- | --- |
| **Cybersecurity** | Web Application Exploitation (OWASP Top 10, SQLi, XSS, Burp Suite), Network Penetration Testing (Nmap), Mobile Penetration Testing (Static & Dynamic Analysis), Reverse Engineering & Binary Exploitation (x64dbg, pwntools, x86-64 Assembly, Stack Buffer Overflows), DevSecOps (CodeQL, Trivy, pip-audit), CTF Problem Solving (Web, BinEx, Forensics — Wireshark), Security Fundamentals (CIA Triad), Threat Modeling (STRIDE) | [RevEng & BinEx Writeups](#reverse-engineering--binary-exploitation-writeups), [b64 Translator](#b64-translator--automated-devsecops-cicd-pipeline), [CyLab Labs](#cybersecurity-hands-on-labs--ctf-practice--cylab-security-academy) |
| **OS, DevOps & Infrastructure** | Linux CLI (Bash), Windows, Docker, Docker Compose, GitHub Actions (CI/CD), Nginx, GitHub Container Registry (GHCR), Git | [b64 Translator](#b64-translator--automated-devsecops-cicd-pipeline) |
| **Networking** | Subnetting (VLSM and FLSM) & Routing | [Enterprise Network Routing](#enterprise-network-routing-topology-simulation-cisco) |
| **Programming & Web** | Python, C, Java, PHP, HTML, Solidity, Flask, Next.js | [b64 Translator](#b64-translator--automated-devsecops-cicd-pipeline), [Asset Logging dApp](#blockchain-based-asset-logging-dapp-ethereum-sepolia) |
| **Languages** | Indonesian (Native), English (Intermediate) | |

<div align="right"><a href="#ken-aryo-bramantyo">↑ Back to top</a></div>

---

## Achievements & Certifications

### Honors & Awards

- **6th Place (Team), Capture The Flag — IT Festival 2026** *(Top 20% out of 30 competing teams)* · `Sep 2026`
  - Solved a Miscellaneous challenge in the qualification round with a 3-person team, advancing to the finals and placing 6th overall.

### Certifications & Virtual Experience

- **Deloitte Australia — Cyber Job Simulation (Forage)** · `Nov 2026`
  - Analyzed simulated enterprise web activity logs to flag anomalous traffic and draft incident escalation recommendations.
- **Microsoft Elevate AI Training: Productivity with Microsoft 365 Copilot** · `Feb 2026`

<div align="right"><a href="#ken-aryo-bramantyo">↑ Back to top</a></div>

---

## Projects

### Reverse Engineering & Binary Exploitation Writeups

*Dec 2026*
[![View Writeups](https://img.shields.io/badge/GitHub-Writeups-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/knaamrb/knaamrb/tree/main/writeups/RevEngBinEx)

- Debugged 64-bit `PacketTracer.exe` in x64dbg (offline lab), tracing the `"Login Failed."` string to its authentication checks and patching x86-64 conditional jumps (`jne`/`jnz` to `je`/`jz`) until the login gate and pop-up prompts were bypassed.
- Audited `vuln.c` in CyLab Security Academy's `buffer-overflow-0` challenge to locate an unsafe `gets`/`strcpy` call, then wrote a Python `pwntools` exploit sending a 20-byte payload (16-byte buffer + 4-byte saved `EBP`) to trigger `SIGSEGV` and retrieve the flag.

**Stack:** Python, C, x64dbg, pwntools, x86-64 Assembly

### b64 Translator — Automated DevSecOps CI/CD Pipeline

*Nov 2026*
[![View Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/knaamrb/b64-translator)

- Containerized a Python Flask Base64 web service behind an Nginx reverse proxy using Docker Compose, with automated health checks and 4 API integration tests covering valid payloads and error cases.
- Integrated a 3-stage DevSecOps pipeline in GitHub Actions combining dependency auditing (`pip-audit`), Python static analysis (`CodeQL` security-extended), and container image scanning (`Trivy`) to fail builds on fixable High or Critical vulnerabilities.
- Set up a gated Continuous Delivery workflow pushing Buildx-cached Docker images to GitHub Container Registry (GHCR) on `master` only after tests and security scans pass, with least-privilege token permissions, pull-request concurrency cancellation, and commit-SHA action pinning.

**Stack:** Python, Flask, Nginx, Docker Compose, GitHub Actions, CodeQL, Trivy, pip-audit

### Blockchain-Based Asset Logging dApp (Ethereum Sepolia)

*Nov 2026*
[![View Repository](https://img.shields.io/badge/View%20Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/knaamrb/dApp-AssetLogging)

- Wrote and deployed a Solidity smart contract on the Ethereum Sepolia testnet to store tamper-resistant asset audit logs on-chain.
- Built a Next.js front-end connected to MetaMask so users can register, log, and verify asset records directly on-chain.

**Stack:** Solidity, Ethereum Sepolia, Next.js

### Enterprise Network Routing Topology Simulation (Cisco)

*Jun 2025*
[![View Project Report](https://img.shields.io/badge/View%20Project%20Report-PDF-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/knaamrb/knaamrb/blob/main/Projects/Project%20AOL%20Computer%20Network%20Kelompok%205.pdf)

- Designed a multi-subnet enterprise network topology across 4 routers and 21 rooms using VLSM and FLSM.
- Configured static routing tables and verified 100% ping reachability across all simulated subnets.

**Stack:** Cisco Packet Tracer, Static Routing, VLSM, FLSM, Subnetting

### Cybersecurity Hands-on Labs & CTF Practice — CyLab Security Academy

*2026 – Present*
[![View Profile](https://img.shields.io/badge/CyLab%20Security%20Academy-M4sbro-1F2937?style=flat-square)](https://learn.cylabacademy.org/users/M4sbro)

- Completed 25+ hands-on cybersecurity labs and CTF challenges across Web Exploitation and Binary Exploitation.

<div align="right"><a href="#ken-aryo-bramantyo">↑ Back to top</a></div>

---

## Experience

| Role | Organization | Period |
| :--- | :--- | :--- |
| **Web Development Activist** | HIMTI, BINUS University | Mar 2025 – Mar 2026 |
| **Member Development (Kaderisasi) Staff** | MT Al-Khawarizmi, BINUS University | Feb 2026 – Present |
| **Logistics Staff, New Student Expo (PMB Expo)** | MT Al-Khawarizmi, BINUS University | Jul 2026 – Sep 2026 |
| **Sponsorship Staff, TechFest** | HIMTI, BINUS University | Apr 2026 – Jul 2026 |
| **Project Manager, Eid al-Adha Program** | MT Al-Khawarizmi, BINUS University | Mar 2026 – May 2026 |
| **Event Operations & Safety Staff (PTTK), HISHOT 2025** | HIMTI, BINUS University | Apr 2025 – Sep 2025 |

<details open>
<summary><b>Web Development Activist</b> &nbsp;·&nbsp; HIMTI (Computer Science Student Association), BINUS University &nbsp;·&nbsp; Mar 2025 – Mar 2026</summary>

<br>

- Built the HTML *Events* page for HIMTI's website so students could browse upcoming programs and activities.
- Worked with HIMTI's web development team to match the page layout and content structure to club design standards.

</details>

<details open>
<summary><b>Project Manager, Eid al-Adha Program</b> &nbsp;·&nbsp; MT Al-Khawarizmi (Islamic Student Organization), BINUS University &nbsp;·&nbsp; Mar 2026 – May 2026</summary>

<br>

- Led a 27-person committee and volunteers across 5 divisions (Media, Public Relations, Events, Logistics, and Consumption) with an IDR 28M budget, delivering the annual program on schedule for 130+ beneficiaries.
- Responded to an unexpected campus fire by moving the scheduled seminar fully online via Zoom within 6 hours, re-confirming speakers, setting up the platform, and reassigning staff without canceling the event.
- Coordinated with BINUS University staff and campus security on venue permits, safety requirements, and event logistics.

</details>

<details>
<summary><b>Member Development (Kaderisasi) Staff</b> &nbsp;·&nbsp; MT Al-Khawarizmi, BINUS University &nbsp;·&nbsp; Feb 2026 – Present</summary>

<br>

- Ran 3 Circle Time mentoring sessions for 15+ members, handling agendas, facilitators, and attendance.
- Coordinated weekly campus Friday prayers for 300+ congregants, managing venue setup, speaker schedules, and event logistics.

</details>

<details>
<summary><b>Logistics Staff, New Student Expo (PMB Expo)</b> &nbsp;·&nbsp; MT Al-Khawarizmi, BINUS University &nbsp;·&nbsp; Jul 2026 – Sep 2026</summary>

<br>

- Sourced, tracked, and set up booth equipment and promotional materials on budget, keeping the booth fully ready across all 3 expo days.
- Staffed the recruitment booth and helped bring in 60+ new member sign-ups.

</details>

<details>
<summary><b>Sponsorship Staff, TechFest</b> &nbsp;·&nbsp; HIMTI, BINUS University &nbsp;·&nbsp; Apr 2026 – Jul 2026</summary>

<br>

- Recorded meeting minutes, agreed deliverables, and follow-up items during corporate sponsorship negotiations to keep the sponsor and internal event teams aligned.

</details>

<details>
<summary><b>Event Operations & Safety Staff (PTTK), HISHOT 2025</b> &nbsp;·&nbsp; HIMTI, BINUS University &nbsp;·&nbsp; Apr 2025 – Sep 2025</summary>

<br>

- Planned crowd-flow routes and emergency evacuation procedures for 100+ seminar attendees, keeping room transitions orderly with zero safety incidents.
- Managed on-site seminar operations, including seating layouts, audience Q&A logistics, and attendee guidance, while supporting digital documentation for the online sessions.

</details>

<div align="right"><a href="#ken-aryo-bramantyo">↑ Back to top</a></div>
