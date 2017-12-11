Welcome to the ProxySQL wiki!

### Table of contents
[1. Installation](#installation)  
[2. Service Management](#service-management)  
[3. Multi-layer configuration system](Multi-layer-configuration-system)  
[4. Servers configuration](Servers-configuration)  
[5. Tables in Admin interface](./Tables-in-Admin-interface)  
[6. Tables in main database (config)](Tables-in-main-database-(config))  
&nbsp;&nbsp;[Runtime tables](Tables-in-main-database-(config)#runtime-tables)  
[7. Tables in disk database (disk)](Tables-in-disk-database-(disk))  
[8. Users configuration](Users-configuration)  
[9. Passwords management](Passwords-management)  
[10. Scheduler](Scheduler)  
[11. SSL configuration](SSL-configuration)  

[FAQ](faq)

### Installation
Available from https://github.com/sysown/proxysql/releases.  
Just download and use the package manager to install it.  
Ex:
```bash
wget https://github.com/sysown/proxysql/releases/download/v1.4.1/proxysql_1.4.1-ubuntu16_amd64.deb
dpkg -i proxysql_1.4.1-ubuntu16_amd64.deb
```

### Service management
Once the software is installed, you can use `service` to start or stop it.  
#### Start:
```bash
service proxysql start
```
#### Stop:
```bash
service proxysql stop
```

### Upgrades
Install the new package and restart.  
Ex:
```bash
wget https://github.com/sysown/proxysql/releases/download/v1.4.1/proxysql_1.4.1-ubuntu16_amd64.deb
dpkg -i proxysql_1.4.1-ubuntu16_amd64.deb
service proxysql restart
```

### Check version
```bash
$ proxysql --version
```
```bash
ProxySQL version 1.2.3, codename Truls
```
A debug version has `_DEBUG` in its version string.
It is slower than non-debug version, but easier to debug in case of failures.
```bash
$ proxysql --version
```
```bash
Main init phase0 completed in 0.000146 secs.
ProxySQL version 1.2.3_DEBUG, codename Truls
```


### Admin Interface
#### login as `admin`
Use a mysql client and connect using standard credentials and endpoint. Ex:
```bash
vagrant@ubuntu-14:~$ mysql -u admin -padmin -h 127.0.0.1 -P6032 --prompt='Admin> '
```
Output:
```
Warning: Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.5.30 (ProxySQL Admin Module)

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

Admin>
```

#### list available schemas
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