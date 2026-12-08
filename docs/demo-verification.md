# Demo verification

## Scope

This is a learning demonstration, not a production-grade security product.
Use disposable data. The checks below demonstrate selected workflows, not a
security audit or a guarantee of safety. See the README's scope and limitations.

Demo: <https://suttonb-000.github.io/Secure-Packager-WebApp/>

## Automated checks

A clean `npm ci`, ESLint, all 13 Node utility tests, and the Pages-specific
production build passed locally. GitHub Actions also successfully ran the
locked dependency installation, lint, tests, build, and Pages deployment on
Ubuntu with Node.js 24 for commit `126b7ea60df334196b44bbb6bbfa25429821e0a3`:

<https://github.com/SuttonB-000/Secure-Packager-WebApp/actions/runs/47980732406>

The clean install initially reported advisories for development dependencies
`cross-spawn` and `minimatch`. Compatible lockfile updates to 7.1.2 and 11.0.11,
respectively, cleared the reported advisories; the subsequent local `npm audit`
reported zero known vulnerabilities. This is not proof that no vulnerabilities
exist. The initial Actions run passed with action-runtime deprecation warnings;
the workflow subsequently updates the pinned Pages actions to newer revisions.

## Local browser checks reported by Sutton

Sutton reported that message and file round trips and the supplied failure-case
checklist passed, including wrong keys, damaged and invalid packages, oversized
source files, clearing stale recovery results, and successful recovery after an
error. These are human-reported checks, not automated browser coverage.

## Independently exercised on the HTTPS demo

The deployed site was exercised in a Chromium browser:

- The page loaded in a secure context with `crypto.subtle` available.
- A message containing a newline, accented text, Japanese text, and an emoji was
  encrypted. Both package and key were downloaded through the interface.
- After reloading the page, the downloaded files were uploaded and the recovered
  message matched the input exactly, including its newline.
- A small UTF-8 text file was encrypted and its package/key downloaded. After
  reloading, the saved package was reopened and the recovered file downloaded.
  Its bytes matched the original exactly.
- Selecting a different package's key cleared the prior successful recovery.
  Attempted recovery displayed an error, without a stale success badge.
- No uncaught errors or unhandled promise rejections were captured during these
  exercised flows. This does not imply complete console or cross-browser coverage.

No additional application defects were observed in this limited deployed smoke
check. Binary-image recovery, damaged/invalid packages, and size boundaries were
not independently repeated on the deployed site; they are covered by the local
human checks and/or utility tests as described above. Browser workflows are not
part of the CI suite, and the pull-request trigger has not yet been exercised.

## Screenshots

Screenshots show actual deployed-page states using disposable content. They do
not include raw keys or private data.

- [Message encryption and immediate verification](screenshots/message-encryption.png)
- [Saved message recovery after reload](screenshots/message-recovery.png)
- [Saved file recovery after reload](screenshots/file-recovery.png)
- [Wrong-key rejection with previous results cleared](screenshots/wrong-key-rejection.png)
