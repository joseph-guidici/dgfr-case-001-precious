# Case 001: Precious.E01, Passwords and Encryption

Encrypted or password-protected files and recovered credentials (objectives 9 and 10). All timestamps are UTC unless noted (system time zone: Mountain Standard Time, UTC-07:00).

| Field | Value |
|---|---|
| Examiner | Joseph Guidici |
| README section | 5.6 |

## Protected Files

| # | Filename | Full Path | Protection Type | MD5 |
|---|---|---|---|---|
| 1 | `bush_precious.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/My Pictures/Zipped Stuff/Encrypted/secret.zip/bush_precious.jpg` | In ZIP #15 | `0d6d5af597547b3133c4ae9364c4bb9f` |
| 2 | `CARLSAGA.PWL` | `/Instruction Materials/Windows 98 Sample Files/CARLSAGA.PWL` | PWL (sample file) | `aab1e781bad381ce63ee0ab1b75b8aa2` |
| 3 | `comicricola.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/My Pictures/Zipped Stuff/Encrypted/secret.zip/comicricola.jpg` | In ZIP #15 | `dba44191572a35d324b77c21524fdca6` |
| 4 | `comicsarumansmarsh.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/My Pictures/Zipped Stuff/Encrypted/secret.zip/comicsarumansmarsh.jpg` | In ZIP #15 | `9db404a67a72b1842778e42088c0a580` |
| 5 | `CosmoDNA.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/My Pictures/Zipped Stuff/Encrypted/secret.zip/CosmoDNA.jpg` | In ZIP #15 | `90ea6f05e25d5d46a2363b271d1eaf0d` |
| 6 | `frodo.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/Super Secret/frodo.jpg` | EFS | `ba1049f317885cbdf15667f5c5694418` |
| 7 | `Great Pickup Lines.doc` | `/Documents and Settings/Frodo Baggins/My Documents/Great Pickup Lines.doc` | EFS | `b286f71769ba35cb9f1452543cfce203` |
| 8 | `Mortgage accounting inc escrow.xls` | `/Documents and Settings/Frodo Baggins/My Documents/Mortgage accounting inc escrow.xls` | Office password | `bec98fd2f5864d9671f06ea2decee1a7` |
| 9 | `My Love.doc` | `/Documents and Settings/Frodo Baggins/My Documents/My Love.doc` | EFS | `0b0757e3321501c9d931cae117f7540f` |
| 10 | `Passwords(Decrypted).doc` | `/Documents and Settings/Frodo Baggins/My Documents/Passwords.doc/Passwords(Decrypted).doc` | Decrypted copy of #11 | `9307f34bcfd13a39289fbf1d2dc5c89c` |
| 11 | `Passwords.doc` | `/Documents and Settings/Frodo Baggins/My Documents/Passwords.doc` | EFS | `6041f6dd5c477be50db7df0ea1f2f19a` |
| 12 | `Real One.doc` | `/Documents and Settings/Frodo Baggins/Local Settings/Application Data/Identities/{93DBE93F-5D5C-4B70-BF24-4A331E749E21}/Microsoft/Outlook Express/Sent Items.dbx/Re: Its a Real Thing!.eml/Real One.doc` | Office password | `77f7dd63df194c1d33461e7726ce7789` |
| 13 | `Retire Scenario Adjustable for Tax Inflation.xls` | `/Documents and Settings/Frodo Baggins/My Documents/Retire Scenario Adjustable for Tax Inflation.xls` | Office password | `ab945ebd976cfba4df6c7b8d197de6cb` |
| 14 | `sauronsdesktop.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/Super Secret/sauronsdesktop.jpg` | EFS | `59e4d721624fd2091346b96eac75c8a6` |
| 15 | `secret.zip` | `/Documents and Settings/Frodo Baggins/My Documents/My Pictures/Zipped Stuff/Encrypted/secret.zip` | ZIP password | `1f25734cf8a55dd1db80a36aee24f4f9` |
| 16 | `secring.skr` | `/Documents and Settings/Frodo Baggins/My Documents/PGP/secring.skr` | PGP keyring | `1c641664c66f5b4a266b9c08cbcdbc49` |
| 17 | `SNMaster.idx` | `/Documents and Settings/All Users/Application Data/AOL/D_America Online 9.0/idb/SNMaster.idx` | AOL encoded | `82a5c4e396326556dbbec9b889a8da5a` |
| 18 | `tyson&orc.jpg` | `/My Shared Folder/tyson&orc.zip/tyson&orc.jpg` | In ZIP #19 | `1a5a2379dec45418c514aece2b6d2637` |
| 19 | `tyson&orc.zip` | `/My Shared Folder/tyson&orc.zip` | ZIP password | `0a3aa19d77f97a7c6984d7d1615c6ff7` |
| 20 | `whistler-hobcouncil.jpg` | `/Documents and Settings/Frodo Baggins/My Documents/Super Secret/whistler-hobcouncil.jpg` | EFS | `1d5818f0a756cc35892e598b5b4e8de0` |
| 21 | `WordDocument` | `/Documents and Settings/Frodo Baggins/Local Settings/Application Data/Identities/{93DBE93F-5D5C-4B70-BF24-4A331E749E21}/Microsoft/Outlook Express/Sent Items.dbx/Re: Its a Real Thing!.eml/Real One.doc/WordDocument` | Stream of #12 | `6b3c6ee24950fe3123edd7f000d5c656` |
| 22 | `WordDocument` | `/Documents and Settings/Frodo Baggins/My Documents/Passwords.doc/Passwords(Decrypted).doc/WordDocument` | Stream of #10 | `53fb1ded2c9c67e5659f294b52f4f943` |
| 23 | `Workbook` | `/Documents and Settings/Frodo Baggins/My Documents/Mortgage accounting inc escrow.xls/Workbook` | Stream of #8 | `a9c7e71922488b8bd7ef379280f75781` |
| 24 | `Workbook` | `/Documents and Settings/Frodo Baggins/My Documents/Retire Scenario Adjustable for Tax Inflation.xls/Workbook` | Stream of #13 | `ec8f04019c737d3dc8a098dcd22fda42` |

<!-- Source: FTK Overview > File Status > Encrypted Files, exported to notes/encrypted_files.txt. Paths are relative to [root] of the NTFS partition. -->
<!-- Inner ZIP files show Category "Unknown" because FTK can't read their headers while the archive is encrypted. -->

## Recovery Attempts

| # | Target | Method | Tool / Version | Wordlist / Dictionary Source | Result | Recovered Password |
|---|---|---|---|---|---|---|
| 1 | Frodo Baggins (SAM) | `Brute Force Wordlist` | `FTK Password Recovery Toolkit 8.2.1` | `Custom wordlist generated from user NTUSER.dat file` | Success | `oneimagetorulethemall` |
| 2 | Bilbo Baggins (SAM) | `Brute Force Wordlist` | `FTK Password Recovery Toolkit 8.2.1` | `Custom wordlist generated from user NTUSER.dat file` | Success | `wizard` |

<!-- Record failed attempts too. They show your process was thorough. -->
<!-- Did you build a dictionary from strings on the image itself? Note it; that's a common FTK/PRTK technique. -->


## Decrypted Content

All six EFS files (#6, 7, 9, 11, 14, 20) were decrypted with FTK Decrypt Files using passwords recovered in PRTK.

| # | Decrypted File | Result |
|---|---|---|
| 6 | `frodo(Decrypted).jpg` | Readable |
| 7 | `Great Pickup Lines(Decrypted).doc` | Readable |
| 9 | `My Love(Decrypted).doc` | Readable |
| 11 | `Passwords(Decrypted).doc` | Still Word password-protected |
| 14 | `sauronsdesktop(Decrypted).jpg` | Readable |
| 20 | `whistler-hobcouncil(Decrypted).jpg` | Readable |


---

[← Back to Case Report](../README.md)
