# Track: Security Operations (SecOps)

**In one line:** you contain incidents, then change things so they don't happen twice.

**A normal day:** isolating a machine, tuning a noisy detection, automating a repetitive task and chasing a patch to completion.

**First job titles:** SecOps analyst, incident response analyst, vulnerability management analyst. Many people join from a tier 1 SOC or IT operations role.

> **New to alerts?** Start with the [Security Analyst track](security-analyst.md). SecOps builds on it.

## What you'll need

| Skills | Core tools |
|---|---|
| The incident response lifecycle (NIST SP 800-61) | Playbooks, DFIR-IRIS |
| Detection engineering basics | Sigma, Atomic Red Team |
| Endpoint detection and response (EDR/XDR) | Wazuh, Velociraptor |
| Automation (SOAR) | Shuffle, Python |
| Threat hunting and vulnerability remediation | ThreatHunter-Playbook, DefectDojo |

## Days 61–67: Respond

- [ ] **Day 61** · Learn how response fits into everyday risk management. 🆓 [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [ ] **Day 62** · Study a real playbook, then write one for a stolen password. 🆓 [CISA response playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks)
- [ ] **Day 63** · Practise the decisions: when to isolate, when to wait and who to tell. 🧪 🔓 [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) *or the* [tabletop exercise](../paths/THREAT-MANAGEMENT.md#-tabletop-exercise)
- [ ] **Day 64** · Collect evidence from your Windows VM. 🧪 🆓 [Velociraptor](https://docs.velociraptor.app/)
- [ ] **Day 65** · Build a timeline of what happened on that VM. 🧪
- [ ] **Day 66** · Complete one full investigation. 🧪 🔓 [CyberDefenders](https://cyberdefenders.org/)
- [ ] **Day 67** · **Journal and catch-up:** Publish your playbook

## Days 68–74: Detect, automate and fix

- [ ] **Day 68** · Run one safe attack test in your lab. Did your SIEM notice? 🧪 🆓 [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [ ] **Day 69** · Write a rule that catches it, then convert it for your SIEM. 🧪 🆓 [Sigma rules](https://github.com/SigmaHQ/sigma) · 🆓 [sigma-cli](https://github.com/SigmaHQ/sigma-cli)
- [ ] **Day 70** · Use your computer normally for an hour, then tune out the false alarms. 🧪
- [ ] **Day 71** · Automate one step, such as looking up an IP address from an alert. 🧪 🆓 [Shuffle](https://github.com/Shuffle/Shuffle) *or Python*
- [ ] **Day 72** · Run a small hunt: a question, a search and an answer. 🧪 🆓 [ThreatHunter-Playbook](https://github.com/OTRF/ThreatHunter-Playbook)
- [ ] **Day 73** · Track three vulnerabilities from discovery to proven fix. 🧪 🆓 [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) · 🆓 [CISA KEV catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [ ] **Day 74** · **Journal and catch-up:** Publish your rule with its test results

> ⚠️ Run Atomic Red Team only in a lab VM you can throw away.

## Days 75–81: Capstone

**One attack, handled from start to finish.** Publish a `secops-capstone/` repo with:

- [ ] **Day 75** · A plan: which technique you'll simulate and what you expect to see. 🆓 [MITRE ATT&CK](https://attack.mitre.org/)
- [ ] **Day 76** · The simulation, run in your lab. 🧪
- [ ] **Day 77** · The detection rule that catches it. 🧪
- [ ] **Day 78** · Containment steps, tested. 🧪
- [ ] **Day 79** · One automated step that saves time. 🧪
- [ ] **Day 80** · An incident report: timeline, impact, root cause and lessons
- [ ] **Day 81** · A before-and-after table: how long detection and response took, first try and last

**Smaller portfolio ideas:** a patching workflow with deadlines · a hunt write-up · a playbook for a lost laptop.

## Certifications (optional)

| Cert | When |
|---|---|
| 💲 CompTIA Security+ | A common first requirement |
| 💲 [BTL1 by Centri](https://www.centri.org/certifications/blue-team-level-1/) | Hands-on, and close to this track |
| 💲 [Microsoft SC-200](https://learn.microsoft.com/en-us/credentials/certifications/security-operations-analyst/) | If you'll work with Defender and Sentinel |

## Interview questions

1. A laptop is encrypting files right now. What do you do first?
2. How do you know a detection rule is good?
3. What would you automate, and what would you never automate?
4. A team misses its patching deadline for the third time. What do you do?

## Go deeper

[Defensive path](../paths/DEFENSIVE.md), especially [detection engineering](../paths/DEFENSIVE.md#week-7-detection-engineering), [incident response](../paths/DEFENSIVE.md#week-9-incident-response) and [threat hunting](../paths/DEFENSIVE.md#week-11-threat-hunting--intel)

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) | 🆓 Free | The incident response guidance most teams refer to |
| [CISA response playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks) | 🆓 Free | Real playbooks to model yours on |
| [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) | 🔓 Freemium | Graded incident, help desk and AI guardrail shifts in the browser, so you practise decisions before you own a lab |
| [Velociraptor](https://docs.velociraptor.app/) | 🆓 Free | Collects evidence and hunts across endpoints |
| [CyberDefenders](https://cyberdefenders.org/) | 🔓 Freemium | Blue-team challenges graded by difficulty |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | 🆓 Free | Small, safe tests that show whether your detections work |
| [Sigma rules](https://github.com/SigmaHQ/sigma) | 🆓 Free | Thousands of readable detection rules to learn from |
| [sigma-cli](https://github.com/SigmaHQ/sigma-cli) | 🆓 Free | Converts a Sigma rule into your SIEM's language |
| [Shuffle](https://github.com/Shuffle/Shuffle) | 🆓 Free | Open-source SOAR for building your first automated workflow |
| [ThreatHunter-Playbook](https://github.com/OTRF/ThreatHunter-Playbook) | 🆓 Free | Worked examples of hunts, from idea to query |
| [DefectDojo](https://github.com/DefectDojo/django-DefectDojo) | 🆓 Free | Tracks findings from discovery to fix |
| [CISA KEV catalogue](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 🆓 Free | Lists what attackers are already using |
| [MITRE ATT&CK](https://attack.mitre.org/) | 🆓 Free | The shared vocabulary for attacker behaviour |

</details>

---

⬅️ [Phase 3: Specialization & Career](../phases/phase-3-specialization-and-career.md) · [Back to the roadmap](../README.md)

Share your capstone in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645).
