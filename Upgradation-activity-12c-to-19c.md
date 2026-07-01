Upgradation activity: From oracle 12c to oracle 19c
Before starting the upgrade, we must verify the current database environment, patches, and configurations.

1. Check current database instance status

First, log into SQL*Plus to verify the operational state, database name, and role of the target environment from v$database view.

SELECT name, open_mode, database_role FROM v$database;

<img width="802" height="207" alt="image" src="https://github.com/user-attachments/assets/913193bf-0462-49b8-b201-059d07797290" />
