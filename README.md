# Paperbark: an example product brain, from day 0 to day 30

> **Everything in this repository is made up.** Paperbark, its people, clients, numbers, entries, chats and emails are invented for the session series "Build your own product brain" by Anurag Kapse, Rivora Connect. No real company or person sits behind any of it.

Paperbark is an imaginary 11-year-old billing and invoicing platform for wholesalers: about 40 staff, five PMs, six departments. It set up a product brain from the free [Product Brain Starter](https://github.com/anurag-rivora/product-brain-starter) on 16 November 2026. This repo is that brain, with real commits on the story's dates. The story runs to 16 December 2026, so some commits are dated after the repository was published.

## The tags

| Tag | Date | What it shows |
|---|---|---|
| `day-0` | 16 Nov 2026 | AGENTS.md filled in, with the owners list and the change path. 13 entries across six departments, one proposal in the inbox, three transcripts and the partial-refunds brief. `incoming/` holds the three messages that arrive later |
| `rule-found` | 20 Nov 2026 | Session 1's fix: testing paid a wholesale partial refund with one approver. Aisha found Ruth's 3 Nov reply in the team chat and flagged it, and Ruth approved it as R-0023. The Engineering lead added K-0013 about the old refund module |
| `plan-approved` | 27 Nov 2026 | Partial refunds planned in nine steps that read R-0023, with a handoff for the coding agent |
| `before-the-change` | 7 Dec 2026 | A second feature, bulk refunds: its PRD (approved 4 Dec) cites R-0023, and its tech spec is being written |
| `day-30` | 16 Dec 2026 | The rule changed, and the change took one path: captured in Aisha's session (8 Dec), approved by Ruth in hers (9 Dec), flagged straight away (four files on Aisha's list), caught up the next day (10 Dec). A sales email that conflicts with the new rule waits as an open question for Ruth |

```
git checkout day-0          # or rule-found, plan-approved, before-the-change, day-30
python scripts/brain_health.py --today 2026-12-16
python scripts/brain_health.py --person "Ruth Adeyemi" --today 2026-12-16
```

## Try the change route yourself

1. `git switch -c try before-the-change`, then copy `.claude/settings.example.json` to `.claude/settings.json`, so each session starts with that person's list.
2. **Captured.** In a Claude Code session, say you're Aisha working on the bulk-refunds tech spec, and that finance changed the refund rule: paste `incoming/2026-12-08-billing-dev-thread.md`. At the end of the session, Claude asks who decided it and where, then proposes R-0031 in `brain/inbox/` for Ruth, the approver from the owners list. Nothing changes yet.
3. **Approved.** Run `git config user.name "Ruth Adeyemi"` in your copy, start a new session and say "approve R-0031". The `approve` skill marks R-0023 replaced and runs the citation check.
4. **Flagged.** `python scripts/brain_health.py --person "Aisha Rahman"` shows the four files that still cite R-0023, all on Aisha's list.
5. **The work catches up.** As Aisha, ask Claude to draft the PRD's changed lines, and approve them. The tech spec's next session reads R-0031.
6. Put `incoming/2026-12-09-email-tidewater-refund.md` into `sources/` and run capture. It conflicts with R-0031, so capture asks instead of picking a side.
7. Compare with `day-30`.

## How it's organised

The layout is the starter's. Three things to look at:

- **The owners list and the change path** sit in `AGENTS.md`, under "Who approves what" and "When a decision changes". Each department's lead approves the entries their department owns, and works in the brain. Feature files are approved by the feature's owner, named in its brief.
- **Every entry names its department**, and its file name carries the department (`<ID>-<department>-<short-title>.md`), so `.github/CODEOWNERS.example`, renamed to `CODEOWNERS` with your own teams, routes a pull request to the right reviewer.
- **`brain/waiting.md`** says what's waiting on whom. It is rebuilt after each approval and in the weekly health check, and each person's session starts with their own section.

The health reports are saved in `health/` as `.log` files, so the health check never counts its own report as a citation.

The skills, the nine planning steps and `scripts/brain_health.py` are the starter's, unchanged. Their examples (K-0001, Nadia Brooks) are the starter's own, so they don't appear in Paperbark's brain or its owners list.

Each commit is made by the made-up Paperbark person whose work it is, at a `paperbark.example` address. Nobody is behind those addresses.

Made with the [Product Brain Starter](https://github.com/anurag-rivora/product-brain-starter). MIT licence.
