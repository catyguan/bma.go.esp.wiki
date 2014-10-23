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
		"AdminIp" : "127.0.0.1",
		"Key" : "123456",
		"FL" : {
			"Type" : "file",
			"Dirs" : ["${CWD}/../gls.fls"]
		}
	}
}
</pre>
* httpPoint.Port 服务端口
* adminIp 管理IPY，用于检验请求签名的生成权限
* service.Key 认证KEY，用于生成请求签名，随意填写即可
* service.FL 本地FileLoader配置，具体请查阅[FileLoader说明](fileloader_help)

## 启动
* ./flServer > flServer.log &

## 关闭

* kill xxxx

### 获取访问code

http://xxxxx/query?i={IP}&m={ModuleName}

生成具体的FileLoader访问URL

### 资源定位规则

参数m,f,v => m:v/f

如果v(Version)为空，则为default