# Case 001: Precious.E01, Master Timeline

Every timestamp from every note sheet, in chronological order, in UTC. Add entries as you find them. Section 6 of the README is built from this.

<!-- System time zone: Mountain Standard Time (UTC-07:00). Convert local times and note the original. -->
<!-- Timestamp type: M = modified, A = accessed, C = created, E = entry modified, L = logon, S = shutdown, X = other. -->

| Timestamp (UTC) | Type | Event | User / SID | Source Artifact | Note Sheet | Confidence |
|---|---|---|---|---|---|---|
| 2004-12-31 21:52:35 | S | Last recorded system shutdown | N/A | SYSTEM `ShutdownTime` | windows-registry.md | `Verify` |
| 2005-01-02 15:48:41 | L | Frodo Baggins last logon | RID 1004 | SAM | windows-registry.md | High |
| 2005-01-03 20:27:47 | L | Sam last logon | RID 1007 | SAM | windows-registry.md | High |
| 2006-01-03 20:55:25 | L | Bilbo Baggins last logon | RID 1005 | SAM | windows-registry.md | `Verify` |
| `?` | `?` | `?` | `?` | `?` | `?` | `?` |

## Conflicts and Gaps

<!-- Timestamps that don't fit, missing periods, anything a defense attorney could question. -->

- Last shutdown (2004-12-31) predates all user logons. `Explanation ?`
- Bilbo's last logon is one year after all other activity. `Explanation ?`


---

[← Back to Case Report](../README.md)
