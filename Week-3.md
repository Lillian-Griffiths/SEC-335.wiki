# LOLBins

## Task 1: LOLBin Identification and Documentation

| Binary | Legitimate Purpose | Abuse Method | MITRE ATT&CK ID |
| -------- | -------- | -------- | -------- |
| `C:\Windows\System32\wbem\wmic.exe` | WMIC is used as a command line interface to use WMI (Windows Management Instrumentation). WMI can be used to query system info, manage processes, and other such local or remote administration tasks. | Attackers can use WMIC for both reconnaissance and execution, such as by querying system information or using it to start processes. | [T1047](https://attack.mitre.org/techniques/T1047/) |
| `C:\Windows\System32\cmd.exe` | cmd is used for a wide range of legitimate administration tasks, as it is one of the main ways to execute commands on Windows. | Attackers can use cmd in many of the same ways as legitimate users. It can be used to execute other commands or programs that might be useful to the attacker. | [T1059](https://attack.mitre.org/techniques/T1059/)/[T1059.003](https://attack.mitre.org/versions/v13/techniques/T1059/003/) |
| `C:\Windows\System32\ntdsutil.exe` | ntdsutil is used to manage and troubleshoot AD DS. It can be used to create AD snapshots, repair ntds.dit, and more. | Attackers will generally use ntdsutil to make a copy of ntds.dit. This file includes usernames and password hashes for all domain users, which can be exfiltrated and cracked offline. | [T1003.003](https://attack.mitre.org/techniques/T1003/003/) |
| `C:\Windows\System32\netsh.exe` | netsh is used by legitimate users to configure network and firewall settings. | Attackers will commonly use netsh to add a netsh helper dll, which will execute whenever Netsh.exe is executed. | [T1546.007](https://attack.mitre.org/techniques/T1546/007/) |
| `C:\Windows\System32\tasklist.exe` | tasklist is used to list all running processes. This can be used for troubleshooting, as well as ensuring that only allowed processes are running. | Attackers can use tasklist to discover the applications running on the system, which can help them better tailor their techniques to the environment. | [T1057](https://attack.mitre.org/techniques/T1057) |
