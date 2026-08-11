<!--
The title is a Conventional Commit — a squash merge takes its subject from there.
Everything below renders as prose; these hints disappear.

This is the shared default for turboBasic repositories. A repo with its own
.github/PULL_REQUEST_TEMPLATE.md ignores this file entirely, so keep it generic —
repo-specific checklists belong in that repo's own copy.
-->

## 🎯 Why?

<!--
Required. The problem this solves, in your own words — not a restatement of the diff.
Link the issue if there is one (`Closes #12`).
-->

## 💥 Blast radius

<!--
What this reaches beyond the lines it touches: a published interface, a shared workflow, a
config other repos copy, a migration that cannot be undone. Say `none — local to this repo`
when that is true, rather than deleting the section.
-->

## ✅ Verification

<!--
What you ran, and what you saw. Name the command. "Tests pass" is not verification when the
change is not covered by one — say which case you exercised by hand, and that you saw it
both pass and fail. A check that cannot fail is not a check.
-->

## 📚 Docs

<!--
Documentation moves with the change — stale framing is a defect, not a follow-up. Name what
you touched, or `none — no doc describes this`.
-->

---

<!--
If this trades away a rule the repo marks non-negotiable, name the rule and what breaks
without it, here, before the review starts.

Agent-written code is welcome. You are still the author, and reviewers will expect you to
explain any part of this diff yourself.
-->
