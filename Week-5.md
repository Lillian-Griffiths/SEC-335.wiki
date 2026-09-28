# Initial Access and Execution

## Task 1: Macro Creation and Delivery  

## [Macro Execution and Metasploit Video](https://drive.google.com/file/d/1ER96A6Ib0TbO31_1pVcgkDJLQaX9PLVY/view?usp=sharing)

This macro achieves code execution by embedding a VBA script into Word, which will be run whenever the macro is run. This specific macro is named AutoOpen, which instructs Windows to run the macro automatically whenever a Word file is opened.

MITRE ATT&CK Technique: [T1204.002](https://attack.mitre.org/techniques/T1204/002/)

## Questions to Answer:  
**1. Why is the "AutoOpen" macro name significant?**  

As explained above, a macro named AutoOpen will automatically be run every time a Word document is opened.  

**2. What defensive measures can organizations implement to block macro based attacks?**  

Microsoft Office can be configured to block execution of Macros in files downloaded from the internet. Macros can also be digitally signed, and execution can be limited to only macro signed by a trusted source.


## Task 2: Backdoor an Executable

## [Executable Backdoor Video](https://drive.google.com/file/d/1zJswo_h78-isQg9ku5zTyppDUTRxQJI6/view?usp=sharing)  

This attack achieves persistence by virtue of the backdoor being embedded in a commonly used program. This program will likely be used every day, and ideally might be a program set to auto-run on boot, allowing the payload to be run immediately when the system is started. It also achieves evasion, as the program is generally legitimately signed and commonly used for legitimate purposes, so it likely will not be detected by basic logging or anti-virus. 

MITRE ATT&CK Technique: [T1204.002](https://attack.mitre.org/techniques/T1204/002/)


## Questions to Answer:
**1. Why is it difficult for antivirus software to detect backdoored executables?**  

The executables will generally be signed by a trusted authority. The program will generally be used for legitimate purposes, so malicious activity will blend in with benign logs and traffic.  

**2. How could an attacker distribute a backdoored executable at scale?**  

The best case scenario for large scale distribution would be to compromise the source website that the executable is downloaded from. (this likely also allows them to change the listed file hash, which can prevent detection.) This is often not feasible, however. Instead, an attacker could replace a legitimate executable on a company file server with the backdoored version, leading any employees who download the file to be compromised.  

**3. What is the risk of using unsigned or unverified software from third-party sources?**  

It could be tampered with to include a backdoor, and it is unverifiable if there is no signature or file hash with which to verify that it is a legitimate file.


## Task 3: Credential Based Lateral Movement with PSExec

## [Task 3 Video](https://drive.google.com/file/d/10gbOrTKuE6ZOu6h9d-EDWCpuTOV40zv1/view?usp=sharing)

## Enumeration Commands Used:  

**Command:**
`ps`

**What the command reveals to an attacker:**
ps shows the list of all processes running on the system, along with their PIDs and UIDs. This allows them to map the processes on the system, as well as view potential processes that could be migrated to for privilege escalation purposes.

**MITRE ATT&CK ID:** T1057

***

**Command:**
`ipconfig`

**What the command reveals to an attacker:**
ipconfig shows the IP and MAC addresses of all interfaces on the system, which can tell the attacker about the machine and network segment that it is on.

**MITRE ATT&CK ID:** T1016

***

**Command:**
`sysinfo`

**What the command reveals to an attacker:**
sysinfo provides information about the system such as OS, architecture, and number of logged on users. Attackers can use this to profile the system, allowing them to tailor their techniques to the exact environment.

**MITRE ATT&CK ID:** T1082

***

**Command:**
`netstat -an`

**What the command reveals to an attacker:**
netstat shows all active network connections and listening ports, which an attacker can use to find vulnerable services with open ports, or other systems or databases that could be laterally moved to.

**MITRE ATT&CK ID:** T1049

***

**Command:**
`route`

**What the command reveals to an attacker:**
route shows athe IPv4 routing table of the system, which an attacker could use to understand the network layout or use the information for pivoting to internal subnets from the compromised system.

**MITRE ATT&CK ID:** T1018

***

**Command:**
`arp`

**What the command reveals to an attacker:**
arp shows the ARP cache of the system, which can help an attacker map the network, and uncover potential targets without sending any network traffic.

**MITRE ATT&CK ID:** T1018

***

**Command:**
`ls`

**What the command reveals to an attacker:**
ls displays the contents of the current directory on the compromised system, which can help an attacker find files or directories of interest that could be good exfiltration targets.

**MITRE ATT&CK ID:** T1083

***

**Command:**
`show_mount`

**What the command reveals to an attacker:**
show_mount list all mounted or mapped drives on the system, which could be useful for determining where sensitive information might be stored, or for finding mapped network drives.

**MITRE ATT&CK ID:** T1082

***


## Questions to Answer:  
1. **Why would you use reverse_https instead of reverse_tcp?**  

Because HTTPS traffic blends in with legitimate web traffic, while raw TCP will often be flagged.

2. **Why is using a non-default port important for operational security?**  

Because ports commonly used for cyber attacks like 4444 are often immediately flagged or blocked.

3. **Which of the 9 enumeration commands revealed the most valuable information for lateral movement and why?**  

netstat -an shows all active connections to other systems, which would be a great avenue for lateral movement.

4. **How does the getuid output confirm the stolen credential attack was successful?**  

It shows that the logged in user is the user whose credentials were stolen.


## Task 4: RDP as Initial Access

## [RDP Access Video](https://drive.google.com/file/d/1-OymwPNL83u6yj6H8r5ygQd9bYCPoAGL/view?usp=sharing)

RDP is used for initial access and lateral movement commonly, as it allows attackers to use stolen credentials for easy remote access. It also allows attackers to brute force username/passwords, as it isn't limited to a certain number of attempts by default.

**MITRE ATT&CK ID:** T1021.001

**Questions to Answer:**  

**How does an RDP session differ from a Meterpreter session in terms of attacker capabilities?**  

RDP gives the attacker a full GUI, rather than simply a command line. This allows them to navigate the system as if they were physically operating it, which can be helpful.

**Why is RDP a preferred method for attackers who want to interact with a graphical environment? **  

As stated above, RDP allows the attacker to use a GUI, rather than a command line, such as with Meterpreter or ssh.

**What network monitoring indicators would suggest unauthorized RDP access?**  

Connections on port 3389, especially when traffic is higher than normal, since that could indicate a brute force attack. A large amount of failed login attempts can also indicate this. Unknown or foreign IPs are also signs that it might be an unauthorized RDP connection.

**How can organizations restrict RDP access to reduce the attack surface?**  

They could configure RDP so port 3389 is not reachable from the internet, as well as implementing a VPN solution that must be used to connect to RDP. RDP login attempts should also be limited, so as to prevent brute force attacks.

