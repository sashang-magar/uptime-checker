# Basic Troubleshooting Runbook

## Purpose
Use this process when a command or project component fails.

## Procedure

1. Reproduce the problem.
   - Record the exact command or action.
   - Capture the complete error message.

2. Isolate the problem.
   - Confirm the current directory.
   - Check whether the target file or directory exists.
   - Inspect relevant permissions and configuration.

3. Form a hypothesis.
   - State the most likely cause.
   - Identify the evidence supporting it.

4. Test safely.
   - Change one thing at a time.
   - Avoid unnecessary sudo or broad permission changes.
   - Do not run commands you cannot explain.

5. Verify.
   - Repeat the original operation.
   - Confirm the expected result.

6. Document.
   - Record the symptom, investigation, root cause,
     fix, verification, and prevention.

## Safety
- Never paste credentials or private keys into logs or chat.
- Never use chmod 777 as a blind fix.
- Inspect commands before executing them.
- Do not use destructive commands without understanding
  their effect.