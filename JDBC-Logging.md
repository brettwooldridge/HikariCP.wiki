HikariCP does not inherently include JDBC logging at this time.  This is a conscious decision, not an oversight or undeveloped future roadmap item.  Nearly all major database have a JDBC driver capable of logging on its own.

This wiki page documents how to enable logging for common databases.

### MySQL Connector/J
Example:
```ini
jdbcUrl=jdbc:mysql://localhost:3306/simpsons
dataSource.logger=com.mysql.jdbc.log.StandardLogger
dataSource.logSlowQueries=true
dataSource.dumpQueriesOnException=true
```
A full list of properties is available in the **Debugging/Profiling** section of the [MySQL documentation](https://dev.mysql.com/doc/connector-j/en/connector-j-reference-configuration-properties.html).

### Microsoft SQL Server
Logging for the SQL Server JDBC driver is controlled entirely by logging configuration, and no special configuration of the driver is required to enable it.  The documentation [on this webpage](https://msdn.microsoft.com/en-us/library/ms378517(v=sql.110).aspx) covers all of the logging options available.

This is an example of enabling logging using ``java.util.logging``, but can be extrapolated for other logging frameworks:
```ini
# Specify the handler, the handlers will be installed during VM startup.
handlers= java.util.logging.FileHandler

# Default global logging level.
.level= OFF

# default file output is in user's home directory.
java.util.logging.FileHandler.pattern = %h/java%u.log
java.util.logging.FileHandler.limit = 5000000
java.util.logging.FileHandler.count = 20
java.util.logging.FileHandler.formatter = java.util.logging.SimpleFormatter
java.util.logging.FileHandler.level = FINEST

# Facility specific properties.
com.microsoft.sqlserver.jdbc.SQLServerStatement.level=FINE
```
