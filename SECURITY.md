# Security policy

This policy covers the reusable workflows in this repo. GitHub also shows it on
every Malco-Enterprises-of-Nevada repository that doesn't have its own
`SECURITY.md`.

## Reporting a vulnerability

Report vulnerabilities privately through GitHub, on the repository the problem
is in: **Security** tab → **Report a vulnerability**. For this repo, that's
[here](https://github.com/Malco-Enterprises-of-Nevada/.github/security/advisories/new).
Please don't open a public issue or pull request for one. The report stays
private between you and the maintainers.

If you're an org member and the problem is in a private repository, tell the org
owners directly rather than opening an issue.

A useful report includes:

- the repository and file, or the workflow run, affected
- steps to reproduce it
- what an attacker gains, e.g. reading a secret or pushing to a repo

For the reusable workflows here, that includes anything that lets a pull request
from a fork or an untrusted comment reach a secret, write with the workflow
token, or run code it shouldn't.
