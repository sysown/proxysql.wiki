**1. How to configure connection pooling in ProxySQL ?**

Variable has been documented here : [mysql-free_connections_pct](https://github.com/sysown/proxysql/wiki/Global-variables#mysql-free_connections_pct)

Like any other database technology , ProxySQL also maintains a pool of connections.

A connection pool is a cache of database connections maintained so that the connections can be reused when future requests to the database are required.

As we can see that each host has max_connection set to 1000.
So ProxySQL can open total 1000 backend connection for that specific host.
```
mysql> select hostgroup_id,hostname,port,status,weight,max_connections from mysql_servers;
+--------------+------------+------+--------+--------+-----------------+
| hostgroup_id | hostname   | port | status | weight | max_connections |
+--------------+------------+------+--------+--------+-----------------+
| 0            | 172.17.0.1 | 3306 | ONLINE | 100    | 1000            |
+--------------+------------+------+--------+--------+-----------------+
3 rows in set (0.00 sec)
```
Below variable controls the percentage of open idle connections in pool from the total maximal number of connections for a specific server in a hostgroup.
```
mysql> select * from global_variables where variable_name like 'mysql-free_connections_pct';
+----------------------------+----------------+
| variable_name              | variable_value |
+----------------------------+----------------+
| mysql-free_connections_pct | 20             |
+----------------------------+----------------+
1 row in set (0.01 sec)
```
This is the workflow for connection pool :

1. A session needs a connection to server , It check into the connection pool.
2. If there is a connection in the connection pool for that backend, that connection is used, otherwise a new connection is created.
3. When a session frees a connection this is sent back to the Hostgroup Manager. If the Hostgroup Manager determines that the connection is safe to share and the connection pool isn't full, it will place it in the connection pool.
4. If the connection is not safe to share (there are session variables, or temporary tables, etc) the Hostgroup Manager destroys that connection.
5. For each backend server, the hostgroup manager will keep in the connection pool up to mysql-free_connections_pct * mysql_servers.max_connections / 100 connections . Connections are kept open with periodic pings.

So with above given example :
Number of idle connection in pool = (20 * 1000) / 100 = 200 Idle connection.


