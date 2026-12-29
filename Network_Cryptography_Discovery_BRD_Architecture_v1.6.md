**BUSINESS REQUIREMENTS DOCUMENT  
& SOLUTION ARCHITECTURE**

Version 1.6 | 22 December 2026 \| 12-week Project Delivery (21 December
2026–14 March 2027) + 3-week Post-Delivery Hypercare (15 March–4 April
2027)

Delivery leadership and role: The Delivery Manager / Project Manager is
directly engaged by the customer as an independent consultant and leads
and coordinates the confirmed seven-role delivery team, owns the plan,
schedule, RAID, stakeholder communication, governance, deliverable
tracking and reporting, and provides final delivery-quality approval.
The Technical Lead and specialist engineers perform and validate
technical discovery; the Delivery Manager does not represent themselves
as personally carrying out specialist network or cryptographic
discovery.

*Document status: Updated project baseline, reviewed 22 December 2026.
Pre-sales and business analysis were completed from 7–17 December 2026.
Customer kickoff was held on 18 December 2026. T01 is completed, T02 is
completed/approved, T03 is completed/signed, and T04 is in progress; T04.1 was completed on 21 December and T04.2 on 22 December 2026. Required approval areas and operational prerequisites are confirmed; T04.8 final readiness consolidation and exit decision remain pending. EX-001 to EX-004 were completed on 21 December; EX-005 to EX-007 were completed on 22 December 2026. Project
Delivery Day 1 is 21 December 2026. Baseline dates remain unchanged; any
change requires formal project change control.*

## Delivery Method

The project uses a **hybrid Agile/Scrum approach** with six two-week sprints. Sprint planning, daily coordination, sprint reviews and retrospectives provide the delivery cadence. Formal project governance, RAID management, customer approval gates and change control remain in place. The team manages the backlog and sprint tasks through existing project registers and working sessions; no separate project-management tool is required.

# 1. Executive Summary

The financial services engagement requires an evidence-based view of
cryptographic technologies used across approved network, infrastructure,
cloud and application environments. This engagement will discover
observable cryptographic usage, consolidate evidence into a central
inventory, validate priority findings, assess exposure and produce a
prioritised Post-Quantum Cryptography (PQC) readiness roadmap.

This is a discovery and assessment engagement only. It does not
implement PQC, replace certificates or keys, change production
cryptographic settings, conduct penetration testing or perform a full
source-code audit.

# 2. Customer Context and Confirmed Project Scope The customer is an Australian financial services organisation with operations in Australia and New Zealand. The discovery scope covers approved environments in both countries. The engagement is managed by an independent consultant directly engaged by the customer.

| **Attribute**                | **Confirmed project scope**                                                               |
|------------------------------|-------------------------------------------------------------------------------------------|
| Industry                     | Banking and financial services                                                            |
| Employees / locations        | Australia and New Zealand operations; detailed employee and site counts are not published |
| Business applications        | Not published                                                                             |
| Network devices              | Not published                                                                             |
| Internet-facing applications | Not published                                                                             |
| Environment                  | On-premises data centres, corporate network and selected cloud services                   |
| Existing capabilities        | SIEM, network monitoring, CMDB and configuration records                                  |

# 3. Business Problem and Objectives

Cryptographic information is spread across network, infrastructure,
application and security records. There is no single validated inventory
showing where cryptography is used, which algorithms and protocols are
observable, which business applications depend on them, or which
dependencies should be prioritised for future migration.

| **ID** | **Objective**                            | **Proposed measure**                                  |
|--------|------------------------------------------|-------------------------------------------------------|
| BO-01  | Create a central cryptographic inventory | One reviewed inventory with source and timestamp      |
| BO-02  | Assess agreed discovery coverage         | All in-scope segments assessed or exclusions recorded |
| BO-03  | Validate priority findings               | All high-priority findings receive technical review   |
| BO-04  | Map findings to business services        | Target 90% owner mapping, subject to data quality     |
| BO-05  | Assess exposure                          | Risk register reviewed by the security owner          |
| BO-06  | Plan future migration                    | PQC readiness roadmap submitted and reviewed          |

Delivery measures will be baselined with the customer during project
execution. Completeness is measured against the agreed scope, not
against every cryptographic dependency in the enterprise.

# 4. Scope, Exclusions and Assumptions

## 4.1 In scope

- Customer-approved data centre and corporate network segments.

- Selected cloud environments and internet-facing applications.

- Passive network metadata analysis where approved.

- Review of certificate inventories, endpoint settings and
  application/configuration records made available by the customer.

- TLS version, cipher-suite and observable
  certificate/key-exchange/signature metadata discovery.

- Asset/application mapping, technical validation, risk assessment and
  PQC readiness roadmap.

## 4.2 Out of scope

- Implementation of ML-KEM, ML-DSA, SLH-DSA or other PQC algorithms.

- Replacement or rotation of production certificates and keys;
  production configuration changes.

- Penetration testing, full source-code audit or development of
  cryptographic products/algorithms.

- Enterprise-wide SIEM replacement or procurement of a new monitoring
  platform.

- Guarantee of 100% discovery from network traffic alone.

## 4.3 Assumptions

- Customer provides timely access to approved telemetry, CMDB,
  certificate and configuration records.

- Customer appoints an empowered Product Owner/business representative.

- Monitoring is passive by default; active scanning requires written
  approval and change control.

- Customer supplies business criticality and application ownership data.

- Payloads/business content are not retained in the baseline scope.

# 5. Business and Functional Requirements

| **ID** | **Requirement**                                                                   | **Priority** |
|--------|-----------------------------------------------------------------------------------|--------------|
| BR-01  | Maintain a central inventory of discovered cryptographic assets and dependencies. | Must         |
| BR-02  | Identify RSA/ECC usage where supported by evidence.                               | Must         |
| BR-03  | Record observed TLS versions and cipher suites across agreed sources.             | Must         |
| BR-04  | Identify certificates and cryptographic properties where available.               | Must         |
| BR-05  | Map findings to assets, applications and owners where data permits.               | Should       |
| BR-06  | Assess risk using technical exposure and business criticality.                    | Must         |
| BR-07  | Provide a prioritised PQC readiness roadmap.                                      | Must         |
| BR-08  | Provide executive view of coverage, gaps, risks and next steps.                   | Should       |

| **ID** | **The solution shall…**                                                                      |
|--------|----------------------------------------------------------------------------------------------|
| FR-01  | Collect approved network metadata from agreed network segments.                              |
| FR-02  | Parse observable TLS versions, cipher suites and handshake metadata.                         |
| FR-03  | Record certificate attributes and public-key algorithms where available.                     |
| FR-04  | Record observable key-exchange and signature algorithm information with evidence/confidence. |
| FR-05  | Ingest approved endpoint, cloud, certificate and configuration data.                         |
| FR-06  | Normalise records and associate them with asset/application identifiers.                     |
| FR-07  | Maintain searchable inventory with source, timestamp and validation status.                  |
| FR-08  | Support risk classification and specialist review.                                           |
| FR-09  | Record unknown, unobserved, excluded and disputed assets separately.                         |
| FR-10  | Generate CSV/PDF technical and executive reports.                                            |

# 6. Non-Functional Requirements and Business Rules

| **ID** | **Requirement**                                                             |
|--------|-----------------------------------------------------------------------------|
| NFR-01 | Discovery must not materially disrupt production services.                  |
| NFR-02 | Passive collection is default; active scans require approval.               |
| NFR-03 | Access is role-based and least-privilege.                                   |
| NFR-04 | Payload/content collection is disabled by default.                          |
| NFR-05 | Data is encrypted in transit and at rest.                                   |
| NFR-06 | Administrative access and material changes are auditable.                   |
| NFR-07 | Retention, access location and deletion follow customer policy.             |
| NFR-08 | Findings include source, timestamp, scope and confidence/validation status. |

- A network observation is not proof of every algorithm used by an
  application.

- Each finding states whether it is observed, configuration-derived,
  owner-confirmed or inferred.

- Risk considers business criticality, exposure, data
  lifetime/sensitivity, cryptographic role and migration complexity.

- Unknown or unobserved must not be reported as compliant or risk-free.

- Risk acceptance remains with the customer's authorised risk owner.

# 7. Proposed Solution Architecture

This is a logical reference architecture. Deployment design, network
placement, ports, sizing and product configuration will be confirmed by
the Technical Lead after approval of discovery sources and security
constraints.

![Logical solution architecture](media/image1.svg)

| **Layer**              | **Components**                                                                                    | **Purpose**                                         |
|------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Source                 | SPAN/TAP, network segments, endpoint/config exports, certificates, cloud inventory, CMDB          | Approved evidence sources                           |
| Collection             | passive network monitoring sensors; controlled configuration/certificate collectors; SIEM exports | Collect network metadata and configuration evidence |
| Ingestion              | Secure ingestion, parsing, timestamping, source tagging and normalisation                         | Consistent records with provenance                  |
| Inventory              | Cryptographic inventory repository and asset/application mapping                                  | Searchable, deduplicated findings                   |
| Analysis               | Rules, risk scoring, specialist review and exception handling                                     | Validate findings and assess exposure               |
| Presentation           | Dashboard, CSV/PDF reports and executive roadmap                                                  | Technical and management outputs                    |
| Security control plane | RBAC, encryption, audit logs, retention and approvals                                             | Protect collection and assessment data              |

## 7.1 Data Flow

1.  Customer approves network segments and data sources; approvals are
    recorded.

2.  Network telemetry is mirrored to a passive network monitoring
    sensor. passive network monitoring analyses protocol metadata;
    payload retention is disabled by design.

3.  Approved configuration and certificate data is collected separately
    because network traffic alone cannot reveal all dependencies.

4.  Collectors send structured records to secure ingestion. Each record
    retains source, timestamp, asset reference and confidence.

5.  Records are normalised and correlated with CMDB/application-owner
    data.

6.  Analysts and the cryptography specialist validate important findings
    and resolve conflicts.

7.  Risk assessment combines technical evidence with customer-provided
    business criticality and data sensitivity.

8.  Reports and the PQC readiness roadmap are reviewed with the
    CISO/CIO.

## 7.2 Component Selection and Limitations

| **Component**                                           | **Use**                                        | **Limitation**                                                               |
|---------------------------------------------------------|------------------------------------------------|------------------------------------------------------------------------------|
| passive network monitoring / protocol metadata analysis | Passive network protocol/TLS metadata analysis | Visibility depends on sensor placement, traffic path and protocol behaviour. |
| Wireshark                                               | Detailed analysis of approved packet samples   | Not a continuous enterprise inventory platform.                              |
| Existing SIEM                                           | Correlate logs and support reporting           | Integration depends on available schema and permissions.                     |
| CMDB                                                    | Asset/application ownership mapping            | Data quality and completeness must be checked.                               |
| Certificate/configuration sources                       | Provide properties not visible from traffic    | Coverage depends on available exports and system owners.                     |

# 8. Security, Privacy and Data Handling

- Passive-first collection; active scanning only with written approval.

- No payload or business-content retention by default.

- Least-privilege, role-based access and approved collection locations.

- Encryption in transit and at rest; audit logging for administrative
  access.

- Customer-approved retention, deletion and evidence-handling rules.

- Stop the affected collection and escalate if unexpected service impact
  or unauthorised data is observed.

# 9. Testing, UAT and Acceptance

| **Acceptance area**       | **Proposed acceptance evidence**                                                   |
|---------------------------|------------------------------------------------------------------------------------|
| Scope coverage            | Approved scope register; assessed segments or documented exclusions                |
| Evidence quality          | Source, timestamp, asset reference, evidence type and confidence/validation status |
| Technical validation      | Peer-reviewed priority findings and exception log                                  |
| Asset/application mapping | Owner-confirmed mapping where customer data permits                                |
| Risk assessment           | Risk register reviewed by CISO/delegated risk owner                                |
| Roadmap                   | Prioritised PQC readiness roadmap reviewed by CISO and CIO                         |
| Reports and handover      | QA results, UAT record, final reports and closure pack                             |

Department owners validate their respective technical evidence. The
CISO/business owner accepts the business and security outputs; the CIO
provides executive closure approval. Risk acceptance remains with the
authorised customer risk owner.

# 10. Deliverables

- Approved BRD and requirements traceability.

- Logical solution architecture, source map and approved discovery
  runbook.

- Cryptographic inventory with evidence provenance and confidence.

- Coverage register, exceptions and visibility gaps.

- Technical validation results and cryptographic risk register.

- Prioritised PQC readiness roadmap.

- Technical and executive reports, UAT evidence and project closure
  pack.

# 11. Customer Decisions and Approval

| **Decision required**                                      | **Approver / owner**                       | **Status**                                                                                          |
|------------------------------------------------------------|--------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Confirm business requirements and scope                    | CISO / Product Owner                       | Approved – T02 completed; BRD approval confirmed                                                    |
| Approve discovery sources and network segments             | Network Head / Security Authority          | Signed – T03 completed; scope sign-off confirmed                                                    |
| Approve access, privacy, retention and monitoring controls | Relevant customer control owners           | Required approval areas confirmed; T04.8 final readiness consolidation pending |
| Confirm application owners and criticality                 | Application Portfolio Manager / App Owners | Pending confirmation during delivery                                                                |
| Confirm acceptance criteria and risk authority             | CISO / Product Owner                       | Pending confirmation during delivery                                                                |
| Approve final BRD and architecture baseline                | CIO / CISO / Customer Product Owner        | Pending – final architecture approval not yet confirmed                                             |

| **Approval role**               | **Signature / date** |
|---------------------------------|----------------------|
| CIO – Executive Sponsor         |                      |
| CISO – Business Owner           |                      |
| Customer Product Owner          |                      |
| Project Manager / Delivery Lead |                      |

Project status note (22 December 2026): T01 – Completed; T02 – Completed / Approved; T03 – Completed / Signed; T04 – In Progress pending T04.8 final readiness consolidation. T04.1 was completed on 21 December and T04.2 on 22 December. Required approval areas and operational prerequisites are confirmed. EX-001 to EX-004 were completed on 21 December; EX-005 to EX-007 were completed on 22 December. T04 remains open until the final readiness decision and exit criteria are recorded.
Approval evidence is retained in the customer-controlled project
environment. Ongoing access, privacy, monitoring and change controls
continue to apply during delivery.

# 12. Post-Delivery Hypercare and Operational Handover

The engagement is planned as a 12-week Project Delivery Period from 21
December 2026 to 14 March 2027, followed by a three-week Post-Delivery
Hypercare and Operational Handover Period from 15 March to 4 April 2027.
The total estimated engagement window is 15 weeks. The three-week period
begins after formal customer sign-off of the 12-week delivery outputs.

## 12.1 Purpose and support approach

During the three-week period, the customer may contact the independent
consultant when an issue or clarification arises from the delivered
assessment. Support is on-demand and initiated by customer call or
email. The independent consultant will review the request, confirm
availability and estimated effort, agree the response/resolution
approach with the customer, investigate and provide the agreed outcome.
This is not a 24x7 service desk or a fixed-hours managed support
arrangement.

## 12.2 Included support examples

- Clarification of cryptographic inventory entries, evidence sources or
  confidence levels.

- Review of a reported error in a delivered report or inventory and
  correction where it is a delivery defect.

- Clarification of TLS, certificate, algorithm or risk findings already
  within the approved assessment scope.

- Guidance on the delivered PQC readiness roadmap and agreed
  recommendations.

- Reasonable knowledge transfer to the customer Operations Team during
  handover.

## 12.3 Boundaries and change control

New network segments, additional applications, new data sources or
integrations, production configuration changes, fresh discovery
campaigns, implementation work, or material changes to the agreed
architecture are not included in this three-week period. Such requests
will be recorded as change requests and separately assessed, estimated
and approved before work starts. Response and resolution targets will be
agreed per request after its impact, complexity and resource
availability are reviewed.

## 12.4 Operational handover and exit

If no support issue is raised, or once all accepted requests are
addressed, the independent consultant will complete the agreed
operational handover to the customer's Operations Team, share the final
handover records and close the engagement. The customer Operations Team
becomes the owner for ongoing operational monitoring and routine support
after handover.

There are two distinct closure points: (1) Project Delivery Sign-off at
the end of the 12-week delivery period, confirming acceptance of the
contracted assessment deliverables; and (2) Final Engagement Closure at
the end of the three-week Hypercare and Operational Handover period.

## Project status – 29 December 2026

T01 is completed; T02 is completed and approved; T03 is completed and signed; and T04 is completed and approved, including T04.1–T04.8. All work planned through 3 January 2027 was confirmed complete by 29 December 2026, except EX-010 (pending; planned 4 January 2027) and EX-011 (pending; planned 6 January 2027). These are status confirmations, not changes to the approved baseline. The delivery period remains 21 December 2026–14 March 2027, with hypercare and operational handover from 15 March–4 April 2027.
