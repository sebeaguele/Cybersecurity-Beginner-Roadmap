# 🤖 AI Security: 2-Week Module

**Goal:** Go from "I've tried to trick a chatbot" to **"I can test an AI app, explain what went wrong and design safer limits around it"**.

**When to do this:** any time after the [30-Day Foundations Track](../README.md#-the-30-day-foundations-track). Day 27 gives you a first taste; this module gives you the practice.

**You need:** basic command line and a little Python. A laptop with 16 GB of RAM is comfortable for running a small model locally; with less, pick the smallest model you can find.

🆓 = free · 💲 = paid (optional) · 🧪 = hands-on lab

> ⚠️ Only test AI systems you own, labs built for practice, or systems where you have written permission. A public chatbot is someone else's system, and its terms still apply.

---

## 🧭 The idea in one minute

A normal program keeps instructions and data apart. A language model reads **everything as text**: your instructions, the user's question, and any web page or document it's given. So text from an attacker can act like an instruction.

There's no complete fix for that today. Good AI security assumes the model **can** be fooled, then limits what happens when it is.

```
 User ──► App ──► Model ──► Tools (email, files, database)
           ▲        ▲          │
           │        │          └─ What can it do? With whose permission?
           │        └─ Documents, web pages, emails  ◄── attackers can write here
           └─ Rules enforced in code, not in the prompt
```

---

## Week A: Understand and attack
**Outcome:** You can carry out the main attacks in a lab and name them correctly.

| Day | Task | Resource |
|---|---|---|
| A1 | Learn how AI apps are built: system prompt, context, retrieval (RAG), tools and agents. Draw one | 🆓 [draw.io](https://www.drawio.com/) |
| A2 | Read the top 5 risks in the current LLM Top 10. Write a one-line example of each | 🆓 [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) |
| A3 | Practise **direct** prompt injection, where the attacker types to the model | 🆓🧪 [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker) |
| A4–A5 | Practise **indirect** injection and tool abuse, where the attack hides in content the model reads | 🆓🧪 [PortSwigger: Web LLM attacks](https://portswigger.net/web-security/llm-attacks) |
| A6 | Learn how agents raise the stakes: they act, remember and use tools | 🆓 [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) |
| A7 | **Journal:** Explain one attack you pulled off, its cause and why a better prompt alone wouldn't fix it | Your GitHub |

**Terms people mix up:**

| Term | Meaning |
|---|---|
| **Prompt injection** | Attacker text changes what the *app* does |
| **Jailbreak** | Getting the *model* to ignore its safety rules |
| **Data poisoning** | Tampering with training or reference data so the model learns or repeats something wrong |
| **Excessive agency** | The AI has more access or freedom than the job needs |

---

## Week B: Test and defend
**Outcome:** You've scanned a model, fixed an AI app design and written it up.

| Day | Task | Resource |
|---|---|---|
| B1 | Run a small model on your own machine | 🆓🧪 [Ollama](https://github.com/ollama/ollama) |
| B2 | Scan it with an LLM vulnerability scanner ([lab below](#-lab-scan-your-own-model)) | 🆓🧪 [garak](https://github.com/NVIDIA/garak) |
| B3 | Map your findings to a shared list of attacker techniques | 🆓 [MITRE ATLAS](https://atlas.mitre.org/) |
| B4 | Learn the defences and do the [design review](#-lab-fix-this-design) | 🧪 Lab below |
| B5 | Learn AI supply chain risks: where models, datasets and plugins come from, and why some model files can run code when loaded | 🆓 The supply chain section of the OWASP LLM Top 10 |
| B6 | Learn how organisations govern AI, then write a one-page AI use policy for a small company | 🆓 [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) |
| B7 | **Journal:** Publish your mini-project | Your GitHub |

### 🧪 Lab: scan your own model

1. Install Ollama and download a small model. This example uses `llama3.2`.

   ```bash
   ollama pull llama3.2
   ```

2. Install garak in its own Python environment:

   ```bash
   python3 -m venv garak-lab
   source garak-lab/bin/activate
   python -m pip install -U garak
   ```

3. See which tests exist, then run **one** group. A full scan can take many hours on a laptop.

   ```bash
   garak --list_probes
   garak --target_type ollama --target_name llama3.2 --spec probes.promptinject
   ```

4. Open the report and pick three failures. For each one, write what was tried, what the model did, and whether it would matter in a real app.

**Read the results carefully.** A failure isn't automatically a serious vulnerability, and a pass isn't proof of safety. A model that says something odd is a nuisance; a model that says something odd *and can send email* is an incident.

### 🧪 Lab: fix this design

> **HelpBot** answers customer emails for an online shop. It reads each incoming email, looks up any order in the database using an admin account, and can issue refunds up to any amount. Its system prompt says: "Never refund more than £50 and never reveal other customers' data."

Find at least four problems and suggest a fix for each before you open the answer.

<details>
<summary>Show one good answer</summary>

| Problem | Safer design |
|---|---|
| Incoming email is untrusted, but the model can act on it directly | Treat email content as data, and check any action the model proposes before it runs |
| The £50 limit lives in the prompt | Enforce the limit **in code**, where text can't talk its way past it |
| It uses an admin account | Give it a read-only account limited to the sender's own orders |
| Refunds happen with no human check | Require approval above a small amount, and limit how many can happen per day |
| Nobody would notice abuse | Log every tool call and alert on unusual refund patterns |
| An email address can be faked | Verify the customer another way before sharing order details |

</details>

### 🛡️ Defences, strongest first

1. **Limit what it can do.** Least privilege for every tool, and read-only by default.
2. **Enforce rules in code,** outside the model.
3. **Ask a human** before anything costly or hard to undo.
4. **Treat model output as untrusted.** Validate and encode it before it reaches a browser, shell or database.
5. **Keep secrets out of prompts.** Assume the system prompt will leak.
6. **Log and monitor** prompts, tool calls and results, taking care with personal data.
7. **Filters and guardrail models** help, but treat them as one layer and never the only one.

---

## 🧑‍💻 Using AI safely yourself

- Don't paste passwords, customer data or company code into a tool your employer hasn't approved.
- Check commands and code before running them. Models can invent package names, and attackers sometimes register them.
- Give AI coding tools and agents their own limited access, never your admin keys.
- Expect more convincing phishing and cloned voices. Confirm unusual requests through a second channel you already trust.

---

## 🏁 Mini-project

Create an `ai-security/` folder on your GitHub with:

- A diagram of an AI app with its trust boundaries marked
- Your garak results and what three of the findings mean
- Your HelpBot review, with fixes in priority order
- Your one-page AI use policy

> 🔒 Publish findings from labs and your own systems only. If you find a real flaw in someone's product, report it to them privately.

## 🧠 Self-check

- [ ] I can explain direct and indirect prompt injection with an example of each
- [ ] I can say why "add it to the system prompt" isn't a security control
- [ ] I can list what an AI agent should need approval for
- [ ] I can tell a serious finding from a curiosity
- [ ] I can explain to a manager what AI use is and isn't OK at work

✅ **Next:** build these controls into a real app in [Security Engineering, topic 15](SECURITY-ENGINEERING.md#-stage-2-web-api-and-ai-security). To automate your tests, try 🆓 [promptfoo](https://github.com/promptfoo/promptfoo) or 🆓 [PyRIT](https://github.com/microsoft/PyRIT).

---

⬅️ [Back to the roadmap](../README.md) · 🌐 [Networking Basics](NETWORKING-BASICS.md) · 🎯 [Threat Management](THREAT-MANAGEMENT.md)
