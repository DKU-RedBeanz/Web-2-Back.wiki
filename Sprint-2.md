# Sprint 2 — 식당 조회 API 및 회원 기능 구현

## Assignments

### 김형빈 (A) — 회원·인증 API

- [ ] [유저 도메인 및 회원가입 API 구현 (#8)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/8)
- [ ] [로그인·로그아웃·내 정보 조회 API 구현 (#9)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/9)

### 김예진 (B) — 와이어프레임 기반 식당 조회 API

- [ ] [식당 도메인 설계 및 목록·상세 조회 API 구현 (#10)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/10)

### 박승민 (C) — Security 초기 구성 계속

- [ ] Spring Security 인증·인가 초기 설정 완성 [(#5)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/5)
- [ ] 김형빈님과 인증 방식·담당 경계를 합의하고 회원 API와 연결
- Sprint 1 과제를 이어서 진행합니다.

## 이번 스프린트

- 시작: **2026-09-23(수)**
- 마감: **2026-09-30(수)**
- 작업 방법·선행 조건·제출물·완료 기준은 각 이슈 본문에서 확인합니다.
- 담당자는 확정했으며 GitHub Assignee는 계정 확인 후 지정합니다.

## 작업 배경

- **회원 기능:** 김형빈님이 User 테이블과 회원가입을 먼저 구현하고, 이후 로그인·로그아웃·내 정보 조회를 작은 PR로 나눠 진행합니다.
- **식당 조회:** 김예진님이 [맛집 추천 앱 피그마](https://www.figma.com/make/DBkLaRbVn8yyLIelwA81Gu/맛집-추천-앱?t=y9B5mxTqRV0FjguP-1)를 보고 목록·상세 화면에 필요한 정보와 조건을 정리합니다. 이번에는 식당 조회와 카테고리 필터에 집중합니다.
- **Security:** 박승민님이 공개·로그인 필요·권한 제한의 차이를 테스트하고 인증 기반을 완성합니다. 회원 테이블·회원 업무 로직은 김형빈님이 담당하고, 보안 설정·인증 처리 연결 방식은 함께 합의합니다.

공통 프로젝트를 받고 개인 MySQL 연결을 확인한 뒤 DB를 사용하는 API를 구현합니다. 미완료 연결 확인과 환경 오류 해결은 [#4](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)에서 이어갑니다. 화면 분석과 요청·응답 설계는 실행 환경 문제와 독립적으로 먼저 진행할 수 있습니다.

## 진행 방법

이슈에 진행 상황·질문·결과를 남기고 코드 변경은 PR로 제출합니다.

멘토 승인 후 PR 작성자가 작업 브랜치를 `dev`에 Squash and merge합니다. 승인 후 코드를 수정했다면 재리뷰를 요청하고 다시 승인받습니다. 완료 기준을 충족한 이슈는 멘토가 종료합니다.

[작업 및 코드 리뷰](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Work-and-Review) · [Process](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Assignments) · [요구사항](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Requirements)
