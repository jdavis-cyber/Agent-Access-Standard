# Agent Access Standard

**Could your logs tell you it was the agent and not you?**

AI agents often act under the login of the person running them, so the log may not show which of them took an action. I wrote the Agent Access Standard so a team can give each agent its own identity and a named owner, and trace each action to the agent, the person it acted for and the grant that allowed it.

It's for security leads, AI governance leads and system owners, including teams as small as two people.

**[Run the 10-minute self-check](self-check.md)** · **[Copy the register](register/agent-access-register-v2.xlsx)** · **[Read the standard](standard/agent-access-standard-v2.md)** · [Web version](https://secondorderstrategy.com/thinking/agent-access-standard-v2)

## What it changes

Here is the same action logged two ways. The names and IDs are made up.

| | What the log shows |
|---|---|
| Agent using Dana's login | `user=dana action=read_report` |
| Agent with its own identity, at Level 2 | `agent=research-01 principal=dana grant=G-014 action=read_report scopes=reports.read` |

The first entry can't tell you whether Dana or the agent read the report. The second names both and points to grant G-014. In the register, that grant's row shows who approved it, what it allows and the day it ends.

Those five fields come from [Requirement 8](standard/agent-access-standard-v2.md#requirement-8-logs-tell-the-agent-from-the-person). Level 1 works without a gateway. The agent acts under its own identity where the system logs identities. Where it can't, you keep its run log somewhere neither the agent nor its owner can delete it.

## The ten requirements

1. Keep secrets away from the agent
2. Every agent has its own identity and an owner
3. Access is granted specifically and recorded
4. Start read-only, never beyond the principal
5. Every grant ends
6. Data goes only to approved endpoints
7. A person approves high-impact actions
8. Logs tell the agent from the person
9. When in doubt, deny
10. Anyone responsible can cut an agent off at once

## Three levels

Each requirement is met at its own level, and levels stack.

- **Level 1, written down:** followed by habit. This is the floor.
- **Level 2, enforced:** one agent gateway that every agent call passes through, plus central identity.
- **Level 3, proven:** access issued per task, and one shared review cycle that keeps evidence.

## Files

| File | What it is |
|---|---|
| [standard/agent-access-standard-v2.md](standard/agent-access-standard-v2.md) | The standard: how to adopt it, purpose and scope, definitions, roles, the ten requirements and the access patterns |
| [standard/annex-a-self-check.md](standard/annex-a-self-check.md) | Annex A, a 10-minute self-check that finds your starting level |
| [standard/annex-b-how-to.md](standard/annex-b-how-to.md) | Annex B, how to meet each requirement at each level, with a small-team version |
| [standard/annex-c-checklist.md](standard/annex-c-checklist.md) | Annex C, every Check from Annex B as a yes or no checklist |
| [standard/annex-d-crosswalk.md](standard/annex-d-crosswalk.md) | Annex D, the crosswalk to public frameworks (informative) |
| [self-check.md](self-check.md) | The Annex A self-check as a checklist you can copy and tick |
| [register/agent-access-register-v2.xlsx](register/agent-access-register-v2.xlsx) | The Agent Access Register, an Excel workbook for agents, grants, exceptions and parameters |
| [register/README.md](register/README.md) | What each sheet and column in the register holds |
| [CHANGELOG.md](CHANGELOG.md) | What changed between versions |
| [CITATION.cff](CITATION.cff) | Citation metadata |
| [LICENSE](LICENSE) | Creative Commons Attribution 4.0 International |

## How to use it

1. **Pick your level per requirement.** Run the [self-check](self-check.md) to see where you stand today, then choose the level each requirement needs. Level 1 is the floor; go as far beyond it as your risk calls for.
2. **Copy the register.** Download [the register](register/agent-access-register-v2.xlsx), keep it in your own workspace, and start with one row per agent and one row per grant.
3. **Make it yours.** Keep the parameter defaults in section 1 or set your own, rename the roles to match your organization, and delete any access pattern you won't allow.
4. **Build it.** Work from your lowest levels up, using the how-to in Annex B and the checklist in Annex C. Annex D shows where evidence you already keep for other frameworks may carry over.

## What it doesn't do

- The register records decisions. Your access controls do the enforcing.
- [Annex D](standard/annex-d-crosswalk.md) maps each requirement to public frameworks such as NIST SP 800-53 and ISO/IEC 42001, and rates none of those matches as full. Meeting this standard doesn't make you compliant with any of them.

## How to cite it

Jerome Davis, Second Order Strategy. *Agent Access Standard*, version 2.0.1, 2026-11-29. https://secondorderstrategy.com/thinking/agent-access-standard-v2

GitHub reads [CITATION.cff](CITATION.cff) and shows a "Cite this repository" button.

## License

Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0). You're free to copy and adapt it, with attribution to Jerome Davis, Second Order Strategy. A starting point, not legal or compliance advice.
