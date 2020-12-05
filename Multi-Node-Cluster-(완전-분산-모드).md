### ssh 공개키 설정
```
# ssh-copy-id -i ~/.ssh/id_rsa.pub h2y@hadoop02
# ssh-copy-id -i ~/.ssh/id_rsa.pub h2y@hadoop03
```
### master 노드 설정

1. hdfs-site.xml
```
# vi $HADOOP_HOME/etc/hadoop/hdfs-site.xml
```
```
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>3</value>
        </property>
        <property>
                <name>dfs.namenode.name.dir</name>
                <value>/home/data/hadoop/hdfs/namenode</value>
                <final>true</final>
        </property>
        <property>
                <name>dfs.datanode.data.dir</name>
                <value>/home/data/hadoop/hdfs/datanode</value>
                <final>true</final>
        </property>
</configuration>
```

2. yarn-site.xml
```
# vi $HADOOP_HOME/etc/hadoop/yarn-site.xml
```
```
<configuration>
<!-- Site specific YARN configuration properties -->
        <property>
                <name>yarn.resourcemanager.hostname</name>
                <value>hadoop01</value>
        </property>
        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
        <property>
                <name>yarn.nodemanager.vmem-check-enabled</name>
                <value>false</value>
        </property>
        <property>
                <name>yarn.resourcemanager.address</name>
                <value>hadoop01:8032</value>
        </property>
        <property>
                <name>yarn.resourcemanager.scheduler.address</name>
                <value>hadoop01:8030</value>
        </property>
        <property>
                <name>yarn.resourcemanager.resource-tracker.address</name>
                <value>hadoop01:8031</value>
        </property>
</configuration>
```

3. wokers
```
# vi $HADOOP_HOME/etc/hadoop/workers
```
```
hadoop02
hadoop03
```
### slave 노드 설정

1. master 설정 파일 복사
```
scp $HADOOP_HOME/etc/hadoop/* hadoop02:$HADOOP_HOME/etc/hadoop/
scp $HADOOP_HOME/etc/hadoop/* hadoop03:$HADOOP_HOME/etc/hadoop/
```

2. 방화벽 설정(master, slave 전체 적용)
```
# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address=192.168.122.0/24 port port="80-65535" protocol="tcp" accept'
# firewall-cmd --reload

방화벽 확인
# firewall-cmd --list-all-zones

룰 삭제 
# firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address=192.168.122.0/24 port port="80-65535" protocol="tcp" accept'
```

3. Hadoop 시작
```
# start-dfs.sh
```

4. YARN 시작
```
# yarn-dfs.sh
```

5. 상태 학인(master, slave 전체)
```
# jps
```
```
NameNode
SecondaryNameNode
Jps
Nodemanager
ResourceManager
------------------
DataNode
Jps
```