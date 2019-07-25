HikariCP is designed to recover from database restart or network partition events.  However, the pool can only do so for connections currently under its control.  Once a connection is "out" of the pool, borrowed by the application, HikariCP is largely powerless to ensure rapid recovery.

### Unacknowledged TCP
The reason that HikariCP is powerless to recover connections that are out of the pool is due to unacknowledged TCP traffic.  TCP is a synchronous communication scheme that requires "handshaking" from both sides of the connection as packets are exchanged (``SYN`` and ``ACK`` packets).

When TCP communication is abruptly interrupted, the client *or* server can be left awaiting the acknowledgement of a packet that will never come.  The connection is therefore "stuck", until an operating system level TCP timeout occurs.  This can be as long as several hours, depending on the operating system TCP stack tuning.

### TCP Timeouts
In order to avoid this condition, it is imperative that the application configures the driver-level TCP *socket timeout*.  Each driver differs in how this timeout is set, but nearly all drivers support it.

HikariCP *recommends* that the driver-level socket timeout be set to (at least) 2-3x the longest running SQL transaction, or 30 seconds, whichever is longer.  However, your own recovery time targets should determine the appropriate timeout for your application.

See the specific database sections below for some common configurations.

### DNS Caching
Another impediment to recovery can be DNS caching performed by the JVM, or the operating system itself.  For example, if the hostname of the database remains constant, but the IP address may change during recovery, a DNS cache can interfere with recovery by returning a stale address.

See [this page](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/java-dg-jvm-ttl.html), whose content is applicable across *all* databases.

### PostgreSQL
The PostgreSQL database driver supports socket time outs via the ``socketTimeout`` property.  See [this page](https://jdbc.postgresql.org/documentation/94/connect.html) for relevant information.

### MySQL
The MySQL database driver (Connector/J) supports socket time outs via the ``socketTimeout`` property.  See [this page](https://dev.mysql.com/doc/connector-j/5.1/en/connector-j-reference-configuration-properties.html) for relevant information.

### SQL Server
The [Microsoft SQL Server driver](https://github.com/Microsoft/mssql-jdbc) supports socket time outs via the ``socketTimeout`` property.  See [this page](https://github.com/Microsoft/mssql-jdbc/wiki/SocketTimout) for relevant information.
