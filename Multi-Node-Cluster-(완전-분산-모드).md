1. ssh 공개키 설정
```
# scp -rp ~/.ssh/authorized_keys hadoop@hadoop02:~/.ssh/authorized_keys
# scp -rp ~/.ssh/authorized_keys hadoop@hadoop03:~/.ssh/authorized_keys
```
2. master 노드 설정