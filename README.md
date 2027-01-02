# Courses

Personal study notes for cybersecurity courses, written in Egyptian Arabic with English technical terms.

These are personal notes, not official course materials or a replacement for the courses. They include simple explanations, review tables, and flow diagrams.

These are self-study notes. No certification is claimed for any of them: this repo records what I studied, not exam results.

The practical work is here: [Write-ups](https://github.com/Z-Cypher/writeups).

## Course books

Three folders, split by track. Each course has its own folder holding the book as `notes.md` plus a typeset PDF.

### Foundations — [prerequisites/](prerequisites/)

| Course | Book (Markdown) | PDF | Status |
| --- | --- | --- | --- |
| CompTIA Security+ (SY0-701) | [notes.md](prerequisites/security-plus/notes.md) | [CompTIA-SecurityPlus-Notes.pdf](prerequisites/security-plus/CompTIA-SecurityPlus-Notes.pdf) | Complete |
| CompTIA Linux+ | [notes.md](prerequisites/linux-plus/notes.md) | [CompTIA-LinuxPlus-Notes.pdf](prerequisites/linux-plus/CompTIA-LinuxPlus-Notes.pdf) | Complete |
| CompTIA Network+ | [notes.md](prerequisites/network-plus/notes.md) | [CompTIA-NetworkPlus-Notes.pdf](prerequisites/network-plus/CompTIA-NetworkPlus-Notes.pdf) | Complete |

### Offensive — [offensive/](offensive/)

Network penetration testing — [offensive/network-pentest/](offensive/network-pentest/)

| Course | Folder | What it covers | Status |
| --- | --- | --- | --- |
| eJPT | [ejpt](offensive/network-pentest/ejpt/) | INE's entry-level pentest course: network and web basics, then a hands-on lab | Notes coming |
| eCPPT | [ecppt](offensive/network-pentest/ecppt/) | INE's pentest professional course: memory and buffer overflow, Metasploit, Linux and web exploitation | Notes coming |
| OSCP | [oscp](offensive/network-pentest/oscp/) | OffSec's PWK / PEN-200: recon, scanning, web attacks, buffer overflow, privilege escalation, AD, tunneling | Notes coming |
| CRTP | [crtp](offensive/network-pentest/crtp/) | Altered Security's Active Directory red team course | Notes coming |

Web application penetration testing — [offensive/web-application-pentest/](offensive/web-application-pentest/)

| Course | Folder | What it covers | Status |
| --- | --- | --- | --- |
| eWPT | [ewpt](offensive/web-application-pentest/ewpt/) | INE's web application penetration testing course | Notes coming |
| Web Pentest & Bug Hunting | [web-pentest-bug-hunting](offensive/web-application-pentest/web-pentest-bug-hunting/) | Web pentesting and bug bounty hunting as practised on real programs | Notes coming |

Mobile app penetration testing — [offensive/mobile-app-pentest/](offensive/mobile-app-pentest/)

| Course | Folder | What it covers | Status |
| --- | --- | --- | --- |
| eMAPT | [emapt](offensive/mobile-app-pentest/emapt/) | INE's mobile application penetration testing course | Notes coming |

### Defensive — [defensive/](defensive/)

| Course | Folder | What it covers | Status |
| --- | --- | --- | --- |
| eCIR | [ecir](defensive/ecir/) | Incident response: handling stages, traffic analysis with Suricata and Zeek, credential theft, lateral movement, SIEM | Notes coming |
| eCTHP | [ecthp](defensive/ecthp/) | Threat hunting: hunting method, Pyramid of Pain and Kill Chain, network and endpoint analysis, Event IDs, SIEM | Notes coming |

## Course Files

Summary notes for the courses below live at the top level of this repo.

| # | File | Course / Certificate | Topics Covered |
| --- | --- | --- | --- |
| 01 | [01-eWPT.md](01-eWPT.md) | eWPT — Web Application Penetration Tester (INE Security) | Web and HTTP basics, information gathering, web proxies and Burp, XSS and SQLi, file and resource attacks, web services, and CMS |
| 02 | [02-OSCP.md](02-OSCP.md) | OSCP — PWK / PEN-200 (OffSec) | PWK topics in order: Kali and Linux, Bash, recon, vulnerability scanning, web attacks, buffer overflow, privilege escalation, Active Directory, and tunneling |
| 03 | [03-eCPPTv2.md](03-eCPPTv2.md) | eCPPT — Penetration Testing Professional (INE Security) | Computer architecture and memory, registers, buffer overflow, Metasploit, Linux exploitation, HTTP, cookies, same-origin policy (SOP), and web attacks |
| 04 | [04-eCTHP.md](04-eCTHP.md) | eCTHP — Threat Hunting Professional (INE Security) | Hunting methods, Pyramid of Pain, Kill Chain, network traffic analysis, endpoints, Event IDs, and SIEM |
| 05 | [05-eCIR.md](05-eCIR.md) | eCIR — Incident Response (INE Security) | Incident handling stages, traffic analysis with Suricata and Zeek, privilege escalation, credential theft, lateral movement, and SIEM |

## What each course is

- **eJPT** - INE Security's entry-level penetration testing course, the junior certification before eCPPT.
- **eCPPT** - INE Security's penetration testing professional course: memory and buffer overflows, Metasploit, Linux and web exploitation.
- **OSCP** - OffSec's PEN-200 (PWK), the hands-on pentest course behind the OSCP exam.
- **CRTP** - Altered Security's Active Directory red team course.
- **eWPT** - INE Security's web application penetration testing course: HTTP and web basics, then the web attacks a tester meets first.
- **eMAPT** - INE Security's mobile application penetration testing course.
- **eCTHP** - INE Security's threat hunting professional course: hunting method, network and endpoint analysis, SIEM.
- **eCIR** - INE Security's incident response course: handling stages, traffic analysis with Suricata and Zeek, credential theft and lateral movement.

## Notes

- Technical terms stay in English as they appear in the courses, so they are easy to search.

Last updated: January 2027
