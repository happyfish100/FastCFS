
## 支持Debian 10及以上版本，Ubuntu 18.04及以上版本 和 Deepin 20及以上版本，amd64 和arm64 两种架构。


### 1. 配置 apt 存储库

配置 apt 存储库和签名密钥，以使系统的包管理器启用自动更新。

```shell
sudo apt install curl gpg -y
curl http://www.fastken.cn/aptrepo/packages.fastos.pub | gpg --dearmor > fastos-archive-keyring.gpg
sudo install -D -o root -g root -m 644 fastos-archive-keyring.gpg /usr/share/keyrings/fastos-archive-keyring.gpg
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/fastos-archive-keyring.gpg] http://www.fastken.cn/aptrepo/fastos/ fastos main" > /etc/apt/sources.list.d/fastos.list'
rm -f fastos-archive-keyring.gpg
```

如果需要安装调试包，执行：
```shell
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/fastos-archive-keyring.gpg] http://www.fastken.cn/aptrepo/fastos-debug/ fastos-debug main" > /etc/apt/sources.list.d/fastos-debug.list'
```


然后更新包缓存
```
sudo apt update
```

### 解决debian 13 的依赖问题 

```
# 1. 安装新版 libaio1t64 和打包工具 equivs
sudo apt update
sudo apt install -y libaio1t64 equivs

# 2. 为兼容旧程序创建动态库软链接
sudo ln -sf /usr/lib/x86_64-linux-gnu/libaio.so.1t64 /usr/lib/x86_64-linux-gnu/libaio.so.1

# 3. 生成并安装虚拟的 libaio1 包以满足 apt 依赖检查
cat << 'EOF' > /tmp/libaio1-dummy
Section: libs
Priority: optional
Standards-Version: 3.9.2
Package: libaio1
Version: 0.3.113-99
Depends: libaio1t64
Description: Dummy package to satisfy libaio1 dependency via libaio1t64
EOF

cd /tmp && equivs-build libaio1-dummy
sudo dpkg -i /tmp/libaio1_0.3.113-99_all.deb

# 4. 重新安装 fastdir-server
sudo apt install -y fastdir-server

```



### 2. fastDIR server安装

在需要运行 fastDIR server的服务器上执行：
```shell
sudo apt install fastdir-server -y
```

### 3. faststore server安装

在需要运行 faststore server的服务器上执行：
```shell
sudo apt install faststore-server -y
```

### 4. FastCFS客户端安装

在需要使用FastCFS存储服务的机器（即FastCFS客户端）上执行：
```shell
# 注：fastcfs-fused依赖fuse3
sudo apt install fastcfs-fused -y
```

### 5. Vote server安装（可选）

Vote server作为FastCFS多个服务模块共用的选举节点，主要作用是实现双副本防脑裂（即双活互备防脑裂）。

在需要运行选举节点的服务器上执行：
```shell
sudo apt install fastcfs-vote-server -y
```

### 6. Auth server安装（可选）

如果需要存储池或访问控制，则需要安装本模块。

在需要运行 Auth server的服务器上执行：
```shell
sudo apt install fastcfs-auth-server -y
```

### 7. 集群配置（必须）

安装完成后，需要修改对应的配置文件，服务才可以正常启动。请参阅[配置指南](CONFIGURE-zh_CN.md)


### 8. 启动

FastCFS后台程序可通过systemd管理。systemd服务名称如下：

  * fastdir： 目录服务，对应程序为 fdir_serverd
  * faststore：存储服务，对应程序为 fs_serverd
  * fastcfs： FUSE后台服务，对应程序为 fcfs_fused
  * fastvote： 选举节点，对应程序为 fcfs_voted
  * fastauth： 认证服务，对应程序为 fcfs_authd

可以使用标准的systemd命令对上述5个服务进行管理，例如：
```shell
sudo systemctl restart fastdir
sudo systemctl restart faststore
sudo systemctl restart fastcfs
sudo systemctl restart fastvote
sudo systemctl restart fastauth
```
