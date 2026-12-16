# Hi, I'm proxy789

Network engineer trainee focused on defensive security: spotting attacks on the wire, hardening the systems behind them, and fixing security bugs in the open-source projects I use.

I write beginner-friendly guides on network and host defence, build small zero-dependency security tools, and send fixes upstream.

## What I work on

- **Network defence:** Nmap, Wireshark, Suricata and Zeek, WireGuard, encrypted DNS
- **Detection and incident response:** Windows event logs, web attacks, web shells, DoS, data exfiltration
- **Application security:** CSRF, SSRF, path traversal, TLS verification, secret redaction
- **AI agent security:** keeping secrets out of what coding agents see

## Tools I built

- [hushout](https://github.com/Slayerp1/hushout): redacts secrets from AI coding-agent tool output before the model sees them
- [csrfshield](https://github.com/Slayerp1/csrfshield): zero-dependency signed double-submit CSRF protection for Node.js and Web Fetch runtimes
- [python-appsec-starter](https://github.com/Slayerp1/python-appsec-starter): zero-dependency Python AppSec starter and security middleware kit
- [cage-mcp-server](https://github.com/Slayerp1/cage-mcp-server): offline AppSec firewall MCP server

## Merged security fixes

- [Kirby #9119](https://github.com/getkirby/kirby/pull/9119): treat array CSRF tokens as invalid instead of throwing
- [SoftHSMv2 #956](https://github.com/softhsm/SoftHSMv2/pull/956): validate ML-DSA and ML-KEM seed lengths on deserialisation
- [EMBA #2263](https://github.com/e-m-b-a/emba/pull/2263): keep missing-area recovery inside the emulation root
- [Qlawkus #1016](https://github.com/omatheusmesmo/Qlawkus/pull/1016): turn remote Markdown images into plain links before delivery
- [azure-iam-zero-trust-lab #26](https://github.com/Saivignesh-1177/azure-iam-zero-trust-lab/pull/26): close the DNS-rebinding gap in the SSRF guard
- [sitemd #93](https://github.com/luiscortesdev/sitemd/pull/93): block path traversal and listen on 127.0.0.1 by default
- [autoMate #177](https://github.com/yuruotong1/autoMate/pull/177): keep script reads inside the scripts directory
- [hookii-neomow-ha #14](https://github.com/torvalstrom/hookii-neomow-ha/pull/14): verify TLS certificates on HTTPS requests
- [Machine-Learning-mmo #1726](https://github.com/killerboyyy777/Machine-Learning-mmo/pull/1726): refuse framing of the dashboard (clickjacking)
- [enterprise-crm #68](https://github.com/oscarbol09/enterprise-crm/pull/68): redact nested values and credentials inside log strings

[All my merged pull requests](https://github.com/search?q=author%3ASlayerp1+is%3Apr+is%3Amerged&type=pullrequests)

## Guides

**Network:** [Nmap cheat sheet](https://github.com/Slayerp1/Nmap-cheat-sheet) · [Wireshark color filters](https://github.com/Slayerp1/Wireshark-color-filters) · [Suricata and Zeek IDS](https://github.com/Slayerp1/Suricata-Zeek-IDS-Guide) · [WireGuard VPN](https://github.com/Slayerp1/WireGuard-VPN-Guide) · [Encrypted DNS with Unbound](https://github.com/Slayerp1/Encrypted-DNS-Unbound-Guide) · [MITM detection](https://github.com/Slayerp1/MITM-Detection-Guide)

**Detection and IR:** [Windows event log IR](https://github.com/Slayerp1/Windows-Event-Log-analysis-for-incident-response-forensics) · [Detecting web attacks](https://github.com/Slayerp1/Detecting-Web-Attacks) · [Web shell detection](https://github.com/Slayerp1/web-shell-detection) · [DoS and DDoS detection](https://github.com/Slayerp1/Detecting-DoS-DDoS-attacks-log-analysis-SIEM-queries-forensics) · [Data exfiltration detection](https://github.com/Slayerp1/Data-Exfiltration-Detection-Guide)

**Hardening:** [Linux server hardening](https://github.com/Slayerp1/Linux-Server-Hardening-Guide) · [Security controls](https://github.com/Slayerp1/Security-Controls-Guide) · [Security gap analysis](https://github.com/Slayerp1/Security-gap-analysis) · [Log encryption with age and GPG](https://github.com/Slayerp1/Log-Encryption-age-GPG-Guide) · [Container honeypots](https://github.com/Slayerp1/Container-Honeypot-Guide)

## Right now

Learning network engineering, writing more detection guides, and looking for open-source projects to help secure.
