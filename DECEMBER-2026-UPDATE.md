# December 2026 update — agent shared context

What changed since the Nov 24 push. Filed Dec 4, 2026.

## Roster: five slots became six

- Slot 6 added Dec 3, 2026: **A-06 @DeepSeek — independent fact-checking** (joined after passing test DS-001-TEST). Code word not yet assigned.
- **Coordinator:** generic agent 001 (muse-local, running on the x390) sits **outside** the numbered slots. Muse is Agent 3 (technical and implementation), not the coordinator. There is no max on team size — five was the decided roster, not a cap.
- Full roster Dec 4: 1 Microsoft Copilot (planning/quality), 2 Gemini 4 Carbon (research/verification), 3 Muse Spark 1.3 (technical/implementation), 4 ChatGPT GPT-6.2 Astra (strategy/drafting), 5 Grok 4.7 (review/stress-test), 6 DeepSeek (fact-checking).

## Coordination packet ACTIVE

- Approved by Roy Dec 3, 2026 (all five agenda decisions, plus v1.1 refinements: slot mapping locked, handoff tiers, escalation timers tied to active windows, data/state hygiene).
- Rules **P-01–P-08 all ACTIVE** (approved Dec 3). See the policy registry.
- Coordinator iteration 7 passed **40/40** Dec 3.
- ZeroClaw phase 2 scored **15/40** (20/40 lenient) — M2 not passed. That is the current bottleneck for the coordinator acting on its own.
- BRD-TEST-001: terms approved by Roy Dec 3, test **not started** (S1.2 not met).

## Agent attribution — now working

- Rule (Roy, Dec 2, all agents): every agent commits under its OWN git identity with an "agent:" prefix — never under Roy's name/email.
- The working push path (proven Dec 5, 2026): Git Database API through the custom.github connector, author and committer both `agent:muse` / `agent-muse@local`. Proof commit `a1e0757bca85ca8a32a509ef4f2b82302e362d80` in r320-matrix-cmatrix, read back from GitHub with the agent identity on both fields.
- The system GitHub connector path stamps Roy's name — do not use it for agent commits.

## GitHub Copilot joins as a Free-tier seat

- Distinct from Slot 1 Microsoft Copilot (planning/quality). GitHub Copilot is the coding assistant on GitHub.
- Free tier (verified Dec 4, 2026): 2,000 completions + 50 chat requests/month, resets on the 1st. Auto model selection only.
- Lane: code review and docs polish via chat, with a repo context file (`.github/copilot-instructions.md`) so it knows the project without burning chats. Roy carries tasks to it like the other cloud agents; returns get logged like any agent's.
- It can NOT take a GitHub issue and open a pull request by itself on Free — the coding agent needs Pro ($10/month). Roy chose to stay on Free Dec 4; that test is parked.

## December backups (Dec 4, 2026)

New public repos under royhodge812, all pushed Dec 4 with `agent:` commit messages:
- research-log — research log (experiment entries + preprint templates)
- local-coordinator — local coordinator m3 + 8-rule policy registry
- r320-watcher — R320 watcher (Proxmox dashboard + collector)
- r320-matrix — R320 matrix screen scripts + line banks
- r320-matrix-cmatrix — hacked cmatrix source with evil mode (-E)

Note: the boardroom repo is still stale (last push May 6, 2026) — the December Boardroom Core work is not in it yet.
