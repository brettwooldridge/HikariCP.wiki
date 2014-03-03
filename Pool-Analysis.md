What is wrong with other pools?

#### BoneCP


#### Tomcat


#### C3P0


#### Vibur-DBCP
While not well known currently, Vibur is actually one of the better pools out there.  Here is where we think Vibur gets it wrong:

##### Abandoned Statement Handling
The JDBC contract specifies that when a *Connection* is closed, any open *Statements* that have not been closed yet should automatically be closed, otherwise a resource leak on the database server-side could occur.  Only in the case of cached *PreparedStatements* or *CallableStatement* does Vibur perform such resource cleanup.  Even when caching is enabled ordinary *Statement* objects are not tracked for cleanup.  When caching is disabled no *Statements* are tracked at all.

##### Auto-commit Handling
When the connection is configured for ``autocommit=false`` a connection pool should perform a ``rollback()`` operation either when the *Connection* is returned to the pool or before it is taken from the pool.  Unless this is performed, transactions can "bleed" over from one use of the *Connection* to the next.  Vibur does not do this.

When the connection is configured for ``autocommit=false`` a connection pool should perform the test query or ``isValid()`` test within its own transaction, otherwise the query becomes part of the user's transaction.  Vibur does not do this.

##### SQL Warnings
A connection pool should clear SQL warnings via ``Connection.clearWarnings()`` either when the *Connection* is returned to the pool or before it is taken from the pool  Vibur does not do this.

##### Exception Detection
Vibur, like HikariCP and BoneCP, can detect of a SQLException indicates that a connection has been severed.  This is a good thing, but there are two issues.  Vibur's list of detected SQL error codes is more limited than either HikariCP or BoneCP.  Most surprisingly, when Vibur detects that an exception has occurred on one connection, it ejects all connections from the pool, not just the connection that encountered the exception.  Maybe this is "pro-active" but it is also likely to create a stampede of new connections to the database.

