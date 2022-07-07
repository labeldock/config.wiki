## 상태확인
```
firewall-cmd --state
```

## 없다면 설치
```
yum install firewalld 
systemctl enable firewalld
systemctl start firewalld
```

## 포트를 열거나 닫기
```
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-port=5000-6550/tcp
firewall-cmd --permanent --add-port=50000-65500/udp
firewall-cmd --permanent --remove-port=80/tcp
firewall-cmd --permanent --remove-port=5000-6550/tcp
firewall-cmd --permanent --remove-port=50000-65500/udp
```

## 설정 후 적용
```
firewall-cmd --reload
firewall-cmd --list-all
```
