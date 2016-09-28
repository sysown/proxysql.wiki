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

## add a new server

In order to add a new user, it must be defined inserting a new row in `mysql_servers` table.  
Note that the table has several column with defaults.

The following adds a new backend with all default configuration:
```mysql
Admin> SELECT * FROM mysql_servers;
Empty set (0.00 sec)

Admin> INSERT INTO mysql_servers (hostname) VALUES ('172.16.0.1');
Query OK, 1 row affected (0.00 sec)

Admin> SELECT * FROM mysql_servers\G
*************************** 1. row ***************************
       hostgroup_id: 0
           hostname: 172.16.0.1
               port: 3306
             status: ONLINE
             weight: 1
        compression: 0
    max_connections: 1000
max_replication_lag: 0
            use_ssl: 0
     max_latency_ms: 0
            comment:
1 row in set (0.00 sec)
```

#### add new servers in a specific hostgroup
```mysql
Admin> SELECT hostgroup_id,hostname FROM mysql_servers;
+--------------+------------+
| hostgroup_id | hostname   |
+--------------+------------+
| 0            | 172.16.0.1 |
+--------------+------------+
1 row in set (0.00 sec)

Admin> INSERT INTO mysql_servers (hostgroup_id, hostname) VALUES (1, '172.16.0.2'), (1,'172.16.0.3');
Query OK, 2 rows affected (0.00 sec)

Admin> SELECT hostgroup_id,hostname FROM mysql_servers;
+--------------+------------+
| hostgroup_id | hostname   |
+--------------+------------+
| 0            | 172.16.0.1 |
| 1            | 172.16.0.2 |
| 1            | 172.16.0.3 |
+--------------+------------+
3 rows in set (0.00 sec)
```