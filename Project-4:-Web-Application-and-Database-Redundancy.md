ON U servers:

Edit net adapters to SEC440 LAN

Change hostname and edit the netplan according to networking spreadsheet.

```
sudo apt-get update
sudo apt-get install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mysql_secure_installation

Enter current password for root (enter for none):
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password:
Re-enter new password:
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y
```

Go on to configure Galera Cluster on u1:

`sudo vi /etc/mysql/conf.d/galera.cnf`

```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.X,10.0.5.Y,10.0.5.Z"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.X"
wsrep_node_name="mariadb01"
```
ON u2 and u3 do the same but change the wsrep_node_address and wsrep_node_name to the name and addresses of u2,u2.

On all U servers:

```
sudo systemctl stop mariadb
sudo systemctl status mariadb
```

U1:

```
sudo galera_new_cluster
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

U2 + 3:

```
systemctl start mariadb
sudo systemctl status mariadb
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

On u1 create a database and table. GO to other servers and make sure values are replicated:

```
mysql -u root -p
CREATE DATABASE classdb;
SHOW DATABASES;
USE classdb;
CREATE TABLE teachers (id int, name varchar(30), lastname varchar (30));
SHOW TABLES;
INSERT INTO teachers Values (1, "billy", "bob"); -- Repeat
SELECT * FROM teachers;
```

Setting up HA:

Create a proxy checker and haproxyroot account.  
[Guide 1](https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-mysql-load-balancing-3)


Test balancing with on HA1+2:
Should get different servers

```
mysql -h 0.0.0.0 -u haproxy_check -p -e  "show variables like 'hostname'"

```

Creating a simple PHP app:

Step 1: Prep web servers with PHP with MySQL support
sudo yum install php php-mysql
Enter "Y" to install.
Restart Apache:
sudo systemctl restart httpd.service
Test PHP processing on Apache
Create a new PHP file under the /var/www/html directory:
sudo vim /var/www/html/info.php
When the file opens, type in the following code:
<?php
phpinfo();
?>
Save and close the file:
:wq!
To verify it worked, type this URL in your browser:
http://your server's IP address/info.php



Step 2: Create a MySQL/Maria DB
Log into your MySQL Server (u servers):
#> mysql -u root -p
Showing existing databases.  Use a SHOW DATABASES
Links to an external site.
 statement:
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)

Creating a new database.  Use a CREATE DATABASE
Links to an external site.
 statement:
mysql> CREATE DATABASE pets;
Query OK, 1 row affected (0.01 sec)
Check if the database has been created:
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| pets               |
| sys                |
+--------------------+
5 rows in set (0.00 sec)

Creating a table inside a database.  First, pick the database in which you want to create the table with a USE
Links to an external site.
 statement:
mysql> USE pets
Database changed

The USE
Links to an external site.
 statement tells MySQL to use pets as the default database for subsequent statements. Next, create a table with a CREATE TABLE
Links to an external site.
 statement:
CREATE TABLE cats
(
  id              INT unsigned NOT NULL AUTO_INCREMENT, # Unique ID for the record
  name            VARCHAR(150) NOT NULL,                # Name of the cat
  owner           VARCHAR(150) NOT NULL,                # Owner of the cat
  birth           DATE NOT NULL,                        # Birthday of the cat
  PRIMARY KEY     (id)                                  # Make the id the primary key
);
Data types you can use in each column are explained in Data Types
Links to an external site.
. Using Primary Keys
Links to an external site.
 explains the concept of a primary key. What follows a # on each line is a comment, which is ignored by the mysql client; see Comment Syntax
Links to an external site.
 for other comment styles.
Check if the table has been created with a SHOW TABLES
Links to an external site.
 statement:
mysql> SHOW TABLES;
+----------------+
| Tables_in_pets |
+----------------+
| cats           |
+----------------+
1 row in set (0.00 sec)

DESCRIBE
Links to an external site.
 shows information on all columns of a table:
mysql> DESCRIBE cats;
+-------+------------------+------+-----+---------+----------------+
| Field | Type             | Null | Key | Default | Extra          |
+-------+------------------+------+-----+---------+----------------+
| id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name  | varchar(150)     | NO   |     | NULL    |                |
| owner | varchar(150)     | NO   |     | NULL    |                |
| birth | date             | NO   |     | NULL    |                |
+-------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)

Adding records into a table.  Use, for example, an INSERT...VALUES
Links to an external site.
 statement:
INSERT INTO cats ( name, owner, birth) VALUES
  ( 'Siggy', 'Harold', '2018-01-05' ),
  ( 'Freya', 'Gutenberg', '2017-11-10' ),
  ( 'Patches', 'Charlie', '2015-05-15' );

See Literal Values
Links to an external site.
 for how to write string, date, and other kinds of literals in MySQL.
Retrieving records from a table.  Use a SELECT
Links to an external site.
 statement, and “*” to match all columns:
mysql> SELECT * FROM cats;
+----+---------+--------+------------+
| id | name    | owner  | birth      |
+----+---------+--------+------------+
|  1 | Siggy   | Harold | 2018-01-05 |
|  2 | Freya  | Greta  | 2017-11-10 |
|  3 | Patches | Charlie  | 2015-05-15 |
+----+---------+--------+------------+
3 rows in set (0.00 sec)

To select specific columns and rows by a certain condition using the WHERE clause:
mysql> SELECT name FROM cats WHERE owner = 'Charlie';
+--------+
| name   |
+--------+
| Patches|
+--------+
1 row in set (0.00 sec)
Step 3: PHP and MySQL Integration
create a new MySQL user that Apache/PHP will use to access the DB. (Easy look up)
Then, replace user and password with your value -:and change localhost to the IP of your Apache server  
GRANT ALL PRIVILEGES ON pets.* To 'user'@'localhost' IDENTIFIED BY 'password';


   7. Exit MySQL - and then from your Apache server, try a remote mysql login to your mysql server (or cluster)  as your new user (mysql -u user -p -h ip_of_db_server) to verify the account works and can access the pets database
 I. Challenge 1 - Cat birthday lookup form and script
For this challenge, on your Web server, you will create an html form to look up a cat's birthday from the 'pets' database.  To do this, you can create two files in your /var/www/html directory:
birthday.html: this file has the form that users can browse to and enter a cat's name
birthday.php: the php script that the birthday.html form calls and performs a query in the mysql database
Sample birthday.html
<html>
<body>
<form action="birthday.php" method="post">
Look up you cat's birthday! </br>
Cats Name: <input type="text" name="name"></br>
<input type="Submit">
</form>
</body>
</html>
 
Sample birthday.php (Remember: // are comments and not needed)
<?php
//Set the vars used for your DB connection, using new acct creds
//Also, bet you can't guess what my new Mariadb account & password are? :)
  $username="cyber";
  $password="dog";
  $database="pets";
//Acquire the Cat's name from your html POST
  $name=$_POST['name'];
//Establish MySQL connection called $mysqli
  $mysqli=new mysqli('localhost',$username,$password,$database);

//Define your query - pay close attention to ' and "!
  $query="SELECT * from cats where name='".$name."'";
//Run query - result is reurned as a resource id
//If query has error, _LINE_ will print the error from mysql
  $result=$mysqli->query($query) or die($mysqli->error.__LINE__);

//Resource id results must be iterpreted
//This while loop will run thru the results row by row & echo name & birth fields
if ($result->num_rows > 0) {
  while($row=$result->fetch_assoc()) {
  echo $row['name']."'s birthday is ".$row['birth']."</br>";
  }
  }
  else {
  echo 'NO RESULTS';
  }
?>
 
