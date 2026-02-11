<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5322bfee-d703-47d6-9316-ab50872e66b6" />
the instance consists of the background processes and the shared memory areas used to manage the database.
SGA: this is the large, shared memory region.
SHARED POOL: contains the library cache, the data dictionary, optimizer which determines the best way to execute queries.
DATABASE BUFFER CACHE: stores copies of data blocks read from the physical data files.
CACHE HIT: when the requested data is already in memory.
DIRTY BLOCK: a data block in memory that has been modified but not yet written to the disk
REDO LOG BUFFER: Asmall area that records all changes made to the database before they are written to the physical redo log files.
BACKGROUND PROCESSES: these are worker processes that perform maintenance tasks.