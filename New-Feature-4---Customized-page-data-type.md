可以在自定义字段页面定义字段在页面上的展现类型，如radio，checkbox，select，password之类的，如果不指定默认就是text类型。
可以在模板中通过如下代码获得类型：

```
${column.pageType}
// 目前支持的类型有："text","radio","checkbox","select","number","email","password","date","datetime","color"
```
举个例子，如果是一个状态的字段是radio类型的，它的可选值有正常和暂停，那么我们在数据库字段的备注里写上 状态:正常/暂停,页面模板可以用如下代码解析出来：

```
#if (${column.pageType} == "radio")
                    #foreach($optionItem in $column.valueSet)
                        <input type="radio" name="${column.fieldName}" value="${optionItem}" title="${optionItem}">
                    #end
#end
```
![](https://github.com/jasonsuzhou/mybatis-generator-gui-extension/blob/master/wiki/images/new_feature/pageType_columns.PNG)