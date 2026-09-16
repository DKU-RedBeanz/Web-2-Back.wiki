# 로컬 개발 환경 및 MySQL 연결

현재는 초기 프로젝트 구성 전 안내입니다. **로컬 개발·테스트 DB는 각자의 개인 로컬 MySQL**입니다. 팀 공유 AWS RDS는 다음 주 논의 대상입니다.

공통 코드와 MySQL 연결 설정·검증 방법은 [#3](https://github.com/DKU-RedBeanz/Web-2-Back/issues/3)에서 구현합니다. 병합 후 팀원용 실행 안내·연결 지원과 세 사람의 결과 확인은 [#4](https://github.com/DKU-RedBeanz/Web-2-Back/issues/4)에서 진행합니다.

## 기준 설정

| 항목 | 기준 |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.1 |
| 빌드 | Gradle · Groovy DSL, 세부 버전은 초기 프로젝트에서 확정 |
| 패키지 | `com.redbeanz.backend` |
| Group / Artifact | `com.redbeanz` / `redbeanz-backend` |
| 패키징 / 설정 | Jar / YAML |
| MySQL | 개인 로컬 서버, 세부 버전은 멘토·A가 확정 |

## 1. 개인 MySQL 준비

1. 팀에서 버전을 확정하면 해당 버전의 MySQL 서버를 설치하고 실행합니다. Workbench 등의 클라이언트만 설치한 상태와 구분합니다.
2. 로컬 서버의 호스트·포트와 접속 가능한 계정을 확인합니다.
3. DB 관리 도구에서 빈 프로젝트 DB를 준비합니다. 아래 명령은 로컬 MySQL에 접속한 후 실행하는 예시입니다.

```sql
CREATE DATABASE IF NOT EXISTS redbeanz CHARACTER SET utf8mb4;
```

이번 단계에서는 도메인 테이블을 만들지 않습니다. 본인 프로젝트 DB에 접근 가능한 개인 로컬 계정을 사용합니다.

## 2. 개인 `.env` 준비 — IDE 공통

#3에서 제공할 `.env.example`을 프로젝트 루트의 `.env`로 복사하고 개인 로컬 MySQL 값을 입력합니다. IntelliJ·VS Code·Eclipse 등에서 별도 환경변수 플러그인 없이 같은 파일을 사용합니다.

```properties
DB_URL=jdbc:mysql://localhost:3306/redbeanz
DB_USERNAME=your_local_username
DB_PASSWORD=your_local_password
```

이 파일은 OS 환경변수를 등록하는 스크립트가 아니라 Spring Boot가 Java properties 형식으로 읽는 설정 파일입니다. `export`나 값을 감싸는 따옴표를 사용하지 않습니다. 값에 역슬래시가 있다면 properties 규칙에 따라 이스케이프합니다. 기존 OS·IDE 환경변수에 같은 이름이 있으면 파일보다 우선하므로 중복 설정도 확인합니다.

실행·테스트의 작업 디렉터리는 프로젝트 루트로 맞춥니다. 터미널에서는 루트로 이동한 뒤 실행합니다. 각 IDE의 프로젝트 JDK와 Gradle JVM은 21로 설정합니다.

`.env.example`에는 예시만 넣어 커밋하고, `.gitignore`에는 `/.env`를 추가해 개인 `.env`를 제외합니다. 실제 접속 정보가 들어간 파일은 공유하지 않습니다. 이미 Git이 추적 중인 파일은 ignore만으로 제외되지 않습니다.

## 3. 공통 연결 설정

MySQL 드라이버와 JPA 의존성은 초기 프로젝트에서 구성합니다. 아래는 커밋 가능한 환경변수 참조 예시입니다.

```yaml
spring:
  config:
    import: "optional:file:./.env[.properties]"
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: none
```

Spring Boot가 `.env`를 properties 형식으로 읽어 위 참조에 값을 공급합니다. `optional:`은 파일이 없어도 가져오기 단계에서 중단하지 않는다는 의미이며, 필수 DB 값은 `.env` 또는 환경변수로 제공해야 합니다. 나머지 작업자는 공통 YAML에 개인 값을 직접 적어 커밋하지 않습니다. 현재 이 YAML은 안내용이며 실제 파일과 실행 방식은 초기 PR에서 확인합니다.

## 4. 실행·연결 확인

초기 PR 병합 후 같은 dev 코드를 받아 서버를 실행합니다. 실제 프로젝트에 맞는 실행 명령과 애플리케이션의 DataSource를 통해 `SELECT 1`을 실행하는 검증 방법을 제공합니다. **현재 실행 명령과 검증 코드는 확정 전**입니다.

성공한 쿼리 결과와 사용한 커밋·검증 절차를 기록합니다. 서버가 켜졌다는 로그 또는 별도 SQL 클라이언트 결과만으로 애플리케이션 연결 성공을 판단하지 않습니다.

## 연결 오류 확인

| 증상 | 확인 지점 |
|---|---|
| Connection refused / 연결 실패 | 로컬 MySQL 실행 여부, localhost·포트 일치 여부 |
| Access denied | 계정·비밀번호, 해당 계정의 DB 접근 권한 |
| Unknown database | URL의 DB 이름과 실제 빈 DB 생성 여부 |
| 설정값 placeholder 오류 | `.env` 이름·위치, 작업 디렉터리, import 설정, 변수 이름 오타·누락 |
| 수정한 값이 적용되지 않음 | 기존 OS·IDE 환경변수 중복, 애플리케이션 재실행 여부 |
| JDBC 드라이버 오류 | MySQL 드라이버 의존성 추가·Gradle 동기화 여부 |

오류를 공유할 때 접속 정보·비밀값은 제거하고 재현 절차와 오류 종류만 남깁니다.

[Sprint 1 제출 기준](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Sprint-1)

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Home)
