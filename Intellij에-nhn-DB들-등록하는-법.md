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
![스크린샷 2023-11-30 00-44-55](https://github.com/peer-42seoul/Peer-Backend/assets/80471693/11f351ba-c4a6-4498-b360-21e4e725b126)

- 동일하게 Data Sources and Drivers 항목 옵션에 들어가고, `SSH/SSL` 항목에서 `...` 를 눌러 SSH 설정을 진행한다.

![스크린샷 2023-11-30 00-45-03](https://github.com/peer-42seoul/Peer-Backend/assets/80471693/8a5bc7ee-67ce-4824-8ffc-7fbba1863894)

- 필요한 키를 확보한 뒤 private key file 을 넣어준다. 
- SSH 연결이 정상적인지 확인이 필요하다. 이때 NHN instance 의 ssh 설정에 맞춰 포트 밑 user 를 설정해준다. 
- `Test Connection` 이 성공적으로 되었을 경우 적용하고 `OK` 를 누르고 나와서, DB 설정을 진행한다. 

![스크린샷 2023-11-30 00-45-13](https://github.com/peer-42seoul/Peer-Backend/assets/80471693/9d12de72-a288-46f3-af21-534f520ce610)

- Host, Port, Authentication, User, Password, Autehntication Database, Database 항목을 채워 주어야 하다.
- 이때 핵심은 Authentication 방식을 SCRAM-SHA-256 방식으로 인코딩하기를 선택해야 한다는 점이다. 또한 해당 커넥션은 SSH 에 접속하여 진행하는 구조이며, 사설 IP로 접속을 해야 하므로, NHN Cloud 의 사설 IP를 기재 해주어야 한다. 

# Redis
- Redis 는 기본적인 원리는 동일하므로 다음처럼 세팅하면 된다. 

![스크린샷 2023-11-30 00-46-53](https://github.com/peer-42seoul/Peer-Backend/assets/80471693/3f5dd5d2-d39b-4e42-b2c4-312dabab9f76)
![스크린샷 2023-11-30 00-46-56](https://github.com/peer-42seoul/Peer-Backend/assets/80471693/8543224d-bcf0-469d-8ef1-4d6c5926e16c)
![스크린샷 2023-11-30 00-47-03](https://github.com/peer-42seoul/Peer-Backend/assets/80471693/6e3ace5c-b5f1-4f2c-9ce2-21ee8bf18e78)
