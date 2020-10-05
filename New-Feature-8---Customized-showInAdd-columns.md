自定义属性列支持配置是否需要显示在添加页面的开关，如果不想某字段直接显示在添加页面，那么就可以把勾选去掉\
然后模板上面可以通过如下代码判断是否需要显示：

```
#if (${column.showInAdd} == "true")
    //如果需要显示那么这里可以加上需要显示的字段内容
#else
    //什么都不用做
#end
```
通常不需要显示在添加页面的也不需要显示在修改页面，所以这个配置也可以用于修改页面是否要显示
![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/showInAdd_columns.jpg)