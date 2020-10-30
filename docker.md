## OSX

### Install
```
brew install docker
brew install docker-machine
```

## 컨테이너가 DNS를 정상적으로 접근하지 못할때

#### CentOS파이어월
pip 인스톨시 NewConnectionError 같은 것이 뜬다.
- `/etc/firewalld/firewalld.conf` 에 접근
- `FirewallBackend=nftables` 를 `FirewallBackend=iptables`로 바꿈
- `systemctl restart firewalld.service` 를 실행

#### 도커설정 

- `/etc/docker/daemon.json` 에 접근하거나 새로 만든다.
```
{
  "dns": ["{ipv4를넣는다}", "8.8.8.8"]
}
```
- `systemctl restart docker`