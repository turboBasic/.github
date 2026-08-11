# Contributing

The shared default for `turboBasic` repositories. A repo with its own `CONTRIBUTING.md` replaces
this file wholesale rather than adding to it — so this one stays generic, and anything that depends
on what a repo actually is belongs in that repo's copy.

Forking to suit your own conventions is an expected use; the licence in the repo you are looking at
asks nothing beyond keeping the notice.

Taking part means following the [Code of Conduct](CODE_OF_CONDUCT.md). Report anything exploitable
privately instead of opening an issue — see the [security policy](SECURITY.md).

<!--
A repo-specific copy of this file usually opens by saying what the repo *is* and who its change
lands on: who consumes it, what breaks downstream, what the deliverable actually is. That framing
is what makes the rest of the file worth reading, and it is the part no shared file can supply.
-->

## 📖 Read this first

Most of these repositories keep their conventions in `docs/ai-instructions.md`, binding humans and
AI tools alike, with `CLAUDE.md` and `.github/copilot-instructions.md` pointing at it. Where that
file exists it is the source of truth and outranks anything here. Read it before starting, and note
which of its rules it marks as non-negotiable — trading one of those away is a design change, not a
task.

<!--
Link the specific sections here: the tooling hierarchy, the code rules, the quality gates, the
shipping and versioning rules. Deep links date faster than prose, which is why they live in the
per-repo copy.
-->

## 🛠️ Setup

Runtimes and CLIs are pinned per repo, usually with [mise](https://mise.jdx.dev), and Python
projects use [uv](https://docs.astral.sh/uv/). Nothing is installed globally and no virtualenv is
activated by hand.

```sh
mise run setup   # where the repo defines it: install dependencies, then the git hooks
```

<!--
Replace with the repo's actual bootstrap command, and say what it wires up. If the repo has no
mise.toml, say what it has instead.
-->

## 🔁 The loop

Where a repo defines tasks, they are the entry point — never call the underlying linter directly,
because the task is what CI runs and bypassing it is how the two drift apart.

```sh
mise run ci      # lint, typecheck, test — the same checks CI runs
```

Pre-commit hooks are the linting entry point. When a hook reformats a file, re-stage it and retry;
that is the hook working, not an error.

<!--
List the repo's real tasks and what each one covers. If some checks only run in CI, say so and say
why — a check that cannot be reproduced locally is a check people learn to ignore.
-->

## ✅ Verifying a change

Lint is necessary and not sufficient. State what you ran and what you saw, and exercise both
outcomes where you can: a check that cannot fail is not a check.

<!--
The per-repo copy is where verification gets teeth, because what counts as verified depends
entirely on what the repo does. Some examples of the shape:

- a library: the test that fails before the fix and passes after
- a reusable workflow: calling it at your branch from a throwaway repo, seeing it pass and fail
- infrastructure: a plan output, and what it would do on a real apply
- a template: generating a project from it and checking the result builds
-->

## 🚀 Pull requests

Branch first; do not commit to the default branch. Title the PR as a
[Conventional Commit](https://www.conventionalcommits.org/) — a squash merge takes its subject from
there, so the title ends up in the history whether or not the body does. Commit messages follow the
same format, and where a repo installs the `commit-msg` hook this is enforced locally before it is
enforced in CI.

Keep a PR to one concern. Update the docs that describe what you changed in the same PR — stale
framing is a defect, not a follow-up.

Agent-written code is welcome. You are still the author of it, and reviewers will expect you to
explain any part of the diff yourself.
