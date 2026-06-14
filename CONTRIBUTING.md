# 콘텐츠 기여 가이드

> **이 문서를 읽어야 하는 사람**: 이 레포지토리의 면접 학습 콘텐츠를 수정·추가하려는 모든 기여자.
>
> **목표**: "어느 파일을 고치고 → 어떤 검사가 언제 실행되며 → 실패하면 어디를 고쳐야 하는지"를 한 번에 이해하는 것.

## TL;DR — 3줄 요약

1. **루트의 `.md` 파일만 수정**하세요. `docs/` 디렉토리는 자동 생성되므로 직접 수정하면 덮어써집니다.
2. **커밋하면** pre-commit hook이 포맷팅 → 린트 → 링크·사이드바 검증 → `docs/` 동기화를 자동 실행합니다. 하나라도 실패하면 커밋이 차단됩니다.
3. **새 섹션을 추가하면** 해당 파일의 내부 목차, README.md 목차, `docs/.vitepress/config.js` 사이드바 — 세 곳을 모두 업데이트해야 합니다.

---

## 1. 콘텐츠 원본 파일 (Single Source of Truth)

모든 콘텐츠의 원본은 **루트 디렉토리의 `.md` 파일**입니다. `docs/` 아래에 보이는 페이지는 이 파일들에서 자동 생성됩니다.

| 루트 파일 (원본 — 이걸 수정) | VitePress 페이지 (자동 생성 — 수정 금지) | 내용 |
|------------------------------|------------------------------------------|------|
| `js.md` | `docs/js.md` | JavaScript 기초 |
| `react.md` | `docs/react.md` | React 개념 |
| `cs.md` | `docs/cs.md` | Computer Science |
| `html_css.md` | `docs/html_css.md` | HTML/CSS 기초 |
| `data_structure.md` | `docs/data_structure.md` | 자료구조 |
| `algorithm_data_structure.md` | `docs/algorithm_data_structure.md` | 알고리즘 패턴 |
| `architecture.md` | `docs/architecture.md` | 아키텍처 답변 전략 |
| `question_list.md` | `docs/question_list.md` | 기업별 면접 질문 |
| `prompt_engineering.md` | `docs/prompt_engineering.md` | 프롬프트 엔지니어링 |
| `README.md` | — (VitePress에 복사되지 않음) | 메인 목차 + 프로젝트 소개 |
| `CONTRIBUTING.md` | — (VitePress에 복사되지 않음) | 이 문서 |

### `docs/` 디렉토리를 직접 수정하면 생기는 일

```
docs/js.md를 직접 수정
  → git commit
  → pre-commit hook 실행
  → sync:docs가 루트 js.md를 읽어서 docs/js.md를 덮어씀
  → 직접 수정한 내용이 사라짐
```

`docs/index.md`만 예외입니다. VitePress 홈페이지 전용 프론트매터가 있어 `sync-docs.js`가 건너뜁니다.

---

## 2. 자동 동기화: `sync-docs.js`

**스크립트 위치**: `scripts/sync-docs.js`
**실행 명령**: `pnpm run sync:docs`
**언제 실행되나**: pre-commit hook, `pnpm run docs:build` 내부에서 자동 호출

### 변환 규칙

루트 `.md` 파일을 `docs/`로 복사하면서 아래 두 가지를 자동 변환합니다:

| 변환 | 변환 전 (루트에서 작성) | 변환 후 (`docs/`에 저장) |
|------|------------------------|-------------------------|
| 이미지 경로 (마크다운) | `![설명](./images/closure.png)` | `![설명](/images/closure.png)` |
| 이미지 경로 (HTML) | `<img src="./cs_images/http.png">` | `<img src="/cs_images/http.png">` |
| 예제 코드 경로 | `./examples/useReducer.tsx` | `/examples/useReducer.tsx` |
| 확장자 대문자 | `.PNG`, `.JPG`, `.JPEG` | `.png`, `.jpg`, `.jpeg` (소문자) |

**주의**: 확장자 대소문자는 스크립트가 소문자로 변환하지만, 디스크의 실제 파일명과 일치해야 합니다. 새 이미지는 소문자 확장자로 저장하는 것을 권장합니다.

---

## 3. 콘텐츠 수정 후 반드시 업데이트할 곳

### 기존 콘텐츠를 수정할 때

```
① 루트 .md 파일       → 내용 수정
② 해당 파일 내부 목차  → (질문 추가/삭제 시) 목차도 같이 수정
③ pnpm run check      → 검증 통과 확인
```

### 새 섹션(`## 헤딩`)을 추가할 때

```
① 루트 .md 파일                        → 새 ## 섹션 작성 + 내부 목차에 추가
② 루트 .md 파일 상단                   → 📌 관련 주제 링크에 추가
③ README.md                            → 해당 주제 목차에 `- \`섹션명 🔥\`` 추가
④ docs/.vitepress/config.js            → sidebar 배열에 항목 추가
⑤ pnpm run docs:dev                    → 사이드바에 나타나는지 확인
⑥ pnpm run check                       → 링크 + 사이드바 검증 통과 확인
```

### 새 파일을 추가할 때

`sync-docs.js`의 `filesToSync` 배열에 새 파일명을 추가해야 합니다. 그렇지 않으면 `docs/`에 복사되지 않습니다.

```javascript
// scripts/sync-docs.js
const filesToSync = [
  'cs.md',
  'js.md',
  'react.md',
  // ... 기존 파일들
  '새파일.md',  // ← 추가
]
```

그리고 `docs/.vitepress/config.js`의 sidebar에도 새 라우트를 추가해야 합니다.

---

## 4. 커밋 시 자동 실행되는 검사 (pre-commit hook)

**Hook 위치**: `.husky/pre-commit`

### 실행 순서

```
┌─────────────────────────────────────────────────────────────┐
│  pnpm run format                                            │
│  └─ prettier --write '*.md'  (자동 포맷팅 수정)             │
├─────────────────────────────────────────────────────────────┤
│  pnpm run check                                             │
│  ├─ pnpm run format:check   (prettier 포맷 검사)            │
│  ├─ pnpm run lint:md        (markdownlint — 6개 콘텐츠 파일) │
│  ├─ pnpm run lint:links     (내부 앵커 링크 검증)           │
│  └─ pnpm run lint:sidebar   (사이드바 ↔ 헤딩 동기화 검증)   │
├─────────────────────────────────────────────────────────────┤
│  pnpm run sync:docs                                         │
│  └─ node scripts/sync-docs.js  (루트 → docs/ 동기화)        │
├─────────────────────────────────────────────────────────────┤
│  git add *.md docs/*.md                                     │
└─────────────────────────────────────────────────────────────┘
```

**하나라도 실패하면 커밋이 차단됩니다.** `check` 단계의 네 검사는 순차 실행되며, 앞 단계가 실패하면 뒤 단계는 실행되지 않습니다.

### 각 검사의 상세

#### `format:check` — Prettier 포맷 검사

- **대상**: 루트의 모든 `.md` 파일
- **설정**: `.prettierrc` (`proseWrap: "preserve"`, `tabWidth: 2`, `semi: false`, `singleQuote: true`)
- **실패 시**: `pnpm run format`으로 자동 수정 가능
- **주의**: `.prettierignore`에서 `docs/`를 제외하므로 `docs/*.md`는 검사하지 않음

#### `lint:md` — Markdownlint

- **대상**: 6개 파일만 (`js.md`, `react.md`, `cs.md`, `html_css.md`, `data_structure.md`, `algorithm_data_structure.md`)
- **미포함**: `architecture.md`, `question_list.md`, `prompt_engineering.md`는 lint 대상이 아님
- **설정**: `.markdownlint.json` (MD001, MD013, MD024, MD033 등 14개 규칙 비활성화)
- **자동 수정**: `pnpm run lint:md:fix`
- **실패 메시지 예시**: `react.md:145 MD032 Lists should be surrounded by blank lines`

#### `lint:links` — 내부 앵커 링크 검증

- **도구**: `markdown-link-check` (설정: `.markdown-link-check.json`)
- **대상**: 루트의 모든 `.md` (README.md 제외)
- **검증 대상**: `[텍스트](#앵커)` 형태의 내부 링크만 (외부 URL은 `ignorePatterns`로 제외)
- **실패 메시지 예시**: `FILE: react.md → Status: 404 → Link: #존재하지않는섹션`
- **Windows 주의**: Unix `find` 명령을 사용하므로 Windows에서는 Git Bash 또는 WSL 필요

#### `lint:sidebar` — 사이드바 ↔ 헤딩 동기화 검증

- **스크립트**: `scripts/validate-sidebar.js`
- **검증 방식**: `docs/.vitepress/config.js`의 sidebar에 있는 각 앵커(`#xxx`)가 해당 `.md` 파일의 `## 헤딩`에 실제로 존재하는지 확인
- **앵커 매칭**: 헤딩 → slugify(이모지 제거, 공백→하이픈, 소문자) → 비교
- **실패 메시지 예시**: `ERROR: 앵커 "#존재하지않는섹션"가 react.md에 존재하지 않습니다 (sidebar: "섹션명")`

### 커밋 메시지 검증 (commit-msg hook)

**Hook 위치**: `.husky/commit-msg`
**설정**: `commitlint.config.js`

```
[docs] 클로저 섹션 내용 보완         ← O
[fix] 깨진 이미지 경로 수정           ← O
[feat] lint:links 스크립트 추가       ← O
[chore] Node.js 최소 버전을 v22로 상향 ← O

docs: 클로저 섹션 보완               ← X (콜론 형식 불가)
클로저 수정                          ← X (타입 없음)
```

허용 타입: `docs`, `fix`, `feat`, `chore`

---

## 5. 커밋은 됐는데 CI에서 떨어지는 경우

pre-commit은 **로컬의 `.md` 파일만** 검사합니다. 원격 CI(`.github/workflows/ci.yml`)는 push/PR마다 아래를 추가로 돌립니다:

| CI 단계 | 실행 명령 | pre-commit과의 차이 |
|---------|-----------|---------------------|
| Format check | `pnpm run format:check` | 로컬 hook은 `format`으로 **자동 수정**하지만, CI는 `--check`로 **검사만** 함 |
| Markdown lint | `pnpm run lint:md` | 동일 |
| Link check | `pnpm run lint:links` | 동일 |
| Sidebar validation | `pnpm run lint:sidebar` | 동일 |
| **Build docs** | `pnpm run docs:build` | **CI에만 존재**. VitePress 빌드 전체를 돌려서 컴파일 오류를 잡음 |

**자주 하는 실수**: 로컬에서 `pnpm run format`으로 자동 수정하고 커밋하면 pre-commit은 통과하지만, CI에서는 `format:check`(수정 없이 검사)가 돌기 때문에 포맷팅 문제가 있으면 CI만 빨간색이 됩니다.

**해결**: push 전에 `pnpm run check`를 먼저 돌려보세요. CI와 동일한 검사를 로컬에서 할 수 있습니다.

---

## 6. 새 섹션을 추가할 때 건드려야 하는 파일 전체 목록

`react.md`에 "Suspense"라는 새 섹션을 추가한다고 가정하면:

```
① react.md                  → ## Suspense 섹션 작성 + 내부 목차에 추가
② react.md 상단             → 📌 관련 주제 링크에 [Suspense](#suspense) 추가
③ README.md                 → ④ React 목차에 `- \`Suspense 🔥\`` 추가
④ docs/.vitepress/config.js → sidebar '/react' 배열에 { text: 'Suspense', link: '/react#suspense' } 추가
⑤ pnpm run docs:dev         → 사이드바에 새 항목이 나타나는지 확인
⑥ pnpm run check            → 링크 + 사이드바 검증 통과 확인
```

**하나라도 빠뜨리면 생기는 일**:

| 빠뜨린 것 | 결과 |
|-----------|------|
| ② 📌 관련 주제 링크 | 기능상 문제는 없으나 탐색성 떨어짐 |
| ③ README.md 목차 | README에서 해당 섹션으로 가는 링크가 없음 |
| ④ config.js 사이드바 | VitePress 사이드바에 미표시 (`lint:sidebar`는 통과함 — 없는 항목은 검사 불가) |
| ⑤ 로컬 미리보기 | 사이드바/렌더링 문제를 배포 후에야 발견 |

---

## 7. 앵커 링크 규칙 — 여기서 가장 많이 틀립니다

VitePress의 앵커 생성 로직(`docs/.vitepress/config.js`의 `slugify` 함수):

```
헤딩 텍스트 → trim → 이모지 제거(🔥⚡✨📌 등) → 공백을 하이픈으로 → 한글/영문/숫자/하이픈 외 제거 → 소문자
```

### 규칙 요약

| 상황 | 올바른 앵커 | 틀린 앵커 |
|------|-------------|-----------|
| `## React 기초` | `#react-기초` | `#React-기초` (대문자) |
| `## 클로저 🔥🔥🔥` | `#클로저` | `#클로저-🔥🔥🔥` (이모지 포함) |
| `## 타입과 인터페이스 🔥` | `#타입과-인터페이스` | `#타입과-인터페이스-🔥` |
| `## Next.js` | `#nextjs` | `#next.js` (점 포함) |
| `## A* 알고리즘` | `#a-알고리즘` | `#a*-알고리즘` (특수문자) |

### 목차에서 앵커 작성법

```markdown
<!-- O -->

- [클로저 🔥🔥🔥](#클로저)
- [React 기초](#react-기초)

<!-- X -->

- [클로저 🔥🔥🔥](#클로저-🔥🔥🔥)
- [React 기초](#React-기초)
```

> **팁**: 링크가 작동하는지 헷갈리면 `pnpm run lint:links`를 돌리세요. 깨진 앵커를 파일명과 함께 알려줍니다.

---

## 8. 이미지 경로와 확장자

### 루트 파일에서 (작성 시)

```markdown
![설명](./images/closure.png)
<img src="./cs_images/http-flow.JPG" />
```

### `sync-docs.js` 변환 후 (`docs/`에 복사될 때)

```markdown
![설명](/images/closure.png)
<img src="/cs_images/http-flow.jpg" />
```

| 변환 항목 | 변환 전 (루트) | 변환 후 (docs/) |
|-----------|---------------|-----------------|
| 마크다운 이미지 경로 | `./images/`, `./cs_images/`, `./examples/` | `/images/`, `/cs_images/`, `/examples/` |
| HTML img 경로 | `./images/`, `./cs_images/` | `/images/`, `/cs_images/` |
| 확장자 대문자 | `.PNG`, `.JPG`, `.JPEG` 등 | `.png`, `.jpg`, `.jpeg` 등 (소문자) |

### 주의할 점

- `images/`, `cs_images/` 디렉토리는 **루트에만** 있습니다. `docs/images/`는 존재하지 않습니다.
- 대문자 확장자(`.JPG`)는 `sync-docs.js`가 소문자로 변환하지만, **실제 파일명**과 일치해야 합니다. 디스크에 `photo.jpg`가 있는데 `photo.JPG`로 참조하면 변환 후 `/images/photo.jpg`로 맞으므로 OK. 하지만 디스크에 `photo.JPG`만 있고 `photo.jpg`로 참조하면 변환 후에도 `/images/photo.jpg`가 되어 파일이 없으므로 이미지가 깨집니다.
- 새 이미지를 넣을 때는 **소문자 확장자로 저장**하는 것을 권장합니다.

---

## 9. 외부 링크 검사 (`lint:external-links`)

```bash
pnpm run lint:external-links
```

| 항목 | 내용 |
|------|------|
| 스크립트 | `scripts/check-external-links.js` |
| 검사 대상 | 루트의 모든 `.md` (README.md, CLAUDE.md 제외) |
| 검사 방식 | HTTP HEAD 요청 (병렬 5개, 타임아웃 10초, 1회 재시도) |
| 스킵 대상 | `camo.githubusercontent.com`, `img1.daumcdn.net` 등 CDN 6곳 |
| 실패 시 | **항상 exit 0** — 경고만 출력하고 커밋/CI를 막지 않음 |
| CI 포함 | **아니오** — 수동 실행 전용 |

외부 서버 상태는 개발자가 통제할 수 없으므로, 이 검사는 절대 빌드를 차단하지 않습니다. 주기적으로 수동 실행해서 죽은 링크를 정리하는 용도입니다.

---

## 10. 로컬 미리보기 vs 배포

### 로컬 개발 서버

```bash
pnpm run docs:dev
# → http://localhost:5173
# → 실시간 HMR: docs/.md 파일을 수정하면 즉시 반영
```

> ⚠️ `docs:dev`는 `sync:docs`를 **자동으로 실행하지 않습니다**. 루트 파일을 수정한 후 `pnpm run sync:docs`를 먼저 실행하거나, 서버를 재시작해야 변경사항이 반영됩니다.

### 프로덕션 빌드 + 미리보기

```bash
pnpm run docs:build    # sync:docs → VitePress 빌드 → docs/.vitepress/dist/ 생성
pnpm run docs:preview  # 빌드 결과물을 로컬에서 서빙
```

### 배포 파이프라인

```
push/PR to main
    │
    ▼
┌──────────────────────────────┐
│  GitHub Actions CI           │
│  ├─ format:check             │
│  ├─ lint:md                  │
│  ├─ lint:links               │
│  ├─ lint:sidebar             │
│  └─ docs:build (빌드 확인)    │
└──────────────────────────────┘
    │
    ▼ (CI 통과 시)
┌──────────────────────────────┐
│  Vercel                      │
│  buildCommand: docs:build    │
│  output: docs/.vitepress/dist│
│                              │
│  → PR: 프리뷰 URL 생성        │
│  → main: 프로덕션 배포        │
└──────────────────────────────┘
    │
    ▼
https://prepare-frontend-interview.vercel.app/
```

- `vercel.json`의 `buildCommand`가 `npm run docs:build`이므로, Vercel에서도 `sync:docs → vitepress build`가 실행됩니다.
- CI의 `docs:build`가 실패하면 Vercel 배포도 차단됩니다 (빌드 없으면 배포할 결과물이 없음).

---

## 11. 콘텐츠 포맷 가이드라인 (요약)

자세한 내용은 [CLAUDE.md](./CLAUDE.md)의 "콘텐츠 조직 패턴", "답변 형식 가이드라인" 섹션을 참조하세요.

### 포맷 A: Q&A 핸드북 (기본)

`js.md`, `react.md`, `cs.md`, `html_css.md` 등이 사용하는 형식.

```markdown
## 섹션 제목

📌 **관련 주제**: [관련섹션1](#앵커1), [관련섹션2](#앵커2)

### 🔥🔥 질문 제목

3-5줄 핵심 답변. 기술 키워드 포함.

<details>
<summary>상세 설명 및 예제 보기</summary>

긴 설명, 코드 예제, 이미지 등 (40줄 이상일 때 사용)

</details>
```

### 포맷 B: 답변 전략 가이드

`architecture.md` 전용. 경험 기반의 열린 질문에 사용.

```markdown
> "면접에서 이렇게 답했습니다..." (인용 블록 = 실제 답변 스크립트)

| 예상 꼬리 질문 | 답변 포인트 |
|---------------|------------|
| ...           | ...        |
```

### 답변 길이 규칙

- **3-5줄**: 기본 답변 길이
- **40줄 이상**: 반드시 `<details>` 태그로 접기 처리
- `<details>` 태그 앞뒤로 **빈 줄 필수** (마크다운 파서 호환)

---

## 12. FAQ — 자주 하는 실수와 해결법

### Q: `docs/js.md`를 직접 수정했는데 커밋 후 되돌아갔어요

**원인**: pre-commit hook의 `sync:docs`가 루트 파일로 `docs/*.md`를 덮어씁니다.
**해결**: 항상 루트의 `js.md`를 수정하세요.

### Q: 커밋할 때 `ERROR: 앵커 "#xxx"가 yyy.md에 존재하지 않습니다`가 떠요

**원인**: `lint:sidebar`가 실패한 것. `config.js` 사이드바에 있는 앵커가 해당 `.md` 파일의 `##` 헤딩과 일치하지 않습니다.
**해결**:

1. 헤딩을 추가했으면 → `config.js` 사이드바에도 같은 앵커로 항목 추가
2. 헤딩을 바꿨으면 → `config.js` 사이드바의 앵커도 같이 수정
3. 앵커 규칙 확인 → [7. 앵커 링크 규칙](#7-앵커-링크-규칙--여기서-가장-많이-틀립니다)

### Q: 커밋할 때 `File: xxx.md, Line: N, Rule: MD0XX` 에러가 떠요

**원인**: `lint:md` (markdownlint)가 마크다운 규칙 위반을 감지했습니다.
**해결**: `pnpm run lint:md:fix`를 실행하면 자동 수정 가능한 항목은 바로 고쳐집니다. 나머지는 `.markdownlint.json`의 규칙을 참고해서 수동 수정하세요.

### Q: 로컬 `docs:dev`에서 변경사항이 안 보여요

**원인**: `docs:dev`는 `sync:docs`를 자동 실행하지 않습니다. 루트 파일을 수정해도 `docs/`가 갱신되지 않았습니다.
**해결**: `pnpm run sync:docs`를 수동 실행하거나, `docs:dev` 서버를 재시작하세요.

### Q: 포맷팅 에러로 CI만 실패하고 로컬은 통과해요

**원인**: 로컬 pre-commit hook은 `format`(**자동 수정**)을 먼저 실행한 뒤 `format:check`를 돌리므로 항상 통과합니다. CI는 `format:check`만 돌립니다.
**해결**: push 전에 `pnpm run format:check`를 별도로 확인하세요. 또는 `pnpm run check` 전체를 돌리면 CI와 동일합니다.

### Q: `lint:links`가 Windows에서 안 돌아가요

**원인**: `lint:links` 스크립트가 Unix의 `find` 명령을 사용합니다.
**해결**: Git Bash를 사용하거나 WSL에서 실행하세요. `pnpm run lint:sidebar`는 Node.js 스크립트라 크로스 플랫폼에서 작동합니다.

### Q: 새 질문을 추가했는데 README에는 꼭 추가해야 하나요?

**네.** README.md는 이 레포지토리의 **메인 목차** 역할을 합니다. PR 템플릿에도 체크리스트가 있으니 확인하세요:

- [ ] 해당 `.md` 파일의 내부 목차에 추가했나요?
- [ ] `README.md` 목차에도 추가했나요?

---

## 13. 관련 문서 위치 맵

| 알고 싶은 것 | 어디에 있는지 |
|-------------|--------------|
| 콘텐츠 작성 형식 (Q&A vs 전략 가이드) | [CLAUDE.md](./CLAUDE.md) → "콘텐츠 조직 패턴" |
| 답변 길이, 키워드, `<details>` 규칙 | [CLAUDE.md](./CLAUDE.md) → "답변 형식 가이드라인" |
| 불 이모지(🔥) 사용법 | [CLAUDE.md](./CLAUDE.md) → "불 이모지 시스템" |
| 파일 평가 기준 (5점 만점) | [CLAUDE.md](./CLAUDE.md) → "파일 평가 및 개선 프로세스" |
| 커밋 메시지 형식 | 위 [4.2 커밋 메시지](#커밋-메시지-검증-commit-msg-hook) + [CLAUDE.md](./CLAUDE.md) → "커밋 메시지 컨벤션" |
| 이슈 템플릿 | [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) |
| PR 템플릿 및 체크리스트 | [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) |
| 아키텍처 결정 기록 | [`adr/`](./adr/) |
| 사이드바 구성 및 slugify 로직 | [`docs/.vitepress/config.js`](./docs/.vitepress/config.js) |
| sync 변환 로직 | [`scripts/sync-docs.js`](./scripts/sync-docs.js) |
| 사이드바 검증 로직 | [`scripts/validate-sidebar.js`](./scripts/validate-sidebar.js) |
| 외부 링크 검사 | [`scripts/check-external-links.js`](./scripts/check-external-links.js) |
| CI 파이프라인 | [`.github/workflows/ci.yml`](./.github/workflows/ci.yml) |
| Vercel 배포 설정 | [`vercel.json`](./vercel.json) |
