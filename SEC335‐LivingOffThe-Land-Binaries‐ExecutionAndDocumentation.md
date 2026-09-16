### This lab will be focusing on exploring the LOLBINS on my machine and understanding how they work and what threat actors can gain from them. 

---

## LOLBins Table
| # | Binary | Legitimate Function | Observed Abuse | ATT&CK ID(s) |
|---|---|---|---|---|
| 1 | **wmic.exe** | CLI front end for WMI; queries/manages system config, hardware, processes. | Spawns `ntdsutil` via `wmic process call create` to dump the AD database; enumerates volumes/services for discovery. | **T1047** |
| 2 | **ntdsutil.exe** | Built-in AD maintenance utility for domain controllers. | Creates installation-media copy of `ntds.dit` + SYSTEM/SECURITY hives from a Volume Shadow Copy for offline cracking. | **T1003.003** |
| 3 | **vssadmin.exe** | Manages Volume Shadow Copy Service (VSS) for backups. | `vssadmin create shadow /for=C:` bypasses the file lock on live `ntds.dit`. | **T1006** |
| 4 | **netsh.exe** | Native network config shell; manages firewall/interfaces. | `netsh interface portproxy add v4tov4` creates a stealth port-forward backdoor. | **T1090.001**, **T1112** |
| 5 | **PowerShell** | Native scripting/automation shell. | `Get-EventLog security -instanceid 4624` to find successful logons; also runs FRP proxies. | **T1059.001** |
| 6 | **reg.exe** | Native registry editor CLI. | `reg query` for stored remote-access creds; `reg save hklm\sam` to dump SAM. | **T1012**, **T1003.002** |
| 7 | **cmd.exe** | Native command interpreter/shell. | Wraps nearly every other command; redirects output to disguise activity. | **T1059.003** |
| 8 | **net.exe** | Manages users, groups, shares, connections. | `net localgroup administrators`, `net group "Domain Admins" /dom` for privilege enumeration. | **T1069.002**, **T1087.001** |
| 9 | **tasklist.exe** | Native process-listing tool. | `tasklist /v` for detailed process listing. | **T1057** |
| 10 | **whoami.exe** | Displays current user/domain/SID/privileges. | Confirms account/privilege level post-lateral-movement. | **T1033** |
| 11 | **netstat.exe** | Lists active TCP/UDP connections. | `netstat -ano` to identify other compromised hosts. | **T1049** |
| 12 | **ping.exe** | Native ICMP echo/reachability test. | `ping -n 1 <IP>` for internal network mapping. | **T1016.001** | 

