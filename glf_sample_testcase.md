# GLF Testcase范例说明

## 相关文件
<pre style="background-color: #EFEFEF">
golua.src/app.sample/httpmain.lua
golua.src/gz.tcs.lua
golua.src/go.memserv/testcase/suite.tcs.lua
golua.src/go.memserv/testcase/Base.tc.lua
golua.src/glf.mvc/testcase/Sample.tc.lua
</pre>

## 启用测试用例运行应用
调度脚本 httpmain.lua
<pre style="background-color: #EFEFEF">
if dir=="testcase" then
	m = "glf.testing"	
	script = fname
end
</pre>

## 定义测试用例套
编写Testcase Suite(*.tcs.lua)文件
<pre style="background-color: #EFEFEF">
local r = TCS
if r==nil then r = [] end
table.insert(r, {
	Script = "go.memserv:testcase/Base",
	Title = "go.memserv base TC",
	Help = "基础功能"
})
return r
</pre>
聚合多个测试套
<pre style="background-color: #EFEFEF">
local r = []
go.exec("glf.mvc:testcase/suite.tcs.lua", {TCS=r})
go.exec("go.memserv:testcase/suite.tcs.lua", {TCS=r})
return r
</pre>

## 定义测试用例
编写Testcase(*.tc.lua)文件

编写测试用例方法
<pre style="background-color: #EFEFEF">
local TC = {}
function TC.testServBase(T, params)
	local n,key,val,act
	n = types.string(params, "n", "")
	T.w("param n=%v", n)
	...
end
return TC
</pre>

注解测试用例方法的协助信息
<pre style="background-color: #EFEFEF">
--[[@title:加法]]
--[[@help:测试加法实现]]
--[[@desc:
传入参数a, b
算出a + b结果
]]
--[[@params:{"Name":"a"}]]
--[[@params:{"Name":"b","Title":"B", "Value":2}]]
</pre>

### 打开测试用例界面
<pre style="background-color: #EFEFEF">
http://xxxxxx/APP/testcase/
</pre>