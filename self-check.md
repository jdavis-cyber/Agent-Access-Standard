# Self-check

From [Annex A](standard/annex-a-self-check.md) of the [Agent Access Standard v2.0](standard/agent-access-standard-v2.md). Tick each line that is true today.

A quick self-assessment, about 10 minutes, that finds your starting point. It is not a certification or an audit.

- **Scope:** answer for every AI agent you run, including sub-agents, not just your best one.
- **Levels stack:** pick the highest level where every lower level is also true.
- **Partial:** if an answer is true for only some agents, pick the lower one.
- **Not sure** counts as "Not yet".
- **Result:** a level per requirement, not an overall score. Start the how-to (Annex B) where your answers are lowest. The requirement number finds the matching crosswalk row (Annex D).

**Q1. Secrets (Requirement 1): how do agents get their keys, and do they ever see a person's sign-in?**

- [ ] Not yet: keys sit in prompts, code or shared files, or agents are given people's passwords or codes.
- [ ] Level 1: keys are in a vault or password manager, one per agent, given to the tool and never the prompt, and can be revoked. No agent is given a person's password, one-time code or authenticator; an agent that must act inside a person's account uses brokered sign-in; and a test shows keys never reach the model's context.
- [ ] Level 2: a gateway or broker adds keys at call time and fills people's sign-ins after they approve, so the agent sees neither; a secret scan checks prompts and logs.
- [ ] Level 3: keys are short-lived and issued per task, where the system supports it.

**Q2. Identity (Requirement 2): can you list every agent, including sub-agents, and its owner?**

- [ ] Not yet: no, or agents run under people's logins.
- [ ] Level 1: a register lists each agent, its own identity, its owner, purpose, model provider and systems. Sub-agents run under their parent. Each agent has a backup owner who takes it over when the owner leaves; an agent no one accepts in time is suspended, and a retired agent is removed and its identity revoked.
- [ ] Level 2: registering issues the identity, only registered, active agents get through, and offboarding a person hands their agents to the backups and suspends any that no one accepts in time, automatically.
- [ ] Level 3: agent-like activity under a person's login, unregistered keys and idle agents are flagged and reviewed each cycle, and sub-agent actions are marked under the parent where the agent tool supports it.

**Q3. Grants (Requirement 3): is each agent's access written down?**

- [ ] Not yet: no.
- [ ] Level 1: yes, as specific grants in a record: one row per grant naming the agent, principal, system, access pattern, permitted actions, limits, data classes, end date and who approved.
- [ ] Level 2: each grant is a rule the gateway enforces, one per grant ID; no row, no access.
- [ ] Level 3: live access is compared with the record each review cycle, drift is fixed, and evidence is kept.

**Q4. Least access (Requirement 4): how much can agents do?**

- [ ] Not yet: whatever their person can.
- [ ] Level 1: each grant lists allowed actions by name, starting read-only and never beyond the principal's rights; anything unlisted is not allowed, tools run read-only where they offer it, and a shared agent keeps each principal's data, memory and files apart; each grant also sets a call limit and, where the agent moves money or changes records, per-transaction and daily caps.
- [ ] Level 2: the gateway allows only listed actions; where a system takes them, sign-in tokens that name both the agent and the principal cap the agent at the principal's rights, and elsewhere each grant is checked against the principal's rights at approval and ends when the principal leaves or changes role; the gateway also enforces each grant's call limit and caps.
- [ ] Level 3: permissions are issued per task and expire, and each review trims actions that went unused and proves the limits trip.

**Q5. Expiry (Requirement 5): do grants end?**

- [ ] Not yet: no.
- [ ] Level 1: each grant has an end date within 90 days, or an organization-defined value (P1), and the agent owner checks expiring grants monthly and removes expired access.
- [ ] Level 2: grants expire automatically, and renewal is a new approval.
- [ ] Level 3: access is granted just in time, for the task, or for the day where a system can't issue it per task, and each review confirms no grant outlived its end date.

**Q6. Endpoints (Requirement 6): where can agent data go?** This is about where your data goes, not what the agent can reach.

- [ ] Not yet: anywhere, or you haven't defined data classes.
- [ ] Level 1: an approved list of model endpoints and tools per data class, based on provider terms, that records the version of each tool approved, and agents are configured only with listed ones.
- [ ] Level 2: the gateway blocks any endpoint or tool not approved for the grant's data class, and a new tool, or an approved tool whose definition changes, stays blocked until approved.
- [ ] Level 3: provider location and terms are rechecked each cycle, with evidence kept, and a test shows a changed tool definition is blocked.

**Q7. Approvals (Requirement 7): do high-impact actions need a person?** High-impact means sending outside the organization, buying or paying, deleting, changing access, or anything hard to undo.

- [ ] Not yet: no.
- [ ] Level 1: the grant lists its high-impact actions, and the principal approves each one using the tool's confirm prompt. Any standing pre-approval is accepted by the accountable executive and recorded, ends with its grant, and is accepted again at renewal.
- [ ] Level 2: the gateway holds each high-impact call until the principal approves it, and records who approved and when.
- [ ] Level 3: approvals and pre-approvals are sampled and reviewed each cycle, with evidence kept.

**Q8. Logs (Requirement 8): can you tell the agent's actions from the person's?**

- [ ] Not yet: no.
- [ ] Level 1: the agent acts under its own identity wherever the system logs identities; where it can't, its run log names the agent, principal and grant, and is kept where neither the agent nor its owner can delete it. Keep them for your retention period, or at least 12 months if you have none.
- [ ] Level 2: the gateway logs every call to one central store that agents and their owners can't change or delete, with five fields: agent, principal, grant ID, action and permissions used (scopes); it alerts the agent owner at once on any refused call, and the security lead on a burst.
- [ ] Level 3: logs are protected from change and reviewed each cycle with the Requirement 2 flags, and a test shows an alert fires and someone acts on it.

**Q9. Deny (Requirement 9): what happens when a check fails or is unclear?**

- [ ] Not yet: it carries on.
- [ ] Level 1: the agent stops and asks, and tools are set to deny on error wherever they offer that setting, and coding agents run in a sandbox where their tool offers one.
- [ ] Level 2: the gateway fails closed, even when it is down, with no way around it.
- [ ] Level 3: a deny test runs each cycle, with evidence kept.

**Q10. Cut-off (Requirement 10): can you cut an agent off fast?**

- [ ] Not yet: unsure how, or it needs approval first.
- [ ] Level 1: the agent owner, accountable executive or the security lead can cut off any agent without approval. The steps are written down for each agent and tested once on each.
- [ ] Level 2: one step at the gateway or identity system cuts the agent and its sub-agents off everywhere.
- [ ] Level 3: a timed cut-off drill runs each cycle, rotating so every agent is drilled within a year, with evidence kept.
