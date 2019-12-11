## 安装
```
sudo curl -L https://github.com/docker/compose/releases/download/1.24.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
docker-compose version 1.24.0, build 0aa59064
```
## 常用命令
Docker Compose常用命令

docker-compose 命令的基本的使用格式是

docker-compose [-f=<arg>...] [options] [COMMAND] [ARGS...]

命令选项
 -f, --file FILE 指定使用的 Compose 模板文件，默认为 docker-compose.yml，可以多次指定。
** -p, --project-name NAME 指定项目名称，默认将使用所在目录名称作为项目名**
 --x-networking 使用 Docker 的可拔插网络后端特性
 --x-network-driver DRIVER 指定网络后端的驱动，默认为 bridge
 --verbose 输出更多调试信息。
 -v, --version 打印版本并退出。

pull

格式为 docker-compose pull [options] [SERVICE...]。
 拉取服务依赖的镜像。
 选项：
 --ignore-pull-failures 忽略拉取镜像过程中的错误。
push

推送服务依赖的镜像到 Docker 镜像仓库。
restart

格式为 docker-compose restart [options] [SERVICE...]。
 重启项目中的服务。
 选项：
 -t, --timeout TIMEOUT 指定重启前停止容器的超时（默认为 10 秒）


run

**格式为 docker-compose run [options] [-p PORT...] [-e KEY=VAL...] SERVICE [COMMAND] [ARGS...]。
 在指定服务上执行一个命令。
 例如：

$ docker-compose run ubuntu ping docker.com**

scale

格式为 docker-compose scale [options] [SERVICE=NUM...]。
 设置指定服务运行的容器个数。
 通过 service=num 的参数来设置数量。例如：

$ docker-compose scale web=3 db=2
up

格式为 docker-compose up [options] [SERVICE...]。
 
该命令十分强大，它将尝试自动完成包括构建镜像，（重新）创建服务，启动服务，并关联服务相关容器的一系列操作。

## yml文件
一个docker-compose.yml文件被分为四个部分：

指示
	


1.指定Compose文件语法版本。本指南将全程使用第3版。

2.服务 在Docker中，服务是“生产中的容器”的名称。本节定义将作为Docker Compose实例的一部分启动的容器。需指定服务所需的镜像 环境等索要设置的参数


3.网络本节用于为您的应用程序配置网络。您可以更改默认网络的设置，连接到外部网络或定义特定于应用程序的网络。

卷在主机上安装可由容器使用的链接路径。
例:
```
version: '3'

services:
   db:
     image: mysql:5.7
     volumes:
       - db_data:/var/lib/mysql
     restart: always
     environment:
       MYSQL_ROOT_PASSWORD: somewordpress
       MYSQL_DATABASE: wordpress
       MYSQL_USER: wordpress
       MYSQL_PASSWORD: wordpress

   wordpress:
     depends_on:
       - db
     image: wordpress:latest
     ports:
       - "8000:80"
     restart: always
     environment:
       WORDPRESS_DB_HOST: db:3306
       WORDPRESS_DB_USER: wordpress
       WORDPRESS_DB_PASSWORD: wordpress
volumes:
    db_data:
    
```


