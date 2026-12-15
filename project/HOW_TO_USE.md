# How to use this hub without disturbing Psysonic code branches

The meta/project-hub branch is documentation-only: since 2026-12-15 its tree holds just AGENTS.md, README.md and project/ (D-023). It is **not** the source branch for regular builds or PRs. GitHub and Git clients will not show its AGENTS.md while another branch (such as personal/integration-v2) is checked out.

## In a new assistant conversation

The project instructions ([PROJECT_INSTRUCTIONS.md](PROJECT_INSTRUCTIONS.md)) tell the assistant to read the **latest branch-specific** AGENTS.md, [living handoff issue #1](https://github.com/Puppies-On-Acid/psysonic/issues/1), WORKSTREAMS.md, DECISIONS.md and upstream CONTRIBUTING.md, then verify current GitHub SHA/PR/CI state. STATUS.md is a **redirect** to #1, not a second handoff. The issue is a navigation aid, not immutable truth. Chats about Navidrome, AudioMuse, Picard, Spindle or genre synthesis belong in other projects unless the task is specifically a Psysonic integration. HISTORY.md is large; search it or read its tail instead of loading it whole.

## Working in a Claude session (verified 2026-12-15)

Fast start:

~~~bash
git clone --depth 1 --branch meta/project-hub https://github.com/Puppies-On-Acid/psysonic.git hub   # docs, no auth needed
git ls-remote https://github.com/Psysonic/psysonic.git HEAD                                        # upstream main SHA
git ls-remote https://github.com/Puppies-On-Acid/psysonic.git                                      # all fork branch SHAs
~~~

What works and what does not:

- **Attach the fork first** (`add_repo` for Puppies-On-Acid/psysonic, access push). Until then the preset `GH_TOKEN` is invalid and the fork's REST API answers 403.
- **Use REST, not GraphQL.** `gh api repos/Puppies-On-Acid/psysonic/issues/1`, `.../issues?state=all`, `.../commits?sha=BRANCH`, `.../branches` work. `gh issue list`, `gh pr list` and other GraphQL-backed commands are blocked.
- **Cross-fork compare is blocked.** Compare within the fork through REST, and compare fork against upstream with `git` (fetch both, then `git rev-list`).
- **Upstream cannot be attached alongside the fork** (same repository name). Read upstream with `git clone`, `git fetch --depth=N` and `git ls-remote`. Upstream PR state and CI come from the owner, from issue/PR links, or from WebFetch.
- **WebFetch on github.com can be rate-limited.** Prefer git and `gh api`.
- **No Rust or Windows toolchain in the sandbox.** `cargo`, `npm test`, Clippy, coverage and benchmarks are run by the owner on Windows; record those results as **owner-reported** with the exact SHA.
- **Commit author (owner decision, 2026-12-15):** use the owner's GitHub account name, `Puppies-On-Acid`, with the GitHub noreply address the owner's merged upstream commits already use, `121469754+Puppies-On-Acid@users.noreply.github.com`, for hub and fork commits. Commit text never mentions assistants or tools (AGENTS.md, QUALITY_GATES.md).
- **Reading upstream beyond git:** `git ls-remote https://github.com/Psysonic/psysonic.git 'refs/pull/*/head'` lists PR head SHAs, and a `refs/pull/N/merge` ref normally exists only while PR N is open, so `git ls-remote ... 'refs/pull/*/merge'` approximates the open-PR list; fetch a head with `git fetch origin refs/pull/N/head` to read it. This gives no CI results, reviews or merged/closed state. Check merged status in `git log origin/main` (PR number appears in the subject). Upstream web pages may be refused by robots rules.
- Never open a PR, merge, delete or rewrite a branch without explicit owner approval, even though the credentials may technically allow it.

## In your local PowerShell (no branch checkout needed)

From your local Psysonic repository:

~~~powershell
cd D:\Projects\psysonic
git fetch origin meta/project-hub
git show origin/meta/project-hub:AGENTS.md
git show origin/meta/project-hub:project/WORKSTREAMS.md
~~~

Those commands display docs while leaving the checked-out development branch alone. If another AI tool (including a Claude Code review session) is running from personal/integration-v2, **explicitly provide the hub URL or direct it to git show**; it will not discover a hub-only AGENTS.md on its own.

## How to update progress

At the end of a meaningful session, reconcile live GitHub, update **handoff issue #1** only for the current verified checkpoint and next action, and update **the relevant numbered work issue** for task-level evidence. Update WORKSTREAMS only when broad lifecycle or index links change; append HISTORY for substantive permanent checkpoints; add explicit owner-approved decisions to DECISIONS. Governance changes in AGENTS.md or QUALITY_GATES need approval. The `meta/project-hub` branch remains documentation-only; never make a code PR or merge into integration merely for tracker bookkeeping.

GitHub Issues are enabled on this **public** repository and issue [#1](https://github.com/Puppies-On-Acid/psysonic/issues/1) is the single authoritative handoff. Its pre-2026-12-15 long-form body is archived in [archive/ISSUE-1-BODY_2026-12-15.md](archive/ISSUE-1-BODY_2026-12-15.md), and the older full STATUS snapshot is [archived](archive/STATUS_2026-10-24-pre-issues.md); never maintain two competing live status records.
