# AWS Monitoring and Alerting with CloudWatch and SNS

Centralizes the logs of an EC2 web server in CloudWatch and sends an email alert when CPU usage crosses a threshold. Built in the Mumbai region (ap-south-1).

**Services:** EC2, CloudWatch (agent, Logs, Metrics, Alarms), SNS, IAM

## Objective

Detect a problem on a server without logging in to watch it: collect its logs in one place and notify someone automatically.

## Architecture

```
EC2 (Apache + CloudWatch agent) -> CloudWatch Logs   /ec2/app-logs
EC2 CPU metric -> CloudWatch Alarm -> SNS topic "alerts" -> Email
```

## Setup

1. Launch an Amazon Linux 2023 EC2 instance with an IAM role that includes `CloudWatchAgentServerPolicy`.
2. Install the software:

```bash
sudo dnf install -y httpd rsyslog amazon-cloudwatch-agent stress-ng
sudo systemctl enable --now httpd rsyslog
```

3. Save [`cloudwatch-config.json`](cloudwatch-config.json) on the server, then start the agent from the same folder:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:cloudwatch-config.json
```

4. Create a standard SNS topic `alerts`, add an email subscription and confirm it.
5. Create the alarm:

| Setting | Value |
|---|---|
| Name | `high-cpu` |
| Metric | `CPUUtilization` |
| Condition | Greater than 70% |
| Evaluation | 1 datapoint within 5 minutes |
| Action | Notify SNS topic `alerts` |

## Testing

A CPU load was generated on the instance:

```bash
stress-ng --cpu 2 --timeout 600s
```

The alarm changed from **OK** to **In alarm** when CPU reached about **82%**, and SNS sent an email.

## Results

### 1. Logs collected in CloudWatch

The log group `/ec2/app-logs` receives two streams: the Apache access log and the system log.

![Log streams](screenshots/01-log-streams.png)

### 2. Alarm triggered

![Alarm in ALARM state](screenshots/02-alarm.png)

### 3. CPU crossing the threshold

The graph shows CPU rising above the 70% line, and the status bar shows the change from OK to In alarm.

![CPU graph](screenshots/03-cpu-graph.png)

### 4. Email notification

![Alert email](screenshots/04-alert-email.png)

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Agent failed with `config.json: no such file or directory` | The configuration file had not been created | Wrote the JSON file manually and restarted the agent |

## Possible improvements

- Enable detailed monitoring and use a 1-minute period for faster alerts.
- Add a status check alarm, plus memory and disk alarms.
- Set a retention period on the log group.
- Install the agent automatically with EC2 user data.

## Cleanup

Terminate the instance, then delete the alarm, SNS topic and log group.

## Author

**Vigneshwar** Talla – https://github.com/tallavigneshwar

## License

This project is open source and available under the [MIT License](LICENSE).
