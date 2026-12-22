# START HERE (updated 22 Dec 2026)

The system is prompts. Everything lives in `PROMPTS/` (Word copies; plain-text copies for the AI in `PROMPTS/Plain text (for the AI to read)/`). One prompt per stage, numbered. Source: `_build source/build6.py` (prompts) and `grok.py` (Grok edition).

## How to start
1. Run `00 Company setup` in Claude Code (or any AI that can save files; in Grok use `PROMPTS/Grok edition/`). It asks 5 things (folder, country, hours, goal, skills), builds the **Business Father** agent first, then walks you through the rest one stage at a time.
2. **Phase 0 = TOOLS + PERSON + SKILL.**
   - **TOOLS** (set up once, about 10 to 15 hours with PERSON): `00w1 GitHub home` (first, about 10 min, private repo = AI context), `00s Self-evolve loop` (about 15 min: feedback inbox, weekly 15-minute evolve review, changelog), `00f Stack` (AI firepower and routing, run after 00e). Optional: `00w2 Notion Command Centre`, `00w3 Google Drive`, `00w4 Arsenal`, later `00g Hive`.
   - **PERSON** (personal first, no selling): `00e` Life profile, `00a` Personal (intention, identity, foundations), `00b` Awareness week (7-day log, keep going while doing the rest), `00c` Founder page, `00d` Character sheet, XP, Proof Vault, lore and the daily logbook.
   - **SKILL** (the business): 01 Problem and People, 01a, 01b, 01c, 02, 03, 04, 05, 07; then 06 only after 3 testimonials. Part B (spare time): 08 Money, 09 Legal, 10 Brand, 11 Capacity, 12 Reviews, 13 Brandink kit. `14 Agents` is used when a stage needs an agent. `15 Founder audit` after 2 weeks, then monthly.
3. Order to run: 00, 00w1, 00s, 00e, 00f, 00a, 00b, 00c, 00d, then 01 onward.
4. **Phase 0 is done** at 5 paying clients (first may be a low-fee pilot, at least 3 full price) and at least 3,000 collected (stretch 6,000).

## Rules that never change
- Any country: every law, tax and bank step is researched from official sources and marked check this.
- **Three homes:** GitHub (private repo named after you) = AI context; Notion = human-facing docs (optional, bots write into it); Google Drive = everything else.
- **Scope alarm:** the Business Father challenges anything new that does not move the Phase 0 numbers and parks it in a LATER list. Evolving the system is capped (15 minutes a week) for the same reason.
- Never paste passwords, keys, bank or card numbers, other people's private details or raw data exports into any AI. Grok may hold your own profile, goals and memory (Ed's decision, for his own use); other users decide for themselves.
- Keep Notion pages private; never put tokens or bot code with keys on any page.

## Self-evolve loop (00s)
Tell the bot anything about the system (complaint, idea, result, a missed fact): it logs it in `Feedback/`. Once a week the Business Father runs a 15-minute EVOLVE review, proposes small versioned edits, applies low-risk ones and asks your yes for high-risk ones (safety, privacy, money, legal, permissions, deleting, new accounts, scope), re-tests each changed prompt and logs the score in `CHANGELOG.md`. Monthly retro with the Founder audit.

## Grok edition
`PROMPTS/Grok edition/`: Business Father for Grok (check-ins via Grok Automations, state kept as a COMPANY STATE block, feedback inbox as a block) and a guide to run the stages in chat. Grok cannot create or read files on your computer; Claude Code can.

## Older material
`Phase 0/` and `omega/` are the OLD docs (lessons, workbooks, Ed raw thoughts), kept as reference; old folder paths inside them are out of date. `PROMPTS/Tools/` has example spreadsheets (formulas not recalculated). See also `HANDOVER - Phase 0 prompt system (22 Dec 2026).md`, `FOLDER MAP - current structure.md`, `Stack and Hive - audit (22 Dec 2026).md`.
