The JMX MBean for HikariCP exposes:

* Idle Connection count
* Active Connections (in use)
* Total Connections
* The number of threads waiting for a connection

Note these values are extremely ephemeral and reflect a snapshot in time when measured.  As each statistic is time-sensitive and collected independently, it is possible for values to not "add up" over short periods of time.  Do not base any programmatic decisions based on these values, they are for monitoring purposed only.

These values are visible in a JMX management console such as jconsole.

#### Programmatic access
The MBean is registered with the name:

com.zaxxer.hikari:type=Pool (&lt;poolName>)

where ``poolName`` is a name you can set on the HikariConfig using ``setPoolName("foo")``, for example.

Programatic access goes something like this:

       MBeanServer mBeanServer = ManagementFactory.getPlatformMBeanServer();
       ObjectName poolName = new ObjectName("com.zaxxer.hikari:type=Pool (foo)");
       Integer idleConnections = (Integer) mBeanServer.getAttribute(poolName, "IdleConnections");

The accessible attributes are: ``IdleConnections, ActiveConnections, TotalConnections, ThreadsAwaitingConnection``.

The following properties are also configurable in real-time as the pool is running via a JMX
management console or the MBean.

 * ``acquireIncrement``
 * ``acquireRetries``
 * ``acquireRetryDelay``
 * ``connectionTimeout``
 * ``idleTimeout``
 * ``maxLifetime``
 * ``minimumPoolSize``
 * ``maximumPoolSize``

