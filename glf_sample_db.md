# GLF DB操作范例

## 相关文件
<pre style="background-color: #EFEFEF">
golua.src/app.sample/http/sampleDb.gl.lua
golua.src/smm.ui/startup.lua
golua.src/smm.ui/service/NodesManager.class.lua
</pre>

## 获取DB对象

### 直接打开
<pre style="background-color: #EFEFEF">
local db1 = sql.open("127.0.0.1:1234","xxxxx", 10, 5)
local db2 = sql.create("127.0.0.1:1234","xxxxx", 10, 5) -- 新建
</pre>

### SmartDB模式
startup时候注册连接
<pre style="background-color: #EFEFEF">
local sdb = go.new("SmartDB")
local cfg = {
	Name="test",
	Driver="mysql", DataSource="user:password@tcp(172.19.16.195:3306)/test_db",
	MaxIdleConns=10, MaxOpenConns=100,
	ReadOnly=false, Priority=5
}
sdb.Add(cfg, true)
</pre>
获取对应表的DB
<pre style="background-color: #EFEFEF">
local sdb = go.new("SmartDB")
local db1 = sdb.Select("smm_nodes")
</pre>
