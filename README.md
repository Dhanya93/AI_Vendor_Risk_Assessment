# 🤖 AI Vendor Risk Assessment — SmartHire by OpenMind AI

> A GRC learning and portfolio project simulating a third-party AI vendor risk assessment against a fictional AI-powered hiring platform, evaluated as a High-Risk AI system under the EU AI Act.

---

## 📌 Important — Learner Context

This assessment was created as a **learning and portfolio project** to simulate the evaluation of a third-party AI vendor. It is intended to demonstrate familiarity with AI governance frameworks, risk assessment methodology, and GRC thinking — not to claim expert-level legal or regulatory knowledge.

Risk ratings, findings, and recommendations are based on publicly available guidance from:
- NIST AI RMF (Govern / Map / Measure / Manage)
- ISO 42001:2023 AI Management System Standard
- EU AI Act (2024) — Official published text
- OWASP LLM Top 10 (2025)
- ISO 27001:2022 and GDPR
- Industry best practice guidance from ISACA, IAPP, and AI governance practitioners

> Advanced topics such as contractual indemnification clauses, legal liability provisions, and formal conformity assessment procedures would in practice be handled by legal counsel and senior GRC professionals. This project demonstrates **awareness** of these requirements — not the ability to execute them independently.

---

## 🎯 What This Project Demonstrates

At an entry to junior GRC level, this project shows:

- ✅ Ability to read frameworks and extract relevant requirements
- ✅ Application of EU AI Act risk tier classification to a real scenario
- ✅ Structured risk identification across 10 governance domains
- ✅ Understanding of what gaps matter and why
- ✅ Clear, professional GRC documentation
- ✅ Knowing when to escalate to legal, compliance, or technical specialists

---

## 🗂️ What's Inside

| Sheet | Description |
|---|---|
| **Cover Page** | Vendor details, product summary, overall risk rating, frameworks applied |
| **Assumptions & Scope** | Learner context, assessment quick summary, scope, framework knowledge applied, honest limitations |
| **Vendor Profile** | Organisation background, product description, EU AI Act classification, assessment context |
| **Assessment Questionnaire** | 38 questions across 10 domains — vendor responses, evidence, GRC notes, risk ratings |
| **Risk Scorecard** | Domain-by-domain risk summary with High/Medium/Low counts and overall rating |
| **Conditions of Approval** | 15 conditions (Critical/High/Medium) that must be met before deployment |
| **How to Use** | Methodology guide, answer scale, framework mappings, interview tips |

---

## ⚡ Assessment Quick Summary

**Overall Risk Rating: 🔴 HIGH**
**Recommendation: CONDITIONAL APPROVAL**

### Top 3 Critical Risks
1. Incomplete bias testing — protected characteristics (race, ethnicity, disability) not tested
2. No independent third-party audit conducted for a High-Risk AI system
3. No standardised model card or technical documentation per EU AI Act Art.13

### Required Before Deployment
- Complete bias testing across ALL protected characteristics
- Commission and complete independent third-party AI audit
- Publish standardised model card for SmartHire
- Complete EU AI Act conformity assessment and database registration
- Update contract to include AI-specific liability, audit rights, and model update notifications

---

## 🏢 Assessment Context

| Field | Detail |
|---|---|
| **Vendor** | OpenMind AI Inc. (Fictional) — Series B SaaS startup, ~250 employees |
| **Product** | SmartHire — AI-powered candidate screening and ranking platform |
| **AI Technology** | LLM (CV analysis) + Computer Vision (video interviews) + ML scoring model |
| **Procuring Org** | TechCorp Solutions Ltd (Fictional) — 500-employee SaaS company |
| **EU AI Act Classification** | **HIGH-RISK** — Annex III, Category 4 (Employment & HR decisions) |
| **Overall Finding** | **CONDITIONAL APPROVAL** — Deploy only after resolving Critical and High findings |

---

## 📋 Assessment Domains & Question Coverage

| Domain | Questions | Key Focus Areas |
|---|---|---|
| **AI Governance** | 5 | AI policy, model cards, independent audit, incident response |
| **Bias & Fairness** | 4 | Protected characteristic testing, fairness metrics, ongoing monitoring |
| **Transparency** | 3 | Explainability, candidate disclosure, transparency reporting |
| **Human Oversight** | 3 | Human-in-the-loop design, override capability, HR staff training |
| **Data Privacy & Security** | 5 | Data residency, training data use, retention, ISO 27001, breaches |
| **Model Security** | 4 | Prompt injection testing, data poisoning, model extraction, API security |
| **Regulatory Compliance** | 4 | EU AI Act conformity, database registration, GDPR Art.22, DSR handling |
| **Business Continuity** | 2 | SLA, multi-region deployment, BCP testing |
| **Vendor Stability** | 4 | Financial runway, data portability, ownership changes, sub-processors |
| **Contractual** | 4 | AI liability, audit rights, model update notifications, compliance roadmap |

---

## 🔴 Key Findings

### Critical Issues (Must Resolve Before Deployment)

| # | Domain | Finding |
|---|---|---|
| C-01 | Regulatory | EU AI Act conformity assessment not completed — mandatory for High-Risk AI |
| C-02 | Regulatory | SmartHire not registered in EU AI Act database |
| C-03 | Bias & Fairness | Bias testing incomplete — race, ethnicity, disability, religion not tested |
| C-04 | Contractual | No AI-specific liability, audit rights, or regulatory fine indemnification in contract |
| C-05 | Data Privacy | Candidate data used for model training by default — opt-out not in contract |

### Strengths Identified

| Domain | Strength |
|---|---|
| Data Privacy | ISO 27001 certified + SOC 2 Type II |
| Human Oversight | Human-in-the-loop design — AI scores are advisory only |
| Bias & Fairness | Monthly automated fairness dashboard in place |
| Business Continuity | Multi-region AWS deployment with annual BCP testing |

---

## 📊 Risk Scorecard Summary

| Domain | Rating |
|---|---|
| AI Governance | 🔴 High |
| Bias & Fairness | 🔴 High |
| Transparency | 🟡 Medium |
| Human Oversight | 🟡 Medium |
| Data Privacy & Security | 🟡 Medium |
| Model Security | 🔴 High |
| Regulatory Compliance | 🔴 High |
| Business Continuity | 🟢 Low |
| Vendor Stability | 🟡 Medium |
| Contractual | 🔴 High |
| **Overall** | **🔴 HIGH** |

---

## 🗺️ Frameworks Applied

| Framework | How It Was Applied |
|---|---|
| **EU AI Act** | High-Risk classification (Annex III), Art.9/10/13/14 obligations identified |
| **NIST AI RMF** | Govern, Map, Measure, Manage functions mapped across all domains |
| **ISO 42001:2023** | AI management system requirements for vendor governance |
| **OWASP LLM Top 10** | Prompt injection, data poisoning, sensitive information disclosure |
| **ISO 27001:2022** | Vendor security certification verification |
| **GDPR** | Art.22 automated decision-making, Art.35 DPIA, data subject rights |

---

## ⚠️ Honest Limitations

- This is a simulated assessment — vendor responses are fictional
- Legal topics (indemnification, liability clauses, conformity assessment procedures) are **identified as gaps requiring expert input** — not drafted or negotiated by this assessor
- EU AI Act compliance is evolving — verify against current official text
- Risk ratings reflect learning-level judgement based on public framework guidance
- This project is appropriate for demonstrating GRC learning and framework literacy at entry level

---

## 🛠️ Skills Demonstrated

- Third-party AI vendor risk assessment design
- EU AI Act High-Risk AI classification
- AI bias and fairness evaluation methodology
- Model security gap identification
- AI governance maturity evaluation
- GRC documentation and reporting
- Framework literacy across NIST AI RMF, ISO 42001, EU AI Act, OWASP LLM Top 10

---
## 📁 Files

```
📄 AI_Vendor_Risk_Assessment_v2.xlsx   — Full assessment workbook (7 sheets)
📄 README.md                           — This file
```

---

## 🔄 How This Connects to Other Portfolio Projects

| Project | What It Shows |
|---|---|
| [AI GRC Risk Register](../ai-grc-risk-register) | Risk identification across InfoSec + AI domains |
| [ISO 27001 Gap Analysis](../iso27001-gap-analysis) | Internal ISMS audit and compliance assessment |
| **AI Vendor Risk Assessment** (this project) | Third-party AI risk management and procurement GRC |
| EU AI Act Gap Analysis *(coming soon)* | Regulatory compliance deep-dive |

---

## 📚 References

- [EU AI Act — Official Text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689)
- [NIST AI Risk Management Framework](https://www.nist.gov/system/files/documents/2023/01/26/AI%20RMF%201.0.pdf)
- [ISO 42001:2023](https://www.iso.org/standard/81230.html)
- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [ISO 27001:2022](https://www.iso.org/standard/27001)
- [GDPR — Article 22](https://gdpr-info.eu/art-22-gdpr/)

---

## 👤 Author

**Dhanya Mary Sam**
Cybersecurity Professional | GRC & AI Governance Specialist
Greater Toronto Area, Canada

Certifications: Microsoft SC-200 | CEH v13 | Security+ 
Currently pursuing: ISO 27001 Foundation | CompTIA SecAI+ | ISO 42001 Foundation

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/dhanyamarysam)

---

*This project was created for portfolio and educational purposes. All organisations, products, vendors, and individuals referenced are entirely fictitious.*
