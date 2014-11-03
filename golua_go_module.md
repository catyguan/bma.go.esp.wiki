# 模块扩展——Go模块

## 开发环境准备

### 安装Go

http://golang.org/doc/install

研发使用版本：go1.3

### 获取框架源代码

git clone https://github.com/catyguan/bma.go.esp.git

git checkout 版本号 (当前可采用esp4lua分支的HEAD)

设置GOPATH

## 开发Go扩展模块

### 范例代码

src/golua/vmmsql

### 函数集合模式扩展

src/golua/vmmstrings.go

src/golua/vmmsql/vmmsql.go

初期建议采用该方式

### 对象模式扩展

src/golua/vmmsql/smartdb.go

### 提供绑定到VM的方法

src/golua/vmmsql/vmmsql.go
<pre>
func InitGoLua(gl *golua.GoLua) {
	Module().Bind(gl)
	gl.SetObjectFactory("SmartDB", SmartDBFactory)
}
</pre>

## 单元测试

src/golua/vmmsql/sql_test.go

src/golua/samplecodes/test_vmmSQL.lua

## 构建APP

### 建立APP的源代码目录

### 范例

src/app/glserver/main.go

### 绑定新增加的Go扩展模块

<pre>
func myInitor(gl *golua.GoLua, acclog *acclog.Service) {
	golua.InitCoreLibs(gl)
	vmmhttp.InitGoLuaWithHttpServ(gl)
	vmmhttp.InitGoLuaWithHttpClient(gl, acclog, "httpclient")
	vmmacclog.InitGoLua(gl)
	vmmjson.InitGoLua(gl)
	vmmsql.InitGoLua(gl)
	vmmclass.InitGoLua(gl)
        .....
}
</pre>

## 运行

go install app

vi xxxx-config.json (范例bin/config/glserver-config.json)

run xxxx.exe

