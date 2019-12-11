## 相关概念

1.stack 对集群中services信息描述通常以yml文件的方式实现该文件中指出了要用到哪些镜像

实质就是类似于compose配置文件只不过stack是将容器部署不同的机器上使其成为节点成为一个task有swarm给其分配任务不同主机之间通过统一网络模式实现交互
2.一个task对应一个容器


在Swarm集群中，我们使用前面也简单提到过的overlay network driver来让位于不同主机间的容器进行通信。网络模式如下图：

3.Swarm deamon只是一个调度器(Scheduler)加路由器(router),Swarm自己不运行容器，它只是接受Docker客户端发来的请求，调度适合的节点来运行容

器，这就意味着，即使Swarm由于某些原因挂掉了，集群中的节点也会照常运行，放Swarm重新恢复运行之后，他会收集重建集群信息。
## 创建集群的过程
1.docker-machine create -d generic --generic-ip-address <ip> <name>
2.docker-machine ssh swarm-manager "docker swarm init"

3.docker-machine ssh swarm-node1 "docker swarm join --token <token> <ip>:2377"

4.docker-machine ssh swarm-node2 "docker swarm join --token <token> <ip>:2377"
docker node ls

docker network create -d overlay --attachable my_net

在主节点上创建overlay网络之后，worker节点并不像采用consul的方案那样能够自动识别到该网络，**但是可以通过--network my_net的方式在创建

容器的时候使用该网络**，当在worker节点按上述方式运行容器并使用该网络之后，即可通过docker network ls在此worker节点上查看到该网络。

同样通过brctl show 命令可以看到节点生成了一个docker_gwbridge网桥，并且下面挂载了相应的vethxxx，

docker stack deploy -c docker-compose.yml <appname>

3.3 docker stack 常用命令
docker stack ls

查看部署的所有应用，可以查看到应用名称及包含的服务个数。
docker stack deploy

docker stack deploy -c <composefile> <appname>

上面介绍过的部署应用。
docker stack services

docker stack services <appname>       

查看某个应用中的服务具体信息。
docker stack ps

docker stack ps <appname>

查看某个应用的具体信息，包含每个容器的配置以及运行在哪个节点等。
docker stack rm

docker stack rm <appname>

删除某个应用。