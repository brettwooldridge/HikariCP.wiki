#### ResultSet
Sometimes "correctness" is objective, and sometimes it is subjective.  One example of
objective *incorrectness* in BoneCP is ``ResultSet`` handling.  Connection pools need to
wrap the underlying ``Connection``, ``Statement``, ``CallableStatement``, and
``PreparedStatement``, and ``ResultSet`` classes.  However, BoneCP does not wrap ResultSet.

``ResultSet`` *must* be wrapped, because ``ResultSet.getStatement()`` *must* return the
same ``Statement`` that generated it (the **wrapped** one), not the **underlying** ``Statement``.
Hibernate 4.3 for one [relies on this semantic](http://jira.codehaus.org/browse/BTM-126).

HikariCP, like BoneCP, traps SQLException when it is thrown to inspect for specific SQLSTATE codes that
indicate that a connection was severed or dropped.  In these cases, the connection associated with the
Statement is ejected from the pool.  However, because BoneCP does not wrap ``ResultSet`` it cannot detect
connection errors occurring on these objects.  This is particularly critical for BoneCP, because BoneCP
does not check connection validity upon ``getConnection()`` but instead relies on both this exception check
and a background thread.  The inability to detect a connection failure in ResultSet interaction can result
in an invalid connection being allowed back into the pool and possibly dispatched to an awaiting client.

If BoneCP were to wrap ResultSet, which comprises 20,100,000 of the 60,702,000 operations in the
MixedBench benchmark, its performance numbers would be poorer.  Take note that HikariCP *does* properly wrap
ResultSet and still puts up insane benchmark numbers.

#### Connection Testing
One example of *subjective* incorrectness is that BoneCP does not test a ``Connection`` immediately
before dispatching it from the pool.  In our opinion, this one "flaw" (or "feature") alone renders BoneCP
unsuitable for Production use.  The number one responsibility of a connection pool is to **not** give 
out possibly bad connections.  Of course there are no guarantees, and the connection could drop in the
few tens of microseconds between the test and its use in your code, but it is much more reliable than
testing once a minute or only when a SQLException has already occurred.

BoneCP may claim that testing a connection on dispatch from the pool negatively impacts performance.
However, not doing so negatively impacts reliability.  Addtionatlly, HikariCP supports the JDBC4 
``Connection.isValid()`` API, which for many drivers provides a fast non-query based aliveness test.
Regardless, it will always test a connection just microseconds before handing it to you.  Add to that
the fact that the ratio of getConnection() calls to other JDBC calls is extremely small you you'll find
that at an application level there is no measurable cost.

#### Connection.isValid()
We could probably pick out half a dozen issues poking though other connection pool code, but we'll just raise
this example here of where some pools get it wrong.

Some other connection pools perform a "closed" check inside of this method before delegating to the underlying
connection and throw a ``SQLException`` if the connection is closed.  That is not the contract of this method.
If the connection is closed, this method should return ``false`` and should __not__ throw an exception.

According to the JavaDoc, "Returns true if the connection has not been closed and is still valid...false otherwise".

One of many places HikariCP gets it right.
