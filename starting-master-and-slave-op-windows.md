Open admin terminal and type:

`cd %SPARK_HOME%`

then go one up with cd .. , then

`bin\spark-class2.cmd org.apache.spark.deploy.master.Master`

to run the Master and

`bin\spark-class2.cmd org.apache.spark.deploy.worker.Worker spark://YOUR_IP_ADDRESS:7077`

for the Slave(s)
