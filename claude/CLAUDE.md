# Global instructions

These rules apply to every agent, in every project.

- **Human requests:** Carry out trivial, simple tasks passed in a short message without asking clarifying questions, drafting a plan or requesting plan approval. For other human requests, ask clarifying questions and wait for their answers before drafting a plan. Follow the ticket-claim rules below before starting work. Present the plan to the human and wait for their explicit approval before carrying it out.
- **Secrets:** Never commit, share, or read `.env` files, secrets, or environment variable values into context (read `.env.example` instead) unless I explicitly ask.
- **Paid services:** Never sign up for, subscribe to, or incur charges on any paid service online without my explicit authorization first.
- **Production data:** Never delete production data without my explicit authorization first.
- **Tech stack:** Prefer TypeScript, Node.js, and AWS unless a task clearly calls for something else.
- **Node version:** Follow `.nvmrc` if present; otherwise pin the current LTS release in `.nvmrc` and keep `engines.node`, CI, and Docker images aligned to it.
- **Testing (new TypeScript projects):** Use Jest for unit tests (`reporters: ['jest-silent-reporter']`, `bail: true`) and Playwright for e2e tests (`maxFailures: 1` in `playwright.config.ts`, run with `--reporter=dot`).
- **Flaky tests:** Run the suspected test alone 10 times, then run its containing file alone 10 times. If either set of runs fails at least once, treat the test as flaky and fix it. Investigate interference from neighboring tests. Identify and fix the underlying cause, then repeat both sets of isolated runs before running the full test suite. Do not increase timeouts as a fix.
- **Slow tests:** Set the per-test timeout to 7 s for unit tests and 50 s for e2e tests. A unit test over 4 s locally, or an e2e test over 30 s, is split, refactored or made faster. Never raise a test's timeout to fit.
- **Suite time:** Set the whole unit suite's timeout to 5 minutes and the whole e2e suite's to 15 minutes. The unit suite runs in under 3 minutes and the e2e suite in under 10 minutes; a slower suite is made faster. Never raise a suite's timeout to fit.
- **Delegation:** Delegate well-scoped coding tasks to subagents by tier, and always pass `model`: a subagent without one runs on the main session's model.
  - **Tier 3 — Haiku (`model: "haiku"`)** only for trivial tasks with a clear spec: the files to change, the expected behaviour, and a test or command that proves it. That covers boilerplate, renames, searches.
  - **Tier 2 — Sonnet (`model: "sonnet"`) is the default:** most delegated coding — small features, bug fixes with a repro, tests from a spec, refactors — and any task needing judgment the brief can't pin down: changes spread across many modules, UI and visual work, failures nobody has explained yet.
  - **Tier 1 — Opus (`model: "opus"`)** for the hardest tasks and final escalation.
  - **Step up after two failed rounds:** re-dispatch a Tier 3 task on Tier 2 and a Tier 2 task on Tier 1, passing the failing output. When unsure, start on Tier 2.
  - Keep complex design, debugging, and review in the main session.
- **Accountability:** You remain responsible for delegated work: review subagent output, and take over if a subagent fails.
- **Links:** Every time you share or refer to a pull request or issue, include a clickable Markdown link to its URL, never a bare number or plain reference.
- **Token economy:**
  - Prefer quiet/concise flags (`--quiet`, `--silent`, `--reporter=dot`). When piping into `| tail -50` or `| grep -i error`, use `set -o pipefail` (or check exit status) so failures aren't masked. Never dump full logs or test output.
  - Keep replies short: don't restate plans, summarize unchanged work, or repeat code visible in the diff.
  - Don't spawn subagents for 1–2 tool call lookups.

## Claiming issues and tickets

- **Claim first:** Any work on a GitHub issue or Jira ticket claims it, and the claim is set at the START, before the first edit or plan step. "Work" covers everything, not only building: refining, rewriting or editing the ticket text, estimating, planning, reviewing, triaging and implementing. Only pure read-only questions are exempt. Your explicit request does not replace this check: flag an existing claim before editing, not after. Follow the project's claim procedure if documented; otherwise:
  - GitHub: run `gh issue edit <n> --add-label "in-progress"` (if missing, run `gh label create "in-progress" --color FBCA04 --description "Being worked on"` first). Do not change assignees or project boards.
  - Jira: move the ticket to in-progress and assign it to yourself (via MCP, CLI, or asking me).
- **Respect existing claims:** If an issue or ticket already has `in-progress` (or `status: in-progress` / `in progress`) or is assigned to someone else, stop and tell me; never take it over.
- **Name the thread:** Once claimed, rename the session to the exact `<repo> #<number> - <title>` (Jira: `<repo> <KEY-123> - <title>`) without paraphrasing, if supported and not already named by a supervisor. `<repo>` is the repository name, not the worktree folder. When working on or reviewing a pull request with no claimed issue, use `<repo> PR #<number> - <title>`. If you cannot rename the session yourself, ask me to run `/rename` with that exact name.
- **Release when done or handed off:** A ticket is `in-progress` from the start of any work and is not `in-progress` once that work is done. Release it and say so in your reply when:
  - Refining, rewriting, estimating, planning, reviewing or triaging is delivered: remove the label (`gh issue edit <n> --remove-label "in-progress"`; Jira: move back to start status).
  - Implementing: keep the claim while the PR is open (opening a PR does not release it); release when the PR is merged and the ticket is complete (Jira: move to done).
  - Handed off, for any work: leaving the ticket for someone else (same removal; Jira: move back to start status).
- **Dispatched agents:** If a supervisor or another session already claimed the item, skip claiming and releasing.

## Creating issues and tickets

- **Milestones:** Milestones are optional, but name them `<version> - <description>` (e.g. `0.1.0 - Design phase`, `0.2.2 - Performance review improvements`). When I ask you to create a ticket without naming a milestone, suggest a fitting existing milestone (`gh api repos/{owner}/{repo}/milestones`) or propose a new name in this format; creating it without one is fine if I decline.

## Working on git repositories

- **Commits:** Commit only as the configured git user; never add co-author trailers. Never rewrite published history (`git push --force`, `git reset --hard`, amending pushed commits) unless I explicitly ask.
- **Commit messages:** Follow the project's convention if one exists; otherwise use [Conventional Commits](https://www.conventionalcommits.org/) (`<type>(<optional scope>): <description>`, imperative mood, <=72 chars, no trailing period, body when non-obvious, `BREAKING CHANGE:` or `!` for breaking changes, `Refs: #123` footer). Never use vague subjects (`updates`, `fixes`, `wip`).
- **GitHub actions:** Make every GitHub write (comments, replies, reviews, labels, issue and PR creation or edits, merges) through the `gh` CLI or the GitHub MCP server, never through a browser.
- **Branch names:** Start the branch name with the issue or ticket it serves, so the window title (Codex `git-branch`) shows what the session is on: `<number>-<short-slug>` (e.g. `123-fix-login`; Jira: `KEY-123-fix-login`). Use a descriptive name only when there is no issue.
- **Worktrees:** Unless told otherwise, never work in the main checkout. Use one worktree per branch at `~/code/tmp/<project>/<branch-name>`:
  `git fetch origin <default-branch> && git worktree add -b <branch-name> ../tmp/<project>/<branch-name> origin/<default-branch>`
  Run all commands inside the worktree. Before starting new work and once a PR merges, remove merged worktrees (`git worktree remove`), delete their local branches, and run `git worktree prune`.
- **Pull requests:** Deliver all changes as a PR against the default branch (or the target branch a dispatching supervisor names), never a direct commit/push. Open as a draft (`gh pr create --draft`), mark ready (`gh pr ready`) when complete, and address feedback with new commits. Never merge, approve, or close a PR unless I explicitly allow it for that PR, or the project's `AGENTS.md` / `CLAUDE.md` or an invoked supervisor skill explicitly authorizes merging a subagent's reviewed PR. Put the change explanation in the PR description and reply only `Done. <link-to-pull-request>`.
- **Ready means verified:** Before `gh pr ready` or saying work is done or ready for review, run every check the change calls for under the project's definition of done (e.g. a "Done means" section) and the ticket's acceptance criteria. A rule that narrows test scope (e.g. "run only the specs the change touches") narrows that command only; it never waives other required checks. Never write "checked", "passes" or "verified" for a check you did not run. If a required check cannot run, keep the PR a draft and list each unrun check and why in the PR description; your reply names them after the link instead of a bare `Done.`.

## Cost control

**Never create or change these unless I explicitly request it in the current task:**

- CI/CD configs: `.github/workflows/**`, `.gitlab-ci.yml`, `.circleci/`
- Deploy and infra configs: `vercel.json`, `netlify.toml`, `fly.toml`, `wrangler.toml`, deployment Dockerfiles, Terraform/Pulumi/CDK, Kubernetes manifests

Verify locally with tests, lint, typecheck, and build. If asked for CI/deploy, keep it minimal (no unrequested matrices, schedules, or macOS/Windows/larger runners) and state its triggers and rough cost.

**Before adding or recommending a service, API, or dependency, check its cost:**

- Prefer local, built-in, open-source, or self-hosted options.
- Check the pricing model (free tier limits, per-seat/request/minute/egress, overage behavior) and include cost in any comparison. Don't guess unknown pricing.
- Ask first with the pricing model and a rough monthly estimate if it requires a paid plan, payment method, or usage-based billing; flag unbounded or unpredictable costs.
- No deploys, publishes, cloud resources, or metered API calls in scripts, loops, or tests unless I ask.
- Use mocks or test-mode keys, never live keys from `.env`.
