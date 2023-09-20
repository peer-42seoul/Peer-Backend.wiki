## 프로필 모듈 아키텍처 문서
### 목차
1. 비즈니스 요구사항
2. 아키텍처 설계
3. API 엔드포인트 설계
4. 다른 모듈과 상호작용 포인트

## 비즈니스 요구사항
### 목적 
- 사용자의 개인 정보 및 알람, 관심있는 스터디나 프로젝트를 관리한다.

### 요구사항
#### 기능명세
- 프로필 이미지를 조회, 등록, 삭제가 가능하다.
- 프로필 이미지를 로컬로 다운로드 할 수 있다.
- 프로필 이미지 타입 검사를 진행한다.
- 개인정보를 표시한다. 이때, 개인정보는 이름, 아이디(이메일 주소), 전화번호, 지역, 비밀번호, 42계정으로 구성되어 있다.
- 개인정보를 수정하고 등록할 수 있다. 이때, 휴대전화나 이메일을 수정한 경우 인증을 진행할 수 있다.
- 사용자의 자기소개를 작성하고 등록할 수 있다.
- 링크 URL과 링크 이름을 등록할 수 있다.
- 링크 파비콘 경로를 등록할 수 있다. 만일, 등록된 파비콘이 없다면 기본 파비콘으로 저장된다.
- 푸쉬 알람과 이메일 알람을 설정할 수 있다.
- 등록된 알람 키워드 목록을 조회, 등록, 수정, 삭제할 수 있다.
- 관심이 가는 스터디나 프로젝트를 조회, 등록, 삭제할 수 있다.

#### 성능명세
- 이메일/휴대전화 인증은 코드를 발급하고, Redis에 임시 저장

## 아키텍처 설계
### 모듈 구성
1. Controller : HTTP 요청을 처리한다.
    - ProfileImageController : 프로필 이미지와 관련된 요청들을 처리한다.
    - ProfileController : 개인정보와 푸쉬알람
    - ProfileLinkController : 링크
    - ProfileAlarmController : 알람 키워드
    - InterestedProjectController : 관심있는 스터디/프로젝트
2. Service : 비즈니스 로직 수행
    - ProfileImageService : 프로필 이미지조회, 등록, 수정, 삭제와 초기화, 다운로드
    - ProfileService : 개인정보조회, 수정, 인증, 자기소개 편집 및 푸쉬알람 및 상대 개인정보조회
    - ProfileLinkService : 링크조회, 등록, 삭제, 파비콘 등록
    - ProfileAlarmService : 알람 키워드조회, 등록, 삭제
    - InterestedProjectService : 관심있는 스터디/프로젝트조회, 등록, 삭제
3. Repository : 데이터 저장소와 상호작용을 담당한다.
    - UserRepository : 프로필 이미지와 개인정보
    - UserLinkRepository : 링크
    - UserPushKeywordRepository : 알람 키워드
    - InterestedProjectRepository : 관심있는 스터디/프로젝트

### 데이터 모델
([ERD](https://www.erdcloud.com/d/yqbfZECmy5qipmPgj) 참고)
1. UserLink : 사용자가 등록한 링크들이 저장되는 데이터베이스
    - id : 사용자가 등록한 링크에 대한 고유 식별자(Long)
    - userId : 해당 링크를 등록한 사용자(User)
    - linkName : 링크 이름(String)
    - linkUrl : 링크 주소(String)
    - linkFaviconPath : 링크 파비콘 경로(String)
2. UserPushKeyword : 사용자가 등록한 알람 키워드들이 저장되는 데이터베이스
    - id : 사용자가 등록한 알람 키워드에 대한 고유 식별자(Long)
    - userId : 해당 알람 키워드를 등록한 사용자(User)
    - keyword : 키워드의 내용(String)
3. InterestedProject : 사용자가 등록한 관심있는 스터디/프로젝트가 저장되는 데이터베이스
    - userId : 관심 스터디/프로젝트를 등록한 사용자(User)
    - teamId : 사용자가 등록한 관심있는 스터디/프로젝트(Team)

### 에러 처리 전략
- -

## API 엔드포인트 설계
1. 프로필 이미지 조회 : `GET` /profile/image/{userId}
2. 프로필 이미지 등록 : `POST` /profile/image/{userId}
3. 프로필 이미지 삭제, 기본 이미지로 변경 : `DELETE` /profile/image/{userId}
4. 프로필 이미지 다운로드 : `GET` /profile/image/{userId}/download
5. 개인정보 표시 : `GET` /profile/me/{userId}
6. 상대 개인정보 표시 : `GET` /profile/other/{userId}
7. 개인정보 수정 : `POST` /profile/me/{userId}
8. 이메일 인증코드 요청 : `GET` /profile/email/{userId}
9. 이메일 인증코드 확인 : `GET` /profile/email/{userId}/code
10. 휴대전화 인증코드 요청 : `GET` /profile/phone/{userId}
11. 휴대전화 인증코드 확인 : `GET` /profile/phone/{userId}/code
12. 자기소개 편집 : `POST` /profile/intro/{userId}
13. 푸쉬 알람 설정 : `POST` /profile/alarm/{userId}
14. 링크 조회 : `GET` /profile/link/{userId}
15. 링크 등록 : `POST` /profile/link/{userId}
16. 링크 수정 : `POST` /profile/link/{userId}/modify
17. 링크 삭제 : `DELETE` /profile/link/{userId}
18. 알람 키워드 조회 : `GET` /profile/alarm/{userId}
19. 알람 키워드 등록 : `POST` /profile/alarm/{userId}
20. 알람 키워드 삭제 : `DELETE` /profile/alarm/{userId}
21. 관심있는 스터디/프로젝트 조회 : `GET` /profile/project/{userId}
22. 관심있는 스터디/프로젝트 등록 : `POST` /profile/project/{userId}
23. 관심있는 스터디/프로젝트 삭제 : `DELETE` /profile/project/{userId}

## 다른 모듈과 상호작용 포인트
- - 