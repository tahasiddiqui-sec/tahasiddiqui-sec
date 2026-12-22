# Hi, I'm Taha Siddiqui

Security home labs covering detection engineering and vulnerability remediation: I attack, detect, fix and verify, then document what each control misses.

## Featured projects

### [Active Directory Detection Lab](https://github.com/tahasiddiqui-sec/ad-detection-lab) · Splunk
- 5 scheduled alerts and 5 Sigma rules, mapped to MITRE ATT&CK
- Password spray detection across NTLM and Kerberos using a sliding window
- Honeypot SPN to catch Kerberoasting that an RC4-only rule misses
- Traced a `KDC_ERR_ETYPE_NOSUPP` failure to the `krbtgt` encryption settings, then reverted the lab change after testing

### [Wazuh SIEM Home Lab](https://github.com/tahasiddiqui-sec/wazuh-siem-lab) · Wazuh
- SSH and Windows logon attacks detected on Linux and Windows
- 2 custom rules: success after repeated failures, and cron persistence
- Active Response blocked the attacking IP within about 2 seconds of the alert
- Triaged a suspicious-looking alert and showed it was a false positive

### [Web Application Vulnerability Assessment & Remediation Lab](https://github.com/tahasiddiqui-sec/web-application-security-assessment) · DVWA
- SQL injection, stored XSS, command injection, CSRF and file upload: validated by hand, fixed and retested
- 2 High and 3 Medium findings by demonstrated impact (CVSS 3.1)
- Fixes in PHP code and Apache configuration, with before-and-after diffs
- Reported what was not shown: cross-site CSRF was blocked by a `SameSite=Strict` cookie

## Skills used in these labs

| Area | Tools |
|---|---|
| SIEM | Splunk (SPL), Wazuh |
| Telemetry | Windows Event Logs, Sysmon, journald, file integrity monitoring |
| Detection | Sigma, custom Wazuh rules, MITRE ATT&CK |
| Web security | Burp Suite, OWASP ZAP, Nmap, OWASP Top 10, CVSS 3.1 |
| Lab and attack | Active Directory, Windows Server 2025, Kali Linux, Impacket, Hydra |

## How I work
Every finding and detection is backed by screenshots, and each project states its limitations.
