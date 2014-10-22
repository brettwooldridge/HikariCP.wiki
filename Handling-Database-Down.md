Here's the scenario.  You've configured your pool (HikariCP or *other*) to timeout on calls to ``DataSource.getConnection()`` after 5 seconds.  A *connection timeout* is a *contract* between you and the pool; your application should get a connection within the specified time, or get an exception.  Various different pools provide such timeout mechanisms, but getting timeouts right under adverse network conditions is [more difficult than it seems](http://www.cubrid.org/blog/dev-platform/understanding-jdbc-internals-and-timeout-configuration).

We setup a test that configures 5 pools (HikariCP, BoneCP, C3P0, Tomcat, Vibur) against a remote MySQL server.  Every 2 seconds ``getConnection()`` is called, a query is executed, and then the connection is closed (returned to the pool).

Each pool is configured (where possible) to validate connections on check-out with a validation query:

| Pool     |     Validation Enablement           |
| -------- | --------- |
| HikariCP | default       |
| Tomcat   | setTestOnBorrow(true) |
| C3P0     | setTestConnectionOnCheckout(true) |
| BoneCP   | not available |
| Vibur    | not available |

Pool timeouts configured as follows:

| Pool     |     Timeout           |
| -------- | --------- |
| HikariCP | setConnectionTimeout(5000)       |
| Tomcat   | setMaxWait(5000) + setValidationQueryTimeout(5) |
| C3P0     | setCheckoutTimeout(5000) |
| BoneCP   | setConnectionTimeoutInMs(5000) |
| Vibur    | setConnectionTimeoutInMs(5000) |

Test run:
```
27:36:461 [main] INFO HikariDataSource - HikariCP pool HikariPool-0 is starting.
27:36:810 [MLog-Init-Reporter] INFO MLog - MLog clients using slf4j logging.
27:36:890 [main] INFO C3P0Registry - Initializing c3p0-0.9.5-pre8 [built 04-April-2014 04:08:13 -0700; debug? true; trace: 10]
27:36:979 [main] INFO ViburDBCPDataSource - Started ViburDBCPDataSource {driverClassName='null', jdbcUrl='jdbc:mysql://192.168.0.114/test', externalDataSource=null, poolInitialSize=5, poolMaxSize=5, poolFair=true, name='1', statementCacheMaxSize=0}
27:42:049 [Timer-0] INFO DbDownTest - HikariDataSource got a connection.
27:42:081 [Timer-1] INFO AbstractPoolBackedDataSource - Initializing c3p0 pool... com.mchange.v2.c3p0.ComboPooledDataSource [ acquireIncrement -> 1, acquireRetryAttempts -> 0, acquireRetryDelay -> 1000, autoCommitOnClose -> false, automaticTestTable -> null, breakAfterAcquireFailure -> true, checkoutTimeout -> 5000, connectionCustomizerClassName -> null, connectionTesterClassName -> com.mchange.v2.c3p0.impl.DefaultConnectionTester, contextClassLoaderSource -> caller, dataSourceName -> 1hge0z495f0hnnua0behg|7823a2f9, debugUnreturnedConnectionStackTraces -> false, description -> null, driverClass -> null, extensions -> {}, factoryClassLocation -> null, forceIgnoreUnresolvedTransactions -> false, forceUseNamedDriverClass -> false, identityToken -> 1hge0z495f0hnnua0behg|7823a2f9, idleConnectionTestPeriod -> 0, initialPoolSize -> 5, jdbcUrl -> jdbc:mysql://192.168.0.114/test, maxAdministrativeTaskTime -> 0, maxConnectionAge -> 0, maxIdleTime -> 0, maxIdleTimeExcessConnections -> 0, maxPoolSize -> 5, maxStatements -> 0, maxStatementsPerConnection -> 0, minPoolSize -> 5, numHelperThreads -> 3, preferredTestQuery -> SELECT 1, privilegeSpawnedThreads -> false, properties -> {user=******}, propertyCycle -> 0, statementCacheNumDeferredCloseThreads -> 0, testConnectionOnCheckin -> false, testConnectionOnCheckout -> true, unreturnedConnectionTimeout -> 0, userOverrides -> {}, usesTraditionalReflectiveProxies -> false ]
27:42:120 [Timer-4] INFO DbDownTest - DataSource got a connection.
27:42:143 [Timer-1] INFO DbDownTest - ComboPooledDataSource got a connection.
27:42:151 [Timer-3] INFO DbDownTest - BoneCPDataSource got a connection.
27:42:170 [Timer-2] INFO DbDownTest - ViburDBCPDataSource got a connection.
27:44:046 [Timer-3] INFO DbDownTest - BoneCPDataSource got a connection.
27:44:046 [Timer-2] INFO DbDownTest - ViburDBCPDataSource got a connection.
27:44:046 [Timer-4] INFO DbDownTest - DataSource got a connection.
27:44:047 [Timer-1] INFO DbDownTest - ComboPooledDataSource got a connection.
27:44:047 [Timer-0] INFO DbDownTest - HikariDataSource got a connection.
27:46:049 [Timer-3] INFO DbDownTest - BoneCPDataSource got a connection.
27:46:049 [Timer-2] INFO DbDownTest - ViburDBCPDataSource got a connection.
27:46:049 [Timer-4] INFO DbDownTest - DataSource got a connection.
27:46:051 [Timer-0] INFO DbDownTest - HikariDataSource got a connection.
27:46:051 [Timer-1] INFO DbDownTest - ComboPooledDataSource got a connection.
27:48:053 [Timer-4] INFO DbDownTest - DataSource got a connection.
27:48:054 [Timer-1] INFO DbDownTest - ComboPooledDataSource got a connection.
27:48:054 [Timer-3] INFO DbDownTest - BoneCPDataSource got a connection.
27:48:054 [Timer-2] INFO DbDownTest - ViburDBCPDataSource got a connection.
27:48:055 [Timer-0] INFO DbDownTest - HikariDataSource got a connection.
```
<sup>1</sup><sub>Note ``DataSource`` above is the class name of the Tomcat DataSource, ``ComboPooledDataSource `` is C3P0</sub>

All pools are running without issue.

*At this instant (``27:49:000``) the MySQL server network cable is disconnected.* The next execution for each pool should be at ~``27:50:000``.

We expect every pool to fail within their configured timeout (5 seconds).  Here is what happens:
```
27:50:057 [Timer-4] INFO DbDownTest - DataSource got a connection.
27:50:057 [Timer-3] INFO DbDownTest - BoneCPDataSource got a connection.
27:50:057 [Timer-2] INFO DbDownTest - ViburDBCPDataSource got a connection.
27:55:085 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:00:090 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:05:093 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:10:098 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:15:103 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:20:108 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:25:112 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:30:117 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
28:35:119 [Timer-0] ERROR DbDownTest - HikariDataSource Exception getting connection: Timeout of 5000ms encountered waiting for connection.
```
#### What is going on?
**HikariCP** starts throwing SQLExceptions reflecting a timeout exceeding 5 seconds (5000ms) on the mark.

**C3P0** is never heard from again.  The execution of the validation query is stuck due to unacknowledged TCP traffic.  The connection timeout has no effect.

**Tomcat** returns a connection seemingly ignoring ``setTestOnBorrow(true)`` as the validation query could not possibly succeed.  Subsequently, the SQL Statement run on the (bad) connection by the test harness never returns (due to unacknowledged TCP).  A *query timeout* could mitigate the latter, but query timeouts are typically much longer than *connection acquisition* timeouts and the application thread will be blocked until it occurs.

**BoneCP** returns a connection, but because it does not support validation on checkout this is expected.  It also makes the ``setConnectionTimeoutInMs(5000)`` call useless for handling network outages.  This method is only useful if the pool is "alive" but oversubscribed.  Like Tomcat the SQL Statement run on the (bad) connection by the test harness never returns (due to unacknowledged TCP).

**Vibur** returns a connection, but like BoneCP as it does not appear to support validation on checkout this is expected.  And like BoneCP and Tomcat, the SQL Statement run on the (bad) connection by the test harness never returns (due to unacknowledged TCP).

#### What about the MySQL *socketTimeout* property?
