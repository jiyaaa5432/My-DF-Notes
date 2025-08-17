# VirusTotal Analysis Report

## 📁 File Info
- Filename: malware_sample.zip
- File inside: ae2a513b61febc225d5e374ab22dba754a3d38e49b7bbd442fe3f9bab16b8fb1.exe
- Hashes:
  - MD5: 548ca0ad45bfe4628a64ae4c77aaa67b
  - SHA1: 7a39d22de41cdd04b2cd8bc08444af731e96ec56
  - SHA256: f630d61a35d98b69b7d9e22200030dcf4752932860872142dfac8acda031bdc7

## 🧪 Detection
| Engine | Detection |
|--------|-----------|
| Sigma Rule 1 | Suspicious DNS Query for IP Lookup Service APIs |
| Sigma Rule 2 | Telegram Bot API Request |
| (EXE inside ZIP) Multiple Vendors | Win32 EXE - Malicious (55/72 detections) |

## 📡 Network Indicators
- Domains:  - api.telegram.org
            - checkip.dyndns.org
            - mail.gaziotomasyon.com.tr
            - reallyfreegeoip.org
- IPs: (Not explicitly listed, domains resolve dynamically)

## 📊 Behavioral Summary
- Password-protected ZIP (AES encrypted) containing malicious EXE.
- Matches Sigma rules for:
  - DNS queries to IP lookup APIs.
  - DNS queries to Telegram Bot API.
- Dropped multiple files, including:
  - `LBpiy.exe` (55/72 detections)
  - PowerShell script modules (`__PSScriptPolicyTest_dr4damp4.zne.psm1`).
- Likely performs IP geolocation and communicates via Telegram.

## 🗣️ Community Insight
- Votes: Not specified in scan output.
- User comments: Not available in shared data.

## 🔐 Public Link
- [VirusTotal Public Scan Link](https://www.virustotal.com/gui/file/f630d61a35d98b69b7d9e22200030dcf4752932860872142dfac8acda031bdc7)

## 🖼️ Screenshots
![Scan Result](screenshots/vt-scan-result.png)
![File Details](screenshots/vt-file-details.png)