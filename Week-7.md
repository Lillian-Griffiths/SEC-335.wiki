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