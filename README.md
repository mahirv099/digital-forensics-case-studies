# Digital forensics case studies

Two full forensic investigations on public training images: one disk image and one memory image. Each goes from evidence integrity through analysis to a reported conclusion, and every finding is tied to the artifact it came from.

## Cases

- **[Disk forensics: the hacking laptop](disk-forensics-hacking-case.md)** — a Windows XP laptop found with a wireless card and a homemade antenna. Who used it, what it was used for, and how the registry and installed tools tie it to one suspect. (NIST CFReDS "Hacking Case" image.)
- **[Memory forensics with Volatility](memory-forensics-volatility.md)** — a Windows 7 memory capture: the running processes, what was open, recovered DLLs, and the network connections live at the moment of capture.

## How I work a case

1. **Preserve.** Verify the image against its published hash before touching it, and work from a read-only copy so the original never changes.
2. **Build a clean workstation.** A VM with the tools installed, antivirus exclusions for the evidence folder, and a snapshot to return to for the next case.
3. **Analyze by artifact.** Pull each answer from a specific place — a registry value, a file's metadata, a memory structure — and record where it came from.
4. **Corroborate.** Cross-check a finding against a second source (a file-system timestamp against a registry time, a hash before and after transfer) so it holds up.
5. **Report.** A timeline, the evidence behind each point, and a conclusion that only claims what the evidence supports.

## Tools

Autopsy and The Sleuth Kit, FTK Imager, Volatility, RegRipper, Eric Zimmerman's tools (Registry Explorer, Timeline Explorer, MFTECmd), Wireshark, and PowerShell for hashing and timestamp conversion.

## Techniques across these and other cases

Disk imaging and verification · NTFS and registry analysis · deleted-file recovery · memory acquisition and analysis · network-capture analysis · email-header analysis · file-signature and EXIF examination · timeline building.

The full methodology — acquisition and hashing, disk and registry analysis, network and email forensics, and memory analysis with Volatility — is written up in [techniques/forensics-techniques.md](techniques/forensics-techniques.md).

**Mahir Vahora** · [github.com/mahirv099](https://github.com/mahirv099)

Everything here uses public training images, analyzed read-only.
