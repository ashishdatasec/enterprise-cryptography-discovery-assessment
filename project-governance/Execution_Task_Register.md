# Execution Task Register
## Quantum Computing Impact Assessment – Enterprise Network Cryptography Discovery & Post-Quantum Cryptography Readiness

**Document status:** Working Register – Live Tracker  
**Version:** 1.2  
**Delivery start:** 21 December 2026  
**Planned delivery end:** 14 March 2027  
**Hypercare / operational handover:** 15 March – 4 April 2027  
**Project kickoff:** 18 December 2026  
**Last updated:** 22 December 2026

## 1. Purpose

This register breaks delivery work into trackable tasks with one accountable owner role, planned dates, dependencies, outputs and status. The customer operates in Australia and New Zealand. I am directly engaged by the customer as an independent consultant. The Delivery Manager / Project Manager leads the confirmed seven-role delivery team and owns planning, schedule, RAID, customer governance, stakeholder communication, decisions, deliverable tracking and reporting. Technical discovery and specialist conclusions are produced and reviewed by the Technical Lead and assigned specialists. This register supports day-to-day execution tracking and does not replace the approved Delivery Plan or WBS baseline.

## 2. Baseline controls

- Preserve the approved project dates. Any date or scope change must follow formal change control.
- T01, T02 and T03 remain completed; T04 remains **IN PROGRESS**. T04.1 was completed on 21 December and T04.2 on 22 December 2026. EX-001 to EX-004 were completed on 21 December; EX-005 to EX-007 were completed on 22 December.
- T04 covers 21 December 2026–3 January 2027. T04.1 and T04.2 are complete. Required approval areas and operational prerequisites are confirmed in the Dependency Register; this confirms readiness inputs, not automatic closure of each T04 sub-task. T04 remains open until T04.8 final readiness consolidation and exit decision are recorded.
- Status values: Not Started, In Progress, Blocked, In Review, Completed, Deferred (approved change only).

## 3. Role definitions

| Role | Primary accountability |
|---|---|
| Delivery Manager / Project Manager | Overall delivery accountability, planning, coordination, RAID, customer governance, decisions, reporting, acceptance tracking and final approval for delivery quality and readiness for customer submission |
| Network Discovery Engineer | Network discovery approach, approved data collection and network-flow analysis |
| Network Architect | Network topology interpretation, segmentation and traffic-path validation |
| Cryptography / PKI SME | Cryptographic protocol, certificate, key-management and cryptographic-use analysis |
| Security Analyst | Security review, risk analysis, findings quality and evidence traceability |
| SIEM / Monitoring Engineer | Approved log/telemetry review and monitoring-use-case assessment |

| Technical Lead | First-line technical review of work products, technical accuracy, completeness and evidence traceability |


The seven delivery roles are confirmed for the project. Customer Network / Service Owners are customer-side dependencies and validators, not members of the delivery team. One role is assigned as the accountable task owner. Supporting roles may contribute, but accountability remains with the named owner role. Actual individual names can be maintained in the customer-controlled copy if required.


## 3A. Deliverable review and approval workflow

All formal technical outputs follow this approval sequence:

1. **Preparation:** Assigned task owner prepares the output and records supporting evidence in the authorised customer-controlled environment.
2. **First-line review:** Technical Lead reviews technical accuracy, completeness, consistency with agreed scope and evidence traceability. Review comments are recorded and resolved.
3. **Final approval:** Delivery Manager / Project Manager is the decision-maker and final approver. The Delivery Manager confirms delivery quality, scope alignment and readiness for customer submission, and provides final sign-off. This approval does not replace the Technical Lead's technical review or specialist ownership of technical conclusions.
4. **Customer submission:** Only after Delivery Manager approval is the deliverable submitted through the agreed customer communication channel.
5. **Record keeping:** Project status, document version and approval status are recorded in the project registers.

No deliverable should be marked **Approved for Customer Submission** until the Delivery Manager / Project Manager has given final approval.

## 4. Detailed task register

The project follows a hybrid Agile/Scrum approach across six two-week sprints. Sprint planning, daily coordination, sprint reviews and retrospectives use the existing project registers and agreed team working sessions. No separate project-management platform is required.

The task breakdown below reflects the planned project execution activities. Task progress and actual completion dates are updated as delivery proceeds.

| Task ID | Workstream / task | Accountable owner role | Supporting roles | Planned start | Target date | Dependency | Expected output | Status | Actual completion |
|---|---|---|---|---|---|---|---|---|
| EX-001 | Confirm delivery team availability and role coverage | Delivery Manager / Project Manager | Technical Lead | 21-Dec-2026 | 21-Dec-2026 | T01–T04 complete | Team responsibility and availability record | Completed | 21-Dec-2026 |
| EX-002 | Conduct internal delivery mobilisation and review approved scope boundaries | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner | 21-Dec-2026 | 21-Dec-2026 | T03, T04 | Mobilisation notes and scope boundary checklist | Completed | 21-Dec-2026 |
| EX-003 | Confirm customer-approved communication and escalation routes | Delivery Manager / Project Manager | Customer Network / Service Owner | 21-Dec-2026 | 22-Dec-2026 | T01, T04 | Communication and escalation route confirmation | Completed | 21-Dec-2026 |
| EX-004 | Set up task, RAID, decision and action tracking | Delivery Manager / Project Manager | Technical Lead | 21-Dec-2026 | 22-Dec-2026 | EX-001 | Live delivery registers | Completed | 21-Dec-2026 |
| EX-005 | Review approved discovery methodology and technical prerequisites | Technical Lead | Network Discovery Engineer, Cryptography / PKI SME, Security Analyst | 22-Dec-2026 | 23-Dec-2026 | T02, T03, T04 | Methodology review record and prerequisite checklist | Completed – 22-Dec-2026 (Delivery Manager confirmed) | 22-Dec-2026 |
| EX-006 | Validate permitted discovery sources and collection methods with customer owners | Network Discovery Engineer | Customer Network / Service Owner, Security Analyst | 22-Dec-2026 | 24-Dec-2026 | T04, EX-005 | Approved source/method confirmation (no sensitive details in this register) | Completed – 22-Dec-2026 (Delivery Manager confirmed) | 22-Dec-2026 |
| EX-007 | Confirm evidence handling, retention and secure transfer process | Security Analyst | Delivery Manager / Project Manager, Customer Network / Service Owner | 22-Dec-2026 | 24-Dec-2026 | T04 | Evidence handling procedure confirmation | Completed – 22-Dec-2026 (Delivery Manager confirmed completed and approved) | 22-Dec-2026 |
| EX-008 | Prepare discovery data request and collection checklist | Network Discovery Engineer | Cryptography / PKI SME, SIEM / Monitoring Engineer | 23-Dec-2026 | 28-Dec-2026 | EX-005, EX-006 | Discovery collection checklist | Not Started | – |
| EX-009 | Confirm technical validation workshops and stakeholder availability | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner | 23-Dec-2026 | 28-Dec-2026 | EX-001, EX-003 | Workshop schedule and invite record | Not Started | – |
| EX-010 | Review available network architecture and approved traffic-flow information | Network Architect | Network Discovery Engineer, Customer Network / Service Owner | 28-Dec-2026 | 04-Jan-2027 | EX-006, EX-008 | Network-flow review notes in controlled repository | Not Started |
| EX-011 | Review approved cryptographic protocol and service data sources | Cryptography / PKI SME | Network Discovery Engineer, Security Analyst | 28-Dec-2026 | 06-Jan-2027 | EX-006, EX-008 | Cryptographic source review record | Not Started |
| EX-012 | Review certificate and PKI lifecycle information within approved scope | Cryptography / PKI SME | Customer Network / Service Owner, Security Analyst | 04-Jan-2027 | 08-Jan-2027 | EX-006, EX-007 | Certificate / PKI review record | Not Started |
| EX-013 | Review approved monitoring and logging coverage relevant to cryptographic activity | SIEM / Monitoring Engineer | Security Analyst, Customer Network / Service Owner | 04-Jan-2027 | 08-Jan-2027 | EX-006, EX-007 | Monitoring coverage assessment | Not Started |
| EX-014 | Consolidate discovery observations and identify data gaps | Security Analyst | Network Discovery Engineer, Cryptography / PKI SME | 07-Jan-2027 | 13-Jan-2027 | EX-010 to EX-013 | Consolidated observation and data-gap log | Not Started |
| EX-015 | Validate technical observations with relevant customer service owners | Technical Lead | Network Architect, Cryptography / PKI SME, Customer Network / Service Owner | 11-Jan-2027 | 15-Jan-2027 | EX-014 | Validation notes and disposition of observations | Not Started |
| EX-016 | Assess cryptographic protocol, algorithm and configuration risks against agreed criteria | Cryptography / PKI SME | Security Analyst, Technical Lead | 14-Jan-2027 | 22-Jan-2027 | EX-015 | Cryptographic risk assessment records | Not Started |
| EX-017 | Assess certificate, key-management and lifecycle risks within agreed scope | Cryptography / PKI SME | Security Analyst, Customer Network / Service Owner | 18-Jan-2027 | 27-Jan-2027 | EX-012, EX-015 | PKI and key-management risk records | Not Started |
| EX-018 | Assess network visibility, monitoring and detection gaps | SIEM / Monitoring Engineer | Security Analyst, Network Architect | 18-Jan-2027 | 27-Jan-2027 | EX-013, EX-015 | Monitoring and detection gap assessment | Not Started |
| EX-019 | Consolidate and deduplicate findings; map each finding to supporting evidence | Security Analyst | Technical Lead, relevant SMEs | 25-Jan-2027 | 29-Jan-2027 | EX-016 to EX-018 | Draft findings register with controlled evidence references | Not Started |
| EX-020 | Conduct technical challenge and quality review of findings | Technical Lead | Cryptography / PKI SME, Network Architect, Security Analyst | 01-Feb-2027 | 05-Feb-2027 | EX-019 | Technical review comments and disposition log | Not Started |
| EX-021 | Hold customer findings-validation workshops | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner, relevant SMEs | 08-Feb-2027 | 12-Feb-2027 | EX-020 | Workshop minutes and customer feedback/action log | Not Started |
| EX-022 | Update findings based on agreed customer feedback | Security Analyst | Relevant technical SMEs | 11-Feb-2027 | 17-Feb-2027 | EX-021 | Updated findings register and change traceability | Not Started |
| EX-023 | Develop prioritised remediation recommendations | Technical Lead | Cryptography / PKI SME, Network Architect, Security Analyst | 15-Feb-2027 | 22-Feb-2027 | EX-022 | Prioritised recommendations | Not Started |
| EX-024 | Develop post-quantum cryptography (PQC) readiness considerations and roadmap inputs, where in scope | Cryptography / PKI SME | Technical Lead, Customer Network / Service Owner | 18-Feb-2027 | 26-Feb-2027 | EX-022 | PQC readiness considerations and roadmap inputs | Not Started |
| EX-025 | Prepare draft assessment report and executive summary | Delivery Manager / Project Manager | Technical Lead, Security Analyst, relevant SMEs | 22-Feb-2027 | 03-Mar-2027 | EX-023, EX-024 | Draft assessment report | Not Started |
| EX-026 | Complete technical, quality and management review of report | Technical Lead | Delivery Manager / Project Manager, SMEs | 04-Mar-2027 | 08-Mar-2027 | EX-025 | Review record and approved report changes | Not Started |
| EX-027 | Present final findings, risks and recommendations to customer stakeholders | Delivery Manager / Project Manager | Technical Lead, Customer Network / Service Owner | 09-Mar-2027 | 11-Mar-2027 | EX-026 | Final readout and decision/action record | Not Started |
| EX-028 | Obtain formal deliverable acceptance and record outstanding actions | Delivery Manager / Project Manager | Customer Network / Service Owner, Technical Lead | 11-Mar-2027 | 14-Mar-2027 | EX-027 | Acceptance record and residual action list | Not Started |
| EX-029 | Prepare operational handover pack and knowledge-transfer sessions | Delivery Manager / Project Manager | Technical Lead, relevant SMEs, Customer Network / Service Owner | 15-Mar-2027 | 26-Mar-2027 | EX-028 | Handover pack and knowledge-transfer record | Not Started |
| EX-030 | Track hypercare queries, defects and agreed follow-up actions | Delivery Manager / Project Manager | Technical Lead, relevant SMEs | 15-Mar-2027 | 02-Apr-2027 | EX-028 | Hypercare issue and action log | Not Started |
| EX-031 | Confirm closure criteria, residual ownership and project closure | Delivery Manager / Project Manager | Customer Network / Service Owner, Technical Lead | 03-Apr-2027 | 04-Apr-2027 | EX-029, EX-030 | Closure report and residual ownership confirmation | Not Started |

## 5. Daily task update format

Update each active task using the following fields:

| Field | Update required |
|---|---|
| Status | Not Started / In Progress / Blocked / In Review / Completed |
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
| 1.2 | 22 December 2026 | Updated confirmed completion of EX-005 to EX-007 and readiness dependencies; retained T04 open pending final exit decision |

## 9. Document control

This register supports execution tracking against the approved project plan. Changes to approved scope, dates or deliverables must follow formal change control.

## Status reconciliation – 29 December 2026

This section supersedes earlier status snapshots in this document where they differ. The approved project baseline dates remain unchanged.

- **T01 – Kick-off and project governance:** COMPLETED.
- **T02 – Business requirements and BRD:** COMPLETED – APPROVED.
- **T03 – Scope definition and sign-off:** COMPLETED – SIGNED.
- **T04 – Network, asset, access, privacy, monitoring and change readiness:** COMPLETED – APPROVED. T04.1 through T04.8 are confirmed complete. The T04 readiness work package is closed; it is no longer pending a final readiness decision.
- **Execution tasks:** All work planned through 3 January 2027 was confirmed complete by 29 December 2026, except the explicitly pending items below.
- **EX-010:** PENDING; planned date 4 January 2027.
- **EX-011:** PENDING; planned date 6 January 2027.
- No completion dates are assigned here to individual T04 subtasks or EX tasks unless separately recorded in the authoritative task evidence. Do not infer or backdate them.
- The approved delivery period remains 21 December 2026–14 March 2027, followed by hypercare and operational handover from 15 March–4 April 2027. Do not change baseline dates.
- Customer approval evidence and restricted operational details remain in the customer-controlled environment and must not be copied into this public repository.

**Status authority:** Project Manager confirmation as at 29 December 2026. Detailed task-level status and planned dates remain controlled in the execution task register and delivery schedule.


## Status reconciliation – 29 December 2026

This section supersedes earlier status snapshots in this document where they differ. The approved project baseline dates remain unchanged.

- **T01 – Kick-off and project governance:** COMPLETED.
- **T02 – Business requirements and BRD:** COMPLETED – APPROVED.
- **T03 – Scope definition and sign-off:** COMPLETED – SIGNED.
- **T04 – Network, asset, access, privacy, monitoring and change readiness:** COMPLETED – APPROVED. T04.1 through T04.8 are confirmed complete. The T04 readiness work package is closed; it is no longer pending a final readiness decision.
- **Execution tasks:** All work planned through 3 January 2027 was confirmed complete by 29 December 2026, except the explicitly pending items below.
- **EX-010:** PENDING; planned date 4 January 2027.
- **EX-011:** PENDING; planned date 6 January 2027.
- Do not infer or backdate individual task completion dates. Use only separately recorded authoritative evidence for task-level dates.
- The approved delivery period remains 21 December 2026–14 March 2027, followed by hypercare and operational handover from 15 March–4 April 2027.
- Customer approval evidence and restricted operational details remain in the customer-controlled environment and must not be copied into this public repository.

**Status authority:** Project Manager confirmation as at 29 December 2026.
