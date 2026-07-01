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
