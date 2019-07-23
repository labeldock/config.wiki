## docker로 설치
```
# MYSQL_ROOT_PASSWORD : 루트패스워드
# 3333 요청이 들어오면 3306으로 포워딩함
docker run --name maria-db -p 3333:3306 -e MYSQL_ROOT_PASSWORD=secure -d mariadb
```
