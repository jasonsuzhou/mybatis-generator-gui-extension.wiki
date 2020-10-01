可以在自定义字段页面定义字段在页面上的展现类型，如radio，checkbox，select，password之类的，如果不指定默认就是text类型。
可以在模板中通过如下代码获得类型：

```
${column.pageType}
// 目前支持的类型有："text","radio","checkbox","select","number","email","password","date","datetime","color"
```
![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/pageType_columns.PNG)