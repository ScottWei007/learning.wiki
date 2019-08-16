# Spark core
##  RDD(resilient distributed dataset)弹性分布式数据集
1. RDD is a  fault-tolerant  collection of elements partitioned across the nodes of the cluster that can be **operated on in parallel**
2. There are two ways to create RDDs: **parallelizing** an existing collection in your driver program, or **referencing** a dataset in an external storage system
3. RDDs support two types of operations: **transformations**, which create a new dataset from an existing one, and **actions**, which return a value to the driver program after running a computation on the dataset.
4. All transformations in Spark are**lazy**, in that they do not compute their results right away. Instead, they just remember the transformations applied to some base dataset (e.g. a file). The transformations are only computed when an action requires a result to be returned to the driver program. 
5. By default, each transformed RDD may be recomputed each time you run an action on it. However, you may also **persist** an RDD in memory using the persist (or cache) method, in which case Spark will keep the elements around on the cluster for much faster access the next time you query it. Spark automatically monitors cache usage on each node and drops out old data partitions in a least-recently-used (LRU) fashion.
6. The **shuffle** is Spark’s mechanism for re-distributing data so that it’s grouped differently across partitions. This typically involves copying data across executors and machines, making the shuffle a complex and costly operation. it involves disk I/O, data serialization, and network I/O.
7. Operations which can cause a shuffle include **repartition** operations like repartition and coalesce, ‘**ByKey** operations (except for counting) like groupByKey and reduceByKey, and **join** operations like cogroup and join.

## shared variables(broadcast variables and accumulators)共享变量
1. it be used in parallel operations, can be shared across tasks, or between tasks and the driver program.
2. Broadcast variables, which can be used to cache a  read-only variable value in memory on all nodes.
3. Spark **actions** are executed through a set of stages, separated by distributed “shuffle” operations. Spark automatically **broadcasts** the common data needed by tasks within each stage.
4. Accumulators are variables that are only “added” to through an associative and commutative operation and can therefore be efficiently supported in parallel. They can be used to implement counters (as in MapReduce) or sums.
5. For accumulator, updates performed inside actions only, Spark guarantees that each task’s update to the accumulator will only be applied once, restarted tasks will not update the value. In transformations, users should be aware of that each task’s update may be applied more than once if tasks or job stages are re-executed.
6. Accumulators do not change the lazy evaluation model of Spark.

# Spark Streaming
## discretized stream or DStream
1. DStream represents a continuous stream of data,  represented as a sequence of RDDs. 
2. Each RDD in a DStream contains data from a certain interval. Any operation applied on a DStream translates to operations on the underlying RDDs.