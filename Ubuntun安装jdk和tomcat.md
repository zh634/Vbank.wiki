## 安装jdk有三种方式
1.更新软件包列表：

sudo apt-get update

2.安装openjdk-8-jdk：

sudo apt-get install openjdk-8-jdk
##设置环境变量
1.vim  ~/.bashrc
```
 export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-amd64"

 export JRE_HOME=${JAVA_HOME}/jre

 export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib

 export PATH=${JAVA_HOME}/bin:$PATH

```
2.环境变量立即生效
source  ~/.bashrc
## 查看环境变量
```which java
/usr/bin/java
 
ls -lrt /usr/bin/java
/usr/bin/java -> /etc/alternatives/java
 
ls -lrt /etc/alternatives/java
/usr/lib/jvm/java-1.8.0-openjdk/jre
```
## 查看占用的端口

##参考链接
[安装jdk]https://blog.csdn.net/zbj18314469395/article/details/86064849