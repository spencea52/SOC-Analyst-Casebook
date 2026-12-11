# SOC Analyst Casebook — Milestone 3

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
| SPL-01 | Splunk Frothly/Wonderland simulation | Original collection date not recorded; reviewed December 11, 2026 | Network logs | Network logs can help identify and review recorded network activity. | Logs alone do not prove that malicious activity occurred. 
| SPL-02 | Splunk Frothly/Wonderland simulation | Original collection date not recorded;  December 10th, 2026 | IP address information | IP address information can help identify communication between systems. | An unfamiliar IP address is not automatically malicious.  | Screenshots retained privately in Blackboard; summary available in this public casebook. |
| CIS-01 | Cisco NetAcad coursework |  December 9th, 2026 | Network security depends partly on proper device configurations and security controls. 
# Evidence Handling and Limitations

The Splunk and Cisco investigations are separate training activities. Splunk evidence relates to reviewing network activity, while Cisco evidence relates to network configurations and security controls.

Private screenshots and supporting records are retained in Blackboard. This public casebook contains summaries rather than raw logs, account information, or private course screenshots.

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

# 2. Updated Evidence Index

| Evidence ID | Source | Evidence Type | What It Helps Show | Limitation |
|---|---|---|---|---|
| SPL-02 | Splunk simulation | IP addresses | Helps identify where network connections are coming from and going to. | An IP address does not prove an attack. |
| SPL-03 | Splunk simulation | Timestamps | Helps show when network activity happened. | The time zone needs to be checked. |
| CIS-03 | Cisco Packet Tracer | Saved lab evidence | Can help support findings about network settings. | The original lab results need to be checked. |


# 3. Analysis 1 — Splunk Network Log Investigation

# Investigation Question

Do the network logs show any unusual activity that could indicate a cybersecurity threat?

#  Environment

Frothly/Wonderland.

# Evidence Reviewed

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

