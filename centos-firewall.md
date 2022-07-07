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
firewall-cmd --permanent --add-port=5000-7000/tcp
firewall-cmd --permanent --add-port=50000-65000/tcp
firewall-cmd --permanent --remove-port=80/tcp
firewall-cmd --permanent --remove-port=5000-7000/tcp
firewall-cmd --permanent --remove-port=50000-65000/tcp
```

## 설정 후 적용
```
sudo firewall-cmd --reload
firewall-cmd --list-all
```
