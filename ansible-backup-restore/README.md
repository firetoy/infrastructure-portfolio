# Linux backup and restore verification with Ansible

A backup is only useful if it can be restored. This lab creates a backup of synthetic Linux application files, restores it to a separate directory, and verifies the recovered files against a manifest recorded before the backup.

## Run the lab

Requirements are Linux, GNU tar, Python, and Ansible Core. Run the commands from this directory. The playbook targets the local machine and requires no SSH, credentials, or sudo.

```bash
ansible-playbook -i localhost, --syntax-check playbook.yml
ansible-playbook -i localhost, playbook.yml
```

A successful run reports a matching SHA-256 checksum and Unix file mode for `service.conf` and `state.txt`.

Test that damaged data is caught:

```bash
ansible-playbook -i localhost, playbook.yml -e simulate_corruption=true
```

The playbook deliberately changes the restored `service.conf`. It should report `Restore validation failed for service.conf.` and exit with a nonzero status. The cleanup task runs after both successful and failed verification.

## How it works

1. **Capture the baseline.** Create two sample files with different permissions. Record checksums and modes before archiving.
2. **Restore independently.** Extract the archive into an empty directory inside a disposable workspace. The source files stay available as the test baseline.
3. **Verify the restore.** Assert that each expected file is present, is a regular file, and matches its original checksum and permissions.
4. **Clean up.** Remove the temporary workspace even when a verification assertion fails.

This is a file-level recovery drill. Whole-system or application recovery adds checks such as booting an isolated VM, validating database consistency, or exercising a service endpoint. The archive here comes from the lab itself.

**Verified with** Ansible Core 2.20.1 on Linux. Syntax check and a normal restore passed. The deliberate corruption run failed at the checksum assertion and completed cleanup.
