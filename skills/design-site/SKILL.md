---
name: design-site
description: "웹사이트가 AI가 만든 티가 나지 않게 만들거나 다듬을 때 사용한다. Use when building or redesigning a website or landing page so it does not look AI-generated. Orchestrates Taste or Hallmark for direction, UI/UX Pro Max local search for palette and type, Jakub better-* for typography, spacing, shadows, motion and accessibility, then Hallmark sloplint as a static check. No paid APIs. Also use when the user says design-site, 랜딩, or AI 티."
---

# design-site

신성진(Work by AX / CDSA)이 묶은 웹사이트 제작 오케스트레이터다. 이 팩에 들어 있는 무료 로컬 스킬만 쓰고, 유료 API나 결제가 필요한 도구는 쓰지 않는다.

An orchestrator for websites that do not look AI-made. Use only the free local skills in this pack. Do not call paid APIs.

Sibling skills live next to this folder (`skills/<name>/`). If the pack was copied into `~/.claude/skills` or `~/.agents/skills`, those same folder names are the skill directories.

## When to use / 언제 쓰나

- 새 마케팅 사이트, 랜딩, 회사·제품 소개 페이지를 만들 때
- 이미 있는 페이지가 평범하거나, 템플릿 같거나, “AI 티”가 난다고 할 때
- Building or redesigning a marketing site, landing page, or company/product page
- The user says the page looks generic, templated, or AI-generated

## Steps / 순서

Follow this order. Do not skip ahead to polish or lint before a direction and a hero exist.

### 1. Read the project / 프로젝트를 읽는다

- 누구를 위한 페이지인지, 무엇을 제안하는지, 제약, 기존 브랜드, 쓸 수 있는 실제 자료를 확인한다.
- Read audience, offer, constraints, existing brand, and real assets.
- 없는 후기, 수치, 고객 로고, 수상 이력을 지어내지 않는다. Do not invent testimonials, metrics, client logos, or awards.

### 2. Pick a direction / 방향을 고른다

- 업종과 아트 디렉션이 중요하면 **Taste** (`design-taste-frontend`)를 먼저 읽는다. 회사, 카페, 스튜디오, SaaS처럼 사업 유형에 맞는 한 가지 방향을 고른다.
- 이름 있는 테마와 반-슬롭 하한이 필요하면 **Hallmark** (`hallmark`)의 테마와 규칙을 쓴다.
- Prefer Taste for art direction tied to the business type. Use Hallmark when you need a named theme and a hard anti-slop floor.
- 한 페이지에 여러 테마를 섞지 않는다. One direction only.

### 3. Hero first / 히어로부터 만든다

- 내비게이션과 히어로만 먼저 만들고, 그다음 나머지 섹션을 만든다.
- Build the nav and hero first, then the rest of the page.
- 사진은 실제 사진을 쓰고, 출처를 적는다. Real photographs, with credits.
- 고객 사진이 없으면 라이선스가 분명한 대체 사진을 출처와 함께 쓰거나, 타이포 히어로로 간다. 그 사업장의 사진을 가짜로 만들지 않는다.
- If there is no client photo, use a clearly credited licensed stand-in, or a typographic hero. Do not fake a photo of the business.

### 4. Palette and type / 색과 서체를 고른다

- **UI/UX Pro Max** 로컬 검색만 쓴다. 네트워크나 유료 CLI가 필요 없다. Python 3 표준 라이브러리면 된다.
- Run the local search from the `ui-ux-pro-max` skill directory (or pass an absolute path to the script). If `python` is missing, try `python3`, then `py -3`.

```bash
python ../ui-ux-pro-max/scripts/search.py "<query>" --domain style
python ../ui-ux-pro-max/scripts/search.py "<query>" --domain typography
python ../ui-ux-pro-max/scripts/search.py "<query>" --domain color
```

- 검색 결과에서 팔레트와 서체 쌍을 고르고, 페이지에 그 토큰만 쓴다. Pick a palette and a type pairing from the results and stick to those tokens.

### 5. Polish with Jakub / Jakub 규칙으로 다듬는다

Read and apply the measurable rules in the `better-*` skills. Give concrete values, not “좀 더 세련되게”.

- `better-typography` — 자간, 행간, 위계, 줄바꿈
- `better-layout` — 간격, 그룹, 정렬, 반응형
- `better-ui` — 그림자, 면, 아이콘, 반지름
- `better-motion` — 지속 시간, 이징, 줄일 수 있는 움직임
- `better-accessibility` — 대비율, 포커스, 히트 영역, 키보드, 시맨틱 마크업
- Optional: `better-colors`, `better-writing`, `better-interface` when color tokens or copy or a full review is needed

### 6. Static sloplint / 정적 검사

Hallmark `sloplint`를 **정적 모드**로 실행한다. 이 단계에서는 `--render`를 기본으로 쓰지 않는다.

```bash
node ../hallmark/scripts/sloplint.mjs <file-or-directory>
```

- `FAIL`은 모두 고친 뒤 다시 실행한다. Fix every `FAIL` and re-run until clean.
- `REFLEX`는 고치거나, 왜 남기는지 짧게 적는다.

### 7. Screenshot check, if a browser is available / 브라우저가 있으면 화면을 본다

- 데스크톱과 모바일 너비로 본다. 예: 1440px, 390px.
- Check desktop and mobile widths, for example 1440 and 390.
- Node와 Chrome/Edge/Chromium이 있을 때만 Hallmark `sloplint --render`나 Taste 게이트를 쓸 수 있다. 없으면 정적 검사에서 멈추고, 화면 확인은 못 했다고 말한다.
- Only if Node and a browser are available may you add Hallmark `--render` or the Taste gate. If they are not, stop after the static check and say that screenshots were not taken.

## Rules / 규칙

- 가짜 후기, 가짜 수치, 가짜 로고, 가짜 언론 인용을 넣지 않는다. No fake testimonials, metrics, logos, or press quotes.
- 사진은 실제 자료를 쓰고 크레딧을 적는다(촬영자, 출처, 라이선스). Real photos with credits.
- 유료 API, 유료 이미지 생성, 필수 클라우드 계정을 요구하지 않는다. No paid APIs.
- 한국어 타이포그래피 / Korean typography (free fonts only; check each font’s license):
  - 본문·제목에 Pretendard, Pretendard GOV, Noto Sans KR, IBM Plex Sans KR, SUIT처럼 무료로 쓸 수 있는 한글 서체를 쓴다.
  - `word-break: keep-all`로 단어 중간에서 한글이 쪼개지지 않게 한다.
  - 한글 본문 행간은 대략 1.6–1.75. Hangul body line-height is taller than typical English body text.
  - 한글이 있는 텍스트에 라틴 전용 웹폰트만 쓰지 않는다. Do not set a Latin-only webfont on Korean text.
  - 영어 본문용 자간을 한글 본문에 그대로 적용하지 않는다. Do not apply English-style letter-spacing to Hangul body copy.

## Optional companions / 선택 스킬

- `diagram-design` — 페이지 안의 HTML/SVG 도식. Diagrams in the page, not the page layout itself.
- `frontend-slides` — HTML 프레젠테이션. HTML slide decks, not marketing-site layout.

These are optional. Do not pull them in for an ordinary landing page unless the brief asks for a diagram or a deck.
