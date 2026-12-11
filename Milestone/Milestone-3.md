# SOC Analyst Casebook — Milestone 3

**Student:** Spencer Ashby  
**Course:** Cisco CCNA Security  
**Semester:** Autumn 2026  
**Assignment:** Milestone 3 — Revised Casebook  



# 1. Investigation Overview and Scope

## Purpose

The purpose of this casebook is to show what I have learned about cybersecurity investigations through my Cisco NetAcad and Splunk activities.

This casebook includes two different investigations. The first one focuses on reviewing network logs in Splunk. The second one focuses on network security and configurations using Cisco NetAcad and Packet Tracer.

These are training activities. They are not real-world security incidents.

## Investigation 1: Frothly/Wonderland — Splunk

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

# What Is Not Included

- Trying to break into a network.
- Making changes to real network systems.
- Saying an attack happened without enough evidence.
- Blaming a person without proof.

# What I Still Need to Find Out

I still need to verify whether the network logs show unusual activity and whether that activity could have a normal explanation.

## Investigation 2: Cisco NetAcad — Network Security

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

This table shows the evidence I plan to use for both investigations.

| Evidence ID | Source | Evidence Type | What It Helps Show | Limitation |
|---|---|---|---|---|
| SPL-02 | Splunk simulation | IP addresses | Helps identify where network connections are coming from and going to. | An IP address does not prove an attack. |
| SPL-03 | Splunk simulation | Timestamps | Helps show when network activity happened. | The time zone needs to be checked. |
| CIS-03 | Cisco Packet Tracer | Saved lab evidence | Can help support findings about network settings. | The original lab results need to be checked. |


# 3. Analysis 1 — Splunk Network Log Investigation

# Investigation Question

Do the network logs show any unusual activity that could indicate a cybersecurity threat?

# Training Environment

Frothly/Wonderland.

# Evidence Reviewed

- SPL-01: Network logs from Splunk.
- SPL-02: IP address information.
- SPL-03: Timestamp information.

## How I Investigated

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




## Conclusion

This investigation helped me understand how Splunk can be used to review network activity.

I learned that looking at IP addresses and timestamps can help find activity that needs more attention. However, I cannot say that an attack happened without enough evidence.

More information would be needed before making a final decision.

---

# 4. Analysis 2 — Cisco Network Security and Configuration

## Investigation Question

How do network configurations and security controls help protect a network from unauthorized access?

## Training Environment

Cisco NetAcad and Packet Tracer.

## Evidence Reviewed

- CIS-01: Cisco NetAcad course materials.
- CIS-02: Completed Packet Tracer activities.
- CIS-03: Saved lab screenshots or files, if available.

## How I Investigated

I reviewed Cisco coursework and Packet Tracer activities to learn more about network security.

I focused on:
1. Learning what different network devices do.
2. Understanding how network configurations work.
3. Learning how security settings help protect a network.
4. Understanding how incorrect settings can cause problems.
5. Finding ways to check whether a network is set up correctly.

## What I Learned

Cisco NetAcad helped me understand how networks work and how different devices communicate.

Packet Tracer gave me a way to practice network configurations in a simulated environment.

I also learned that incorrect network settings can create security problems. This is why it is important to check configurations and make sure security controls are working correctly.

**Note:** Any specific configuration findings must be checked against my completed Packet Tracer activities before being reported as actual observations.

## Other Possible Explanations

A network setting that looks unusual might be:
- A normal setting required for the activity.
- A setting used for testing.
- A choice made by the network administrator.
- A configuration mistake that needs to be fixed.

## What I Would Check Next

- Review my saved Packet Tracer activities.
- Check the network configurations.
- Compare the settings with the lab instructions.
- Make sure the security settings are correct.
- Write down anything that needs more attention.

## Conclusion

This investigation helped me better understand how network configurations and security controls protect a network.

I learned that even small configuration mistakes can create security problems. Checking network settings is an important part of keeping a network safe.

---

# 5. Incident Response Workflow

## Incident Response Method

For my casebook, I chose to use the NIST incident response process.

I chose this method because it gives analysts a clear way to handle security problems. It also explains why documenting evidence and following approval rules are important.

## Steps in the Process

| Step | What Happens | What Gets Recorded |
|---|---|---|
| Preparation | Learn about the network, tools, and security rules. | Available tools and investigation notes. |
| Detection | Look for alerts or unusual activity. | Alert details and timestamps. |
| Analysis | Review the evidence and figure out what might be happening. | Findings and evidence IDs. |
| Containment | Recommend ways to limit a possible threat. | Recommendations and approvals. |
| Eradication and Recovery | Remove the problem and help return systems to normal after approval. | Actions taken and recovery information. |
| Post-Incident Activity | Review what happened and what could be improved. | Final report and lessons learned. |

## Important Rules

- Always have evidence to support your findings.
- Do not assume something is an attack.
- Keep track of important dates and times.
- Explain what you found and what you still do not know.
- Get approval before making important system changes.
- Make sure another analyst can understand your notes.

---

# 6. Escalation and Analyst Handoff

## Example: Splunk Network Log Investigation

**Person Sending the Report:** Junior SOC Analyst  
**Person Receiving the Report:** Senior SOC Analyst  
**Approval Authority:** Security Manager  

### What Happened?




---



---

# 11. Reflection and AI Use

Working on this casebook helped me learn more about cybersecurity and how investigations work.

During my Splunk activities, I learned how network logs can help identify unusual activity. I also learned that checking IP addresses and timestamps can help an analyst understand what is happening on a network.

Using AI I only asked it for questions that I had or helping me understand what needs to be done and creating a checklist as well as a guide to help me through the project. 
