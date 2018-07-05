* ## 环境配置：<br>
>mysql8.0或者mariadb10.0.33 1主2从<br>
>mycat1.6.5<br>
>后台使用springJpa进行架构测试<br>
>mycat官方API:   http://www.mycat.io/

* ## 遇到的问题：
### 1. mycat读写分离配置错误，导致启动失败，主要配置的文件:<br>
`server.xml`：主要是配置项目访问mycat服务的账号信息，系统信息配置、字符、缓存大小、zk切换等一些开关;<br>
需要配置统一字符集设置：
`<system> <property name="charset">utf8</property> ... </system>`<br>
并通过：`show variables like 'collation_%';show variables like 'character_set_%';`确认主、从、mycat三方的数据库字符集是否一致，不一致会导致中文乱码的一些问题。<br>
应用登陆账号设置：<br>
`<user name="root">`<br>
                `<property name="password">123456</property>`<br>
                `<property name="schemas">op</property>`<br>
`</user>`<br>

 `schema.xml`：主要配置主从库账号信息，读写分离配置，例如：<br>
`<schema name="op" checkSQLschema="true" sqlMaxLimit="100" dataNode="dn1_op"/>`<br>
`<dataNode name="dn1_op" dataHost="dh1_op" database="op" />`<br>
`<dataHost name="dh1_op" maxCon="1000" minCon="10" balance="1"`<br>
                          `writeType="0" dbType="mysql" dbDriver="jdbc" switchType="1"  slaveThreshold="100">`<br>
                `<heartbeat>select user()</heartbeat>`<br>
                `<!-- can have multi write hosts -->`<br>
                `<writeHost host="138_M1" url="jdbc:mysql://192.168.0.138:3306/" user="t_user1"`<br>
                                   `password="123456">`<br>
                        `<!-- can have multi read hosts -->`<br>
                        `<readHost host="23_S1" url="jdbc:mysql://192.168.0.23:3306/" user="t_user1" password="***" />`<br>
                `</writeHostbr>`<br>
                `<!-- <writeHost host="hostM2" url="localhost:3316" user="root" password="***"/> -->`<br>
`</dataHost>`<br>

### 2. 配置修改之后可以正常启动mycat第三方客户端可以正常连接，但是应用程序无法连接，一直报mysql连接池初始化不成功，导致enetityManager的bean对象初始化失败，解决办法：<br>
这个问题，其实使用的是mycat默认推荐的连接mysql的驱动类型，<br>
在`server.xml`中：<br>
`<dataHost name="dh2_jt_test" maxCon="1000" minCon="10" balance="1"`<br>
                          `writeType="0" dbType="mysql" dbDriver="native" switchType="1"  slaveThreshold="100">`<br>
                `<heartbeat>select user()</heartbeat>`<br>
                `<writeHost host="138_M1" url="jdbc:mysql://192.168.0.138:3306/" user="t_user1"`<br>
                                   `password="123456">`<br>
                        `<readHost host="23_S1" url="jdbc:mysql://192.168.0.23:3306/" user="t_user1" password="123456" />`<br>
                `</writeHost>`<br>
        `</dataHost>`<br>
把`dbDriver='native'`改为`dbDriver='jdbc'`，并在`${mycatPath}/lib/`中添加mysql驱动包，`mysql-connector-java-8.0.11.jar`，重启mycat就可以了。
![](https://github.com/jt-20180528/pro_document/blob/master/images/mycat%E9%A9%B1%E5%8A%A8%E9%85%8D%E7%BD%AE.png)

### 3. 程序连接时，可能会出现，连接数据库失败，通讯失败，发送给数据库服务器的包没有任何返回，驱动没有接收到任何相应的错误：<br>
检查端口号，连接账户名是否正确，mycat服务器，默认时8066端口。

### 4. 连接成功，出现表不存在或者已存在错误：<br>
检查主从库是否同步正常，登陆从库，`show slave status\G`查看同步情况，同步正常之后再进行重启应用服务。

### 5. 程序当中出现database.tableName不存在的问题：<br>
需要配置`server.xml`中：<br>
`<schema name="op" checkSQLschema="true" sqlMaxLimit="100" dataNode="dn1_op"/>`并把`checkSQLschema="true"`,会解析传过来的sql语句中的库名进行拼接转化查询。

### 6. 在连接mycat时，地址栏配置，导致无法连接的问题：<br>
`url: jdbc:mysql://192.168.0.*:8066/jt_test?useSSL=false`<br>
`username: root1`<br>
`password: ***`<br>
`useSSL=false`,或者是`true`导致的问题，可以随时更改尝试。

### 7. 项目后端使用的springJpa程序启动时,出现无法创建表的问题，导致启动失败：<br>
检查后发现，主库配置的账号，并不具备创建表的权限，因为之前使用的是mysql8.0,赋予账号权限的脚本跟mariadb不一致导致主库账号并没有见表的权限，出现权限问题，使用正确的语句赋予权限刷新或者重启就可以了。

### 8. 主从库没有配置不区分表明大小写设置，导致表找不到的错误：<br>
需要在主从库的`my.cnf`中配置 ：`lower_case_table_names=1`不区分大小写。

### 9. 对接公司项目【spring+springJpa+dubbo】时，出现错误：<br>
`can't fetch sequnce in db,sequnce :T_LOTTERY_NUMBER detail:java.io.UnsupportedEncodingException: unsupported yet`<br>
前提：已经根据官方文档配置了使用数据库主键自增的方式，多次运行发现还会出现上述异常。<br>
通过多次尝试，是因为在配置文件`schema.xml`中设置了`dbDvive="jdbc" `应改为` dbDvive="native"`就可以了，之前没有配置主键自增就无法启动连接，配置了主键自增就可以。<br>
相关主键自增方式的配置地址：https://blog.csdn.net/yelllowcong/article/details/79073608

### 10. 对接公司项目时，调用方法出现错误：<br>
`Out of range value for column ‘id’ at row 1`<br>
是因为在配置文件`server.xml`中：<br>
需要正确配置：`<property name="sequnceHandlerType">1</property>`

### 11. 对接公司项目时，出现错误：<br>
`mycat sequnce err.io.mycat.config.util.ConfigException: can’t find definition for sequence :table`<br>
需要在配置文件：`sequence_db_conf.properties`中配置：`TABLE=dn1`

### 12. 对接公司项目出现的错误，不能执行列明为大写的sql语句，mycat无法识别：<br>
错误详情：<br>
`ERROR druid.sql.Statement - {conn-10006, pstmt-20036} execute error. select id, CONCAT(GAME_ID) as gameId,room_name as roomName,TOPIC as topic, ROOM_CODE as roomCode,BET_MAX as betMax,BET_MIN as betMin,LIMIT_AMOUNT as limitAmount,ODDS as odds from t_room where TENANT_CODE = ? AND available=1 ORDER BY sort DESC`
`com.mysql.jdbc.exceptions.jdbc4.MySQLSyntaxErrorException: can't find table define in schema ODDS schema:op`<br>

解决办法：<br>
设置主从库不区分表明大小写，经测试已经生效，但仅仅在用于表明，列明大写则不识别，经测试是需要在大写的表名前添加数据库名即可，但是经过调试，又可以了,原环境是在mycat server.xml中配置了两个租户，都有同一张表，导致偶尔出现串库的现象，虽然官方文档说，账户对应的逻辑库不会有影响，但是测试中发现还是会有影响，建议多租户中尽量不要配置相同的表，或者直接使用单租户。

### 13. mycat有时对mysql内置函数不能够识别，比如`now();`在sql语句中出现，则认为是未定义的函数，报错不执行。<br>
经查看和尝试，发现是可以执行的，使用sqlyog客户端是没有任何问题的，但是程序中使用的是jdbc方式连接，后来改用native方式就可以了，不会出现这个错误。<br>
修改配置：`server.xml`中：`<dataHost name="dh1_op" maxCon="1000" dbDriver="native">`,把`dbDriver="native"`修改为这个值就可以。

### 14. 查询结果集很大，但是只返回100条记录，发现数据不一致：<br>
经查看是因为在`server.xml`文件中：配置了`<schema name="op" checkSQLschema="false" sqlMaxLimit="100" dataNode="dn1_op">`<br>
`sqlMaxLimit="100"`则过滤了100条记录，如果需要返回所有记录，则刪除掉属性。

### 15. 同一台服务器上安装了多个mysql服务，修改`my.cnf`配置文件的名称，使用`${init.d}/mysql start`启动，导致`show master status;`为空：<br>
如果在同一个liunx上安装多个mysql，并修改了端口号和`my.cnf`名称，则需要使用自定义脚本启动，不能使用官方的启动脚本【有问题】，启动时，指定配置文件，例如：``./mysqld_safe --defaults-file=/etc/my3306-master.cnf &``

### 16. mysql数据库时间不一致，没有建立时间同步服务器，导致select now()的时间跟当前时间不一致：<br>
建立ntp服务器，把主从服务器的时间进行同步即可。