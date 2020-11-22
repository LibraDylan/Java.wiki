### git原理讲解

![](https://www.runoob.com/wp-content/uploads/2015/02/git-command.jpg)

* git分为 工作区，暂存区，本地仓，远端仓
* 工作区：是我们放代码的文件夹，这里的代码还没有纳入到git的管理。如果我们在这个目录下手动添加一个.java文件，用idea打开，这个文件名是紫色的，会提示你add
* 暂存区：这里的代码已经纳入到git的管理，这里如果你新建一个.java文件，文件名绿色的
* 本地仓：我们将绿色新增的java文件、蓝色修改的java文件，commit之后，就会进到本地仓，进行revert操作的时候，就是从本地仓拉代码覆盖工作区和暂存区。git reset --soft 就是将提交到本地仓的内容回滚到暂存区。
* 远端仓：本地仓做push操作的时候，就将本地仓的内容推送到远端仓。远端分支我们一般不会滚，如果出了问题，一般把远端分支直接删除，重新从本地分支推代码到远端分支。

### git常用指令
* git clone https://github.com/LibraDylan/deeplearning/pulls 将代码仓默认分支的代码克隆到本地，一般是develop分支
* git clone -b https://github.com/LibraDylan/deeplearning/pulls 将代码仓指定分支的代码克隆到本地
* git log 查看提交日志
* git reset --soft dafjae234fgdaga45yorei 回滚提交的代码，soft后面的SHA码一般是通过git log获取到的，这是将提交到git本地仓的代码回滚
* git commit --amend 重新commit上一次commit的代码




