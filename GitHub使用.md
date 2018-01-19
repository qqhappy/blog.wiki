# 安装
### windows下安装git for windows
* 下载地址 [http://gitforwindows.org/](http://gitforwindows.org/)
* 换行符的处理。**使用推荐的“Checkout Windows-style，commit Unix-style line endings”选项**。GitHub中公开的代码大部分都是以Mac或linux中的LF（line feed）换行。然而，由于windows中是以CRLF（Carriage Return+Line Feed）换行的，所以在非对应的编辑器中将不能正常显示。Git可以通过设置自动转换这些换行符。
### 初始设置
* 本地创建SSH key  
`$ ssh-keygen -t rsa -C "your_email@youremail.com"`  
在 C:\Users\user\.ssh下，打开id_rsa.pub，复制里面的key。回到github上，进入 Account Settings（账户配置），左边选择SSH Keys，Add SSH Key,title随便填，粘贴在你电脑上生成的key。
* 验证是否成功  
在git bash下输入  
`$ ssh -T git@github.com`  
如果是第一次的会提示是否continue，输入yes就会看到：You've successfully authenticated, but GitHub does not provide shell access 。这就表示已成功连上github。 

* 设置姓名和邮箱地址  
`$ git config --global user.name "your name"`  
`$ git config --global user.email "your_email@youremail.com"`  
### 代码操作
* 本地已有代码目录（eg. testlocal），远端新建repository(eg. test1)  
> 使用git init初始化本地代码库，增加README.md  
  连接远端的test库(git remote add origin git@github.com:qqhappy/test.git)，并提交，会产生冲突。  
  rm连接，重新连接test1库，提交成功
```
$ git init
Initialized empty Git repository in E:/testlocal/.git/
$ vim README.md
$ git add README.md
warning: LF will be replaced by CRLF in README.md.
The file will have its original line endings in your working directory.
$ git commit -m "README for testlocal."
[master (root-commit) 034085c] README for testlocal.
 1 file changed, 2 insertions(+)
 create mode 100644 README.md
$ git remote rm origin
fatal: No such remote: origin
$ git remote add origin git@github.com:qqhappy/test.git
$ git push -u origin master
To github.com:qqhappy/test.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:qqhappy/test.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
$ git remote add origin git@github.com:qqhappy/test1.git
fatal: remote origin already exists.
$ git remote rm origin
$ git remote add origin git@github.com:qqhappy/test1.git
$ git push -u origin master
Counting objects: 3, done.
Writing objects: 100% (3/3), 234 bytes | 234.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To github.com:qqhappy/test1.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```  
* 远端已有代码库，则直接clone该代码库。

* 增加/删除代码文件  
`$ git add .`增加目录下多个文件  
`$ git add filename`增加名字为filename的文件  
`$ git rm filename`删除名字为filename的文件

* 提交改动  
`$ git commit -m "XXXX"`提交代码改动，提交一行信息  
`$ git commit`提交代码改动，调出编辑器，提交详细信息  
`$ git push`将改动push到远端代码库  

* 查阅
