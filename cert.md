# localhost https 인증서 생성

## 1. 
첫 번째 단계는 SSL (root Secure Sockets Layer) 인증서를 작성하는 것입니다.
그런 다음이 루트 인증서를 사용하여 개별 도메인에 대해 생성 할 수있는 여러 인증서에 서명 할 수 있습니다.

RSA-2048 키를 생성하여 파일 rootCA.key를 생성합니다.
인증서를 생성 할 때마다 입력해야하는 암호 문구를 입력하라는 메시지가 표시됩니다.
```
openssl genrsa -des3 -out rootCA.key 2048
```

## 2.
생성 한 키를 사용하여 새 루트 SSL 인증서를 작성 합니다.
아래인증서의 기간은 1024일 입니다.
```
openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.pem 
```
pem 이 생성되면 시스템에 인증서 등록을 해야합니다. 키체인