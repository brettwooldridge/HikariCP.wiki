Benchmarking is so fundamental to high-performance software engineering it is surprising how many people get it
wrong.

### [Spot the looney](http://youtu.be/z_Nq3xuHkgE) ###
One of the most common mistakes in multi-threaded benchmarking is "jumping the gun" -- i.e. collecting benchmark
data before before all of the threads in the test have started.  The benchmarks for the BoneCP connection pool
suffer from this mistake.

Here is an simplified example of what the mistake looks like:

    public class TestThread implements Runnable {
      public long totalTime;
   
      public void run() {
         long start = System.nanoTime();
         // test some stuff
         this.totalTime = System.nanoTime() - start;
      }
    }
   
    public void runTest() {
       // Start 200 threads
       TestThread[] threads = new TestThread[200];
       for (int i = 0; i < 200; i++) {
          threads[i] = new TestThread();
          Thread t = new Thread(threads[i]);
          t.start()
       }
    
       // Wait for all threads to finish
       for (int i = 0; i < 200; i++) {
          threads[i].join();
       }
    
       // Collect the results
       long[] results = new long[200];
       for (int i = 0; i < 200; i++) {
          results[i] = threads[i].totalTime;
       }
       // ... calculate max/avg/etc.
    }

Looks simple, but it is wrong.  The problem is, starting threads is not particularly fast, especially as the 
system starts getting "loaded" by other threads that have already started.  It is likely that by the time
Thread-73 is just starting, Thread-1 has already completed.  ***If the goal is to stress some component with 200
threads, this design will not accomplish it.***  What you will wind up with is a "sliding window" effect in
which, for example, threads 50-100 are running but threads 1-50 have already completed, and threads 100-200 have
yet to start.

#### The Solution ####
The solution is simple.  You want all threads to start (ie. initialize and become "runnable") but not actually
start to do work.  A ``java.lang.concurrent.CyclicBarrier`` is perfect for this.  Let's see how to use it in
the code above -- only a small change is necessary:

First let's change the TestThread to take a ``CyclicBarrier`` in its constructor.  Additionally, at the top
of the ``run()`` method, we will ``await()`` on that barrier.

    public class TestThread implements Runnable {
      public long totalTime;
      private CyclicBarrier barrier;
   
      public TestThread(CyclicBarrier barrier) {
          this.barrier = barrier;
      }
    
      public void run() {
         barrier.await();
         long start = System.nanoTime();
         // test some stuff
         this.totalTime = System.nanoTime() - start;
      }
    }

Now before we start the threads, we just have to construct the ``CyclicBarrier`` with an initial count that
is equal to the number of threads we're starting, and pass that barrier into each ``TestThread``:

    // Start 200 threads
    TestThread[] threads = new TestThread[200];
    CyclicBarrier barrier = new CyclicBarrier(200);
    for (int i = 0; i < 200; i++) {
       threads[i] = new TestThread(barrier);
       Thread t = new Thread(threads[i]);
       t.start()
    }

Basically what happens is that the loop starts spawning threads, and as each one enters into its own
``run()`` method it enters the ``await()`` call.  The ``await()`` call decrements the barrier by 1, and then
blocks until the barrier reaches 0.  So, when the 200th thread has finally entered the barrier, the count goes
to 0 and... *POW!* ...all threads start running at the "same time" and truly punishes your component under test.
Of course, we all know that with only 4-8 cores the threads are never all actually running, but at least the
benchmarking is not clouded by simultaneous thread launches occuring.

Any "multi-threaded" test short of this is not really testing concurrency in any meaningful way.

It is interesting to note that when 500 threads in the MixBench are started in this way, and then all unleashed
on BoneCP at the same time, scads of ``java.sql.SQLException: Timed out waiting for a free available connection``
messages are emitted.  Even when the timeout is set to 8 seconds.  Luckily this seems to occur during the
JVM "warmup" period and by the time the measurement runs start the pool is populated enough that these errors do
not appear and do not affect the BoneCP results.  Still it is interesting to note, and highlights a bottleneck
somewhere in the BoneCP pool.
