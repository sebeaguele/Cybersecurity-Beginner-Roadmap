# Track: AI Governance & AI Security

**In one line:** you help organisations use AI without leaking data, breaking the law or trusting it too much.

**A normal day:** keeping a list of the AI tools in use, assessing new ones, writing rules people will follow and testing AI apps for weaknesses.

**First job titles:** AI governance analyst, AI risk analyst, GRC analyst with an AI focus, privacy analyst.

> **Being honest:** dedicated entry-level AI governance jobs are still few. Pair this track with [GRC](grc.md) or [Security Analyst](security-analyst.md) skills and apply for those roles too.

## What you'll need

| Skills | Core tools |
|---|---|
| AI risk frameworks: NIST AI RMF and ISO/IEC 42001 | The free guides below |
| EU AI Act basics | The Commission's overview |
| OWASP Top 10 for LLM Applications | OWASP GenAI Security Project |
| Prompt injection and data leakage | Lakera Agent Breaker, PortSwigger, garak |
| Model governance: inventory, ownership and review | A spreadsheet |

## Days 61–67: Understand the risks

- [ ] **Day 61** · Learn how an AI app is put together, and draw one. Read [the idea in one minute](../paths/AI-SECURITY.md#-the-idea-in-one-minute)
- [ ] **Day 62** · Read the OWASP list and write an everyday example of five risks. 🆓 [OWASP Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
- [ ] **Day 63** · Practise direct prompt injection. 🧪 🆓 [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker)
- [ ] **Day 64** · Practise indirect injection. 🧪 🆓 [PortSwigger: Web LLM attacks](https://portswigger.net/web-security/llm-attacks)
- [ ] **Day 65** · Learn why AI agents raise the stakes, then sort ten AI actions into allow, block or ask a person. 🧪 🆓 [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) · guardrail shift in 🔓 [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) *or your own list*
- [ ] **Day 66** · Do the [HelpBot design review](../paths/AI-SECURITY.md#-lab-fix-this-design). 🧪
- [ ] **Day 67** · **Journal and catch-up:** Explain prompt injection to a manager in 150 words

## Days 68–74: Govern AI at work

- [ ] **Day 68** · Learn the four functions: Govern, Map, Measure and Manage. 🆓 [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [ ] **Day 69** · Learn what an AI management system is, and how it lines up with NIST. 🆓 [ISO/IEC 42001 explained](https://www.iso.org/insights/iso-42001-explained) · 🆓 [AI RMF to ISO 42001 crosswalk](https://airc.nist.gov/docs/NIST_AI_RMF_to_ISO_IEC_42001_Crosswalk.pdf)
- [ ] **Day 70** · Learn the AI Act's risk levels. Sort six example systems into them. 🧪 🆓 [EU AI Act overview](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [ ] **Day 71** · Build an AI inventory for a made-up company: tool, owner, data, purpose and risk. 🧪
- [ ] **Day 72** · Assess one AI supplier. Does it train on your data? Where is data kept? Who can see it? 🧪
- [ ] **Day 73** · Write a one-page AI use policy: what's fine, what needs approval and what's never allowed
- [ ] **Day 74** · **Journal and catch-up:** Compare your policy with your own AI habits

> **EU AI Act dates changed in 2026.** Rules for stand-alone high-risk systems now apply from 2 December 2027, and for high-risk AI built into products from 2 August 2028. Older guides show earlier dates. 🆓 [EU AI Act: revised dates](https://www.consilium.europa.eu/en/press/press-releases/2026/06/29/artificial-intelligence-council-gives-final-green-light-to-simplify-and-streamline-rules/)

> This track isn't legal advice. Real compliance decisions need a qualified person.

## Days 75–81: Capstone

**Help a made-up company adopt an AI assistant safely.** Publish an `ai-governance-capstone/` repo with:

- [ ] **Day 75** · The company, the assistant and what it can access
- [ ] **Day 76** · A diagram showing where untrusted text gets in
- [ ] **Day 77** · A risk assessment mapped to NIST AI RMF and the OWASP list
- [ ] **Day 78** · A test of a small local model. 🧪 🆓 [Ollama](https://github.com/ollama/ollama) · 🆓 [garak](https://github.com/NVIDIA/garak) *(no coding? Test the lab apps from Days 63–64 instead)*
- [ ] **Day 79** · Controls: what's enforced in code, what needs human approval and what's logged
- [ ] **Day 80** · An AI use policy and a short staff guide
- [ ] **Day 81** · A one-page recommendation: go ahead, go ahead with conditions or stop

**Smaller portfolio ideas:** an AI supplier questionnaire · a plain-English AI Act guide for a small business · a map of one AI attack. 🆓 [MITRE ATLAS](https://atlas.mitre.org/)

## Certifications (optional)

| Cert | When |
|---|---|
| 💲 [IAPP AIGP](https://iapp.org/certify/aigp) | Once you've finished this track. It has no formal prerequisites, but it isn't a beginner exam |
| 💲 CompTIA Security+ | For general security credibility |

## Interview questions

1. Staff are pasting customer data into a public chatbot. What do you do this week?
2. Why isn't "we told the model not to" a control?
3. Which AI decisions should always involve a person?
4. How would you compare two AI suppliers?

## Go deeper

[AI Security module](../paths/AI-SECURITY.md) · [Threat Management module](../paths/THREAT-MANAGEMENT.md)

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | 🆓 Free | The shared list of risks in AI apps |
| [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker) | 🆓 Free | Practise prompt injection as a game |
| [PortSwigger: Web LLM attacks](https://portswigger.net/web-security/llm-attacks) | 🆓 Free | Hands-on labs for indirect injection and tool abuse |
| [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | 🆓 Free | What changes when AI can take actions |
| [Breach City](https://breachcity.io/?utm_source=github&utm_medium=cybersecurity-beginner-roadmap&utm_content=v2) | 🔓 Freemium | Graded incident, help desk and AI guardrail shifts in the browser, so you practise decisions before you own a lab |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | 🆓 Free | The best free starting point for AI governance |
| [ISO/IEC 42001 explained](https://www.iso.org/insights/iso-42001-explained) | 🆓 Free | ISO's own introduction to managing AI responsibly |
| [AI RMF to ISO 42001 crosswalk](https://airc.nist.gov/docs/NIST_AI_RMF_to_ISO_IEC_42001_Crosswalk.pdf) | 🆓 Free | Maps one framework to the other, which saves duplicate work |
| [EU AI Act overview](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) | 🆓 Free | The European Commission's summary of the risk levels |
| [EU AI Act: revised dates](https://www.consilium.europa.eu/en/press/press-releases/2026/06/29/artificial-intelligence-council-gives-final-green-light-to-simplify-and-streamline-rules/) | 🆓 Free | The Council's announcement of the new deadlines |
| [Ollama](https://github.com/ollama/ollama) | 🆓 Free | Runs a small model on your own machine |
| [garak](https://github.com/NVIDIA/garak) | 🆓 Free | Scans a language model for known weaknesses |
| [MITRE ATLAS](https://atlas.mitre.org/) | 🆓 Free | ATT&CK's counterpart for AI systems |

</details>

---

⬅️ [Phase 3: Specialization & Career](../phases/phase-3-specialization-and-career.md) · [Back to the roadmap](../README.md)

Share your capstone in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645).
