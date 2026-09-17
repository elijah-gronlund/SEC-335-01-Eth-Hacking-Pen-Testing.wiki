### This lab will be focusing on exploring the LOLBINS on my machine and understanding how they work and what threat actors can gain from them. 

---

| # | Binary | Full Path | Legitimate Purpose | Abuse Method | MITRE ATT&CK |
|---|---|---|---|---|---|
| 1 | **wmic.exe** | `C:\Windows\System32\wbem\wmic.exe` | A command-line front end for Windows Management Instrumentation (WMI), used to query and manage system configuration, hardware, and processes on local or remote machines | Attackers use it to enumerate system, process, and hardware information, and to spawn other LOLBins (e.g., `wmic process call create` to launch ntdsutil.exe) for tasks like copying Active Directory data | **T1047** |
| 2 | **ntdsutil.exe** | `C:\Windows\System32\ntdsutil.exe` | A built-in administrative utility for maintaining and managing Active Directory Domain Services, typically run on domain controllers | Used to generate installation-media copies of the NTDS.dit database along with the SYSTEM/SECURITY registry hives, exposing domain password hashes for offline extraction and cracking | **T1003.003** |
| 3 | **powershell.exe** | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` | Microsoft's native scripting and automation shell, used for system administration and configuration tasks | Leveraged to query the Security Event Log (e.g., Event ID 4624) for successful logon activity, and to run additional tooling such as proxy or tunneling scripts | **T1059.001** |
| 4 | **netsh.exe** | `C:\Windows\System32\netsh.exe` | A native command-line utility for displaying and modifying network configuration, including interfaces and firewall settings | Its port-proxy feature is abused to silently forward traffic between hosts (e.g., `netsh interface portproxy add v4tov4`), creating a covert channel or backdoor | **T1090** |
| 5 | **vssadmin.exe** | `C:\Windows\System32\vssadmin.exe` | Manages the Volume Shadow Copy Service (VSS), which supports backup and recovery operations | Used to create a shadow copy of a volume (e.g., `vssadmin create shadow /for=C:`), bypassing file locks to access normally-inaccessible files like the live NTDS.dit | **T1006** |
| 6 | **cmd.exe** | `C:\Windows\System32\cmd.exe` | The standard native Windows command-line interpreter and shell | Serves as the primary vehicle for running discovery commands, chaining or launching other LOLBins, manipulating files, and redirecting command output to hide activity | **T1059.003** |
| 7 | **systeminfo.exe** | `C:\Windows\System32\systeminfo.exe` | Displays detailed OS version, patch level, and hardware configuration information for a system | Run early in an intrusion to fingerprint the OS build, patch level, and hardware profile of a compromised host | **T1082** |
| 8 | **tasklist.exe** | `C:\Windows\System32\tasklist.exe` | A native utility that lists currently running processes on a system | The verbose flag (`tasklist /v`) is used to enumerate running applications and processes, helping identify security tooling or targets for further action | **T1057** |
| 9 | **net.exe** | `C:\Windows\System32\net.exe` | Manages local and network resources, including user accounts, groups, services, and shares | Used to enumerate privileged accounts and groups, such as with `net localgroup administrators` or `net group "Domain Admins" /dom`, to identify high-value targets | **T1069.001 / T1069.002** |
| 10 | **whoami.exe** | `C:\Windows\System32\whoami.exe` | Displays the current user's username, domain, security identifier (SID), and privilege level | Run after gaining access or moving laterally to confirm the current account's identity, privilege level, and group memberships | **T1033** |
| 11 | **ipconfig.exe** | `C:\Windows\System32\ipconfig.exe` | Displays the system's TCP/IP configuration, including IP address, gateway, DNS servers, and network interfaces | The full-detail flag (`ipconfig /all`) is used to map out network configuration and orient within the victim's environment | **T1016** |
| 12 | **ping.exe** | `C:\Windows\System32\ping.exe` | A native utility that tests network reachability between hosts using ICMP echo requests | Used in a scripted or manual sweep (e.g., `ping -n 1 <IP>`) to identify live hosts during internal network reconnaissance | **T1016.001** |



---

