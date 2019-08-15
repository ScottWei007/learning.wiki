# spark
##  RDD(resilient distributed dataset弹性分布式数据集)
1. RDD is a  fault-tolerant  collection of elements partitioned across the nodes of the cluster that can be **operated on in parallel**
2. Users may also ask Spark to persist an RDD in memory，allowing it to be reused
3. There are two ways to create RDDs: parallelizing an existing collection in your driver program, or referencing a dataset in an external storage system

## shared variables(broadcast variables and accumulators)
1. it be used in parallel operations, can be shared across tasks, or between tasks and the driver program
2. broadcast variables, which can be used to cache a value in memory on all nodes
3. accumulators are variables that are only “added” to, such as counters and sums