SQL> alter tablespace sha offline;Tablespace altered.
  2  
SQL> select file_id,file_name,tablespace_name,status,online_status,bytes/1024/1024"IN MB"from dba_data_files;

   FILE_ID
----------
FILE_NAME
--------------------------------------------------------------------------------
TABLESPACE_NAME 	       STATUS	 ONLINE_      IN MB
------------------------------ --------- ------- ----------
	 7
/u01/app/oracle/oradata/PROD/users01.dbf
USERS			       AVAILABLE ONLINE 	  5

	 4
/u01/app/oracle/oradata/PROD/undotbs01.dbf
UNDOTBS1		       AVAILABLE ONLINE 	310

   FILE_ID
----------
FILE_NAME
--------------------------------------------------------------------------------
TABLESPACE_NAME 	       STATUS	 ONLINE_      IN MB
------------------------------ --------- ------- ----------

	 1
/u01/app/oracle/oradata/PROD/system01.dbf
SYSTEM			       AVAILABLE SYSTEM 	890

	 3
/u01/app/oracle/oradata/PROD/sysaux01.dbf

   FILE_ID
----------
FILE_NAME
--------------------------------------------------------------------------------
TABLESPACE_NAME 	       STATUS	 ONLINE_      IN MB
------------------------------ --------- ------- ----------
SYSAUX			       AVAILABLE ONLINE 	530

