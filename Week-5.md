# Initial Access and Execution

## [Macro Execution and Metasploit Video](https://drive.google.com/file/d/1El9nT7B8plrP0Rlf-xjSpgbMv1jl949D/view?usp=sharing)

This macro achieves code execution by embedding a VBA script into Word, which will be run whenever the macro is run. This specific macro is named AutoOpen, which instructs Windows to run the macro automatically whenever a Word file is opened.

MITRE ATT&CK Technique: [T1204.002](https://attack.mitre.org/techniques/T1204/002/)

## Questions to Answer:  
1. Why is the "AutoOpen" macro name significant?  
As explained above, a macro named AutoOpen will automatically be run every time a Word document is opened.  
2. What defensive measures can organizations implement to block macro based attacks?  
Microsoft Office can be configured to block execution of Macros in files downloaded from the internet. Macros can also be digitally signed, and execution can be limited to only macro signed by a trusted source.