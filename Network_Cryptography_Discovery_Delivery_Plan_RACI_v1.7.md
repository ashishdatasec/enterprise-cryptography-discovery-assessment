**DELIVERY PLAN  
& RACI MATRIX**

Version 1.7 | 29 December 2026 \| Estimated delivery: 21 December
2026–14 March 2027 \| Hypercare: 15 March–4 April 2027

*Document status: Controlled delivery plan and RACI baseline, updated 29 December 2026. Pre-sales and business analysis: 7–17 December 2026 (completed). Customer kickoff: 18 December 2026 (held). T01–T04 and T04.1–T04.8: Completed and approved. T05–T06: Completed (completed earlier than their planned window; individual actual completion dates not separately recorded). EX-001–EX-009: Completed and approved. All tasks and deliverables scheduled through 3 January 2027 are recorded as Completed and approved. Other tasks scheduled after 3 January 2027 remain Pending unless separately confirmed complete. Project Delivery Day 1: 21 December 2026. Baseline dates remain unchanged; any change requires formal change control.*

**Customer geography and delivery arrangement:** The customer is a financial services organisation with operations in Australia and New Zealand. The discovery scope covers approved environments in both countries. The Delivery Manager / Project Manager leads and coordinates the confirmed seven-role delivery team.

# 1. Project Delivery Baseline

| **Item**           | **Baseline**                                                                                                                                                                                                                                               |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Project            | Network Cryptography Discovery and Assessment                                                                                                                                                                                                              |
| Customer           | Financial Services Customer                                                                                                                                                                                                                                |
| Start / completion | Pre-sales and business analysis: 7–17 December 2026; customer kickoff: 18 December 2026; 12-week Project Delivery: 21 December 2026–14 March 2027; 3-week Hypercare and Operational Handover: 15 March–4 April 2027. Total estimated engagement: 15 weeks. |
| Duration           | 12 calendar weeks of project delivery + 3 calendar weeks of Post-Delivery Hypercare and Operational Handover = 15 weeks total.                                                                                                                             |
| Method             | Agile Scrum – six two-week sprints                                                                                                                                                                                                                         |
| Delivery scope     | Discovery, validation, risk assessment and PQC readiness roadmap; no implementation                                                                                                                                                                        |
| Delivery team      | 7 confirmed delivery roles; role coverage and availability confirmed                                                                                                                                                                                       |

Date baseline: Pre-sales and business analysis were completed from 7–17
December 2026. Customer kickoff was held on 18 December 2026. The first
day of the 12-week Project Delivery period is Monday, 21 December 2026.
Estimated Project Delivery completion is 14 March 2027, followed by
three weeks of Hypercare and Operational Handover through 4 April 2027.

# 2. Delivery Team – Delivery Management and Specialist Roles

| **Role**                           | **Count / allocation** | **Primary accountability**                                                                                                                           |
|------------------------------------|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| Delivery Manager / Project Manager | 1                      | End-to-end delivery, customer communication, governance, RAID, schedule, quality, scope, escalation and final delivery-quality approval.             |
| Technical Lead                     | 1                      | Technical coordination, first-line review of technical outputs, technical standards and resolution of technical dependencies.                        |
| Network Discovery Engineer         | 1                      | Approved network discovery activities, passive network monitoring / protocol metadata collection, sensor coordination, troubleshooting and runbooks. |
| Network Architect                  | 1                      | Logical/technical architecture, source mapping, design decisions, integration approach and architecture review.                                      |
| Cryptography / PKI SME             | 1                      | Cryptographic evidence interpretation, certificate/algorithm validation, cryptographic risk inputs and PQC readiness recommendations.                |
| Security Analyst                   | 1                      | Evidence review, inventory normalisation, asset/application mapping, risk register support, QA and traceability.                                     |
| SIEM / Monitoring Engineer         | 1                      | Approved monitoring and SIEM coordination, telemetry/field mapping, ingestion checks and monitoring evidence.                                        |

# 3. Customer Resource Allocation

The following roles are requested from the customer. No individual names
are assumed. Allocations are planning estimates and must be confirmed by
department heads.

| **Customer role**                          | **Indicative allocation** | **Responsibility**                                                                                           |
|--------------------------------------------|---------------------------|--------------------------------------------------------------------------------------------------------------|
| CIO – Executive Sponsor                    | 1–2 hours/month           | Executive direction, funding, major escalation and final closure approval.                                   |
| CISO – Business Owner / Security Authority | 2–3 hours/week            | Security direction, risk decisions, business acceptance and risk-owner appointment.                          |
| Customer Project Manager – Customer SPOC   | 50–75%                    | Single customer contact; coordinates departments, access, decisions, actions and customer-side dependencies. |
| Customer Product Owner                     | 25–30%                    | Prioritises backlog, clarifies business needs and accepts sprint outputs.                                    |
| Network Head / Network Manager             | 20–30%                    | Approves segments, windows, network access and network deliverables.                                         |
| Network Operations Engineer                | ~50%                      | Network diagrams, device details, telemetry and sensor support.                                              |
| SOC / SIEM Lead                            | 20–30%                    | SIEM data, integration and monitoring coordination.                                                          |
| Application Portfolio Manager              | ~20%                      | Application list, owner mapping and criticality coordination.                                                |
| Application Owners                         | As required               | Validate application mapping, dependencies and criticality.                                                  |
| Infrastructure / Cloud Lead                | 20–30%                    | Server, endpoint, cloud and infrastructure configuration evidence.                                           |
| PKI / Certificate Management Lead          | 20–30%                    | Certificate inventory and cryptographic properties.                                                          |
| GRC / Compliance Lead                      | 15–20%                    | Control, policy, compliance and evidence requirements.                                                       |
| Data Privacy / Legal Representative        | As required               | Review data handling, retention, access and privacy requirements.                                            |
| Change / IT Operations Manager             | As required               | Review/approve monitoring windows or changes if applicable.                                                  |

# 4. Customer Communication and Governance

There will be one SPOC on each side. The Delivery Manager / Project Manager is the delivery SPOC. The Customer Project
Manager is the customer SPOC and coordinates all customer departments.
Technical specialists communicate through the agreed workstream
channels, keeping both Project Managers informed.

| **Governance body**     | **Core members by designation**                                                                                         | **Authority / purpose**                                                               | **Frequency**                            |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|------------------------------------------|
| Steering Committee      | CIO, CISO, Customer PM, Delivery PM                                                                                     | Strategic direction, major escalations, scope/budget changes and executive decisions. | Fortnightly; urgent escalation as needed |
| Project Governance Team | CISO, Customer PM, Delivery PM, Product Owner, Network Head, GRC Lead                                                   | Scope, risks, dependencies, progress, change requests and delivery decisions.         | Weekly                                   |
| Technical Working Group | Solution Architect, Network Head, Network Engineers, SOC/SIEM Lead, Infrastructure/Cloud Lead, PKI Lead, PQC Specialist | Architecture, sources, feasibility, evidence quality and technical exceptions.        | Weekly / as required                     |
| Delivery Team           | Seven-role delivery team and relevant customer workstream representatives                                               | Daily coordination, blockers and sprint execution.                                    | Daily stand-up                           |

# 5. Department-wise Deliverable Acceptance

| **Department / workstream** | **Customer acceptance authority**                                | **Acceptance responsibility**                                                                  |
|-----------------------------|------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Network                     | Network Head                                                     | Validate approved segment coverage, network observations, TLS evidence and coverage log.       |
| SOC / SIEM                  | SOC/SIEM Lead                                                    | Validate approved SIEM integration, field mapping, ingestion results and limitations.          |
| Infrastructure              | Infrastructure Lead                                              | Validate server/endpoint configuration evidence and source completeness.                       |
| Cloud                       | Cloud Security Lead                                              | Validate agreed cloud asset and configuration findings.                                        |
| Applications                | Application Owners; coordinated by Application Portfolio Manager | Validate application mapping, dependencies and business criticality.                           |
| PKI / Certificates          | PKI / Certificate Management Lead                                | Validate certificate inventory and certificate cryptographic properties.                       |
| Cybersecurity               | CISO / delegated Security Architect                              | Review technical findings, security gaps and risk assessment.                                  |
| GRC / Compliance            | GRC Lead                                                         | Review evidence traceability, policy alignment and compliance considerations.                  |
| Privacy                     | Privacy / Legal Representative                                   | Review data collection, access, retention and deletion controls.                               |
| Project Management          | Customer Project Manager                                         | Validate project records, milestone reporting, decision/action logs and closure documentation. |

Final acceptance: CISO/business owner accepts business and security
outputs; Customer Product Owner accepts sprint-level outputs; department
owners validate their respective evidence; CIO provides executive
closure approval. Risk acceptance remains with the customer's authorised
risk owner.

The seven confirmed delivery roles remain the approved team structure.
The functional columns in the detailed RACI below show specialist work
responsibilities and do not represent additional delivery-team
headcount; responsibilities are covered by the confirmed roles as
assigned by the Delivery Manager and Technical Lead.

# 6. RACI Matrix

The RACI uses the seven confirmed delivery roles. Customer decision-makers are shown in a separate Customer column and are not part of the delivery team.

R = Responsible; A = Accountable; C = Consulted; I = Informed. Customer approval, business acceptance and risk acceptance remain with the authorised customer role.

| Activity / work package | Delivery Manager | Technical Lead | Network Discovery Engineer | Network Architect | Cryptography / PKI SME | Security Analyst | SIEM / Monitoring Engineer | Customer |
|---|---|---|---|---|---|---|---|---|
| Kickoff, governance and integrated plan | A/R | C | I | I | I | I | I | C |
| BRD and requirements traceability | R | C | I | C | C | C | I | A |
| Scope, exclusions and change control | R | C | C | C | I | I | I | A |
| Network/data-source access approvals | R | C | C | C | I | C | C | A |
| Network architecture validation and source mapping | A | R | R | R | C | C | C | C |
| Agreed network architecture, data-flow, security and retention decisions | C | A | C | R | C | C | C | C |
| Passive monitoring setup and network discovery | I | A | R | C | C | C | C | C |
| Endpoint/cloud/certificate evidence collection | I | A | C | C | R | R | C | C |
| SIEM integration and field mapping | I | A | C | C | I | C | R | C |
| Inventory normalisation and asset mapping | I | A | C | C | C | R | C | C |
| Cryptographic technical validation | I | A | C | C | R | R | C | C |
| Risk assessment and gap analysis | C | C | C | C | R | R | C | A |
| PQC readiness roadmap | C | A | I | R | R | C | I | C |
| Testing, report QA and UAT support | A | R | C | C | C | R | C | C |
| Business/risk acceptance | R | C | I | I | C | C | I | A |
| Executive reporting and project closure | A/R | C | I | I | C | C | I | A (customer acceptance) |

The Delivery Manager owns delivery governance and document readiness. The Technical Lead owns technical coordination and first-line technical review. Specialist roles own their technical work and conclusions. The customer retains authority for customer-environment approvals, business acceptance and risk acceptance.

# 7. Work Breakdown Structure and Task Register

| **ID** | **Task / work package**                                                                | **Lead owner**                           | **Target dates**        | **Output**                                   | Status               |
|--------|----------------------------------------------------------------------------------------|------------------------------------------|-------------------------|----------------------------------------------|----------------------|
| T01 | Kickoff, governance, stakeholder map and communication plan | Delivery Manager / Project Manager | 18 Dec 2026 | Kickoff record, governance and stakeholder/contact register | Completed and approved |
| T02 | Elicit, validate and baseline business requirements; confirm Product Owner | Delivery Manager / Project Manager with customer Product Owner | 7–17 Dec 2026 | Approved BRD, requirements traceability and prioritised backlog | Completed and approved |
| T03 | Confirm in-scope network segments, business applications, internet-facing applications, cloud environments and exclusions | Delivery Manager / Project Manager with Network and Application Owners | 7–17 Dec 2026 | Approved scope, coverage and exclusions register | Completed and approved |
| T04 | Complete access, privacy, monitoring, evidence-handling and change-readiness approvals | Delivery Manager / Project Manager with authorised customer owners | 21 Dec 2026–3 Jan 2027 | Approved readiness and collection-control pack, including T04.1–T04.8 | Completed and approved |
| T05 | Validate and document the agreed network architecture and approved source information, including network diagrams, CMDB, SIEM, certificates and configurations | Technical Lead / Network Architect | 4–17 Jan 2027 | Validated network architecture and source baseline | Completed |
| T06 | Consolidate and document the agreed network architecture, data-flow, security and retention decisions | Network Architect | 4–17 Jan 2027 | Documented architecture and design decisions | Completed |
| T07    | Discovery runbook, sensor placement and pilot plan                                     | Senior Network Engineer                  | 4–17 Jan 2027           | Approved runbook and pilot plan              | Not Started          |
| T08    | Pilot sensor setup and protocol metadata collection through passive network monitoring | Senior + Network Engineers               | 18–24 Jan 2027          | Pilot configuration and sample evidence      | Not Started          |
| T09    | Pilot safety, data quality and technical validation                                    | Architect + QA + PM                      | 25–31 Jan 2027          | Pilot report and go/no-go decision           | Not Started          |
| T10    | Expand discovery across approved network segments                                      | Network Security Engineers               | 1–21 Feb 2027           | Segment discovery results and coverage log   | Not Started          |
| T11    | Collect approved endpoint, certificate, cloud and configuration evidence               | Infrastructure/Cloud Engineer            | 1–21 Feb 2027           | Configuration evidence dataset               | Not Started          |
| T12    | SIEM ingestion/integration and field mapping, if approved and feasible                 | SIEM Integration Engineer                | 1–21 Feb 2027           | Integration test results and limitations     | Not Started          |
| T13    | Normalise records, deduplicate and map assets/applications                             | Discovery Analyst + BA                   | 8–28 Feb 2027           | Draft central cryptographic inventory        | Not Started          |
| T14    | Technical validation of protocols, certificates and algorithm evidence                 | Network Lead + PQC Specialist            | 15–28 Feb 2027          | Validated findings and exception log         | Not Started          |
| T15    | Business owner mapping and application criticality validation                          | BA + Application Owners                  | 15–28 Feb 2027          | Owner-confirmed application mapping          | Not Started          |
| T16    | Cryptographic risk assessment and gap analysis                                         | PQC Specialist + Analyst; CISO consulted | 22 Feb–7 Mar 2027       | Risk register and gap assessment             | Not Started          |
| T17    | PQC readiness and phased migration roadmap                                             | PQC Specialist + Architect + PM          | 1–7 Mar 2027            | Prioritised roadmap                          | Not Started          |
| T18    | Report testing, evidence quality review and UAT                                        | QA/UAT Analyst + BA                      | 1–11 Mar 2027           | Test results, defect log and UAT evidence    | Not Started          |
| T19    | Executive presentation, customer sign-off and handover                                 | PM / Delivery Manager                    | 10–14 Mar 2027          | Accepted deliverables and closure report     | Not Started          |
| T20    | Daily RAID, sprint reporting, change control and stakeholder communication             | PM / Delivery Manager                    | 21 Dec 2026–14 Mar 2027 | Current RAID, status reports and decisions   | Not Started          |

# 8. Detailed Readiness and Execution Schedule

**Status cut-off: 3 January 2027.** As at 29 December 2026, all tasks and deliverables scheduled on or before 3 January 2027 are recorded as **Completed and approved**. Tasks scheduled after 3 January 2027 are **Pending**. This status update does not change approved dates or delivery scope.

### 8.1 Readiness Workstream – T04

| Task ID | Planned dates | Activity and expected outcome | Accountable owner | Status as at 29 Dec 2026 |
|---|---|---|---|---|
| T04.1 | 21 Dec 2026 | Confirm readiness workstream owners and approval route | Delivery Manager / Project Manager | Completed and approved |
| T04.2 | 22–23 Dec 2026 | Review permitted network scope and source-of-truth requirements | Network Architect / Network Discovery Engineer | Completed and approved |
| T04.3 | 22–24 Dec 2026 | Validate asset inventory sources and owner contacts | Security Analyst | Completed and approved |
| T04.4 | 23–28 Dec 2026 | Confirm least-privilege access, access route and account prerequisites | Technical Lead | Completed and approved |
| T04.5 | 24–29 Dec 2026 | Confirm privacy, data handling, retention, transfer and deletion requirements | Security Analyst | Completed and approved |
| T04.6 | 28–30 Dec 2026 | Confirm passive monitoring boundaries, telemetry sources and operational constraints | Network Discovery Engineer / SIEM-Monitoring Engineer | Completed and approved |
| T04.7 | 30 Dec 2026–2 Jan 2027 | Confirm change-control route, maintenance windows and escalation conditions | Delivery Manager / Technical Lead | Completed and approved |
| T04.8 | 3 Jan 2027 | Consolidate readiness records, confirm outstanding gaps and record final readiness decision | Delivery Manager / authorised customer approval owners | Completed and approved |

**T04 work-package status: Completed and approved.** T04.1–T04.8 are closed. Approved readiness and control records remain in the authorised customer-controlled environment; this public register does not reproduce restricted evidence.

### 8.2 Execution Tasks – Dated Working Schedule

| Task ID | Planned dates | Activity and expected outcome | Accountable owner | Status |
|---|---|---|---|---|
| EX-001 | 21 Dec 2026 | Confirm delivery team availability and role coverage | Delivery Manager / Project Manager | Completed and approved |
| EX-002 | 21 Dec 2026 | Complete internal delivery mobilisation and review approved scope boundaries | Delivery Manager / Project Manager | Completed and approved |
| EX-003 | 21–22 Dec 2026 | Confirm customer-approved communication and escalation routes | Delivery Manager / Project Manager | Completed and approved |
| EX-004 | 21–22 Dec 2026 | Establish task, RAID, decision and action tracking | Delivery Manager / Project Manager | Completed and approved |
| EX-005 | 22–23 Dec 2026 | Review approved discovery methodology and technical prerequisites | Technical Lead | Completed and approved |
| EX-006 | 22–24 Dec 2026 | Validate permitted discovery sources and collection methods | Network Discovery Engineer | Completed and approved |
| EX-007 | 22–24 Dec 2026 | Confirm evidence handling, retention and secure transfer process | Security Analyst | Completed and approved |
| EX-008 | 23–28 Dec 2026 | Prepare discovery data request and collection checklist | Network Discovery Engineer | Completed and approved |
| EX-009 | 23–28 Dec 2026 | Confirm technical validation workshops and stakeholder availability | Delivery Manager / Project Manager | Completed and approved |
| EX-010 | 28 Dec 2026–4 Jan 2027 | Review available network architecture and approved traffic-flow information | Network Architect | Pending |
| EX-011 | 28 Dec 2026–6 Jan 2027 | Review approved cryptographic protocol and service data sources | Cryptography / PKI SME | Pending |
| EX-012 onward | From 4 Jan 2027 | Certificate/PKI review, monitoring coverage, observation consolidation, technical validation, risk assessment, findings, recommendations, PQC roadmap, reporting, acceptance and hypercare activities | Named accountable owners in the Execution Task Register | Pending |

The Execution Task Register is the detailed source for EX-001–EX-031 task descriptions, owners, dependencies, target dates and outputs. The Delivery Plan retains the approved WBS and sprint baseline; it does not replace the detailed execution register.

# 9. Agile Sprint Plan and Milestones

| **Sprint** | **Dates**              | **Primary outcomes**                                                          |
|------------|------------------------|-------------------------------------------------------------------------------|
| Sprint 1   | 21 Dec 2026–3 Jan 2027 | Mobilise, elicitation, scope, approvals, BRD/backlog; feasibility checkpoint. |
| Sprint 2 | 4–17 Jan 2027 | Data sources, agreed architecture decisions, security requirements and runbook. |
| Sprint 3   | 18–31 Jan 2027         | Controlled pilot, safety and data quality; go/no-go.                          |
| Sprint 4   | 1–14 Feb 2027          | Expand discovery across approved network segments.                            |
| Sprint 5   | 15–28 Feb 2027         | Inventory normalisation, validation, owner mapping and risk register.         |
| Sprint 6   | 1–14 Mar 2027          | Risk/gap assessment, PQC roadmap, UAT, executive presentation and closure.    |

| **Milestone**                                  | **Target date** | **Evidence / exit condition**                   |
|------------------------------------------------|-----------------|-------------------------------------------------|
| M1 – Kickoff/governance                        | 18 Dec 2026     | Kickoff minutes, roles and governance confirmed |
| M2 – Requirements/scope baseline               | 17 Dec 2026     | Approved BRD and scope register                 |
| M3 – Architecture/source readiness             | 17 Jan 2027     | Architecture, source map and runbook reviewed   |
| M4 – Pilot go/no-go                            | 31 Jan 2027     | Pilot report and documented decision            |
| M5 – Discovery coverage substantially complete | 21 Feb 2027     | Coverage register and exceptions                |
| M6 – Inventory/risk review                     | 28 Feb 2027     | Reviewed inventory and risk inputs              |
| M7 – Roadmap/UAT complete                      | 11 Mar 2027     | Roadmap, QA and UAT evidence                    |
| M8 – Final sign-off/closure                    | 14 Mar 2027     | Acceptance record and closure pack              |

# 9. Scrum and Hybrid Delivery Operating Model

The project follows a **hybrid Agile/Scrum approach** across six two-week sprints. Scrum provides the team planning and coordination cadence, while formal project governance provides integrated schedule control, RAID oversight, customer approval gates, reporting and change control.

The Delivery Manager facilitates sprint planning, daily coordination, sprint reviews and retrospectives. The customer Product Owner prioritises business requirements and provides sprint-level feedback and acceptance. The Technical Lead coordinates technical work and performs first-line technical review. Specialist roles remain accountable for their technical activities and conclusions.

The Product Backlog, Sprint Backlog, task progress, decisions and actions are managed through the existing project registers and agreed team working sessions. No separate project-management tool is required by this delivery plan.

**Definition of Done:** An activity is complete when its agreed output is produced, required technical review is completed, and an evidence reference is recorded in the relevant project register. Customer approval and acceptance are recorded separately wherever required.

# 9. Agile Ceremonies and Working Agreements

| **Ceremony**           | **Frequency**      | **Purpose / participants**                                                            |
|------------------------|--------------------|---------------------------------------------------------------------------------------|
| Daily Scrum            | Daily, 15 minutes  | Delivery team progress, next steps and blockers.                                      |
| Sprint Planning        | Every 2 weeks      | Select prioritised work based on capacity; PM facilitates, Product Owner prioritises. |
| Backlog Refinement     | Weekly             | Clarify stories, dependencies and acceptance criteria.                                |
| Sprint Review          | End of each sprint | Demonstrate completed outputs and obtain customer feedback/acceptance.                |
| Sprint Retrospective   | End of each sprint | Improve delivery practices.                                                           |
| Steering / RAID Review | Fortnightly        | Review progress, risks, decisions and escalations.                                    |

- Every task has one accountable owner and a due date.

- Update task status and blockers by the end of each working day.

- Raise blockers as soon as identified; escalate dependencies
  threatening a sprint goal within one working day.

- No production changes, expanded collection or unapproved data access
  without written approval.

- No task is complete without evidence and agreed acceptance criteria.

- New scope requests must go through impact assessment and formal change
  control.

- Delivery Manager can execute and troubleshoot where needed but cannot
  self-approve specialist cryptographic conclusions.

# 10. Kickoff Meeting – Customer Briefing and Decisions

## 10.1 Opening statement

Thank you everyone for joining the kickoff. The objective of this
engagement is to establish a reliable view of the cryptographic
technologies currently being used across your approved network,
infrastructure and business applications. We will work closely with your
Network, SOC, Infrastructure, Cloud, Application, PKI and Compliance
teams. From our side, I will be your primary delivery contact. We
request that you nominate one Customer Project Manager who will
coordinate all departments and facilitate timely decisions. We will
follow a six-sprint Agile delivery approach, with clear objectives,
measurable outputs and customer validation. Our priority is to complete
this assessment without disrupting production services. We will not
perform production changes or expand discovery beyond the approved scope
without written authorisation. Today, we need to establish governance,
confirm customer responsibilities, agree communication channels and
identify the information and approvals required to begin execution.

## 10.2 Customer commitments requested

- Nominate a Customer Project Manager as the single point of contact.

- Nominate a Product Owner with authority to prioritise and accept
  sprint outputs.

- Confirm Steering Committee and Technical Working Group members.

- Nominate one representative from each relevant department.

- Provide approved network diagrams, CMDB records, certificate inventory
  and application list.

- Provide access to approved SIEM, network and infrastructure evidence
  sources.

- Approve monitoring scope, access permissions, data handling and
  retention arrangements.

- Provide application owners and business criticality information.

- Ensure department representatives attend workshops and validate
  findings.

- Provide decisions and approvals within agreed timelines.

## 10.3 Kickoff action and decision log

| **Decision / action**                        | **Owner**                   | **Status**                                                                                  |
|----------------------------------------------|-----------------------------|---------------------------------------------------------------------------------------------|
| Nominate Customer Project Manager (SPOC)     | CIO / CISO                  | Confirmed by 29 December 2026.                                                              |
| Confirm Product Owner                        | CISO                        | Confirmed by 29 December 2026.                                                              |
| Approve Steering Committee                   | CIO                         | Confirmed by 29 December 2026.                                                              |
| Confirm Technical Working Group              | CISO / Customer PM          | Confirmed by 29 December 2026.                                                              |
| Nominate department representatives          | Respective department heads | Confirmed by 29 December 2026.                                                              |
| Confirm discovery scope and exclusions       | CISO / Network Head         | Completed during pre-sales / business analysis (7–17 December 2026).                       |
| Confirm data access and security approvals   | Relevant customer owners    | Completed and approved by 29 December 2026 under T04.1–T04.8.                               |
| Confirm deliverable acceptance authorities   | CISO / Customer PM          | Confirmed by 29 December 2026.                                                              |
| Approve project baseline and milestone dates | Steering Committee          | Approved baseline retained; dates remain unchanged under formal change control.            |

# 11. RAID, Change Control and Escalation

| **Area**       | **Control**                                                                                                                   |
|----------------|-------------------------------------------------------------------------------------------------------------------------------|
| Risks          | Maintain a live risk register with probability, impact, owner, response and due date.                                         |
| Assumptions    | Record assumptions and validate them with the relevant customer owner.                                                        |
| Issues         | Assign one owner, target resolution date and escalation route.                                                                |
| Dependencies   | Track customer access, data, approvals, SMEs and external teams.                                                              |
| Change control | Assess scope, cost, schedule, security and resource impact before approval.                                                   |
| Escalation     | Operational blockers to workstream leads/Customer PM; material scope, risk or schedule issues to CISO and Steering Committee. |

# 12. Project Closure and Acceptance

- All agreed deliverables submitted with traceable evidence.

- Department-level validation recorded for relevant outputs.

- CISO/business owner acceptance recorded for business and security
  outputs.

- Risk register and unresolved exceptions handed over to the authorised
  customer risk owner.

- PQC readiness roadmap reviewed with CISO/CIO.

- Final UAT evidence, decision log, RAID closure and handover pack
  completed.

- CIO executive closure approval recorded.

# 13. Customer Approval

| **Approval role**               | **Signature / date** |
|---------------------------------|----------------------|
| CIO – Executive Sponsor         |                      |
| CISO – Business Owner           |                      |
| Customer Project Manager        |                      |
| Customer Product Owner          |                      |
| Project Manager / Delivery Lead |                      |

Planning note: Dates are estimated planning dates based on a 21 December
2026 Project Delivery start and the agreed 12-week delivery sequence.
Public holidays and customer working-day availability will be managed
through sprint planning and formal change control. Resource allocations
remain subject to workstream scheduling.

# 14. End-to-End Engagement Lifecycle: Pre-Sales to Final Closure

The engagement is structured as 12 weeks of Project Delivery from 21
December 2026 to 14 March 2027, followed by three weeks of Post-Delivery
Hypercare and Operational Handover from 15 March to 4 April 2027. Total
estimated engagement duration is 15 weeks.

| **Phase**                                                            | **Key activities**                                                                                                                                                                                                                                                                                                                                                                                | **Exit evidence / outcome**                                                                                      |
|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Phase 0 – Pre-Sales and Contracting                                  | Pre-sales and business analysis; customer discussions; business/technical discovery; confirm problem statement and high-level scope; solution approach, delivery team and estimate. Completed 7–17 December 2026.                                                                                                                                                                                 | Pre-sales/business analysis completion and delivery handover recorded.                                           |
| Phase 1 – Initiation and Mobilisation                                | Internal sales-to-delivery handover; appoint delivery team; customer kickoff held on 18 December 2026; establish governance, communication, escalation and decision routes.                                                                                                                                                                                                                       | Customer kickoff held on 18 December 2026; mobilisation phase completed.                                         |
| Phase 2 – Detailed Planning and Baseline                             | Detailed requirements and business analysis; confirm scope and exclusions; prepare BRD, architecture, WBS, schedule, RACI, RAID and discovery readiness plan. Completed by 17 December 2026; remaining execution readiness checks continue in delivery.                                                                                                                                           | Business analysis and planning baseline prepared by 17 December 2026; project execution begins 21 December 2026. |
| Phase 3 – Discovery Execution                                        | Review the agreed network environment and approved sources; confirm runbook and sensor placement; conduct controlled pilot; review safety and data quality; obtain go/no-go; expand discovery across approved segments; collect approved endpoint, cloud, certificate and configuration evidence; integrate SIEM where approved and feasible.                                                                             | Pilot acceptance, discovery evidence, source/coverage register and consolidated inventory.                       |
| Phase 4 – Validation and Assessment                                  | Normalise and deduplicate records; map assets and applications; validate technical findings; confirm application ownership and criticality; assess cryptographic risks and gaps; prepare the PQC readiness roadmap; complete QA and customer UAT.                                                                                                                                                 | Validated inventory, risk register, roadmap, QA/UAT evidence and department validations.                         |
| Phase 5 – Project Delivery Sign-off                                  | Present final technical and executive reports; close agreed delivery defects; obtain department validations and CISO/business acceptance; record risk ownership/acceptance; obtain CIO executive closure approval; transfer project deliverables.                                                                                                                                                 | Formal sign-off of the 12-week contracted project deliverables and delivery handover pack.                       |
| Phase 6 – Post-Delivery Hypercare and Operational Handover (3 weeks) | Remain available for customer-raised issues/clarifications on an on-demand basis. Register each request; assess whether it is a delivery defect, clarification, operational guidance or new scope; confirm availability and effort; agree target with customer; investigate; obtain customer validation; update issue log. If there are no issues, proceed with operational handover and closure. | Resolved/closed support requests (if any), Operations Team handover, final engagement closure.                   |

# 15. Three-Week Post-Delivery Hypercare and Operational Handover

This is a limited, on-demand post-delivery period, not a continuous
managed service. It is estimated to run from 15 March to 4 April 2027,
immediately after Project Delivery Sign-off, for three calendar weeks.

- Customer raises an issue or clarification by phone or email.

- independent consultant logs the request with date, description,
  business impact, evidence, requester and expected outcome.

- independent consultant classifies it as a delivery defect,
  clarification, operational guidance or new/change scope.

- independent consultant reviews complexity and resource availability,
  then agrees effort, response and target resolution date with the
  customer before proceeding.

- independent consultant investigates and provides the agreed
  correction, explanation or recommendation.

- Customer validates the outcome; the request is closed and recorded.

- Any new scope is separately estimated and requires written approval
  before work begins.

- If no issue is raised, or after accepted requests are closed, hand
  over the agreed inventory, reports, known limitations, open
  risks/exceptions, runbook and support records to the customer
  Operations Team, then close the engagement.

## 15.1 Support boundaries

- Included: corrections to genuine delivery errors; clarification of
  delivered findings; reasonable guidance on the delivered report,
  inventory and roadmap; agreed knowledge transfer.

- Excluded unless separately approved: new discovery scope, new
  applications/segments/data sources, new integrations, production
  changes, implementation, major redesign or ongoing operational
  monitoring.

- No 24x7 coverage or fixed SLA is implied. Availability, effort and
  target dates are agreed per request after review.

- The three-week period is a calendar window; it does not mean the
  independent consultant is continuously allocated full-time.

## 15.2 On-Demand Support Request Register

| **Field**                  | **What to record**                                                 |
|----------------------------|--------------------------------------------------------------------|
| Request ID / date          | Unique reference and date/time received                            |
| Raised by                  | Customer contact and department                                    |
| Issue / clarification      | Clear description and supporting evidence                          |
| Business impact / priority | Impact on customer operations or use of the deliverable            |
| Classification             | Delivery defect / clarification / operational guidance / new scope |
| Owner / availability       | Assigned independent consultant contact and confirmed availability |
| Effort / target            | Agreed effort and target response/resolution date                  |
| Action / outcome           | Investigation, correction or recommendation provided               |
| Customer validation        | Name/role, date and acceptance/comments                            |
| Status / closure           | Open / in progress / awaiting customer / closed; closure date      |

# 16. Project Delivery and Engagement Closure Criteria

## 16.1 Project Delivery Sign-off – end of Week 12

- All contracted assessment deliverables submitted with traceable
  evidence.

- Department-level validation recorded for relevant outputs.

- CISO/business owner acceptance recorded for business and security
  outputs.

- Risk register and unresolved exceptions handed to the authorised
  customer risk owner.

- PQC readiness roadmap reviewed with CISO/CIO.

- Final UAT evidence, decision log, RAID closure and delivery handover
  pack completed.

- CIO executive closure approval recorded.

## 16.2 Final Engagement Closure – end of Week 15

- All customer-raised hypercare requests are resolved/closed or formally
  transferred with customer agreement.

- Operations Team receives the agreed inventory, reports, runbook, known
  limitations, open risks/exceptions and handover records.

- Customer acknowledges operational handover.

- Final support request register and engagement closure record are
  completed.

Task status control (29 December 2026): T01–T04 are Completed and approved; T05–T06 are Completed (approval is not separately stated); T04.1–T04.8 are Completed and approved; and EX-001–EX-009 are Completed and approved. All work planned through 3 January 2027 was confirmed complete by 29 December 2026, except EX-010 and EX-011, which remain Pending. Their approved planned windows and all baseline dates remain unchanged.

# 17. Phase Completion Status – Position as at 29 December 2026

This status reflects the position confirmed by the Delivery Manager on
29 December 2026. Pre-sales and business analysis were completed from
7–17 December 2026. The customer kickoff was held on 18 December 2026.
Project Delivery execution commenced on 21 December 2026. All work
planned through 3 January 2027 is complete, except EX-010 and EX-011,
which remain Pending.

| **Phase**                                        | **Current status**                                         | **Evidence / next requirement**                                                                                                                                                      |
|--------------------------------------------------|------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Pre-Sales solution planning                      | Completed – 7–17 Dec 2026                                  | Pre-sales and business analysis completed; T02 requirements/BRD approval and T03 scope sign-off confirmed. Delivery handover recorded.                                                |
| Initiation / customer mobilisation               | Completed – kickoff held 18 Dec 2026                       | Kickoff held; customer governance roles, stakeholder groups and deliverable acceptance authorities confirmed by 29 December 2026.                                                    |
| Detailed planning / baseline approval            | Completed – baseline prepared and approved                | T02 and T03 approved; T04.1–T04.8 completed and approved; T05–T06 completed. Approved delivery dates remain unchanged.                                                                |
| Discovery execution                              | In Progress – status as at 29 Dec 2026                     | All work planned through 3 January 2027 is complete, except EX-010 and EX-011, which remain Pending. Approved scope and readiness controls remain in force.                           |
| Validation and assessment                        | Scheduled after discovery evidence is available            | Technical validation, application mapping, risk assessment, roadmap, QA and UAT remain planned for the approved delivery sequence.                                                   |
| Project Delivery Sign-off                        | Estimated 14 Mar 2027                                      | Formal acceptance of the 12-week Project Delivery outputs and delivery handover.                                                                                                      |
| Post-Delivery Hypercare and Operational Handover | Estimated 15 Mar–4 Apr 2027                                | Three-week on-demand hypercare and operational handover after Project Delivery Sign-off.                                                                                              |

Estimated date control: The 12-week Project Delivery period is 21
December 2026–14 March 2027. The three-week Post-Delivery Hypercare and
Operational Handover period is 15 March–4 April 2027. These are planning
estimates and will be updated through formal change control if required.

## Project status – 29 December 2026

**Completed and approved:** T01–T04; T04.1–T04.8; EX-001–EX-009; and all tasks and deliverables scheduled through 3 January 2027.

**Pending:** Tasks and deliverables scheduled after 3 January 2027, including EX-010 onward. EX-010 has a target date of 4 January 2027; EX-011 has a target date of 6 January 2027.

The approved delivery baseline remains 21 December 2026–14 March 2027, followed by hypercare and operational handover from 15 March–4 April 2027.

## Document change history

| Version | Date | Change |
|---|---|---|
| 1.5 | 22 December 2026 | Previous delivery plan and RACI baseline. |
| 1.6 | 24 December 2026 | Limited status update. |
| 1.7 | 29 December 2026 | Updated delivery status control and phase completion position as at 29 December; confirmed kickoff actions and decisions; retained EX-010/EX-011 as Pending and preserved the approved baseline dates. |