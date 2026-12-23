---
title: Ubuntu MicroK8s
date: 2025-04-01T20:00:00+08:00
lastmod: 2025-07-13T16:05:00+08:00
draft: false
tags:
  - 系统
  - Linux
  - 运维
  - Ubuntu
  - 容器编排
  - 容器
categories:
  - Ubuntu
author: 付浩
contentCopyright: <a rel="license noopener" href="https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License" target="_blank">Creative Commons Attribution-ShareAlike License</a>
---

### 引言


MicroK8s在众多K8s发行版中算是比较易用且轻量的，适合快速搭建使用，是Ubuntu发行版中默认的，以下是具体步骤

![k8s-dashboard.jpg](/asset/k8s-dashboard.jpg)

<!--more-->

### 安装

如果你已经按之前文章UbuntuServer Setup设置准备好了当前系统环境，下面是具体操作命令

``` shell
# snap国内安装速度挺快
$ sudo snap install microk8s --classic
# 检查启动是否成功，此处容易出现镜像无法拉取问题
$ microk8s status --wait-ready
```

以上两条命令成功执行后就算安装完成了。

### 配置集群

完成K8s安装后，我们开启集群的配置，此处使用三台虚拟机
``` hosts
10.0.0.1 cuipi
10.0.0.2 jiangjiang
10.0.0.3 peento
```

在 cuipi 节点执行节点添加声明 `microk8s add-node`,会产生以下添加日志

``` log
From the node you wish to join to this cluster, run the following:
microk8s join 10.0.0.1:25000/xxxxx/xxx

Use the '--worker' flag to join a node as a worker not running the control plane, eg:
microk8s join 10.0.0.1:25000/xxxxx/xxx --worker

If the node you are adding is not reachable through the default interface you can use one of the following:
microk8s join 10.0.0.1:25000/xxxxx/xxx
```

在另外两台节点jiangjiang、peento中分别执行以下命令，添加为工作节点
``` sh
microk8s join 10.0.0.1:25000/xxxxx/xxx --worker
```

执行成功后，集群就组建完成了，此处我们在cuipi节点上通过下面命令看一下当前的集群情况

``` sh
$ microk8s kubectl get nodes
NAME         STATUS   ROLES    AGE    VERSION
peento       Ready    <none>   208d   v1.30.11
jiangjiang   Ready    <none>   604d   v1.27.16
cuipi        Ready    <none>   605d   v1.27.16
```

### 常见问题

#### 镜像无法拉取

通过执行命令`kubectl describe pod --all-namespaces` 看到，镜像`xxxx`无法成功拉取
``` log
"xxxx": failed to pull image "xxxx": failed to pull and unpack image "xxxx": failed to resolve reference "xxxx": failed to do request: Head "xxxx": dial tcp xxx.xxx.xxx.xxx:443: i/o timeout
```

此处我们需要有可以访问xxxx镜像的网络代理，或者下载了镜像的离线文件
``` sh
# 代理
$ https_proxy=10.0.1.1:1080 microk8s ctr image pull xxxx
# 文件
$ microk8s ctr images import xxxx.tar
```

### 参考

- [microk8s](https://microk8s.io/)
- [轻量高可用的 K8s 集群搭建方案：MicroK8s](https://soulteary.com/2022/10/15/lightweight-and-highly-available-k8s-cluster-construction-solution-microk8s.html)