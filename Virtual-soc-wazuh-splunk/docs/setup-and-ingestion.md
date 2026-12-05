# Setup, Log Ingestion & Splunk Dashboards

## Lab Architecture
* **SIEM & Log Server:** Ubuntu Linux VM (`192.168.0.109`) running Wazuh and Splunk Enterprise (`10.6.2.5`)
* **Monitored Endpoint:** Windows 10 VM (`Windows10-VM`, Agent ID `001`) running the Wazuh Agent.

```text
+-----------------------+       Agent Connection       +-----------------------------------------+
|   Windows 10 Endpoint | ---------------------------> |        Ubuntu Server (192.168.0.109)    |
|  (Windows10-VM, #001) |                              |                                         |
+-----------------------+                              |  +---------------+     +-------------+  |
                                                       |  | Wazuh Manager | --> | index=wazuh |  |
                                                       |  +---------------+     +------+------+  |
                                                       |                               |         |
                                                       |                               v         |
                                                       |                      +-----------------+|
                                                       |                      | Splunk          ||
                                                       |                      | Enterprise      ||
                                                       |                      | (Port 9997)     ||
                                                       |                      +-----------------+|
                                                       +-----------------------------------------+
```
## 1. Verify Endpoint Agent Status
Run `agent_control` on the Ubuntu server to confirm the Windows 10 agent is active: 
```bash
sudo /var/ossec/bin/agent_control -l
```
![Wazuh Agent Status](blob/main/Virtual-soc-wazuh-splunk/screenshots/01-agent-status.png)

## 2. Configure Splunk Receiving & Query index=wazuh
* Open Splunk Web at `http://192.168.0.109:8000.`
* Enable receiving on TCP port 9997 under **Settings > Forwarding and receiving > Receive data.**
* Search index=wazuh in Search & Reporting to verify JSON events and extracted fields (agent.id, agent.name, rule, decoder).

![Splunk Receiving Port](screenshots/02-splunk-receiving.png)
![Splunk JSON Event Ingestion](screenshots/03-splunk-index-events.png)

### 3. Endpoint Threat & Activity Simulation
Simulated common endpoint security events on `Windows10-VM` to validate telemetry collection:
* **Authentication Brute-Force / Privilege Escalation Attempt:** Executed repeated `runas /user:Administrator cmd` attempts with invalid credentials, generating Windows logon failure events (`Error 1326`) [0.1.4].
* **File Integrity Monitoring (FIM):** Modified `C:\Windows\System32\drivers\etc\hosts` to simulate unauthorized DNS/hosts file tampering [0.1.4].

![Failed Logon Simulation](screenshots/04-failed-logon-test.png)
![Hosts File Modification](screenshots/05-fim-hosts-test.png)

## 4. Splunk SPL Queries & Dashboard Panels
Dashboard name: **Virtual SOC - Windows 10 Threat Monitoring**
- Recent Security Alerts (Table):
```bash
index=wazuh agent.name="Windows10-VM" | table _time, agent.name, rule.level, rule.description | sort -_time
```
- Top Triggered Rules (Bar Chart):
```bash
index=wazuh agent.name="Windows10-VM" | spath | stats count by rule.description | sort -count
```
- Alerts by Rule Level (Column Chart):
```bash
index=wazuh agent.name="Windows10-VM" | spath | stats count by rule.level | sort rule.level
```
Observed rule level counts in the chart: level 3 (60), level 5 (34), and level 7 (2).


## Key Challenges & Troubleshooting Solved
* **Resource Optimization in Virtualized Lab:** Tuned Wazuh Indexer JVM heap limits (-Xms1g / -Xmx1g) and VM CPU/RAM allocation so Wazuh Server, Splunk Enterprise, and Windows 10 ran concurrently without out-of-memory (oom-kill) terminations.
* **Agent-Manager Version Alignment:** Resolved agent registration handshake errors by aligning the Windows Wazuh Agent build (4.8.2) with the Ubuntu Wazuh Manager version.
* **Linux File Permission & JSON Parsing:** Configured Linux group permissions (wazuh group) and Splunk inputs.conf monitoring for /var/ossec/logs/alerts/alerts.json to ensure continuous JSON ingestion.


## Future Improvements
* Integrate Microsoft Sysmon on Windows 10 for deeper process creation, network connection, and registry telemetry.
* Configure automated email/webhook alerting in Splunk for high-severity rules (rule.level >= 10).
