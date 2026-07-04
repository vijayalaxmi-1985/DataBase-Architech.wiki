Upgradation activity: From oracle 12c to oracle 19c
Before starting the upgrade, we must verify the current database environment, patches, and configurations.

1. Check current database instance status

First, log into SQL*Plus to verify the operational state, database name, and role of the target environment from v$database view.

SELECT name, open_mode, database_role FROM v$database;

<img width="802" height="207" alt="image" src="https://github.com/user-attachments/assets/913193bf-0462-49b8-b201-059d07797290" />

2.Confirm the Exact Version
Verify the active software release version from the dynamic performance view.
SELECT banner FROM v$version;

<img width="1145" height="322" alt="image" src="https://github.com/user-attachments/assets/2a3bdc66-6726-4909-ae21-ce0a71cae4a7" />

SELECT version FROM v$instance;

<img width="520" height="205" alt="image" src="https://github.com/user-attachments/assets/edc595ea-9fd0-40da-a00a-758610e91484" />

Current Environment: The output from image shows the database running on release 12.2.0.1.0

2. Review SQL Patches
Check if any bundle patches or interim updates are currently applied via the SQL registry.

SET LINES 200 COL action_time FORMAT A30 COL description FORMAT A70 SELECT patch_id, patch_type, action, status, action_time, description FROM dba_registry_sqlpatch ORDER BY action_time;

else we can use directly.

select * from dba_registry_sqlpatch;

<img width="547" height="152" alt="image" src="https://github.com/user-attachments/assets/32ffdcf1-2290-4f77-b164-58019d22c1e9" />
No rows selected means no patch applied, its totally generic version of 12C database.

But we verify it again from OPatch location.

We have to go “OPatch” location there have to check ./opatch lspatches

Here also its reflecting ‘There are no interim patches installed this oracle home’
<img width="1317" height="162" alt="image" src="https://github.com/user-attachments/assets/499cf52d-32b8-4da8-9d74-29e8c4f12217" />
Here currently 12c DB is running from /u01 location and 19c binary is there in /u02 location installed there no DB in 19c. By using cat /etc/oratab we get see my current DB ‘kingsuk’ home location.

Its: /u01/app/oracle/product/12.2.0/dbhome_2

<img width="1027" height="692" alt="image" src="https://github.com/user-attachments/assets/61299deb-22ba-4679-9f38-c30b106446e4" />

Now we will check which patch is applied in 19C like 19.3.0 or 19.15.0 or anything else.

Only binaries are installed for 19C no DB are there, so we will go to 19C /home/OPatch location there we can check patch details.
<img width="1017" height="287" alt="image" src="https://github.com/user-attachments/assets/50fd5ae0-8aca-463a-9a4b-6dc409a77f17" />

Checked by both ‘lspatches’ and ‘lsinventory’ its coming with error code 255. As a reason behind environment was not set for this 19c home location, for check any patch details environment set is must required.

Current home location will check by “echo $ORACLE_HOME” its in /u01
<img width="582" height="92" alt="image" src="https://github.com/user-attachments/assets/9badb15f-03a0-4781-8744-a49cd08be3af" />
Now we will export the home location as 19c home location

export ORACLE_HOME= /u02/app/oracle/product/19.0.0/dbhome_1

Again will check home location by “echo $ORACLE_HOME” its changed to /u02

<img width="1805" height="707" alt="image" src="https://github.com/user-attachments/assets/cd9eda51-3072-4215-8264-2503a33ceee3" />

<img width="1082" height="732" alt="image" src="https://github.com/user-attachments/assets/b30bba9f-2f9f-4626-8e08-8257dc181d5f" />
<img width="1070" height="802" alt="image" src="https://github.com/user-attachments/assets/2c0ddcc6-1d73-42ab-8af9-4be8df821341" />
<img width="1002" height="802" alt="image" src="https://github.com/user-attachments/assets/57040d72-3e03-4366-a6c2-838d6cb6a5a6" />

<img width="1092" height="671" alt="image" src="https://github.com/user-attachments/assets/6d61c4bb-ffd6-49eb-aa64-6ab4430ed5c6" />

Now we have to check invalid objects is there or not, no invalid objects are there right now, if any found we have run’utlrp.sql’ for make all valid.

SELECT owner, object_type, COUNT(*) FROM dba_objects WHERE status='INVALID' GROUP BY owner, object_type ORDER BY owner, object_type;

if any invalid found

@$ORACLE_HOME/rdbms/admin/utlrp.sql

5. Check Invalid Objects in Database -



