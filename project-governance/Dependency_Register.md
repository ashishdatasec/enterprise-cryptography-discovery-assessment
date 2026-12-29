# Project Dependency Register

**Project:** Enterprise Cryptography Discovery & PQC Readiness  
**Status date:** 29 December 2026  
**Owner:** Delivery Manager / Project Manager

## Purpose and status rules

This register captures dependencies that may affect delivery. Items below are confirmed project dependencies and readiness inputs. Their statuses are based on Delivery Manager confirmation; detailed customer-controlled evidence remains in the authorised customer environment.

All readiness dependencies required for work through 3 January 2027 are confirmed and approved. Dependency records DEP-001 through DEP-023 are current as at 29 December 2026. Customer-controlled technical details and access information remain in the customer environment.

## Candidate dependencies to monitor

| ID | Dependency / required input | Dependency owner / source | Delivery impact if unavailable | PM action / control | Status |
|---|---|---|---|---|---|
| DEP-001 | Confirmed in-scope network segments and boundaries | Customer Network Owner | Discovery coverage and schedule may be affected | Completed and approved | Completed and approved |
| DEP-002 | Network source-of-truth and current network topology information | Customer Network Owner / Network Architect | Traffic paths and asset relationships may be unclear | Completed and approved | Completed and approved |
| DEP-003 | Asset inventory / CMDB extracts and data definitions | Customer Asset Owner / CMDB Owner | Asset reconciliation and coverage reporting may be delayed | Completed and approved | Completed and approved |
| DEP-004 | Application ownership and business criticality information | Application Portfolio Manager / Application Owners | Business-service mapping and risk prioritisation may be incomplete | Completed and approved | Completed and approved |
| DEP-005 | Approved network telemetry and protocol metadata sources | Customer Network / SOC | Passive discovery visibility may be limited | Completed and approved | Completed and approved |
| DEP-006 | Sensor placement, SPAN/TAP availability and network path coverage | Customer Network Owner | Passive monitoring may miss relevant traffic | Completed and approved | Completed and approved |
| DEP-007 | Approved endpoint, configuration and cloud inventory sources | Customer Platform / Cloud Owners | Non-network-visible cryptographic settings may be missed | Completed and approved | Completed and approved |
| DEP-008 | Certificate inventory, PKI and lifecycle records | Customer PKI / Certificate Owners | Certificate and key-property assessment may be incomplete | Completed and approved | Completed and approved |
| DEP-009 | Technical access accounts, least-privilege roles and MFA | Customer Access / IAM Owners | Collection and validation work may be delayed | Completed and approved | Completed and approved |
| DEP-010 | Privacy, data classification and permitted evidence fields | Customer Privacy / Legal / Security | Collection may need to be restricted or redesigned | Completed and approved | Completed and approved |
| DEP-011 | Data residency, cross-border transfer and approved processing locations for Australia and New Zealand | Customer Privacy / Security / Legal | Data movement or processing may be restricted | Completed and approved | Completed and approved |
| DEP-012 | Retention, secure storage, transfer and deletion requirements | Customer Security / Records Owner | Evidence handling and close-out may be delayed | Completed and approved | Completed and approved |
| DEP-013 | SIEM export access, log schema and integration permissions | Customer SOC / SIEM Owner | Correlation and monitoring coverage analysis may be limited | Completed and approved | Completed and approved |
| DEP-014 | Change-control route, maintenance windows and escalation conditions | Customer Change Owner | Any approved active activity or sensor change may be delayed | Completed and approved | Completed and approved |
| DEP-015 | Availability of Network, Security, PKI, Cloud and Application SMEs | Customer functional owners / Delivery Team leads | Reviews, validation and decisions may slip | Completed and approved | Completed and approved |
| DEP-016 | Timely customer decisions and approval from relevant control owners | Customer approval authorities | Readiness gates and dependent work may not proceed | Completed and approved | Completed and approved |
| DEP-017 | Technical methodology and prerequisite review completed | Technical Lead; supporting specialists | Source validation and collection planning may be delayed | Completed and approved | Completed and approved |
| DEP-018 | Confirmation of permitted discovery sources and collection methods | Customer Network / Service Owners; technical team | Collection checklist and discovery approach may remain unconfirmed | Completed and approved | Completed and approved |
| DEP-019 | Evidence-handling procedure confirmation | Security Analyst and customer control owners | Evidence collection and transfer may be delayed | Completed and approved | Completed and approved |
| DEP-020 | Dependencies between inventory, telemetry, certificate and configuration records | Customer source owners and technical specialists | Correlation may be incomplete or require manual validation | Completed and approved | Completed and approved |
| DEP-021 | Data quality checks across source records (missing, duplicate, outdated and inconsistent information) | Customer source owners and technical specialists | Inaccurate or incomplete analysis may affect findings and coverage | Completed and approved | Completed and approved |
| DEP-022 | Named ownership for each data source, including clarification, validation and issue resolution | Customer source owners and technical specialists | Questions or data issues may remain unresolved and affect delivery decisions | Completed and approved | Completed and approved |
| DEP-023 | Operational approvals for planned discovery activities, including monitoring, access and required change windows | Customer operational and control owners | Discovery activity may be delayed or operate outside approved controls | Completed and approved | Completed and approved |


## Current delivery position – 29 December 2026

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
- DEP-001 through DEP-016: Confirmed and approved.
- DEP-017 through DEP-023: Completed and approved.
- No dependency required for work through 3 January 2027 remains pending.

## Daily PM review

For each dependency, check:
1. Is the required input clear?
2. Is an accountable customer or delivery owner identified?
3. Is there a required-by date linked to a task or milestone?
4. Is the dependency on the critical path?
5. Is a fallback or mitigation available?
6. Does it need escalation or a decision?

Update this register alongside the Execution Task Register, Daily Project Activity Log and RAID review. Do not publish customer names, asset identifiers, network details, credentials or restricted evidence here.

## Change history

| Version | Date | Change |
|---|---|---|
| 1.1 | 29 December 2026 | Reconciled dependency readiness and execution-related dependencies through 3 January 2027; confirmed DEP-001–DEP-023 status. |
