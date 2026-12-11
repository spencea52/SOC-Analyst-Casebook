# Final SOC Analyst Casebook


**Course:** 

Cisco CCNA Security  

**Semester:** 

Autumn 2026  

**Project:** 

SOC Analyst Casebook

---

# 1. Project Overview

This casebook brings together two related but separate learning investigations: a planned review of network activity in Splunk and a Cisco network security/configuration review using NetAcad and Packet Tracer.

The investigations are kept separate because they use different tools and support different kinds of conclusions. Supporting analysis reports and portfolio artifacts are linked rather than copied into one oversized document.

# 2. Investigation 1 — Splunk Network Activity

**Investigation question:** 

Does unusual network connection activity involving a workstation in the Frothly/Wonderland training environment indicate potentially suspicious behavior

Or could it be explained by normal network operations?

**Tool:** 

Splunk

**Purpose:** 

Review network events, source and destination information, timestamps, and related DNS context where available.

**Evidence status:** 

Splunk access was unavailable for direct event review during this submission. No specific IP address, connection, timestamp,  dns request is presented as an observed fact. 

The analysis documents the review method, evidence needed, limitations, and next checks.

**Supporting analysis:**

[Analysis 1 — Splunk Network Activity Review](https://github.com/spencea52/SOC-Analyst-Casebook/blob/main/Milestone/Analysis-1.md)

# 3. Investigation 2 

Cisco Network Security

**Investigation question:** 

How do network configurations and security controls help protect a network from unauthorized access?

**Tools:** 

Cisco NetAcad and Packet Tracer

**Purpose:** 

Review networking concepts, device roles, and how security configurations can help control network communication.

**Evidence status:** 

The analysis is based on coursework and simulated practice. It does not claim that a live production network was tested or that a specific device was misconfigured.

**Supporting analysis:** 

[Analysis 2 — Cisco Network Security and Configuration](https://github.com/spencea52/SOC-Analyst-Casebook/blob/main/Milestone/Analysis-2.md)

# 4. Evidence Index

| Evidence ID | Source or material | Investigation | Relevant claim or purpose | Availability and limitation |
|---|---|---|---|---|
| SPL-01 | frothly/wonderland network events in Splunk | Splunk | Would support review of network connections | Not available for direct review no event observations are claimed. |
| SPL-02 | source/destination IP and connection details | Splunk | Would help identify communicating hosts and services | Not collected or verified because Splunk access was unavailable. |
| CIS-01 | cisco NetAcad coursework | Cisco | Supports general understanding of network devices and security concepts | Course material is conceptual and does not prove live network security. |
| CIS-02 | packet tracer activities | Cisco |  learning about simulated network configurations | Simulation evidence applies to the lab environment, not a production network. |


# 5. Investigation Findings

**5.1 Splunk Investigation**

The investigation question concerns whether network connection activity warrants further review. A sound review would examine source and destination details, timestamps, repeated patterns, DNS context, and expected lab behavior.

Because the Splunk events could not be accessed and verified, the finding is **inconclusive due to unavailable source evidence**. No malicious activity is confirmed, and no particular connection is identified as suspicious. The next step is to obtain the training events and complete the checks in Analysis 1.

**Full report:**

[Analysis 1](https://github.com/spencea52/SOC-Analyst-Casebook/blob/main/Milestone/Analysis-1.md)

# 5.2 Cisco Investigation

The Cisco investigation reviews how network devices and security controls can help protect communications. Coursework and Packet Tracer practice support a conceptual understanding of access controls, secure management, segmentation, and configuration review.

The available material does not establish that a live network was tested or that a specific device was misconfigured. A device-specific finding would require a saved configuration or verified activity evidence.

**Full report:** 

[Analysis 2](https://github.com/spencea52/SOC-Analyst-Casebook/blob/main/Milestone/Analysis-2.md)

## 6. Incident Response Method

I use the NIST incident response lifecycle as the organizing method for the casebook.

It provides a consistent way to prepare, review potential incidents, coordinate approved response actions, and learn from the response.

| Phase | Analyst responsibilities | Documentation |
|---|---|---|
| Preparation | understand system scope, procedures, contacts, and approval requirements. | scope, contacts, procedures, and authorization limits. |
| Detection and analysis | Review available alerts or evidence, test possible explanations, and identify unknowns. | observations, timestamps, evidence IDs, alternatives, and next checks. |
| Containment, Eradication, and recovery | Coordinate response actions with authorized personnel. | approval, action owner, actions performed, and recovery checks. |
| Post-Incident activity | Review the response and identify improvements. | Final report, lessons learn, and follow-up tasks. |

The analyst should not make disruptive changes or claim that response actions were performed unless the actions were authorized and actually completed.

# 7. Escalation and Analyst Handoff Example

**Scenario:** A training investigation produces an alert or configuration concern that the first-level analyst cannot confirm with the available evidence.

**Example handoff (practice scenario):**

| Handoff item | Information |
|---|---|
| Case status | Needs further review; not confirmed as an incident. |
| Current owner | Initial SOC analyst until the handoff is accepted. |
| Requested next owner | SOC lead or designated network administrator. |
| Evidence provided | Relevant alert/event references or verified configuration records, if available. |
| Known limitations | Missing context, unavailable logs, or incomplete configuration evidence must be stated. |
| Recommended next step | Validate the source data, compare it with expected activity, and determine whether escalation is warranted. |
| Approval boundary | The receiving authorized owner decides whether containment or configuration changes are approved. The analyst does not independently change systems. |

This is an illustrative handoff, not a record of a real incident or a claim that any response action occurred.

**Supporting document:** 

[Evidence-Based Analyst Handoff](https://github.com/spencea52/portfolio-artifacts/blob/main/Professionalism%204%20/Evidence-Based-Analyst%20Handoff.md)

#8. Portfolio Artifacts

# Artifact 1 

**System Security**

[Network Log Investigation — Data-to-Decision](https://github.com/spencea52/portfolio-artifacts/blob/main/Portfolio%20Artifact%201%20/Data-to-Decision.md)

Focus: security logs, investigation steps, and evidence-based decisions.

# Artifact 2 

**Connection Security**

[Connection Security — Week 5 Capture Analysis](https://github.com/spencea52/portfolio-artifacts/blob/main/Portfolio%20Artifact%202/connection-security.md)

**Focus:**

Wireshark,  network traffic analysis, 

Telnet, SSH, and display filters.

# Artifact 3 

**Organizational Security**

[Risk Management and Threat Analysis](https://github.com/spencea52/portfolio-artifacts/blob/main/Portfolio%20Artifact%203/Incident-Triage-Escalation.md)

Focus: 

cybersecurity risks, threat sources, quantitative risk analysis, and risk management.

# 9. Week 8 AI Handoff and Verification Record

**Completion status: Not yet documented in this public casebook.**

The assignment requires the actual Week 8 simulation record, including:

1. The original prompt used for the AI handoff.

2. The AI response.

3. Two independent source checks, with source names/links and what each check confirmed.

4. Any corrections made after checking the response.

5. The final analyst-approved handoff note.


# 11. Final Reflection

This project helped me understand that a SOC analyst must do more than identify something that looks unusual. An analyst needs to document the source, explain what the evidence supports, consider other explanations, identify missing information, and communicate the next steps clearly.

The two investigations also showed the importance of distinguishing between a simulated learning activity and evidence from a real operational environment. When a tool or dataset is unavailable, the analyst should report that limitation rather than invent results. Clear documentation and approval boundaries help another analyst continue the work responsibly.

## 12. Final Production Checklist

Do not mark a requirement complete until the item has been checked.

| Requirement | Current status | Owner / next action |
|---|---|---|
| Investigation scope and separate case identities | Drafted | Student: compare with final rubric. |
| Evidence index with source, context/date, ID, claim, and limitations | Partially complete | Student: add source dates/context where known; retain unavailable status for Splunk. |
| Analysis 1 with observations, alternatives, and next checks | Method and limitations documented; source observations unavailable | Student: add verified Splunk observations only if access/data becomes available; otherwise confirm instructor accepts documented limitation. |
| Analysis 2 with evidence-based configuration example | Conceptual analysis drafted | Student: add a specific saved Packet Tracer observation if available. |
| Escalation/handoff with owner and authorization boundaries | Practice example drafted | Student: verify against assignment requirements. |
| Three portfolio artifacts linked | Links included | Student: open each link and confirm it works. |
| Week 8 AI prompt/response and final approved note | Not yet documented here | Student: retrieve actual Week 8 record from Blackboard and summarize it accurately. |
| Two AI source checks and corrections | Not yet documented here | Student: add the two actual sources, what they confirmed, and corrections made. |
| Feedback-response log | Drafted; specific feedback mapping needs confirmation | Student: compare against instructor comments and identify each change/location. |
| Final briefing | Not verified | Student: prepare and rehearse if required by the rubric. |
| Public links and privacy review | Not verified | Student: test links and ensure private transcripts, raw logs, account details, and score screenshots are not public. |





