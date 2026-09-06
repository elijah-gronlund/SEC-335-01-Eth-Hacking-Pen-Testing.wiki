## Lab 1 Week 2 

---

**Goals for this Assignment**
- Run WinPEAS to enumerate a Windows 10 system for misconfigurations
- Interpret WinPEAS output to identify privilege escalation vectors
- Analyze common Windows privilege escalation paths
- Understand remediation strategies for identified vulnerabilities
- Exploit local privilege escalation vulnerabilities

---

### Task 1 WinPEAS Enumeration 

First thing I needed to do was simply get the WinPEAS file onto my Windows VM 
- Since there was no required method for this I simply, did this on my host machine by downloading the WinPEAs.ps1, and uploading it to my google drive using FireFox. Then I went onto my windows VM downloaded firefox and logged into google drive then downloaded the WinPEAs.PS1.

### BEFORE I DID THAT I RAN THESE COMMANDS IN AN ADMIN POWERSHELL
```
- Set-MpPreference -DisableRealtimeMonitoring $true 
- Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser
```

- Screenshot of WinPEAS banner and initial execution
<img width="763" height="437" alt="{11406177-DD5A-4E81-A417-44F03D7C6BFC}" src="https://github.com/user-attachments/assets/3210fd57-a1bd-4062-a92a-b6b5ed0eb198" />
- Screenshot of the color-coded output summary
<img width="992" height="119" alt="{4C7D4986-6115-44E5-8F53-43DFC95F559C}" src="https://github.com/user-attachments/assets/fc5fbef3-e4e0-4061-b871-b0978f0a8e33" />
- Output file saved as winpeas_output_[yourname].txt
<img width="740" height="491" alt="{08629BD3-68A1-4D0F-BA17-46FF8ACBDB52}" src="https://github.com/user-attachments/assets/195a7b0c-4009-40a6-93e8-d90a96b41217" />
- Document the command(s) used to run WinPEAS in your Tech Journal

1. What hash algorithm does WinPEAS use for verification? What is the file hash?
- SHA256 is the hash algorithm that WinPEAs uses for verification, 
<img width="891" height="61" alt="{A1023764-12B7-4B10-A313-6E2CA669F79F}" src="https://github.com/user-attachments/assets/ad4481b4-aeab-4e9e-a68f-d24954ea0713" />

2.What does the RED/YELLOW/GREEN color coding indicate?
- Red means special privilege over an object or misconfiguration 
- Green means protection is enabled or configuration is correct
- Yellow is indicating that something is linked  

3.How long did the full scan take? What factors affect scan duration?
- The scan took a good bit of time around 5 minutes, The resources that the VM has access to will dictate how fast the scan is able to complete as well as the scope of the scan. 

---

## Task 2 Setup Vulnerable VM 

- First Step here is to navigate to Canvas on our windows VM. then download the Zip file called `winlocalpriv_escalation.zip` The password to unzip this file will be `password`

- Now we are going to open up a PowerShell prompt within the now unzipped file, I like to do this by simply typing PowerShell into the file explorer path bar,
<img width="992" height="247" alt="image" src="https://github.com/user-attachments/assets/29e0bd05-0e21-470f-9bad-c96677f6ebde" />

leading to it opening up a PowerShell prompt

<img width="880" height="345" alt="image" src="https://github.com/user-attachments/assets/ba51181b-e137-40a2-bfbc-09d1c194f28c" />

Just a nice little trick I found 

- Now we are going to be running the following command in order to create 10 new vulnerabilities we can then exploit. 

`.\Setup-Lab.ps1 -BenignServicePath “./benign-service/benign-service.exe” -ExploitPayloadPath "exploit-payload/exploit-payload.exe" -LabUser "champuser"`


