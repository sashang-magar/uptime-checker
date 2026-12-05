# Incident: Git Merge Conflict

## Symptom

Merging the `docs/conflict-lab` branch into `main`
caused a merge conflict in
`docs/merge-conflict-practice.md`.

Git reported that the file had conflicting changes.

## Investigation

I checked the repository state with `git status`.

Git showed an unmerged path, meaning the merge
could not finish automatically.

Both branches had changed the same sentence:
- `main` described checking websites every five minutes.
- `docs/conflict-lab` described checking websites every minute.

## Root Cause

Both branches changed the same part of the same file.
Git could not decide which version should be kept.

## Fix

I chose the intended one-minute monitoring description.

I staged the resolved file with `git add` and
completed the merge with a commit.

I checked the final file and pushed `main` to GitHub.

## Prevention

- Keep changes focused and small.
- Pull the latest `main` before starting new work.
- Check `git status` before merging.
- Read conflict markers carefully and choose the
  intended final content.
- Review the staged changes before committing.

## Lessons Learned

A merge conflict does not mean Git has lost the work.
It means Git needs a person to decide how overlapping
changes should be combined.

I learned to inspect the repository state, resolve
the file, stage the resolution, and complete the merge.