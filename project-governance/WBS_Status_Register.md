# WBS Status Register – Current Project Baseline

**Version:** 1.0  
**Status basis:** Project Manager confirmation received 20 December 2026  
**Purpose:** Single status reference for the portfolio / demonstration repository. Customer-confidential evidence is retained outside this public repository.

## WBS status

| WBS | Activity / deliverable | Current status | Status basis / evidence note |
|---|---|---|---|
| T01 | Kick-off and governance activities | **COMPLETED** | Project Manager confirmed the kick-off meeting and T01 activities are complete. |
| T02 | Business requirements and BRD | **COMPLETED – APPROVED** | Project Manager confirmed BRD approval. |
| T03 | Scope definition and sign-off | **COMPLETED – SIGNED** | Project Manager confirmed the signed scope document is complete. |
| T04 | Network, asset, access, privacy, monitoring and change readiness | **IN PROGRESS – DOCUMENTATION PREPARED; CUSTOMER CONFIRMATIONS / APPROVALS PENDING** | T04 readiness pack has been prepared. Customer-specific network/asset details, access permissions, privacy decisions, monitoring approvals and any required change approvals are not yet evidenced here. |

## T04 sub-register

| Ref | Deliverable / decision | Status |
|---|---|---|
| NET-01 to NET-08 | Customer-specific network segments, locations, exclusions and owners | **PENDING CUSTOMER CONFIRMATION** |
| AST-01 to AST-08 | Customer-specific asset inventory, owners and discovery inclusion | **PENDING CUSTOMER CONFIRMATION** |
| ACC-01 to ACC-07 | Access method, scope, least privilege, approvals and expiry | **PENDING APPROVAL / CONFIRMATION** |
| PRI-01 to PRI-10 | Privacy and data-handling decisions | **PENDING APPROVAL** |
| MON-01 to MON-09 | Monitoring method, boundaries, sensor placement and stop conditions | **PENDING TECHNICAL REVIEW / CUSTOMER APPROVAL** |
| CHG-01 to CHG-10 | Change records, impact review, window, rollback and authorisation | **PENDING WHERE APPLICABLE** |

## Status rules

- T01, T02 and T03 are completed and must not be shown as pending or not started in project status summaries.
- Pending entries in the T04 readiness pack apply only to T04 customer-specific scope, access and approvals. They do not reopen T01–T03.
- A document template being prepared does not mean the related customer approval or technical configuration is complete.
- Do not claim network access, sensor configuration, monitoring activation, production change or customer approval unless the corresponding evidence exists.
- Store customer-identifying details, real network identifiers, asset names, tickets, credentials, configurations and approval evidence in the authorised customer environment, not this public repository.

## Repository alignment note

This register is the current status correction for the WBS. The existing DOCX Delivery Plan & RACI remains a legacy planning artefact until its corresponding status cells are revised and re-uploaded. Do not treat old status wording in that DOCX as overriding the confirmed WBS status above.
