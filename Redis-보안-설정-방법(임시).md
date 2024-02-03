# Redis 서버 보안 설정 방법 
- redis:alpine 이미지를 그대로 쓸 경우 말 그대로 redis가 켜지기만 합니다. 최초 설정이 적용을 하지 않으면 안됩니다. 
- Dockerfile 을 제작하는 것을 포함하여 작업량을 고려하여 당장 하기엔 애매한감이 있습니다. 
- 이에 현재는 가장 간편한 방법을 사용하여 적용 후 향후 개선 예정입니다.

## Redis-server 에서 설정하는 방법 
1) docker 에 접속합니다. 
```shell
> sudo docker exec -it peer_redis sh # alpine image 라 bash 가 안됨
```

2) redis-cli 에 접속한다. 
```shell
> redis-cli 
```

3) redis-cli가 활성화 되면 설정을 진행한다. 
```shell
>  CONFIG SET requirepass ${your_new_password}
> Ok # Ok 가 뜨면 설정에 성공한 것이다. 
```
## 현재 상태 
- COM3, COM4 는 설정해두었습니다. 대신 local은 각자 문제이므로 번거롭지 않도록 따로 설정을 하지 않았습니다. 
- 향후 체크 후 Dockerfile 내지는 DockerCompose로 수정해놓을 예정입니다. 