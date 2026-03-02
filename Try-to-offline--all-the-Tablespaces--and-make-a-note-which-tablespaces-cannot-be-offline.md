# # Tablespace State: OFFLINE

If a tablespace is set to OFFLINE, the possible causes include maintenance, backup, and recovery purposes. When a tablespace is in OFFLINE state, Oracle will not allow any objects in this tablespace to be executed using SQL. However, statements that were active when the tablespace was set to OFFLINE are not affected at the transaction level.

Oracle saves the rollback data related to these statements in the SYSTEM tablespace. When the tablespace is set to ONLINE, Oracle will use the rollback data as necessary. Additionally, no application can read or edit data in an OFFLINE tablespace.

# # Automatic State Switching

Oracle will automatically switch a tablespace’s state from ONLINE to OFFLINE in certain scenarios, such as when the database writer process (DBWn) fails to write data to the tablespace’s data file after several attempts. If users attempt to access an OFFLINE tablespace, they will receive an error.

# # Reasons for Setting a Tablespace to OFFLINE

There are several reasons why a tablespace may be set to OFFLINE, including:

* * 1. 1. Need to disable access to part of the database.
* * 1. 1. Performing offline tablespace backup (although the space can be backed up under the table and use online).
* * 1. 1. Updating or maintaining applications that require temporary tables to be inaccessible.
* * 1. 1. Renaming data files or re-allocating tablespace.

# # Tablespaces That Cannot Be Set to OFFLINE

The following tablespaces cannot be set to OFFLINE:

* * SYSTEM
* * UNDO tablespace
* * Temporary tablespace
ALTER TABLESPACE Statement with OFFLINE Clause

The ALTER TABLESPACE statement with the OFFLINE clause can be used to set a tablespace to OFFLINE. The following parameters can be used with this statement:

# # NORMAL: 
If any tablespace data file does not have an error, the tablespace can be set to OFFLINE normally. If a write error occurs, the data file will not be set to OFFLINE.
# # TEMPORARY: The tablespace can be temporarily set to OFFLINE, even if one or more files have errors.
# # IMMEDIATE: The tablespace can be immediately set to OFFLINE, and the database will not check any data files.

