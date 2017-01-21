<img width="320" align="left" src="https://github.com/brettwooldridge/HikariCP/wiki/welcome-to-the-jungle.jpg">
Microbenchmarks are great at measuring performance "in the small"; for example, measuring the performance of individual methods. But even good results do not necessarily translate to macro-scale performance improvements.  Real world access patterns and demand loads often run into deeper, systemic, architectural design issues that cannot be discerned at the micro level.

HikariCP has hundreds of thousands of users, so from time to time we are approached with challenges encountered "in the wild".  Recently, one such challenge led to a deeper investigation, and a ultimately a solution (solved by a one-line code change). The challenge is actually very common: Spike Demand.  However, the ways that pools handle it can be very different.

### The Challenge
Deployment environments are almost infinite in their variety; here is the challenge posed by one of them.

The user has an environment where connection creation is expensive, on the order of 150ms; and yet queries typically execute in ~2ms.  Long connection setup times can be the result of various factors, alone or in combination: DNS resolution times, encrypted connections with strong encryption (2048/4096 bit), external authentication, database server load, etc.

Generally speaking, for the best performance in response to spike demands, HikariCP recommends a fixed-size pool. Unfortunately, the user's application is also in an environment where many other applications are connected to the same database, and therefore dynamically-sized pools are desirable -- where idle applications are allowed to give some of up their connections and shrink the pool.  The user is running the application with HikariCP configured as ``minimumIdle=5``.

In this environment, the application has periods of quiet, periods of sustained activity, as well as sudden spikes of requests.  The combination of high connection setup times, a dynamically sized pool requirement, and spike demands is just about the worst case scenario for a connection pool.

The questions ultimately were these:

> * If the pool is sitting idle with 5 connections, and is suddenly hit with 50 requests, what should happen?
> * Why is the pool size growing [so much]?
> * Given that a each new connection is going to take 150ms to establish, and given that each request can ultimately be satisfied in ~2ms, shouldn't even a single one of the idle connections be able to handle all the of the requests in ~100ms anyway?

We thought these were interesting questions, and HikariCP was indeed creating more connections than we expected...

### 3, 2, 1 ... Go!
In order to explore these questions, we built a simulation and started measuring.  The constraints are fairly simple:
 * Connection establishment takes 150ms.
 * Query execution take 2ms.
 * The maximum pool size is 50.
 * The pool should be sitting idle with five (5) connections.

And the simulation is fairly simple:
 * Everything is quiet, and then ... Boom!  50 threads, at once, wanting a connection and to execute a query.
 * Take measurements every 250μs (microseconds).

### Results and Analysis
After running HikariCP through the simulation, ultimately tweaking the code -- that one-line change we mentioned -- and satisfying ourselves that the behavior is as we would wish, we ran a few other pools through the simulation.

#### HikariCP
