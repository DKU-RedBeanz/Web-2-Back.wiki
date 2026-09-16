# Sprint 1 — 기본 프로젝트 및 로컬 MySQL 연결

## Assignments

### 김형빈 (A)

- [ ] Task 1: Spring 기본 프로젝트 및 공통 의존성 구성
- [ ] Task 2: MySQL 환경변수 연결 설정 및 연결 확인 방법·실행 안내 작성

### 김예진 (B)

- [ ] Task 3: 공통 코드로 개인 로컬 MySQL 연결 확인 및 결과 공유
- [ ] Task 5: 내용 미정

### 박승민 (C)

- [ ] Task 4: 공통 코드로 개인 로컬 MySQL 연결 확인 및 결과 공유

---

## 목표

**세 사람 모두 동일한 코드로 각자의 개인 로컬 MySQL에 연결합니다.** 로컬 개발·테스트 모두 개인 로컬 MySQL을 사용하며, 이번 주는 연결 확인까지만 진행합니다.

## 기간·제출 기한

- 진행 상태: 진행 예정
- 시작일: 미정
- 제출 기한: **2026-09-23(수)**
- [Sprint 1 마일스톤](https://github.com/DKU-RedBeanz/Web-2-Back/milestone/1)
- 담당자: A 김형빈 / B 김예진 / C 박승민
- GitHub 계정·연결 이슈: 미정

김예진님의 Sprint 0 제출은 Gradle 이슈로 대기 중입니다. 오류 원인과 해결 여부를 먼저 확인하며, 다른 두 분의 Sprint 0 제출 완료를 Sprint 1 연결 성공으로 간주하지 않습니다.

## 선행 조건

- 멘토가 개발 통합용 dev를 생성하고 이슈·담당자를 배정합니다.
- 개인 로컬 MySQL과 빈 프로젝트 DB를 준비합니다. DB 생성은 도메인 테이블 설계·생성과 구분합니다.
- B·C는 공통 코드 실행 전에 A의 PR 병합을 기다립니다.

## 담당자별 작업

| 담당 | 수행 내용 |
|---|---|
| 김형빈 (A) | Spring 기본 프로젝트, MySQL 드라이버, 환경변수 기반 연결 설정, 설정·연결 확인 방법 문서화 후 PR 제출 |
| 김예진 (B)·박승민 (C) | 개인 MySQL 준비 → A 코드 병합 후 dev Pull → 본인 환경변수 등록 → 연결 재현 |
| 멘토 | 이슈 배정, PR 리뷰·병합, 세 사람의 연결 결과 확인 |

A는 `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`를 읽는 공통 설정을 구현합니다. 자동 테이블 생성은 `spring.jpa.hibernate.ddl-auto=none`으로 끕니다. B·C는 동일한 코드에 개인 환경변수만 적용합니다.

## 제출물

- A: PR 링크, 환경 설정 안내, 애플리케이션을 통한 연결 확인 방법과 결과.
- B·C: 배정된 이슈에 연결 확인 결과와 질문. 코드 변경이 없으면 제출을 위한 빈 PR은 만들지 않습니다.
- 제출 시 사용한 커밋, 실행·검증 절차, `SELECT 1` 결과를 기록합니다. 계정·비밀번호·실제 접속 정보가 보이는 캡처는 제출하지 않습니다.

## 완료 기준

- [ ] A의 공통 코드와 설정 안내가 리뷰 후 병합되었습니다.
- [ ] A가 개인 로컬 MySQL에서 연결을 확인했습니다.
- [ ] B가 같은 코드로 개인 로컬 MySQL에서 연결을 확인했습니다.
- [ ] C가 같은 코드로 개인 로컬 MySQL에서 연결을 확인했습니다.
- [ ] 세 사람 모두 애플리케이션의 DB 연결을 통해 `SELECT 1` 실행에 성공했습니다.
- [ ] 다른 사람이 재현 가능한 방법과 비밀값 없는 결과를 제출했습니다.

서버 기동 로그만 확인하거나 DB 클라이언트에서만 쿼리를 실행한 것으로 애플리케이션 연결 검증을 대체하지 않습니다. 검증 코드·명령은 A의 PR에서 함께 제공합니다.

## 제외 범위

ERD 설계, Entity, 도메인 테이블 생성, CRUD, 인증 구현, AWS RDS 연동.

## 참고 링크

- [로컬 개발 환경 및 MySQL 연결](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Local-Development)
- [작업 및 코드 리뷰 절차](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Work-and-Review)
- [다음 주 ERD·RDS 논의 항목](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/ERD-and-RDS)

## 피드백

제출 후 멘토가 공통 질문·주의점을 기록합니다. 현재 피드백은 미등록입니다.

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Home)
