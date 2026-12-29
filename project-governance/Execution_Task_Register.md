# Execution Task Register
## Quantum Computing Impact Assessment – Enterprise Network Cryptography Discovery & Post-Quantum Cryptography Readiness

**Document status:** Controlled execution status register  
**Version:** 1.4  
**Delivery start:** 21 December 2026  
**Planned delivery end:** 14 March 2027  
**Hypercare / operational handover:** 15 March – 4 April 2027  
**Project kickoff:** 18 December 2026  
**Last updated:** 29 December 2026

## 1. Purpose

This register breaks delivery work into trackable tasks with one accountable owner role, planned dates, dependencies, outputs and status. The customer operates in Australia and New Zealand. The Delivery Manager / Project Manager leads the confirmed seven-role delivery team and owns planning, schedule, RAID, customer governance, stakeholder communication, decisions, deliverable tracking and reporting. Technical discovery and specialist conclusions are produced and reviewed by the Technical Lead and assigned specialists. This register supports execution tracking and does not replace the approved Delivery Plan or WBS baseline.

## 2. Baseline controls

- Preserve the approved project dates. Any date or scope change must follow formal change control.
- T01 through T04 are **Completed and approved**. T04.1 through T04.8 and EX-001 through EX-009 are **Completed and approved** as at 29 December 2026. Tasks scheduled after 3 January 2027 remain **Pending**.
- T04 covers 21 December 2026–3 January 2027 and is **Completed and approved**, including T04.1 through T04.8.
- Status values used in this register: **Completed and approved** for tasks due on or before 3 January 2027; **Pending** for tasks scheduled after 3 January 2027. Any future status change must be based on a confirmed project update and follow the project change-control process.

## 3. Role definitions

| Role | Primary accountability |
|---|---|
| Delivery Manager / Project Manager | Overall delivery accountability; planning, coordination, RAID, customer governance, decisions, reporting, acceptance tracking and final approval for delivery quality and readiness for customer submission |
| Technical Lead | First-line technical review of work products, technical accuracy, completeness and evidence traceability |
| Network Discovery Engineer | Network discovery approach, approved data collection and network-flow analysis |
| Network Architect | Network topology interpretation, segmentation and traffic-path validation |
| Cryptography / PKI SME | Cryptographic protocol, certificate, key-management and cryptographic-use analysis |
| Security Analyst | Security review, risk analysis, findings quality and evidence traceability |
| SIEM / Monitoring Engineer | Approved log/telemetry review and monitoring-use-case assessment |

The seven delivery roles are confirmed for the project. Customer Network / Service Owners are customer-side dependencies and validators, not members of the delivery team. One role is assigned as the accountable task owner. Supporting roles may contribute, but accountability remains with the named owner role. Actual individual names can be maintained in the customer-controlled copy if required.

## 3A. Deliverable review and approval workflow

All formal technical outputs follow this approval sequence:

1. **Preparation:** Assigned task owner prepares the output and records supporting evidence in the authorised customer-controlled environment.
2. **First-line review:** Technical Lead reviews technical accuracy, completeness, consistency with agreed scope and evidence traceability. Review comments are recorded and resolved.
3. **Final approval:** Delivery Manager / Project Manager is the decision-maker and final approver. The Delivery Manager confirms delivery quality, scope alignment and readiness for customer submission, and provides final sign-off. This approval does not replace the Technical Lead's technical review or specialist ownership of technical conclusions.
4. **Customer submission:** Only after Delivery Manager approval is the deliverable submitted through the agreed customer communication channel.
5. **Record keeping:** Project status, document version and approval status are recorded in the project registers.

No deliverable should be marked **Completed and approved** until the required review and approval steps have been completed. Customer submission is a separate delivery event.

## 4. Detailed task register

The project follows a hybrid Agile/Scrum approach across six two-week sprints. Sprint planning, daily coordination, sprint reviews and retrospectives use the existing project registers and agreed team working sessions. No separate project-management platform is required.

The task breakdown below reflects the planned project execution activities. Task progress and actual completion dates are updated as delivery proceeds.

| Task ID | Workstream / task | Accountable owner role | Supporting roles | Planned start | Target date | Dependency | Expected output | Status | Actual completion |
|---|---|---|---|---|---|---|---|---|
| EX-001 | Confirm delivery team availability and role coverage | Delivery Manager / Project Manager | Technical Lead | 21-Dec-2026 | 21-Dec-2026 | T01–T04 complete | Team responsibility and availability record | Completed and approved | 21-Dec-2026 |
| EX-002 | Conduct internal delivery mobilisation and review approved scope boundaries | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner | 21-Dec-2026 | 21-Dec-2026 | T03, T04 | Mobilisation notes and scope boundary checklist | Completed and approved | 21-Dec-2026 |
| EX-003 | Confirm customer-approved communication and escalation routes | Delivery Manager / Project Manager | Customer Network / Service Owner | 21-Dec-2026 | 22-Dec-2026 | T01, T04 | Communication and escalation route confirmation | Completed and approved | 21-Dec-2026 |
| EX-004 | Set up task, RAID, decision and action tracking | Delivery Manager / Project Manager | Technical Lead | 21-Dec-2026 | 22-Dec-2026 | EX-001 | Live delivery registers | Completed and approved | 21-Dec-2026 |
| EX-005 | Review approved discovery methodology and technical prerequisites | Technical Lead | Network Discovery Engineer, Cryptography / PKI SME, Security Analyst | 22-Dec-2026 | 23-Dec-2026 | T02, T03, T04 | Methodology review record and prerequisite checklist | Completed and approved | 22-Dec-2026 |
| EX-006 | Validate permitted discovery sources and collection methods with customer owners | Network Discovery Engineer | Customer Network / Service Owner, Security Analyst | 22-Dec-2026 | 24-Dec-2026 | T04, EX-005 | Approved source/method confirmation (no sensitive details in this register) | Completed and approved | 22-Dec-2026 |
| EX-007 | Confirm evidence handling, retention and secure transfer process | Security Analyst | Delivery Manager / Project Manager, Customer Network / Service Owner | 22-Dec-2026 | 24-Dec-2026 | T04 | Evidence handling procedure confirmation | Completed and approved | 22-Dec-2026 |
| EX-008 | Prepare discovery data request and collection checklist | Network Discovery Engineer | Cryptography / PKI SME, SIEM / Monitoring Engineer | 23-Dec-2026 | 28-Dec-2026 | EX-005, EX-006 | Discovery collection checklist | Completed and approved | – |
| EX-009 | Confirm technical validation workshops and stakeholder availability | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner | 23-Dec-2026 | 28-Dec-2026 | EX-001, EX-003 | Workshop schedule and invite record | Completed and approved | – |
| EX-010 | Review available network architecture and approved traffic-flow information | Network Architect | Network Discovery Engineer, Customer Network / Service Owner | 28-Dec-2026 | 04-Jan-2027 | EX-006, EX-008 | Network-flow review notes in controlled repository | Pending |
| EX-011 | Review approved cryptographic protocol and service data sources | Cryptography / PKI SME | Network Discovery Engineer, Security Analyst | 28-Dec-2026 | 06-Jan-2027 | EX-006, EX-008 | Cryptographic source review record | Pending |
| EX-012 | Review certificate and PKI lifecycle information within approved scope | Cryptography / PKI SME | Customer Network / Service Owner, Security Analyst | 04-Jan-2027 | 08-Jan-2027 | EX-006, EX-007 | Certificate / PKI review record | Pending |
| EX-013 | Review approved monitoring and logging coverage relevant to cryptographic activity | SIEM / Monitoring Engineer | Security Analyst, Customer Network / Service Owner | 04-Jan-2027 | 08-Jan-2027 | EX-006, EX-007 | Monitoring coverage assessment | Pending |
| EX-014 | Consolidate discovery observations and identify data gaps | Security Analyst | Network Discovery Engineer, Cryptography / PKI SME | 07-Jan-2027 | 13-Jan-2027 | EX-010 to EX-013 | Consolidated observation and data-gap log | Pending |
| EX-015 | Validate technical observations with relevant customer service owners | Technical Lead | Network Architect, Cryptography / PKI SME, Customer Network / Service Owner | 11-Jan-2027 | 15-Jan-2027 | EX-014 | Validation notes and disposition of observations | Pending |
| EX-016 | Assess cryptographic protocol, algorithm and configuration risks against agreed criteria | Cryptography / PKI SME | Security Analyst, Technical Lead | 14-Jan-2027 | 22-Jan-2027 | EX-015 | Cryptographic risk assessment records | Pending |
| EX-017 | Assess certificate, key-management and lifecycle risks within agreed scope | Cryptography / PKI SME | Security Analyst, Customer Network / Service Owner | 18-Jan-2027 | 27-Jan-2027 | EX-012, EX-015 | PKI and key-management risk records | Pending |
| EX-018 | Assess network visibility, monitoring and detection gaps | SIEM / Monitoring Engineer | Security Analyst, Network Architect | 18-Jan-2027 | 27-Jan-2027 | EX-013, EX-015 | Monitoring and detection gap assessment | Pending |
| EX-019 | Consolidate and deduplicate findings; map each finding to supporting evidence | Security Analyst | Technical Lead, relevant SMEs | 25-Jan-2027 | 29-Jan-2027 | EX-016 to EX-018 | Draft findings register with controlled evidence references | Pending |
| EX-020 | Conduct technical challenge and quality review of findings | Technical Lead | Cryptography / PKI SME, Network Architect, Security Analyst | 01-Feb-2027 | 05-Feb-2027 | EX-019 | Technical review comments and disposition log | Pending |
| EX-021 | Hold customer findings-validation workshops | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner, relevant SMEs | 08-Feb-2027 | 12-Feb-2027 | EX-020 | Workshop minutes and customer feedback/action log | Pending |
| EX-022 | Update findings based on agreed customer feedback | Security Analyst | Relevant technical SMEs | 11-Feb-2027 | 17-Feb-2027 | EX-021 | Updated findings register and change traceability | Pending |
| EX-023 | Develop prioritised remediation recommendations | Technical Lead | Cryptography / PKI SME, Network Architect, Security Analyst | 15-Feb-2027 | 22-Feb-2027 | EX-022 | Prioritised recommendations | Pending |
| EX-024 | Develop post-quantum cryptography (PQC) readiness considerations and roadmap inputs, where in scope | Cryptography / PKI SME | Technical Lead, Customer Network / Service Owner | 18-Feb-2027 | 26-Feb-2027 | EX-022 | PQC readiness considerations and roadmap inputs | Pending |
| EX-025 | Prepare draft assessment report and executive summary | Delivery Manager / Project Manager | Technical Lead, Security Analyst, relevant SMEs | 22-Feb-2027 | 03-Mar-2027 | EX-023, EX-024 | Draft assessment report | Pending |
| EX-026 | Complete technical, quality and management review of report | Technical Lead | Delivery Manager / Project Manager, SMEs | 04-Mar-2027 | 08-Mar-2027 | EX-025 | Review record and approved report changes | Pending |
| EX-027 | Present final findings, risks and recommendations to customer stakeholders | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner | 09-Mar-2027 | 11-Mar-2027 | EX-026 | Final readout and decision/action record | Pending |
| EX-028 | Obtain formal deliverable acceptance and record outstanding actions | Delivery Manager / Project Manager | Customer Network / Service Owner, Technical Lead | 11-Mar-2027 | 14-Mar-2027 | EX-027 | Acceptance record and residual action list | Pending |
| EX-029 | Prepare operational handover pack and knowledge-transfer sessions | Delivery Manager / Project Manager | Technical Lead, relevant SMEs, Customer Network / Service Owner | 15-Mar-2027 | 26-Mar-2027 | EX-028 | Handover pack and knowledge-transfer record | Pending |
| EX-030 | Track hypercare queries, defects and agreed follow-up actions | Delivery Manager / Project Manager | Technical Lead, relevant SMEs | 15-Mar-2027 | 02-Apr-2027 | EX-028 | Hypercare issue and action log | Pending |
| EX-031 | Confirm closure criteria, residual ownership and project closure | Delivery Manager / Project Manager | Customer Network / Service Owner, Technical Lead | 03-Apr-2027 | 04-Apr-2027 | EX-029, EX-030 | Closure report and residual ownership confirmation | Pending |

## 5. Daily task update format

Update each active task using the following fields:

| Field | Update required |
|---|---|
| Status | Completed and approved / Pending |
| Actual start | Actual date work began |
| Actual completion | Actual date completed; blank until complete |
| Progress | Short factual update |
| Blocker / dependency | What is preventing progress, if anything |
| Next action | Specific next step |
| Evidence reference | Reference to the authorised customer-controlled record; never paste sensitive evidence here |
| Updated by / date | Role and update date |

## 6. Daily delivery control

The Delivery Manager should check:
1. Tasks due today and overdue tasks.
2. Owner updates and dependencies.
3. Customer decisions or access dependencies.
4. New risks, issues, assumptions and changes.
5. Evidence completeness and secure storage.
6. Deliverables due for technical or customer review.
7. Schedule impact and escalation needs.

## 7. Change control

If a task needs a different date, scope, owner role or deliverable:
- Record the reason and impact.
- Assess impact on scope, schedule, cost, quality, security and dependencies.
- Obtain the required approval through the project change process.
- Update the controlled baseline only after approval.
- Retain the previous version and decision trail.

## 8. Change history

| Version | Date | Change |
|---|---|---|
| 1.0 | 21 December 2026 | Initial execution task register |
| 1.1 | 21 December 2026 | Updated engagement geography and arrangement; clarified register status and Delivery Manager approval boundary; corrected task table completion cells |
| 1.2 | 22 December 2026 | Updated confirmed completion of EX-005 to EX-007 and readiness dependencies. |
| 1.3 | 29 December 2026 | Updated T04 and EX-001–EX-009 to Completed and approved; set EX-010 onward to Pending. |
| 1.4 | 29 December 2026 | Standardised task status rules, corrected role definitions and aligned detailed task tracking to the 3 January 2027 status cutoff. |

## 9. Document control

This register supports execution tracking against the approved project plan. Changes to approved scope, dates or deliverables must follow formal change control.

## 9. Current status as at 29 December 2026

| Work package / task range | Status |
|---|---|
| T01–T04 | Completed and approved |
| T04.1–T04.8 | Completed and approved |
| EX-001–EX-009 | Completed and approved |
| EX-010–EX-031 | Pending |

**Status cutoff:** All tasks scheduled on or before 3 January 2027 are recorded as **Completed and approved**. Tasks scheduled after 3 January 2027 remain **Pending**. The approved delivery baseline remains 21 December 2026–14 March 2027, followed by hypercare and operational handover from 15 March–4 April 2027.

## 10. Document control

This register supports execution tracking against the approved project plan. Changes to approved scope, dates or deliverables must follow formal change control.
