# Sprint 1 — 프로젝트 기반 구성 및 사용자 흐름 정리

## Assignments

### 김형빈 (A)

- [ ] Spring 기본 프로젝트·공통 의존성 및 MySQL 연결 설정 구성 [(#3)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/3)
- [ ] 팀원별 로컬 MySQL 연결 지원·실행 안내 및 결과 확인 [(#4)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)
- [ ] (선택) 요구사항 정의서 기반 ERD 설계 및 설계 의도 공유

### 김예진 (B)

- [ ] 공통 코드로 개인 로컬 MySQL 연결 확인 및 결과 공유 [(#4)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)
- [ ] 식당을 찾고 리뷰를 남기는 과정을 사용자 입장에서 정리 [(#6)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/6)
- [ ] (선택) 요구사항 정의서 기반 ERD 설계 및 설계 의도 공유

### 박승민 (C)

- [ ] 공통 코드로 개인 로컬 MySQL 연결 확인 및 결과 공유 [(#4)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)
- [ ] Spring Security 인증·인가 초기 설정 [(#5)](https://github.com/DKU-RedBeanz/Web-2-Back/issues/5)
- [ ] (선택) 요구사항 정의서 기반 ERD 설계 및 설계 의도 공유

## 이번 스프린트

- 마감: **2026-09-23(수)** · [Sprint 1 마일스톤](https://github.com/DKU-RedBeanz/Web-2-Back/milestone/1)
- 작업 방법·선행 조건·제출물·완료 기준은 **각 이슈 본문**에서 확인합니다.
- 담당자 이름은 확정됐으며 GitHub 계정 확인 후 실제 Assignee를 지정합니다.

## 작업 배경

- **공통 프로젝트:** 세 사람이 같은 출발점에서 개발하도록 프로젝트·라이브러리와 MySQL 연결 설정을 함께 구성하고, 김형빈님이 본인 DB에서 먼저 검증합니다(#3).
- **MySQL 연결:** 같은 코드에 각자의 환경변수를 적용해 개인 로컬 MySQL에 연결합니다. 김형빈님이 실행 안내와 오류 해결을 돕고 세 사람 모두 연결 결과를 공유합니다(#4). 로컬 개발·테스트 DB는 개인 MySQL입니다.
- **인증·인가 초기 설정:** 누구인지 확인하는 인증과 할 수 있는 일을 구분하는 인가의 기반을 준비합니다. 실제 회원가입·DB 로그인·JWT 구현은 이번 범위에 포함하지 않습니다.
- **사용자 흐름 정리:** 식당을 찾고 리뷰를 남길 때 필요한 화면·정보·행동을 사용자의 말로 정리합니다. API나 CRUD 지식, 코드 작성은 필요하지 않습니다.

MySQL 연결까지 검증한 공통 프로젝트(#3)가 병합되면 팀원별 연결 재현(#4)과 Security 구현(#5)을 진행할 수 있습니다. 사용자 흐름 정리는 독립적으로 시작할 수 있습니다. 김예진님의 Gradle 이슈는 연결 재현 전에 확인하되, 사용자 흐름 과제는 먼저 진행할 수 있습니다.

## 전원 선택 — ERD 설계

[요구사항 정의서](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Requirements)

요구사항 정의서를 기준으로 원하는 팀원은 ERD와 설계 의도를 준비합니다. **필수 제출은 아닙니다.** 멘토도 별도 설계안을 준비하며, 다음 회의 때 팀원이 제안한 방향을 최대한 살려 함께 검토합니다. 이번에는 별도 ERD 이슈를 생성하지 않았습니다.

## 진행 방법

이슈에 진행 상황·질문·결과를 남기고, 코드 변경은 PR로 제출합니다. 코드 변경 없는 연결 재현 결과는 연결 지원 이슈(#4)에 남기면 됩니다. 멘토가 리뷰와 완료 기준을 확인한 뒤 병합·종료합니다.

[작업 및 코드 리뷰 절차](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Work-and-Review) · [Process](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Assignments) · [Home](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Home)
