
Pull the code

1. `$ mkdir -p ~/develop/github/server_test`
1. `$ cd ~/develop/github/server_test`
1. `$ git clone https://github.com/funyoung/SpringMVCMybatisDemo.git`

Import project within IntelLJ Idea Utilimate version

1. download IntelLJ Idea and install it
1. startup Idea IDE and then File > Import Project... then specify file path ~/develop/github/server_test/SpringMVCMybatisDemo
1. within import option dialog, choose "Import project from external model" > Maven

Config IntelLJ Idea Utilimate with tomcat

1. install tomcat from http://tomcat.apache.org/download-80.cgi [See Also](http://jingyan.baidu.com/article/e4d08ffdabb0710fd2f60de9.html)
1. [IntelliJ IDEA 15 配置 Tomcat8](http://blog.csdn.net/jiankunking/article/details/51921092)

Shooting

1. modify log4j.properties to remove hard code of personal path.
1. update pom.xml to make mapping folder was copy to target/

Init database [Ubuntu MYSQL环境搭建](http://www.tuicool.com/articles/2EfM7f)

1. download and install mysql: sudo apt-get install mysql-server
1. user: root password: root
1. database table port:3306 table name: wldemo

`$ mysql -u root -p`

`mysql> grant all privileges on *.* to root@"%" identified by "123456"`

`mysql> use wldemo;`

1. import or create table 'user' and 'tb_token'

+-------+------------------+------+-----+---------+----------------+

| Field | Type             | Null | Key | Default | Extra          |

+-------+------------------+------+-----+---------+----------------+

| _id   | int(10) unsigned | NO   | PRI | NULL    | auto_increment |

| name  | varchar(45)      | YES  |     | NULL    |                |

| age   | int(11)          | YES  |     | NULL    |                |

+-------+------------------+------+-----+---------+----------------+


+------------+--------------+------+-----+---------+-------+

| Field      | Type         | Null | Key | Default | Extra |

+------------+--------------+------+-----+---------+-------+

| _key       | varchar(15)  | NO   | PRI | NULL    |       |

| _token     | varchar(100) | NO   |     | NULL    |       |

| _expire_at | int(11)      | YES  |     | NULL    |       |

+------------+--------------+------+-----+---------+-------+
