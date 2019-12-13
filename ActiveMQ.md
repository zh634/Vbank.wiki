## 安装
sudo apt update 
sudo apt upgrade
   
1.安装 jdk
sudo apt install default-jdk
2.安装、启动 ActiveMQ

sudo apt install activemq
sudo systemctl start activemq
	
3.查看
sudo systemctl status activemq
netstat -nl|grep 61616
## 启动问题
修改activemq运行文件的权限 
cd /server/apache-activemq-5.6.2/bin 
chmod 755 activemq 
ActiveMQ默认监听61616端口 后台端口
8161前台端口
## maven依赖
```
   <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-log4j12</artifactId>
        <version>1.7.25</version>
    </dependency>

    <dependency>
        <groupId>log4j</groupId>
        <artifactId>log4j</artifactId>
        <version>1.2.17</version>
    </dependency>


 <dependency>
        <groupId>org.apache.activemq</groupId>
        <artifactId>activemq-all</artifactId>
        <version>5.9.0</version>
    </dependency>
```