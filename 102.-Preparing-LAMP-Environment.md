## Executive Summary

In this tutorial, we cover the steps to set up a LAMP (Linux + Apache + MySQL + PHP) development environment on Amazon EC2, with Ubuntu 18.04 as the selected Linux distribution.

## (1) Launch an EC2 instance with Ubuntu 18.04

* If you do not have a key pair yet, you will need to create a key pair first. Make sure that you download the private key when you create the key pair. Save the private key to a directory that you remember. You will need it throughout this tutorial. (Documentation: [Create Key Pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html))

* Launch an EC2 instance with the "Ubuntu Server 18.04 LTS (HVM), SSD Volume Type" AMI and t2.micro as the instance type. You can use the default settings in subsequent steps. You can optionally add a Name tag to the EC2 instance (give the EC2 instance a name) in Step 5. In the "Select an existing key pair or create a new key pair" step, chose an existing key pair and use the key pair you created at the beginning of this tutorial. (Documentation: [Launch EC2 Instance](https://docs.aws.amazon.com/quickstarts/latest/vmlaunch/step-1-launch-instance.html))

## (2) SSH into the EC2 instance

* In the EC2 Console, obtain the public IP address of your newly launched EC2 instance. If you are using a Mac, or any Linux distribution, you can open a terminal and SSH into the EC2 instance using the following command. You will need to use the correct path for your private key (*.pem) in the command. More details can be found in this AWS documentation [Connecting to Your Linux Instance Using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html).

~~~~
ssh -i keypair.pem ubuntu@<public ip address>
~~~~

* If you are using Windows, you will need to download an install an SSH client. The steps are described in this AWS documentation [Connecting to Your Linux Instance from Windows Using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html).

* The above-mentioned AWS documentations also describe how to copy files between your local computer and your EC2 instance.

* When you establish an SSH connection between your local computer and your EC2 instance, the connection can be dropped due to inactivity for a certain period of time. To avoid this behaviour, you can setup a keep-alive configuration in the SSH client. 

* If you are using PuTTY on Windows, in your session properties, go to **Connection** and under **Sending of null packets to keep session active**, set **Seconds between keepalives (0 to turn off)** to something like **300** (5 minutes). 

* If you are using a Mac, or any Linux distribution, you can achieve this by adding the following lines to the beginning of your ~/.ssh/config (create this file if it does not exist).

~~~~
ServerAliveInterval 300
~~~~

## (3) Setup Apache, MySQL and PHP

Once we SSH into the EC2 instance running Ubuntu 18.04, we install and configure Apache, MySQL and PHP. First of all, let's update the software repository.

~~~~
sudo apt update
~~~~

Then we install the Apache web server.

~~~~
sudo apt install apache2
~~~~

In the EC2 console, identify the security group used by the EC2 instance. Make sure that it has an inbound rule allowing inbound connections to port 80 from 0.0.0.0/0 (everywhere around the world). After that, open a browser and view the default Apache page at http://public-ip-address.

Now we install PHP on the EC2 instance:

~~~~
sudo apt install php
~~~~

Create a file test.php under /var/www/html with the following content. Then test the test page via http://public-ip-address/test.php. 

~~~~
<?php
    phpinfo();
?>
~~~~

You will certainly need a text editor to edit a text file. If you are not familiar with text editing on Linux, we recommend that you get started with nano. For example:

~~~~
cd /var/www/html
sudo nano test.php
~~~~

Use CTRL+o to save the content. Use CTRL+x to quit the editor. If you need to perform search among the text, use CTRL+w.

Now we install and configure MySQL server. When you run the second command, you are going to configure a password for user "root" in MySQL. Make sure that you remember this password.

~~~~
sudo apt install mysql-server
sudo mysql_secure_installation
~~~~

Now you can connect to MySQL using user "root" using the auth_socket plugin, as below:

~~~~
sudo mysql
~~~~

Now you can create users and databases in MySQL using user "root":

~~~~
mysql> CREATE DATABASE test;
mysql> CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
mysql> GRANT ALL PRIVILEGES ON test.* TO 'username'@'localhost';
mysql> quit
~~~~

If you simply copy and paste these commands, it will create a user with the username being "username" and the password being "password". Although this works on MySQL server with low security configuration, this is not recommended because it is not safe to do so. Please use your own username and stronger password in the learning process. 

You can also connect to MySQL using the newly created user to do some simple simple exercise:

~~~~
mysql -u username -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 13
Server version: 5.7.26-0ubuntu0.18.04.1 (Ubuntu)

Copyright (c) 2000, 2019, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> use test;
Database changed
mysql> CREATE TABLE users (id INT, name VARCHAR(50));
Query OK, 0 rows affected (0.08 sec)

mysql> SHOW TABLES;
+----------------+
| Tables_in_test |
+----------------+
| users          |
+----------------+
1 row in set (0.00 sec)

mysql> DESCRIBE users;
+-------+-------------+------+-----+---------+-------+
| Field | Type        | Null | Key | Default | Extra |
+-------+-------------+------+-----+---------+-------+
| id    | int(11)     | YES  |     | NULL    |       |
| name  | varchar(50) | YES  |     | NULL    |       |
+-------+-------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> INSERT INTO users (id, name) VALUES (1, "Johnny");
Query OK, 1 row affected (0.00 sec)

mysql> INSERT INTO users (id, name) VALUES (2, "Danny");
Query OK, 1 row affected (0.00 sec)

mysql> SELECT * FROM users;
+------+--------+
| id   | name   |
+------+--------+
|    1 | Johnny |
|    2 | Danny  |
+------+--------+
2 rows in set (0.00 sec)

mysql> UPDATE users SET name='Jacky' WHERE id=2;
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> SELECT * FROM users;
+------+--------+
| id   | name   |
+------+--------+
|    1 | Johnny |
|    2 | Jacky  |
+------+--------+
2 rows in set (0.00 sec)

mysql> quit
Bye
~~~~

At this point we have an LAMP stack ready. We will learn how to write some funny PHP code to later.

## (4) Understanding VPC Networking

The following is a typical corporate network topology diagram that can be found found on the Internet. Try to understand what people are trying to achieve. Your computing resources are protected by firewalls on different layers.

![Corporate](https://s3.amazonaws.com/media.qyjohn.net/bigdata-tutorial/corporate-network.png)

The following is a topology diagram for your default AWS VPC. In VPC, you have [Network ACL](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) and [Security Group](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html) to protect your computing resources. Network ACL is a stateless firewall and it manages traffic in and out of your subnet. Security group is a stateful firewall and it manages traffic in and out of your computing resources such as EC2 instance, RDS instance, etc. 

![VPC](https://docs.aws.amazon.com/vpc/latest/userguide/images/security-diagram.png)

Security group rules (inbound):

| Source | Protocol | Port Range | Comments | 
| --- | --- |--- | --- |
| sg-xxxxxxxx | All | All | Allow all traffic from sg-xxxxxxxx |
| 192.168.1.0/24 | TCP | 80 | Allow 192.168.1.0/24 to access port 80 |

Security group rules (outbound):

| Source | Protocol | Port Range | Comments | 
| --- | --- |--- | --- |
| 0.0.0.0/0 | All | All | Allow all outbound traffic |


## (5) Your first PHP code

## (6) Apache Logs

## (7) Load Balancing

## (8) Auto Scaling

## (9) RDS MySQL Basics

## (10) ElastiCache Memcached Basics




