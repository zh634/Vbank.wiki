## 背景
对于经常需要从数据库中读取的数据需要将它放在缓存当中以减少系统的开销从而减轻服务器的压力

## 如何使用
在spring中使用缓存只需使用注解的方式开启缓存canche进行CRUD,cache由cacheManage管理在使用缓存时
1.可以在每个方法上开启缓存
2.在类上添加cacheconfig指定所有cache的名字 
3.主要以下有三种注解用于缓存管理
cacheput   添加缓存

cacheevict
4.在代码中使用canchemange操作cahe


5.**对不同的数据库不同的配置文件起作用因为在创建cachemanage前首先进行判断这里以redi为例会自动加载rediscacheconfig
## spring boot整合redis**

通过redis的自动配置文件我们可以知道它创建了两个对象用于对redis数据库的操作 redistemplet(用于操作对象)和stringredistemplet（用于操

作字符串）






## 出现的问题
cache缓存数据默认时以jdk序列化器进行缓存，如果想要序列化为jsong需要自己设置json序列化器



