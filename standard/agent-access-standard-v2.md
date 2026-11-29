# Agent Access Standard v2.0

**Whose identity is your agent using?**

Version 2.0 · November 2026 · Jerome Davis, Second Order Strategy


## How to adopt this standard

This standard gives every AI agent its own identity, so you can tell what the agent did from what the person did, and someone stays accountable for both.

Name one owner for this standard inside your organization, usually your security lead or AI governance lead.

1. **List your agents.** Record every agent you run, and mark the ones that act under a person's login today. Those are your first problem.
2. **Give each one its own identity.** Register each agent, give it an identity of its own, and name the person accountable for it.
3. **Find your level.** Use the self-check in Annex A to see where you are now, then pick the level you're aiming for on each requirement. Level 1 is the floor. Go as far beyond it as your risk calls for.
4. **Make it yours.** Keep the defaults in the parameter table (section 1) or set your own, rename the roles to match your organization, and delete any access pattern you won't allow.
5. **Get it reviewed.** Have your security lead and system owners review the access patterns, and how to choose one, before you adopt.
6. **Build it.** Annex B shows how to meet each requirement at each level, and Annex C turns its checks into a yes or no checklist. Annex D maps each requirement to public frameworks, so you can reuse evidence you already have.
7. **Keep it alive.** Review grants and re-run the self-check on a regular cycle. When an agent is retired, revoke its identity.

## 1. Purpose and scope

**Purpose.** AI agents often act under the login of the person running them, so no one can tell what the agent did from what the person did.

This standard sets how the organization gives each agent its own identity, grants it access and records what it does. Every action then traces to the agent, the person it acted for, and the decision that allowed it.

The person stays accountable. The aim is to let the organization say yes to agents with confidence.

**Scope.** In this standard, "the organization" means whoever adopts it. This standard applies to any AI agent that signs in to, reads from or acts in a system the organization owns or operates, or that handles the organization's data, for a person or for the organization. That includes:

- **Assistants, browser agents and coding agents:** built in-house, bought, or brought by staff.
- **Sub-agents and agent chains:** each agent in the chain counts as an agent.
- **Tools and MCP servers an agent calls:** these count as systems. A tool that reaches one of your systems is covered by the agent's grant for that system; a tool that reaches none of them needs only its approval for the data it sends (Requirement 6).
- **Scheduled or background agents with no live person:** their principal is an organizational role.
- **AI built into apps you already use:** in scope when it can act on its own, such as sending, moving or changing things. Out of scope when it only suggests and a person does the acting.

AI tools that only see what a person pastes into them are covered by the organization's acceptable use policy (P9) instead.

**Levels.** This standard is built in levels. Level 1 is the floor everyone meets. Higher levels add protection and proof, and you choose how far to go based on your risk.

**Parameters.** Some values are set by each organization. This standard states a default for each. An organization may keep the default or set its own value, record the value with the date it was set, and use it wherever the parameter appears.

| ID | Parameter | Default | Used in |
|---|---|---|---|
| P1 | Maximum grant length | 90 days | Requirement 5; Annex A; Annex B (Requirement 5, Level 1) |
| P2 | Maximum length of an urgent grant | 3 days | Annex B (shared build for Level 1) |
| P3 | Refusal burst that alerts the security lead | 10 refusals for one agent in 5 minutes | Annex B (shared build for Level 2) |
| P4 | Call limit | 500 calls an hour | Annex B (Requirement 4, Level 1) |
| P5 | Cap per transaction, money | $500 | Annex B (Requirement 4, Level 1) |
| P6 | Cap per day, money | $2,000 | Annex B (Requirement 4, Level 1) |
| P7 | Cap per transaction, records | 50 records | Annex B (Requirement 4, Level 1) |
| P8 | Cap per day, records | 500 records | Annex B (Requirement 4, Level 1) |
| P9 | Policy covering AI tools that only see pasted content | The organization's acceptable use policy | Section 1 |
| P10 | Documents that set the authorized boundary | The system security plan | Section 2 |

## 2. Definitions

| Term | Meaning |
|---|---|
| Agent | Software that uses an AI model to decide on and take actions in a system with some independence. |
| Agent identity | An identity issued to the agent itself, separate from any person's, that systems and logs use to recognize the agent. |
| Agent owner | The person accountable for an agent: its registration, its grants and what it does. Each agent owner names a backup, who stands in while the owner is away and takes over when the owner leaves (Requirement 2). |
| Agent tool | The software an agent runs in, such as a chat assistant, a coding tool or an agent platform. Its settings decide which keys, tools and models the agent can use. |
| Tool | A connector, MCP server or other service an agent calls to reach a system or data. It is not the agent tool the agent runs in. |
| Sub-agent | An agent that another agent starts to do part of its task. It runs under its parent (Requirement 2). An agent that calls a separately registered agent is not using a sub-agent: each uses its own identity and grants. |
| Shared agent | One agent, or one configured setup, that acts for more than one principal (Requirement 4). |
| Principal | The person or organizational role on whose behalf an agent acts. |
| Task | One piece of work an agent does for one principal, from the request to the result. |
| Grant | A recorded permission for one agent to reach one system, for one principal, under one access pattern. |
| Access pattern | How an agent gets into a system: delegated identity, agent key or brokered sign-in (section 5). |
| Delegated identity | The agent signs in as itself and carries a token that names both the agent and the principal, with scopes no wider than its grant allows, and at Level 3 no wider than the task needs. |
| Agent key | A key, token or service credential issued to the agent itself, in the agent's name, for one system. |
| Brokered sign-in | The agent works inside the principal's own account. A credential manager or broker fills the principal's credential into the sign-in flow after the principal approves, or, with no broker, the principal signs in and hands the agent the open session. The agent never receives the credential. |
| Gateway | A checkpoint between agents and the systems they use. Agents call the gateway, never the system directly. The gateway checks the agent's identity and grant, adds the credential itself so the agent never holds it, logs the call, and blocks or holds anything outside the grant. It can be an API gateway, a reverse proxy, an MCP gateway in front of agent tools, or a cloud identity broker. For a small team, one lightweight proxy run by one person is enough. This standard does not name a product. |
| Model endpoint | The service where the agent's model runs. Everything the agent reads, including page content after sign-in, is sent there. |
| Data class | A label for how sensitive data is, such as public, internal, sensitive or controlled. The organization sets its own classes, and endpoints and tools are approved per class (Requirement 6). |
| Authorized boundary | The systems and services approved to process a given class of data under the organization's authorization documents, such as its system security plan (P10). |
| Controlled data | Data with handling rules set by law, regulation, contract or policy, such as Controlled Unclassified Information. |
| High-impact action | An action that spends money, sends information outside the organization, changes access, deletes records, or is hard to undo. Hard to undo means the person who ran it can't reverse it in the same system within a working day, such as a sent message, a payment or a published change. |
| Step-up approval | A fresh, specific human approval for one high-impact action, given just before it runs. |
| Pre-approval | A recorded decision that an agent may take one named high-impact action, within set limits, without asking each time (Requirement 7). |
| Suspend | Stop an agent's access for now without retiring it. Its identity, register row and grants stay, and nothing works until the suspension lifts (section 3). |
| Cut-off | Stop all of an agent's access at once: its identity, keys, grants and sub-agents (Requirement 10). |
| Exception | A named, time-limited case where something can't fully meet this standard, recorded on the exceptions list and accepted by the accountable executive (section 3). |
| Level | A stage of one requirement that an organization chooses to meet. Each requirement is met at its own level (section 4). |

## 3. Roles

These are roles, not people. One person may hold several roles, as long as these three rules hold:

1. Neither the principal nor the agent owner on a grant can approve it.
2. Whoever accepts a risk, an exception or a pre-approval isn't the principal or the agent owner it covers.
3. An agent never approves anything, including for its own sub-agents.

When the role named to approve a grant, or to accept a risk, an exception or a pre-approval, is the principal or agent owner on it, another role in the table below who isn't does it instead, and the record names who. For a grant whose system owner is on it, the accountable executive stands in first, as set out below.

Annex B gives a small-team version of each level, for teams down to two people. Rename the roles to match your organization.

In the table, R does the work, A owns the decision, C is consulted and I is informed. Each action has exactly one A and at least one R; a role marked "A, R" both owns and does it.

| Action | Principal | Agent owner | System owner | Security lead | AI governance lead | Accountable executive |
|---|---|---|---|---|---|---|
| Register an agent | I | R | I | C | A | I |
| Approve a grant | C | C | A, R | C | I | C |
| Approve an urgent or emergency grant | C | C | C | I | I | A, R |
| Approve a model endpoint or tool for a data class | — | C | C | A, R | C | I |
| Give step-up approval | A, R | I | — | — | — | — |
| Accept risk, including exceptions and pre-approvals | I | C | C | C | C | A, R |
| Review the register | — | C | C | C | A, R | I |
| Review the logs | — | C | C | A, R | I | — |
| Respond to an incident | I | R | R | A | I | I |
| Revoke a grant | I | R | A, R | R | I | I |
| Cut off an agent | I | R | I | A, R | I | R |
| Retire an agent | I | A, R | I | C | R | I |

**Step-up approval** (section 2) only covers an action the agent already has permission for. New or wider access is a new grant, approved by the system owner.

**Accepting risk** covers anything that can't fully meet this standard. The accountable executive is the person who owns AI risk for the organization; in a small organization, usually the founder or whoever owns the budget.

Every exception goes on one exceptions list, with what can't be met, the reason, an owner, the written acceptance and a review date. An accepted exception within its review date counts toward a level.

**Urgent and emergency grants.** When a grant can't wait for the system owner, the accountable executive, or a delegate they name in writing, approves it in writing, never for their own use. It stays short, is recorded within one working day and is reviewed after use (Annex B).

**When the system owner is on the grant.** When the system owner is the principal or agent owner on a grant, the accountable executive approves it instead. When the executive is too, the fallback after the three rules applies.

**Taking access away needs no approval.** The agent owner, the system owner or the security lead may revoke a grant at once, and anyone may suspend an agent during an incident.

Whoever suspended an agent, or the security lead, lifts the suspension once its cause is fixed and the fix is recorded. After a revoked grant or a cut-off (Requirement 10), restoring access takes a new grant.

**Retiring an agent** means the agent owner shuts it down and revokes its identity, and the AI governance lead confirms it is off the register.

## 4. Requirements

Ten requirements, each with a rule and three levels. Levels stack: Level 2 includes Level 1, and Level 3 includes both.

Level 1 is written down and followed by habit. Level 2 is enforced by systems: one agent gateway (a checkpoint every agent call passes through) plus central identity. Level 3 is proven: access is issued per task, and one shared review cycle keeps evidence.

Where an agent can't sit behind the gateway, such as one a vendor runs or one on a person's own device, it is an exception at Level 2 and above (section 3), and Annex B gives the settings that stand in for the gateway.

### Requirement 1. Keep secrets away from the agent

**Rule.** No agent receives, stores or sees a person's password, one-time code or authenticator app or device. The agent's own keys and tokens never enter what the AI model reads.

- **Level 1:** Keys live in a vault or password manager, never in prompts, chats or code. They are handed to the tool, not the agent. Each key is scoped to one agent and can be revoked. Where an agent must act inside a person's account, it uses brokered sign-in (section 5).
- **Level 2:** A broker or gateway holds the keys and adds them to each call, and fills people's sign-ins after they approve, so the agent never has either. An automatic scan checks prompts and logs for leaked keys.
- **Level 3:** The broker issues keys that work for one task and then expire, where the system supports it.

### Requirement 2. Every agent has its own identity and an owner

**Rule.** Every agent is registered, with its own identity and a named agent owner, before it reaches any system. A sub-agent runs under its parent's identity with no more access than the parent; its actions count as the parent's, and the parent's owner is accountable. Each agent owner names a backup. When the owner leaves, the agent passes to the backup; an agent that no one accepts within a set window, or that has no backup, is suspended. A retired agent is removed and its identity revoked.

- **Level 1:** A register (a spreadsheet is fine) lists each agent's name and identity, owner, purpose, model provider and the systems it touches, and names its backup owner. Owner changes, handovers and retirements are recorded.
- **Level 2:** Registering issues the identity in the same step. The gateway admits only registered, active identities. Offboarding an owner hands each of their agents to its backup and suspends any that no one accepts in time, automatically.
- **Level 3:** Logs flag agent-like activity under a person's login, unregistered keys and idle agents, for review each cycle. Sub-agent actions are marked under the parent where the agent tool supports it.

### Requirement 3. Access is granted specifically and recorded

**Rule.** Each grant names one agent, one principal (the person or role it acts for), one system, one access pattern (how the agent gets in; section 5), and who approved it. A change to any of these, or to the permitted actions, limits, data classes or end date, is a new grant.

- **Level 1:** One row per grant, with those five plus the permitted actions, limits, data classes and an end date.
- **Level 2:** The gateway or identity system is set exactly as recorded, one rule per grant ID. No row, no access.
- **Level 3:** Live access is compared with the grant record each review cycle. Any difference is fixed and evidence kept.

### Requirement 4. Start read-only, never beyond the principal

**Rule.** Access starts read-only and never exceeds the principal's own rights. Write, send, purchase, delete and access changes are granted separately and named. Each grant also limits how often the agent may act and, where it moves money or changes records, how much per transaction and per day.

- **Level 1:** The grant lists allowed actions by name. Anything unlisted is not allowed. Tools run in read-only mode where they offer it. A shared agent keeps each principal's data, memory and files apart. The grant records the call limit and, where they apply, the per-transaction and daily caps.
- **Level 2:** The gateway allows only listed actions. Where a system takes them, sign-in tokens that name both the agent and the principal cap the agent at the principal's rights; elsewhere the grant is checked against the principal's rights at approval and ends when the principal leaves or changes role. The gateway enforces each grant's call limit and caps.
- **Level 3:** Permissions are issued per task and expire. Each review trims actions that went unused and proves the limits trip.

### Requirement 5. Every grant ends

**Rule.** Every grant has an end date no more than 90 days after approval, or an organization-defined value (P1). Renewal is a fresh approval, like a new grant. A grant with no end date is invalid.

- **Level 1:** The end date is on the grant row. The agent owner checks expiring grants monthly and removes expired access.
- **Level 2:** The system expires grants automatically. Renewal is a new approval and a new row.
- **Level 3:** Access is granted just in time: for the task, or for the day where a system can't issue it per task. Each review confirms no grant outlived its end date.

### Requirement 6. Data goes only to approved endpoints

**Rule.** Data reaches an AI model's service (model endpoint), or a tool the agent calls such as an MCP server (a connector to another system), only if that endpoint or tool is approved for that class of data. This is about where your data goes, not what the agent can reach; requirements 3 and 4 cover reach. A tool is approved as it stood: if its definition (what it tells the agent about itself: its name, description and the actions it offers) changes, it needs approval again.

- **Level 1:** An approved list per data class, based on the provider's terms: where data is processed, how long it is kept, and whether it trains models. Agents are configured only with listed endpoints and tools. The list records the version or definition of each tool approved.
- **Level 2:** The gateway blocks any endpoint or tool not on the approved list for the grant's data class. A new tool or MCP server stays blocked until approved, and so does an approved tool whose definition changes.
- **Level 3:** Endpoint location and terms are rechecked each review cycle, with evidence kept. Each review tests that a changed tool definition triggers the block.

### Requirement 7. A person approves high-impact actions

**Rule.** High-impact actions (section 2) need the principal's approval at the moment of action, unless the grant pre-approves that action and the accountable executive accepted the risk.

- **Level 1:** The grant lists its high-impact actions. The agent asks the principal and waits for a yes before each one, using the tool's own confirm prompt. Any pre-approval is recorded with the executive's acceptance, ends with its grant, and is accepted again at renewal.
- **Level 2:** The gateway holds each high-impact call until the principal approves it, and records who approved and when.
- **Level 3:** Approvals and pre-approvals are sampled each review cycle, and each pre-approval is checked against its limits, with evidence kept.

### Requirement 8. Logs tell the agent from the person

**Rule.** For every access pattern, logs let a reviewer tell what the agent did from what the person did, and tie each agent action to the agent, the principal and the grant.

- **Level 1:** The agent acts under its own identity wherever the system logs identities. Where it can't, such as a brokered sign-in under the person's session, the agent's own run log or transcript is kept as the record, where neither the agent nor its owner can delete it. Logs and run logs are records. Keep them for your retention period, or at least 12 months if you have none.
- **Level 2:** The gateway logs every call with five fields: agent, principal, grant ID, action and permissions used (scopes). Logs go to one central store that agents and their owners can't change or delete. The gateway alerts the agent owner at once on any call it refuses, and the security lead on a burst of refusals.
- **Level 3:** Logs are protected from change and reviewed each cycle, together with the requirement 2 flags. Each review proves an alert fires and someone acts on it.

### Requirement 9. When in doubt, deny

**Rule.** If an agent's access can't be confirmed as allowed, because its identity, grant, approval or endpoint can't be checked, the action is denied rather than allowed by default.

- **Level 1:** The agent stops and asks when it can't confirm a key, grant, approval or endpoint. Tools are set to deny on error wherever they offer that setting. Coding agents run in a sandbox where their tool offers one.
- **Level 2:** The gateway denies when any of its checks can't run, including when the gateway itself is down. Agents have no direct path around it.
- **Level 3:** Deny behaviour is tested each review cycle, for example by taking the identity check offline and confirming calls are refused. Evidence is kept.

### Requirement 10. Anyone responsible can cut an agent off at once

**Rule.** The agent owner, the accountable executive or the security lead can cut off any agent's access at once, without approval. Cut-off covers its identity, keys and grants, and its sub-agents go with it.

- **Level 1:** Cut-off steps are written down for each agent and tested once on each.
- **Level 2:** One step at the gateway or identity system cuts the agent off everywhere.
- **Level 3:** A timed cut-off drill runs each review cycle, rotating so every agent is drilled within a year, with evidence kept.

## 5. Access patterns

Every grant uses one of these three patterns, and the grant record says which. A system can allow different patterns for different agents. Delete any pattern the organization won't allow.

- **Delegated identity** (section 2): the token is never wider than the principal's own rights. Logs show both the agent and the principal. Use it wherever the system supports it, above all for anything that writes, sends, buys or deletes.
- **Agent key** (section 2; Requirement 1): the system sees only the agent, so the grant is checked against the principal's rights when it is approved, and the agent's run log or the gateway log names the principal (Requirement 8).
- **Brokered sign-in** (section 2): AI built into an app the person already uses works this way too, inside their account. The system's logs show only the person, so the agent's run log is the record (Requirement 8).

A system that allows none of these is **closed to agents**: it gets no grant, and a technical block where it offers one. A system holding controlled data stays closed until the model endpoint and tools are approved for that data (Requirement 6).

**Choosing a pattern.** Ask these in order and stop at the first answer that settles it.

1. Is the data controlled, with no approved endpoint for it? The system stays closed.
2. Does the system take delegated tokens? Use delegated identity.
3. Can the system issue a key to the agent alone? Use agent key.
4. Is the principal there to approve each sign-in, can the agent act inside their account through a broker or a handed-over session, and does the system owner accept person-only logs? Use brokered sign-in.
5. Otherwise the system stays closed to agents.

High-impact actions follow Requirement 7 under every pattern.

## Annexes

- [Annex A. Self-check](annex-a-self-check.md)
- [Annex B. How-to](annex-b-how-to.md)
- [Annex C. Checklist](annex-c-checklist.md)
- [Annex D. Crosswalk to public frameworks (informative)](annex-d-crosswalk.md)
