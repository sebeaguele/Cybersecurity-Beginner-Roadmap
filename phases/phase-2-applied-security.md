# Phase 2: Applied Defense, Tooling & Core Operations (Days 31–60)

**Goal:** Go from "I understand the ideas" to **"I've used the tools and have four projects to show for it"**.

**Before you start:** finish [Phase 1](phase-1-foundations.md), or pass its [self-check](phase-1-foundations.md#day-30-self-check).

🆓 = free · 🔓 = freemium · 💲 = paid (optional) · 🧪 = hands-on lab · 💸 = can cost money if you forget to clean up

> ⚠️ Only scan or test systems you own, or labs built for practice.

## Overview

| Week | Days | Focus | You'll publish |
|---|---|---|---|
| 5 | 31–37 | SIEM and log analysis | A home SIEM write-up |
| 6 | 38–43 | Packets and vulnerabilities | A ranked vulnerability report |
| 7 | 44–50 | Identity and cloud | A cloud account review |
| 8 | 51–55 | Scripting and automation | A log-analysis script |
| 9 | 56–60 | Governance and risk | A risk register, and your track choice |

---

## Week 5: SIEM and log analysis
**Outcome:** You can collect logs in one place, search them and spot something wrong.

- [ ] **Day 31** · Learn what a SIEM does and install one. 🧪 🆓 [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html)
- [ ] **Day 32** · Trigger failed logins on your VM and watch the alerts arrive. 🧪 Wazuh
- [ ] **Day 33** · Connect a Windows machine. 🧪 🆓 [Wazuh agent install](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)
- [ ] **Day 34** · Add Sysmon and find a program you just opened. 🧪 🆓 [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [ ] **Day 35** · Learn `where`, `project` and `summarize`, then play a case. 🧪 🆓 [KQL on Microsoft Learn](https://learn.microsoft.com/en-us/kusto/query/) · 🆓 [KC7 Cyber](https://kc7cyber.com/)
- [ ] **Day 36** · Read three detection rules and say what each one catches. 🆓 [Sigma rules](https://github.com/SigmaHQ/sigma)
- [ ] **Day 37** · **Mini-project 1:** Publish your SIEM write-up: a diagram, one alert and what caused it. Your GitHub

> **Wazuh too heavy for your laptop?** Skip Days 31–34. Work through more 🆓 [KC7 Cyber](https://kc7cyber.com/) cases and write one up instead. You'll practise the same investigation skills.

## Week 6: Packets and vulnerabilities
**Outcome:** You can find weak points and argue which to fix first.

- [ ] **Day 38** · Learn what connection, DNS and HTTP logs tell you. 🆓 [Zeek docs](https://docs.zeek.org/)
- [ ] **Day 39** · Investigate a traffic capture inside an isolated VM. 🧪 🆓 [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/training-exercises.html)
- [ ] **Day 40** · Learn severity, likelihood and known exploitation. 🆓 [CVSS](https://www.first.org/cvss/) · 🆓 [EPSS](https://www.first.org/epss/) · 🆓 [CISA KEV catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [ ] **Day 41** · Scan a container image and your own VM. 🧪 🆓 [Trivy](https://github.com/aquasecurity/trivy)
- [ ] **Day 42** · Rank your findings with the [three questions](../paths/THREAT-MANAGEMENT.md#-which-vulnerability-first). Fix one and scan again. 🧪
- [ ] **Day 43** · **Mini-project 2:** Publish a one-page report: your top 3 findings, why they're first and the proof you fixed one. Your GitHub

> ⚠️ Files from malware-traffic-analysis.net are **live malware**. Never open them on your everyday computer.

## Week 7: Identity and cloud
**Outcome:** You can explain how a modern login works and review a cloud account.

- [ ] **Day 44** · Learn authentication, authorisation, MFA and SSO. 🆓 [Microsoft SC-900 learning path](https://learn.microsoft.com/en-us/credentials/certifications/security-compliance-and-identity-fundamentals/)
- [ ] **Day 45** · Learn what OAuth, OpenID Connect and SAML are each for. 🆓 [oauth.net](https://oauth.net/2/) · 🆓 [OpenID Connect explained](https://openid.net/developers/how-connect-works/)
- [ ] **Day 46** · Run your own identity provider and create a user, a group and a role. 🧪 🆓 [Keycloak](https://www.keycloak.org/getting-started/getting-started-docker)
- [ ] **Day 47** · Learn who secures what in the cloud. 🆓 [Shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [ ] **Day 48** · Find real cloud mistakes, with no account needed. 🧪 🆓 [flAWS](http://flaws.cloud/) (levels 1–3)
- [ ] **Day 49** · Create a free cloud account. **Set a budget alert and MFA before anything else**, then scan it. 🧪💸 🔓 [AWS Free Tier](https://aws.amazon.com/free/) · 🆓 [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) · 🆓 [Prowler](https://github.com/prowler-cloud/prowler)
- [ ] **Day 50** · **Mini-project 3:** Publish a before-and-after review of your account, with account IDs removed. Your GitHub

> **Don't want to give a cloud provider your card?** Finish all the flAWS levels and write those up instead.

## Week 8: Scripting and automation
**Outcome:** You can write a small script that saves an analyst time.

- [ ] **Day 51** · Write a Bash script that counts failed logins in `auth.log`. 🧪 🆓 [Bash reference manual](https://www.gnu.org/software/bash/manual/)
- [ ] **Day 52** · Learn Python basics: variables, lists, loops and files. 🆓 [Python tutorial](https://docs.python.org/3/tutorial/) (sections 3–5 and 7)
- [ ] **Day 53** · Rewrite your Day 51 script in Python and print the top 5 source addresses. 🧪
- [ ] **Day 54** · Use PowerShell to list local admins and recent failed logins. 🧪 🆓 [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [ ] **Day 55** · **Mini-project 4:** Add a README, check for leaked secrets and publish your script. 🧪 🆓 [Gitleaks](https://github.com/gitleaks/gitleaks)

> **New to code?** Ask an AI assistant to explain a line, but type the script yourself and be able to explain every part. An interviewer will ask.

## Week 9: Governance and risk
**Outcome:** You can explain risk to someone who runs a business, and you know which role suits you.

- [ ] **Day 56** · Learn the six functions: Govern, Identify, Protect, Detect, Respond, Recover. 🆓 [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [ ] **Day 57** · Learn how ISO 27001 (a certifiable standard) differs from SOC 2 (an auditor's report). 🆓 [ISO/IEC 27001 overview](https://www.iso.org/standard/27001) · 🆓 [What is SOC 2?](https://paloaltonetworks.com/cyberpedia/soc-2)
- [ ] **Day 58** · Build a five-line [risk register](../paths/THREAT-MANAGEMENT.md#-risk-register-template) for a made-up company. 🧪
- [ ] **Day 59** · Run the [ransomware tabletop](../paths/THREAT-MANAGEMENT.md#-tabletop-exercise), alone or with a friend. 🧪
- [ ] **Day 60** · Take the self-check, then [choose your track](phase-3-specialization-and-career.md#choose-your-track)

---

## Day 60 self-check

- [ ] I can find a failed login in a SIEM and say what I'd check next
- [ ] I can defend fixing a CVSS 7.5 before a 9.8
- [ ] I can explain the difference between authentication and authorisation
- [ ] I can say what the cloud provider secures and what I secure
- [ ] I can explain every line of a script I published
- [ ] I can write a risk as a sentence: what happens, why, and what harm it causes

## Share your Day 60 progress

**Post your best mini-project in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645).** Ask one question: "Would you interview someone with this?"

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html) | 🆓 Free | An open-source SIEM you can run at home |
| [Wazuh agent install](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html) | 🆓 Free | Connects your Windows machine to your SIEM |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | 🆓 Free | Adds the process and network detail Windows leaves out |
| [KQL on Microsoft Learn](https://learn.microsoft.com/en-us/kusto/query/) | 🆓 Free | The official guide to the language used by Microsoft Sentinel |
| [KC7 Cyber](https://kc7cyber.com/) | 🆓 Free | Teaches log investigation with KQL as a detective game |
| [Sigma rules](https://github.com/SigmaHQ/sigma) | 🆓 Free | Thousands of readable detection rules to learn from |
| [Zeek docs](https://docs.zeek.org/) | 🆓 Free | Explains the connection, DNS and HTTP logs analysts read |
| [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/training-exercises.html) | 🆓 Free | Realistic traffic captures with answers. Treat every file as live malware |
| [CVSS](https://www.first.org/cvss/) | 🆓 Free | How severity scores are worked out |
| [EPSS](https://www.first.org/epss/) | 🆓 Free | Estimates how likely a vulnerability is to be exploited |
| [CISA KEV catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 🆓 Free | Lists what attackers are already using |
| [Trivy](https://github.com/aquasecurity/trivy) | 🆓 Free | One scanner for containers, code and infrastructure as code |
| [Microsoft SC-900 learning path](https://learn.microsoft.com/en-us/credentials/certifications/security-compliance-and-identity-fundamentals/) | 🆓 Free | A gentle official introduction to identity. The training is free, the exam isn't |
| [oauth.net](https://oauth.net/2/) | 🆓 Free | The clearest map of OAuth 2.0 and its flows |
| [OpenID Connect explained](https://openid.net/developers/how-connect-works/) | 🆓 Free | How sign-in is added on top of OAuth |
| [Keycloak](https://www.keycloak.org/getting-started/getting-started-docker) | 🆓 Free | A real identity provider you can run in Docker |
| [Shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) | 🆓 Free | Who secures what, which is a common interview question |
| [flAWS](http://flaws.cloud/) | 🆓 Free | Teaches common AWS mistakes, with no account needed |
| [AWS Free Tier](https://aws.amazon.com/free/) | 🔓 Freemium | A real cloud account to practise in. Set a budget alert first |
| [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) | 🆓 Free | Emails you before a lab becomes a bill |
| [Prowler](https://github.com/prowler-cloud/prowler) | 🆓 Free | Open-source posture checks for AWS, Azure and GCP |
| [Bash reference manual](https://www.gnu.org/software/bash/manual/) | 🆓 Free | Look things up here when a script does something odd |
| [Python tutorial](https://docs.python.org/3/tutorial/) | 🆓 Free | The official tutorial, and enough Python for small security scripts |
| [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/) | 🆓 Free | The official reference for the shell Windows teams use daily |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | 🆓 Free | Finds passwords and keys before you publish them |
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | 🆓 Free | The framework to learn first, in plain language |
| [ISO/IEC 27001 overview](https://www.iso.org/standard/27001) | 🆓 Free | The official summary. The full standard is paid, and you don't need it yet |
| [What is SOC 2?](https://paloaltonetworks.com/cyberpedia/soc-2) | 🆓 Free | A readable introduction to the Trust Services Criteria |

</details>

---

⬅️ [Phase 1: Foundations](phase-1-foundations.md) · [Back to the roadmap](../README.md) · ➡️ [Phase 3: Specialization & Career](phase-3-specialization-and-career.md)
