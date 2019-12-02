##整体概述
1.整个文件可分为三部分：
 main(全局设置)
   events(nginx工作模式)
我们只要在http块做配置

   http(http设置定义虚拟主机的ip)
   sever(主机设置)
   location(URL匹配)
   upstream(负载均衡服务器设置）
## 具体解析
```
 #侦听80端口
        listen       80;
        #定义使用www.xx.com访问
        server_name  www.xx.com;

        #设定本虚拟主机的访问日志
        access_log  logs/www.xx.com.access.log  main;

    #默认请求
    nginx指定文件路径有两种方式root和alias，
    
    **root与alias主要区别在于nginx如何解释location后面的uri，这会使两者分别以不同的方式将请求映射到服务器文件上**
    location / {
          root   /root;      #定义服务器的默认网站根目录位置
          index index.php index.html index.htm;   #定义首页索引文件的名称

          fastcgi_pass  www.xx.com;
         fastcgi_param  SCRIPT_FILENAME  $document_root/$fastcgi_script_name; 
          include /etc/nginx/fastcgi_params;
        }

##负载均衡的配置
upstreamserver  server

{
  //提供相同服务的tomcat名字



}

只需在location中加入 server


    # 定义错误提示页面
    error_page   500 502 503 504 /50x.html;  
        location = /50x.html {
        root   /root;
    }

    #静态文件，nginx自己处理
    location ~ ^/(images|javascript|js|css|flash|media|static)/ {
        root /var/www/virtual/htdocs;
        对于内容变化不经常变化的页面
        过期30天，静态文件不怎么更新，过期可以设大一点，如果频繁更新，则可以设置得小一点

        一般比较本地文件和服务器文件最后一次修改时间
        expires 30d;
    }
    #PHP 脚本请求全部转发到 FastCGI处理. 使用FastCGI默认配置.
    location ~ \.php$ {
        root /root;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME /home/www/www$fastcgi_script_name;
        include fastcgi_params;
    }
    #设定查看Nginx状态的地址
    location /NginxStatus {
        stub_status            on;
        access_log              on;
        auth_basic              "NginxStatus";
        auth_basic_user_file  conf/htpasswd;
    }
    #禁止访问 .htxxx 文件
    location ~ /\.ht {
        deny all;
    }
     
     }
}

```
## 高可用的配置即当一台服务器宕机之后服务还能继续进
虚拟ip 对外提供服务当主机的脚本文件检测主机是否存活若存活则将虚拟ip绑定到主机的ip否则绑定到从机的ip
从机备机


