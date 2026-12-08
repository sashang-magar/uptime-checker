# Week 4 — Troubleshooting

## Core method
Reproduce -> Isolate -> Hypothesize -> Test -> Document

## Key concepts
- An error message describes a failure; investigation finds its cause.
- Logs and command output provide evidence.
- File ownership and permission bits determine access.
- A wrong path can produce a missing-file or directory error.
- Incident reports record what happened.
- Runbooks provide repeatable response instructions.
- AI-generated commands must be understood before execution.

## Labs completed
- Permission denied: removed permissions with chmod 000,
  inspected the file, restored mode 644, and verified reading.
- Wrong path: used a singular directory name instead of
  the actual plural directory name.

## Incidents
- Git merge conflict
- Permission denied
- Wrong path

## macOS vs Linux
- My practice environment uses macOS and Zsh.
- macOS commonly provides BSD command-line utilities.
- Linux servers commonly use GNU utilities and Linux-specific
  service and logging tools.
- Always check the target environment's command options.

## Lessons learned
- Confirm paths before assuming files are missing.
- Inspect permissions before changing them.
- Avoid sudo as a first response.
- Verify every fix.
- Document evidence, not guesses.

## Next improvements
- Practice troubleshooting on a Linux environment.
- Learn Linux ownership, permissions, processes, and logs.