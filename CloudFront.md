## CloudFront 404 Error
- 로컬환경에서는 에러 없이 잘 작동하고 그랬지만 S3 버킷에 저장 후 CloudFront를 이용해 배포를 하니 콘솔창에 404 Error가 뜨는 상황
---
### 원인
- s3에 SPA(single page Aplication)을 이용해 구성하면 Redirect가 발생해 403/404 같은 Access Denied가 발생.
---
### 해결
- 배포 > 오류페이지 > 사용자 정의 오류 응답 생성 > 응답 페이지 경로(/index.html) 설정 > http 응답 코드(200:확인)
![image](https://user-images.githubusercontent.com/105590167/232348251-d33cfd57-696d-4e9d-8dfd-bc54a9ceb8b1.png)
