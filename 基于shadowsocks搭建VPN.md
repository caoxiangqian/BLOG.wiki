# 基于shadowsocks搭建VPN

## 本人基于ubuntu系统安装


## 参考资料
https://github.com/shadowsocks/shadowsocks-libev?tab=readme-ov-file#usage


## 服务端安装
apt install shadowsocks-libev

* 修改配置: /etc/shadowsocks-libev/config.json
```json
{
    "server":"0.0.0.0",
    "mode":"tcp_and_udp",
    "server_port":8388,
    "local_port":1080,
    "password":"生成一个随机字符串",
    "timeout":86400,
    "method":"chacha20-ietf-poly1305"
}
```

* 重启服务
```shell
systemctl restart shadowsocks-libev
```
对应进程名：ss-server，默认是开机启动的，无需再设置开机启动

* 检查端口是否已监听
```
ss -antp | grep 8388
```

* 开启防火墙
```
ufw allow 8388
```

