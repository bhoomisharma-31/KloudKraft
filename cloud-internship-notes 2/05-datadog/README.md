# Datadog

Cloud monitoring and analytics platform. The **Datadog Agent** on the host sends metrics, logs and traces; **integrations** add app-specific data.

## Key terms
| Term | Meaning |
|---|---|
| **Agent** | Software on the host that collects and sends data |
| **API key** | Lets the agent send data to your Datadog account |
| **Site** | Datadog region, e.g. `datadoghq.com` (US1), `us5.datadoghq.com` |
| **Integration** | Plug-in for a technology (nginx, AWS, Azure, MySQL, …) |
| **Host Map / Infrastructure List** | All monitored hosts and their health |
| **Monitor** | Alert rule on a metric, log or check |
| **Dashboard** | Custom graphs and widgets |
| **APM** | Request tracing for applications |

## Installing the Agent on a Linux VM
1. In Datadog: **Integrations → Agent → Ubuntu** (or your OS)
2. Copy the one-line command shown there. It looks like:
```bash
DD_API_KEY=<api-key> DD_SITE="<your-site>" \
  bash -c "$(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"
```
3. The host appears in **Infrastructure → Host Map** within a few minutes

## Checking and managing the agent
```bash
sudo datadog-agent status              # health, checks, what's being sent
sudo systemctl status datadog-agent
sudo systemctl restart datadog-agent
```
- Main config: `/etc/datadog-agent/datadog.yaml`
- Integration configs: `/etc/datadog-agent/conf.d/<integration>.d/conf.yaml`

## Turning on log collection
In `/etc/datadog-agent/datadog.yaml`:
```yaml
logs_enabled: true
```
Then restart the agent.

## Cloud integrations
- **AWS:** connect the account (CloudFormation / IAM role) to pull CloudWatch metrics and EC2 tags
- **Azure:** connect via an app registration to pull Azure Monitor metrics

## What I explored
- **Host Map / Infrastructure List:** CPU, memory, disk for each VM
- **Metrics Explorer:** graphing system metrics such as `system.cpu.user`
- **Dashboards:** custom dashboard for the VM
- **Monitors:** alert when CPU or disk use goes past a threshold
- **Logs:** searching host and service logs

## Key points
- Keep the API key secret; never commit it.
- Most features need a matching integration turned on.
- Uninstall (Ubuntu): `sudo apt-get remove --purge datadog-agent -y`
