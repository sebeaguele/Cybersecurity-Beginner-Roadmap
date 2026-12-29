# Track: Cloud Security

**In one line:** you keep an organisation's cloud accounts, apps and data safe as they grow.

**A normal day:** fixing risky settings, reviewing permissions, adding checks to pipelines and helping developers build safely.

**First job titles:** cloud support associate, junior cloud engineer, junior cloud security engineer.

> **Being honest:** this is one of the harder tracks to enter without IT experience. Cloud support and junior cloud engineer roles are common ways in.

> 💸 **Cost safety first.** Set a budget alert before every lab and delete what you create. Never commit access keys to GitHub.

## What you'll need

| Skills | Core tools |
|---|---|
| Shared responsibility and cloud basics | AWS or Azure (pick one, then learn how GCP differs) |
| Cloud IAM and least privilege | IAM Access Analyzer |
| Posture management (CSPM) | Prowler, CIS Benchmarks |
| Containers and Kubernetes basics | Trivy, kind |
| Infrastructure as Code (IaC) security | Terraform, Checkov, GitHub Actions |

**The same ideas, three names:**

| Idea | AWS | Azure | GCP |
|---|---|---|---|
| Identity | IAM | Microsoft Entra ID and Azure RBAC | Cloud IAM |
| Activity log | CloudTrail | Activity log | Cloud Audit Logs |
| Posture | Security Hub | Defender for Cloud | Security Command Center |
| File storage | S3 | Blob Storage | Cloud Storage |

## Days 61–67: Accounts, identity and logs

- [ ] **Day 61** · Check your Day 49 account: MFA, budget alert and no everyday use of the root user. 🧪💸 🔓 [AWS Free Tier](https://aws.amazon.com/free/) *or* 🔓 [Azure free account](https://azure.microsoft.com/en-us/pricing/free-services/)
- [ ] **Day 62** · Learn how a permission decision is made. 🆓 [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [ ] **Day 63** · Write a policy that allows reading one storage bucket and nothing else. Test it. 🧪
- [ ] **Day 64** · Find anything shared outside your account. 🧪 🆓 [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [ ] **Day 65** · Find your own actions in the audit log. 🧪 🆓 [CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
- [ ] **Day 66** · Finish flAWS, then take the defender route in flAWS 2. 🧪 🆓 [flAWS](http://flaws.cloud/) · 🆓 [flAWS 2](http://flaws2.cloud/)
- [ ] **Day 67** · **Journal and catch-up:** Publish the flAWS levels and how you'd prevent each one

## Days 68–74: Posture, code and containers

- [ ] **Day 68** · Scan your account and pick your top 5 findings. 🧪 🆓 [Prowler](https://github.com/prowler-cloud/prowler) · 🆓 [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [ ] **Day 69** · Fix them and scan again. 🧪
- [ ] **Day 70** · Learn Terraform basics and create one private storage bucket. 🧪💸 🆓 [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials)
- [ ] **Day 71** · Scan insecure Terraform and fix three problems. 🧪 🆓 [TerraGoat](https://github.com/bridgecrewio/terragoat) · 🆓 [Checkov](https://github.com/bridgecrewio/checkov)
- [ ] **Day 72** · Learn container risks, then scan an image. 🧪 🆓 [OWASP Docker cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) · 🆓 [Trivy](https://github.com/aquasecurity/trivy)
- [ ] **Day 73** · Start a local Kubernetes cluster and try one guided scenario. 🧪 🆓 [kind](https://kind.sigs.k8s.io/) · 🆓 [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat)
- [ ] **Day 74** · **Journal and catch-up:** Delete your lab resources and check your bill

> ⚠️ Never deploy TerraGoat or Kubernetes Goat to a real cloud account or a shared network. They're insecure on purpose.

## Days 75–81: Capstone

**Build a small cloud setup that refuses to be insecure.** Publish a `cloud-capstone/` repo with:

- [ ] **Day 75** · A diagram: one app, one database and one storage bucket
- [ ] **Day 76** · Terraform for the storage and permissions. 🧪💸
- [ ] **Day 77** · A pipeline that runs Checkov and Gitleaks on every change. 🧪 🆓 [GitHub Actions docs](https://docs.github.com/en/actions) · 🆓 [Gitleaks](https://github.com/gitleaks/gitleaks)
- [ ] **Day 78** · Proof it works: a pull request with a public bucket that gets blocked. 🧪
- [ ] **Day 79** · Before-and-after Prowler results
- [ ] **Day 80** · A one-page "first day in a new cloud account" checklist
- [ ] **Day 81** · **Delete everything**, check the bill and write your README

**Smaller portfolio ideas:** a least-privilege policy explained line by line · AWS and Azure identity compared · a container hardening guide.

## Certifications (optional)

| Cert | When |
|---|---|
| 💲 AWS Cloud Practitioner or Azure Fundamentals (AZ-900) | If cloud is new to you |
| 💲 Microsoft SC-500 | Later. It replaced AZ-500, which retired on 31 August 2026 |
| 💲 [AWS Security – Specialty](https://aws.amazon.com/certification/certified-security-specialty/) | Later, with real experience |
| 💲 [CCSK](https://cloudsecurityalliance.org/education/ccsk) | If you prefer something vendor-neutral |

## Interview questions

1. How would you secure a brand-new cloud account?
2. A storage bucket is public. Walk me through your next hour.
3. What does the provider secure, and what do you?
4. Why check infrastructure code before deployment as well as scanning afterwards?

## Go deeper

[Full Cloud & Identity path](../paths/CLOUD-IDENTITY.md) · [Security Engineering, Stage 4](../paths/SECURITY-ENGINEERING.md#%EF%B8%8F-stage-4-cloud-and-infrastructure)

## Resources used here

<details>
<summary>See each resource, its cost and why it's included</summary>

| Resource | Cost | Why this resource |
|---|---|---|
| [AWS Free Tier](https://aws.amazon.com/free/) | 🔓 Freemium | A real cloud account to practise in. Set a budget alert first |
| [Azure free account](https://azure.microsoft.com/en-us/pricing/free-services/) | 🔓 Freemium | The same idea on Azure, useful for Microsoft-based employers |
| [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) | 🆓 Free | Explains why a request is allowed or denied |
| [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) | 🆓 Free | Finds access that's shared outside your account |
| [CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) | 🆓 Free | Your account's record of who did what |
| [flAWS](http://flaws.cloud/) | 🆓 Free | Teaches common AWS mistakes, with no account needed |
| [flAWS 2](http://flaws2.cloud/) | 🆓 Free | Adds a defender route to the same idea |
| [Prowler](https://github.com/prowler-cloud/prowler) | 🆓 Free | Open-source posture checks for AWS, Azure and GCP |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | 🆓 Free | The hardening guides most scanners check against |
| [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) | 🆓 Free | The most widely used way to describe cloud resources as code |
| [TerraGoat](https://github.com/bridgecrewio/terragoat) | 🆓 Free | Deliberately insecure Terraform to scan and fix |
| [Checkov](https://github.com/bridgecrewio/checkov) | 🆓 Free | Catches risky settings before they're deployed |
| [OWASP Docker cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) | 🆓 Free | A short list of container mistakes to avoid |
| [Trivy](https://github.com/aquasecurity/trivy) | 🆓 Free | One scanner for containers, code and infrastructure as code |
| [kind](https://kind.sigs.k8s.io/) | 🆓 Free | A Kubernetes cluster on your own laptop |
| [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) | 🆓 Free | A vulnerable cluster with guided scenarios |
| [GitHub Actions docs](https://docs.github.com/en/actions) | 🆓 Free | Runs your checks on every change |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | 🆓 Free | Finds passwords and keys before you publish them |

</details>

---

⬅️ [Phase 3: Specialization & Career](../phases/phase-3-specialization-and-career.md) · [Back to the roadmap](../README.md)

Share your capstone in the [Cybersecurity with Seb community on Skool](https://www.skool.com/cyberseb-9645).
