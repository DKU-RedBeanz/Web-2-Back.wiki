# Sprint 0 — 환경 세팅 및 API·데이터 기획

사용자가 전달한 당시 과제 공지와 기존 대화를 정리한 기록입니다. 제출 현황은 2026-09-16 멘토가 전달한 내용을 반영했습니다. 제출물의 세부 검토·피드백 여부는 별도로 확인합니다.

> 당시 개인 실습에는 H2 Database가 포함되어 있었습니다. 이 페이지는 당시 안내를 보존합니다. **Sprint 1 이후 공통 프로젝트의 로컬 개발·테스트 DB는 개인 로컬 MySQL**이며, 현재 설정은 [로컬 환경 안내](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Local-Development)를 따릅니다.

## 목표

Java 21과 Spring Boot 실행 환경을 준비하고, 주요 라이브러리의 역할을 이해하며, 프로젝트에 필요한 기능·API·데이터를 기획합니다.

## 기간·제출 기한

- 당시 안내: **다음 주 회의 시작 전까지 카톡방에 과제 3종 인증 및 공유**.
- 정확한 시작일·마감 날짜·시각: 확인 필요.
- 제출 대상: 백엔드 팀원 전원, 개인별 제출.
- 진행 상태: 3명 중 2명 제출 완료 / 김예진님은 Gradle 이슈로 미제출.

## 선행 조건

IntelliJ와 JDK 21 LTS를 준비합니다. [Spring Initializr](https://start.spring.io/)에서 당시 첨부 캡처와 동일하게 설정합니다. 캡처 기준은 Java 21, Spring Boot 4.1.1, Gradle Groovy, Jar, YAML, Group `com.redbeanz`, Artifact `redbeanz-backend`, Package `com.redbeanz.backend`입니다.

## 과제 1. Java 21 & Spring Boot 환경 세팅

1. Spring Initializr에서 프로젝트를 생성하고 Spring Security를 포함한 아래 의존성을 선택합니다.
2. GENERATE로 ZIP을 내려받아 압축을 해제하고 IntelliJ에서 프로젝트 폴더를 엽니다.
3. IntelliJ의 Project SDK와 Gradle JVM을 모두 21로 설정합니다.
4. 의존성 다운로드가 끝나면 Application 클래스의 main 메서드를 실행합니다.
5. 콘솔에 `Started …Application`이 표시된 실행 성공 화면을 캡처해 카톡방에 공유합니다.

아직 API를 구현하지 않았으므로 기본 주소에서 원하는 화면이 나오지 않아도 괜찮습니다. Spring Security를 추가하면 로그인 화면이 나타날 수 있으며, API·Swagger 접근 설정은 스터디에서 함께 진행하는 범위입니다.

## 과제 2. 필수 라이브러리 추가 및 숙지

| 당시 라이브러리 | 학습할 역할 |
|---|---|
| Spring Web | React와 데이터를 주고받는 REST API 개발 |
| Lombok | Getter·생성자 등 반복 코드 감소 |
| Validation | 필수 입력·이메일 형식·문자열 길이 등 요청 데이터 검증 |
| Spring Data JPA | Java 객체를 이용한 DB 저장·조회·수정·삭제 |
| H2 Database | 별도 DB 서버 없이 사용하는 당시 실습용 데이터베이스 |
| Spring Boot DevTools | 자동 재시작 등 개발 편의 기능 |
| SpringDoc OpenAPI | API 문서 생성 및 Swagger에서 API 호출 |
| Spring Security | 인증·비밀번호 암호화·접근 권한 관리 |

프로젝트 루트의 `build.gradle`에서 **dependencies 부분을 캡처하여 공유**합니다. 라이브러리를 추가하는 것과 해당 기능을 직접 구현하는 것은 구분합니다.

## 과제 3. 프로젝트 API 및 데이터 기획

생각한 프로젝트 주제에 필요한 백엔드 기능과 저장할 데이터를 정리합니다. 프론트 페이지별 기능과 연결해서 생각합니다.

| 기획 예시 | 필요한 데이터 |
|---|---|
| 회원가입 | 이메일, 비밀번호, 닉네임 |
| 로그인 | 이메일, 비밀번호 |
| 내 정보 조회 | 회원 ID, 이메일, 닉네임 |
| 게시글 작성 | 제목, 내용, 작성자 |
| 게시글 목록 조회 | 게시글 ID, 제목, 작성일 |

가능하면 `POST /api/posts`, `GET /api/posts`처럼 메서드와 경로도 적습니다. 어렵다면 기능 이름과 데이터 목록만 정리해도 됩니다. **이번 과제에서는 구현하지 않습니다.**

당시 주제 선정이 어려운 팀원에게는 ‘레드빈즈 홈페이지’의 회원·공지사항·스터디 모집을 가상 주제로 제시했습니다. 위 예시들은 당시 기획 연습용이며, 현재 확정된 식당 리뷰 서비스의 API 명세가 아닙니다.

## 개인별 제출 현황

멘토 전달 기준이며, 실제 GitHub 계정은 아직 미정입니다.

| 담당자 | 제출 상태 | 비고 |
|---|---|---|
| 김형빈 (A) | 제출 완료 | 과제 3종 제출 |
| 김예진 (B) | 미제출·문제 해결 대기 | Gradle 이슈 보고, 상세 원인·해결 일정 미확인 |
| 박승민 (C) | 제출 완료 | 과제 3종 제출 |

- [x] 김형빈: 과제 제출
- [ ] 김예진: Gradle 이슈 해결 후 과제 제출
- [x] 박승민: 과제 제출

## 제출물

카톡방에 아래 3종을 인증·공유합니다.

- [ ] Spring Boot 실행 성공 화면
- [ ] `build.gradle`의 dependencies 캡처
- [ ] 기능·API·데이터 목록을 정리한 텍스트 또는 문서

## 완료 기준

- [ ] JDK·Project SDK·Gradle JVM을 21로 설정했습니다.
- [ ] Application 실행 성공 화면을 공유했습니다.
- [ ] 의존성 목록을 확인하고 캡처를 공유했습니다.
- [ ] 기능과 필요한 데이터를 정리해 공유했습니다.

위 체크리스트는 공통 과제 기준입니다. 개인별 제출 여부는 위 제출 현황을 따르며, 제출 완료와 세부 검토 통과는 구분합니다.

## 제외 범위

API·CRUD 구현, 실제 로그인·인가 구현, ERD·운영 DB 설계, AWS RDS 연동은 요구하지 않습니다. API 경로 작성은 선택 사항입니다.

## 질문 및 피드백

막히거나 궁금한 점은 단톡방 또는 멘토 개인톡으로 질문합니다. 오류 메시지와 화면 캡처를 함께 공유하되 비밀번호·토큰 등은 가립니다. Spring Security의 자동 생성 비밀번호가 콘솔에 보이면 캡처에서 제외합니다.

김예진님은 Gradle 이슈를 보고했습니다. 오류 메시지와 실행 환경을 확인한 뒤 원인·해결 방법·재제출 결과를 기록합니다. 아직 특정 원인으로 단정하거나 해결 완료로 표시하지 않습니다.

[Process — 과제 운영 및 기록](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Assignments) · [Sprint 1 과제](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Sprint-1)

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Home)
