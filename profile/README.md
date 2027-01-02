<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BlueHeartsWorkShop/.github/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/BlueHeartsWorkShop/.github/main/assets/banner-light.svg" alt="BlueHearts WorkShop" width="100%">
</picture>

<p align="center">
  <a href="https://blueheartsworkshop.github.io"><img src="https://img.shields.io/badge/Tech%20Blog-0284c7?style=flat-square&logo=githubpages&logoColor=white" alt="Tech Blog"/></a>
  <a href="https://github.com/BlueHeartsWorkShop"><img src="https://img.shields.io/badge/GitHub-BlueHeartsWorkShop-0f172a?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://www.npmjs.com/org/blueheartsworkshop"><img src="https://img.shields.io/badge/npm-%40blueheartsworkshop-0f172a?style=flat-square&logo=npm&logoColor=white" alt="npm"/></a>
  <a href="https://velog.io/@k10130219/posts"><img src="https://img.shields.io/badge/Velog-20c997?style=flat-square&logo=velog&logoColor=white" alt="Velog"/></a>
  <a href="https://dev.to/blueheart0"><img src="https://img.shields.io/badge/DEV.to-0f172a?style=flat-square&logo=devdotto&logoColor=white" alt="DEV.to"/></a>
  <a href="https://www.linkedin.com/in/blueheart/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=38bdf8" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/License-MIT-0f172a?style=flat-square" alt="MIT License"/>
  <a href="https://github.com/sponsors/blueheart0"><img src="https://img.shields.io/badge/Sponsor-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white" alt="Sponsor"/></a>
</p>

## Philosophy / 핵심 철학

실무에서 반복해서 마주치는 까다로운 프론트엔드 UI 문제와 로컬 우선(local-first) 개발자 도구를 직접 설계하고 오픈소스로 다듬는 워크숍입니다. 특정 프레임워크에 갇히지 않는 코어 설계, 웹 접근성, 테스트 가능한 구조를 지향합니다.

An open-source workshop crafting practical frontend UI components and local-first developer tools. We focus on framework-agnostic cores, web accessibility, IME/RTL edge cases, and well-tested TypeScript engineering.

- **Framework-Agnostic Cores / 프레임워크 무관 코어**: 순수 TypeScript 코어 위에 React · Vue 3 · Svelte 5 · Web Components 어댑터를 얹습니다.
- **Accessibility & Real-World UX / 접근성과 실무 UX**: 키보드 내비게이션, WCAG 대비, 한글/CJK IME 조합, RTL, 터치 제스처를 기본으로 챙깁니다.
- **Local-First & Verifiable / 로컬 우선과 검증 가능성**: 데이터 주권을 지키는 로컬 우선 도구와 탄탄한 단위·E2E·접근성 테스트를 추구합니다.

---

## Featured Open-Source Projects / 주요 오픈소스 프로젝트

| Project | Summary (KO / EN) | Links |
| --- | --- | --- |
| **[elastic-timetable](https://github.com/BlueHeartsWorkShop/elastic-timetable)** | 겹치는 예약을 찌그러뜨리지 않고 탄력적으로 쌓는 멀티 프레임워크 타임테이블 · 캘린더<br/>Elastic-row multi-view timetable & calendar for React, Vue 3, Svelte 5 & Web Components | [Demo](https://blueheartsworkshop.github.io/elastic-timetable/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/elastic-timetable-react) · [Note](https://blueheartsworkshop.github.io/notes/elastic-timetable-layout.html) |
| **[date-time-picker](https://github.com/BlueHeartsWorkShop/date-time-picker)** | 15종 달력 · RTL · 타임존 · 휠 시간 선택 · 다중 날짜를 갖춘 React·Vue·Svelte·WC 날짜·시간 선택기<br/>Accessible date & time picker for React, Vue, Svelte & Web Components (15 calendars, RTL, time zones, shadcn/ui) | [Demo](https://blueheartsworkshop.github.io/date-time-picker/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/date-time-picker) · [Note](https://blueheartsworkshop.github.io/notes/date-time-picker-calendars.html) |
| **[color-picker](https://github.com/BlueHeartsWorkShop/color-picker)** | OKLCH · Display P3 · APCA/WCAG 대비 · 그라데이션 · EyeDropper를 지원하는 멀티 프레임워크 컬러 피커<br/>shadcn-style color picker for React, Vue 3, Svelte & Web Components (OKLCH, Display P3, APCA/WCAG, EyeDropper) | [Demo](https://blueheartsworkshop.github.io/color-picker/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/color-picker-react) · [Note](https://blueheartsworkshop.github.io/notes/color-picker-oklch.html) |
| **[masonry](https://github.com/BlueHeartsWorkShop/masonry)** | 스크롤 위치 보존 · 네이티브 CSS Grid Lanes · DOM 가상화를 지원하는 멀티 프레임워크 메이슨리 엔진<br/>Responsive multi-framework masonry for React, Vue 3, Svelte 5 & Web Components with scroll anchoring & virtualization | [Demo](https://blueheartsworkshop.github.io/masonry/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/masonry) · [Note](https://blueheartsworkshop.github.io/notes/masonry-layout-engine.html) |
| **[konva-editable-text](https://github.com/BlueHeartsWorkShop/konva-editable-text)** | 한글/CJK IME 대응 인라인 에디터 · 터치 제스처 · Undo/Redo를 갖춘 Konva 텍스트 편집 라이브러리<br/>Editable Konva text with an IME-aware inline editor, native Pointer Events touch gestures & undo/redo | [Demo](https://blueheartsworkshop.github.io/konva-editable-text/) · [npm](https://www.npmjs.com/package/konva-editable-text) · [Note](https://blueheartsworkshop.github.io/notes/konva-editable-text-ime.html) |
| **[teeth-graph](https://github.com/BlueHeartsWorkShop/teeth-graph)** | FDI·Universal 치아 표기와 2D SVG·3D WebGL을 지원하는 멀티 프레임워크 치과 차트<br/>Multi-framework interactive dental chart supporting FDI/Universal notation, 2D SVG & 3D WebGL | [Demo](https://blueheartsworkshop.github.io/teeth-graph/demo/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/teeth-graph) · [Note](https://blueheartsworkshop.github.io/notes/teeth-graph-dental-chart.html) |
| **[canvas-magic-wand](https://github.com/BlueHeartsWorkShop/canvas-magic-wand)** | 의존성 없는 순수 Canvas 선택 도구: 매직 완드 선택, 윤곽선 추적, 마스크 형태 연산 및 AI 인페인팅·아웃페인팅 마스크 파이프라인<br/>Zero-dependency pure Canvas selection toolkit: magic wand selection, contour tracing, mask morphology & AI inpainting/outpainting pipeline | [Demo](https://blueheartsworkshop.github.io/canvas-magic-wand/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/canvas-magic-wand) · [Note](https://blueheartsworkshop.github.io/notes/canvas-magic-wand-inpainting.html) |
| **[canvas-viewport-cropper](https://github.com/BlueHeartsWorkShop/canvas-viewport-cropper)** | 앵커 줌 · 임의 회전 내접 사각형 경계 클램핑을 지원하는 2D 뷰포트 카메라 · 비파괴 크로퍼<br/>Zero-dependency 2D viewport camera & non-destructive image cropper with anchored zoom and rotated inscribed-rectangle clamping | [Demo](https://blueheartsworkshop.github.io/canvas-viewport-cropper/) · [npm](https://www.npmjs.com/package/canvas-viewport-cropper) · [Note](https://blueheartsworkshop.github.io/notes/canvas-viewport-cropper-geometry.html) |
| **[canvas-agent-kit](https://github.com/BlueHeartsWorkShop/canvas-agent-kit)** | 6개의 구조화된 캔버스 편집 Tool과 Pi Agent·Deep Agents 듀얼 어댑터, 오프라인 Local Planner를 제공하는 제로 의존성 AI 에이전트 툴킷<br/>Zero-dependency canvas AI agent toolkit exposing 6 structured editing tools with Pi Agent &amp; Deep Agents adapters plus an offline local planner | [Docs](https://github.com/BlueHeartsWorkShop/canvas-agent-kit/blob/main/docs/api.md) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/canvas-agent-kit) |
| **[canvas-layer-model](https://github.com/BlueHeartsWorkShop/canvas-layer-model)** | image·mask·text·raster 레이어, 12종 블렌드 모드, React useSyncExternalStore 호환 LayerDocumentStore를 제공하는 불변 캔버스 문서 상태 모델<br/>Zero-dependency immutable canvas document and layer stack state model with 12 blend modes, JSON validation, and React-ready LayerDocumentStore | [Docs](https://github.com/BlueHeartsWorkShop/canvas-layer-model/blob/main/docs/api.md) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/canvas-layer-model) |
| **[canvas-mask-brush](https://github.com/BlueHeartsWorkShop/canvas-mask-brush)** | @blueheartsworkshop/canvas-magic-wand와 호환되는 제로 의존성 순수 Canvas·Uint8Array 수동 마스크 브러시·지우개 스트로크 및 패치 엔진<br/>Zero-dependency pure Canvas/Uint8Array manual mask brush and eraser stroke engine with before/after patches, compatible with @blueheartsworkshop/canvas-magic-wand | [Docs](https://github.com/BlueHeartsWorkShop/canvas-mask-brush/blob/main/docs/api.md) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/canvas-mask-brush) |
| **[canvas-compositor](https://github.com/BlueHeartsWorkShop/canvas-compositor)** | HTMLCanvasElement·OffscreenCanvas 다중 레이어(이미지·텍스트·마스크) 합성과 크롭·회전·AI 인페인팅/아웃페인팅 Export 번들 생성 엔진<br/>Zero-dependency pure Canvas 2D / OffscreenCanvas multi-layer compositor with crop/rotation transforms and AI inpainting/outpainting export bundle builder | [Docs](https://github.com/BlueHeartsWorkShop/canvas-compositor/blob/main/docs/api.md) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/canvas-compositor) |
| **[editor-command-core](https://github.com/BlueHeartsWorkShop/editor-command-core)** | 비동기 커맨드 큐 · 중첩 트랜잭션 롤백 · PDA 도구 스택을 제공하는 헤드리스 에디터 코어<br/>Headless editor core with async command queue, transactional undo/redo rollback & pushdown-automaton tool stack | [Docs](https://blueheartsworkshop.github.io/editor-command-core/) · [npm](https://www.npmjs.com/package/editor-command-core) · [Note](https://blueheartsworkshop.github.io/notes/editor-command-core-architecture.html) |
| **[react-promise-modal](https://github.com/BlueHeartsWorkShop/react-promise-modal)** | 네이티브 `<dialog>` Top Layer 위에서 `await modal.open(...)`으로 다루는 Promise 기반 React 모달 스택<br/>Promise-based React modal stack built on native `<dialog>` Top Layer without `useState` boilerplate | [Demo](https://blueheartsworkshop.github.io/react-promise-modal/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/react-promise-modal) · [Note](https://blueheartsworkshop.github.io/notes/react-promise-modal-dialog.html) |
| **[typed-firestore-odm](https://github.com/BlueHeartsWorkShop/typed-firestore-odm)** | Standard Schema v1(Zod·Valibot·ArkType) 검증과 Admin·Web·Memory 어댑터를 제공하는 타입 안전 Firestore ODM<br/>Type-safe Firestore ODM with Standard Schema v1, converter pipelines, cursor pagination, YAML codegen & Admin/Web/Memory adapters | [Docs](https://blueheartsworkshop.github.io/typed-firestore-odm/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/typed-firestore-odm) · [Note](https://blueheartsworkshop.github.io/notes/typed-firestore-odm.html) |
| **[typed-query-keys](https://github.com/BlueHeartsWorkShop/typed-query-keys)** | 크로스 Realm 정규화와 프리픽스 트리 무효화를 지원하는 TanStack Query 타입 안전 키 빌더<br/>Type-safe immutable literal-tuple query key builder for TanStack Query with cross-realm canonicalization & prefix-tree invalidation | [Docs](https://blueheartsworkshop.github.io/typed-query-keys/) · [npm](https://www.npmjs.com/package/typed-query-keys) · [Note](https://blueheartsworkshop.github.io/notes/typed-query-keys-canonicalization.html) |
| **[typed-topic-socket](https://github.com/BlueHeartsWorkShop/typed-topic-socket)** | 참조 카운팅 토픽 멀티플렉싱과 React StrictMode 대응을 갖춘 프레임워크 공용 Typed WebSocket<br/>Framework-agnostic typed WebSocket with ref-counted topic multiplexing, reconnection & React StrictMode resilience | [Docs](https://blueheartsworkshop.github.io/typed-topic-socket/) · [npm](https://www.npmjs.com/package/typed-topic-socket) · [Note](https://blueheartsworkshop.github.io/notes/typed-topic-socket-refcount.html) |
| **[vault-mem](https://github.com/BlueHeartsWorkShop/vault-mem)** | Markdown 볼트 + SQLite FTS5/벡터 하이브리드 검색 + MCP + 모니터 라이브러리<br/>Local-first LLM wiki & hybrid memory library (Markdown vault + SQLite FTS5/vector + MCP + Monitor) | [Docs](https://blueheartsworkshop.github.io/vault-mem/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/vault-mem) · [Note](https://blueheartsworkshop.github.io/notes/vault-mem-local-first.html) |

---

## Engineering Notes & Tech Blog / 엔지니어링 노트 · 기술 블로그

오픈소스 설계 과정과 실무 트러블슈팅을 정리한 엔지니어링 노트 **17편**을 공개하고 있습니다.

Architecture notes and engineering deep dives published at **[blueheartsworkshop.github.io](https://blueheartsworkshop.github.io)**:

### UI & Canvas Components
- [예약이 몰려도 카드가 안 찌그러지는 시간표 만들기](https://blueheartsworkshop.github.io/notes/elastic-timetable-layout.html) (`elastic-timetable`)
- [단순한 달력 하나 만들려다 15개 역법과 타임존을 만나기까지](https://blueheartsworkshop.github.io/notes/date-time-picker-calendars.html) (`date-time-picker`)
- [같은 밝기라는데 노랑은 눈부시고 파랑은 어두운 이유 — OKLCH 컬러 피커 만들기](https://blueheartsworkshop.github.io/notes/color-picker-oklch.html) (`color-picker`)
- [핀터레스트 격자에서 빈틈을 메워도 보던 사진은 제자리에](https://blueheartsworkshop.github.io/notes/masonry-layout-engine.html) (`masonry`)
- [캔버스 위에서 한글을 치면 왜 자꾸 글자가 꼬일까](https://blueheartsworkshop.github.io/notes/konva-editable-text-ime.html) (`konva-editable-text`)
- [FDI와 Universal이 공존하는 치과 차트를 2D부터 3D까지](https://blueheartsworkshop.github.io/notes/teeth-graph-dental-chart.html) (`teeth-graph`)
- [순수 Canvas로 만드는 마술봉 선택과 AI 인페인팅 마스크 파이프라인](https://blueheartsworkshop.github.io/notes/canvas-magic-wand-inpainting.html) (`canvas-magic-wand`)
- [임의 회전 이미지 안에서 벗어나지 않는 2D 카메라와 비파괴 크롭 기하학](https://blueheartsworkshop.github.io/notes/canvas-viewport-cropper-geometry.html) (`canvas-viewport-cropper`)
- [useState 지옥 없이 네이티브 `<dialog>` 위에 쌓는 Promise 기반 모달 스택](https://blueheartsworkshop.github.io/notes/react-promise-modal-dialog.html) (`react-promise-modal`)

### Architecture & TypeScript Core
- [비동기 커맨드 큐·트랜잭션 Undo·PDA 도구 스택이 꼬이지 않는 에디터 코어](https://blueheartsworkshop.github.io/notes/editor-command-core-architecture.html) (`editor-command-core`)
- [Firestore 꺼낼 때마다 타입 캐스팅하다 지쳐서 만든 ODM](https://blueheartsworkshop.github.io/notes/typed-firestore-odm.html) (`typed-firestore-odm`)
- [TanStack Query 키를 깨지지 않는 불변 리터럴 튜플로 설계하기](https://blueheartsworkshop.github.io/notes/typed-query-keys-canonicalization.html) (`typed-query-keys`)
- [참조 카운팅으로 중복 구독을 없앤 프레임워크 공용 Typed WebSocket](https://blueheartsworkshop.github.io/notes/typed-topic-socket-refcount.html) (`typed-topic-socket`)
- [의존성 0개로 React·Vue 3·Svelte 5·Web Components를 동시 지원하는 헤드리스 코어 패턴](https://blueheartsworkshop.github.io/notes/framework-agnostic-headless-core.html) (`cross-repo`)
- [레드팀 감사에서 실제로 터진 TypeScript 라이브러리 엣지 케이스 모음](https://blueheartsworkshop.github.io/notes/typescript-redteam-edge-cases.html) (`red-team`)

### Local-First & Developer Infrastructure
- [AI가 어제 한 결정을 기억하게 만드는 로컬 메모장](https://blueheartsworkshop.github.io/notes/vault-mem-local-first.html) (`vault-mem`)
- [NPM_TOKEN 없이 14개 패키지를 배포하는 npm OIDC Trusted Publishing 파이프라인](https://blueheartsworkshop.github.io/notes/npm-oidc-trusted-publishing.html) (`release-infra`)

---

## Tech Stack / 기술 스택

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,vue,svelte,tailwind,vite,playwright,sqlite,nodejs,rust,githubactions&perline=12" alt="Tech Stack" height="36"/>
</p>

## Maintainer & Contributing / 메인테이너 · 기여 안내

- Maintainer: **[@blueheart0](https://github.com/blueheart0)**
- Sponsor: **[GitHub Sponsors](https://github.com/sponsors/blueheart0)**
- [Contributing Guide / 기여 가이드](https://github.com/BlueHeartsWorkShop/.github/blob/main/CONTRIBUTING.md)
- [Security Policy / 보안 정책](https://github.com/BlueHeartsWorkShop/.github/blob/main/SECURITY.md)
- [Code of Conduct / 행동 강령](https://github.com/BlueHeartsWorkShop/.github/blob/main/CODE_OF_CONDUCT.md)
