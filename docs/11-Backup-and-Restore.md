# Backup and Restore

Use the Borg backup controls in the Nextcloud All-in-One administration interface at `https://localhost:8080`.

## Create and check a backup

1. Configure a backup location in the AIO interface. Choose a separate physical drive or a remote Borg repository. For a local drive on Docker Desktop, follow the [AIO Windows backup volume setup](https://github.com/nextcloud/all-in-one#how-to-create-the-backup-volume-on-windows) and enter the volume name in AIO.
2. Create a backup from the interface and store the Borg encryption passphrase separately from the repository. You need both the repository and passphrase to restore.
3. Run AIO's backup integrity check and confirm the latest archive is listed. AIO supports daily backups from the same interface.

AIO backs up its managed instance, including the database and primary Nextcloud data. If you mount separate external storage, explicitly include it using [AIO's external backup settings](https://github.com/nextcloud/all-in-one#what-is-getting-backed-up-by-aios-backup-solution), or back it up separately.

## Restore an archive

1. For a disaster-recovery rehearsal, start a fresh AIO instance on a separate host or VM and make the backup repository available there.
2. In the AIO setup screen, choose the restore option and enter the backup location and encryption passphrase. Select the archive you want to recover and let AIO restore and start its services.
3. Verify a user can sign in and open a known file. Check shares and any independently backed-up external storage.

See the upstream instructions for [restoring on a new host](https://github.com/nextcloud/all-in-one#how-to-migrate-from-aio-to-aio).

## Updates

Use the AIO interface to update the managed containers and apps. Review the backup status before applying an update.
