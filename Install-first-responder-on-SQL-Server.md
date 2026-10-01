

# How to install first responder on RDS / SQL Server
## Preamble
The first responder kit does not require a repository, but you do have the option to create one. While I was installing first responder, I kept wishing the instructions were in one place. I kept finding instructions in various videos and in some of the code and decided to put them in a markdown doc for my own sanity. Then I found this wiki and decided to copy my work here and hope it makes a difference for the next new guy.

AWS will not allow you to install code into the master database. I chose to install Hallergren and first responder into the DBATools database and run the code from this database. Thank you Brent for making these tools and for all the videos on youtube. You are making one hell of a difference for me and my continued career as a DBA.

###### Henry Wycislo - Houston, Texas. October 2021

## Instructions

1. Create new database called `DBATools`
2. Install [Ola Hallergen](https://github.com/olahallengren/sql-server-maintenance-solution) into `DBATools` database
3. Unzip `SQL-Server-First-Responder-Kit-YYYYMMDD.zip`
4. Open `Install-All-Scripts.sql` and execute in the `DBATools` database
5. Execute `sp_BlitzFirst` and `sp_Blitz` with [corresponding parameters](https://github.com/BrentOzarULTD/SQL-Server-First-Responder-Kit#logging-sp_blitzfirst-to-tables) to create the tables and views in `DBATools` database:
``` 
use DBATools;
EXEC sp_BlitzFirst 
@OutputDatabaseName = 'DBAtools', 
@OutputSchemaName = 'dbo', 
@OutputTableName = 'BlitzFirst',
@OutputTableNameFileStats = 'BlitzFirst_FileStats',
@OutputTableNamePerfmonStats = 'BlitzFirst_PerfmonStats',
@OutputTableNameWaitStats = 'BlitzFirst_WaitStats',
@OutputTableNameBlitzCache = 'BlitzCache',
@OutputTableNameBlitzWho = 'BlitzWho',
@OutputTableRetentionDays = 18;
```  
```
use DBATools;
exec sp_Blitz
@OutputDatabaseName = 'DBAtools', 
@OutputSchemaName = 'dbo', 
@OutputTableName = 'BlitzResults'
```

6. Create [SQLServer Agent](https://learn.microsoft.com/en-us/ssms/agent/create-a-job) job to run `sp_BlitzFirst` and log performance data to tables in this database.
