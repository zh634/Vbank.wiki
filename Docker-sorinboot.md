##思路
1.将springboot项目打包成jar
2.与放在服务器上不同的是将jar引入dockfile中作为镜像层生成新的镜像
3.最终运行这个镜像
例子:
```
FROM java:8
VOLUME /tmp
ADD eriz-1.0.0.jar /app.jar
RUN sh -c 'touch /app.jar'
ENV JAVA_OPTS=""
ENTRYPOINT [ "sh", "-c", "java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -jar /app.jar" ]
```
```
mvn package && java -jar target/docker-0.0.1-SNAPSHOT.jar
mvn package &&dockers：build
```

[diyi]https://lw900925.github.io/docker/docker-springboot.html
[网易云]https://blog.51cto.com/zero01/2173463