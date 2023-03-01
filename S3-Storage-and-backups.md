## `e.grdev.dev` backup failed

### Error raised

[[img/S3-Storage-and-backups/e-grdev-net-backup-failed.png]]

### Check logs

1. Go to check Mezmo [Backup logs](https://app.mezmo.com/cced9c86e3/logs/view/ed6dd6105b?apps=create-s3-backup.log,backup.log,backups-history.log&tags=e-grdev-net) view 

1. To **check the Postgres backup** enter `backup app:backup.log` in the search bar

1. To **check backup file upload to S3** enter `back app:create-s3-backup.log` in the search bar