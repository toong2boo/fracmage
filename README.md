# 분수 마법사 배포 방법

구성: GitHub Pages(호스팅) + PWA(홈 화면 설치) + Firebase(로그인·리더보드)

## 파일 구성
- `index.html` — 게임 본체 (Firebase 설정값 교체 필요)
- `manifest.webmanifest` — PWA 정보 (앱 이름, 아이콘)
- `sw.js` — 서비스 워커 (오프라인 캐시)
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png` — 분수 괴물 아이콘

## 1. Firebase 프로젝트 만들기
1. https://console.firebase.google.com 접속, 프로젝트 추가 (이름 예: bunsu-mabeobsa)
2. 왼쪽 메뉴 **빌드 > Authentication > 시작하기 > 이메일/비밀번호** 사용 설정
3. 왼쪽 메뉴 **빌드 > Firestore Database > 데이터베이스 만들기** (프로덕션 모드, 위치 asia-northeast3 서울 권장)
4. 프로젝트 설정(톱니바퀴) > 일반 > 내 앱 > 웹 앱 추가(</> 아이콘) > 앱 등록
5. 화면에 나오는 `firebaseConfig` 값을 복사

## 2. 게임 파일에 설정값 넣기
`index.html` 안에서 `firebaseConfig`를 찾아 복사한 값으로 교체합니다.
설정값이 비어 있으면 게임은 로컬 기록 모드로 동작합니다(같은 기기에서만 기록 유지).

## 3. Firestore 보안 규칙
Firestore > 규칙 탭에 아래를 붙여넣고 게시합니다.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /scores/{doc} {
      allow read: if true;
      allow create: if request.auth != null
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.score is int
        && request.resource.data.score >= 0
        && request.resource.data.score <= 10000000;
      allow update, delete: if false;
    }
    match /players/{uid} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## 4. GitHub에 올리기
1. https://github.com 에서 새 저장소 생성 (예: bunsu-mabeobsa, Public)
2. 이 폴더의 파일 전체를 저장소에 업로드 (웹에서 "uploading an existing file"로 드래그 가능)
3. 저장소 **Settings > Pages > Branch: main / (root)** 선택 후 저장
4. 잠시 뒤 `https://<아이디>.github.io/bunsu-mabeobsa/` 주소로 접속 가능

## 5. PWA 설치 확인
- 안드로이드 Chrome: 주소 접속 후 메뉴 > 앱 설치 또는 홈 화면에 추가
- 아이폰 Safari: 공유 버튼 > 홈 화면에 추가
- 분수 괴물 아이콘으로 숏컷이 생기고, 전체 화면으로 실행됩니다

## 6. 업데이트할 때
파일을 고쳐 GitHub에 다시 올리면 반영됩니다. 서비스 워커 캐시 때문에 바로 안 바뀌면
`sw.js`의 `CACHE` 버전 숫자(v1 → v2)를 올려주세요.

## 주의
- Firebase 설정값(apiKey 등)은 공개돼도 되는 값입니다. 보안은 위 규칙으로 막습니다.
- 점수는 클라이언트에서 보내므로 완전한 조작 방지는 어렵습니다. 규칙의 점수 상한으로 1차 방어만 합니다.
- Firebase 무료 요금제(Spark)로 가족·친구 규모는 충분합니다.
