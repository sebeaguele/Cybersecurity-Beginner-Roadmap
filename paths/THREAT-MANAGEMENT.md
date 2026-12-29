# 🎯 Cybersecurity Threat Management: 2-Week Module

**Goal:** Go from "I can spot an alert" to **"I can decide what matters most, explain why, and plan what to do about it"**.

**When to do this:** any time after the [30-Day Foundations Track](../README.md#-the-30-day-foundations-track). It fits both paths, and it's especially useful if you're interested in risk, governance or vulnerability management roles.

🆓 = free · 🧪 = hands-on lab

---

## 🧭 The idea in one minute

No team can fix everything. Threat management is a loop for choosing well:

```
 Know what you have ──► Know who might attack it ──► Find the weak points
        ▲                                                      │
        │                                                      ▼
 Learn and improve ◄── Respond when it happens ◄── Fix the riskiest first
```

Three words people mix up:

| Word | Meaning | Example |
|---|---|---|
| **Threat** | Something that could cause harm | A ransomware group |
| **Vulnerability** | A weakness it could use | An unpatched VPN server |
| **Risk** | How likely the harm is, and how bad it would be | "Likely, and it would stop us trading for a week" |

**Your practice company:** for the whole module you'll protect **Lakeside Dental**, a made-up clinic with 40 staff, a booking website, patient records in the cloud, laptops, and one old server nobody wants to touch.

**Want a full course to go with it?** 🆓 [Cyber Threat Management (Cisco Networking Academy)](https://www.netacad.com/courses/cyber-threat-management?courseLang=en-US) covers governance and managing threats, at your own pace.

---

## Week A: Know your threats and weak points
**Outcome:** You have a threat profile and a ranked list of vulnerabilities.

| Day | Task | Resource |
|---|---|---|
| T1 | Learn how a security programme fits together: Govern, Identify, Protect, Detect, Respond, Recover | 🆓 [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) |
| T2 | List Lakeside Dental's assets. Mark the three that would hurt most to lose | 🧪 Your spreadsheet |
| T3 | Learn who attacks organisations like this and how. Pick 5 likely techniques | 🆓 [MITRE ATT&CK](https://attack.mitre.org/) · [The DFIR Report](https://thedfirreport.com/) |
| T4 | Learn the types of threat intelligence, then browse a sharing platform's docs | 🆓 [MISP](https://github.com/MISP/MISP) |
| T5 | Scan your own lab VM and a container image for vulnerabilities | 🆓🧪 [Trivy](https://github.com/aquasecurity/trivy) · Wazuh from Week 3 |
| T6 | Rank your findings using the [three questions](#-which-vulnerability-first) below | 🆓 [CVSS](https://www.first.org/cvss/) · [EPSS](https://www.first.org/epss/) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| T7 | **Journal:** Publish a one-page threat profile: top assets, likely attackers, top 5 techniques | Your GitHub |

### 🧮 Which vulnerability first?

A high severity score alone doesn't mean "fix it first". Ask:

1. **Is it being exploited?** Check whether it's in CISA KEV.
2. **How likely is it to be?** Check its EPSS score, an estimate of the chance of exploitation in the next 30 days.
3. **What does it reach here?** Is the system on the internet? Does it hold important data?

**Try it.** Put these made-up findings in order:

| Finding | CVSS | EPSS | In KEV? | Where |
|---|---|---|---|---|
| A | 9.8 | 1% | No | Test server, no internet access, no real data |
| B | 7.5 | 89% | Yes | VPN gateway, on the internet |
| C | 8.1 | 12% | No | Booking website, on the internet, patient data |

<details>
<summary>Show answer</summary>

**B, C, A.** B is already being exploited and is the front door. C is less likely to be hit, but it's exposed and holds patient data. A has the highest severity score and the lowest real risk, though it still needs fixing.

</details>

---

## Week B: Manage the risk and respond
**Outcome:** You have a risk register, a response plan and a tested tabletop exercise.

| Day | Task | Resource |
|---|---|---|
| T8 | Learn how to assess risk: likelihood × impact | 🆓 [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) |
| T9 | Learn the four choices: **reduce, transfer, avoid, accept**. Build a [risk register](#-risk-register-template) with 5 risks | 🧪 Template below |
| T10 | Match each risk to a control, and note if it prevents, detects or corrects | 🆓 [ATT&CK Mitigations](https://attack.mitre.org/mitigations/enterprise/) |
| T11 | Write a one-page patching policy: who fixes what, how fast, and who approves exceptions | 🧪 Your spreadsheet |
| T12 | Write a ransomware response plan: who decides, who to call, what to do first | 🆓 [CISA playbooks](https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks) · [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |
| T13 | Run the [tabletop exercise](#-tabletop-exercise) with a friend, or on your own | 🧪 Scenario below |
| T14 | **Journal:** Publish your risk register and what the tabletop taught you | Your GitHub |

### 📋 Risk register template

Score likelihood and impact from 1 (low) to 5 (high), then multiply.

| # | Risk | Likelihood | Impact | Score | Choice | Action | Owner | Review |
|---|---|---|---|---|---|---|---|---|
| 1 | Ransomware gets in through a phishing email and locks patient records | 4 | 5 | 20 | Reduce | MFA, tested offline backups, email filtering | IT lead | Monthly |
| 2 | *Your turn* | | | | | | | |

**Write risks as a sentence:** *something happens*, *because of a weakness*, *causing this harm*. "Hackers" isn't a risk. "A stolen password lets someone read patient records because MFA is off" is.

> Accepting a risk is a real option, but it's the **business owner's** decision, written down with a review date. It isn't the same as ignoring it.

### 🎭 Tabletop exercise

Read one step at a time. Write down your answer before moving on.

1. **Monday, 08:10.** Reception can't open patient files. The filenames look strange. *What do you do in the first 10 minutes? Who do you call?*
2. **08:40.** A second laptop shows a ransom note. *Do you switch machines off, or disconnect them from the network? Why?*
3. **09:30.** Patients are arriving. The clinic owner asks, "Can we open today?" *What do you tell them, and what don't you know yet?*
4. **11:00.** You find a login from an unfamiliar country three weeks ago. *What does that change about your backups?*
5. **Friday.** Systems are back. *What three things would have made this a smaller problem?*

<details>
<summary>Points to compare with your answers</summary>

- **Step 1:** Raise the alarm, start a log of times and actions, and get the person who can make decisions involved early.
- **Step 2:** Disconnecting is usually the better first move. It stops the spread and keeps evidence in memory, which powering off destroys. If you can't isolate a machine and encryption is still running, switching it off may be the lesser harm.
- **Step 3:** Say what's known, what isn't and when you'll update them next. Don't guess about patient data. Data protection rules may set a reporting deadline, so bring in legal advice early.
- **Step 4:** The attacker may have been inside for weeks, so recent backups could be compromised. Check before restoring, and close the way in first.
- **Step 5:** Common answers are MFA, tested offline backups, alerts on unusual logins and a practised plan.

</details>

---

## 🏁 Mini-project

Create a `threat-management/` folder on your GitHub with your threat profile, ranked vulnerabilities, risk register, patching policy and response plan. Then write **one page for the clinic owner**, with no jargon: the top 3 risks, what each could cost the business, and what you'd like them to approve.

That page is the part hiring managers remember, because explaining risk to non-technical people is a skill many candidates can't show.

> 🔒 Keep it to the made-up company. Never publish real vulnerabilities or risks from somewhere you work.

## 🧠 Self-check

- [ ] I can explain threat, vulnerability and risk without mixing them up
- [ ] I can defend why a CVSS 7.5 might be fixed before a 9.8
- [ ] I can name the four ways to handle a risk
- [ ] I can say who should accept a risk, and it isn't me
- [ ] I can describe the first hour of a ransomware incident

✅ **Next:** go deeper on [incident response](DEFENSIVE.md#week-9-incident-response) and [threat hunting](DEFENSIVE.md#week-11-threat-hunting--intel) in the Defensive path, or [posture management](CLOUD-IDENTITY.md#week-9-posture-management) in the Cloud & Identity path.

---

⬅️ [Back to the roadmap](../README.md) · 🌐 [Networking Basics](NETWORKING-BASICS.md) · 🤖 [AI Security](AI-SECURITY.md)
