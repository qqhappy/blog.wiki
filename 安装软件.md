问题：
Docker的Ubuntu镜像安装的容器无ifconfig命令和ping命令

解决：

    apt-get update
    apt install net-tools       # ifconfig
    apt install iputils-ping    # ping
