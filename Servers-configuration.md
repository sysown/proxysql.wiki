# Servers Configuration

Users are configured in tables `mysql_servers` and (optionally) `mysql_replication_hostgroups`.

**Note**: Before proceeding reading the following section, please make sure you understand the [multi-layer configuration system](Multi-layer-configuration-system) used by ProxySQL.  
Specifically:
* changes in `mysql_servers` and `mysql_replication_hostgroups` tables **do not take effect** without running `LOAD MYSQL SERVERS TO RUNTIME`
* changes in `mysql_servers` and `mysql_replication_hostgroups` tables **are lost** after a restart/crash if not saved to disk running `SAVE MYSQL SERVERS TO DISK`

All changes in `mysql_servers` and `mysql_replication_hostgroups` tables **do not take effect** immediately, neither are persistent.  
Changes to `mysql_servers` and `mysql_replication_hostgroups` are to be considered as editing a config file without saving it or reloading the service.

## copy mysql servers from memory to runtime
loads MySQL servers and replication hostgroups from the in-memory database to the runtime data structures
```mysql
Admin> LOAD MYSQL SERVERS TO RUNTIME;
```
Other alias accepted:
* `LOAD MYSQL SERVERS TO RUN`
* `LOAD MYSQL SERVERS FROM MEM`
* `LOAD MYSQL SERVERS FROM MEMORY`

## copy mysql servers from memory to disk
persists the MySQL servers and replication hostgroups from the in-memory database to the on-disk database
```mysql
Admin> SAVE MYSQL SERVERS TO DISK;
```
Other alias accepted:
* `SAVE MYSQL SERVERS FROM MEM`
* `SAVE MYSQL SERVERS FROM MEMORY`

## copy mysql servers from runtime to memory
persists the MySQL servers and replication hostgroups from the runtime data structures to the in-memory database
```mysql
Admin> SAVE MYSQL USERS TO MEMORY;
```
Other alias accepted:
* `SAVE MYSQL SERVERS TO MEM`
* `SAVE MYSQL SERVERS FROM RUN`
* `SAVE MYSQL SERVERS FROM RUNTIME`

## copy mysql servers from disk to memory
loads MySQL servers and replication hostgroups from the on-disk database to the in-memory database
```mysql
Admin> LOAD MYSQL SERVERS TO MEMORY;
```
Other alias accepted:
* `LOAD MYSQL SERVERS TO MEM`
* `LOAD MYSQL SERVERS FROM DISK`
