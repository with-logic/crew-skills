# Contributing

Thanks for helping improve the default `crew` skills tap.

This repo is the `core` tap shipped with
[`crew`](https://github.com/with-logic/crew) — every skill here is
discoverable via `crew search` and installable via `crew install
<name>`. That gives every change a wide blast radius, so this guide
sets the bar.

## Before You Open a PR

- Search existing skills, issues, and PRs first. If a skill in the
  same neighborhood already exists, prefer extending it over adding
  a near-duplicate.
- Keep PRs small and focused. One new skill, or one edit to one
  skill, per PR is easiest to review.
- For security issues, do not open a public issue. Email
  security@logic.inc. See [SECURITY.md](./SECURITY.md).
- Do not include secrets, credentials, customer data, or internal
  hostnames in any file — examples, fixtures, references, anything.
  Every line ships verbatim to every user.

## Adding a Skill

1. Create a new directory at the repo root named after the skill.
   Lowercase, hyphenated, no spaces (e.g. `python-testing`). The
   directory name *is* the install identifier — pick one you're
   willing to keep stable.
2. Write `SKILL.md` following the
   [Agent Skills specification](https://agentskills.io/specification).
   Frontmatter floor:
   ```yaml
   ---
   name: python-testing
   description: Run and write Python tests the way this team does.
   ---
   ```
3. Write the `description` carefully. It's what `crew search`
   surfaces and what agent coders use to decide whether to invoke
   the skill. One concrete sentence about *what the skill does and
   when to use it* — not marketing copy, not a feature list. Vague
   descriptions pollute search and degrade routing.
4. Keep the skill self-contained. All supporting files (templates,
   reference docs, agent configs) live inside the skill's directory
   and are referenced from `SKILL.md`. No orphan files; no
   dangling references.
5. Match the voice of the existing skills: direct, plain,
   instruction-shaped. No marketing puffery.
6. Open a pull request.

## Editing an Existing Skill

- Match the surrounding tone and structure. If you're rewriting a
  skill, say so in the PR description.
- Renaming a skill (the directory name) is a breaking change for
  anyone who has installed it — call this out explicitly in the PR.
  Prefer additive changes.

## Repo Plumbing

Workflows, dependabot config, security policy, and review prompt
mirror the patterns in the main
[`crew`](https://github.com/with-logic/crew) repo on purpose.
Consistency across the two repos is a feature; if you're changing
plumbing here, check whether the same change should land there
(or vice-versa).

## Review Expectations

Same-repository PRs opened by a human with current write access or
by official Dependabot get one automated review on open through the
shared OpenCode workflow. On eligible PRs, a human with current write
access can request another review by commenting exactly `/review`.
Fork PRs need human review.

PRs also get a human review. The automated reviewer uses
[.github/pr-review-prompt.md](./.github/pr-review-prompt.md).
Expect questions about:

- Whether the skill's `description` is concrete enough to route
  correctly.
- Whether the skill overlaps with something that already exists.
- Whether agent-executed instructions are safe (no untrusted shell,
  no symlink escape, no exfiltration paths).
- Whether the skill is self-contained and references resolve.

## Shared local review

Shared review skills and the PR-description helper come from `.crewrc` through
Crew. This repository has no dependency setup, so no other command installs
them.

Use a published [Crew release](https://crew.logic.inc/) with project manifests
(0.13+; 0.14.0 verified). Check `crew version` and Git read access to
`with-logic/skills`. Enable the agent if needed with
`crew agents enable codex` or `crew agents enable claude-code`, then run this
from the repository root:

```sh
crew install --latest --json
```

A failure exits nonzero; fix the reported cause and run it again. For a
`no_agents` result, enable your agent with the command above. A zero exit does
not prove that your agent is ready. The preparation checks of each review
confirm it.

Before **each required local review**, the coding agent refreshes again and
verifies the result. The "Required local review" section of `AGENTS.md` holds
that procedure.

Commit `.crewrc` and its Crew-generated `.crewrc.lock`. Plain `crew install`
retains the locked revision; `--latest` can advance it. Each refresh runs the
current `main` of `with-logic/skills` immediately. No one in this repository
reviews that revision first, so the local review trusts the maintainers of
`with-logic/skills`. The lock records the revision that ran. The agent does not
discard a lock advance. When the author asked the agent to open or update the
pull request, the agent commits it there (see `AGENTS.md`). Otherwise the author
commits it in the pull request under review, so that reviewers see it, or
discards it after the review with `git restore .crewrc.lock`. After a discard,
the installed copies are newer than the lock until the next `crew install`. If
`.crewrc.lock` conflicts with the base branch, keep the base branch's lock; the
next refresh can advance it again.
Downloaded project skills stay ignored. They are not skills of this tap: the
skills that this tap publishes are the top-level directories.
