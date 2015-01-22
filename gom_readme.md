# 安装使用

# 模型说明

请查阅源码 /docs/gom/gom.txt

# GoLua元素说明

## 方法

gomf.render(scriptName:string , viewData:map[string,?], fileName:string) : void

渲染模型输出到文件fileName中

## 对象

### GOM

GOM:Kind : string = "GOM"

GOM:Items : map[string, Item]

GOM:GetItem(path:string) : Item

GOM:GetValue(path:string) : ?

GOM:GetStruct(name:string) : Struct


