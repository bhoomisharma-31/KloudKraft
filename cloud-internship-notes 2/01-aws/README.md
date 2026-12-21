# AWS (Amazon Web Services)

## Core services I used
| Service | What it's for |
|---|---|
| **EC2** | Virtual machines |
| **VPC** | Private network: subnets, route tables, internet gateway |
| **Security Groups** | Firewall rules for an instance |
| **S3** | Object storage |
| **IAM** | Users, roles and permissions |
| **CloudWatch** | Basic metrics and logs |

## Launching an EC2 instance (console)
1. EC2 → **Launch instance**
2. Choose an AMI (Ubuntu or Amazon Linux) and type (`t2.micro` / `t3.micro` for free tier)
3. Create or pick a **key pair** (`.pem` file, needed for SSH)
4. Network: default VPC, public subnet, **auto-assign public IP** on
5. Security group: allow **SSH (22) from My IP** only
6. Launch, then copy the **Public IPv4 address**

## Connecting
```bash
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@<public-ip>      # Ubuntu
ssh -i my-key.pem ec2-user@<public-ip>    # Amazon Linux
```

## Useful AWS CLI commands
```bash
aws configure                                 # set keys and default region
aws ec2 describe-instances --output table     # list instances
aws ec2 stop-instances --instance-ids <id>
aws ec2 start-instances --instance-ids <id>
aws s3 ls                                     # list buckets
```

## Key points
- **Region / Availability Zone:** pick a region first; most resources are regional.
- **Stop vs terminate:** stop keeps the disk (EBS); terminate deletes the instance.
- **Security groups** are stateful: allow inbound, and the reply is allowed automatically.
- Use **IAM roles** on EC2 instead of storing access keys on the VM.
- Stop or terminate practice instances after use to avoid charges.
