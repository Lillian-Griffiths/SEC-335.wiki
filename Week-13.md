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

