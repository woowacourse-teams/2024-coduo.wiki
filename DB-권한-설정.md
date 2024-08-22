![image](https://github.com/user-attachments/assets/6dd7aae6-0e35-4a5d-9eeb-11bdcc38f0b2)

## 방법

1. root 권한으로 접근
2. 유저 생성
    1. `create user {사용자 ID}@localhost identified by '{비밀번호}';` 
3. 유저 권한 부여
    1. `grant select, insert, update, delete on {DB table}.* to {사용자 ID}@localhost;`
4. 권한 확인
    1. `show grants for {사용자 ID}@localhost;`
