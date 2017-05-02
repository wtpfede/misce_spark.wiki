First of all, Pyspark (as of writing time) only works with python 3.5 and lower!
Since we use anaconda:
`conda create --name psp21035 python=3.5`
will just create an env with python 3.5.

Then we just 

`activate psp21035`

And we need to

`pip install findspark`

And now we can, in **python**

`import findspark`

`findspark.init('C:\spark210') #depending on your %SPARK_HOME% folder, but a full path is needed!`

`findspark.find()`

`from pyspark import SparkContext`

And now you can just

`sc = SparkContext(master='spark://192.168.56.1:7077', appName= 'jupNB')`