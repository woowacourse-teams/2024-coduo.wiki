# 코딩해듀오 DB 쿼리

## 페어룸

### 1. 생성 <br/>
```
POST /api/pair-room
pairRoomRepository.findAll
pairRoomRepository.save
```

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

    
### 결과
![image](https://github.com/user-attachments/assets/1712a95a-b4ef-431b-96da-132952cbb5f3)
![image](https://github.com/user-attachments/assets/564e2df2-343c-4f75-9187-549cb19f6085)
![image](https://github.com/user-attachments/assets/b548c403-3f5f-465c-940d-e932b0895f6b)

<br/> 
<br/>

### 2. 조회 <br/>
```
GET /api/pair-room <br/>
pairRoomRepository.fetchByAccessCode
timerRepository.fetchTimerByPairRoomId
```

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

### 결과
    
![image](https://github.com/user-attachments/assets/265ff53d-42a3-4f91-9ddc-4adaa31c257c)
![image](https://github.com/user-attachments/assets/629914a7-9bd6-462c-815d-5347f55a8fde)

<br/> 
<br/>

### 3. 페어 교체 및 페어룸 상태 변경
```
PATCH /api/pair-room/{accesscode}/pair-swap/status
pairRoomRepository.fetchByAccessCode
```
   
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/ba71a265-786f-4fe3-ab2e-927a9ad376fe)    
![image](https://github.com/user-attachments/assets/2de18ee5-0a5b-495d-a20f-0ef791279116)
![image](https://github.com/user-attachments/assets/cf12aac8-08d3-4bee-a65c-ebbe626c04db)
![image](https://github.com/user-attachments/assets/b976f5d5-e8ba-4e4b-b5fe-d857c2a6df20)

<br/>    
<br/>
<br/>

## 투 두

### 1. 조회 <br/>
```
GET /api/{accessCode}/todos 
pairRoomRepository.findByAccessCode
todoRepository.findAllByPairRoomEntityOrderBySortAsc
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/18ded46b-7c7f-46e4-bfef-9b575d470df5)
![image](https://github.com/user-attachments/assets/fb17bcbe-f78a-4296-9694-f936cd5972a0)
    
<br/> 
<br/>

### 2. 생성 <br/>
```
POST /api/{accessCode}/todos
pairRoomRepository.findByAccessCode
todoRepository.findTopByPairRoomEntityOrderBySortDesc
todoRepository.save
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/79b2c2ab-0484-4ccd-9ced-c690af27c9ad)
![image](https://github.com/user-attachments/assets/6d39a5b4-9ed7-4074-87d9-39646a2eacfb)
![image](https://github.com/user-attachments/assets/85146475-6b47-4425-8f1d-672c9978e240)

<br/>
<br/>

### 3. 토글(checked, contents) <br/>
```
PATCH todos/{accessCode}/{todoId}/checked, contents
todoRepository.fetchById
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/7b78a62c-f5a6-4eb9-8ec0-fb69b7885955)
![image](https://github.com/user-attachments/assets/c86e8ef5-eec8-482b-b305-8e166cf71eb5)
   
<br/> 
<br/>

### 3. 토글(order) <br/>
```
PATCH todos/{accessCode}/{todoId}/order
todoRepository.findAllByPairRoomEntityOrderBySortAsc
todoRepository.save
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/3e3b038f-69e5-47f0-97d6-0cc113eba3f6)
![image](https://github.com/user-attachments/assets/41dd9f56-8321-411d-8a85-b74da1c581b7)
![image](https://github.com/user-attachments/assets/acdc6f07-7d8e-4e98-80c1-95150b08ca99)

<br/>    
<br/>
<br/>

## 카테고리

### 1. 조회 <br/>
```
GET /api/{accessCode}/category
pairRoomRepository.fetchByAccessCode
categoryRepository.findAllByPairRoomEntity
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/b5580a0e-7684-4d84-a5d7-bd277db1ad4f)
![image](https://github.com/user-attachments/assets/730f4233-3538-4ab8-868b-5f59a5993587)
 
<br/>
<br/>

### 2. 생성 
```
POST /api/{accessCode}/category
pairRoomRepository.fetchByAccessCode
categoryRepository.save
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/a803988a-458b-4152-8de8-779f90c8f150)
![image](https://github.com/user-attachments/assets/14de4a59-c035-40e5-8293-99606150811c)
![image](https://github.com/user-attachments/assets/273507da-b7f8-41a3-af88-0130a0356d56)
   
<br/> 
<br/>

### 3. 수정 <br/>
```
PATCH /api/{accessCode}/category
pairRoomRepository.fetchByAccessCode
categoryRepository.fetchByPairRoomAndCategoryId
```
    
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
    
### 결과

![image](https://github.com/user-attachments/assets/041839ae-69c8-41f6-b802-ae6c33d75743)
![image](https://github.com/user-attachments/assets/7a69c3ad-e43f-439b-8330-7fbefe61a9ae)
![image](https://github.com/user-attachments/assets/cbd5bdff-f1fc-4725-831b-e848111ca6fc)
    
<br/>
<br/>

### 4. 삭제 <br/>
```
DELETE /api/{accessCode}/category/{categoryId}
pairRoomRepository.fetchByAccessCode
categoryRepository.existsByIdAndPairRoomEntity
pairRoomRepository.fetchByAccessCode
categoryRepository.fetchByPairRoomAndCategoryId
referenceLinkRepository.findByPairRoomEntity
categoryRepository.deleteCategoryByPairRoomEntityAndId
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/aae0b495-dcdb-48d9-8d94-01353969508e)
![image](https://github.com/user-attachments/assets/fa3d77f0-f6ed-44ef-8086-d6cc4423eea0)
![image](https://github.com/user-attachments/assets/497a8282-248e-4c74-ad27-15d1dbcb102d)
![image](https://github.com/user-attachments/assets/46179f15-3e3b-4f29-a31f-621dbe3b091f)
![image](https://github.com/user-attachments/assets/c7125eef-6833-4564-8c64-71761f25b707)
![image](https://github.com/user-attachments/assets/333ba7d0-af5c-4e8c-8e73-7b16e201d1d3)
![image](https://github.com/user-attachments/assets/e6f83fc7-7daf-47fa-80fc-b035b2016f3a)
   
<br/>
<br/>
<br/>

## 레퍼런스 링크

### 1. 조회 <br/>
```
GET /{accessCode}/reference-link
pairRoomRepository.fetchByAccessCode
referenceLinkRepository.findByPairRoomEntity
openGraphRepository.findByReferenceLinkEntityId
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/90e135ba-856f-4b7c-8b97-3ba26b000b3c)
![image](https://github.com/user-attachments/assets/f56213e7-7adc-41f0-be07-d3a3232f8c8e)   
![image](https://github.com/user-attachments/assets/56cb650a-2eae-40d7-8944-6bae162f19d1)
    
<br/>
<br/>

### 2. 카테고리 필터링 조회 <br/>
```
GET /{accessCode}/reference-link?categoryId=
pairRoomRepository.fetchByAccessCode
categoryRepository.fetchByPairRoomAndCategoryId
referenceLinkRepository.findByPairRoomEntity
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/b2a45fc3-473b-449a-9872-44804d350dac)
![image](https://github.com/user-attachments/assets/bdcfabac-d2e2-441a-9911-bd92de23eefe)
![image](https://github.com/user-attachments/assets/b5b3774f-ae9c-43fe-b4ae-7b853b06aa24)
![image](https://github.com/user-attachments/assets/54998ad4-3089-41e5-85dd-53d379662ed4)
    
<br/>
<br/>

### 3. 생성 <br/>
```
POST /api/{accessCode}/reference-link
categoryRepository.fetchByPairRoomAndCategoryId
referenceLinkRepository.save
```
    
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
    
### 결과

![image](https://github.com/user-attachments/assets/b1b7fcfe-0e2d-424a-a603-3db580e2ee20)
![image](https://github.com/user-attachments/assets/b96910b6-0d95-4062-947d-6d4acf844cdb)    
![image](https://github.com/user-attachments/assets/5e31f09b-821d-4426-869a-eaed85ff3e2e)
![image](https://github.com/user-attachments/assets/bb8708c0-acba-4cab-b8f7-d2fd0d9897af)
    
<br/>
<br/>

### 4. 삭제 
```
DELETE /api/{accessCode}/reference-link/{id}
openGraphRepository.deleteByReferenceLinkEntityId
referenceLinkRepository.deleteById
```
    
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
    
### 결과
    
![image](https://github.com/user-attachments/assets/6447edee-d3fd-4f51-838c-1019a6af74eb)
![image](https://github.com/user-attachments/assets/a56f50ed-6c63-4cef-86e0-06384951e301)
![image](https://github.com/user-attachments/assets/6b4aef57-2ea8-421c-8d11-088f4d540b3e)
![image](https://github.com/user-attachments/assets/0c7a9d7c-7332-4493-a4de-cc248bcf9caf)