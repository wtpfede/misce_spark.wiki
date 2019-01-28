Open admin terminal and type :

`cd %SPARK_HOME%`

then go one up with cd .. , then

`bin\spark-class2.cmd org.apache.spark.deploy.master.Master`

to run the Master and

`bin\spark-class2.cmd org.apache.spark.deploy.worker.Worker spark://YOUR_IP_ADDRESS:7077`

for the Slave(s), with the following args:

* -i IP, --ip IP	IP address or DNS name to listen on
* -p PORT, --port PORT	Port for service to listen on (default: 7077 for master, random for worker)
* --webui-port PORT	Port for web UI (default: 8080 for master, 8081 for worker)
* -c CORES, --cores CORES	Total CPU cores to allow Spark applications to use on the machine (default: all available); only on worker
* -m MEM, --memory MEM	Total amount of memory to allow Spark applications to use on the machine, in a format like 1000M or 2G (default: your machine's total RAM minus 1 GB); only on worker
* -d DIR, --work-dir DIR	Directory to use for scratch space and job output logs (default: SPARK_HOME/work); only on worker

Check it worked as usual on http://localhost:8080/ (depending on where you run the master)

and run shell with `spark-shell -master spark://IP:PORT`