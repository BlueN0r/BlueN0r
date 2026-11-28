<!--
  BlueN0r — github.com/BlueN0r
  Offensive security researcher · Busan, KR · bluen0r.com
  Hand-kept. If a number below is stale, it's because a maintainer shipped a fix faster than I edited this file.
-->

### `BlueN0r`

Penetration tester out of **Busan, Korea**. By day I test real services; the rest of
the time I read other people's source code until something makes me stop and go
*"...wait, should that be allowed?"*

Everything below started as one of those moments — then a throwaway lab, a minimal
proof, and a quiet report to the maintainer. I'd rather ship one bug that's real and
fixed than ten that are loud and wrong.

&nbsp;&nbsp;&nbsp;↳ write-ups and the long versions live at **[bluen0r.com](https://bluen0r.com)**

---

### Coordinated disclosure ledger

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

### How I actually work

Not a methodology poster — just the rules I don't break, because they're the ones that keep a finding honest:

- **No one's live instance. Ever.** Every bug is reproduced in an isolated, loopback-only lab built from the official, **digest-pinned** release — the same bytes a user runs.
- **It isn't real until it's 3-for-3** — with negative controls that prove the *intended* path is denied (a `403` next to my `204` is the whole argument).
- **Prior art before PoC.** Re-discovering a known bug wastes a maintainer's afternoon; I search OSV/GHSA/NVD and the issue tracker first.
- **Private first.** GHSA report → fix with the maintainer → public only once there's a patch. I don't name-drop unfixed bugs.

The boring parts are the point. Access-control and authorization bugs look obvious in
the writeup and are invisible in review — the only thing separating "real" from
"embarrassing" is the lab and the controls.

---

### What I test

```
web / api     authz & access-control · IDOR · multi-tenant isolation · OAuth/OIDC/SSO · SSRF · injection · business logic
active dir    enumeration & attack paths · Kerberoast / AS-REP · ACL & delegation abuse · lateral movement · privesc
mobile        android assessment · Frida instrumentation · pinning & root-detection bypass · local storage / IPC
re & research open-source auditing (npm · Go · Python) · static analysis · PoC dev · coordinated disclosure
```

**Tools I reach for first** — Burp Suite · ffuf · custom Python · IDA · Ghidra · radare2 · Frida · Wireshark · nmap · mitmproxy · netexec · Kali · Docker

---

### Certifications

<a href="https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist">
  <img src="https://static.hackthebox.com/academy/badges/htb-certified-penetration-testing-specialist.png" alt="HTB CPTS" width="128">
</a>
&nbsp;&nbsp;
<a href="https://academy.hackthebox.com/preview/certifications/htb-certified-web-exploitation-specialist">
  <img src="https://static.hackthebox.com/academy/badges/ae46a491c837f0765dc1972f7d61e9ca/logo.png" alt="HTB CWES" width="128">
</a>

**CPTS** — full-scope internal/external pentest, AD attack chains, pivoting, reporting ·
**CWES** — web exploitation, authn/authz bypass, injection, business-logic flaws

---

<sub>`bluen0r@ops:~$` — find it · prove it · get it fixed · [bluen0r.com](https://bluen0r.com)</sub>
