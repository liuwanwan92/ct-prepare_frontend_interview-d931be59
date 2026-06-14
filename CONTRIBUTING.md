# 기여 가이드 (CONTRIBUTING)

이 문서는 **이 핸드북의 콘텐츠를 처음 고치는 사람**을 위한 실전 안내서입니다. "어느 파일을 고쳐야 하는지, 왜 미리보기에 안 보이는지, 커밋이 왜 막히는지, 무엇을 어디에 등록해야 하는지"를 **실제 명령과 실제 실패 메시지** 중심으로 정리했습니다.

> 콘텐츠의 **작성 형식**(Q&A 포맷 A / 답변 전략 포맷 B, 불 이모지 🔥 규칙, 답변 길이/`<details>` 가이드)은 [CLAUDE.md](./CLAUDE.md)에 있습니다. 이 문서는 **작업 흐름과 도구**를 다룹니다.

## 목차

- [한눈에 보기](#한눈에-보기)
- [콘텐츠 파이프라인](#콘텐츠-파이프라인)
- [어디를 고치나](#어디를-고치나)
- [미리보기와 가장 흔한 함정](#미리보기와-가장-흔한-함정)
- [새 콘텐츠 추가 체크리스트](#새-콘텐츠-추가-체크리스트)
- [앵커와 슬러그 규칙](#앵커와-슬러그-규칙)
- [커밋 전 자동 검사](#커밋-전-자동-검사)
- [커밋 메시지 규칙](#커밋-메시지-규칙)
- [CI와 배포](#ci와-배포)
- [자주 막히는 문제 해결](#자주-막히는-문제-해결)
- [외부 링크 점검](#외부-링크-점검)
- [이전 문서와 현재 위치](#이전-문서와-현재-위치)
- [명령어 치트시트](#명령어-치트시트)

## 한눈에 보기

**황금 규칙 한 줄**

> **루트의 `.md` 파일만 고친다. `docs/`는 직접 만지지 않는다.**
> (예외 두 개만 손으로 유지합니다: `docs/.vitepress/config.js`, `docs/index.md`)

`docs/` 안의 콘텐츠 파일(`docs/js.md` 등)은 **자동 생성물**입니다. 여기를 고쳐도 커밋할 때 동기화 스크립트가 루트 내용으로 다시 덮어써서 **변경이 사라집니다**.

**기본 작업 루프 3단계**

```bash
# 1) 루트의 .md 파일을 수정한다 (예: js.md, react.md ...)

# 2) docs/로 동기화한다 (미리보기/빌드는 docs/를 보기 때문에 필요)
pnpm run sync:docs

# 3) 로컬에서 확인하고 커밋한다
pnpm run docs:dev        # http://localhost:5173
```

준비물: **Node.js v22 이상**, **pnpm**(버전은 `package.json`의 `packageManager` 필드로 고정). 최초 1회 `pnpm install`.

## 콘텐츠 파이프라인

루트 `.md`가 **유일한 원본(Single Source of Truth)** 이고, 거기서부터 배포까지 한 방향으로 흐릅니다.

```text
루트 *.md (원본, 직접 수정)
   │
   │  scripts/sync-docs.js  (pnpm run sync:docs)
   │   - 9개 콘텐츠 파일을 docs/로 복사
   │   - 이미지 경로 변환:  ./images/ → /images/   (cs_images, examples 동일)
   │   - 이미지 확장자 소문자화:  .PNG → .png  등
   ▼
docs/*.md (생성물, 직접 수정 금지)
   │
   │  VitePress  (pnpm run docs:build = sync:docs 후 build)
   ▼
docs/.vitepress/dist  →  Vercel 자동 배포  (push/PR마다)
```

동기화 대상은 **9개 파일**입니다(`scripts/sync-docs.js`의 `filesToSync`):

`cs.md`, `js.md`, `react.md`, `html_css.md`, `data_structure.md`, `algorithm_data_structure.md`, `architecture.md`, `question_list.md`, `prompt_engineering.md`

`README.md`와 `CLAUDE.md`는 동기화 대상이 아닙니다(사이트에 발행되지 않음). `docs/index.md`는 VitePress 홈 전용 frontmatter가 있어 **동기화에서 제외**되며 손으로 유지합니다.

## 어디를 고치나

| 무엇을 바꾸려면           | 고칠 파일                                      | 비고                                |
| ------------------------- | ---------------------------------------------- | ----------------------------------- |
| 문서 본문(질문/답변)      | 루트의 해당 `.md` (`js.md`, `react.md` …)      | **절대 `docs/`가 아님**             |
| 사이트 홈(랜딩 페이지)    | `docs/index.md`                                | 손으로 유지, 동기화 안 됨           |
| 상단 네비 / 좌측 사이드바 | `docs/.vitepress/config.js` (`nav`, `sidebar`) | 손으로 유지                         |
| 그 외 `docs/*.md`         | (수정하지 않음)                                | `sync-docs.js` 자동 생성물          |
| 동기화/검증 동작          | `scripts/*.js`, `package.json`, `.husky/*`     | 도구 변경 시 `adr/`에 ADR 작성 권장 |

즉 `docs/` 디렉터리에서 **손으로 건드려도 되는 것은 `config.js`와 `index.md` 둘뿐**입니다. 나머지 `docs/*.md`는 전부 생성물입니다.

## 미리보기와 가장 흔한 함정

미리보기 서버 `pnpm run docs:dev`는 **`docs/` 폴더를 봅니다.** 그런데 동기화(`sync:docs`)는 **커밋 시점 또는 수동 실행에만** 돕니다. 그래서 두 가지 함정이 생깁니다.

- **함정 ①: "루트 파일을 고쳤는데 미리보기에 안 보여요."**
  루트만 고치고 `sync:docs`를 돌리지 않으면 `docs/`는 이전 상태 그대로입니다.
  → 루트 수정 후 `pnpm run sync:docs`를 실행하면 dev 서버가 자동으로 새로고침합니다.

- **함정 ②: "`docs/`에서 직접 고쳤더니 커밋 후 변경이 사라졌어요."**
  `docs/`에서 바로 고치면 미리보기에는 보이지만, 커밋 시 pre-commit 훅의 `sync:docs`가 **루트 내용으로 다시 덮어씁니다**. 루트는 안 바뀌었으니 당신의 수정이 통째로 날아갑니다.
  → 항상 **루트 → `sync:docs` → 확인** 순서로 작업하세요.

권장 작업 흐름:

```bash
pnpm run docs:dev          # 터미널 A: 미리보기 서버를 띄워 둔다
# 터미널 B: 루트 .md 수정 → 저장
pnpm run sync:docs         # 터미널 B: 동기화하면 A가 새로고침됨
```

## 새 콘텐츠 추가 체크리스트

기존 파일에 **질문/답변만 추가**하는 경우:

- [ ] 루트의 적절한 `.md`에 본문 작성 (형식은 [CLAUDE.md](./CLAUDE.md) 참고)
- [ ] **파일 내부 목차**에 항목 추가
- [ ] **`README.md` 메인 목차**에도 추가
- [ ] 새 `##` 섹션을 만들었고 사이드바에 노출하려면 → `docs/.vitepress/config.js`의 `sidebar`에 항목 추가(앵커 일치 필수, 아래 [앵커와 슬러그 규칙](#앵커와-슬러그-규칙) 참고)

**새 `.md` 파일 자체를 추가**하는 경우, 아래 **세 곳에 등록**해야 합니다. 하나라도 빠지면 사이트에 안 나오거나 검사에서 막힙니다.

1. `scripts/sync-docs.js` — `filesToSync` 배열에 파일명 추가 (안 하면 `docs/`로 복사되지 않아 사이트에 없음)
2. `package.json` — 마크다운 린트 대상에 포함하려면 `lint:md` / `lint:md:fix` 명령에 파일명 추가
3. `docs/.vitepress/config.js` — `nav`와 `sidebar`에 페이지/섹션 추가

추가로 `README.md` 목차에도 새 문서 링크를 넣어 주세요.

## 앵커와 슬러그 규칙

마크다운 헤딩의 앵커(`#...`)는 **자동 생성**되며 규칙이 있습니다. `docs/.vitepress/config.js`의 `markdown.anchor.slugify`와 사이드바 검증 스크립트(`scripts/validate-sidebar.js`)가 **동일한 규칙**을 씁니다:

1. 이모지 제거 — `🔥`, `⚡`, `✨`, `📌` 및 유니코드 이모지 영역(U+1F300–U+1F9FF)
2. 공백을 하이픈(`-`)으로
3. 한글·영문·숫자·하이픈만 남기고 나머지 문자 제거
4. **소문자**로 변환

예시:

| 헤딩                      | 앵커                 |
| ------------------------- | -------------------- |
| `## 타입과 인터페이스 🔥` | `#타입과-인터페이스` |
| `## React 기초`           | `#react-기초`        |
| `## CORS`                 | `#cors`              |

자주 하는 실수:

- 앵커에 이모지를 그대로 넣음 → `(#react-기초-🔥)` ✗ / `(#react-기초)` ✓
- 대문자 사용 → `(#React-기초)` ✗ / `(#react-기초)` ✓

내부 앵커 링크는 `pnpm run lint:links`로, 사이드바 앵커는 `pnpm run lint:sidebar`로 검증할 수 있습니다.

## 커밋 전 자동 검사

커밋하면 **pre-commit 훅**(`.husky/pre-commit`)이 아래 순서로 자동 실행됩니다. 중간에 실패하면 커밋이 **차단**됩니다.

```bash
pnpm run format      # 1) prettier 자동 포맷 (루트 *.md)
pnpm run check       # 2) format:check + lint:md + lint:links + lint:sidebar
pnpm run sync:docs   # 3) 루트 → docs/ 동기화
git add *.md docs/*.md   # 4) 포맷·동기화로 바뀐 결과를 스테이징
```

여기서 헷갈리는 핵심은 **도구마다 검사 대상 파일이 다르다**는 점입니다. "왜 실패했지 / 어느 레이어를 고쳐야 하지"는 대개 이 표로 풀립니다.

| 도구                                              | 검사/처리 대상 파일                                                                      | `check` | pre-commit |       CI       |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------- | :-----: | :--------: | :------------: |
| `format` / `format:check` (prettier)              | 루트 `*.md` 전체 (`.prettierignore`로 `docs/`·`*.html` 제외) — README·CLAUDE 포함        |    ✓    |     ✓      |       ✓        |
| `lint:md` (markdownlint)                          | **6개만**: `js`, `react`, `cs`, `html_css`, `data_structure`, `algorithm_data_structure` |    ✓    |     ✓      |       ✓        |
| `lint:links` (markdown-link-check)                | 루트 `*.md` 중 **README 제외** (CLAUDE 포함) — **내부 앵커/상대경로만** 검사             |    ✓    |     ✓      |       ✓        |
| `lint:sidebar` (`validate-sidebar.js`)            | `config.js`의 사이드바 앵커 ↔ 각 `.md`의 `##` 헤딩                                       |    ✓    |     ✓      |       ✓        |
| `sync:docs` (`sync-docs.js`)                      | **9개** 콘텐츠 파일 → `docs/`                                                            |    –    |     ✓      | (`docs:build`) |
| `lint:external-links` (`check-external-links.js`) | 루트 `*.md` 중 README·CLAUDE 제외 — 외부 URL (soft-fail)                                 |    ✗    |     ✗      |    ✗ (수동)    |
| `docs:build` (VitePress)                          | `sync:docs` 후 사이트 빌드                                                               |    –    |     –      |       ✓        |

주의할 점:

- `lint:links`는 **외부 URL(`http(s)://`)을 검사하지 않습니다.** `.markdown-link-check.json`이 `^https?://`를 무시하도록 설정되어 있어 **내부 앵커와 상대경로만** 봅니다. 외부 링크 점검은 별도(아래 [외부 링크 점검](#외부-링크-점검)).
- `lint:links`는 **README를 검사하지 않습니다.** README의 깨진 링크는 자동으로 잡히지 않으니 수동 확인이 필요합니다.
- `lint:md`(markdownlint)는 **6개 파일만** 봅니다. `architecture.md`, `question_list.md`, `prompt_engineering.md`는 markdownlint 대상은 아니지만 prettier·`lint:links`·`sync:docs`는 적용됩니다.
- 4단계의 `git add *.md docs/*.md`는 **`docs/.vitepress/config.js`를 스테이징하지 않습니다.** 사이드바(`config.js`)를 고쳤다면 직접 `git add` 하세요.

## 커밋 메시지 규칙

commit-msg 훅(`.husky/commit-msg`)이 **commitlint**(`commitlint.config.js`)로 형식을 강제합니다. 형식이 틀리면 커밋이 차단됩니다.

```text
[타입] 변경 요약
```

허용 타입은 **`docs`, `fix`, `feat`, `chore`** 입니다.

| 타입      | 용도                    | 예시                                           |
| --------- | ----------------------- | ---------------------------------------------- |
| `[docs]`  | 콘텐츠 추가/수정        | `[docs] HTTP, HTTPS에 관한 내용 추가`          |
| `[fix]`   | 오류/빌드 문제 수정     | `[fix] 이미지 확장자를 소문자로 자동 변환`     |
| `[feat]`  | 새 기능/도구 도입       | `[feat] Initialize the vitepress`              |
| `[chore]` | 설정/스크립트/환경 변경 | `[chore] 커밋 시 docs/ 동기화 husky hook 추가` |

## CI와 배포

push/PR이 `main`을 향하면 **GitHub Actions CI**(`.github/workflows/ci.yml`)가 돕니다. 노드 버전은 `.nvmrc`를 따르고 의존성은 `--frozen-lockfile`로 설치한 뒤, 다음 순서로 검사합니다.

```text
format:check  →  lint:md  →  lint:links  →  lint:sidebar  →  docs:build
```

- **로컬 pre-commit를 통과해도 CI는 `docs:build`까지 봅니다.** 빌드가 깨지면(예: 이미지 경로/대소문자 문제) CI에서 잡힙니다.
- **Vercel**: push/PR마다 `docs:build`를 실행해 배포하며, 빌드 실패 시 배포가 차단됩니다. PR에는 **Preview 배포**가 자동 생성되어 병합 전에 결과를 확인할 수 있습니다.
- 배포 사이트: https://prepare-frontend-interview.vercel.app/

## 자주 막히는 문제 해결

| 증상 / 메시지                                                    | 원인                                                                  | 해결                                                                |
| ---------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `docs/`를 고쳤는데 커밋 후 변경이 사라짐                         | pre-commit의 `sync:docs`가 루트 내용으로 `docs/`를 덮어씀             | 루트 `.md`를 고치고 `pnpm run sync:docs` 실행                       |
| 루트를 고쳤는데 `docs:dev`에 안 보임                             | dev 서버는 `docs/`를 보는데 아직 동기화 안 됨                         | `pnpm run sync:docs` 실행 (서버가 새로고침됨)                       |
| `ERROR: 앵커 "#..."가 ___.md에 존재하지 않습니다` (lint:sidebar) | `config.js` 사이드바 링크와 실제 `##` 헤딩 불일치(이모지/대소문자 등) | [슬러그 규칙](#앵커와-슬러그-규칙)대로 앵커 또는 헤딩 수정          |
| `ERROR: ___.md 파일을 찾을 수 없습니다` (lint:sidebar)           | 사이드바가 가리키는 `.md` 파일이 없음                                 | 파일명/경로 확인, 새 파일이면 등록 3곳 점검                         |
| lint:links에서 링크가 깨졌다고 함                                | **내부 앵커/상대경로만** 검사함(외부 URL은 무시)                      | 앵커는 소문자·이모지 제외 확인. README는 검사 대상 아님 → 수동 확인 |
| `format:check` 실패                                              | prettier 포맷이 안 맞음                                               | `pnpm run format` 실행 (`docs/`는 포맷 제외)                        |
| `lint:md` 실패                                                   | markdownlint 위반(6개 파일 대상)                                      | `pnpm run lint:md:fix`로 자동 수정 가능한 항목 처리 후 나머지 수동  |
| 로컬은 멀쩡한데 **Vercel에서만 이미지 404**                      | 리눅스는 파일명 대소문자를 구분함                                     | 실제 이미지 파일명과 참조가 일치하는지 확인(아래 설명)              |
| 이미지가 `docs/`에서 안 보임                                     | 루트에서 절대경로를 직접 씀                                           | 루트에선 `./images/`로 쓰면 `sync-docs.js`가 `/images/`로 변환함    |
| `<details>` 접기가 깨지거나 펼쳐지지 않음                        | 태그 앞뒤로 빈 줄이 없음                                              | `<details>`/`</details>` 앞뒤에 빈 줄을 넣음                        |
| 커밋 메시지가 거부됨 (commitlint)                                | `[타입] 설명` 형식이 아님 / 허용되지 않은 타입                        | `[docs] ...`처럼 작성, 타입은 docs/fix/feat/chore 중 하나           |

> 이미지 대소문자 보충: `sync-docs.js`는 **참조 안의 확장자**(`.PNG` → `.png`)는 소문자로 바꿔 주지만, **실제 파일명**까지 바꾸지는 않습니다. 디스크의 파일명이 참조와 다르면 대소문자를 구분하는 리눅스(Vercel) 빌드에서 깨집니다.

## 외부 링크 점검

`lint:links`는 외부 URL을 검사하지 않으므로, 외부 링크(블로그·MDN·GitHub 등)의 생존 여부는 별도 스크립트로 확인합니다.

```bash
pnpm run lint:external-links
```

- **soft-fail**: 항상 종료 코드 0이라 빌드를 차단하지 않고 리포트만 출력합니다.
- **수동 실행 전용**: 네트워크 요청이 필요하고 실행 시간이 가변적이라 pre-commit/CI에는 포함하지 않습니다.
- rate-limit·인증이 필요한 일부 CDN은 검사에서 제외됩니다.

배경과 설계 결정은 [ADR-004](./adr/004-external-link-checker.md)를 참고하세요.

## 이전 문서와 현재 위치

기여 관련 설명이 흩어져 있었기 때문에, 무엇을 어디서 봐야 하는지 정리합니다.

| 찾는 내용                                                   | 위치                                                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 콘텐츠 수정 절차·미리보기·검사·트러블슈팅                   | **이 문서(`CONTRIBUTING.md`)** ← `README`의 옛 "contribute" 섹션을 통합·정정                           |
| 콘텐츠 작성 형식(포맷 A/B, 🔥, `<details>`), 파일 평가 기준 | [CLAUDE.md](./CLAUDE.md)                                                                               |
| 이슈/PR 작성 체크리스트                                     | `.github/ISSUE_TEMPLATE/`, [PR 템플릿](./.github/PULL_REQUEST_TEMPLATE.md) (이 문서 체크리스트와 정합) |
| 도구/아키텍처 결정 배경(왜 VitePress·왜 soft-fail 등)       | `adr/` 디렉터리                                                                                        |

`README.md`의 "contribute" 섹션은 이제 **요약 + 이 문서로의 링크**만 둡니다. 상세 절차는 이 문서가 단일 출처입니다.

## 명령어 치트시트

```bash
# 설치
pnpm install

# 미리보기 / 빌드
pnpm run docs:dev        # 로컬 개발 서버 (http://localhost:5173)
pnpm run sync:docs       # 루트 *.md → docs/ 동기화 (미리보기 전에 필요)
pnpm run docs:build      # sync:docs + VitePress 빌드 (CI/Vercel과 동일)
pnpm run docs:preview    # 빌드 결과물 미리보기

# 포맷 / 린트 (pre-commit·CI와 동일)
pnpm run format          # prettier 자동 포맷 (루트 *.md)
pnpm run format:check    # 포맷 검사만
pnpm run lint:md         # markdownlint (6개 파일)
pnpm run lint:md:fix     # markdownlint 자동 수정
pnpm run lint:links      # 내부 앵커/상대경로 검사 (외부 URL 제외, README 제외)
pnpm run lint:sidebar    # 사이드바 앵커 ↔ 헤딩 검증
pnpm run check           # format:check + lint:md + lint:links + lint:sidebar

# 선택 (수동)
pnpm run lint:external-links   # 외부 URL 생존 확인 (soft-fail)
```
