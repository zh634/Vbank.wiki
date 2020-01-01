## css两大利器
1.$()

## css，模块
1.改变style样式 css（）


2. 位置坐标
offset():读写当前元素的坐标（原点是页面左上角）
postion()：读写当前元素的坐标（原点是父元素左上角）
scolltop():读写页面滚动条坐标

盒子模型:
innerhight:width+padding
outerhiht:width+padding+border
## 筛选模块
### css过滤器语法
### 过滤和查找

1.过滤是对jequry对象内部找出部分元素返回的是新的jequry对象
1.下标过滤 :first :last equal
2.选择器过滤 
filter(selector)
 not
has对当前元素的内部元素过滤
2.查找过滤是对jequry对象内部元素的子孙后代父元素
children(selector)
fiind() 后代元素
preall() 查找前面的兄弟
siblings()查找后面的兄弟

3.文档处理模块
CRUD
### 内部插入
C
1.append
1.prepend
### 外部插入
1.before
2.after
D

1.remove()
2.empty() 清空内部子元素

## 事件模块
1.事件绑定
1.on('',function())
2.eventname(function)
3.mouententer mouseover
4.mouseleave mouserout
5.hover(function(){},function(){})
2.事件解绑

off(eventname)
3.事件委托
事件监听发生在父元素身上通过冒泡机制触发子元素
delegate('selector','eventname',function(){})
解除事件委托
4.事件冒泡
event.stop
5.时间坐标
event.offsetx:原点是当前元素左上角
event.clientsetx:原点是窗口左上角
