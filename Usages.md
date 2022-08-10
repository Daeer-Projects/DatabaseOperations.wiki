# How to use the operators

This page is going to be updated soon as there have been some signature changes that have not been released yet.

## Backup Operator

To create a new instance of the `BackupOperator` you would use the following syntax:

```csharp
var backupOperator = new BackupOperator();
```

When you want to backup a database, the library needs some options supplied.

1. A connection string.
2. A path when the backup is going to be stored.
3. An optional timeout - this is the SQL execution timeout, not the timeout when connecting to the database.

Here is an example (synchronous):

```csharp
const string connectionString = @"server=MyComputer\SQLDEV;database=TestDatabase;Integrated Security=SSPI;Connect Timeout=5;";
const string backupPath = @"E:\Database\Backups\";

var result = backupOperator.BackupDatabase(new ConnectionOptions(connectionString, backupPath));
```

And with the optional timeout set:

```csharp
const string connectionString = @"server=MyComputer\SQLDEV;database=TestDatabase;Integrated Security=SSPI;Connect Timeout=5;";
const string backupPath = @"E:\Database\Backups\";
const int executionTimeout = 3600; // An hour in seconds.

var result = backupOperator.BackupDatabase(new ConnectionOptions(connectionString, backupPath, executionTimeout ));
```

A connection timeout can be set in the connection string.  The library sets it to five seconds.  This is so the user knows the connection failed early, rather than waiting for a long time, or indefinitely.

If you have any issues with using a slow database, then raise an issue on this library, and the maintainer will see about increasing this, or make it another option.

Here is another example (asynchronous):

```csharp
const string connectionStringOne = @"server=MyComputer\SQLDEV;database=DatabaseOne;Integrated Security=SSPI;Connect Timeout=5;";
const string connectionStringTwo = @"server=MyComputer\SQLDEV;database=DatabaseTwo;Integrated Security=SSPI;Connect Timeout=5;";
const string connectionStringThree = @"server=MyComputer\SQLDEV;database=DatabaseTwo;Integrated Security=SSPI;Connect Timeout=5;";
const string backupPath = @"E:\Database\Backups\";
var cancellationSource = new CancellationTokenSource();
var token = cancellationSource.Token;

var resultOne = backupOperator.BackupDatabaseAsync(new ConnectionOptions(connectionStringOne, backupPath), token);
var resultTwo = backupOperator.BackupDatabaseAsync(new ConnectionOptions(connectionStringTwo, backupPath), token);
var resultThree = backupOperator.BackupDatabaseAsync(new ConnectionOptions(connectionStringThree, backupPath), token);

await Task.WhenAll(resultOne, resultTwo, resultThree).ConfigureAwait(false);

var taskOne = await resultOne.ConfigureAwait(false);
var taskTwo = await resultTwo.ConfigureAwait(false);
var taskThree = await resultThree.ConfigureAwait(false);
```

### Connection Options

The `ConnectionOptions` class is constructed using the three options mentioned above.

#### The Connection String

A connection string can be made up using several elements, some of which have multiple names.

The constructor can extract out the options required for use in the backup process.

#### Backup Path

This is the path to where the user wants to save the ".bak" file (or database backup file).

If this is left as an empty string (need to make that the default -> issue raised), the operator will save the backup at the default save location for the database/server.

#### Execution Timeout (seconds)

**\*\*NOTE\*\***

Not to be confused with the connection timeout.

**\*\*END NOTE\*\***

This is how long you want the script to be executing for.  If the database being backed up is quite large, then this needs to be a large value.

The library has a default of one hour.  When using the library, you find that this is not enough, set a larger timeout.

### Cancellation Token Source

Backing up a database can take a long time.  If your application creates the `CancellationTokenSource` and passes the `CancellationToken` into the call to backup the database.  When the application (or user) calls the `Cancel()` method on the source, the process will stop and delete any backup files created.