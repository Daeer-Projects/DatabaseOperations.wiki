# SQL Scripts

## Backup Operator

These are the scripts that is used by this library to do the backup of the database.

### Script 1 - Check/create backup path

```SQL
IF (@BackupPath IS NOT NULL AND @BackupPath <> '')
BEGIN
    EXEC master.dbo.xp_create_subdir @BackupPath;
END
```

* This script ensures the directory where the backup is going to be saved exists.  If it doesn't, the stored procedure will create it.

### Script 2 - Execute backup

```SQL
BACKUP DATABASE @DatabaseName
TO DISK = @BackupLocation
WITH
    NAME = @DatabaseName,
    DESCRIPTION = @BackupDescription
;
```

* This script a full backup of the database.

### Expansion

The backup operation only does a full backup.  At some point, I will expand this to provide more options that the `BACKUP DATABASE` procedure can use.
