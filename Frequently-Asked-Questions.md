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


**4. How ProxySQL handle database failover?**

Important point to note that ProxySQL is an agent and it doesn't handle any kind of failover by its own.
But it is developed to handle DB failovers initiated by external tools. 

Below documents will explain how ProxySQL deal with failover to achieve high availability.

ProxySQL + MHA [ ProxySQL and MHA integration](https://www.percona.com/blog/2016/09/13/proxysql-and-mha-integration/)

ProxySQL + mysqlrpladmin [ProxySQL and mysqlrpladmin](https://planet.mysql.com/entry/?id=5992282)

How to configure MHA [Setup MHA](https://www.percona.com/blog/2016/09/02/mha-quickstart-guide/)

**5. How do we avoid the problem of ProxySQL being a single point of failure ?**

ProxySQL itself doesn't have a built-in HA solution, but it is very easy to architecture its deployment in order to avoid SPOF.
Few months back Percona published some articles where it is highlighted how to avoid single points of failure.

https://www.percona.com/blog/2017/01/19/setup-proxysql-for-high-availability-not-single-point-failure/

https://www.percona.com/blog/2016/09/16/consul-proxysql-mysql-ha/

Few more example to implement MySQL HA (high-availability) solution : [here](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-5--proxysql-ha)

**6. What is Mirroring in ProxySQL and when to use it ?**

ProxySQL’s mirror feature allows us to send real application traffic to a completely separate server without touching the application.

For more information: [In detail](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-6--mirroring-in-proxysql)