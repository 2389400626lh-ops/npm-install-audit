# Security policy

## Supported versions

Only the latest release of npm-install-audit receives fixes. Please check that you are on the latest version (`npx npm-install-audit@latest --version`) before reporting.

| Version | Supported |
| ------- | --------- |
| 1.11.x  | Yes       |
| < 1.11  | No        |

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Report it privately through GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**. If that is not possible, email cryptostrapon@pm.me with "npm-install-audit security" in the subject.

Useful details:

- the version and the command you ran
- a minimal repository or file that shows the problem
- what you expected and what happened

We aim to reply within 7 days and to agree on a disclosure date with you. Reporters are credited in the release notes unless they ask not to be.

## What counts as a vulnerability

npm-install-audit reads files and never runs code from the scanned project. A security issue here is, for example:

- a way for a scanned repository to make the scanner execute code, write files or reach the network
- output that can be manipulated to hide a finding or to inject terminal escape sequences
- a problem in the GitHub Action that exposes secrets or tokens

A pattern the scanner does not detect yet is not a vulnerability. Please open a normal issue for that, or a "Detect ..." feature request. A clean result is not proof of safety, as the README explains.
