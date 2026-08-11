# Security policy

The shared default for `turboBasic` repositories. A repo with its own `SECURITY.md` replaces this
file wholesale, so this one stays generic — what is actually worth attacking differs per repo, and
saying so is the useful part.

<!--
A repo-specific copy opens by saying what the repo is in security terms, and lists what is in scope
in order of how much it matters. That ordering is the whole value of the file: it tells a researcher
where to look and tells you what to fix first. Some shapes this takes:

- a shared workflow: untrusted PR input reaching a `run:` line, a token wider than the job needs,
  an action on a floating tag
- a library or CLI: a secret reaching a log record, input trusted that should not be, a file written
  somewhere it should not be
- a template or conventions repo: a weak default that propagates into every repo copying it — the
  blast radius is every downstream fork, not this repo
- infrastructure: a resource reachable that should not be, a permission broader than the task
-->

## 🎯 Scope

These are personal repositories. Most ship no service and are published to no package index; what
spreads is the shape of them, so a weak default that gets copied matters more than a bug in a
throwaway script.

Generally in scope:

- **Anything that lets untrusted input execute code or reach a credential.** Untrusted input
  interpolated into a shell command, a workflow that runs a fork's code with a privileged token, a
  deserialisation of something a stranger controls.
- **A secret that is reachable when it should not be.** A credential in a log line, an error
  message, a build artefact, or a test fixture.
- **A dependency or pinned action that should not be trusted.** A third-party action on a floating
  tag is a supply-chain exposure, not a style lapse: a tag can be retroactively repointed at
  malicious code, as CVE-2025-30066 did to `tj-actions/changed-files`.
- **A permission granted more broadly than the work requires.**

Generally not in scope: a theoretical weakness in something that runs only on my own machine with my
own input, or a scanner finding with no path to exploitation. Report it as a normal issue and it
will be read as one.

## 🏷️ Supported versions

There is no support matrix. The default branch is what is maintained. Where a repo publishes moving
tags, only the current major is maintained; if you pinned a commit SHA or an immutable version tag,
you own that copy.

## 📨 Reporting

Use GitHub's private vulnerability reporting on the affected repository — **Security** → **Report a
vulnerability**. It keeps the report unpublished while it is being looked at. If it is not enabled
there, contact [@turboBasic](https://github.com/turboBasic) directly and ask for it to be turned on.

Do not open a public issue for something exploitable. For something you think is merely
ill-advised, a public issue is the right place — that is a design argument, not a disclosure.

Useful reports say what an attacker gets, not only what is wrong. A working reproduction, however
crude, is worth more than a severity rating.

Expect a reply within a week. These are personal projects, not a staffed product; if that is too
slow for what you found, say so in the report and disclose on your own timeline. No bounty is
offered, and credit is given by default unless you would rather not be named.

## 🔑 Secrets

No secret belongs in a repository, in any form, including a test fixture. Secrets live in the
environment and are injected at process start; example credentials are visible fakes.

If you find a live credential committed anywhere in a repo's history, report it privately. Push
protection and secret scanning are on, so a recognised token format is blocked at push time. Neither
catches everything.
