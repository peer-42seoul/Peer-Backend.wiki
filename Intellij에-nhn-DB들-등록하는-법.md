# 개요
- 각 서버 인스턴스에 접속할 수 있는 pem key 가 반드시 준비 되어 있어야 한다. 
- 기본 원리는 각 인스턴스의 공개 IP, ssh 키를 통한 접근, 각 DB 드라이버가 세팅 되어 있을 때 계정 정보를 통해 로그인 및 데이터를 불러올 수 있는 것이다. 

# MySQL 등록 방법
<img width="802" alt="스크린샷 2023-11-10 오후 4 48 58" src="https://github.com/peer-42seoul/Peer-Backend/assets/102403228/1aff82dd-0b4b-457b-aa5b-38d48d1e215d">

### SSH/SSL로 들어간다.

<img width="804" alt="스크린샷 2023-11-10 오후 4 49 07" src="https://github.com/peer-42seoul/Peer-Backend/assets/102403228/610fc15a-e492-46c2-9605-b207e734eb1c">

1. SSH configuration: 옆 ... 을 누른다.

<img width="1800" alt="스크린샷 2023-11-10 오후 4 49 15" src="https://github.com/peer-42seoul/Peer-Backend/assets/102403228/184fb7f8-2b98-4af3-b51c-82415bde07b3">

Host: 공개 IP<br>
Port: 22<br>
Username: debian<br>
Authentication type: Key pair <br>
Private key file: mysql.pem 키를 넣어준다
```
chmod 0600 mysql.pem 
```

TEST CONNECTION 버튼을 눌러 연결확인

<img width="371" alt="스크린샷 2023-11-10 오후 4 49 29" src="https://github.com/peer-42seoul/Peer-Backend/assets/102403228/54ed61d5-a696-45a9-9f99-648ebc2ff39b">

성공하면 다시 General 간다.<br>
내부 DB 접속 계정 정보를 참고하여 다음을 채워준다.<br>
Host, User, Port, Database

테스트를 해보고 통과가 된다면 연결 완료이다. 

# MongoDB 

# Redis