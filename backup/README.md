# backup

Backup and restore scripts for PostgreSQL and MinIO. For step-by-step use, see the runbook: [docs/runbooks/backup-restore.md](../docs/runbooks/backup-restore.md).

| Script | Does |
|---|---|
| `backup.sh` (`make backup`) | Dumps the database and copies the MinIO bucket (including trash), plus `docker/.env`, into one archive. Copies it to every rclone remote, then deletes the local copy |
| `restore.sh` (`make restore`) | Restores an archive. With `--target-db`, restores into a throwaway database for a test restore. Without it, replaces live data (disaster recovery) |

| Target | Value |
|---|---|
| Data you may lose (RPO) | Under 24 hours (one backup a day) |
| Time to restore (RTO) | Under 30 minutes (not yet measured end to end) |
| Retention | 3 days on each remote |

The archive contains `docker/.env`, so protect it like a password file. Test every change to these scripts with a real test restore.
