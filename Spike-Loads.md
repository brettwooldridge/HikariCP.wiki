## Welcome To The Jungle
Microbenchmarks are great at measuring performance "in the small"; for example, measuring the performance of individual methods. But even good results do not necessarily translate to macro-scale performance improvements.  Real world access patterns and demand loads often run into deeper, systemic, architectural design issues that cannot be discerned at the micro level.

## Spike Demand
HikariCP has hundreds of thousands of users, in applications facing millions of customers, and so from time to time we are approached with challenges encountered "in the wild".  Recently, one such challenge lead to a deeper investigation, and a ultimately a solution (solved by a one-line code change). The challenge is actually very common: Spike Demand.  However, the ways that pools handle it can be very different.

## The Challenge
Deployment environments are almost infinite in their variety; here is the challenge posed by one of them.

Generally speaking, for the best performance in response to spike demands HikariCP recommends a fixed-size pool.

