# Track: Security Analyst (SOC / Threat Analyst)

**In one line:** you're the first person to look at an alert and decide whether it matters.

**A normal day:** working through a queue of alerts, checking suspicious emails, writing clear tickets and passing serious cases on.

**First job titles:** SOC analyst (tier 1), junior security analyst, cyber defence analyst.

> **Security Analyst or SecOps?** Analysts focus on **deciding**: is this alert real? [SecOps](secops.md) focuses on **responding and improving**: contain it, automate it, stop it next time.

## What you'll need

| Skills | Core tools |
|---|---|
| Alert triage and escalation | LetsDefend, DFIR-IRIS |
| SIEM searching in at least one language | Splunk (SPL), Microsoft Sentinel (KQL), Wazuh or Elastic |
| Phishing analysis | Header analysers, CyberChef, VirusTotal |
| Threat intelligence and ATT&CK mapping | MITRE ATT&CK, ATT&CK Navigator |
| Clear, short writing | A ticket template |

## Days 61–67: Triage and phishing

- [ ] **Day 61** · Triage three alerts. For each: real or not, why, and what next. 🧪 🔓 [LetsDefend](https://letsdefend.io/)
- [ ] **Day 62** · Write a ticket template: what happened, evidence, impact, decision, next step
- [ ] **Day 63** · Read email headers: SPF, DKIM and DMARC. Use a spam email of your own. 🧪 🆓 [MXToolbox header analyser](https://mxtoolbox.com/EmailHeaders.aspx)
- [ ] **Day 64** · Extract links and addresses safely, then check them. 🧪 🆓 [CyberChef](https://gchq.github.io/CyberChef/) · 🔓 [VirusTotal](https://www.virustotal.com/) · 🔓 [AbuseIPDB](https://www.abuseipdb.com/)
- [ ] **Day 65** · Complete two phishing investigations. 🧪 🔓 [Blue Team Labs Online](https://blueteamlabs.online/) *or* 🔓 [CyberDefenders](https://cyberdefenders.org/)
- [ ] **Day 66** · Run an incident shift against the clock, then write it up as a ticket. 🧪 🔓 [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) *or* 🔓 [LetsDefend](https://letsdefend.io/)
- [ ] **Day 67** · **Journal and catch-up:** Publish your phishing checklist

> ⚠️ Never upload work emails or private files to public scanners. Other people can see the results.

## Days 68–74: Searching and threat intelligence

- [ ] **Day 68** · Learn Splunk searching from the official free courses. 🆓 [Splunk free courses](https://www.splunk.com/en_us/training/free-courses/overview.html)
- [ ] **Day 69** · Investigate a realistic attack dataset. 🧪 🆓 [Boss of the SOC v3 data](https://github.com/splunk/botsv3) *(low on disk space? Play 🆓 [KC7 Cyber](https://kc7cyber.com/))*
- [ ] **Day 70** · Read three Sentinel queries and explain each line. 🆓 [Microsoft Sentinel content](https://github.com/Azure/Azure-Sentinel) · 🆓 [KQL on Microsoft Learn](https://learn.microsoft.com/en-us/kusto/query/)
- [ ] **Day 71** · Write the same search in two languages, such as SPL and KQL. 🧪
- [ ] **Day 72** · Read one intrusion report and list the attacker's steps. 🆓 [The DFIR Report](https://thedfirreport.com/)
- [ ] **Day 73** · Map those steps to ATT&CK and colour them in. 🧪 🆓 [MITRE ATT&CK](https://attack.mitre.org/) · 🆓 [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)
- [ ] **Day 74** · **Journal and catch-up:** Publish your five most useful searches

## Days 75–81: Capstone

**Work a week as a SOC analyst.** Publish a `soc-analyst-capstone/` repo with:

- [ ] **Day 75** · A case plan: five alerts from your labs, including at least one false positive
- [ ] **Day 76** · Investigate and write tickets for the first two. 🧪 🆓 [DFIR-IRIS](https://github.com/dfir-iris/iris-web) *or a spreadsheet*
- [ ] **Day 77** · Investigate and write tickets for the other three. 🧪
- [ ] **Day 78** · Escalate the most serious one: a message a tier 2 analyst could act on
- [ ] **Day 79** · Map your real cases to ATT&CK
- [ ] **Day 80** · Suggest one change that would cut false positives
- [ ] **Day 81** · A one-page weekly summary for a manager

**Smaller portfolio ideas:** a phishing teardown · a search cheat sheet · a one-page profile of a threat group from public sources.

## Certifications (optional)

| Cert | When |
|---|---|
| 💲 CompTIA Security+ | Often asked for in job ads |
| 💲 [Microsoft SC-200](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/) | If local employers use Microsoft Sentinel |
| 💲 [BTL1 by Centri](https://www.centri.org/certifications/blue-team-level-1/) | If you want a hands-on exam |

## Interview questions

1. You see 500 failed logins and then one success. Walk me through what you do.
2. How do you decide whether an alert is a false positive?
3. A user reports a phishing email, and says they clicked. What next?
4. When would you wake someone up at 3 a.m.?

## Go deeper

[Defensive path, Week 6: query languages](../paths/DEFENSIVE.md#week-6-query-languages) · [Week 8: network detection](../paths/DEFENSIVE.md#week-8-network-detection) · [Week 12: phishing and malware triage](../paths/DEFENSIVE.md#week-12-phishing--malware-triage)

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [LetsDefend](https://letsdefend.io/) | 🔓 Freemium | A simulated SOC queue with alerts to triage |
| [MXToolbox header analyser](https://mxtoolbox.com/EmailHeaders.aspx) | 🆓 Free | Makes email headers readable |
| [CyberChef](https://gchq.github.io/CyberChef/) | 🆓 Free | Decode, hash and extract data in the browser |
| [VirusTotal](https://www.virustotal.com/) | 🔓 Freemium | Checks files, links and domains against many engines. Uploads are shared, so never submit private files |
| [AbuseIPDB](https://www.abuseipdb.com/) | 🔓 Freemium | Shows whether an IP address has been reported |
| [Blue Team Labs Online](https://blueteamlabs.online/) | 🔓 Freemium | Investigations with real evidence files |
| [CyberDefenders](https://cyberdefenders.org/) | 🔓 Freemium | Blue-team challenges graded by difficulty |
| [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) | 🔓 Freemium | Graded incident, help desk and AI guardrail shifts in the browser, so you practise decisions before you own a lab |
| [Splunk free courses](https://www.splunk.com/en_us/training/free-courses/overview.html) | 🆓 Free | Splunk's own introductions to searching and SOC work. Some hands-on labs need the paid version |
| [Boss of the SOC v3 data](https://github.com/splunk/botsv3) | 🆓 Free | A realistic attack dataset to investigate in Splunk |
| [KC7 Cyber](https://kc7cyber.com/) | 🆓 Free | Teaches log investigation with KQL as a detective game |
| [Microsoft Sentinel content](https://github.com/Azure/Azure-Sentinel) | 🆓 Free | Real detection and hunting queries to read and adapt |
| [KQL on Microsoft Learn](https://learn.microsoft.com/en-us/kusto/query/) | 🆓 Free | The official guide to the language used by Microsoft Sentinel |
| [The DFIR Report](https://thedfirreport.com/) | 🆓 Free | Detailed write-ups of real intrusions |
| [MITRE ATT&CK](https://attack.mitre.org/) | 🆓 Free | The shared vocabulary for attacker behaviour |
| [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) | 🆓 Free | Colour in which techniques you can detect |
| [DFIR-IRIS](https://github.com/dfir-iris/iris-web) | 🆓 Free | An open-source case tracker, so you can practise ticketing |

</details>

---

⬅️ [Phase 3: Specialization & Career](../phases/phase-3-specialization-and-career.md) · [Back to the roadmap](../README.md)

Share your capstone in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645).
