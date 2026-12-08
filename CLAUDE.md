# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **총 대화 수 / 스텝 수**: 52건 / 62,593스텝 *(멀티 레포 워크스페이스 `entry-offline_new.code-workspace` 전체 기준)*
- **최근 작업일**:
  - `entry-tool` 레포 직접 수정/커밋 기준: **2026-04-29** (`01a883e`)
  - 워크스페이스 전체 최근 대화 기준: **2026-11-25** (`Debugging Arduino Pin Logic` — 주 대상은 `entry-hw`, `entry-js_new`)

---

## 1. 프로젝트 개요

- **목적**: [EntryJS](https://github.com/entrylabs/entryjs) 및 Entry 오프라인 앱에서 사용되는 팝업, 툴팁, 리스트, 데이터 분석 차트/테이블, AI 학습 시각화 위젯(`Tree` 등) UI 컴포넌트를 제공하는 라이브러리(`entry-tool`, `v1.1.11`, MIT).
- **주요 기술 스택**:
  - **UI / 상태관리**: React 17 (`react` ^17.0.1, `react-dom` ^17.0.1), Redux 4 (`react-redux` 5, `redux-form` 7, `reselect`), `styled-components`, `@entrylabs/modal`
  - **시각화 / 데이터**: `billboard.js`, `plotly.js` / `react-plotly.js`, `@toast-ui/react-grid`, `xlsx`, `chroma-js`, `@egjs/react-infinitegrid`
  - **번들러 / 트랜스파일러**: Webpack 4 (`webpack.config.js`), Babel 7 (`babel.config.js`), Rollup (`rollup.config.js`), Sass(`sass-loader` + `node-sass` -> `sass`), CSS Modules (`[localName]__[sha256_5]`), PostCSS (`autoprefixer`)
  - **린트 / 문서**: ESLint 8, Prettier 2, Storybook 3.4, Jest 26 + Enzyme
- **연관 레포 및 워크스페이스 (`../entry-offline_new.code-workspace`)**:
  본 레포는 아래 4개 레포가 묶인 멀티 레포 워크스페이스에 포함되어 있으며, Antigravity 대화 52건 중 상당수는 연관 레포 작업과 함께 진행되었다.
  - `entry-offline_new`: Electron 기반 오프라인 Entry 앱 (i18n JSON, AI 학습 HTML 뷰 등)
  - `entry-js_new`: Entry 코어 및 블록/텍스트코딩 파서 (`blockToAr.js`, AI 학습 모델 JS 등)
  - `entry-hw`: 하드웨어 연결 브리지 및 펌웨어/모듈 (`arduinoExt`, `arduinoNanoExt`, `pico` 등)
  - `entry-tool` (**본 레포**): EntryJS/오프라인 앱에 번들·연동되는 공용 React UI 컴포넌트/스타일 패키지

---

## 2. 디렉토리 구조 및 핵심 파일

```text
entry-tool/
├── package.json              # 스크립트(build, build:prod, build:esm, start, dev, storybook) 및 의존성
├── webpack.config.js         # UMD 번들(dist/entry-tool.js, dist/entry-tool.css, library: EntryTool) 설정
├── rollup.config.js          # Rollup 빌드 설정(dist/image 인라인·복사 등)
├── babel.config.js           # Babel 7 트랜스파일 설정
├── jsconfig.json             # 경로 별칭 설정
├── .instructions.md          # 기존 Antigravity 에이전트 세션 종료/히스토리 색인 규정
├── .eslintrc / .prettierrc   # 코드 스타일 및 린트 규칙
├── config/                   # webpack dev server / paths / env 설정
├── scripts/                  # 개발 서버 실행 스크립트 (start.js 등)
├── extern/                   # 외부 시트 모듈 등 (extern/sheet)
├── dist/                     # Webpack/Rollup 빌드 출력 디렉토리 (main: ./dist/entry-tool)
├── lib/                      # Babel ESM/CJS 트랜스파일 출력 디렉토리 (build:esm)
└── src/
    ├── index.jsx             # 라이브러리 엔트리 포인트
    ├── App.jsx / store.js    # Redux 스토어 및 앱 루트
    ├── actions/ / reducers/ / selectors/ / contexts/ / hoc/ / middleware/
    ├── constants/ / config/ / utils/ / styles/ / stories/
    ├── assets/entry/scss/    # 공용·컴포넌트 SCSS (common/_tooltip.scss, components/_TableChart.scss 등)
    └── components/
        ├── ai_layout/        # AI 관련 레이아웃 컴포넌트
        ├── common/           # 공통 UI 컴포넌트
        ├── editor/           # 데이터 분석 차트/속성 편집기 (dataAnalytics/chart/properties/Legend.jsx 등)
        ├── ledPicker/        # 하드웨어 LED 피커
        ├── list/             # 리스트 컴포넌트 (index.jsx 등)
        ├── picker/           # 컬러/일반 피커
        ├── popup/            # 팝업 컨텐츠 (Contents/includes/SelectItem/TableSelectItem.jsx, SoundSelectedListItem.jsx 등)
        ├── tooltip/          # 툴팁 컴포넌트
        └── widget/           # 위젯 컴포넌트 (Tree.jsx 등)
```

---

## 3. Antigravity 주요 작업 이력

> **참고**: 워크스페이스 전체 52건의 대화 중 최근 `entry-hw`·`entry-js_new`(아두이노/피코 통신·코드 변환) 및 `entry-offline_new`(AI 학습 HTML 뷰·다국어) 작업이 비중이 크다. 아래는 **`entry-tool` 레포에 직접 반영된 작업**을 중심으로 `git log`, 대화 이력, 아티팩트를 교차 검증해 정리한 내용이다.

### A. 차트 선택 툴팁 우즈벡어 줄바꿈 개선 (2026-04-13 ~ 2026-04-29)
- **관련 대화**: `Translating Uzbek Language Interface` (`befe9c26-ba62-4e75-b036-5e6aba0d702c`)
- **관련 커밋**: `01a883e` (`2026-04-29`, `feat: add project instructions and update tooltip text wrapping for improved readability`)
- **내용**:
  - 우즈벡어(`uz.json`) 차트 선택 드롭다운 라벨(`"Tarqalish sxemasi"`, `"Tarqalish matritsasi"` 등)이 길어 옆 아이콘과 수평으로 겹치는 문제 해결.
  - [src/assets/entry/scss/common/_tooltip.scss](src/assets/entry/scss/common/_tooltip.scss)에서 `white-space: nowrap; line-height: 15px;`를 `white-space: normal; line-height: normal;`로 변경하고 `span`에 `word-break: keep-all;`을 추가하여 64px 폭 내에서 자연스럽게 줄바꿈되도록 수정.
  - 같은 커밋에서 AI 세션 인수인계용 [.instructions.md](.instructions.md) 추가.

### B. 테이블 선택 팝업(`TableSelectItem`) 상태 초기화 및 리팩토링 (2026-02-27 ~ 2026-03-12)
- **관련 대화**: `Fixing Table Loading Issue`, `Fixing Table Loading Logic`, `Migrating AI Learning Data` 등
- **관련 커밋**:
  - `1e17301` (`2026-02-27`): `fix: reset TableSelectItem selection state and manage subtype on item change.`
  - `dc6b144` (`2026-03-12`): `refact: Remove useEffect hook that reset item selection and option state.`
- **내용**:
  - [src/components/popup/Contents/includes/SelectItem/TableSelectItem.jsx](src/components/popup/Contents/includes/SelectItem/TableSelectItem.jsx)에서 항목 변경 시 선택 상태와 `subtype`을 관리하도록 수정했다가, 이후 불필요/부작용을 유발하던 `useEffect` 기반 초기화 훅을 제거하여 테이블 로딩 흐름을 정리.

### C. 결정 트리(`Tree.jsx`) 시각화 및 예측 렌더링 개선 (2026-02-25 ~ 2026-03-08)
- **관련 대화**: `Debugging Decision Tree Logic`, `Fixing Tree i18n Issues`
- **관련 커밋**:
  - `9bb82ef` (`2026-02-25`): `feat: Update Tree component to support new decision tree graph data structure and improve rendering.`
  - `cdc0fd5` (`2026-03-01`): `refactor: Restructure tree rendering to use div for root, enhance prediction logic, and refine drawTree HTML output.`
- **내용**:
  - [src/components/widget/Tree.jsx](src/components/widget/Tree.jsx)에서 새로운 결정 트리 그래프 데이터 구조를 지원하도록 갱신.
  - 루트 렌더링을 `div` 기반으로 재구성하고 `drawTree` HTML 출력 및 예측 경로 표시 로직을 개선.

### D. 이전 UI/다국어 패치 이력 (2025-08 ~ 2025-10)
- `a3a0d5f` (`2025-10-09`): `SoundSelectedListItem.jsx`에서 현재 언어 설정에 맞춰 사운드 이름이 표시되도록 수정.
- `1d871d6` (`2025-08-07`), `6c8046a` (`2025-08-06`): `TableSelectItem.jsx`, `Legend.jsx`의 미번역 문자열 수정 (`entryjs/2999`, `entryjs/3000`).
- `923c11a`, `71868f0` (`2025-08-03`): `list/index.jsx` 테이블 변환 버튼 주석 처리, `_TableChart.scss`·`_TableSummary.scss` 차트 탭 길이 수정.

---

## 4. 현재 상태 및 이어서 할 작업

- **현재 Git 브랜치**: `develop3` (`origin/develop3`와 동일, `ahead/behind` 없음)
  - `origin`: `https://github.com/JeongJun-Lee/entry-tool/`
  - `upstream`: `https://github.com/entrylabs/entry-tool.git`
- **Uncommitted 변경사항**: 없음 (`nothing to commit, working tree clean`)
- **현재 빌드 산출물 상태 / 주의사항**:
  - `package.json`의 `"main"`은 `./dist/entry-tool`로 지정되어 있으나, 현재 `dist/` 디렉토리에는 `.DS_Store`만 존재하며 최신 번들(`dist/entry-tool.js`, `dist/entry-tool.css`)이 생성되어 있지 않다. (루트의 `entry-tool.js`는 2025-10-09, `lib/`는 2025-08-02 기준 파일)
  - 따라서 `entry-tool`의 소스(예: `_tooltip.scss`, `Tree.jsx`, `TableSelectItem.jsx`)를 수정했거나 연관 레포(`entry-js_new`, `entry-offline_new`)에 반영하려면 반드시 빌드를 실행해 산출물을 갱신한 뒤 연결 방식을 확인해야 한다.
- **다음 작업 시 참고/인계 사항**:
  1. 워크스페이스에서 우즈벡어(`uz` / 키릴 로케일 fallback 포함)·러시아어·베트남어·카라칼파크어(`kaa`) 등 다국어 UI 검증이 최근까지 이어지고 있으므로, `entry-tool` 내 컴포넌트 수정 시 긴 번역 문자열에 대한 레이아웃 깨짐(툴팁·탭·팝업 너비)을 함께 점검한다.
  2. 루트의 `.instructions.md`는 과거 Antigravity용 규칙(`.gemini_history/generate_history.py` 호출 등)을 담고 있으므로, Claude Code 환경에서는 본 `CLAUDE.md`를 우선 기준으로 삼는다.

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

`package.json` 기준 확인된 명령어:

```bash
# 의존성 설치 (package.json/README 기준 yarn 또는 npm, lockfile은 yarn.lock과 pnpm-lock.yaml 모두 존재)
yarn

# 개발 서버 실행 (webpack-dev-server, 기본 PORT=3000)
npm start            # node scripts/start.js

# 개발용 번들 빌드 / 감시 모드
npm run build:dev    # cross-env NODE_ENV=development webpack --mode development
npm run dev          # cross-env NODE_ENV=watch webpack --mode development

# 프로덕션 빌드 (dist/ 번들 + lib/ Babel 트랜스파일)
npm run build        # npm run build:prod && npm run build:esm
npm run build:prod   # cross-env NODE_ENV=production webpack --mode production
npm run build:esm    # cross-env NODE_ENV=production npx babel src --out-dir lib

# Storybook
npm run storybook        # start-storybook -p 9009
npm run build-storybook  # build-storybook
```

- **테스트**: `package.json`의 `"test"` 스크립트는 현재 미구현 상태(`echo "Error: no test specified" && exit 0`)이며, `jest`·`enzyme`·`babel-jest` 패키지는 설치되어 있다.
- **코드 컨벤션 & 주의사항**:
  - ESLint(`.eslintrc`) 및 Prettier(`.prettierrc`) 규칙을 준수한다.
  - `webpack.config.js`에서 `node_modules` 및 `insight.css`를 제외한 프로젝트 CSS/SCSS는 **CSS Modules**(`getLocalIdent` 기반 해시 접미사)로 처리되므로, 전역/Entry 공용 스타일(`_tooltip.scss` 등)과 CSS Module 클래스의 스코프 차이에 유의한다.
  - `webpack.config.js` 경로 별칭: `@components`, `@containers`, `@hoc`, `@styles`, `@utils`, `@contexts`, `@reducers` (`rollup.config.js`에는 `@actions`, `@assets`, `@constants`, `@selectors`, `@sheet` 포함).
  - Node 호환성 이슈 이력(`Node Version Compatibility Issue`)이 있으므로 구버전 Webpack 4 / `sass` 빌드 실패 시 현재 Node 버전을 먼저 확인한다.
