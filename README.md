<!-- BlueN0r — offensive security researcher · Busan, KR · bluen0r.com -->

# `BlueN0r`

**Offensive security researcher / penetration tester — Busan, Korea.**

By day I test real services. The rest of the time I read other people's source
code until something makes me stop and go *"…wait, should that be allowed?"*

Most of what's below started as one of those moments — then a throwaway lab, a
minimal proof, and a quiet report to the maintainer. I'd rather ship one bug
that's real and fixed than ten that are loud and wrong.

<p>
  <a href="https://bluen0r.com"><img src="https://img.shields.io/badge/blog-bluen0r.com-4596F5?style=flat-square&labelColor=0E1018" alt="Blog"></a>
  <a href="https://github.com/advisories?query=credit%3ABlueN0r"><img src="https://img.shields.io/badge/advisories-credit%3ABlueN0r-4596F5?style=flat-square&labelColor=0E1018" alt="Credited advisories"></a>
  <img src="https://img.shields.io/badge/HTB-CPTS%20·%20CWES-4596F5?style=flat-square&labelColor=0E1018" alt="HTB CPTS / CWES">
</p>

---

## Security advisories

**11 advisories · 8 projects · npm, Go, self-hosted apps** — reported privately, patched with the maintainer, listed once there's a fix.

| Sev | CVE | Advisory | Project | What it was |
|:--|:--|:--|:--|:--|
| **8.7** High | *pending* | [GHSA-j8cx-q7xw-8r7f](https://github.com/cortezaproject/corteza/security/advisories/GHSA-j8cx-q7xw-8r7f) | corteza · Go | Stored XSS — `xss.RichText` sanitizes, then un-escapes, re-creating live markup in the Calendar block's `innerHTML` sink |
| **7.4** High | [CVE-2026-109383](https://www.cve.org/CVERecord?id=CVE-2026-109383) | [GHSA-2m5v-pch6-74hx](https://github.com/nodejs/undici/security/advisories/GHSA-2m5v-pch6-74hx) | undici · npm | TLS cert validation bypassed — `Agent` silently drops the `tls` options it was handed |
| **7.1** High | *pending* | [GHSA-7mf7-wprw-7fjm](https://github.com/requarks/wiki/security/advisories/GHSA-7mf7-wprw-7fjm) | wiki.js · Node | Folder rename/move/duplicate check only the folder — descendant page rules are ignored, exposing denied content |
| **6.8** Mod | *requested* | [GHSA-2ppr-gq66-qp48](https://github.com/netalertx/NetAlertX/security/advisories/GHSA-2ppr-gq66-qp48) | NetAlertX · PHP | CSRF in `query_json.php` plants a workflow that wipes the entire device inventory on the next scan |
| **6.5** Mod | *pending* | [GHSA-wxj5-g3qp-g732](https://github.com/gtsteffaniak/filebrowser/security/advisories/GHSA-wxj5-g3qp-g732) | filebrowser · Go | Cross-source view-grant confusion — a share's view token reads files in a `view=false` source |
| **6.5** Mod | *pending* | [GHSA-c35w-7284-g638](https://github.com/mickael-kerjean/filestash/security/advisories/GHSA-c35w-7284-g638) | filestash · Go | Share-permission bypass — ZIP extraction overwrites existing files with edit disabled; search leaks metadata outside the share |
| **6.5** Mod | *pending* | [GHSA-vjj6-4qjr-qqm7](https://github.com/cortezaproject/corteza/security/advisories/GHSA-vjj6-4qjr-qqm7) | corteza · Go | Field-level `record.value.read` bypassed by a case-variant field name in filter/sort → full value extraction |
| **6.4** Mod | *pending* | [GHSA-j5p6-w4x8-532q](https://github.com/cortezaproject/corteza/security/advisories/GHSA-j5p6-w4x8-532q) | corteza · Go | Unauthenticated overwrite of other users' reminders — `Update` never checks `canAccess` on the stored object |
| **5.4** Mod | *pending* | [GHSA-p5rv-hmh3-wrv8](https://github.com/requarks/wiki/security/advisories/GHSA-p5rv-hmh3-wrv8) | wiki.js · Node | Folder deletion removes pages and *permanently* deletes files without `delete:pages` or `manage:assets` |
| **4.2** Mod | [CVE-2026-107719](https://www.cve.org/CVERecord?id=CVE-2026-107719) | [GHSA-x937-hj6v-793p](https://github.com/nearform/fast-jwt/security/advisories/GHSA-x937-hj6v-793p) | fast-jwt · npm | JWT expiration bypassed through the verifier cache |
| **3.7** Low | [CVE-2026-117499](https://www.cve.org/CVERecord?id=CVE-2026-117499) | [GHSA-2hw7-jxfh-4rm3](https://github.com/fastify/session/security/advisories/GHSA-2hw7-jxfh-4rm3) | @fastify/session · npm | Logout race — a request restored before `destroy()` re-saves the killed session |

<sub>Credited as reporter on each · live list → **[github.com/advisories?query=credit:BlueN0r](https://github.com/advisories?query=credit%3ABlueN0r)**</sub>

---

## What I test

| | |
|:--|:--|
| **Web & API** | authz & access-control · IDOR · multi-tenant isolation · OAuth/OIDC/SSO · session & JWT · SSRF · injection · business logic |
| **Active Directory** | enumeration & attack paths · Kerberoast / AS-REP · ACL & delegation abuse · lateral movement · privesc |
| **Mobile** | Android assessment · Frida instrumentation · SSL-pinning & root-detection bypass · local storage / IPC |
| **Reverse eng. & research** | open-source auditing (npm · Go · Python) · static analysis · PoC dev · coordinated disclosure |

The boring parts are the point. Access-control and authorization bugs look
obvious in the writeup and are invisible in review — the only thing separating
"real" from "embarrassing" is an isolated lab, a clean PoC, and a negative
control (a `403` sitting next to my `204` is the whole argument).

---

## Certifications

<a href="https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist">
  <img src="https://static.hackthebox.com/academy/badges/htb-certified-penetration-testing-specialist.png" alt="HTB CPTS" width="132">
</a>
&nbsp;&nbsp;
<a href="https://academy.hackthebox.com/preview/certifications/htb-certified-web-exploitation-specialist">
  <img src="https://static.hackthebox.com/academy/badges/ae46a491c837f0765dc1972f7d61e9ca/logo.png" alt="HTB CWES" width="132">
</a>

**CPTS** — full-scope internal/external pentest, AD attack chains, pivoting, privilege escalation, professional reporting
**CWES** — web exploitation, authn/authz bypass, injection classes, business-logic flaws

---

## Tooling

```
web / api     Burp Suite · ffuf · Postman · mitmproxy · custom Python
active dir    netexec · Kerberoast/AS-REP tooling · BloodHound · Impacket
mobile        Frida · ADB · Android Studio · jadx
reverse eng   IDA · Ghidra · radare2
network       Wireshark · nmap
platform      Kali · Docker · Windows Server / Active Directory
languages     Python · Go · Bash · PowerShell
```

---

## Writing

Write-ups, research notes and the long versions of the advisories above live on **[bluen0r.com](https://bluen0r.com)**.

<sub>`bluen0r@ops:~$` — find it · prove it · get it fixed</sub>
