**Link to verified badge:** [KC7 Badge - JoJo's Hospital](https://kc7cyber.com/badges/earned/108713)

## 🎯 The Scenario
JoJo's Hospital was hit by a ransomware attack. The LockByte group encrypted 321 machines and 6,420 files. The initial suspicion was on a malvertisement, but the real story involved an initial access broker (SharkFin7) who compromised the network, stole credentials, and sold access to the ransomware group. The goal was to trace the attack from the first click to the final ransom note.
<img width="1476" height="898" alt="image" src="https://github.com/user-attachments/assets/2dc3492c-7ae3-4b4b-bb60-2adb8bfa7798" />
## 🕵️ The Investigation (Key Pivots)
### 1. Scope of the Ransomware
I started by finding every file ending in `.encrypted` and counting the affected hosts.
```kusto
FileCreationEvents
| where filename endswith ".encrypted"
| count
```
Result: 6,420 encrypted files.
```kusto
FileCreationEvents
| where filename endswith ".encrypted"
| distinct hostname
```
Result: 321 affected machines.

### 2. The Ransom Note
I searched for the ransom note filename to find a machine the attacker interacted with.
```kusto
FileCreationEvents
| where filename == "We_Have_Your_Data_Pay_Up.txt"
```
Result: Found on `AMFB-MACHINE`, owned by Anthony Davis the Senior IT Administrator.

### 3. What the Attacker Did on the Admin Machine
I pulled the process events from Davis's machine on the day of the attack.
```kusto
ProcessEvents
| where hostname == "AMFB-MACHINE"
| where timestamp between (datetime(2024-06-17) .. datetime(2024-06-18))
| project process_commandline
```
Result: `patient_data_exporter.exe` exported records from three network paths. `lockbyte_ransom.exe` was copied to a shared drive as `spread_ransomware.exe`. `curl` uploaded 
zipped data to `secure-health-access.com`, and `del` removed the local zips.

### 4. Tracing the Malicious Tool
I pivoted on the exporter binary to find where it came from.
```kusto
OutboundNetworkEvents
| where url has "patient_data_exporter.exe"
```
Result: Downloaded from `secure-health-access.com` to Davis's machine.

### 5. Pivoting on Attacker Infrastructure
I used PassiveDNS to map the attacker's domain to IPs and back to other domains.
```kusto
PassiveDns
| where domain == "secure-health-access.com"
```
Result: IPs `203.0.113.1` and `203.0.113.2`.
```kusto
PassiveDns
| where ip in ("203.0.113.1", "203.0.113.2")
```
Result: Domains `secure-health-access.com` and `emr-help.net`.

### 6. Attacker Reconnaissance & Credential Access
I checked inbound traffic from those IPs.
```kusto
InboundNetworkEvents
| where src_ip in ("203.0.113.1", "203.0.113.2")
| where url has "bypass"
```
Result: The attacker searched "jojoshospital.org" for "how to bypass security."
```kusto
AuthenticationEvents
| where src_ip in ("203.0.113.1", "203.0.113.2")
```
Result: Attacker accessed Anthony Davis's email on 5/20/2024 using stolen dark web credentials.

### 7. The Initial Infection Vector
I traced back to the fake chicken ad that started it all.
```kusto
OutboundNetworkEvents
| where url has "raisinkanes.com"
| distinct src_ip
```
Result: 24 employees clicked the fake domain.
```kusto
OutboundNetworkEvents
| where url has "nothing"
```
Result: Redirected to `nothing-to-see-here.net` hosting malicious files.
```kusto
FileCreationEvents
| where filename == "Raisin_Kane_Promo_Offer.docx"
```
Result: First download on `RQJQ-MACHINE` by `evbrowne`.
```kusto
FileCreationEvents
| where hostname == "RQJQ-MACHINE"
```
Result: `cobaltstrike.exe` dropped at `C:\ProgramData\cobaltstrike.exe`.
```kusto
ProcessEvents
| where hostname == "RQJQ-MACHINE"
| where timestamp between (datetime(2024-05-01) .. datetime(2024-05-02))
```
Result: `cobaltstrike.exe --connect 93.238.22.122:50050`. The IP and port the attacker connected from.

### 8. Lateral Movement to the Admin
```kusto
ProcessEvents
| where hostname == "AMFB-MACHINE"
| where process_commandline has "cobaltstrike.exe"
```
Result: `cobaltstrike.exe --connect 93.238.22.123:50050`. The other IP and port the attacker connected from on 5/14/2024.

### 9. Data Theft from the Admin Machine
```kusto
ProcessEvents
| where hostname == "AMFB-MACHINE"
| where timestamp between (datetime(2024-05-13) .. datetime(2024-05-17))
```
Result: The used the scanning tool `advanced-ip-scanner.exe` used for scanning the network. `network_diagrams.pdf` and `credentials.txt` copied to a shared folder, 
compressed with `Compress-Archive`, and exfiltrated via `curl` to `nothing-to-see-here.net`.

### 🧠 Key Takeaways
* Two-Stage Attack: SharkFin7 (initial access broker) and LockByte (ransomware affiliate) worked together. The broker sold access after stealing credentials.
* Deceptive Web Content: The initial breach was a malvertisement for a fake chicken promotion (raisinkanes.com). 24 employees clicked it.
* Data Theft Before Encryption: Patient records were exported, zipped, uploaded, and deleted before the ransomware was deployed.
* Credential Theft: The attacker used stolen dark web credentials to access the Senior IT Admin's email, then moved laterally to his machine.

### 🛡️ What I Would Recommend as a SOC Analyst
* Block the IOCs: Block raisinkanes.com, nothing-to-see-here.net, secure-health-access.com, and emr-help.net.
* Reset Credentials: Force password resets for affected accounts, especially anthony_davis.
* Hunt for Malware: Search the network for cobaltstrike.exe and patient_data_exporter.exe.
* Review Filtering: Check email and web filtering for malvertising.
* Segment the Network: Limit lateral movement between endpoints and admin machines.
* Enforce MFA: Require MFA on all admin accounts.
