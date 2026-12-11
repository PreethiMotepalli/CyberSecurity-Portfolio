# Windows Memory Forensics with Volatility 3

A controlled Windows 10 memory-forensics lab using a RAM image acquired with Magnet RAM Capture and analyzed from Kali Linux with Volatility 3.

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

- Evidence system: Windows 10, 64-bit, build 19045
- Analysis system: Kali Linux
- Memory acquisition: Magnet RAM Capture
- Analysis framework: Volatility 3 Framework 2.28.2
- Evidence image: `Win10-Lab01.raw` (not included in this repository)

## Analysis performed

The collected findings document records these Volatility plugins:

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

No definitive evidence of malicious activity was identified in the artifacts reviewed. This is a bounded lab investigation based on one memory image, not proof that the machine was never compromised.

## Screenshots

Place the screenshots captured during the investigation in [`screenshots/`](screenshots/). Keep the original filenames if they are already referenced in your notes. Suggested coverage includes the Volatility results for `windows.info`, `pslist`, `pstree`, `psscan`, `netscan`, `cmdline`, `svcscan`, `malfind`, `dlllist`, `envars`, `handles`, and `modules`.

**Important:** The screenshot image files were not present among the files accessible for this packaging step, so the folder is ready for them but this archive does not yet contain the actual images. Add your captured screenshots before publishing to GitHub.

## Evidence handling

Do not upload the raw RAM image (`Win10-Lab01.raw`) or unredacted memory artifacts to a public repository. Memory images can contain credentials, tokens, personal data, and other sensitive information. Review screenshots and redact usernames, IP addresses, tokens, and other sensitive details where appropriate.

## Reproducing the analysis

Run the relevant commands against your own local evidence copy, for example:

```bash
vol -f evidence/Win10-Lab01.raw windows.pslist
vol -f evidence/Win10-Lab01.raw windows.pstree
vol -f evidence/Win10-Lab01.raw windows.netscan
vol -f evidence/Win10-Lab01.raw windows.malfind
```

The evidence image and local environment are intentionally excluded from this repository.
