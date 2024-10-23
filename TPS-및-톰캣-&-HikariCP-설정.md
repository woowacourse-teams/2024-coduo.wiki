# 측정 환경

- 월 예산 초과로 인해 테스트 데이터베이스 환경을 운영 환경과 동일하게 구성하지 못했다.
    - 데이터베이스: db.m6gd.large(운영), t4g.micro(테스트)
- 테스트 환경에서 최대한 성능 개선을 한 뒤, 그 결과를 운영에 적용하기로 결정했다.
- 데이터베이스 테이블당 더미 데이터 70만~100만건 적재

# TPS 목표

- 우아한테크코스 7기 약 200명을 대상으로 원활한 서비스 제공이 가능해야 한다.

# 테스트 유형

- 페어 프로그래밍에 직접적으로 도움을 주는 주요 API 단일 테스트
- 서비스 사용 흐름을 예측하는 시나리오 기반 API 다중 테스트

# 1. 단일 테스트

## 페어룸

### 페어룸 생성 TPS    
> 시나리오: 각 사용자는 1초에 한번씩 `[POST] /api/pair-room` API를 호출한다.

![image](https://github.com/user-attachments/assets/ac4fc0ab-62f4-43d2-8f33-a3131138395a)
- 가상 사용자 추이 0~ 200(8분간)
    
![image](https://github.com/user-attachments/assets/7ce61f77-1fd9-47c6-9dca-ed7dd7c2acd5)
- TPS 추이 
    
![image](https://github.com/user-attachments/assets/4c10d5ba-b3ac-45a0-8a7f-7d935b2b9feb)
- 요청 지속 시간 추이
    
![image](https://github.com/user-attachments/assets/3684c3d8-8fa8-4447-99db-2038a58d124d)
- 요청 block 시간 추이
    
![image](https://github.com/user-attachments/assets/c03b4695-d453-44ca-9463-7bc6bca0d565)
- 성능 테스트 실행 결과 메트릭
    
**시나리오 TPS**
- 16TPS 
    
**특이사항**
- DB 병목: HikariCP pending이 최대 168개까지 올라간다.
- 0.17 %(즉, 07705 요청 중 13개 요청 실패)

### 페어룸 조회 TPS
> 시나리오: 각 사용자는 1초에 한번씩  `[GET] /api/pair-room/{accessCode}` API를 호출한다.
    
![image](https://github.com/user-attachments/assets/921983e4-a2a7-4f85-bacb-0ec2a2a3fdf0)
- 가상 사용자 추이 
![image](https://github.com/user-attachments/assets/6c9e42b6-60cf-4bcd-83f2-941935e71385)  
- TPS 추이 
![image](https://github.com/user-attachments/assets/96bdfee7-f2c2-4649-897a-c04483835f4e)
- 요청 지속 시간 추이
    
![image](https://github.com/user-attachments/assets/5b35648e-bfe8-4ba9-a6fa-8aef5cc7d8c1)
- 요청 block 시간 추이
    
![image](https://github.com/user-attachments/assets/ea2746cf-fb7e-44e3-a1e8-6872c2d9d2d7)
- 성능 테스트 실행 결과 메트릭
    
**시나리오 TPS** 
- 22.61TPS
    
### 페어룸 상태 변경 TPS
    
> 시나리오: 각 사용자는 1초에 한번씩 `[PATCH] /api/pair-room/{accessCode}/status` API를 호출한다.
    
![image](https://github.com/user-attachments/assets/b71fc723-b4c5-4156-9c82-3ba22c824441)
- 가상 사용자 추이 0~ 200
![image](https://github.com/user-attachments/assets/eab90f1f-bc04-4703-ab28-1a54ccac60c4)
- TPS 추이 
    
![image](https://github.com/user-attachments/assets/326a4c00-5b92-4081-962f-3121361a4399)
- 요청 지속 시간 추이

![image](https://github.com/user-attachments/assets/af629b7a-ab6c-4ecc-b886-a57a90de8f4e)

- 요청 block 시간 추이

![image](https://github.com/user-attachments/assets/4418bfd8-55eb-4e0d-b178-f1e91ad03e65)
- 성능 테스트 실행 결과 메트릭
    
**시나리오 TPS**
- 25.80 TPS
    
**특이사항**
- DB 병목: HikariCP pending이 최대 148개까지 올라간다.

## 투두
### 투두 생성 TPS
> 시나리오: 각 사용자는 1초에 한번씩  아래 API 호출
> 1. `[POST] /api/pair-room`  방 생성
> 2. `[POST] /api/{accessCode}/todos`  방에 TODO 리스트 생성
    
![image](https://github.com/user-attachments/assets/84650352-beb6-4423-942e-e3c167c4e6f2)
- 가상 사용자 추이 
    
![image](https://github.com/user-attachments/assets/a91ce28a-cd38-4acd-8328-8ccb8e0531b3)
- TPS 추이
    
![image](https://github.com/user-attachments/assets/516509aa-8f42-4e4e-a348-e0b07fe68afc)
- 요청 지속 시간 추이
    
![image](https://github.com/user-attachments/assets/87ae2931-62a8-440e-9c1e-5ca78d6db312)
- 요청 block 시간 추이
    
![image](https://github.com/user-attachments/assets/c2ab0ed3-cd02-4a62-8a00-400eab82560b)
- 성능 테스트 실행 결과 메트릭
    
**시나리오 TPS**
- 16.78
    
**특이사항**
- DB 병목: HikariCP pending이 최대 179개까지 올라간다.
- 페이룸 생성 타임아웃: 338개 발생

### 투두 조회 TPS
    
> 시나리오: 각 사용자는 1초에 한번씩  아래 API 호출
> 1. `[POST] /api/{accessCode}/todos`  방에 TODO 리스트 생성
> 2. `[GET] /api/{accessCode}/todos` TODO 리스트 조회
    
![image](https://github.com/user-attachments/assets/de69c071-5ce6-4477-a551-d047d2a231be)
- 가상 사용자 추이 
    
![image](https://github.com/user-attachments/assets/31de8bae-5167-47b9-8c8f-d15111cb9e89)
- TPS 추이
    
![image](https://github.com/user-attachments/assets/a9777dd0-980f-4ad3-90a3-700b02860660)
- 요청 지속 시간 추이
    
![image](https://github.com/user-attachments/assets/347e4016-1ea1-47c7-8801-9487de3299cb)
- 요청 block 시간 추이
    
![image](https://github.com/user-attachments/assets/a941673e-014a-4c9b-be8f-7b1c7f0bcd1a)
- 성능 테스트 실행 결과 메트릭
    
**시나리오 TPS**
- 5.30

**특이사항**
- JVM 쓰레드 live max312개
- 저조한 TPS
- 낮은 성공률
   

## 레퍼런스 링크

### 레퍼런스 링크 생성 TPS
    
> 시나리오: 각 사용자는 1초에 한번씩 `[POST] /api/{accessCode}/reference-link` API를 호출한다.
    
![image](https://github.com/user-attachments/assets/9244520a-4cca-4195-ae65-2819a46359e5)
- 가상 사용자 추이 
    
![image](https://github.com/user-attachments/assets/aed09f76-563b-4f5a-9c28-1427f715dfa7)
- TPS 추이
    
![image](https://github.com/user-attachments/assets/0ffe9639-a5d3-4280-b260-bcc1b25e8c34)
- 요청 지속 시간 추이
    
![image](https://github.com/user-attachments/assets/4763b1d2-fa67-49b4-81ff-8ab849b39ced)
- 요청 block 시간 추이
    
![image](https://github.com/user-attachments/assets/6b1d9d81-6abf-4f16-b82e-972b7784e748)
- 성능 테스트 실행 결과 메트릭
    
**시나리오 TPS**
- 24.39 TPS

## 카테고리

### 카테고리 생성 TPS
    
> 각 사용자는 1초에 한번씩 `[POST] /api/{accessCode}/category` API를 호출한다.

![image](https://github.com/user-attachments/assets/06a56cc0-6496-4095-bf76-887ca29b7ad9)
- 가상 사용자 추이 
    
![image](https://github.com/user-attachments/assets/5ef1178a-8e4f-405d-a806-12d6925cbc30)
- 초당 요청 성공률

![image](https://github.com/user-attachments/assets/caeca2d2-67de-4e75-9475-57ae5f4e21f4)
- 성능 테스트 실행 결과 메트릭

**시나리오 TPS**
- 22.04

## 단일 테스트 - 결과 분석

### TPS

- 최소: 5.3
- 최대: 25.8
- 평균: 18.9

### 문제 상황

- 가상 사용자가 약 150명에 도달했을 때, hikariCP 고갈 문제 발생

### 결론

> 데이터베이스 병목 현상이 발생함을 확인하고, 시나리오 테스트를 통해 개선하자.

## 2. 시나리오 테스트

### 시나리오 명세

1. 페어룸 생성
    1. SSE 커넥션 생성
    2. 투두 목록 조회
    3. 레퍼런스 링크 조회
    4. 타이머 정보 조회
2. 타이머 시작
3. 레퍼런스 링크 생성
4. 투두 목록 생성 10회
5. 카테고리 생성 3회
6. 페어 역할 변경
    1. 페어룸 상태 변경
7. 타이머 중지

**테스트 환경**

![image](https://github.com/user-attachments/assets/43c74d68-a7d9-4bf3-a914-2a87fa31ee1e)


- 0~4분: 50명 순차적으로 증가
- 4~8분: 100명 순차적으로 증가
- 8~12분: 150명 순차적으로 증가
- 12~16분: 200명 순차적으로 증가

### 실험 목표

- HikariCP `max-pool`  조정
- 톰캣 `threads max`, `max connections`, `accept count` 설정 조정

## HikariCP pool 개수 조정

### 1. Max Connection Pool 20개

![image](https://github.com/user-attachments/assets/19e25d98-ad21-438e-bd1b-2b3d60d94637)


- TPS: 7.9
- 특정 상황에서 connection이 반환되지 않아 요청이 pending 상태가 된다.
    - 150명 이상 접속 시 hikari connection 급격하게 증가

### 2. Max Connection Pool 10개

![image](https://github.com/user-attachments/assets/f06bed07-eefd-4ac6-90f6-8cf554255c97)


- TPS: 10.8
- 특정 상황에서 connection이 반환되지 않아 요청이 pending 상태가 된다.
    - 178명 이상 접속 시 hikari connection 급격하게 증가

### Pool 개수 별 수치 변화

![image](https://github.com/user-attachments/assets/6dcc7b7e-ca87-4385-88e6-a611bf5d41cb)

![image](https://github.com/user-attachments/assets/1c802b2a-f7a5-4c05-8853-409ddd6f6467)


- 왼쪽부터 시간 순으로 max-connection-pool의 수는 10개, 20개, 5개이다.
- 측정 결과 default 설정인 10개일 때 가장 TPS가 높았고, 20개와 5개일 때 비슷한 수치를 보였다.
- 측정 결과 default 설정인 10개일 때 pending 상태인 커넥션 수가 가장 적었다.
- 20개일 때 idle 상태인 커넥션이 가장 많았고, 20개와 5개일 때 pending 상태인 커넥션 수가 비슷했다.

## 톰캣 설정 조정

데이터베이스 병목으로 인해 유미의한 측정이 불가능하여, RDS(db.m6gd.large/ 운영 환경)로  scale up 하여 
테스트를 진행한다.  순간적인 대량 부하로 HTTP 요청 한계와 TPS 측정한다.

### 시나리오

- 0~30초: 100명
- 30초~1분: 200명
- 1분~1분30초: 300명
- 1분30초~2분: 400명
- 2분~2분30초:500명
- 2분30초~3분: 600명
- 3분~3분30초:700명
- 3분30초~4분: 800명
- 4분~4분30초: 900명
- 4분30초~5분:1000명
- 5분~6분: 1500명
- 6분~7분: 2000명

### 기존 설정

- Max-Thread: 200
- accept-count: 300
- Max-Connection: 10,000

![image](https://github.com/user-attachments/assets/b3ed5eb4-46f3-4ba2-aeb5-508bfb0fc5d2)


### TPS
![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/97befb21-f77a-4e3b-98f3-a6c1135e3bce/image.png)

**측정 결과**
- 149.22 TPS


### 1. max-connection

![image](https://github.com/user-attachments/assets/1356e4ef-b1ee-4dc6-a085-22ce38190106)

- 각 max-connection
- 왼쪽부터 시간 순으로 각각 스레드 수 300개, 200개, 100개이다.
- 스레드 수가 200개일 때 TPS가 가장 높았고, 300개와 100개는 비슷한 수치를 보였다.

![image](https://github.com/user-attachments/assets/1b475a59-84ee-4f0f-a418-5e73fca5ccc0)


- 왼쪽부터 시간 순으로 각각 스레드 수 300개, 200개, 100개이다.
- max-thread 가 100개 일 때

### 2. Accept count

**100개(디폴트)**

![image](https://github.com/user-attachments/assets/613c5f8e-99a5-45b8-9c29-3b9d68442e72)

![image](https://github.com/user-attachments/assets/741d2870-3102-4f04-8b55-bc4cc178ddb0)


- TPS: 31

300개

- 실행 왜 안됨ㅜ

500개

### 3. max connections