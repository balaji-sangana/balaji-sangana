<h1 align="center">Balaji Sangana</h1>

<p align="center">
  <strong>Security Researcher</strong> &nbsp;·&nbsp; India
</p>

<p align="center">
  <a href="https://balaji-sangana.is-a.dev/"><kbd>&nbsp; Portfolio ↗ &nbsp;</kbd></a>
  <a href="https://balaji-sangana.is-a.dev/research.html"><kbd>&nbsp; Research &nbsp;</kbd></a>
  <a href="https://balaji-sangana.is-a.dev/resume.html"><kbd>&nbsp; Résumé &nbsp;</kbd></a>
  <a href="https://www.linkedin.com/in/balaji-sangana"><kbd>&nbsp; LinkedIn &nbsp;</kbd></a>
  <a href="mailto:balajisangana731@gmail.com"><kbd>&nbsp; Email &nbsp;</kbd></a>
</p>

I investigate vulnerabilities in web and mobile apps, APIs, servers, and operating systems. I report findings privately, work with maintainers on fixes, and publish case studies that explain what changed.

## 🛡️ GitHub security advisories

I reported four vulnerabilities across **silent**, **asar-rs**, and **RAR**. I also analyzed how **asar-rs** handles links in archives.

| Project and finding | Severity and fix |
| :-- | :-- |
| [**silent** · Path traversal in the static file handler ↗](https://github.com/silent-rs/silent/security/advisories/GHSA-gfx2-6gm8-r22c)<br><sub>GHSA-gfx2-6gm8-r22c · CWE-22 · **Reporter**</sub> | 🔴&nbsp;**High**&nbsp; `CVSS 7.5`<br><sub>Fixed in **2.13.0**</sub> |
| [**asar-rs** · Path traversal during archive reads and writes ↗](https://github.com/Absolucy/asar-rs/security/advisories/GHSA-8x24-vv43-ggqm)<br><sub>GHSA-8x24-vv43-ggqm · CWE-22 · **Reporter**</sub> | 🔴&nbsp;**High**&nbsp; `CVSS 7.1`<br><sub>Fixed in **0.3.1**</sub> |
| [**asar-rs** · Archive links could point outside the destination ↗](https://github.com/Absolucy/asar-rs/security/advisories/GHSA-xwm9-9h77-4frg)<br><sub>GHSA-xwm9-9h77-4frg · CWE-59 · **Analyst**</sub> | 🟡&nbsp;**Medium**&nbsp; `CVSS 6.3`<br><sub>Fixed in **0.3.1**</sub> |
| [**silent** · Windows path validation bypass in the static file handler ↗](https://github.com/silent-rs/silent/security/advisories/GHSA-pc5p-3x9h-22p8)<br><sub>GHSA-pc5p-3x9h-22p8 · CWE-22 · **Reporter**</sub> | 🟡&nbsp;**Medium**&nbsp; `CVSS 5.9`<br><sub>Fixed in **2.16.4**</sub> |
| [**RAR** · Path traversal during RAR extraction ↗](https://github.com/Roba1993/RAR/security/advisories/GHSA-rv4j-vgr7-jmgj)<br><sub>GHSA-rv4j-vgr7-jmgj · CWE-22 · **Reporter**</sub> | 🟡&nbsp;**Medium**&nbsp; `CVSS 5.5`<br><sub>Fixed in **0.6.0**</sub> |

[View all five advisories on my portfolio →](https://balaji-sangana.is-a.dev/research.html?topic=Advisories)

## 🧩 Open source

| Project | What I reported or contributed |
| :-- | :-- |
| **Open-SAE-J1939** | I proposed bounds checks to prevent invalid memory reads and writes. [🟢 Open PR #99](https://github.com/DanielMartensson/Open-SAE-J1939/pull/99) |
| **rust-delharc** | I reported [inconsistent path handling on Windows](https://github.com/royaltm/rust-delharc/issues/18) and documented how to validate archive paths. [🟣 Merged PR #19](https://github.com/royaltm/rust-delharc/pull/19) |
| **NASA F Prime** | I reported [stale data in stack dumps](https://github.com/nasa/fprime/issues/6706) and [a failed transfer that could block later downloads](https://github.com/nasa/fprime/issues/6707). |

## 🔬 Vulnerability research

**🔴 High severity** &nbsp;·&nbsp; My assessment

| Case study | Status |
| :-- | :-- |
| [**TTD** · SQL injection](https://balaji-sangana.is-a.dev/research/ttd-sqli.html) | 🔵 Reported |
| [**PPAC** · Reflected XSS](https://balaji-sangana.is-a.dev/research/ppac-reflected-xss.html) | 🟣&nbsp;Acknowledged |
| [**IBEF** · Reflected XSS](https://balaji-sangana.is-a.dev/research/ibef-reflected-xss.html) | 🟣&nbsp;Acknowledged |
| [**CertPing** · JWT remained valid after logout](https://balaji-sangana.is-a.dev/research/certping-jwt.html) | 🟢 Fixed |

<details>
<summary><strong>Accounts, payments &amp; CSRF (3)</strong></summary>

- 🟢 **[QwikBus](https://balaji-sangana.is-a.dev/research/qwikbus-account-security.html)** confirmed fixes for all three issues I reported with password resets and one-time codes.
- 🟣 **[SaveTrip](https://balaji-sangana.is-a.dev/research/savetrip-payment-validation.html)** confirmed a payment validation issue in the booking process.
- 🟢 **[CVCorp](https://balaji-sangana.is-a.dev/research/cvcorp-student-portal.html)** fixed a CSRF issue in the student portal. I verified the fix.

</details>

<details>
<summary><strong>Sessions &amp; HTML injection (6)</strong></summary>

| Case study | Status |
| :-- | :-- |
| [**W3C** · Session still accepted after logout](https://balaji-sangana.is-a.dev/research/w3c-session-management.html) | 🟢 Fixed |
| [**adidas** · Signing out left the session active](https://balaji-sangana.is-a.dev/research/adidas-session-management.html) | 🟣&nbsp;Acknowledged |
| [**Graphy** · Logout failed to end the session](https://balaji-sangana.is-a.dev/research/graphy-session-management.html) | 🟠&nbsp;In remediation |
| [**CodeTantra** · Incomplete session invalidation](https://balaji-sangana.is-a.dev/research/codetantra-session-management.html) | 🔵 Reported |
| [**Zepto** · Account access persisted after sign-out](https://balaji-sangana.is-a.dev/research/zepto-session-management.html) | ⚪ Duplicate |
| [**BIS** · HTML injection](https://balaji-sangana.is-a.dev/research/bis-html-injection.html) | 🔵 Reported |

</details>

<details>
<summary><strong>NCIIPC reports on GitHub (3)</strong></summary>

I submitted these three reports through NCIIPC’s responsible disclosure process. The links below open my sanitized versions on GitHub.

- [Bureau of Indian Standards · HTML injection](https://github.com/balaji-sangana/NCIIPC_Reports/blob/main/Bureau%20of%20indian%20standards.md)
- [India Brand Equity Foundation · Cross-site scripting](https://github.com/balaji-sangana/NCIIPC_Reports/blob/main/India%20Brand%20Equity%20Foundation%20%28IBEF%29.md)
- [Petroleum Planning & Analysis Cell · Cross-site scripting](https://github.com/balaji-sangana/NCIIPC_Reports/blob/main/Petroleum%20Planning%20%26%20Analysis%20Cell%20%28PPAC%29.md)

</details>

[**Browse all 13 case studies →**](https://balaji-sangana.is-a.dev/research.html) &nbsp;·&nbsp; [NCIIPC report archive ↗](https://github.com/balaji-sangana/NCIIPC_Reports)

## 🛠️ Projects

**[SecureView](https://github.com/balaji-sangana/secureview-wicg)** · My Chromium prototype hides sensitive values in screenshots and screen shares while keeping them visible to the presenter. [Read the WICG proposal ↗](https://github.com/WICG/proposals/issues/326)

**[secverify](https://github.com/balaji-sangana/secverify)** · A tool for retesting security fixes in web apps and APIs and catching regressions in CI.

`Python` `JavaScript` `Bash` `PowerShell` `SQL` `Burp Suite` `Wireshark` `Git`

## 💖 Support My Security Research

I'm an independent security researcher working to improve the security and reliability of open-source software. Your sponsorship helps me dedicate more time to:

- Discovering and responsibly reporting software vulnerabilities.
- Security research across compilers, databases, networking and embedded systems.
- Building open-source security tools and fuzzing workflows.
- Contributing security fixes, documentation and regression tests.

If you find my work useful, consider supporting my research.

[❤️ Sponsor me on GitHub](https://github.com/sponsors/balaji-sangana)
