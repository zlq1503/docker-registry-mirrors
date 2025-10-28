
## 资源准备
阿里云轻量应用服务器 （中国香港 ）

![](https://cdn.nlark.com/yuque/0/2025/png/1356595/1759996852486-edd97427-e7b1-4ef8-a527-75fabf9cc57d.png)



一个通配符子域名解析到 ecs 的公网地址，例如：  *.cr.xxx.com 无需备案

服务器端口开放策略： 80 、443、 22    


## 服务安装  
```shell
# 下载安装文件并上传到服务器

unzip  ./docker-registry-mirrors-main.zip

cd /docker-registry-mirrors-main/dockerproxy/install/

sh ./DockerProxy_Install.sh

# 根据shell脚本提示输入
# 选择 1）新装服务
# 输入网关域名
cr.xxx.com

#选择增加常用仓库别名
#完成安装

```



## 加速服务使用
**<font style="color:rgb(31, 35, 40);">增加前缀 (推荐方式)。比如：</font>**

```plain
k8s.gcr.io/coredns/coredns => cr.xxx.com/k8s.gcr.io/coredns/coredns
```

**<font style="color:rgb(31, 35, 40);">或者 支持的镜像仓库 的 前缀替换 就可以使用。比如：</font>**

```plain
k8s.gcr.io/coredns/coredns => k8s-gcr.cr.xxx.com/coredns/coredns
```

**<font style="color:rgb(31, 35, 40);">支持前缀替换的 Registry</font>**



| **<font style="color:rgb(31, 35, 40);">源站</font>** | **<font style="color:rgb(31, 35, 40);">替换为</font>** |
| --- | --- |
| <font style="color:rgb(31, 35, 40);">cr.l5d.io</font> | <font style="color:rgb(31, 35, 40);">l5d.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">docker.elastic.co</font> | <font style="color:rgb(31, 35, 40);">elastic.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">docker.io</font> | <font style="color:rgb(31, 35, 40);">docker.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">gcr.io</font> | <font style="color:rgb(31, 35, 40);">gcr.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">ghcr.io</font> | <font style="color:rgb(31, 35, 40);">ghcr.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">k8s.gcr.io</font> | <font style="color:rgb(31, 35, 40);">k8s-gcr.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">registry.k8s.io</font> | <font style="color:rgb(31, 35, 40);">k8s.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">mcr.microsoft.com</font> | <font style="color:rgb(31, 35, 40);">mcr.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">nvcr.io</font> | <font style="color:rgb(31, 35, 40);">nvcr.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">quay.io</font> | <font style="color:rgb(31, 35, 40);">quay.cr.xxx.com</font> |
| <font style="color:rgb(31, 35, 40);">registry.jujucharms.com</font> | <font style="color:rgb(31, 35, 40);">jujucharms.cr.xxx.com</font> |




### docker 使用镜像加速  

```shell
# 配置文件在 /etc/docker/daemon.json 中
# 增加registry-mirrors 地址：

vim /etc/docker/daemon.json

{
  "registry-mirrors": [
    "https://docker.cr.xxx.com"
  ]
}

# 修改以后重启docker服务
```



### containerd 使用镜像加速  
  
  

```markdown
# 修改/etc/containerd/config.toml 

......
       [plugins."io.containerd.grpc.v1.cri".registry.mirrors]
            [plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
                endpoint = ["https://docker.cr.xxx.com"]
            [plugins."io.containerd.grpc.v1.cri".registry.mirrors."gcr.io"]
                endpoint = ["https://gcr.cr.xxx.com"]
            [plugins."io.containerd.grpc.v1.cri".registry.mirrors."k8s.gcr.io"]
                endpoint = ["https://k8s-gcr.cr.xxx.com"]
            [plugins."io.containerd.grpc.v1.cri".registry.mirrors."quay.io"]
                endpoint = ["https://quay.cr.xxx.com"]
.......

# 修改以后重启containerd服务
```

