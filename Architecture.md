# 서버 아키텍처 및 프로젝트 구성

이 문서는 **후속 설계를 위한 구성안**입니다. 아래 전체 구조 구현은 Sprint 1 필수 과제가 아닙니다. 확정 기술은 Java 21·Spring Boot 4.1.1·개인 로컬 MySQL이며 원본 서비스의 버전을 그대로 복사하지 않습니다.

## 참고 구조

[Peakle 백엔드](https://github.com/Peakle-Shuttle/Peakle-Shuttle-Web-Back/tree/main/src/main/java/com/peakle/shuttle)의 도메인 중심 구성과 공통 설정 분리 방식을 참고합니다. 결제·외부 알림·운영 인프라 등은 현재 프로젝트 범위에 포함하지 않습니다.

```text
com.redbeanz.backend
├── BackendApplication
├── core          # 공통 설정·예외 처리 등
├── global        # 여러 도메인이 공유하는 타입 등
└── 도메인 패키지  # 내부에 controller/service/repository/entity/dto 등
```

학교·식당·리뷰/평점·사용자는 설계 대상 영역입니다. 실제 패키지명, 관계, Entity 구조는 ERD 회의 후 확정합니다.

## 계층별 책임

| 계층·타입 | 책임 |
|---|---|
| Controller | HTTP 요청 입력과 응답 전달 |
| Service | 업무 규칙, 필요한 트랜잭션 범위 |
| Repository | DB 접근 |
| Entity | 저장 데이터와 관계 표현 |
| DTO | 요청·응답 데이터 표현 |

기능 구현 시 기본 흐름은 Controller → Service → Repository이며, 응답은 DTO로 표현하는 방향을 사용합니다. Sprint 1 연결 확인을 위해 불필요한 Entity·도메인 API를 만들지 않습니다.

## 변경 조율과 향후 역할

담당자: A 김형빈 / B 김예진 / C 박승민. GitHub 계정과 구체적인 CRUD 도메인 분담은 별도 확정합니다.

| 영역 | 담당 방향 |
|---|---|
| 빌드·공통 DB 설정·실행 문서 | A, 공통 변경은 멘토와 협의 |
| CRUD | A·B, 실제 도메인 분담은 미정 |
| 인증·인가·인증 사용자 모델 | C, 후속 과제로 진행 |
| 공통 계약·설계·리뷰 | 멘토와 팀원 합의 |

공통 설정 변경은 이슈·PR에 다른 담당자에게 미치는 영향을 적습니다. 회원 Entity, Security 설정, 공통 예외 구조를 각자 중복 구현하지 않고 담당자를 먼저 정합니다.

## 후속 합의 항목

- [ ] 도메인별 패키지·담당자와 공통 코드 위치
- [ ] API 경로·메서드·요청/응답 형식
- [ ] ID 타입·날짜/시간 표현·오류 형식
- [ ] 인증 방식·역할·API별 접근 권한
- [ ] 인증 사용자 정보를 CRUD에서 전달받는 방법
- [ ] 테스트 구성 및 스키마 변경 방식

현재 JWT·세션·소셜 로그인 방식이나 API 계약을 확정하지 않았습니다. 기존 참고 코드의 선택을 자동 채택하지 않습니다.

[ERD·RDS 회의 준비](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/ERD-and-RDS) · [TO-DO](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/TODO)

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Home)
