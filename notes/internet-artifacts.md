# Case 001: Precious.E01, Internet Artifacts

Browser history, cache, cookies, and downloads. All timestamps are UTC unless noted (system time zone: Mountain Standard Time, UTC-07:00).

| Field | Value |
|---|---|
| Examiner | Joseph Guidici |
| README section | 5.9 |

## Installed Browsers

<!-- Installed is not the same as used. Pair each install with evidence of use (Prefetch run count, history, cache). -->

| Browser | Version | Evidence of Install (path / key) | Evidence of Use | Run Count / Last Run (Prefetch) | Default? |
|---|---|---|---|---|---|
| Internet Explorer | `?` | SOFTWARE `Microsoft\Internet Explorer` (`Version`) | `?` | `?` | `?` |
| AOL 9.0 | `?` | `\Program Files\America Online 9.0\` | `?` | `?` | `?` |
| `Other? (Firefox, Netscape, Opera)` | `?` | `?` | `?` | `?` | `?` |

## User Profiles and Online Accounts

<!-- SAM tells you which accounts exist. This table ties each account to a profile folder and to online identities (email, AOL screen names, Messenger). -->

| Windows Account | Profile Folder Exists? | Email Accounts (Internet Account Manager) | AOL Screen Names | Messenger / Passport | Default Start Page |
|---|---|---|---|---|---|
| Frodo Baggins | `?` | `?` | `?` | `?` | `?` |
| Bilbo Baggins | `?` | `?` | `?` | `?` | `?` |
| Sam | `?` | `?` | `?` | `?` | `?` |
| Pipin | `?` | `?` | `?` | `?` | `?` |

## Sources Examined

System root is `D:\WINDOWS`, so profile paths below are relative to the NTFS partition root. Check every profile, not just Frodo's.

| User | Artifact | Path (relative to partition root) | Present? | MD5 | Parsed with |
|---|---|---|---|---|---|
| Frodo Baggins | History (main) | `\Documents and Settings\Frodo Baggins\Local Settings\History\History.IE5\index.dat` | `?` | `?` | `?` |
| Frodo Baggins | History (daily/weekly) | `...\History.IE5\MSHist01*\index.dat` | `?` | `?` | `?` |
| Frodo Baggins | Cache | `...\Local Settings\Temporary Internet Files\Content.IE5\index.dat` | `?` | `?` | `?` |
| Frodo Baggins | Cookies | `\Documents and Settings\Frodo Baggins\Cookies\index.dat` | `?` | `?` | `?` |
| Bilbo Baggins | (repeat) | `?` | `?` | `?` | `?` |
| Sam | (repeat) | `?` | `?` | `?` | `?` |
| All Users | AOL 9.0 data | `\Documents and Settings\All Users\Application Data\AOL\` | `?` | `?` | `?` |

<!-- Time zone trap: the main History.IE5 index.dat stores times in UTC. The MSHist01 daily/weekly containers store LOCAL time (MST, UTC-07:00). Convert those and note it. -->
<!-- A missing or empty index.dat is a finding too. Record it. -->

## Browser History

| # | User | URL | Title | Visit Time (UTC) | Visit Count | Relevance |
|---|---|---|---|---|---|---|
| 1 | `?` | `?` | `?` | `?` | `?` | `?` |

## Typed URLs

| User | URL | Source |
|---|---|---|
| `?` | `?` | NTUSER.DAT `TypedURLs` |

## Cache (Temporary Internet Files)

| User | Cached File | Source URL | Cached Time | Relevance |
|---|---|---|---|---|
| `?` | `?` | `?` | `?` | `?` |

## Cookies

| User | Domain | Created | Last Accessed |
|---|---|---|---|
| `?` | `?` | `?` | `?` |

## Searches and Webmail

| User | Search Term / Activity | Site | Time (UTC) |
|---|---|---|---|
| `?` | `?` | `?` | `?` |


---

[← Back to Case Report](../README.md)
