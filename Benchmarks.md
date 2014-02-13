#### Performance ####
Let's look at some performance numbers.  HikariCP was only compared to Tomcat and BoneCP because, really,
DBCP and C3P0 blew up starting the benchmark.  We would have run the BoneCP benchmarks but their 
[methodolgy is flawed](https://github.com/brettwooldridge/HikariCP/wiki/Measurement-Error) so we wrote our own.

##### MixedBench #####
This is the so called "Mixed" benchmark, and it executes a representative array of JDBC
operations in a realistic mix.  Take a quick look at the core work of the test:

```java
for (int i = 0; i < iter; i++) {
    for (int j = 0; j < 100; j++) {
        Connection connection = ds.getConnection();
        PreparedStatement statement = connection.prepareStatement("INSERT INTO test (column) VALUES (?)");
        for (int k = 0; k < 100; k++) {
            statement.setInt(1, i);
            statement.setInt(1, j);
            statement.setInt(1, k);
            statement.addBatch();
        }
        statement.executeBatch();

        statement = connection.prepareStatement("SELECT * FROM test WHERE foo=?");
        ResultSet resultSet = statement.executeQuery();
        for (int k = 0; k < 100; k++) {
            resultSet.next();
            localCounter += resultSet.getInt(1); // ensures the JIT doesn't optimize this loop away
        }

        connection.close();
    }
}
```

A breakdown of the mix operations is:

| Operation                            | Invocations |
| ------------------------------------ | -----------:|
| DataSource.getConnection()           | 1000        |
| PreparedStatement.prepareStatement() | 200,000     |
| PreparedStatement.setInt()           | 30,000,000  |
| PreparedStatement.addBatch()         | 10,000,000  |
| PreparedStatement.executeBatch()     | 100,000     |
| PreparedStatement.executeQuery()     | 100,000     |
| PreparedStatement.close()            | 200,000     |
| ResultSet.next()                     | 10,000,000  |
| ResultSet.getInt()                   | 10,000,000  |
| ResultSet.close()                    | 100,000     |
| Connection.close()                   | 1000        |

We think *median* is the number to pay attention to, rather than average (which can get skewed).  *Median*
meaning 50% of the iterations were slower, 50% were faster.  200 threads were started, and the underlying connection pool contained 50 connections.  Measurements taken in *nanoseconds* and converted to *milliseconds*.

| Pool     |  Med (ms) |  Avg (ms) |  Max (ms) |
| -------- | ---------:| ---------:| ---------:|
| BoneCP   | 17125     | 16956     | 17302     |
| HikariCP | 7865      | 6182      | 9237      |

The JVM JIT was "warmed up" with two runs, then 4 runs were made from which the run with the lowest median
time was chosen.  Running the JVM with -XX:+PrintCompilation shows that 99% of the JIT compilation is occurring
in the warm up runs.

The benchmark was run using a stub (nop) implementation of an underlying DataSource, Connection,
PreparedStatement, and ResultSet, so the driver was taken completely out of the equation so that the
performance and overhead of the pools themselves could be measured.  Care was taken to ensure that the JIT
does not eliminate or "optimize away" the stub code.

The test was performed on an Intel Core i7 (3770) 3.4GHz iMac, MacOS X 10.8, 32GB RAM.  The
JVM benchmark was run with:
    ``-server -XX:+UseParallelGC -Xms128m -Xmx256m -Xss256k``

The benchmark is available in the ``src/test/java`` folder in the package ``com.zaxxer.hikari.performance``
in a main class called [Benchmark1](https://github.com/brettwooldridge/HikariCP/blob/dev/src/test/java/com/zaxxer/hikari/performance/Benchmark1.java), and can be run from the base project directory with the 'benchmark'
shell script (MacOS X and Linux).

Curious about how we do it?  See [here](https://github.com/brettwooldridge/HikariCP/wiki/Down-the-Rabbit-Hole).