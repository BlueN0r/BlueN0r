<!-- BlueN0r · Offensive Security Researcher — theme matched to bluen0r.com (#07090D / #4596F5) -->

<!-- ===================== HERO BANNER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:07090D,60:12294D,100:4596F5&height=210&section=header&text=BlueN0r&fontSize=70&fontColor=E8EDF6&fontAlignY=38&desc=Find%20it.%20Prove%20it.%20Get%20it%20fixed.&descAlignY=60&descSize=18&descColor=96AEC5&animation=fadeIn" alt="BlueN0r banner">
</p>

<p align="center">
  <a href="https://bluen0r.com"><img src="https://img.shields.io/badge/Blog-bluen0r.com-4596F5?style=for-the-badge&logo=rss&logoColor=E8EDF6&labelColor=07090D" alt="Blog"></a>
  <a href="https://github.com/advisories?query=credit%3ABlueN0r"><img src="https://img.shields.io/badge/Security_Advisories-Credited-4596F5?style=for-the-badge&logo=github&logoColor=E8EDF6&labelColor=07090D" alt="Advisories"></a>
  <img src="https://img.shields.io/badge/Based_in-Busan,_Korea-75B4F7?style=for-the-badge&logo=googlemaps&logoColor=E8EDF6&labelColor=07090D" alt="Location">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CPTS-Certified-4596F5?style=flat-square&logo=hackthebox&logoColor=E8EDF6&labelColor=07090D" alt="CPTS">
  <img src="https://img.shields.io/badge/CWES-Certified-4596F5?style=flat-square&logo=hackthebox&logoColor=E8EDF6&labelColor=07090D" alt="CWES">
  <img src="https://img.shields.io/badge/CVE-Credited-4596F5?style=flat-square&logo=cve&logoColor=E8EDF6&labelColor=07090D" alt="CVE">
</p>

---

## About

Penetration tester out of **Busan, Korea**. By day I test real services; the rest
of the time I read other people's source code until something makes me stop and go
*"…wait, should that be allowed?"*

Everything below started as one of those moments — then a throwaway lab, a minimal
PoC, and a quiet report to the maintainer. I'd rather ship one bug that's real and
fixed than ten that are loud and wrong. Write-ups and the long versions live at
**[bluen0r.com](https://bluen0r.com)**.

---

## 🎯 What I Do

<table>
<tr>
<td width="50%" valign="top">

### 🌐 Web & API Security
- Authn / authz & access-control testing (IDOR, privesc, multi-tenant isolation)
- OAuth 2.0 / OIDC / SSO flows, session & JWT handling
- Injection, SSRF, XSS, deserialization, business-logic flaws
- Manual testing with Burp Suite + custom Python tooling

</td>
<td width="50%" valign="top">

### 🏢 Active Directory & Infrastructure
- AD enumeration & attack paths (Kerberoasting, AS-REP roasting, ACL abuse, delegation)
- Lateral movement, pivoting & privesc on Windows Server
- Network traffic analysis with Wireshark
- Kali Linux–based offensive workflow

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📱 Mobile Security
- Android app assessment via ADB
- Runtime instrumentation & hooking with Frida
- SSL pinning / root detection bypass
- Local storage & IPC review

</td>
<td width="50%" valign="top">

### 🔬 Reverse Engineering & Research
- Static analysis with IDA & Ghidra
- Open-source library auditing (npm, Go, Python)
- PoC development & coordinated disclosure via GHSA / CVE

</td>
</tr>
</table>

---

## 🛡️ Security Advisories

<div align="center">

| CVE | Advisory | Package | Severity | Summary |
|---|---|---|---|---|
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-j8cx-q7xw-8r7f](https://github.com/cortezaproject/corteza/security/advisories/GHSA-j8cx-q7xw-8r7f) | [corteza/server](https://github.com/cortezaproject/corteza) (Go) ≥ 2022.3.0, < 2026.9.0 | ![High](https://img.shields.io/badge/High-8.7-E24B4A?style=flat-square&labelColor=07090D) | Stored XSS: `xss.RichText` sanitize-then-unescape re-creates live markup that fires in the Calendar block's `innerHTML` sink (CWE-79 / CWE-116) |
| [![CVE-2026-109383](https://img.shields.io/badge/CVE--2026--109383-4596F5?style=flat-square&labelColor=07090D)](https://www.cve.org/CVERecord?id=CVE-2026-109383) | [GHSA-2m5v-pch6-74hx](https://github.com/nodejs/undici/security/advisories/GHSA-2m5v-pch6-74hx) | [undici](https://github.com/nodejs/undici) (npm) < 6.29.1 · < 7.30.1 · < 8.12.2 | ![High](https://img.shields.io/badge/High-7.4-E24B4A?style=flat-square&labelColor=07090D) | TLS certificate validation bypass via dropped `tls` options in `Agent` (CWE-295) |
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-7mf7-wprw-7fjm](https://github.com/requarks/wiki/security/advisories/GHSA-7mf7-wprw-7fjm) | [wiki.js](https://github.com/requarks/wiki) (Node) ≤ 3.0.2 | ![High](https://img.shields.io/badge/High-7.1-E24B4A?style=flat-square&labelColor=07090D) | Folder rename/move/duplicate check only the folder — descendant page rules are ignored, exposing denied content (CWE-863) |
| ![requested](https://img.shields.io/badge/CVE-requested-59636E?style=flat-square&labelColor=07090D) | [GHSA-2ppr-gq66-qp48](https://github.com/netalertx/NetAlertX/security/advisories/GHSA-2ppr-gq66-qp48) | [NetAlertX](https://github.com/netalertx/NetAlertX) (PHP) ≥ 25.4.1, ≤ 26.10.24 | ![Moderate](https://img.shields.io/badge/Moderate-6.8-FB8C00?style=flat-square&labelColor=07090D) | CSRF in `query_json.php` plants a workflow that wipes the entire device inventory on the next scan (CWE-352) |
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-wxj5-g3qp-g732](https://github.com/gtsteffaniak/filebrowser/security/advisories/GHSA-wxj5-g3qp-g732) | [filebrowser](https://github.com/gtsteffaniak/filebrowser) (Go) ≤ 2.0.1 · ≤ 2.1.2-beta | ![Moderate](https://img.shields.io/badge/Moderate-6.5-FB8C00?style=flat-square&labelColor=07090D) | Cross-source view-grant confusion: a share's view token reads files in a `view=false`/`download=false` source (CWE-863) |
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-c35w-7284-g638](https://github.com/mickael-kerjean/filestash/security/advisories/GHSA-c35w-7284-g638) | [filestash](https://github.com/mickael-kerjean/filestash) (Go) ≤ 2261029 | ![Moderate](https://img.shields.io/badge/Moderate-6.5-FB8C00?style=flat-square&labelColor=07090D) | Share-permission bypass: ZIP extraction overwrites existing files with edit disabled; search leaks metadata outside the share (CWE-863 / CWE-200) |
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-vjj6-4qjr-qqm7](https://github.com/cortezaproject/corteza/security/advisories/GHSA-vjj6-4qjr-qqm7) | [corteza/server](https://github.com/cortezaproject/corteza) (Go) < 2026.9.0 | ![Moderate](https://img.shields.io/badge/Moderate-6.5-FB8C00?style=flat-square&labelColor=07090D) | Field-level `record.value.read` bypass via case-variant field name in filter/sort → full value extraction (CWE-863 / CWE-178) |
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-j5p6-w4x8-532q](https://github.com/cortezaproject/corteza/security/advisories/GHSA-j5p6-w4x8-532q) | [corteza/server](https://github.com/cortezaproject/corteza) (Go) ≤ 2024.9.10 | ![Moderate](https://img.shields.io/badge/Moderate-6.4-FB8C00?style=flat-square&labelColor=07090D) | Unauthenticated overwrite of other users' reminders — missing `canAccess` on the stored object in `Update` (CWE-863) |
| ![pending](https://img.shields.io/badge/CVE-pending-59636E?style=flat-square&labelColor=07090D) | [GHSA-p5rv-hmh3-wrv8](https://github.com/requarks/wiki/security/advisories/GHSA-p5rv-hmh3-wrv8) | [wiki.js](https://github.com/requarks/wiki) (Node) ≤ 3.0.2 | ![Moderate](https://img.shields.io/badge/Moderate-5.4-FB8C00?style=flat-square&labelColor=07090D) | Folder deletion removes pages and permanently deletes files without `delete:pages` or `manage:assets` (CWE-285) |
| [![CVE-2026-107719](https://img.shields.io/badge/CVE--2026--107719-4596F5?style=flat-square&labelColor=07090D)](https://www.cve.org/CVERecord?id=CVE-2026-107719) | [GHSA-x937-hj6v-793p](https://github.com/nearform/fast-jwt/security/advisories/GHSA-x937-hj6v-793p) | [fast-jwt](https://github.com/nearform/fast-jwt) (npm) ≤ 6.3.3 | ![Moderate](https://img.shields.io/badge/Moderate-4.2-FB8C00?style=flat-square&labelColor=07090D) | JWT expiration bypass via verifier cache (CWE-613) |
| [![CVE-2026-117499](https://img.shields.io/badge/CVE--2026--117499-4596F5?style=flat-square&labelColor=07090D)](https://www.cve.org/CVERecord?id=CVE-2026-117499) | [GHSA-2hw7-jxfh-4rm3](https://github.com/fastify/session/security/advisories/GHSA-2hw7-jxfh-4rm3) | [@fastify/session](https://github.com/fastify/session) (npm) < 11.2.0 | ![Low](https://img.shields.io/badge/Low-3.7-9BC04A?style=flat-square&labelColor=07090D) | Session revocation bypass via logout race condition — a request restored before `destroy()` re-saves the killed session (CWE-362 / CWE-613) |

</div>

<p align="center"><sub>Credited as reporter · <a href="https://github.com/advisories?query=credit%3ABlueN0r">All credited advisories →</a></sub></p>

---

## 🧰 Arsenal

<table>
<tr>
<td valign="middle" width="210"><sub><b>🌐 WEB / API</b></sub></td>
<td>
<img src="https://img.shields.io/badge/Burp_Suite-E8EDF6?style=flat-square&logo=burpsuite&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Burp Suite">
<img src="https://img.shields.io/badge/ffuf-E8EDF6?style=flat-square&logo=go&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="ffuf">
<img src="https://img.shields.io/badge/Postman-E8EDF6?style=flat-square&logo=postman&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Postman">
</td>
</tr>
<tr>
<td valign="middle"><sub><b>🔬 REVERSE ENGINEERING</b></sub></td>
<td>
<img src="https://img.shields.io/badge/IDA_Pro-E8EDF6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTkgMnYySDdhMiAyIDAgMCAwLTIgMnYySDN2MmgydjRIM3YyaDJ2MmEyIDIgMCAwIDAgMiAyaDJ2Mmgydi0yaDR2Mmgydi0yaDJhMiAyIDAgMCAwIDItMnYtMmgydi0yaC0ydi00aDJWOGgtMlY2YTIgMiAwIDAgMC0yLTJoLTJWMmgtMnYyaC00VjJ6Ii8%2BPHJlY3QgeD0iOSIgeT0iOSIgd2lkdGg9IjYiIGhlaWdodD0iNiIgZmlsbD0iIzA3MDkwZCIvPjwvc3ZnPg%3D%3D&labelColor=0E1018&color=0E1018" alt="IDA Pro">
<img src="https://img.shields.io/badge/Ghidra-E8EDF6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTE1LjUgMTRoLS43OWwtLjI4LS4yN2E2LjUgNi41IDAgMSAwLS43LjdsLjI3LjI4di43OWw1IDQuOTlMMjAuNDkgMTlsLTQuOTktNXptLTYgMEE0LjUgNC41IDAgMSAxIDE0IDkuNSA0LjUgNC41IDAgMCAxIDkuNSAxNHoiLz48L3N2Zz4%3D&labelColor=0E1018&color=0E1018" alt="Ghidra">
<img src="https://img.shields.io/badge/radare2-E8EDF6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEyIDJMMiA3djEwbDEwIDUgMTAtNVY3TDEyIDJ6bTAgMi4zTDE5IDh2LjFsLTcgMy41TDUgOC4xVjhsNy0zLjd6TTQgOS44bDcgMy41djYuNGwtNy0zLjVWOS44em0xNiAwdjYuNGwtNyAzLjV2LTYuNGw3LTMuNXoiLz48L3N2Zz4%3D&labelColor=0E1018&color=0E1018" alt="radare2">
</td>
</tr>
<tr>
<td valign="middle"><sub><b>📱 MOBILE</b></sub></td>
<td>
<img src="https://img.shields.io/badge/Frida-E8EDF6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyOC4xIDM5Ij48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTksN3Y5LjhsMTksMHY3LjRsLTE5LDBWMzlIMFYwaDI4LjFsLTAuMSw3SDl6Ii8+PC9zdmc+Cg%3D%3D&labelColor=0E1018&color=0E1018" alt="Frida">
<img src="https://img.shields.io/badge/ADB-E8EDF6?style=flat-square&logo=android&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="ADB">
<img src="https://img.shields.io/badge/jadx-E8EDF6?style=flat-square&logo=android&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="jadx">
</td>
</tr>
<tr>
<td valign="middle"><sub><b>📡 NETWORK</b></sub></td>
<td>
<img src="https://img.shields.io/badge/Wireshark-E8EDF6?style=flat-square&logo=wireshark&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Wireshark">
<img src="https://img.shields.io/badge/Nmap-E8EDF6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTEyIDJhMTAgMTAgMCAxIDAgMTAgMTBoLTJhOCA4IDAgMSAxLTgtOFYyeiIvPjxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik0xMiA2YTYgNiAwIDEgMCA2IDZoLTJhNCA0IDAgMSAxLTQtNFY2eiIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEuOCIgZmlsbD0iI2ZmZiIvPjwvc3ZnPg%3D%3D&labelColor=0E1018&color=0E1018" alt="Nmap">
<img src="https://img.shields.io/badge/netexec-E8EDF6?style=flat-square&logo=python&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="netexec">
</td>
</tr>
<tr>
<td valign="middle"><sub><b>🏢 PLATFORMS & INFRA</b></sub></td>
<td>
<img src="https://img.shields.io/badge/Kali_Linux-E8EDF6?style=flat-square&logo=kalilinux&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Kali Linux">
<img src="https://img.shields.io/badge/Active_Directory-E8EDF6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxZW0iIGhlaWdodD0iMWVtIiB2aWV3Qm94PSIwIDAgMjQgMjQiPjxwYXRoIGZpbGw9IndoaXRlIiBkPSJNOSAydjZoMnYzSDVjLTEuMTEgMC0yIC44OS0yIDJ2M0gxdjZoNnYtNkg1di0zaDZ2M0g5djZoNnYtNmgtMnYtM2g2djNoLTJ2Nmg2di02aC0ydi0zYzAtMS4xMS0uODktMi0yLTJoLTZWOGgyVjJ6Ii8+PC9zdmc+&labelColor=0E1018&color=0E1018" alt="Active Directory">
<img src="https://img.shields.io/badge/Docker-E8EDF6?style=flat-square&logo=docker&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Docker">
</td>
</tr>
<tr>
<td valign="middle"><sub><b>⌨️ LANGUAGES</b></sub></td>
<td>
<img src="https://img.shields.io/badge/Python-E8EDF6?style=flat-square&logo=python&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Python">
<img src="https://img.shields.io/badge/Go-E8EDF6?style=flat-square&logo=go&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Go">
<img src="https://img.shields.io/badge/Bash-E8EDF6?style=flat-square&logo=gnubash&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="Bash">
<img src="https://img.shields.io/badge/PowerShell-E8EDF6?style=flat-square&logo=powershell&logoColor=E8EDF6&labelColor=0E1018&color=0E1018" alt="PowerShell">
</td>
</tr>
</table>

---

## 🎓 Certifications

<p align="center">
  <a href="https://academy.hackthebox.com/preview/certifications/htb-certified-penetration-testing-specialist">
    <img src="https://static.hackthebox.com/academy/badges/htb-certified-penetration-testing-specialist.png" alt="HTB CPTS" width="150">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://academy.hackthebox.com/preview/certifications/htb-certified-web-exploitation-specialist">
    <img src="https://static.hackthebox.com/academy/badges/ae46a491c837f0765dc1972f7d61e9ca/logo.png" alt="HTB CWES" width="150">
  </a>
</p>

| Certification | Issuer | Scope |
|---|---|---|
| **CPTS** — Certified Penetration Testing Specialist | Hack The Box | Full-scope internal/external pentest, Active Directory attack chains, pivoting, privilege escalation, professional reporting |
| **CWES** — Certified Web Exploitation Specialist | Hack The Box | Web application exploitation, authn/authz bypass, injection classes, business-logic flaws, bug bounty–style reporting |

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4596F5,100:07090D&height=120&section=footer&text=bluen0r%40ops%3A~%24&fontSize=18&fontColor=E8EDF6&fontAlignY=68&desc=Find%20it%20·%20prove%20it%20·%20get%20it%20fixed%20·%20bluen0r.com&descAlignY=92&descColor=96AEC5&descSize=13" alt="footer">
</p>
