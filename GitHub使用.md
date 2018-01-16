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
上传代码

