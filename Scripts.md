# SQL Scripts

## Backup Operator

These are the scripts that is used by this library to do the backup of the database.

```SQL
IF (@BackupPath IS NOT NULL AND @BackupPath <> '')
BEGIN
    EXEC master.dbo.xp_create_subdir @BackupPath;
END
```

```SQL
BACKUP DATABASE @DatabaseName
TO DISK = @BackupLocation
WITH
    NAME = @DatabaseName,
    DESCRIPTION = @BackupDescription
;
```

It is divided into two parts.  
* The first is ensure the directory where the backup is going to be saved exists.  If it doesn't, the stored procedure will create it.
* The second is a simple script that executes a full backup of the database.

### Expansion

The backup operation only does a full backup.  At some point, I will expand this to provide more options that the `BACKUP DATABASE` procedure can use.
