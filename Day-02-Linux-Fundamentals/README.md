# Day 02 – Linux Fundamentals

## Objective
Learn essential Linux commands and understand how Linux systems are managed, monitored, and troubleshooted.

## Lab Environment
- Operating System: Kali Linux
- Virtualization: Oracle VirtualBox
- Training Level: Beginner
- Focus: Linux Fundamentals for SOC Analysts

## Topics Covered

### 1. Linux File Management
- `pwd` – Display current directory
- `ls -l` – List files and permissions
- `mkdir` – Create directories
- `touch` – Create files
- `cp` – Copy files
- `mv` – Move or rename files
- `cat` – Read file contents

### 2. Linux File Permissions
- Understand Read, Write, and Execute permissions
- Understand Owner, Group, and Others
- `chmod` – Modify file permissions

### 3. User and Group Management
- `whoami` – Display current user
- `id` – Display user and group IDs
- `who` – Show logged-in users
- `groups` – Display group membership
- Explore `/etc/passwd` and `/etc/group`

### 4. Process Management
- `ps` – Display running processes
- `ps aux` – Display detailed process information
- `top` – Monitor processes
- `pgrep` – Find processes by name
- `free -h` – Check memory usage
- `uptime` – Check system uptime

### 5. Linux System Logs
- Explore `/var/log/`
- `journalctl` – View system logs
- `last` – Review login history
- `lastb` – Review failed login attempts

### 6. Linux Networking Commands
- `ip a` – Display network interfaces
- `ip route` – Display routing table
- `ping` – Test connectivity
- `ss -tuln` – View listening sockets
- `ip neigh` – Display neighbor information

### 7. Network Troubleshooting
- `traceroute` – Trace network paths
- `curl` – Transfer data and inspect HTTP responses
- `wget` – Download files from the internet

### 8. Network Security and Monitoring
- `cat /etc/resolv.conf` – Inspect DNS configuration
- `getent hosts` – Resolve hostnames
- `ss -tunap` – Inspect network sockets
- `ip -s link` – View interface statistics
- `hostnamectl` – Display system information
- `nslookup` – Perform DNS queries

## Practical Learning
During this training, I practiced Linux commands, explored system logs, inspected network interfaces, checked running processes, and learned basic network monitoring.

## SOC Analyst Relevance
These Linux fundamentals are useful for:
- Investigating system activities
- Reviewing authentication events
- Monitoring running processes
- Understanding network connections
- Performing basic troubleshooting

## Evidence
Practical screenshots are available in the `Screenshots` folder.

## Conclusion
Completed practical exercises covering essential Linux fundamentals and basic system and network monitoring.

**Next Step:** Continue developing Linux administration and security monitoring skills.

#CyberSecurity #Linux #SOCAnalyst #BlueTeam #KaliLinux #HandsOnLearning
