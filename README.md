# Erick De la Cuadra | Linux infrastructure portfolio

Reproducible examples of Linux operations and Ansible automation. Each example explains what it does, how to run it, and how to verify the result.

## Linux backup and restore verification

This Ansible playbook backs up synthetic application files, restores them into an isolated directory, and checks their SHA-256 hashes and permissions. A deliberate corruption run shows how the playbook detects a bad restore and cleans up after a failed check.

[Read the walkthrough](ansible-backup-restore/README.md) · [Review the playbook](ansible-backup-restore/playbook.yml)
