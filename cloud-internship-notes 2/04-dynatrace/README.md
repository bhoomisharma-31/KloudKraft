# Dynatrace

Full-stack monitoring platform. One agent (**OneAgent**) on the host automatically discovers processes, services and their dependencies.

## Key terms
| Term | Meaning |
|---|---|
| **OneAgent** | Single agent installed on the host; collects metrics, logs, traces automatically |
| **Environment ID** | Unique ID of your Dynatrace tenant (in the URL) |
| **Smartscape** | Live map of hosts, processes, services and how they connect |
| **Davis AI** | Built-in AI that detects anomalies and finds the root cause |
| **Problems** | Incidents Davis opens, with impact and root cause |
| **PurePath** | End-to-end trace of a single request |
| **Host groups / tags** | Ways to organise monitored hosts |

## Installing OneAgent on a Linux VM
1. In Dynatrace: **Deploy Dynatrace → Start installation → Linux**
2. Create a **PaaS / installer token** when asked
3. Copy the generated commands and run them on the VM. They look like:
```bash
wget -O Dynatrace-OneAgent-Linux.sh \
  "https://<environment-id>.live.dynatrace.com/api/v1/deployment/installer/agent/unix/default/latest?arch=x86" \
  --header="Authorization: Api-Token <token>"
sudo /bin/sh Dynatrace-OneAgent-Linux.sh
```
4. Restart any already-running apps (e.g. `sudo systemctl restart nginx`) so OneAgent can monitor them in depth
5. The host appears under **Hosts** within a few minutes

## Checking the agent
```bash
sudo systemctl status oneagent
sudo /opt/dynatrace/oneagent/agent/tools/oneagentctl --get-server
```

## What I explored
- **Hosts:** CPU, memory, disk, network for each VM
- **Processes and services:** auto-detected nginx and other processes
- **Smartscape:** dependencies between host, processes and services
- **Problems:** alerts raised by Davis AI and their root cause
- **Dashboards:** custom tiles for the VM's key metrics
- **Logs:** log viewer for the host

## Key points
- No manual config per app: OneAgent finds processes automatically.
- Keep the installer token secret; never commit it.
- Uninstall: `sudo /opt/dynatrace/oneagent/agent/uninstall.sh`
