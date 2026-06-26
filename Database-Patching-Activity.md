Oracle Database Patching Activity is the process of applying software updates (patches) to an Oracle database environment to fix bugs, security vulnerabilities, and improve stability.
Typical Oracle Database Patching Steps

1. Backup database.

1. Check Invalid Count.

1. Check Invalid Objects.

1. Recompile invalid PL/SQL objects.

1. Check Database Version.

1. Verify OPatch version.

1. Check lsinventory.

1. To check List Of Patches.

1. To check SQL Patches.

1. To check FRA Utilization.

2. Download Patches And Place into the Server.

3. Run OPatch Conflict Check.

4. Run OPatch System Space Check

5. Patch Installation Instruction steps.

6. Stop listener and database.

7. opatch apply Solution.

8. Update Registry Run datapatch -verbose.

9. Validate with opatch DBA_REGISTRY_SQLPATCH.

-- check database current version
SELECT banner_full FROM v$version;

-- check for erros
find /u01 -name alert*.log
tail -50f 

-- Check for OPatch version
$ORACLE_HOME/OPatch/opatch version

-- Check for OPatch lsinventory  version 
$ORACLE_HOME/OPatch/opatch lsinventory

-- List of patches that has applied recently At OS Level
$ORACLE_HOME/OPatch/opatch lspatches

-- check last patch applied at DB Layer
SELECT patch_id,
       patch_type,
       action,
       status,
       action_time,
       description
FROM dba_registry_sqlpatch
ORDER BY action_time;


-- Take Backup and validate
archive log list
rman target /
rman> backup database plus archivelog;

-- Validate Backup
 COL START_TIME FOR A20
 COL END_TIME FOR A20
 
 SELECT 
   session_key,  input_type, status,
	 to_char(START_TIME,'mm/dd/yy hh24:mi') start_time,
	 to_char(END_TIME,'mm/dd/yy hh24:mi') end_time,
	 elapsed_seconds/3600 hrs 
 FROM  V$RMAN_BACKUP_JOB_DETAILS
 ORDER BY session_key;


--  Check for Invalid object
SELECT COUNT(*) AS invalid_count
FROM all_objects
WHERE status = 'INVALID';

-- Check with Owner name and Object 
SELECT 
  owner, object_type, object_name, status
FROM dba_objects
WHERE status = 'INVALID'
ORDER BY owner, object_type, object_name;
 
 -- If any invalid objects arises run 
 EXEC UTL_RECOMP.RECOMP_SERIAL('SCHEMA_NAME');

@?/rdbms/admin/utlrp.sql

-- Check FRA Utilization
-- Atleast 8-9GB space must exists

SELECT 
 name, 
 space_limit/1024/1024/1024 AS limit_gb, 
 space_used/1024/1024/1024 AS used_gb, 
 space_reclaimable/1024/1024/1024 AS reclaimable_gb
 FROM v$recovery_file_dest;


