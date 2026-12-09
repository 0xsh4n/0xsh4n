<div align="center">

<a href="https://0xsh4n.github.io">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:050505,25:180608,55:650b12,100:b5121b&height=230&section=header&text=0xsh4n&fontSize=76&fontColor=F5F5F5&fontAlignY=38&desc=OFFENSIVE%20SECURITY%20%2F%20APPLICATION%20SECURITY%20%2F%20OT-ICS&descSize=13&descAlignY=62&animation=twinkling" width="100%" alt="0xsh4n red terminal banner"/>
</a>

<img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&weight=500&size=18&duration=2600&pause=900&color=FF3B45&center=true&vCenter=true&width=720&lines=Initializing+security+workspace...;Application+%7C+Mobile+%7C+API+%7C+OT%2FICS;Automating+the+boring+parts+of+security;Breaking+assumptions.+Validating+impact." alt="Animated terminal introduction"/>

<br/>

<a href="https://0xsh4n.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-0xsh4n.github.io-B5121B?style=for-the-badge&logo=firefoxbrowser&logoColor=white&labelColor=101010" alt="Portfolio"/></a>
<a href="https://github.com/0xsh4n?tab=repositories"><img src="https://img.shields.io/badge/REPOSITORIES-GitHub-8F2028?style=for-the-badge&logo=github&logoColor=white&labelColor=101010" alt="Repositories"/></a>

<img src="https://img.shields.io/badge/SYSTEM-ONLINE-CC2936?style=flat-square&labelColor=101010" alt="System online"/>
<img src="https://img.shields.io/badge/OPERATOR-0xsh4n-8F2028?style=flat-square&labelColor=101010" alt="Operator"/>

</div>

---

```text
┌──────────────────────────────────────────────────────────────────────┐
│  0xSH4N :: SECURITY WORKSTATION                                      │
├──────────────────────────────────────────────────────────────────────┤
│  USER      : shan                                                     │
│  ROLE      : Security Engineer                                       │
│  DOMAINS   : APPSEC / VAPT / OT-ICS / AI SECURITY                    │
│  MODE      : RESEARCH • TEST • AUTOMATE                              │
│  STATUS    : [ ONLINE ]                                               │
└──────────────────────────────────────────────────────────────────────┘
```

## `root@0xsh4n:~# whoami`

I'm a security engineer working across **application security, offensive security and infrastructure testing**. I like understanding how systems behave beneath the interface: how an API enforces authorization, how a mobile app handles sensitive data, how an industrial network communicates, and what happens when trust boundaries fail.

My work spans **web applications, APIs, Android applications, networks and OT/ICS environments**. I also write scripts and small utilities to reduce repetitive testing work, parse evidence, automate checks and make assessments more consistent.

Lately, I'm spending more time on **AI application security** and the security of systems built around LLMs, retrieval pipelines and tool-using agents.

```bash
shan@0xsh4n:~$ cat /etc/operator.conf

[operator]
role       = Security Engineer
focus      = Application Security, VAPT, OT/ICS
languages  = Python, Bash
interests  = AI Security, Reverse Engineering, Automation
approach   = Understand -> Validate -> Prove impact -> Report
```

## `root@0xsh4n:~# ls -la ./operations/`

### `./operations/web-api.sh`

```diff
+ Web application and API penetration testing
+ Authentication, session management and authorization
+ IDOR / BOLA, privilege escalation and business logic
+ Injection, SSRF, file-upload and access-control testing
+ API discovery, traffic analysis and endpoint testing
+ Evidence-driven findings and remediation guidance
```

### `./operations/mobile.sh`

```diff
+ Android application security assessments
+ Static and dynamic analysis
+ Runtime instrumentation and method hooking
+ SSL/TLS traffic inspection and certificate-pinning assessment
+ Local storage, exported components and platform security
+ APK inspection and reverse-engineering workflows
```

### `./operations/ot-ics.sh`

Industrial environments need context. Understand the process, identify assets and communication paths, then assess safely without disrupting operations.

```text
[ IT NETWORK ] ───── [ OT DMZ ] ───── [ INDUSTRIAL NETWORK ]
                                            │
                                  ┌─────────┴─────────┐
                                  │                   │
                                [ HMI ]             [ PLC ]
                                  │                   │
                                  └──────[ FIELD ]────┘
```

```diff
+ OT network reconnaissance and packet-capture analysis
+ Modbus/TCP traffic inspection and PLC communication testing
+ HMI, PLC, RFID and industrial application assessment
+ Network exposure, segmentation and unauthenticated paths
+ Sensitive data and credential exposure in network traffic
+ PCAP analysis and defensible security evidence
```

**Protocols studied**

<img src="https://img.shields.io/badge/Modbus%2FTCP-8F2028?style=flat-square&labelColor=101010" alt="Modbus TCP"/>
<img src="https://img.shields.io/badge/DNP3-8F2028?style=flat-square&labelColor=101010" alt="DNP3"/>
<img src="https://img.shields.io/badge/OPC_UA-8F2028?style=flat-square&labelColor=101010" alt="OPC UA"/>
<img src="https://img.shields.io/badge/S7comm-8F2028?style=flat-square&labelColor=101010" alt="S7comm"/>
<img src="https://img.shields.io/badge/EtherNet%2FIP-8F2028?style=flat-square&labelColor=101010" alt="EtherNet IP"/>
<img src="https://img.shields.io/badge/MQTT-8F2028?style=flat-square&labelColor=101010" alt="MQTT"/>

### `./operations/automation.sh`

I use scripting to make security work repeatable, not to produce another dashboard that nobody opens.

```python
# Typical automation workflow
target = discover_assets()
traffic = capture_and_parse(target)
signals = extract_security_indicators(traffic)
evidence = preserve_relevant_artifacts(signals)
report = prepare_findings(evidence)
```

- **Python:** API interaction, reconnaissance helpers, parsing, packet analysis and custom tooling
- **Bash:** Linux workflows, command orchestration and test automation
- **Scapy / PyShark:** Packet crafting, protocol inspection and PCAP analysis
- **Automation:** Repeatable checks, evidence extraction and reporting support

### `./operations/ai-security.sh`

```diff
+ LLM application security and prompt-injection testing
+ RAG data isolation and retrieval-boundary testing
+ Agent permissions, tool invocation and excessive agency
+ AI-assisted security workflows
+ Static inspection of model files and artifacts
```

This is an active research and learning area alongside my core application security work.

## `root@0xsh4n:~# ls -lah ./projects/`

| PROJECT | DESCRIPTION |
|:--|:--|
| **[SecBrain](https://github.com/0xsh4n/secbrain)** | Security-focused knowledge and RAG platform concept for organizing security research and assessment knowledge. |
| **[TensorHawk](https://github.com/0xsh4n/TensorHawk)** | Static security analysis of AI model artifacts, including GGUF, safetensors and PyTorch checkpoints. |
| **[OT-ORCA](https://github.com/0xsh4n/OT-ORCA)** | OT/ICS security visibility and analysis project. |
| **[HunterEngine](https://github.com/0xsh4n/HunterEngine)** | AI-assisted automation concept for web penetration-testing workflows. |
| **[SubCracker](https://github.com/0xsh4n/subcracker)** | Subdomain discovery and validation utility. |
| **[pyDetect](https://github.com/0xsh4n/pyDetect)** | Lightweight host-based intrusion-detection project. |
| **[NumGather](https://github.com/0xsh4n/NumGather)** | Python utility for phone-number information gathering. |

> Project status and features can change. Check the individual repositories for current documentation.

## `root@0xsh4n:~# cat /etc/toolkit.conf`

<div align="center">

**[ APPLICATION SECURITY ]**

<img src="https://img.shields.io/badge/Burp_Suite-B5121B?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
<img src="https://img.shields.io/badge/Postman-8F2028?style=for-the-badge&logo=postman&logoColor=white" alt="Postman"/>
<img src="https://img.shields.io/badge/OWASP-333333?style=for-the-badge&logo=owasp&logoColor=white" alt="OWASP"/>

**[ MOBILE & REVERSE ENGINEERING ]**

<img src="https://img.shields.io/badge/MobSF-8F2028?style=for-the-badge" alt="MobSF"/>
<img src="https://img.shields.io/badge/Frida-333333?style=for-the-badge" alt="Frida"/>
<img src="https://img.shields.io/badge/Ghidra-B5121B?style=for-the-badge" alt="Ghidra"/>

**[ NETWORK & OT / ICS ]**

<img src="https://img.shields.io/badge/Wireshark-8F2028?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark"/>
<img src="https://img.shields.io/badge/Nmap-333333?style=for-the-badge" alt="Nmap"/>
<img src="https://img.shields.io/badge/Zeek-8F2028?style=for-the-badge" alt="Zeek"/>
<img src="https://img.shields.io/badge/Scapy-333333?style=for-the-badge" alt="Scapy"/>

**[ DEVELOPMENT & ENVIRONMENT ]**

<img src="https://img.shields.io/badge/Python-B5121B?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Bash-333333?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
<img src="https://img.shields.io/badge/Linux-8F2028?style=for-the-badge&logo=linux&logoColor=white" alt="Linux"/>
<img src="https://img.shields.io/badge/Docker-333333?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Git-B5121B?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>

</div>

## `root@0xsh4n:~# find ./research -maxdepth 2 -type f`

- **[Portfolio](https://0xsh4n.github.io)** — projects, notes and contact details.
- **[Repositories](https://github.com/0xsh4n?tab=repositories)** — tools, experiments and source code.
- **[Bug bounty methodology](https://0xsh4n.github.io/bugbounty-methodology)** — testing checklist and field reference.
- **[H4CK3R M4P](https://0xsh4n.github.io/hacker-map)** — security intelligence and research dashboard.

## `root@0xsh4n:~# git status --short`

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=0xsh4n&show_icons=true&hide_border=true&bg_color=0D0D0D&title_color=FF3B45&icon_color=E32636&text_color=D6D6D6&rank_icon=github" alt="GitHub statistics"/>
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=0xsh4n&layout=compact&hide_border=true&bg_color=0D0D0D&title_color=FF3B45&text_color=D6D6D6&langs_count=6" alt="Most used languages"/>

<img width="70%" src="https://github-readme-streak-stats.herokuapp.com?user=0xsh4n&hide_border=true&background=0D0D0D&ring=E32636&fire=FF3B45&currStreakLabel=FF3B45&sideLabels=D6D6D6&dates=888888" alt="GitHub contribution streak"/>

</div>

## `root@0xsh4n:~# ./system-monitor`

<div align="center">

<img src="https://komarev.com/ghpvc/?username=0xsh4n&style=flat-square&color=B5121B&label=PROFILE+SCANS" alt="Profile views"/>

<img src="https://img.shields.io/badge/THREAT_LEVEL-RESEARCH_MODE-B5121B?style=flat-square&labelColor=101010" alt="Research mode"/>

</div>

---

<div align="center">

```text
[ SYSTEM MESSAGE ]
Stay curious. Keep breaking things. Build better.

shan@0xsh4n:~$ █
```

<a href="https://0xsh4n.github.io">
  <img src="https://img.shields.io/badge/ESTABLISH_CONNECTION-0xsh4n.github.io-B5121B?style=for-the-badge&logo=linux&logoColor=white&labelColor=101010" alt="Visit portfolio"/>
</a>

<sub>Built with curiosity, terminal windows and an unreasonable number of packet captures.</sub>

</div>
