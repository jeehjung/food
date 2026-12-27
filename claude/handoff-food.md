# Handoff — 2026-12-27 food (핫한 레시피 찾기)
환경·배포 절차: ENVIRONMENTS.md. 개발 브랜치 이름은 develop

## 현재 상태
- main 3d61fdc(#15), develop 38241b6: 파일 차이 없음(develop은 병합 커밋 때문에 15개 뒤)

## 한 일
- 11-27~12-01 app-dashboard용 방문·기능 사용·Gemini 호출 기록
- 11-26 레시피 만들기 전 원본 영상 고르기, 기본 Gemini 키는 서버·개인 키 선택, 조회수 따로 한 줄
- 11-25 PWA와 설치 안내

## 주의
- 공개 레포: 비밀값·개인정보 금지
- index.html은 main·develop 동일하게 유지(접속 도메인으로 개발/운영 판별)

## 미해결
- Cloudflare 자체 빌드(Workers Builds: food-recipe-api, food-recipe-api-dev)가 12-01부터 실패로 표시됨. 원인 미확인(로그는 Cloudflare 대시보드). 실제 배포는 GitHub Actions가 하며 12-01 성공 → 중복 연결이면 해제 검토
