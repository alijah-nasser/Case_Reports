# Case_Reports
Case Reports | Post Incident/Triage Documentation

Case Report Sample 1.
Data Exfiltration Case Report

<img width="786" height="358" alt="Screenshot 2026-12-14 at 12 35 54 AM" src="https://github.com/user-attachments/assets/cd53bb22-29a1-48e7-8b1b-a1c3db9c23ec" />


Time of activity: 12/13/2026 23:02:11.650

List of Affected Entities:
Logged-In Host: win-3450

Employee: M. Ascot, CEO 

Reason for Classifying as True Positive:

The Parent Process was initiated from powershell.exe, from a normally benign Windows process (nslookup.exe), and created a process the encoded sub-domain is highly suspicious “haz4rdw4re.io” 
“UEsDBBQ” prefix sequence is consistent with the beginning of the ZIP archive signature after decoding. The url “haz4rdw4re.io” is also associated with documented DNS exfiltration scenarios.

Reason for Escalating the Alert: 

High probability that the host machine may be impacted and would need to be immediately isolated.


Recommended Remediation Actions:

- Escalate to the incident response team.
- Preserve the PowerShell command line and process tree.
- Investigate the affected user's account and endpoint.
- Review DNS logs for evidence of successful external communication.
- Consider endpoint isolation if the activity is ongoing or compromise is confirmed.
- Blocking the suspicious domain through approved DNS security controls, after validating the indicator.


List of Attack Indicators:


- Possible LOL-Bin indicator, as parent process (powershell.exe) initiated nslookup.exe to execute a data exfiltration process.
- Windows process (nslookup.exe), and created a process the encoded sub-domain is highly suspicious “haz4rdw4re.io” 
- “UEsDBBQ” prefix sequence at the beginning of the ZIP archive;
- sub-domain is highly suspicious “haz4rdw4re.io”;
- "exfiltration" as part of process working directory (downloads) indicate potential compromise
