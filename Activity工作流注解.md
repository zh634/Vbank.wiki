## 什么是工作流引擎
请假为例，现在大多数公司的请假流程是这样的

员工打电话（或网聊）向上级提出请假申请——上级口头同意——上级将请假记录下来——月底将请假记录上交公司——公司将请假录入电脑

采用工作流技术的公司的请假流程是这样的

员工使用账户登录系统——点击请假——上级登录系统点击允许

就这样，一个请假流程就结束了

有人会问，那上级不用向公司提交请假记录？公司不用将记录录入电脑？答案是，用的。但是这一切的工作都会在上级点击允许后自动运行这就是为什么要使用工作流引擎**即实现流程的自动化执行当当前结点执行完毕后会自动跳转到下一环节**
### 内部实现原理
是存在数据库的十二张表
```
Activiti的后台是有数据库的支持，所有的表都以ACT_开头。 **第二部分是表示表的用途的两个字母标识。用途也和服务的API对应**

ACT_RE_*: 'RE'表示repository。 这个前缀的表包含了流程定义和流程静态资源（图片，规则，等等）。

ACT_RU_*: 'RU'表示runtime。 这些运行时的表，包含流程实例，任务，变量，异步任务，等运行中的数据。 **Activiti只在流程实例执行过程中保存这些数据，在流程结束时就会删除这些记录。 这样运行时表可以一直很小速度很快**

ACT_ID_*: 'ID'表示identity。 这些表包含身份信息，比如用户，组等等。

ACT_HI_*: 'HI'表示history。 这些表包含历史数据，比如历史流程实例，变量，任务等等。

ACT_GE_*: 通用数据，用于不同场景下，如存放资源文件。
```


##为什么要用工作流引擎
1.




## 如何使用工作流引擎
procsessenigne主要是通过调用它的三个服务来实现对工作流的管理
1.RepositoryService： Activiti 中每一个不同版本的业务流程的定义都需要使用一些定义文件，**部署文件和支持数据 ( 例如 BPMN2.0 XML 

文件，表单定义文件，流程定义图像文件等** )，这些文件都存储在 Activiti 内建的 Repository 中。Repository Service 提供了对 repository 的存取服务。
2.RuntimeService：在 Activiti 中，**每当一个流程定义被启动一次之后，都会生成一个相应的流程对象实例**。Runtime Service 提供了启动

流程、查询流程实例、**设置获取流程实例变量等功能。此外它还提供了对流程部署，流程定义和流程实例的存取服务**
 
3.TaskService：在 Activiti 中业务流程定义中的每一个执行节点被称为一个 Task，对流程中的数据存取，状态变更等操作均需要在 Task 中完

成。**Task Service 提供了对用户 Task 和 Form 相关的操作。它提供了运行时任务查询、领取、完成、删除以及变量设置等功能**
4.IdentityService：Activiti 中内置了用户以及组管理的功能，必须使用这些用户和组的信息才能获取到相应的 Task。Identity Service 提供

了对 Activiti 系统中的用户和组的管理功能。

5.ManagementService：Management Service 提供了对 Activiti 流程引擎的管理和维护功能，这些功能不在工作流驱动的应用程序中使用，主要用于 Activiti 系统的日常维护。

6.HistoryService: History Service 用于获取正在运行或已经完成的流程实例的信息，与 Runtime Service 中获取的流程信息不同，历史信息包含已经持久化存储的永久信息，并已经被针对查询优化。

7.FormService: Activiti 中的流程和状态 Task 均可以关联业务相关的数据。通过使用 Form Service 可以存取启动和完成任务所需的表单数据并且根据需要来渲染表单。
## 与springboot整合
1.工作流一般可分为三步
1.根据bnpm规范画出流程图
2.部署流程
3.启动流程
在springboot中三个service可以直接注入使用

#### 流程参数的设置
**注意流程id和流程实例id**
1.通过流程参数可以设置任务执行人
2.与现实业务逻辑进行关联现实
```

        String processDefinitionKey ="myProcess";//每一个流程有对应的一个key这个是某一个流程内固定的写在bpmn内的在数据库中查找
        HashMap<String, Object> variables=new HashMap<>();
        variables.put("userKey", userKey);//userKey
        variables.put("day", 2);
        variables.put("users", "a");

 在上文的流程变量中指定了流程变量的作用域范围是流程实例。也就是说各个流程实例的流程变量是不相互影响的。流程实例结束完成以后流程变量还

 保存在数据库中
       
可以在流程启动时设置 ```RuntimeService().startProcessInstanceByKey(processDefinitionKey, variable);```

也可以在执行任务时设置``` processEngine.getTaskService().complete(taskId, variable);```

RuntimeService().setVariable(processInstanceId, variableName, val)

使用TaskService的方法设置```TaskService().setVariables(taskId, variable);```

```//流程定义id,businesskey,variables

### 局部变量和全局变量

局部变量：设置局部流程变量，针对当前任务设置流程变量，如果一个流程中存在2个任务，程变量名称相同时，后一次的值替换前一次的值，而且

可以看到ACT_HI_VARINST和ACT_RU_VARIABLE两张表中的TASK_ID全都为空
**对每个任务都设置局部变量，变量的名称相同时，后一次的版本的值也不会替换前一次版本的值，它会使用不同的任务ID作为标识**，存放2个任务的流程变量值，而且可以看到TASK_ID的字段会存放任务ID的值，局部变量不会存入ACT_RU_VARIABLE表，且ACT_HI_VARINST表不会存入数据。
设置方法：

ProcessInstance instance=runtimeservice.startProcessInstanceByKey("leave",businesskey,variables);```
查询任务后的设置的变量是局部变量
```
```
使用 Activiti 的各种 Service 对象完成流程引擎的业务功能

获取 RepositoryService 和 RuntimeService 实例
RepositoryService repositoryService = processEngine.getRepositoryService(); 
RuntimeService runtimeService = processEngine.getRuntimeService(); 
    
// 使用 RepositoryService 部署流程定义
repositoryService.createDeployment().addClasspathResource("
     FinancialReportProcess.bpmn20.xml").deploy(); 
    
//启动流程 使用 RuntimeService 创建一个流程的实例
String procId = runtimeService.startProcessInstanceByKey("financialReport").getId(); 
    
// 获取 TaskService 实例
TaskService taskService = processEngine.getTaskService(); 
// 使用 TaskService 获取指定用户组的 Task 列表并使用指定用户领取这些任务
List<Task> tasks = \
taskService.createTaskQuery().taskCandidateGroup("accountancy").list(); 
for (Task task : tasks) { 
    System.out.println("\
    Following task is available for accountancy group: " + task.getName());      
     // claim it 
     taskService.claim(task.getId(), "fozzie"); 
} 
    
// 使用 TaskService 获取指定用户的工作 Task 列表，并完成这些任务
tasks = taskService.createTaskQuery().taskAssignee("fozzie").list(); 
for (Task task : tasks) { 
     System.out.println("Task for fozzie: " + task.getName()); 
      
     // Complete the task 
     taskService.complete(task.getId()); 
} 
    
System.out.println("Number of tasks for fozzie: " + 
  taskService.createTaskQuery().taskAssignee("fozzie").count()); 
    
// 使用 HistoryService 来查询指定流程实例的状态
HistoryService historyService = processEngine.getHistoryService(); 
HistoricProcessInstance historicProcessInstance = 
historyService.createHistoricProcessInstanceQuery().processInstanceId(procId).\
singleResult(); 
System.out.println("Process instance end time: " + \
 historicProcessInstance.getEndTime());
```
## 网关
ParallelGateway并行网关(多人必须同时审批)

ExclusiveGateway排他网关(多人只能选择一人审批)

InclusiveGateway包含网关(集成了并行与排他网关)

EventGateway事件网关(只能连接中间捕获事件)
1.排他网关
排他网关（也叫异或（XOR）网关，或更技术性的叫法 基于数据的排他网关）， 用来在流程中实现决策。 当流程执行到这个网关，所有外出顺序流都会

被处理一遍。 **其中条件解析为true的顺序流（或者没有设置条件，概念上在顺序流上定义了一个'true'）** 会被选中，让流程继续运行。

注意这里的外出顺序流 与 BPMN 2.0 通常的概念是不同的。**通常情况下，所有条件结果> 为true的顺序流 都会被选中，以并行方式执行，但排他网

关只会选择一条顺序流执行**就是说，虽然多个顺序流的条件结果为true， 那么XML中的第一个顺序流（也只有这一条）会被选中，并用来继续运行流

程。 如果没有选中任何顺序流，会抛出一个异常

3.并行网关

网关也可以表示流程中的并发情况。最简单的并发网关是 并行网关，它允许将流程分成 多条分支，也可以把多条分支 汇聚到一起。

并行网关的功能是基于进入和外出的顺序流的：
 
1.分支： 并行后的所有外出顺序流，为每个顺序流都创建一个并发分支。
2.汇聚： 所有到达并行网关，在此等待的进入分支， 直到所有进入顺序流的分支都到达以后， 流程就会通过汇聚网关。

 注意，如果同一个并行网关有多个进入和多个外出顺序流， 它就同时具有分支和汇聚功
 能。这时，网关会先汇聚所有进入的顺序流，然后再切分成多个并行分支。
 **与其他网关的主要区别是，并行网关不会解析条件。 即使顺序流中定义了条件，也会被忽略

 这里需要强调的是，** 并行网关一定是成对出现的，有分支也要有汇聚 **

** 一个分支执行完毕后，需要等待其他分支全部执行完流程才会走到下一个节点 **

还有一个有意思的点是，流程开始执行后，点击流程监控发现，执行到并行网关中间的节点时，当前执行节点是显示在并行网关节点上，并不会显示到中

间具体的一个节点，所以activiti是把两个并行节点间的所有任务节点，看作是一个事务。

     


2.包含网关


##自定义监听器

·```implements ExecutionListener ```

[Activity官网]https://www.activiti.org/
[bnm]http://www.bpmn.org/
