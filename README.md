# Hi, I'm Taha Siddiqui

I build attack-and-detect home labs: run the attack, find it in the logs, write the detection, test it, and record what it misses.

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

## Skills used in these labs

| Area | Tools |
|---|---|
| SIEM | Splunk (SPL), Wazuh |
| Telemetry | Windows Event Logs, Sysmon, journald, file integrity monitoring |
| Detection | Sigma, custom Wazuh rules, MITRE ATT&CK |
| Lab and attack | Active Directory, Windows Server 2025, Kali Linux, Impacket, Hydra |

## How I work
Every detection is backed by screenshots, and each project states its limitations.
