# Windows Local Privilege Escalation

## Task 1: WinPEAS Enumeration

<img width="1090" height="601" alt="image" src="https://github.com/user-attachments/assets/dcd7587e-1996-404e-827a-7d970ae8da75" />
WinPEAS banner<br>

</br>
<br>
**Questions to Answer:**

**What hash algorithm does WinPEAS use for verification? What is the file hash?**
<img width="584" height="104" alt="image" src="https://github.com/user-attachments/assets/a874c2ac-3289-4e8a-ab9d-becc882c33d1" />

**What does the RED/YELLOW/GREEN color coding indicate?**

Red indicates special privilege over an object or misconfiguration, yellow indicates links, and green indicates protection or that something is well configured.

**How long did the full scan take? What factors affect scan duration?**

The full scan could not finish, as the Windows VM froze when running it. I would imagine the main factor that affects the duration is the system specs.



## Task 2: Setup Vulnerable VM

To allow the setup script to be run, the execution policy can be set with `Set-ExecutionPolicy Bypass -Scope Process -Force`

The 10 vulnerabilities are listed below:  
<img width="362" height="201" alt="image" src="https://github.com/user-attachments/assets/99fd0dca-984f-446e-95cf-849be555a97e" />

**1. Unquoted Service Path**
   > An unquoted service path is a service that has a path with unquoted spaces in it, like `C:\Program Files\Vulnerable Service\Vulnerable Service.exe`. Windows will try to find the correct filepath in sequence, starting with `C:\Program.exe`, then `C:\Program Files\Vulnerable.exe`, etc. A malicious service can be placed somewhere that it will be run like this, and as long as the service runs with SYSTEM privileges, the malicious service will run as SYSTEM.

More info on this vulnerability can be found [here](https://medium.com/@SumitVerma101/windows-privilege-escalation-part-1-unquoted-service-path-c7a011a8d8ae).

To exploit an unquoted service path (`C:\Program Files\Vulnerable Service\Vulnerable Service.exe` for example), simply place a malicious service in `C:\Program Files\Vulnerable Service\Vulnerable.exe`, and it will be run with SYSTEM privileges.

To fix this vulnerability, place quotes around folders or files with spaces in the paths to service executables. It would also be a good idea to limit who can place files in places services might be located.

**2. AlwaysInstallElevated**
   > AlwaysInstallElevated is a windows policy that grants elevated privileges to applications during installation. A malicious program could exploit this vulnerability by including malicious code in the installer, which will be run with SYSTEM privileges when the installer is run.

More info on this vulnerability can be found [here](https://medium.com/@persecure/windows-privilege-escalation-alwaysinstallelevated-8e83f7d1bbc6).

To exploit this vulnerability, create a malicious msi file (this can be done with msfvenom), transfer it to the target machine, set up a listener, and run the payload on the target machine.

To fix this vulnerability, ensure that AlwaysInstallElevated is disabled in the registry.


**2. AlwaysInstallElevated**
   > AlwaysInstallElevated is a windows policy that grants elevated privileges to applications during installation. A malicious program could exploit this vulnerability by including malicious code in the installer, which will be run with SYSTEM privileges when the installer is run.

More info on this vulnerability can be found [here](https://medium.com/@persecure/windows-privilege-escalation-alwaysinstallelevated-8e83f7d1bbc6).

To exploit this vulnerability, create a malicious msi file (this can be done with msfvenom), transfer it to the target machine, set up a listener, and run the payload on the target machine.

To fix this vulnerability, ensure that AlwaysInstallElevated is disabled in the registry.
