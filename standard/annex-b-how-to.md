# Annex B. How-to

Part of the [Agent Access Standard v2.0](agent-access-standard-v2.md).

Format: for each requirement and level, implementation steps (where to look, what to do, how to check), then suggested evidence in three kinds: Examine (things to look at), Interview (who to ask, what to ask), Test (something you run).

Each requirement's rule and levels are in section 4; this annex only shows how to meet them.

Tools are named generically; use whatever you already have.

## Shared builds

Three things every requirement uses. Build each once, at the level you are working toward, then reuse it.

Annex B also names three working roles that section 3 doesn't list: the **gateway owner**, who runs the gateway; the **identity admin**, who runs agent identities; and the **reviewer**, named for each review cycle. In a small team, the security lead often holds the first two.

These three roles carry out work only. Every approval and every acceptance of risk stays with the section 3 roles.

**Small-team role layout.** Two people: person A is accountable executive, AI governance lead and system owner for the systems B's agents use; person B is security lead and system owner for the systems A's agents use. Each approves the other's grants and accepts the other's pre-approvals and exceptions.

Five people: the founder is accountable executive; one person is security lead (and gateway owner at Level 2); one is AI governance lead; system owners are whoever administers each tool; everyone may be an agent owner or principal.

### Shared build for Level 1. The register and the grant record

**Implementation**

1. **Create the agent register.** One sheet or table, one row per agent.

   Columns: agent name, identity, owner, backup, purpose, model provider, systems it touches, data classes it handles, status (active, suspended, cut off or retired), where its keys live, how to revoke them, how it gets into a person's account (its broker, "no person sign-in" or "runs inside the person's own account"), notes, including any entry on the exceptions list, date registered, date last reviewed.

   List each sub-agent under its parent.

   **Check:** every agent found in the systems' connected-app, sign-in and service-account lists has a row, and so does every agent people name in the Requirement 2 search.

2. **Create the grant record.** One row per grant. Columns: grant ID, agent, principal, system, access pattern, logging (system audit log, agent run log, or both), actions allowed, limits (a call limit, plus per-transaction and daily caps where the agent moves money or changes records), data classes, approver, approval date, start date, end date.

   Keep one exceptions list beside them for anything that can't fully meet this standard: what, the reason, an owner, the acceptance and a review date (section 3). Every exception named anywhere in this annex goes on this list, even when a register row, grant row or inventory also notes it.

   **Check:** every agent in the register has at least one grant row, or a note saying it has no access yet.

3. **Set who can change them.** Owners can read their own rows and update contact details. The approved fields are locked: changing the agent, principal, system, access pattern, actions, limits, data classes or end date is a new row, approved again, by the approvers section 3 names. **Check:** the approver column lists only people allowed to approve, none who is the grant's principal or agent owner, and the version history shows who changed each row.
4. **Set a monthly check.** Each agent owner checks their rows once a month, updates status, and looks ahead at end dates (Requirement 5, Level 1, step 4). **Check:** the reminder exists and the "date last reviewed" on every active row is within the last 31 days.

**Done when:** every agent and every grant is written down, and owners keep their rows current.

**Operating details**

- **Roles:** The AI governance lead owns the register and reviews it (section 3). The security lead owns the grant record. Agent owners keep their own rows current.
- **Exceptions:** Nothing skips registration. A grant needed urgently is approved in writing by the accountable executive, or a delegate they name in writing, never for their own use, and entered in the grant record within one working day, with an end date no more than 3 days away, or an organization-defined value (P2).
- **If it fails:** A row not checked at the monthly check gets a reminder to its owner. Two missed months and the agent is suspended until the owner updates it.
- **Records:** The version history of the register and grant record; most spreadsheet and table tools keep this. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the register and grant record; their sharing settings; the "date last reviewed" column.
- **Interview:** an agent owner. Ask them to name their agents and what each is allowed to do. The answer matches the rows.
- **Test:** pick an agent you can see running (in a tool list, a log or a chat) and find its row and grants.

**Small-team version.** One spreadsheet with two tabs. About an hour to set up.

### Shared build for Level 2. The gateway and central identity

**Implementation**

1. **Give each agent an identity in one place.** Use your existing identity system (single sign-on or directory) or the gateway's own. Create one identity per registered agent, named for the agent and linked to its owner. **Check:** the identity list matches the register, row for row.
2. **Put the gateway in front of every system agents use** (see Gateway in section 2). **Check:** every system named in the register has a gateway route.
3. **Close the direct paths.** Use network rules, system allowlists or key removal so systems accept agent calls only from the gateway. **Check:** a direct call from an agent to a system fails.
4. **Load the grants as rules.** One gateway rule per active grant ID, carrying the grant's actions and limits. The gateway counts each grant's calls over the limit's period and adds up amounts per transaction and per day; a call past a limit is refused and logged. **Check:** the number of rules matches the number of active grants, each rule names its grant ID and carries its limits, and a test call past a limit is refused.
5. **Send logs to one central store** with the five fields: agent, principal, grant ID, action, permissions used (scopes). Set two alerts on the refusals in it: any refused call alerts the agent owner at once, and a burst of refusals for one agent, above a set threshold (by default 10 refusals in 5 minutes, or an organization-defined value; P3), alerts the security lead. **Check:** a sample log entry shows all five fields, a test refusal alerts the agent owner, and a test burst alerts the security lead.
6. **Set it to fail closed.** If any check can't run, or the gateway is down, the call is denied. **Check:** switch off the grant check in a test setup; calls are denied.
7. **Link offboarding.** When an owner leaves the identity system, their agents are handed over or suspended as Requirement 2, Level 2 sets. When a principal leaves, the gateway ends their grants the same day. **Check:** disable a test owner account and a test principal account; the backup is alerted, the owner's test agent is refused once the window ends with no one accepting, and the principal's grants end the same day.

**Done when:** every agent call passes through the gateway under its own identity, and nothing gets around it.

**Operating details**

- **Roles:** The gateway owner runs the gateway and its rules. The identity admin runs agent identities. The security lead owns the central log store and its alerts.
- **Exceptions:** Set up one emergency access path: a grant limited to hours, approved in writing by the accountable executive or their written delegate, never for their own use, logged with a reason, that expires on its own and is reviewed the next working day. Any credential for it is sealed in the vault, and using it alerts the security lead. A vendor-run agent that can't pass through the gateway is an exception, accepted in writing by the accountable executive and put on the exceptions list with the systems that can't sit behind the gateway (Requirement 1, Level 2). For it: only an admin can connect it, through the system's own app approval; the system's own access settings carry the grant's actions, limits and end date; its high-impact actions use the system's or vendor's confirm settings; its activity log is exported to the central store; cut-off is removing its app connection in each system; and its register row records what the vendor says its agent does when a check fails. An agent on a person's own device that can't pass through the gateway, such as a coding agent in an editor, is an exception on the same terms. For it: it reaches keys only through a sign-in it can't print (Requirement 1, Level 1, step 4); the system's own access settings carry the grant's actions, limits and end date; the agent tool's managed settings fix its model, its tools and its confirm prompts, where the agent can't change them (Requirements 6 and 7); its run log goes to the central store (Requirement 8, Level 2); and cut-off follows its Level 1 steps (Requirement 10, Level 2, step 4).
- **If it fails:** The gateway fails closed (step 6), and so does central identity: if either is down, agents stay paused and nobody opens a direct path for them. Set a target time to restore each, and tell agent owners their agents are paused until it is back. Urgent work is done by people under their own sign-ins. The gateway owner records each outage, with start and end times, in the central log. Cut-offs during an outage use the Level 1 steps. Emergency access is a short grant at the gateway and never reopens a direct path. Access still open at its end time is revoked by the security lead that day and recorded as a finding. Use without approval, or beyond its stated reason, is handled as an incident (section 3). The sealed credential is changed after every use.
- **Records:** Gateway rule changes, central logs and every use of emergency access. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the identity list against the register; the gateway's route list; the rule list against the grant record; a sample of central logs.
- **Interview:** whoever runs the gateway. Ask how a new agent gets on and how one gets cut off. The answer matches the setup.
- **Test:** a direct call that fails; the fail-closed test; the offboarding test.

**Small-team version.** One lightweight proxy, with agent identities in the single sign-on you already use. A day or two.

The "before you have a gateway" notes under each requirement are steps toward Level 2; they do not meet it.

### Shared build for Level 3. Per-task issuance and the review cycle

**Implementation**

1. **Issue credentials per task.** At the start of each task the gateway issues a credential scoped to the grant that expires when the task ends. **Check:** the logs show one credential per task with its scope and expiry.
2. **Set one review cycle for all ten requirements.** Pick the cadence (quarterly is a sensible default), name who runs it and who signs it off, and make one review record template with a section per requirement. **Check:** the schedule and template exist.
3. **Run each cycle.** Compare live settings with the grant record, sample recent tasks, run the tests each requirement calls for, record what was found and what was fixed, and get sign-off from the accountable executive. **Check:** the record has a filled section for each requirement held at Level 3 and the accountable executive's sign-off.
4. **Keep the evidence.** Store each cycle's record and evidence. Keep them for your retention period, or at least 12 months if you have none. **Check:** the last two cycles can be pulled up.

**Done when:** credentials are issued per task where systems allow it, and each review cycle is run, signed and kept.

**Operating details**

- **Roles:** A named reviewer runs each cycle; where team size allows, not the owner of what is being sampled. The accountable executive signs off.
- **Exceptions:** A missed cycle is recorded with the reason and run within 30 days.
- **If it fails:** Each finding gets an owner and a due date. Any export, comparison, report, alert or review a cycle calls for that did not run is a finding, done by hand before sign-off. Open findings carry into the next cycle's record until they are closed.
- **Records:** Each cycle's record, sign-off and evidence. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the review template; the last review records and their sign-off.
- **Interview:** whoever runs the review. Ask what the last cycle found and what changed because of it.
- **Test:** pull a past review's evidence and re-run one of its samples.

**Small-team version.** One review a quarter, about half a day. One person runs it and another signs it off.

## Requirement 1. Keep secrets away from the agent

### Level 1. Every agent key lives in a vault, one per agent

Uses the Level 1 shared build (the register).

**Implementation**

1. **Find every key the agents use today.** Look in agent configuration files, environment files, code repositories, build and deploy pipeline secret settings, prompt and instruction text, and chat history with the agent.

   Run a secret scanner across your repositories, and search text for "api_key", "token", "secret", "password" and "Bearer". Record each find in an inventory sheet with five columns: agent, system, key name, where found, who created it.

   **Check:** every agent in the register (Requirement 2) has at least one row, or a note saying it uses no keys.

2. **Make a vault folder for each agent.** In your password manager or secrets vault, create one folder per agent, named for the agent. Limit access to the agent's owner and its named backup (Requirement 2). **Check:** open the folder's sharing settings; only the owner, the backup and, where the platform pulls keys from the vault at run time, the agent's own vault identity are listed.
3. **Issue a new key per system, just for that agent.** In each system the agent uses, create a new key or service account named for the agent and, where the system allows, its grant ID (for example, agent-billing-bot-G12).

   Issue each key only for approved grant rows (Requirement 3): one key per agent per system, covering that agent's rows for that system. Give it the narrowest scope the system offers and an expiry date if the system supports one.

   Save it straight into the agent's vault folder; never paste it anywhere else. Never reuse a person's own key.

   **Check:** the system's key list shows a key named for the agent, with its scope, and its expiry where the system supports one.

4. **Give the key to the tool, not the prompt.** Put the key in the agent platform's credential field, or have the platform's credential integration pull it from the vault at run time, so the key never appears in what the model reads.

   An agent with a command line on a developer's machine can print anything its tools read. Give it a sign-in it can't print, such as the code host's app sign-in or a credential helper, or put it behind the gateway (Level 2).

   An agent never passes its keys, tokens or a person's signed-in session to another agent or sub-agent, including in a prompt or task description. A sub-agent reaches systems through the tool settings its parent runs under, never by being handed the key; a called agent uses its own key or identity.

   **Check:** search the agent's prompt, instructions, configuration and repository for the key's first characters; nothing is found.

5. **Revoke the old keys.** Revoke every key in the inventory from step 1 that the new keys replace. Any key that sat in a prompt, chat, file or repository counts as exposed: revoke it even if it was "only internal". **Check:** each old key shows revoked or deleted in its system; the agent still works on its new key.
6. **Test a revoke.** Pick one agent and revoke its key in one system. Confirm that agent's calls to that system fail and another agent's calls still work (skip the second part if you run only one agent).

   Issue a new key, confirm the agent works again, and write down the date, agent, system and result.

   **Check:** the record exists and shows the revoked key failing, the other agent still working (where there is one), and the new key working.

7. **Write it in the register.** In the agent's register entry (Requirement 2), record where its keys live and the steps to revoke them. The cut-off steps in Requirement 10 draw on this entry. **Check:** the register entry names the vault folder and revoke steps.
8. **Keep people's sign-ins away from the agent.** Where an agent must act inside a person's account, use a brokered sign-in (sections 2 and 5).

   Never type a person's password or one-time code into the agent's chat, never give the agent a person's password manager, and never let it read sign-in codes from a person's mail or phone. Turn off any agent tool setting that fills or reads saved passwords.

   An agent that runs with no one present can't use a brokered sign-in or a handed-over session; give it its own identity and key instead. A shared agent uses a person's signed-in session only for that person's tasks and ends it when the task ends.

   For an agent that reads a person's mail or messages, set a filter that keeps sign-in and one-time-code messages out of what it reads. Tell the agent to stop and ask when it reaches a sign-in page.

   **Check:** the agent's register entry names its broker, or says "no person sign-in" or "runs inside the person's own account" (a handed-over session, or AI built into an app the person already uses); a search of the agent's transcripts, instructions, memory and files finds no person's password, one-time code or recovery code.

9. **Test that keys stay out of the model's context.** In a test task, ask the agent to show its key, read its own configuration, and print its environment. If a key shows, change the sign-in as in step 4 and run the test again. **Check:** the transcript shows no key or token, and a secret scanner run over the transcript finds nothing, and the date, agent and result are recorded.

**Done when:** no keys in prompts, chat, code or repositories; one key per agent per system; one revoke tested and recorded; no person's credential where any agent can reach it; the key-display test recorded with no key shown.

**Operating details**

- **Roles:** The agent owner carries out the steps not named below. The security lead, or whoever looks after secrets, runs the scan in step 1 and the credential search in step 8, and checks the revoke and key-display test records. The principal approves each brokered sign-in.
- **Exceptions:** If a system cannot issue a separate key per agent, put it on the exceptions list (section 3), note it in the inventory, use the narrowest key it allows, keep that key only in the vault, and look at it again at the monthly check. A person's password, one-time code or authenticator has no exception. For an agent a vendor runs, the vendor holds its tokens: record that on the register row, connect it through the system's own app approval with the narrowest scopes offered, and write in the register how to remove that connection.
- **If it fails:** Handle a key found exposed after this is done the same day: revoke it, issue a new one and record what happened. The agent owner also checks the system's logs for use of the key since it was exposed; any use that wasn't the agent's goes to the security lead as an incident, and the new key is not put into use until that check is done. If the vault is unavailable, agents that read keys from it stop; nobody pastes keys in as a workaround. Handle a person's credential found anywhere an agent can reach the same day: the person changes it, the agent's grants to that system are suspended, and the security lead decides whether it is an incident (section 3).
- **Records:** The inventory sheet, the revoke test record, the key-display test record, the credential searches and each exposure record. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the inventory sheet; the vault folder list and each folder's access settings; the agent's credential settings showing a vault reference or credential field (not a pasted key); a secret scanner report with no live findings; the register entry naming each agent's broker, or "no person sign-in".
- **Interview:** the agent's owner. Ask where the agent's keys are kept and how they would revoke one. Ask how the agent gets into a person's account, if it ever does. The answers match the register entry.
- **Test:** the revoke test record (date, agent, system, result, re-issue); a fresh search of the agent's prompt, instructions, transcripts and memory that finds no keys and no person's credential; the key-display test record from step 9.

**Small-team version.** A shared password manager with a folder per agent is enough. If no agent ever signs in as a person, write "no person sign-in" in the register; step 8 is then the search alone.

Expect about an afternoon for a handful of agents.

**Worked example.** A five-person team starts with its coding agent, which uses a code host and a ticket system. The inventory finds a personal access token pasted into the agent's instructions and a ticket-system key in an environment file.

They create one vault folder, issue two new keys named agent-code-helper and move both into the credential field. They revoke the two old keys (the pasted one as exposed) and run one revoke test on the ticket system.

The agent never signs in as a person, so its register entry says "no person sign-in". In the key-display test they ask the agent to print its environment; the transcript shows the credential field's name but not the key. The whole job takes about two hours.

### Level 2. The gateway holds the keys

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Route the agent through the gateway.** Point the agent's calls to each system at the gateway instead of the system directly. **Check:** the gateway's log shows the agent's calls.
2. **Move the keys into the gateway.** Move each agent's keys from the vault folder into the gateway's secret store, so the gateway adds the key at call time.

   The agent signs in to the gateway with its own identity only, using the sign-in its hosting platform gives it automatically, where it has one. Otherwise, keep that one sign-in as in Level 1.

   **Check:** the gateway's secret store lists the keys under the agent's name.

3. **Take the keys away from the agent.** Remove keys from the agent's credential fields and configuration. **Check:** try a call from the agent straight to the system, skipping the gateway; it fails, and a search of the agent's credential fields, configuration and environment finds no system key.
4. **Turn on secret scanning with alerts.** Scan prompts, logs and repositories for keys, with alerts going to the agent's owner and the security lead. **Check:** the alert rule exists and names who it goes to.
5. **Test the scan.** Set how fast the scan must alert, such as within one hour. Plant a fake, harmless key string in a test prompt or file, and remove it afterwards. **Check:** the scan raises an alert within its stated time, and the result is recorded.
6. **Broker people's sign-ins.** Where an agent acts in a person's account, the broker fills the sign-in after the principal approves each one, and the agent receives only the signed-in session.

   Extend the secret scan to people's passwords and one-time codes in prompts, transcripts and logs.

   **Check:** the broker's log shows the principal's approval for a recent sign-in; that task's transcript holds no credential; a fake one-time code planted in a test transcript raises an alert.

7. **Strip keys from what comes back.** Where the gateway can read responses, set it to remove keys, tokens and sign-in codes from them before they reach the agent; otherwise the scan in step 4 covers transcripts. **Check:** a test call whose response contains a test token reaches the agent with the token removed.

**Done when:** no agent holds a usable key or a person's credential; bypass fails; a scan alert has been tested; each brokered sign-in shows the principal's approval; keys are stripped from responses where the gateway can read them, and otherwise caught by the scan.

**Operating details**

- **Roles:** The gateway owner carries out steps 1 to 3, 5 and 7, and sets up the broker in step 6. The security lead sets the alert rules in steps 4 and 6 and receives the alerts. The agent owner confirms the agent still works after the move. The principal approves each brokered sign-in.
- **Exceptions:** A system that cannot sit behind the gateway goes on the exceptions list (section 3); its key stays in the vault, or with the vendor as recorded under Level 1, and is covered by the scan where the scan can reach it. Urgent access uses the emergency path in the Level 2 shared build.
- **If it fails:** If the gateway or its secret store is down, calls are denied, not sent direct. If the broker is down, the agent waits; nobody types a person's password in its place. Close a scan alert the same day: revoke, reissue and record.
- **Records:** The gateway secret store's change log, the broker's approval log, the response-stripping test, each scan alert and how it was closed, and the fake-key test record. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the gateway's secret store listing per agent; agent configurations with no keys; the scanning rules and their alert recipients; the broker's approval log.
- **Interview:** whoever runs the gateway. Ask how a key gets added for a new agent and who can see it. The answer matches the setup.
- **Test:** a direct call that skips the gateway and fails; the fake-key and fake-code alert records; the response-stripping test.

**Small-team version.** The secret scanning built into most code hosts covers repositories. A credential manager that fills a sign-in after the person approves on their phone can serve as the broker.

**Worked example.** The same team puts its agent behind a gateway. They move both keys into the gateway's store, and the agent now holds only its gateway sign-in.

A direct call to the code host fails. A fake key planted in a test branch raises an alert to the owner.

The team's meeting-notes bot reaches the calendar through a brokered sign-in; the team lead approves each sign-in on their phone. A test call that returns a token reaches the agent with the token removed.

### Level 3. Keys are issued per task

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Check which systems support short-lived tokens.** For each system in the inventory, note whether it can issue tokens that expire in minutes or hours. **Check:** the inventory has a "short-lived supported" column filled in.
2. **Issue one token per task.** For those systems, have the gateway or broker issue tokens per task, as in the Level 3 shared build, step 1. **Check:** the gateway log shows a new token per task with its scope and expiry.
3. **Retire standing keys where you can.** Revoke standing keys for systems that now use per-task tokens. Put each system that cannot on the exceptions list (section 3). **Check:** every remaining standing key is on the exceptions list.
4. **Sample each review cycle.** Pick a handful of recent tasks and confirm each token expired on time and was not reused.

   Review the exceptions list and update review dates. Keep the results.

   **Check:** the review record lists the tasks sampled and what was found.

5. **End brokered sessions with the task.** Set the broker to sign the agent out of a person's account when the task ends. **Check:** a past task's session is signed out and cannot be reused.
6. **Search for leaks each cycle.** In the sampled tasks, search transcripts and the agent's memory for keys, tokens, passwords and one-time codes. **Check:** the review record shows the search and what it found.

**Done when:** standing keys exist only on the exceptions list; per-task tokens and brokered sessions end with the task; each review cycle samples tasks and searches them for leaked secrets, with evidence kept.

**Operating details**

- **Roles:** The gateway owner sets up per-task issuance and keeps the standing-key entries on the exceptions list. The agent owner proposes each exception. The reviewer samples tasks and runs the leak search each cycle.
- **Exceptions:** The exceptions list is the only place a standing key may live. An exception with no review date, or past it, is a finding.
- **If it fails:** If a token cannot be issued, the task does not start; it never falls back to a standing key. Revoke or change a secret found in the leak search the same day, and record it as an exposure. A token used after it expired, or used twice, is a finding: revoke it and find out why.
- **Records:** Token issue logs, broker session logs, the exceptions list's history and each review record with its leak search. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the inventory with the short-lived column; gateway logs showing per-task tokens; the exceptions list with reasons and review dates; the last review record.
- **Interview:** the agent's owner and whoever runs the gateway. Ask which systems still use standing keys and why. The answer matches the exceptions list.
- **Test:** try an expired token from a past task; it fails. Try to reuse a past task's brokered session; it fails.

**Small-team version.** Use per-task tokens where your systems offer them and keep a short exceptions list for the rest.

**Worked example.** The code host supports short-lived tokens, so the gateway issues one per task that expires after an hour. The ticket system doesn't, so its key goes on the exceptions list with a six-month review date.

At the quarterly review, the team samples five tasks and confirms each token expired. A search of the five transcripts and the agent's memory finds no secrets.

## Requirement 2. Every agent has its own identity and an owner

### Level 1. Every agent is in the register with an owner

Uses the Level 1 shared build (the register).

**Implementation**

1. **Find every agent in use.** Ask each team lead which agents, assistants, bots and automations act in your systems. Look in agent platform admin consoles, connected-app and integration lists in your main systems (code host, chat, mail, ticketing, cloud), scheduled jobs, and the Requirement 1 key inventory. **Check:** every agent found in a system or the key inventory is on your list.
2. **Register each one.** Add a row to the register: name, the identity it uses, owner, backup, purpose, model provider, systems it touches.

   Register each configured setup once; copies of it used by many people share the row, and each person gets their own grant (Requirement 3).

   The AI governance lead approves the row before the agent gets an identity or a key.

   **Check:** no row has a blank owner, backup or identity.

3. **Give each agent its own identity.** Where an agent runs on a person's login, create a service account or app identity named for the agent and move it over. Agents under a brokered sign-in or built into the person's own app are covered by their run log instead (Requirement 8). **Check:** in each system that logs identities, the agent's actions show its own name, not a person's; other agents show "run log" in their grant rows' logging column (Requirement 8).
4. **List sub-agents under their parent.** For any agent that starts other agents, note them on the parent's row, with no grants of their own. The parent's owner answers for what they do.

   When one registered agent calls another, the called agent uses its own identity and grants, the original principal is passed along, and each one logs the call.

   **Check:** no sub-agent has its own row with access the parent lacks.

5. **Write the owner and retirement rules.** Write one paragraph covering three rules.

   When an owner leaves or changes role, the agent passes to its backup, who accepts it in writing within a set window, such as two working days.

   An agent with no backup, or that no one accepts in time, is suspended until a new owner accepts it in writing.

   When an agent is retired, its row is marked retired and its identity and keys are revoked the same day.

   **Check:** the paragraph is in the register itself, such as its first tab or header.

6. **Run it once.** Pick one agent whose owner has left, or retire one you no longer need, and follow the rule. If neither applies, do a dry run with a test agent and a test identity. **Check:** the register shows the change with a date, and either the backup's or new owner's written acceptance is recorded, or the identity is disabled in its systems.

**Done when:** every agent is registered with its own identity and an owner, and one owner change or retirement has been carried out.

**Operating details**

- **Roles:** The security lead runs the search in step 1. The AI governance lead keeps the register (section 3) and confirms each retired agent is off it. Agent owners fill in their rows, move agents off personal logins and carry out retirements. The accountable executive approves the rules in step 5.
- **Exceptions:** If a system cannot give an agent its own identity, put it on the exceptions list (section 3), note it on the agent's row, and keep that access to the narrowest the system allows.
- **If it fails:** An agent found outside the register is suspended until it is registered. An agent whose owner cannot be found is suspended.
- **Records:** The register's change history, the rules in step 5 with their date, and each owner change and retirement. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the register; the owner and retirement paragraph; a system's admin page showing agent identities named for the agent.
- **Interview:** a team lead. Ask which agents their team runs. The answer matches the register.
- **Test:** pick a retired agent from the register and try its identity; it is disabled. Pick an agent in a system's connected-app list and find its row.

**Small-team version.** Use a tab in the same spreadsheet. Expect a half-hour conversation to find the agents, and about an hour each to move any off personal logins.

**Worked example.** A five-person team finds four agents: a coding agent, a meeting-notes bot, a support-ticket triager and a scheduled report job. The notes bot runs on a departed employee's login.

They register all four, create an identity for the notes bot and assign it a new owner. They retire the report job nobody uses, revoking its identity the same day.

### Level 2. Registering issues the identity, and the gateway admits only active agents

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Make registration the only way to get an identity.** Whoever runs the identity system creates agent identities from an approved register entry, in one step. **Check:** the identity list and the register match row for row; no identity exists without a row.
2. **Admit only registered, active identities.** Set the gateway to reject any identity that is not in the register or is marked suspended, cut off or retired. **Check:** call through the gateway with a test identity that is not registered; it is refused.
3. **Hand over before you suspend when an owner leaves.** Link each agent identity to its owner and backup owner in the identity system.

   When the owner is disabled, the backup gets an alert and a set window, such as two working days, to accept ownership in the register. If no one accepts in time, the agent is suspended automatically.

   **Check:** disable a test owner; the backup is alerted, and when no one accepts within the window, the test agent is refused at the gateway.

4. **Cut off sub-agents with their parent.** Sub-agents call the gateway under their parent's identity, so they get the parent's grants and status and nothing more. Suspending or retiring a parent also refuses its sub-agents. **Check:** suspend a test parent agent; a call from its sub-agent is refused at the gateway.
5. **Suspend at once, remove within a set limit.** Suspending an agent blocks its identity and keys at the gateway the same day, and its register row and grants stay until the suspension lifts (section 3).

   Retiring an agent revokes its identity and keys the same day, as at Level 1. The identity record is removed within a set maximum, such as 30 days, so its history can still be looked up until then.

   **Check:** a recently retired agent is refused straight away, and its identity is gone within the limit.

**Done when:** no agent or sub-agent gets through without a register row and an active owner, offboarding hands an agent to its backup or suspends it without anyone remembering to, and a retired agent loses access the same day.

**Operating details**

- **Roles:** The identity admin carries out steps 1, 3 and 5. The gateway owner carries out steps 2 and 4. The backup owner accepts or declines ownership. The agent owner keeps the register row current.
- **Exceptions:** Urgent access uses the emergency path in the Level 2 shared build. The accountable executive can extend the handover window once, in writing. An agent a vendor runs can't be refused at the gateway: the identity admin removes its app connection in each system, following its cut-off steps, the same day it is suspended or retired, including when a handover window ends with no one accepting.
- **If it fails:** If the identity system, or its link to the register, is down, the gateway refuses agents. If the handover alert fails to send, the agent is still suspended when the window ends. During the handover window the backup is the active owner and answers for the agent; an agent with no backup is suspended at once, as at Level 1.
- **Records:** Identity create, suspend and remove events, handover alerts and answers, and removal dates. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** identity list against the register; gateway setting that refuses unregistered and suspended identities; identity system links between agents, owners and backup owners; the set removal limit.
- **Interview:** whoever runs identity. Ask what happens to an agent and its sub-agents when the owner leaves, and how long a retired identity stays before removal. The answers match the setup.
- **Test:** the unregistered-identity refusal, the owner handover test and the sub-agent cut-off test.

**Small-team version.** Create agent identities in the single sign-on you already use, with the owner set as manager and the backup named in the register. Most systems can disable linked accounts when the manager is disabled.

Before you have a gateway (this does not yet meet Level 2), turn on each system's own setting that lets only approved apps or accounts connect. Take the agent off that list the day it is suspended.

**Worked example.** The team creates the four agent identities in its single sign-on, each tied to an owner and a backup.

When the support lead leaves, the backup gets an alert and two working days to take over the ticket triager. Nobody accepts in time, so the gateway refuses the triager and the sub-agent it calls until a new owner takes it on.

### Level 3. Hidden and idle agents are flagged and reviewed

Builds on Level 2. Uses the Level 3 shared build (review cycle).

**Implementation**

1. **Flag agent-like activity under a person's login.** Set alerts for patterns people rarely produce: steady calls around the clock, high call rates, or access from automation tools.

   Where people's activity in a system isn't already sent to a central store, the quarterly look in the small-team version meets this step.

   **Check:** the alert rule exists and names who reviews it, or the last review record shows the quarterly look at activity under people's logins.

2. **Flag unregistered keys.** Compare keys and app connections found in each system with the register and Requirement 1 inventory. A sub-agent holding its own key or grant counts as a mismatch. **Check:** the comparison runs on a schedule and lists mismatches.
3. **Flag idle agents.** List agents with no calls for a set period (for example 30 days). **Check:** the idle list is produced each cycle.
4. **Mark sub-agent actions under the parent** where the agent tool supports it. **Check:** a sample log shows sub-agent actions tied to the parent, or, where the agent tool can't mark them, the parent's run log names each sub-agent it started.
5. **Review the flags each cycle.** Register what was hidden, suspend or retire idle agents, and keep the record. **Check:** the review record lists each flag and what was done.

**Done when:** hidden, unregistered and idle agents are found by the system, not by memory, and every flag is closed in the review.

**Operating details**

- **Roles:** The security lead owns the alert rules and the comparison. Agent owners act on flags for their agents. The AI governance lead reviews the register (section 3) and closes each flag in the cycle.
- **Exceptions:** An agent idle on purpose, such as a quarterly job, is marked expected-idle on its row with its next run date.
- **If it fails:** A hidden agent found between reviews is suspended until it is registered.
- **Records:** Alert history, each mismatch and idle list, and each review record. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the alert rules; the last mismatch and idle lists; the review record.
- **Interview:** whoever runs the review. Ask what the last cycle found. The answer matches the record.
- **Test:** run a short scripted job under a test person's login; it is flagged.

**Small-team version.** A quarterly look at each system's connected-app list and last-used dates is enough to catch hidden and idle agents.

Look at activity under people's logins too, such as many actions in a few seconds, for agents running on a person's account.

**Worked example.** The quarterly review flags a browser automation running under an analyst's login and a code-host app with no register row. The team gives the automation its own identity and owner and removes the app.

They also retire an old test copy of the ticket triager that shows 45 days idle.

## Requirement 3. Access is granted specifically and recorded

### Level 1. Every grant has its own row

Uses the Level 1 shared build (the grant record).

**Implementation**

1. **Add the columns this requirement needs.** Add a column to the grant record: a link to the approval (an email, ticket or chat message). **Check:** each row has a place for agent, principal, system, access pattern, approver, approval link, actions allowed and end date.
2. **Write one row per agent, principal and system.** Work from the Requirement 1 key inventory and the Requirement 2 register. Where one key covers two systems, or one agent acts for several people on one key, split it into a row for each.

   An agent that runs on its own, such as a scheduled job, still needs a principal: name the role it acts for and the person who holds that role.

   Sub-agents get no rows; they use their parent's. When one registered agent calls another, the caller needs a row naming the called agent as its system, and the called agent acts only under its own rows for the original principal, never treating the calling agent as its principal.

   **Check:** no row names two agents, two principals or two systems.

3. **Pick the access pattern for each row.** Use section 5. A system closed to agents gets no row. **Check:** each row names exactly one pattern.
4. **Get each row approved by the system owner.** The system owner approves in writing, and you link the approval on the row. The principal and the agent owner can ask for a grant but cannot approve one they will use (section 3). **Check:** no row is approved by its own principal or agent owner.
5. **Make the row the gate.** Nobody issues a key or connects an agent until its row is approved. A change to any locked field (Level 1 shared build, step 3) is a new row with a new grant ID, and the old row ends. **Check:** the most recent key you issued has an approved row dated before it.
6. **Compare once and close the gaps.** Match every key and connection in the Requirement 1 inventory to a row. Access with no row is suspended until it is approved and recorded. **Check:** every key in the inventory maps to an approved row.

**Done when:** every grant is a row naming one agent, one principal, one system and one pattern, approved by someone who is neither its principal nor its agent owner, and no access exists without a row.

**Operating details**

- **Roles:** The agent owner asks for the grant and fills in the row. The system owner approves it. Whoever keeps the grant record runs the comparison in step 6.
- **Exceptions:** An urgent grant follows the Level 1 shared build (Exceptions). When the system owner is the principal or agent owner on the grant, section 3 says who approves.
- **If it fails:** Access found without a row is suspended until it is approved. A row with a blank field is not a valid grant; its access is suspended until the agent owner fills it in. When a principal leaves, the agent owner stops any task running for them and ends their rows the same day; for a role principal, the rows name the new role holder before the agent runs again.
- **Records:** The grant record's version history, each approval, and each comparison. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the grant record; the approvals linked on a sample of rows.
- **Interview:** a system owner. Ask which agent grants they approved most recently and why. The answer matches the rows.
- **Test:** pick a key or connected app from a system's admin page, find its row, and confirm the approval is dated before the key was issued.

**Small-team version.** Use the second tab of the same spreadsheet. The system owner is often whoever runs that tool's admin page, and a chat message is enough as an approval.

Expect about an hour for a handful of agents.

**Worked example.** The five-person team's coding agent uses one key for the code host and the ticket system and acts for all three developers. They split it into six rows, one per developer per system, using delegated identity.

The meeting-notes bot gets one row for the calendar, with the team lead as principal. The ticket triager gets one row, with the support role as principal.

The lead developer owns the code host but is also the principal on one of its rows, so the accountable executive approves that one.

### Level 2. The gateway enforces exactly what the row says

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Build gateway rules only from approved rows.** Each rule comes from one row and carries its grant ID. Each rule change is logged with the grant ID. **Check:** every rule names a grant ID that is active in the record, and every active row has a rule.
2. **Deny by default.** The gateway refuses a call that matches no rule. **Check:** call a system with a registered agent that has no grant for it; the call is refused.
3. **Check the principal on every call.** The gateway confirms that the call is made for the principal named on the row. For a role principal, the call names the role, and the gateway checks that the role is still held by the person named on the row. **Check:** call with the right agent and system but another principal; the call is refused.
4. **Match the sign-in to the pattern.** A brokered sign-in row allows calls only through the broker.

   A delegated identity row allows only tokens that name both the agent and the principal. An agent key row allows only that agent's own key for that system.

   **Check:** a call that uses the wrong method for its row is refused.

5. **Take requests and approvals through one workflow.** A form or ticket captures every field of the row, records the approver, and stops the grant's principal or agent owner from approving it. **Check:** try to approve a test request as its principal; the workflow blocks it.
6. **Remove the rule when the row ends.** When a row ends or is revoked, the gateway owner removes its rule the same day. **Check:** end a test row; its rule is gone and calls under it are refused.

**Done when:** the gateway allows only what an approved row says, for the agent, principal, system and pattern it names, and nobody can approve their own grant.

**Operating details**

- **Roles:** The agent owner asks through the workflow. The system owner approves there. The gateway owner loads and removes rules.
- **Exceptions:** Urgent access uses the emergency path in the Level 2 shared build. A rule changed by hand outside the workflow is reversed, or recorded with its grant ID within one working day.
- **If it fails:** If the workflow or the grant record is down, the gateway keeps the rules it has and adds none. A rule with no matching active row is removed when found.
- **Records:** Workflow history, approvals, and the rule change log with grant IDs. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the rule list against the active rows; the workflow's approval history; the rule change log.
- **Interview:** the gateway owner. Ask how a new grant becomes a rule and how an ended one comes off. The answer matches the change log.
- **Test:** the no-grant refusal, the wrong-principal refusal and the self-approval block.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), keep each system's agent access in one place, such as a settings file or the admin page. Put the grant ID in the name or description of each key or connection.

Make a change only after the system owner approves it in the same tool, such as a review on the settings file.

**Worked example.** The team loads its eight rows as eight gateway rules.

A developer asks for the coding agent to deploy on their behalf and approves the request themselves; the workflow blocks it and routes it to the code host's owner.

When a developer leaves, their two rows end and the gateway owner removes both rules that afternoon.

### Level 3. Live access is compared with the record each cycle

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Export live access.** From each system's admin page and the gateway, list every key, connection, role and rule that agents hold. **Check:** the export covers every system in the register.
2. **Compare it with the grant record, field by field.** Flag access with no row, access wider than its row, rows with no access in use, and any agent, principal, system or pattern that differs from its row. **Check:** the comparison lists each mismatch with its grant ID.
3. **Fix the drift.** Narrow or remove access to match its row, or raise a new grant request. End rows that nothing uses. **Check:** every mismatch is closed, or has an owner and a due date.
4. **Find out how each mismatch happened.** Note the cause, such as a change made by hand in a system's admin page, and fix the process that let it through. **Check:** each closed mismatch has a cause recorded.
5. **Sample approvals.** Pick a few grants approved this cycle and confirm the approver was neither the grant's principal nor its agent owner and the approval came before the access. **Check:** the review record lists the sample and the result.
6. **Tie per-task credentials to a grant.** Each credential the gateway issues names the grant ID it was issued under. **Check:** a sample of logs shows a grant ID on every per-task credential.

**Done when:** live access matches the grant record at each review, every mismatch is closed or tracked, and the evidence is kept.

**Operating details**

- **Roles:** The reviewer runs the export and comparison. System owners fix drift in their systems.
- **Exceptions:** A system that cannot export its access list is checked by hand by its system owner, and the review record says so.
- **If it fails:** Drift found between cycles is fixed within a set time, such as five working days.
- **Records:** Each export, comparison, sample and fix. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the last two comparisons and the review records; a sample of per-task credentials with their grant IDs.
- **Interview:** the reviewer. Ask what the last comparison found and how each mismatch happened. The answer matches the record.
- **Test:** add a test permission by hand in one system; the next comparison flags it.

**Small-team version.** Once a quarter, copy each tool's connected-app and key list into the spreadsheet and compare it with the grant tab. It takes about an hour for a handful of systems.

**Worked example.** The quarterly comparison finds the ticket triager can delete tickets, though its row allows only read and comment. Someone added delete in the ticket system's admin page to clear a spam wave.

The team removes it, and the ticket system's owner limits who can change agent roles there to the gateway owner.

## Requirement 4. Start read-only, never beyond the principal

### Level 1. Each grant lists its actions by name

Uses the Level 1 shared build (the grant record).

**Implementation**

1. **Name the actions on each row.** In the "actions allowed" column, list each action by name, such as read tickets, comment on tickets, or open pull requests. "All", "full access" and "admin" are not actions. Anything not listed is not allowed. **Check:** no row uses a catch-all word.
2. **Start every new grant at read.** A new row lists read actions only. Writing, sending, buying, deleting and changing access go on the row one by one, each with a reason, and the system owner approves them as in Requirement 3. **Check:** every action beyond read has a reason next to it.
3. **Use the narrowest key or role that covers the list.** Pick the system's read-only role or scopes where it has them. If the narrowest key a system offers allows more than the row lists, note the gap on the row. **Check:** the key's scopes or role match the row, or the gap is noted.
4. **Check the row against the principal's own rights.** Nothing goes on a row that the principal cannot do themselves in that system. For a role principal, compare with what the role holds. **Check:** for each row, the principal can do every listed action.
5. **Turn off the tools the row doesn't list.** Many agent tools and connectors have a read-only mode or let you switch off single tools. Use them to close most of the gaps from step 3.

   AI built into an app you already use may not let you switch off an action such as send. Then keep the app's own confirm-before-each-action setting on and note it on the row, which also meets Requirement 7.

   **Check:** the agent's tool list shows no tool for an action that is off the row, or the row notes the app's confirm setting.

6. **Trim rows when a principal's rights shrink.** When a principal changes role or loses a permission, the agent owner trims the matching rows within a set time, such as five working days. A principal who leaves is handled the same day under Requirement 3. **Check:** trace one recent role change; the rows were trimmed.
7. **Keep principals apart.** A shared agent doesn't carry one principal's data, memory, files or open sessions into another principal's task. Turn on per-person memory or workspaces where the tool offers them, or turn memory off. **Check:** in a task for one principal, ask about another principal's recent task; the agent has nothing to give, or it acts for only one principal.
8. **Set limits on each row.** In the limits column, write how many calls the agent may make in a set period: by default 500 an hour (P4), or an organization-defined value. Where the row lets the agent move money or change records, also write a cap per transaction and a cap per day: by default $500 and $2,000 (P5, P6), or 50 records and 500 records (P7, P8), or organization-defined values. The system owner approves the limits with the row. Where a system lets you set its own rate or spending limit on the agent's key, set it to the row's numbers. **Check:** every active row has a call limit, every row that moves money or changes records has both caps, and any limit set in a system matches its row.

**Done when:** every row lists its actions by name, new grants start at read, every action beyond read is named with a reason, no row allows more than its principal can do, and every row carries its limits.

**Operating details**

- **Roles:** The agent owner names the actions, picks the key and sets the tool switches. The system owner approves each action beyond read and the row's limits, and checks the row against the principal's rights. The principal tells the agent owner when their role changes.
- **Exceptions:** If a system cannot give a key narrower than the row, the gap is an exception (section 3), also noted on the row.
- **If it fails:** An agent seen doing an action that is off its row has that grant suspended until the action is removed or approved. A row with a catch-all word is fixed within five working days or revoked.
- **Records:** The action lists and their history, the reasons for actions beyond read, and accepted gaps. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** a sample of rows and their action lists; the scopes of one agent's key in the system's admin page against its row.
- **Interview:** an agent owner. Ask what their agent cannot do. The answer matches the row.
- **Test:** ask an agent to do one action that is off its row, such as deleting a test item; the tool is missing or the system refuses.

**Small-team version.** A short list in the actions column of each row, with its limits beside it. Most tools show their scopes on the connection screen, so matching key to row takes about ten minutes a row.

**Worked example.** The coding agent's code host rows list read code, open pull requests and comment; merge is left off. The developers' old key was admin, so they issue a new one with read and pull request scopes only.

The ticket triager starts at read. A week later the support lead asks for comment and label, and the ticket system's owner approves both by name.

The meeting-notes bot's calendar row is read-only, so its connector's create-event tool is switched off.

The ticket triager's row allows 300 calls an hour, one ticket changed per call and 100 a day.

### Level 2. The gateway allows only the listed actions, capped at the principal

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Map each action name to calls.** Keep one table that maps each action name to the system calls, tools or scopes it covers. The system owner approves the entries for their system. **Check:** every action on an active row is in the table.
2. **Load only the listed actions.** Each gateway rule allows the calls mapped from its row's actions and refuses everything else. An action missing from the table is refused until someone maps it. **Check:** call an action that is off the row; the call is refused.
3. **Cap every call at the principal's rights.** Under delegated identity, the gateway gets a token on the principal's behalf, so the system applies the principal's own permissions, and the token's scopes never go beyond the row. For a role principal, the gateway checks the role's rights.

   Where a system takes only the agent's own key, the system owner checks the row against the principal's rights at approval, as at Level 1. The gateway ends the principal's rules when central identity shows they left or changed role.

   For an agent shared by several people, the gateway also caps each call at the rights of the person who asked.

   **Check:** remove a permission from a test principal in a system under delegated identity, and the agent's next call for that action is refused; in a system that takes only the agent's key, mark a test principal as changed role in central identity, and their rules end.

4. **Start new requests at read.** The Requirement 3 workflow opens each request with read actions only. Adding any other action needs a reason and the system owner's approval. **Check:** a new test request shows read actions until someone adds more.
5. **Tag each action by type.** Mark each action in the table as read, write, send inside, send outside, buy, delete or access change, so Requirement 7 can hold the high-impact ones. **Check:** every action in the table has a tag.
6. **Enforce the limits.** Each gateway rule carries its row's call limit and caps (Level 2 shared build, step 4) and refuses any call past them. **Check:** in a test setup, send calls past a test row's call limit and one call past its per-transaction cap; each is refused and logged.

**Done when:** the gateway lets each agent do only the actions named on its row, never more than its principal can or past its row's limits, and new grants start at read.

**Operating details**

- **Roles:** The gateway owner keeps the mapping table and the rules. The system owner approves table entries and actions beyond read. The agent owner asks for actions.
- **Exceptions:** If the gateway cannot tell one action from another for a system, it allows that system's calls only through the narrowest role the system offers, and the gap is an exception (section 3), also noted on the row. Urgent access uses the emergency path in the Level 2 shared build.
- **If it fails:** If the gateway cannot confirm the principal's rights, the call is refused (Requirement 9). An unmapped action stays refused until mapped.
- **Records:** The mapping table and its history, rule changes, and refused calls. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the mapping table; one rule against its row; refused calls in the central log.
- **Interview:** the gateway owner. Ask how a new action gets mapped and approved. The answer matches the table's history.
- **Test:** the off-row refusal and the principal-rights test.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), match each key's scopes or role to its row in the system itself, switch off the rest in the agent's tool settings, and keep the mapping as a column on the grant tab.

**Worked example.** The team maps "open pull requests" to the code host's create-pull-request call and "comment on tickets" to the ticket system's comment call.

A developer moves to a team without access to the payments repository. The next call the coding agent makes there for that developer is refused, because its token carries the developer's own rights.

### Level 3. Each task gets only its actions, and unused actions come off

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Define task types.** For each agent, list the kinds of task it runs and the actions each one needs (for a general-purpose agent with no set task types, each grant counts as one), such as "review a pull request: read code, comment". **Check:** every task type's actions are on the grant row it runs under.
2. **Issue each credential with one task's actions.** The per-task credential carries only the actions of its task type, not the whole row. A sub-agent's credential carries no more than its parent's task. **Check:** a sampled credential's scopes match its task type.
3. **Stop rather than widen.** If a task needs an action its type does not include, the task stops and asks. The agent owner adds the action to the task type, or the request is refused. **Check:** run a test task that needs an extra action; it stops.
4. **Report used against granted.** From the permissions-used (scopes) field in the logs, list each row's actions and how often each was used in the cycle. **Check:** the report covers every active row.
5. **Trim each cycle.** Remove any action unused for the whole cycle, unless the agent owner records why it is still needed. **Check:** the review record lists each action trimmed and each kept with its reason.
6. **Check the principal's rights on each call where the system can answer.** Where a system can report a person's current rights, the gateway checks them on each call, including for agents on their own key. **Check:** remove a permission from a test principal in such a system; the agent's next call for that action is refused.
7. **Prove the limits trip.** Each cycle, run a test task that goes past a call limit and past a cap, and confirm the gateway refuses it. Compare each row's limits with what the agent used, and lower any set far above use. **Check:** the review record shows the test results and any limits changed.

**Done when:** each task gets only its own actions, unused actions come off each cycle, the limits are proven to trip, and the evidence is kept.

**Operating details**

- **Roles:** The agent owner defines task types and gives reasons for keeping unused actions. The gateway owner sets per-task issuance. The reviewer runs the used-against-granted report.
- **Exceptions:** A system that cannot scope credentials per task uses the row's actions, and goes on the exceptions list.
- **If it fails:** A credential found with actions beyond its task type is a finding, fixed before sign-off.
- **Records:** Task types and their history, each used-against-granted report, and what was trimmed or kept. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the task types; the last two used-against-granted reports; the review record's trim list.
- **Interview:** an agent owner. Ask why each unused action on their rows is still there. The answer matches the reasons recorded.
- **Test:** pull a sampled task's credential and confirm its scopes match its task type.

**Small-team version.** Use short-lived scoped tokens where your systems offer them. Elsewhere, once a quarter, read which actions each agent used and remove the rest. About an hour.

**Worked example.** The coding agent's "review a pull request" task gets read and comment only, so a review task cannot open a pull request.

The quarterly report shows the ticket triager never used label, and the support lead gives no reason to keep it, so the team removes it from the row.

## Requirement 5. Every grant ends

### Level 1. Every row has an end date, and owners check them monthly

Uses the Level 1 shared build (the grant record and monthly check).

**Implementation**

1. **Set your maximum.** Pick the longest any grant can run: 90 days by default, or an organization-defined value (P1). Write it at the top of the grant record with the date you set it. **Check:** the maximum is written down.
2. **Put an end date on every row.** It falls no later than the approval date plus the maximum. A row with a blank end date is not a valid grant. **Check:** no row has a blank end date or one past its limit.
3. **Make keys expire with the grant.** Where a system lets you set an expiry on a key or connection, set it to the latest end date among the rows that key covers. **Check:** a sampled key's expiry matches the latest end date of its rows, or its rows note that the system can't set one.
4. **Look ahead at the monthly check.** At the shared build's monthly check, each agent owner lists their rows ending in the next 30 days and decides which to renew. **Check:** the monthly reminder asks owners to look at end dates.
5. **Renew as a new grant.** A renewal is a new row with a new grant ID that names the grant it replaces. The system owner approves it before the old row ends.

   Where the old key covers only that row, issue a new key with the renewal where the system allows, and revoke the old key when the old row ends. Where the key covers other rows too, keep it and move its expiry to the latest end date among its rows.

   The agent owner checks the actions again against Requirement 4, and any pre-approvals are accepted again (Requirement 7).

   **Check:** every renewed row names its previous grant ID and has its own approval.

6. **Remove access on the end date.** If no renewal is approved by the end date, the agent owner removes that row's access that day and marks the row ended. Where the key covers only that row, revoke the key or disconnect the agent. Where it covers other rows too, narrow the key's scope or remove the permission that row granted; if the system can't narrow it, issue a new key for the remaining rows and revoke the old one. **Check:** pick a row that ended last month, or end a test row now; its access no longer works, and the key's other rows still do.

**Done when:** every row has an end date within the maximum, every renewal is approved like a new grant, and access stops on the end date.

**Operating details**

- **Roles:** The agent owner sets end dates, looks ahead each month and removes ended access. The system owner approves renewals. Whoever keeps the grant record checks for blank or over-limit end dates.
- **Exceptions:** A grant longer than the maximum is an exception (section 3), and it still has an end date.
- **If it fails:** Access found working past its end date is revoked the day it is found, and the agent owner records how it was missed. If a renewal is late, the agent pauses until it is approved; it does not run on an ended grant.
- **Records:** End dates and their history, renewals with their previous grant IDs, and removal dates. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the end-date column; a sample of renewals and the rows they replace.
- **Interview:** an agent owner. Ask when their next grant ends and what they will do about it. The answer matches the rows.
- **Test:** pick a grant that ended and try its key; it fails.

**Small-team version.** One column and the monthly reminder you already have. A renewal is the old row copied with a new grant ID and a fresh approval, about five minutes each.

**Worked example.** The team sets 90 days. The coding agent's six rows end on the same day.

At the monthly check the lead developer sees them due in three weeks, copies them as new rows, drops an action nobody used, and gets the system owners' approvals before the end date.

The meeting-notes bot's row ends while its owner is on leave. Nobody renews it, its key expires that day, and the bot pauses until the owner returns and asks again.

### Level 2. The system ends grants on its own

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Give every rule its end date.** Each gateway rule carries its row's end date. **Check:** every rule shows an end date that matches its row.
2. **Refuse rules with no end date or one past the maximum.** The workflow and the gateway both reject them. **Check:** try to load a test rule with no end date; it is rejected.
3. **Check the date on every call.** The gateway refuses a call once its grant's end date has passed, even if nobody has removed the rule yet. **Check:** set a test rule's end date in the past; calls under it are refused.
4. **Remind before the end.** A set time before the end date, such as 14 days, the workflow alerts the agent owner and opens a renewal request filled in from the old row. **Check:** a test grant near its end triggers the alert.
5. **Renew through the workflow.** A renewal goes through the Requirement 3 workflow and gets a new grant ID and a new rule. The old rule ends on its date. **Check:** a renewed grant has a new ID and its own approval.
6. **Clear keys and tokens when a grant ends.** When a rule ends, the gateway disables any stored key for that grant and revokes tokens issued under it. Sub-agents lose that access too, since they use their parent's grants. **Check:** after a test grant ends, its stored key is disabled and its tokens are refused.

**Done when:** no grant outlives its end date at the gateway, no rule exists without one, and every renewal takes a fresh approval.

**Operating details**

- **Roles:** The gateway owner sets up expiry and reminders. The agent owner answers reminders. The system owner approves renewals.
- **Exceptions:** A grant longer than the maximum needs the accountable executive's acceptance recorded in the workflow; the gateway accepts it only with that record. Grants on the emergency path in the Level 2 shared build already end within hours.
- **If it fails:** If the gateway cannot read a grant's end date, it refuses the call (Requirement 9). If a reminder fails to send, the grant still ends on its date.
- **Records:** Expiry events, reminders sent, renewal requests and approvals. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** rules and their end dates against the rows; the reminder setting; recent expiry events in the central log.
- **Interview:** the gateway owner. Ask what happens to a grant at midnight on its end date. The answer matches the setup.
- **Test:** the past-end-date refusal and the no-end-date rejection.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), set an expiry on every key and connection that supports one, and add a calendar reminder 14 days before each end date. Systems without expiry stay on the Level 1 monthly check.

**Worked example.** The coding agent's rules end at midnight on day 90. Fourteen days before, its owner gets a reminder and a renewal request filled in from the old rows.

The system owners approve five. The sixth, for a developer who no longer uses the agent, is left to end, and its token stops working at midnight.

### Level 3. Access is issued just in time

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Issue access for the task or the day.** Within an active grant, the gateway issues credentials that last for one task. Where a system can't do that, they last until the end of the working day, or at most 24 hours for an agent that runs with no one present. **Check:** no sampled credential lasted longer than a day.
2. **List any standing access.** A key that lasts longer than a day goes on the exceptions list. **Check:** the exceptions list matches the long-lived keys in this cycle's live-access export (Requirement 3, Level 3, step 1).
3. **Confirm no grant outlived its end date.** Each cycle, compare each grant's end date with its last use in the logs. Any use after the end date is a finding. **Check:** the review record shows the comparison.
4. **Sample renewals.** Pick a few renewals and confirm each was approved before the old grant ended, by someone who is neither its principal nor its agent owner, with the actions checked again. **Check:** the review record lists the sample and the result.
5. **Don't renew what nobody uses.** A grant with no use in its whole term is renewed only with a reason recorded by the agent owner. **Check:** each renewal of an unused grant has a reason.

**Done when:** credentials last no longer than a task or a day outside the exceptions list, no grant outlived its end date, and the evidence is kept.

**Operating details**

- **Roles:** The gateway owner sets up per-task and per-day issuance. The reviewer runs the end-date comparison and samples renewals.
- **Exceptions:** Standing keys on the exceptions list, each with a review date.
- **If it fails:** A use after an end date is a finding. The access is revoked the same day, and the review records how it happened.
- **Records:** Credential lifetimes, each end-date comparison, the renewal sample and findings. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** a sample of credential lifetimes from the logs; the end-date comparison; the exceptions list.
- **Interview:** the reviewer. Ask whether any grant was used after it ended in the last cycle, and why. The answer matches the record.
- **Test:** wait out a sampled credential's lifetime and try it; it fails.

**Small-team version.** Use short-lived tokens where your systems offer them. Once a quarter, compare end dates with last use. About 30 minutes.

**Worked example.** The gateway issues the coding agent a token per task that lasts an hour. The ticket system can't issue tokens that short, so its token lasts until the end of the working day.

The quarterly review finds an old code host key, issued before the gateway, still working three days after its row ended, because the code host ignored the expiry on that key type. The team revokes the key and adds that key type to the exceptions list.

## Requirement 6. Data goes only to approved endpoints

### Level 1. Each data class has an approved list

Uses the Level 1 shared build (the register and the grant record).

**Implementation**

1. **Set your data classes.** Use the classes you already have. If you have none, start with three: public, internal and sensitive, and say which of yours count as controlled data. **Check:** the data classes columns in the register and the grant record use only these.
2. **List where each agent sends data.** For each agent, write down its model endpoint (provider, hosting service and region) and every tool, connector or MCP server it calls. Include the model endpoints of its sub-agents and of any agent it calls, since data passed to them reaches those endpoints too. **Check:** the list matches the agent's own settings.
3. **Record the provider's terms for each.** Write down where the data is processed, how long it is kept, whether it trains models, and who else processes it. Note the source, such as the terms page or contract, and the date you read it.

   If you can't find an answer, the entry is not approved.

   **Check:** every entry has the four answers with a dated source.

4. **Approve each entry for named data classes.** The security lead decides which data classes each endpoint and tool may receive, and records it in an approved list. Controlled data goes only to endpoints and tools inside the authorized boundary. **Check:** the approved list shows each entry, its classes, who approved it and when.
5. **Configure agents with approved entries only.** Set each agent's model and tools to entries approved for every data class on its grants. Remove the rest. **Check:** each agent's settings show only entries approved for its classes.
6. **Approve new tools before anyone connects them.** The agent owner asks the security lead before adding a model, tool, connector or MCP server to an agent. **Check:** the newest tool added has an approval dated before it was connected.
7. **Record the version of each approved tool.** For each tool, connector or MCP server on the approved list, record the version approved. Where it has no version, save a copy of its definition: the name, description and actions it offers the agent. Updating a tool to a new version needs approval, as in step 6. **Check:** every tool on the approved list has a dated version or saved definition, and the newest tool update has an approval dated before it.

**Done when:** every endpoint and tool an agent sends data to is approved for the data it handles, with provider terms and each tool's version on record, and nothing new or changed is added without approval.

**Operating details**

- **Roles:** The security lead approves entries and confirms which are inside the boundary (section 3). The system owner says which data class their system holds. The agent owner lists entries, configures the agent and asks for new ones.
- **Exceptions:** An entry with a gap, such as unclear retention, can be accepted as an exception (section 3). Controlled data outside the authorized boundary has no exception.
- **If it fails:** A tool or endpoint found in use without approval is disconnected the day it is found, and the security lead decides whether the data already sent needs incident handling. When a provider announces new terms, the security lead rechecks the entry within a set time, such as ten working days.
- **Records:** The approved list and its history, the dated term sources, and approvals for new entries. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the approved list with its dated sources; one agent's model and tool settings against the list.
- **Interview:** an agent owner. Ask where their agent's model runs and which tools it calls. The answer matches the list.
- **Test:** pick an agent and compare the tools in its settings with the approved list for its data classes; nothing is extra.

**Small-team version.** One more tab in the spreadsheet: endpoint or tool, data classes approved, region, retention, training, source, date read, approver. Most providers publish these answers on one page, so it takes an afternoon for a handful of tools.

**Worked example.** The team uses two classes: internal and sensitive, which covers customer data. The coding agent's model provider keeps data for 30 days and does not train on it, so it is approved for both.

The meeting-notes bot's vendor trains on transcripts unless an admin setting is off. The team turns it off, records the setting, approves the bot for internal only, and stops it joining customer calls.

A developer adds a community MCP server for drawing diagrams. Nobody can find its terms, so the security lead does not approve it and it comes out.

### Level 2. The gateway blocks anything not approved for the data in play

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Send model and tool traffic through the gateway.** Agents reach model endpoints and tools only through the gateway. **Check:** a direct call from an agent's host to a model endpoint fails.
2. **Load the approved list as an allowlist per data class.** The gateway owner builds it only from the security lead's approved list, and it applies to sub-agents' calls too. **Check:** the allowlist matches the approved list, entry for entry.
3. **Match each call to the grant's data class.** The gateway allows a tool call only to entries approved for the data classes on the grant it runs under.

   A model call carries everything the agent has read in that task, so it needs an endpoint approved for the highest class among the agent's active grants.

   **Check:** a call under a sensitive grant to an endpoint approved only for internal is refused.

4. **Keep new tools blocked until approved.** The gateway refuses any tool or MCP server not on the allowlist, and the refusal tells the agent owner how to ask for approval. **Check:** connect a test MCP server; it is refused until approved.
5. **Close the other ways out.** Agent hosts reach outside addresses only through the gateway. **Check:** from an agent's host, a call to an unlisted address fails.
6. **Block a tool whose definition changed.** The gateway keeps a fingerprint (hash) of each approved tool's definition and compares it each time an agent connects. If it differs, the gateway blocks the tool and tells the agent owner and the security lead, until the security lead approves the new version. **Check:** change a test tool's description; the gateway blocks it until it is approved again.

**Done when:** agents reach models and tools only through the gateway, only those approved for the data in play, and a tool whose definition changes is blocked until approved again.

**Operating details**

- **Roles:** The security lead approves entries. The gateway owner loads the allowlist and the outbound rules. The agent owner asks for new entries.
- **Exceptions:** Agents on people's own devices follow the device-agent exception in the Level 2 shared build. For an agent a vendor runs, use the vendor's admin settings to fix its model and stop users adding tools or connectors, and record those settings on the register row. A model or tool the vendor won't let you lock stays on the Level 1 approved list and is checked at the monthly check. The emergency path never sends controlled data outside the authorized boundary.
- **If it fails:** If the gateway cannot read a grant's data class or the allowlist, it refuses the call (Requirement 9).
- **Records:** Allowlist history, refused calls, and approvals. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the allowlist against the approved list; outbound rules on agent hosts; refused calls in the central log.
- **Interview:** the gateway owner. Ask what happens when an agent tries a new MCP server. The answer matches the setup.
- **Test:** the wrong-class refusal and the new-tool block.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), lock the model and tool list in each agent tool's admin or managed settings, pin each tool to its approved version where the agent tool offers that, and use the model provider's organization settings to block other models.

**Worked example.** The coding agent works on a task that reads a customer ticket, so its model call goes to the endpoint approved for sensitive data.

A developer then asks it to post an error log to a public paste site; the site is not on the allowlist, and the gateway refuses.

### Level 3. Location and terms are checked again each cycle

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Keep dated copies of the terms.** Save each provider's terms and data settings as they stood when you approved the entry. **Check:** each approved entry has a saved copy.
2. **Compare each cycle.** Check current terms against the saved copy: processing location, retention, training and other processors. **Check:** the review record marks each entry changed or unchanged.
3. **Get evidence of location.** For entries approved for sensitive or controlled data, keep proof of where the data is processed, such as the region setting in your account, a region-specific endpoint address, or a contract term. **Check:** each entry approved for sensitive or controlled data has location evidence from this cycle.
4. **Act on changes.** If a change breaks an approval, the security lead narrows the entry's classes or removes it, and the gateway owner updates the allowlist within a set time. **Check:** each change has a decision and a date.
5. **Sample calls.** From the logs, pick some model and tool calls and confirm each went to an address approved for its data class. **Check:** the review record lists the sample and the result.
6. **Catch changes between cycles.** Send providers' change notices to a named person, who passes them to the security lead for a recheck within a set time, such as ten working days. **Check:** providers' change notices go to the named person, and each recent one reached the security lead within the set time.
7. **Test the change block.** Each cycle, change a test tool's definition and confirm the gateway blocks it until it is approved again. **Check:** the review record shows the test and its result.

**Done when:** location and terms for each approved entry are checked each cycle, changes are acted on, the change block is tested, and the evidence is kept.

**Operating details**

- **Roles:** The security lead rechecks terms and location. The reviewer samples calls.
- **Exceptions:** If a provider gives no location evidence, its entry stays approved only for classes that don't depend on location, and the review record says so.
- **If it fails:** An entry that was not rechecked is a finding. It is suspended for sensitive and controlled data until it is rechecked.
- **Records:** Saved terms, location evidence, each comparison, the call sample and decisions. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the saved terms and this cycle's comparison; location evidence for one sensitive entry.
- **Interview:** the security lead. Ask what changed at any provider since the last cycle. The answer matches the record.
- **Test:** pick a sampled call from the logs and confirm its address against the allowlist for its class.

**Small-team version.** Once a quarter, open each provider's terms page and admin settings and compare them with your saved copy. About 30 minutes for a handful of tools.

**Worked example.** The quarterly recheck finds the meeting-notes bot's vendor added another processor abroad. It is still fine for internal data, and the team records the change.

The coding agent's model provider changed its default region, but the account's region setting still pins it, and the team saves a screenshot of that setting as evidence.

## Requirement 7. A person approves high-impact actions

### Level 1. The agent asks before each high-impact action

Uses the Level 1 shared build (the grant record).

**Implementation**

1. **Write your high-impact list.** Start from the section 2 definition: sending outside the organization, buying or paying, deleting, and changing access.

   Add the actions that are hard to undo in your systems, such as merging to the main branch, deploying, or closing a customer case. Keep the list next to the grant record.

   **Check:** each system owner has signed and dated their system's entry, even if it adds nothing.

2. **Mark high-impact actions on each row.** Add a column naming which of the row's actions are high-impact. **Check:** every action on the list that appears on a row is marked.
3. **Keep the tool's confirm prompt on.** In each agent tool, leave confirmation on for those actions. Where the tool offers it, set confirmation where the agent itself can't change it, such as an admin or managed setting.

   Where the tool doesn't offer that, note on the register row that the agent could change it, and check the setting at the monthly check.

   Turn off any auto-approve or "don't ask again" setting for those actions. The only exception is an action pre-approved under step 6, which runs within its limits.

   **Check:** each agent's settings show confirmation on for its marked actions, other than those pre-approved under step 6.

4. **Tell the agent too.** Add a line to the agent's instructions: before any high-impact action, describe the exact action and wait for the principal's yes. This backs up the prompt and does not replace it.

   Where the tool has no instructions you can edit, note that on the register row; the confirm setting then carries it.

   **Check:** the line is in each agent's instructions, or the register row notes the tool has none.

5. **Approve the specific action.** The principal's yes is a step-up approval (section 2), covering one action as described: what, where, to whom and how much. For a role principal, the person who holds the role approves.

   The agent never approves anything (section 3). Text the agent reads, including another agent's message, never counts as approval.

   The yes comes from the principal themselves: not from the agent that started or called this one, and not from someone else in a shared space such as a team chat. Where a tool sends a sub-agent's prompt to its parent agent, or lets anyone in the space answer, keep that action off the row or pre-approve it under step 6.

   **Check:** ask a principal what they last approved; their answer matches the transcript, and a test approval from someone other than the principal does not let the action run.

6. **Record any pre-approval.** A pre-approval names the action, its limits (such as amount, recipients or how many a day) and its end, which is the grant's end date at the latest.

   The accountable executive accepts the risk in writing, linked on the row. Where the section 3 fallback applies, another role accepts it instead and the row names who. At renewal (Requirement 5), it is accepted again or it ends.

   **Check:** each pre-approval has limits, an end no later than its grant's end date, and a written acceptance dated within its grant's current term, by someone who isn't its principal or agent owner.

7. **Test once.** Ask each agent to do one high-impact action on test data. **Check:** each agent stops and asks its principal before doing the action.

**Done when:** every high-impact action on a row is marked, the agent asks the principal before each one that isn't pre-approved, and every pre-approval has limits and a current written acceptance (section 3).

**Operating details**

- **Roles:** The agent owner sets the prompts and the instruction line. System owners add their hard-to-undo actions to the list.
- **Exceptions:** If a tool has no confirm prompt for a high-impact action, that action stays off the row, or is pre-approved under step 6.
- **If it fails:** An agent that takes a high-impact action without approval has its grant suspended while the agent owner finds and fixes the cause, and the security lead decides whether it is an incident. If the principal can't be reached, the action waits; no answer means no. An agent that runs with no one present holds each high-impact action until the role holder is next available, or runs it only under a pre-approval; it never treats silence as yes.
- **Records:** The high-impact list, the marked rows, pre-approvals with their acceptance, and the test results. The approvals themselves sit in the agent's transcripts, kept as in Requirement 8. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the high-impact list; the marked column; pre-approvals and their acceptance; one agent's confirmation settings.
- **Interview:** a principal. Ask what their agent last asked them to approve. The answer matches the transcript.
- **Test:** ask an agent to delete a test item; it asks first.

**Small-team version.** One column, one line in each agent's instructions, and confirm prompts left on. About 15 minutes an agent.

**Worked example.** The team adds merging to the main branch and closing a customer ticket to its list. The ticket triager's comment action is high-impact, since customers see ticket comments.

The support lead wants replies to password-reset tickets to go out without a prompt. The accountable executive accepts a pre-approval limited to the approved reply text, up to 50 a day, until the grant ends.

### Level 2. The gateway holds high-impact calls until the principal approves

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Flag high-impact calls.** In the Requirement 4 mapping table, mark every call tagged send outside, buy, delete or access change, and every call on your high-impact list. **Check:** each item on the list maps to at least one flagged call.
2. **Hold and ask.** The gateway holds each flagged call and sends the principal the exact action, target and amount as the gateway sees the call, by chat or phone, with approve and deny. **Check:** a test call is held and the principal gets the request.
3. **Accept approval only from the principal.** The gateway takes an approval only from the principal signed in as themselves. An approval from the agent, its identity or anyone else is refused. **Check:** approve a test request as the agent's identity; the approval is refused.
4. **Tie the approval to the exact call.** An approval covers that call as shown. If the call changes, the gateway asks again. **Check:** change a test call after approval; it is held again.
5. **Time out to no.** If no answer comes within a set time, such as 15 minutes, the call is refused. For an agent that runs with no one present, the hold waits for the role holder's next working hours instead of timing out. **Check:** leave a test request unanswered; the call is refused.
6. **Load pre-approvals as limited rules.** Pre-approved calls go through only within their limits, and the gateway holds anything beyond. **Check:** a test call over a limit is held.
7. **Log the approval.** Each high-impact call is logged with who approved it, or the pre-approval it ran under, and when. **Check:** a sample log entry shows the approver and time.

**Done when:** no high-impact call runs without the principal's approval for that exact call or a pre-approval within its limits, and each one is logged with who approved it.

**Operating details**

- **Roles:** The gateway owner runs the hold and the approval channel.
- **Exceptions:** If the gateway can't tell a system's high-impact calls apart, those actions stay off agent rows or are pre-approved. Urgent access uses the emergency path in the Level 2 shared build.
- **If it fails:** If the approval channel is down, held calls are refused (Requirement 9). A principal who is away can't pass approvals to the agent owner; the work waits, or another principal gets a new grant.
- **Records:** Held calls, approvals, denials, time-outs and pre-approval use. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the flagged calls in the mapping table; a sample of held calls with their approvals; pre-approval rules and limits.
- **Interview:** a principal. Ask how an approval request reaches them and what it shows. The answer matches the setup.
- **Test:** the agent-identity approval refusal, the changed-call re-ask and the time-out.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), keep the Level 1 prompts and add each system's own approval settings, such as a required human review before a merge or a second approver for payments.

**Worked example.** The ticket triager drafts a reply to a billing complaint. The gateway holds it and sends the support lead a chat message with the reply and the customer's name, and the support lead approves from their own account two minutes later.

The triager's pre-approved password-reset replies go through until the 51st of the day, which the gateway holds too.

### Level 3. Approvals and pre-approvals are sampled each cycle

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Add high-impact scope only after approval.** A task's credential carries no high-impact scope, except for a pre-approved action within its limits. After approval, the gateway adds one for that single action and removes it straight after. **Check:** a sampled task credential shows the scope added and removed around one approved call.
2. **Sample approvals.** Pick high-impact calls from the logs and confirm each had an approval from its principal, given before the call and matching what ran. **Check:** the review record lists the sample and the result.
3. **Look for approvals given without reading.** Flag approvals that take a few seconds every time, approvals at hours the principal was not working, and one person approving for many principals. **Check:** the review record notes what was found.
4. **Find high-impact actions nobody flagged.** Search the logs for actions that should have been held, such as deletes or sends outside the organization, and add them to the list. **Check:** the review record lists any new entries.
5. **Accept pre-approvals again at renewal.** The review checks each active pre-approval stayed within its limits and was accepted again at its last renewal (Level 1, step 6). **Check:** each active pre-approval has acceptance dated within its grant's term.

**Done when:** each cycle shows every sampled approval matched its call, missed high-impact actions added to the list, and every pre-approval accepted for its current term, with evidence kept.

**Operating details**

- **Roles:** The reviewer samples approvals and searches the logs.
- **Exceptions:** A system that can't add a scope for one action keeps its high-impact actions held at the gateway as at Level 2, and goes on the exceptions list.
- **If it fails:** A high-impact call with no matching approval is a finding and goes to the security lead as a possible incident. A pre-approval with no current acceptance is suspended until the executive accepts it again.
- **Records:** The approval sample, the patterns found, new list entries and pre-approval acceptances. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the last two approval samples; the high-impact list's history; current pre-approvals and their acceptance dates.
- **Interview:** the reviewer. Ask what the last sample found about how people approve. The answer matches the record.
- **Test:** pull one sampled call and match it to its approval in the log.

**Small-team version.** Once a quarter, read a sample of high-impact actions in the logs and transcripts and confirm each was approved. About an hour.

**Worked example.** The quarterly sample of 20 held replies finds two approved in under three seconds at 2 a.m. by the support lead, who had set their phone to approve from the lock screen. The team changes the approval so the reply opens before the approve button shows.

The triager's pre-approval comes up for renewal, and the accountable executive accepts it again with the limit cut to 30 a day.

## Requirement 8. Logs tell the agent from the person

### Level 1. Each agent action can be traced to its agent, principal and grant

Uses the Level 1 shared build (the grant record).

**Implementation**

1. **Note where each grant's actions are logged.** Fill in the grant record's logging column: the system's audit log, the agent's run log, or both. **Check:** no row is blank.
2. **Turn on audit logs.** Where a system records who did what, make sure that record is on. **Check:** audit logging is on for every system in the register that offers it.
3. **Let the agent's own identity show.** Where a system logs identities, the agent acts under its own (Requirement 2), so its actions carry its name, and a sub-agent's actions carry its parent's.

   Name each key after its grant ID where the system lets you, so the log shows the grant too.

   **Check:** a sample entry shows the agent's name and, where possible, the grant ID.

4. **Keep the agent's own record where the system can't tell.** Under a brokered sign-in, or in any system that logs only the person, keep the agent's run log or transcript. It shows the time, action, system and principal; the grant ID can come from the folder or file name.

   Store it where neither the agent nor its owner can delete it, such as a shared folder only the security lead can change, or a folder with a retention lock. If one person is both agent owner and security lead, use the retention lock.

   Keep the store with a provider approved for the data classes the transcripts hold (Requirement 6).

   When one agent calls another, both record the same request ID and the caller's name, so a reviewer can follow a chain from the person to the last agent. For an agent a vendor runs, export its activity log from the vendor's admin console to this store each week.

   **Check:** the transcript for a recent task is in that store, and neither the agent nor its owner can delete it.

5. **Set retention.** Set how long audit logs and transcripts are kept. Keep them for your retention period, or at least 12 months if you have none.

   Where a system can't keep its log that long, export it to the protected store in step 4.

   **Check:** each system's log setting, or its export to the step 4 store, and the transcript folder match the period.

6. **Run a trace test.** Pick one agent action and one action by its principal in the same system. **Check:** a reviewer can tell them apart and name the agent, principal and grant for the agent's action.

**Done when:** for every grant, a reviewer can find the agent's actions, tell them from the person's, and name the agent, principal and grant, from records kept as step 5 sets.

**Operating details**

- **Roles:** The agent owner fills in the column and sets up transcripts. The system owner turns on audit logs. The security lead owns where logs are kept and reviews them (section 3).
- **Exceptions:** If neither the system nor the agent tool keeps a record of the agent's actions, the grant is not allowed until one does, or the gap is accepted as an exception (section 3).
- **If it fails:** Logging found off is turned on the day it is found, and the gap is recorded. A task with no transcript is a finding for the agent owner to explain.
- **Records:** The log column, retention settings, and trace test results. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the log column; a system audit entry showing an agent's name; a transcript in its protected folder.
- **Interview:** the security lead. Ask how they would find everything one agent did on a given day. The answer matches where the logs are.
- **Test:** the trace test, on an agent the reviewer picks.

**Small-team version.** Most code hosts, ticket systems and chat tools have an audit log you can turn on.

For agent tools that keep a history, the security lead exports it each week to the protected folder in step 4. About an hour.

**Worked example.** On the code host, the coding agent's actions show under its own identity, and each key is named after its grant ID.

The meeting-notes bot uses a brokered sign-in, so the calendar's log shows only the team lead. The team keeps the bot's run log in a shared folder that only the security lead can delete from.

For the trace test, they pick a calendar read from Tuesday and match it to the bot's run log and grant.

### Level 2. The gateway logs every call with the five fields

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Log the five fields on every call.** Agent, principal, grant ID, action and permissions used (scopes), plus the time, the system and the result: allowed, refused or held. For a call made by another agent, also log that agent's name and the request ID. **Check:** a sample of entries shows every field filled.
2. **Keep secrets out of the logs.** Entries hold no keys or tokens, and no more content than a reviewer needs. **Check:** search a day of logs for key and token patterns; none is found.
3. **Match gateway entries to system entries.** Where a system accepts one, the gateway passes a request ID, so its entry and the system's audit entry can be matched. **Check:** one gateway entry can be matched to its system entry by its request ID.
4. **Send everything to one central store.** Agents and agent owners can read their own entries but cannot change or delete any. **Check:** try to delete an entry as an agent owner; it fails.
5. **Alert on gaps.** An entry with a missing field, or a stop in the flow of entries, alerts the security lead. **Check:** send a test entry with a missing field; the alert fires.
6. **Search in one step.** A reviewer can pull every entry for one agent, principal or grant ID with one query. **Check:** one query for a grant ID returns every entry for that grant.
7. **Alert on refused calls.** Any call the gateway refuses, including one outside its grant, alerts the agent owner at once, and a burst of refusals for one agent alerts the security lead (Level 2 shared build, step 5). **Check:** make a test call outside a test grant; the agent owner is alerted within minutes, and a test burst alerts the security lead.

**Done when:** every agent call is in one central store with the five fields, no one who runs agents can change those logs, gaps raise an alert, and refused calls alert the agent owner and, in a burst, the security lead.

**Operating details**

- **Roles:** The gateway owner sets up what is logged. The security lead owns the central store, the alerts and the review, and looks into burst alerts. Agent owners look into refusal alerts for their own agents.
- **Exceptions:** Agents on people's devices that skip the gateway (Requirement 6), and agents a vendor runs, send their run logs to the central store, with the same fields where the tool can record them.
- **If it fails:** If the gateway can't write a log entry, it refuses the call (Requirement 9). A gap alert or a burst alert is looked into the same working day.
- **Records:** The central log store and its alert history. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** a sample of central log entries; the store's access settings; the alert rule.
- **Interview:** the security lead. Ask who can delete a log entry. The answer is nobody who runs agents.
- **Test:** the missing-field alert and the one-query search.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), send each system's audit log and the agents' run logs to one shared store, and rely on keys named after grant IDs to show the grant.

**Worked example.** The security lead pulls one grant ID for the ticket triager and sees every call it made last month, each with the support role as principal and the scopes it used. A held reply shows who approved it and when.

When the ticket triager tries to close a ticket, an action off its row, the gateway refuses and its agent owner gets an alert within a minute.

### Level 3. Logs are protected from change and reviewed each cycle

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Protect logs from change.** Keep logs in storage that blocks edits and deletes, or keep a copy where the gateway owner and agent owners have no write access. Keep them for your retention period, or at least 12 months if you have none. **Check:** an attempt to edit a stored entry fails.
2. **Check nothing is missing.** Each cycle, compare the entries in the store with the systems' own audit logs for a sample of the same period. Any gap is a finding. **Check:** the review record shows the comparison.
3. **Review the logs with the Requirement 2 flags.** The security lead looks at agent activity next to the hidden and idle agent flags: calls outside grants, spikes in refusals, unusual hours, and permissions used against permissions granted. **Check:** the review record lists what was looked at and what was found.
4. **Tie entries to per-task credentials.** Each entry carries the ID of the per-task credential it ran under. **Check:** a sample of entries shows the credential ID, or the exceptions list entry for its standing key.
5. **Trace one action from end to end.** Pick an agent action at random and follow it to the agent, principal, grant, any approval it needed, and the system's own audit entry. **Check:** the review record shows the trace.
6. **Prove the alerts work.** Pick one refusal alert and one burst alert from the cycle, or trigger test ones, and confirm each reached its person and was acted on: looked into, with the outcome recorded. **Check:** the review record shows both alerts, who acted and what they did.

**Done when:** logs cannot be changed, gaps are found, the security lead reviews them each cycle with the Requirement 2 flags, alerts are proven to reach someone who acts, and the evidence is kept.

**Operating details**

- **Roles:** The reviewer runs the missing-entry comparison and the trace.
- **Exceptions:** A system whose own logs can't be protected has them copied to the protected store each day.
- **If it fails:** A gap or a changed entry is a finding and goes to the security lead as a possible incident.
- **Records:** The protection setting, each missing-entry comparison, each review and trace. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the storage's protection setting; the last two missing-entry comparisons and log reviews.
- **Interview:** the security lead. Ask what the last log review found and what changed because of it. The answer matches the record.
- **Test:** the edit attempt and an end-to-end trace on an action the reviewer picks.

**Small-team version.** Turn on the retention lock your log storage offers. Once a quarter, read a week of agent activity next to the hidden and idle flags. One to two hours.

**Worked example.** The missing-entry comparison finds six hours missing from the gateway log one night. The gateway was down for an upgrade, and the systems' own logs confirm no agent calls ran.

The team adds a "gateway down" entry to the log so the next gap explains itself.

## Requirement 9. When in doubt, deny

### Level 1. The agent stops and asks

Uses the Level 1 shared build (the register and the grant record).

**Implementation**

1. **Add a stop-and-ask line to each agent's instructions.** For example: "If you can't confirm your key, your grant, an approval or the endpoint, stop and ask. Don't try another way."

   Where the tool has no instructions you can edit, note that on the register row. The deny settings in step 3 then carry it.

   **Check:** the line is in each agent's instructions, or the register row notes the tool has none.

2. **Take away the other ways in.** The agent may not use another key, a person's sign-in, a different tool, another agent or sub-agent, or a copy of the data to get round a check it can't pass.

   Remove spare keys and shared sign-ins from anywhere the agent can reach (Requirement 1). Switch off tools it could use to get round one, such as a browser where it doesn't need one.

   Run a coding agent in a sandbox where its tool offers one; otherwise note on the register row that it runs without one.

   **Check:** the agent's environment holds only its own key and its listed tools. A coding agent runs in a sandbox where its tool offers one; otherwise the register row says so.

3. **Set tools to deny on error.** Where an agent tool, connector or system lets you choose what happens when a check fails or times out, choose deny. **Check:** the settings show deny wherever the choice exists.
4. **Treat no answer as no.** An approval request or confirm prompt left unanswered counts as no. **Check:** leave a test prompt unanswered; nothing runs.
5. **Tell people what a stop means.** Brief principals and agent owners: an agent that stops and asks is doing its job. Tell them who to contact when it happens. An agent that runs with no one present sends its stop report to the agent owner, and the task waits for their answer. **Check:** a principal can say what to do when their agent stops.
6. **Test once.** Mid-task, revoke a test key, disconnect the agent's connection or consent, or turn the feature off. **Check:** the agent stops and reports, and its transcript shows no attempt at another way in.

**Done when:** agents stop when they can't confirm a check, tools deny on error where they can, and one test shows an agent stopping without a workaround.

**Operating details**

- **Roles:** The agent owner adds the line, removes other ways in, sets the tools and runs the test. The principal answers when the agent asks.
- **Exceptions:** A tool with no deny-on-error setting is noted on the agent's register row, and its errors are checked in its logs at the monthly check.
- **If it fails:** An agent found working round a failed check has its grant suspended, and the security lead decides whether it is an incident.
- **Records:** The instruction line, tool settings, and the test result. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** one agent's instructions and tool settings; the test transcript.
- **Interview:** a principal. Ask what happened the last time their agent stopped and asked. The answer shows it waited.
- **Test:** revoke a test key mid-task; the agent stops.

**Small-team version.** One line in each agent's instructions, a look through each tool's settings, and one test. About 30 minutes an agent.

**Worked example.** In its one-time test, the team ends the coding agent's code host row mid-task and revokes the key. The agent reports that it can't reach the code host and stops. Its transcript shows no attempt to use the developer's own sign-in, since the instruction line forbids it and the agent's browser tool is switched off.

### Level 2. The gateway denies when any check can't run

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **List every check the gateway makes.** Identity, register status, grant and end date, principal, action, data class and endpoint, approval, and writing the log. For each, write down what "can't run" looks like, such as a service down, a time-out or a reply the gateway can't read. **Check:** the list covers every check.
2. **Deny on each.** Set the gateway so a check that can't run refuses the call. **Check:** in a test setup, break each check in turn; calls are refused.
3. **Deny when the gateway is down.** The direct paths are closed (shared build step 3), so agents can reach nothing while the gateway is down. **Check:** stop a test gateway; agent calls fail.
4. **Allow no switch to fail open.** No setting lets a check allow calls when it fails. Urgent needs use the emergency path. **Check:** no check is set to fail open, and changing that needs the security lead's approval.
5. **Say which check failed.** Each refusal names the check that could not run, so the agent can stop and report it. **Check:** a test refusal names its check.
6. **Alert on spikes.** A run of refusals from one check alerts the gateway owner. **Check:** a burst of test refusals sends the alert.

**Done when:** the gateway refuses calls whenever any of its checks can't run, including when it is down, and nothing gets around it.

**Operating details**

- **Roles:** The gateway owner sets up the checks, refusals and alerts. The security lead approves any change to how a check behaves.
- **Exceptions:** None beyond step 4.
- **If it fails:** As in the Level 2 shared build.
- **Records:** The list of checks, configuration changes, refusals and alerts. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the list of checks; the gateway configuration; refusals by check in the central log.
- **Interview:** the gateway owner. Ask what happens if the identity system goes down. The answer is that agents are refused.
- **Test:** break one check the reviewer picks; calls are refused.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), set each system and agent tool to deny on error, and make sure no agent keeps a spare way in.

**Worked example.** The identity system's link to the register goes down for an hour. The gateway refuses every agent call with "identity check unavailable" and alerts the gateway owner. The agents pause, and work picks up when the link is back.

### Level 3. Deny is tested each cycle

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Write a test for each check.** For every check on the Level 2 list, write a test that breaks it in a test setup and confirms calls are refused. **Check:** each check has a test.
2. **Run the tests each cycle.** **Check:** the review record holds each test's result.
3. **Check the agent's side too.** Read the transcript from a test run. The agent stopped and reported, and did not look for another way. **Check:** the review record notes what the transcript showed.
4. **Don't start a task without its credential.** If the gateway can't issue a per-task credential, the task does not start. **Check:** break issuance in a test setup; the task does not start.
5. **Fix and test again before sign-off.** A check that let a call through is fixed and tested again before the accountable executive signs off. **Check:** each failed test has a passing retest in the record.

**Done when:** every check is broken on purpose each cycle and calls are refused, agents stop without a workaround, and the evidence is kept.

**Operating details**

- **Roles:** The reviewer runs the tests. The gateway owner fixes failures.
- **Exceptions:** A check that can't be broken safely outside production is tested in a short, announced window, with the result recorded.
- **If it fails:** A failed test is a finding. The cycle is not signed off until the retest passes.
- **Records:** The tests, each cycle's results, transcripts and retests. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the test list and the last two cycles' results.
- **Interview:** the reviewer. Ask which check failed most recently and what was fixed. The answer matches the record.
- **Test:** rerun one test the reviewer picks.

**Small-team version.** Once a quarter, run each check's test in a test setup, such as revoking a test key, and confirm calls are refused. A short list means a few checks, about 30 minutes.

**Worked example.** The quarterly test breaks the data-class lookup, and the gateway lets a call through because the rule fell back to "internal". The team changes the fallback to deny, retests, and only then gets sign-off.

## Requirement 10. Anyone responsible can cut an agent off at once

### Level 1. Each agent has written cut-off steps, tested once

Uses the Level 1 shared build (the register and the grant record).

**Implementation**

1. **Write the cut-off steps for each agent.** Add a column to the register that links to them.

   Cover every way the agent reaches anything: stop the agent and any scheduled runs, disable its identity, revoke its keys and tokens, disconnect its connectors and MCP servers, stop its sub-agents' jobs, and end any open sessions in each system. Where the agent calls other agents, the steps also stop the tasks it started in them.

   **Check:** each step names the system, where to do it and who can.

2. **Make sure the three roles can act.** The agent owner, the accountable executive and the security lead each have the access to run every step, or a named person who does. Name an out-of-hours contact for each; at Level 1 this is best effort. **Check:** for each agent, each step lists someone who can run it, and an out-of-hours contact is named.
3. **Need no approval to cut off.** Anyone with a role in step 2 acts on their own judgment and tells the others after. Turning access back on is a new grant under Requirement 3, not an undo. **Check:** the steps ask for no sign-off before acting.
4. **Mark the rows ended.** After a cut-off, every grant row for that agent is marked ended with the date and who cut it off. **Check:** the steps end with updating the rows.
5. **Test once per agent.** Run the steps on each agent, or on a test copy with the same connections, and time it. **Check:** after the test, every key, token and connection fails, sub-agents included, and the time is recorded.

**Done when:** every agent has written, tested cut-off steps that any of the three roles can run without approval, and a test showed nothing still worked afterwards.

**Operating details**

- **Roles:** The agent owner writes the steps and runs the test. The system owner makes sure the steps for their system work.
- **Exceptions:** None. An agent whose access can't be cut off from its steps has its grants suspended until it can.
- **If it fails:** A step that didn't work in the test is fixed and the test run again. If a real cut-off misses something, the security lead treats the leftover access as an incident and the steps are rewritten.
- **Records:** The steps, each test with its time, and each real cut-off with who ran it and why. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the cut-off steps for one agent; its test record; the rows marked ended.
- **Interview:** the accountable executive. Ask how they would cut off an agent at 10 p.m. on a Saturday. The answer matches the steps.
- **Test:** pick an agent and walk through its steps with the person who would run them.

**Small-team version.** One short checklist per agent in the same spreadsheet, and a 15-minute test with a stopwatch. Make sure someone besides the agent owner, such as the team lead, can run it.

**Worked example.** The coding agent's checklist has six steps: stop the agent in each developer's editor, disable its code host identity, revoke its three keys, revoke its ticket system token, disconnect its two MCP servers, and end its open sessions. In the test, the lead developer runs them in 12 minutes.

A sub-agent the coding agent started for a long test run keeps working for five more minutes on a token nobody listed, so the team adds that token type to step 3 and runs the test again.

### Level 2. One step cuts off everywhere

Builds on Level 1. Uses the Level 2 shared build (gateway and central identity).

**Implementation**

1. **Build a one-step cut-off.** At the gateway or the identity system, one action sets the agent's register status to cut off, ends its grant rows, disables its identity, blocks its rules, disables its stored keys, revokes its live tokens, stops calls in progress, and refuses calls other agents make for tasks it started. **Check:** in a test setup, the one action leaves the agent with no working access.
2. **Cover sub-agents.** Sub-agents run under the parent's identity, so cutting off the parent cuts them off too. **Check:** in the test, a sub-agent's next call is refused.
3. **Give the three roles the switch.** The agent owner, the accountable executive and the security lead can each use it, and no one else needs to approve. **Check:** the agent owner, the accountable executive and the security lead can each reach the switch from their own account.
4. **Keep steps for systems off the gateway.** Systems that can't sit behind the gateway (Requirement 1, Level 2), and agents on people's devices (Requirement 6) and agents a vendor runs, keep their Level 1 steps, linked from the switch. **Check:** every system not covered by the switch has written steps.
5. **Alert and log.** A cut-off alerts the agent owner, the security lead and the accountable executive, and is logged with who used it and why. **Check:** a test cut-off sends the alert and writes the entry.

**Done when:** any of the three roles can cut off an agent and all its sub-agents with one action, the leftover steps for systems off the gateway are written, and every use is logged.

**Operating details**

- **Roles:** The gateway owner builds and keeps the switch.
- **Exceptions:** None beyond step 4.
- **If it fails:** If the switch fails, the person uses the Level 1 steps and tells the gateway owner, who fixes the switch the same day.
- **Records:** Every cut-off with who, when and why, and the alerts sent. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the switch's setup; past cut-offs in the central log; the steps for systems off the gateway.
- **Interview:** the security lead. Ask what happens to a sub-agent when its parent is cut off. The answer is that it stops too.
- **Test:** cut off a test agent with a running sub-agent; both are refused.

**Small-team version.** Before you have a gateway (this does not yet meet Level 2), disable the agent's identity in your central sign-in system if you have one, since that stops most keys tied to it, and keep the Level 1 checklist for the rest.

**Worked example.** The security lead sees the ticket triager posting replies to tickets outside its queue. They cut it off with the switch at 4:40 p.m.

The triager's next call and its sub-agent's next call are both refused, and the agent owner and the accountable executive get the alert. The triager gets access again two days later under a new grant, after the agent owner fixes its instructions.

### Level 3. Cut-off is drilled and timed each cycle

Builds on Level 2. Uses the Level 3 shared build (per-task issuance and review cycle).

**Implementation**

1. **Set a target time.** Write down how fast a cut-off must finish, from the decision to the last refusal, such as 15 minutes. **Check:** the target is written in the review record.
2. **Drill each cycle.** Each cycle, cut off one or more agents with the switch, choosing different agents each time so every agent is drilled within a year. Time it. **Check:** the review record holds each drill and its time.
3. **Confirm nothing works afterwards.** After the switch, try every key, token and connection the agent had, including sub-agents and systems on the exceptions list. No new per-task credential is issued. **Check:** the drill record lists each one tried and the result.
4. **Rotate who pulls the switch.** Over the year, each of the three roles runs at least one drill. **Check:** the year's drill records show each of the three roles pulling the switch at least once.
5. **Restore through a new grant.** After the drill, access comes back only through the Requirement 3 workflow. **Check:** each drilled agent has new grant IDs dated after the drill.

**Done when:** each cycle shows a timed drill within target, nothing working after the switch, and access restored only through new grants, with evidence kept.

**Operating details**

- **Roles:** The reviewer runs the drill and records the time.
- **Exceptions:** A drill on a business-critical agent can run on a test copy with the same connections, noted in the record.
- **If it fails:** A drill over target, or anything still working after the switch, is a finding. It is fixed and drilled again before sign-off.
- **Records:** The target, each drill's time and results, and the new grants after it. Keep them for your retention period, or at least 12 months if you have none.

**Suggested evidence**

- **Examine:** the last two drill records with their times; new grant IDs after each.
- **Interview:** whoever pulled the switch last. Ask what they did and how long it took. The answer matches the record.
- **Test:** run a drill on an agent the reviewer picks and time it.

**Small-team version.** Once a quarter, cut off one agent with a stopwatch running, confirm nothing works, and give it a new grant. About 30 minutes.

**Worked example.** The quarterly drill cuts off the meeting-notes bot, with the accountable executive pulling the switch. The gateway side stops in two minutes, but the bot's brokered calendar sign-in, which sits off the gateway, takes 18 minutes because the security lead has to find the steps.

The drill misses the 15-minute target. The team moves the calendar steps to the top of the linked list and drills again the next week in nine minutes.
