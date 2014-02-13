#### Connection Testing
One example of *subjective* incorrectness is that BoneCP does not test a ``Connection`` immediately
before dispatching it from the pool by default.  In our opinion, this one "flaw" (or "feature") alone renders
BoneCP unsuitable for Production use if configured in this way.  It was actually the motivating factor to create
HikariCP.  The number one responsibility of a connection pool is to **not** give out possibly bad connections.
Of course there are no guarantees, and the connection could drop in the few tens of microseconds between the
test and its use in your code, but it is much more reliable than testing once a minute or only when a
SQLException has already occurred.

BoneCP may claim that testing a connection on dispatch from the pool negatively impacts performance.
However, not doing so negatively impacts reliability.  Addtionatlly, HikariCP supports the JDBC4 
``Connection.isValid()`` API, which for many drivers provides a fast non-query based aliveness test.
Regardless, it will always test a connection just before handing it to you.  Add to that the fact that the
ratio of getConnection() calls to other JDBC calls is extremely small you you'll find that at an application
level there is no measurable cost.

#### Statement Closing
The Tomcat pool does not close ``Statement`` objects when the ``Connection`` is closed.  This is a violation
of the contract specified for ``Connection``.  Tomcat provides an interceptor that claims to be a
"Statement finalizer" to accomplish this task.  It can be configured like so:

    pool.setJdbcInterceptors("StatementFinalizer");

However, even this solution is flawed.  It uses a collection of ``WeakReferences`` to track open ``Statements``.
What this means is that under GC-pressure, statements that are abandoned by the user unclosed can be garbage
collected before the ``StatementFinalizer`` has a chance to close them.  Because this bug will only be
exhibited under GC-pressure, this could be an extremely subtle and difficult resource leak to track down.  I
pity the engineer tasked with trying to find it.

#### Connection.isValid()
We could probably pick out half a dozen issues poking though other connection pool code, but we'll just raise
this example here of where some pools get it wrong.

Some other connection pools perform a "closed" check inside of this method before delegating to the underlying
connection and throw a ``SQLException`` if the connection is closed.  That is not the contract of this method.
If the connection is closed, this method should return ``false`` and should __not__ throw an exception.

According to the JavaDoc, "Returns true if the connection has not been closed and is still valid...false otherwise".

One of many places HikariCP gets it right.