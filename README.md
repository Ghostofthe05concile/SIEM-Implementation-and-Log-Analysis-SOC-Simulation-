# SIEM Implementation and Log Analysis SOC Simulation

## Objective

The objective of this project was to simulate the role of a Security Operations Center (SOC) Analyst in a real-world phishing incident using the TryHackMe SOC Simulation environment. The scenario, “The Fishing Unfolds”, is part of TryHackMe’s interactive SOC training platform, which provides realistic security alert triage and incident response exercises based on real-world attack patterns such as phishing campaigns and credential harvesting.

### Skills Learned

Through the completion of the “The Fishing Unfolds” SOC simulation on TryHackMe, the following cybersecurity and analytical skills were developed:

- Phishing attack identification and analysis
- Security alert triage in a SOC environment
- Investigation of malicious emails, links, and attachments
- Analysis of parent-child process relationships to trace malicious execution chains
- Understanding how phishing clicks can lead to malware execution (trojan delivery and payload staging)
- Detection of credential theft attempts and account compromise behavior
- Log analysis and interpretation of endpoint and security events
- Incident response workflow and escalation procedures
- Differentiating between false positives and true positives
- Mapping attacker behavior across the kill chain (initial access → execution → persistence)
- Structured documentation of security incidents
- Decision-making under time-sensitive security scenarios

### Tools Used

- TryHackMe built-in URL checker for analyzing and validating potentially malicious links
- Splunk (SIEM) for security event monitoring, log analysis, and incident investigation
- Provided virtual machine (VM) environment for hands-on malware and file analysis
- Endpoint artifacts and downloaded files for deeper inspection of potential malicious activity

## Steps

<img width="1313" height="853" alt="image" src="https://github.com/user-attachments/assets/be6b2bf3-eedf-41fe-8b79-820b82a97824" />
*Ref 1: Detailed instructions on how to handle and triage incoming security alerts within a SOC environment, including initial assessment, severity evaluation, and escalation procedures.*
<br>
<img width="1521" height="525" alt="image" src="https://github.com/user-attachments/assets/0c17b043-dd7e-4992-9f1a-00820fc5b797" />
*Ref 2: Suspicious Email Attachment Alert (Triage Finding)
A security alert (Ref 1005) was generated indicating a suspicious email attachment detected by the email security datasource. The alert was classified as low severity phishing activity, but required further investigation due to potentially malicious content delivery.*
<br>
<img width="1083" height="341" alt="image" src="https://github.com/user-attachments/assets/faf1c4a4-f040-472a-9a70-5cc35954164d" />
*Ref 2: After carefully extracting the attachment and analyzing it in a controlled virtual machine (VM) environment, the file was identified as a shortcut file (.lnk) disguised as a PDF. Further inspection and behavior analysis indicated that the file is malicious and likely used for executing a payload upon user interaction.*
<br>
<img width="1546" height="797" alt="image" src="https://github.com/user-attachments/assets/7b42c562-3f2b-417a-abee-06194b504021" />
*Ref 3: Displays the Splunk SIEM log associated with the alert, providing visibility into the event timeline and user activity following the initial phishing email interaction. The log data was used to correlate the alert with related security events and support further investigation of potential malicious behavior.*<br>
<br>
After user interaction with the malicious document, account compromise was observed. Subsequent analysis revealed multiple suspicious parent-child process relationships initiated from the affected host. These execution chains were consistent with post-exploitation activity, including payload execution, process spawning for persistence, and attempted access to sensitive data. The behavior strongly indicated a successful phishing-to-compromise attack chain.
<br>
Following the investigation, all relevant findings and correlated evidence were compiled into a structured incident report. This included the initial phishing alert, email analysis, Splunk SIEM logs, and endpoint process investigation. Based on these combined indicators, a final assessment of the incident was produced and escalated accordingly.<br>
<img width="1527" height="513" alt="image" src="https://github.com/user-attachments/assets/0ba55c7b-29b9-4948-ad1b-623faafede8e" />
<br>
<br>
The compiled report was then submitted to the system (simulating escalation to a senior SOC analyst). Feedback was provided highlighting areas for improvement, particularly the need for more detailed documentation, clearer articulation of the attack chain, and stronger correlation between observed events and final conclusions.
<br>
This step reinforced the importance of structured reporting, clear communication, and thorough documentation in a SOC workflow before escalation.

## Report
SOC L1 Incident Report
Incident Classification<br>
<br>
☑ True Positive<br>
<br>
Case Report<br>
Time of Activity:<br>
04/08/2026 17:16:13.551 (initial detection)<br>
Activity continued during post-click execution and follow-up process chain analysis.<br>
<br>
List of Affected Entities:<br>
User: michael.ascot@tryhatme.com<br>
Sender: john@hatmakereurope.xyz<br>
Host: win-3450<br>
File: ImportantInvoice-Febrary.zip (malicious attachment)<br>
Process: nslookup.exe, powershell.exe<br>
Process IDs: 5696, 3700, 3728<br>
<br>
Reason for Classifying as True Positive:<br>
<br>
The alert was confirmed as malicious based on multiple correlated indicators:<br>
<br>
The email contained strong phishing characteristics (urgency, legal threats, invoice impersonation)<br>
The attachment was a disguised malicious file delivered via ZIP archive<br>
User interaction led to execution of suspicious processes on the endpoint<br>
Parent-child process analysis showed powershell.exe spawning nslookup.exe, which is commonly used for malicious reconnaissance or command execution<br>
Activity aligned with a phishing-to-execution attack chain<br>
<br>
These combined indicators confirm real malicious activity rather than a false alarm.<br>
<br>
Reason for Escalating the Alert:<br>
<br>
The incident was escalated due to evidence of:<br>
<br>
Successful execution of a malicious attachment<br>
Possible endpoint compromise<br>
Suspicious process chaining suggesting post-exploitation behavior<br>
Risk of credential theft or sensitive data access<br>
Potential lateral movement or persistence attempts<br>
<br>
Escalation was required to initiate containment and further forensic investigation.<br>
<br>
Recommended Remediation Actions:<br>
<br>
Isolate affected host (win-3450) from the network<br>
Reset credentials for affected user (michael.ascot@tryhatme.com)<br>
Investigate full endpoint for persistence mechanisms<br>
Block sender domain (hatmakereurope.xyz) at email gateway<br>
Add malicious attachment hash / signature to detection rules<br>
Review other users targeted by same phishing campaign<br>
Conduct user awareness training on phishing threats<br>
List of Attack Indicators (IOCs):<br>
Sender email: john@hatmakereurope.xyz<br>
Attachment name: ImportantInvoice-Febrary.zip<br>
Hostname: win-3450<br>
Suspicious processes:<br>
powershell.exe (PID: 3728)<br>
nslookup.exe (PID: 5696 / 3700)<br>
Parent-child process relationship: PowerShell spawning network-recon execution<br>
Timestamp: 04/08/2026 17:16:13.551<br>
<br>
Does this alert require escalation?<br>

Yes



