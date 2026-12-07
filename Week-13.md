# Attacking AD

## Initial Access

<img width="506" height="304" alt="image" src="https://github.com/user-attachments/assets/1df134e5-faf2-4f55-9a85-7b7928f5f8a3" />  

All three ports required for the lab are open. Port 88 allows for TGT/TGS attacks: roasting, Golden and Silver Tickets. Port 389 allows for directory enumeration: users, SPNs, and group membership. Port 445 allows for file shares, command execution (smbexec/psexec), and payload staging.

<img width="257" height="110" alt="image" src="https://github.com/user-attachments/assets/32180ceb-591c-452a-92c1-5558894df636" />
  
The Kali machine is correctly configured with the mesh IP.

<img width="549" height="110" alt="image" src="https://github.com/user-attachments/assets/1d75915b-fd19-45d0-999e-adb72eb2f630" />
  
Map of the network