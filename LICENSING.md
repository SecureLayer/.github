# Licensing rule for SecureLayer repositories

One rule, so a visitor knows what to expect without reading every repository:

| Kind of repository | Licence | Why |
|---|---|---|
| Tools and scripts (for example `cli_security_assessment`, `cli_security_checklist`, `command_line_phishing_game`) | **GPL-2.0-only** (what they already carry) | Anyone may use and study them; modified versions that are shared must stay open. |
| The website (`landing`) | **AGPL-3.0** (unchanged) | The site is served over a network: the network clause keeps modified copies open too. |
| Lists and written content (`awesome-french-secops`, `awesome-french-secdevops`, checklists) | **CC0-1.0** (unchanged) | Public domain: reuse freely. |
| Forks of other projects | the upstream licence, untouched | Not ours to change. |

Every public repository that is our own work has a `LICENSE` file, an SPDX line in the main source file
(`# SPDX-License-Identifier: GPL-2.0-only`), and a README that names the same licence. Badges are generated from GitHub's
detected licence, never typed by hand (a badge once said MIT on a GPL repository).

If a repository ever needs a different licence (for example MIT for maximum reuse of a small tool), the rule is to change the
`LICENSE`, the SPDX line and the README together, in one commit, with the reason in the commit message. As the only author of
these repositories the owner can do that; check the contributor list first.
