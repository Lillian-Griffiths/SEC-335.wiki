# Web Pentesting

## Vulnerability 1: installation-notes.txt

<img width="901" height="540" alt="image" src="https://github.com/user-attachments/assets/58ff50c6-5f83-468c-b13e-70149a751bae" />

This installation notes file was left accessible in the web root. It is an extreme vulnerability, as it reveals admin passwords for the staff console and the database, as well as directory listings for other tools that can be exploited. This vulnerability results in unauthorized access.

<img width="845" height="381" alt="image" src="https://github.com/user-attachments/assets/16cc9fee-2886-4f65-b37a-ca621338d0ec" />  

Using the credentials and admin console location listed in the installation notes, unauthorized admin access has been achieved.

## Vulnerability 2: Command Injection

<img width="708" height="477" alt="image" src="https://github.com/user-attachments/assets/8da4cc17-3e62-4c70-8782-a73409557278" />

We can see that the network diagnostic tool is misconfigured such that we can pass arbitrary commands by separating them with a semicolon.

<img width="1683" height="399" alt="image" src="https://github.com/user-attachments/assets/225bc1ef-4da4-4adc-b25f-38ec221ad61c" />

<img width="806" height="220" alt="image" src="https://github.com/user-attachments/assets/3f8e7619-c23b-4510-9b69-9e76b4843ee7" />

We can set up a netcat listener for a reverse shell, as pictured above.


## Vulnerability 3: SQL Injection for Authorization Bypass

<img width="680" height="567" alt="image" src="https://github.com/user-attachments/assets/9423368a-d381-46ca-93a7-7d149ec7b915" />  

On our first attempt, the browser refuses the payload. This is a client side check, so it can be bypassed by initially using a valid input, then modifying the packet in the burp intercept.

<img width="402" height="749" alt="image" src="https://github.com/user-attachments/assets/b0091c96-de4c-406d-8b72-bd786625cbc7" />

<img width="1088" height="645" alt="image" src="https://github.com/user-attachments/assets/aab36e71-1bc0-427a-ad33-3daa45f55786" />

This results in us bypassing the login form, and automatically being logged in as the first available user.

We can also use sqlmap to dump certain tables. I saved the POST request to a txt file, then ran `sqlmap -r req.txt -p u_id --batch --dbs` to find the right DB. From there, I run `sqlmap -r req.txt -p u_id --batch -D oas --tables` to find interesting tables. I find the t_admin table, so I dump that. This returns the login details for both admins.

<img width="684" height="61" alt="image" src="https://github.com/user-attachments/assets/a2bc800a-5094-4446-abfe-dfb4160d1b89" />
<img width="815" height="238" alt="image" src="https://github.com/user-attachments/assets/7ec2098f-e54d-42e9-b050-f7b87ef58f6a" />

