# GoLua SMM说明

GoLua服务及模块管理

## SMM数据格式及定义

<pre>
nodeinfo
{
name : 节点名称
api_url : 接口URL
}
该信息在smm.ui节点设置

sminfo
{
Id : string 节点唯一
Title : string
Content : html 用于在smm.ui展示使用
Actions : [
   {
     Id:string
     Title : string
     Type : enum["api", "ui"]
     Params : string 调用API时候的数据
     UIN : string UI的名称
   }
   ...
]
}
</pre>

## SMM.API接口说明

### Go接口

### GoLua接口

