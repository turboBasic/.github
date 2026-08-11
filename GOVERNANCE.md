# Governance

Short, because the honest answer is short: these are personal repositories and
[@turboBasic](https://github.com/turboBasic) decides. This file exists so that is written down
rather than assumed — a contributor deserves to know what they are walking into before spending an
evening on a pull request.

There is no committee, no vote, and no roadmap you can lobby. What there is, is a set of rules about
how the decision gets made.

## 👤 Who decides what

- **Maintainer** ([@turboBasic](https://github.com/turboBasic)) — merges, releases, direction, and
  the final call on any disagreement. Currently the only person in this role, and the
  [bus factor](https://en.wikipedia.org/wiki/Bus_factor) is therefore one. Anything you depend on,
  you should be prepared to fork.
- **Contributor** — anyone who opens a useful issue or pull request. No formal status, no CLA to
  sign, no barrier beyond the [Code of Conduct](CODE_OF_CONDUCT.md).

If a repo ever grows a second maintainer, that will be named in that repo's own `GOVERNANCE.md`
rather than here.

## ⚖️ How decisions get made

1. **Conventions are the default.** Where a repo documents its conventions —
   usually `docs/ai-instructions.md` — those are the answer, and a change that follows them needs no
   discussion beyond the review.
2. **A rule marked non-negotiable is a design change, not a task.** Where a repo marks a rule that
   way, trading it away needs the trade named explicitly and agreed before the code is written.
   Reasons: breaking it is irreversible, weakens security, or silently breaks a consumer.
3. **Everything else is a judgement call, made in the open.** On the issue or the PR, with the
   reasoning written down. "I prefer it this way" is a legitimate reason and will be stated as one
   rather than dressed up as a technical necessity.
4. **Disagreement is resolved by argument, then by decision.** You are entitled to make the case
   once, properly, and to have it engaged with on the merits. You are not entitled to relitigate it
   after the call is made. If the call turns out wrong, reopening it with new information is
   welcome.

Silence is not consent — it usually means I have not read it yet.

## 🚫 What gets rejected

- A change that trades away a documented non-negotiable without saying so.
- A feature that only serves one setup, where a fork is the better answer.
- Scope that arrived without a problem attached.
- A change with no way to tell whether it works.

Rejection is about the change, not the person, and comes with a reason. See
[Contributing](CONTRIBUTING.md) for what makes a change likely to land.

## 🏷️ Releases and breakage

Where a repo publishes versions, it says so in its own README, including whether a tag moves.
Anything that would break an existing user gets a new major version rather than a quiet update.

Where a repo is unversioned, the default branch is all there is, and it can change under you.

## 📦 If this stops being maintained

An archived repository is a maintained one that stopped, and archiving is the intended signal — it
is better than a repo that silently rots. If a project you rely on is archived, fork it. The licence
exists to make that a normal thing to do rather than an escalation.
