# GLF WebAction范例说明

## 相关文件
<pre style="background-color: #EFEFEF">
golua.src/app.sample/httpmain.lua
golua.src/app.sample/http/sampleWebAction.gl.lua
golua.src/smm.ui/http/NodeForm.class.lua
golua.src/smm.ui/http/commitNode.gl.lua
</pre>

## 请求调度处理
应用服务器配置
<pre style="background-color: #EFEFEF">
"goluaHttp" : {
	"App" : [
		{
			"Name" : "sample", -- GoLua服务名称
			"Location" : "/sample/",
			"Script" : "app.sample:httpmain.lua", -- 定义调度脚本
			"IndexName" : "index.gl"
		}
	]
}
</pre>
调度脚本 httpmain.lua
<pre style="background-color: #EFEFEF">
local path = httpserv.path()

local m = "_"
local script = path
local dir, fname = filepath.dir(path)

local ext = filepath.ext(script)
if ext==".gl" then
	local nscript = filepath.changeExt(script, ".gl.lua")
	return go.exec(m..":http/"..nscript)
end

if fname=="favicon.ico" then
	return {Status=404}
end

return httpserv.writeFile("_:http.res/"..script)
</pre>

## 获取请求参数

### 直接获取
<pre style="background-color: #EFEFEF">
local form = httpserv.form()
local ajax = types.int(form, "ajax", 0)
local pdo = types.string(form, "pdo", "msg")
local msg = types.string(form, "msg", "")

local v1 = httpserv.formValue("ajax", 0)
</pre>

### 表单对象模式
定义表单对象
<pre style="background-color: #EFEFEF">
local Class = class.define("NodeForm", "FormObject")
Class.FIELD = {
	id={
		type="int",
		default=0
	},
	name={
		type="string",
		valid="notEmpty"
	}
}
</pre>
使用表单对象获取参数和校验
<pre style="background-color: #EFEFEF">
local form = httpserv.form()
local fo = class.new("NodeForm")
fo.Parse(form)
local ok = fo.Valid()
</pre>

## 响应结果
### 1. httpserv的setHeader, writeHeader, write方法
<pre style="background-color: #EFEFEF">
httpserv.setHeader("X-Powered-By", "GoLua/1.0.0.0")
httpserv.writeHeader(200)
httpserv.write("hello world")
</pre>

### 2. 处理脚本直接返回结果
<pre style="background-color: #EFEFEF">
return {
	Status = 200,
	Header = {
		["X-Powered-By"] = "GoLua/1.0.0.0"
	},
	Content = "hello world"
}
</pre>

### 3. httpserv.render方法
<pre style="background-color: #EFEFEF">
httpserv.render("_:http/sampleWebAction.view.html", {a=1, b=2})
</pre>

视图文件语法
<pre>
&lt;?=表达式?> 直接输出表达式值

&lt;?golua
代码块
out(xxxx)
....
?> 执行代码块的内容, 其中使用内置函数out(...)输出内容
</pre>