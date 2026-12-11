# SOC Analyst Casebook Milestone 3

 **Spencer Ashby** 

**Course:** 
Cisco CCNA Security  

**Semester:** 

Autumn 2026  

**Assignment:**

Milestone 3 


# 1. Investigation Overview and Scope

# Purpose

The purpose of this casebook is to show what I have learned about cybersecurity investigations through my Cisco NetAcad and Splunk activities.

This casebook includes two different investigations. The first one focuses on reviewing network logs in Splunk. The second one focuses on network security and configurations using Cisco NetAcad and Packet Tracer.

These are training activities. They are not real-world security incidents.


**Investigation Question:**

Do the network logs show any unusual activity that could indicate a cybersecurity threat?




# What I Am Investigating

I will review network logs in Splunk to look for activity that seems unusual.

I will look at:

- IP addresses.

- Network connections.

- Dates and timestamps.

- Source and destination addresses.

- Activity that might need more investigation.




# 2. Evidence Index

This evidence index identifies the sources used in the Splunk and Cisco investigations. It explains what each source helps establish, what its limitations are, and where the supporting material is stored.

| Evidence ID | Source Activity | Collection/Context Date | Evidence Type | Relevant Claim | Limitations | Location |
|---|---|---|---|---|---|---|
| SPL-01 | Splunk Frothly/Wonderland simulation |   December 11, 2026 | Network logs | Network logs can help identify and review recorded network activity. | Logs alone do not prove that malicious activity occurred. 
| SPL-02 | Splunk Frothly/Wonderland simulation | December 10th, 2026 | IP address information | IP address information can help identify communication between systems. | An unfamiliar IP address is not automatically malicious.  
| CIS-01 | Cisco NetAcad coursework |  December 9th, 2026 | Network security depends partly on proper device configurations and security controls. 

# Evidence Handling and Limitations

The Splunk and Cisco investigations are separate training activities. Splunk evidence relates to reviewing network activity, while Cisco evidence relates to network configurations and security controls.

Dates are identified as unrecorded when the original collection date was unavailable. The review date is provided for context and should not be mistaken for the original collection date.

All conclusions are limited to the evidence available. An unfamiliar IP address, network setting, or recorded event should not automatically be treated as proof of a security incident.



# What Is Not Included

- Trying to break into a network.
- Making changes to real network systems.
- Saying an attack happened without enough evidence.
- Blaming a person without proof.

# What I Still Need to Find Out

I still need to verify whether the network logs show unusual activity and whether that activity could have a normal explanation.

# Investigation 2: Cisco NetAcad — Network Security

**Investigation Question:**

How do network configurations and security controls help protect a network from unauthorized access?

#  What I Am Investigating

I will review my Cisco NetAcad coursework and Packet Tracer activities to understand how network security works.

I will look at:

- Network devices.

- Network configurations

- Security settings.

- How incorrect settings can create security problems.

- Ways to check whether a network is properly protected.

This investigation will stay separate from my Splunk investigation.

---


# 3. Analysis 1  Splunk Network Log Investigation

**Investigation Question**
Do the network logs show any unusual activity that could indicate a cybersecurity threat?

**Environment**

Frothly/Wonderland.

**Evidence Reviewed**

- SPL-01: Network logs from Splunk.

- SPL-02: IP address information.

- SPL-03: Timestamp information.

# How it was investigated:

I used Splunk as the main tool for reviewing network-log information.

I would look at the following:

1. Check the network logs for unusual activity.

2. Look at the source and destination IP addresses.

3. Review timestamps to understand when events happened.

4. Compare the activity with what would normally happen on the network.

5. Decide whether more investigation is needed.

# What I Learned

Network logs can help show what is happening on a network. They can also help an analyst find connections that may need more attention.

However, not every unusual connection is dangerous.

For example, an unfamiliar IP address could belong to a normal service or an approved connection. More information is needed before deciding whether it is a threat.


# Feedback-Response Log

This section documents the revisions made to improve the SOC Analyst Casebook based on milestone feedback and review of the assignment requirements.

| Area Reviewed | Revision Made | Location in Casebook |
|---|---|---|
| Investigation scope | Clarified that the Splunk and Cisco activities are separate training investigations. | Investigation Overview and Scope |
| Evidence documentation | Added an evidence index to identify sources, dates, evidence types, limitations, and evidence locations. | Evidence Index |
| Evidence limitations | Clarified that unfamiliar IP addresses and network activity do not automatically prove malicious activity. | Evidence Handling and Limitations |
| Splunk analysis | Organized the Splunk investigation around network logs, IP addresses, timestamps, and the need for additional verification. | Analysis 1 |
| Cisco analysis | Kept the Cisco NetAcad and Packet Tracer investigation separate from the Splunk investigation. | Analysis 2 |
| Portfolio artifacts | Added links to three supporting portfolio artifacts. | Portfolio Artifacts |
| Analysis documentation | Added direct links to the separate Analysis 1 and Analysis 2 files so the investigations can be reviewed. | Analysis Links |



# Remaining Revisions

The following items still need to be completed or verified before final submission:

- Repair and complete all evidence index rows, including SPL-03 and the supporting Cisco evidence.
- Verify that both analysis files include observations, claims, alternative explanations, and next checks.
- Add an escalation and handoff example with an owner and authorization boundaries.
- Complete the separate Week 8 AI handoff record with two source checks and the final analyst-approved note.
- Complete the final checklist with remaining corrections, responsible owner, and completion dates.

These revisions are intended to make the casebook easier to review, improve evidence documentation, and distinguish confirmed observations from assumptions.



# Conclusion

This investigation helped me understand how Splunk can be used to review network activity.

I learned that looking at IP addresses and timestamps can help find activity that needs more attention. However, I cannot say that an attack happened without enough evidence.

More information would be needed before making a final decision.


# 11. Reflection and AI Use

Working on this casebook helped me learn more about cybersecurity and how investigations work.

During my Splunk activities, I learned how network logs can help identify unusual activity. I also learned that checking IP addresses and timestamps can help an analyst understand what is happening on a network.

Using AI I only asked it for questions that I had or helping me understand what needs to be done and creating a checklist as well as a guide to help me through the project. 




# Portfolio artifacts  

https://github.com/spencea52/portfolio-artifacts/blob/main/Portfolio%20Artifact%201%20/Data-to-Decision.md

https://github.com/spencea52/portfolio-artifacts/blob/main/Portfolio%20Artifact%203/Incident-Triage-Escalation.md

https://github.com/spencea52/portfolio-artifacts/blob/main/Professionalism%204%20/Evidence-Based-Analyst%20Handoff.md




# Analysis 

https://github.com/spencea52/SOC-Analyst-Casebook/blob/main/Milestone/Analysis-1.md

https://github.com/spencea52/SOC-Analyst-Casebook/blob/main/Milestone/Analysis-2.md
