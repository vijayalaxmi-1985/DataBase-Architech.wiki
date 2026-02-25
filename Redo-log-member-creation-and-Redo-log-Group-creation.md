In Oracle Database, managing Redo Logs is like setting up a continuous "black box" recorder for your data. If the database crashes, these logs are what allow you to replay transactions and recover.
1.Creating a new redo log group
You create a group when you want to add more "slots" for the database to write to. Each group needs at least one member
Redo logs stores redo entries for all changes that modify database blocks.

Redo log files contains redo entries.

By default three redo file that is redo01.log, redo02.log, redo03.log is created during database creation.

Redo entries are created for

DML (INSERT/UPDATE/DELETE / MERGE) Statements
DCL (COMMIT / ROLLBACK) Statements
DDL(CREATE / ALTER / DROP/ TRUNCATE) statements.
Data Dictionary Changes
Undo Block Changes
Index Change
Redo files helps in Instance recovery.

Note: SAVEPOINT doesn't generate redo log because no data block is modified. It only marks a logical position in transaction