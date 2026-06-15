# What is Oracle Data Guard?

Oracle Data Guard ensures high availability, data protection, and disaster recovery for enterprise data. It provides a comprehensive set of services that create, maintain, manage, and monitor one or more standby databases to enable production Oracle databases to survive disasters and data corruptions.

 ## 1. Core Purpose

Oracle Data Guard maintains standby databases as copies of the production database. If the production database becomes unavailable because of a planned or unplanned outage, Oracle Data Guard can switch any standby database to the production role, minimizing the downtime associated with the outage.

##  2. Availability

Data Guard is included in Oracle Enterprise Edition. Oracle Active Data Guard is an extension of basic Data Guard providing advanced features that off-load various types of processing from a production database, extend zero data loss protection over any distance, and enhance high availability. Oracle Active Data Guard is licensed separately. 

## 3. Key Components

a) Primary Database

The primary database is the main database that serves the production workload. It continuously generates and archives redo logs, capturing changes to the data. [Oracle DBA Training](https://learnomate.org/a-brief-overview-about-oracle-dataguard-architecture/)
b) Standby Database

A standby database is a transactionally consistent copy of the primary database. Using a backup copy of the primary database, you can have up to nine standby databases incorporated in a Data Guard configuration. Once created, Data Guard automatically maintains each standby database. [GoLogica](https://www.gologica.com/elearning/what-is-oracle-data-guard-learn-here/)
c) Data Guard Broker

Oracle Data Guard Broker provides a framework for managing and automating Data Guard configurations. It simplifies tasks such as switchover, failover, and configuration changes.

## 4. Types of Standby Databases

a) Physical Standby

A physical standby database uses Redo Apply (an extension of Oracle media recovery) to maintain an exact, physical replica of the production database. When configured using MAA best practices, Redo Apply uses multiple Oracle-aware validation checks to prevent corruptions that can impact a primary database from impacting the standby. [Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/26/haovw/oracle-data-guard.html)

b) Logical Standby

Data Guard supports both physical standby and logical standby sites. A logical standby applies SQL statements instead of redo data, allowing the standby to be open for read/write operations while being kept in sync


## 5. Configuration & Geography
An Oracle Data Guard configuration can contain one primary database and up to thirty destinations. The members of an Oracle Data Guard configuration are connected by Oracle Net and may be dispersed geographically. There are no restrictions on where the members are located as long as they can communicate with each other.

## 6. Switchover vs. Failover
DBAs can facilitate failovers or switchovers to alternative hosts in the same or alternative locations. Each Oracle database functions either in a primary database role or in a standby database role — with the ability to transition from one role to the other.

Switchover — Planned role reversal with no data loss (e.g., for maintenance).
Failover — Unplanned switch when the primary database fails.

## 7. Data Corruption Protection
Transferred data is continuously validated to prevent data corruption, lost writes, and ransomware attacks. Should a data block corruption be detected in any database participating in an Active Data Guard configuration, Oracle Active Data Guard transparently replaces the damaged blocks with a non-corrupted copy from one of the other databases

## 8. Performance Offloading
Oracle Active Data Guard allows offloading read-mostly work to its replicas, freeing up valuable resources on the primary database to handle more read-write operations. Replicas provide linear scalability for intensive read workloads and occasional write workloads requiring transactional consistency with the primary database.

## 9. DML Redirect (Active Data Guard)
Active Data Guard's ability to perform data modifications directly on the standby databases using DML Redirect allows applications traditionally required to connect to the primary database to work seamlessly when connected to a database replica.


In short, Oracle Data Guard is a battle-tested enterprise solution for keeping your Oracle database always available, always protected, and recoverable from any kind of failure — hardware crash, natural disaster, or data corruption.


