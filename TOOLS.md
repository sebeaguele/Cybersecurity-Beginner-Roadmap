# 🧰 Open-Source Security Tools You Can Rely On

Every tool here is **open source**, **actively maintained** and **used by real security teams**.

**Difficulty:** 🟢 Beginner · 🟡 Intermediate · 🔴 Advanced

> ⚠️ Only run these against systems you own or have written permission to test.

## 🌐 Networking & Recon

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [Wireshark](https://github.com/wireshark/wireshark) | Captures and inspects network traffic | 🟢 | [User guide](https://www.wireshark.org/docs/wsug_html_chunked/) |
| [Nmap](https://github.com/nmap/nmap) | Discovers hosts and open ports | 🟢 | [Reference guide](https://nmap.org/book/man.html) |
| [Arkime](https://github.com/arkime/arkime) | Records and searches large amounts of network traffic in a web interface | 🔴 | [Install guide](https://arkime.com/install) |
| [Zeek](https://github.com/zeek/zeek) | Turns network traffic into searchable logs | 🟡 | [Zeek docs](https://docs.zeek.org/) |
| [Suricata](https://github.com/OISF/suricata) | Detects threats in network traffic (IDS/IPS) | 🟡 | [Suricata docs](https://docs.suricata.io/) |

> **Looking for a Wireshark alternative?** Try **Arkime** when you need to store and search traffic from a whole network. It's a server you set up, and it usually needs an OpenSearch or Elasticsearch database, so learn Wireshark first. The two work well together: find a session in Arkime, export it as a PCAP file and open it in Wireshark.

## 🔵 Detection & Monitoring (SIEM / XDR)

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [Wazuh](https://github.com/wazuh/wazuh) | An all-in-one SIEM and XDR, and the best first SIEM for a home lab | 🟢 | [Quickstart](https://documentation.wazuh.com/current/quickstart.html) |
| [Security Onion](https://github.com/Security-Onion-Solutions/securityonion) | A full threat-hunting and monitoring platform | 🟡 | [Docs](https://docs.securityonion.net/) |
| [Sigma](https://github.com/SigmaHQ/sigma) | A shared detection-rule format that works with any SIEM | 🟡 | [Rule guide](https://github.com/SigmaHQ/sigma-specification) |
| [osquery](https://github.com/osquery/osquery) | Lets you query your endpoints using SQL | 🟡 | [osquery docs](https://osquery.readthedocs.io/en/latest/) |

## 🚨 Incident Response & Forensics

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [CyberChef](https://github.com/gchq/CyberChef) | Decodes, encodes and analyses data in the browser | 🟢 | [Web app](https://gchq.github.io/CyberChef/) |
| [Velociraptor](https://github.com/Velocidex/velociraptor) | Collects forensic evidence from endpoints and hunts across them | 🟡 | [Docs](https://docs.velociraptor.app/) |
| [DFIR-IRIS](https://github.com/dfir-iris/iris-web) | Tracks incident cases, evidence and timelines | 🟡 | [README](https://github.com/dfir-iris/iris-web#readme) |
| [Shuffle](https://github.com/Shuffle/Shuffle) | Automates security workflows (SOAR) | 🟡 | [README](https://github.com/Shuffle/Shuffle#readme) |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | Analyses memory dumps | 🔴 | [Docs](https://volatility3.readthedocs.io/en/stable/) |
| [YARA](https://github.com/VirusTotal/yara) | Pattern-matches to find malware | 🟡 | [Writing rules](https://yara.readthedocs.io/en/stable/writingrules.html) |

## 🕸️ Web Application Security

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [OWASP ZAP](https://github.com/zaproxy/zaproxy) | Scans web apps for vulnerabilities | 🟢 | [Getting started](https://www.zaproxy.org/getting-started/) |
| [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) | A deliberately vulnerable app for practice | 🟢 | [Pwning OWASP Juice Shop](https://pwning.owasp-juice.shop/) |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | A fast vulnerability scanner driven by templates | 🟡 | [Docs](https://docs.projectdiscovery.io/opensource/nuclei/overview) |

## ☁️ Cloud & Container Security

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [Prowler](https://github.com/prowler-cloud/prowler) | Checks AWS, Azure and GCP security posture | 🟢 | [Docs](https://docs.prowler.com/introduction) |
| [Trivy](https://github.com/aquasecurity/trivy) | Scans containers, code and infrastructure as code for vulnerabilities | 🟢 | [Docs](https://trivy.dev/) |
| [Checkov](https://github.com/bridgecrewio/checkov) | Finds misconfigurations in Terraform and other IaC | 🟡 | [Docs](https://www.checkov.io/) |
| [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | A deliberately vulnerable AWS lab | 🟡 | [README](https://github.com/RhinoSecurityLabs/cloudgoat#readme) |

## 🎯 Threat Intelligence & Vulnerability Management

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [MISP](https://github.com/MISP/MISP) | Stores and shares threat intelligence between teams | 🟡 | [README](https://github.com/MISP/MISP#readme) |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | Collects findings from many scanners so you can rank and track fixes | 🟡 | [README](https://github.com/DefectDojo/django-DefectDojo#readme) |

## 📋 Governance, Risk & Compliance

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [CISO Assistant](https://github.com/intuitem/ciso-assistant-community) | Runs risk assessments and tracks controls across many frameworks | 🟡 | [README](https://github.com/intuitem/ciso-assistant-community#readme) |

## 🤖 AI Security

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [garak](https://github.com/NVIDIA/garak) | Scans language models for weaknesses such as prompt injection and data leakage | 🟡 | [User guide](https://reference.garak.ai/) |
| [promptfoo](https://github.com/promptfoo/promptfoo) | Tests and red-teams AI apps, and can run in a pipeline | 🟡 | [README](https://github.com/promptfoo/promptfoo#readme) |
| [PyRIT](https://github.com/microsoft/PyRIT) | Runs automated and multi-step attacks against AI systems | 🔴 | [Docs](https://microsoft.github.io/PyRIT/) |

New to these? Start with the [AI Security module](paths/AI-SECURITY.md).

## 🧪 Attack Simulation (for defenders)

| Tool | What it does | Level | Start here |
|---|---|---|---|
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Small, safe tests mapped to MITRE ATT&CK techniques | 🟡 | [Getting started](https://github.com/redcanaryco/atomic-red-team/wiki) |
| [Caldera](https://github.com/apache/caldera) | An automated adversary emulation platform, originally built by MITRE | 🔴 | [Docs](https://caldera.readthedocs.io/en/latest/) |

---

**How tools get on this list:** open-source licence ✅ · updated in the last 12 months ✅ · clear README and docs ✅ · used in industry ✅

Want to suggest a tool? See [CONTRIBUTING.md](CONTRIBUTING.md).

⬅️ [Back to the roadmap](README.md) · 🤝 [Cybersecurity with Seb community](https://www.skool.com/cyberseb-9645)
