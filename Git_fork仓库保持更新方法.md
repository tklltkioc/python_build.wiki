# 背景
在看到别人的优秀仓库后，fork了该项目，当原仓库有新的改动时，
将其改动同步更新到自己fork的代码仓库。
# 实践过程
## 以某仓库为例：
源地址：https://xxx.git
我fork的：https://yyy.git
## 按照下面的步骤:

### 1.为本地仓库增加一个remote, 命名为"upstream":

```shell
git remote add upstream https://xxx.git（.git:master，可加）
git remote remove origin # 解除远程分支关联
```

可以添加--track参数的的方式进行本地分支对远程分支的跟踪:

```shell
git remote add --track master upstream https://xxx.git
```

### 2.git fetch 该upstream远程的所有分支到remote-tracking分支, 例如upstream/master

```shell
git fetch upstream
```

### 3.checkout到master分支

```shell
git checkout master
```

### 4.同步upstream的更新到本地, 可以选择rebase或者merge

```shell
git rebase upstream/master
or
git merge upstream/master
```

### 5.代码存在冲突，则选择内容解决冲突
```shell
代码层，解决冲突
<<<<<<< HEAD
b789
=======
b45678910
s="default">
6853e5ff961e684d3a6c02d4d06183b5ff330dcc
git add
git rebase --continue
#<<<<<<<HAED和=======之间的内容是本地的变更；
#=======和>>>>>>> 6853e5ff961e684d3a6c02d4d06183b5ff330dcc之间的内容是别人的变更，选择一个留下即可。
```
### 6.将更新之后的版本推送到自己fork的仓库

```shell
git push -f origin master
```

# 思考
## 解决冲突
代码冲突较多，从而解决代码冲突所耗费的时间较多
反思：fork仓的修改尽可能**新开分支而不是在主干分支修改**，避免fork仓落后源仓代码较多commit时产生的大量代码冲突。

## 不强制推送则无法合入
```shell
$ git push origin master
To https://yyy.git
 ! [rejected]        master -> master (non-fast-forward)
error: failed to push some refs to 'https://yyy.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```