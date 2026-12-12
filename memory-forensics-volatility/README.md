# Memory Forensics & Digital Investigation with Volatility 3

A hands-on digital forensics lab: acquire the RAM of a Windows 10 virtual machine, verify its integrity, and analyse it with **Volatility 3** to review processes, command lines, services, network connections and code injection.

> **Scope:** everything here was done on my own isolated VirtualBox lab VMs. No real systems or third-party data were involved.

## Result at a glance

| | |
|---|---|
| **Outcome** | Clean baseline. No evidence of compromise in the memory image. |
| **Standout item** | My own acquisition tool (`MRCv120.exe`) ran from Downloads with the browser as parent. Assessed as expected and benign, documented as unconfirmed because I did not check its hash against the vendor's. |
| **Full write-up** | [docs/volatility-analysis.md](docs/volatility-analysis.md) |

A clean result is a valid outcome. The point of the project is the method: verified evidence handling, a repeatable analysis workflow, and honest documentation of what was and was not checked.

## Lab setup

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Evidence source | Windows 10 Home 22H2 (build 19045.3803), x64, 2 vCPUs, 4 GB RAM |
| Acquisition tool | Magnet RAM Capture v1.2.0 |
| Analysis VM | Kali Linux |
| Analysis tool | Volatility 3 Framework 2.28.2 (Python 3.14 virtual environment) |
| Memory image | `Win10-Lab01.raw`, 4,831,838,208 bytes (4,608 MiB) |
| Image captured | 2026-12-10 16:47:05 UTC |

## Evidence integrity

The SHA-256 hash was calculated on the Windows VM right after capture and again on Kali after transfer. They match.

```
820e13fddd0d181bfa885d0874675143ae47d3347fc43b69dc96b198622b5c74  Win10-Lab01.raw
```

The memory image itself is **not** included in this repository because of its size (4.5 GB).

## What I analysed

| Plugin | Purpose | Outcome |
|---|---|---|
| `windows.info` | Identify OS and kernel, confirm symbols | Windows 10 x64, parsed cleanly |
| `windows.pslist` / `windows.pstree` | Process inventory and parent-child relationships | 145 processes, normal tree |
| `windows.psscan` | Find hidden or terminated processes | No hidden processes; 4 extra PIDs had all exited |
| `windows.cmdline` | Review command lines | No suspicious arguments |
| `windows.netscan` | Map connections and sockets to PIDs | All owned by expected processes |
| `windows.svcscan` | Review services | No unexpected service binaries |
| `windows.malfind` | Detect injected code | 8 hits, all in Windows Defender (`MsMpEng.exe`), no PE headers |
| `windows.dlllist`, `windows.envars`, `windows.handles`, `windows.modules` | Supporting context | Nothing anomalous; confirms capture-tool footprint |

## Repository structure

```
.
├── README.md
├── docs/
│   └── volatility-analysis.md    # Full findings, timeline, limitations
├── screenshots/                  # 23 numbered screenshots used in the write-up
├── output/                       # Saved plugin output (trimmed, see note below)
└── evidence/                     # Memory image (NOT committed, see .gitignore)
```

## Reproducing the analysis

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install volatility3

sha256sum evidence/Win10-Lab01.raw      # compare with the hash above

vol -f evidence/Win10-Lab01.raw windows.info    | tee output/windows_info.txt
vol -f evidence/Win10-Lab01.raw windows.pslist  | tee output/pslist.txt
vol -f evidence/Win10-Lab01.raw windows.pstree  | tee output/pstree.txt
vol -f evidence/Win10-Lab01.raw windows.psscan  | tee output/psscan.txt
vol -f evidence/Win10-Lab01.raw windows.cmdline | tee output/cmdline.txt
vol -f evidence/Win10-Lab01.raw windows.netscan | tee output/netscan.txt
vol -f evidence/Win10-Lab01.raw windows.svcscan | tee output/svcscan.txt
vol -f evidence/Win10-Lab01.raw windows.malfind | tee output/malfind.txt
```

The full command list, including the hidden-process cross-check, is in [Section 10 of the analysis](docs/volatility-analysis.md#10-reproducing-the-analysis).

## Limitations

- **No test artefacts were planted**, so this shows the workflow, not detection capability.
- **One snapshot of one host**, with no before-and-after comparison.
- The acquisition tool leaves its own footprint in the image.
- `malfind` hits were assessed from their characteristics only; regions were not dumped or reverse-engineered.
- Binaries were not hashed or reputation-checked, and remote IPs were not looked up.

The complete list is in [Section 9 of the analysis](docs/volatility-analysis.md#9-limitations).

## Possible next steps

- Capture a second image after running a benign test (for example, `notepad.exe`, `cmd.exe` and a PowerShell connection to the Kali VM) and compare it with this baseline.
- Hash the capture tool against the vendor's published value to close the one open item.
- Add `yarascan`, registry persistence checks and timeline plugins.

## Notes on published files

- The memory image is excluded; only its size and hash are recorded.
- Screenshots had the Windows Product ID and public IPv6 addresses redacted.
- Saved plugin output was reviewed before publishing; very large files (`handles`, `dlllist`) and anything containing product-key data should be trimmed or left out.

## Tools

[Volatility 3](https://github.com/volatilityfoundation/volatility3) · [Magnet RAM Capture](https://www.magnetforensics.com/resources/magnet-ram-capture/) · VirtualBox · Kali Linux
