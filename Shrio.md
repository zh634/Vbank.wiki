##  相关概念
1.SecurityManager 是 Shiro 框架的核心，充当“保护伞”，**引用了多个内部嵌套安全组件，它们形成了对象图。但是**，一旦 SecurityManager 及**

**其内部对象图配置好，它就会退居幕后，应用开发人员几乎把他们的所有时间都花在 Subject API 调用上（会话管理器，权限管理器，用户认证管理器，cache管理器）****

2.多数用户执行访问控制是通过 角色 + 权限 的概念来完成的。角色是所有用户个体的一个分组，如管理员、普通用户、商家等；而权限 则表示具体能

够操作的行为，比如查询所有用户、删除某些用户、修改信息等等，是与具体应用资源直接挂钩的。
3.Shiro 的架构允许可插拔的会话数据存储，如企业缓存、关系数据库、NoSQL 系统等。这意味着，只要配置会话集群一次，它就会以相同的方式作，

跟部署环境无关 - Tomcat、Jetty、JEE 服务器或者独立应用。不管如何部署应用，毋须重新配置应用。
##  如何集成

引入依赖
进行相关配置主要是
1.Shrioconfig设置拦截器进行权限配置
2.注入realm进行身份认证
3.其他例设置cache缓存

主要包含四部分
### 身份认证

### 权限认证

### 会话管理

### 信息加密
1.ShrioConfig
设置相关权限

2.realm

3.将realm注入.ShrioConfig做相关身份认证和权限认证
Shrio通过拦截器拦截相关请求进行权限比对



##相关代码


```
 AuthorizingRealm 认证登录都只要实现这一个接口即可
    @Override
    protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principalCollection) {
        System.out.println("————权限认证————");

    //得到主体认证后的信息
        String username = (String) SecurityUtils.getSubject().getPrincipal();

         //返回AuthenticationInfo(是一个接口)的对象 SimpleAuthorizationInfo实现该接口并实现方法 getPrincipals
        SimpleAuthorizationInfo info = new SimpleAuthorizationInfo();
        //授权时利用该方法得到认证信息
        principals.getPrimaryPrincipal();
        //获得该用户角色一个角色对对应多个权限
        String role = userMapper.getRole(username);
        Set<String> set = new HashSet<>();
        //需要将 role 封装到 Set 作为 info.setRoles() 的参数
        set.add(role);
        //设置该用户拥有的角色判断用户是否拥有该权限仅需获取用户的角色然后将其添加到权限认证管理器中权限认证管理器进行权限校验
        info.setRoles(set);
        return info;
    }


在调用 login(）方法后，SecurityManager 会收到AuthenticationToken，并将其发送给已配置的 Realm，执行必须的认证检查，以往我们手动去数

据库中进行校验和匹配的时代已经过去了，**这些所有的操作，全部由Shiro 帮我们自动完成。当数据经过Realm 的检查后发现无法匹配**，那么Shiro 就

会返回 AuthenticationException 异常的子类，通过这些

```
##密码比较

```
SimpleCredentialsMatcher是shrio自带的比较器
public class MyCredentialsMatcher extends SimpleCredentialsMatcher {
    @Override
    public boolean doCredentialsMatch(AuthenticationToken token, AuthenticationInfo info) {
          Object tokenCredentials = getCredentials(token);
        Object accountCredentials = getCredentials(info);
        return super.equals(tokenCredentials, accountCredentials);
    }
}
````
##  加密


###  面向对象的MD5加密方式

```String hex = new Md5Hash(myFile).toHex(); 
// SHA-512
```
String encodedPassword = new Sha512Hash(password, salt, count).toBase64();

AesCipherService cipherService = new AesCipherService();
cipherService.setKeySize(256);
 
###   创建一个测试密钥进行加密 
byte[] testKey = cipherService.generateNewKey();
// 加密文件的字节： 
byte[] encrypted = cipherService.encrypt(fileBytes, testKey);
## 多realm
 @Bean
    public SecurityManager securityManager() {
        DefaultWebSecurityManager securityManager = new DefaultWebSecurityManager();
        ModularRealmAuthenticator modularRealmAuthenticator = new ModularRealmAuthenticator();
        modularRealmAuthenticator.setAuthenticationStrategy(new FirstSuccessfulStrategy());
        securityManager.setAuthenticator(modularRealmAuthenticator);

        List<Realm> realms = new ArrayList<>();
        // TODO-多个realms进配置在这里 
        realms.add(getAdministatorRealm());
        securityManager.setRealms(realms);
        return securityManager;
参考:

1.[相关概念].<https://blog.csdn.net/u014745069/article/details/100812556>

[2].<https://blog.csdn.net/weixin_42236404/article/details/89070912>

[实例]:3.https://blog.csdn.net/weixin_42236404/article/details/89070912

[视频]:4.https://www.bilibili.com/video/av75594291?p=1