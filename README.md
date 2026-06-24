# Microsoft Cloud Security — Architecture Frameworks & Playbooks

A public portfolio of enterprise security frameworks, threat models, implementation playbooks, and operational references for Microsoft 365 and Azure environments.

Built from real-world experience securing Microsoft environments in regulated financial services, insurance, government, and enterprise settings.

All documents are aligned to recognised security frameworks including NIST AI RMF, ISO 42001, ISO 27001, CIS, MITRE ATT&CK, and Microsoft Zero Trust.

---

## Documents

### 1. Microsoft Copilot Security Governance Framework
A structured governance framework covering everything that must happen before, during, and after a Copilot rollout.

**Covers:**
- AI risk overview: data oversharing, prompt injection, shadow AI, plugin risk
- Governance model: roles, responsibilities, AI Governance Board structure
- 6 deployment governance steps from pre-assessment to phased rollout
- Technical controls mapped to Purview, Entra ID, Intune, and Sentinel
- AI security maturity model: 5 levels from Initial to Optimised
- Ongoing operations: review cadence and AI-specific incident response

**Framework alignment:** NIST AI RMF · ISO 42001 · ISO 27001 · GDPR · Cyber Essentials Plus · Microsoft Zero Trust

---

### 2. AI Security Threat Model — Microsoft Copilot
A STRIDE-based threat model mapping the full attack surface of Microsoft Copilot in enterprise M365 environments.

**10 threats fully analysed:**

| ID | Threat | Severity |
|----|--------|----------|
| TM-01 | Prompt Injection via Document or Email | Critical |
| TM-02 | Data Oversharing via Microsoft Graph | Critical |
| TM-03 | Sensitive Data Surfaced in Copilot Response | High |
| TM-04 | Copilot Audit Gap | High |
| TM-05 | Identity Spoofing / Session Hijacking | High |
| TM-06 | Privilege Escalation via Copilot Query | High |
| TM-07 | Shadow AI Bypass | Medium |
| TM-08 | Response Manipulation / Hallucination | Medium |
| TM-09 | Excessive Querying / Insider Reconnaissance | Medium |
| TM-10 | Copilot Plugin Data Exfiltration | High |

Each threat covers: attack vectors, business impact, technical mitigations, detection approach, and residual risk after controls applied. Includes control coverage matrix and residual risk summary.

**Framework alignment:** STRIDE · NIST AI RMF · ISO 27001 · Microsoft Zero Trust

---

### 3. Microsoft 365 Security Hardening Reference
81 controls across the full M365 stack — each with rationale, implementation tool, priority rating, and benchmark alignment.

| Area | Controls |
|------|----------|
| Entra ID & Identity | 15 |
| Microsoft Defender | 14 |
| Microsoft Purview | 12 |
| Microsoft Intune | 12 |
| Microsoft Teams | 10 |
| Exchange Online | 12 |
| Microsoft Sentinel | 8 |

**Priority breakdown:** 26 Critical · 38 High · 17 Medium

**Framework alignment:** CIS M365 Benchmark · NIST SP 800-53 · ISO 27001:2022 · Cyber Essentials Plus · Microsoft Zero Trust

---

### 4. Zero Trust Implementation Playbook — Microsoft Ecosystem
A structured 6-phase implementation guide for Zero Trust across Entra ID, Intune, Defender, Purview, and Zscaler ZIA/ZPA.

| Phase | Title | Pillar | Duration |
|-------|-------|--------|----------|
| 1 | Identity Foundation | Identity | Weeks 1–6 |
| 2 | Device Trust | Devices | Weeks 4–10 |
| 3 | Network Transformation (Zscaler ZTNA) | Network | Weeks 8–16 |
| 4 | Data Classification & Protection | Data | Weeks 12–20 |
| 5 | Application Governance | Applications | Weeks 16–24 |
| 6 | Continuous Monitoring & Maturity | All | Ongoing |

Each phase includes: objective, numbered implementation steps, Microsoft and Zscaler tooling, and success criteria. Also includes Zero Trust maturity model (5 levels) and 8 common implementation pitfalls.

**Framework alignment:** Microsoft Zero Trust Architecture · NIST SP 800-207 · CIS Controls · ISO 27001:2022

---

### 5. M&A Cloud Security Checklist — Microsoft Ecosystem
A full-lifecycle security checklist for M&A programmes — from pre-deal due diligence through to post-integration sign-off.

| Phase | Timing | Focus |
|-------|--------|-------|
| 1 | Pre-Deal Due Diligence | Identity gaps, Azure exposure, data risks, compliance status |
| 2 | Day One | Immediate containment actions at deal close |
| 3 | Early Integration (0–90 days) | Security baseline, identity governance, network controls |
| 4 | Full Integration (90–180 days) | Tenant consolidation, unified controls, FinOps governance |
| 5 | Integration Complete | Sign-off, access review, handover, risk acceptance |

60+ checklist items — each with action, rationale, tool/owner, priority, and completion checkbox. Includes pre-populated M&A security risk register template.

**Framework alignment:** ISO 27001 · CIS Controls · Microsoft Zero Trust · GDPR

---

### 6. Entra ID Hardening Playbook
A deep-dive implementation guide for hardening Microsoft Entra ID — going beyond a control checklist to provide configuration steps, common mistakes, and verification methods for each area.

**8 coverage areas:**
- Multi-Factor Authentication (CA-based MFA, FIDO2, registration policy)
- Conditional Access (12 baseline policies, named locations, report-only governance)
- Privileged Identity Management (role settings, migration from standing access, access reviews)
- Identity Protection (risk policies, Continuous Access Evaluation)
- Identity Governance (access reviews, lifecycle workflows for joiner/mover/leaver)
- Application & OAuth Governance (consent policy, App Governance)
- External & Guest Identity (collaboration settings, cross-tenant access policies)
- Monitoring & Alerting (10 Sentinel alert rules, diagnostic settings)

**Framework alignment:** CIS M365 Benchmark · NIST SP 800-53 · ISO 27001:2022 · Microsoft Zero Trust

---

### 7. Incident Response Playbook — AI & Cloud Security Scenarios
Structured incident response procedures for 10 AI and cloud security scenarios in Microsoft environments.

| ID | Scenario | Severity |
|----|----------|----------|
| IR-01 | Account Compromise / AiTM Phishing | Critical |
| IR-02 | Privileged Account Abuse | Critical |
| IR-03 | Business Email Compromise | Critical |
| IR-04 | Ransomware / Malware | Critical |
| IR-05 | Data Exfiltration via M365 | Critical |
| IR-06 | Copilot Data Oversharing | High |
| IR-07 | Prompt Injection via Copilot | High |
| IR-08 | Insider Threat / Leaver Data Theft | High |
| IR-09 | OAuth App Abuse | High |
| IR-10 | Azure Resource Compromise / Cryptomining | High |

Each playbook covers: detection sources, immediate actions (0–30 min), investigation steps, containment, remediation, and post-incident review. Includes roles and escalation matrix.

**Framework alignment:** NIST SP 800-61 · ISO 27035 · MITRE ATT&CK

---

### 8. Security Architecture Review Framework
A structured methodology for planning, conducting, and reporting a Security Architecture Review in Microsoft cloud environments.

**Covers:**
- 5 review types: baseline, point-in-time, targeted, post-incident, pre-migration
- 5-phase review process with inputs, activities, outputs, and durations
- 8 review areas with objectives, key questions, red flags, tools, and 1–5 maturity scale
- Findings register template with pre-populated examples
- 7-section report structure template
- Remediation roadmap template
- Overall maturity dashboard (fillable scorecard)

**Review areas:** Identity & Access, Azure Security Posture, Data Protection, Endpoint Security, Network/ZTNA, Email & Collaboration, AI Security & Copilot, Security Monitoring & IR

**Framework alignment:** ISO 27001 · CIS Controls · NIST CSF · Microsoft Zero Trust

---

### 9. Cloud Security Posture Assessment Template
A client-facing assessment template for cloud security posture reviews — designed for use in consulting engagements.

**Covers:**
- Scope definition: 11 platform areas, regulatory context (GDPR, FCA, ISO 27001, CE+, PCI DSS)
- 1–5 scoring guide with clear definitions
- 7 assessment areas with scored questions and guidance:
  - Identity (8 questions), Azure (8), Data (7), Endpoint (7), Email (6), Monitoring (6), AI Security (6)
- Overall scorecard with RAG ratings (Red/Amber/Yellow/Green)
- Fillable findings register and 4-phase remediation roadmap
- Client sign-off page

**Framework alignment:** ISO 27001 · CIS · NIST CSF · Cyber Essentials Plus · FCA · GDPR

---

### 10. Microsoft Sentinel Detection Rules Reference
15 production-ready detection rules with KQL queries, trigger logic, false positive guidance, tuning recommendations, and MITRE ATT&CK mapping.

| ID | Rule | Category | Severity |
|----|------|----------|----------|
| DR-01 | Global Admin Role Assignment | Identity | Critical |
| DR-02 | MFA Disabled for User | Identity | Critical |
| DR-03 | Impossible Travel Sign-In | Identity | High |
| DR-04 | Legacy Authentication Success | Identity | High |
| DR-05 | PIM Activation Outside Business Hours | Identity | Medium |
| DR-06 | New OAuth App Consent Grant | Identity | High |
| DR-07 | External Email Forwarding Rule Created | Email | Critical |
| DR-08 | Mass Email Send — Possible BEC | Email | High |
| DR-09 | Sensitivity Label Downgrade | Data | High |
| DR-10 | Mass File Download from SharePoint | Data | High |
| DR-11 | Ransomware File Extension Pattern | Endpoint | Critical |
| DR-12 | LSASS Memory Access — Credential Dump | Endpoint | Critical |
| DR-13 | Azure Resource Deployment Spike | Cloud | High |
| DR-14 | Public Storage Account Created | Cloud | High |
| DR-15 | Copilot High-Volume Query Anomaly | AI Security | Medium |

Each rule includes: KQL query, data source and connector requirements, trigger logic, false positive scenarios, tuning guidance, response actions, and MITRE ATT&CK technique mapping. Also includes rule deployment checklist, alert fatigue prevention guidance, and KQL optimisation tips.

**Framework alignment:** MITRE ATT&CK v14 · NIST SP 800-53 · ISO 27001 · CIS Controls

---

## Why This Portfolio Exists

Organisations have the Microsoft licences. Most don't have the controls fully implemented.

The gap between licensed and configured is where breaches happen — and where governance frameworks, threat models, structured playbooks, and detection rules make a measurable difference.

These documents are built from real-world architecture and implementation experience in regulated environments. They are designed to be practical, defensible, and immediately applicable.

---

## Licence

Published for reference and portfolio purposes.
All rights reserved.

## Author

**Vasyl Ivanovsky**
Cloud & AI Security Architect — London, UK
Specialising in Microsoft ecosystem security, AI governance, and regulated environment deployments.

[LinkedIn](https://www.linkedin.com/in/vasylivanovsky)
