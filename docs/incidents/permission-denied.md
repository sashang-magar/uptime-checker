# Incident: Permission Denied on Test File

## Symptom
Reading `labs/week-4/permission-test.txt` with `cat` returned:
Permission denied.

## Investigation
- Confirmed the project directory with `pwd`.
- Confirmed the file existed with `ls -l`.
- Inspected permissions with `ls -l` and `stat -x`.
- Found mode `0000` (`----------`).
- Confirmed the current user with `whoami`.
- Checked ACL information with `ls -le`; no additional ACL entries were shown.

## Root Cause
The file had no read, write, or execute permissions for its owner,
group, or other users. Although the current user owned the file,
ownership did not grant access without the relevant permission bit.

## Fix
Ran `chmod 644 labs/week-4/permission-test.txt`.

Verified that `ls -l` showed `-rw-r--r--` and `cat` displayed
the file contents successfully.

## Prevention
- Inspect file permissions when access is denied.
- Understand the owner, group, and other permission bits.
- Apply only the permissions required.
- Avoid using `777` or `sudo` as a blind workaround.