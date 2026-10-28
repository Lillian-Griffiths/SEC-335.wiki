***

**Command:**
`id`  

<img width="535" height="48" alt="image" src="https://github.com/user-attachments/assets/be4ca36a-5a06-4ce8-9d28-75e04e36615e" />

**What the command reveals to an attacker:**  
This command reveals the current user, as well as their uid, gid, and groups. Groups memberships are particularly important, as membership in sudoers or other admin groups would mean privilege escalation is trivial.

**MITRE ATT&CK ID:** T1033

***

**Command:**
`ps aux`  

<img width="797" height="241" alt="image" src="https://github.com/user-attachments/assets/37fe7a88-30bf-4709-b905-1c4ca82a54b1" />

**What the command reveals to an attacker:**  
This command reveals all currently running processes. It also includes the command that the process was started with, which can often reveal credentials that were passed directly as command line arguments.

**MITRE ATT&CK ID:** T1057

***

**Command:**
`ss -tulpn`  

<img width="1802" height="371" alt="image" src="https://github.com/user-attachments/assets/f34c4fa6-5982-41b7-878f-27e254a7b4bb" />

**What the command reveals to an attacker:**  
This command reveals all open network sockets and connections. Listening ports can reveal locally accessible services, and established connections can reveal good targets for lateral movement.

**MITRE ATT&CK ID:** T1049

***

**Command:**
`systemctl list-units --type=service --state=running`  

<img width="821" height="358" alt="image" src="https://github.com/user-attachments/assets/73a64edc-fd64-4338-9619-bcc333b9a36c" />

**What the command reveals to an attacker:**  
This command reveals all running services, giving an attacker a list of services to check for vulnerabilities, such as writable services or services running as root.

**MITRE ATT&CK ID:** T1007

***

**Command:**
`cat /etc/password`  

<img width="720" height="735" alt="image" src="https://github.com/user-attachments/assets/c60bb2c1-eaf9-4df9-a087-0b78c5f17f9f" />

**What the command reveals to an attacker:**  
This command reveals all local user accounts on the system. This reveals a list of usernames to use for brute-force attacks, as well as home directories where confidential information might be stored, such as SSH keys.

**MITRE ATT&CK ID:** T1087.001

***

**Command:**
`getent group`  

<img width="346" height="546" alt="image" src="https://github.com/user-attachments/assets/3ae06f05-9fc9-4bab-8562-05fa16a200ee" />

**What the command reveals to an attacker:**  
This command reveals all local groups, as well as all members of those groups. This gives an attacker knowledge of any custom groups that may be valuable, such as local admin groups. It also reveals valuable user accounts to target, such as those within the sudo or adm groups.

**MITRE ATT&CK ID:** T1069.001

*** 

**Command:**
`getent group sudo`  

<img width="349" height="53" alt="image" src="https://github.com/user-attachments/assets/37ef2cf3-ae44-45c2-8ed2-df11269e44a9" />

**What the command reveals to an attacker:**  
As above, this command reveals members of a local group. Specifying the sudo group narrows down targets to user accounts in that group, which might be buried in the long output if you view every local group.

**MITRE ATT&CK ID:** T1069.001

*** 

**Command:**
`ip a`  

<img width="861" height="317" alt="image" src="https://github.com/user-attachments/assets/62978b04-fb92-4cd6-87ef-ab0b3cafa8ca" />

**What the command reveals to an attacker:**  
This command reveals the local network configuration. Of note are the multiple network interfaces, which can indicate that the host bridges multiple networks, which allows the attacker to move between networks that they might not be able to reach otherwise.

**MITRE ATT&CK ID:** T1016

*** 

**Command:**
`iptables -L -n -v`  

<img width="874" height="188" alt="image" src="https://github.com/user-attachments/assets/a54bbb31-528a-462d-8a69-9cf3eb5865c3" />

**What the command reveals to an attacker:**  
This command reveals the local firewall policies. This informs the attacker of the ports or services they will be able to use for C2 or data exfiltration.

**MITRE ATT&CK ID:** T1016

*** 

**Command:**
`iptables -L -n -v`  

<img width="874" height="188" alt="image" src="https://github.com/user-attachments/assets/a54bbb31-528a-462d-8a69-9cf3eb5865c3" />

**What the command reveals to an attacker:**  
This command reveals the local firewall policies. This informs the attacker of the ports or services they will be able to use for C2 or data exfiltration. This command needs root to be executed, but you would generally use it post-privilege escalation anyway, so it works out.

**MITRE ATT&CK ID:** T1016

*** 

**Command:**
`ip neigh`  

<img width="471" height="66" alt="image" src="https://github.com/user-attachments/assets/f2b7a41f-073a-43bf-98c0-667fa48998f4" />

**What the command reveals to an attacker:**  
This command reveals the system's ARP table. This can give an attacker a list of targets for lateral movement, and since it's a cached table, no pings or packets are sent to identify other hosts, which can help evade detection.

**MITRE ATT&CK ID:** T1018

*** 

**Command:**
`smbstatus`  

<img width="996" height="199" alt="image" src="https://github.com/user-attachments/assets/4724cf40-5ee2-48bb-9b33-754cb9d193b8" />
**What the command reveals to an attacker:**  
This command reveals all current SMB connections and shares. There are none in the screenshot as the system is not using SMB currently. This can reveal shares where sensitive data might be stored. This command must be run as root.

**MITRE ATT&CK ID:** T1049

*** 

**Command:**
`hostnamectl`  

<img width="411" height="182" alt="image" src="https://github.com/user-attachments/assets/82ee5b07-dad0-4af4-bf3c-1ab16533a81c" />

**What the command reveals to an attacker:**  
This command reveals system information, including OS, Kernel, and hostname. Kernel and OS version are specifically important because they can reveal the exact exploit that can be used, as they are often specific to vulnerabilities in a certain version.

**MITRE ATT&CK ID:** T1082

*** 

**Command:**
`sudo -l`  

<img width="1021" height="115" alt="image" src="https://github.com/user-attachments/assets/70196e23-c799-4aa2-9473-cdda3a0a07b1" />

**What the command reveals to an attacker:**  
This command reveals the user's sudo privileges. This includes NOPASSWD entries, which are incredibly important for an attacker to find, as they allow the user to run specific commands as root without a password, which can lead to privilege escalation.

**MITRE ATT&CK ID:** T1548.003


*** 

**Command:**
`last`  

<img width="601" height="118" alt="image" src="https://github.com/user-attachments/assets/ef6c2963-ac30-4e8b-af94-7528288d5342" />

**What the command reveals to an attacker:**  
This command shows the login history of the system. This can show when admins or security employee accounts may be offline, which would present a good opportunity to attack, as alerts might not be seen immediately.

**MITRE ATT&CK ID:** T1033

*** 

**Command:**
`history`  

<img width="291" height="388" alt="image" src="https://github.com/user-attachments/assets/0636ea87-a0fb-4a91-ab75-45c7b8ca0fcb" />

**What the command reveals to an attacker:**  
This command shows the bash history of the specified user. You will generally only have access to the home directory of the logged in user, but with sudo privileges you can access any user's bash history file. This is extremely useful for uncovering passwords or tokens passed as command line arguments.

**MITRE ATT&CK ID:** T1552.003

*** 

**Command:**
`env`  

<img width="448" height="502" alt="image" src="https://github.com/user-attachments/assets/9f3117b5-663f-44b2-9155-fdaa0f612273" />

**What the command reveals to an attacker:**  
This command reveals the local system's environment variables. Programs and services often store confidential tokens or API keys in these variables, which can be stolen by an attacker.

**MITRE ATT&CK ID:** T1082

*** 

**Command:**
`find / -perm -4000 2>/dev/null`  

<img width="495" height="447" alt="image" src="https://github.com/user-attachments/assets/bdb9e7fd-0b1b-4a70-a136-f1e9b8f92fd6" />

**What the command reveals to an attacker:**  
This command finds binaries with the SUID bit set, so as to run with the owner's privileges rather than the current user's. This can allow the attacker to easily perform privilege escalation.

**MITRE ATT&CK ID:** T1548.001

*** 

**Command:**
`find / -perm -4000 2>/dev/null`  

<img width="495" height="447" alt="image" src="https://github.com/user-attachments/assets/bdb9e7fd-0b1b-4a70-a136-f1e9b8f92fd6" />

**What the command reveals to an attacker:**  
This command finds binaries with the SUID bit set, so as to run with the owner's privileges rather than the current user's. This can allow the attacker to easily perform privilege escalation.

**MITRE ATT&CK ID:** T1548.001

*** 

**Command:**
`getcap -r / 2>/dev/null`  

<img width="500" height="144" alt="image" src="https://github.com/user-attachments/assets/c2cd3939-e8ea-4d34-b95d-e919dbd39e7a" />

**What the command reveals to an attacker:**  
This command reveals file capabilities on the system. These are similar to SUID, but for specific actions rather than just running as a different user.

**MITRE ATT&CK ID:** T1083

*** 

**Command:**
`cat /etc/crontab`  

<img width="819" height="400" alt="image" src="https://github.com/user-attachments/assets/bfd9f9ec-4c82-47dc-8df3-360fb1e6f8ea" />

**What the command reveals to an attacker:**  
This command reveals all scheduled tasks. These are relevant to an attacker, since they might be run as root. If a root-run cron job is writable by the attacker, they can modify it to achieve privilege escalation.

**MITRE ATT&CK ID:** T1053

*** 

**Command:**
`ps aux | grep -iE 'falcon|crowdstrike|carbonblack|wazuh|osquery'`  

<img width="1073" height="36" alt="image" src="https://github.com/user-attachments/assets/d793f3e7-6759-451b-bdfc-8d6dcba4f24c" />

**What the command reveals to an attacker:**  
This command reveals all running security tools by filtering the ps aux results for common tools. This list is obviously not exhaustive, but with a large list of tools to check for in the command, it can be extremely helpful for an attacker, as it shows them what tools they will need to disable/evade.

**MITRE ATT&CK ID:** T1518.001

***

**Command:**
`dpkg -l`  

<img width="634" height="336" alt="image" src="https://github.com/user-attachments/assets/9cbed6cd-7ca8-4de2-984b-eb6c322f2890" />

**What the command reveals to an attacker:**  
This command lists all packages installed on the system. The output also includes version numbers, which can be cross referenced with a CVE database to find vulnerable packages that can be exploited.

**MITRE ATT&CK ID:** T1518

***

**Command:**
`uname -r`  

<img width="210" height="52" alt="image" src="https://github.com/user-attachments/assets/09c2a087-c3cc-4de7-b6b2-bd782d05ac84" />

**What the command reveals to an attacker:**  
This command reveals the local kernel build version. As above, this can be cross referenced with CVE databases to find exploits that will work on the specific kernel version installed on the system.

**MITRE ATT&CK ID:** T1082


