Configuring a connection pool is something that developers often get wrong. There are several, possibly counter-intuitive for some, principles that need to be understood when configuring the pool.

#### 10,000 Simultaneous Front-End Users
Imagine that you have a website that while maybe not Facebook-scale still often has 10,000 users making database requests simultaneously -- accounting for some 20,000 transactions per second.  How big should your connection pool be?  You might be surprised that the question is not *how big* but rather *how small*!  Watch this short video from the Oracle Real-World Performance group for an eye-opening demonstration:

<a href="https://www.youtube.com/watch?v=xNDnVOCdvQ0&feature=youtube_gdata_player"><img width="640" src="http://github.com/brettwooldridge/HikariCP/wiki/Oracle_Youtube.png"></a>

{Spoiler Alert} if you didn't watch the video.  You can see from the video that reducing the connection pool size alone, in the absence of any other change, increased the performance by over 10x.  While not shown in the video, we'd wagger a beer that the pool could be reduced further still, maybe by more than half, while retaining the same level of performance.

#### But why?
We seem to have understood in other parts of computing recently that less is more.  Why is it that with only 4-threads an *nginx* web-server can substantially out-perform an *Apache* web-server with 100 processes?  Isn't it obvious if you think back to Computer Science 101?

Even a computer with one CPU core can "simultaneously" support dozens or hundreds of threads.  But we all [should] know that this is merely a trick by the operating system though the magic of *time-slicing*.  In reality, that single core can only execute *one* thread at a time; then the OS switches contexts and that core executes code for another thread, and so on.  It is a basic Law of Computing that given a single CPU resource, executing **A** and **B** sequentially will *always* be faster than executing **A** and **B** "simultaneously" through time-slicing.  Once the number of threads exceeds the number of CPU cores, you're going slower by adding more threads, not faster.

That is almost true...

#### Resources
It is not quite as simple as stated above, but it's close.  There are a few other factors at play.  When we look at what the major bottlenecks for a database are, they can be summarized as three basic categories: *CPU*, *Disk*, *Network*.  We could add *Memory* in there, but compared to *Disk* and *Network* there is at least an order of magnitude or two difference in bandwidth.

If we ignored *Disk* and *Network* it would be simple. On a server with 8 computing cores, setting the number of connections to 8 would provide optimal performance, and anything beyond this would start slowing down due to the overhead of context switching.  But we cannot ignore *Disk* and *Network*.  Databases typically store data on a *Disk*, which traditionally is comprised of spinning plates of metal with read/write heads mounted on a stepper-motor driven arm.  The read/write heads can only been in one place at a time (reading/writing data for a single query) and must "seek" to a new location to read/write data for a different query.  So there is a seek-time cost, and also a rotational cost whereby the disk has to wait for the data to "come around again" on the platter to be read/written.

During this time, the connection/thread is simply "blocked" waiting for the disk.  And it is during this time that the OS could put that CPU resource to better use by executing some more code for another thread.  So, because threads become blocked on disk I/O, we can actually get more work done by having a number of connections/threads that is greater than the number of physical computing cores.

How many more?  We shall see.  The question of how many more also depends on the *disk subsystem*, because newer SSD drives do not have a "seek time" cost or rotational factors to deal with.  Don't be tricked into thinking, "SSDs are *faster* and therefore I can have *more* threads".  That is exactly 180 degrees backwards.  Faster, no seeks, no rotational delays means *less blocking* and therefore *fewer* threads -- closer to core count -- will perform better than more.  More threads only perform better as a whole because blocking creates opportunities for executing.

*Network* is similar do *disk*.  Writing data out over the wire, through the ethernet interface, can also introduce blocking when the send/receive buffers fill up and stall.  A 10-Gig interface is going to stall less than Gigabit ethernet, which will stall less than a 100-megabit.  But network is a 3rd place runner in terms of resource blocking and some people often omit it from their calculations.

