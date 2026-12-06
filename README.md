# 우리집 가계부

개인용 가계부 앱 (휴대폰 화면 기준). 한 파일 `index.html`.

- 로그인: 구글 계정 (Firebase Authentication)
- 저장: Cloud Firestore `meta/main` (고정 지출·예산·메모 등) + `entries/{id}` (내역)
- 누가 볼 수 있는지는 Firebase 콘솔의 Firestore 규칙에서 정함 (이 저장소에는 개인 정보 없음)
- 시험: 주소 끝에 `?local` 을 붙이면 인터넷 저장 없이 이 기기 안에만 저장
