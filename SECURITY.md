# Security policy

This repository, **cicd**, holds the reusable GitHub Actions workflows every kyr repository calls: `c-quality.yml` and
`c-release.yml`, and `lint.yml`, which audits this repository's own workflows. A caller pins an exact tag (`@v2.3.3`). This file says
how to report a vulnerability in them, which versions get fixes, and what the repository does to find problems first.

## Report a vulnerability

Use GitHub's private vulnerability reporting: open this repository's **Security** tab and press **Report a vulnerability**. Only the
maintainer sees your report. Do not open a public issue, a pull request or a discussion about it, and do not publish it before it is
fixed.

If there is no such button: GitHub shows it only on a public repository whose owner has switched it on. Then open an issue here titled
"Security contact", with nothing else in it, and you will get a private way to send the report. Never put details in that issue.

What helps in a report:

- the tag (or the commit) of the workflow, and the job and step;
- what an attacker controls (a pull request from a fork, a branch or tag name, a commit message, an issue's text, a file in the
  caller's repository, an artifact) and what they gain (a value run as code, a token or a secret read, a write to the caller's
  repository or its releases, a release accepted whose assets do not match their sums);
- the steps to reproduce it, and a proof of concept if you have one;
- whether anyone else knows of it, and whether you plan to publish it;
- how you want to be credited, or that you do not want to be.

## What happens next

This is a one-person project. The times are the ones every kyr repository aims for, in calendar days from your report; if we miss one,
we tell you why and when to expect it.

| Step | What you get | Within |
|---|---|---|
| Acknowledgement | a reply saying the report arrived | 7 days |
| Assessment | whether we can reproduce it, how severe we think it is, and what we plan to do | 21 days |
| Fix | a fixed tag: critical 14 days, high 30, medium 90, low the next planned tag | by severity |
| Disclosure | a published advisory, once the fixed tag is out | at the latest 90 days after the report, unless we agree otherwise |

## Supported versions

Only the newest tag (v2.3.3 today). A fix comes as a new tag, never as a moved one; each caller takes it by moving its pin. The tag
`v2` stays on v2.2.0 and gets no fix: a caller still on `@v2` should pin the newest tag.

## What this repository does about it

- **Lint workflows** (`.github/workflows/lint.yml`), on every push to `master`, on pull requests and by hand: zizmor's security audit
  of the workflows (pinned 1.30.1, with its online checks of pins and impostor commits) and actionlint (pinned 1.7.12: the schema,
  the expressions, shellcheck over every `run:`).
- **How the workflows are written** (the README's Security section): every action pinned by its SHA, `contents: read` by default and
  more only where a job needs it, `persist-credentials: false`, no `${{ }}` inside a `run:`, secrets passed by name.
- **A tag verifies, it does not build**: on a tag, `c-release.yml` publishes nothing; it waits for the release the train published
  and checks every asset against that release's `SHA256SUMS`.

Not checked by any workflow: the repository settings the README asks for (read-only workflow permissions, SHA-pinned actions
required, rulesets on `master` and `v*` tags, secret scanning, 2FA); they are set and checked by hand. SECURITY-1 (HQ's security base)
asks for CodeQL and GCC's analyzer, which are for C; this repository holds no C, and the lint workflow is its analysis.

Out of scope: GitHub Actions itself, the runners' images and the actions this repository pins; report those to their makers, and tell
us too if the way these workflows use them makes it worse.
