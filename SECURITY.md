# Security Policy

GitHawk is a VS Code extension that runs `git` on the repositories you open and, if you turn it on, hands a review to an AI tool on your machine. It has no server of its own and sends nothing anywhere by itself.

## Reporting a vulnerability

**Please do not open a public GitHub issue.** Email **kfir@praktical.dev** with what you found, how to reproduce it, and the GitHawk version (*Extensions → GitHawk*).

GitHawk is maintained on a best-effort basis, without a security on-call, so we can't promise response or fix times. We follow coordinated disclosure where practical: ship a fix, publish an advisory, and credit you unless you'd rather stay anonymous.

## Supported versions

| Version | Supported |
|---------|-----------|
| Latest stable (`X.Y.0`) | yes |
| Latest pre-release | yes, fixes land here first |
| Anything older | no, please update |

## In scope

- Running commands or code from a repository's contents (branch names, commit messages, file names, config) without the user asking
- Webview content (graph, diffs, review comments) escaping into the extension host
- Leaking repository contents or credentials outside the machine
- The AI review mode running a tool, or passing data to one, that the user didn't configure

## Out of scope

- Vulnerabilities in `git`, VS Code or the AI tool you configured
- Attacks that need someone to already control your machine or your VS Code settings
