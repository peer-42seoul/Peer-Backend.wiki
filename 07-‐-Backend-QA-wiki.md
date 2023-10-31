## 목차

1. [프로세스](#1-프로세스)

   1-1. [테스트 프로세스](#1-1-테스트-프로세스)

   1-2. [버그 수정 프로세스](#1-2-버그-수정-프로세스)

2. [기준](#2-기준)

   2-1. [Request Data](#2-1-request-data)

   2-2. [Business Logic](#2-2-business-logic)

   2-3. [Database](#2-3-database)

   2-4. [Response Data](#2-4-response-data)

## 1. 프로세스

### 1-1. 테스트 프로세스

1. 테스트 케이스를 [QA 관리 문서](https://github.com/orgs/peer-42seoul/projects/37)에 작성한다. 이때 담당자(Assignee)는 [담당자 정리 문서](https://docs.google.com/spreadsheets/d/1zfxKiaqO9CfVYF4JEB2jQIhHzYUFIfzOp9uvPAH8apw/edit#gid=0)를 참조한다.
2. 각각의 환경에서 테스트를 진행한 후 결과를 관리 문서에 업데이트 한다.
3. 버그 발생 시 해당 문제에 대해 버그리포트를 이슈에 작성한다.

### 1-2. 버그 수정 프로세스

1. 버그가 발생한 부분의 담당자는 관리 문서에 상태를 업데이트 후 버그 픽스를 진행한다.
2. 수정 완료 후, 모든 환경의 상태를 모두 '테스트 필요'로 바꾼다
3. 디스코드 채널에 해당 부분이 수정되었음을 알리고 QA를 요청한다.

   3-1. 해당 기능이 다른 기능에 영향을 미칠 수 있는 경우, 이 사실도 함께 알린다.

## 2. 기준

1. Request 데이터가 API 명세대로 잘 들어오는가?
2. 비즈니스 로직이 의도한대로 동작하고 에러가 발생하지 않는가?
3. DB에 정합성에 맞게 데이터가 잘 저장되고 DB 에러가 발생하지 않는가?
4. Response 데이터가 API 명세대로 잘 구성되는가?

### 2-1. Request Data

1. Query String
2. Path Variable
3. Request Body

### 2-2. Business Logic

1. 비즈니스 로직이 의도한대로 잘 동작하는가?
2. 비즈니스 로직이 동작할 때 에러가 발생하지 않는가?

### 2-3. Database

1. DB에 데이터가 정합성에 맞게 잘 저장되는가?
2. DB에서 에러가 발생하지는 않는가?

### 2-4. Response Data

1. Response Body
2. Http Status Code
3. Redirect URL
   1. Query String
