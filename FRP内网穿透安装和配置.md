# 参考指导
https://gofrp.org/zh-cn/docs/overview/

# 本人基于ubuntu系统安装

# 服务端安装，即公网服务器
* 下载软件包
```
wget https://github.com/fatedier/frp/releases/download/v0.67.0/frp_0.67.0_linux_amd64.tar.gz
```
* 修改服务端配置，文件名：frps.toml
```
# 参考配置如下
bindPort = 7000
auth.token = "自己生成一个随机字符串用来做通信认证"
# 默认为 127.0.0.1，如果需要公网访问，需要修改为 0.0.0.0。
webServer.addr = "0.0.0.0"
webServer.port = 7500
# dashboard 用户名密码，可选，默认为空
webServer.user = "设置一个只有自己了解的用户名"
webServer.password = "生成一个密码"
```

* 使用以下命令启动服务器：
```
./frps -c ./frps.toml
```
* 开启防火墙
```shell
ufw allow 7000
ufw allow 7500
```


# 客户端安装，即处在内网的服务器
* 下载软件包
```
wget https://github.com/fatedier/frp/releases/download/v0.67.0/frp_0.67.0_linux_amd64.tar.gz
```
* 修改客户端配置，文件名：frpc.toml
```
# 参考配置如下
serverAddr = "公网服务器ip"
serverPort = 7000
auth.token = "取服务端配置的token"

[[proxies]]
name = "test-tcp"
type = "tcp"
localIP = "127.0.0.1"
# 内网服务的端口
localPort = 55988
# 公网代理端口
remotePort = 55989
```
* 内网服务器开启防火墙
```shell
ufw allow 55988
```
* 公网服务器开启防火墙
```shell
ufw allow 55989
```

* 使用以下命令启动客户端
```
./frpc -c ./frpc.toml
```

# 注册为linux系统服务，并设置为开机启动，以服务端为例

* 创建文件/usr/lib/systemd/system/frps.service，文件内容如下：
```
[Unit]
Description = frp server
After = network.target syslog.target
Wants = network.target

[Service]
Type = simple
ExecStart = /取绝对路径/frps -c /取绝对路径/frps.toml

[Install]
WantedBy = multi-user.target
```

* 启动
```
systemctl start frps
```
* 配置开机自启
```
systemctl enable frps
```

# 测试
我的内网部署的web服务，所以访问链接如下

http://公网ip:55989/testweb/index.html
