# 작업 및 코드 리뷰 절차

**이슈 생성 → 멘토 Assign → 브랜치 생성 → 작업 → PR → 리뷰 반영 → 병합 → 이슈 종료**

## 1. 이슈와 선행 조건 확인

멘토가 목적·범위·완료 기준·선행 작업을 작성하고 Assignee를 지정합니다. 담당자는 모호한 요구사항을 이슈에서 확인합니다. 실제 계정·이슈 번호는 배정 후 사용합니다.

- [Issue 템플릿](https://github.com/DKU-RedBeanz/Web-2-Back/blob/main/.github/ISSUE_TEMPLATE/task.md)
- [PR 템플릿](https://github.com/DKU-RedBeanz/Web-2-Back/blob/main/.github/pull_request_template.md)

## 2. 코드 받기와 작업 브랜치 생성

아래는 **멘토가 dev를 생성한 이후**의 절차입니다. dev가 없으면 임의 생성하지 않고 선행 작업을 기다립니다. GitHub 접근 인증은 먼저 준비합니다.

```bash
git clone https://github.com/DKU-RedBeanz/Web-2-Back.git
cd Web-2-Back
git fetch origin
git switch --track origin/dev
```

이미 로컬 dev가 있다면 저장소 폴더에서 다음을 실행합니다. 작업 중인 변경은 먼저 커밋하거나 안전하게 보관합니다.

```bash
git switch dev
git pull --ff-only origin dev
# 3은 예시입니다. 실제 배정된 이슈 번호로 변경합니다.
git switch -c config/3-mysql-connection
```

## 3. 작업·커밋·Push

이슈 범위의 코드와 재현 방법을 작성하고 변경 내용을 확인합니다.

```bash
git status
git diff
# <변경파일>은 실제 파일 경로로 치환합니다.
git add <변경파일>
git diff --cached
git commit -m "config: MySQL 환경변수 설정 추가"
git push -u origin config/3-mysql-connection
```

실제 비밀번호·토큰·개인 설정을 스테이징하지 않습니다.

## 4. PR 제출 및 리뷰 반영

1. base=`dev`, compare=본인 작업 브랜치인지 확인합니다.
2. 기존 템플릿에 관련 이슈·변경 요약·확인 결과·질문을 작성합니다. 미완성이면 Draft를 사용합니다.
3. 멘토를 Reviewer로 지정합니다. 지정할 수 없으면 요청 방법을 멘토와 확인하고 지정 완료로 체크하지 않습니다.
4. 리뷰 의견에 답하고 **같은 브랜치**에 수정 커밋을 Push합니다.
5. 수정 결과를 설명하고 재리뷰를 요청합니다.

`Related to #3`처럼 실제 이슈를 참조합니다. 기본 브랜치가 main인 상태에서 dev 대상 PR의 `Closes`만으로 자동 종료된다고 가정하지 않습니다. 멘토가 병합 후 완료된 이슈를 수동 종료합니다.

## 5. 최신 dev 반영과 충돌 해결

본인 전용 작업 브랜치에서, 작업 트리가 깨끗한지 확인하고 실행합니다.

```bash
git fetch origin
git rebase origin/dev
```

충돌이 발생하면 `git status`로 파일을 확인하고 충돌 부분을 수정합니다. 수정 파일을 `git add <파일>`로 등록한 뒤 `git rebase --continue`를 실행합니다. 취소하려면 `git rebase --abort`를 사용합니다.

아직 Push하지 않았다면 일반 Push를 사용합니다. 이미 Push한 **본인 전용 작업 브랜치**를 rebase했다면 다른 사람의 변경 여부를 확인한 뒤 `git push --force-with-lease`를 사용합니다. main·dev 또는 공동 작업 브랜치에 강제 Push하지 않습니다. 판단이 어려우면 멘토에게 확인합니다.

## 6. 병합과 다음 작업

멘토가 완료 조건·최신 수정·충돌·남은 리뷰 의견을 확인한 뒤 Squash Merge합니다. CI가 도입된 뒤에는 해당 체크 성공도 확인합니다. 일부 범위만 끝났다면 이슈를 닫지 않습니다.

```bash
git switch dev
git pull --ff-only origin dev
git fetch --prune
# 다음 작업은 새 이슈 번호로 새 브랜치를 만듭니다.
git switch -c config/4-next-task
```

병합한 원격 브랜치는 GitHub에서 정리합니다. Squash 병합 때문에 로컬 브랜치 삭제가 거절될 수 있으므로 미반영 작업을 확인하지 않은 채 강제 삭제하지 않습니다.

## 멘토 리뷰 기준

- 이슈 범위와 완료 기준 충족 여부
- 작성자가 코드와 설정의 흐름을 설명할 수 있는지
- 실행·확인 방법의 재현 가능성
- 공통 설정이 다른 팀원에게 미치는 영향
- 실제 비밀값 포함 여부
- 향후 기능 작업에서 입력 검증·예외·권한 처리 확인

Sprint 1에는 CRUD나 인증 기능 구현을 리뷰 완료 조건으로 추가하지 않습니다.

---

[Home — 시작하기](https://github.com/DKU-RedBeanz/Web-2-Back/wiki/Home)
