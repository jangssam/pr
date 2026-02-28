# AI × 업무 생산성 전문가 — 개인 브랜딩 랜딩 페이지

> "AI 활용이 막막한 직장인에게 실무에 바로 적용 가능한 AI 협업 방법을 활용하여 업무 생산성을 극대화하고 창의적인 일에 집중하는 즐거움을 제공합니다."

---

## 프로젝트 개요

AI 업무 생산성 전문가를 위한 **개인 브랜딩 모바일 랜딩 페이지**입니다.  
순수 HTML / CSS / JS 단일 파일로 구성되어 별도 빌드 도구나 프레임워크 없이 바로 실행됩니다.

---

## 파일 구조

```
pr/
└── index.html   # 전체 페이지 (HTML + CSS + JS 통합)
```

---

## 페이지 구성

| 섹션 | 내용 |
|---|---|
| **Hero** | 아바타, 브랜드 배지, 메인 타이틀, 서브 문구, 커피챗 CTA 버튼 |
| **Overview** | 브랜드 소개 인용구 + 핵심 수치 카드 (3x 업무 속도 / No-code / 실전) |
| **콘텐츠 카드** | 3가지 주제 카드 (아이콘, 번호, 제목, 부제목, 설명, 태그) |
| **CTA** | 블루 그라데이션 배경 + 커피챗 신청 버튼 |
| **Footer** | 저작권 표시 |

### 콘텐츠 주제

1. **AI 워크 스마트** — 실전 AI 활용법 & 성공 사례
2. **AI 동료 만들기** — No-code / Low-code 업무 자동화
3. **AI로 데이터 인사이트 발견** — 데이터 분석 & 시각화

---

## 디자인 스펙

| 항목 | 값 |
|---|---|
| 기준 너비 | `max-width: 480px` (모바일 우선) |
| 포인트 컬러 | `#5B8DEF` (밝은 인디고 블루) |
| 배경 | `#FFFFFF` / 카드 `#F5F7FF` |
| 폰트 | Noto Sans KR (한글), Inter (영문) — Google Fonts CDN |
| 애니메이션 | 스크롤 fade-up (IntersectionObserver) |
| 외부 의존성 | Google Fonts CDN 외 없음 |

---

## 실행 방법

### 방법 1 — Python 로컬 서버 (권장)

```bash
python -m http.server 3000 --directory "경로/pr"
```

브라우저에서 `http://localhost:3000` 접속

### 방법 2 — 파일 직접 열기

`index.html` 파일을 브라우저로 바로 열기

---

## 커피챗 링크 변경

현재 커피챗 버튼은 아래 구글 폼으로 연결됩니다.

```
https://forms.gle/PWNWHk3VHkojwTJf8
```

링크를 변경하려면 `index.html`에서 아래 두 곳의 `href` 값을 수정하세요.

```html
<!-- Hero 버튼 -->
<a href="https://forms.gle/PWNWHk3VHkojwTJf8" ...>☕ 커피챗 신청하기</a>

<!-- CTA 섹션 버튼 -->
<a href="https://forms.gle/PWNWHk3VHkojwTJf8" ...>☕ 커피챗 신청하기</a>
```

---

## 콘텐츠 수정 가이드

| 수정 항목 | 위치 (`index.html`) |
|---|---|
| 이름 / 직함 | `<h1 class="hero-name">` |
| 소개 문구 | `<div class="overview-quote">` |
| 카드 내용 | `<div class="topic-card">` × 3 |
| 커피챗 링크 | `href="..."` × 2 |
| 저작권 연도 | `<footer>` 내 `© 2026` |
