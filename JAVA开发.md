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