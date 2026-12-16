# 선생님께 드릴 말씀 - 배포 안내

## 포함 파일
- `index.html`: 웹앱
- `database.rules.json`: Firebase Realtime Database 규칙 예시

## 1. Firebase 설정
`index.html` 맨 아래의 `firebaseConfig`에서 `apiKey` 값을 Firebase 콘솔의 웹 앱 설정값으로 바꾸세요.
나머지 프로젝트 정보는 현재 프로젝트 `teacher-word` 기준으로 입력되어 있습니다. Firebase 콘솔에서 실제 값과 일치하는지 확인하세요.

Firebase Authentication에서 익명 로그인을 활성화해야 합니다.
Realtime Database 주소는 `https://teacher-word-default-rtdb.firebaseio.com` 입니다.

## 2. 데이터베이스 규칙
테스트용으로 인증 사용자만 읽고 쓰게 하려면 아래 규칙을 사용할 수 있습니다.
단, 익명 인증은 누구나 받을 수 있으므로 실제 접근 제어가 필요한 경우에는 더 엄격한 규칙/서버 검증을 추가해야 합니다.

## 3. GitHub Pages
저장소 최상위(root)에 `index.html`을 업로드한 뒤 Settings > Pages > Deploy from a branch > main > /(root) > Save를 선택하세요.

## 주의
- 어근 중복 검사는 브라우저 안의 규칙 기반 근사 판별입니다. 한국어의 모든 활용형/파생어를 완벽하게 판별하지는 못합니다.
- 종결 표현 판별도 대표 어미 목록 기반이며 완전한 형태소 분석기는 아닙니다.
- 현재 구조는 같은 모임 코드 사용자끼리 실시간 공유하며, 참여자별 1회 입력과 최대 28개 어절을 지원합니다.
- 모임 코드는 비밀번호가 아닙니다. 개인정보나 민감한 내용을 입력하지 마세요.
- Firebase Spark 무료 요금제 사용량 한도와 최신 약관을 확인하세요.
