##  Acitivity
ProcessConfgraution ProcessEngine ProcessInstance

## Service接口 
实现对数据库的操作
ProcessEngine.getService


* RepositoryService：对流程定义进行管理。 

* RuntimeService：对流程实例的管理。 

* TaskService：对流程任务进行管理。 

* IdentityService：管理用户和用户组。 

* ManagementService：提供对activiti数据库的直接访问【一般不用】。 

* HistoryService：对流程的历史数据进行操作。 

* FormService：动态表单。
例
  ```
### 创建部署对象**部署流程**
 Deployment deployment = repositoryService.createDeployment()
对应数据库改变的表是:
1..部署信息表( act_re_deployment )
部署流程定义时需要被持久化保存下来的信息。即将流程中节点的信息添加到数据库
2. act_ge_bytearray
 **保存流程定义图片和xml、Serializable(序列化)的变量,即保存所有二进制数据，**特别注意类路径部署时候，不要把svn等隐藏文件或者其他与流程无关的文件也一起部署到该表中，会造成一些错误（可能导致流程定义无法删除）

3.运行时任务节点表( act_ru_task )
即当前流程索要执行的节点
###  启动流程
```
ProcessInstance instance = (ProcessInstance) runtimeService.startProcessInstanceByKey("holid");
```
##springboot+Activity

所有的service使用自动注入

