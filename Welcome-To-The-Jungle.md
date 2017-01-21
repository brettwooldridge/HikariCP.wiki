## Welcome To The Jungle
Microbenchmarks are great at measuring performance "in the small"; for example, measuring the performance of individual methods. But even good results do not necessarily translate to macro-scale performance improvements.  Real world access patterns and demand loads often run into deeper, systemic, architectural design issues that cannot be discerned at the micro level.

## Spike Demand
HikariCP has hundreds of thousands of users, in applications facing millions of customers, and so from time to time we are approached with challenges encountered "in the wild".  Recently, one such challenge led to a deeper investigation, and a ultimately a solution (solved by a one-line code change). The challenge is actually very common: Spike Demand.  However, the ways that pools handle it can be very different.

## The Challenge
Deployment environments are almost infinite in their variety; here is the challenge posed by one of them.

The user has an environment where connection creation is expensive, on the order of 150ms, yet once established, queries typically execute in ~2ms.  Long connection setup times can be the result of various factors: DNS resolution times, encrypted connections with strong encryption (2048/4096 bit), external authentication, etc.

Generally speaking, for the best performance in response to spike demands HikariCP, recommends a fixed-size pool. Unfortunately, the user's application was also in an environment where many applications are connected to the database, and therefore dynamically-sized pools are desirable -- where idle applications are allowed to give up their connections and shrink the pool.

The combination of high connection setup times and a dynamically pool requirement is just about the worst case scenario for a connection pool.

