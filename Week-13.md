# Attacking AD

## Setup

<img width="506" height="304" alt="image" src="https://github.com/user-attachments/assets/1df134e5-faf2-4f55-9a85-7b7928f5f8a3" />  

All three ports required for the lab are open. Port 88 allows for TGT/TGS attacks: roasting, Golden and Silver Tickets. Port 389 allows for directory enumeration: users, SPNs, and group membership. Port 445 allows for file shares, command execution (smbexec/psexec), and payload staging.

<img width="257" height="110" alt="image" src="https://github.com/user-attachments/assets/32180ceb-591c-452a-92c1-5558894df636" />
  
The Kali machine is correctly configured with the mesh IP.

<img width="549" height="110" alt="image" src="https://github.com/user-attachments/assets/1d75915b-fd19-45d0-999e-adb72eb2f630" />
  
Map of the network

<img width="565" height="288" alt="image" src="https://github.com/user-attachments/assets/9914d744-70da-47b9-bb04-5c6c0ea7efb9" />
  
This diagram above shows the AS/TGS exchange. The PAC claims the identity of the user, and is signed by the KDC.

## Initial Access

<img width="876" height="276" alt="image" src="https://github.com/user-attachments/assets/7adc9b19-c783-4aae-a31b-5bb2dd00cbc2" />

## Recon

<img width="1229" height="266" alt="image" src="https://github.com/user-attachments/assets/e8faeabd-be2f-4674-8424-f4a0e7963671" />

<img width="648" height="258" alt="image" src="https://github.com/user-attachments/assets/3ea6117f-b370-444c-b019-cd1121dddf6c" />

<img width="1001" height="91" alt="image" src="https://github.com/user-attachments/assets/d728a8e8-58e3-44fd-8ae3-a905e3878876" />
  
The SPN sweep does not function in this lab, as the active directory modules aren't installed (and can't be installed, as the machine doesn't have internet access.)

It is notable that there is a service admin account, as it will have an SPN. Any user can request a ticket encrypted by the account's password hash, and then crack it offline. With a human admin account, this would not be possible.

## Kerberoasting

<img width="1047" height="126" alt="image" src="https://github.com/user-attachments/assets/a0384f6b-e4b4-4820-916a-45764d691c96" />

<img width="940" height="144" alt="image" src="https://github.com/user-attachments/assets/b07144a2-a235-4291-b3a5-f336df371602" />

<img width="705" height="140" alt="image" src="https://github.com/user-attachments/assets/307ced2a-fa76-46cc-8a7f-e76c187c894f" />

By running the command `C:\Tools\rubeus.exe kerberoast /domain:ws08.local /dc:192.168.77.53 /creduser:ws08.local\student01 /credpassword:ChamplainWaze! /nowrap`, we have obtained the hashes and usernames for three accounts.

## Cracking

<img width="407" height="105" alt="image" src="https://github.com/user-attachments/assets/a5df7089-7120-4c96-8258-7259d228ba70" />

| Account | SPN | Password |
|---|---|---|
| svc_sql | MSSQLSvc/ws08-sql.ws08.local:1433 | sunshine1! |
| svc_iis | HTTP/intranet.ws08.local | chocolate1! |
| svc_backup | HTTP/ws08-backup.ws08.local | trustno1! |


## DCSync

<img width="764" height="663" alt="image" src="https://github.com/user-attachments/assets/b8753bba-0527-4fa6-8314-eda8cd2d1585" />
  
Running `impacket-secretsdump 'ws08.local/svc_backup:trustno1!@192.168.77.53' > dump.txt` returns all the domain keys.

<img width="828" height="325" alt="image" src="https://github.com/user-attachments/assets/c7891c75-2df2-4c70-aa41-071ba0949156" />

DCSync traffic is hard for defenders to spot because it is functionally a totally legitimate request. As long as the account has the correct permissions, it'll allow the traffic, since it seems legitimate.

## Golden Ticket

To get around the time match issues, I would generally use faketime, but it is not installed on my Kali machine and I do not have internet access to install it with. Therefore, I set the time manually to match the DC's time.  

<img width="1304" height="431" alt="image" src="https://github.com/user-attachments/assets/5f64f3e2-62c4-4d01-9f37-d93ccf558749" />

<img width="1171" height="422" alt="image" src="https://github.com/user-attachments/assets/825ee8ca-ee0e-4a30-9e0f-16a7437f3364" />


Once again, the time is desynced from the DC. This is fixed by using net time set to set it via IP.   

<img width="340" height="39" alt="image" src="https://github.com/user-attachments/assets/27ccea0b-a835-4030-8924-34cbca47953d" />


<img width="920" height="427" alt="image" src="https://github.com/user-attachments/assets/8dbbca15-9b72-4d15-bb0b-18915a57ed8c" />

## Silver Ticket

<img width="1162" height="416" alt="image" src="https://github.com/user-attachments/assets/a029d46c-8d48-4181-aedd-c5bebd3a439c" />

Silver ticket forged for cifs/ws08-dc.ws08.local. 

The difference between golden and silver tickets is that a golden ticket is a TGT signed with the KRBTGT account's key, while a silver ticket is a service ticket signed with the service account's hash. The golden ticket allows access to any service in the domain, while a silver ticket allows access to one specific service. Silver tickets are presented straight to the service, so they don't generate any Kerberos logs, making them much stealthier than golden tickets.

## Post Exploitation

To ensure we have a persistent backdoor, we can add a new domain administrator.  

<img width="678" height="269" alt="image" src="https://github.com/user-attachments/assets/610444a8-b02f-45cb-867e-98a4f30152e4" />

We can also use a scheduled task to execute arbitrary code at every startup.  

<img width="695" height="157" alt="image" src="https://github.com/user-attachments/assets/526b1fd1-da90-4526-b342-4a8996923c19" />

Once we have persistence, we can hunt for information worth stealing, including shares, backups, and install files.

<img width="425" height="311" alt="image" src="https://github.com/user-attachments/assets/96796f1f-ad7a-4e79-9a1d-ec4a1def3619" />

<img width="479" height="375" alt="image" src="https://github.com/user-attachments/assets/43b510b3-be2b-417a-9974-c91feaf482ae" />

<img width="549" height="234" alt="image" src="https://github.com/user-attachments/assets/e3b63c39-05f0-4cff-9868-9ad2e5828482" />

<img width="1016" height="259" alt="image" src="https://github.com/user-attachments/assets/786568d7-57b4-4dfe-b7dc-0aca1088fbe5" />

## Detection

Detection 1: Kerberoasting

Event ID: 4769 – Kerberos service ticket requested.

Kerberoasting can be detected by monitoring unusual service ticket requests, particularly those using RC4 encryption (0x17). Multiple requests for different service accounts may indicate an attempt to obtain tickets for offline password cracking.

Detection Query:

```bash

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769} -MaxEvents 100 | Where-Object {$_.Message -match '0x17'} | Format-List TimeCreated,Id,Message

```

False Positive Reduction: Compare requests against normal account activity and investigate unexpected RC4 usage, especially involving privileged service accounts.

Detection 2: Golden Ticket

Event IDs: 4768, 4769, 4624, 4672.

Golden Ticket attacks involve forging Kerberos authentication tickets using compromised krbtgt credentials. Unusual privileged logons, suspicious service ticket requests, and authentication activity that does not match normal patterns may indicate ticket forgery.

Detection Query:

```bash

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768,4769,4624,4672} -MaxEvents 100 | Format-List TimeCreated,Id,Message

```

False Positive Reduction: Correlate authentication events across domain controllers, establish normal login patterns, and investigate unexpected privileged access rather than relying on individual events.

Detection 3: Backdoor Account and Persistence

Event IDs: 4720, 4728, 4732, 4698.

Unauthorized account creation, privileged group membership changes, and scheduled task creation can indicate attempts to establish persistence within a domain.

Detection Query:

```bash

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720,4728,4732,4698} -MaxEvents 100 | Format-List TimeCreated,Id,Message

```
False Positive Reduction: Monitor account creation and additions to privileged groups, maintain an inventory of authorized administrators, and investigate unfamiliar scheduled tasks.


Actual Detection Hunt

<img width="1469" height="302" alt="image" src="https://github.com/user-attachments/assets/85b480aa-feb3-43ea-9155-17d4855a27cb" />


The following PowerShell command was used to search the Domain Controller's Security Event Log for account creation and privilege escalation:

```bash

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720,4728,4732,4698} -MaxEvents 100 | Format-List TimeCreated,Id,Message

```

The investigation identified Event ID 4720 at 11:38:30 PM on December 8, 2026, showing that the ws08backdoor account was created by Docker. Event ID 4728 occurred at 11:38:47 PM, showing that the same account was added to the Domain Admins group. The two events occurred only 17 seconds apart, indicating account creation followed by immediate privilege escalation. 

<img width="1464" height="660" alt="image" src="https://github.com/user-attachments/assets/fbd0a765-da59-4f0f-94ac-800f9cd16720" />

<img width="1108" height="965" alt="image" src="https://github.com/user-attachments/assets/6692b35d-8a45-46a7-8cfd-39f8acaf336b" />
Detection and Prevention

To reduce false positives, administrators should establish baselines for normal authentication activity, maintain inventories of authorized service accounts, and monitor privileged group membership changes. Unexpected account creation, unusual Kerberos encryption usage, and unfamiliar scheduled tasks should be investigated and correlated with other security events before being classified as malicious.
