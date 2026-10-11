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
| hashdump | `hashdump` | Failed (requires SYSTEM) |
| enumdesktops | `enumdesktops` | Identified interactive and non-interactive desktops accessible to current user |
| ps| `ps` | Lists all running processes. Some such as lsass.exe is running as SYSTEM, which presents a good target to migrate to later. |