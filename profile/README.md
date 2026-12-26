<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BlueHeartsWorkShop/.github/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/BlueHeartsWorkShop/.github/main/assets/banner-light.svg" alt="BlueHearts WorkShop" width="100%">
</picture>

<p align="center">
  <a href="https://blueheartsworkshop.github.io"><img src="https://img.shields.io/badge/Tech%20Blog-0284c7?style=flat-square&logo=githubpages&logoColor=white" alt="Tech Blog"/></a>
  <a href="https://github.com/BlueHeartsWorkShop"><img src="https://img.shields.io/badge/GitHub-BlueHeartsWorkShop-0f172a?style=flat-square&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://www.npmjs.com/org/blueheartsworkshop"><img src="https://img.shields.io/badge/npm-%40blueheartsworkshop-0f172a?style=flat-square&logo=npm&logoColor=white" alt="npm"/></a>
  <img src="https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=38bdf8" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/License-MIT-0f172a?style=flat-square" alt="MIT License"/>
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
| **[konva-editable-text](https://github.com/BlueHeartsWorkShop/konva-editable-text)** | IME 대응 인라인 에디터·터치 제스처·Undo/Redo를 갖춘 Konva 텍스트 편집 라이브러리<br/>Editable Konva text with an IME-aware inline editor, native Pointer Events touch gestures & undo/redo | [Demo](https://blueheartsworkshop.github.io/konva-editable-text/) |
| **[elastic-timetable](https://github.com/BlueHeartsWorkShop/elastic-timetable)** | 겹치는 예약을 찌그러뜨리지 않고 탄력적으로 쌓는 멀티 프레임워크 타임테이블<br/>Elastic-row timetable for React, Vue 3, Svelte 5 & Web Components | [Demo](https://blueheartsworkshop.github.io/elastic-timetable/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/elastic-timetable-react) |
| **[color-picker](https://github.com/BlueHeartsWorkShop/color-picker)** | 프레임워크 무관 코어 + React·Vue 3·Svelte 컬러 피커 툴킷 (OKLCH·WCAG·EyeDropper·RTL)<br/>shadcn-style color picker toolkit with framework-agnostic core | [Demo](https://blueheartsworkshop.github.io/color-picker/) · [npm](https://www.npmjs.com/package/@blueheart0/color-picker-react) |
| **[date-time-picker](https://github.com/BlueHeartsWorkShop/date-time-picker)** | shadcn/ui · Tailwind CSS v4 · Radix UI 기반 React 날짜·시간 선택 컴포넌트 (15종 달력 · `quickJump` · 휠 시간 선택 · 다중 날짜 · 무의존성 코어 & WC/Vue/Svelte 어댑터)<br/>Accessible date & time picker for React with 15 calendar systems, quick-jump, wheel time picker, multi-date selection, and a zero-dependency core with WC/Vue/Svelte adapters | [Demo](https://blueheartsworkshop.github.io/date-time-picker/) · [npm](https://www.npmjs.com/package/@blueheartsworkshop/date-time-picker) |
| **[svelte-masonry](https://github.com/BlueHeartsWorkShop/svelte-masonry)** | 스크롤 위치 보존·네이티브 CSS 향상·DOM 가상화를 지원하는 Svelte 5 반응형 메이슨리<br/>Responsive masonry for Svelte 5 with scroll preservation & framework-agnostic core | [Demo](https://blueheartsworkshop.github.io/svelte-masonry/) |
| **[vault-mem](https://github.com/BlueHeartsWorkShop/vault-mem)** | Markdown 볼트 + SQLite FTS5/벡터 하이브리드 검색 + MCP + 모니터 라이브러리<br/>Local-first LLM wiki & hybrid memory library | [npm](https://www.npmjs.com/package/@blueheartsworkshop/vault-mem) · [Monitor](https://www.npmjs.com/package/@blueheartsworkshop/vault-mem-monitor) |

---

## Tech Blog & Case Studies / 기술 블로그 · 사례 소개

오픈소스 설계 과정, IME/접근성/가상화 트러블슈팅, 실무 사례를 연재할 기술 블로그 허브입니다.

Architecture notes, edge-case deep dives, and open-source case studies will be published at our workshop hub:

👉 **[https://blueheartsworkshop.github.io](https://blueheartsworkshop.github.io)**

---

## Tech Stack / 기술 스택

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,vue,svelte,tailwind,vite,playwright,sqlite,nodejs,rust,githubactions&perline=12" alt="Tech Stack" height="36"/>
</p>

## Maintainer & Contributing / 메인테이너 · 기여 안내

- Maintainer: **[@blueheart0](https://github.com/blueheart0)**
- [Contributing Guide / 기여 가이드](https://github.com/BlueHeartsWorkShop/.github/blob/main/CONTRIBUTING.md)
- [Security Policy / 보안 정책](https://github.com/BlueHeartsWorkShop/.github/blob/main/SECURITY.md)
- [Code of Conduct / 행동 강령](https://github.com/BlueHeartsWorkShop/.github/blob/main/CODE_OF_CONDUCT.md)
