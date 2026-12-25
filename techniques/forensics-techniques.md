# Digital forensics techniques

Methodology notes from hands-on forensics practice in my own lab. This is
the general process — the steps and tools, written the way a reference or
how-to would be — not the answers to any particular case. Worked examples
of me applying some of this to disk and memory images are in the two case
write-ups in this repo.

The thread running through all of it: do everything in a way that would
survive scrutiny. Work on copies, prove you didn't change the evidence,
and record what you did.

## Acquisition and integrity

- **Imaging.** Take a bit-for-bit image of the source (`dd`, or a
  forensic imager) rather than working on the original. Where the
  hardware allows, acquire through a write blocker so the source can't be
  modified.
- **Hashing.** Hash the source and the image (MD5/SHA-256) and confirm
  they match, then re-hash before and after any analysis to show the
  evidence is unchanged. A matching hash is the chain-of-custody
  backbone — it's what lets you say the copy is the original.

## Disk analysis

- **Autopsy / The Sleuth Kit.** Load the image, let it build the file
  listing, then work through deleted-file recovery, file-type sorting,
  timeline building, keyword search and hash-set matching. Carving
  recovers files from unallocated space by signature when the metadata
  is gone.
- **File signatures and metadata.** Check the magic bytes, not the
  extension — a renamed file gives itself away by its header. EXIF and
  document metadata (timestamps, device, sometimes GPS) place a file in
  time and context.

## Windows registry

- **RegRipper** pulls the forensically useful keys out of registry hives
  fast: installed software, USB device history, recently opened files
  (MRU), network profiles, and the registered owner. The registry is
  effectively a log of how a machine was used, if you know which keys to
  read.

## Network and email

- **Packet analysis (Wireshark / tcpdump).** Follow TCP streams to
  reconstruct a session, extract transferred files, and pull out
  credentials or indicators sent in clear text. Filtering
  (`http`, `dns`, `ip.addr ==`) is what makes a big capture workable.
- **Email header analysis.** Read `Received:` headers bottom-up to trace
  the real path a message took, and check SPF/DKIM/DMARC results and the
  true sending IP against the display name to spot spoofing and phishing.

## Memory forensics

- **Volatility.** From a RAM capture: identify the profile, then list
  processes (`pslist`/`pstree`), network connections (`netscan`), loaded
  DLLs and handles, and dump a suspicious process for a closer look.
  Memory shows what disk can't — running malware, injected code, open
  connections and in-memory secrets that never hit the disk.

## Reporting

A finding is only worth as much as the record behind it: what you
received, the hashes, the tools and versions, the steps in order, and
what each one showed. Written so someone else could repeat it and reach
the same result.
