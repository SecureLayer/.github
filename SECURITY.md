# Security policy

This is the default security policy for the repositories of [SecureLayer](https://github.com/SecureLayer) that do not have
their own `SECURITY.md`. A repository with its own policy (for example [landing](https://github.com/SecureLayer/landing/blob/main/SECURITY.md))
follows that one.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

1. On the repository, open the **Security** tab and click **Report a vulnerability** (GitHub private vulnerability reporting), or
2. write to **contact@securelayer.co**.

Please include: what you found, the steps to reproduce it, the affected file or version, and the impact you see.

## What to expect

- an acknowledgement within **14 days**;
- a fix, or a revised timeline, within **60 days** of confirming the problem;
- coordinated disclosure: please give us that time before you publish; once it is fixed we credit you, unless you prefer to stay anonymous.

This is a small independent practice: there is no bug bounty.

## Safe harbor

We will not take legal action against anyone who reports in good faith through the private channels above, avoids privacy
violations, data destruction and service disruption, accesses only what is needed to show the issue, and gives us a reasonable
time to fix it before any public disclosure.

## Scope

The tools and scripts in these repositories, and anything in them that could leak a secret, run something unexpected or change a
machine without being asked. A wrong "pass" from a security check is a bug, not a vulnerability: open a normal issue.

Out of scope: forks of other projects (report to the upstream project) and the third-party services these tools call.
