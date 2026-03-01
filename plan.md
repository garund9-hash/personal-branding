# 개인 브랜딩 모바일 랜딩 페이지 구현 계획

## Context

AI 활용이 막막한 직장인을 타겟으로 한 개인 브랜딩 랜딩 페이지.
실무에 바로 적용 가능한 AI 협업법을 소개하고, 커피챗 신청으로 전환하는 것이 목표.
HTML/CSS/JS 단일 파일로 구현하며, 모바일 퍼스트 밝은 톤 UI를 사용한다.

---

## 파일 구조

```
/home/garund9/projects/personal-branding/
└── index.html   (HTML + 내장 <style> + 내장 <script>)
```

단일 파일로 구성 — 빌드 툴 불필요, GitHub Pages 등에 바로 배포 가능.

---

## 색상 팔레트

| 역할 | 색상 | HEX |
|---|---|---|
| 배경 | 오프화이트 | `#F8F9FF` |
| 카드 표면 | 화이트 | `#FFFFFF` |
| 그라디언트 시작 | 소프트 인디고 | `#6C63FF` |
| 그라디언트 끝 | 밝은 틸 | `#43C6AC` |
| CTA 버튼 | 비비드 바이올렛 | `#7B61FF` |
| 주제 1 액센트 | 스카이 블루 | `#60A5FA` |
| 주제 2 액센트 | 민트 그린 | `#34D399` |
| 주제 3 액센트 | 소프트 코랄 | `#F472B6` |
| 본문 텍스트 | 다크 슬레이트 | `#1E2340` |
| 보조 텍스트 | 쿨 그레이 | `#6B7280` |

---

## 타이포그래피

- Google Fonts: `Noto Sans KR` (한글 헤딩, 400/700/900) + `Inter` (UI/바디, 400/500/600)

---

## 섹션 구조 및 레이아웃

```
[HEADER]   유리 효과 스티키 네비게이션 (backdrop-filter: blur)
[HERO]     그라디언트 배경, 흰색 텍스트, 블롭 데코레이션, CTA 버튼
[PROBLEM]  공감 포인트 3개 + 해결책 강조 블록 (그라디언트 테두리)
[PILLARS]  3개 카드 (주제별 색상 액센트 바, 불릿 포인트, 호버 효과)
[CTA]      커피챗 신청 카드 (Google Form 플레이스홀더 링크)
[FOOTER]   미니멀 다크 푸터
```

### 각 섹션 상세

**Header**
- `position: sticky`, glassmorphism (`rgba(255,255,255,0.85)` + `backdrop-filter: blur(12px)`)
- 스크롤 시 그림자 추가 (JS로 `.scrolled` 클래스 토글)

**Hero**
- 배경: `linear-gradient(135deg, #6C63FF, #43C6AC)`
- 타이틀 + 서브타이틀 + 뱃지 행 (실무 바로 적용 / No-code 자동화 / 데이터 인사이트)
- 애니메이션 블롭 장식 (`border-radius` morph 키프레임)
- CTA: `#pillars`로 부드럽게 스크롤 이동

**Problem**
- 고민 3가지: 아이콘 + 텍스트 카드 (각각 다른 왼쪽 테두리 색상 — 블루/그린/핑크)
- 해결책 블록: 그라디언트 테두리 강조 박스

**Pillars (3 cards)**
- 주제 1 — AI 워크 스마트: 스카이 블루 액센트, 🚀 아이콘
- 주제 2 — AI 동료 만들기: 민트 그린 액센트, ⚙️ 아이콘
- 주제 3 — AI로 데이터 인사이트 발견: 코랄 액센트, 📊 아이콘
- 각 카드: 상단 액센트 바 + 태그 + 제목 + 설명 + 불릿 3개
- 호버: `translateY(-4px)` + 더 깊은 그림자
- 스크롤 스태거 애니메이션 (0.15s 딜레이 간격)

**CTA**
- 그라디언트 테두리 카드, 커피챗 소개 (30분 무료 온라인 1:1)
- 버튼: `href="https://forms.google.com/PLACEHOLDER"` (추후 실제 링크로 교체)
- "무료로 진행됩니다 · 부담 없이 신청하세요" 안내 문구

---

## CSS 핵심 기법

```css
/* 그라디언트 테두리 */
.gradient-border {
  border: 2px solid transparent;
  background: linear-gradient(white, white) padding-box,
              linear-gradient(135deg, #6C63FF, #43C6AC) border-box;
}

/* 스크롤 애니메이션 초기 상태 */
.animate-section, .animate-card {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.animate-section.is-visible, .animate-card.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* 카드 스태거 */
.animate-card:nth-child(2) { transition-delay: 0.15s; }
.animate-card:nth-child(3) { transition-delay: 0.30s; }
```

---

## JavaScript 기능 (3가지)

1. **IntersectionObserver**: `.animate-section`, `.animate-card` → 뷰포트 진입 시 `.is-visible` 클래스 추가 (1회만 실행)
2. **스크롤 헤더 그림자**: `window.scroll` 이벤트 → 16px 이상 스크롤 시 `.scrolled` 클래스 토글
3. **부드러운 스크롤**: `a[href^="#"]` 클릭 시 `scrollIntoView({ behavior: 'smooth' })`

---

## 커피챗 링크 교체

`index.html` 내 아래 부분을 실제 구글 폼 URL로 교체:

```html
<!-- TODO: 구글 폼 링크로 교체하세요 -->
<a href="https://forms.google.com/PLACEHOLDER" ...>
```

---

## 검증 방법

1. `index.html`을 브라우저에서 직접 열기 (`file://` 또는 로컬 서버)
2. 모바일 에뮬레이션 (크롬 DevTools → iPhone 12 Pro, 390px)
3. 스크롤 시 섹션 페이드인 애니메이션 확인
4. 커피챗 버튼 클릭 시 새 탭에서 링크 열림 확인
5. 헤더 스티키 + 글래스 효과 확인
6. 카드 호버 효과 (데스크탑) 확인
