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

<table>
  <thead>
    <tr><th>Task ID</th><th>Workstream / task</th><th>Accountable owner role</th><th>Supporting roles</th><th>Planned start</th><th>Target date</th><th>Dependency</th><th>Expected output</th><th>Status</th><th>Actual completion</th></tr>
  </thead>
  <tbody>
    <tr><td>EX-001</td><td>Confirm delivery team availability and role coverage</td><td>Delivery Manager / Project Manager</td><td>Technical Lead</td><td>21-Dec-2026</td><td>21-Dec-2026</td><td>T01–T04 complete</td><td>Team responsibility and availability record</td><td>Completed and approved</td><td>21-Dec-2026</td></tr>
    <tr><td>EX-002</td><td>Conduct internal delivery mobilisation and review approved scope boundaries</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, Customer Network / Service Owner</td><td>21-Dec-2026</td><td>21-Dec-2026</td><td>T03, T04</td><td>Mobilisation notes and scope boundary checklist</td><td>Completed and approved</td><td>21-Dec-2026</td></tr>
    <tr><td>EX-003</td><td>Confirm customer-approved communication and escalation routes</td><td>Delivery Manager / Project Manager</td><td>Customer Network / Service Owner</td><td>21-Dec-2026</td><td>22-Dec-2026</td><td>T01, T04</td><td>Communication and escalation route confirmation</td><td>Completed and approved</td><td>21-Dec-2026</td></tr>
    <tr><td>EX-004</td><td>Set up task, RAID, decision and action tracking</td><td>Delivery Manager / Project Manager</td><td>Technical Lead</td><td>21-Dec-2026</td><td>22-Dec-2026</td><td>EX-001</td><td>Live delivery registers</td><td>Completed and approved</td><td>21-Dec-2026</td></tr>
    <tr><td>EX-005</td><td>Review approved discovery methodology and technical prerequisites</td><td>Technical Lead</td><td>Network Discovery Engineer, Cryptography / PKI SME, Security Analyst</td><td>22-Dec-2026</td><td>23-Dec-2026</td><td>T02, T03, T04</td><td>Methodology review record and prerequisite checklist</td><td>Completed and approved</td><td>22-Dec-2026</td></tr>
    <tr><td>EX-006</td><td>Validate permitted discovery sources and collection methods with customer owners</td><td>Network Discovery Engineer</td><td>Customer Network / Service Owner, Security Analyst</td><td>22-Dec-2026</td><td>24-Dec-2026</td><td>T04, EX-005</td><td>Approved source/method confirmation (no sensitive details in this register)</td><td>Completed and approved</td><td>22-Dec-2026</td></tr>
    <tr><td>EX-007</td><td>Confirm evidence handling, retention and secure transfer process</td><td>Security Analyst</td><td>Delivery Manager / Project Manager, Customer Network / Service Owner</td><td>22-Dec-2026</td><td>24-Dec-2026</td><td>T04</td><td>Evidence handling procedure confirmation</td><td>Completed and approved</td><td>22-Dec-2026</td></tr>
    <tr><td>EX-008</td><td>Prepare discovery data request and collection checklist</td><td>Network Discovery Engineer</td><td>Cryptography / PKI SME, SIEM / Monitoring Engineer</td><td>23-Dec-2026</td><td>28-Dec-2026</td><td>EX-005, EX-006</td><td>Discovery collection checklist</td><td>Completed and approved</td><td>–</td></tr>
    <tr><td>EX-009</td><td>Confirm technical validation workshops and stakeholder availability</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, Customer Network / Service Owner</td><td>23-Dec-2026</td><td>28-Dec-2026</td><td>EX-001, EX-003</td><td>Workshop schedule and invite record</td><td>Completed and approved</td><td>–</td></tr>
    <tr><td>EX-010</td><td>Review available network architecture and approved traffic-flow information</td><td>Network Architect</td><td>Network Discovery Engineer, Customer Network / Service Owner</td><td>28-Dec-2026</td><td>04-Jan-2027</td><td>EX-006, EX-008</td><td>Network-flow review notes in controlled repository</td><td>Pending</td><td></td></tr>
    <tr><td>EX-011</td><td>Review approved cryptographic protocol and service data sources</td><td>Cryptography / PKI SME</td><td>Network Discovery Engineer, Security Analyst</td><td>28-Dec-2026</td><td>06-Jan-2027</td><td>EX-006, EX-008</td><td>Cryptographic source review record</td><td>Pending</td><td></td></tr>
    <tr><td>EX-012</td><td>Review certificate and PKI lifecycle information within approved scope</td><td>Cryptography / PKI SME</td><td>Customer Network / Service Owner, Security Analyst</td><td>04-Jan-2027</td><td>08-Jan-2027</td><td>EX-006, EX-007</td><td>Certificate / PKI review record</td><td>Pending</td><td></td></tr>
    <tr><td>EX-013</td><td>Review approved monitoring and logging coverage relevant to cryptographic activity</td><td>SIEM / Monitoring Engineer</td><td>Security Analyst, Customer Network / Service Owner</td><td>04-Jan-2027</td><td>08-Jan-2027</td><td>EX-006, EX-007</td><td>Monitoring coverage assessment</td><td>Pending</td><td></td></tr>
    <tr><td>EX-014</td><td>Consolidate discovery observations and identify data gaps</td><td>Security Analyst</td><td>Network Discovery Engineer, Cryptography / PKI SME</td><td>07-Jan-2027</td><td>13-Jan-2027</td><td>EX-010 to EX-013</td><td>Consolidated observation and data-gap log</td><td>Pending</td><td></td></tr>
    <tr><td>EX-015</td><td>Validate technical observations with relevant customer service owners</td><td>Technical Lead</td><td>Network Architect, Cryptography / PKI SME, Customer Network / Service Owner</td><td>11-Jan-2027</td><td>15-Jan-2027</td><td>EX-014</td><td>Validation notes and disposition of observations</td><td>Pending</td><td></td></tr>
    <tr><td>EX-016</td><td>Assess cryptographic protocol, algorithm and configuration risks against agreed criteria</td><td>Cryptography / PKI SME</td><td>Security Analyst, Technical Lead</td><td>14-Jan-2027</td><td>22-Jan-2027</td><td>EX-015</td><td>Cryptographic risk assessment records</td><td>Pending</td><td></td></tr>
    <tr><td>EX-017</td><td>Assess certificate, key-management and lifecycle risks within agreed scope</td><td>Cryptography / PKI SME</td><td>Security Analyst, Customer Network / Service Owner</td><td>18-Jan-2027</td><td>27-Jan-2027</td><td>EX-012, EX-015</td><td>PKI and key-management risk records</td><td>Pending</td><td></td></tr>
    <tr><td>EX-018</td><td>Assess network visibility, monitoring and detection gaps</td><td>SIEM / Monitoring Engineer</td><td>Security Analyst, Network Architect</td><td>18-Jan-2027</td><td>27-Jan-2027</td><td>EX-013, EX-015</td><td>Monitoring and detection gap assessment</td><td>Pending</td><td></td></tr>
    <tr><td>EX-019</td><td>Consolidate and deduplicate findings; map each finding to supporting evidence</td><td>Security Analyst</td><td>Technical Lead, relevant SMEs</td><td>25-Jan-2027</td><td>29-Jan-2027</td><td>EX-016 to EX-018</td><td>Draft findings register with controlled evidence references</td><td>Pending</td><td></td></tr>
    <tr><td>EX-020</td><td>Conduct technical challenge and quality review of findings</td><td>Technical Lead</td><td>Cryptography / PKI SME, Network Architect, Security Analyst</td><td>01-Feb-2027</td><td>05-Feb-2027</td><td>EX-019</td><td>Technical review comments and disposition log</td><td>Pending</td><td></td></tr>
    <tr><td>EX-021</td><td>Hold customer findings-validation workshops</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, Customer Network / Service Owner, relevant SMEs</td><td>08-Feb-2027</td><td>12-Feb-2027</td><td>EX-020</td><td>Workshop minutes and customer feedback/action log</td><td>Pending</td><td></td></tr>
    <tr><td>EX-022</td><td>Update findings based on agreed customer feedback</td><td>Security Analyst</td><td>Relevant technical SMEs</td><td>11-Feb-2027</td><td>17-Feb-2027</td><td>EX-021</td><td>Updated findings register and change traceability</td><td>Pending</td><td></td></tr>
    <tr><td>EX-023</td><td>Develop prioritised remediation recommendations</td><td>Technical Lead</td><td>Cryptography / PKI SME, Network Architect, Security Analyst</td><td>15-Feb-2027</td><td>22-Feb-2027</td><td>EX-022</td><td>Prioritised recommendations</td><td>Pending</td><td></td></tr>
    <tr><td>EX-024</td><td>Develop post-quantum cryptography (PQC) readiness considerations and roadmap inputs, where in scope</td><td>Cryptography / PKI SME</td><td>Technical Lead, Customer Network / Service Owner</td><td>18-Feb-2027</td><td>26-Feb-2027</td><td>EX-022</td><td>PQC readiness considerations and roadmap inputs</td><td>Pending</td><td></td></tr>
    <tr><td>EX-025</td><td>Prepare draft assessment report and executive summary</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, Security Analyst, relevant SMEs</td><td>22-Feb-2027</td><td>03-Mar-2027</td><td>EX-023, EX-024</td><td>Draft assessment report</td><td>Pending</td><td></td></tr>
    <tr><td>EX-026</td><td>Complete technical, quality and management review of report</td><td>Technical Lead</td><td>Delivery Manager / Project Manager, SMEs</td><td>04-Mar-2027</td><td>08-Mar-2027</td><td>EX-025</td><td>Review record and approved report changes</td><td>Pending</td><td></td></tr>
    <tr><td>EX-027</td><td>Present final findings, risks and recommendations to customer stakeholders</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, Customer Network / Service Owner</td><td>09-Mar-2027</td><td>11-Mar-2027</td><td>EX-026</td><td>Final readout and decision/action record</td><td>Pending</td><td></td></tr>
    <tr><td>EX-028</td><td>Obtain formal deliverable acceptance and record outstanding actions</td><td>Delivery Manager / Project Manager</td><td>Customer Network / Service Owner, Technical Lead</td><td>11-Mar-2027</td><td>14-Mar-2027</td><td>EX-027</td><td>Acceptance record and residual action list</td><td>Pending</td><td></td></tr>
    <tr><td>EX-029</td><td>Prepare operational handover pack and knowledge-transfer sessions</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, relevant SMEs, Customer Network / Service Owner</td><td>15-Mar-2027</td><td>26-Mar-2027</td><td>EX-028</td><td>Handover pack and knowledge-transfer record</td><td>Pending</td><td></td></tr>
    <tr><td>EX-030</td><td>Track hypercare queries, defects and agreed follow-up actions</td><td>Delivery Manager / Project Manager</td><td>Technical Lead, relevant SMEs</td><td>15-Mar-2027</td><td>02-Apr-2027</td><td>EX-028</td><td>Hypercare issue and action log</td><td>Pending</td><td></td></tr>
    <tr><td>EX-031</td><td>Confirm closure criteria, residual ownership and project closure</td><td>Delivery Manager / Project Manager</td><td>Customer Network / Service Owner, Technical Lead</td><td>03-Apr-2027</td><td>04-Apr-2027</td><td>EX-029, EX-030</td><td>Closure report and residual ownership confirmation</td><td>Pending</td><td></td></tr>
  </tbody>
</table>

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
