# Security policy

## Reporting a vulnerability

Please don't report security problems in a public issue, pull request or discussion.

Report them privately through this repository's **Security** tab: choose **Report a vulnerability**. Only the
maintainer can see the report. If you can't use GitHub's form, email
[tp.berg+breadsheet@gmail.com](mailto:tp.berg+breadsheet@gmail.com) instead.

Please include what you found, the steps to reproduce it, what an attacker could do with it, and any fix you'd
suggest. Breadsheet has one volunteer maintainer, who aims to acknowledge a report within 7 days and to keep you
posted until it's fixed. With your permission, you'll be credited in the advisory.

## Supported versions

Only the version running at breadsheet.com is supported; it's always built from `main`.

## Scope

This repository is the breadsheet.com website. Of most interest: cross-site scripting (recipe names, steps and
notes come from other users), leaking a user's key (it travels in the URL fragment of sign-in links), and anything
that tricks a signed-in user's browser into acting on their account.

## Testing safely

- Use your own accounts and your own data. Never read, change or delete anyone else's recipes, bakes or account.
- Prefer a local copy (see CONTRIBUTING.md) to testing against breadsheet.com.
- No denial-of-service, load or brute-force testing, and no automated scanners against breadsheet.com or
  api.breadsheet.com.
- Don't try social engineering, or attacks on the services breadsheet runs on (Google Cloud, Neon, GitHub).

Thank you for helping keep breadsheet and its users safe.
