# Eclipse使用
### 参见[Eclipse上Maven环境配置使用](http://www.cnblogs.com/tangshengwei/p/6341462.html) 
### Maven增加阿里云镜像
`在apache-maven-3.x.x\conf\settings.xml配置文件内<mirrors>添加如下内容`
>     <mirror>
>       <id>alimaven</id>
> 	    <name>aliyun maven</name>
> 	    <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
> 	    <mirrorOf>central</mirrorOf>
>     </mirror>

# 云服务使用乱记    
### 阿里云Windows远程连接出现身份验证错误，要求的函数不正确”的报错
> 这个问题解决起来非常简单，修改组策略中的一个配置就可以了。  
> 在运行中输入gpedit.msc  
> 然后打开计算机配置>管理模板>系统>凭据分配>加密Oracle修正.  
> 选择启用,选择易受攻击.  
> 以及 https://www.aliyunyouhui.com/xsjc/265.html  

### [封印解除：如何在Win10家庭版中启用组策略](https://www.ithome.com/html/win10/324926.htm) 
在文本编辑器里输入下列代码，并保存为1.cmd  
`@echo off`  
`pushd "%~dp0"`  
`dir /b C:\Windows\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~3*.mum >List.txt`  
`dir /b C:\Windows\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~3*.mum >>List.txt`  
`for /f %%i in ('findstr /i . List.txt 2^>nul') do dism /online /norestart /add-package:"C:\Windows\servicing\Packages\%%i"`  
`pause`  
管理员身份运行后，可使用组管理“gpedit.msc”  

### [Win10远程桌面出现身份验证错误，由于CredSSP加密Oracle修正 解决方法](https://bbs.aliyun.com/simple/t578340.html)
1.Windows10 专业版   
Windows10专业版的用户可以通过修改组策略实现 
路径如下： 
运行(Win+R键)，输入gpedit.msc 
本地组策略： 
计算机配置>管理模板>系统>凭据分配>加密Oracle修正 
选择“启用”并选择“易受攻击”。  
2.Windows10家庭版   
Windows10家庭版的用户，因为系统中没有组策略编辑器，需要修改注册表来实现。 
注册表路径：HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\CredSSP\Parameters  
打开注册表，快捷输入 “regedit” 
找文件夹 路径：HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System\CredSSP\Parameters 
一般系统下，大概到了System后面再没有后面的路径，需要自行手动新建 
先新建项“CredSSP”，然后在CredSSP下新建项“Parameters” 
然后在“Parameters”下新建DWORD(32位)，名称为“AllowEncryptionOracle”，设置值为“2”。 
然后进行尝试，如果不行，请重启一下自己的计算机。 

### 腾讯云远程连接，“凭据不工作”
1.打开组策略编辑器，找到开始--- 运行-- 输入 gpedit.msc，打开注册表编辑器，然后依次找到菜单，计算机配置--- 管理模板---凭据分配---- 允许分配保存的凭据用于 NTLM服务器身份验证。  
2 选择“已启用” 然后在“显示”里面输入 TERMSRV/*（允许保存所有)  
3.刷新组策略，让设置生效。开始菜单--- 运行--- 输入 gpupdate /force 强制刷新。  

### [破解爬虫过程中遇到的Email地址信息加密](https://cloud.tencent.com/developer/news/210741)  
同时可参见 https://zhidao.baidu.com/question/1735905711720460227.html