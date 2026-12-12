# Resume Bullets — Windows Memory Forensics Project

## Project heading
Memory Forensics & Digital Investigation | Volatility 3, Magnet RAM Capture, Kali Linux, VirtualBox | [GitHub link]

## Main version (4 bullets)

- Acquired a 4.5 GB RAM image from a Windows 10 VM using Magnet RAM Capture and verified evidence integrity with matching SHA-256 hashes on the source and the Kali analysis machine.
- Analysed the image with Volatility 3 across 12 plugins (pslist, pstree, psscan, cmdline, netscan, svcscan, malfind, dlllist, handles and others) to review 145 processes, parent-child relationships, services and network connections.
- Cross-checked pslist against psscan to rule out hidden processes, and triaged 8 malfind hits, assessing them as Windows Defender engine behaviour because none had PE headers.
- Documented the investigation in a GitHub write-up with a UTC timeline, mapped network connections to PIDs, recorded one unusual parent-child relationship (the capture tool itself) as expected and benign, and stated the lab's limitations.

## Shorter version (2 bullets, if space is tight)

- Performed memory forensics on a Windows 10 lab VM: acquired and hash-verified a 4.5 GB RAM image, then analysed processes, command lines, services, network connections and injected code using 12 Volatility 3 plugins.
- Triaged findings (including malfind hits and an unusual parent-child process), correlated activity by PID into a UTC timeline, and published a documented write-up with explicit scope and limitations.

## Optional skills line
Volatility 3 · memory acquisition · evidence integrity (SHA-256) · process and network analysis · malfind triage · DFIR documentation
