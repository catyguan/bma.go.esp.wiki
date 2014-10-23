# FileLoader体系说明

FileLoader体系实现文件的各种加载方式的支持

## filename格式

模块名称:资源名称

例如
<pre>
app1:mainPage.view - 应用app1的主页视图资源
login:api.lua - 模块login的api.lua文件
hello.lua - 无模块名称
_:help.lua - 本模块内的help.lua文件，用于require调用
</pre>

配置可以使用替换符，$M表示模块名称，$F表示资源名称

## 使用

* Go
<pre>
var fl fileloader.FileLoader
fl = fileloader.CommonFileLoaderFactory.Create(cfg)
bs, err := fl.Load("filename...")
</pre>

* GoLua
<pre>
require("moduleB:fileA.lua")
</pre>

## 加载方式说明
### file

文件加载

配置
<pre>
{
"Type" : "file",
"Dirs" : ["目录1", "目录2"]
}
</pre>

### http

远程HTTP加载

配置
<pre>
{
"Type" : "http",
"URL" : "url...",
"Host" : "github.com",
"TimeoutMS" : 5000,
}
</pre>
Host可选,TimeoutMS可选(缺省5000)