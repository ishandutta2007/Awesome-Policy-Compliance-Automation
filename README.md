# Awesome-Policy-Compliance-Automation

[![Awesome](https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub followers](https://img.shields.io/github/followers/ishandutta2007?label=Follow)](https://github.com/ishandutta2007)
[![Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Policy-Compliance-Automation?style=social)](https://github.com/ishandutta2007/Awesome-Policy-Compliance-Automation/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-Dec%202026-blue)](https://github.com/ishandutta2007/Awesome-Policy-Compliance-Automation/commits/main)

![Awesome Policy & Compliance Automation Banner](./assets/banner.svg)

## 📋 Table of Contents
- [🏢 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🏢 Sector Overview & Market Dynamics

The **Policy & Compliance Automation** market is estimated at **$8.5B–$12B ARR (2024)**, growing at **20–25% CAGR** driven by regulatory expansion (SOC 2, ISO 27001, HIPAA, GDPR, EU AI Act, NIS2) and the shift to continuous compliance. The sector is **moderately concentrated** at the top: **Vanta, Drata, Secureframe, Sprinto** and **OneTrust** capture the bulk of mid-market and enterprise spend, while a long tail of specialized GRC tools (Hyperproof, Thoropass, Styra, Permit.io) and emerging open-source alternatives (Comp AI, Trivy, Kyverno, OPA) serve niche or cost-sensitive segments. No single "winner-take-all" dynamic has fully materialized—buyers still evaluate best-of-breed for policy-as-code (OPA/Styra/Permit) vs. evidence automation (Vanta/Drata/Secureframe) separately.

---

## ☁️ SaaS/Hosted Platforms

| # | Product | Starting Price (Annual) | Free Tier / Trial | Company Size (Valuation/ARR) | Description |
|---|---------|------------------------|-------------------|------------------------------|-------------|
| 1 | **[OneTrust](https://www.onetrust.com/)** | ~$150,000/year (enterprise) | 14-day full-feature trial | **$6.5B valuation** ($500M+ ARR) | Data governance platform with programmatic policy enforcement at point of data use. Translates human-readable policies into technical controls for Snowflake, Databricks, BI tools. |
| 2 | **[Oracle Policy Automation](https://www.oracle.com/)** | Custom enterprise (~$200K+/year) | 30-day trial via Oracle Cloud | **Part of Oracle ($300B+ market cap)** | Enterprise policy modeling & automation for rules-based decisioning. OPA Chat API for conversational auditable advice. Deployed via Policy Automation Hub. |
| 3 | **[Vanta](https://www.vanta.com/)** | ~$15,000/year (startup plan) | 14-day free trial, full features | **$2.4B valuation** (~$150M ARR) | Trust management platform with Compliance Agent automating evidence lifecycle—document generation, collection, validation, AI remediation. 300+ integrations. |
| 4 | **[Drata](https://drata.com/)** | ~$15,000/year (startup plan) | 14-day free trial, full features | **$2.0B valuation** (~$100M ARR) | Compliance automation with AI Governance (Mission Control) for inline AI agent policy enforcement. Trust Ladder for progressive policy rollout. 200+ integrations. |
| 5 | **[Secureframe](https://secureframe.com/)** | ~$15,000/year (startup plan) | 14-day free trial, full features | **$735M valuation** (~$50M ARR) | Comply AI embedded: test remediation (CLI/CDK/Terraform), questionnaire auto-answer, policy writing assistant. MCP Server for Claude/ChatGPT compliance queries. |
| 6 | **[Sprinto](https://sprinto.com/)** | ~$15,000/year (Foundation) | 14-day free trial, full features | **$200M+ valuation** (~$30M ARR) | Autonomous Trust Platform: 25+ frameworks automated, 200+ digitized. Programmable monitors, rule engine, BYOC, AI Playground for custom compliance agents. |
| 7 | **[Hyperproof](https://hyperproof.app/)** | ~$20,000/year | 14-day free trial, full features | **~$200M valuation** (~$25M ARR) | AI-powered GRC with centralized evidence system of record. Hypersyncs for recurring evidence collection. Control reuse across frameworks. |
| 8 | **[Thoropass](https://thoropass.com/)** | ~$15,000/year | 14-day free trial, full features | **~$200M valuation** (~$25M ARR) | Compliance platform with 4 new frameworks added 2025 (HIPAA CE, HITRUST AI, ISO 42001, ISO 27018). One audit, multiple frameworks. Centralized risk management. |
| 9 | **[Styra DAS](https://www.styra.com/)** | ~$30,000/year (team) | 14-day free trial, full features | **~$200M valuation** (~$20M ARR) | Enterprise control plane on OPA for policy lifecycle across cloud-native ecosystems. Rego for Kubernetes, Terraform, microservices, gateways, meshes. |
| 10 | **[Permit.io](https://www.permit.io/)** | Free tier: 1K auth checks/mo; Paid from $99/mo | **Free forever: 1,000 auth checks/month** | **~$100M valuation** (~$10M ARR) | Authorization-as-a-service with GitOps-driven policy management. Generates OPA Rego from dashboard to your Git repo. Edge PDP for custom Rego. |

> **Sorting**: By company valuation/ARR (descending). Pricing reflects typical starting tiers for startups/SMBs; enterprise deals are custom. Free trials are typically 14 days with full feature access unless noted.

---

## 🔓 Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Each badge links to the project's stargazers page.

| # | Project | GitHub_Stars | Description |
|---|---------|-------|-------------|
| 1 | **[Trivy](https://github.com/aquasecurity/trivy)** [![Trivy Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social)](https://github.com/aquasecurity/trivy/stargazers) | **40,288** ⭐ | Comprehensive security scanner: vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code, clouds. Policy-as-code via OPA/Rego. |
| 2 | **[Casbin](https://github.com/apache/casbin)** [![Casbin Stars](https://img.shields.io/github/stars/apache/casbin?style=social)](https://github.com/apache/casbin/stargazers) | **20,553** ⭐ | Authorization library supporting ACL, RBAC, ABAC, and more. Multi-language (Go, Java, Node, Python, PHP, Rust, .NET). Policy-as-code for access control. |
| 3 | **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![OPA Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social)](https://github.com/open-policy-agent/opa/stargazers) | **12,594** ⭐ | CNCF-graduated general-purpose policy engine (Rego). De facto standard for policy-as-code across K8s, microservices, API gateways, CI/CD, AI agent tool calls. |
| 4 | **[Checkov](https://github.com/bridgecrewio/checkov)** [![Checkov Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social)](https://github.com/bridgecrewio/checkov/stargazers) | **9,227** ⭐ | Prevent cloud misconfigurations & vulnerabilities in IaC (Terraform, CloudFormation, ARM, Kubernetes), container images, and packages. 1000+ built-in policies. |
| 5 | **[Kyverno](https://github.com/kyverno/kyverno)** [![Kyverno Stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social)](https://github.com/kyverno/kyverno/stargazers) | **8,449** ⭐ | Kubernetes-native policy engine: validate, mutate, generate. Policy-as-code without learning Rego—uses K8s manifests. CNCF incubating. |
| 6 | **[OPAL (Permit.io)](https://github.com/permitio/opal)** [![OPAL Stars](https://img.shields.io/github/stars/permitio/opal?style=social)](https://github.com/permitio/opal/stargazers) | **5,530** ⭐ | Policy & data administration, distribution, real-time updates on top of OPA/Cedar. GitOps for policies, scalable policy sync. |
| 7 | **[Cerbos](https://github.com/cerbos/cerbos)** [![Cerbos Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social)](https://github.com/cerbos/cerbos/stargazers) | **4,692** ⭐ | Open-core authorization for apps, gateways, workloads, AI agents. Policy-as-code (YAML), playground, GitOps, audit logs, GraphQL/REST/gRPC. |
| 8 | **[Comp AI](https://github.com/trycompai/comp)** [![Comp AI Stars](https://img.shields.io/github/stars/trycompai/comp?style=social)](https://github.com/trycompai/comp/stargazers) | **2,221** ⭐ | Open-source compliance platform (AGPLv3) — Vanta/Drata alternative. AI Policy Editor, Automated Evidence, Device Agent (endpoint checks). SOC 2, ISO 27001, HIPAA, GDPR. |
| 9 | **[TheOpenLane/core](https://github.com/theopenlane/core)** [![TheOpenLane Stars](https://img.shields.io/github/stars/theopenlane/core?style=social)](https://github.com/theopenlane/core/stargazers) | **357** ⭐ | Open-source compliance automation for SOC 2, GDPR, ISO27001, NIST 800-53. GraphQL API, React dashboard, evidence collection, control mapping. |
| 10 | **[GRCEngClub/claude-grc-engineering](https://github.com/GRCEngClub/claude-grc-engineering)** [![GRC Eng Club Stars](https://img.shields.io/github/stars/GRCEngClub/claude-grc-engineering?style=social)](https://github.com/GRCEngClub/claude-grc-engineering/stargazers) | **458** ⭐ | Open-source GRC toolkit: Claude Code plugins for evidence collection, SCF crosswalks, multi-framework gap reports, OSCAL workflows. |
| 11 | **[Permit.io Edge PDP](https://github.com/permitio/PDP)** [![Permit PDP Stars](https://img.shields.io/github/stars/permitio/PDP?style=social)](https://github.com/permitio/PDP/stargazers) | **32** ⭐ | Open-source Edge Policy Decision Point. Runs in your network, answers authz from local policy. Custom Rego via GitOps. Cloud PDP doesn't run custom Rego. |
| 12 | **[GovReady/govready-q](https://github.com/GovReady/govready-q)** [![GovReady Stars](https://img.shields.io/github/stars/GovReady/govready-q?style=social)](https://github.com/GovReady/govready-q/stargazers) | **224** ⭐ | Self-service GRC tool for security assessments & compliance. NIST 800-53, FedRAMP, CMMC. Django-based, extensible. |
| 13 | **[grcengineering/gigachad-grc](https://github.com/grcengineering/gigachad-grc)** [![GigaChad GRC Stars](https://img.shields.io/github/stars/grcengineering/gigachad-grc?style=social)](https://github.com/grcengineering/gigachad-grc/stargazers) | **175** ⭐ | AI-powered GRC platform: compliance (SOC 2, ISO 27001, HIPAA), risk registers, vendor assessments, audits. Containerized, enterprise-ready. |
| 14 | **[UnicisTech/unicis-platform-ce](https://github.com/UnicisTech/unicis-platform-ce)** [![Unicis Stars](https://img.shields.io/github/stars/UnicisTech/unicis-platform-ce?style=social)](https://github.com/UnicisTech/unicis-platform-ce/stargazers) | **118** ⭐ | Modern all-in-one GRC: privacy, security, compliance. Open-source Vanta/Drata alternative. ISO27k, GDPR, SOC2, NIST. Full control, no vendor lock-in. |
| 15 | **[SdSarthak/AegisAI](https://github.com/SdSarthak/AegisAI)** [![AegisAI Stars](https://img.shields.io/github/stars/SdSarthak/AegisAI?style=social)](https://github.com/SdSarthak/AegisAI/stargazers) | **103** ⭐ | Open-source AI-GRC: EU AI Act compliance, LLM Guard, RAG regulatory intelligence. Automated risk assessments for AI systems. |
| 16 | **[jccyberx/Cybether](https://github.com/jccyberx/Cybether)** [![Cybether Stars](https://img.shields.io/github/stars/jccyberx/Cybether?style=social)](https://github.com/jccyberx/Cybether/stargazers) | **97** ⭐ | Modern open-source Cybersecurity GRC dashboard. Risk management, compliance tracking, policy management, audit trails. |
| 17 | **[getprobo/probo](https://github.com/getprobo/probo)** [![Probo Stars](https://img.shields.io/github/stars/getprobo/probo?style=social)](https://github.com/getprobo/probo/stargazers) | **1,591** ⭐ | Open-source solutions for SOC2, GDPR, ISO27001. GraphQL API, evidence automation, control mapping, trust center. |

> **Note**: Stars_Counts fetched via GitHub API (Dec 2026). Badges use `style=social` and link to each repo's stargazers page. Projects cover policy-as-code (OPA, Kyverno, Cerbos), compliance automation (Comp AI, Trivy, Checkov), and GRC platforms (Probo, Unicis, GigaChad GRC).

### 🛠️ Additional Policy-as-Code & Compliance Frameworks

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[IAM Policy Autopilot](https://github.com/awslabs/iam-policy-autopilot)** [![Stars](https://img.shields.io/github/stars/awslabs/iam-policy-autopilot?style=social)](https://github.com/awslabs/iam-policy-autopilot/stargazers) | 508 ⭐ | AWS IAM policy generation via static analysis. CLI + MCP server for AI coding assistants. |
| **[Selefra](https://github.com/selefra/selefra)** [![Stars](https://img.shields.io/github/stars/selefra/selefra?style=social)](https://github.com/selefra/selefra/stargazers) | 543 ⭐ | Multi-cloud/SaaS policy-as-code with natural language analysis (OpenAI-powered). |
| **[Terramate](https://github.com/terramate-io/terramate)** [![Stars](https://img.shields.io/github/stars/terramate-io/terramate?style=social)](https://github.com/terramate-io/terramate/stargazers) | 3,655 ⭐ | IaC orchestration: GitOps, drift detection, code gen, OPA policy-as-code, Slack notifications. |
| **[Lelu](https://github.com/Lelu-ai/lelu)** [![Stars](https://img.shields.io/github/stars/Lelu-ai/lelu?style=social)](https://github.com/Lelu-ai/lelu/stargazers) | 102 ⭐ | Authorization engine for AI agents: confidence-aware gating, human-in-the-loop, policy-as-code, audit trail. |
| **[Terrapod](https://github.com/mattrobinsonsre/terrapod)** [![Stars](https://img.shields.io/github/stars/mattrobinsonsre/terrapod?style=social)](https://github.com/mattrobinsonsre/terrapod/stargazers) | 295 ⭐ | Self-hosted platform for OpenTofu, Terraform, Pulumi, Ansible. OPA policy-as-code, label-based RBAC. |
| **[GitMesh](https://github.com/LF-Decentralized-Trust-labs/gitmesh)** [![Stars](https://img.shields.io/github/stars/LF-Decentralized-Trust-labs/gitmesh?style=social)](https://github.com/LF-Decentralized-Trust-labs/gitmesh/stargazers) | 145 ⭐ | Policy-as-code engine for open-source AI agent orchestration. |

---

## 🤝 How to Contribute

1. **Fork** the repo 🍴
2. **Add/edit** entries in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, pricing/free tier (SaaS), GitHub_Stars (OSS), category
4. **Submit PR** with a short explanation ✨
5. **Star** the repo if you find it useful! ⭐

---

## ⚖️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement. 📝
- **Policy-as-code vs. compliance automation are distinct layers**: OPA, Cerbos, Permit.io enforce **runtime authorization policies** (who can do what, which tools an AI agent can call). Comp AI, Vanta, Drata automate **compliance evidence and audit readiness** (collecting proof that controls are working). These solve different problems and are often combined—OPA for enforcement, a GRC platform for evidence. 🔐
- **Open-source compliance automation is nascent**: **Comp AI** is the only open-source project explicitly positioned as a Vanta/Drata alternative. It covers core compliance workflows but does not match the hundreds of pre-built integrations and managed evidence validations of commercial platforms. Evaluate maturity and integration coverage before committing. 🌱
- **Permit.io Cloud PDP does not run custom Rego**: Custom policy code requires an **Edge PDP** deployed in your network. Verify deployment requirements before assuming full policy flexibility. ⚠️
- **AI governance features are emerging and tier-gated**: Drata's AI Governance is in **Limited Availability**. Secureframe's AI features require OpenAI data sharing authorization. Sprinto's AI Playground and custom agents are plan-dependent. Verify current availability and data processing terms before relying on AI features for compliance evidence. 🤖

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Policy-Compliance-Automation&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Policy-Compliance-Automation&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Policy-Compliance-Automation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Policy-Compliance-Automation&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list valuable, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

> **Made for compliance officers, security engineers, platform teams, and developers evaluating policy-as-code and compliance automation infrastructure.**  
> Let's make policy and compliance automation more open, layered, and honestly scoped. 🚀

---

*Last updated: December 2026 | Curated by [@ishandutta2007](https://github.com/ishandutta2007)*
