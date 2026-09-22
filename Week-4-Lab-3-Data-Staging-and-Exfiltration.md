## Goal 

---
- Use Living Off the Land Binaries (LOLBins) to enumerate host information and collect data
- Compress collected data using multiple Windows-native and third-party tools
- Establish a reverse shell and exfiltrate compressed archives via Meterpreter
- Decompress archives on the c2 server and verify data integrity
- Exfiltrate data using non-standard protocols (ICMP, DNS, SMTP) to evade detection
- Document each technique with screenshots and explain its value to an attacker

---
### Prerequisites 

1. Download the command-line version of 7-Zip to your Windows VM
2. Use the native Windows version of the tar command 
3. Read the documentation for PowerShell's Compress-Archive cmdlet
4. Read how to use makecab to create compressed files
5. Read how to decompress each of the compressed file types you create

---

### Task 1 


|#|Command|Description|
|--|--|--|
1 | `whoami /all` | Current user, groups, and privileges
2 | `tasklist /v` | Running processes
3 | `netstat -ano` | Open network sockets and connections
4 | `sc.exe query` | Running services
5 | `net user` | All local user accounts
6 | `net localgroup` | All local groups
7 | `net localgroup Administrators` | Users in the Administrators group
8 | `ipconfig /all` | Network configuration (IP, gateway, DNS)
9 | `netsh advfirewall firewall show rule name=all` | Firewall policies
10 | `arp -a` | ARP table
11 | `net session` | SMB sessions
12 | `systeminfo` | System information

---

Redirection Script for 
```
whoami /all > C:\temp\01_groups_and_privileges.txt
tasklist /v > C:\temp\02_running_processes.txt
netstat -ano > C:\temp\03_net_connections.txt
sc query > C:\temp\04_running_services.txt
net user > C:\temp\05_local_users.txt
net localgroup > C:\temp\06_local_groups.txt
net localgroup Administrators > C:\temp\07_admins.txt
ipconfig /all > C:\temp\08_net_configurations.txt
netsh advfirewall firewall show rule name=all > C:\temp\09_firewall_policies.txt
arp -a > C:\temp\10_arp_table.txt
net session > C:\temp\11_smb_sessions.txt
systeminfo > C:\temp\12_system_info.txt

```
- Script from Jack Brooks 

After creating script in `C:\temp` and executing it here is what we are left with 
<img width="982" height="551" alt="image" src="https://github.com/user-attachments/assets/47bb3bb7-e2f1-4daa-93a9-8743ec51ed7c" />

---
### Command 1 Users Groups Privileges 
`whoami /all > C:\temp\01_groups_and_privileges.txt`
<img width="1085" height="598" alt="image" src="https://github.com/user-attachments/assets/e0b6ccde-0dfe-4fc2-a4b6-132a4a2b7529" />

<img width="763" height="237" alt="image" src="https://github.com/user-attachments/assets/f3ffcf76-b60b-46be-9c4a-4d4ac3ac23d1" />

---
### Command 2 Running processes 
`tasklist /v > C:\temp\02_running_processes.txt`


netstat -ano > C:\temp\03_net_connections.txt
sc query > C:\temp\04_running_services.txt
net user > C:\temp\05_local_users.txt
net localgroup > C:\temp\06_local_groups.txt
net localgroup Administrators > C:\temp\07_admins.txt
ipconfig /all > C:\temp\08_net_configurations.txt
netsh advfirewall firewall show rule name=all > C:\temp\09_firewall_policies.txt
arp -a > C:\temp\10_arp_table.txt
net session > C:\temp\11_smb_sessions.txt
systeminfo > C:\temp\12_system_info.txt
