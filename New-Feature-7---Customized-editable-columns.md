自定义字段列支持“是否可编辑”的配置\
页面模板上可以通过如下代码来灰调部分字段：

```
#if (${column.editable} == "false")
    <input type="text" name="xx" disabled readonly>
#end
```

![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/editable_columns.jpg)