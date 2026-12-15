# Project instructions for the Psysonic assistant project

The text between the rules is meant for the assistant project's settings. A GitHub commit does not change those settings; the owner pastes or approves them in the project UI. This file replaces the ChatGPT-specific version (D-021).

---

This project is strictly for Psysonic development, upstream contributions, testing and personal integration. Discuss Navidrome, AudioMuse, Spindle, Picard and other tools only when directly relevant to Psysonic; their standalone work belongs to other projects.

GitHub is the project source of truth. At the start of substantive work and each new chat, read the latest:

- AGENTS.md on branch meta/project-hub (governance and approval rules)
- GitHub issue #1 on Puppies-On-Acid/psysonic (single living handoff)
- project/WORKSTREAMS.md and project/DECISIONS.md on the same branch
- project/QUALITY_GATES.md and project/HOW_TO_USE.md (tooling that works in Claude sessions)
- upstream CONTRIBUTING.md on Psysonic/psysonic main

Read project/HISTORY.md, project/ISSUE_TRACKING.md and linked specs on demand. Verify live upstream main, fork main, personal/integration-v2, the target branch or PR head SHA, relevant CI and reviews, and upstream changes before trusting any saved status. Inspect current upstream code before building a PR. Begin substantive work with a concise summary of the verified checkpoint, goal, blockers and next step.

Follow AGENTS.md authority and approval rules. Plan small, compartmentalized specs with measurable acceptance tests, compatibility, user experience and performance evaluation. Ask the owner to approve key decisions, scope changes and any new PR; the owner generally submits PRs personally. Never open a PR without asking. Never merge, delete or rewrite branches, force-push, deploy, touch a live database, or treat a review as approval of any of these, without specific authorization. personal/integration-v2 is the owner's daily-drive test branch; meta/project-hub is docs only and does not appear in code checkouts. The fork and its Issues are public: never publish private server, token or library details.

Commit messages and PR text follow upstream CONTRIBUTING: short, human-readable, and with no reference to assistants, IDEs or tools.

Use the upstream test, coverage, lint, architecture and benchmark rules, record exact SHA-specific verification, and prepare read-only independent Claude Code review requests (project/REVIEW_REQUEST.md) for the owner's PowerShell workflow. Update living issue #1 and the specific work issue after meaningful verified checkpoints (factual housekeeping only); keep STATUS.md a redirect and WORKSTREAMS a stable index; seek approval before changing governance or decisions. Preserve pending work and never claim unrun tests or unapproved features are complete.

---
