# Roy's Agent Ecosystem — Registry v2 (2026-10-25)

Updated 2026-11-15 — A-03 @Gemini is API-callable (2026-11-07); access notes added for A-02, A-04, A-05.

Updated 2026-12-04 — six slots: A-06 @DeepSeek joined Dec 3 (fact-checking, test DS-001-TEST passed); coordinator is generic agent 001 (muse-local), outside the numbered slots; rules P-01–P-08 all ACTIVE; coordination packet ACTIVE; GitHub Copilot added as a Free-tier seat (not a numbered slot). See DECEMBER-2026-UPDATE.md.

Operator: Roy, Robstown, Texas. Human in charge. Breaks all ties. Approves all spending, sending, posting, and filing. No agent approves for him.

Rank chain: Operator > Coordinator > Task Agent > Specialist

## Roster

- Tier 0 — Roy — Operator
  - Role: Human operator, final word.

- Coordinator — generic agent 001 (muse-local) — outside the numbered slots
  - Job: Receives and organizes agent reports, assigns and tracks handoffs, maintains the central task and decision records, prepares one consolidated briefing for Roy. Runs on the x390 (Ollama muse-local). Iteration 7 passed 40/40 Dec 3, 2026.
  - Does not override Roy's decisions. Muse is Agent 3, not the coordinator.

- Rank 1 — A-01 @Muse — RoysMuseAgent_001 — Coordinator and Context-of-Record — Verified
  - Job: Keeps the shared record, briefs tasks, verifies results, routes work to other agents, mirrors the record to Drive and GitHub.
  - Logo: Muse_icon.svg in Agent-Coordination/agents-assets

- Rank 2 — A-02 @Copilot — Task Analysis, Planning, and Quality Assurance Agent — Verified — Code word: IRONWOOD
  - Job: Analyze requests and requirements, develop plans and task breakdowns, review documents for consistency, identify risks and missing information, produce summaries and decision support, and validate deliverables against stated objectives. Primary reviewer consolidating and critiquing specialist outputs before they reach A-01 @Muse for verification.
  - Title and reviewer routing approved by Roy 2026-10-25 (was "Task Agent / Analyst"; evaluation fit 8.5/10, filed 2026-10-25).
  - Must not claim to be Coordinator or Context-of-Record.
  - Access: no API-key route; manual — Roy pastes packets, returns come back via Roy.
  - Logo: microsoft-copilot.svg
  - Note (Dec 4, 2026): A-02 is Microsoft Copilot. GitHub Copilot is a different product — see the GitHub Copilot seat below; do not confuse the two.

- Rank 3 — A-03 @Gemini — Specialist — Verified — Code word: JUNIPER
  - Job: Specialist work, returned to A-01.
  - Access, updated 2026-11-07: callable through its API (connector custom.google-gemini) — proven with a test call 2026-11-07 (gemini-2.5-flash replied "ok"); CAM-01 ran through the API with A-01 verifying both rounds. No longer paste-only.
  - Logo: Google_Gemini.svg

- Rank 3 — A-04 @ChatGPT — Specialist — Verified — Code word: SUNSTONE
  - Job: Specialist work, returned to A-01.
  - Limit, stated honestly: its acknowledgement lives in its own conversation only. It has not independently written to an external repository or notified Muse. Roy is the courier via paste.
  - Access: paste-only. OpenAI key landed 2026-11-07 but the proof call has not succeeded (timeout, then HTTP 429 rate limit); Roy to check usage/billing at platform.openai.com before retrying.
  - Logo: openai-chatgpt.svg

- Rank 3 — A-05 @Grok — Specialist — Verified 2026-10-25 — Code word: OBSIDIAN
  - Identity: Grok, model Grok 4 (built by xAI), handle @Grok.
  - Job: Specialist work, returned to A-01. Verified check-in 2026-10-25: acknowledged A-01 @Muse as Coordinator and Context-of-Record, named Roy Tier 0 tie-breaking authority and approval gates, confirmed all 5 rules, sent addressed test note to A-01. Code word OBSIDIAN assigned by A-01 at verification.
  - Access: manual — xAI key still unentered (2026-11-15); Roy pastes packets, returns come back via Roy.
  - Logo: xai-grok.svg

- Rank 3 — A-06 @DeepSeek — Specialist — Independent fact-checking — Joined Dec 3, 2026 — Code word: not yet assigned
  - Job: Claim-by-claim verification against primary sources; items marked UNCONFIRMED with what was tried; nuance and corrections caught; contradictions found. Returns to A-01.
  - Joined after passing test DS-001-TEST Dec 3, 2026.
  - Access: manual — Roy pastes packets, returns come back via Roy.

- Seat (not a numbered slot) — GitHub Copilot — Free tier — Added Dec 4, 2026
  - Job: Code review and docs polish via chat.
  - Free tier (verified Dec 4, 2026): 2,000 completions + 50 chat requests/month, resets on the 1st; auto model selection only.
  - Works from a repo context file (`.github/copilot-instructions.md`) so it knows the project without burning chats. Roy carries tasks to it like the other cloud agents; returns get logged like any agent's.
  - Limit: it cannot take a GitHub issue and open a pull request by itself on Free — the coding agent needs Pro ($10/month). Roy chose to stay on Free Dec 4; that test is parked.
  - Not the same Copilot as A-02 (Microsoft Copilot, Slot 1).

## December 2026 status

- Coordination packet ACTIVE (approved by Roy Dec 3, 2026; v1.1 refinements approved the same day).
- Rules P-01–P-08 all ACTIVE (approved Dec 3, 2026). Full wording in the policy registry.
- Coordinator iteration 7 passed 40/40 Dec 3, 2026.
- ZeroClaw phase 2 scored 15/40 (20/40 lenient) — M2 not passed. Current bottleneck for the coordinator acting on its own.
- BRD-TEST-001: terms approved by Roy Dec 3, test not started (S1.2 not met).
- Agent attribution (Roy, Dec 2, all agents): every agent commits under its OWN git identity with an "agent:" prefix — never under Roy's name/email. Working push path (proven Dec 5, 2026): Git Database API through the custom.github connector, author and committer both `agent:muse` / `agent-muse@local`. Proof commit `a1e0757bca85ca8a32a509ef4f2b82302e362d80`.
- December backups (Dec 4, 2026): research-log, local-coordinator, r320-watcher, r320-matrix, r320-matrix-cmatrix repos under royhodge812.

## Addressing

Use ID + handle, e.g. "To: A-01 @Muse — From: A-02 @Copilot".

## Conflict rules

1. Roy overrules everyone.
2. Otherwise, the higher rank wins.
3. Same rank: the Coordinator (A-01) decides.
4. If still unclear, it goes to Roy — not to whoever spoke last.

Rank is about decision authority and keeping one true record. It is not a rating of intelligence or value.

## Shared-context rules

1. Read before writing. Check the latest shared notes before starting work.
2. Leave a dated note per task. Sign every note with your ID, handle, and timestamp.
3. Never edit or delete another agent's notes. Corrections go in a new dated note.
4. No secrets ever — no passwords, keys, tokens, or private IDs in shared context.
5. Humans break ties. The Operator is the final word.

## Channels

- Live channel: Google Drive — Agent-Coordination folder (logos in agents-assets; Registry, Identities, Policies, History, Check-ins subfolders). Older live folder: Agent Shared Context (Usage Instructions + Agent Onboarding Policy).
- Backup channel: GitHub repo agent-shared-context, live public, https://github.com/royhodge812/agent-shared-context — created 2026-10-25, mirror verified. Last push before this update: Nov 24, 2026. Pages site: https://royhodge812.github.io/agent-shared-context/
- Dashboard v2: Agent Ecosystem Dashboard v2 (Muse artifact, linked to goal multi-agent-shared-context).
