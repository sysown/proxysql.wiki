### list available schemas
```mysql
Admin> SHOW DATABASES;
+-----+---------+-------------------------------+
| seq | name    | file                          |
+-----+---------+-------------------------------+
| 0   | main    |                               |
| 2   | disk    | /var/lib/proxysql/proxysql.db |
| 3   | stats   |                               |
| 4   | monitor |                               |
+-----+---------+-------------------------------+
4 rows in set (0.00 sec)
```
#### list available tables in main
```mysql
Admin> SHOW TABLES FROM main;
+--------------------------------------+
| tables                               |
+--------------------------------------+
| mysql_servers                        |
| runtime_mysql_servers                |
| mysql_users                          |
| runtime_mysql_users                  |
| runtime_mysql_replication_hostgroups |
| mysql_replication_hostgroups         |
| mysql_query_rules                    |
| runtime_mysql_query_rules            |
| global_variables                     |
| runtime_global_variables             |
| mysql_collations                     |
| scheduler                            |
| runtime_scheduler                    |
+--------------------------------------+
13 rows in set (0.00 sec)
```
#### list available tables in disk
```mysql
Admin> SHOW TABLES FROM disk;
+-----------------------------------+
| tables                            |
+-----------------------------------+
| mysql_servers_v110                |
| mysql_users                       |
| global_variables                  |
| mysql_collations                  |
| debug_levels                      |
| mysql_query_rules_v110            |
| mysql_query_rules_v120a           |
| scheduler_v122a                   |
| scheduler_v122b                   |
| mysql_servers_v120                |
| mysql_replication_hostgroups_v100 |
| mysql_query_rules_v120g           |
| scheduler_v120                    |
| mysql_servers                     |
| mysql_replication_hostgroups      |
| mysql_query_rules                 |
| scheduler                         |
+-----------------------------------+
17 rows in set (0.00 sec)
```
Note: the above output may vary depending which version you are using and from which version you have upgraded.
#### list available tables in stats
```mysql
Admin> SHOW TABLES FROM stats;
+--------------------------------+
| tables                         |
+--------------------------------+
| stats_mysql_query_rules        |
| stats_mysql_commands_counters  |
| stats_mysql_processlist        |
| stats_mysql_connection_pool    |
| stats_mysql_query_digest       |
| stats_mysql_query_digest_reset |
| stats_mysql_global             |
+--------------------------------+
7 rows in set (0.00 sec)
```
#### list available tables in monitor
```mysql
Admin> SHOW TABLES FROM monitor;
+----------------------------------+
| tables                           |
+----------------------------------+
| mysql_server_connect             |
| mysql_server_connect_log         |
| mysql_server_ping                |
| mysql_server_ping_log            |
| mysql_server_read_only_log       |
| mysql_server_replication_lag_log |
+----------------------------------+
6 rows in set (0.00 sec)
```
