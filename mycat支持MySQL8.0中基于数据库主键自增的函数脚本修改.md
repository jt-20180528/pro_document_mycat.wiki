# 目前状况：
目前mycat官方提供的支持数据库主键自增的函数只能支持mysql5.6，不支持5.7和8.0，直接复制执行是有错误的
获取支持5.6的可以直接从官方文档上查找。

# 现状，需要升级数据库，必须支持mysql8.0,所以修改了原生的函数脚本：
`– 获取 sequence 当前值`
`DROP FUNCTION IF EXISTS mycat_seq_currval;`
`DELIMITER $$`
`CREATE FUNCTION mycat_seq_currval(seq_name VARCHAR(50)) `
`RETURNS VARCHAR(64)`
`DETERMINISTIC`
`BEGIN`
`DECLARE retval VARCHAR(64); `
`SET retval="-999999999,null";`
`SELECT CONCAT(CAST(current_value AS CHAR),",",CAST(increment AS CHAR)) INTO retval FROM`
`MYCAT_SEQUENCE WHERE NAME = seq_name;`
`RETURN retval;`
`END$$`
`DELIMITER ;`

`– 设置 sequence 值`
`DROP FUNCTION IF EXISTS mycat_seq_setval;`
`DELIMITER $$`
`CREATE FUNCTION mycat_seq_setval(seq_name VARCHAR(50),value INTEGER) `
`RETURNS varchar(64)`
`DETERMINISTIC`
`BEGIN`
`UPDATE MYCAT_SEQUENCE SET current_value = value WHERE name = seq_name;`
`RETURN mycat_seq_currval(seq_name);`
`END$$`
`DELIMITER ;`

`– 获取下一个 sequence 值`
`DROP FUNCTION IF EXISTS mycat_seq_nextval;`
`DELIMITER $$`
`CREATE FUNCTION mycat_seq_nextval(seq_name VARCHAR(50)) RETURNS varchar(64)`
`DETERMINISTIC`
`BEGIN`
`UPDATE MYCAT_SEQUENCE`
`SET current_value = current_value + increment WHERE name = seq_name;`
`RETURN mycat_seq_currval(seq_name);`
`END$$`
`DELIMITER ;`