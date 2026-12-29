# Track: Identity & Access Management (IAM)

**In one line:** you make sure the right people have the right access, and nobody keeps access they shouldn't.

**A normal day:** setting up access for new starters, removing it for leavers, reviewing who has admin rights and fixing broken logins.

**First job titles:** IAM analyst, access administrator, identity support, service desk analyst.

## What you'll need

| Skills | Core tools |
|---|---|
| Authentication and authorisation, SSO, SAML, OAuth 2.0 and OIDC | Keycloak |
| Active Directory and Entra ID basics | Windows Server, Microsoft Entra ID |
| Role-based (RBAC) and attribute-based (ABAC) access | A permission matrix |
| Joiner, mover and leaver processes, and access reviews | A spreadsheet, then Entra ID Governance |
| Privileged access management (PAM) and Zero Trust | Conditional Access, just-in-time access |

## Days 61–67: How identity works

- [ ] **Day 61** · Draw a login from start to finish: user → identity provider → app. 🆓 [draw.io](https://www.drawio.com/) · 🆓 [OpenID Connect explained](https://openid.net/developers/how-connect-works/)
- [ ] **Day 62** · Connect a test app to Keycloak with OpenID Connect. 🧪 🆓 [Keycloak](https://www.keycloak.org/getting-started/getting-started-docker)
- [ ] **Day 63** · Decode the token from your lab. Find who issued it, who it's for and when it expires. 🧪 🆓 [jwt.io](https://jwt.io/)
- [ ] **Day 64** · Compare SAML and OIDC. Write when you'd meet each at work. 🆓 [Microsoft SC-900 learning path](https://learn.microsoft.com/en-us/credentials/certifications/security-compliance-and-identity-fundamentals/)
- [ ] **Day 65** · Learn domains, users, groups and policy in Active Directory. 🆓 [Active Directory learning path](https://learn.microsoft.com/en-us/training/paths/active-directory-domain-services/)
- [ ] **Day 66** · Build a small domain: 1 server, 5 users and 3 groups. 🧪 🆓 [Windows evaluation images](https://www.microsoft.com/en-us/evalcenter/)
- [ ] **Day 67** · **Journal and catch-up:** Publish your login diagram and what each step protects

## Days 68–74: Controlling access

- [ ] **Day 68** · Write a permission matrix for a 20-person company with 5 roles. 🧪
- [ ] **Day 69** · Compare RBAC with ABAC. Add one rule that a role alone can't express
- [ ] **Day 70** · Work through one Entra ID lab. 🧪 🆓 [SC-300 lab instructions](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator)
- [ ] **Day 71** · Learn Conditional Access. Write three policies in plain English first. 🆓 [Entra Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [ ] **Day 72** · Learn why standing admin access is dangerous, and how just-in-time access and PAM reduce it. 🆓 [BloodHound](https://github.com/SpecterOps/BloodHound) (read the introduction)
- [ ] **Day 73** · Rank SMS codes, app codes, push prompts and passkeys, and say why. 🆓 [FIDO Alliance: passkeys](https://fidoalliance.org/passkeys/)
- [ ] **Day 74** · **Journal and catch-up:** Assess your made-up company's identity maturity. 🆓 [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model)

## Days 75–81: Capstone

**Run identity for a made-up company.** Publish an `iam-capstone/` repo with:

- [ ] **Day 75** · A company profile: 20 staff, 5 roles and 4 apps
- [ ] **Day 76** · A joiner, mover and leaver process, with an owner and time limit for each step
- [ ] **Day 77** · The roles and groups built in Keycloak or Active Directory. 🧪
- [ ] **Day 78** · One new starter, one role change and one leaver, with screenshots proving the access changed. 🧪
- [ ] **Day 79** · An access review that finds three problems you planted, and your fixes
- [ ] **Day 80** · An admin access design where nobody has permanent admin rights
- [ ] **Day 81** · A one-page summary for the company's director

**Smaller portfolio ideas:** a script that lists inactive accounts · an SSO troubleshooting guide · a passkey rollout plan.

## Certifications (optional)

| Cert | When |
|---|---|
| 💲 Microsoft SC-900 | Now. A gentle first step |
| 💲 [Microsoft SC-300](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/) | Once you've done the Entra ID labs |

## Interview questions

1. Someone moves from finance to sales. What should happen to their access?
2. What's the difference between OAuth and OpenID Connect?
3. A manager wants a shared admin account. What do you say?
4. A user can't sign in to one app but can to others. What do you check first?

## Go deeper

[Cloud & Identity path, Week 6](../paths/CLOUD-IDENTITY.md#week-6-identity-fundamentals) · [Week 11: identity attacks](../paths/CLOUD-IDENTITY.md#week-11-zero-trust--identity-attacks) · [Security Engineering, Stage 3](../paths/SECURITY-ENGINEERING.md#-stage-3-identity-access-and-secrets) · 🆓 [Here-IAM](https://github.com/sebeaguele/Here-IAM)

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [draw.io](https://www.drawio.com/) | 🆓 Free | Free diagrams for your lab, login flows and portfolio |
| [OpenID Connect explained](https://openid.net/developers/how-connect-works/) | 🆓 Free | How sign-in is added on top of OAuth |
| [Keycloak](https://www.keycloak.org/getting-started/getting-started-docker) | 🆓 Free | A real identity provider you can run in Docker |
| [jwt.io](https://jwt.io/) | 🆓 Free | Decode a token and read its claims. Use test tokens only |
| [Microsoft SC-900 learning path](https://learn.microsoft.com/en-us/credentials/certifications/security-compliance-and-identity-fundamentals/) | 🆓 Free | A gentle official introduction to identity. The training is free, the exam isn't |
| [Active Directory learning path](https://learn.microsoft.com/en-us/training/paths/active-directory-domain-services/) | 🆓 Free | Microsoft's own path through domains, users, groups and policy |
| [Windows evaluation images](https://www.microsoft.com/en-us/evalcenter/) | 🆓 Free | Official time-limited Windows images for lab use |
| [SC-300 lab instructions](https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator) | 🆓 Free | Step-by-step Entra ID exercises. Some need a trial licence |
| [Entra Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview) | 🆓 Free | How sign-in rules are written in Microsoft environments |
| [BloodHound](https://github.com/SpecterOps/BloodHound) | 🆓 Free | Shows how small permissions add up to admin access |
| [FIDO Alliance: passkeys](https://fidoalliance.org/passkeys/) | 🆓 Free | Why passkeys resist phishing |
| [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model) | 🆓 Free | Turns Zero Trust into stages you can assess |
| [Here-IAM](https://github.com/sebeaguele/Here-IAM) | 🆓 Free | A longer 6-month IAM plan for when you want more depth |

</details>

---

⬅️ [Phase 3: Specialization & Career](../phases/phase-3-specialization-and-career.md) · [Back to the roadmap](../README.md)

Share your capstone in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645).
