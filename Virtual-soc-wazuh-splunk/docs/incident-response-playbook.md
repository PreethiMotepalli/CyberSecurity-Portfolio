# SOC Incident Response Playbook: Windows 10 Endpoint Lab Scenarios

## Scenario 1: Repeated Failed Privilege Escalation / Logon Attempts
* **Alert Indicator:** Multiple failed `runas` logon attempts (`Error 1326: The user name or password is incorrect`) originating from `Windows10-VM` (`Agent ID: 001`).
* **MITRE ATT&CK Mapping:** `T1110` (Brute Force) / `T1078` (Valid Accounts)
* **Triage & Investigation Steps:**
  1. Query `index=wazuh agent.name="Windows10-VM"` in Splunk to identify the source user account, target account (`Administrator`), and frequency of attempts.
  2. Check surrounding timestamps for any subsequent `Windows logon success` events indicating a compromised credential.
  3. Verify whether the activity matches authorized administrative testing or unauthorized lateral movement.
* **Containment & Remediation:**
  * Enforce account lockout policies after 5 failed attempts.
  * Disable or rename the default local `Administrator` account if unused.

---

## Scenario 2: Unauthorized Modification of Windows `hosts` File
* **Alert Indicator:** File Integrity Monitoring (FIM) change detected on `C:\Windows\System32\drivers\etc\hosts` on `Windows10-VM`.
* **MITRE ATT&CK Mapping:** `T1565.001` (Data Manipulation: Stored Data Manipulation)
* **Triage & Investigation Steps:**
  1. Inspect the FIM alert diff/hash in Wazuh and Splunk to identify exact lines added or altered (`# Wazuh Splunk SOC Lab Test`).
  2. Check process execution logs around the modification timestamp to determine which user or binary wrote to the file.
* **Containment & Remediation:**
  * Revert `C:\Windows\System32\drivers\etc\hosts` to its baseline state.
  * Restrict write permissions on `\drivers\etc\` strictly to `SYSTEM` and verified Administrators.
