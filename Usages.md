# How to use the operators

## Backup Operator

To create a new instance of the `BackupOperator` you would use the following syntax:

```csharp
BackupOperator backupOperator = new();
```

When you want to back up a database, the library needs some options supplied.

1. A connection string.
2. A path when the backup is going to be stored.
3. An optional timeout - this is the SQL execution timeout, not the timeout when connecting to the database.

Here is an example (synchronous):

```csharp
const string connectionString = @"server=MyComputer\SQLDEV;database=TestDatabase;Integrated Security=SSPI;Connect Timeout=5;";
const string backupPath = @"E:\Database\Backups\";

OperationResult result = backupOperator.BackupDatabase(connectionString, options => {
    options.BackupPath = backupPath;
});
```

And with the optional timeout set:

```csharp
const string connectionString = @"server=MyComputer\SQLDEV;database=TestDatabase;Integrated Security=SSPI;Connect Timeout=5;";
const string backupPath = @"E:\Database\Backups\";
const int executionTimeout = 3600; // An hour in seconds.

OperationResult result = backupOperator.BackupDatabase(connectionString, options => {
    options.BackupPath = backupPath;
    options.Timeout = executionTimeout;
});
```

A connection timeout can be set in the connection string.  The library sets it to five seconds.  This is so the user knows the connection failed early, rather than waiting for a long time, or indefinitely.

If you have any issues with using a slow database, then raise an issue on this library, and the maintainer will see about increasing this or make it another option.

Here is another example (asynchronous):

```csharp
const string connectionStringOne = @"server=MyComputer\SQLDEV;database=DatabaseOne;Integrated Security=SSPI;Connect Timeout=5;";
const string connectionStringTwo = @"server=MyComputer\SQLDEV;database=DatabaseTwo;Integrated Security=SSPI;Connect Timeout=5;";
const string connectionStringThree = @"server=MyComputer\SQLDEV;database=DatabaseTwo;Integrated Security=SSPI;Connect Timeout=5;";
const string backupPath = @"E:\Database\Backups\";
CancellationTokenSource cancellationSource = new();
var token = cancellationSource.Token;

Task<OperationResult> resultOne = backupOperator.BackupDatabaseAsync(connectionStringOne, options => {
    options.BackupPath = backupPath;
}, token);
Task<OperationResult> resultTwo = backupOperator.BackupDatabaseAsync(connectionStringTwo, options => {
    options.BackupPath = backupPath;
}, token);
Task<OperationResult> resultThree = backupOperator.BackupDatabaseAsync(connectionStringThree, options => {
    options.BackupPath = backupPath;
}, token);

await Task.WhenAll(resultOne, resultTwo, resultThree).ConfigureAwait(false);

OperationResult taskOne = await resultOne.ConfigureAwait(false);
OperationResult taskTwo = await resultTwo.ConfigureAwait(false);
OperationResult taskThree = await resultThree.ConfigureAwait(false);
```

### The Backup Signatures

```csharp
public OperationResult BackupDatabase(
            string connectionString,
            Action<OperatorOptions>? options = null)

public async Task<OperationResult> BackupDatabaseAsync(
            string connectionString,
            Action<OperatorOptions>? options = null,
            CancellationToken token = default)
```

#### The Connection String

A connection string can be made up using several elements, some of which have multiple names.

The constructor can extract the options required for use in the backup process.

#### Operator Options

The `OperatorOptions` class is constructed using the two options mentioned above.

* `BackupPath`
* `Timeout`

##### Backup Path

This is the path to where the user wants to save the ".bak" file (or database backup file).

If this is left as an empty string (need to make that the default -> issue raised), the operator will save the backup at the default save location for the database/server.

##### Execution Timeout (seconds)

**\*\*NOTE\*\***

Not to be confused with the connection timeout.

**\*\*END NOTE\*\***

This is how long you want the script to be executed.  If the database being backed up is quite large, then this needs to be a large value.

The library has a default of one hour.  When using the library, if you find that this is not enough, set a larger timeout.

#### Cancellation Token Source

Backing up a database can take a long time.  If your application creates the `CancellationTokenSource` and passes the `CancellationToken` into the call to back up the database.  When the application (or user) calls the `Cancel()` method on the source, the process will stop and delete any backup files created.