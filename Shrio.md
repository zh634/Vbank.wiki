##如何集成
引入依赖
进行相关配置主要是
1.Shrioconfig设置拦截器进行权限配置
2.注入realm进行身份认证
3.其他例设置cache缓存

主要包含四部分
身份认证
权限认证
会话管理
信息加密
1.ShrioConfig
设置相关权限

2.realm

3.将realm注入.ShrioConfig做相关身份认证和权限认证
Shrio通过拦截器拦截相关请求进行权限比对



##相关代码


```

    @Override
    protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principalCollection) {
        System.out.println("————权限认证————");

    //得到主体
        String username = (String) SecurityUtils.getSubject().getPrincipal();

         //
        SimpleAuthorizationInfo info = new SimpleAuthorizationInfo();

        //获得该用户角色一个角色对对应多个权限
        String role = userMapper.getRole(username);
        Set<String> set = new HashSet<>();
        //需要将 role 封装到 Set 作为 info.setRoles() 的参数
        set.add(role);
        //设置该用户拥有的角色判断用户是否拥有该权限仅需获取用户的角色然后将其添加到权限认证管理器中权限认证管理器进行权限校验
        info.setRoles(set);
        return info;
    }

```