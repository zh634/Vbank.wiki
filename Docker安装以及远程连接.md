## 远程连接
如果您觉得每次远程命令时都输入-H tcp://192.168.121.131:2375很麻烦，也可以将远程docker的IP信息存入环境变量DOCKER_HOST=“tcp:

//192.168.121.131:2375”，这样执行docker命令不带IP地址参数也会远程连接：
```
[root@centos7 ~]# export DOCKER_HOST="tcp://192.168.121.131:2375"
[root@centos7 ~]# docker images
REPOSITORY                                  TAG                   IMAGE ID            CREATED             SIZE
bolingcavalry/nacosconfigdemo               1.0-SNAPSHOT          ed524b78f80b        5 days ago          125 MB
bolingcavalry/nacosserver                   0.0.1                 9ab34ff860d8        3 weeks ago         156 MB
docker.io/openjdk                           8u212-jdk-stretch     03b20c1fa768        6 weeks ago         488 MB
docker.io/openjdk                           8u201-jdk-alpine3.9   3675b9f543c5        4 months ago        105 MB
docker.io/fabric8/java-jboss-openjdk8-jdk   1.3      
```
##  安装准备工作
1.修改ubuntun源为阿里源

## 修改镜像一定要在安装完成后修改
   {

     "registry-mirrors": [ "http://hub-mirror.c.163.com"] }

    }
## 相关链接
[docker安装]      https://yq.aliyun.com/articles/659071?spm=a2c4e.11153940.0.0.286b4171AK4j5U
[修改docker镜像源]https://blog.csdn.net/adley_app/article/details/98850338