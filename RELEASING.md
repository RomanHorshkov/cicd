# Releasing cicd

The rules are **RELEASE-1**, the release base of HQ's bases: its words are in the HQ bases design until kyr-build carries the base as
a rules file (as it carries `share/code_style/CODE-1.json` for CODE). This page does not repeat them; it says only what is cicd's
own. cicd builds nothing and ships no deb: a release is a tag that callers pin.

## What is cicd's own

| | |
|---|---|
| Version | the tag `v<major>.<minor>.<patch>` (v2.3.3 today); there is no `VERSION` file. Each tag gets its line in the README's `Versions` list (what changed, the day it was tagged) and the README's `Current:` sentence names it. |
| Checks | `.github/workflows/lint.yml`: zizmor and actionlint over the workflows, on the push to `master`, on pull requests and by hand. Nothing here runs a pipeline. |
| Release | an SSH-signed annotated tag on the commit, pushed; no GitHub release and no assets. A pushed tag is never moved: `v2` stays on v2.2.0 (a caller still on `@v2` runs that), `v1` names the workflows before the one family. |
| Signing | every commit and tag SSH-signed with the owner's key, authored by Roman Horshkov, with no AI trailer. Every commit since 8 Nov 2026 is signed; the newest tag (`v2.3.3`) verifies. |
| Branches | the work merged into `together`, `master` fast-forwarded to it, both pushed: `together` = `master` = origin. |
| Who pins it | each caller names the exact tag in its workflow (`uses: RomanHorshkov/cicd/.github/workflows/<file>@v2.3.3`). On 2 Dec 2026 every caller is on v2.3.3: `c-quality.yml` from EMlog, fs_util, MPSCring, SPSCring, uuid7, kyr_http, kyr_jose, kyr_lmdb, kyr_core, kyr_host, kyr_drive, kyr_estate, kyr_apply, kyr_server, kyr_rms, kyr_console; `c-release.yml` from the same but kyr_console, and from kyr_build and kyr_shell. A new tag reaches a caller only when the caller moves its pin. |

## Gaps against RELEASE-1

- RELEASE-1's `VERSION` file, double build, GitHub release with `SHA256SUMS` and `.buildinfo`, and publish before tag do not apply:
  the repository has no build. Its version lives only in the tag and the README.
