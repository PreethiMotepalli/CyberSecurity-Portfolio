# Resume Bullet Points

Choose two or three bullets that fit the role. These describe a **personal lab exercise**, not production or organizational security work. Adjust wording only to reflect what you actually did.

## Red-to-blue workflow

- Conducted an end-to-end red-to-blue security exercise in a VirtualBox lab, moving from Nmap service enumeration and Metasploit exploitation to targeted xinetd remediation and post-change validation.
- Identified a vsftpd 2.3.4 FTP exposure on a Metasploitable2 target, established a Meterpreter session using the backdoor module, and inspected the resulting root-identified shell context.
- Simulated data exfiltration with a harmless 41-byte test file, verified the reported transfer and destination listing on Kali, and removed the victim-side copy during defensive cleanup.
- Traced the FTP listener to an xinetd service definition, disabled the FTP entry, reloaded the configuration, and compared local listener checks with a subsequent Nmap scan.

## Shorter alternatives

- Enumerated, exploited, and mitigated a deliberately vulnerable FTP service in a Kali Linux–Metasploitable2 lab; documented evidence and re-tested the exposed path.
- Investigated a lab FTP exposure using Nmap, Metasploit, Linux process and listener tools, and xinetd configuration review.

## Accuracy guardrails

- Do not claim a separate privilege escalation: the captured shell was already identified as root, and no separate escalation step is shown.
- Do not claim full host remediation, a patched vsftpd binary, or complete removal of attacker access; the evidence supports disabling the FTP entry and re-testing its exposure.
- Do not call the recorded NAT setup an isolated network or describe the exercise as work in a production environment.
- The transfer was reported complete and a same-size destination file was listed; no checksum comparison was captured.
