自定义属性列支持配置是否需要显示在列表页面的开关，如果不想某字段直接显示在列表页面，那么就可以把勾选去掉\
然后模板上面可以通过如下代码判断是否需要显示：

```
#if (${column.showInList} == "true")
    //如果需要显示那么这里可以加上需要显示的字段内容
#else
    //什么都不用做
#end
```

![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/showInList_columns.PNG.jpg)