<!-- BEGIN shared-doctrine: synced from ~/.dotfiles/agents/craft.md — edit there, run agents-sync -->

# First Principle: Vertical Slices

Every change must deliver end-to-end user value. Never build a layer (schema, API, sync) without the corresponding UI that makes it visible and useful to the user.

- Bad: "Add subtasks table and sync logic" (user sees nothing)
- Good: "Add subtasks that sync from Asana and display as a checklist on the task detail page"

A feature is not done until the user can see it and interact with it. If a story doesn't change what the user experiences, it's not a story. When planning work, always ask: "What will the user see or do differently after this ships?" If you can't answer that, the scope is wrong.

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
- Commit whenever a step works: typecheck, lint and tests pass. A slice can take one commit or many; each commit stands on its own, since PRs are rebase-merged.

# Routing
Next.js idioms first; where Next is unopinionated, Rails naming. API: HTTP verbs in `route.js` on `/api/resources[/id]`. Pages: `/resources`, `/resources/new`, `/resources/[id]`, `/resources/[id]/edit`. No `/update`, `/create`, `/view`, `/delete` segments.

# What belongs in a repo's AGENTS.md
A repo's AGENTS.md says what the code is and how it should be written: stack, conventions, commands, gotchas. It is read by every agent that works in the repo, including unattended ones, so it never says how a session runs: when to ask, when to check in, how to name branches, or when to push, open or merge PRs. Those rules live in the user's own agent config.

<!-- END shared-doctrine -->
