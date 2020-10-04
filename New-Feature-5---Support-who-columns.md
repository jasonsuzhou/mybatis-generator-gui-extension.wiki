新增对who columns的判断，现在工具默认支持如下字段为who columns：

```
//如果有其他字段想要设置为who columns可以修改com.spawpaw.mybatis.generator.gui.entity.Column 这个类的源码
whoColumnList.add("created_by");
        whoColumnList.add("create_by");
        whoColumnList.add("updated_by");
        whoColumnList.add("update_by");
        whoColumnList.add("createdBy");
        whoColumnList.add("createBy");
        whoColumnList.add("updatedBy");
        whoColumnList.add("updateBy");
        whoColumnList.add("created_time");
        whoColumnList.add("create_time");
        whoColumnList.add("updated_time");
        whoColumnList.add("update_time");
        whoColumnList.add("createdTime");
        whoColumnList.add("createTime");
        whoColumnList.add("updatedTime");
        whoColumnList.add("updateTime");
        whoColumnList.add("created_date");
        whoColumnList.add("create_date");
        whoColumnList.add("updated_date");
        whoColumnList.add("update_date");
        whoColumnList.add("createdDate");
        whoColumnList.add("createDate");
        whoColumnList.add("updatedDate");
        whoColumnList.add("updateDate");
```
页面模板可以通过如下代码判断某个字段是不是who column:

```
#if (${column.whoColumn} == "true")
    //这里可以做一些生成逻辑，比如要不要显示在添加页面和修改页面，java代码要不要自动填充当前日期时间
#end
```
