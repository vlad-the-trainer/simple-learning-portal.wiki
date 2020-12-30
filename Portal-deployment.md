0. Update existed soft:

```
# dnf -y update
```

1. Disable the built-in PostgreSQL module:

```
# dnf -qy module disable postgresql
```

2. Enable the official PostgreSQL Yum Repo:

```
# dnf install https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```

3. Install the PostgreSQL 12 server and client packages:

```
# dnf install postgresql12 postgresql12-server
```

4. Initialize the PostgreSQL database, then start the PostgreSQL-12 service and enable it to automatically start at system boot. Then check if the service is up and running, and is enabled as shown.

```
# /usr/pgsql-12/bin/postgresql-12-setup initdb  
# systemctl start postgresql-12 
# systemctl enable postgresql-12 
# systemctl status postgresql-12 
# systemctl is-enabled postgresql-12
```

5. Secure the Postgres user account and the database administrative user account.

```
# passwd postgres
```

6. Create a secure and strong password for PostgreSQL administrative database user/role (replace YOUR_PASSWORD with actual password):

```
# su - postgres
$ psql -c "ALTER USER postgres WITH PASSWORD 'YOUR_PASSWORD';"
$ exit
```

7. Configure how the Postgres server will authenticate clients such as pgAdmin. Set md5 as an authentication method.

```
# vi /var/lib/pgsql/12/data/pg_hba.conf 
# grep md5 /var/lib/pgsql/12/data/pg_hba.conf 
...
host    all             all             127.0.0.1/32            md5 
host    all             all             ::1/128                 md5
```

8. Restart postgres:

```
#  systemctl restart postgresql-12
```

9. Enable the EPEL and PowerTools repositories which contain some of the dependencies:

```
# dnf install epel-release
# dnf install dnf-plugins-core
# vi /etc/yum.repos.d/CentOS-Linux-PowerTools.repo 
# grep enabled /etc/yum.repos.d/CentOS-Linux-PowerTools.repo 
enabled=1
# dnf --enablerepo=powertools install pgadmin4
```

10. Start and enable apache:

```
# systemctl start httpd 
# systemctl enable httpd 
# systemctl status httpd
```

11. Create a configuration file for pgAdmin4 under the httpd configuration structure:

```
cp /etc/httpd/conf.d/pgadmin4.conf.sample /etc/httpd/conf.d/pgadmin4.conf
```

12. Ensure that the httpd configuration syntax is ok, and restart the service:

```
# httpd -t 
[Wed Dec 09 15:22:42.821392 2020] [so:warn] [pid 54117:tid 140144287971648] AH01574: module wsgi_module is already loaded, skipping 
Syntax OK
# systemctl restart httpd
```

13. Create a directory for pgAdmin logs and libraries by running the following commands:

```
# mkdir -p /var/lib/pgadmin4/ 
# mkdir -p /var/log/pgadmin4/
```

14. Declare the location/path of the log file, SQLite database, session database and storage in the Python configuration file for pgAdmin in the file:

```
# vi /usr/lib/python3.6/site-packages/pgadmin4-web/config_distro.py
# tail -n4 /usr/lib/python3.6/site-packages/pgadmin4-web/config_distro.py 
LOG_FILE = '/var/log/pgadmin4/pgadmin4.log' 
SQLITE_PATH = '/var/lib/pgadmin4/pgadmin4.db' 
SESSION_DB_PATH = '/var/lib/pgadmin4/sessions' 
STORAGE_DIR = '/var/lib/pgadmin4/storage'
```

15. Create a user account used to authenticate in the web interface and also create the configuration database:

```
# python3 /usr/lib/python3.6/site-packages/pgadmin4-web/setup.py 
NOTE: Configuring authentication for SERVER mode. 
Enter the email address and password to use for the initial pgAdmin user account: 
Email address:  
Password: 
Retype password: 
pgAdmin 4 - Application Initialisation 
======================================
```

16. Set the required ownership of the pgAdmin directories created recently.

```
# chown -R apache:apache /var/lib/pgadmin4 
# chown -R apache:apache /var/log/pgadmin4
```

17. If SELinux is enabled, also set the correct SELinux context of the pgAdmin log directories. And allow HTTPD scripts and modules (pgAdmin in this case)to connect to the network.

```
# chcon -t httpd_sys_rw_content_t /var/log/pgadmin4 -R 
# chcon -t httpd_sys_rw_content_t /var/lib/pgadmin4 -R 
# setsebool -P httpd_can_network_connect 1
```

18. Restart httpd to apply changes

```
systemctl restart httpd
```

19. If firewalld service is enabled, open port 80 and 443 in the firewall to allow traffic to the HTTPD web server:

```
# firewall-cmd --permanent --zone public --add-port 80/tcp
# firewall-cmd --permanent --zone public --add-port 443/tcp
# firewall-cmd --reload
```

20. Open pgAdmin via http://IP/pgadmin4/ an type credentials specified on step #15;

21. Click add new server;

22. Specify "Name", fill "Comments" section and switch to "Connection" tab;

23. Specify server's IP, username equal to postgres and password that has been set to this user on the step #5;

23. Click "Save" button;

24. Go back to the command line and open psql utility under postgres, or use pgadmin panel for the followed steps:

```
# su - postgres
Last login: Wed Dec 30 14:42:12 +08 2020 on pts/0
[postgres@learn ~]$ psql
psql (12.5)
Type "help" for help.

postgres=#
```

25. Create DB:

```
postgres=# CREATE DATABASE learn;
CREATE DATABASE
postgres=# \c learn
You are now connected to database "learn" as user "postgres".
learn=#
```

26. Create DB structure:



[FIX schedule_activity_id and add link column to activities]  Create DB :

ALTER TABLE public.activities
    ADD COLUMN link text;

```


tls=# create table engineers (engineer_id SERIAL PRIMARY KEY, name VARCHAR(100) NOT NULL, email VARCHAR(100) NULL);                                             CREATE TABLE

tls=# create table scheduled_activities (schedule_activity_id SERIAL PRIMARY KEY, activity_id integer NOT NULL, engineer_id integer NOT NULL, eta timestamp, done BOOLEAN DEFAULT FALSE, completion_date timestamp); 
CREATE TABLE

tls=# create table activities (activity_id SERIAL PRIMARY KEY, activity_name VARCHAR(100) NOT NULL, description VARCHAR(100)); 
CREATE TABLE

tls=# ALTER TABLE scheduled_activities add constraint fk_scheduled_activities_to_activities FOREIGN KEY (activity_id) REFERENCES activities (activity_id); 
ALTER TABLE

tls=# ALTER TABLE scheduled_activities add constraint fk_scheduled_activities_to_engineers FOREIGN KEY (engineer_id) REFERENCES engineers (engineer_id); 
ALTER TABLE

tls=# CREATE SEQUENCE engineer_id_sequence start 1 increment 1; 
CREATE SEQUENCE

tls=# insert into engineers values (nextval('engineer_id_sequence'), 'Vasisualij Lokhankin', 'vasis@datacom.com.au'); 
INSERT 0 1 
tls=# insert into engineers values (nextval('engineer_id_sequence'), 'Muhammad Prepodobnyj', 'muhammad@datacom.com.au'); 
INSERT 0 1


tls=# CREATE SEQUENCE activity_id_sequence start 1 increment 1; 
CREATE SEQUENCE 
tls=# insert into activities values (nextval('activity_id_sequence'), 'initial APS training', 'Covers APS technology basics'); 
INSERT 0 1 
tls=# insert into activities values (nextval('activity_id_sequence'), 'advanced APS training', 'Provide additional info about APS technology'); 
INSERT 0 1 
tls=# insert into activities values (nextval('activity_id_sequence'), 'python API training', 'Demonstrate how to use python to automate CBC tasks'); 
INSERT 0 1

tls=# CREATE SEQUENCE scheduled_activity_id_sequence start 1 increment 1; 
CREATE SEQUENCE
tls=# insert into scheduled_activities values (nextval('scheduled_activity_id_sequence'), 1, 1, '2020-11-28 23:59:59', 'true', '2020-11-26 00:00:00'); 
tls=# insert into scheduled_activities values (nextval('scheduled_activity_id_sequence'), 2, 1, '2020-12-03 23:59:59', 'true', '2020-12-01 00:00:00'); 
tls=# insert into scheduled_activities values (nextval('scheduled_activity_id_sequence'), 3, 1, '2020-12-10 23:59:59'); 
tls=# insert into scheduled_activities values (nextval('scheduled_activity_id_sequence'), 1, 2, '2020-11-28 23:59:59', 'true', '2020-12-01 00:00:00'); 
tls=# insert into scheduled_activities values (nextval('scheduled_activity_id_sequence'), 2, 2, '2020-12-03 23:59:59'); 
tls=# insert into scheduled_activities values (nextval('scheduled_activity_id_sequence'), 3, 2, '2020-12-10 23:59:59'); 
```

Install php packages:
```
# yum install php php-cli php-json php-gd php-mbstring php-pdo
systemctl restart httpd
```

Change mpm module settings:
```
# vi /etc/httpd/conf.modules.d/00-mpm.conf 
[root@tls-dashboard-test-2 html]# tail -n2 /etc/httpd/conf.modules.d/00-mpm.conf 
#LoadModule mpm_event_module modules/mod_mpm_event.so 
LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
# apachectl configtest
# systemctl restart httpd
```
  
Install PHP PostgreSQL interface:
```
yum install php-pgsql
```