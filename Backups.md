# Automated Backup Infrastructure

Backups run through **Restic** with **Rclone** as the transport. Restic handles the encryption and deduplication. Rclone sends the encrypted data to several remote destinations, like Google Drive and the NAS. Systemd timers drive the whole thing on a schedule.

## Architecture

Restic does the file hashing and deduplication. It also handles the snapshotting and the end-to-end encryption. Rclone sits underneath as the transport, so Restic can talk to SMB shares and the Google Drive API. The backups themselves are triggered by systemd timers. They run daily with randomized delays so the uploads do not all start at once and spike the network.

## Repositories
The system backs up the `/home` and `/persist` directories to three destinations:

1.  NAS (Local): An SMB share located at `homes/ang3lo/backups`.
2.  Google Drive: The primary cloud backup located at `/backups`.
3.  Google Shared Drive: A secondary cloud backup.

## Security & Secrets
All credentials are encrypted at rest with `agenix`. There are two of them. `user_password` is the key Restic uses to encrypt and decrypt the repository. `rclone-conf` is what Rclone uses to authenticate with the remote backends, and it holds the SMB credentials and the Google Drive OAuth tokens.

> [!NOTE]
> The `rclone-conf` is assigned to `userSecretConfig`, so the standard user can read it. This is needed because GUI applications like Restic Browser have to read the Rclone configuration, and they should not run as root to do it.

## Rate Limiting Optimizations
Google Drive throttles API requests hard. The first backup moves a lot of data, so without limits the Google Drive services tend to crash against the API. To avoid that, the following `systemd` environment variables are applied to those services:

*   `RCLONE_TPSLIMIT=3`
*   `RCLONE_TPSLIMIT_BURST=3`
*   `RCLONE_DRIVE_CHUNK_SIZE=64M`

## Manual Control via Shell Aliases
You can trigger and watch backups by hand with a set of custom `zsh` aliases. The first backup can take a long time, so the aliases start the task in the background with `--no-block` and then attach `journalctl -f` so you can follow the live logs.

*   `backup-all`: Starts all three backups at the same time, NAS then GDrive then Shared Drive.
*   `backup-nas`: Starts the NAS backup.
*   `backup-gdrive`: Starts the Google Drive backup.
*   `backup-shared`: Starts the Google Shared Drive backup.

> [!TIP]
> The `backup-all` command uses `journalctl --output=with-unit`, which prefixes each log line with its backup service. The logs from the three backups are interwoven, so the prefix tells you which line came from which.

## GUI Access
**Restic Browser** is installed through Home Manager, so you can browse snapshots, look at files and download or restore them from a GUI.

There are aliases that launch the GUI already pointed at each repository:

*   `browse-nas`
*   `browse-gdrive`
*   `browse-shared`

Run the alias, type your user password and it connects to the repository.

## Future Enhancements
There is an active TODO to add a systemd user service that mounts an Rclone Crypt remote over Google Drive. The point is a local folder that stays end-to-end encrypted, so the files never reach Google in readable form. It would be used for sensitive documents.
