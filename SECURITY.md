# Security Policy

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Use GitHub's private vulnerability reporting instead:

1. Open the repository's **Security** tab or go directly to
   [Report a vulnerability](https://github.com/iamteedoh/dirPathPerms/security/advisories/new).
2. Provide the details requested below.

If private reporting is unavailable, contact the maintainer through the
[iamteedoh GitHub profile](https://github.com/iamteedoh).

## Triage expectations

This is a solo-maintained open-source project handled on a **best-effort**
basis. Valid security reports are prioritized as time permits. There is no paid
bug bounty program.

## What to include

- A clear description of the vulnerability and its potential impact
- Reproduction steps or a minimal proof of concept
- The affected release tag, commit SHA, OS/platform, and component
- A suggested remediation, if known

Never include live bearer tokens, passwords, SSH keys, kubeconfigs, private
hostnames, or unredacted personal data in a report.

## Security-sensitive areas

dirPathPerms is a read-only auditing script, so the most sensitive surfaces
are:

- Handling of the user-supplied input file and the paths read from it
  (quoting, word splitting, and paths that point at symlinks or special files)
- Terminal output built from filesystem paths, including the `printf` format
  strings and ANSI color escape sequences
- Any future change that would make the script modify permissions instead of
  only reporting them
- CI and release automation workflows

## Supported versions

Security fixes land on `main` and ship in the next tagged release. Please test
against the latest release or `main` before reporting a vulnerability.
