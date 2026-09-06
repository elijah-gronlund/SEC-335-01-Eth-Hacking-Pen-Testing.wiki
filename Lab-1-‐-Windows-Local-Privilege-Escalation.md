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
