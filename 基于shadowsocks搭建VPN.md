# 基于shadowsocks搭建VPN

## 本人基于ubuntu系统安装


## 参考资料
https://github.com/shadowsocks/shadowsocks-libev?tab=readme-ov-file#usage


## 服务端安装，即处于国外的服务器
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


## 客户端安装，即处于国内的服务器，或自己家的电脑
apt install shadowsocks-libev

* 新建配置文件: /etc/shadowsocks-libev/local.json
```json
{
    "server":"服务端ip",
    "server_port":8388,
    "local_address":"0.0.0.0",
    "local_port":1081,
    "password":"与服务端保持一致",
    "method":"chacha20-ietf-poly1305"
}

```

* 停止和禁用ss-server服务

shadowsocks安装后默认启用的ss-server服务，客户端不需要启动此服务，需要禁用
```
systemctl stop shadowsocks-libev
systemctl disable shadowsocks-libev
```
* 修改客户端服务配置
```
文件路径
/usr/lib/systemd/system/shadowsocks-libev-local@.service
修改ExecStart命令行中的配置文件的参数值，修改为local.json
```

* 启动客户端服务并设置为开机启动
```shell
systemctl start shadowsocks-libev-local@.
systemctl enable shadowsocks-libev-local@.service
```
对应进程名：ss-server，默认是开机启动的，无需再设置开机启动

* 检查端口是否已监听
```
ss -antp | grep 8388
```

* 开启客户端防火墙
```
ufw allow 1081
```

* 本人客户端优化

软件自带的服务配置文件名很奇怪，所以我拷贝了一份重明明为sslocal.service
```shell
cd /usr/lib/systemd/system/
cp shadowsocks-libev-local@.service sslocal.service
# 修改执行命令
system
```

## 通过代理端口调用国外服务api，基于java实现
```java
    @Test
    public void testGetServerTimeBySocket(){

        Proxy proxy = new Proxy(Proxy.Type.SOCKS, new InetSocketAddress("192.168.31.57", 1081));
        OkHttpClient client = new OkHttpClient.Builder().proxy(proxy).build();
        String url = "https://someapi";
        Request request = new Request.Builder()
                .url(url)
                .build();
        // execute the request and obtain the response
        try (Response response = client.newCall(request).execute()) {
            String res = response.body().string();
            System.out.println(res);
            // do something
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
        
    }
```

