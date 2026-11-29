# Changelog

## 2.0.1 (2026-11-29)

- **Register duration check fixed.** The Grant Record flag measured a grant from its start date. It now measures from the approval date, as Requirement 5 and Annex B say, so a grant that starts after approval can no longer run past P1 and still show OK. The standard's text doesn't change for this fix.
- **Vault keys stay out of the model.** Annex B, Requirement 1, Level 1, step 4 told you to point the agent at its vault entry so it reads the key at run time, which puts the key in what the model reads. The platform's credential integration now pulls the key from the vault instead, so the key never appears in what the model reads. Step 2's check and the matching Annex C line now name the platform, not the agent, as the reader of the vault.
- **Shared keys end with their last grant.** Requirement 1 issues one key per agent per system, covering several grant rows, but Requirement 5, step 3 set a key's expiry to one row's end date. Annex B now sets a shared key's expiry to the latest end date among its rows. When an earlier row ends, step 6 removes that row's access by narrowing the key's scope, or by issuing a new key for the remaining rows where the system can't narrow it. Step 5 keeps a shared key on renewal. The matching Annex C lines changed with it.

## 2.0 (2026-11-28)

- **Identity comes first.** You register every agent with an identity of its own, an owner who answers for it and a backup owner who takes it over when the owner leaves.
- **Brokered sign-in moved to last resort.** The order now runs delegated identity, then a key issued to the agent alone, then brokered sign-in. A system that fits none of them stays closed to agents.
- **Each requirement has three levels.** Level 1 is written down and followed by habit, and Annex B shows how a team of two can meet it. Level 2 puts the rules into systems: one agent gateway that every agent call passes through, plus central identity. Level 3 proves the rules hold, with access issued per task and one review cycle that keeps evidence. You pick the level each requirement needs and stop there.
- **Limits have defaults.** A parameter table sets values such as a 90-day maximum grant, 500 calls an hour, and caps of $500 per transaction and $2,000 a day for agents that move money. You keep each default or set your own and record the date you set it.
- **The crosswalk widened.** Annex D maps each requirement to NIST SP 800-53 Rev. 5, NIST SP 800-171, the NIST AI RMF and its generative AI profile (NIST AI 600-1), NIST SP 800-207, the CISA Zero Trust Maturity Model 2.0, three OWASP agentic and LLM guides, ISO/IEC 42001, ISO/IEC 27001 and AIUC-1. The new column lists SP 800-171 Rev. 2 and Rev. 3 references where available. It flags rows with no equivalent and marks mappings that apply only to the base SP 800-53 control, not the enhancement.

## 1.0 (October 2026)

- First published version, with brokered sign-in first of three access patterns.
