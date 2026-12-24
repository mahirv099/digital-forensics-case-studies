# Disk forensics: the hacking laptop

A Dell Latitude CPi laptop was found abandoned with a wireless PCMCIA card and a homemade 802.11b antenna. The suspect was said to park near public wireless hotspots and capture traffic to collect credit card numbers and passwords. The job: find hacking software on the laptop, look for evidence it was used, and decide whether the laptop can be tied to the suspect.

This is the NIST CFReDS "Hacking Case," a public training image. The work was done read-only in Autopsy, so the evidence was never changed.

## Evidence and integrity

The image is a two-part EnCase file. Before any analysis I hashed both parts and matched them to the published values:

| File | MD5 | Matches |
|---|---|---|
| part 1 (.E01) | `943243E71EDA7481FEE7B83F06698993` | yes |
| part 2 (.E02) | `4931253CC91DFFDEF5867C3DFBD99516` | yes |

Both matched, so the image downloaded whole and was not altered. Only then did I open it.

![PowerShell Get-FileHash output for both image parts, matching the published MD5 values](images/01-hash-verification.png)

## Workstation

A Windows 11 VM with Autopsy 4.23.1 as the main tool, FTK Imager for loading and verifying images, Volatility 3 in WSL/Ubuntu, and Eric Zimmerman's tools. Antivirus was told to exclude the case and tools folders so it couldn't quarantine evidence, the time zone was set to UTC so every tool reported one standard time, and a clean snapshot was saved to reset for the next case.

## Findings

Most answers come from the registry hives in `C:\WINDOWS\system32\config` (SOFTWARE, SYSTEM, SAM), read in Autopsy. Times are UTC, with the laptop's local time (CDT, UTC-5) in brackets.

| Question | Finding | Where it came from |
|---|---|---|
| Operating system | Windows XP (5.1, build 2600) | SOFTWARE → CurrentVersion |
| Install date | 19 Aug 2004, 22:48:27 UTC | InstallDate value (a Unix timestamp), confirmed by the systemprofile folder's creation time 2 seconds earlier |
| Time zone | Central (UTC-6), daylight saving active | SYSTEM → TimeZoneInformation (ActiveTimeBias 300 = UTC-5) |
| Registered owner | Greg Schardt | SOFTWARE → RegisteredOwner |
| Computer / domain name | `N-1A9ODN6ZXK4LQ` | SYSTEM → ComputerName; the domain name is the same, so the laptop was standalone |
| Accounts | 5 (4 built-in by Windows, 1 user-made: "Mr. Evil") | SAM → Users |
| Main user | Mr. Evil, 15 logons; Administrator never used (0 logons) | SAM F value, logon count at offset 0x42 |
| Last logon | Mr. Evil, 27 Aug 2004, 15:08:23 UTC | SAM F value, last-logon FILETIME, 38 minutes before shutdown |
| Last shutdown | 27 Aug 2004, 15:46:33 UTC | SYSTEM → Windows → ShutdownTime (FILETIME), matched by the hive files' last-modified times |

![Autopsy showing the SOFTWARE hive CurrentVersion values: ProductName Windows XP, RegisteredOwner Greg Schardt, InstallDate](images/02-registry-owner-install.png)

### The link between the suspect and the laptop

The key artifact is `irunin.ini` in `C:\Program Files\Look@LAN`, the config file of a network scanner installed on the machine. It records, in one place:

- `%USERNAME%=Greg Schardt` and `%LANUSER%=Mr. Evil` — the suspect's real name and the user account, recorded as the same person
- `%ISUSERNTADMIN%=TRUE` — that user had administrator rights
- `%LANIP%=192.168.1.111` and `%LANNIC%=0010a4933e09` — the IP and MAC the laptop had when the tool was installed

![The irunin.ini strings in Autopsy: LANUSER Mr. Evil, LANIP 192.168.1.111, LANNIC 0010a4933e09, ISWINXP and ISUSERNTADMIN both TRUE](images/03-irunin-link.png)

So the registered owner (Greg Schardt), the only user-made account (Mr. Evil), and administrator rights all resolve to one person. The MAC's first three bytes (`00:10:A4`) belong to Xircom, matching one of the two network cards on the machine; the other card is a Compaq WL110 wireless PC Card, which matches the wireless card found with the laptop.

### Hacking tools found

`C:\Program Files` held a toolkit that lines up with the scenario, step for step:

| Tool | Role |
|---|---|
| Network Stumbler | find wireless access points (fits the antenna) |
| Ethereal + WinPcap | capture traffic on those networks |
| Cain & Abel | sniff and crack passwords from the traffic |
| 123WASP | recover stored Windows passwords |
| Anonymizer | hide the user's identity online |
| Look@LAN, Whois | scan and look up hosts |

<img src="images/04-hacking-tools.png" width="280" alt="The installed-programs tree in Autopsy: Anonymizer, Cain, Ethereal, Network Stumbler, Whois, Look@LAN"> <img src="images/05-wireless-card.png" width="620" alt="NetworkCards registry key showing a Compaq WL110 Wireless LAN PC Card">

Look@LAN is the one with evidence of use, not just installation: its `irunin.ini` was written when the tool ran, and it captured the account, host and network details above.

## Timeline

```mermaid
timeline
    title Key events on the laptop
    2004-08-19 22:48 UTC : Windows XP installed
    2004-08-19 23:03 UTC : SAM account list last changed (~15 min after install)
    2004-08-25 15:56 UTC : irunin.ini created when Look@LAN was installed
    2004-08-27 15:08 UTC : Last logon by Mr. Evil
    2004-08-27 15:31 UTC : Compaq WL110 wireless card key last modified
    2004-08-27 15:46 UTC : Last recorded shutdown
    2004-09-20 : Laptop found abandoned with the wireless card and antenna
```

## Conclusion

The evidence ties the laptop to Greg Schardt. Windows was registered to him; the only user-made account, Mr. Evil, was both the main and the last account used; and the Look@LAN config records Greg Schardt and Mr. Evil as one administrator user, with the host, IP and MAC to match. The machine carried a full set of tools for finding wireless networks, capturing traffic and recovering passwords, which is what the scenario described. On these findings, Greg Schardt, known as Mr. Evil, used this laptop for hacking.

A natural next step is program-execution artifacts (Prefetch, UserAssist) to show when each tool was actually run, not just installed.
