    容器生命周期管理 — docker [run|start|stop|restart|kill|rm|pause|unpause]
    容器操作运维 — docker [ps|inspect|top|attach|events|logs|wait|export|port]
    容器rootfs命令 — docker [commit|cp|diff]
    镜像仓库 — docker [login|pull|push|search]
    本地镜像管理 — docker [images|rmi|tag|build|history|save|import]
    其他命令 — docker [info|version]
---
* `docker info`   
查看docker信息。较为详细，包括容器数量，运行状态等。也包括软件版本，底层虚拟资源和系统等。  
* `docker version`
略  
* `docker ps`  
查看正在运行的容器  
docker ps -a为查看所有的容器，包括已经停止的。
---
* `docker run`  
提供了Docker容器的创建到启动的功能。  
`# docker run --name qqhappy -i -t ubuntu /bin/bash`   
--name 指定运行容器的名称  
-i 容器的STDIN开启，标准输入功能  
-t 创建的容器分配一个伪tty终端。
* `docker start 容器ID/容器NAME`  
  重新启动停止的容器。  
  `docker stop 容器ID/容器NAME`  
  停止已运行容器。   
  `docker restart 容器ID/容器NAME`  
  重启一个容器。