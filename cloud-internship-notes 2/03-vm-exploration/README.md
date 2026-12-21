# Exploring a Linux VM

What I check after connecting to a new VM (on AWS or Azure).

## System info
```bash
hostnamectl                 # hostname, OS, kernel
cat /etc/os-release         # distro and version
uname -r                    # kernel version
uptime                      # running time and load average
lscpu                       # CPUs
free -h                     # memory
df -h                       # disk usage
lsblk                       # disks and partitions
```

## Processes and services
```bash
top                         # live CPU / memory per process (q to quit)
ps aux --sort=-%cpu | head  # top processes by CPU
systemctl list-units --type=service --state=running
systemctl status <service>
sudo systemctl restart <service>
```

## Networking
```bash
ip a                        # network interfaces and IPs
ss -tulpn                   # listening ports and which process owns them
curl -I http://localhost    # test a local web server
ping -c 3 google.com        # internet access
dig google.com              # DNS lookup
```

## Logs
```bash
journalctl -u <service> -n 50   # last 50 lines for a service
journalctl -xe                  # recent errors
ls /var/log                     # log files
tail -f /var/log/syslog         # follow system log (Ubuntu)
```

## Packages and users
```bash
sudo apt update && sudo apt upgrade -y    # Ubuntu
sudo dnf update -y                        # Amazon Linux / RHEL
whoami; id; sudo -l
```

## Test workload
A web server gives the monitoring tools something to watch:
```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
curl http://localhost
```
Open port 80 in the security group / NSG to reach it from a browser.

## Quick troubleshooting
| Problem | What to check |
|---|---|
| SSH times out | Port 22 allowed from my IP? VM has a public IP? VM running? |
| Permission denied (publickey) | Right key and username? Key file permissions `400`? |
| Disk full | `df -h`, then `sudo du -sh /var/log/*` |
| High CPU | `top`, find the process, check the monitoring dashboard history |
| Service down | `systemctl status`, then `journalctl -u <service>` |
