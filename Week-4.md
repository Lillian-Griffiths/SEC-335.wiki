# Data Staging and Exfiltration

## Task 1: Enumeration

**Command:**

schtasks /query /fo LIST /v

**Why an attacker would want this information:**
An attacker would be interested in tasks running as SYSTEM or another privileged account that could possibly be hijacked for privilege escalation.


