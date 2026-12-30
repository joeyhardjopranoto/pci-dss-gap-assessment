# PCI DSS v4.0.1 Gap Assessment | Cybersecurity Case Study

**Project type:** University cybersecurity portfolio project  
**Role:** Student security assessor  
**Focus:** PCI DSS compliance, risk assessment, payment security and remediation planning  
**Assessment date:** 17 December 2026

## Project Overview

This project documents a **case-study PCI DSS v4.0.1 gap assessment** for *Bluegum Trail Outfitters*, a fictional retailer operating online, telephone, trade-account and in-person payment channels.

I analysed the scenario's payment processes and supporting systems to identify security weaknesses, evaluate PCI DSS applicability, and develop a practical remediation roadmap. The project demonstrates my ability to translate technical findings into prioritised actions that consider business constraints.

> **Scope note:** This is an educational assessment based on supplied case-study evidence, not an authorised audit of a live organisation, a formal PCI DSS certification, or proof of a real-world compromise. Findings and costs are scenario-based.

## Objectives

- Identify where payment-card data is stored, processed or transmitted.
- Define the potential cardholder data environment (CDE) and affected systems.
- Assess selected controls against PCI DSS v4.0.1 requirements.
- Document control gaps with supporting case-study evidence.
- Prioritise security risks and propose achievable remediation actions.
- Consider how reducing payment-data exposure could simplify future compliance scope.

## Assessment Methodology

1. **Payment-flow scoping:** Reviewed website checkout, subscriptions, phone orders, paper back-orders, trade accounts and payment terminals.
2. **Evidence review:** Used scenario exhibits, interviews and walkthrough observations to evaluate control implementation.
3. **Control mapping:** Recorded findings against selected requirements across all 12 PCI DSS requirement groups, using statuses such as *Not in place*, *Partial* and *Unknown*.
4. **Incident indicators:** Assessed an unexplained checkout-page script and customer fraud reports as indicators requiring investigation, without treating them as a confirmed breach.
5. **Remediation planning:** Proposed actions, owners, target dates and indicative costs, with an emphasis on containment and reducing cardholder-data exposure.

## Key Findings

| Security area | Case-study finding | Recommended response |
| --- | --- | --- |
| Payment-page integrity | Unexplained script linked to the checkout process; no script inventory or change detection | Preserve evidence, investigate the script, restrict publishing rights and monitor changes |
| Sensitive authentication data | CVV appeared in paper forms, recorded calls and some emails | Stop retention, secure existing records and move to safer payment collection methods |
| Network segmentation | Office devices, customer Wi-Fi and payment terminals shared a flat network | Separate trust zones and enforce firewall controls |
| Identity and access management | Shared administrative accounts, missing MFA and access retained by former users | Introduce named accounts, MFA, least privilege and access reviews |
| Vulnerability management | Outdated software, exposed administrative services and missing routine scanning | Patch systems, restrict management access and implement vulnerability scanning |
| Monitoring and response | Limited log retention and no documented incident response plan | Improve logging, escalation and incident response procedures |

## Remediation Roadmap

The case-study plan prioritised eight workstreams:

1. Contain and investigate the suspected checkout-page skimmer.
2. Eliminate unnecessary stored payment-card data.
3. Move payment collection toward hosted checkout, payment links and tokenisation.
4. Improve payment-terminal security and inventory controls.
5. Harden website infrastructure, accounts and logging.
6. Segment office, guest and payment networks.
7. Establish security policies, training and third-party oversight.
8. Complete appropriate scanning and compliance documentation.

**Illustrative project estimates:** A$19,600 (excluding GST) against a scenario budget of A$25,000, leaving A$5,400. These are planning assumptions, not vendor quotations; forensic investigation and potential penetration-testing costs were excluded.

The assessment considered **SAQ D for Merchants** as the likely current-state questionnaire for the scenario, while identifying potential scope-reduction options. Final SAQ eligibility and validation obligations would require confirmation with the acquiring bank.

## Skills Demonstrated

- **Security assessment:** Structured evidence review and control-gap documentation.
- **Governance, risk and compliance:** Mapping findings to PCI DSS requirements and prioritising remediation.
- **Network security:** Evaluating segmentation, firewall exposure and trusted/untrusted network boundaries.
- **Identity security:** Assessing MFA, shared credentials and least-privilege access.
- **Incident response:** Recognising suspicious indicators and planning evidence-preserving containment.
- **Security communication:** Presenting findings, responsible owners, budgets and timelines in a stakeholder-friendly format.

## Project Deliverable

- **Gap assessment worksheet:** Scoping, requirement-by-requirement findings, third-party service-provider review, urgent issues and remediation roadmap.

The workbook can be published in this repository as `02_Gap_Assessment_Worksheet_Completed.xlsx` **after checking that sharing the coursework and case-study material is permitted**. The assessment refers to exhibits and data-flow diagrams that are not included in this repository by default.

## Reflection

This project reinforced that PCI DSS scoping extends beyond the payment gateway. Payment-page scripts, call recordings, email, shared storage, administrative access and network design can all affect the security of cardholder data. I also learned to distinguish evidence of a control weakness from proof of an incident, and to balance urgent risk reduction with practical implementation costs.

## Disclaimer

This repository is an educational cybersecurity case study. It is not a Qualified Security Assessor (QSA) report, an Attestation of Compliance, or legal/compliance advice. Consult the official [PCI Security Standards Council](https://www.pcisecuritystandards.org/) publications for authoritative requirements and current guidance.
