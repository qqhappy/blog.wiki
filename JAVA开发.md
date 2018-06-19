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
    
