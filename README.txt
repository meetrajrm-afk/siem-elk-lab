Windows SIEM Lab using the ELK Stack

A local Security Information and Event Management (SIEM) lab that collects Windows Security events, shows them on a Kibana dashboard, and raises alerts from custom detection rules.

Architecture

Windows Event Logs -> Winlogbeat 9.6.0 -> Logstash 9.6.0 -> Elasticsearch 9.6.0 -> Kibana 9.6.0 -> Dashboard and Security rules
- Winlogbeat runs as a Windows service and ships Security events.
- Logstash receives events on port 5044, adds the tag `via-logstash`, and forwards them to Elasticsearch over HTTPS.
- Elasticsearch runs as a single node with security and TLS enabled.
- Kibana provides Discover, the dashboard, and Security rules and alerts.

All components run locally in Docker containers on Windows 11 with WSL 2.

Environment

- Windows 11 Home, 24 GB RAM
- WSL 2 and Docker Desktop
- Elastic Stack 9.6.0 (Elasticsearch, Kibana, Logstash) and Winlogbeat 9.6.0

Setup overview

1. Install WSL (`wsl --install`) and Docker Desktop with the WSL 2 backend.
2. Create a Docker network and start Elasticsearch and Kibana:
   ```
   docker network create elastic
   docker run -d --name es01 --net elastic -p 9200:9200 -m 4GB -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:9.6.0
   docker run -d --name kib01 --net elastic -p 5601:5601 -m 2GB docker.elastic.co/kibana/kibana:9.6.0
   ```
3. Generate the `elastic` password and the Kibana enrollment token, then enrol Kibana.
4. Start Logstash with the pipeline in [`configs/logstash.conf`](configs/logstash.conf).
5. Install Winlogbeat in `C:\Winlogbeat`, using [`configs/winlogbeat.yml`](configs/winlogbeat.yml), and install it as a service.
6. Enable the logon auditing needed for the alerts:
   auditpol /set /subcategory:"Logon" /failure:enable
   
Passwords and certificates are not included in this repository. Replace `YOUR_PASSWORD` in the config files with your own value.

Dashboard: SIEM Login Monitoring

| Panel | Purpose |
|---|---|
| Logins over time | Successful (4624) and failed (4625) logons per hour |
| Attempts by source | Where logons come from. `-1` means no network address was recorded. |
| Targeted username | Accounts that received failed logons (4625) |
| Total failed logins | Metric of all 4625 events |
| Alerts by rule | Alert counts per detection rule |
| Account Changes | Recent 4720, 4732, 4740 and 1102 events |

Screenshot: `screenshots/dashboard.png`

Detection rules

All rules use a custom query on `winlogbeat-*`, run every 1 minute with a 5-minute look-back.

| Rule | Event ID | Severity | MITRE ATT&CK |
|---|---|---|---|
| Brute Force - Multiple Failed Logins | 4625, threshold of 5 per user and host | Medium | Credential Access, T1110 |
| New User Account Created | 4720 | Medium | Persistence, T1136.001 |
| User Added to Administrators | 4732 with the Administrators SID | High | Privilege Escalation, T1098 |
| Security Log Cleared | 1102 | Critical | Defense Evasion, T1070.001 |
| Account Locked Out | 4740 | Medium | Credential Access, T1110 |

Screenshots: `screenshots/rules.png`, `screenshots/alerts.png`

Testing

Brute force. Ran `runas /user:fakeuser cmd` with a wrong password repeatedly. The Brute Force rule fired.

Account creation and admin group. Created a test account, added it to Administrators, then deleted it:
net user siemtest * /add
net localgroup Administrators siemtest /add
net user siemtest /delete
The New User Account Created and User Added to Administrators rules fired.

Account lockout. Tested with a temporary lockout policy on a test account, then reverted it. See the report for results.

Limitations

- Single host and single-node Elasticsearch, so this is a learning lab rather than production SIEM.
- Only local logons were tested, so the source IP panel mostly shows `local` or `-1`.
- Logstash uses a self-signed certificate, and TLS verification is set up for Winlogbeat, not for the Logstash output.
- Security Log Cleared (1102) was not tested on the host PC**. Clearing the Security log would remove audit history from the machine being monitored, so the rule was left unverified here. It can be tested on a disposable virtual machine.
- "Rule execution gaps" banners appeared when scheduled runs were missed, mostly while containers were stopped or the laptop was asleep. They don't indicate a fault in the rule logic, and the rules were confirmed as running afterwards.

Future work

- Add remote log sources, such as a second Windows machine or a Linux host.
- Add alert actions, such as email or webhook notifications.
- Add rules for scheduled tasks (4698) and suspicious PowerShell use.
- Replace the self-signed certificate with a proper one.

Repository contents

```
configs/       Winlogbeat and Logstash configuration, with passwords removed
screenshots/   Dashboard, rules and alerts evidence
README.md      This file
```