178-BlueSKyRansomware


# Date: 2026/12/10
## Author: Himanshu
## Title:  
## Tactics: 
- Execution
- Persistence
- Privilege Escalation
- Stealth
- Defense Impairment
- Credential Access
- Discovery
- Command and Control
- Impact

## Executive Summary

### Overview
Recently, the network has been impacted by a suspected ransomware attack. Key files have been encrypted, causing disruptions and raising concerns about potential data compromise.

### Key Findings
- Knowing the source IP of the attack allows security teams to respond to potential threats quickly. Can you identify the source IP responsible for potential port scanning activity?

![scan](images/nmap.png)

I started this investigation by acquiring a network PCAP file and an event logs EVTX file. Most attacks start from the network, and threat actors are from the internet—outside of our enterprise network—or a compromised user downloads a malicious file from the internet. The first goal of a threat actor just after entering the network is reconnaissance: attackers research targets and gather public or technical information (like domains, emails, or exposed services) to plan the attack. Most of the time, threat actors use tools like Nmap to gather information about open ports and domains, and to map the network structure.

Next, I began analyzing the PCAP file in Wireshark to inspect the network traffic and identify any suspicious activity or reconnaissance scans by applying wireshark filter `tcp.flags.syn==1` and The packet analysis clearly revealed a network scan originating from a specific IP address **`87.96.21.84`**

- During the investigation, it's essential to determine the account targeted by the attacker. Can you identify the targeted account username?

![SQL](images/tds.png)

After reconnaissance, the threat actor targeted the Microsoft SQL Server hosted on port 1433 using TDS (Tabular Data Stream, an application-layer request/response protocol used to transfer SQL queries) and successfully logged in after several failed attempts using the username **`sa`**, password `cyb3rd3f3nd3r$`, and server name `87.96.21.81`.

- Attackers often change some settings to facilitate lateral movement within a network. What setting did the attacker enable to control the target host further and execute further commands?

![scipt](images/base64.png)

![sha256](images/hash.png)

Now that the attacker successfully entered our network—specifically the SQL Server—the threat actor executed a SQL query using the TDS protocol: `EXEC master..xp_cmdshell 'echo TVqQAAMAAAAEAAAA...>>%TEMP%\SBjzH.b64'`. `EXEC` executes a SQL command, and **master..xp_cmdshell** invokes SQL Server's OS command execution feature, followed by a long Base64 string. After decoding the string, it turned out to be an executable tagged as malicious on VirusTotal.

- Process injection is often used by attackers to escalate privileges within a system. What process did the attacker inject the C2 into to gain administrative privileges?

![msf](images/injection.png)

After staging the Base64-encoded payload in %TEMP%, the attacker decoded it into a Windows executable and launched it via PowerShell to gain administrative privileges by injecting into the winlogon.exe process. The acquired EVTX log file from the infected machine clearly shows PowerShell logs containing the suspicious hostname msfconsole from the Metasploit Framework, a popular red team tool used for exploitation and various red team operations.

- Following privilege escalation, the attacker attempted to download a file. Can you identify the URL of this file downloaded?

![check](images/1_.png)

Once elevated privileges were established through the Metasploit session the threat actor started downloading payloads from the C2 server to exploit the system and achieve their goal from the URL **`http://87.96.21.84/checking.ps1`**.

- Understanding which group Security Identifier (SID) the malicious script checks to verify the current user's privileges can provide insights into the attacker's intentions. Can you provide the specific Group SID that is being checked?

![SID](images/check.png)

Continuing from checking.ps1, the script first verifies user privileges by checking for the built-in Administrators SID **(S-1-5-32-544)** using the $priv function before dropping payloads and registry changes.

- Windows Defender plays a critical role in defending against cyber threats. If an attacker disables it, the system becomes more vulnerable to further attacks. What are the registry keys used by the attacker to disable Windows Defender functionalities? Provide them in the same order found.

![evasion](images/defender.png)

One of the registry changes made by the PowerShell script targets Windows Defender to evade defenses. Using the Disable-WindowsDefender function, it modifies the registry path `HKLM:\SOFTWARE\Microsoft\Windows` Defender and sets the following keys: **`DisableAntiSpyware, DisableRoutinelyTakingAction, DisableRealtimeMonitoring, SubmitSamplesConsent, and SpynetReporting`**.

- Identifying malicious tasks and understanding how they were used for persistence helps in fortifying defenses against future attacks. What's the full name of the task created by the attacker to maintain persistence?

![schtask](images/schedule.png)

To ensure continued access to the system across reboots, the attacker configured a scheduled task with name **LPupdate**for scanning active system monitoring utilities such as taskmgr, perfmon, SystemExplorer, taskman, ProcessHacker, procexp64, procexp, Procmon, and Daphne. and force them to stop through tasklist hourly.

- Can you determine the URL of the second file downloaded by the attacker?

![del](images/2_.png)

After configuring everything the threat actor downloaded another payload the one script scheduled for active monitoring from the URL **`http://87.96.21.84/del.ps1`**.

- Based on your analysis of the second malicious file, What is the MITRE ID of the main tactic the second file tries to accomplish?

![mitre](images/3_.png)

The above downloaded script tactic mentioned under **TA0005** for stealth where threat actor  Masquerading (disguising files or processes), obfuscating files or data, clearing command history or logs, deleting files, and process or token manipulation, here attacker force process-stop to achieve goal while stealth and without monitored

- What's the invoked PowerShell script used by the attacker for dumping credentials?

The `checking.ps1` script downloaded one more PowerShell payload, `ichigo-lite.ps1,` which in turn downloads two additional PowerShell scripts and one executable one of which is **Invoke-PowerDump.ps1** later used for dumping credentials.

- Understanding which credentials have been compromised is essential for assessing the extent of the data breach. What's the name of the saved text file containing the dumped credentials?

![hash](images/dump.png)

![repo](images/posh.png)

`Invoke-PowerDump.ps1` dumps hashed credentials from the local system using darkoperator's Posh-SecMod GitHub repository, and then stores the stolen credential hashes in **hashes.txt** under `C:\ProgramData.`

- Knowing the hosts targeted during the attacker's reconnaissance phase, the security team can prioritize their remediation efforts on these specific hosts. What's the name of the text file containing the discovered hosts?

![extracted](images/host.png)

In the same script `ichigo-lite.ps1`, there is a variable `$hostsContent` under which the threat actor drops the targeted hosts file named **extracted_hosts.txt** from the URL `http://87.96.21.84/extracted_hosts.txt` later used for credential dumping in later stage `Invoke-PowerDump.ps1`

- After hash dumping, the attacker attempted to deploy ransomware on the compromised host, spreading it to the rest of the network through previous lateral movement activities using SMB. You’re provided with the ransomware sample for further analysis. By performing behavioral analysis, what’s the name of the ransom note file?

![decrypt](images/ransom4.png)

![decrypt](images/ransom.png)

![decrypt](images/ransom2.png)

![decrypt](images/ransom3.png)

Lastly, the threat actor downloaded one more executable from the C2 server URI `http://87.96.21.84/javaw.exe` scripted in `ichigo-lite.ps1`, and placed it in the `C:\ProgramData directory` that executable was behind encrypting the files and was used for ransomware.
