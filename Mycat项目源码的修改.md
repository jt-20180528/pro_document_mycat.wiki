* ## 环境配置：
> 1. 使用Mycat1.6.5-release版本，集成项目测试;<br>
> 2. 数据库使用mariadb-10.0.22版本，1主1从架构，数据库维持主从复制;<br>
> 3. mycat配置了分库分表，和全局表

* ## 为什么只能选择修改源码：
> 因为项目中有一个特殊sql，需要使用mycat注解，但是项目使用的springJPA+阿里的数据库连接池，<br>
导致这条sql添加了注解之后认为是不正确的语法,只能修改mycat源码。

* ## mycat中sql的调用结构：
1. mycat项目启动类：MycatStartup：main()
2. 逻辑调用组织图：
![](https://github.com/jt-20180528/pro_document/blob/master/images/001.png)

* ## mycat具体调用类、方法入口：
![](https://github.com/jt-20180528/pro_document/blob/master/images/002.png)

![](https://github.com/jt-20180528/pro_document/blob/master/images/003.png)
* ## 解决此类问题比较好的方法：
1. 1是上图的方式，但是这种不够好，因为如果动了表明就也要修改这个方法;
2. 2是直接在sql中添加一个特殊字段，mycat跟判断是否有这个字段如果有则把其值作为注解进行重新组织，更灵活。

* ## 修改源码需要注意的地方：
1. 进入mycat的源码github下载;
2. 切换分支：git checkout remotes/origin/1.6
3. 切换到1.6.5-release tag：git tag 1.6.5-RELEASE
4. 使用idea开发工具打开mycat-server,并在项目根目录建立conf文件夹
5. 第一次打开会去项目配置的私服中心下载包，但是我试过了，这个私服无法访问，所以注解掉私服代码，使用默认的私服地址，前提是也为下你过目指定了相应的maven路径。
6. 找到MycatStartup类，main方法启动，然后修改项目连接地址，进行debug调试。
7. 修改完毕直接打包就行，找出项目包直接替换mycat服务中的包，重启ok.