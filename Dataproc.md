# Dataproc 
Cloud Dataproc is a fast, easy-to-use, fully-managed cloud service for running Apache Spark and Apache Hadoop clusters in a simpler, more cost-efficient way. Operations that used to take hours or days take seconds or minutes instead, and you pay only for the resources you use (with per-second billing). Cloud Dataproc also easily integrates with other Google Cloud Platform (GCP) services, giving you a powerful and complete platform for data processing, analytics and machine learning.
* [Creating a Cluster](Dataproc#creating-a-cluster)
* [Running a pyspark Job](Dataproc#running-a-pyspark-job)
* [Deleting a Cluster](Dataproc#deleting-a-cluster)
* [Tips for Resource Tuning in Spark for GCP](Tips-for-Resource-Tuning-in-Spark-for-GCP)

# Creating a Cluster
A cluster can be easily created via command-line (do not copy and paste!):
```
gcloud dataproc clusters create <clsuter-name> --num-workers=2 --worker-machine-type=n1-standard-1 --master-machine-type=n1-standard-1 --initialization-actions   gs://dataproc-initialization-actions/conda/bootstrap-conda.sh,gs://dataproc-initialization-actions/conda/install-conda-env.sh,gs://<your-bucket>/install_cvxopt.sh  --metadata=MINICONDA_VARIANT=2
```
Here, I pass some initialization scripts to install cvxopt and numpy packages on the cluster. `bootstrap-conda.sh` and `install-conda-env.sh` install conda and `install_cvxopt.sh` which is:
```bash
#!/bin/bash

sudo /opt/conda/bin/conda  install -c conda-forge cvxopt
sudo /opt/conda/bin/conda  install -c anaconda numpy
```
installs the packages via conda. 

Also, the workers and master machine types are set to n1-standard-1, which has 1 CPU and 3.75 GB of RAM. For information about machine types and their pricing, please refer to [here](https://cloud.google.com/dataproc/pricing). 
# Running a pyspark Job
Now that the cluster is up and running, we can run jobs on it. There are two ways to do this from your local host machine or from the master node. 
## Running a pyspark Job from Local Node:
Got to the directory, where your code exists, run the code vi command line:
```
gcloud dataproc jobs submit pyspark <main-code>.py  --cluster=<your cluster> --py-files "helper-file1.py,helper-file2.py,helper-file3.py" -- <job args>
``` 
## Running a pyspark job from Maser:
Connect to the master node:
```
gcloud compute ssh <cluster name>-m
```
Then, you can run jobs via `spark-submit`. 

*This paragraph needs further research!* 
There are two ways to write output. First, is writing an RDD to buckets, it can be done via `RDD.saveAsTextFile("gs://<bucket name>/path/to/RDD")`. The second way is writing a file, which is not distributed, e.g., log files. It can be saved on the master node. For example:
```python
f = open('/home/<USER NAME>/myjob.log','w')
f.write("BlahBlahBlah")
f.close()
```
__Note that you should first log in to the master node so that it creates the home directory!__. Finally, you need to transfer the desired fles from master node to buckets, which can be done via `gsutil`. __Note that this command does not work with the installed python!__ You should the follwing:
```
env CLOUDSDK_PYTHON=/usr/bin/python gsutil cp /home/<USER NAME>/myjob.log  gs://<bucket name>/path/to/logfile
```
# Deleting a Cluster
A cluster can be deleted both from GUI and command line. To delete a cluster, on command line type:
```
gcloud dataproc clusters delete  <cluster-name>
```