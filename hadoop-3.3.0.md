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

1. hadoop-env.sh
```
# vi $HADOOP_HOME/etc/hadoop/hadoop-env.sh
```
```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-11.0.9.11-0.el8_2.x86_64
```

2. core-site.xml
```
# vi $HADOOP_HOME/etc/hadoop/core-site.xml
```
```
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <value>hdfs://hadoop01:9000</value>
        </property>
</configuration>
```

3. hdfs-site.xml
```
# vi $HADOOP_HOME/etc/hadoop/hdfs-site.xml
```
```
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>1</value>
        </property>
        <property>
                <name>dfs.name.dir</name>
                <value>file:///home/h2y/data/hadoop/hdfs/namenode</value>
        </property>
        <property>
                <name>dfs.data.dir</name>
                <value>file:///home/h2y/data/hadoop/hdfs/datanode</value>
        </property>
</configuration>
```

4. mapred-site.xml
```
# vi $HADOOP_HOME/etc/hadoop/mapred-site.xml
```
```
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
        <property>
                <name>yarn.app.mapreduce.am.env</name>
                <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
        </property>
        <property>
                <name>mapreduce.map.env</name>
                <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
        </property>
        <property>
                <name>mapreduce.reduce.env</name>
                <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
        </property>
</configuration>
```

5. yarn-site.xml
```
# vi $HADOOP_HOME/etc/hadoop/yarn-site.xml
```
```
<configuration>
        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
        <property>
                <name>yarn.nodemanager.vmem-check-enabled</name>
                <value>false</value>
        </property>
</configuration>
```

Namenode 포맷
```
# hdfs namenode -format
```

Hadoop 시작
```
# start-dfs.sh
```
YARN 시작
```
# start-yarn.sh
```
상태 확인
```
# jps
```
방화벽 해제
| Daemon | Web UI | Notes |
|---|---|---|
| NameNode | http://nn_host:port/ | Default HTTP port is 9870. |
| ResourceManager | http://rm_host:port/ | Default HTTP port is 8088. |
| MapReduce JobHistory Server | http://jhs_host:port/ | Default HTTP port is 19888.|
```
# firewall-cmd --permanent --add-port=9870/tcp
# firewall-cmd --permanent --add-port=8088/tcp
# firewall-cmd --reload
```

Hadoop 종료
```
# stop-dfs.sh
```
YARN 시작
```
# stop-yarn.sh
```


