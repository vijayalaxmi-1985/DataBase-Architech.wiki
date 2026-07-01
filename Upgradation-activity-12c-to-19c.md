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

