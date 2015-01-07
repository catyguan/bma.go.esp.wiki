# ServBox

## 目的

提供原子服务程序的容器，对外提供稳定的服务端口

原子服务程序是指
* 单一服务
* 支持ESNP协议的ServBox接口实现
* 支持长连接服务模式

## 部署准备
### 安装Go

http://golang.org/doc/install

研发使用版本：go1.3

### 安装git
### 配置公共 GOPATH

## 安装

当前版本：servbox-1.0.2

* 建立应用目录，如 /data/webapps/servbox
* 建立源代码目录，如 /xxxx/
* git clone https://github.com/catyguan/bma.go.esp.git
* git checkout 版本号
* bma.go.esp/deploy/build.sh app/servbox /data/webapps/servbox servbox-config.json

## 配置

* vi config/servbox-config.json
<pre>
{
	"global" : {
		"Debug" : true,
		"DevMode" : true,
		"GOMAXPROCS" : 5
	},
	"servicePoint" : {
		"Port" : "1080"
	},
	"managePoint" : {
		"Port" : "1082"
	},
	"servbox" : {
		
	}
}
</pre>
* servicePoint.Port 对外提供的服务端口
* managePoint.Poit 内部服务管理端口

## 启动
* ./servbox > servbox.log &

## 关闭

* kill xxxx

##使用

原子服务程序的main.go中(范例，app/esp4s/main.go)
<pre>
boxc := servbox.NewClient("servboxClient", fmt.Sprintf("%d", time.Now().Unix()), goservice.Serve)
boxc.Add("test")
boxc.Add("serviceCall")
boot.AddService(boxc)
</pre>

原子服务程序的配置(范例，bin/config/esp4s-config.json)
<pre>
"servboxClient" : {
	"NodeName" : "esp4s",
	"BoxAddress" : "127.0.0.1:1082",
	"Disable" : false
}
</pre>
* servboxClient.NodeName 服务程序名称，Box内唯一
* servboxClient.BoxAddress Box的内部服务地址