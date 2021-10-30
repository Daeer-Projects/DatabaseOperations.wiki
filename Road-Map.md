# Road Map

The first big milestone, as defined for this project, is to get the initial release of the library onto NuGet.

This will be using the `BackupOperator`.

## Milestone 1

Initial release -> Completed.

### Features

* `BackupOperator` -> to backup a database on a local or remote server.

## Milestone 2

Adding the restore database feature.

### Features

* `BackupOperator` -> to backup a database on a local or remote server.
* `RestoreOperator` -> to restore a database from a backup.

## Milestone 3

TBC

### Features

* `BackupOperator` -> to backup a database on a local or remote server.
* `RestoreOperator` -> to restore a database from a backup.
* Unknown feature(s)

## Feature / Milestone ideas

### Backup Operator Configurations

The current backup operator does a simple, full backup.  There are several options that can be applied to the backup command.

### Restore Operator Configurations

The restore that is being developed for the second milestone will be a simple restore.  This restore command can have several options applied to it.  Things like restore as a new database, restore to different data and log files.

### Deploy DACPAC / BACPAC

SQL projects can generate DACPAC and BACPAC files.  Is it possible to use a SQL command to install those changes?

### SQL Agent setup

A SQL agent can run different tasks on the database.  Can I execute a SQL command to setup one of those tasks?  If so, what can we setup?

### Snapshot Operator

Add the functionality to create a snapshot.  Add the functionality to restore from a snapshot.

### Online and Offline Operator

Add the ability to take a database offline and bring it back online.
