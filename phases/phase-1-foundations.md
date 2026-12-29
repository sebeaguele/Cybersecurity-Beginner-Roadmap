# Phase 1: Cybersecurity & IT Foundations (Days 1–30)

**Goal:** Go from "I'm curious about security" to **"I understand how computers and networks work, and how they get attacked"**.

**You need:** a laptop and 1 to 2 hours a day. No experience, degree or paid course.

🆓 = free · 🔓 = freemium (the free part is enough) · 💲 = paid (optional) · 🧪 = hands-on lab

> **Missed a day? Carry on from where you stopped.** Weeks 1 to 3 each end with a lighter day so you can catch up. Finishing in 120 days still counts as finishing.

## Pick your setup

| Your laptop | What to do |
|---|---|
| 8 GB of RAM or more | Follow the plan as written, using a virtual machine |
| Older or low-powered | Skip the VM. Use the browser labs in 🔓 [TryHackMe: Pre Security](https://tryhackme.com/path/outline/presecurity) and connect to Bandit from any terminal |
| Phone only, for now | Read, watch the videos and play 🔓 [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) in the browser. Borrow a library or college computer for the labs |

## Overview

| Week | Days | Focus | Outcome |
|---|---|---|---|
| 1 | 1–7 | Lab and Linux | You have a working lab and can use the command line |
| 2 | 8–14 | Networking | You can explain what happens when you open a website |
| 3 | 15–21 | Windows and core security | You can read Windows logs and explain the CIA triad |
| 4 | 22–30 | Threats, web and AI | You can describe common attacks and how they're stopped |

---

## Week 1: Lab and Linux
**Outcome:** You have a working home lab and can find your way around Linux.

- [ ] **Day 1** · Install VirtualBox and create an Ubuntu VM. 🧪 🆓 [VirtualBox](https://www.virtualbox.org/) · 🆓 [Ubuntu Desktop](https://ubuntu.com/download/desktop)
- [ ] **Day 2** · Learn files, folders and permissions. 🆓 [Linux Journey](https://labex.io/linuxjourney)
- [ ] **Day 3** · Practise the command line through a game, levels 0–5. 🧪 🆓 [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- [ ] **Day 4** · Create a second user in your VM, give it limited access and test what it can't do. 🧪 Your VM
- [ ] **Day 5** · Bandit levels 6–10. Write down each command you learn. 🧪 🆓 [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- [ ] **Day 6** · Read Linux logs with `journalctl` and `/var/log/auth.log`. Find your own logins. 🧪 Your VM
- [ ] **Day 7** · **Journal and catch-up:** Create a GitHub account and publish "What I built this week". Your GitHub

> **Optional:** try a help desk shift in 🔓 [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2). Many people start in IT support, and one shift a day is free.

## Week 2: Networking
**Outcome:** You can explain, and show, what happens when you open a website.

- [ ] **Day 8** · Learn the OSI and TCP/IP layers. 🆓 [OSI model (Cloudflare)](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [ ] **Day 9** · Learn IP addresses and subnets, then do the [subnet practice](../paths/NETWORKING-BASICS.md#-subnet-practice). 🆓 [Professor Messer](https://www.professormesser.com/)
- [ ] **Day 10** · Learn TCP, UDP and [ports worth knowing](../paths/NETWORKING-BASICS.md#-ports-worth-knowing). Run `ss -tulpn` in your VM. 🧪
- [ ] **Day 11** · Learn DNS. Run `dig example.com` and capture the lookup. 🧪 🆓 [Wireshark](https://www.wireshark.org/)
- [ ] **Day 12** · Learn HTTP, HTTPS and TLS. Open a website while recording. 🧪 🆓 [TLS handshake (Cloudflare)](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) · 🆓 [Wireshark](https://www.wireshark.org/)
- [ ] **Day 13** · Scan your own VM, then block a port with the [firewall lab](../paths/NETWORKING-BASICS.md#-firewall-lab). 🧪 🆓 [Nmap](https://nmap.org/book/man.html)
- [ ] **Day 14** · **Journal and catch-up:** Publish your annotated capture, with your public IP and MAC addresses removed. Your GitHub

> **Moving too fast?** The [7-day Networking Basics module](../paths/NETWORKING-BASICS.md) covers the same ground step by step.

## Week 3: Windows and core security
**Outcome:** You can look after a Windows machine and explain the ideas behind every security control.

- [ ] **Day 15** · Create a Windows VM, or use a Windows PC you own. Add a standard user and an admin user. 🧪 🆓 [Windows evaluation images](https://www.microsoft.com/en-us/evalcenter/)
- [ ] **Day 16** · Learn PowerShell basics: `Get-Help`, `Get-Process`, `Get-Service` and `Get-LocalUser`. 🧪 🆓 [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [ ] **Day 17** · Learn the Windows events that matter: 4624, 4625 and 4688. Fail a login on purpose and find it. 🧪 🆓 [Windows security auditing](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/security-auditing-overview)
- [ ] **Day 18** · Learn the CIA triad, plus threat, vulnerability and risk. 🆓 [Professor Messer](https://www.professormesser.com/) (Security+ videos)
- [ ] **Day 19** · Learn passwords, hashing and MFA. Hash a word, change one letter and hash it again. 🧪 🆓 [CyberChef](https://gchq.github.io/CyberChef/)
- [ ] **Day 20** · Learn encryption: symmetric, asymmetric and where TLS uses each. 🆓 [Professor Messer](https://www.professormesser.com/) (Security+ videos, cryptography)
- [ ] **Day 21** · **Journal and catch-up:** Explain hashing and encryption to someone who doesn't work in tech. Your GitHub

> **Study tip:** upload this week's notes to 🔓 [Unifeyn](https://unifeyn.app/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) and quiz yourself. Any answer you can't explain simply is your revision list.

## Week 4: Threats, web and AI
**Outcome:** You can describe how common attacks work and how they're stopped.

- [ ] **Day 22** · Learn phishing, malware and social engineering. 🆓 [Professor Messer](https://www.professormesser.com/) (Security+ videos, threats)
- [ ] **Day 23** · Explore 5 attacker techniques. 🆓 [MITRE ATT&CK](https://attack.mitre.org/)
- [ ] **Day 24** · Learn least privilege and Zero Trust. Read sections 1 and 2 only. 🆓 [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)
- [ ] **Day 25** · Learn the most common web risks. 🆓 [OWASP Top 10](https://owasp.org/projects/top-ten) *(optional: explore a broken web shop in your lab,* 🆓 [OWASP Juice Shop](https://owasp.org/projects/juice-shop)*)*
- [ ] **Day 26** · Try SQL injection and XSS legally, in a lab. 🧪 🆓 [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [ ] **Day 27** · Learn prompt injection, then try it. 🧪 🆓 [OWASP GenAI Security Project](https://genai.owasp.org/) · 🆓 [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker)
- [ ] **Day 28** · Play your first incident: read the logs, choose a response and read the debrief. 🧪 🔓 [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) *or* 🔓 [LetsDefend](https://letsdefend.io/)
- [ ] **Day 29** · Take the [Day 30 self-check](#day-30-self-check) and revisit your weakest topic
- [ ] **Day 30** · **Mini-project:** Publish a "30 Days of Cyber" repo with your lab diagram, capture and journal posts. Your GitHub · 🆓 [draw.io](https://www.drawio.com/)

---

## Day 30 self-check

Answer out loud, without searching. Four out of six means you're ready for Phase 2.

- [ ] What happens between typing a web address and seeing the page?
- [ ] Why should you avoid doing everyday work as an administrator?
- [ ] What's the difference between a threat, a vulnerability and a risk?
- [ ] Why is hashing not the same as encryption?
- [ ] Which Windows event shows a failed login?
- [ ] Why can't a better prompt fully fix prompt injection?

## Share your Day 30 progress

**Post your Day 30 repo in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645) for peer feedback.** Say what was hardest, because someone else is stuck on it too.

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [TryHackMe: Pre Security](https://tryhackme.com/path/outline/presecurity) | 🔓 Freemium | Guided browser labs, so you can practise without a powerful laptop |
| [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) | 🔓 Freemium | Graded incident, help desk and AI guardrail shifts in the browser, so you practise decisions before you own a lab |
| [VirtualBox](https://www.virtualbox.org/) | 🆓 Free | Runs lab machines safely on the laptop you already have |
| [Ubuntu Desktop](https://ubuntu.com/download/desktop) | 🆓 Free | A friendly first Linux system with plenty of help online |
| [Linux Journey](https://labex.io/linuxjourney) | 🆓 Free | Short Linux lessons in a sensible order |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | 🆓 Free | Teaches the command line as a game |
| [OSI model (Cloudflare)](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/) | 🆓 Free | A plain-language picture of the layers |
| [Professor Messer](https://www.professormesser.com/) | 🆓 Free | Complete Network+ and Security+ video courses at no cost |
| [Wireshark](https://www.wireshark.org/) | 🆓 Free | Lets you see real traffic instead of imagining it |
| [TLS handshake (Cloudflare)](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/) | 🆓 Free | Shows what HTTPS does before the page loads |
| [Nmap](https://nmap.org/book/man.html) | 🆓 Free | The standard way to see which ports are open |
| [Windows evaluation images](https://www.microsoft.com/en-us/evalcenter/) | 🆓 Free | Official time-limited Windows images for lab use |
| [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/) | 🆓 Free | The official reference for the shell Windows teams use daily |
| [Windows security auditing](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/security-auditing-overview) | 🆓 Free | Explains the event IDs you'll search for constantly |
| [CyberChef](https://gchq.github.io/CyberChef/) | 🆓 Free | Decode, hash and extract data in the browser |
| [Unifeyn](https://unifeyn.app/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) | 🔓 Freemium | Turns your own notes, PDFs and slides into quizzes, flashcards, mind maps and audio summaries |
| [MITRE ATT&CK](https://attack.mitre.org/) | 🆓 Free | The shared vocabulary for attacker behaviour |
| [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) | 🆓 Free | The reference definition of Zero Trust |
| [OWASP Top 10](https://owasp.org/projects/top-ten) | 🆓 Free | The web risks every security role is expected to know |
| [OWASP Juice Shop](https://owasp.org/projects/juice-shop) | 🆓 Free | A deliberately broken shop you're allowed to attack |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | 🆓 Free | The best free web security labs, legal and in the browser |
| [OWASP GenAI Security Project](https://genai.owasp.org/) | 🆓 Free | A free home for AI security guidance |
| [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker) | 🆓 Free | Practise prompt injection as a game |
| [LetsDefend](https://letsdefend.io/) | 🔓 Freemium | A simulated SOC queue with alerts to triage |
| [draw.io](https://www.drawio.com/) | 🆓 Free | Free diagrams for your lab, login flows and portfolio |

</details>

---

⬅️ [Back to the roadmap](../README.md) · ➡️ [Phase 2: Applied Security](phase-2-applied-security.md)
