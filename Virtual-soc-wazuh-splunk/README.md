#Virtual SOC Deployment & Threat Monitoring (Wazuh & Splunk Enterprise)

##Overview
A home-lab Security Operations Center (SOC) project pairing **Wazuh** for endpoint monitoring with **Splunk Enterprise** (`10.6.2.5`) for log search and dashboarding. A Ubuntu Linux VM (`192.168.0.109`) serves as the central server while a Windows 10 VM (`Windows10-VM`, Agent ID `001`) serves as the monitored endpoint. 

## Documentation Files
- [Setup, Log Ingestion & Splunk Dashboards](docs/setup-and-ingestion.md)
- [DOC Inident Response Playbook](docs/incident-response-playbook.md)

## Quick Highlights
- Verified active agent status (`ID: 001`, `Windows10-VM`) against the Ubuntu Wazuh server (`ID: 000`).
- Enabled TCP receiving on port `9997` in Splunk Enterprise and queried `585` events in `index=wazuh` with structured JSON fields.
- Built the `Virtual SOC - Windows 10 Threat Monitoring` dashboard with SPL queries for recent alerts, rule descriptions, and `rule.level` counts (`3`, `5`, and `7`).

- ## Screenshots Reference
- `screenshots/01-agent-status.png` — `agent_control -l` output showing active agents
- `screenshots/02-splunk-receiving.png` — Splunk receiving enabled on port `9997`
- `screenshots/03-splunk-index-events.png` — `index=wazuh` search showing `585` events and JSON fields
- `screenshots/04-failed-logon-test.png` — Repeated `runas /user:Administrator cmd` failures (`Error 1326`)
- `screenshots/05-fim-hosts-test.png` — Edit to the Windows `hosts` file (`# Wazuh Splunk SOC Lab Test`)
- `screenshots/06-save-dashboard-panel.png` — Saving a panel to `Virtual SOC - Windows 10 Threat Monitoring`
- `screenshots/07-dashboard-created.png` — Confirmation that the dashboard panel was created
- `screenshots/08-rule-description-chart.png` — Bar chart of `rule.description` counts
- `screenshots/09-severity-chart.png` — Column chart of `rule.level` counts (`3`, `5`, and `7`)
