# Initial Access and Execution

## Task 1: Macro Creation and Delivery  

## [Macro Execution and Metasploit Video](https://drive.google.com/file/d/1ER96A6Ib0TbO31_1pVcgkDJLQaX9PLVY/view?usp=sharing)

This macro achieves code execution by embedding a VBA script into Word, which will be run whenever the macro is run. This specific macro is named AutoOpen, which instructs Windows to run the macro automatically whenever a Word file is opened.

MITRE ATT&CK Technique: [T1204.002](https://attack.mitre.org/techniques/T1204/002/)

## Questions to Answer:  
**1. Why is the "AutoOpen" macro name significant?**  

As explained above, a macro named AutoOpen will automatically be run every time a Word document is opened.  

**2. What defensive measures can organizations implement to block macro based attacks?**  

Microsoft Office can be configured to block execution of Macros in files downloaded from the internet. Macros can also be digitally signed, and execution can be limited to only macro signed by a trusted source.


## Task 2: Backdoor an Executable

## [Executable Backdoor Video](https://drive.google.com/file/d/1zJswo_h78-isQg9ku5zTyppDUTRxQJI6/view?usp=sharing)  

This attack achieves persistence by virtue of the backdoor being embedded in a commonly used program. This program will likely be used every day, and ideally might be a program set to auto-run on boot, allowing the payload to be run immediately when the system is started. It also achieves evasion, as the program is generally legitimately signed and commonly used for legitimate purposes, so it likely will not be detected by basic logging or anti-virus. 

MITRE ATT&CK Technique: [T1204.002](https://attack.mitre.org/techniques/T1204/002/)


## Questions to Answer:
**1. Why is it difficult for antivirus software to detect backdoored executables?**  

The executables will generally be signed by a trusted authority. The program will generally be used for legitimate purposes, so malicious activity will blend in with benign logs and traffic.  

**2. How could an attacker distribute a backdoored executable at scale?**  

The best case scenario for large scale distribution would be to compromise the source website that the executable is downloaded from. (this likely also allows them to change the listed file hash, which can prevent detection.) This is often not feasible, however. Instead, an attacker could replace a legitimate executable on a company file server with the backdoored version, leading any employees who download the file to be compromised.  

**3. What is the risk of using unsigned or unverified software from third-party sources?**  

It could be tampered with to include a backdoor, and it is unverifiable if there is no signature or file hash with which to verify that it is a legitimate file.


## Task 3: Credential Based Lateral Movement with PSExec

## [Task 3 Video](https://drive.google.com/file/d/10gbOrTKuE6ZOu6h9d-EDWCpuTOV40zv1/view?usp=sharing)
