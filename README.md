Registry Shellcode Staging
A Windows shellcode loader that demonstrates registry-based payload staging as a storage and retrieval technique.

⚠️ Educational purposes only. Run only in isolated lab environments. Do not use on systems you do not own or have explicit permission to test.


Overview
Instead of storing shellcode directly in the binary or on disk, this technique stages an RC4-encrypted payload inside the Windows Registry under HKCU\Control Panel. At runtime, the payload is read back, decrypted in memory using SystemFunction032 (Advapi32), and executed — leaving a smaller static footprint in the PE itself.
This approach is commonly used to:

Avoid storing raw shellcode in the .data or .text section of a binary
Blend in with legitimate registry activity under HKCU\Control Panel
Separate the dropper stage from the execution stage


References

VX-Underground
Sektor7 Malware Development
SystemFunction032 — Undocumented NT API
