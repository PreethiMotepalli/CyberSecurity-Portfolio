# Windows Memory Forensics with Volatility 3

A controlled Windows 10 memory-forensics lab using a RAM image (`Win10-Lab01.raw`) acquired with Magnet RAM Capture and analyzed from Kali Linux with Volatility 3.

## Project structure

```text
memory-forensics-volatility/
├── README.md
├── docs/
│   ├── volatility-analysis.md
│   └── resume-bullets.md
├── output/
│   └── windows_info.txt
└── screenshots/
```

## Environment

- Evidence system: Windows 10, 64-bit (Major/Minor: 15.19041, NtMajorVersion: 10, NtMinorVersion:0)
- Analysis system: Kali Linux
- Memory acquisition: Magnet RAM Capture
- Analysis framework: Volatility 3 Framework 2.28.2
- Evidence image: `Win10-Lab01.raw` 

## Analysis Scope & Key Observations

Reviewed Volatility 3 outputs covered:

- `windows.info`
- `windows.pslist`
- `windows.pstree`
- `windows.psscan`
- `windows.netscan`
- `windows.cmdline`
- `windows.svcscan`
- `windows.malfind`
- `windows.dlllist`
- `windows.envars`
- `windows.handles`
- `windows.modules`

The analysis and interpretation are documented in [`docs/volatility-analysis.md`](docs/volatility-analysis.md).

## Main observation

`windows.malfind` identified eight `PAGE_EXECUTE_READWRITE` memory regions associated with `MsMpEng.exe` (PID 2856), the Microsoft Defender Antivirus engine. This is worth noting because executable/writable memory can be relevant to injection investigations. However, the permission flag alone does not establish malicious injection. The available evidence was insufficient to classify these regions as malicious.

Network activity associated with PID 3860 was correlated with the `DoSvc` (Delivery Optimization) service, providing a plausible legitimate explanation for the observed activity.

## Conclusion

No definitive evidence of malicious compromise was established in the reviewed artifacts. This is a bounded point-in-time memory triage exercise—not proof that the endpoint was never compromised or that every unexamined artifact is benign.

## Screenshots

Suggested coverage includes the Volatility results for `windows.info`, `pslist`, `pstree`, `psscan`, `netscan`, `cmdline`, `svcscan`, `malfind`, `dlllist`, `envars`, `handles`, and `modules`.

## Reproducing Core Commands

```bash
vol -f evidence/Win10-Lab01.raw windows.pslist
vol -f evidence/Win10-Lab01.raw windows.pstree
vol -f evidence/Win10-Lab01.raw windows.netscan
vol -f evidence/Win10-Lab01.raw windows.malfind
```
