## 概述
1.nginx采用一个master多个worker的工作模式且每个worker之间相互独立

客户端将任务交给master,master通知让worker争抢整个任务进行处理

2.一个请求占用2个（静态请求）或4个（动态请求）worker

3.worker设置要与cpu数相同

4.ngin支持的最大并发数( worker最大连接数/4或者/2)