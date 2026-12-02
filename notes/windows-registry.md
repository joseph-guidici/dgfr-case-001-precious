# Case 001: Precious.E01, Windows Registry Notes

Registry artifacts recovered from Precious.E01. All timestamps are UTC unless noted. The system's configured time zone is Mountain Standard Time (UTC-07:00).

| Field | Value |
|---|---|
| Examiner | Joseph Guidici |
| Tool | Registry Viewer `version 2.3.1.14` |

## Hive Locations

| Hive | Path on image | MD5 |
|---|---|---|
| SAM | `C:\WINDOWS\system32\config\SAM` | `3f6c3c0ce0a27bf07e33fec310b30123` |
| SYSTEM | `C:\WINDOWS\system32\config\SYSTEM` | `b86d33b5e4d4c2d0a2ba14056018dae0` |
| SOFTWARE | `C:\WINDOWS\system32\config\SOFTWARE` | `abcc867e3f3ab6c7f9c2de0a13e4aa06` |
| SECURITY | `C:\WINDOWS\system32\config\SECURITY` | `81a9921d10621896bba704d9104d8984` |
| NTUSER.DAT (Frodo) | `C:\Documents and Settings\?\NTUSER.DAT` | `08b28b7f81d1d69e221b0f4b00e40c87` |
| NTUSER.DAT (Bilbo) | `C:\Documents and Settings\?\NTUSER.DAT` | `b751a7df9f79048204eb9fe5cb9d45e9` |
| NTUSER.DAT (Sam) | `C:\Documents and Settings\?\NTUSER.DAT` | `1f74f3385c8d2c4c086f6f19bb44b399` |

<!-- Hash each exported hive so you can show the copy you analyzed matches what was on the image. -->

---

## SAM

**Key:** `SAM\Domains\Account\Users`

| User | RID | SID | Last Logon (UTC) | Logon Count | Recovered Password | Method |
|---|---|---|---|---|---|---|
| Administrator | 500 | `S-1-5-21-1801674531-1177238915-725345543-500` | Never | `0` | No Password | N/A |
| Guest | 501 | `S-1-5-21-1801674531-1177238915-725345543-1005` | Never | `0` | No Password | N/A |
| HelpAssistant | 1000 | `S-1-5-21-1801674531-1177238915-725345543-1000` | Never | `0` | No Password | N/A |
| SUPPORT_388945a0 | 1002 | `S-1-5-21-1801674531-1177238915-725345543-1002` | Never | `0` | No Password | N/A |
| Frodo Baggins | 1004 | `S-1-5-21-1801674531-1177238915-725345543-1004` | 2005-01-02 15:48:41 | `77` | `oneimagetorulethemall` | `FTK Password Recovery Tookkit` |
| Bilbo Baggins | 1005 | `S-1-5-21-1801674531-1177238915-725345543-1005` | 2006-01-03 20:55:25 | `5` | `wizard` | `FTK Password Recovery Tookkit` |
| Pipin | 1006 | `S-1-5-21-1801674531-1177238915-725345543-1006` | Never | `0` | No Password | N/A |
| Sam | 1007 | `S-1-5-21-1801674531-1177238915-725345543-1007` | 2005-01-03 20:27:47 | `2` | No Password | N/A |

<!-- SAM stores password hashes, not encrypted passwords. Record how each was cracked (PRTK, dictionary, rainbow table). -->
<!-- Also check: password hints, "last password change", and "last failed logon" for each user. -->

---

## SYSTEM

| Field | Value | Key |
|---|---|---|
| Current control set | `1` | `Select\Current` |
| Computer name | `FRODO1` | `ControlSet001\Control\ComputerName\ComputerName` |
| Time zone | `Mountain Standard Time` | `ControlSet001\Control\TimeZoneInformation` |
| Last shutdown | `12/31/2004 21:52:35` | `ControlSet001\Control\Windows\ShutdownTime` |

<!-- Use the control set listed in Select\Current. Note which one you used. -->

### USB Storage Devices

**Key:** `ControlSet00x\Enum\USBSTOR`

| # | Device | Serial Number | Drive Letter | Last Connected |
|---|---|---|---|---|
| 1 | I-Stick2 IntelligentStick USB Device | `233A1041593FC600` | No Drive Letter | `12/17/2004 22:45:20` | 
| 2 | LEXAR ATA FLASH USB Device | `LM2000000002640` | No Drive Letter | Information Not Avaliable |
| 3 | SanDisk Cruzer Mini USB Device | `SNDK4DD9B41B83E01506` | `K` | `01/03/2005 18:43:16` |
| 4 | SanDisk Cruzer Mini USB Device | `SNDKAA78A427E5D06506` | `G` | `01/03/2005 20:23:38` |

<!-- Drive letter: match serials to MountedDevices. First connected: setupapi.log. Last connected: USBSTOR subkey last-write time. -->
<!-- Then check each user's NTUSER.DAT MountPoints2 to see WHICH user had the device mounted. -->

---

## SOFTWARE

| Field | Value | Key |
|---|---|---|
| OS / product name | `Microsoft Windows XP` | `Microsoft\Windows NT\CurrentVersion\ProductName` |
| Current version | `5.1` | `Microsoft\Windows NT\CurrentVersion\CurrentVersion` |
| Service pack | `Service Pack 2` | `Microsoft\Windows NT\CurrentVersion\CSDVersion` |
| Install date | `11/25/2004 18:58:20` | `Microsoft\Windows NT\CurrentVersion\InstallDate` |
| Registered owner | `ADXP` | `Microsoft\Windows NT\CurrentVersion\RegisteredOwner` |
| System root | `D:/WINDOWS` | `Microsoft\Windows NT\CurrentVersion\SystemRoot` |


---

[← Back to Case Report](../README.md)
