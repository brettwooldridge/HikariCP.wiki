Here's the scenario.  You've configured your pool (HikariCP or *other*) to timeout on calls to ``DataSource.getConnection()`` after 5 seconds.  Various different pools provide such timeout mechanisms, but getting timeouts right under adverse network conditions is [more difficult than it seems](http://www.cubrid.org/blog/dev-platform/understanding-jdbc-internals-and-timeout-configuration).

```
01:42:772 [main] INFO com.zaxxer.hikari.HikariDataSource - HikariCP pool HikariPool-0 is starting.
01:54:908 [MLog-Init-Reporter] INFO com.mchange.v2.log.MLog - MLog clients using slf4j logging.
01:54:986 [main] INFO com.mchange.v2.c3p0.C3P0Registry - Initializing c3p0-0.9.5-pre8 [built 04-April-2014 04:08:13 -0700; debug? true; trace: 10]
01:55:071 [main] INFO org.vibur.dbcp.ViburDBCPDataSource - Started ViburDBCPDataSource {driverClassName='null', jdbcUrl='jdbc:mysql://192.168.0.114/test', externalDataSource=null, poolInitialSize=5, poolMaxSize=5, poolFair=true, name='1', statementCacheMaxSize=0}
01:56:135 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
01:56:174 [Timer-1] INFO com.mchange.v2.c3p0.impl.AbstractPoolBackedDataSource - Initializing c3p0 pool... com.mchange.v2.c3p0.ComboPooledDataSource [ acquireIncrement -> 1, acquireRetryAttempts -> 30, acquireRetryDelay -> 1000, autoCommitOnClose -> false, automaticTestTable -> null, breakAfterAcquireFailure -> false, checkoutTimeout -> 5000, connectionCustomizerClassName -> null, connectionTesterClassName -> com.mchange.v2.c3p0.impl.DefaultConnectionTester, contextClassLoaderSource -> caller, dataSourceName -> 1hge0z495eqzyt7oitou5|4cc0edeb, debugUnreturnedConnectionStackTraces -> false, description -> null, driverClass -> null, extensions -> {}, factoryClassLocation -> null, forceIgnoreUnresolvedTransactions -> false, forceUseNamedDriverClass -> false, identityToken -> 1hge0z495eqzyt7oitou5|4cc0edeb, idleConnectionTestPeriod -> 0, initialPoolSize -> 5, jdbcUrl -> jdbc:mysql://192.168.0.114/test, maxAdministrativeTaskTime -> 0, maxConnectionAge -> 0, maxIdleTime -> 0, maxIdleTimeExcessConnections -> 0, maxPoolSize -> 5, maxStatements -> 0, maxStatementsPerConnection -> 0, minPoolSize -> 5, numHelperThreads -> 3, preferredTestQuery -> SELECT 1, privilegeSpawnedThreads -> false, properties -> {user=******}, propertyCycle -> 0, statementCacheNumDeferredCloseThreads -> 0, testConnectionOnCheckin -> false, testConnectionOnCheckout -> true, unreturnedConnectionTimeout -> 0, userOverrides -> {}, usesTraditionalReflectiveProxies -> false ]

All pools up and running.  Every 2 seconds getConnection()/close().
01:56:213 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
01:56:232 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
01:56:242 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
01:56:250 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
01:58:137 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
01:58:137 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
01:58:138 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
01:58:138 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
01:58:139 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:00:140 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:00:140 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:00:141 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:00:141 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:00:142 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:02:143 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:02:144 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:02:144 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:02:144 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:02:146 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:04:147 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:04:147 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:04:148 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:04:148 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:04:149 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:06:149 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:06:149 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:06:149 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:06:149 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:06:151 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:08:149 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:08:149 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:08:150 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:08:150 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:08:152 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:10:151 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:10:151 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:10:152 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:10:152 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:10:153 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:12:155 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:12:155 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:12:156 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:12:156 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:12:157 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:14:158 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:14:158 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.
02:14:159 [Timer-0] INFO com.zaxxer.hikari.benchmark.DbDownTest - HikariDataSource got a connection.
02:14:159 [Timer-2] INFO com.zaxxer.hikari.benchmark.DbDownTest - ViburDBCPDataSource got a connection.
02:14:159 [Timer-1] INFO com.zaxxer.hikari.benchmark.DbDownTest - ComboPooledDataSource got a connection.
02:16:159 [Timer-3] INFO com.zaxxer.hikari.benchmark.DbDownTest - BoneCPDataSource got a connection.
02:16:159 [Timer-4] INFO com.zaxxer.hikari.benchmark.DbDownTest - DataSource got a connection.

02:16:180 MySQL server network cable unplugged.

02:21:190 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
02:26:194 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
02:31:197 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
02:36:198 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
Caused by: com.mysql.jdbc.exceptions.jdbc4.CommunicationsException: Communications link failure

The last packet sent successfully to the server was 0 milliseconds ago. The driver has not received any packets from the server.
	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:377)
	at com.mysql.jdbc.SQLError.createCommunicationsException(SQLError.java:1036)
	at com.mysql.jdbc.MysqlIO.<init>(MysqlIO.java:338)
	at com.mysql.jdbc.ConnectionImpl.coreConnect(ConnectionImpl.java:2232)
	at com.mysql.jdbc.ConnectionImpl.connectOneTryOnly(ConnectionImpl.java:2265)
	at com.mysql.jdbc.ConnectionImpl.createNewIO(ConnectionImpl.java:2064)
	at com.mysql.jdbc.ConnectionImpl.<init>(ConnectionImpl.java:790)
	at com.mysql.jdbc.JDBC4Connection.<init>(JDBC4Connection.java:44)
	at sun.reflect.GeneratedConstructorAccessor4.newInstance(Unknown Source)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:377)
	at com.mysql.jdbc.ConnectionImpl.getInstance(ConnectionImpl.java:395)
	at com.mysql.jdbc.NonRegisteringDriver.connect(NonRegisteringDriver.java:325)
	at java.sql.DriverManager.getConnection(DriverManager.java:664)
	at java.sql.DriverManager.getConnection(DriverManager.java:208)
	at com.zaxxer.hikari.util.DriverDataSource.getConnection(DriverDataSource.java:58)
	at com.zaxxer.hikari.util.DriverDataSource.getConnection(DriverDataSource.java:64)
	at com.zaxxer.hikari.pool.HikariPool.addConnection(HikariPool.java:411)
	at com.zaxxer.hikari.pool.HikariPool.lambda$addBagItem$2(HikariPool.java:316)
	at com.zaxxer.hikari.pool.HikariPool$$Lambda$11/877536762.run(Unknown Source)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)
Caused by: java.net.SocketException: Connection attempt exceeded defined timeout.
	at com.mysql.jdbc.StandardSocketFactory.resetLoginTimeCountdown(StandardSocketFactory.java:440)
	at com.mysql.jdbc.StandardSocketFactory.connect(StandardSocketFactory.java:300)
	at com.mysql.jdbc.MysqlIO.<init>(MysqlIO.java:297)
	... 23 more
02:41:200 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
02:46:204 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
Caused by: com.mysql.jdbc.exceptions.jdbc4.CommunicationsException: Communications link failure

The last packet sent successfully to the server was 0 milliseconds ago. The driver has not received any packets from the server.
	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:377)
	at com.mysql.jdbc.SQLError.createCommunicationsException(SQLError.java:1036)
	at com.mysql.jdbc.MysqlIO.<init>(MysqlIO.java:338)
	at com.mysql.jdbc.ConnectionImpl.coreConnect(ConnectionImpl.java:2232)
	at com.mysql.jdbc.ConnectionImpl.connectOneTryOnly(ConnectionImpl.java:2265)
	at com.mysql.jdbc.ConnectionImpl.createNewIO(ConnectionImpl.java:2064)
	at com.mysql.jdbc.ConnectionImpl.<init>(ConnectionImpl.java:790)
	at com.mysql.jdbc.JDBC4Connection.<init>(JDBC4Connection.java:44)
	at sun.reflect.GeneratedConstructorAccessor4.newInstance(Unknown Source)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:377)
	at com.mysql.jdbc.ConnectionImpl.getInstance(ConnectionImpl.java:395)
	at com.mysql.jdbc.NonRegisteringDriver.connect(NonRegisteringDriver.java:325)
	at java.sql.DriverManager.getConnection(DriverManager.java:664)
	at java.sql.DriverManager.getConnection(DriverManager.java:208)
	at com.zaxxer.hikari.util.DriverDataSource.getConnection(DriverDataSource.java:58)
	at com.zaxxer.hikari.util.DriverDataSource.getConnection(DriverDataSource.java:64)
	at com.zaxxer.hikari.pool.HikariPool.addConnection(HikariPool.java:411)
	at com.zaxxer.hikari.pool.HikariPool.lambda$addBagItem$2(HikariPool.java:316)
	at com.zaxxer.hikari.pool.HikariPool$$Lambda$11/877536762.run(Unknown Source)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)
Caused by: java.net.SocketException: Connection attempt exceeded defined timeout.
	at com.mysql.jdbc.StandardSocketFactory.resetLoginTimeCountdown(StandardSocketFactory.java:440)
	at com.mysql.jdbc.StandardSocketFactory.connect(StandardSocketFactory.java:300)
	at com.mysql.jdbc.MysqlIO.<init>(MysqlIO.java:297)
	... 23 more
02:51:206 [Timer-0] WARN com.zaxxer.hikari.benchmark.DbDownTest - Exception getting connection
java.sql.SQLException: Timeout of 5000ms encountered waiting for connection.
	at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:204)
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:94)
	at com.zaxxer.hikari.benchmark.DbDownTest$1MyTask.run(DbDownTest.java:63)
	at java.util.TimerThread.mainLoop(Timer.java:555)
	at java.util.TimerThread.run(Timer.java:505)
Caused by: com.mysql.jdbc.exceptions.jdbc4.CommunicationsException: Communications link failure

The last packet sent successfully to the server was 0 milliseconds ago. The driver has not received any packets from the server.
	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:377)
	at com.mysql.jdbc.SQLError.createCommunicationsException(SQLError.java:1036)
	at com.mysql.jdbc.MysqlIO.<init>(MysqlIO.java:338)
	at com.mysql.jdbc.ConnectionImpl.coreConnect(ConnectionImpl.java:2232)
	at com.mysql.jdbc.ConnectionImpl.connectOneTryOnly(ConnectionImpl.java:2265)
	at com.mysql.jdbc.ConnectionImpl.createNewIO(ConnectionImpl.java:2064)
	at com.mysql.jdbc.ConnectionImpl.<init>(ConnectionImpl.java:790)
	at com.mysql.jdbc.JDBC4Connection.<init>(JDBC4Connection.java:44)
	at sun.reflect.GeneratedConstructorAccessor4.newInstance(Unknown Source)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
	at com.mysql.jdbc.Util.handleNewInstance(Util.java:377)
	at com.mysql.jdbc.ConnectionImpl.getInstance(ConnectionImpl.java:395)
	at com.mysql.jdbc.NonRegisteringDriver.connect(NonRegisteringDriver.java:325)
	at java.sql.DriverManager.getConnection(DriverManager.java:664)
	at java.sql.DriverManager.getConnection(DriverManager.java:208)
	at com.zaxxer.hikari.util.DriverDataSource.getConnection(DriverDataSource.java:58)
	at com.zaxxer.hikari.util.DriverDataSource.getConnection(DriverDataSource.java:64)
	at com.zaxxer.hikari.pool.HikariPool.addConnection(HikariPool.java:411)
	at com.zaxxer.hikari.pool.HikariPool.lambda$addBagItem$2(HikariPool.java:316)
	at com.zaxxer.hikari.pool.HikariPool$$Lambda$11/877536762.run(Unknown Source)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)
Caused by: java.net.SocketException: Connection attempt exceeded defined timeout.
	at com.mysql.jdbc.StandardSocketFactory.resetLoginTimeCountdown(StandardSocketFactory.java:440)
	at com.mysql.jdbc.StandardSocketFactory.connect(StandardSocketFactory.java:300)
	at com.mysql.jdbc.MysqlIO.<init>(MysqlIO.java:297)
	... 23 more
```