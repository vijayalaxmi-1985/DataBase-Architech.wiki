> In Oracle Database, managing Redo Logs is like setting up a continuous "black box" recorder for your data. If the database crashes, these logs are what allow you to replay transactions and recover.
1.Creating a new redo log group
You create a group when you want to add more "slots" for the database to write to. Each group needs at least one member
Redo logs stores redo entries for all changes that modify database blocks.

Redo log files contains redo entries.

By default three redo file that is redo01.log, redo02.log, redo03.log is created during database creation.

Redo entries are created for

* DML (INSERT/UPDATE/DELETE / MERGE) Statements
* DCL (COMMIT / ROLLBACK) Statements
* DDL(CREATE / ALTER / DROP/ TRUNCATE) statements.
* Data Dictionary Changes
* Undo Block Changes
* Index Change
Redo files helps in Instance recovery.

Note: SAVEPOINT doesn't generate redo log because no data block is modified. It only marks a logical position in transaction


When Redo entries Is NOT Generated
* •	Redo entries are not generated for
* o	Read-Only Operations SELECT * FROM employees; because no data block is modified
* o	any data change operation. because these are temporary data which is session specific and are not required after crash. These data change operation such as sorting operation. Temporary segments.
* o	Redo entries are not generated for NOLOGGING Operation. Operation such as
* 	When Table is created with NOLOGGING , When
* 	ALTER TABLE is used with NOLOGGING.
* 	CTAS (Create Table As Select)
* o	 CREATE TABLE test (...) NOLOGGING;
*  ALTER TABLE test NOLOGGING;
Note:
•	Redo entries are generated when Database is in NOARCHIVELOG Mode, but these redo entries are never archived.

Does TRUNCATE generate redo?

Yes TRUNCATE generated redo entries for metadata changes. But it does NOT generate redo for each row deletion (Like DELETE Statement).
How Redo Works


* 1. •	Whenever we create a database these redo logs are in groups.
* 1. •	When Database is created using DBCA, By default there are three Redo Log Groups Group 1, Group 2, Group 3 and each Redo Log Group have 1 Redo log member in each.
* 1. •	Each group can have one or more group members.
* 1. •	Each Group has Size. Member Size = Group Size, Members itself doesn't have a size.
* 1. On Every 3 seconds LGWR writes redo log entries from Redo Log Buffer (memory) to Online Redo Log Files (disk).
* 1. Note:

* 1. •	If one redo log member fails Oracle uses the other.
* 1. •	When database starts, It starts writing into Group 1 members. At this point Group 1 status = Current.
* 1. •	Suppose Group 1 members is full then automatically Log Switch occurs and it will start writing into Group 2 members. Now At this point Group 2 status = Current and Group 1 status = Active.
* 1. •	If we have Group 3 then it will start writing into Group 3 members, If it get full the it will switch to Group 1 and start overwriting Group 1 members contents.
* 1. •	During Log Switch when Group status = Active, and it starts Archiving if database ARCHIVELOG is on.
* 1. What is minimum count of Redo log group during database creation

Minimum 2 Redo Log Groups are required during database creation. Because redo work in circular fashion and if Only 1 Redo Group exists database would freeze during Log Switch.
Why Are Redo Log Members Required
Redo log members exist for multiplexing. These redo log helps during Instance recovery.
Note:
•	Each members of the Group contains same redo entries.
•	Oracle writes each members of the group simultaneously.
•	If one member fails → Oracle uses the other member


# How to Check if Database is in ARCHIVELOG Mode?
* •	Archived = Copying before reuse
* •	ARCHIVELOG mode means filled redo log files contents are copied before they are reuse.
* •	You can check using ARCHIVE LOG LIST command or by querying SELECT log_mode FROM v$database;
Note:
•	If database is NOT in archive mode then it is in NOARCHIVELOG mode.
There are two ways to check.
1. Using ARCHIVE LOG LIST command
ARCHIVE LOG LIST;
If Output shows, Database log mode = Archive Mode then Database is in Archive Mode.
2. Querying from V$DATABASE
SELECT log_mode FROM v$database;
Types of Redo Log Files
Redo Log Views
We have two Main views for Redo Log. 1. V$LOG
•	V$LOG Shows information about Redo Log Groups.
•	It shows redo log status


SELECT 
  group#, members, sequence#, status, bytes/1024/1024 AS MB, archived
FROM v$log
ORDER BY group#;
Here

* •	Bytes = Size of Redo log file.
* •	Members = Total members inside group.
* •	Status has three value
* i.	CURRENT - Redo log entries are currently being writing.
* ii.	ACTIVE - Redo Log file is full and need to be archived
* iii.	INACTIVE - Redo log file are available again for new redo entries.

2. V$LOGFILE
•	Shows information about Redo Log Members (physical files).
•	Using V$LOGFILE you can get redo log file location.

SELECT 
 group#, member, status, type
FROM v$logfile
ORDER BY group#;
here
•	Status can be INVALID / STALE(If file is corrupted)
How do you get complete redo group details
We query V$LOG for logical group information and V$LOGFILE for physical member details. To get complete information, we join both views on GROUP#.
SELECT
 e.group#, e.members, lf.members, e.sequence. e.status, e.bytes/1024/1024 as Mb 
FROM v$log e
INNER JOIN V$logfile lf
ON e.group# =lf.group#
ORDER BY e.group#;
Check if any group has only one member
This helps detect missing multiplexing.

SELECT 
  group#, COUNT(*) AS members
FROM v$logfile
GROUP BY group#
HAVING COUNT(*) < 2;
How to Perform Manual Log Switch
•	Log Switch happens automatically when redo log file becomes full.
•	Yes, we can perform manual Log Switch.
ALTER SYSTEM SWITCH LOGFILE;
How to Check Log Switch Happened
1. Check sequence number
SELECT 
 group#, members, sequence#, status  
FROM v$log;
2. Check log history
SELECT 
 sequence#, first_time 
FROM v$log_history 
ORDER BY first_time DESC;
What is multiplexing

> Adding another physical redo log file inside an existing redo log group is called multiplexing
> How to Add a Redo Log Member to an Existing Group
> ALTER DATABASE ADD LOGFILE 
> MEMBER '/u01/app/oracle/oradata/PROD/redo01b.log' 
> TO GROUP 1;
> This will create new members inside Group 1.
> Verify new log file
> SELECT group#, member 
> FROM v$logfile
> ORDER BY group#;


Note
•	You can add new log member only when Database is in MOUNT or OPEN State.
•	Size of new log member = same as Log group size.
•	No downtime required while creating new Redo member.
Q. Can you add members when group is in CURRENT State.
•	You can still add member even if group is CURRENT.
How to Add a Redo Log Group
adding a redo group means Creating a new logical redo log group with one or more physical member
•	New groups always start as INACTIVE.


ALTER DATABASE ADD LOGFILE 
GROUP 4 '/u01/app/oracle/oradata/PROD/redo04a.log' 
SIZE 200M;
Verify
SELECT group#, members, status, bytes/1024/1024 AS Size_mb
FROM v$log
ORDER BY group#;
Note:
* •	There should be minimum of 2 Groups inside database
* •	You can add Group when database is in MOUNT or OPEN State.
* Q. Can We Drop a Redo Log Member
* Yes you can drop a Redo Log Member only from that Group which has two or more members. Note
* •	You can drop member from that group which has two or more members.
* •	If Group is in CURRENT state then also you can drop log members.
* ALTER DATABASE DROP LOGFILE 
* MEMBER '/u01/app/oracle/oradata/PROD/redo01b.log';
Q. Can We Drop a Redo Log Group?
•	Yes you can Drop a Redo Log Group but only if the group is INACTIVE and the database still has at least two redo log groups remaining.

Note:

•	CURRENT and ACTIVE groups cannot be dropped.
ALTER DATABASE DROP LOGFILE GROUP 3;
How to drop Group having Status CURRENT or ACTIVE
If GROUP Status = CURRENT , perform manual switch else start from manual checkpoint.
Note:

•	Minimum 2 redo log groups must remain inside database
# Step 1: If Group is in CURRENT state the perform manual Log Switch to change Status from CURRENT to ACTIVE

ALTER SYSTEM SWITCH LOGFILE


# Step 2: Once Group is in ACTIVE status, it need to be archived. Perform manual checkpoint which ensure all Dirty buffers written to datafiles. Now status will become INACTIVE


# Step 3: Verify Status of Group, INACTIVE state shows Group is safe to DROP
SELECT group#, status FROM v$log;

# Step 4: Drop Group
ALTER DATABASE DROP LOGFILE GROUP 3;




