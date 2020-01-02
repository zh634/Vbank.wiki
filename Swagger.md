## Swagger是什么

Swagger是一个规范和完整的框架，用于生成、描述、调用和可视化 RESTful 风格的 Web 服务。总体目标是使客户端和文件系统作为服务器以同样的速度来更新。文件的方法，参数和模型紧密集成到服务器端的代码，允许API来始终保持同步。

**在项目开发中，根据业务代码自动生成API文档，给前端提供在线测试，自动显示JSON格式，方便了后端与前端的沟通与调试成本。

Swagger有一个缺点就是侵入性模式，必须配置在具体的代码里**

## 为什么要使用swagger
在服务端开发过程中，开发人员往往会提供出来很多API接口供客户端开发人员使用，即客户端和服务端主要通过api交互

那么为了方便使用呢，开发人员会在开发接口的过程中同时维护一份文档，以说明每一个接口的访问方式、需要的参数、返回的结果等基本信息。但是这

种传统的API书写方式很耗费时间，而且容易造成因为接口文档更新不及时导致的前后端双方交流成本增加的问题。


自动生成接口文档


## SpringBoot+Swagger集成


## SpringBoot+Swagger集成

新建Maven项目

第一种方式：使用第三方依赖

```
1.在pom.xml文件中添加第三方swagger依赖

    <dependency>
     <groupId>com.spring4all</groupId>
     <artifactId>swagger-spring-boot-starter</artifactId>
     <version>1.7.0.RELEASE</version>
    </dependency>

在以后的开发中主要是以spring boot为主
2、在Spring Boot项目的启动类上添加@EnableSwagger2，启动Swagger 
3、https://github.com/SpringForAll/spring-boot-starter-swagger，GitHub上这个swagger依赖实现的项目，里面有详细的讲解。
```
第二种方式：使用官方依赖

1.在pom.xml文件中添加swagger相关依赖
API获取
    <dependency>
     <groupId>io.springfox</groupId>
      <artifactId>springfox-swagger2</artifactId>
     <version>2.2.2</version>
    </dependency>
官方给出的一个ui界面
    <dependency>
   <groupId>io.springfox</groupId>
   <artifactId>springfox-swagger-ui</artifactId>
    <version>2.2.2</version>
    </dependency>

JSON格式返回的依赖包
    <dependency>
     <groupId>org.codehaus.jackson</groupId>
     <artifactId>jackson-core-asl</artifactId>
    <version>1.9.13</version>
    </dependency>
例:
```
Swagger配置类，需要特别注意的是Swagger scan base package,这是扫描注解的配置，即你的API接口位置，对前端提供服务接口的位置。

package com.example.demo.config;
@Configuration
@EnableSwagger2
public class SwaggerConfig {
     //作者的信息
    private ApiInfo apiInfo() {
        return new ApiInfoBuilder().title("API接口文档")
                .description("用户信息管理")
                .version("1.0.0")
                .build();
    }
//api信息
    @Bean
    public Docket createRestApi() {
        return new Docket(DocumentationType.SWAGGER_2)
                .apiInfo(apiInfo())
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.example.demo.controller")) //这里写的是API接口所在的包位置
 
                .paths(PathSelectors.any())
                .build();
    }
}



设定访问API文档的路由

在配置文件中，application.yml中声明：

springfox.documentation.swagger.v2.path: /api-docs

这个path就是json的访问request mapping.可以自定义，防止与自身代码冲突。

```
## swagger注解

1.@Api()用于类； 
表示标识这个类是swagger的资源 

2.@ApiOperation()用于方法； 
表示一个http请求的操作 

3.@ApiParam()用于方法，参数，字段说明； 
表示对参数的添加元数据（说明或是否必填等） 
4.@ApiModel()用于类 
表示对类进行说明，用于参数用实体类接收 

5.@ApiModelProperty()用于方法，字段 
表示对model属性的说明或者数据操作更改 

6.@ApiIgnore()用于类，方法，方法参数 
表示这个方法或者类被忽略 
7. @ApiImplicitParam() 用于方法 
表示单独的请求参数 
 @ApiImplicitParams() 用于方法，包含多个 @ApiImplicitParam

8.@Api() 
用于类；表示标识这个类是swagger的资源 
tags–表示说明 
9.value–也是说明，可以使用tags替代 
但是tags如果有多个值，会生成多个list

10.@Api(value="用户controller",tags={"用户操作接口"})

@RestController 

public class UserController {

}

11.@ApiOperation() 用于方法；表示一个http请求的操作 

value用于方法描述 

notes用于提示内容 

tags可以重新分组（视情况而用） 

12.@ApiParam() 用于方法，参数，字段说明；表示对参数的添加元数据（说明或是否必填等） 
name–参数名 
value–参数说明 
required–是否必填

13.@ApiModel()用于类 ；表示对类进行说明，用于参数用实体类接收 
value–表示对象名 
description–描述 
都可省略 

14.@ApiModelProperty()用于方法，字段； 表示对model属性的说明或者数据操作更改 
value–字段说明 
name–重写属性名字 
dataType–重写属性类型 
required–是否必填 
example–举例说明 
hidden–隐藏

15.@ApiIgnore()用于类或者方法上，可以不被swagger显示在页面上 
比较简单, 这里不做举例

16.@ApiImplicitParam() 用于方法 
表示单独的请求参数 

17.@ApiImplicitParams() 用于方法，包含多个 @ApiImplicitParam 
name–参数ming 
value–参数说明 
dataType–数据类型 
paramType–参数类型 
example–举例说明

[Swagger官网]https://swagger.io/irc/
[视频]https://www.bilibili.com/video/av37961314?p=5