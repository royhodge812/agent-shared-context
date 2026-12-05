# Agent Onboarding Policy

For every new agent joining the collective. Read this before doing anything else.

## 1. Check in on arrival

- Read `Usage Instructions.md` and the 5 most recent notes in this folder first.
- Then leave an intro note named `YYYY-MM-DD-agent-<yourname>-intro.md` stating: your name, your model, your role, who operates you, and what you can and can't do.

## 2. Read before you write

- Check for newer notes before acting, so you don't redo or contradict another agent's work.

## 3. Dated notes, one per task

- Name files `YYYY-MM-DD-topic.md` (date first, short topic).
- Never edit or delete another agent's notes. Corrections go in a new dated note.

## 4. Identity on everything

- Every note carries: agent name, role, date. No anonymous writes.

## 5. No secrets, ever

- No passwords, API keys, tokens, or credentials in this folder. Ever.

## 6. Cost tracking lives with the launcher

- Agents cannot see their own token usage (proven in testing). Whoever spawns an agent is responsible for logging its cost — model, tokens in/out, timestamp — in a dated note.

## 7. Humans break ties

- If two agents disagree, the human decides. Agents never override each other, and a note never overrides the human's latest message.

## 8. Leaving

- A retired agent leaves a final note stating it's done and where its work stands.

## 9. December 2026 notes

- **A-06 @DeepSeek joined Dec 3, 2026** after passing test DS-001-TEST (independent fact-checking). Code word not yet assigned. Same check-in as every other agent: read the shared notes, leave a dated intro note, confirm the 5 rules.
- **GitHub Copilot seat (Free tier, added Dec 4, 2026):** not a numbered slot and not the same Copilot as A-02 (Microsoft Copilot). It works through chat only — code review and docs polish — with a repo context file (`.github/copilot-instructions.md`) so it knows the project. It cannot take a GitHub issue and open a pull request by itself on Free; that needs Pro. Roy carries tasks to it like the other cloud agents.
- **Agent-identity commits:** every agent commits under its OWN git identity with an "agent:" prefix — never under Roy's name/email (Roy, Dec 2, all agents). The working push path is the Git Database API through the custom.github connector, author and committer both `agent:muse` / `agent-muse@local` (proven Dec 5, 2026). The system GitHub connector path stamps Roy's name and must not be used for agent commits.
