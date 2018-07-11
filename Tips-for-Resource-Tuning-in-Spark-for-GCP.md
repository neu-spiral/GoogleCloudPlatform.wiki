# Spark Configuration 
Spark configuration determines the environment, e.g., master, executor memory, etc, that the Spark Context runs in. For a quick introduction and a list of properties that can be set via ```spark-submit``` refer to [here](https://spark.apache.org/docs/latest/configuration.html). Setting these properties will have a crucial effect on your application performance. 

Discussing all of these properties is beyond the scope this wiki; neither it is necessary. However, below I explain the most important properties. I also give some tips for setting them: these are mostly based on my observation and can be erroneous. 

* `master`: master determines the type of cluster your application will run on. For GCP, it is set to `yarn`, does not need to be changed. This means that the application connects to a [yarn](http://hadoop.apache.org/docs/stable/hadoop-yarn/hadoop-yarn-site/YARN.html) cluster. 
* `spark.executor.memory`: Memory allocated to each executor.
* `spark.executor.cores`: The number of cores allocated to each executor. 
* `spark.executor.instances`: Total number of executors. 
* `spark.dynamicAllocation.enabled`: if set to `true`, the cluster dynamically allocates executors. 
 **If this property is set** `true` **the number of executors that you have stipulated might be ignored, therefore set this property to** `false`.
* `spark.yarn.am.memory`: Memory allocated to Yarn ApplicationMaster (AM). Set this to the same value as `spark.executor.memry` because basically ApplicationMaster is the first executor that is created and is in charge of negotiating with Resource Manager for getting resources. Although unlike the rest of executors it will not participate in computations. 
* `spark.driver.memory`: Memory allocated to the driver program, set this to a high value. Note that on GCP driver program runs on the master node. Otherwise, applications crash. 
# Considerations 
In Yarn cluster containers are created based on `spark.executor.instances` property, however in order to have the desired number of containers, `spark.executor.cores`, `spark.executor.memory`, and `spark.yarn.am.memory` must be set according to the actual resources available on the cluster, i.e., number of cores and memory. For example, assume that we have 6 worker machines, s.t., each has 100g of RAM and 64 cores, then if asked for 24 executors with `spark.executor.cores=16,spark.executor.memory=25g` while `spark.yarn.am.memory=60g`, the cluster will not be able to allocate 24 executors. This is becuase the first container, AM, will take 60g (plus some memroy overhead) on one of the machines leaving resources only for one more container to be created on that machine. Moreover, it is a good idea to leav some overhead on each machine. Conisdering this, a better configurations is, `spark.executor.cores=15,spark.executor.memory=20g,spark.yarn.am.memory=20g`. 
 