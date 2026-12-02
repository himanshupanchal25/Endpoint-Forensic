143-psexec-hunt


#  Date: 2026/12/01
## Author: Himanshu
## Title: Compromised Apache Tomcat web server.
## Tactics:
- Execution
- Defense Impairment
- Discovery
- Lateral Movement

## Executive Summary

### Overview
An alert from the Intrusion Detection System (IDS) flagged suspicious lateral movement activity involving PsExec. This indicates potential unauthorized access and movement across the network.

### Key Findings
- To effectively trace the attacker's activities within our network, can you identify the IP address of the machine from which the attacker initially gained access?

![conversation](images/stat.png)

![NTLM](images/auth.png)

I started this investigation with Zeek log results using the `zeek -r` argument. Now that we have the logs, I started with the `conn.log` to see the conversations between hosts, and three main IP addresses caught my eye: 10.0.0.132, 10.0.0.131, and 10.0.0.130.

Then I opened Wireshark Conversation Statistics to get an idea of what's going on and one conversation between `10.0.0.130 → 10.0.0.133` exchanged `38,284 packets`. Surprisingly the 10.0.0.133 IP address belongs to `ADMIN$`. Often, threat actors target ADMIN$ or the host domain for lateral movement so it's better to investigate from here.
After analysis, I identified suspicious administrative lateral movement from the internal host **10.0.0.130** to the target host **10.0.0.133** over the SMB protocol using NTLM authentication.

- To fully understand the extent of the breach, can you determine the machine's hostname to which the attacker first pivoted?

![HOST](images/pc.png)

The threat vector completed an NTLMSSP challenge-response handshake (`NTLMSSP_NEGOTIATE` → `STATUS_MORE_PROCESSING_REQUIRED` → `NTLMSSP_AUTH`) to authenticate using the local account `/ssales` on the host **`Sales-PC`**.

- Knowing the username of the account the attacker used for authentication will give us insights into the extent of the breach. What is the username utilized by the attacker for authentication?

![Auth](images/user.png)

- After figuring out how the attacker moved within our network, we need to know what they did on the target machine. What's the name of the service executable the attacker set up on the target?

![create_file](images/file.png)

After authenticating and moving within our network, the threat actor mapped the target host and sent an `FSCTL_QUERY_NETWORK_INTERFACE_INFO` IOCTL request to enumerate the network interfaces on the target host and The request to create the file **PSEXESVC.exe** was observed. PSEXESVC is a legitimate Windows service component of Microsoft's Sysinternals tool, used to execute commands or processes remotely without `preinstalling` a client on the target computer. Threat actors often use it for lateral movement because of its legitimate nature and to evade defences.

- We need to know how the attacker installed the service on the compromised machine to understand the attacker's lateral movement tactics. This can help identify other affected systems. Which network share was used by PsExec to install the service on the target machine?

![account](images/admin.png)

After mapping the internal network, the attacker used **`\\10.0.0.133\ADMIN$`**, a default hidden administrative share enabled in Windows. It maps directly to the operating system's root installation folder, almost always `C:\Windows`. Only local accounts with administrative privileges can mount it, which suggests that `Sales-PC` holds administrative rights.

- We must identify the network share used to communicate between the two machines. Which network share did PsExec use for communication?

![comm](images/conn.png)

The attacker used **`\\10.0.0.133\IPC$`** just after authentication to map the local network. It is a virtual share that exposes Windows Named Pipes over the network. Named pipes allow a remote client to send DCE/RPC commands to Windows system services.
PsExec maps IPC$ early so it can later communicate with `\pipe\svcctl` (the Service Control Manager) to register and start `PSEXESVC.exe`, and then open `\pipe\PSEXESVC` to stream interactive terminal input/output.

- Now that we have a clearer picture of the attacker's activities on the compromised machine, it's important to identify any further lateral movement. What is the hostname of the second machine the attacker targeted to pivot within our network?

![l_m](images/user.png)

![l_m](images/user.png)

Now that the attacker has compromised one of our local accounts, they do not stop here. The target shifts to another domain host, **MARKETING-PC**, with IP address `10.0.0.130`, while also running automated lateral movement sweeps across subnet hosts.
After various login attempts, the attacker successfully logs in and maps `\\10.0.0.131\ADMIN$` to stage lateral movement on this second host.