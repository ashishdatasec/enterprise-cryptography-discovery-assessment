# Interview Preparation – Enterprise Cryptography Discovery & PQC Readiness

## 90-second project explanation
“I am leading a remote enterprise cryptography discovery and PQC readiness assessment for an Australian financial services organisation. The business challenge is that cryptographic usage information is spread across network, infrastructure, cloud, application and security records. The engagement is intended to build an evidence-based view of observable cryptographic usage, validate priority findings, assess risks and produce a prioritised PQC readiness roadmap.

I am the Delivery Manager / Project Manager. I lead a seven-role team and own the integrated plan, schedule, RAID, customer governance, stakeholder communication, decisions, deliverable tracking, reporting and final delivery-quality approval. The Technical Lead and specialist engineers/SMEs own technical discovery and specialist conclusions. The engagement has a 12-week delivery period followed by three weeks of on-demand hypercare and operational handover. The scope is discovery and assessment, not PQC implementation.”

## Likely HR questions

**Q: What is your role?**  
A: I lead delivery end to end: planning, schedule, team coordination, governance, RAID, customer communication, dependencies, decisions, reporting and deliverable quality. I rely on the Technical Lead and specialists for technical findings.

**Q: How large is the team?**  
A: Seven Delivery Partner roles. Customer-side service owners and approvers are stakeholders/dependencies, not part of that delivery-team count.

**Q: Is this a local or international engagement?**  
A: The customer operates in Australia only. The Delivery Partner manages the engagement remotely.

**Q: What is the duration?**  
A: Twelve weeks of delivery from 21 December 2026 to 14 March 2027, followed by three weeks of hypercare and operational handover through 4 April 2027.

**Q: What has been completed so far?**  
A: Pre-sales/business analysis, customer kickoff, T01–T04 governance/readiness work packages, and execution mobilisation tasks EX-001 to EX-004 are recorded as completed. The rest of the execution work is ongoing/planned and must be described using the current task register.

## Likely hiring-manager questions

**Q: How do you manage technical delivery when you are not the hands-on specialist?**  
A: I establish clear ownership, acceptance criteria, dependencies and review gates. Specialists produce the technical work; the Technical Lead performs first-line technical review; I ensure scope alignment, delivery quality, decisions, risks and readiness for customer submission.

**Q: How do you control production risk?**  
A: The approach is passive-first. Active scanning, expanded collection or production changes require written customer authorisation and applicable change control. Data handling follows customer-approved privacy, retention and evidence rules.

**Q: How do you handle incomplete discovery evidence?**  
A: I ensure findings distinguish observed, configuration-derived, owner-confirmed and inferred evidence. Unknown or unobserved is not reported as compliant or risk-free. Gaps and exceptions are recorded for review.

**Q: What is the project outcome?**  
A: The target outcome is a validated cryptographic inventory, coverage and visibility-gap view, risk assessment and prioritised PQC readiness roadmap. Since delivery is ongoing, I would not claim these final outputs are already completed.

## Technical concepts a Project Manager should explain
- **Cryptographic inventory:** a record of where cryptographic protocols, algorithms, certificates and dependencies are used, with evidence source and confidence.
- **TLS:** protocol used to protect data in transit; discovery may identify versions, cipher suites and observable handshake metadata.
- **PKI:** processes and systems used to issue, manage, validate and revoke digital certificates.
- **PQC readiness:** understanding where current cryptography is used, identifying dependencies and planning future migration; it does not mean implementing PQC in this engagement.
- **Passive vs active discovery:** passive collection analyses approved telemetry/metadata; active scanning interacts with systems and requires explicit authorisation and operational controls.
- **Evidence confidence:** observed, configuration-derived, owner-confirmed or inferred; a network observation alone does not prove every algorithm used by an application.

## Do not claim
- Do not say the final inventory, risk assessment or roadmap is complete while delivery is ongoing.
- Do not quote customer employee, office, application, device or internet-facing asset counts.
- Do not claim to have personally configured Zeek, sensors, SIEM integrations or cryptographic controls unless that is genuinely your work.
- Do not describe this as PQC implementation, penetration testing or a full source-code audit.
- Do not disclose customer identity, approval records, network details or sensitive evidence.
