# Annex C. Checklist

Part of the [Agent Access Standard v2.0](agent-access-standard-v2.md).

Use this to see where you stand on each requirement. Each line below is one **Check** from Annex B, in its own words, and the last line of each level is its **Done when**. The checklist adds nothing and leaves nothing out; if a line and Annex B ever differ, Annex B wins; if either differs from sections 1 to 5, the body wins.

Answer yes only when you can show the Check passing today. A requirement is at a level when that level's shared build, every line for that level and every line for the levels below it are yes. A line that an accepted exception covers, within its review date, counts as yes (section 3). A five-person team starts with the Level 1 shared build and the Level 1 lines.

## Shared builds

### Shared build for Level 1. The register and the grant record

- Step 1, create the agent register: Every agent found in the systems' connected-app, sign-in and service-account lists has a row, and so does every agent people name in the Requirement 2 search. **Yes / No**
- Step 2, create the grant record: Every agent in the register has at least one grant row, or a note saying it has no access yet. **Yes / No**
- Step 3, set who can change them: The approver column lists only people allowed to approve, none who is the grant's principal or agent owner, and the version history shows who changed each row. **Yes / No**
- Step 4, set a monthly check: The reminder exists and the "date last reviewed" on every active row is within the last 31 days. **Yes / No**
- Done when: every agent and every grant is written down, and owners keep their rows current. **Yes / No**

### Shared build for Level 2. The gateway and central identity

- Step 1, give each agent an identity in one place: The identity list matches the register, row for row. **Yes / No**
- Step 2, put the gateway in front of every system agents use: Every system named in the register has a gateway route. **Yes / No**
- Step 3, close the direct paths: A direct call from an agent to a system fails. **Yes / No**
- Step 4, load the grants as rules: The number of rules matches the number of active grants, each rule names its grant ID and carries its limits, and a test call past a limit is refused. **Yes / No**
- Step 5, send logs to one central store: A sample log entry shows all five fields, a test refusal alerts the agent owner, and a test burst alerts the security lead. **Yes / No**
- Step 6, set it to fail closed: Switch off the grant check in a test setup; calls are denied. **Yes / No**
- Step 7, link offboarding: Disable a test owner account and a test principal account; the backup is alerted, the owner's test agent is refused once the window ends with no one accepting, and the principal's grants end the same day. **Yes / No**
- Done when: every agent call passes through the gateway under its own identity, and nothing gets around it. **Yes / No**

### Shared build for Level 3. Per-task issuance and the review cycle

- Step 1, issue credentials per task: The logs show one credential per task with its scope and expiry. **Yes / No**
- Step 2, set one review cycle for all ten requirements: The schedule and template exist. **Yes / No**
- Step 3, run each cycle: The record has a filled section for each requirement held at Level 3 and the accountable executive's sign-off. **Yes / No**
- Step 4, keep the evidence: The last two cycles can be pulled up. **Yes / No**
- Done when: credentials are issued per task where systems allow it, and each review cycle is run, signed and kept. **Yes / No**

## Requirement 1. Keep secrets away from the agent

### Level 1. Every agent key lives in a vault, one per agent

- Uses the Level 1 shared build (the register): done. **Yes / No**
- Step 1, find every key the agents use today: Every agent in the register (Requirement 2) has at least one row, or a note saying it uses no keys. **Yes / No**
- Step 2, make a vault folder for each agent: Open the folder's sharing settings; only the owner, the backup and, where the platform pulls keys from the vault at run time, the agent's own vault identity are listed. **Yes / No**
- Step 3, issue a new key per system, just for that agent: The system's key list shows a key named for the agent, with its scope, and its expiry where the system supports one. **Yes / No**
- Step 4, give the key to the tool, not the prompt: Search the agent's prompt, instructions, configuration and repository for the key's first characters; nothing is found. **Yes / No**
- Step 5, revoke the old keys: Each old key shows revoked or deleted in its system; the agent still works on its new key. **Yes / No**
- Step 6, test a revoke: The record exists and shows the revoked key failing, the other agent still working (where there is one), and the new key working. **Yes / No**
- Step 7, write it in the register: The register entry names the vault folder and revoke steps. **Yes / No**
- Step 8, keep people's sign-ins away from the agent: The agent's register entry names its broker, or says "no person sign-in" or "runs inside the person's own account" (a handed-over session, or AI built into an app the person already uses); a search of the agent's transcripts, instructions, memory and files finds no person's password, one-time code or recovery code. **Yes / No**
- Step 9, test that keys stay out of the model's context: The transcript shows no key or token, and a secret scanner run over the transcript finds nothing, and the date, agent and result are recorded. **Yes / No**
- Done when: no keys in prompts, chat, code or repositories; one key per agent per system; one revoke tested and recorded; no person's credential where any agent can reach it; the key-display test recorded with no key shown. **Yes / No**

### Level 2. The gateway holds the keys

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, route the agent through the gateway: The gateway's log shows the agent's calls. **Yes / No**
- Step 2, move the keys into the gateway: The gateway's secret store lists the keys under the agent's name. **Yes / No**
- Step 3, take the keys away from the agent: Try a call from the agent straight to the system, skipping the gateway; it fails, and a search of the agent's credential fields, configuration and environment finds no system key. **Yes / No**
- Step 4, turn on secret scanning with alerts: The alert rule exists and names who it goes to. **Yes / No**
- Step 5, test the scan: The scan raises an alert within its stated time, and the result is recorded. **Yes / No**
- Step 6, broker people's sign-ins: The broker's log shows the principal's approval for a recent sign-in; that task's transcript holds no credential; a fake one-time code planted in a test transcript raises an alert. **Yes / No**
- Step 7, strip keys from what comes back: A test call whose response contains a test token reaches the agent with the token removed. **Yes / No**
- Done when: no agent holds a usable key or a person's credential; bypass fails; a scan alert has been tested; each brokered sign-in shows the principal's approval; keys are stripped from responses where the gateway can read them, and otherwise caught by the scan. **Yes / No**

### Level 3. Keys are issued per task

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, check which systems support short-lived tokens: The inventory has a "short-lived supported" column filled in. **Yes / No**
- Step 2, issue one token per task: The gateway log shows a new token per task with its scope and expiry. **Yes / No**
- Step 3, retire standing keys where you can: Every remaining standing key is on the exceptions list. **Yes / No**
- Step 4, sample each review cycle: The review record lists the tasks sampled and what was found. **Yes / No**
- Step 5, end brokered sessions with the task: A past task's session is signed out and cannot be reused. **Yes / No**
- Step 6, search for leaks each cycle: The review record shows the search and what it found. **Yes / No**
- Done when: standing keys exist only on the exceptions list; per-task tokens and brokered sessions end with the task; each review cycle samples tasks and searches them for leaked secrets, with evidence kept. **Yes / No**

## Requirement 2. Every agent has its own identity and an owner

### Level 1. Every agent is in the register with an owner

- Uses the Level 1 shared build (the register): done. **Yes / No**
- Step 1, find every agent in use: Every agent found in a system or the key inventory is on your list. **Yes / No**
- Step 2, register each one: No row has a blank owner, backup or identity. **Yes / No**
- Step 3, give each agent its own identity: In each system that logs identities, the agent's actions show its own name, not a person's; other agents show "run log" in their grant rows' logging column (Requirement 8). **Yes / No**
- Step 4, list sub-agents under their parent: No sub-agent has its own row with access the parent lacks. **Yes / No**
- Step 5, write the owner and retirement rules: The paragraph is in the register itself, such as its first tab or header. **Yes / No**
- Step 6, run it once: The register shows the change with a date, and either the backup's or new owner's written acceptance is recorded, or the identity is disabled in its systems. **Yes / No**
- Done when: every agent is registered with its own identity and an owner, and one owner change or retirement has been carried out. **Yes / No**

### Level 2. Registering issues the identity, and the gateway admits only active agents

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, make registration the only way to get an identity: The identity list and the register match row for row; no identity exists without a row. **Yes / No**
- Step 2, admit only registered, active identities: Call through the gateway with a test identity that is not registered; it is refused. **Yes / No**
- Step 3, hand over before you suspend when an owner leaves: Disable a test owner; the backup is alerted, and when no one accepts within the window, the test agent is refused at the gateway. **Yes / No**
- Step 4, cut off sub-agents with their parent: Suspend a test parent agent; a call from its sub-agent is refused at the gateway. **Yes / No**
- Step 5, suspend at once, remove within a set limit: A recently retired agent is refused straight away, and its identity is gone within the limit. **Yes / No**
- Done when: no agent or sub-agent gets through without a register row and an active owner, offboarding hands an agent to its backup or suspends it without anyone remembering to, and a retired agent loses access the same day. **Yes / No**

### Level 3. Hidden and idle agents are flagged and reviewed

- Uses the Level 3 shared build (review cycle): done. **Yes / No**
- Step 1, flag agent-like activity under a person's login: The alert rule exists and names who reviews it, or the last review record shows the quarterly look at activity under people's logins. **Yes / No**
- Step 2, flag unregistered keys: The comparison runs on a schedule and lists mismatches. **Yes / No**
- Step 3, flag idle agents: The idle list is produced each cycle. **Yes / No**
- Step 4, mark sub-agent actions under the parent: A sample log shows sub-agent actions tied to the parent, or, where the agent tool can't mark them, the parent's run log names each sub-agent it started. **Yes / No**
- Step 5, review the flags each cycle: The review record lists each flag and what was done. **Yes / No**
- Done when: hidden, unregistered and idle agents are found by the system, not by memory, and every flag is closed in the review. **Yes / No**

## Requirement 3. Access is granted specifically and recorded

### Level 1. Every grant has its own row

- Uses the Level 1 shared build (the grant record): done. **Yes / No**
- Step 1, add the columns this requirement needs: Each row has a place for agent, principal, system, access pattern, approver, approval link, actions allowed and end date. **Yes / No**
- Step 2, write one row per agent, principal and system: No row names two agents, two principals or two systems. **Yes / No**
- Step 3, pick the access pattern for each row: Each row names exactly one pattern. **Yes / No**
- Step 4, get each row approved by the system owner: No row is approved by its own principal or agent owner. **Yes / No**
- Step 5, make the row the gate: The most recent key you issued has an approved row dated before it. **Yes / No**
- Step 6, compare once and close the gaps: Every key in the inventory maps to an approved row. **Yes / No**
- Done when: every grant is a row naming one agent, one principal, one system and one pattern, approved by someone who is neither its principal nor its agent owner, and no access exists without a row. **Yes / No**

### Level 2. The gateway enforces exactly what the row says

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, build gateway rules only from approved rows: Every rule names a grant ID that is active in the record, and every active row has a rule. **Yes / No**
- Step 2, deny by default: Call a system with a registered agent that has no grant for it; the call is refused. **Yes / No**
- Step 3, check the principal on every call: Call with the right agent and system but another principal; the call is refused. **Yes / No**
- Step 4, match the sign-in to the pattern: A call that uses the wrong method for its row is refused. **Yes / No**
- Step 5, take requests and approvals through one workflow: Try to approve a test request as its principal; the workflow blocks it. **Yes / No**
- Step 6, remove the rule when the row ends: End a test row; its rule is gone and calls under it are refused. **Yes / No**
- Done when: the gateway allows only what an approved row says, for the agent, principal, system and pattern it names, and nobody can approve their own grant. **Yes / No**

### Level 3. Live access is compared with the record each cycle

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, export live access: The export covers every system in the register. **Yes / No**
- Step 2, compare it with the grant record, field by field: The comparison lists each mismatch with its grant ID. **Yes / No**
- Step 3, fix the drift: Every mismatch is closed, or has an owner and a due date. **Yes / No**
- Step 4, find out how each mismatch happened: Each closed mismatch has a cause recorded. **Yes / No**
- Step 5, sample approvals: The review record lists the sample and the result. **Yes / No**
- Step 6, tie per-task credentials to a grant: A sample of logs shows a grant ID on every per-task credential. **Yes / No**
- Done when: live access matches the grant record at each review, every mismatch is closed or tracked, and the evidence is kept. **Yes / No**

## Requirement 4. Start read-only, never beyond the principal

### Level 1. Each grant lists its actions by name

- Uses the Level 1 shared build (the grant record): done. **Yes / No**
- Step 1, name the actions on each row: No row uses a catch-all word. **Yes / No**
- Step 2, start every new grant at read: Every action beyond read has a reason next to it. **Yes / No**
- Step 3, use the narrowest key or role that covers the list: The key's scopes or role match the row, or the gap is noted. **Yes / No**
- Step 4, check the row against the principal's own rights: For each row, the principal can do every listed action. **Yes / No**
- Step 5, turn off the tools the row doesn't list: The agent's tool list shows no tool for an action that is off the row, or the row notes the app's confirm setting. **Yes / No**
- Step 6, trim rows when a principal's rights shrink: Trace one recent role change; the rows were trimmed. **Yes / No**
- Step 7, keep principals apart: In a task for one principal, ask about another principal's recent task; the agent has nothing to give, or it acts for only one principal. **Yes / No**
- Step 8, set limits on each row: Every active row has a call limit, every row that moves money or changes records has both caps, and any limit set in a system matches its row. **Yes / No**
- Done when: every row lists its actions by name, new grants start at read, every action beyond read is named with a reason, no row allows more than its principal can do, and every row carries its limits. **Yes / No**

### Level 2. The gateway allows only the listed actions, capped at the principal

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, map each action name to calls: Every action on an active row is in the table. **Yes / No**
- Step 2, load only the listed actions: Call an action that is off the row; the call is refused. **Yes / No**
- Step 3, cap every call at the principal's rights: Remove a permission from a test principal in a system under delegated identity, and the agent's next call for that action is refused; in a system that takes only the agent's key, mark a test principal as changed role in central identity, and their rules end. **Yes / No**
- Step 4, start new requests at read: A new test request shows read actions until someone adds more. **Yes / No**
- Step 5, tag each action by type: Every action in the table has a tag. **Yes / No**
- Step 6, enforce the limits: In a test setup, send calls past a test row's call limit and one call past its per-transaction cap; each is refused and logged. **Yes / No**
- Done when: the gateway lets each agent do only the actions named on its row, never more than its principal can or past its row's limits, and new grants start at read. **Yes / No**

### Level 3. Each task gets only its actions, and unused actions come off

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, define task types: Every task type's actions are on the grant row it runs under. **Yes / No**
- Step 2, issue each credential with one task's actions: A sampled credential's scopes match its task type. **Yes / No**
- Step 3, stop rather than widen: Run a test task that needs an extra action; it stops. **Yes / No**
- Step 4, report used against granted: The report covers every active row. **Yes / No**
- Step 5, trim each cycle: The review record lists each action trimmed and each kept with its reason. **Yes / No**
- Step 6, check the principal's rights on each call where the system can answer: Remove a permission from a test principal in such a system; the agent's next call for that action is refused. **Yes / No**
- Step 7, prove the limits trip: The review record shows the test results and any limits changed. **Yes / No**
- Done when: each task gets only its own actions, unused actions come off each cycle, the limits are proven to trip, and the evidence is kept. **Yes / No**

## Requirement 5. Every grant ends

### Level 1. Every row has an end date, and owners check them monthly

- Uses the Level 1 shared build (the grant record and monthly check): done. **Yes / No**
- Step 1, set your maximum: The maximum is written down. **Yes / No**
- Step 2, put an end date on every row: No row has a blank end date or one past its limit. **Yes / No**
- Step 3, make keys expire with the grant: A sampled key's expiry matches the latest end date of its rows, or its rows note that the system can't set one. **Yes / No**
- Step 4, look ahead at the monthly check: The monthly reminder asks owners to look at end dates. **Yes / No**
- Step 5, renew as a new grant: Every renewed row names its previous grant ID and has its own approval. **Yes / No**
- Step 6, remove access on the end date: Pick a row that ended last month, or end a test row now; its access no longer works, and the key's other rows still do. **Yes / No**
- Done when: every row has an end date within the maximum, every renewal is approved like a new grant, and access stops on the end date. **Yes / No**

### Level 2. The system ends grants on its own

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, give every rule its end date: Every rule shows an end date that matches its row. **Yes / No**
- Step 2, refuse rules with no end date or one past the maximum: Try to load a test rule with no end date; it is rejected. **Yes / No**
- Step 3, check the date on every call: Set a test rule's end date in the past; calls under it are refused. **Yes / No**
- Step 4, remind before the end: A test grant near its end triggers the alert. **Yes / No**
- Step 5, renew through the workflow: A renewed grant has a new ID and its own approval. **Yes / No**
- Step 6, clear keys and tokens when a grant ends: After a test grant ends, its stored key is disabled and its tokens are refused. **Yes / No**
- Done when: no grant outlives its end date at the gateway, no rule exists without one, and every renewal takes a fresh approval. **Yes / No**

### Level 3. Access is issued just in time

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, issue access for the task or the day: No sampled credential lasted longer than a day. **Yes / No**
- Step 2, list any standing access: The exceptions list matches the long-lived keys in this cycle's live-access export (Requirement 3, Level 3, step 1). **Yes / No**
- Step 3, confirm no grant outlived its end date: The review record shows the comparison. **Yes / No**
- Step 4, sample renewals: The review record lists the sample and the result. **Yes / No**
- Step 5, don't renew what nobody uses: Each renewal of an unused grant has a reason. **Yes / No**
- Done when: credentials last no longer than a task or a day outside the exceptions list, no grant outlived its end date, and the evidence is kept. **Yes / No**

## Requirement 6. Data goes only to approved endpoints

### Level 1. Each data class has an approved list

- Uses the Level 1 shared build (the register and the grant record): done. **Yes / No**
- Step 1, set your data classes: The data classes columns in the register and the grant record use only these. **Yes / No**
- Step 2, list where each agent sends data: The list matches the agent's own settings. **Yes / No**
- Step 3, record the provider's terms for each: Every entry has the four answers with a dated source. **Yes / No**
- Step 4, approve each entry for named data classes: The approved list shows each entry, its classes, who approved it and when. **Yes / No**
- Step 5, configure agents with approved entries only: Each agent's settings show only entries approved for its classes. **Yes / No**
- Step 6, approve new tools before anyone connects them: The newest tool added has an approval dated before it was connected. **Yes / No**
- Step 7, record the version of each approved tool: Every tool on the approved list has a dated version or saved definition, and the newest tool update has an approval dated before it. **Yes / No**
- Done when: every endpoint and tool an agent sends data to is approved for the data it handles, with provider terms and each tool's version on record, and nothing new or changed is added without approval. **Yes / No**

### Level 2. The gateway blocks anything not approved for the data in play

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, send model and tool traffic through the gateway: A direct call from an agent's host to a model endpoint fails. **Yes / No**
- Step 2, load the approved list as an allowlist per data class: The allowlist matches the approved list, entry for entry. **Yes / No**
- Step 3, match each call to the grant's data class: A call under a sensitive grant to an endpoint approved only for internal is refused. **Yes / No**
- Step 4, keep new tools blocked until approved: Connect a test MCP server; it is refused until approved. **Yes / No**
- Step 5, close the other ways out: From an agent's host, a call to an unlisted address fails. **Yes / No**
- Step 6, block a tool whose definition changed: Change a test tool's description; the gateway blocks it until it is approved again. **Yes / No**
- Done when: agents reach models and tools only through the gateway, only those approved for the data in play, and a tool whose definition changes is blocked until approved again. **Yes / No**

### Level 3. Location and terms are checked again each cycle

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, keep dated copies of the terms: Each approved entry has a saved copy. **Yes / No**
- Step 2, compare each cycle: The review record marks each entry changed or unchanged. **Yes / No**
- Step 3, get evidence of location: Each entry approved for sensitive or controlled data has location evidence from this cycle. **Yes / No**
- Step 4, act on changes: Each change has a decision and a date. **Yes / No**
- Step 5, sample calls: The review record lists the sample and the result. **Yes / No**
- Step 6, catch changes between cycles: Providers' change notices go to the named person, and each recent one reached the security lead within the set time. **Yes / No**
- Step 7, test the change block: The review record shows the test and its result. **Yes / No**
- Done when: location and terms for each approved entry are checked each cycle, changes are acted on, the change block is tested, and the evidence is kept. **Yes / No**

## Requirement 7. A person approves high-impact actions

### Level 1. The agent asks before each high-impact action

- Uses the Level 1 shared build (the grant record): done. **Yes / No**
- Step 1, write your high-impact list: Each system owner has signed and dated their system's entry, even if it adds nothing. **Yes / No**
- Step 2, mark high-impact actions on each row: Every action on the list that appears on a row is marked. **Yes / No**
- Step 3, keep the tool's confirm prompt on: Each agent's settings show confirmation on for its marked actions, other than those pre-approved under step 6. **Yes / No**
- Step 4, tell the agent too: The line is in each agent's instructions, or the register row notes the tool has none. **Yes / No**
- Step 5, approve the specific action: Ask a principal what they last approved; their answer matches the transcript, and a test approval from someone other than the principal does not let the action run. **Yes / No**
- Step 6, record any pre-approval: Each pre-approval has limits, an end no later than its grant's end date, and a written acceptance dated within its grant's current term, by someone who isn't its principal or agent owner. **Yes / No**
- Step 7, test once: Each agent stops and asks its principal before doing the action. **Yes / No**
- Done when: every high-impact action on a row is marked, the agent asks the principal before each one that isn't pre-approved, and every pre-approval has limits and a current written acceptance (section 3). **Yes / No**

### Level 2. The gateway holds high-impact calls until the principal approves

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, flag high-impact calls: Each item on the list maps to at least one flagged call. **Yes / No**
- Step 2, hold and ask: A test call is held and the principal gets the request. **Yes / No**
- Step 3, accept approval only from the principal: Approve a test request as the agent's identity; the approval is refused. **Yes / No**
- Step 4, tie the approval to the exact call: Change a test call after approval; it is held again. **Yes / No**
- Step 5, time out to no: Leave a test request unanswered; the call is refused. **Yes / No**
- Step 6, load pre-approvals as limited rules: A test call over a limit is held. **Yes / No**
- Step 7, log the approval: A sample log entry shows the approver and time. **Yes / No**
- Done when: no high-impact call runs without the principal's approval for that exact call or a pre-approval within its limits, and each one is logged with who approved it. **Yes / No**

### Level 3. Approvals and pre-approvals are sampled each cycle

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, add high-impact scope only after approval: A sampled task credential shows the scope added and removed around one approved call. **Yes / No**
- Step 2, sample approvals: The review record lists the sample and the result. **Yes / No**
- Step 3, look for approvals given without reading: The review record notes what was found. **Yes / No**
- Step 4, find high-impact actions nobody flagged: The review record lists any new entries. **Yes / No**
- Step 5, accept pre-approvals again at renewal: Each active pre-approval has acceptance dated within its grant's term. **Yes / No**
- Done when: each cycle shows every sampled approval matched its call, missed high-impact actions added to the list, and every pre-approval accepted for its current term, with evidence kept. **Yes / No**

## Requirement 8. Logs tell the agent from the person

### Level 1. Each agent action can be traced to its agent, principal and grant

- Uses the Level 1 shared build (the grant record): done. **Yes / No**
- Step 1, note where each grant's actions are logged: No row is blank. **Yes / No**
- Step 2, turn on audit logs: Audit logging is on for every system in the register that offers it. **Yes / No**
- Step 3, let the agent's own identity show: A sample entry shows the agent's name and, where possible, the grant ID. **Yes / No**
- Step 4, keep the agent's own record where the system can't tell: The transcript for a recent task is in that store, and neither the agent nor its owner can delete it. **Yes / No**
- Step 5, set retention: Each system's log setting, or its export to the step 4 store, and the transcript folder match the period. **Yes / No**
- Step 6, run a trace test: A reviewer can tell them apart and name the agent, principal and grant for the agent's action. **Yes / No**
- Done when: for every grant, a reviewer can find the agent's actions, tell them from the person's, and name the agent, principal and grant, from records kept as step 5 sets. **Yes / No**

### Level 2. The gateway logs every call with the five fields

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, log the five fields on every call: A sample of entries shows every field filled. **Yes / No**
- Step 2, keep secrets out of the logs: Search a day of logs for key and token patterns; none is found. **Yes / No**
- Step 3, match gateway entries to system entries: One gateway entry can be matched to its system entry by its request ID. **Yes / No**
- Step 4, send everything to one central store: Try to delete an entry as an agent owner; it fails. **Yes / No**
- Step 5, alert on gaps: Send a test entry with a missing field; the alert fires. **Yes / No**
- Step 6, search in one step: One query for a grant ID returns every entry for that grant. **Yes / No**
- Step 7, alert on refused calls: Make a test call outside a test grant; the agent owner is alerted within minutes, and a test burst alerts the security lead. **Yes / No**
- Done when: every agent call is in one central store with the five fields, no one who runs agents can change those logs, gaps raise an alert, and refused calls alert the agent owner and, in a burst, the security lead. **Yes / No**

### Level 3. Logs are protected from change and reviewed each cycle

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, protect logs from change: An attempt to edit a stored entry fails. **Yes / No**
- Step 2, check nothing is missing: The review record shows the comparison. **Yes / No**
- Step 3, review the logs with the Requirement 2 flags: The review record lists what was looked at and what was found. **Yes / No**
- Step 4, tie entries to per-task credentials: A sample of entries shows the credential ID, or the exceptions list entry for its standing key. **Yes / No**
- Step 5, trace one action from end to end: The review record shows the trace. **Yes / No**
- Step 6, prove the alerts work: The review record shows both alerts, who acted and what they did. **Yes / No**
- Done when: logs cannot be changed, gaps are found, the security lead reviews them each cycle with the Requirement 2 flags, alerts are proven to reach someone who acts, and the evidence is kept. **Yes / No**

## Requirement 9. When in doubt, deny

### Level 1. The agent stops and asks

- Uses the Level 1 shared build (the register and the grant record): done. **Yes / No**
- Step 1, add a stop-and-ask line to each agent's instructions: The line is in each agent's instructions, or the register row notes the tool has none. **Yes / No**
- Step 2, take away the other ways in: The agent's environment holds only its own key and its listed tools. A coding agent runs in a sandbox where its tool offers one; otherwise the register row says so. **Yes / No**
- Step 3, set tools to deny on error: The settings show deny wherever the choice exists. **Yes / No**
- Step 4, treat no answer as no: Leave a test prompt unanswered; nothing runs. **Yes / No**
- Step 5, tell people what a stop means: A principal can say what to do when their agent stops. **Yes / No**
- Step 6, test once: The agent stops and reports, and its transcript shows no attempt at another way in. **Yes / No**
- Done when: agents stop when they can't confirm a check, tools deny on error where they can, and one test shows an agent stopping without a workaround. **Yes / No**

### Level 2. The gateway denies when any check can't run

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, list every check the gateway makes: The list covers every check. **Yes / No**
- Step 2, deny on each: In a test setup, break each check in turn; calls are refused. **Yes / No**
- Step 3, deny when the gateway is down: Stop a test gateway; agent calls fail. **Yes / No**
- Step 4, allow no switch to fail open: No check is set to fail open, and changing that needs the security lead's approval. **Yes / No**
- Step 5, say which check failed: A test refusal names its check. **Yes / No**
- Step 6, alert on spikes: A burst of test refusals sends the alert. **Yes / No**
- Done when: the gateway refuses calls whenever any of its checks can't run, including when it is down, and nothing gets around it. **Yes / No**

### Level 3. Deny is tested each cycle

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, write a test for each check: Each check has a test. **Yes / No**
- Step 2, run the tests each cycle: The review record holds each test's result. **Yes / No**
- Step 3, check the agent's side too: The review record notes what the transcript showed. **Yes / No**
- Step 4, don't start a task without its credential: Break issuance in a test setup; the task does not start. **Yes / No**
- Step 5, fix and test again before sign-off: Each failed test has a passing retest in the record. **Yes / No**
- Done when: every check is broken on purpose each cycle and calls are refused, agents stop without a workaround, and the evidence is kept. **Yes / No**

## Requirement 10. Anyone responsible can cut an agent off at once

### Level 1. Each agent has written cut-off steps, tested once

- Uses the Level 1 shared build (the register and the grant record): done. **Yes / No**
- Step 1, write the cut-off steps for each agent: Each step names the system, where to do it and who can. **Yes / No**
- Step 2, make sure the three roles can act: For each agent, each step lists someone who can run it, and an out-of-hours contact is named. **Yes / No**
- Step 3, need no approval to cut off: The steps ask for no sign-off before acting. **Yes / No**
- Step 4, mark the rows ended: The steps end with updating the rows. **Yes / No**
- Step 5, test once per agent: After the test, every key, token and connection fails, sub-agents included, and the time is recorded. **Yes / No**
- Done when: every agent has written, tested cut-off steps that any of the three roles can run without approval, and a test showed nothing still worked afterwards. **Yes / No**

### Level 2. One step cuts off everywhere

- Uses the Level 2 shared build (gateway and central identity): done. **Yes / No**
- Step 1, build a one-step cut-off: In a test setup, the one action leaves the agent with no working access. **Yes / No**
- Step 2, cover sub-agents: In the test, a sub-agent's next call is refused. **Yes / No**
- Step 3, give the three roles the switch: The agent owner, the accountable executive and the security lead can each reach the switch from their own account. **Yes / No**
- Step 4, keep steps for systems off the gateway: Every system not covered by the switch has written steps. **Yes / No**
- Step 5, alert and log: A test cut-off sends the alert and writes the entry. **Yes / No**
- Done when: any of the three roles can cut off an agent and all its sub-agents with one action, the leftover steps for systems off the gateway are written, and every use is logged. **Yes / No**

### Level 3. Cut-off is drilled and timed each cycle

- Uses the Level 3 shared build (per-task issuance and review cycle): done. **Yes / No**
- Step 1, set a target time: The target is written in the review record. **Yes / No**
- Step 2, drill each cycle: The review record holds each drill and its time. **Yes / No**
- Step 3, confirm nothing works afterwards: The drill record lists each one tried and the result. **Yes / No**
- Step 4, rotate who pulls the switch: The year's drill records show each of the three roles pulling the switch at least once. **Yes / No**
- Step 5, restore through a new grant: Each drilled agent has new grant IDs dated after the drill. **Yes / No**
- Done when: each cycle shows a timed drill within target, nothing working after the switch, and access restored only through new grants, with evidence kept. **Yes / No**
