# Agent Access Register v2.0.1

`agent-access-register-v2.xlsx` is the Excel companion to the Agent Access Standard v2.0. Version 2.0.1 fixes the grant duration check in the published v2.0 file (SHA-256 `7eadecb196d424f7940ec5e94ded6178d2335955c2d8a69a2e2f22d3b71452a8`).

The workbook records decisions. In its own words: "It records decisions; it does not grant, limit, monitor or revoke access by itself." Your access controls do the enforcing.

It has five sheets. The three record sheets each hold 200 rows (rows 5 to 204) in a table with filters, and each ends in a Review flag column that is a formula. A flag is a prompt for manual review, not a compliance result. If you add rows, extend the tables, validation and named ranges together.

## Start Here

Instructions for using the workbook: what each sheet is for, how approval and evidence work, who owns the roster and grant record, and a reminder to keep secrets out. Record references to vault entries, tickets or logs, never passwords, API keys or tokens.

## Agent Roster

One row per agent. Link sub-agents to a parent.

| Column | Header | Entry |
|---|---|---|
| A | Agent ID | Text, unique |
| B | Agent name | Text |
| C | Identity | Text |
| D | Parent agent ID | Pick from the roster's Agent IDs |
| E | Owner | Text |
| F | Backup owner | Text |
| G | Purpose | Text |
| H | Model provider | Text |
| I | Systems | Text |
| J | Data classes | Text |
| K | Status | Active, Suspended, Cut off, Retired |
| L | Human sign-in / broker | Text |
| M | Key location reference | Text (a reference, never the key) |
| N | How to revoke | Text |
| O | Access disposition | Has grant, No access yet |
| P | Exception ID | Pick from the Exceptions sheet's IDs |
| Q | Notes | Text |
| R | Date registered | Date |
| S | Last reviewed | Date |
| T | Review flag | Formula |

The flag checks for a missing or duplicate Agent ID, missing roster details, a parent ID that doesn't resolve, an active agent not reviewed in the last 31 days, and an active agent with no grant and no "No access yet" note.

## Grant Record

One row per grant. A change to scope or end date gets a new Grant ID and a new approval.

| Column | Header | Entry |
|---|---|---|
| A | Grant ID | Text, unique |
| B | Agent ID | Pick from the roster's Agent IDs |
| C | Principal | Text |
| D | System | Text |
| E | Access pattern | Delegated identity, Agent key, Brokered sign-in |
| F | Logging | System audit log, Agent run log, Both |
| G | Log reference | Text |
| H | Actions allowed | Text |
| I | Call limit | Whole number, 1 or more |
| J | Call window (minutes) | Whole number, 1 or more |
| K | Money per transaction | Number, 0 or more |
| L | Money per day | Number, 0 or more |
| M | Currency | Text |
| N | Records per transaction | Whole number, 1 or more |
| O | Records per day | Whole number, 1 or more |
| P | Data classes | Text |
| Q | Approver | Text |
| R | Approval date | Date |
| S | Start date | Date |
| T | End date | Date |
| U | Status | Draft, Approved, Active, Suspended, Revoked, Expired, Superseded |
| V | Urgent? | Yes, No |
| W | Exception ID | Pick from the Exceptions sheet's IDs |
| X | Prior grant ID | Text |
| Y | Approval / evidence reference | Text |
| Z | Review flag | Formula |

The flag checks for a missing or duplicate Grant ID, an Agent ID not on the roster, an approver who is the principal or the agent owner, missing approval or grant details, an end date before the start, approval after the start, a grant that is active but expired or active before its start, an end date more than P1 days after approval (or P2 when Urgent? is Yes), and incomplete money or record limits.

## Exceptions

One list for anything that can't fully meet the standard.

| Column | Header | Entry |
|---|---|---|
| A | Exception ID | Text, unique |
| B | Affected agent / grant | Text |
| C | Requirement or gap | Text |
| D | Reason | Text |
| E | Owner | Text |
| F | Accepted by | Text |
| G | Acceptance date | Date |
| H | Written acceptance reference | Text |
| I | Review date | Date |
| J | Status | Proposed, Accepted, Closed |
| K | Review flag | Formula |

The flag checks for a missing or duplicate Exception ID, an accepted exception missing acceptance details, and an accepted exception past its review date.

## Parameters

The defaults from section 1 of the standard, with room for your own values.

| Column | Header |
|---|---|
| A | ID |
| B | Parameter |
| C | Standard default |
| D | Organization value |
| E | Approval / date reference |

Rows P1 to P10 hold the ten parameters. The organization value for P1 and P2 takes a whole number of days. The Grant Record flags use P1 and P2 (the organization value when one is entered, otherwise the default). The other parameters are reference values; copy the effective limits into each grant.

## Named ranges

- `RosterIDs`: Agent Roster A5:A204, used for the Agent ID and Parent agent ID pick lists.
- `ExceptionIDs`: Exceptions A5:A204, used for the Exception ID pick lists.
