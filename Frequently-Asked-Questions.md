**1. How to configure connection pooling in ProxySQL ?**

Variable has been documented here : [mysql-free_connections_pct](https://github.com/sysown/proxysql/wiki/Global-variables#mysql-free_connections_pct)

More information with example : [Connection pooling ](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-1--connection-pooling-in-proxysql)

**2. How ProxySQL handle  `USE dbname` Command ?**

Some user has raised question asking, why `USE database` will always succeed in ProxySQL even when database doesn't exist.

This document will explain , How ProxySQL deal with default schema and -D [dbname] : [USE databasename](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-2--use-dbname)

**3. Monitor module responsibilities more in details**

The core of ProxySQL also observes success/failure of backend servers , but it has some limitation (More details later on)

But the Monitor module extends the functionality of the core of ProxySQL.

How to configure monitoring in ProxySQL: [Configure Monitoring](https://github.com/sysown/proxysql/wiki/ProxySQL-Configuration#configure-monitoring)

And responsibilities has been documented: [here](https://github.com/sysown/proxysql/wiki/ProxySQL-Configuration#configure-monitoring)

More in detail : [click here ](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-3--monitoring-in-proxysql)