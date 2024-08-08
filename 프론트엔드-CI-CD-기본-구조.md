## 브랜치 구조

<img width="725" alt="스크린샷 2024-08-08 오후 3 56 38" src="https://github.com/user-attachments/assets/3c8f9608-b06f-42e2-aa11-e58186929407">

## CI

## CD
![스크린샷 2024-08-08 오후 2 29 45](https://github.com/user-attachments/assets/632b23f1-c9bf-45ad-b9d7-6a6fee89fb1a)
- 프론트엔드 프로젝트를 정적 파일로 빌드합니다.
- 간단한 Node.js 웹 서버를 설정하여 빌드된 정적 파일을 제공할 수 있도록 합니다.
- 위의 과정을 `Dockerfile` 로 작성하여 도커 이미지를 생성하고 컨테이너로 실행할 수 있도록 합니다.
- `Github Actions` 로 코드가 푸시될 때마다 자동으로 도커 이미지를 빌드하고 푸시하며, 배포 서버에서 해당 이미지를 사용하여 컨테이너를 실행하도록 자동화합니다.
