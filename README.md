# AI실무연구소 — 개인 브랜딩 랜딩 페이지

AI가 막막한 직장인을 위한 실무 AI 파트너 소개 페이지입니다.

## 실행 방법

별도 설치 없이 `index.html`을 브라우저에서 바로 열면 됩니다.

```bash
# 로컬 서버로 실행 (선택)
npx serve .
# 또는
python3 -m http.server 8080
```

## 파일 구조

```
personal-branding/
├── index.html   # 전체 페이지 (HTML + CSS + JS 단일 파일)
├── plan.md      # 구현 계획서
└── README.md    # 이 파일
```

## 섹션 구성

| 섹션 | 내용 |
|---|---|
| Header | 스티키 글래스 네비게이션 |
| Hero | 브랜드 타이틀 + CTA 버튼 |
| Problem | 직장인 공감 포인트 3가지 |
| Pillars | 3가지 핵심 주제 카드 |
| CTA | 커피챗 신청 버튼 |
| Footer | 미니멀 푸터 |

## 커피챗 링크 설정

`index.html`에서 아래 부분을 실제 Google Form URL로 교체하세요.

```html
<a href="https://forms.gle/CkbooKAvRtJV6ggD9" ...>
```

## 3가지 핵심 주제

1. **AI 워크 스마트** — 실전 AI 활용법 & 성공 사례
2. **AI 동료 만들기** — No-code/Low-code 업무 자동화
3. **AI로 데이터 인사이트 발견** — 데이터 분석 & 시각화
