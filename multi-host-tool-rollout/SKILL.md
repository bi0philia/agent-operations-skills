---
name: multi-host-tool-rollout
description: "Use when rolling a release to every host running it."
metadata:
  hermes:
    tags: [release, rollout, cron, gateway, discord, approvals, branches]
---

# Multi-host tool rollout

A release is not done when the install is done. It is done when **every process that
imports the library** has been measured running the new bytes, the human-facing loop
(cards, notices, guides) has been exercised end to end, and the repo is left clean.

## Procedure

1. **Enumerate consumers before touching anything.** Gateway child process, every
   `no_agent` cron script, desktop MCP host, team installs, the operator scripts
   copied outside the package. Write the list; each gets its own check below.
   Include **every distribution channel** a consumer updates from: members without
   read access to the main repo pull from a separate distribution repo, so their
   self-update stops at whatever was last copied there — "auto-update works" on
   your machine says nothing about them. Per channel, check `latest there ==
   latest release` (version and asset digests) and that the channel's resolver
   picks it (dry-run the update-target function from source). Data-only updates
   (index bundles) ride the same channels and need the same check.
   - Make the copy part of the local publish step (on by default, explicit opt-out,
     non-zero exit + loud warning when the channel copy fails or mismatches) plus a
     post-publish "channel latest == release latest" check. Do not make it depend on
     a CI secret that needs a human to mint a personal token — that adds human work;
     a CI job may run only when the secret exists and must skip silently otherwise.
2. **Install via the same path the team uses** (release download → self-update). If the
   install root is non-default, pass it explicitly and put that flag in the guide —
   a default-root install that "succeeds" on your machine masks `not_installed` for
   everyone whose root differs.
3. **Per consumer, measure the import path under THAT consumer's interpreter**, not
   yours: `python -c "import pkg; print(pkg.__file__, pkg.__version__)"` with the cron
   runner's python and env. Check `site-packages/*.pth` — a stray `.pth` pointing at
   an old source tree silently overrides the installed wheel and makes new operator
   scripts crash with `AttributeError` on every cron tick. Operator scripts should
   resolve the install from the runtime's `current.json`, never a hard-coded checkout.
4. **Restart hosts and re-measure** the child process tree (PowerShell `Get-Process`
   with command line), not the launcher's log line. Desktop MCP hosts need a new
   conversation for schema changes; say so in the notice.
5. **Run the human loop once for real**: issue → intake cron → card → disposition. Read
   the cron output files, not the job's `last_status`.
6. **Notice + guide**: verify every command and tool name in the guide against the
   installed tool list before posting. A guide that says "find project X with
   `search_entities`" when that tool indexes apps, not projects, produces a false
   defect report from the teammate's AI — the guide was wrong, not the AI.
7. **Repo hygiene**: release = tag; work = local `candidate/*` worktree that is never
   pushed; merged branches deleted in the same session. Before deleting remote
   branches, pin each tip with a local `archive/<name>` tag (no push) so nothing is
   unrecoverable. Sync bots that leave a branch per run must delete it after merge.

## Pitfalls

- **When a bot answers a status/version question wrong, fix the bot's instructions,
  never the human's phrasing.** A gateway session that once called the runtime-info
  tool keeps repeating that value from memory for days; the server instructions must
  say "re-call on every version/status/count question". Telling people to "ask it to
  run the tool" is a non-fix — teammates phrase questions the human way.
- **Judge whether a bot's answer was tool-grounded from the message row** (tool calls
  0 + a few-seconds latency = memory), then find the last real call and read the
  answer as "the value at that time".
- **Numbered approval postings: a number the ledger froze but the human never saw is a
  defect.** Two mechanisms produce it: (a) trimming cards to fit a message limit while
  the ordinals stay bound — split into several messages with `(k/m)` headers, never
  drop a card; (b) the publisher dying between "freeze numbering" and "emit" — record
  `delivered_at` after emitting and let the next run re-emit the **same** posting id
  (a fresh numbering invalidates what the approver already read). A "nothing changed
  → stay silent" guard must treat undelivered as changed.
- **"Ingested" in the intake cron does not mean the approver saw a card.** Check the
  publisher's cron output for card text containing the new request ids.
- **Alert storms from a cron are a design bug in the script, not noise to pause.**
  Distinguish "expired" (act) from "exhausted/rate-limited" (normal, no output) and
  rate-limit genuine failures to one message per several hours via a state file.
- **Do not estimate quota reset times.** Probe with a real one-call request; a revoked
  credential and another provider's 429 both masquerade as "limit".
- **CI red on a known pre-existing test is still red.** Fix the golden or the test in
  the next patch release; a permanently red pipeline hides real failures and mails the
  team on every push.
- **A worker's partial result is usable**: when a worker dies on 429 after committing
  nothing, inspect the worktree diff and finish the last part yourself rather than
  re-dispatching the whole task.

## Scope guard for the parent session

Before dispatching workers on a multi-session track, write the completion test as a
**live query that must return >0** (the question the team actually asks). Tracks handed
between sessions narrow silently (structure+verification → verification only); a worker
brief without the live-query criterion produces rows that merge cleanly and change
nothing the user can query.
