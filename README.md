# Week 3: PDF Password Cracking with JTR & Networkwalks Tools

Practical cybersecurity lab documentation covering offline password hash extraction from encrypted PDFs and dictionary-based password recovery using **John the Ripper (`1.9.0-jumbo-1-win64`) / Johnny GUI (`2.2`)** and **Networkwalks browser tools** (Hash Calculator & Password Cracker).

## Overview
- **Module 1 (JTR & Johnny GUI):** Configured Johnny with `john.exe`, extracted `$pdf$4*4*128*-1028*1*16*...` hashes (`myhash1.txt`, `myhash2.txt`, `myhash3.txt`), ran dictionary attacks, recovered weak passwords (`password1`, `1qaz2wsx`), and unlocked protected PDFs to capture flags.
- **Module 2 (Networkwalks Tools):** Extracted a 128-bit PDF hash (`$pdf$4*4*128*-1060*1*16*...`) locally in the browser using the Networkwalks Hash Calculator and tested dictionary cracking via the Networkwalks Password Cracker.

## Summary of Results

| Target / Artifact | Tooling | Recovered Password | Captured Flag / Result |
| :--- | :--- | :--- | :--- |
| `hashes/myhash1.txt` (Target PDF 1) | JTR / Johnny GUI | `password1` | `nw{cybersecurity_flag_captured_2608}` |
| `hashes/myhash2.txt` (`My Locked PDF2.pdf`) | JTR / Johnny GUI | Cracked via JTR | `nw{networkwalks_persistence_jtr_270521}` |
| `hashes/myhash3.txt` (Target PDF 3) | JTR / Johnny GUI | `1qaz2wsx` | `nw{networkwalks_flag_260821_1}` |
| `My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf` | Networkwalks Hash Calculator & Cracker | `password1` | Flag 1 unlocked & verified |

## Security Takeaways
- **Predictable credentials fail fast:** Common words with appended numbers (`password1`) and keyboard walks (`1qaz2wsx`) are quickly identified by dictionary and pattern-based attacks.
- **Encryption strength vs. password entropy:** Even 128-bit encryption (Revision R4 / Version V4) cannot compensate for weak, low-entropy passwords.
- **Local vs. web extraction:** Prefer local tools (`pdf2john` / `john`) over third-party web uploaders when handling sensitive or confidential files.

## Disclaimer
Conducted strictly in an authorized lab environment for educational and defensive security learning purposes.
