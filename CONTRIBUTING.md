# Contributing to dirPathPerms

Thank you for your interest in dirPathPerms. Before opening an issue or pull
request, please read this policy so nobody wastes time.

## Maintenance expectations

This project is solo-maintained in spare time on a **best-effort** basis. There
is no SLA, guaranteed response timeline, or commercial support.

## What we accept: bug fixes only (issue first)

External pull requests are **only accepted for confirmed bug fixes**:

1. Search existing [Issues](https://github.com/iamteedoh/dirPathPerms/issues)
   and [Discussions](https://github.com/iamteedoh/dirPathPerms/discussions)
   first.
2. Open a [Bug Report](https://github.com/iamteedoh/dirPathPerms/issues/new?template=bug_report.yml)
   with clear reproduction steps and redacted environment details.
3. **Wait for the maintainer to confirm the bug** (adds the `confirmed` or
   `accepted` label) before writing code.
4. Reference the confirmed issue in your pull request body using a GitHub closing
   keyword (for example, `Fixes #123`).

**Unsolicited pull requests** — including feature PRs, speculative refactors,
or PRs that do not link an open `confirmed` or `accepted` issue — **are closed
automatically without review**.

## Feature requests (GitHub Discussions only)

Do not open GitHub Issues or pull requests for feature requests.

- Propose new features and enhancements in
  [GitHub Discussions (Ideas)](https://github.com/iamteedoh/dirPathPerms/discussions/categories/ideas).
- Ask usage questions in
  [GitHub Discussions (Q&A)](https://github.com/iamteedoh/dirPathPerms/discussions/categories/q-a).
- If the maintainer decides to adopt an idea, it will be promoted to a tracked
  issue. External feature PRs are only considered if an issue is explicitly
  labeled `accepted`.

## Forking is welcomed and encouraged

This project is free software under the [GNU Affero General Public License v3.0](LICENSE).
If you need a feature that is out of scope here, **please fork the repository
and customize it for your workflow**.

- **No support for forks:** Bugs, questions, or build issues from modified forks
  cannot be supported in this repository.
- **Distinguish your fork:** In line with AGPLv3 §7(b)/(c) and good open-source
  etiquette, rename or clearly distinguish modified forks so users do not
  confuse them with official releases or report fork bugs upstream.

## AI-assisted contributions

You are 100% responsible for every line of code you submit, regardless of what
tools helped write it.

- **Mandatory disclosure:** Complete the **AI Assistance Disclosure** section in
  the pull request template honestly.
- **Strict quality bar:** You must understand every line changed, keep the diff
  minimal and strictly scoped to the confirmed issue, and locally run and verify
  the full validation suite below before opening a PR.
- **Zero tolerance for unverified AI output:** Speculative, bloated, unverified,
  or hallucinated AI-generated PRs will be closed immediately without review,
  and repeat offenders may be blocked from the repository.
- **Clean git history:** Do not include AI co-author trailers or attribution
  boilerplate in commit messages or PR titles.

## Prerequisites

- Bash (the script targets `#!/usr/bin/env bash` and runs on the Bash 3.2 that
  ships with macOS, so avoid Bash 4+ only syntax)
- `stat` — the script auto-detects the GNU (`stat -c '%A'`) and BSD/macOS
  (`stat -f '%Sp'`) variants, so no coreutils install is needed on macOS
- `shellcheck`
- `python3` — only to run the interactive (pty) tests; they are skipped without
  it, and the rest of the suite is pure Bash
- gitleaks 8.30.1 or newer

## Set up from a clean clone

```bash
git clone https://github.com/iamteedoh/dirPathPerms.git
cd dirPathPerms
chmod +x dirPathPerms.sh
```

No build step and no dependencies to install — the repository is a single
Bash script. Never commit secrets, tokens, credentials, or private
infrastructure details.

## Run the validation suite

Run the same checks that protect `main`:

```bash
git ls-files '*.sh' | xargs shellcheck
git ls-files '*.sh' | xargs -n1 bash -n
./tests/run_tests.sh
gitleaks git . --config .gitleaks.toml --redact --no-banner
```

`tests/run_tests.sh` drives the real CLI against generated fixtures and asserts
the result for each path spelling an input file can contain. Add a case there
for any change to how a path is read or resolved.

It also invokes `tests/interactive_test.py`, which attaches the script to a
pseudo-terminal to cover the prompt and its arrow-key history. Those behaviors
only exist when a tty is attached, so they cannot be tested by piping input.

## Project layout

- `dirPathPerms.sh` — the permission checker script
- `tests/run_tests.sh` — black-box test suite for the CLI
- `tests/interactive_test.py` — pty tests for the interactive prompt
- `.github/workflows/` — source validation and source-only release automation

## Pull request process

1. Confirm there is an open issue labeled `confirmed` or `accepted`.
2. Create a focused branch from `main`.
3. Make the smallest complete fix, add or update focused tests, and update docs
   only where relevant.
4. Run the full validation suite locally and record your verification in the PR.
5. Use a [Conventional Commit](https://www.conventionalcommits.org/) PR title
   (`fix:`, `docs:`, `test:`, `refactor:`, `ci:`, `chore:`). The PR title
   becomes the squash commit subject and drives `release-please`.
6. Complete every section of `.github/pull_request_template.md`, including
   `Fixes #<issue>` and the AI Assistance Disclosure.
7. Include `SPDX-License-Identifier: AGPL-3.0-or-later` within the first 8 lines
   of any newly added source file.
8. Wait for CI checks to pass (external fork CI runs require maintainer
   approval).

## Security vulnerabilities

**Do not open public issues or pull requests for security vulnerabilities.**
Follow [SECURITY.md](SECURITY.md) to report vulnerabilities privately.

## License (inbound = outbound)

By submitting a pull request, patch, or other contribution to this repository,
you confirm that you have the right to contribute the work and agree that your
contributions are licensed under the project's
[GNU Affero General Public License v3.0](LICENSE) (inbound = outbound, no CLA
required).
