We woudld like to thank [James Pickering](http://blog.trustiv.co.uk/users/james-pickering) for his analysis of HikariCP's ``ConcurrentBag``, which came in our response to his [Battle of the Connection Pools](http://blog.trustiv.co.uk/2014/06/battle-connection-pools) blog post.

We asserted a claim of queueing 'fairness', to which James had reasonable questions about susceptibility to 'barging' behavior by threads.

The following his James' analysis:

***
I had a go at testing the fairness of ConcurrentBag. Turns out fairness is tricky to test - you need some kind of external synchronization to actually gauge fairness, but then you've changed the result by measuring it!

Still, I put together a simple framework to roughly measure the fairness of ConcurrentBag, [which is on GitHub](https://github.com/jamespic/barge). In the test, I included ConcurrentBag, a fair queue from the JVM (ArrayBlockingQueue with fairness enabled), and a hand-rolled queue that was designed to be as unfair as possible without being unrealistic (it's a single element queue, that uses fast-path barging, and JVM synchronized/notify for slow-path acquisition - I thought about implementing a stack-based "queue", but decided it would be a lot of work for no benefit).

The best illustration of fairness seems to be the acquire-time graphs, below:
