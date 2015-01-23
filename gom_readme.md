# 安装使用

# 模型说明

请查阅源码 /docs/gom/gom.txt

# GoLua元素说明

## 方法

gomf.render(scriptName:string , viewData:map[string,?], fileName:string) : void

渲染模型输出到文件fileName中

## 对象

### GOM

GOM.Kind : string = "GOM"

GOM.Items : map[string, Item]

GOM.GetItem(path:string) : Item

GOM.GetValue(path:string) : ?

GOM.GetStruct(name:string) : Struct

GOM.GetService(name:string) : Service

GOM.GetObject(name:string) : Object

### Annotations

Annotations.All : list[{name:string,value:?}]

Annotations.Get(name:string) : ?

Annotations.List(name:string) : list[?]

### Item

Item.Annotation(name:string) : ?

Item.Annotations : Annotations

Item.Kind : string = "Item"

Item.Value : ?

### Type

Type.Name : string

Type.Kind : string = "Type"

Type.String : string

Type.InnerType : Type

Type.InnerType1 : Type

Type.InnerType2 : Type

Type.InnerTypes : list[Type]

### Struct

Struct.Annotation(name:string) : ?

Struct.Annotations : Annotations

Struct.Kind : string = "Struct"

Struct.Name : string

Struct.Fields : list[Field]

Struct.Field(name:string) : Field

### Field

Field.Annotation(name:string) : ?

Field.Annotations : Annotations

Field.Kind : string = "Field"

Field.Name : string

Field.Type : string

Field.TypeObject : Type

### Service

Service.Annotation(name:string) : ?

Service.Annotations : Annotations

Service.Name : string

Service.Kind : string = "Service"

Service.Methods : list[Method]

Service.GetMethod(name:string) : Method

### Method

Method.Annotation(name:string) : ?

Method.Annotations : Annotations

Method.Name : string

Method.Kind : string = "Method"

Method.Return : Type

Method.Params : list[MethodParam]

Method.GetParam(name:string) : MethodParam

### MethodParam

MethodParam.Annotation(name:string) : ?

MethodParam.Annotations : Annotations

MethodParam.Name : string

MethodParam.Kind : string = "Param"

MethodParam.Type : Type

### Object

Object.Annotation(name:string) : ?

Object.Annotations : Annotations

Object.Name : string

Object.Kind : string = "Object"

Object.Fields : list[Field]

Object.Methods : list[Method]

Object.GetField(name : string) : Field

Object.GetMethod(name : string) : Method
