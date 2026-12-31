# 제때약 (Jette-Yak)

> 본인과 가족의 복약 일정을 한곳에서 관리하고, 제때 알림을 받는 웹/PWA 서비스

| 항목 | 내용 |
|---|---|
| 기간 | 2026.09.14 ~ 2026.10.08 |
| 인원 | 4인 팀 (본인: 팀장) |
| 체험판 | [서비스 보기](https://jette-yak-portfolio-demo.onrender.com/login) (첫 접속 시 30초 정도 소요) |
| 시연 영상 | [YouTube](https://youtu.be/I-fsd66Os_8) |
| 팀 원본 저장소 | [jws909/Jette-Yak](https://github.com/jws909/Jette-Yak) |

## 화면

| 메인 | 캘린더 |
|---|---|
| ![메인](docs/screenshots/02-main.png) | ![캘린더](docs/screenshots/03-calendar.png) |

| 가족 | 복약 보고서 |
|---|---|
| ![가족](docs/screenshots/04-family.png) | ![복약 보고서](docs/screenshots/09-family-report.png) |

화면의 회원과 약은 연습용 가짜 데이터이며, 아래 개인 전환 버전에서 촬영

## 주요 기능

- 처방전 사진 OCR 분석을 통한 약 등록
- DUR(의약품안전사용서비스) 기반 주의사항 안내
- 개인·가족 복약 캘린더와 복약 알림
- AI 복약 상담과 커뮤니티
- 홈 화면 설치(PWA)와 웹 푸시 알림

## 본인 역할

- 프로젝트 주제 제안, 팀장으로서 개발 일정 계획 참여
- 복약 일정 조회·추가·삭제, 복용 체크, 월별 요약 등 캘린더 API 7개와 화면 구현
- 가족 초대·수락, 비회원 가족 프로필 등록, 구성원 삭제 등 가족 API 6개의 초기 버전과 트랜잭션 처리 구현
- 가족 캘린더·체크리스트와 인쇄용 복약 보고서 구현
- 모든 페이지에서 동작하는 30분 전·정시 복약 알림 구현

## 트러블슈팅: 정시보다 늦을 수 있는 복약 알림

- **문제**: 페이지에 들어온 시점부터 60초마다 검사해, 알림이 최대 1분 가까이 늦을 수 있는 구조
- **해결**: 다음 분 00초까지 남은 시간을 계산해 `setTimeout`으로 첫 검사 시점을 맞추고, 이후 `setInterval`로 60초마다 검사
- **결과**: 분이 바뀌는 시점에 맞춰 알림 확인, 캘린더에서 전체 페이지로 확장

## 기술 스택

| 구분 | 기술 |
|---|---|
| 백엔드 | Java 21, Spring Framework 5.3, MyBatis, Maven |
| 데이터베이스 | Oracle |
| 프론트엔드 | React 19, React Router, Vite |
| 외부 API | Gemini API, 공공데이터포털(식약처) API |
| 배포 | Docker Compose, Nginx |

## 폴더 구조

```text
backend/    Spring 서버와 MyBatis 매퍼
frontend/   React 화면
mobile/     Expo 모바일 앱
docs/       PWA·푸시·점검 문서
tools/      테스트와 이미지 생성 도구
```

## 실행 방법

Oracle DB와 외부 API 키 필요

1. `backend/src/main/resources/config/db.properties` 생성 ([작성 예시](backend/src/main/resources/config/db_properties_readme.txt))
2. API 키를 환경변수로 등록 ([공공데이터 API](backend/API_KEY_SETUP.md), [Gemini API](backend/GEMINI_SETUP.md))
3. `backend`를 Tomcat 8080 포트로 실행
4. 프론트 실행

```bash
cd frontend
npm install
npm run dev
```

## 개인 추가 학습

팀 프로젝트 종료 후 Spring Boot, PostgreSQL, JPA(캘린더), Spring Security, TypeScript 전환 학습 (AI 도구 활용)

→ [jette-yak-spring-boot](https://github.com/a77528221-alt/jette-yak-spring-boot)

## 문서

- [모바일 웹·PWA 실행과 테스트](docs/pwa.md)
- [웹 푸시 알림 설정](docs/web-push.md)
- [성분 인덱스 복구와 회귀 검사](docs/ingredient-index.md)
- [프로젝트 마무리 진행표](docs/finalization-plan.md)
