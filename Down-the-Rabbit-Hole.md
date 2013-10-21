#### We're in your bytecodez ####
In order to make HikariCP as fast as it is, we went down to bytecode-level engineering.  We pulled out every
trick we know to help the JIT help you.  We tried to limit key routines to less then the JIT inline-threshold,
we chased down and eliminated as many ``invokeinterface`` or ``invokespecial`` bytecode operations as
possible, flattened inheritance hierarchies, shadowed member variables, eliminated casts. Trusting no one, we
dissected the JVM classes we used and finding them wanting replaced where necessary. We studied operating
system thread schedulers and JIT compiler output. We think it shows in our results. But like rust, we never
sleep; there are still a few unexplored paths we intend to go down in the future.

There is not only beauty in simplicity, but if done right, speed.

#### Javassist-generated Delegates ####
Pretty much every connection pool, dare we say every pool available, has to "wrap" your real ``Connection``,
``Statement``, ``PreparedStatement``, etc. instances and intercept methods like ``close()`` so that the
``Connection`` isn't actually closed but instead is returned to the pool.  ``Statement`` and it's subclasses
must be wrapped, and ``SQLException`` caught and inspected to see if the exception reflects a disconnection
that warrants ejecting the ``Connection`` from the pool.

What this means is "delegation".  The ``Connection`` wrapper cares about intercepting ``close()`` or
``execute(sql)`` for example, but for almost all of the other methods of ``Connection`` it simply delegates.  Something like:

    public Clob createClob() {
       return delegate.createClob();
    }

The first iteration of HikariCP also did this, and it still provides a "fallback" mode.  An interface like
``PreparedStatement`` contains some 50+ methods, only 4 of which we are interested in intercepting.  Rather
than creating a wrapper class that has 50+ "delegate" methods like the above, we use *Javassist* to generate
all of the delegate methods.  While this provides no inherent performance increase, it means that our
"proxy" (wrapper) class only need contain the overridden methods.  The ``Statement`` proxy class in HikariCP
is only ~130 lines of code including comments, compared to 1100+ lines of code in other pools.  This 
approach is in keeping with our *minimalist* ethos.

Our delegates perform quite admirably:

| Pool     |  Med (ms) |  Avg (ms) |  Max (ms) |
| -------- | ---------:| ---------:| ---------:|
| BoneCP   | 5049      | 3249      | 6929      |
| HikariCP | 13        | 11        | 58        |

And yet. Looking at bytecode for all of the delegate methods, with their ``getfield``, ``checkcast``, and
``invokeinterface`` op codes really touched our nerve.  Is it possible to ***go faster***?

**Can we actually eliminate *delegation* itself?**

-----------------------------------------------------------------

#### Full-on Insanity ####
    "I've always been mad, I know I've been mad,
    like the most of us,
    very hard to explain why you're mad,
    even if you're not mad..." 
                           - Pink Floyd

But how?  How could we eliminate delegation and still intercept the methods we need?  Even more, we need to
wrap every "delegate" method with a ``try..catch`` to interrogate SQLExceptions, which is actually interception
now isn't it?

In order to eliminate delegation the user needs to run against the "bare metal" of their driver classes, yet we
still need to intercept methods and wrap them with exception handlers. We were already using *Javassist* to
generate our classes for delegation. **Why not use *Javassist* to inject our code directly into the driver's
classes?**

However, the classes must be altered before they are loaded ... because convincing the JVM to reload classes is
no trivial task.  The answer lay in ``java.lang.instrument``. We built an instrumentation "agent" that 
"instruments" the driver classes on the fly as they are loaded, injecting our code into them.  The instrumentation
agent is dynamically loaded and unloaded so that it doesn't spend time inspecting classes that have nothing to
do with JDBC and no need for instrumentation.

##### Pure Gold #####
As slim as our "delegate" proxies are, there is still a fair amount of code, especially in the ``Connection``
proxy. The prospect of "inlining" the bytecode, or worse, source code into the instrumentation code had a bad
smell about it. We've already written the intercept code once in our proxies, can't we just use that somehow?
But the code is in *our* classes, not in the target driver's classes.

This is where we think code can sometimes become art. We created an annotation ``@HikariInject``, and with it we
annotate all of the fields and methods in the existing proxy classes. The instrumentation agent inspects our
proxy classes, and injects fields or methods tagged with ``@HikariInject`` into the target driver class -- with
some special logic for handling collisions. The pure gold is, the exact same class code that is used in
"delegation" mode is the same exact class code that is used in "instrumentation" mode.

The instrumenter is extremely robust, but if there is any kind of failure injecting the code, HikariCP drops
back to delegation mode (and logs a message to that effect). Injection takes place at pool startup time, and
typically takes only about 200ms.

The result of this is:

| Pool     |  Med (ms) |  Avg (ms) |  Max (ms) |
| -------- | ---------:| ---------:| ---------:|
| BoneCP   | 5049      | 3249      | 6929      |
| HikariCP | 8         | 7         | 13        |

While going from *13ms* (delegates) to *8ms* (instrumentation) may not seem like much, it represents a 40%
improvement.

#### Can we go faster? ####
We don't know. Our original goal when moving from delegates to instrumentation was to reach sub-millisecond
times for 60+ million JDBC API invocations. We continue to poke at the problem, it keeps us up at night, but
for now we are satisfied with our numbers.
