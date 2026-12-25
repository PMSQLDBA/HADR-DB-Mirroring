# SQL Server Database Mirroring – Practical Setup, Failover and Failback SOP

**Environment:** Alpha / Beta  
**Database:** `Advworks`  
**Purpose:** Hands-on lab and controlled operational runbook  
**Document type:** GitHub Flavored Markdown (GFM)

> [!WARNING]
> SQL Server Database Mirroring is a **deprecated feature**. For new production designs, evaluate Always On Availability Groups or another currently supported HA/DR technology. Use mirroring only where it is already deployed, required for compatibility, or approved for a controlled lab.
>
> Database mirroring is configured per database. It does not automatically synchronize server-level objects such as logins, SQL Agent jobs, linked servers, credentials, certificates or application configuration.

---

## 1. Objective

This SOP demonstrates how to:

1. Prepare two SQL Server instances for database mirroring.
2. Configure `Alpha.Advworks` as the principal and `Beta.Advworks` as the mirror.
3. Validate synchronous mirroring.
4. Perform a planned manual failover from Alpha to Beta.
5. Perform a planned failback from Beta to Alpha.
6. Validate database state, mirroring health and application connectivity.

## 2. Lab topology

| Item | Initial Principal | Initial Mirror |
|---|---|---|
| SQL Server | `Alpha` | `Beta` |
| Database | `Advworks` | `Advworks` |
| Role | Principal | Mirror |
| Database state | `ONLINE` | `RESTORING` |
| Initial data flow | `Alpha` → `Beta` | Receives mirrored transactions |

After failover, Beta becomes principal and Alpha becomes mirror. After failback, Alpha becomes principal again.

```mermaid
flowchart TD
    A["Alpha<br/>Advworks<br/>PRINCIPAL"] -->|"Mirroring endpoint"| B["Beta<br/>Advworks<br/>MIRROR"]
    B -. "After planned failover" .-> A
    A -. "After planned failback" .-> B
```

> [!NOTE]
> The diagram shows the initial direction. The mirroring session itself changes roles during failover; you do not normally rebuild the database or reverse the data flow manually.

## 3. Mirroring operating modes

| Mode | Safety level | Witness | Failover behavior | Typical use |
|---|---|---|---|---|
| High safety, synchronous | `FULL` | Optional for manual failover; required for automatic failover | Manual failover when synchronized; automatic failover when a witness is configured and quorum conditions are met | HA within a suitable low-latency environment |
| High performance, asynchronous | `OFF` | Not used for automatic failover | Forced service is possible, with potential data loss | DR over longer distances where latency matters |

**This SOP uses High Safety / Synchronous mode without a witness**, so failover and failback are manually controlled and require the mirror to be synchronized.

A witness is not required for manual failover. Do not describe this two-server configuration as automatic failover.

## 4. Prerequisites and design checks

Before implementation, confirm:

- Alpha and Beta run compatible SQL Server versions and editions that support database mirroring.
- Both SQL Server instances are reachable over the network.
- The SQL Server Database Engine service accounts are known.
- The Windows accounts used by the SQL Server services can authenticate to each other (for the Windows-authentication example below).
- A dedicated TCP port is open between the two SQL Server mirroring endpoints. This example uses TCP `5022`.
- `Advworks` uses the `FULL` recovery model.
- A full backup and at least one transaction log backup can be created on Alpha.
- The backup files can be copied to Beta and read by the SQL Server service account on Beta.
- The database name is not already being used for another mirroring session.
- The application can be stopped or redirected during a planned role change.
- The DBA has the required permissions, normally `sysadmin` for this lab procedure.

> [!IMPORTANT]
> Replace sample host names, instance names, service accounts, file paths and port numbers with the actual environment values. The examples assume default instances named `Alpha` and `Beta`, with endpoint port `5022`, and local backup paths. For named instances, use the correct instance names and endpoint configuration.

### 4.1 Record actual service accounts

Run on both SQL Servers:

```sql
SELECT
    servicename,
    service_account,
    status_desc,
    startup_type_desc
FROM sys.dm_server_services;
```

For Windows authentication, grant the remote SQL Server service account `CONNECT` permission on the mirroring endpoint on the other server. Use domain service accounts or managed service accounts where supported by the environment. Do not assume local machine accounts can authenticate across servers.

### 4.2 Check database recovery model on Alpha

```sql
SELECT
    name,
    state_desc,
    recovery_model_desc
FROM sys.databases
WHERE name = N'Advworks';
```

If required, and after confirming the database is suitable for a full recovery strategy:

```sql
ALTER DATABASE [Advworks] SET RECOVERY FULL;
```

Take a full backup after changing from SIMPLE to FULL recovery to establish the log backup chain.

## 5. Step 1 – Prepare the principal database on Alpha

Run on **Alpha**.

### 5.1 Take a full backup

```sql
BACKUP DATABASE [Advworks]
TO DISK = N'D:\SQLBackup\Advworks_Mirroring_Full.bak'
WITH INIT, CHECKSUM, COMPRESSION, STATS = 10;
```

### 5.2 Take a transaction log backup

```sql
BACKUP LOG [Advworks]
TO DISK = N'D:\SQLBackup\Advworks_Mirroring_Log.trn'
WITH INIT, CHECKSUM, COMPRESSION, STATS = 10;
```

### 5.3 Copy backup files to Beta

Copy both files to a path accessible by the SQL Server service account on Beta, for example:

```text
D:\SQLBackup\Advworks_Mirroring_Full.bak
D:\SQLBackup\Advworks_Mirroring_Log.trn
```

Validate that the files exist and are readable from Beta.

## 6. Step 2 – Restore the database on Beta with NORECOVERY

Run on **Beta**.

Restore the full backup:

```sql
RESTORE DATABASE [Advworks]
FROM DISK = N'D:\SQLBackup\Advworks_Mirroring_Full.bak'
WITH
    NORECOVERY,
    CHECKSUM,
    STATS = 10;
```

Restore every required log backup in sequence. For the example above:

```sql
RESTORE LOG [Advworks]
FROM DISK = N'D:\SQLBackup\Advworks_Mirroring_Log.trn'
WITH
    NORECOVERY,
    CHECKSUM,
    STATS = 10;
```

Verify that Beta is in the restoring state:

```sql
SELECT
    name,
    state_desc,
    recovery_model_desc
FROM sys.databases
WHERE name = N'Advworks';
```

Expected on Beta:

| Database | State |
|---|---|
| `Advworks` | `RESTORING` |

> [!WARNING]
> Do not run `RESTORE DATABASE ... WITH RECOVERY` on Beta. The mirror database must remain in `RESTORING` while being prepared for mirroring.

## 7. Step 3 – Create mirroring endpoints

The following example uses Windows authentication and TCP port `5022`. Run the endpoint creation script on **both Alpha and Beta**, adjusting the endpoint name if it already exists.

### 7.1 Create endpoint on Alpha

```sql
USE master;
GO

CREATE ENDPOINT [Mirroring_Endpoint]
STATE = STARTED
AS TCP
(
    LISTENER_PORT = 5022,
    LISTENER_IP = ALL
)
FOR DATABASE_MIRRORING
(
    AUTHENTICATION = WINDOWS NEGOTIATE,
    ENCRYPTION = REQUIRED ALGORITHM AES,
    ROLE = ALL
);
GO
```

### 7.2 Create endpoint on Beta

```sql
USE master;
GO

CREATE ENDPOINT [Mirroring_Endpoint]
STATE = STARTED
AS TCP
(
    LISTENER_PORT = 5022,
    LISTENER_IP = ALL
)
FOR DATABASE_MIRRORING
(
    AUTHENTICATION = WINDOWS NEGOTIATE,
    ENCRYPTION = REQUIRED ALGORITHM AES,
    ROLE = ALL
);
GO
```

### 7.3 Grant endpoint CONNECT permission

On each server, grant `CONNECT` to the **other server's SQL Server Database Engine service account**.

Example only — replace the account with the actual remote service account:

```sql
GRANT CONNECT ON ENDPOINT::[Mirroring_Endpoint]
TO [CONTOSO\sqlsvc_beta];
```

On Beta, grant access to Alpha's service account:

```sql
GRANT CONNECT ON ENDPOINT::[Mirroring_Endpoint]
TO [CONTOSO\sqlsvc_alpha];
```

If the service accounts are not domain accounts, stop and design the appropriate authentication approach (for example, certificate-based endpoint authentication). Do not copy the Windows-authentication script unchanged into a workgroup or untrusted-domain environment.

### 7.4 Validate endpoint status

Run on both servers:

```sql
SELECT
    dme.name,
    dme.state_desc,
    dme.role_desc,
    te.port
FROM sys.database_mirroring_endpoints AS dme
INNER JOIN sys.tcp_endpoints AS te
    ON dme.endpoint_id = te.endpoint_id;
```

Expected: the mirroring endpoint is `STARTED`, and the configured port is `5022`.

## 8. Step 4 – Configure the mirroring session

The mirror must be prepared first, and then the principal points to the mirror endpoint.

### 8.1 Set Beta as the partner on the mirror database

Run on **Beta**:

```sql
ALTER DATABASE [Advworks]
SET PARTNER = 'TCP://Alpha:5022';
```

Use the fully qualified DNS name if required by your network and name-resolution configuration, for example `TCP://Alpha.contoso.com:5022`.

### 8.2 Set Alpha as the partner on the principal database

Run on **Alpha**:

```sql
ALTER DATABASE [Advworks]
SET PARTNER = 'TCP://Beta:5022';
```

### 8.3 Set high-safety synchronous mode

Run on **Alpha**:

```sql
ALTER DATABASE [Advworks]
SET PARTNER SAFETY FULL;
```

Allow the mirroring session to establish and synchronize.

> [!NOTE]
> The order of the `SET PARTNER` commands matters operationally: establish the mirror-side partner first, then configure the principal. Use the actual endpoint DNS names and ports.

## 9. Step 5 – Validate database mirroring

Run on Alpha:

```sql
SELECT
    DB_NAME(database_id) AS DatabaseName,
    mirroring_role_desc,
    mirroring_state_desc,
    mirroring_safety_level_desc,
    mirroring_partner_name,
    mirroring_witness_name
FROM sys.database_mirroring
WHERE database_id = DB_ID(N'Advworks');
```

Run on Beta as well and review the role and state.

Expected steady-state result:

| Server | Mirroring role | State | Database state |
|---|---|---|---|
| Alpha | PRINCIPAL | SYNCHRONIZED | ONLINE |
| Beta | MIRROR | SYNCHRONIZED | RESTORING |

Also check the SSMS dashboard:

1. Connect to Alpha.
2. Expand Databases.
3. Right-click `Advworks`.
4. Select Tasks → Mirror.
5. Review the mirroring status and partner information.

> [!IMPORTANT]
> Do not perform a planned failover until the mirroring state is `SYNCHRONIZED` and the session is operating in `FULL` safety mode.

## 10. Activity A – Planned manual failover (Alpha → Beta)

**Scenario:** Alpha is healthy, the mirroring session is synchronized, and the DBA is performing a controlled role switch.

### 10.1 Pre-failover checks

- Confirm Alpha is principal and Beta is mirror.
- Confirm state is `SYNCHRONIZED`.
- Confirm safety level is `FULL`.
- Confirm no endpoint, network or SQL Server errors.
- Notify the application team.
- Stop application writes and background jobs that modify `Advworks`.
- Confirm the application is ready to reconnect to Beta.

### 10.2 Execute planned failover

Run on the current principal, **Alpha**:

```sql
ALTER DATABASE [Advworks] SET PARTNER FAILOVER;
```

This is a planned, synchronized role switch. Do not use forced service for a planned failover.

### 10.3 Validate roles after failover

Run on both servers:

```sql
SELECT
    @@SERVERNAME AS ServerName,
    DB_NAME(database_id) AS DatabaseName,
    mirroring_role_desc,
    mirroring_state_desc,
    mirroring_safety_level_desc
FROM sys.database_mirroring
WHERE database_id = DB_ID(N'Advworks');
```

Expected:

| Server | Role after failover | Database state |
|---|---|---|
| Beta | PRINCIPAL | ONLINE |
| Alpha | MIRROR | RESTORING |

### 10.4 Application validation on Beta

1. Redirect the application connection to Beta, if the application does not use a suitable role-aware connection mechanism.
2. Start application services.
3. Validate login and database connectivity.
4. Execute approved read operations.
5. Execute an approved test write transaction.
6. Confirm the transaction commits and application functions work.
7. Record the failover time and application outage duration.

## 11. Activity B – Planned failback (Beta → Alpha)

**Scenario:** Beta is currently principal, Alpha is mirror, and the mirroring session is healthy and synchronized.

> [!IMPORTANT]
> In a healthy mirroring session, failback is another planned role switch. You do not need to take a new full backup, restore the database again, or rebuild mirroring simply to return the principal role to Alpha.

### 11.1 Pre-failback checks

- Confirm Beta is principal and Alpha is mirror.
- Confirm state is `SYNCHRONIZED`.
- Confirm safety level is `FULL`.
- Confirm both endpoints are started and connected.
- Notify application and infrastructure teams.
- Stop application writes and background jobs on Beta.
- Confirm the application is ready to reconnect to Alpha.

### 11.2 Execute planned failback

Run on the current principal, **Beta**:

```sql
ALTER DATABASE [Advworks] SET PARTNER FAILOVER;
```

### 11.3 Validate roles after failback

Run on both servers:

```sql
SELECT
    @@SERVERNAME AS ServerName,
    DB_NAME(database_id) AS DatabaseName,
    mirroring_role_desc,
    mirroring_state_desc,
    mirroring_safety_level_desc
FROM sys.database_mirroring
WHERE database_id = DB_ID(N'Advworks');
```

Expected:

| Server | Role after failback | Database state |
|---|---|---|
| Alpha | PRINCIPAL | ONLINE |
| Beta | MIRROR | RESTORING |

### 11.4 Application validation on Alpha

1. Redirect the application endpoint to Alpha if required.
2. Start application services.
3. Validate application login and connectivity.
4. Execute approved read and write tests.
5. Obtain application-owner confirmation.
6. Record failback completion time and outage duration.

## 12. Forced failover – Disaster scenario only

> [!CAUTION]
> Forced service can cause data loss. Use it only when the principal is unavailable, the mirror cannot establish a synchronized session with it, and the business has explicitly accepted the possible data loss. Do not use this command for a routine DR drill or planned failback.

If Alpha is unavailable and Beta is the mirror, the DBA may need to force service on Beta:

```sql
ALTER DATABASE [Advworks]
SET PARTNER FORCE_SERVICE_ALLOW_DATA_LOSS;
```

Before executing:

- Confirm the principal is genuinely unavailable and cannot be recovered promptly.
- Confirm the last known synchronization/restore state.
- Obtain business approval for potential data loss.
- Record the decision and expected RPO impact.
- Fence the old principal so it cannot accept writes if it unexpectedly returns.

When the former principal becomes available, do not simply bring its old database online for application use. Re-establish it as the mirror using the supported recovery/rejoin procedure. Depending on the state and log history, reinitialization from a new full backup and subsequent log backups may be required.

## 13. Post-activity validation checklist

- [ ] Correct principal and mirror roles after failover.
- [ ] Correct principal and mirror roles after failback.
- [ ] Mirroring state is `SYNCHRONIZED`.
- [ ] Safety level is `FULL`.
- [ ] Endpoint state is `STARTED` on both servers.
- [ ] No endpoint connectivity errors.
- [ ] Application connectivity validated on the active principal.
- [ ] Application read/write tests completed.
- [ ] SQL Agent jobs and server-level dependencies validated.
- [ ] Logins and user mappings validated.
- [ ] Backup jobs run successfully on the active principal.
- [ ] RTO/RPO observations recorded.
- [ ] Temporary test data cleaned up through the approved process.
- [ ] Application and change-owner sign-off obtained.

## 14. Useful troubleshooting queries

### 14.1 Check endpoint state

```sql
SELECT
    dme.name,
    dme.state_desc,
    dme.role_desc,
    te.port
FROM sys.database_mirroring_endpoints AS dme
INNER JOIN sys.tcp_endpoints AS te
    ON dme.endpoint_id = te.endpoint_id;
```

### 14.2 Check mirroring status

```sql
SELECT
    DB_NAME(database_id) AS DatabaseName,
    mirroring_role_desc,
    mirroring_state_desc,
    mirroring_safety_level_desc,
    mirroring_partner_name,
    mirroring_witness_name
FROM sys.database_mirroring
WHERE database_id = DB_ID(N'Advworks');
```

### 14.3 Check database state

```sql
SELECT
    name,
    state_desc,
    recovery_model_desc
FROM sys.databases
WHERE name = N'Advworks';
```

### 14.4 Review recent SQL Server errors

```sql
EXEC master.dbo.xp_readerrorlog
    0, 1, N'mirroring';
```

Review the SQL Server error log on both partners for endpoint authentication, connection, partner negotiation and state-transition errors.

### 14.5 Common issues

| Symptom | Possible cause | What to check |
|---|---|---|
| Partner connection fails | Firewall, DNS or wrong port | TCP `5022`, name resolution and endpoint URL |
| Endpoint not started | Endpoint configuration issue | `sys.database_mirroring_endpoints` |
| Login/authentication error | Remote service account lacks CONNECT | Endpoint permission and service account |
| Mirror will not join | Incorrect restore preparation or log chain | Full/log backup sequence; `NORECOVERY` |
| State remains SYNCHRONIZING | Initial data transfer or log backlog | Network, workload, disk and error logs |
| Planned failover rejected | Session not synchronized or not in FULL safety | Mirroring state and safety level |
| Old principal does not rejoin | Role transition/recovery or log-chain issue | Error log and supported rejoin/reinitialize procedure |

## 15. RTO/RPO and execution record

| Activity | Start time | End time | Duration | Result / evidence |
|---|---|---|---|---|
| Pre-checks | | | | |
| Full and log backup | | | | |
| Restore on Beta | | | | |
| Endpoint configuration | | | | |
| Mirroring synchronization | | | | |
| Planned failover Alpha → Beta | | | | |
| Application validation on Beta | | | | |
| Planned failback Beta → Alpha | | | | |
| Application validation on Alpha | | | | |
| Final mirroring validation | | | | |

Record the following metrics:

| Metric | Recorded value |
|---|---|
| Observed failover RTO | |
| Observed failover RPO | |
| Observed failback RTO | |
| Observed failback RPO | |
| Mirroring mode | High Safety / FULL |
| Witness configured | Yes / No |
| Final result | PASS / FAIL / PARTIAL |
| Exceptions | |

## 16. Operational limitations and recommendations

1. Database mirroring is a database-level technology, not an instance-level HA solution.
2. Mirroring does not synchronize logins, SQL Agent jobs, linked servers, credentials, certificates or application configuration.
3. A two-server synchronous configuration without a witness supports manual failover, not automatic failover.
4. Synchronous mirroring can add commit latency because transactions wait for the mirror to harden the log.
5. Forced service may lose data and must be treated as an emergency operation.
6. Validate backup strategy independently; mirroring is not a replacement for backups.
7. For new HA/DR deployments, assess Always On Availability Groups and other supported architectures.

## 17. Microsoft documentation

- [Database Mirroring (SQL Server)](https://learn.microsoft.com/en-us/sql/database-engine/database-mirroring/database-mirroring-sql-server)
- [Database Mirroring Operating Modes](https://learn.microsoft.com/en-us/sql/database-engine/database-mirroring/database-mirroring-operating-modes)
- [Set Up a Database Mirroring Session Using Windows Authentication](https://learn.microsoft.com/en-us/sql/database-engine/database-mirroring/database-mirroring-establish-session-windows-authentication)
- [Manually Fail Over a Database Mirroring Session](https://learn.microsoft.com/en-us/sql/database-engine/database-mirroring/manually-fail-over-a-database-mirroring-session-transact-sql)
- [Force Service in a Database Mirroring Session (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-database-mirroring)

---

**End of SOP**

**Document owner:** Database Administration  
**Environment:** Alpha / Beta  
**Database:** Advworks  
**Review before execution:** Confirm SQL Server version, edition, service accounts, endpoint port, firewall rules, backup locations and approved change window.
