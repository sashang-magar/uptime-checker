# Week 3 — Git and GitHub

## Learning goals

Practise Git version control and the GitHub collaboration workflow.

## Concepts learned

- Git tracks changes to files over time.
- A repository stores project files and their history.
- A commit records a snapshot of staged changes.
- Branches allow changes to be developed separately.
- Merges combine changes from different branches.
- Merge conflicts happen when Git cannot automatically combine changes.
- Pull Requests allow changes to be reviewed before merging.
- `.gitignore` prevents selected files from being tracked.
- SSH key authentication allows secure GitHub access without using HTTPS credentials.

## Hands-on practice

- Created and pushed project documentation.
- Created and verified `.gitignore`.
- Created branches and practised merging.
- Deliberately created and resolved a merge conflict.
- Documented the Git merge conflict incident.
- Created and merged a GitHub Pull Request.
- Generated an Ed25519 SSH key pair.
- Added the public key to GitHub.
- Verified SSH authentication.
- Changed the repository remote from HTTPS to SSH.
- Fetched from GitHub and verified a clean working tree.

## Useful commands

| Command | Purpose |
|---|---|
| `git status` | Check repository state |
| `git add` | Stage changes |
| `git commit` | Record staged changes |
| `git branch` | List branches |
| `git switch` | Change branches |
| `git merge` | Combine branches |
| `git log --oneline` | View commit history |
| `git remote -v` | View remote URLs |
| `git fetch origin` | Download remote updates |
| `git status -sb` | Brief branch and working-tree status |

## Incident reference

See `docs/incidents/git-merge-conflict.md`.

## Security lessons

- Never commit private keys, passwords, or tokens.
- Keep private SSH keys on the local machine.
- Only upload the public SSH key to GitHub.
- Review `.gitignore` and check what is staged before committing.
- Understand a command before running it.

## What I learned

Git is more than saving files. It provides a controlled way to track changes, collaborate, review work, and recover from mistakes.

## Next improvements

- Create an incident template.
- Document a second troubleshooting incident.
- Continue practising Git during future project work.