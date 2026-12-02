# Case 001: Precious.E01

> Academic exercise. Disk image provided by Commonwealth University (Bloomsburg) Digital Forensics coursework. Scenario is fictional and themed on *The Lord of the Rings*. No real persons or data involved.

| Field | Value |
|---|---|
| Case number | 001 |
| Examiner | Joseph Guidici |
| Date(s) of examination | `08-24-2026` to `12-11-2026` |
| Evidence item | Precious.E01 |
| Status | In Progress |

---

## 1. Case Summary

<!-- 3 to 5 sentences. A non-technical reader (a judge, a prosecutor) should understand this paragraph alone. -->
<!-- Q: What was the scenario? Who is the subject? What were you asked to find out? What did you conclude? -->



## 2. Scope and Objectives

<!-- Q: What exact questions were you asked to answer? List them. Your findings section should answer each one. -->

Examination questions (adapted from published university FTK labs that use Precious.E01):

**Image and file system**
1. What file system is used in Precious.E01?
2. What is the image's sector count, and do the MD5 and SHA-1 hashes verify?

**User attribution**
3. What is Frodo Baggins' SID? Filter by that SID: how many files belong to him?
4. What other user accounts are on the system?

**File analysis**
5. How many files have a bad extension (signature doesn't match the extension), excluding graphics files?
6. What was the original filename of renamed files such as Dd2.JPG?
7. How many deleted graphics files are there?
8. What did data carving recover from unallocated space?

**Passwords and encryption**
9. Which files are encrypted or password protected?
10. What passwords can be recovered, including from the registry? What method recovered each one?

**Communications and documents**
11. What email messages are on the image, and who are the parties?
12. Which Word documents or images are relevant to the case, and what do they show?

## 3. Evidence Intake

| Item | Description | Format | Size | MD5 |
|---|---|---|---|---|
| 1 | Precious.E01 | EnCase (E01) | `128,450,048 bytes  (122.5 MB)` | `8D92038AE3E1B8983256D840455BE30B` |

<!-- Q: Where did the image come from (instructor download, lab share)? -->
<!-- Q: What do the E01 header fields say? (examiner, case number, notes, acquisition date, acquisition tool) -->
<!-- Q: What was the source media? (USB, HDD, size, file system) -->

**Acquisition details (from E01 metadata):**
- Acquired by: `AccessData Training and Demo Image Not for Distribution`
- Acquisition date: `01/11/2006 14:42:10.53 UTC`
- Acquisition OS: `Windows XP`

## 4. Integrity Verification

<!-- Q: Did you verify the image hash BEFORE analysis? What tool? Did the computed hash match the stored hash? -->
<!-- Q: Did you re-verify AFTER analysis to show nothing changed? -->

| Check | Result | Timestamp |
|---|---|---|
| Pre-analysis verify | `Match` | `08/25/2026 14:15` |
| Post-analysis verify | `?` | `?` |


## 5. Findings

<!-- One subsection per objective group. Each finding: what, where (full path), when (timestamps), why it matters. -->
<!-- Timestamps are reported in UTC. The system was configured for Mountain Standard Time (see 5.3). -->

### 5.1 Image and File System (Objectives 1 and 2)

| Field | Value |
|---|---|
| Partition(s) | 1 primary partition, type 0x07 (NTFS), label "The Precious", start sector 97, 250,527 sectors (128,269,824 bytes), not marked bootable |
| File system | NTFS |
| Volume serial number | CCAC-A97E |
| Cluster size | 512 bytes |
| Free clusters | 68,096 (34,865,152 bytes) |
| Sector count (image) | `250,879` (calculated: 128,450,048 bytes ÷ 512; confirm in FTK Imager) |
| MD5 verified | Yes (see Section 4) |
| Operating system | Windows XP Service Pack 2 (version 5.1), system root `D:\WINDOWS` |

![screenshot](screenshots/5-1-image-properties.png)

### 5.2 User Accounts (Objectives 3 and 4)

- **Location:** `\WINDOWS\system32\config\SAM`
- **Tool:** Registry Viewer 2.3.1.14

| User | RID | Last Logon (UTC) | Logon Count | Notes |
|---|---|---|---|---|
| Administrator | 500 | Never | 0 | Built-in |
| Guest | 501 | Never | 0 | Built-in |
| HelpAssistant | 1000 | Never | 0 | Built-in (Remote Assistance) |
| SUPPORT_388945a0 | 1002 | Never | 0 | Built-in (Help and Support) |
| Frodo Baggins | 1004 | 2005-01-02 15:48:41 | 77 | Subject of examination |
| Bilbo Baggins | 1005 | 2006-01-03 20:55:25 | 5 | |
| Pipin | 1006 | Never | 0 | Name as recorded on system |
| Sam | 1007 | 2005-01-03 20:27:47 | 2 | |

- **Frodo Baggins' SID:** `S-1-5-21-1801674531-1177238915-725345543-1004`
- **Files owned by Frodo's SID (FTK filter):** `25,492`
- **Significance:** Three non-built-in accounts (Frodo, Bilbo, Sam) show logon activity. Frodo's account has by far the most use (77 logons). Pipin exists but never logged on. File ownership by SID ties specific files to Frodo's account, which is attribution to the account, not necessarily to the person.

### 5.3 System Configuration and USB Devices

- **Location:** `\WINDOWS\system32\config\SYSTEM` (current control set: ControlSet001)

| Field | Value | Key |
|---|---|---|
| Computer name | FRODO1 | `ControlSet001\Control\ComputerName\ComputerName` |
| Time zone | Mountain Standard Time | `ControlSet001\Control\TimeZoneInformation` |
| Last shutdown | 2004-12-31 21:52:35 UTC | `ControlSet001\Control\Windows\ShutdownTime` |
| Windows installed | 2004-11-25 18:58:20 UTC | SOFTWARE `Microsoft\Windows NT\CurrentVersion\InstallDate` |

| # | Device | Serial Number | Drive Letter | Last Connected (UTC) |
|---|---|---|---|---|
| 1 | I-Stick2 IntelligentStick USB Device | 233A1041593FC600 | None recorded | 2004-12-17 22:45:20 |
| 2 | LEXAR ATA FLASH USB Device | LM2000000002640 | None recorded | Not available |
| 3 | SanDisk Cruzer Mini USB Device | SNDK4DD9B41B83E01506 | K: | 2005-01-03 18:43:16 |
| 4 | SanDisk Cruzer Mini USB Device | SNDKAA78A427E5D06506 | G: | 2005-01-03 20:23:38 |

- **Source:** `ControlSet001\Enum\USBSTOR` (devices, last connected), `MountedDevices` (drive letters)
**Network drives**

| Network Path | Last Connected (UTC) | User Account |
|---|---|---|
| `\\Kwarren-laptop\Documents\The Precious` | 2004-12-31 16:22:19 | Frodo Baggins |

- **Significance:** Four distinct removable storage devices were connected to this system, two of them the same model (unique serials). This shows a path for data to leave or enter the machine. The SanDisk on G: was last connected four minutes before Sam's last logon. Frodo's account also connected to a share on another computer (Kwarren-laptop) whose folder name matches this volume's label, "The Precious".

### 5.4 File Signature Analysis (Objectives 5 and 6)

- **Method:** FTK file signature analysis, filtered on "Bad Extension"

| Field | Value |
|---|---|
| Total bad extensions | 143 |
| Bad extensions excluding graphics | 100 |

| File (as found) | Actual type | Original filename | Path | Source of original name |
|---|---|---|---|---|
| Dd2.JPG | `?` | mylove.JPG | `\RECYCLER\S-1-5-21-1801674531-1177238915-725345543-1004\Dd2.JPG` | Recycle Bin `INFO2` |

- **Significance:** Dd2.JPG was renamed by the Windows Recycle Bin, not by the user. When a file is deleted, XP renames it to `D<drive letter><index>.<ext>` and records the original path in `INFO2`. See 5.5 for the full list.

### 5.5 Deleted Files and Data Carving (Objectives 7 and 8)

| Field | Value |
|---|---|
| Total deleted files | 74 |
| Deleted graphics files | 8 |
| Files carved from unallocated space | 614 |

**Recycle Bin**

- **Location:** `\RECYCLER\S-1-5-21-1801674531-1177238915-725345543-1004\INFO2`
- **Owner:** Frodo Baggins (by SID). No other user has files in the Recycle Bin.

| Recycle Bin Name | Original Path | Deleted (UTC) |
|---|---|---|
| Dd1.exe | `D:\Documents and Settings\Frodo Baggins\My Documents\frodo.exe` | 2005-12-30 22:09:57 |
| Dd2.JPG | `D:\Documents and Settings\Frodo Baggins\My Documents\mylove.JPG` | 2005-12-30 22:09:57 |
| Dd3.htm | `D:\Documents and Settings\Frodo Baggins\My Documents\Personality Survey.htm` | 2005-12-30 22:09:57 |
| Dd4.JPG | `D:\Documents and Settings\Frodo Baggins\My Documents\23_1_b.JPG` | 2005-12-30 22:09:57 |
| Dd5.exe | `D:\Documents and Settings\Frodo Baggins\My Documents\arwen.exe` | 2005-12-30 22:09:57 |
| Dd6.JPG | `D:\Documents and Settings\Frodo Baggins\My Documents\blondlegolas.JPG` | 2005-12-30 22:09:57 |
| Dd7.JPG | `D:\Documents and Settings\Frodo Baggins\My Documents\fe_1.JPG` | 2005-12-30 22:09:57 |

- **Significance:** All seven files were deleted by Frodo's account in the same second, which points to a single bulk delete. The deletion date (2005-12-30) is almost a year after Frodo's last recorded logon in the SAM (2005-01-02). See Section 6.

**Carved files**

| Carved item | Type | Offset / Location | Description |
|---|---|---|---|
| `?` | `?` | `?` | `?` |

### 5.6 Encrypted and Password-Protected Files (Objectives 9 and 10)

Paths are relative to `\Documents and Settings\Frodo Baggins\` unless noted. Full list in `notes/passwords-and-encryption.md`.

| File | Location | Protection | Outcome |
|---|---|---|---|
| frodo.jpg, sauronsdesktop.jpg, whistler-hobcouncil.jpg | `My Documents\Super Secret` | EFS | Decrypted |
| Great Pickup Lines.doc | `My Documents` | EFS | Decrypted |
| My Love.doc | `My Documents` | EFS | Decrypted |
| Passwords.doc | `My Documents` | EFS + Word password | EFS removed, Word password `?` |
| Mortgage accounting inc escrow.xls | `My Documents` | Office password | `?` |
| Retire Scenario Adjustable for Tax Inflation.xls | `My Documents` | Office password | `?` |
| Real One.doc | Outlook Express `Sent Items.dbx`, attachment to "Re: Its a Real Thing!" | Office password | `?` |
| secret.zip (4 images) | `My Documents\My Pictures\Zipped Stuff\Encrypted` | ZIP password | `?` |
| tyson&orc.zip (1 image) | `\My Shared Folder` | ZIP password | `?` |
| secring.skr | `My Documents\PGP` | PGP keyring | `?` |
| SNMaster.idx | `\Documents and Settings\All Users\...\AOL` | AOL encoded | `?` |
| CARLSAGA.PWL | `\Instruction Materials` | PWL (course sample) | `?` |

| Target | Recovered Password | Method |
|---|---|---|
| Frodo Baggins (Windows logon, SAM) | `oneimagetorulethemall` | PRTK 8.2.1, wordlist built from NTUSER.DAT |
| Bilbo Baggins (Windows logon, SAM) | `wizard` | PRTK 8.2.1, wordlist built from NTUSER.DAT |
| 6 EFS files | N/A | FTK Decrypt Files using PRTK-recovered password |

### 5.7 Email (Objective 11)

<!-- Details in notes/important-emails.md -->

| Date (UTC) | From | To | Subject | Attachments | Relevance |
|---|---|---|---|---|---|
| `?` | `?` | `?` | `?` | `?` | `?` |

### 5.8 Documents and Images (Objective 12)

#### 5.8.1 `Document or image title`

- **Location:** `?`
- **File hash (MD5):** `?`
- **Timestamps (M/A/C/B):** `?`
- **Metadata (author, EXIF):** `?`
- **Description:** `?`
- **Significance:** `?`

### 5.9 Internet Artifacts

<!-- Details in notes/internet-artifacts.md. Not a listed objective; include if it supports the timeline or intent. -->

`?`

## 6. Timeline of Events

<!-- Build from file system timestamps and metadata. Note the time zone you're reporting in. -->

| Timestamp (UTC) | Event | Source artifact |
|---|---|---|
| 2004-11-25 18:58:20 | Windows XP installed | SOFTWARE `InstallDate` |
| 2004-12-17 22:45:20 | I-Stick2 USB last connected | SYSTEM `USBSTOR` |
| 2004-12-31 16:22:19 | Frodo's account connects to `\\Kwarren-laptop\Documents\The Precious` | Network drive records |
| 2004-12-31 21:52:35 | Last recorded system shutdown | SYSTEM `ShutdownTime` |
| 2005-01-02 15:48:41 | Frodo Baggins last logon | SAM |
| 2005-01-03 18:43:16 | SanDisk Cruzer Mini (K:) last connected | SYSTEM `USBSTOR` |
| 2005-01-03 20:23:38 | SanDisk Cruzer Mini (G:) last connected | SYSTEM `USBSTOR` |
| 2005-01-03 20:27:47 | Sam last logon | SAM |
| 2005-12-30 22:09:57 | 7 files deleted to Recycle Bin by Frodo's SID | `INFO2` |
| 2006-01-03 20:55:25 | Bilbo Baggins last logon `(verify)` | SAM |
| 2006-01-11 14:42:10 | Image acquired | E01 metadata |

## 7. Conclusion

<!-- Answer each objective from Section 2 directly. State only what the evidence supports. -->
<!-- Q: What can't you determine from this image alone? Say so. That's what a defense attorney will look for. -->

`Write conclusion here.`

## 8. Lessons Learned

<!-- Portfolio section. What did this case teach you? What would you do differently? -->

- `?`

---

## Repository Layout

```
case-001-precious/
├── README.md                          # this report
├── screenshots/                       # tool output supporting each finding
├── hashes/                            # verification logs (text exports, not the image)
└── notes/                             # examiner working notes
    ├── image-and-filesystem.md        # E01 metadata, partitions, hashes (3, 4, 5.1)
    ├── windows-registry.md            # SAM, SYSTEM, SOFTWARE (5.2, 5.3)
    ├── file-signatures.md             # bad extensions, renamed files (5.4)
    ├── deleted-and-carved.md          # deleted, Recycle Bin, carved files (5.5)
    ├── passwords-and-encryption.md    # protected files, recovery (5.6)
    ├── important-emails.md            # email stores and messages (5.7)
    ├── documents-and-images.md        # docs, images, LNK files, keywords (5.8)
    ├── internet-artifacts.md          # browser history, cache, cookies (5.9)
    └── timeline.md                    # master timeline (6)
```

The evidence image (Precious.E01) and exported files are kept off GitHub on the forensics server.
