# Fallback coordinator packet — v1 LIVE, Nov 16, 2026

**This replaces the draft.** The draft (`fallback-coordinator-packet-draft.md`) is superseded — do not use it. This v1 is the live fallback for when Muse, the lead coordinator, is unavailable — including a full 5-day Muse outage while usage resets.

**Plain summary first:** if Muse is down, Roy talks directly to Gemini in Gemini's own web chat. Gemini runs the team. ChatGPT is the backup coordinator. Roy stays in charge of every consequential decision. The shared record is the public GitHub repo `royhodge812/agent-shared-context` plus Roy's Google Drive folder "Agent-Coordination". Nothing in this packet needs Muse to work.

## 1. What actually happens in a 5-day Muse outage

**Stops, because it runs through Muse:**
- The 07:08 morning message, the 06:45 hotel reports, the hotel call-log pull, and the inbox triage scan every 30 minutes. None of these fire while Muse is down.
- The hourly longevity rounds, the daily repo watch, the ANNKE price watch, and the daily artifact sync.
- Any browser work, Gmail/Drive reads, or file work that Muse would normally do for Roy.
- The Gemini API route and the OpenAI API route that run through Muse's connectors. Those die with Muse, even when the underlying service is fine.

**Keeps working, because it does not run through Muse:**
- Roy's own accounts, opened directly in a browser: Gmail, Google Drive, GitHub, Gemini web chat, ChatGPT web chat, Copilot, Grok.
- The shared repo and its Pages site — they stay up as static pages.
- Roy's phone, his hotel work on site, and his files on Drive and on a flash drive.
- The other agents themselves — Gemini, ChatGPT, Copilot, Grok are separate services with their own usage. A Muse outage does not use up their usage.

**Tested Nov 16, 2026, 14:24–14:26 CST — read this before trusting any API route:**
- Gemini API through Muse: one `ok` reply at 14:24, then HTTP 429 Too Many Requests at 14:26 on the very next call. The API route is rate-limited right now. Do not plan around it, do not retry it in a loop.
- OpenAI API through Muse: HTTP 429 again at 14:24, same as Nov 7 and Nov 16 02:11. ChatGPT by API is out. ChatGPT by web chat (paste) is the only ChatGPT route.
- Conclusion: the fallback does NOT use any API. It uses Roy pasting into each agent's own web chat. That is the only route proven independent of Muse.

## 2. Who takes over

- **Acting coordinator: Gemini.** Its normal job is research and verification — check facts, label unknowns, don't invent. That is the coordinator's core job. Reach it at Gemini's web chat, by pasting. Keep fallback work small and on the queue — no new big strategy while Muse is down.
- **Backup coordinator: ChatGPT.** Use it only if Gemini is unreachable or stalls. It is better at drafting and strategy, weaker at verification, so anything it drafts must be checked before filing. Reach it at ChatGPT's web chat, by pasting.
- **Quality checker: Copilot.** Planning and quality review only. Manual paste, no API route.
- **Stress-tester: Grok.** Stress-testing only. Manual paste.
- **Laptop agent (OpenClaw on Roy's x390): NOT ready as a fallback yet.** The gateway fix is still pending and the clean-install backup step is still waiting on Roy. Do not count on it for this outage. It is the durable fix for next time — see section 7.
- **Roy is Tier 0, always.** He breaks ties and gives the yes on anything consequential. No agent approves for him.

## 3. Start it — Day 0, about 10 minutes

1. Open Gemini's web chat in a browser (not through Muse).
2. Paste the trigger message in section 4, word for word, followed by this packet (or the quick-start card, if you are short on time).
3. Give Gemini ONE task to start — the first item from the queue, or the one thing that matters most that day. One task, not a list.
4. Gemini replies with its plan and its closeout. Read the raw reply yourself before anything is filed or sent anywhere.
5. If Gemini does not reply, or stalls: do the same steps with ChatGPT instead, using the ChatGPT trigger in section 4.

That is the whole activation. There is no setup, no key, and no install.

## 4. Paste-ready messages — copy these exactly

**Trigger to Gemini (paste this first):**
> Muse is down — you are acting coordinator until Muse returns. Follow the fallback packet v1, Nov 16, 2026. Roy is Tier 0. Nothing consequential moves without his yes on that specific item. Max 3 active lanes. Every task ends with the closeout: Changed, Who, Done, Next, Next owner.

**Trigger to ChatGPT (only if Gemini is down):**
> Muse and Gemini are both down — you are acting coordinator until one of them returns. Follow the fallback packet v1, Nov 16, 2026. Roy is Tier 0. Nothing consequential moves without his yes on that specific item. Check everything before filing, because verification is not your strong side. Max 3 active lanes. Every task ends with the closeout: Changed, Who, Done, Next, Next owner.

**Task packet template (one task per paste, to whichever agent is doing it):**
> Task: [one sentence — what to do]
> Context: [one or two sentences — why, and what it is for]
> Deliverable: [exactly what Roy should get back]
> Boundary: [what it must NOT do — buy, send, post, file outside, contact anyone]
> Closeout: Changed, Who, Done, Next, Next owner.

## 5. The 5-day routine — keep it light

Hourly rounds failed in the longevity test (2 of 8 rounds in the 2-hour sprint, Nov 16). Do not repeat a failing cadence during an outage. Two check-ins a day is enough.

**Morning (Roy's call, about 15 minutes):**
- Roy gives Gemini 1 to 3 tasks, one paste each, from the queue. Max 3 active lanes.
- Gemini breaks each task into one small job per agent, with a plain deliverable and how Roy will check it.
- Roy pastes each job into that agent's own web chat (ChatGPT for drafting, Copilot for quality review, Grok for stress-testing).

**Evening (about 10 minutes):**
- Roy collects the raw replies, reads them himself, and pastes the ones that matter back to Gemini.
- Gemini writes one dated fallback log line per task: what was done, what is Held, what is unfinished, with the closeout for each.
- Roy saves that log in Drive "Agent-Coordination" and, if he can, in the shared repo as a dated note. Never by editing another agent's notes.

**All 5 days, the standing rules:**
- No spending, sending, posting, publishing, filing outside, provisioning, deleting, sharing publicly, changing an account, or signing anything without Roy's explicit yes on that specific item. Silence is never a yes. If time passes, the item stays Held — never auto-approved.
- Dane gate: nothing goes to Dane (report, draft, message, or printout) without Roy's yes that day. Never read or write Dane's live sheet ("601 E Ave A").
- No new agents, ranks, deadlines, or facts. Label unknowns as unknown. Report failures honestly.
- The deputy is acting coordinator, not Muse. It never dispatches other agents in Muse's name. It may ask another agent to do a task only by a packet Roy pastes, and it must say so plainly.
- Work only from the queue. Move a card only when its work is done or Roy says so. Write the change, date, and who did it on the card. Do not delete cards.
- A round still counts if at least 2 agents verify it. A missing agent is logged as "awaiting", not as a fail of the round. Its work is reassigned to the next capable agent, and the swap is logged.

## 6. Hand-back to Muse when the 5 days are over

1. Gemini stops coordinating the moment Muse returns. It does not keep going in parallel.
2. Before Roy closes the fallback, Gemini saves: (a) the dated fallback log — what was done, what is Held, what is unfinished, with the closeout for each task; (b) updated queue cards; (c) any new notes as dated notes, never by editing another agent's notes.
3. All three go in the shared repo and in Drive "Agent-Coordination". Roy pastes the log to Muse.
4. Muse verifies the log before anything in it is treated as settled. A returning agent reads the repo log first, then rejoins at the next round. It does not replay or redo rounds it missed.

## 7. Offline kit — copy these to a flash drive now, before an outage

No passwords, keys, tokens, or tenant Social Security numbers — never on a flash drive.
1. This packet (`fallback-coordinator-packet-v1.md`)
2. The quick-start card (`fallback-quick-start-5-day-muse-outage.md`)
3. Agent roster and roles (`~/workspace/your_files/agent-ecosystem-registry-demo-2026-10-24.md`) — note: this file lives under `your_files`, not under the goal folder; the draft had the wrong path.
4. Approval Matrix Policy (`~/workspace/goals/multi-agent-shared-context/files/approval-matrix-policy/Approval Matrix Policy.md`)
5. Team packets, Nov 4 (`~/workspace/goals/multi-agent-shared-context/files/team-packets-2026-11-04.md`)
6. The repo fallback policy (`policies/agent-fallback.md` in `royhodge812/agent-shared-context`, commit 4abe4a7, Nov 16)
7. Full briefing (`~/workspace/your_files/roy-full-briefing/roy-full-briefing.pdf`, 23 pp., Nov 15)
8. Check-in packets (`~/workspace/your_files/gemini-checkin-packet-2026-10-24.md`, `~/workspace/your_files/chatgpt-checkin-packet-2026-10-24.md`)
9. CAM-01 verified prices (`~/workspace/goals/multi-agent-shared-context/files/cam-01-verified-2026-11-07.md`) — note: kit price was still open Nov 7.

All 9 files above were verified to exist on Nov 16, 2026.

## 8. What this does NOT fix yet — the durable fallback

This v1 keeps Roy working for 5 days, but Roy is still the paste courier — he carries every message between agents by hand. That is the interim model, and Roy has already said it is interim only.

The durable fix is the local agent on Roy's own hardware (OpenClaw on the x390), which can call Gemini and ChatGPT directly without Muse and without Roy pasting. Its next steps are: Roy backs up `~/.openclaw`, then a clean install, then the gateway fix. Until that is done, there is no automatic fallback — v1 is the fallback.

## 9. Status and history

- Nov 16, 00:30–06:27: draft packet written, untested, needs Roy's yes.
- Nov 16, 05:23: Roy's rule — no single agent being inaccessible may stop the team. Repo policy `policies/agent-fallback.md` pushed, commit 4abe4a7: coordinator is a role, not a person; fallback order Muse → Gemini → ChatGPT → laptop agent; a round counts with at least 2 verified agents.
- Nov 16, 14:24–14:26: v1 built. Gemini API `ok` then 429; OpenAI API 429 again. API routes ruled out as fallback transport. Web-chat paste is the fallback transport. Kit files verified. Draft superseded.
- Status: v1 LIVE in the workspace. Push to the shared repo is prepared, not yet pushed — Roy's yes needed for the public-repo push.
