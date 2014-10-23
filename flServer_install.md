# FileLoaderServer
## 部署准备
### 安装Go

http://golang.org/doc/install

研发使用版本：go1.3

### 安装git
### 配置公共 GOPATH

## 安装

当前版本：flServer-1.0.0

* 建立应用目录，如 /data/webapps/flServer
* 建立源代码目录，如 /xxxx/
* git clone https://github.com/catyguan/bma.go.esp.git
* git checkout 版本号
* bma.go.esp/deploy/build.sh app/flServer /data/webapps/flServer flServer-config.json

## 配置

* vi config/flServer-config.json
<pre>
{
	"global" : {
		"Debug" : true,
		"DevMode" : true,
		"GOMAXPROCS" : 5
	},
	"httpPoint" : {
		"Port" : "1085"
	},
	"service" : {
		"Key" : "123456",
		"FL" : {
			"Type" : "file",
			"Dirs" : ["${CWD}/../gls.fls"]
		}
	}
}
</pre>
* httpPoint.Port 服务端口
* service.Key 认证KEY，用于生成请求签名，随意填写即可
* service.FL 本地FileLoader配置，具体请查阅[FileLoader说明](fileloader_help)

## 启动
* ./flServer > flServer.log &

## 关闭

* kill xxxx