在自定义列属性里面新增了一列可查询的勾选功能，这个被勾选后在模板文件中可以通过如下代码判断

```
#if (${column.searched} == "true") 
    //在页面上这里可以自动化生成查询表单字段
    //java中可以动态生成查询代码
#end
```
![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/searched_columns.PNG)