91-hawkeye


#  Date: 2026/12/14
## Author: Himanshu
## Title: Compromised Apache Tomcat web server.
## Tactics:
- Initial Access
- Execution
- Stealth
- Credential Access
- Discovery
- Collection
- Command and Control
- Exfiltration

## Executive Summary

### Overview
An accountant at our organization received an email regarding an invoice with a download link. Suspicious network traffic was observed shortly after opening the email. 

### Key Findings
- What is the name of the malicious file downloaded by the accountant?

![payload](images/invoice.png)

I started this investigation by acquiring the PCAP file from the organisation. According to the initial alert, an accountant downloaded a malicious email attachment named `invoice`. Therefore, I filtered HTTP traffic in Wireshark using `http.request.method == GET` to analyse download activity across the PCAP file or network logs.

**tkraw_Protected99.exe** was downloaded from the URI `GET /proforma/tkraw_Protected99.exe`. The destination IP address was `217.182.138.150`.

- What is the md5 hash of the downloaded file?

![md5](images/hash.png)

The first step I recommend after exporting any malicious or suspected object from a PCAP file or network logs is to calculate its hash. Here, I calculated the MD5 hash of the executable: **71826ba081e303866ce2a2534491a2f7**.

- What software runs the webserver that hosts the malware?

![download](images/server.png)

After reviewing the communication between the victim and the threat actor, it is clear that the victim downloaded the payload from a **LiteSpeed** server hosted on the threat actor's IP address.

- In which country is the email server to which the stolen information is sent?

![country](images/whois.png)

The downloaded payload was later used as a keylogger to capture and exfiltrate data via SMTP email. The C2 communication IP address was **23.229.162.69**, which belongs to GoDaddy.com, LLC, located at 2155 E GoDaddy Way, **Arizona, United States (USA)**.

- Analyzing the first extraction of information. What software runs the email server to which the stolen data is sent?

Upon examining the initial SMTP communication and the first extraction, the mail server was identified as **Exim 4.91**. The funny part is that this version itself carries critical vulnerabilities, such as `CVE-2019-10149` (Remote Command Execution) and `CVE-2019-15846` (TLS-related buffer overflow / RCE).

- To which email account is the stolen information sent?

![mail](images/from.png)

Now that we know the motive and goal of the threat actor, the final step of the Cyber Kill Chain is `Action on Objectives`.
The threat actor abused the victim's email account to send the stolen data to the same mailbox **sales.del@macwinlogistics.in** using the SMTP protocol. The data was encoded in Base64 before being transmitted via email.
This is classica Exfiltration Scenarios where An employee or compromised account sends sensitive files to itself (e.g., `alice@corp.com → alice@corp.com)` to bypass outbound-domain alerts, keep a draft/archive, or trigger a mailbox auto-forward rule to an external address. There are few more scenarios:

-- BCC / distribution expansion: The visible To matches From, while the real exfiltration target is in BCC, a hidden alias, or a downstream transport rule.
-- Header vs. envelope mismatch: SMTP separates routing (MAIL FROM / RCPT TO) from displayed headers (From: / To:). A message can display identical From and To headers while actually routing to an external recipient—or vice versa.
-- Spoofed self-mail: Attackers sometimes forge internal-looking self-addressed mail to evade basic reputation checks if SPF, DKIM, and DMARC aren't strictly enforced.
-- What is the password used by the malware to send the email?

![password](images/pass.png)

We can clearly see the email ID and password used by the malware in the PCAP, encoded in Base64: `U2FsZXNAMjM=` **Sales@23**

- Which malware variant exfiltrated the data?

![malware](images/reborn.png)

![hawkeye](images/hawkeye.png)

Now that we know the attacker successfully exfiltrated data using SMTP, an email-based protocol, what data did the attacker exfiltrate?
Upon following the conversation between the attacker and the threat actor in the PCAP, we can see line-based text data in frame `3204` containing keystroke logs from **HawkEye Keylogger (Reborn v9)**.

- What are the bankofamerica access credentials? (username:password)

![data](images/logs.png)

From line-based text data mentioned above contains keylogs from Mail, Chrome, and Internet Explorer. The victim visited the bank website using Chrome, URL: `https://www.bankofamerica.com/`. The logs contain the victim's login credentials, username:password: **roman.mcguire:P@ssw0rd$**


