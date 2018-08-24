# 目前状况：
目前mycat官方提供的支持数据库主键自增的函数只能支持mysql5.6，不支持5.7和8.0，直接复制执行是有错误的
获取支持5.6的可以直接从官方文档上查找。

# 现状，需要升级数据库，必须支持mysql8.0,所以修改了原生的函数脚本：
`– 获取 sequence 当前值`<br>
`DROP FUNCTION IF EXISTS mycat_seq_currval;`<br>
`DELIMITER $$`<br>
`CREATE FUNCTION mycat_seq_currval(seq_name VARCHAR(50)) `<br>
`RETURNS VARCHAR(64)`<br>
`DETERMINISTIC`<br>
`BEGIN`<br>
`DECLARE retval VARCHAR(64); `<br>
`SET retval="-999999999,null";`<br>
`SELECT CONCAT(CAST(current_value AS CHAR),",",CAST(increment AS CHAR)) INTO retval FROM`<br>
`MYCAT_SEQUENCE WHERE NAME = seq_name;`<br>
`RETURN retval;`<br>
`END$$`<br>
`DELIMITER ;`<br>

`– 设置 sequence 值`<br>
`DROP FUNCTION IF EXISTS mycat_seq_setval;`<br>
`DELIMITER $$`<br>
`CREATE FUNCTION mycat_seq_setval(seq_name VARCHAR(50),value INTEGER) `<br>
`RETURNS varchar(64)`<br>
`DETERMINISTIC`<br>
`BEGIN`<br>
`UPDATE MYCAT_SEQUENCE SET current_value = value WHERE name = seq_name;`<br>
`RETURN mycat_seq_currval(seq_name);`<br>
`END$$`<br>
`DELIMITER ;`<br>

`– 获取下一个 sequence 值`<br>
`DROP FUNCTION IF EXISTS mycat_seq_nextval;`<br>
`DELIMITER $$`<br>
`CREATE FUNCTION mycat_seq_nextval(seq_name VARCHAR(50)) RETURNS varchar(64)`<br>
`DETERMINISTIC`<br>
`BEGIN`<br>
`UPDATE MYCAT_SEQUENCE`<br>
`SET current_value = current_value + increment WHERE name = seq_name;`<br>
`RETURN mycat_seq_currval(seq_name);`<br>
`END$$`<br>
`DELIMITER ;`<br>

## 其中`DELIMITER $$`和`DELIMITER ;`之间的空格都不能少，否则会出错！