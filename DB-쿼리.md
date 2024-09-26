# 코딩해듀오 DB 쿼리

## 페어룸

- 페어룸 생성 <br/>
POST /api/pair-room <br/>
`pairRoomRepository.findAll`
`pairRoomRepository.save`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=? 
        fetch
            first ? rows only
    Hibernate: 
        /* insert for
            site.coduo.pairroom.repository.PairRoomEntity */insert 
        into
            pair_room (access_code, created_at, driver, navigator, status, updated_at, id) 
        values
            (?, ?, ?, ?, ?, ?, default)
    Hibernate: 
        /* insert for
            site.coduo.timer.repository.TimerEntity */insert 
        into
            timer (created_at, duration, pair_room_id, remaining_time, updated_at, id) 
        values
            (?, ?, ?, ?, ?, default)
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 9.03.15.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/f37dcf4a-1479-4ade-b8d8-32aa193cddc9/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.03.15.png)
    
    ![스크린샷 2024-09-26 오후 9.03.49.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/f5851078-d1f1-443d-b3cc-2332bb1d8301/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.03.49.png)
    
    ![스크린샷 2024-09-26 오후 9.03.58.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/898e3e6e-e3dd-4629-a316-0857667d254c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.03.58.png)
    
<br/>
- 페어룸 조회 <br/>
GET /api/pair-room <br/>
`pairRoomRepository.fetchByAccessCode`
`timerRepository.fetchTimerByPairRoomId`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            te1_0.id,
            te1_0.created_at,
            te1_0.duration,
            te1_0.pair_room_id,
            te1_0.remaining_time,
            te1_0.updated_at 
        from
            timer te1_0 
        where
            te1_0.pair_room_id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 9.07.57.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/5b9ef002-c0c8-4a78-94cd-090fdbb8efc6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.07.57.png)
    
    ![스크린샷 2024-09-26 오후 9.08.05.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/59f6f899-894a-41e8-a8b5-10458b737d87/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.08.05.png)
    

- 페어 교체 및 페어룸 상태 변경 <br/>
PATCH /api/pair-room/{accesscode}/pair-swap/status
`pairRoomRepository.fetchByAccessCode`
    
    `엔티티 setter로 변경`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* update
            for site.coduo.pairroom.repository.PairRoomEntity */update pair_room 
        set
            access_code=?,
            driver=?,
            navigator=?,
            status=?,
            updated_at=? 
        where
            id=?
    
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* update
            for site.coduo.pairroom.repository.PairRoomEntity */update pair_room 
        set
            access_code=?,
            driver=?,
            navigator=?,
            status=?,
            updated_at=? 
        where
            id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 9.38.39.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/0e49d487-36c9-4ceb-8b21-5db8e2392ff8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.38.39.png)
    
    ![스크린샷 2024-09-26 오후 9.38.45.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/148a56f6-4bd6-4d27-b53e-ee5a363675e3/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.38.45.png)
    
    ![스크린샷 2024-09-26 오후 9.38.49.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/72d50deb-dd8b-4742-89a2-13fc2af87788/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.38.49.png)
    
    ![스크린샷 2024-09-26 오후 9.38.54.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/48e763ed-fb0a-44c4-906c-232e3e96f82c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.38.54.png)
    

---

## 투 두

- 투두 조회 <br/>
GET /api/{accessCode}/todos 
`pairRoomRepository.findByAccessCode`
`todoRepository.findAllByPairRoomEntityOrderBySortAsc`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            te1_0.id,
            te1_0.content,
            te1_0.created_at,
            te1_0.is_checked,
            te1_0.pair_room_id,
            te1_0.sort,
            te1_0.updated_at 
        from
            todo te1_0 
        where
            te1_0.pair_room_id=? 
        order by
            te1_0.sort
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 9.41.18.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/87ca6cff-a9a1-4107-8612-0bb041afb858/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.41.18.png)
    
    ![스크린샷 2024-09-26 오후 9.41.23.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/cba35cb6-0b80-4f77-a2d8-419190bfcdf5/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.41.23.png)
    

- 투두 생성 <br/>
POST /api/{accessCode}/todos
`pairRoomRepository.findByAccessCode`
`todoRepository.findTopByPairRoomEntityOrderBySortDesc`
`todoRepository.save`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            te1_0.id,
            te1_0.content,
            te1_0.created_at,
            te1_0.is_checked,
            te1_0.pair_room_id,
            te1_0.sort,
            te1_0.updated_at 
        from
            todo te1_0 
        where
            te1_0.pair_room_id=? 
        order by
            te1_0.sort desc 
        limit
            ?
    Hibernate: 
        /* insert for
            site.coduo.todo.repository.TodoEntity */insert 
        into
            todo (content, created_at, is_checked, pair_room_id, sort, updated_at) 
        values
            (?, ?, ?, ?, ?, ?)
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 9.45.07.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/8383a854-0a2c-446b-b739-d9dda6c48984/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.45.07.png)
    
    ![스크린샷 2024-09-26 오후 9.45.16.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/b72791db-2f52-44ac-91a1-27d9644a6df9/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.45.16.png)
    
    ![스크린샷 2024-09-26 오후 9.45.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/23703e38-e720-454d-967d-35f59e3ebefa/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_9.45.22.png)
    

- 투두 토글 <br/>
PATCH todos/{accessCode}/{todoId}/checked, contents
`todoRepository.fetchById`
    
    ```sql
    Hibernate: 
        select
            te1_0.id,
            te1_0.content,
            te1_0.created_at,
            te1_0.is_checked,
            te1_0.pair_room_id,
            te1_0.sort,
            te1_0.updated_at 
        from
            todo te1_0 
        where
            te1_0.id=?
    Hibernate: 
        /* update
            for site.coduo.todo.repository.TodoEntity */update todo 
        set
            content=?,
            is_checked=?,
            pair_room_id=?,
            sort=?,
            updated_at=? 
        where
            id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 10.01.31.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/9924d749-bf2d-4358-bb2f-48403aa67504/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.01.31.png)
    
    ![스크린샷 2024-09-26 오후 10.01.36.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/7757afe9-ab3c-4b4e-ad0f-acc18dd8f9ed/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.01.36.png)
    

- 투두 토글 <br/>
PATCH todos/{accessCode}/{todoId}/order
`todoRepository.findAllByPairRoomEntityOrderBySortAsc` 
 `todoRepository.save`
    
    ```java
    Hibernate: 
        select
            te1_0.id,
            te1_0.content,
            te1_0.created_at,
            te1_0.is_checked,
            te1_0.pair_room_id,
            te1_0.sort,
            te1_0.updated_at 
        from
            todo te1_0 
        where
            te1_0.id=?
    Hibernate: 
        /* <criteria> */ select
            te1_0.id,
            te1_0.content,
            te1_0.created_at,
            te1_0.is_checked,
            te1_0.pair_room_id,
            te1_0.sort,
            te1_0.updated_at 
        from
            todo te1_0 
        where
            te1_0.pair_room_id=? 
        order by
            te1_0.sort
    Hibernate: 
        /* update
            for site.coduo.todo.repository.TodoEntity */update todo 
        set
            content=?,
            is_checked=?,
            pair_room_id=?,
            sort=?,
            updated_at=? 
        where
            id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-27 오전 1.04.34.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/1704c569-578b-494e-8188-e72f50635ec0/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.04.34.png)
    
    ![스크린샷 2024-09-27 오전 1.04.38.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/ce18a0fa-0169-4248-89d6-5b14f13007b1/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.04.38.png)
    
    ![스크린샷 2024-09-27 오전 1.04.42.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/e9f6ae8d-ec1e-48e0-8880-fe821cf2fe93/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.04.42.png)
    

---

## 카테고리

- 카테고리 조회 <br/>
GET /api/{accessCode}/category
`pairRoomRepository.fetchByAccessCode`
`categoryRepository.findAllByPairRoomEntity`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            ce1_0.updated_at 
        from
            category ce1_0 
        where
            ce1_0.pair_room_id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 10.05.14.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/9a836f1e-5484-4e8a-8915-00651b28dacd/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.05.14.png)
    
    ![스크린샷 2024-09-26 오후 10.05.41.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/dba5d3d4-325a-4179-9177-0aa369290daa/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.05.41.png)
    

- 카테고리 생성 POST /api/{accessCode}/category
`pairRoomRepository.fetchByAccessCode`
`categoryRepository.s`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id 
        from
            category ce1_0 
        where
            ce1_0.category_name=? 
            and ce1_0.pair_room_id=? 
        limit
            ?
    Hibernate: 
        /* insert for
            site.coduo.referencelink.repository.CategoryEntity */insert 
        into
            category (category_name, created_at, pair_room_id, updated_at) 
        values
            (?, ?, ?, ?)
    
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 10.12.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/e7778b74-2e10-427a-9d57-fdde0b1b82c8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.22.png)
    
    ![스크린샷 2024-09-26 오후 10.12.38.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/0190ce3d-4800-40e9-88f8-ce274e685694/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.38.png)
    
    ![스크린샷 2024-09-26 오후 10.12.51.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/b2632283-a54b-4059-8098-dbc4c55c4083/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.51.png)
    

- 카테고리 변경 <br/>
PATCH /api/{accessCode}/category
`pairRoomRepository.fetchByAccessCode`
`categoryRepository.fetchByPairRoomAndCategoryId`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id 
        from
            category ce1_0 
        where
            ce1_0.category_name=? 
            and ce1_0.pair_room_id=? 
        limit
            ?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            ce1_0.updated_at 
        from
            category ce1_0 
        where
            ce1_0.pair_room_id=? 
            and ce1_0.id=?
    Hibernate: 
        /* update
            for site.coduo.referencelink.repository.CategoryEntity */update category 
        set
            category_name=?,
            pair_room_id=?,
            updated_at=? 
        where
            id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 10.12.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/670205f9-50df-4055-9492-3ac694280ca2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.22.png)
    
    ![스크린샷 2024-09-26 오후 10.12.38.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/3c96f89d-e589-4a20-b700-c2e56a5c23a6/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.38.png)
    
    ![스크린샷 2024-09-26 오후 10.12.51.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/7f6e4d5b-ddc8-434e-9dfe-25037ebe9a6b/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.12.51.png)
    

- 카테고리 삭제 <br/>
DELETE /api/{accessCode}/category/{categoryId}
`pairRoomRepository.fetchByAccessCode`
`categoryRepository.existsByIdAndPairRoomEntity`
`pairRoomRepository.fetchByAccessCode`
`categoryRepository.fetchByPairRoomAndCategoryId`
`referenceLinkRepository.findByPairRoomEntity`
`categoryRepository.deleteCategoryByPairRoomEntityAndId`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id 
        from
            category ce1_0 
        where
            ce1_0.id=? 
            and ce1_0.pair_room_id=? 
        limit
            ?
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            ce1_0.updated_at 
        from
            category ce1_0 
        where
            ce1_0.pair_room_id=? 
            and ce1_0.id=?
    Hibernate: 
        /* <criteria> */ select
            rle1_0.id,
            rle1_0.category_id,
            rle1_0.created_at,
            rle1_0.pair_room_id,
            rle1_0.updated_at,
            rle1_0.url 
        from
            reference_link rle1_0
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            ce1_0.updated_at 
        from
            category ce1_0 
        where
            ce1_0.pair_room_id=? 
            and ce1_0.id=?
    Hibernate: 
        /* delete for site.coduo.referencelink.repository.CategoryEntity */delete 
        from
            category 
        where
            id=?
    
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 11.47.17.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/5e7f5972-a18d-4a61-998a-85d0e6d8d119/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.47.17.png)
    
    ![스크린샷 2024-09-26 오후 11.47.28.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/cf4200f7-5048-4dea-b7ed-b1158ca5b770/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.47.28.png)
    
    ![스크린샷 2024-09-26 오후 11.47.37.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/e5606a55-0804-4915-828d-c9d40d0b8d04/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.47.37.png)
    
    ![스크린샷 2024-09-26 오후 11.47.47.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/0ee03f47-ab14-4d33-a020-27b0001962f2/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.47.47.png)
    
    ![스크린샷 2024-09-26 오후 11.48.01.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/eef1be8a-dd96-4756-9f10-e08932eb17ad/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.48.01.png)
    
    ![스크린샷 2024-09-26 오후 11.48.11.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/b24f4997-c9d1-49cb-bdb9-a29acdbc6840/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.48.11.png)
    
    ![스크린샷 2024-09-26 오후 11.48.21.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/934c3531-4eff-4f03-b102-0db398d78319/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.48.21.png)
    

---

## 링크

- 조회 <br/>
GET /{accessCode}/reference-link
`pairRoomRepository.fetchByAccessCode`
`referenceLinkRepository.findByPairRoomEntity`
`openGraphRepository.findByReferenceLinkEntityId`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            rle1_0.id,
            rle1_0.category_id,
            rle1_0.created_at,
            rle1_0.pair_room_id,
            rle1_0.updated_at,
            rle1_0.url 
        from
            reference_link rle1_0 
        where
            rle1_0.pair_room_id=?
    Hibernate: 
        /* <criteria> */ select
            oge1_0.id,
            oge1_0.created_at,
            oge1_0.description,
            oge1_0.head_title,
            oge1_0.image,
            oge1_0.open_graph_title,
            oge1_0.reference_link_id,
            oge1_0.updated_at 
        from
            open_graph oge1_0 
        where
            oge1_0.reference_link_id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-26 오후 11.57.09.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/00bf4699-dd8b-4695-91bb-7d3ce43eda21/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.57.09.png)
    
    ![스크린샷 2024-09-26 오후 11.57.17.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/b416465e-f8e0-4de8-9d5b-5bff6a408ec3/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.57.17.png)
    
    ![스크린샷 2024-09-26 오후 11.57.23.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/5442152c-bd92-4893-b987-e2a30aaa6344/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-26_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.57.23.png)
    

- 카테고리 필터링 조회 <br/>
GET /{accessCode}/reference-link?categoryId=
`pairRoomRepository.fetchByAccessCode`
`categoryRepository.fetchByPairRoomAndCategoryId`
`referenceLinkRepository.findByPairRoomEntity`
    
    ```java
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            ce1_0.updated_at 
        from
            category ce1_0 
        where
            ce1_0.pair_room_id=? 
            and ce1_0.id=?
    Hibernate: 
        /* <criteria> */ select
            rle1_0.id,
            rle1_0.category_id,
            rle1_0.created_at,
            rle1_0.pair_room_id,
            rle1_0.updated_at,
            rle1_0.url 
        from
            reference_link rle1_0 
        where
            rle1_0.pair_room_id=?
    Hibernate: 
        /* <criteria> */ select
            oge1_0.id,
            oge1_0.created_at,
            oge1_0.description,
            oge1_0.head_title,
            oge1_0.image,
            oge1_0.open_graph_title,
            oge1_0.reference_link_id,
            oge1_0.updated_at 
        from
            open_graph oge1_0 
        where
            oge1_0.reference_link_id=?
    ```
    
- 결과
    
    ![스크린샷 2024-09-27 오전 1.19.13.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/1e704162-5dfd-4afd-b80f-8d88f8c29916/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.19.13.png)
    
    ![스크린샷 2024-09-27 오전 1.19.16.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/a634b70d-83b5-46b5-aeaf-ff51aca90fb5/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.19.16.png)
    
    ![스크린샷 2024-09-27 오전 1.19.19.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/68ba1916-67fe-49ce-9955-73f0ce3cd0bb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.19.19.png)
    
    ![스크린샷 2024-09-27 오전 1.19.22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/a16090b9-9244-477e-94d0-c0d4e4b4d477/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.19.22.png)
    

- 생성 <br/>POST /api/{accessCode}/reference-link
`categoryRepository.fetchByPairRoomAndCategoryId`
`referenceLinkRepository.save`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at 
        from
            pair_room pre1_0 
        where
            pre1_0.access_code=?
    Hibernate: 
        /* <criteria> */ select
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            ce1_0.updated_at 
        from
            category ce1_0 
        where
            ce1_0.pair_room_id=? 
            and ce1_0.id=?
    Hibernate: 
        /* insert for
            site.coduo.referencelink.repository.ReferenceLinkEntity */insert 
        into
            reference_link (category_id, created_at, pair_room_id, updated_at, url) 
        values
            (?, ?, ?, ?, ?)
    Hibernate: 
        /* insert for
            site.coduo.referencelink.repository.OpenGraphEntity */insert 
        into
            open_graph (created_at, description, head_title, image, open_graph_title, reference_link_id, updated_at) 
        values
            (?, ?, ?, ?, ?, ?, ?)
    
    ```
    
- 결과
    
    ![스크린샷 2024-09-27 오전 12.05.02.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/5c9a4016-1772-460e-ac7c-c86c24f3c07e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.05.02.png)
    
    ![스크린샷 2024-09-27 오전 12.05.07.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/065e73a6-a805-4587-93df-7e7edda8a941/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.05.07.png)
    
    ![스크린샷 2024-09-27 오전 12.04.55.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/2c23f74b-9eac-4df2-aaae-1435b32da571/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.04.55.png)
    
    ![스크린샷 2024-09-27 오전 12.04.49.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/5f07833b-9576-4e99-a458-1c3c87072844/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.04.49.png)
    

- 삭제 DELETE /api/{accessCode}/reference-link/{id}
`openGraphRepository.deleteByReferenceLinkEntityId`
`referenceLinkRepository.deleteById`
    
    ```sql
    Hibernate: 
        /* <criteria> */ select
            oge1_0.id,
            oge1_0.created_at,
            oge1_0.description,
            oge1_0.head_title,
            oge1_0.image,
            oge1_0.open_graph_title,
            oge1_0.reference_link_id,
            oge1_0.updated_at 
        from
            open_graph oge1_0 
        where
            oge1_0.reference_link_id=?
    Hibernate: 
        select
            rle1_0.id,
            ce1_0.id,
            ce1_0.category_name,
            ce1_0.created_at,
            ce1_0.pair_room_id,
            pre1_0.id,
            pre1_0.access_code,
            pre1_0.created_at,
            pre1_0.driver,
            pre1_0.navigator,
            pre1_0.status,
            pre1_0.updated_at,
            ce1_0.updated_at,
            rle1_0.created_at,
            rle1_0.pair_room_id,
            pre2_0.id,
            pre2_0.access_code,
            pre2_0.created_at,
            pre2_0.driver,
            pre2_0.navigator,
            pre2_0.status,
            pre2_0.updated_at,
            rle1_0.updated_at,
            rle1_0.url 
        from
            reference_link rle1_0 
        left join
            category ce1_0 
                on ce1_0.id=rle1_0.category_id 
        left join
            pair_room pre1_0 
                on pre1_0.id=ce1_0.pair_room_id 
        join
            pair_room pre2_0 
                on pre2_0.id=rle1_0.pair_room_id 
        where
            rle1_0.id=?
    Hibernate: 
        /* delete for site.coduo.referencelink.repository.OpenGraphEntity */delete 
        from
            open_graph 
        where
            id=?
    Hibernate: 
        /* delete for site.coduo.referencelink.repository.ReferenceLinkEntity */delete 
        from
            reference_link 
        where
            id=?
    
    ```
    
- 결과
    
    ![스크린샷 2024-09-27 오전 12.11.42.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/f42a5012-4477-4a80-a6fa-370bba052973/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.11.42.png)
    
    ![스크린샷 2024-09-27 오전 12.11.48.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/12099e22-2e35-41db-b271-0663ee28983a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.11.48.png)
    
    ![스크린샷 2024-09-27 오전 12.11.53.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/0a5c7ba6-aa8d-4793-a567-34dcf7267a7a/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.11.53.png)
    
    ![스크린샷 2024-09-27 오전 12.11.58.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/638bbb1f-d3a5-463c-b54f-56c637b1d116/1b5b3e6b-d7c8-4ee6-969d-4214fcf52a5e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-09-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.11.58.png)