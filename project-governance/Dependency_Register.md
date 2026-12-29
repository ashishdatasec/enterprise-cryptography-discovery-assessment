# Project Dependency Register

**Project:** Enterprise Cryptography Discovery & PQC Readiness  
**Status date:** 29 December 2026  
**Owner:** Delivery Manager / Project Manager

## Purpose and status rules

This register captures dependencies that may affect delivery. Items below are confirmed project dependencies and readiness inputs. Their statuses are based on Delivery Manager confirmation; detailed customer-controlled evidence remains in the authorised customer environment.

The Delivery Manager will validate each item with the relevant owner, record the required-by date and impact, and update its status as information becomes available. Customer-controlled technical details and access information must remain in the customer environment.

## Candidate dependencies to monitor

| ID | Dependency / required input | Dependency owner / source | Delivery impact if unavailable | PM action / control | Status |
|---|---|---|---|---|---|
| DEP-001 | Confirmed in-scope network segments and boundaries | Customer Network Owner | Discovery coverage and schedule may be affected | Confirm scope baseline and exclusions before collection | Confirmed – documented |
| DEP-002 | Network source-of-truth and current network topology information | Customer Network Owner / Network Architect | Traffic paths and asset relationships may be unclear | Validate source, owner and currency | Confirmed – received and accessible |
| DEP-003 | Asset inventory / CMDB extracts and data definitions | Customer Asset Owner / CMDB Owner | Asset reconciliation and coverage reporting may be delayed | Confirm availability and completeness of inventory inputs | Confirmed – complete and available |
| DEP-004 | Application ownership and business criticality information | Application Portfolio Manager / Application Owners | Business-service mapping and risk prioritisation may be incomplete | Confirm owner mapping and business criticality inputs | Confirmed – received, validated and complete |
| DEP-005 | Approved network telemetry and protocol metadata sources | Customer Network / SOC | Passive discovery visibility may be limited | Confirm source availability and permitted collection method | Confirmed – available and access confirmed |
| DEP-006 | Sensor placement, SPAN/TAP availability and network path coverage | Customer Network Owner | Passive monitoring may miss relevant traffic | Validate placement feasibility and coverage limitations | Confirmed – placement and required paths ready |
| DEP-007 | Approved endpoint, configuration and cloud inventory sources | Customer Platform / Cloud Owners | Non-network-visible cryptographic settings may be missed | Identify source owners, export formats and access prerequisites | Confirmed – all sources available and accessible |
| DEP-008 | Certificate inventory, PKI and lifecycle records | Customer PKI / Certificate Owners | Certificate and key-property assessment may be incomplete | Confirm approved exports and responsible SMEs | Confirmed – all records available and accessible |
| DEP-009 | Technical access accounts, least-privilege roles and MFA | Customer Access / IAM Owners | Collection and validation work may be delayed | Confirm access request path, approvals and lead times | Confirmed – accounts, permissions and MFA ready |
| DEP-010 | Privacy, data classification and permitted evidence fields | Customer Privacy / Legal / Security | Collection may need to be restricted or redesigned | Confirm minimum data, exclusions and handling conditions | Confirmed and documented |
| DEP-011 | Data residency, cross-border transfer and approved processing locations for Australia and New Zealand | Customer Privacy / Security / Legal | Data movement or processing may be restricted | Confirm permitted locations and transfer route before data movement | Confirmed and documented; processing locations approved |
| DEP-012 | Retention, secure storage, transfer and deletion requirements | Customer Security / Records Owner | Evidence handling and close-out may be delayed | Agree controls, retention period and deletion confirmation process | All confirmed and documented |
| DEP-013 | SIEM export access, log schema and integration permissions | Customer SOC / SIEM Owner | Correlation and monitoring coverage analysis may be limited | Confirm supported exports, fields and access permissions | Confirmed – access, log schema and permissions ready |
| DEP-014 | Change-control route, maintenance windows and escalation conditions | Customer Change Owner | Any approved active activity or sensor change may be delayed | Confirm change process; passive-first approach remains default | Confirmed – process and required windows available |
| DEP-015 | Availability of Network, Security, PKI, Cloud and Application SMEs | Customer functional owners / Delivery Team leads | Reviews, validation and decisions may slip | Secure workshop slots and named role coverage | Confirmed – specialists identified and availability confirmed |
| DEP-016 | Timely customer decisions and approval from relevant control owners | Customer approval authorities | Readiness gates and dependent work may not proceed | Maintain decision log, due dates and escalation route | Confirmed – roles, authority and timelines clear |
| DEP-017 | Technical methodology and prerequisite review completed | Technical Lead; supporting specialists | Source validation and collection planning may be delayed | Record methodology review outcome and track any follow-up actions | Completed – EX-005 confirmed complete |
| DEP-018 | Confirmation of permitted discovery sources and collection methods | Customer Network / Service Owners; technical team | Collection checklist and discovery approach may remain unconfirmed | Record the validated source and collection-method outcome | Completed – EX-006 confirmed complete |
| DEP-019 | Evidence-handling procedure confirmation | Security Analyst and customer control owners | Evidence collection and transfer may be delayed | Track EX-007 and align with DEP-010 to DEP-012 | Completed – EX-007 completed and approved on 22-Dec-2026 (Delivery Manager confirmed) |
| DEP-020 | Dependencies between inventory, telemetry, certificate and configuration records | Customer source owners and technical specialists | Correlation may be incomplete or require manual validation | Identify join keys, data quality limits and fallback approach | Confirmed – correlation complete and validated (Delivery Manager confirmed) |
| DEP-021 | Data quality checks across source records (missing, duplicate, outdated and inconsistent information) | Customer source owners and technical specialists | Inaccurate or incomplete analysis may affect findings and coverage | Record data-quality checks, exceptions and treatment; retain detailed evidence in the customer-controlled environment | Confirmed – checks completed; no major gaps (Delivery Manager confirmed) |
| DEP-022 | Named ownership for each data source, including clarification, validation and issue resolution | Customer source owners and technical specialists | Questions or data issues may remain unresolved and affect delivery decisions | Maintain source-to-owner mapping and agreed escalation route in the controlled project records | Confirmed – all data sources have responsible owners (Delivery Manager confirmed) |
| DEP-023 | Operational approvals for planned discovery activities, including monitoring, access and required change windows | Customer operational and control owners | Discovery activity may be delayed or operate outside approved controls | Confirm and track approvals against the approved activity and change process | Completed – all required operational approvals confirmed (Delivery Manager confirmed for 22-Dec-2026) |


## Current delivery position – 22 December 2026

- DEP-001 – Scope boundaries: **Confirmed and documented**.
- DEP-002 – Network topology: **Received and accessible**.
- DEP-003 – Asset inventory / CMDB: **Confirmed complete and available**.
- DEP-004 – Application ownership and business criticality: **Received, validated and complete**.
- DEP-005 – Network telemetry and protocol metadata sources: **Available and access confirmed**.
- DEP-006 – Sensor placement and required network path coverage: **Confirmed and ready**.
- DEP-007 – Endpoint, configuration and cloud inventory sources: **All available and accessible**.
- DEP-008 – Certificate inventory, PKI and lifecycle records: **All available and accessible**.
- DEP-009 – Technical accounts, permissions and MFA: **All ready**.
- DEP-010 – Privacy, data classification and permitted evidence fields: **Confirmed and documented**.
- DEP-011 – Australia–New Zealand data residency and cross-border transfer: **Confirmed and documented; processing locations approved**.
- DEP-012 – Evidence retention, secure storage, transfer and deletion: **All confirmed and documented**.
- DEP-013 – SIEM export access, log schema and integration permissions: **All available and access confirmed**.
- DEP-014 – Change-control process and maintenance windows: **Confirmed; process and required windows available**.
- DEP-015 – SME availability: **All specialists identified and availability confirmed**.
- DEP-016 – Customer decisions and approvals: **Roles, authority and timelines confirmed**.
- T04.2 – Review permitted network scope and source-of-truth requirements: **Completed**, based on Delivery Manager confirmation.
- EX-005 – Review approved discovery methodology and technical prerequisites: **Completed**, based on Delivery Manager confirmation.
- EX-006 – Validate permitted discovery sources and collection methods: **Completed**, based on Delivery Manager confirmation.
- DEP-019 / EX-007 – Evidence handling, retention and secure transfer: **Completed and approved on 22 December 2026**, based on Delivery Manager confirmation.
- DEP-020 – Correlation between inventory, telemetry, certificate and configuration records: **Complete and validated**, based on Delivery Manager confirmation.
- DEP-021 – Data quality checks across source records: **Completed; no major gaps identified**, based on Delivery Manager confirmation.
- DEP-022 – Data source ownership: **All sources mapped to confirmed responsible owners**, based on Delivery Manager confirmation.
- DEP-023 – Operational approvals: **All required operational approvals confirmed**, based on Delivery Manager confirmation for 22 December 2026.
- All listed dependencies are confirmed available or complete. No current dependency is recorded as a blocker; reassess if a new constraint is reported.

## Daily PM review

For each dependency, check:
1. Is the required input clear?
2. Is an accountable customer or delivery owner identified?
3. Is there a required-by date linked to a task or milestone?
4. Is the dependency on the critical path?
5. Is a fallback or mitigation available?
6. Does it need escalation or a decision?

Update this register alongside the Execution Task Register, Daily Project Activity Log and RAID review. Do not publish customer names, asset identifiers, network details, credentials or restricted evidence here.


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
