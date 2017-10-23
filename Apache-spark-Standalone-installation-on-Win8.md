### Download

1. apache Spark 
2. Scala 2.10+
3. Java SE JDK
4. Winutils.exe (https://github.com/steveloughran/winutils/tree/master/hadoop-2.7.1/bin)

### Install all

### Place
1. Spark in %sparkfolder% **important: if the folder contains spaces, it won't work**
2. Winutils in %winutilsfolder%\bin

### Edit env variables
1. JAVA_HOME (C:\Program Files\Java\jdkXXX
2. HADOOP_HOME (C:\%winutilsfolder%)
3. SCALA_HOME (C:\Program Files (x86)\scala\bin
4. SPARK_HOME (C:\%sparkfolder%\bin
5. add to PATH (C:\%sparkfolder%\bin;C:\%winutilsfolder%\bin;C:\Program Files\Java\jdk1.8.0_121\bin;)

### In admin cmd:
      %SPARK_HOME%\spark-shell 
sc context will probably not be loaded, making the console unusable

So, to solve:
 
* create C:\tmp\hive

* in admin cmd:  

      C:\%winutilsfolder%\bin\winutils.exe chmod 777 /tmp/hive

* move \tmp\hive in %winutilsfolder%  

      %SPARK_HOME%\spark-shell 


One and done!