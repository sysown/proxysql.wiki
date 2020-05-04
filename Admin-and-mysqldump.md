####  Please note: the project WIKI documentation has been moved to the [ProxySQL website](https://proxysql.com/documentation/)

***

It is possible to dump all (or some) the tables of ProxySQL's Admin using `mysqldump`.

Some specific options need to be used with `mysqldump` , specifically `--no-tablespaces` , `--skip-triggers` and `--skip-add-locks,`.

For example, to dump `mysql_servers` table:
```
mysqldump -u admin -padmin -h 127.0.0.1 -P6032 --no-tablespaces --skip-triggers -t main mysql_servers --skip-column-statistics > /tmp/dump_servers.sql
```

### mysqldump version 8.0

If `mysqldump` version 8.0 is used:
* `mysqldump` needs also option `--skip-column-statistics`
* it only works from proxysql version 2.0.8