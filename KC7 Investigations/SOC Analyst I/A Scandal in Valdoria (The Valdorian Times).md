**Link to verified badge:** [KC7 Badge - Valdorian Times](https://kc7cyber.com/badges/earned/106225)

## 🎯 The Scenario
The Valdorian Times published an unauthorized, defamatory article about a political candidate. The initial suspicion was on the editorial intern (Ronnie McLovin), but the real story was much deeper. The goal was to find out who actually sent the article to the printer, how they got access, and what data was stolen.

## 🕵️ The Investigation (Key Pivots)
![Query - KQL](https://github.com/user-attachments/assets/31b009a9-d5a9-42e3-ad18-980a3e22fb68)
### 1. Finding the Real Entry Point
The editor, Nene Leaks, pointed me to the printer, Clark Kent. The email containing the malicious article (`OpEdFinal_to_print.docx`) came from Ronnie's email account. But Ronnie didn't write it. I needed to find how her machine was compromised. 

I traced a phishing email to another employee, Sonia Gose, which led me to the attacker's infrastructure. They were using fake recruitment domains like `hire-recruit.com` and `promotionrecruit.org` to deliver a malicious `.docx` file.

```kusto
// Finding the phishing email sent to the employees
Email
| where sender has "newspaper_jobs@gmail.com"
| project timestamp, recipient, sender, subject
```
### 2. Tracking the Infection
Once the victims clicked the link, a PowerShell script (`hacktivist_manifesto.ps1`) was dropped. I used `ProcessEvents` to see what the script actually did. It didn't just run once; it set up a scheduled task for persistence.
```kusto
// Checking what the malicious script executed
ProcessEvents
| where hostname == "UL0M-SERVER" 
| where process_commandline has "hacktivist_manifesto.ps1"
```
### 3. Catching the Reverse Tunnel
The attacker didn't just drop malware and leave. They wanted interactive access. I found that they used `plink.exe` to establish a reverse SSH tunnel, connecting back to their own IPs (which changed between victims). This allowed them hands-on-keyboard access.
```kusto
// Looking for the reverse tunnel command
ProcessEvents
| where process_commandline has "plink.exe"
| project timestamp, hostname, process_commandline
```
### 4. The Masquerading & The Crime
On Ronnie's machine, the attacker used the hands-on access to download the fake article (`fakestory.docx`) and rename it to `OpEdFinal_to_print.docx` to make it look legitimate.
They then emailed it to the printer. But they weren't done. They compressed sensitive files (including memes) into password-protected `.7z` archives and used curl to exfiltrate them to `hirejob.com`.
```kusto
// Finding the exfiltration command
ProcessEvents
| where process_commandline has "curl -F"
| project timestamp, hostname, process_commandline
```
### 🧠 Key Takeaways
* Living off the Land: The attackers used built-in tools (`powershell.exe`, `schtasks.exe`, `plink.exe`, `curl.exe`, `7z.exe`) to avoid triggering traditional antivirus.
* Defense Evasion: They used `-ExecutionPolicy Bypass` and `-enc` (encoded commands) to hide their PowerShell activity. They also renamed the malicious document to look like a normal business file.
* The Human Element: The initial breach was a simple phishing link. One click led to a full domain compromise and a politically motivated influence campaign.
### 🛡️ What I Would Recommend as a SOC Analyst
* Block the IOCs: Block the domains (`hire-recruit.com`, `promotionrecruit.org`) and the sender addresses.
* Reset Credentials: Force password resets for Ronnie and Sonia, as their machines were compromised.
* Purge the Emails: Remove the phishing emails from all employee inboxes.
* Hunt for Plink: Check the rest of the network for `plink.exe` execution to ensure no other machines have a reverse tunnel open.
