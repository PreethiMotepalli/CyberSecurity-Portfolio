# Volatility 3 Memory Analysis

## 1. Objective

Examined a Windows 10 RAM image (`Win10-Lab01.raw`) with Volatility 3 to practice memory-forensics triage: process enumeration, process relationship review, network artifact inspection, service correlation, and memory-region triage.

## 2. Lab details

| Item | Value |
|---|---|
| Evidence OS | Windows 10, 64-bit (`15.19041`, Windows NT `10.0`) |
![Initial Windows 10 info](../screenshots/s01.png)

| Analysis OS | Kali Linux |
| Acquisition utility | Magnet RAM Capture |
| Framework | Volatility 3 Framework `2.28.2` |
| Memory image | `Win10-Lab01.raw` (not included in repository) |
| Evidence integrity | Hash verification was performed; |

## 3. Plugins examined

The consolidated findings document records the following plugins:

| Plugin | Investigation purpose |
|---|---|
| `windows.info` | Identify OS and memory-image metadata |
| `windows.pslist` | Enumerate active processes |
| `windows.pstree` | Review parent-child process relationships |
| `windows.psscan` | Scan memory for process objects, including possible remnants |
| `windows.netscan` | Review network connections and listening sockets |
| `windows.cmdline` | Inspect process command-line arguments |
| `windows.svcscan` | Enumerate Windows services |
| `windows.malfind` | Triage potentially suspicious executable memory regions |
| `windows.dlllist` | Enumerate DLLs loaded by processes |
| `windows.envars` | Review process environment variables |
| `windows.handles` | Inspect process handles |
| `windows.modules` | Enumerate loaded kernel modules |

## 4. Observations

### 4.1 Processes and command lines

The reviewed process output included expected Windows components and installed applications, including Windows Defender, Microsoft Edge, Copilot, and the Wazuh agent. The reviewed command-line entries were generally consistent with expected system or application paths. No clearly malicious encoded PowerShell command or obvious execution from a temporary/public directory was identified in the reviewed entries.

Copilot-related child processes, including `identity_helper.exe`, were observed under the Copilot installation directory and in the Copilot process tree. Their context provided a plausible application-related explanation.

### 4.2 Network and service correlation

The Wazuh agent (PID 2824) showed communication with the configured Wazuh manager at `192.168.0.109` on port `1514`, consistent with the lab configuration.

Network activity associated with PID 3860 initially warranted attention. The command line identified the process as:

`C:\Windows\System32\svchost.exe -k NetworkService -p -s DoSvc`

Service enumeration identified `DoSvc` as Delivery Optimization and showed it running. This provides a plausible Windows-service explanation for the observed connections. The activity was not classified as confirmed malicious traffic.

### 4.3 Standout observation: `malfind` results in Microsoft Defender

`windows.malfind` identified eight memory regions associated with:

- Process: `MsMpEng.exe`
- PID: `2856`
- Protection: `PAGE_EXECUTE_READWRITE`

Executable/writable memory can be relevant when investigating code injection. However, this permission characteristic is not proof of injection or malware. The process was identified as the Microsoft Defender Antivirus engine, and the available findings did not independently establish that the regions contained injected malicious code.

**Assessment:** noteworthy but inconclusive. It is recorded as a triage observation, not a confirmed compromise.

### 4.4 Other reviewed artifacts

DLLs, environment variables, process handles, and kernel modules were enumerated. The investigation did not establish a definitive malicious finding from the reviewed output. This statement should not be interpreted as a full validation of every loaded module or handle.

## 5. Findings summary

| Area | Result | Assessment |
|---|---|---|
| Process enumeration | Windows and installed-application processes observed | No confirmed malicious process identified in reviewed output |
| Process tree | Relationships generally consistent with expected Windows/application behavior | No confirmed process-injection relationship established |
| Command lines | Reviewed entries generally consistent with expected paths and arguments | No obvious malicious command execution identified |
| Network activity | Windows, browser, and Wazuh traffic observed | Plausible explanations identified for reviewed activity |
| Services | PID 3860 correlated with running Delivery Optimization (`DoSvc`) | Plausible benign explanation |
| Memory regions | Eight RWX regions associated with `MsMpEng.exe` | Standout observation; inconclusive |
| DLLs, environment variables, handles, modules | Enumerated and reviewed at a triage level | No definitive malicious finding established |

## 6. Scope and limitations

- The investigation used one RAM image, which represents a point-in-time view.
- This was a controlled lab exercise, not a full enterprise incident-response engagement.
- The `malfind` regions were not fully validated through extraction, detailed disassembly, or comparison against a trusted Defender baseline.
- A complete disk-forensics examination was not performed.
- Windows event logs, persistence mechanisms, browser artifacts, and external threat intelligence were not comprehensively investigated.
- The review of DLLs, handles, and modules was a triage-level review, not an exhaustive validation of every artifact.
- Failure to identify malicious artifacts in the reviewed data does not prove that the system was never compromised.

## 7. Conclusion

The memory image was examined using a range of Volatility 3 plugins covering processes, network connections, services, command lines, memory regions, DLLs, environment variables, handles, and kernel modules.

Most reviewed activity was consistent with normal Windows or installed-application behavior. The main observation requiring additional attention was the presence of eight executable/writable memory regions in `MsMpEng.exe`. The available evidence was insufficient to classify those regions as malicious.

**Final assessment: No definitive evidence of malicious activity was identified in the artifacts reviewed. The investigation is closed as an initial memory-forensics triage exercise, with one inconclusive memory observation documented.**

## 8. Skills demonstrated

- RAM evidence handling and hash verification
- Volatility 3 plugin usage
- Process enumeration and process-tree analysis
- Network artifact inspection and service correlation
- Command-line investigation
- Memory-region triage
- DLL, environment-variable, handle, and kernel-module enumeration
- Evidence-based reporting and communicating investigative limitations
