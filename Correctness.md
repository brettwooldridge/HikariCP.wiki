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

#### Wrapping
Java 6 introduced the ``java.sql.Wrapper`` interface, and it seems many connection pools get it wrong.  By "get it wrong" we mean that implementations, as often as not, simply pass the call through to their delegate.  This is a violation of the very thing the *Wrapper* interface was meant to enforce.

If a connection pool "wraps" a ``java.sql.Statement`` with its own class and delegates most of the methods, it is by definition a "Wrapper".  This is what a bad implementation looks like:

    public class BadStatementWrapper implements java.sql.Statement {
       ...
       public boolean isWrapperFor(Class<?> iface) throws SQLException {
           return this.statementDelegate.isWrapperFor(iface);
       }
    }

This is going to delegate the wrapper check to the underlying Statement, which is surely to answer ``false`` -- indicating that *it* is not a *Wrapper*.  And it is true, of course, but not the intent.  The user is invoking this on the ``BadStatementWrapper``, which *is* a freakin' *Wrapper*, and this method should return ``true``.

Similarly, ``unwrap(Class<T> iface)`` should return the *delegate* in the case above, but in many (most?) connection pools will not, because in the same brain dead way as ``isWrapperFor()`` they mistakenly delegate the call.

HikariCP does it correctly.
