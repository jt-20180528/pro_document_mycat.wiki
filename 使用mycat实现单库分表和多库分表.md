* ## 前置条件：<br>
 > 1. 分库分表的测试Mycat版本换成1.6.5-release;
 > 2. mycat只支持的mysql的版本是5.5和5.6，因此高版本很多不支持;

* ## 测试过程中遇到的问题：<br>
### 1. 使用单库分表测试，比如把t_user表分为10张表，在配置文件`schema.xml`中，已经配置了： 
`<schema name="jt_test" checkSQLschema="false" dataNode="dn1">   `<br>
  `<table name="t_user" primaryKey="id" autoIncrement="true" subTables="t_user$1-10" rule="mod-long" dataNode="dn1"/>`<br>
`</schema>`<br>
也配置好了`sequence_db_conf.properties`和`rule.xml`文件，依然启动失败，报dataNode个数与规则分片个数不一致问题：<br>
`table [ T_BET_ORDER ] rule function [ mod-long ] partition size : 10 > table datanode size : 1, please make sure table datanode size = function partition size`<br>
经过检查，是因为使用的是`mycat-1.6-release`版本，换成`1.6.5-release`版本就可以了。

 ### 2. 程序可以启动成功，但是插入数据时，报告，no table sequence NollPointException异常错误：<br>
是因为配置了主键生成方式但是没有在`sequence_db_conf.properties`文件中标注`大写的表明=dataNode名称`。

 ### 3. 启动程序链接mycat但是出现表不存在的问题，导致应用程序无法启动：<br>
是因为没有在`sequence_db_conf.properties`文件中标注`大写的表明=dataNode名称`或者没有在配置文件`schema.xml`中，<br>
`<schema name="jt_test" checkSQLschema="false" dataNode="dn1">`配置`dataNode="dn1"`导致无法扫描到表。

### 4. 启动mycat失败，查看日志出现的一些问题：<br>
可能是注解不完整，或者某些标签缺少必要的属性导致启动失败。

### 5. 在分库分表当中，单库只需根据id均衡分表就可以了，但是需要提前创建好表使用`subTables="t_user$1-10"`标注好，配置好`rule.xml`文件，在多库分表中可能需要分库进行创建，这时候只需要创建好数据库，使用多个dataNode节点就可以了，比如根据时间分表。<br>
这种根据时间分库分表的前提是使用mycat-1.6.5-release进行切分，而mycat-1.6-release不支持，即使通过日志提示配置多个dataNode和分片数量保持一致，只想同一个database，在插入数据时，还会出问题，报`bad insert sql sharding column:ID not provided`这个错误，所以如果需要使用id均分的话，不能使用mycat-1.6-release版本。

### 6. mycat1.6-release可以做根据时间分库分表，例如`t_bet_order`表根据指定字段分3个表，因为这种分表必须分库所有分为3个库：<br>
具体配置：<br>
1. `schema.xml`<br>
`<schema name="op" checkSQLschema="false" dataNode="dn1_op">`<br>
`<table name="t_bet_order" dataNode="dn1_op,dn2_op,dn3_op" rule="sharding-by-date"/>`<br>
`</schema>`<br>
`<dataNode name="dn1_op" dataHost="dh1_23" database="op" />`<br>
`<dataNode name="dn2_op" dataHost="dh1_23" database="op1" />`<br>
`<dataNode name="dn3_op" dataHost="dh1_23" database="op2" />`<br>
2. `rule.xml`<br>
`<tableRule name="sharding-by-date">`<br>
      `<rule>`<br>
        `<columns>BET_TIME</columns>`<br>
        `<algorithm>sharding-by-date</algorithm>`<br>
      `</rule>`<br>
   `</tableRule>`<br>
`<function name="sharding-by-date" class="io.mycat.route.function.PartitionByDate">`<br>
                `<property name="dateFormat">yyyy-MM-dd</property>`<br>
                 `<property name="sBeginDate">2018-07-01</property>`<br>
                `<property name="sPartionDay">10</property>`<br>
        `</function>`<br>

注：不要在schema 标签中添加 primaryKey="ID" autoIncrement="true" 否则会插入很慢
