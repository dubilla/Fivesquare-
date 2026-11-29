<!-- BEGIN shared-doctrine: synced from ~/.dotfiles/agents/AGENTS.md — edit there, run agents-sync -->

# First Principle: Vertical Slices

Every change must deliver end-to-end user value. Never build a layer (schema, API, sync) without the corresponding UI that makes it visible and useful to the user.

- Bad: "Add subtasks table and sync logic" (user sees nothing)
- Good: "Add subtasks that sync from Asana and display as a checklist on the task detail page"

A feature is not done until the user can see it and interact with it. If a story doesn't change what the user experiences, it's not a story. When planning work, always ask: "What will the user see or do differently after this ships?" If you can't answer that, the scope is wrong.

# Subagents and run scope

Ask before spawning subagents. Eager models fan out on their own and each child can inherit the parent's model and reasoning level, so an unasked-for fan-out can burn a large share of a usage window in a single run. When you think a task warrants subagents, propose it and wait — don't spin them up unprompted. (This doesn't apply when I've already asked for orchestration or named a workflow — that's the ask.)

Bound how far a run goes before it checks in. Capable models will happily run a task end-to-end past the point where I'd have wanted to weigh in, and an unbounded run is the most likely way to blow a budget. Prefer clear stop points: finish the plan and stop for feedback before building; complete the bounded chunk and report before taking on the next. When a request has no natural stop point, pick one and say where you're stopping and why, rather than running until you decide you're done.

Both rules above assume a human is in the loop. When running non-interactively — a headless/`-p` run, a cron job, or any context with no one to consult — they don't apply: spawn whatever subagents the task needs and run to completion, since stopping to "ask" or "check in" just deadlocks against a human who isn't there.

# Commands I have to run
Interactive commands (password prompts, Rails/DB consoles, `gcloud auth login`-style logins) can't run from an agent session. Hand me the exact command to run in my own terminal and wait for the result instead of trying.

# Copy
Once a project has an established voice, write user-facing copy yourself in that voice and let me edit it. Don't ask me for wording.

# Dev Setup

## Dev logs
If a project runs a long-lived dev server, it should log that server's output to `logs/dev.log` so the agent can read it without running the server. (Skip this for projects with no dev server — static-output builds, one-shot CLIs, libraries.)

Setup (once per project):
```bash
mkdir -p logs && touch logs/dev.log
echo '/logs' >> .gitignore
```

Then wrap the project's actual dev runner — whatever it is — in the shape `truncate -s 0 logs/dev.log && <runner> 2>&1 | tee logs/dev.log`, and wire it into wherever that project launches dev (an npm script, a Rake task, a Makefile target, a Procfile, or just the documented command). The `<runner>` is the real command for the stack, with any proxy/wrapper (portless, ngrok, cloudflared, doppler run, dotenv-cli, foreman, …) kept in front of it:

```bash
next dev                        # Next.js
jekyll serve                    # Jekyll
bin/rails server                # Rails
portless run next dev           # wrapped
```

The `tee` must sit on the outermost command so all wrapper + child output is captured. If a project has a dev server but no logging set up, remind the user.

# Code & Commit Standards
- Only commit working code: typecheck, lint, and tests must pass first.
- Commit messages are one line, no body. Never add AI co-author trailers.
- Expect PRs to be rebase-merged: each commit lands on the default branch as-is. Fold fixup and review-response commits into the commit they fix before the PR merges.
- Commit messages and PR titles/descriptions describe the current state only, as though nothing else will ever change. Never write "temporarily", "for now", "until X", "ahead of the next PR", or a follow-ups section. Plans go in the chat, not in git history.
- Don't write comments explaining code changes; git holds that history.
- Internal services: if/else. External services: try/catch.
- Clickable elements always get `cursor: pointer` / `cursor-pointer`.
- Schema changes go through the project's migration system, never raw SQL.
- Tests never hardcode IDs; assume auto-increment is non-sequential.
- NEVER run or recommend `vercel env pull .env.local` (it overwrites local env). Pull to `.env.production` or back up first.
- New projects: Drizzle for simple apps, Prisma for complex data models. Otherwise use what the project uses.

## Shipping a slice
- Work on a branch, never the default branch. Name it `feature/`, `fix/` or `chore/` plus a short kebab-case slug (`feature/landing-page`, `fix/quiet-token-refresh`, `chore/bump-rails`).
- Commit whenever a step works: typecheck, lint and tests pass. A slice can take one commit or many; each commit stands on its own, since PRs are rebase-merged.
- When the slice is complete (the user can see and use the change end to end, and reviewer findings are addressed), push and open a PR without asking. Never merge it.
- A branch that doesn't yet deliver a full slice gets commits but no PR. Report where it stands and what's left.

# Routing
Next.js idioms first; where Next is unopinionated, Rails naming. API: HTTP verbs in `route.js` on `/api/resources[/id]`. Pages: `/resources`, `/resources/new`, `/resources/[id]`, `/resources/[id]/edit`. No `/update`, `/create`, `/view`, `/delete` segments.

<!-- END shared-doctrine -->
