# Oracle

## SQL*Plus

Connect with:

    $ sqlplus username/password@SID
    $ sqlplus SYS@SID AS SYSDBA

### Commands:

    def VAR = value      Defines a variable (referenced as &VAR)
    def VAR              Echoes a variable
    @SCRIPT.SQL          Sources (run) script
    start SCRIPT.SQL     Sources (run) script
    SPOOL logfile.txt    Logs output to logfile
    SPOOL OFF            Stop logging
    SET TERMOUT OFF      Do not log STARTed commands to stdout
    SET ECHO ON          Log statements AND commands
    EXIT                 Exit SQL*Plus
    SET HEADING OFF      Don't print column headings
    SET VERIFY OFF       Don't display the replacing of variables in commands
    SET FEEDBACK OFF     Don't display the number of results returned
    SET PAGESIZE 0       Suppress all headings, page breaks, titles
    SET LINESIZE 1000    All in one line 

Recommended for running SQL script:

    SET ECHO ON
    whenever sqlerror exit failure rollback;


### Documentation

See the [SQL*Plus FAQ](http://www.orafaq.com/wiki/SQL*Plus_FAQ)

## SQL

### Sample snippets

[rocket99](http://www.rocket99.com/) contains several sample command, snippets and documentation.

### Test the connection

With a "dummy" select:

```sql
SELECT 1 from DUAL
```

### Limit the result size

```sql
SELECT blah FROM footbl WHERE ROWNUM <= N
```

### Fill of junk a table

```sql
CREATE TABLE mytable (id INTEGER, junk VARCHAR2(100));
INSERT INTO mytable SELECT rownum, 'RANDOMJUNKSTRING'
  FROM dual CONNECT BY LEVEL <= 100000;
```

### Date format issues

If you get a **`ORA-01843: not a valid month`** there's probably a mismatch in the language used by the DB and in the DMLs.

See the language parameters with:

```sql
select * from nls_session_parameters;
```

...and change the wrong ones with:

```sql
alter session set PARAM='VALUE';
-- Sample:
alter session set NLS_DATE_LANGUAGE='ITALIAN';
alter session set NLS_DATE_FORMAT='DD-MON-RR';
```

### Connect to an alternate instance

Define the `ORACLE_SID` environment variable. Example:

    ORACLE_SID=MYOTHERINSTANCE sqlplus / as SYSDBA

## DBA

### Move a Datafile

```sql
alter tablespace <TBSPC> offline
-- move file with OS commands
alter tablespace <TBSPC> rename datafile '/u01/oracle/U1/data01.dbf' TO '/u02/oracle/U1/data04.dbf'
alter tablespace <TBSPC> online
```

### Create a tablespace

```sql
CREATE TABLESPACE MYTABLESPACE
  DATAFILE '/some/where/MYTABLESPACE.dbf'
  SIZE 64M AUTOEXTEND ON NEXT 64M MAXSIZE 2048M
  LOGGING
  EXTENT MANAGEMENT LOCAL
  ONLINE
  SEGMENT SPACE MANAGEMENT AUTO;
```

### Assign the default tablespace for an user

```sql
alter user <SCHEMA> default tablespace <NEWTBSPC>
```

### Move a table to a different tablespace

```sql
ALTER TABLE <SCHEMA.TABLE> MOVE TABLESPACE <NEWTBSPC>
ALTER TABLE <SCHEMA.TABLE> MOVE LOB (<LOBNAME>) STORE AS(TABLESPACE <NEWTBSPC>)
ALTER INDEX <SCHEMA.INDEX> REBUILD TABLESPACE <NEWTBSPC>
```

### Move a schema to a different tablespace

#### Move tables

```sql
select 'ALTER TABLE ' || OWNER || '.'|| TABLE_NAME || ' MOVE TABLESPACE ' || &NEWTBSPC || '
/'
  from SYS.ALL_ALL_TABLES
  where TABLESPACE_NAME = 'FHL_TABLE' and OWNER = &SCHEMA
  order by TABLE_NAME
```

#### Move LOBs

```sql
SELECT 'ALTER TABLE ' || OWNER || '.' || TABLE_NAME ||
    ' MOVE LOB (' || COLUMN_NAME || ') STORE AS(TABLESPACE ' || &NEWTBSPC || ')
/'
    FROM SYS.ALL_LOBS
WHERE TABLESPACE_NAME = 'FHL_TABLE' and OWNER = &SCHEMA
order by TABLE_NAME
```

#### Recreate indexes

```sql
select 'ALTER INDEX ' || OWNER || '.'|| INDEX_NAME || ' REBUILD TABLESPACE ' ||  &NEWTBSPC || '
/'
  from SYS.ALL_INDEXES
  where TABLESPACE_NAME = 'FHL_TABLE' and OWNER = &SCHEMA
  order by INDEX_NAME
```


### Character set

Find the character set with either:

```sql
SELECT * FROM NLS_DATABASE_PARAMETERS;
SELECT value$ FROM sys.props$ WHERE name = 'NLS_CHARACTERSET';
```

### Migrate/Clone a Schema

From Unix commandline

    exp OLDUSER/PASSWD@SID FILE=database.dmp LOG=export.log FEEDBACK=1000 BUFFER=2000000
    imp NEWUSER/PASSWD@SID FILE=database.dmp FROMUSER=OLDUSER TOUSER=NEWUSER LOG=import.log FEEDBACK=1000 BUFFER=2000000

To get help on the parameters use:

    exp help=y
    imp help=y

:!: The destination tablespace will be the same of the source

:!: Synonyms and grants will refer to the old schema

Note that `exdp`/`impdp` are the new recommended tools using DataPump.

### Backup and restore with Datapump

#### Database directory

You will need a *database directory*.


*  From **10g R2** there is a default directory, called `DATA_PUMP_DIR`. Find it with (as SYSDBA):

    SELECT directory_path FROM SYS.dba_directories WHERE directory_name = 'DATA_PUMP_DIR';
    GRANT read, write ON DIRECTORY DATA_PUMP_DIR TO scott;


*  With **Oracle 12** Pluggable DBs you cannot use `DATA_PUMP_DIR`, you must create your own directory for your PDB:

    CREATE DIRECTORY MY_DATAPUMP AS '/home/oracle/tmp';
    GRANT read, write ON DIRECTORY MY_DATAPUMP TO scott;

#### Export with expdp

    DBUSER=scott
    SID=XE
    echo === Exporting ${DBUSER}@${SID}
    expdp ${DBUSER}@${SID} DUMPFILE=${DBUSER}.dmp LOGFILE=${DBUSER}.log \
    SCHEMAS=${DBUSER} DIRECTORY=DATA_PUMP_DIR

#### Import with impdp

    NEWUSER=scott2
    SID=XE
    impdp ${NEWUSER}@${SID} DUMPFILE=${DBUSER}.dmp LOGFILE=${DBUSER}-import.log \
    SCHEMAS=${DBUSER} DIRECTORY=DATA_PUMP_DIR \
    TRANSFORM=OID:n \
    REMAP_TABLESPACE=oldtbspc:newtbspc REMAP_TABLESPACE=oldtbspc2:newtbspc2 \
    REMAP_SCHEMA=${DBUSER}:${NEWUSER}
    
#### Examine the contents of a dump

    impdp SYSTEM DIRECTORY=DATA_PUMP_DIR DUMPFILE=mydumpfile.dmp LOGFILE=mydump.log SQLFILE=mydump.sql

It generates a DDL file (without actually importing anything) that you can examine to fine schemas, tablespaces &C

### Shrink a datafile


*  Compact LOBs (if needed):

```sql
ALTER TABLE MYTABLE MODIFY LOB (MYCOLUMN) (SHRINK SPACE);
ALTER TABLE MYTABLE enable row movement;
ALTER TABLE MYTABLE shrink space cascade;
```
   * REORG the datafile
   * Shrink it:
```sql
alter database datafile <full_file_name> resize <size>M
```

### Sessions

```sql
-- Number of active sessions
select * from v$license

-- Session details
SELECT s.sid,s.serial#,s.status,s.osuser,s.username,s.program
FROM v$session s where s.osuser not in ('oracle','SYSTEM') and s.status = 'INACTIVE'

-- Users with the most connections
select
  count(1) count, machine, username, osuser, program
  from v$session
  GROUP BY machine, username, osuser, program
  order by count DESC;

-- Kill a session
alter system kill session <sid>,<serial#>
alter system kill session '12,34567'
```

Kill all sessions and disable an user

```sql
-- LUSER = User to kill&lock
-- Run as SYSDBA

def LUSER=TESTUSER

set heading off
set verify off
set termout off

host rm -f killora.tmp
spool killora.tmp

SELECT 'ALTER SYSTEM KILL SESSION `' ||s.sid || ',' || s.serial# || `' IMMEDIATE;'
 FROM v$session s WHERE s.username = '&LUSER';

SELECT 'ALTER USER "&LUSER" ACCOUNT LOCK;' from DUAL;

spool off

set verify on
set termout on

@killora.tmp
```

### Show existing tablespaces, tables and schema

As SYS:

```sql
select * from SYS.DBA_TABLESPACES
SELECT NAME,FILE#, STATUS,CHECKPOINT_CHANGE# "CHECKPOINT" FROM V$DATAFILE;
select OWNER,TABLE_NAME from SYS.DBA_TABLES WHERE OWNER = 'MY_SCHEMA_NAME'
select USERNAME from SYS.DBA_USERS
```

As an unprivileged user:

```sql
-- All tablespaces
select * from SYS.USER_TABLESPACES
-- All schemas
select USERNAME from SYS.ALL_USERS
-- My tables
select TABLE_NAME from SYS.USER_TABLES
-- My indexes
SELECT INDEX_NAME FROM SYS.USER_INDEXES
-- My triggers
SELECT TRIGGER_NAME FROM SYS.USER_TRIGGERS
-- My synonyms
SELECT SYNONYM_NAME FROM SYS.USER_SYNONYMS
```

### Show system grants

```sql
def THEUSER = MYUSERID
SELECT PRIVILEGE FROM sys.dba_sys_privs 
  WHERE grantee = '&THEUSER'
  UNION
  SELECT PRIVILEGE FROM dba_role_privs rp JOIN role_sys_privs rsp ON (rp.granted_role = rsp.role)
    WHERE rp.grantee = '&THEUSER'
    ORDER BY 1;
```

### Pending / in-doubt transactions

Look in `SYS.pending_trans$` , `SYS.dba_2pc_pending` , `SYS.dba_2pc_neighbors`

To force commit or rollback of all in-doubt transactions use:

    select 'COMMIT FORCE `' || LOCAL_TRAN_ID || `';' from SYS.DBA_2PC_PENDING where STATE != 'forced commit' AND state != 'forced rollback';
    select 'ROLLBACK FORCE `' || LOCAL_TRAN_ID || `';' from SYS.DBA_2PC_PENDING where STATE != 'forced commit' AND state != 'forced rollback';

To manually purge the forced transaction (in case the DB doesn't clean them itself after a while) use:

    execute DBMS_TRANSACTION.PURGE_LOST_DB_ENTRY('XXX.XXX.XXX');

Example:

    select 'execute DBMS_TRANSACTION.PURGE_LOST_DB_ENTRY(`' || LOCAL_TRAN_ID || `');
    COMMIT;' from SYS.DBA_2PC_PENDING;

Give an user the right to force his transactions with:

    GRANT FORCE TRANSACTION TO THEUSER;

### Locks

Find locks:

```sql
SELECT DO.owner, DO.object_name, DO.object_type, lo.session_id, lo.oracle_username, lo.OS_USER_NAME
  FROM dba_objects DO, v$locked_object lo
  WHERE DO.object_id = lo.object_id;
```

### Enable XA on the Database Server

Cfr [http://download.oracle.com/docs/cd/E17904_01/web.1111/e13731/thirdpartytx.htm#i1089081](http://download.oracle.com/docs/cd/E17904_01/web.1111/e13731/thirdpartytx.htm#i1089081)

To prepare the database for XA, perform these steps:


*  Log on to sqlplus as system user, for example, sqlplus sys/passwd@DBALIAS
*  Execute the following command:
```
 @xaview.sql
```
The xaview.sql script resides in the $ORACLE_HOME/rdbms/admin directory
*  Grant the following permissions:
```sql
grant select on v$xatrans$ to public (or <user>);
grant select on pending_trans$ to public;
grant select on dba_2pc_pending to public;
grant select on dba_pending_transactions to public;
```
*  when using the Oracle Thin driver 10.1.0.3 or later:
```sql
grant execute on dbms_system to <user>;
```

If the above steps are not performed on the database server, normal XA database queries and updates may work fine. However, when the Application Server Transaction Manager performs recovery on a re-boot after a crash, recover for the Oracle resource faisl with XAER_RMERR. Crash recovery is a standard operation for an XA resource.

### Create an AWR report

```
oracle$ sqlplus sys@MYSID as sysdba
SQL> -- Take a snapshot every 20', keep for two days 
SQL> execute dbms_workload_repository.modify_snapshot_settings(60*24,20);
SQL> -- Take initial snapshot
SQL> execute dbms_workload_repository.create_snapshot;
SQL> -- ... execute the workload...
SQL> -- Take final snapshot
SQL> execute dbms_workload_repository.create_snapshot;
SQL> -- Reset to default values
SQL> execute dbms_workload_repository.modify_snapshot_settings(10080,60);
SQL> quit
oracle$ # Run report
oracle$ cd $ORACLE_HOME/rdbms/admin
oracle$ sqlplus sys@MYSID as sysdba @awrrpt.sql
```

### Create a DB Instance

Using the wizard:

    $ORACLE_HOME/bin/dbca

### Disable password expiration

```sql
ALTER PROFILE "DEFAULT" LIMIT
PASSWORD_LIFE_TIME UNLIMITED
PASSWORD_GRACE_TIME UNLIMITED
PASSWORD_LOCK_TIME UNLIMITED
FAILED_LOGIN_ATTEMPTS UNLIMITED
```

### Cleanup all objects in a schema

*  Generate a deletion script (use `spool` and `set head off feed off verify off` if using sqlplus:

```sql
SELECT 'drop '||object_type||' '|| object_name||  DECODE(OBJECT_TYPE,'TABLE',
 ' CASCADE CONSTRAINTS',`) || ';'
 FROM user_objects;
```

*  Run the deletion script, ignore errors

*  Purge the recyclebin and check that everything has been deleted. If it's not, repeat

```sql
purge recyclebin;
select * from user_objects;
```

Sample code for SQL*Plus:

```sql
set head off feed off verify off
spool purge.sql
SELECT 'drop '||object_type||' '|| object_name||  DECODE(OBJECT_TYPE,'TABLE',
 ' CASCADE CONSTRAINTS',`) || ';'
 FROM user_objects;
spool off
start purge.sql
purge recyclebin;
select * from user_objects;
! rm purge.sql
```

#### Count sessions

```sql
select count(*) from gv$session;
select username, count(*) from gv$session group by username;
```

#### Show SGA sizing

```sql
show parameter SGA
```

##  Misc samples

```sql
-- Schema size in a tablespace:
SELECT sum(bytes)/1048576, owner
from SYS.DBA_SEGMENTS
WHERE TABLESPACE_NAME = 'MYTABLESPACE'
GROUP BY owner
order by sum(bytes) desc

-- Size of tablespaces
SELECT SUM(bytes)/1048576, TABLESPACE_NAME
FROM SYS.DBA_SEGMENTS
GROUP BY TABLESPACE_NAME
ORDER BY SUM(bytes) DESC

-- All tables w/schema
select OWNER, TABLE_NAME
  from SYS.ALL_ALL_TABLES
where TABLESPACE_NAME = 'MYTABLESPACE'

-- All indexes w/schema
SELECT OWNER, INDEX_NAME
 FROM SYS.ALL_INDEXES
WHERE TABLESPACE_NAME = 'MYTABLESPACE'

-- All the LOBs w/schema and column name
SELECT  OWNER, TABLE_NAME, COLUMN_NAME
    FROM SYS.ALL_LOBS
    WHERE TABLESPACE_NAME = 'MYTABLESPACE'

-- Which users have this tablespace as their default?
select username, default_tablespace from dba_users
  where DEFAULT_TABLESPACE = 'MYTABLESPACE'

-- Size of the LOBs for owner MYOWNER
select l.owner, l.TABLE_NAME, l.column_name, l.index_name, s.bytes
  from SYS.ALL_LOBS l, SYS.DBA_SEGMENTS s
  where l.owner = 'MYOWNER' and s.SEGMENT_NAME = l.SEGMENT_NAME
  order by s.bytes desc

-- Largest tables (including LOBs)
SELECT trunc(sum(s.bytes/1024/1024)) MEGS, S.OWNER, COALESCE (L.TABLE_NAME, S.SEGMENT_NAME) NAME
 from SYS.DBA_SEGMENTS s LEFT OUTER JOIN SYS.ALL_LOBS l
 ON L.SEGMENT_NAME = S.SEGMENT_NAME
 GROUP BY S.OWNER, COALESCE (L.TABLE_NAME, S.SEGMENT_NAME)
 ORDER BY MEGS desc

-- Default tablespaces for all owners
SELECT USERNAME, DEFAULT_TABLESPACE, TEMPORARY_TABLESPACE 
    FROM SYS.DBA_USERS
    order by USERNAME

-- My default tablespace
SELECT DEFAULT_TABLESPACE FROM SYS.USER_USERS

-- Which indices are broken (ORA-01502) and have to be rebuilt?
SELECT * from DBA_INDEXES WHERE STATUS = 'INVALID'

-- What's the size of "my" schema?
SELECT sum(bytes)/1048576
FROM SYS.USER_SEGMENTS

-- Tablespace usage percent
select TABLESPACE_NAME, trunc(USED_PERCENT)
from SYS.DBA_TABLESPACE_USAGE_METRICS
order by USED_PERCENT DESC;

-- Max Tablespace size
select TABLESPACE_NAME, trunc(sum(decode(AUTOEXTENSIBLE, 'YES', MAXBYTES, BYTES))/1048576) "MAX_SIZE Mb"
from   DBA_DATA_FILES
group  by TABLESPACE_NAME;
```
