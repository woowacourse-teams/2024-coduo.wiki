# 문서화

## 측정 환경

- 월 예산 초과로 인해 테스트 데이터베이스 환경을 운영 환경과 동일하게 구성하지 못했다.
    - 데이터베이스: db.m6gd.large(운영), t4g.micro(테스트)
- 테스트 환경에서 최대한 성능 개선을 한 뒤, 그 결과를 운영에 적용하기로 결정했다.
- 데이터베이스 테이블당 더미 데이터 70만~100만건 적재

## TPS 목표

- 우아한테크코스 7기 약 200명

## 테스트 유형

- 페어 프로그래밍에 직접적으로 도움을 주는 주요 API 단일 테스트
- 서비스 사용 흐름을 예측하는 시나리오 기반 API 다중 테스트

## 1. 단일 테스트

### 페어룸

- **페어룸 생성 TPS**    
시나리오: 각 사용자는 1초에 한번씩 `[POST] /api/pair-room` API를 호출한다.
가상 사용자 추이 0~ 200(8분간)
    
![요청 지속 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/bff53850-cd60-4cf4-a73b-3c8d9c55d8c9/image.png)
    
    요청 지속 시간 추이
    
    ![TPS 추이 ](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/a6f8bb87-5858-453e-8cd3-3c36ebb8f68e/image.png)
    
    TPS 추이 
    
    ![요청 block 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/96e40f4c-35a1-40de-9e43-e6c76c968120/image.png)
    
    요청 block 시간 추이
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/6533cfee-37d3-4b07-baa7-1adcdefc024a/image.png)
    
    **시나리오 결론: 16TPS** 
    
    **특이사항**
    
    - DB 병목: HikariCP pending이 최대 168개까지 올라간다.
    - 0.17 %(즉, 07705 요청 중 13개 요청 실패)
- **페어룸 조회 TPS**
    
    시나리오: 각 사용자는 1초에 한번씩  `[GET] /api/pair-room/{accessCode}` API를 호출한다.
    
    ![가상 사용자 추이 ](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/360cc0b2-7ae0-4058-8796-86598d87c7a0/image.png)
    
    가상 사용자 추이 
    
    ![TPS 추이 ](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/f82e8544-27fd-4cb6-92e1-205afc5b95f1/8ceb7cd7-b9b5-4a35-a22b-ed4be286c23a.png)
    
    TPS 추이 
    
    ![요청 지속 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/bfb0cf7e-8d7c-42bf-8421-0b47f6eef507/image.png)
    
    요청 지속 시간 추이
    
    ![요청 block 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/1ef58e5d-7f71-4688-8768-7666d38e1ca1/image.png)
    
    요청 block 시간 추이
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/3d19d90e-4643-470b-9e8e-fd5a9f456548/image.png)
    
    **시나리오 TPS: 22.61TPS** 
    
- **페어룸 상태 변경 TPS**
    
    시나리오: 각 사용자는 1초에 한번씩 `[PATCH] /api/pair-room/{accessCode}/status` API를 호출한다.
    
    ![가상 사용자 추이 0~ 200](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/9d1dc382-1175-4b79-9cf0-e3f07b67487d/image.png)
    
    가상 사용자 추이 0~ 200
    
    ![TPS 추이 ](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/42665b66-33cf-4039-a5a4-13706b757f9d/image.png)
    
    TPS 추이 
    
    ![요청 지속 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/edc272fe-5c4f-4088-b824-6fd28421afd9/image.png)
    
    요청 지속 시간 추이
    
    ![요청 block 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/7354ca2b-e975-46c8-b48e-4554285d368a/image.png)
    
    요청 block 시간 추이
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/f389b3ee-6575-4b1a-9662-5c052b4cc40a/image.png)
    
    **시나리오 TPS: 25.80 TPS**
    
    **특이사항**
    
    - DB 병목: HikariCP pending이 최대 148개까지 올라간다.

### 투두

- **투두 생성 TPS**
    
    시나리오: 각 사용자는 1초에 한번씩  아래 API 호출
    
    1. `[POST] /api/pair-room`  방 생성
    2. `[POST] /api/{accessCode}/todos`  방에 TODO 리스트 생성
    
    ![가상 사용자 추이 ](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/33c27f77-f344-482b-8c28-75803c74ab3c/image.png)
    
    가상 사용자 추이 
    
    ![TPS 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/c4e8013c-bf40-4bea-85b9-26c0b3363ce2/image.png)
    
    TPS 추이
    
    ![요청 지속 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/3eec9460-d033-4655-a1a7-e16d7d9a6166/image.png)
    
    요청 지속 시간 추이
    
    ![요청 block 시간 추이](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/37fa2476-378e-418e-b3c6-17c0fe1a1211/image.png)
    
    요청 block 시간 추이
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/66f413f5-d3bc-401a-b15d-723406fdb1a3/image.png)
    
    **시나리오 TPS: 16.78**
    
    **특이사항**
    
    - DB 병목: HikariCP pending이 최대 179개까지 올라간다.
    - 페이룸 생성 타임아웃: 338개 발생
- **투두 조회 TPS**
    
    시나리오: 각 사용자는 1초에 한번씩  아래 API 호출
    
    1. `[POST] /api/{accessCode}/todos`  방에 TODO 리스트 생성
    2. `[GET] /api/{accessCode}/todos` TODO 리스트 조회
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/4568b040-5c30-4890-93c0-4aa3b2ec4212/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/7dc2fae1-d232-4589-8fd2-28429454da06/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/5bb23233-cba7-4ba3-9c3e-35ee04c9bf44/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/b736de43-21cf-4e83-9bc1-db7fa9fc3407/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/771f6c57-3c9a-40b3-b460-0a53c6a8c273/image.png)
    
    **시나리오 TPS: 5.30**
    
    **특이사항**
    
    - JVM 쓰레드 live max312개
    - 저조한 TPS
    - 낮은 성공률
    

### 레퍼런스 링크

- **레퍼런스 링크 생성 TPS**
    
    시나리오: 각 사용자는 1초에 한번씩 `[POST] /api/{accessCode}/reference-link` API를 호출한다.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/859eec46-f0a2-493f-8cbf-a3c7f2ef1533/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/4d3dbb51-102a-4718-b4a9-ac90c1263ee8/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/a25d26ef-aa06-4aad-9264-d42e740d4ef0/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/7a396a1d-362e-4445-aa61-efa548396857/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/6d88e259-675b-4b48-b11a-7221e551275b/image.png)
    
    **시나리오 TPS: 24.39 TPS**
    

### 카테고리

- **카테고리 생성 TPS**
    
    각 사용자는 1초에 한번씩 `[POST] /api/{accessCode}/category` API를 호출한다.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/19bc071e-c489-4a47-83c6-4c9beeaec9d0/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/7545363c-6c05-481e-a6f6-55b8ed844d55/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/b407fc6d-aea4-4249-89b8-45aec0386dad/image.png)
    
    - TPS: 22.04

## 단일 테스트 - 결과 분석

### TPS

- 최소: 5.3
- 최대: 25.8
- 평균: 18.9

### 문제 상황

- 가상 사용자가 약 150명에 도달했을 때, hikariCP 고갈 문제 발생

### 결론

> 데이터베이스 병목 현상이 발생함을 확인하고, 시나리오 테스트를 통해 개선하자.
> 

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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/1640a14b-5451-49e9-98d0-88ce27fedf16/image.png)

- 0~4분: 50명 순차적으로 증가
- 4~8분: 100명 순차적으로 증가
- 8~12분: 150명 순차적으로 증가
- 12~16분: 200명 순차적으로 증가

### 실험 목표

- HikariCP `max-pool`  조정
- 톰캣 `threads max`, `max connections`, `accept count` 설정 조정

## HikariCP pool 개수 조정

### 1. Max Connection Pool 20개

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/6e6e20ce-4e1d-4b7c-915c-b493e232b56c/image.png)

- TPS: 7.9
- 특정 상황에서 connection이 반환되지 않아 요청이 pending 상태가 된다.
    - 150명 이상 접속 시 hikari connection 급격하게 증가

### 2. Max Connection Pool 10개

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/19658f20-a407-40e0-844e-47b842ec7bd5/image.png)

- TPS: 10.8
- 특정 상황에서 connection이 반환되지 않아 요청이 pending 상태가 된다.
    - 178명 이상 접속 시 hikari connection 급격하게 증가

### Pool 개수 별 수치 변화

![IMG_6E41081F17CC-1.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/c7fefc99-fe8d-4302-97f4-29061b721781/IMG_6E41081F17CC-1.jpeg)

![IMG_C2F241970F06-1.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/8d70f436-29c3-406c-a595-37a618b18b5b/IMG_C2F241970F06-1.jpeg)

- 왼쪽부터 시간 순으로 max-connection-pool의 수는 10개, 20개, 5개이다.
- 측정 결과 default 설정인 10개일 때 가장 TPS가 높았고, 20개와 5개일 때 비슷한 수치를 보였다.
- 측정 결과 default 설정인 10개일 때 pending 상태인 커넥션 수가 가장 적었다.
- 20개일 때 idle 상태인 커넥션이 가장 많았고, 20개와 5개일 때 pending 상태인 커넥션 수가 비슷했다.

## 톰캣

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

**기존 설정**

- Max-Thread: 200
- accept-count: 300
- Max-Connection: 10,000

![TPS](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/dd7a6471-6517-4c28-8e0d-1a16d8ded83f/image.png)

TPS

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/97befb21-f77a-4e3b-98f3-a6c1135e3bce/image.png)

**측정 결과**

- 149.22 TPS
- 

### **1. max-connection**

![IMG_609A108A40C6-1.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/ec3ff232-3abe-4056-a0e9-4f7a1e96aa52/IMG_609A108A40C6-1.jpeg)

- 각 max-connection
- 왼쪽부터 시간 순으로 각각 스레드 수 300개, 200개, 100개이다.
- 스레드 수가 200개일 때 TPS가 가장 높았고, 300개와 100개는 비슷한 수치를 보였다.

![IMG_206F153C8F90-1.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/1d7128f8-1560-44dc-b059-821c2492e87d/IMG_206F153C8F90-1.jpeg)

- 왼쪽부터 시간 순으로 각각 스레드 수 300개, 200개, 100개이다.
- max-thread 가 100개 일 때

### 2. Accept count

100개(디폴트) - product a 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/c577de0f-8b63-46a2-94c0-737b6671247d/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/741c8c0a-e0a5-4d25-9ddd-1e05c0ca8961/image.png)

- TPS: 31

300개

- 실행 왜 안됨ㅜ

500개

### 3. max connections