# dotgithub-templates

개인 계정 `Just-Simple0`의 `.github` 저장소에 넣을 기본 이슈·PR 템플릿입니다. AI 코딩 에이전트와 사람이 같은 구조로 이슈와 PR을 쓰게 하고, 나중에 CI 게이트가 헤딩을 파싱할 수 있도록 헤딩을 고정했습니다. 기본 언어는 한국어입니다.

## 구성

- `.github/ISSUE_TEMPLATE/`: `config.yml`, `1-task.yml`, `2-bug.yml`, `3-followup.yml` (빈 이슈 비활성화, `contact_links` 없음)
- `.github/pull_request_template.md`
- `agent-instructions.md`: 각 저장소의 AGENTS.md나 CLAUDE.md에 붙여 넣을 한국어·영어 지침
- `variants/en/.github/`: 영어판 (헤딩과 폼 id 구조는 같음)

## 설치

1. 공개 저장소 `Just-Simple0/.github`를 만듭니다.
2. 이 폴더의 `.github/`를 그 저장소 루트에 복사합니다.
3. 자체 템플릿이 없는 저장소에는 공개·비공개 여부와 관계없이 기본값이 적용됩니다(GitHub 문서: "regardless of the destination repository's visibility"). 설치 후 새 이슈 화면을 한 번 열어 확인하세요.
4. `agent-instructions.md`를 각 저장소의 에이전트 지침 파일에 붙여 넣습니다.

## 저장소별 재정의

저장소에 같은 경로의 템플릿 파일이 있으면 그것이 기본값보다 우선합니다. 영어 공개 저장소는 `variants/en/.github/`를 그 저장소의 `.github/`로 복사해 쓰세요. 저장소에 `ISSUE_TEMPLATE` 폴더나 `pull_request_template.md`가 하나라도 있으면 해당 종류는 기본값 대신 저장소 것이 쓰입니다.

## 헤딩 계약

아래 헤딩은 고정입니다. 이름, 순서, 개수를 바꾸지 않습니다. 이슈 본문은 GitHub가 이슈 폼을 렌더링할 때처럼 `### <라벨>` 헤딩으로 나옵니다. 필수는 폼에서 입력이 강제되는 항목입니다.

### 이슈: 1-task (제목 접두 `[작업] `)

| id | 헤딩(KO) | 헤딩(EN) | 필수 |
|---|---|---|---|
| goal | 목표 | Goal | 예 |
| background | 배경·결정 | Background and decisions | 아니오 |
| done | 완료 조건 | Completion criteria | 예 |
| out-of-scope | 범위 밖 | Out of scope | 아니오 |
| related | 관련 이슈·PR | Related issues and PRs | 아니오 |

### 이슈: 2-bug (제목 접두 `[버그] `)

| id | 헤딩(KO) | 헤딩(EN) | 필수 |
|---|---|---|---|
| symptom | 증상 | Symptom | 예 |
| repro | 재현 단계 | Steps to reproduce | 예 |
| expected | 기대 결과 | Expected result | 예 |
| actual | 실제 결과 | Actual result | 예 |
| environment | 환경·버전 | Environment and version | 예 |
| logs | 로그 | Logs | 아니오 |

### 이슈: 3-followup (제목 접두 `[후속] `)

| id | 헤딩(KO) | 헤딩(EN) | 필수 |
|---|---|---|---|
| source | 출처 PR·리뷰 | Source PR or review | 예 |
| finding | 지적 내용 | Finding | 예 |
| deferred-reason | 미룬 이유 | Why it was deferred | 아니오 |
| done | 완료 조건 | Completion criteria | 예 |

### PR: pull_request_template.md (`## ` 헤딩, 이 순서)

| 순서 | 헤딩(KO) | 헤딩(EN) |
|---|---|---|
| 1 | 요약 | Summary |
| 2 | 관련 이슈 | Related issues |
| 3 | 변경 내용 | Changes |
| 4 | 확인 | Verification |
| 5 | 리뷰 반영 | Review follow-up |
| 6 | 위험과 남은 일 | Risks and remaining work |

`확인` 아래 불릿: `실행한 명령:`, `결과:`, `확인하지 못한 것:` (EN: `Commands run:`, `Results:`, `Not verified:`).

### 제목 규칙

- PR: `type(scope): 요약 (#이슈번호)`, type은 feat, fix, docs, test, refactor, perf, ci, chore.
- 이슈 접두: `[작업] `, `[버그] `, `[후속] ` (EN: `[Task] `, `[Bug] `, `[Follow-up] `).
- 완료 조건을 모두 충족할 때만 `Closes #N`, 아니면 `Refs #N`.
- 이 제목 규칙은 `Just-Simple0` 저장소에만 적용합니다. 다른 사람 저장소에서는 그 저장소의 CONTRIBUTING·템플릿·최근 병합된 PR과 이슈의 제목 형식을 따르고, `[작업] ` 같은 접두사나 이 형식을 가져가지 않습니다.
