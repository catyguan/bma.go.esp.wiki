# GoLua Server
## 部署准备
### 安装Go

http://golang.org/doc/install

研发使用版本：go1.3

### 安装git
### 配置公共 GOPATH
### 安装第三方支持库

* go get github.com/go-sql-driver/mysql (go install github.com/go-sql-driver/mysql)
* go get github.com/mattn/go-sqlite3 (go install github.com/mattn/go-sqlite3)

## 安装

当前版本：unknow

* 建立应用目录，如 /data/webapps/glServer
* 建立源代码目录，如 /xxxx/
* git clone https://github.com/catyguan/bma.go.esp.git
* git checkout 版本号
* bma.go.esp/deploy/build.sh app/glserver /data/webapps/glServer glserver-config.json

## 配置

* vi config/glserver-config.json
<pre>
"global" : {
		"Debug" : true,
		"DevMode" : true,
		"GOMAXPROCS" : 5
	},
	"httpPoint" : {
		"Port" : "1080"
	},
	"acclog": {
		"Nodes" : [
			{
				"Name" : "*"
			}
		]
	},
	"fileloader" : {
	},
	"goluaServ" : {
		"GoLua" : {
			"test" : {
				"FL" : {
					"Type" : "file",
					"Dirs" : ["${CWD}/golua/test"]
				}
			},
			"app1" : {
				"FL" : {
					"Type" : "http",
					"URL" : "xxxxx"
				}
			}
		}
	},
	"goluaMux" : {
		"App" : [
			{
				"Name" : "test",
				"Location" : "/"
			},
			{
				"Name" : "app1",
				"Location" : "/app1"
			}
		]
	}
</pre>
* httpPoint.Port 服务端口
* acclog.* 配置访问日志
* fileloader.* 配置fileloader模块
* goluaServ.* 配置GoLua服务
* goluaMux。* 配置HTTP应用的服务映射规则

## 启动
* ./glServer > out.log &

## 关闭

* kill xxxx
