# Web Application Exploitation and Discovery
## Task 1: Burp Setup
<img width="1396" height="185" alt="image" src="https://github.com/user-attachments/assets/514db385-45a1-4887-980b-e6e03065b3ae" />

## Task 2: Mapping
| Endpoint | Method | Who | Where you find it in the UI | Interesting input |
|---|---|---|---|---|
| /lookup | GET | anyone | Bill Lookup | connection |
| /quick/check | GET | anyone | Quick Check | connection |
| /login, /register | POST | anyone | Login / Register | email, password, customerId, ... |
| /admin/login | POST | anyone | Staff (top right) | email, password |
| /home, /home/pay, /home/quick | GET | customer | My Dashboard | none |
| /home/profile, /home/profile/update | GET | customer | My Account | id, name, email, address, password |
| /home/upload, /home/upload/avatar | POST | customer | Upload Documents | file uploads (file, avatar) |
| /home/pdf | POST | customer | My Dashboard | month, year |
| /admin, /admin/store, /admin/updaterate | GET/POST | staff | Admin Dashboard | bill fields, rate |
| /admin/customers | GET | staff | Customers | q |
| /admin/tools, /admin/tools/ping | GET | staff | Diagnostics | host |
| /robots.txt | GET | anyone | URL only | none |
| /install-notes.txt | GET | anyone | URL only | Not input, but admin credentials are stored here. |

## Task 3: Information Disclosure

<img width="639" height="474" alt="image" src="https://github.com/user-attachments/assets/90100066-7c3a-4771-a02e-05fa6d13e997" />

install-notes.txt

<img width="253" height="98" alt="image" src="https://github.com/user-attachments/assets/8ead71b6-e697-4045-8c40-64963f4692d9" />

robots.txt

## Task 4: SQL Injection for Authentication Bypass

<img width="638" height="370" alt="image" src="https://github.com/user-attachments/assets/3d0b95a6-fd4f-496d-a08a-ca6b2e70c760" />

Logged in as Marcus

<img width="644" height="301" alt="image" src="https://github.com/user-attachments/assets/d6bf1bb0-8656-48eb-a4a1-5cd08903cd7c" />

Logged in as admin (Anita Deshmukh)

## Task 5: sqlmap Automation

<img width="644" height="499" alt="image" src="https://github.com/user-attachments/assets/b483e163-39eb-4624-a309-3ce6780a9306" />

Dump from running sqlmap on /lookup

<img width="638" height="133" alt="image" src="https://github.com/user-attachments/assets/a91956ef-d7ef-499f-bc50-182b1d60b6b1" />

Injection points located by sqlmap

## Task 6: Upload Filter Bypass

<img width="623" height="291" alt="image" src="https://github.com/user-attachments/assets/a3c8cafb-269f-4c20-b540-7941e7425ad2" />

.php extension not allowed

<img width="481" height="67" alt="image" src="https://github.com/user-attachments/assets/ba74f4fc-2e54-47e3-ab50-9162f3269164" />

.phtml file uploaded

<img width="555" height="163" alt="image" src="https://github.com/user-attachments/assets/96f2ee57-4f18-4272-a110-cdc0c3ff4828" />

Running commands through the uploaded shell via GET query

## Task 7: File Upload RCE

<img width="396" height="47" alt="image" src="https://github.com/user-attachments/assets/955f0677-3210-49c0-9e01-0f3160677808" />

Request frozen in burp

<img width="618" height="76" alt="image" src="https://github.com/user-attachments/assets/031e8b4a-05d9-4777-94b5-110ef8c65de9" />

Uploaded successfully after changing the content type

<img width="562" height="163" alt="image" src="https://github.com/user-attachments/assets/646cc69f-45f9-4ba1-8907-6fcdc2db8ad2" />

Run via GET request after being uploaded

<img width="608" height="77" alt="image" src="https://github.com/user-attachments/assets/348d06b1-78f9-49bb-9ac5-71929f72dcc2" />

Fails when not edited in burp

<img width="667" height="318" alt="image" src="https://github.com/user-attachments/assets/28fb3c6e-ee7a-436e-803d-473054037e20" />

Stealing the .env file

## Task 8: Command Injection

<img width="643" height="252" alt="image" src="https://github.com/user-attachments/assets/96f65cc5-129c-45d0-b63d-fb26e488a416" />

Command injected into the network diagnostic tool

<img width="511" height="653" alt="image" src="https://github.com/user-attachments/assets/39a5166c-d8b5-418b-a3f4-bee4776434fb" />

id and .env access verified through the command shell.
