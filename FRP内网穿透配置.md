# 参考指导
https://gofrp.org/zh-cn/docs/overview/

# 服务端安装
* 下载软件包
wget https://github.com/fatedier/frp/releases/download/v0.67.0/frp_0.67.0_linux_amd64.tar.gz
* 修改服务端配置，文件名：frps.toml

参考配置如下：
```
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
ufw allow 7000
ufw allow 7500




使用以下命令启动客户端：
./frpc -c ./frpc.toml

# 注册服务
/usr/lib/systemd/system/frps.service

[Unit]
Description = frp server
After = network.target syslog.target
Wants = network.target

[Service]
Type = simple
ExecStart = /root/frp_0.67.0_linux_amd64/frps -c /root/frp_0.67.0_linux_amd64/frps.toml

[Install]
WantedBy = multi-user.target


#启动
systemctl start frps

#配置开机自启
systemctl enable frps








客户端：




[Unit]
Description = frp client
After = network.target syslog.target
Wants = network.target

[Service]
Type = simple
ExecStart = /home/frp/frp_0.67.0_linux_amd64/frpc -c /home/frp/frp_0.67.0_linux_amd64/frpc.toml

[Install]
WantedBy = multi-user.target



#启动
systemctl start frpc

#配置开机自启
systemctl enable frpc