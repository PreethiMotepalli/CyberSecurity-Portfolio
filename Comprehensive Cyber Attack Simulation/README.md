# Comprehensive Cyber Attack Simulation

A hands-on red-to-blue exercise using Kali Linux and Metasploitable2 in VirtualBox. I enumerated an intentionally vulnerable target, obtained a Meterpreter session through the vsftpd 2.3.4 backdoor, simulated transfer of a harmless file, then disabled the exposed FTP entry and verified the result.

> **Safety:** This exercise was performed against a deliberately vulnerable lab VM. The captured lab used VirtualBox NAT; NAT is not the same as an isolated network. For future exercises, use a VirtualBox Internal Network, disable other adapters, and attack only systems you own or are explicitly authorized to test. Metasploitable2 remains vulnerable even after this FTP service is disabled.

## At a glance

| Area | Observed result |
| ---- | --------------- |
| Environment | Kali Linux attacker and Metasploitable2 victim, running in VirtualBox |
| Reconnaissance | Nmap identified FTP on TCP 21 as `vsftpd 2.3.4` and reported anonymous FTP access |
| Initial access | Metasploit opened a Meterpreter session through the `vsftpd 2.3.4` backdoor module |
| Privilege observation | `pwd` returned `/root` and `sudo -l` confirmed `root` privileges; a separate privilege escalation was not required |
| Exfiltration simulation | A 41-byte dummy file was created on the victim and downloaded to Kali |
| Defensive response | The victim copy was removed; the `vsftpd` entry in `xinetd` was set to `disable = yes` and `xinetd` was reloaded |
| Re-test | The post-change Nmap scan no longer lists FTP on port 21 as open; SSH on port 22 remains open |

## Workflow

1. Identify the target and enumerate exposed services with Nmap.
2. Select the `vsftpd 2.3.4` backdoor module and establish an interactive session.
3. Inspect the shell's privilege context and transfer a harmless test file.
4. Switch to the victim console, remove the test file, and trace the FTP listener to its `xinetd` configuration.
5. Disable that FTP entry, reload `xinetd`, and compare the local listener check with a new scan from Kali.

### Before: FTP exposed

![Initial Nmap results showing FTP on port 21 and vsftpd 2.3.4](screenshots/02-img.png)

### After: FTP no longer listed as open

![Post-change Nmap results beginning with SSH on port 22, with FTP on port 21 absent from the visible open-port list](screenshots/19-img.png)

## Repository guide

- [Attack, evidence, and remediation walkthrough](docs/attack-and-remediation.md) — full timeline, screenshots, limitations, and safety notes.
- [Resume bullet points](docs/resume-bullets.md) — evidence-aligned options to adapt to a CV or portfolio.
- `screenshots/` — screenshots captured during the lab run, numbered in walkthrough order.

