# TO-DO — 백엔드 프로젝트 준비 체크리스트

2026-09-16 기준으로 대화에서 확정한 사항과 GitHub 상태를 반영했으며, 브랜치 보호·병합 절차와 PR #2·#7 병합 상태는 2026-09-23에 갱신했습니다. **문서 준비 완료와 학생의 구현·과제 완료는 구분**합니다. 확인하지 못한 제출 결과는 완료로 표시하지 않습니다.

## 완료 — 프로젝트 방향과 문서 준비

- [x] 프로젝트명과 목적 확정: 레드빈즈 웹개발 프로젝트 2팀 / 학교 주변 맛집·식당 리뷰 및 평점 사이트
- [x] 핵심 영역 선정: 학교·식당·리뷰/평점·사용자
- [x] Java 21·Spring Boot 4.1.1·Gradle Groovy·YAML·기본 패키지 기준 확정
- [x] 로컬 개발·테스트 DB를 개인 로컬 MySQL로 확정
- [x] 초기 README와 Issue·PR 템플릿을 main에 반영 — [PR #1 병합 완료](https://github.com/DKU-RedBeanz/Web-2-Back/pull/1)
- [x] Git 컨벤션 및 작업·코드 리뷰 절차 위키 게시
- [x] 위키 탐색 구성: 협업 가이드 / Process / 회의 / 기타
- [x] [Sprint 0 과제](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Sprint-0) 기록 — 당시 H2 실습과 현재 MySQL 기준 구분
- [x] [Sprint 1 과제](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Sprint-1) 게시 — 공통 프로젝트·MySQL 연결·Security 초기 설정·사용자 흐름 정리
- [x] [회의 목록](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Meetings)과 [금일 회의록 초안](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Meeting-2026-09-16) 작성
- [x] [로컬 환경](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Local-Development)·[아키텍처 구성안](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Architecture)·[ERD/RDS 준비 문서](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/ERD-and-RDS) 게시
- [x] README의 상세 안내를 위키로 분리하는 [PR #2 제출](https://github.com/DKU-RedBeanz/Web-2-Back/pull/2)

- [x] 담당자 확정: A 김형빈 / B 김예진 / C 박승민
- [x] Sprint 0 제출 현황 확인: 김형빈·박승민 제출 완료, 김예진은 Gradle 이슈로 미제출(멘토 전달 기준)

- [x] [Sprint 1 마일스톤](https://github.com/DKU-RedBeanz/Web-2-Back/milestone/1) 생성 — 2026-09-23(수) 마감, 작업 이슈 4개 연결 완료
- [x] Process 분류와 애자일·스프린트 작성용 페이지 마련

## 바로 진행할 준비 작업

- [x] README 정리 [PR #2 병합 완료](https://github.com/DKU-RedBeanz/Web-2-Back/pull/2) — 2026-09-19
- [x] dev 브랜치 생성 — 2026-09-23 존재 확인
- [x] 브랜치 보호·필수 리뷰 설정 — `main`·`dev`에 PR 및 승인 1명 필수, 코드 변경 커밋 Push 시 기존 승인 해제, 우회 대상 없음 ([활성 규칙](https://github.com/DKU-RedBeanz/Web-2-Back/rules/23856386))
- [x] 병합 담당 절차 변경 — PR #7까지 멘토가 병합, 이후에는 멘토 승인 후 PR 작성자가 `dev`에 Squash and merge. 승인 후 코드 수정 시 재리뷰·재승인
- [ ] 담당자 GitHub 계정 확인 — 담당: 멘토
- [x] Sprint 1 작업 이슈 4개 생성 및 마일스톤 연결 — [#3](https://github.com/DKU-RedBeanz/Web-2-Back/issues/3), [#4](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4), [#5](https://github.com/DKU-RedBeanz/Web-2-Back/issues/5), [#6](https://github.com/DKU-RedBeanz/Web-2-Back/issues/6)
- [ ] GitHub 계정 확인 후 실제 Assignee 지정 — 담당: 멘토
- [ ] MySQL·Gradle 세부 버전 확정 — 담당: 멘토·A
- [ ] 김예진님의 Gradle 이슈 원인 확인·해결 지원 및 Sprint 0 제출 확인 — 담당: 김예진·멘토
- [ ] 금일 회의록의 실제 참석자·시간·현장 논의 보완 — **현재 대화 기반 초안**, 담당: 멘토

## 이번 주 — Sprint 1 수행

상세 수행 방법과 제출물은 [Sprint 1](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Sprint-1)를 기준으로 합니다.

- [ ] 김형빈 (A): 기본 프로젝트·공통 의존성·`.env` 가져오기·`.env.example` 제공·개인 `.env` Git 제외·MySQL 연결 설정·검증 코드 구성, 본인 DB에서 SELECT 1 확인 후 PR 병합 [(#3)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/3)
- [ ] 김형빈 (A): IDE 공통 실행 안내 작성·연결 오류 해결 지원·세 사람 결과 취합 [(#4)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)
- [ ] 김예진 (B): 병합된 동일 코드로 개인 로컬 MySQL 연결 재현 [(#4)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)
- [ ] 박승민 (C): 병합된 동일 코드로 개인 로컬 MySQL 연결 재현 [(#4)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)
- [ ] 멘토: 세 사람의 SELECT 1 결과와 제출물 확인

**초기 공통 프로젝트는 [PR #7](https://github.com/DKU-RedBeanz/Web-2-Back/pull/7) 병합으로 `main`에 반영됐으며, 2026-09-23 확인 시 `dev`에도 같은 코드가 있습니다.** B·C는 공통 코드로 개인 로컬 MySQL 연결을 확인합니다. 개인별 연결 결과와 과제 완료 여부는 연결된 이슈에서 확인하며, PR 병합만으로 모두 완료 처리하지 않습니다.

Sprint 1의 최신 작업 범위와 완료 기준은 연결된 이슈를 따릅니다. Security 초기 설정과 사용자 흐름 정리를 포함하며 ERD는 전원 선택 과제입니다. 실제 회원가입·DB 로그인·CRUD·RDS 연결은 제외합니다.

## 다음 주 및 후속 결정

- [ ] ERD 관계·키·제약조건·삭제 정책·평점 집계 방식 결정 — 멘토·팀원
- [ ] 도메인별 CRUD 담당과 공통 설정 책임 확정 — 멘토·A/B/C
- [ ] 프로젝트 전용 RDS DB·계정·접속 환경 준비 및 연결 확인 — 멘토, 연결 담당은 회의에서 확정
- [ ] API 경로·응답 형식·인증 방식 합의 — 멘토·A/B/C
- [ ] 다음 스프린트 과제와 제출 기한 확정·게시 — 멘토
- [ ] CI 구성 범위 및 담당 결정 — **현재 workflow 0개**, 멘토·A

GitHub 계정과 이슈가 정해지면 각 항목에 계정·이슈 링크를 추가합니다. 문서 초안 작성만으로 ERD·RDS·아키텍처 구현을 완료 처리하지 않습니다.

---

[시작하기](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/시작하기) · [Process — 과제 운영 및 기록](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Assignments)
