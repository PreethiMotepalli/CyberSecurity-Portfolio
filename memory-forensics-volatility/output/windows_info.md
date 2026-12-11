(.venv)─(root㉿kali)-[/home/kali/Desktop/Project4-Memory-Forensics]
└─# vol -f evidence/Win10-Lab01.raw windows.info | tee output/windows_info.txt

Volatility 3 Framework 2.28.2   PDB scanning finished                        

Variable          --------|-------   Value

- Kernel Base     -------|-------    0xf8046f200000
- DTB             -------|-------    0x1aa000
- Symbols         -------|-------    file:///home/kali/Desktop/Project4-Memory-Forensics/.venv/lib/python3.14/site-packages/volatility3/symbols/windows/ntkrnlmp.pdb/D9424FC4861E47C10FAD1B35DEC6DCC8-1.json.xz
- Is64Bit         -------|-------    True
- IsPAE           -------|-------    False
- layer_name      -------|-------    0 WindowsIntel32e
- memory_layer    -------|-------    1 FileLayer
- KdVersionBlock  -------|-------    0xf8046fe0f400
- Major/Minor     -------|-------    15.19041
- MachineType     -------|-------    34404
- KeNumberProcessors                 2
- SystemTime      -------|-------    2026-12-10 16:47:05+00:00
- NtSystemRoot    -------|-------    C:\Windows
- NtProductType   -------|-------    NtProductWinNt
- NtMajorVersion  -------|-------    10
- NtMinorVersion  -------|-------    0
- PE MajorOperatingSystemVersion     10
- PE MinorOperatingSystemVersion     0
PE Machine      34404
PE TimeDateStamp        Mon Dec  9 11:07:51 2019
