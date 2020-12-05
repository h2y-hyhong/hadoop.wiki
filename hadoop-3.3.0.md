ssh keygen
```
# ssh-keygen -t rsa

# cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
# chmod 640 ~/.ssh/authorized_keys
```
환경 변수
```
# vi ~/.bashrc
```
```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-11.0.9.11-0.el8_2.x86_64
export PATH=$PATH:$JAVA_HOME/bin

export HADOOP_HOME=/home/h2y/hadoop-3.3.0
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export HADOOP_YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin

export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native"

```

[Single Node Cluster (유사분산 모드)](https://github.com/h2y-hyhong/hadoop/wiki/Single-Node-Cluster-(%EC%9C%A0%EC%82%AC%EB%B6%84%EC%82%B0-%EB%AA%A8%EB%93%9C))

[Multi Node Cluster (완전 분산 모드)](https://github.com/h2y-hyhong/hadoop/wiki/Multi-Node-Cluster-(%EC%99%84%EC%A0%84-%EB%B6%84%EC%82%B0-%EB%AA%A8%EB%93%9C))