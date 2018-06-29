# 使用mycat实现数据库读写分离
* ### 遇到的问题
1. mycat读写分离配置错误，导致启动失败，主要配置的文件:<br>
`server.xml`：主要是配置项目访问mycat服务的账号信息，系统信息配置、字符、缓存大小、zk切换等一些开关;<br>
需要配置统一字符集设置：
`<system> <property name="charset">utf8</property> ... </system>`<br>
并通过：`show variables like 'collation_%';show variables like 'character_set_%';`确认主、从、mycat三方的数据库字符集是否一致，不一致会导致中文乱码的一些问题。<br>
应用登陆账号设置：<br>
`<user name="root">`
                `<property name="password">123456</property>`
                `<property name="schemas">op</property>`
`</user>`
--------------------------------------------------------------
schema.xml：主要配置主从库账号信息，读写分离配置，例如：<br>
`<schema name="op" checkSQLschema="true" sqlMaxLimit="100" dataNode="dn1_op"/><br>`
`<dataNode name="dn1_op" dataHost="dh1_op" database="op" /><br>`
`<dataHost name="dh1_op" maxCon="1000" minCon="10" balance="1"<br>`
                          `writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1"  slaveThreshold="100"><br>`
                `<heartbeat>select user()</heartbeat><br>`
                `<!-- can have multi write hosts --><br>`
                `<writeHost host="138_M1" url="jdbc:mysql://192.168.0.138:3306/" user="t_user1"<br>`
                                   `password="123456"><br>`
                        `<!-- can have multi read hosts --><br>`
                        `<readHost host="23_S1" url="jdbc:mysql://192.168.0.23:3306/" user="t_user1" password="123456" /><br>`
                `</writeHost><br>`
                `<!-- <writeHost host="hostM2" url="localhost:3316" user="root" password="123456"/> --><br>`
`</dataHost><br>`


   