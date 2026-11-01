# Task 1 Enumeration 

## Baseline Commands 

### 1. Current user, groups and Privileges 

Command: `id`

### 2. Running Processes 
Command: `ps aux`

What it does: This lists every running process with user, PID, and full command line.
Reveals: What services to target, credentials passed on command lines, and which security agents are running.
MITRE: T1057

### 3. Open network sockets and connections  
Command: `ss -tulpn`

What it does: Shows listening TCP/UDP sockets plus the owning process/PID.
Reveals: Exposed services and ports, and active connections for lateral-movement targeting.
MITRE: T1049

### 4. Running services
Command: `systemctl list-units --type=service --state=running`

What it does: Lists active systemd services.
Reveals: What the host does (web, db, SMB) and which services could be abused for persistence.
MITRE: T1007

### 5. All local user accounts 
Command: `cat /etc/passwd`

What it does: Dumps every local account, its UID, home dir, and login shell.
Reveals: Valid usernames for targeting, service accounts, and who has a real shell.
MITRE: T1087.001

### 6. All local groups
Command: `cat /etc/group`

What it does: Lists all local groups and their members.
Reveals: High-value group memberships (sudo, docker, adm) that grant elevated access(in this screenshot: syslog, ubuntu, tcarpenter, rnovelli, nkatz).
MITRE: T1069.001

### 7. Users in the sudo (administrators) group
Command: `getent group sudo`

What it does: Shows the members of the admin group.
Reveals: Exactly which accounts can escalate to root, accounts worth compromising.
MITRE: T1069.001

### 8. Network configuration (IP, gateway, DNS)
Command: `ip addr; ip route; cat /etc/resolv.conf`

What it does: Shows interfaces/IPs, routing table, and DNS servers.
Reveals: Internal subnets and gateways to pivot into, plus internal DNS infrastructure.
MITRE: T1016

### 9. Firewall policies
Command: `sudo iptables -L -n -v`

What it does: Prints firewall rule chains and counters.
Reveals: Which ports/egress paths are allowed. Useful for choosing C2 and exfil channels. Requires root so could not execute.
MITRE: T1016

### 10. ARP table
Command: `ip neigh`

What it does: Lists recently contacted neighbors (IP↔MAC).
Reveals: Other live hosts on the segment for lateral movement.
MITRE: T1016, T1018

### 11. SMB sessions
Command: `sudo smbstatus`

What it does: Shows active Samba sessions, connections, and locked files. Samba is not installed so doesn't show anything.
Reveals: Connected users and shared resources; absence/error documents SMB isn't present.
MITRE: T1049

### 12. System information
Command: `uname -a; hostnamectl`

What it does: Prints kernel, architecture, OS, and machine identity.
Reveals: OS/kernel version to match against known exploits; hostname for context.
MITRE: T1082

