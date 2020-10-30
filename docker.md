## OSX

### Install
```
brew install docker
brew install docker-machine
```


## CentOS

### 컨테이너가 DNS를 정상적으로 접근하지 못할때
pip 인스톨시 NewConnectionError 같은 것이 뜬다.
- `/etc/firewalld/firewalld.conf` 에 접근
- `FirewallBackend=nftables` 를 `FirewallBackend=iptables`로 바꿈
- `systemctl restart firewalld.service` 를 실행
