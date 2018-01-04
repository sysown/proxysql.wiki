**1. How to configure connection pooling in ProxySQL ?**

Variable has been documented here : [mysql-free_connections_pct](https://github.com/sysown/proxysql/wiki/Global-variables#mysql-free_connections_pct)

More information with example : [Connection pooling ](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-1--connection-pooling-in-proxysql)

**2. How ProxySQL handle  `USE dbname` Command ?**

Some user has raised issue asking , why `USE database` will always succeed in ProxySQL when database doesn't exist.
Issue reported in GitHub : https://github.com/sysown/proxysql/issues/876

This document will explain , How ProxySQL deal with default schema and -D [dbname] : [USE databasename](https://github.com/sysown/proxysql/wiki/Detail-Answer's-On-FAQ#question-2--use-dbname)
