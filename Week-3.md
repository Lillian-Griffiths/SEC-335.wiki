# LOLBins

## Task 1: LOLBin Identification and Documentation

| Binary | Legitimate Purpose | Abuse Method | MITRE ATT&CK ID |
| -------- | -------- | -------- | -------- |
| `C:\Windows\System32\wbem\wmic.exe` | WMIC is used as a command line interface to use WMI (Windows Management Instrumentation). WMI can be used to query system info, manage processes, and other such local or remote administration tasks. | Attackers can use WMIC for both reconnaissance and execution, such as by querying system information or using it to start processes. | [T1047](https://attack.mitre.org/techniques/T1047/) |
| `C:\Windows\System32\cmd.exe` | cmd is used for a wide range of legitimate administration tasks, as it is one of the main ways to execute commands on Windows. | Attackers can use cmd in many of the same ways as legitimate users. It can be used to execute other commands or programs that might be useful to the attacker. | [T1059/1059.003](https://attack.mitre.org/techniques/T1059/) |
