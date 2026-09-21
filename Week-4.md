# Data Staging and Exfiltration

## Task 1: Enumeration

**Command:**

schtasks /query /fo LIST /v

**Why an attacker would want this information:**
An attacker would be interested in tasks running as SYSTEM or another privileged account that could possibly be hijacked for privilege escalation.

***

**Command:**

wmic qfe list brief /format:table

**Why an attacker would want this information:**
This command shows the list of installed updates and hotfixes. By learning what security updates are or aren't installed, an attacker can better tailor their attacks to the system.

***

**Command:**
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"

**Why an attacker would want this information:**
This command shows the list of programs that auto-run at startup. If a vulnerable program is set to auto-run, it could be hijacked or replaced to achieve persistence or privilege escalation.

***

**Command:**
net share

**Why an attacker would want this information:**
This command shows the list of network shares, where sensitive data might be stored. If any of the shares are accessible to the user accounts compromised by the attacker, they could gain access to this data.

***

**Command:**
driverquery /v /fo table

**Why an attacker would want this information:**
This command list all installed drivers on the system. An attacker could look for vulnerable third-party drivers that might have exploitable vulnerabilities.

