# Annex D. Crosswalk to public frameworks (informative)

Part of the [Agent Access Standard v2.0](agent-access-standard-v2.md).

This annex is informative. It shows where each requirement in this standard overlaps with controls in widely used public frameworks, so a team that already works to one of them can reuse its evidence.

Meeting this standard does not require adopting any of these frameworks, and meeting a mapped control does not by itself meet the requirement.

Each match was checked against the source's current published text on the access date in "Sources checked." ISO/IEC entries are listed for reference only.

**How to read the Match column**

- **Full:** the control requires essentially what the requirement requires, applied to agents.
- **Partial:** the control covers part of the requirement. The rest needs its own evidence.
- **Related:** the topic overlaps, but the control does not require what the requirement requires.

Matches are conservative: no mapping below is rated full.

ISO/IEC 42001:2023 and ISO/IEC 27001:2022 entries were checked against the standards' full control text and are rated related at most, because their controls set management-system expectations and do not specify the agent-level mechanism each requirement asks for. CISA Zero Trust Maturity Model entries are rated at pillar, function or capability level only.

For NIST AI RMF, NIST AI 600-1, NIST SP 800-207 and CISA entries, the Title column summarizes the source text in a few words; it is not the source's own wording.

AIUC-1 entries were checked against the AIUC-1 workbook, October 2026 version. AIUC-1 certifies organizations that build or run agents. A row here shows overlap only, and meeting this standard is not AIUC-1 certification.

For NIST SP 800-53 rows, the SP 800-171 column maps the control to NIST SP 800-171 security requirements; rows from other sources leave it blank. It is a mapping only. It does not claim that this standard, or a team that meets it, satisfies SP 800-171 or a CMMC assessment. Rev 2 numbers come from SP 800-171 Rev 2 Appendix D, the revision CMMC Level 2 assesses against; that appendix lists SP 800-53 Rev 4 control numbers. Rev 3 numbers, in parentheses, come from SP 800-171 Rev 3 Appendix C. An asterisk means Appendix D lists only the base control, not this enhancement. "None" means no Rev 2 requirement maps, and "No equivalent" means neither revision has a matching requirement.

## Requirement 1. Keep secrets away from the agent

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | IA-5 | Authenticator Management | Partial | 3.5.1, 3.5.2 (03.05.12) |
| NIST SP 800-53 Rev 5 | IA-5(7) | No Embedded Unencrypted Static Authenticators | Partial | 3.5.1, 3.5.2* |
| NIST SP 800-53 Rev 5 | IA-5(18) | Password Managers | Partial | 3.5.1, 3.5.2* |
| NIST SP 800-53 Rev 5 | IA-5(6) | Protection of Authenticators | Partial | 3.5.1, 3.5.2* |
| NIST SP 800-53 Rev 5 | IA-13 | Identity Providers and Authorization Servers | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | IA-5(13) | Expiration of Cached Authenticators | Related | 3.5.1, 3.5.2* |
| NIST SP 800-53 Rev 5 | SC-12 | Cryptographic Key Establishment and Management | Related | 3.13.10 (03.13.10) |
| NIST SP 800-53 Rev 5 | SI-4 | System Monitoring | Related | 3.14.6, 3.14.7 (03.14.06) |
| NIST SP 800-53 Rev 5 | SC-28 | Protection of Information at Rest | Related | 3.13.16 (03.13.08) |
| OWASP Top 10 for LLM Applications 2026 | LLM08:2026 | Hidden Context Exposure | Partial |  |
| OWASP Top 10 for LLM Applications 2026 | LLM02:2026 | Sensitive Information Disclosure | Related |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI03 | Identity and Privilege Abuse | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI10 | Rogue Agents | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T9 | Identity Spoofing & Impersonation / Agent Identity Compromise | Partial |  |
| ISO/IEC 27001:2022 | Annex A 5.17 | Authentication information | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.5 | Secure authentication | Related |  |
| AIUC-1 | A008 | Prevent leakage of credentials and secrets (AIUC-1 applies it to code-generation agents) | Partial |  |
| AIUC-1 | B008 | Protect AI system deployment environment | Related |  |

## Requirement 2. Every agent has its own identity and an owner

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | IA-4 | Identifier Management | Partial | 3.5.5, 3.5.6 (03.05.05) |
| NIST SP 800-53 Rev 5 | IA-9 | Service Identification and Authentication | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | AC-2 | Account Management | Partial | 3.1.1, 3.1.2 (03.01.01) |
| NIST SP 800-53 Rev 5 | CM-8(4) | Accountability Information | Partial | 3.4.1, 3.4.2* |
| NIST SP 800-53 Rev 5 | IA-13 | Identity Providers and Authorization Servers | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | AC-2(1) | Automated System Account Management | Partial | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-2(12) | Account Monitoring for Atypical Usage | Partial | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-2(9) | Restrictions on Use of Shared and Group Accounts | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | CM-8 | System Component Inventory | Related | 3.4.1, 3.4.2 (03.04.10) |
| NIST SP 800-53 Rev 5 | PS-4 | Personnel Termination | Related | 3.9.1, 3.9.2 (03.09.02) |
| NIST SP 800-53 Rev 5 | PS-5 | Personnel Transfer | Related | 3.9.1, 3.9.2 (03.09.02) |
| NIST AI RMF 1.0 | GOVERN 1.6 | AI system inventory | Partial |  |
| NIST AI RMF 1.0 | GOVERN 1.7 | Decommissioning processes in place | Related |  |
| NIST AI RMF 1.0 | GOVERN 2.1 | Roles and responsibilities documented | Related |  |
| NIST AI 600-1 | GV-1.6-003 | Inventory records human oversight roles | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI03 | Identity and Privilege Abuse | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI07 | Insecure Inter-Agent Communication | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T9 | Identity Spoofing & Impersonation / Agent Identity Compromise | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T13 | Rogue Agents in Multi-Agent Systems | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T16 | Insecure Inter-Agent Protocol Abuse | Related |  |
| CISA Zero Trust Maturity Model v2.0 | Identity pillar, Automation and Orchestration capability | Identity onboarding, offboarding and disabling | Related |  |
| ISO/IEC 42001:2023 | Annex A A.3.2 | AI roles and responsibilities | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.16 | Identity management | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.9 | Inventory of information and other associated assets | Related |  |
| AIUC-1 | A003 | Limit AI agent data access | Related |  |

## Requirement 3. Access is granted specifically and recorded

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | AC-2 | Account Management | Partial | 3.1.1, 3.1.2 (03.01.01) |
| NIST SP 800-53 Rev 5 | AC-3 | Access Enforcement | Partial | 3.1.1, 3.1.2 (03.01.02) |
| NIST SP 800-53 Rev 5 | AC-6(7) | Review of User Privileges | Partial | 3.1.5* (03.01.05) |
| NIST SP 800-53 Rev 5 | AC-24 | Access Control Decisions | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | CM-3 | Configuration Change Control | Related | 3.4.3 (03.04.03) |
| NIST SP 800-53 Rev 5 | AC-3(13) | Attribute-based Access Control | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-2(4) | Automated Audit Actions | Related | 3.1.1, 3.1.2* |
| NIST SP 800-207 | Sec. 3 | Policy engine, policy administrator and policy enforcement point | Partial |  |
| NIST SP 800-207 | Sec. 2.1, tenet 4 | Access set by dynamic policy | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T3 | Privilege Compromise | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T14 | Human Attacks on Multi-Agent Systems | Related |  |
| CISA Zero Trust Maturity Model v2.0 | Identity pillar, Access Management function | Tailored access | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.18 | Access rights | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.15 | Access control | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.3 | Information access restriction | Related |  |
| AIUC-1 | A003 | Limit AI agent data access | Partial |  |
| AIUC-1 | B006 | Prevent unauthorized AI agent actions | Partial |  |
| AIUC-1 | B007 | Enforce user access privileges to AI systems | Partial |  |
| AIUC-1 | E004 | Assign accountability | Related |  |
| AIUC-1 | E008 | Review internal processes | Related |  |

## Requirement 4. Start read-only, never beyond the principal

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | AC-6 | Least Privilege | Partial | 3.1.5 (03.01.05) |
| NIST SP 800-53 Rev 5 | AC-6(7) | Review of User Privileges | Partial | 3.1.5* (03.01.05) |
| NIST SP 800-53 Rev 5 | AC-6(10) | Prohibit Non-privileged Users from Executing Privileged Functions | Partial | 3.1.7 (03.01.07) |
| NIST SP 800-53 Rev 5 | SC-4 | Information in Shared System Resources | Partial | 3.13.4 (03.13.04) |
| NIST SP 800-53 Rev 5 | AC-2(6) | Dynamic Privilege Management | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | CM-7 | Least Functionality | Related | 3.4.6 (03.04.06) |
| NIST SP 800-53 Rev 5 | SC-39 | Process Isolation | Related | No equivalent |
| NIST SP 800-53 Rev 5 | AC-3(13) | Attribute-based Access Control | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | SC-5 | Denial-of-service Protection | Related | No equivalent |
| NIST SP 800-207 | Sec. 2.1, tenet 3 | Per-session access, least privilege for the task | Partial |  |
| OWASP Top 10 for LLM Applications 2026 | LLM03:2026 | Excessive Agency | Partial |  |
| OWASP Top 10 for LLM Applications 2026 | LLM06:2026 | Unbounded Consumption | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI02 | Tool Misuse and Exploitation | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI03 | Identity and Privilege Abuse | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI08 | Cascading Failures | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI06 | Memory and Context Poisoning | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T2 | Tool Misuse | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T3 | Privilege Compromise | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T4 | Resource Overload | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T1 | Memory Poisoning | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T14 | Human Attacks on Multi-Agent Systems | Related |  |
| CISA Zero Trust Maturity Model v2.0 | Applications and Workloads pillar, Application Access function | Least-privilege application access | Related |  |
| ISO/IEC 42001:2023 | Annex A A.9.4 | Intended use of the AI system | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.2 | Privileged access rights | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.3 | Information access restriction | Related |  |
| AIUC-1 | A003 | Limit AI agent data access | Partial |  |
| AIUC-1 | B006 | Prevent unauthorized AI agent actions | Partial |  |
| AIUC-1 | D003 | Restrict unsafe tool calls | Partial |  |
| AIUC-1 | A005 | Prevent cross-customer data exposure | Related |  |
| AIUC-1 | B007 | Enforce user access privileges to AI systems | Related |  |

## Requirement 5. Every grant ends

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | AC-2(2) | Automated Temporary and Emergency Account Management | Partial | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-2(3) | Disable Accounts | Partial | 3.1.1, 3.1.2* (03.01.01) |
| NIST SP 800-53 Rev 5 | IA-5(13) | Expiration of Cached Authenticators | Related | 3.5.1, 3.5.2* |
| NIST SP 800-53 Rev 5 | AC-3(8) | Revocation of Access Authorizations | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-12 | Session Termination | Related | 3.1.11 (03.01.11) |
| NIST SP 800-53 Rev 5 | AC-6(7) | Review of User Privileges | Related | 3.1.5* (03.01.05) |
| NIST SP 800-207 | Sec. 2.1, tenet 3 | Per-session access, least privilege for the task | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI02 | Tool Misuse and Exploitation | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI03 | Identity and Privilege Abuse | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI08 | Cascading Failures | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T3 | Privilege Compromise | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T9 | Identity Spoofing & Impersonation / Agent Identity Compromise | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.18 | Access rights | Related |  |
| AIUC-1 | A003 | Limit AI agent data access | Related |  |

## Requirement 6. Data goes only to approved endpoints

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | SA-9 | External System Services | Partial | None (03.16.03) |
| NIST SP 800-53 Rev 5 | SA-9(5) | Processing, Storage, and Service Location | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | AC-4 | Information Flow Enforcement | Partial | 3.1.3 (03.01.03) |
| NIST SP 800-53 Rev 5 | SA-9(1) | Risk Assessments and Organizational Approvals | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | SI-7 | Software, Firmware, and Information Integrity | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | CM-7(5) | Authorized Software — Allow-by-exception | Partial | 3.4.8 (03.04.08) |
| NIST SP 800-53 Rev 5 | SC-7(8) | Route Traffic to Authenticated Proxy Servers | Partial | 3.13.1, 3.13.2, 3.13.5* |
| NIST SP 800-53 Rev 5 | CM-3 | Configuration Change Control | Partial | 3.4.3 (03.04.03) |
| NIST SP 800-53 Rev 5 | SA-9(2) | Identification of Functions, Ports, Protocols, and Services | Related | No equivalent |
| NIST SP 800-53 Rev 5 | CM-14 | Signed Components | Related | No equivalent |
| NIST SP 800-53 Rev 5 | SC-7(10) | Prevent Exfiltration | Related | 3.13.1, 3.13.2, 3.13.5* |
| NIST SP 800-53 Rev 5 | SR-6 | Supplier Assessments and Reviews | Related | None (03.11.01) |
| NIST SP 800-53 Rev 5 | SR-3 | Supply Chain Controls and Processes | Related | None (03.17.03) |
| NIST SP 800-53 Rev 5 | AC-20 | Use of External Systems | Related | 3.1.20 (03.01.20) |
| NIST AI RMF 1.0 | MANAGE 3.1 | Third-party AI risks monitored and controlled | Partial |  |
| NIST AI RMF 1.0 | GOVERN 6.1 | Policies for third-party AI risks | Partial |  |
| NIST AI RMF 1.0 | MANAGE 3.2 | Pre-trained models monitored | Related |  |
| NIST AI 600-1 | GV-6.1-007 | Inventory third parties; keep approved GAI provider lists | Partial |  |
| NIST AI 600-1 | GV-6.1-009 | Due diligence on GAI vendors, tools, APIs and providers | Partial |  |
| OWASP Top 10 for LLM Applications 2026 | LLM04:2026 | Supply Chain | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI04 | Agentic Supply Chain Vulnerabilities | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T17 | Supply Chain Compromise | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T13 | Rogue Agents in Multi-Agent Systems | Related |  |
| ISO/IEC 42001:2023 | Annex A A.10.2 | Allocating responsibilities | Related |  |
| ISO/IEC 42001:2023 | Annex A A.10.3 | Suppliers | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.23 | Information security for use of cloud services | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.19 | Information security in supplier relationships | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.21 | Managing information security in the information and communication technology (ICT) supply chain | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.22 | Monitoring, review and change management of supplier services | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.32 | Change management | Related |  |
| AIUC-1 | E011 | Record processing locations | Partial |  |
| AIUC-1 | B006 | Prevent unauthorized AI agent actions | Partial |  |
| AIUC-1 | E006 | Conduct vendor and model due diligence | Related |  |
| AIUC-1 | A004 | Protect IP & trade secrets | Related |  |
| AIUC-1 | E004 | Assign accountability | Related |  |

## Requirement 7. A person approves high-impact actions

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | AU-10 | Non-repudiation | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | AC-3(2) | Dual Authorization | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-5 | Separation of Duties | Related | 3.1.4 (03.01.04) |
| NIST SP 800-53 Rev 5 | IA-11 | Re-authentication | Related | None (03.05.01) |
| NIST SP 800-53 Rev 5 | SC-11 | Trusted Path | Related | No equivalent |
| NIST AI RMF 1.0 | MAP 3.5 | Human oversight processes defined | Partial |  |
| NIST AI RMF 1.0 | GOVERN 3.2 | Roles for human-AI configurations and oversight defined | Partial |  |
| OWASP Top 10 for LLM Applications 2026 | LLM03:2026 | Excessive Agency | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI02 | Tool Misuse and Exploitation | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI03 | Identity and Privilege Abuse | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI09 | Human-Agent Trust Exploitation | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI01 | Agent Goal Hijack | Related |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI05 | Unexpected Code Execution | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T7 | Misaligned & Deceptive Behaviors | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T10 | Overwhelming Human in the Loop | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T6 | Intent Breaking & Goal Manipulation | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T11 | Unexpected RCE and Code Attacks | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T15 | Human Manipulation | Related |  |
| ISO/IEC 42001:2023 | Annex A A.9.2 | Processes for responsible use of AI systems | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.3 | Segregation of duties | Related |  |
| AIUC-1 | D003 | Restrict unsafe tool calls | Partial |  |
| AIUC-1 | C005 | Prevent agent-specific high risk outputs | Related |  |
| AIUC-1 | C007 | Flag high risk outputs for human review | Related |  |

## Requirement 8. Logs tell the agent from the person

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | IA-2 | Identification and Authentication (Organizational Users) | Partial | 3.5.1, 3.5.2 (03.05.01) |
| NIST SP 800-53 Rev 5 | AU-3 | Content of Audit Records | Partial | 3.3.1, 3.3.2 (03.03.02) |
| NIST SP 800-53 Rev 5 | AU-3(1) | Additional Audit Information | Partial | 3.3.1, 3.3.2 (03.03.02) |
| NIST SP 800-53 Rev 5 | AU-9 | Protection of Audit Information | Partial | 3.3.8 (03.03.08) |
| NIST SP 800-53 Rev 5 | AU-11 | Audit Record Retention | Partial | 3.3.1, 3.3.2 (03.03.03) |
| NIST SP 800-53 Rev 5 | AU-2 | Event Logging | Partial | 3.3.1, 3.3.2 (03.03.01) |
| NIST SP 800-53 Rev 5 | AU-12 | Audit Record Generation | Partial | 3.3.1, 3.3.2 (03.03.03) |
| NIST SP 800-53 Rev 5 | SI-4(5) | System-generated Alerts | Partial | 3.14.6, 3.14.7* |
| NIST SP 800-53 Rev 5 | AU-6 | Audit Record Review, Analysis, and Reporting | Partial | 3.3.1, 3.3.2 (03.03.05) |
| NIST SP 800-53 Rev 5 | AC-2(12) | Account Monitoring for Atypical Usage | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AU-10 | Non-repudiation | Related | No equivalent |
| NIST SP 800-53 Rev 5 | AU-16 | Cross-organizational Audit Logging | Related | No equivalent |
| NIST SP 800-53 Rev 5 | AC-6(9) | Log Use of Privileged Functions | Related | 3.1.7 (03.01.07) |
| NIST AI RMF 1.0 | MANAGE 4.1 | Post-deployment monitoring plans in place | Related |  |
| OWASP Top 10 for LLM Applications 2026 | LLM03:2026 | Excessive Agency | Related |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI10 | Rogue Agents | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI02 | Tool Misuse and Exploitation | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T8 | Repudiation & Untraceability | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T2 | Tool Misuse | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T16 | Insecure Inter-Agent Protocol Abuse | Related |  |
| CISA Zero Trust Maturity Model v2.0 | Identity pillar, Visibility and Analytics capability | Identity activity logs and their analysis | Related |  |
| ISO/IEC 42001:2023 | Annex A A.6.2.8 | AI system recording of event logs | Related |  |
| ISO/IEC 42001:2023 | Annex A A.6.2.6 | AI system operation and monitoring | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.15 | Logging | Related |  |
| ISO/IEC 27001:2022 | Annex A 8.16 | Monitoring activities | Related |  |
| AIUC-1 | E015 | Log AI system activity | Partial |  |
| AIUC-1 | E009 | Monitor third-party access | Partial |  |
| AIUC-1 | B006 | Prevent unauthorized AI agent actions | Related |  |
| AIUC-1 | A006 | Prevent PII leakage | Related |  |

## Requirement 9. When in doubt, deny

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | SC-24 | Fail in Known State | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | SC-7(5) | Deny by Default — Allow by Exception | Partial | 3.13.6 (03.13.06) |
| NIST SP 800-53 Rev 5 | SC-7(18) | Fail Secure | Partial | 3.13.1, 3.13.2, 3.13.5* |
| NIST SP 800-53 Rev 5 | CM-7(5) | Authorized Software — Allow-by-exception | Partial | 3.4.8 (03.04.08) |
| NIST SP 800-53 Rev 5 | CM-7(6) | Confined Environments with Limited Privileges | Partial | 3.4.6* |
| NIST SP 800-53 Rev 5 | SI-6 | Security and Privacy Function Verification | Partial | No equivalent |
| NIST SP 800-53 Rev 5 | SI-17 | Fail-safe Procedures | Related | No equivalent |
| NIST SP 800-53 Rev 5 | AC-3 | Access Enforcement | Related | 3.1.1, 3.1.2 (03.01.02) |
| NIST SP 800-53 Rev 5 | AC-25 | Reference Monitor | Related | No equivalent |
| NIST SP 800-53 Rev 5 | SI-11 | Error Handling | Related | No equivalent |
| NIST SP 800-207 | Sec. 2.1, tenet 6 | Authentication and authorization strictly enforced before access | Partial |  |
| NIST SP 800-207 | Sec. 3.3.1 | Access granted only if all criteria are met | Partial |  |
| NIST SP 800-207 | Sec. 3.4.1, item 4 | Resources reachable only through a policy enforcement point | Partial |  |
| NIST AI RMF 1.0 | MEASURE 2.7 | Security and resilience evaluated | Related |  |
| OWASP Top 10 for LLM Applications 2026 | LLM03:2026 | Excessive Agency | Related |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI02 | Tool Misuse and Exploitation | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI05 | Unexpected Code Execution | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T2 | Tool Misuse | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T11 | Unexpected RCE and Code Attacks | Partial |  |
| AIUC-1 | B006 | Prevent unauthorized AI agent actions | Related |  |
| AIUC-1 | D003 | Restrict unsafe tool calls | Related |  |
| AIUC-1 | C002 | Conduct pre-deployment testing | Related |  |

## Requirement 10. Anyone responsible can cut an agent off at once

| Source | Reference | Title | Match | SP 800-171 Rev 2 (Rev 3) |
|---|---|---|---|---|
| NIST SP 800-53 Rev 5 | IA-5 | Authenticator Management | Partial | 3.5.1, 3.5.2 (03.05.12) |
| NIST SP 800-53 Rev 5 | AC-17(9) | Disconnect or Disable Access | Partial | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | IR-3 | Incident Response Testing | Partial | 3.6.3 (03.06.03) |
| NIST SP 800-53 Rev 5 | IR-4 | Incident Handling | Related | 3.6.1, 3.6.2 (03.06.01) |
| NIST SP 800-53 Rev 5 | AC-3(8) | Revocation of Access Authorizations | Related | 3.1.1, 3.1.2* |
| NIST SP 800-53 Rev 5 | AC-2(13) | Disable Accounts for High-risk Individuals | Related | 3.1.1, 3.1.2* (03.01.01) |
| NIST SP 800-53 Rev 5 | SC-10 | Network Disconnect | Related | 3.13.9 (03.13.09) |
| NIST AI RMF 1.0 | MANAGE 2.4 | Mechanisms to supersede, disengage or deactivate | Partial |  |
| NIST AI RMF 1.0 | GOVERN 1.7 | Decommissioning processes in place | Related |  |
| NIST AI RMF 1.0 | GOVERN 6.2 | Contingency processes for third-party failures | Related |  |
| NIST AI 600-1 | GV-1.7-001 | GAI systems can be deactivated when necessary | Partial |  |
| NIST AI 600-1 | GV-1.7-002 | Decommissioning factors, including data leakage after shutdown | Related |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI10 | Rogue Agents | Partial |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI04 | Agentic Supply Chain Vulnerabilities | Related |  |
| OWASP Top 10 for Agentic Applications 2026 | ASI08 | Cascading Failures | Related |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T13 | Rogue Agents in Multi-Agent Systems | Partial |  |
| OWASP Agentic AI Threats and Mitigations v1.1 | T17 | Supply Chain Compromise | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.26 | Response to information security incidents | Related |  |
| ISO/IEC 27001:2022 | Annex A 5.24 | Information security incident management planning and preparation | Related |  |
| AIUC-1 | C009 | Enable real-time feedback and intervention | Related |  |
| AIUC-1 | E001 | AI failure plan for security breaches | Related |  |

## Sources checked

| Source | Version | Published | URL | Accessed |
|---|---|---|---|---|
| NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations | Release 5.2.0 | 27 August 2025 | https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final | 2026-11-27 |
| NIST SP 800-53 Rev. 5 control catalog in OSCAL (control text used for checking) | 5.2.0 | 27 August 2025 (file updated 22 October 2026) | https://github.com/usnistgov/oscal-content | 2026-11-27 |
| NIST AI 100-1, Artificial Intelligence Risk Management Framework | 1.0 | 26 January 2023 | https://airc.nist.gov/airmf-resources/airmf/5-sec-core/ | 2026-11-27 |
| NIST AI 600-1, AI RMF Generative AI Profile | Final | July 2024 | https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf | 2026-11-27 |
| OWASP Top 10 for LLM Applications | 2026 | 3 August 2026 | https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/ | 2026-11-27 |
| OWASP Top 10 for Agentic Applications | 2026 | 9 December 2025 | https://genai.owasp.org/top-10-for-agentic-applications-2026/ | 2026-11-27 |
| OWASP Agentic AI Threats and Mitigations | 1.1 | December 2025 | PDF from the OWASP GenAI Security Project; no public address checked | 2026-11-28 |
| NIST SP 800-207, Zero Trust Architecture | Final | 11 August 2020 | https://csrc.nist.gov/pubs/sp/800/207/final | 2026-11-28 |
| CISA Zero Trust Maturity Model | 2.0 | April 2023 | https://www.cisa.gov/zero-trust-maturity-model | 2026-11-28 |
| ISO/IEC 42001:2023, Artificial intelligence — Management system | Edition 1 | 18 December 2023 | https://webstore.iec.ch/publication/90574 | 2026-11-28 |
| ISO/IEC 27001:2022, Information security management systems — Requirements | Edition 3 | 25 October 2022 | https://webstore.iec.ch/publication/79694 | 2026-11-28 |
| AIUC-1, standard for AI agents (requirements and controls workbook) | October 2026 version | October 2026 | Workbook shared by AIUC; no public address checked | 2026-11-28 |
| NIST SP 800-171 Rev. 2, Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations, Appendix D (used for the SP 800-171 column; a mapping, not a CMMC claim) | Rev. 2, updated 28 January 2021 | February 2020 | https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf | 2026-11-28 |
| NIST SP 800-171 Rev. 3, Appendix C tailoring tables (Rev 3 numbers in the SP 800-171 column; a mapping, not a CMMC claim) | Rev. 3 | May 2024 | https://nvlpubs.nist.gov/nistpubs/SpecialPublications/800-171r3/NIST.SP.800-171r3.html | 2026-11-28 |

ISO/IEC control titles and wording were checked against copies of ISO/IEC 42001:2023 and ISO/IEC 27001:2022, and CISA entries against the Zero Trust Maturity Model v2.0 PDF (April 2023), on 2026-11-28. OWASP Agentic AI Threats and Mitigations entries were checked against the v1.1 PDF (December 2025) on 2026-11-28; their titles are the source's own threat names.
