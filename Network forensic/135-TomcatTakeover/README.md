135-TomcatTakeover


#  Date: 2026/11/17
## Author: Himanshu
## Title: Compromised Apache Tomcat web server.
## Tactics:
- Reconnaissance 
- Execution 
- Persistence 
- Privilege Escalation 
- Credential Access  
- Discovery 
- Command and Control

## Executive Summary

### Overview
The SOC team has identified suspicious activity on a web server within the company's intranet. To better understand the situation, they have captured network traffic for analysis. The PCAP file may contain evidence of malicious activities that led to the compromise of the Apache Tomcat web server.

### Key Findings
- Given the suspicious activity detected on the web server, the PCAP file reveals a series of requests across various ports, indicating potential scanning behavior. Can you identify the source IP address responsible for initiating these requests on our server?

![nmap](images/nmapscan.png)

I started analyzing the given PCAP and performed Zeek, but I cannot retrieve enough info. I don't know why that's the first time. Nevertheless, I started filtering TCP SYN flags to know connection initiation, and it revealed so much. We can clearly see there are lots of connections originated from the same IP address **(14.0.0.120)** on different ports with the same destination, possibly an Nmap scan.

- Based on the identified IP address associated with the attacker, can you identify the country from which the attacker's activities originated?

![whois](images/whois.png)

After retrieving the IP address of the threat actor, it is time to conduct IP Geolocation via WHOIS lookup, and it turned out to be from **China**

- From the PCAP file, multiple open ports were detected as a result of the attacker's active scan. Which of these ports provides access to the web server admin panel?

![port](images/open_port.png)

The attacker is still at the Reconnaissance stage. As a result of the Nmap scan, the attacker managed to identify some open ports, such as **8080**(web), 445(smb), and 22(ssh).

- Following the discovery of open ports on our server, it appears that the attacker attempted to enumerate and uncover directories and files on our web server. Which tools can you identify from the analysis that assisted the attacker in this enumeration process?

![dir](images/hidden_dir.png)

![tool](images/gobuster.png)

The threat actor gained insight into the web server and services it hosts. He chose to exploit port 8080 and enumerate hidden directories and files on the server. After closely monitoring the requests sent by the attacker to the server, the automated tool used for uncovering directories is the popular tool **Gobuster** a well-known directory brute-forcing tool.

- After enumerating directories on our web server, the attacker made numerous requests to identify administrative interfaces. Which directory related to the admin panel did the attacker uncover? (Provide the path including the leading slash, e.g. /path)

![admin](images/admin.png)

As a result of the brute-force enumeration, the attacker was able to find the admin panels: **/manager** and **/host-manager**.

- After accessing the admin panel, the attacker brute-forced the login. What credentials did the attacker successfully use? (Provide them in username:password format)

![brute](images/admin_passwd.png)

![admin](images/admin_tomcat.png)

The situation escalated here, The attacker brute-forced passwords, and after 3-4 requests, he successfully cracked the admin credentials: **admin:tomcat**(http.authbasic).

- Once inside the admin panel, the attacker attempted to upload a file with the intent of establishing a reverse shell. Can you identify the name of this malicious file from the captured data?

![POST](images/post.png)

![file](images/payload.png)

The attacker utilized the HTTP POST method to upload a shell to the URI "/manager/html/upload" on our server,using parameters `name="**deployWar**"` and `filename="**JXQOZY.war**"` (1083 bytes).

- After the attacker established a reverse shell on our server, the payload connects back to the attacker's machine. From the analysis, what is the callback destination in IP:port format?

![cron](images/in.png)

The attacker initiated a reverse shell via a `GET` request targeting the URI `/JXQOZY`. This payload successfully executed additional commands, including identifying the current user and writing a cron job to the `/tmp` directory.

### Indicators of compromise (IOCs)

- IP:[14.0.0.120]
- File Hashes:[bc4900bad640e4937eb70575de02bea6541130e478d2c50d4cc4b2ca4dad4d22] 
- File Names:[JXQOZY.war] [rzpmxxmm.jsp]
- Credentials Compromised:[admin:tomcat]

### MITRE ATT&CK Mapping:

- **T1595** (Active Scanning) under the Reconnaissance tactic—where adversaries probe targets directly via network traffic to gather intelligence.

- **T1595.003** (Active Scanning) Wordlist Scanning, under the Reconnaissance tactic, where attackers send automated requests using generic or custom wordlists to discover hidden web paths, endpoints, files, subdomains, or cloud storage buckets.

- **T1110** (Brute Force) is an Enterprise Credential Access technique where attackers try to gain account access through repetitive guessing.

- **T1505.003** (Server Software Component: Web Shell) is a persistence sub-technique where attackers drop a malicious web script onto an internet-facing web server to run commands, maintain access, or pivot deeper into a network.

- **T1059** (Command and Scripting Interpreter) covers adversaries abusing built-in shells, scripting languages, or CLIs to run commands, scripts, or payloads under the Execution tactic.

- **T1033** (System Owner/User Discovery) is a Discovery technique where adversaries check who owns a system, who is currently logged in, or which accounts are active to decide their next move.

- **T1053.003** (Scheduled Task/Job: Cron) covers adversaries abusing the Unix-like cron utility (and crontab schedules) to run malicious code once, on a recurring schedule, or at startup for execution, persistence, or privilege escalation.

### Cyber Kill Chain Mapping

- **Reconnasissance**: Nmap scan to discover exposed tomcat service, dirbuster enumeration find the /manager page, brute-force admin credentials.

- **Weaponization**: Packaging a web shell inside `*.war` archive.

- **Delivery**: uploading `*.war` via `/manager/html/upload` 

- **Exploitation**: Tomcat unpacls `*.war` into webapps and then attacker trigger `/JXQOZY` to execute code.

- **Installation**: Creating a cron job to maintain persistence `/tmp`

- **Command & Control (c2)**: Interactive reverse shell trigger via `/JXQOZY`

- **Action on Objective**: Running `whoami` to confirm execution context and retainning persistent access.

### Sigma rule
```
title: Apache Tomcat war (remote shell) file upload via manager interface.
id: cfc1d369-2274-4a01-94c3-782ebf481637
status: test
description: Detect successful HTTP POST or PUT requests targeting Apache Tomcat Manager deployment endpoints (/manager/html/upload or /manager/text/deploy.) Attackers frequently abuse these endpoint to place or upload Remote Code Execution (RCE)
refrences: https://hacktricks.wiki/en/network-services-pentesting/pentesting-web/tomcat/index.html
author: himanshu
date: 02-01-2027
tags: 
    - attack.initial_access
    - attack.execution
    - attack.t1505.003
    - attack.t1190
    - attack. persistence
logsource:
      category: web server
detection:
    selection-endpoint:
        cs-uri-stem|contains:
            - '/manager/html/upload'
            - '/manager/text/deploy'
    selection_method:
        cs-method:
            - 'POST'
            - 'PUT'
    selection_status:
        sc-status:
            - 200
            - 302
    filter_main_internal_deploy:
        c-ip:
            - '127.0.0.1'
            - '::1'
    condition: selection_endpoint and selection_method and selection_status and filter_main_internal_deploy
falsepositives:
    - legitimate war application deployment or upload made by authorized DevOps/admin teams via the Tomcat Manager web UI or API
level: high
```
### Yara Rule

```
rule jsp_reverse_shell{
	meta:
	     description = "detect jsp reverse shell"
	     author= "Himanshu"
	     reference = "MITRE ATT&CK T1505.003 / T1059"
	     severity = "high"
	strings:
	     $s_sock = "new Socket" ascii wide
	     $s_exec = "Runtime.getRuntime().exec" ascii wide
	     $s_conn = "StreamConnector" ascii wide
	     $s_os = "os.name" ascii wide
	     $s_sh1 = "/bin/sh" ascii wide
	     $s_sh2 = "cmd.exe" ascii wide
	condition:
	     $s_sock and $s_ecec and $s_conn and $s_os and ($s_sh1 or $s_sh2)
}
```
### Suricata Rule

```
alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"Local Apache Tomcat war upload"); flow:established,to_server; http.method; content:"POST"; http.uri; content:"/manager/html/upload"; nocase; http.request_body; content:".war"; nocase; classtype: web-application-attack; sid:1000136; rev:1;)

alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"Local Apache Tomcat manager page brute force attempt"); flow:estabished, from_server; http.stat_code; content"404"; http.uri; content:"/manager"; nocase; threshold:type both, track by_dst, count 5, seconds 30; classtype: attempted-admin; sid:1000137; rev:1;)
```

### Remediation Prioritization & Hardening

- Immediate(0-24 hours): Block `14.0.0.120`, undeploy or delete `JXQOZY.war` and its `webapps/` folder, remove the malicious cron job, and change default admin passwords `admin:tomcat`

- Short-Term/ Hardening: Restrict `/manager` and `/host-manager` to internal/admin IPs.

### Lesson Learned

This incident succeeded due to chain of preventable configuration and visibility gaps rather than zero day exploit.
Apache administrative interface (/manager) was exposed to external access and protected by weak credentials,defalut credentials.The lack of upload restrictions, outbound egress filtering allowed the reverse shell to spawn os shell.

