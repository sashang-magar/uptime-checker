# Incident: Wrong Directory Path

## Symptom
Running `ls docs/incident/` returned:
No such file or directory.

## Investigation
- Used `pwd` to confirm the current project directory.
- Used `ls docs` to inspect the available entries.
- Used `find docs -maxdepth 2 -type d` to list directories.
- Used `ls -ld docs/incident docs/incidents` to compare both paths.

## Root Cause
The command used `incident` (singular), but the actual
directory name was `incidents` (plural).

## Fix
Used the correct path: `docs/incidents/`.

## Prevention
- Check the current directory with `pwd`.
- Inspect directory names with `ls`.
- Copy exact paths rather than guessing.
- Use `find` when the location is uncertain.