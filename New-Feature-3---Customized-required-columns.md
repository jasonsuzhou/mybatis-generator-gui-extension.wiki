在设计数据库的过程中，如果设置了某字段是not null的属性，这个配置现在可以展现在这个工具里的自定义字段列表里面，展现的字段为required字段。
并且现在这个required配置会传输到模板上，在模板里可以通过如下判断使用：

```
#if (${column.required} == "true")
   //自动化的时候可以加上非空判断的逻辑             
#else

#end
```
![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/required_columns.PNG)