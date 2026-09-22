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

## Compression

<img width="606" height="295" alt="image" src="https://github.com/user-attachments/assets/a50c74f7-749d-44eb-953e-b242aa7a7e2e" />

Compression with 7-Zip

<img width="594" height="359" alt="image" src="https://github.com/user-attachments/assets/858fe529-11c6-45cc-90ed-4326fbd5d4c2" />

Compression with tar

<img width="535" height="36" alt="image" src="https://github.com/user-attachments/assets/ccd39047-ecd4-482d-851c-b655a49f1cc3" />

Compression with Compress-Archive

<img width="554" height="209" alt="image" src="https://github.com/user-attachments/assets/fa95fbd5-ca5f-469f-ae12-3a3b603109e0" />

Compression with makecab

***

[.bat enumeration file](https://github.com/Lillian-Griffiths/SEC-335/blob/main/enum.bat)

[Output files for each enumeration command](https://github.com/Lillian-Griffiths/SEC-335/tree/main/enumeration_output)


## Exploitation via C2 Channel

<img width="670" height="232" alt="image" src="https://github.com/user-attachments/assets/e7e281de-6b22-4787-b444-40195dc22cc9" />

Meterpreter session established

<img width="663" height="113" alt="image" src="https://github.com/user-attachments/assets/2e8d1d80-bbb7-48ff-8909-690ae5ddd986" />
<img width="662" height="106" alt="image" src="https://github.com/user-attachments/assets/be203636-6965-41ad-947a-497bfe4ffaee" />
<img width="658" height="109" alt="image" src="https://github.com/user-attachments/assets/d0864b63-e7f2-498a-93c0-26d876d897bf" />
<img width="662" height="110" alt="image" src="https://github.com/user-attachments/assets/654be722-6f79-456c-b799-d93086544931" />

Files exfiltrated via Meterpreter download

<img width="603" height="282" alt="image" src="https://github.com/user-attachments/assets/ec360936-fa41-4bc2-9963-b3c0d4fed6d9" />

Files displayed via ls -la on Kali VM

## Task 3: Archive Decompression and Verification


## [Depackaging and Verification Video](https://drive.google.com/file/d/1FCIQybGBPOoxXTdi0WYYp57sGY5KUClj/view?usp=sharing)

## Questions to answer:
**1. Which archive format produced the smallest file?**  
7-Zip produced the smallest file, by about 5 KiB.  

**2. Which compression tool was the easiest to use?**  
7-Zip was also the easiest to use, at least for me. I might be biased, however, as I've nearly exclusively used 7-Zip for most of my life.

## Task 4: Non-standard Protocol Exfiltration

## [Non-standard Exfiltration Video](https://drive.google.com/file/d/1El9nT7B8plrP0Rlf-xjSpgbMv1jl949D/view?usp=sharing)