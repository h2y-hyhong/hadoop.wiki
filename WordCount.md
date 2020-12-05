1. Input Data
```
# hdfs dfs -mkdir /input
# hdfs dfs -copyFromLocal $HADOOP_HOME/README.txt /input
```

2. 실행
```
# hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.3.0.jar wordcount /input/README.txt ~/wordcount-output
```

3. 확인
```
# hdfs dfs -ls ~/wordcount-output
# hdfs dfs -cat ~/wordcount-output/part-r-00000
```