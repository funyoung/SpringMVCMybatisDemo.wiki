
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

Init database

1. download and install mysql
1. init database table

 