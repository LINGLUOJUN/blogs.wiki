> 概述



docker为日常的微服务落地带来了极大的便利,在这里就简单的学习如何dockerizing springboot application



###  相关依赖



>   基本pom依赖





```pom 

      <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <java.version>1.8</java.version>
        <docker.image.prefix>springboot</docker.image.prefix>
    </properties>

       <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>

```



> 基于maven的docker支持插件



```pom

<build>
        <finalName>${project.name}-${project.version}</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <!-- Docker maven plugin -->
            <plugin>
                <groupId>com.spotify</groupId>
                <artifactId>docker-maven-plugin</artifactId>
                <version>0.4.11</version>
                <configuration>
                    <imageName>${docker.image.prefix}/${project.artifactId}:${project.version}</imageName>
                    <dockerDirectory>${basedir}/</dockerDirectory>
                    <buildArgs>
                        <JAR_FILE>target/${project.build.finalName}.jar</JAR_FILE>
                    </buildArgs>
                    <resources>
                        <resource>
                            <targetPath>/</targetPath>
                            <directory>${project.build.directory}</directory>
                            <include>${project.build.finalName}.jar</include>
                        </resource>
                    </resources>
                </configuration>
            </plugin>
        </plugins>
    </build>

```

> dockerfile



```shell

FROM openjdk:8-jdk-alpine

ARG JAR_FILE

ADD ${JAR_FILE} sb-docker-example.jar

VOLUME /tmp

EXPOSE 8080

ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/sb-docker-example.jar"]
```





> 相关参数讲解



 -  `imageName`  这里同时设置了docker镜像的`repo({docker.image.prefix}/${project.artifactId})`和`tag(${project.version})`

 -  `dockerDirectory`指定dockerFile的路径 这里dockerfile文件和maven的pom文件同级

 -  buildArgs指定创建的docker镜像的jar



 ```shell

           ARG JAR_FILE

           ADD ${JAR_FILE} sb-docker-example.jar

 ```

 
- 等价参数



```shell

     ADD target/${project.name}-${project.version}.jar sb-docker-example.jar

    # 例如 当${project.name}=sb-example-docker,,${project.version}=0.0.1.SNAPSHOT 则 sb-docker-example-0.0.1-SNAPSHOT

```

####  构建以及启动



>   构建镜像





     `mvn clean -DskipTests && mvn dockerfile:build`



- 可以用 `docker  images `观察到

   |REPOSITORY|TAG|IMAGE ID|CREATED|SIZE|
   |---|---|---|---|---|
    |springboot/sb-docker-example|0.0.1-SNAPSHOT|c2cb3574b74c|18 minutes ago| 121MB|



 正好对应

   - `{docker.image.prefix}/${project.artifactId})=springboot/sb-docker-example`

   -  ` ${project.version}=0.0.1-SNAPSHOT`





>  启动



```shell

docker run -it -p 8082:8080 --name sb-docker-example springboot/sb-docker-example

```



> 参考链接



[Spring Boot 2 (四)：使用 Docker 部署 Spring Boot](http://www.ityouknow.com/springboot/2018/03/19/spring-boot-docker.html)









 