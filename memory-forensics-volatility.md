# Memory forensics with Volatility

A 5 GB memory capture from a Windows machine. The goal: identify the system, list what was running, recover modules from one process, and read the network connections that were live at the moment the image was taken. Done on a Kali VM with Volatility 2.6.

Memory is volatile evidence, so the handling matters as much as the analysis. The image was too large to copy onto the VM's desktop, so I worked from a link to it and checked that the SHA-256 hash through the link matched the original. Same bytes, no change.

## Profile

`imageinfo` reads the memory structures and suggests which Windows build the image is from:

- OS: Windows 7 / Server 2008 R2, Service Pack 1, 64-bit, 1 processor
- Profile used for the rest of the analysis: `Win7SP1x64`
- Image captured 2015-10-12, 11:41:31 UTC

![Volatility imageinfo output listing the suggested Win7SP1x64 profile and the capture time](images/06-memory-profile.png)

## What was running (`pslist`)

| Question | Answer |
|---|---|
| Browsers open at capture | Google Chrome (`chrome.exe`, PIDs 3564, 4316, 3120) and Internet Explorer (`iexplore.exe`, PIDs 768, 4352, 3684) |
| Process using PID 3780 | Adobe Acrobat Reader (`AcroRd32.exe`) |
| Tool used to capture memory | FTK Imager (`FTK Imager.exe`, PID 3460), started 30 seconds before the image time |

![Volatility pslist filtered to the browsers, AcroRd32 (PID 3780) and FTK Imager (PID 3460)](images/07-memory-pslist.png)

Seeing the acquisition tool itself in the process list, started just before the capture timestamp, is a good consistency check: the image is of the machine at the time it says it is.

## Recovering modules (`dlllist` / `dlldump`)

The lab pointed to PID 340 as `smss.exe`, but in this image `smss.exe` is PID 300 and **PID 340 is `avgrsa.exe` (AVG antivirus)** — worth catching, because running a plugin against the wrong PID gives a confident but wrong result. I dumped the DLLs for PID 340 as asked; all 13 modules were recovered.

## Network connections (`netscan`)

There were 139 established connections at capture. Internet Explorer (PID 4352) had three connections to `173.194.121.25` on port 443 (HTTPS). That address belongs to Google (ASN 15169), so IE was connected to Google.

![Volatility netscan filtered to 173.194.121.25, showing established iexplore.exe connections on port 443](images/08-memory-netscan.png)

## What this case shows

- **Verify the evidence first.** A failed copy that changes the hash is not evidence; the matching hash through the link is what let the analysis stand.
- **Don't trust a label over the data.** The PID mismatch would have thrown off the module recovery if I'd taken the lab's PID at face value instead of checking `pslist`.
- **The acquisition tool in memory** dates and corroborates the capture.
