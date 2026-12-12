# Volatility 3 Memory Analysis: Windows 10 Lab VM

**Project 3: Memory Forensics & Digital Investigation**

| | |
|---|---|
| **Evidence** | `Win10-Lab01.raw` (RAM image of a Windows 10 lab VM) |
| **Analysis tool** | Volatility 3 Framework 2.28.2 (Kali Linux, Python 3.14 virtual environment) |
| **Acquisition tool** | Magnet RAM Capture v1.2.0 |
| **Memory image captured** | 2026-12-10 16:47:05 UTC (22:17:05 IST) |
| **Result** | Clean baseline. No evidence of compromise found. One item flagged for documentation, assessed as expected and benign (see [Section 6](#6-the-one-standout-observation)). |

---

## 1. Summary

I captured the RAM of my own Windows 10 lab VM and analysed it with Volatility 3 to practise the standard memory-forensics workflow: verify the evidence, identify the OS, review the process tree and command lines, hunt for injected code, and map network connections to processes.

**What I found:** nothing malicious. The process tree matches a normal Windows 10 boot and logon, all binaries run from expected paths, the `pslist` and `psscan` views agree (apart from processes that had already exited), network activity maps to expected Microsoft, Wazuh and browser processes, and `malfind` hits were confined to Windows Defender's own engine process.

**The one standout item** was my own acquisition tool, `MRCv120.exe`, running from the Downloads folder with `msedge.exe` as its parent. On its face that is the kind of parent-child relationship an analyst should question. In this case the cause is straightforward: I downloaded and launched the tool from the browser. I record it as *expected / benign* rather than as a finding.

This write-up is a clean-baseline result. No malware was planted and none was found, so the limitations in [Section 9](#9-limitations) matter and I have kept them explicit.

---

## 2. Lab Environment

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Endpoint (evidence source) | Windows 10 Home, version 22H2, build 19045.3803, x64 |
| Hostname / user | `WINDOWS10` / `Munni` |
| VM resources | 2 vCPUs, 4 GB RAM, about 50 GB disk (25.12 GB used) |
| Endpoint IP | `192.168.0.111` (DHCP, private LAN) |
| Time zone on endpoint | UTC+05:30 (India Standard Time) |
| Security software on endpoint | Windows Defender, Wazuh agent (from earlier lab projects) |
| Analysis VM | Kali Linux, Volatility 3 2.28.2 in a `.venv` |

### 2.1 Endpoint details

`systeminfo` on the endpoint: Windows 10 Home, build 19045, VirtualBox guest, 192.168.0.111. (Product ID and global IPv6 addresses redacted.)

![systeminfo output on the Windows 10 VM](../screeshots/s01.png)

`Get-CimInstance Win32_OperatingSystem` confirms Windows 10 Home 10.0.19045, 64-bit.

![Get-CimInstance OS check](../screeshots/s02.png)

RAM (4 GB) and drive C: usage (25.12 GB used, 24.88 GB free), checked before acquisition to size the output file.

![RAM size and disk usage](../screeshots/s03.png)

### 2.2 OS version confirmed from memory

`windows.info` identified the kernel and `windows.registry.printkey` read the `CurrentVersion` key from the registry hive loaded in the image:

| Field | Value | Source |
|---|---|---|
| Product name | Windows 10 Home | registry |
| Display version / ReleaseId | 22H2 / 2009 | registry |
| Build / UBR | 19045 / 3803 | registry |
| Installation type | Client | registry |
| `Major/Minor` | 15.19041 | `windows.info` |
| Architecture | 64-bit (`Is64Bit True`, `MachineType 34404`) | `windows.info` |
| vCPUs | 2 (`KeNumberProcessors`) | `windows.info` |
| System time at capture | 2026-12-10 16:47:05 UTC | `windows.info` |

The `PE TimeDateStamp` of Dec 9 2019 in `windows.info` is the compile time of the kernel binary, not a capture date. The registry output has no screenshot; it is saved as `output/os_version_registry.txt` (the product-key blobs in that file were removed from the version published here).

---

## 3. Evidence Acquisition

### 3.1 Preparation

I created a working folder structure on the endpoint for the evidence and the tool (Figure 4), then downloaded Magnet RAM Capture into the user's Downloads folder.

![Evidence and Tools folders created](../screeshots/s04.png)

*Figure 4. `C:\MemoryForensics\Evidence` and `C:\MemoryForensics\Tools` created on the endpoint*

### 3.2 Capture

Magnet RAM Capture v1.2.0 was run from `C:\Users\Munni\Downloads`, with segment size set to *Don't Split* and the output written to `C:\MemoryForensics\Evidence\Win10-Lab01.raw`. The tool reported **4,608 of 4,608 MB (100%)**.

![Magnet RAM Capture at 100%](../screeshots/s05.png)

*Figure 5. Magnet RAM Capture v1.2.0 at 100%, writing `Win10-Lab01.raw`. 

![Evidence folder](../screeshots/s06.png)

*Figure 6. The output file `Win10-Lab01` present in `C:\MemoryForensics\Evidence`.*

### 3.3 Integrity: hash at source and at destination

I recorded the size and SHA-256 hash on the endpoint immediately after capture.

![Size and SHA-256 on the endpoint](../screeshots/s07.png)

*Figure 7. On the endpoint: 4,831,838,208 bytes, last written 12/10/2026 10:18:04 PM IST (16:48:04 UTC), and the SHA-256 hash. The first `Get-FileHash` line has a missing space before `-Algorithm`; I re-ran it correctly on the next line.*

After the image was moved to the Kali analysis VM, I checked it there.

![Kali project tree](../screeshots/s08.png)

*Figure 8. Project folder on Kali (`evidence`, `notes`, `output`, `screenshots`).*

![Evidence size on Kali](../screeshots/s09.png)

*Figure 9. `ls -lh` on Kali: `Win10-Lab01.raw`, 4.5G.*

![SHA-256 on Kali](../screeshots/s10.png)

*Figure 10. `sha256sum` on Kali.*

| Location | Size | SHA-256 |
|---|---|---|
| Windows endpoint (Figure 7) | 4,831,838,208 bytes | `820E13FDDD0D181BFA885D0874675143AE47D3347FC43B69DC96B198622B5C74` |
| Kali analysis VM (Figure 10) | 4.5 GiB | `820e13fddd0d181bfa885d0874675143ae47d3347fc43b69dc96b198622b5c74` |

**The hashes match**, so the image analysed is identical to the image captured. The byte count equals exactly 4,608 MiB (4,608 × 1,048,576), which agrees with the size shown by the capture tool. The image is larger than the 4 GB of configured RAM, which is expected because the physical address space includes device-reserved ranges.

---

## 4. Analysis Environment

Volatility 3 was installed in an isolated Python virtual environment on Kali.

![Volatility install](../screeshots/s11.png)

*Figure 11. `python3 -m venv .venv`, activation, `pip` upgrade, and `pip install volatility3` (version 2.28.2, Python 3.14).*

Every plugin was run in the form `vol -f evidence/Win10-Lab01.raw <plugin> | tee output/<plugin>.txt` so the full output is preserved alongside the screenshots. Volatility 3 detected the symbols automatically (no profile selection, unlike Volatility 2).

---

## 5. Analysis and Findings

### 5.1 `windows.info`: image identification

![windows.info command](../screeshots/s12.png)

![windows.info output](../screeshots/s13.png)

*Figures 12 and 13. `windows.info` completes PDB scanning and resolves the kernel symbols (`ntkrnlmp.pdb`). Result: 64-bit, kernel base `0xf8046f200000`, 2 processors, `SystemTime` 2026-12-10 16:47:05 UTC.*

**Result:** the image parses cleanly, so all following plugins were reliable. The VM had been up for about 9 hours 39 minutes at capture (System process created 07:08:03 UTC).

### 5.2 `windows.pslist` and `windows.pstree`: process inventory and parent-child relationships

![pslist](../screeshots/s14.png)

*Figure 14. `windows.pslist`, saved to `output/pslist.txt`. The core system processes are visible with the expected parents.*

![pstree saved](../screeshots/s16.png)

*Figures 16. `windows.pstree`, run once to view and again with `tee` to save. The Audit, Cmd and Path columns show full image paths.*

`pslist` and `pstree` each list **145 processes** (4 of them already exited at capture time).

| Check | Observation | Assessment |
|---|---|---|
| Core chain | `System (4)` → `smss.exe` → `csrss.exe` / `wininit.exe` / `winlogon.exe`; `wininit.exe` → `services.exe` and `lsass.exe`; `winlogon.exe` → `dwm.exe` and `userinit.exe` | Normal |
| `svchost.exe` | 67 instances, **all** with parent `services.exe` (PID 632), each with a valid `-k <group>` argument | Normal |
| `lsass.exe`, `services.exe`, `wininit.exe` | One instance each, correct parents | Normal |
| `csrss.exe` | Two instances (PIDs 424, 504), parents 412 and 496 are not in the list | Normal. Those are `smss.exe` session instances that exit after creating a session. |
| `explorer.exe` (2072) | Parent `userinit.exe` (4996), which exited at 16:24:46 | Normal. `userinit.exe` always exits after launching the shell. |
| User-session apps | `msedge.exe`, `OneDrive.exe`, `copilotapp.exe`, `SecurityHealthSystray.exe` under `explorer.exe`; `RuntimeBroker`, `SearchApp`, `StartMenuExperienceHost`, `dllhost` under `svchost.exe` (DcomLaunch, PID 748) | Normal |
| 32-bit (WoW64) processes | `wazuh-agent.exe`, three `MicrosoftEdgeUpdate.exe`, `MRCv120.exe` | Expected. All are 32-bit builds installed under `Program Files (x86)` or the Downloads folder. |
| Shells / script hosts | No `cmd.exe`, `powershell.exe`, `wscript.exe`, `mshta.exe` or `rundll32.exe` in the image | Nothing to review. No interactive shell was running at capture. |

**Paths:** every system binary runs from `C:\Windows\System32` (or `SystemApps`); Defender runs from `C:\ProgramData\Microsoft\Windows Defender\Platform\4.18.26100.4-0\`; Wazuh from `C:\Program Files (x86)\ossec-agent\`; Edge, EdgeUpdate and Copilot from `Program Files (x86)`; OneDrive from the user's `AppData\Local\Microsoft\OneDrive`. The only executable outside a standard install location is `MRCv120.exe` in Downloads (see Section 6).

### 5.3 `windows.psscan`: hidden or terminated processes

![psscan](../screeshots/s17.png)

*Figure 17. `windows.psscan` (pool-tag scan, saved to `output/psscan.txt`). Terminated processes appear with an exit time, for example `svchost.exe` PIDs 4828 and 4208.*

`psscan` returned 152 rows (149 unique PIDs; three PIDs appear twice). Comparing unique PIDs between the two views:

- **In `pslist` but not `psscan`:** none.
- **In `psscan` but not `pslist`:** 4 PIDs (6028, 7484, 8232, 9012). All four have **recorded exit times** between 16:44 and 16:46 UTC (`svchost.exe`, 2× `WmiPrvSE.exe`, `WmiApSrv.exe`). They are short-lived processes that had terminated before the capture, not processes hiding from the process list.

**Result:** no sign of processes unlinked from the active process list. (The `pslist` and `psscan` comparison was done by diffing the saved output files; see the commands in Section 10.)

### 5.4 `windows.cmdline`: command lines

![cmdline](../screeshots/s19.png)

*Figure 19. `windows.cmdline`, saved to `output/cmdline.txt`: 145 entries.*

All `svchost.exe` command lines use `C:\Windows\System32\svchost.exe -k <group> [-p] [-s <service>]` with recognised service groups (`netsvcs`, `LocalService`, `DcomLaunch`, `RPCSS`, `NetworkService` and so on). The system processes (`smss`, `csrss`, `wininit`, `services`, `lsass`) show their standard arguments. No encoded commands, download cradles, or unusual flags appeared.

Two terminated `svchost.exe` entries (PIDs 4208 and 4828) have no command line because their process memory was already gone. They show exit times of 16:23:13 and 16:34:05 UTC.

### 5.5 `windows.netscan`: network connections mapped to PIDs

![netscan](../screeshots/s18.png)

*Figure 18. `windows.netscan`, saved to `output/netscan.txt`. Listening sockets and UDP endpoints are shown first. (Local global IPv6 address redacted.)*

`netscan` returned 115 rows (including IPv4/IPv6 duplicates and closed sockets). Summary:

| Category | Observation | Assessment |
|---|---|---|
| Listening ports | 135 (`svchost` 868), 139 and 445 (`System`), 49664 (`lsass`), 49665 (`wininit`), 49666 (`svchost` 1096), 49667 (`svchost` 1196), 49670 (`spoolsv`), 49672 (`services`), 5040 (`svchost` 4296, CDPSvc), 7680 (`svchost` 3860, Delivery Optimization) | All owned by the expected processes. Nothing listening on an unusual port. |
| UDP | `msedge.exe` (5224) on 5353 (mDNS); `svchost.exe` (1600, Dnscache) on 5355 (LLMNR) | Normal |
| Wazuh | `wazuh-agent.exe` (PID 2824) to `192.168.0.109:1514`, three short-lived connections between 16:46:18 and 16:47:43 UTC | Expected agent-to-manager traffic. The remote host is presumed to be the Wazuh manager from the earlier lab projects (not confirmed from this image alone). |
| Browser / web | `msedge.exe` (6512), `msedgewebview2` (1924), `SearchApp.exe` (4628) over HTTPS (port 443) | Normal browser activity |
| Defender / Windows | `MpDefenderCore` (2780) and `svchost` (2864, 8812) over HTTPS (443) | Normal Microsoft service traffic |
| Delivery Optimization | `svchost.exe` (3860, `-s DoSvc`) to `49.205.167.74:80`, established, created 16:40:46 and 16:41:10 UTC | Plausible: the Delivery Optimization service downloads updates and is documented to use HTTP. The remote address was **not** looked up, so this remains unattributed. |

Every connection maps to a PID that exists in the process list and to a process that is expected to talk to the network. No connection was owned by a script host, a shell, or an unknown binary.

### 5.6 `windows.svcscan`: services

![svcscan](../screeshots/s20.png)

*Figure 20. `windows.svcscan`, saved to `output/svcscan.txt`. Most entries are stopped, demand-start Windows services and kernel drivers.*

Of the running Win32 services, those not hosted in `svchost.exe` were:

`Spooler`, `SgrmBroker`, `MDCoreSvc`, `WinDefend`, `WdNisSvc`, `SecurityHealthService`, `WSearch`, `edgeupdate`, `WazuhSvc`, and the `lsass`-hosted `KeyIso`, `SamSs`, `VaultSvc`.

All are recognised Windows components or the two third-party items I installed on purpose (Wazuh agent, Edge updater). No unexpected service binary was found.

### 5.7 `windows.dlllist`: loaded modules

![dlllist](../screeshots/s21.png)

*Figure 21. `windows.dlllist`, saved to `output/dlllist.txt` (the first processes are shown). Core system processes load their expected DLLs from `C:\Windows\System32`.*

I searched this output for modules loaded from user-writable locations (`AppData`, `Temp`, `Downloads`, `Users`). The only matches belong to expected user-level software: `OneDrive.exe` and `FileCoAuth.exe` loading their own libraries from `AppData\Local\Microsoft\OneDrive`, and `MRCv120.exe` (its own image in Downloads, see Section 6). No system process loaded a DLL from a user-writable path. This is a scan for obvious anomalies, not a module-by-module verification.

### 5.8 `windows.envars` and `windows.handles`: context

![envars](../screeshots/s22.png)

*Figure 22. `windows.envars`, saved to `output/envars.txt`. Standard values (`ComSpec`, `Path`, `SystemRoot`, `COMPUTERNAME = WINDOWS10`, 2 processors).*

![handles](../screeshots/s23.png)

*Figure 23. `windows.handles`, saved to `output/handles.txt` *
Environment blocks were consistent with the OS and hardware. `Path` values were the standard system directories, plus per-user `WindowsApps` and the Edge and Copilot application folders where expected; no unusual entries. The handles output was used mainly to confirm the behaviour of the acquisition tool in Section 6: `MRCv120.exe` holds an open handle to `\MemoryForensics\Evidence\Win10-Lab01.raw`.

### 5.9 `windows.malfind`: code injection scan

*No screenshot was captured for this plugin. The output is saved as `output/malfind.txt`.*

`malfind` returned **8 regions, all in a single process: `MsMpEng.exe` (PID 2856, the Windows Defender engine)**. All 8 are private, `PAGE_EXECUTE_READWRITE` regions.

| Observation | Detail |
|---|---|
| Processes affected | `MsMpEng.exe` only. No hits in `explorer.exe`, browsers, `svchost.exe`, `lsass.exe`, `wazuh-agent.exe` or `MRCv120.exe`. |
| Content | Several regions begin with compiler-style function-prologue code (for example `55 48 8d 2c 24 48 83 ec 20 ...`); others are zero-filled or `0xCC` padding. **No region starts with an `MZ` header**, so none looks like a manually mapped PE file. |
| Assessment | Treated as expected behaviour of Defender's scanning engine, which allocates executable memory for its emulation and JIT-style components, and a commonly seen false positive. **I did not dump and analyse these regions**, so this is a reasoned assessment, not a confirmed one. |

### 5.10 `windows.modules`: kernel drivers

*No screenshot was captured for this plugin. The output is saved as `output/modules.txt`.*

The kernel module list contained the usual Windows drivers plus `MRC1791.tmp` loaded from `C:\Users\Munni\Downloads\`. That is the temporary kernel driver Magnet RAM Capture loads to read physical memory, and it is covered in Section 6. No other driver was loaded from a user-writable location.

---

## 6. The One Standout Observation

**Observation:** `MRCv120.exe` (PID 8532) was running from `C:\Users\Munni\Downloads\`, as a 32-bit process, with **`msedge.exe` (PID 5224) as its parent**.

| Evidence | Value |
|---|---|
| Process | `MRCv120.exe`, PID 8532, PPID 5224, WoW64 = True, 8 threads, session 1 |
| Path / command line | `C:\Users\Munni\Downloads\MRCv120.exe` (no arguments) |
| Created | 2026-12-10 16:38:11 UTC (22:08:11 IST) |
| Parent | `msedge.exe` 5224, started at 16:24:48 UTC with `--no-startup-window --win-session-start` by `explorer.exe` (2072) |
| Related artefacts | Open handle to `...\MemoryForensics\Evidence\Win10-Lab01.raw`; kernel driver `MRC1791.tmp` loaded from Downloads |
| Visual evidence | Figure 5 shows the tool running from the Downloads folder next to an open Gmail tab titled "Your recent forensics tool download..." |

**Why it looks unusual:** an executable launched from a user's Downloads folder with a web browser as its parent is a classic pattern for a malicious download being run. It is the right thing to question.

**Why I assess it as benign / expected:**

1. The binary is the Magnet RAM Capture tool, `MRCv120.exe` (v1.2.0), that I deliberately downloaded to perform the acquisition (Figure 5).
2. The timing fits: it started at 16:38:11 UTC, nine minutes before the image time of 16:47:05 UTC, and the output file was last written at 16:48:04 UTC.
3. Its open handle on `Win10-Lab01.raw` and the `MRC1791.tmp` driver are exactly what a memory-acquisition tool does.
4. The parent is the browser process I used to download the file. Launching it straight from the browser's download list or the Downloads folder would plausibly produce this parentage. I did not capture the exact launch method, so this part is inferred.
5. No other suspicious activity surrounds it: no shells, no injected regions in it, no unexpected network connections.

**Status: unconfirmed-but-benign.** I did not compare the binary's hash against the vendor's published hash, so I cannot rule out a tampered download on that basis alone. In a real investigation I would hash the executable on disk and check it against Magnet Forensics' published value before closing this item. It is also an *observer artefact*: acquisition tools leave a footprint in the memory they capture, which is a known property of live acquisition.

---

## 7. Timeline (UTC, with IST for reference)

| UTC | IST | Event | Source |
|---|---|---|---|
| 07:08:03 | 12:38:03 | `System` process created (boot) | pslist |
| 07:08:11 to 07:08:30 | 12:38 to 12:38 | `csrss`, `wininit`, `winlogon`, `services`, `lsass`, core `svchost` instances start; `wazuh-agent.exe` starts at 07:08:19 | pslist |
| 16:24:19 to 16:24:20 | 21:54:19 to 21:54:20 | Interactive session begins (`sihost`, `ctfmon`, `userinit`, `explorer.exe`) | pslist / pstree |
| 16:24:48 | 21:54:48 | `msedge.exe` (5224) starts under `explorer.exe` | pslist |
| 16:34:29 | 22:04:29 | First `msedge.exe` HTTPS connection recorded | netscan |
| 16:38:11 | 22:08:11 | `MRCv120.exe` (8532) starts, parent `msedge.exe` | pslist / pstree |
| 16:44:36 to 16:44:44 | 22:14:36 to 22:14:44 | `SearchApp.exe` and `msedgewebview2` processes start | pslist |
| 16:46:18 to 16:47:43 | 22:16:18 to 22:17:43 | `wazuh-agent.exe` connections to `192.168.0.109:1514` | netscan |
| **16:47:05** | **22:17:05** | **`SystemTime` recorded in the image** | windows.info |
| 16:48:04 | 22:18:04 | `Win10-Lab01.raw` last written on the endpoint | Figure 7 |

**Note:** a few `netscan` entries are timestamped after the `SystemTime` value (for example, 16:47:43). This is expected when acquiring a live system: capture takes about a minute while memory keeps changing, so different pages reflect slightly different moments.

---

## 8. Conclusion

Within the scope of the plugins run, the memory image of this Windows 10 VM shows **no indicators of compromise**:

- The process tree, parent-child relationships, paths and command lines match a healthy Windows 10 system.
- `pslist` and `psscan` agree, apart from processes that had exited.
- Network activity maps to expected processes; nothing was listening on unusual ports.
- `malfind` hits were confined to Windows Defender's engine and none showed a PE header.
- The only atypical item, my own capture tool launched from Downloads under the browser, is fully explained and is recorded as expected rather than as a finding.

---

## 9. Limitations

I want to be clear about what this analysis does and does not show.

- **No test artefacts were introduced.** The lab contained no planted malware, no benign test script and no simulated beaconing, so the detection workflow was never shown catching anything. A clean result here demonstrates the method, not detection capability.
- **Single snapshot, single host.** One image, taken at one moment. There is no second image for before-and-after comparison, so I cannot say what changed over time.
- **Short-lived and inactive activity is invisible.** Anything that ran and exited before capture, or was paged out to disk, is not reliably in the image.
- **Observer effect.** The acquisition tool changes the system it measures (new process, driver, file handles, memory use). `MRCv120.exe` and `MRC1791.tmp` appear in the results for that reason.
- **Capture smearing.** The capture took about a minute on a running system, so the image is not a perfectly consistent instant (see the timeline note in Section 7).
- **`malfind` is a triage plugin, not a verdict.** Its hits in `MsMpEng.exe` were assessed from their characteristics only, without dumping or reverse-engineering the regions.
- **Binaries were not hashed or reputation-checked.** I did not extract executables from memory, check them against a known-good list or VirusTotal, run YARA rules, or look up the remote IP addresses. The Delivery Optimization connection to `49.205.167.74` is therefore unattributed.
- **Not every plugin or artefact was covered.** I did not review registry persistence locations (Run keys, scheduled tasks), command history or console output, user-activity artefacts, or a combined timeline plugin. `dlllist` and `handles` produced very large output that I reviewed for obvious anomalies rather than line by line.
- **Environment caveats.** The `systeminfo` screenshot is from an earlier session than the capture (3,072 MB vs 4 GB RAM reported), and the Windows Defender engine was running on the endpoint during acquisition. The Kali VM's clock is not synchronised with the endpoint, so file timestamps on Kali are not used; all timeline evidence comes from the memory image (UTC). The method used to move the image from the endpoint to Kali was not recorded; its integrity is covered by the matching SHA-256 hashes.
- **Lab scope.** The VM is an isolated lab system with a minimal software set, so this is not representative of a production endpoint's noise level.

---

## 10. Reproducing the Analysis

**On the Windows endpoint (PowerShell, as Administrator):**

```powershell
New-Item -ItemType Directory -Force -Path "C:\MemoryForensics\Evidence"
New-Item -ItemType Directory -Force -Path "C:\MemoryForensics\Tools"

# Run Magnet RAM Capture, output to C:\MemoryForensics\Evidence\Win10-Lab01.raw

Get-Item "C:\MemoryForensics\Evidence\Win10-Lab01.raw" | Select-Object Name, Length, LastWriteTime
Get-FileHash "C:\MemoryForensics\Evidence\Win10-Lab01.raw" -Algorithm SHA256
```

**On Kali:**

```bash
mkdir -p ~/Project4-Memory-Forensics/{evidence,output,screenshots,notes}
cd ~/Project4-Memory-Forensics
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install volatility3

sha256sum evidence/Win10-Lab01.raw          # compare to the endpoint hash

vol -f evidence/Win10-Lab01.raw windows.info     | tee output/windows_info.txt
vol -f evidence/Win10-Lab01.raw windows.pslist   | tee output/pslist.txt
vol -f evidence/Win10-Lab01.raw windows.pstree   | tee output/pstree.txt
vol -f evidence/Win10-Lab01.raw windows.psscan   | tee output/psscan.txt
vol -f evidence/Win10-Lab01.raw windows.cmdline  | tee output/cmdline.txt
vol -f evidence/Win10-Lab01.raw windows.netscan  | tee output/netscan.txt
vol -f evidence/Win10-Lab01.raw windows.svcscan  | tee output/svcscan.txt
vol -f evidence/Win10-Lab01.raw windows.malfind  | tee output/malfind.txt
vol -f evidence/Win10-Lab01.raw windows.dlllist  | tee output/dlllist.txt
vol -f evidence/Win10-Lab01.raw windows.envars   | tee output/envars.txt
vol -f evidence/Win10-Lab01.raw windows.handles  | tee output/handles.txt
vol -f evidence/Win10-Lab01.raw windows.modules  | tee output/modules.txt
vol -f evidence/Win10-Lab01.raw windows.registry.printkey \
    --key "Microsoft\Windows NT\CurrentVersion"  | tee output/os_version_registry.txt
```

**Cross-view check (hidden-process comparison):**

```bash
awk -F'\t' '$1 ~ /^[0-9]+$/ {print $1}' output/pslist.txt | sort -u > /tmp/pslist_pids
awk -F'\t' '$1 ~ /^[0-9]+$/ {print $1}' output/psscan.txt | sort -u > /tmp/psscan_pids
comm -13 /tmp/pslist_pids /tmp/psscan_pids    # in psscan only (check exit times)
comm -23 /tmp/pslist_pids /tmp/psscan_pids    # in pslist only
```

---

## Appendix: Screenshot Index

| # | File | Shows |
|---|---|---|
| 01 | `01-vm-systeminfo.png` | `systeminfo` on the endpoint |
| 02 | `02-os-version-cim.png` | OS version via `Get-CimInstance` |
| 03 | `03-ram-and-disk-check.png` | RAM size and disk usage |
| 04 | `04-evidence-and-tools-folders.png` | Evidence and Tools folders created |
| 05 | `05-magnet-ram-capture.png` | Magnet RAM Capture at 100% |
| 06 | `06-evidence-folder-on-vm.png` | Output file in the Evidence folder |
| 07 | `07-source-size-and-sha256.png` | Size and SHA-256 on the endpoint |
| 08 | `08-kali-project-tree.png` | Project folder structure on Kali |
| 09 | `09-kali-evidence-size.png` | Evidence file size on Kali |
| 10 | `10-kali-sha256-match.png` | SHA-256 on Kali (matches) |
| 11 | `11-volatility-install.png` | venv and Volatility 3 install |
| 12 | `12-windows-info-command.png` | `windows.info` command |
| 13 | `13-windows-info-output.png` | `windows.info` output |
| 14 | `14-pslist.png` | `windows.pslist` |
| 15 | `15-pstree-first-run.png` | `windows.pstree` (first run) |
| 16 | `16-pstree-saved.png` | `windows.pstree` (saved to file) |
| 17 | `17-psscan.png` | `windows.psscan` |
| 18 | `18-netscan.png` | `windows.netscan` |
| 19 | `19-cmdline.png` | `windows.cmdline` |
| 20 | `20-svcscan.png` | `windows.svcscan` |
| 21 | `21-dlllist.png` | `windows.dlllist` |
| 22 | `22-envars.png` | `windows.envars` |
| 23 | `23-handles.png` | `windows.handles` |

*Screenshots 01 and 18 have had the Windows Product ID and global IPv6 addresses blacked out. Plugins with no screenshot (`malfind`, `modules`, `registry.printkey` and the `pslist`/`psscan` cross-check) are documented from their saved output files.*
