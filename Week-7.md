# Linux Privilege Escalation

## Phase 0: Enumeration
<img width="1081" height="182" alt="image" src="https://github.com/user-attachments/assets/4d13534e-b20e-4f34-bd4f-be5f382c4d8b" />

This is two commands. `id` tells us bthomas's uid, gid, and groups. `sudo -l` lists the sudo rights bthomas has.  

<img width="877" height="674" alt="image" src="https://github.com/user-attachments/assets/03af5179-bc8a-46df-a042-5fd180329b07" />

LinPEAS-ng is a utility for automating the process of discovering privilege escalation vectors on Linux, similar to WinPEAS used in week 1.

| Manual Enumeration Command | Output | Revealed Vector |
| :--- | :--- | :--- |
| `sudo -l` | <img width="452" height="151" alt="image" src="https://github.com/user-attachments/assets/c4d3e241-7541-4127-b9af-9935baf1882c" /> | Vector 2, sudo NOPASSWD wildcard |
| `find / -perm -4000 -type f 2>/dev/null` | <img width="512" height="466" alt="image" src="https://github.com/user-attachments/assets/7c532808-bf53-4290-87a5-6c5fad3d4892" /> | Vector 7, SUID binary |
| `ls -la /etc/cron.d/ /etc/crontab` | <img width="591" height="327" alt="image" src="https://github.com/user-attachments/assets/141dc321-099f-4bfe-a47d-44dfba581b4f" /> | Vectors 1, 3, and 4, scheduled tasks that run as root |
| `grep -R "" /etc/cron.d/ 2>/dev/null` | <img width="945" height="278" alt="image" src="https://github.com/user-attachments/assets/dc79abe4-01fe-4458-b0bc-b72379428d1a" /> | Identifies scripts that are run by root. |
| `find /opt /usr/local /etc -writable -type d 2>/dev/null` | <img width="601" height="78" alt="image" src="https://github.com/user-attachments/assets/66977eb9-874d-49a6-be39-b46b1480af8f" /> | Vectors 1, 4, 5, 6, world writable directories|
| `find /opt /etc -writable -type f 2>/dev/null` | <img width="511" height="117" alt="image" src="https://github.com/user-attachments/assets/591228af-02bb-4c71-8f1e-acd92d9ebac2" /> | Vector 3, writable root owned files |
| `cat /etc/profile.d/*.sh` | <img width="573" height="112" alt="image" src="https://github.com/user-attachments/assets/2626f1b1-ce06-4f05-9151-0e7a7c48eb6c" /> | Vector 5, path manipulation |

## Vector 1: Writable Directory and Root Cron

<img width="1284" height="239" alt="image" src="https://github.com/user-attachments/assets/aa3f41d8-fc00-4886-a3f7-e05238bfa7ab" />
  
As the screenshot shows, running the root shell after it has been written by the scheduled task results in an effective user id of root. The screenshot of `ss -plunt` is included, but I don't understand from the lab doc how it relates to privilege escalation, so I would love an explanation for that. `whoami` also returns root, so I am operating as root, but I don't see any reference to that in the `ss -plunt` output.

## Vector 2: sudo NOPASSWD wildcard

<img width="539" height="85" alt="image" src="https://github.com/user-attachments/assets/616876c9-a3d3-4135-a551-e23b65f60742" />

The screenshot above shows proof of successful privilege escalation.

## Vector 3: World-Writable Root Cron script

<img width="665" height="143" alt="image" src="https://github.com/user-attachments/assets/5f4d229c-48fd-4b18-9b3f-03d826dd111b" /> 

As with V1, executing the root shell after it has been written by the scheduled tasks results in an euid of root.

## Vector 4: Missing Binary in a Writable Path

<img width="664" height="156" alt="image" src="https://github.com/user-attachments/assets/83bed6fe-657e-49ff-b117-4cfc7c9f62af" />

As with V1 and V3, the script is executed by root, giving us privilege escalation to a root shell.

## Vector 5:

<img width="667" height="225" alt="image" src="https://github.com/user-attachments/assets/76b7786c-e85f-4a03-9b10-3d0aa1332b4b" />

As the PATH includes the world writable directory at the start, it checks and finds our malicious version of ls there first, executing it and creating the root shell.

## Vector 6:

<img width="695" height="693" alt="image" src="https://github.com/user-attachments/assets/6dd17208-c13a-49e7-9aa5-84b0f6191b15" />

The screenshot shows that the login triggers the MOTD script, creating the root shell that can then be accessed and used for privilege escalation.

## Vector 7:

<img width="757" height="72" alt="image" src="https://github.com/user-attachments/assets/504f1b86-df21-4384-afe8-069bac79a34a" />

The screenshot shows that privilege escalation has been achieved by virtue of Python having the SUID bit set.