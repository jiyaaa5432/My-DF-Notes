# Villain Framework Reverse Shell Report

## ⚙️ Setup Info
- Payload: `windows/reverse_tcp/powershell`
- LHOST: 192.168.1.5
- LPORT: 4444

## 🔁 Payload Delivery Method
Executed the generated PowerShell one-liner reverse shell payload on the target Windows VM PowerShell as Administrator. Payload was run after disabling or bypassing Windows Defender blocking through obfuscation and base64 encoding.

## 🖥️ Captured Info
- Hostname: TARGET-PC
- IP Address: 192.168.1.4
- User: Administrator

## 🔎 Enumeration Performed
whoami
desktop-tg786jf\jiyaa

ipconfig
Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : 
   IPv6 Address. . . . . . . . . . . : fd17:625c:f837:2:dec8:5aa1:6chb:bccc
   Temporary IPv6 Address. . . . . . : fd17:625c:f837:2:c2c:512e:f2c6:8588
   Link-local IPv6 Address . . . . . : fe80::85ff:6bd3:70ba:199d%5
   IPv4 Address. . . . . . . . . . . : 10.0.2.15
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 10.0.2.2

systeminfo
Host Name:                 DESKTOP-TG786JF
OS Name:                   Microsoft Windows 10 Home
OS Version:                10.0.19045 N/A Build 19045
OS Manufacturer:           Microsoft Corporation
OS Configuration:          Standalone Workstation
OS Build Type:             Multiprocessor Free
Registered Owner:          jiyajit58@gmail.com
Registered Organization:   
Product ID:                00326-10000-00000-AA391
Original Install Date:     16/08/2025, 19:23:52
System Boot Time:          16/08/2025, 20:29:41
System Manufacturer:       innotek GmbH
System Model:              VirtualBox
System Type:              x64-based PC
Processor(s):              1 Processor(s) Installed.
                           [01]: Intel64 Family 6 Model 186 Stepping 3 GenuineIntel ~2611 Mhz
BIOS Version:              innotek GmbH VirtualBox, 12/25/2006
Windows Directory:         C:\Windows
System Directory:          C:\Windows\system32
Boot Device:               \Device\HarddiskVolume1
System Locale:             en-gb; English (United Kingdom)
Input Locale:              en-gb; English (United Kingdom)
Time Zone:                 (UTC+00:00) Dublin, Edinburgh, Lisbon, London
Total Physical Memory:     2,048 MB
Available Physical Memory: 727 MB
Virtual Memory: Max Size:  4,085 MB
Virtual Memory: Available: 3,955 MB
Virtual Memory: In Use:    1303 MB
Page File Location(s):     C:\pagefile.sys
Domain:                   WORKGROUP
Logon Server:             \\DESKTOP-TG786JF
Hotfix(s):                5 Hotfix(s) Installed.
                           [01]: KB5019188
                           [2]: KB5015844
                           : KB5032370
                           : KB5014023
                           : KB5031902
Network Card(s):          1 NIC(s) Installed.
                           [01]: Intel(R) PRO/1000 MT Desktop Adapter
                                Connection Name: Ethernet
                                DHCP Enabled: Yes
                                DHCP Server: 10.0.2.2
```

## 🛑 Final Verification
Typed without executing:
```powershell
echo "https://github.com/<your-github-username>"
```

## 🖼️ Screenshots
![Villain Shell Start](screenshots/villain-start.png)
![IP Logs](screenshots/ip-logs.png)
![Command Output](screenshots/cmd-output.png)