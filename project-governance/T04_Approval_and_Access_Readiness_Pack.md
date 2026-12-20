# T04 – Network, Asset Access, Privacy, Monitoring & Change Approval Pack

**Document status:** Prepared for customer-specific completion and approval  
**WBS:** T04  
**Version:** 0.2 – Status updated  
**Purpose:** Capture the network and asset scope, access needs, privacy controls, monitoring permissions and change approvals required before any discovery activity begins.

> **Important:** This is a planning template, not evidence that access or approvals have been requested, granted or accepted. All customer-specific identifiers, owners, dates, tools and approval references must be completed by the authorised customer representatives. No production activity is authorised by this document.

## 1. Previous milestone status

| WBS / deliverable | Status | Basis |
|---|---|---|
| T01 – Kick-off and governance activities | **Completed** | Confirmed by Project Manager |
| T02 – Business requirements / BRD | **Completed – Approved** | BRD approval confirmed by Project Manager |
| T03 – Scope definition and sign-off | **Completed – Signed** | Signed scope document confirmed by Project Manager |

These milestones are complete. Do not show them as pending. Supporting customer-confidential evidence remains outside this public repository.

## 2. T04 approval summary

| Approval area | What must be confirmed | Status |
|---|---|---|
| Network and asset scope | In-scope network zones, asset groups, exclusions and owners | Pending customer confirmation |
| Network / system access | Approved access method, source, destination, privileges and validity | Pending customer approval |
| Privacy and data handling | Permitted data, purpose, location, retention, masking and sharing | Pending customer approval |
| Monitoring approach | Passive collection method, sensor locations, telemetry and monitoring boundaries | Pending technical and customer approval |
| Change management | Change records, maintenance windows, impact review, rollback and approvals | Pending customer approval |

## 3. Network scope register

Complete one row for each customer-confirmed network segment or zone. Do not enter guessed CIDRs, VLANs, hostnames or IP addresses.

| Ref | Network / zone category to validate | Customer network name / ID | Location / environment | In-scope? | Network owner | Evidence / approval reference |
|---|---|---|---|---|---|---|
| NET-01 | Corporate user network | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-02 | Data centre / server network | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-03 | Application / middleware network | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-04 | Internet-facing / DMZ network | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-05 | Branch / office networks | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-06 | Cloud / hosted network environments in agreed scope | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-07 | Network management / infrastructure zone | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |
| NET-08 | Third-party / partner connectivity, if in scope | To be confirmed | To be confirmed | To be confirmed | To be assigned | Pending |

**Customer confirmation required:** final segment list, CIDR/VLAN references in the restricted customer environment, in-scope locations, exclusions, business criticality, network owner and approval evidence.

## 4. Asset inventory and access requirement register

The following are asset groups to validate against the agreed discovery scope. They are not a verified asset inventory.

| Ref | Asset group | Examples / expected inventory fields | Access or evidence need | Owner | Status |
|---|---|---|---|---|---|
| AST-01 | Network devices | Routers, switches, firewalls, load balancers; asset ID, vendor/model, OS/firmware, location | Approved read-only configuration / inventory export, where permitted | Network team | To be confirmed |
| AST-02 | Business applications | Application ID, service owner, environment, hosting location, dependencies | Application inventory and approved configuration / certificate metadata | Application owners | To be confirmed |
| AST-03 | Internet-facing applications | DNS/service identifier, endpoint owner, TLS termination point, certificate reference | Approved endpoint and certificate metadata; no private keys | Application / perimeter team | To be confirmed |
| AST-04 | Servers and platforms | Host/asset ID, OS, role, environment, owner | Approved inventory and relevant crypto configuration metadata | Infrastructure team | To be confirmed |
| AST-05 | Load balancers / reverse proxies | Device/service ID, VIP or service reference, TLS profile owner | Read-only TLS policy / certificate metadata, if approved | Network / platform team | To be confirmed |
| AST-06 | Certificate services / PKI | CA/service name, certificate inventory reference, lifecycle owner | Certificate metadata and policy documents only; never private keys | PKI / security team | To be confirmed |
| AST-07 | Cloud assets in agreed scope | Account/subscription/project reference, service, region, owner | Approved inventory/configuration export through customer-controlled process | Cloud team | To be confirmed |
| AST-08 | Third-party connections | Partner/service name, connection owner, interface type | Approved connection inventory and relevant metadata | Vendor / service owner | To be confirmed |

**Minimum inventory fields:** unique asset reference, asset type, business/service owner, technical owner, environment, location, criticality, network zone, discovery inclusion decision, evidence source, last-verified date and exception/exclusion reason.

## 5. Access request matrix

For every approved source, record the exact target, purpose and least-privilege access. Prefer customer-generated exports or read-only access over direct system access.

| Ref | Access requirement | Requested method (subject to approval) | Privilege boundary | Request owner | Approval / expiry |
|---|---|---|---|---|---|
| ACC-01 | Network topology and asset inventory | Customer-provided export / approved CMDB view | Read-only; agreed fields only | Customer network / CMDB owner | Pending |
| ACC-02 | Network device crypto configuration metadata | Customer-generated configuration extract or approved read-only view | No configuration changes | Network device owner | Pending |
| ACC-03 | Application and service inventory | Customer-provided inventory / approved application register | Read-only; agreed fields only | Application portfolio owner | Pending |
| ACC-04 | TLS endpoint and certificate metadata | Approved scan output or customer-provided metadata | Metadata only; no private keys | PKI / application owner | Pending |
| ACC-05 | Passive network telemetry | Customer-approved SPAN/TAP feed or existing telemetry export | Passive observation only; approved segments and time window | Network security owner | Pending |
| ACC-06 | Cloud inventory/configuration evidence | Customer-controlled export or read-only role, if approved | Explicitly scoped, read-only permissions | Cloud platform owner | Pending |
| ACC-07 | Supporting logs / SIEM metadata, if required | Approved export or restricted read-only view | Minimum necessary fields and retention | SOC / SIEM owner | Pending |

For each access request, capture: request/ticket ID, named role (not personal name in this public repository), source and destination, environment, business purpose, data fields, access method, privilege, start/end date, MFA / jump-host requirements, logging, approver role, approval evidence and revocation confirmation.

## 6. Privacy and data-handling approval checklist

Customer Privacy / Data Protection and Security representatives must confirm each item before relevant data is collected or transferred.

| Ref | Approval question / control | Required confirmation | Status |
|---|---|---|---|
| PRI-01 | Purpose and lawful / internal basis | Documented purpose and customer-approved basis for processing | Pending |
| PRI-02 | Data minimisation | Exact metadata fields required; exclude unrelated personal or business data | Pending |
| PRI-03 | Packet payloads | Confirm payload capture is out of scope unless separately assessed and explicitly authorised | Pending |
| PRI-04 | Personal / sensitive data | Identify whether any such data could appear in telemetry and define filtering / masking | Pending |
| PRI-05 | Data location and residency | Approved collection, storage, processing and support locations | Pending |
| PRI-06 | Cross-border access / transfer | Confirm whether any cross-border access or transfer is permitted and required approvals | Pending |
| PRI-07 | Retention and deletion | Approved retention period, deletion method and evidence | Pending |
| PRI-08 | Encryption and secure transfer | Approved transfer channel, encryption requirements and key ownership | Pending |
| PRI-09 | Repository and reporting | Confirm only sanitised, non-customer-identifying information may enter this repository | Pending |
| PRI-10 | Incident handling | Notification route and escalation requirements for accidental exposure | Pending |

**Prohibited from this repository:** customer names, personal names, real IPs/CIDRs, hostnames, credentials, secrets, private keys, raw packet captures, production configurations and confidential evidence.

## 7. Monitoring approval checklist

| Ref | Monitoring item | Required decision / evidence | Status |
|---|---|---|---|
| MON-01 | Monitoring objective | Customer-approved discovery objectives and permitted metadata | Pending |
| MON-02 | Collection method | Passive SPAN/TAP, existing telemetry or customer-provided exports; technical owner to recommend | Pending |
| MON-03 | Sensor / collector placement | Approved locations and network segments; design sign-off required | Pending |
| MON-04 | Traffic boundaries | Explicit allowlist of segments, exclusions and observation window | Pending |
| MON-05 | Data fields | Approved protocol / connection / TLS metadata fields and filtering | Pending |
| MON-06 | Performance and resilience | Capacity, packet loss, fail-open/fail-closed considerations and operational impact assessed by network specialists | Pending |
| MON-07 | Monitoring operations | SOC/NOC visibility, alerting expectations and escalation route | Pending |
| MON-08 | Validation | Customer-approved test method and acceptance criteria | Pending |
| MON-09 | Stop conditions | Stop procedure for unexpected impact, sensitive data exposure or scope breach | Pending |

No sensor deployment, SPAN/TAP configuration or traffic collection may begin solely on the basis of this checklist.

## 8. Change approval checklist

Use the customer's formal change-management process for any activity that changes network, system or monitoring configuration.

| Ref | Change control item | Required evidence | Status |
|---|---|---|---|
| CHG-01 | Change classification | Customer change category and risk level | Pending |
| CHG-02 | Change record | Approved customer change / work order ID | Pending |
| CHG-03 | Technical implementation plan | Reviewed plan from responsible technical owner | Pending |
| CHG-04 | Impact and risk assessment | Availability, performance, security and service impact | Pending |
| CHG-05 | Maintenance window | Customer-approved date/time and affected services | Pending |
| CHG-06 | Rollback / stop plan | Tested or reviewed rollback and stop criteria | Pending |
| CHG-07 | Stakeholder communication | Required notices and operational coordination | Pending |
| CHG-08 | Authorisation | Required change authority / CAB approval evidence | Pending |
| CHG-09 | Post-change validation | Customer-defined checks and acceptance evidence | Pending |
| CHG-10 | Closure | Change outcome, exceptions and closure approval | Pending |

## 9. Dependencies and decision log

| ID | Dependency / decision | Required from | Needed before | Status |
|---|---|---|---|---|
| DEP-01 | Confirm in-scope network segments and exclusions | Customer Network Owner | Any network discovery / monitoring | Open |
| DEP-02 | Confirm asset inventory sources and owners | CMDB / Infrastructure / Application owners | Inventory baseline | Open |
| DEP-03 | Approve access method and least-privilege boundaries | System / Network owners and Security | Any access | Open |
| DEP-04 | Approve privacy and data-handling conditions | Privacy / Data Protection / Security | Any data collection or transfer | Open |
| DEP-05 | Approve monitoring design and collection boundaries | Network Security / SOC / relevant technical authority | Any telemetry collection | Open |
| DEP-06 | Approve change records and maintenance window, where changes are needed | Change Manager / CAB | Any configuration change | Open |

## 10. T04 exit criteria

T04 may be proposed for closure only when the project team has the following evidence, as applicable to the agreed scope:

- Customer-confirmed network and asset scope, including exclusions and owners.
- Access requests approved, scoped, time-bound and recorded; or explicitly documented as not required.
- Privacy and data-handling decisions recorded with approval references.
- Monitoring approach reviewed and approved by the relevant customer authorities.
- Change-management route, required approvals and stop / rollback requirements documented.
- Open dependencies, exceptions and residual risks assigned an owner and due date.
- Customer acceptance / sign-off evidence recorded.

**Current T04 status:** Preparation pack created. Customer-specific network/asset details and the required access, privacy, monitoring and change approvals remain pending confirmation/approval. T01–T03 are completed.

## 11. Document control

| Field | Value |
|---|---|
| Document owner | Project Manager |
| Reviewers | Customer Network, Infrastructure, Application, Security, Privacy and Change representatives (as applicable) |
| Approval authority | To be confirmed by customer |
| Version | 0.2 |
| Status | Working template – not approved |
| Next update | After customer scope workshop / approval responses |

