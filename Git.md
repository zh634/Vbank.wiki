## 本地仓库
1.工作区
2.暂存区
3.提交到本地仓库
4.push到远程仓库
### 本地仓库常用命令
1.git status
2.git relog
3.git log --oneline
3.git rest --hard ...
4.git rest --hard HEAD~n
   git reset --hard HEAD~1
5.git reset --soft 本地仓库
6.git reset --mixed 暂存区 本地仓库都会后退
7.git diff 比较工作区和暂存区内容
8.git remote add study git@github.com:zh634/Sdata.git
1.git add.
ssh-add //.ssh/
8.git merge origin/master
## 团队内部协作
1.pull request
2.push




## 非团队内部协作
1.fork 得到自己的远程仓库

2.修改后向原有仓库拥有者发出pullrequest

3.原有仓库拥有者审核后merge

##代码托管中心

1.维护远程仓库
## git工作流



**用户在提交到远程分支前必须保证自己得到内容是最新的所以需要pull（fetch+megre）但是在merge过程中可能会出现冲突（即对同一个文件的同一处地方经行修改git不知道保留哪一个merge本意是保证自己的内容是最新的而不是覆盖**
## GitLab
## 仓库地址ssh
1.在gitbash中 ssh-keygen -t rsa -C 
2.在github中添加该ssh