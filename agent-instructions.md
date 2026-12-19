# 에이전트 지침 섹션

아래 두 섹션 중 저장소의 언어에 맞는 쪽을 각 저장소의 AGENTS.md 또는 CLAUDE.md에 붙여 넣습니다.

## 이슈와 PR 작성 규칙

- 이슈와 PR은 항상 템플릿을 사용한다. 헤딩을 지우거나 이름을 바꾸지 않고, 해당 없으면 "없음"이라고 적는다.
- 계정 기본 템플릿은 `Just-Simple0/.github` 저장소에만 있으므로, 작업 중인 저장소에는 로컬 템플릿이 없을 수 있다. 먼저 저장소 자체의 `.github/pull_request_template.md`와 `.github/ISSUE_TEMPLATE/<폼>.yml`이 있는지 확인하고, 있으면 그것을 쓴다.
- PR: 로컬 템플릿이 없으면 기본값을 가져온다: `gh api -H "Accept: application/vnd.github.raw" repos/Just-Simple0/.github/contents/.github/pull_request_template.md > "$TMPDIR/pr-body.md"`. 로컬 템플릿이 있으면 그 파일을 임시 파일로 복사한다. 모든 섹션을 채우고 `gh pr create --title "..." --body-file <파일>`로 만든다.
- 이슈: 작업(`1-task.yml`), 버그(`2-bug.yml`), 후속(`3-followup.yml`) 중 맞는 폼을 고른다. 로컬 폼이 없으면 같은 방식으로 가져온다: `gh api -H "Accept: application/vnd.github.raw" repos/Just-Simple0/.github/contents/.github/ISSUE_TEMPLATE/2-bug.yml`. 폼의 각 입력 요소의 `attributes.label`을 순서대로 `### <라벨>` 헤딩으로 쓰고(GitHub가 이슈 폼을 렌더링하는 방식), 그 아래에 내용을 적어 `gh issue create --title "..." --body-file <파일>`로 만든다.
- 이슈 제목은 `[작업] `, `[버그] `, `[후속] ` 중 하나로 시작한다.
- PR 제목은 `type(scope): 요약 (#이슈번호)`. type은 feat, fix, docs, test, refactor, perf, ci, chore 중 하나다.
- 위 제목 규칙은 `Just-Simple0` 저장소에만 적용한다. 다른 사람 저장소에 이슈나 PR을 열 때는 그 저장소의 CONTRIBUTING·템플릿·최근 병합된 PR과 이슈의 제목 형식을 따르고, `[작업] ` 같은 접두사나 이 형식을 가져가지 않는다.
- 이슈의 완료 조건을 모두 충족하는 PR만 `Closes #번호`를 쓰고, 일부면 `Refs #번호`와 남은 조건을 적는다.
- "테스트함"이라고만 쓰지 않는다. 실행한 명령, 결과, 확인하지 못한 것을 `확인` 섹션에 적는다.
- 리뷰 봇 지적은 고친 것과 보류한 것을 `리뷰 반영`에 적고, 보류한 것은 후속 이슈로 연다.
- PR 하나에는 한 가지 관심사만 담는다.
- 제출 전에 템플릿의 모든 헤딩이 그대로 있고 비어 있는 곳이 없는지 확인한다(비면 "없음"이라고 적는다).

---

## Writing issues and PRs

- Always use the templates. Never delete or rename headings; write "None" when a section does not apply.
- English repos have the English templates installed in the repo itself, so the repo's own `.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/<form>.yml` apply. For other repos, the account defaults live only in `Just-Simple0/.github`, so a working copy may have no local templates. First check whether the repo has its own templates and use them if so.
- PRs: if there is no local template, fetch the default: `gh api -H "Accept: application/vnd.github.raw" repos/Just-Simple0/.github/contents/.github/pull_request_template.md > "$TMPDIR/pr-body.md"`. If a local template exists, copy it to a temp file. Fill every section and create the PR with `gh pr create --title "..." --body-file <file>`.
- Issues: pick the matching form (task `1-task.yml`, bug `2-bug.yml`, follow-up `3-followup.yml`). If there is no local form, fetch it the same way: `gh api -H "Accept: application/vnd.github.raw" repos/Just-Simple0/.github/contents/.github/ISSUE_TEMPLATE/2-bug.yml`. Write each form element's `attributes.label` in order as a `### <label>` heading (the way GitHub renders issue forms), put the content under it, and create the issue with `gh issue create --title "..." --body-file <file>`.
- Start issue titles with `[Task] `, `[Bug] `, or `[Follow-up] `.
- PR titles use `type(scope): summary (#issue-number)`. type is one of feat, fix, docs, test, refactor, perf, ci, chore.
- These title rules apply only to `Just-Simple0` repositories. When opening an issue or PR in someone else's repository, follow that repository's CONTRIBUTING guide, templates, and the title format of its recently merged PRs and issues; do not carry over prefixes like `[Task] ` or this format.
- Use `Closes #N` only when every completion criterion of the issue is met; otherwise use `Refs #N` and list what remains.
- Never write just "tested". Put the commands run, their results, and what was not verified under `Verification`.
- Record review-bot findings as fixed or deferred under `Review follow-up`, and open a follow-up issue for each deferred one.
- One concern per PR.
- Before submitting, check that every template heading is still present and none is empty (write "None" if so).

Note: English-variant repos use the English headings above. Korean-default repos use the Korean ones.
