Welcome to the SQL-Server-Administration wiki!

SQL Server Questions
1.	SQL Server Architecture
3 layers – 
Protocol layer 
 TCP/IP – the port that allows to communicate between user and server, 
Shared Memory – machine provided to user and SQL server for running., 
Named Pipes: the network via which end user connects to SQL server, 
Tabular Data Stream: packets that allow data transfer between end user and server.

Relational Engine: serves as a Query processor between end user and SQL server. Works on how a query should be executed to get the best possible result. It takes query from end user, send it to storage engine and after getting processed result from storage engine, returns the result to user.
CMD Parsing – checks that whether the query from end user contains any error or not
Optimizer – creates an execution plan for the query. A cheap plan so that the run time is reduced and server runs smoothly
Query executor – receives the processed query from storage engine and sends to protocol layer. Protocol layer sends to end user.

Storage Engine: servers as a platform for query execution, stores and retrieves data.
Date files: primary(.mdf), secondary(.ndf), log(.ldf)
Access method: servers as a interface between query executor and buffer manager
Buffer manager: data from end user (read or written) is copied to memory via buffer manager and updated pages written back to disk via buffer manager.
•	Buffer pool/cache: storage area where data is fed in the form of pages (8k). when buffer pool fills up, the old/unused data is purged(removed).
•	Pages: basically, data from end user is stored int the form of pages 
a.	Dirty Pages: the result or the data that has changed post a write operation to disk. (update /insert)
b.	Clean Page: the data that has not changed as is as same as that of the disc.(select)
2.	Database Mirroring
For mirroring to be configured under services.msc, both in principal and mirrored server, MSSQLSERVER & SQL SERVER AGENT should be running under the same username and credentials. 
Also, if mirroring is not happening due to some reasons dropping endpoints and creating endpoints can also help to resolve the issue.
Conditions that might trigger a database mirroring TCP network time out,
Incorrect order of TDS, CPU/Disk overload.
3.	Backups: full, differential and log. Fill backup once a week, differential backup every 6 hours daily and log backup every 1 hour daily. When one backup is already executing and if you want to execute another backup, then it will be stopped. First the first backup will complete and then the 2nd one will start. 
After SQL server 2008
•	Full back and log backup can run concurrently but 2 full backups cannot.
•	Differential backup and log backup can run concurrently but not 2 differential backups.
•	Full backup and differential backup cannot run concurrently. Whichever started first will complete first and then the other one will be executed.
•	Log backups cannot run concurrently.
•	If all 3 are scheduled at the same time, full will run first 
•	The recovery model should be full for all databases before backing it up

4.	Recovery: Full, simple and bulk log. 
•	For simple recovery model if the databases are configured with simple recovery, then point in time restoration cannot happen. Why? Bcoz all the changes in transaction are recorded in transactional log. And when a checkpoint occurs which is basically a disaster then the transactional log gets cleaned up in this mode. Hence point in time recovery is not supported. The data does not stay in transactional log after the completion of a transaction
•	For full recovery model it supports point in time recovery coz the transactions that are recorded in log doesn’t get automatically cleaned out. And in time out restore it restores back to the last transaction that is written to the log. It supports log backup. The data stays in transactional log after the completion of a transaction until log backup is completed. after log backup, the data gets cleaned out.
•	For bulk log recovery model, the only difference is the transactional log space is minimized while executing bulk queries like CREATE INDEX. This affects the point in time recovery. Point in time recovery is supported but some data might be lost.
•	While restoring a database, all the backups that is taken should be recovered with RESTORE WITH NO RECOVERY. The last backup that should be recovered with RESTORE WITH RECOVERY.

5.	Describe a challenging SQL performance issue
•	So, one time after applying a security patch restarting the non-prod server, I was not able to bring up the services. I was giving passwords for the sql server but it was not taking it and throwing the error that sql server cannot be started. Connected with wintel team, they tried from their end. Changed the sql account password, troubledshooted at OS level nothing was working.
•	Then I did some research, found a query that had to be run in command prompt of that server. net start MSSQLSERVER /T902 which is basically a force start without password. 
•	Starting with T902 is not advisable because this makes the sql server unstable and it can take the databases and server offline anytime. 
•	What needs to be done is suppose you have applied a security patch to the server and post application you brought it up using T902. Then you have to apply the latest cumulative patch that is available for sql server and restart it.

6.	Replication
•	The 1st step for creating a publication (data that has to be replicated) is having a Snapshot agent taking snapshot of the database and save it to Snapshot folder. Then the distributing agent scans for the data and applies it to Subscriber. This process puts the publication in Synchronizing state.

•	Transactions that happen at database level, are saved in the transactional log of those databases that are marked to be replicated.
•	The log reader agent scans through transactional log and looks for data that are marked to be replicated and copies it to distribution database.
•	Then the distribution agent scans in the distribution database via reader thread. And then copies the data to subscriber via writer thread.

•	Errors can occur at any level. To troubleshoot Replication monitor is required (which agent). If error occurs between publisher and distributor then issue with log reader agent and if error occurs between distributer and subscriber then issue with distributor agent.

•	Check job history to check where is the error. If job history cannot provide details, then enable verbose logging.

•	To enable verbose logging go to job monitor – view job history – category - job that has failed – right click – properties – steps – run agent step – (-Output C:\Temp\Outputfile.txt -Outputverboselevel 3) – ok – right click on job – stop – refresh on top – start job

•	There can be 3 types of common errors one with Snapshot agent, one with Log reader agent and one with distributor agent

•	Snapshot agent error is basically if windows permission is not given to the snapshot folder where transactions are saved. VIEW SNAPSHOT AGENT STATUS. Error is in REPL- Snapshot category. Access denied errors.

•	Log Reader error if the owner of the database is not specified or if it is not dbo owner. LAUNCH REPLICATION MONITOR. Error is process could not execute sp_replcmds. Database – right click – properties – files – check whether owner is blank. If blank execute (EXEC sp_changedowner ‘<useraccount>/’ ‘sa’). Error is in REPL- LogReader category.

•	Distributor agent error arises due to login failure either as the distributor agent end or the server end. For distributor agent end go to replication and and subscriber and modify the password for distributor agent. For server end need to check permisions like sysadmin, dbowner etc. Error is in REPL- Distribution category.

•	It is both a high availability solution and disaster recovery solution.



