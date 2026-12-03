# design-site-skills

AI가 만든 티가 나지 않는 웹사이트를 만들기 위한 **무료 로컬 디자인 스킬** 묶음입니다. 유료 API나 결제는 필요 없습니다.

A pack of **free, local design skills** for websites that do not look AI-generated. No paid APIs and no payment are required.

작성: 신성진 (Work by AX / CDSA). 원작 스킬의 내용과 라이선스는 각 업스트림 저장소에 따릅니다.

이 저장소의 원작 오케스트레이터는 `skills/design-site`입니다. 나머지 폴더는 업스트림 스킬을 그대로 가져온 복사본이며, 각 폴더의 `LICENSE`와 `ATTRIBUTION.md`를 함께 두었습니다.

---

## 한국어

### 들어 있는 스킬

| 폴더 | 역할 | 업스트림 | 라이선스 |
|---|---|---|---|
| `design-site` | 웹사이트 제작 순서(오케스트레이터). 이 저장소의 원작 | 이 저장소 | MIT |
| `hallmark` | 테마, 반-슬롭 기준, `sloplint` 정적 검사 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) (`skills/hallmark`, `04977e15f3dfd6ee4b74c887dac3eb52665d6c92`) | MIT |
| `design-taste-frontend` | 업종에 맞는 아트 디렉션 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (`skills/taste-skill`, `952435f63acece7d2fcb4b4d3c1786c1c43603e0`) | MIT |
| `ui-ux-pro-max` | 팔레트·서체 로컬 검색 (Basic) | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (`.claude/skills/ui-ux-pro-max`, `eceaaca451febd5d6928f7edde90809ad20d7831`) | MIT |
| `better-typography` 등 8개 | 타이포, 간격, 그림자, 모션, 접근성 등 다듬기 | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (`672ae44ace6aaed65b86cbb1e2fd6fbea0e79578`) | MIT |
| `diagram-design` | HTML/SVG 도식 (선택) | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) (`skills/diagram-design`, `8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6`) | MIT |
| `frontend-slides` | HTML 프레젠테이션 (선택) | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) (`9906a34d640d2111f724544cbc50f7f130569ae1`) | MIT |

Jakub의 `better-*` 8개: `better-accessibility`, `better-colors`, `better-interface`, `better-layout`, `better-motion`, `better-typography`, `better-ui`, `better-writing`.

`design-taste-frontend`에서는 용량을 줄이기 위해 업스트림의 데모·스톡 사진 폴더와 `assets/objects` 아래 이미지 파일은 넣지 않았습니다. 목록은 해당 폴더의 `ATTRIBUTION.md`에 있습니다. 전체 에셋은 업스트림 저장소에서 볼 수 있습니다.

### 넣지 않은 것

아래는 이 팩에 넣지 않았습니다.

- [Scroll World](https://github.com/oso95/scroll-world) — 영상 생성에 유료 API가 필요합니다.
- [Google Stitch Skills](https://github.com/google-labs-code/stitch-skills) — Stitch API 키가 필요합니다.
- [AI Website Cloner](https://github.com/JCodesMore/ai-website-cloner-template) — 다른 사이트를 복제하는 도구라 약관·저작권 문제가 있습니다.
- [Archify](https://github.com/tt-a1i/archify) — 라이선스(Apache-2.0)는 재배포를 허용하지만, Diagram Design과 겹치고 용량이 커서 제외했습니다.

UI/UX Pro Max는 공개된 **Basic**(MIT)만 넣었습니다. 업스트림이 따로 안내하는 Premium 기능은 포함하지 않았습니다.

### 설치

같은 이름 폴더가 이미 있으면 덮어쓰지 마세요.

#### Claude Code (`~/.claude/skills`)

Windows PowerShell:

```powershell
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git "$env:TEMP\design-site-skills"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Get-ChildItem "$env:TEMP\design-site-skills\skills" | ForEach-Object {
  $target = Join-Path "$HOME\.claude\skills" $_.Name
  if (Test-Path $target) { Write-Host "skip exists: $($_.Name)" } else { Copy-Item -Recurse $_.FullName $target }
}
```

macOS / Linux:

```bash
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git /tmp/design-site-skills
mkdir -p ~/.claude/skills
for d in /tmp/design-site-skills/skills/*; do
  name=$(basename "$d")
  if [ -e "$HOME/.claude/skills/$name" ]; then echo "skip exists: $name"; else cp -R "$d" "$HOME/.claude/skills/$name"; fi
done
```

#### Codex 및 공용 에이전트 (`~/.agents/skills`)

Windows PowerShell에서는 위의 명령에서 `$HOME\.claude\skills`를 `$HOME\.agents\skills`로 바꾸면 됩니다.

macOS / Linux:

```bash
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git /tmp/design-site-skills
mkdir -p ~/.agents/skills
for d in /tmp/design-site-skills/skills/*; do
  name=$(basename "$d")
  if [ -e "$HOME/.agents/skills/$name" ]; then echo "skip exists: $name"; else cp -R "$d" "$HOME/.agents/skills/$name"; fi
done
```

#### Cursor

프로젝트 안 `.cursor/skills` 또는 사용자 폴더 `~/.cursor/skills`에 같은 방식으로 복사하면 됩니다.

Windows PowerShell 예 (현재 프로젝트):

```powershell
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git "$env:TEMP\design-site-skills"
New-Item -ItemType Directory -Force ".\.cursor\skills" | Out-Null
Get-ChildItem "$env:TEMP\design-site-skills\skills" | ForEach-Object {
  $target = Join-Path ".\.cursor\skills" $_.Name
  if (Test-Path $target) { Write-Host "skip exists: $($_.Name)" } else { Copy-Item -Recurse $_.FullName $target }
}
```

macOS / Linux 예 (현재 프로젝트):

```bash
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git /tmp/design-site-skills
mkdir -p .cursor/skills
for d in /tmp/design-site-skills/skills/*; do
  name=$(basename "$d")
  if [ -e ".cursor/skills/$name" ]; then echo "skip exists: $name"; else cp -R "$d" ".cursor/skills/$name"; fi
done
```

### 사용 예시

에이전트에게 이렇게 요청하면 됩니다.

```
이 회사 소개 랜딩 페이지를 design-site 스킬 흐름으로 만들어 줘.
대상은 서울의 소규모 컨설팅 팀이고, 사진 원본은 /images에 있어.
가짜 후기나 숫자는 넣지 마.
```

흐름은 `skills/design-site/SKILL.md`에 있습니다. Taste 또는 Hallmark로 방향을 잡고, 히어로를 먼저 만들고, UI/UX Pro Max 로컬 검색으로 색과 서체를 고르고, Jakub 규칙으로 다듬고, Hallmark `sloplint`로 정적 검사한 뒤, 브라우저가 있으면 데스크톱·모바일 화면을 확인합니다.

### 라이선스

원작(`skills/design-site`와 루트 문서)은 MIT입니다. 가져온 스킬은 각 폴더의 라이선스를 유지합니다. 자세한 내용은 [LICENSE](LICENSE)와 [NOTICE](NOTICE)를 보세요.

---

## English

### What’s inside

| Folder | Role | Upstream | License |
|---|---|---|---|
| `design-site` | Orchestrator for building a site (original to this repo) | this repository | MIT |
| `hallmark` | Themes, anti-slop floor, `sloplint` static check | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) (`skills/hallmark`, `04977e15f3dfd6ee4b74c887dac3eb52665d6c92`) | MIT |
| `design-taste-frontend` | Art direction by business type | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (`skills/taste-skill`, `952435f63acece7d2fcb4b4d3c1786c1c43603e0`) | MIT |
| `ui-ux-pro-max` | Local palette and type search (Basic) | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (`.claude/skills/ui-ux-pro-max`, `eceaaca451febd5d6928f7edde90809ad20d7831`) | MIT |
| eight `better-*` skills | Typography, spacing, shadows, motion, accessibility | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (`672ae44ace6aaed65b86cbb1e2fd6fbea0e79578`) | MIT |
| `diagram-design` | HTML/SVG diagrams (optional) | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) (`skills/diagram-design`, `8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6`) | MIT |
| `frontend-slides` | HTML presentations (optional) | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) (`9906a34d640d2111f724544cbc50f7f130569ae1`) | MIT |

The eight Jakub skills are `better-accessibility`, `better-colors`, `better-interface`, `better-layout`, `better-motion`, `better-typography`, `better-ui`, and `better-writing`.

In `design-taste-frontend`, demo and stock photo folders and image files under `assets/objects` were omitted to keep the pack small. See that folder’s `ATTRIBUTION.md`. The full assets are in the upstream repository.

### Not included

- [Scroll World](https://github.com/oso95/scroll-world) — video generation needs a paid API.
- [Google Stitch Skills](https://github.com/google-labs-code/stitch-skills) — requires a Stitch API key.
- [AI Website Cloner](https://github.com/JCodesMore/ai-website-cloner-template) — clones third-party sites; terms and copyright risk.
- [Archify](https://github.com/tt-a1i/archify) — Apache-2.0 would allow redistribution, but it overlaps Diagram Design and is large, so it was left out.

Only the public **Basic** (MIT) UI/UX Pro Max skill is included. Upstream Premium features are not bundled.

### Install

Do not overwrite a folder that already exists.

#### Claude Code (`~/.claude/skills`)

Windows PowerShell:

```powershell
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git "$env:TEMP\design-site-skills"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Get-ChildItem "$env:TEMP\design-site-skills\skills" | ForEach-Object {
  $target = Join-Path "$HOME\.claude\skills" $_.Name
  if (Test-Path $target) { Write-Host "skip exists: $($_.Name)" } else { Copy-Item -Recurse $_.FullName $target }
}
```

macOS / Linux:

```bash
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git /tmp/design-site-skills
mkdir -p ~/.claude/skills
for d in /tmp/design-site-skills/skills/*; do
  name=$(basename "$d")
  if [ -e "$HOME/.claude/skills/$name" ]; then echo "skip exists: $name"; else cp -R "$d" "$HOME/.claude/skills/$name"; fi
done
```

#### Codex and shared agents (`~/.agents/skills`)

On Windows PowerShell, use the same commands with `$HOME\.agents\skills` instead of `$HOME\.claude\skills`.

macOS / Linux:

```bash
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git /tmp/design-site-skills
mkdir -p ~/.agents/skills
for d in /tmp/design-site-skills/skills/*; do
  name=$(basename "$d")
  if [ -e "$HOME/.agents/skills/$name" ]; then echo "skip exists: $name"; else cp -R "$d" "$HOME/.agents/skills/$name"; fi
done
```

#### Cursor

Copy the same skill folders into the project’s `.cursor/skills` or into `~/.cursor/skills`.

Windows PowerShell (current project):

```powershell
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git "$env:TEMP\design-site-skills"
New-Item -ItemType Directory -Force ".\.cursor\skills" | Out-Null
Get-ChildItem "$env:TEMP\design-site-skills\skills" | ForEach-Object {
  $target = Join-Path ".\.cursor\skills" $_.Name
  if (Test-Path $target) { Write-Host "skip exists: $($_.Name)" } else { Copy-Item -Recurse $_.FullName $target }
}
```

macOS / Linux (current project):

```bash
git clone --depth 1 https://github.com/cdsassj00/design-site-skills.git /tmp/design-site-skills
mkdir -p .cursor/skills
for d in /tmp/design-site-skills/skills/*; do
  name=$(basename "$d")
  if [ -e ".cursor/skills/$name" ]; then echo "skip exists: $name"; else cp -R "$d" ".cursor/skills/$name"; fi
done
```

### Example prompt

```
Build a company landing page using the design-site skill flow.
The audience is a small consulting team in Seoul. Real photos are in /images.
Do not add fake testimonials or metrics.
```

The flow is in `skills/design-site/SKILL.md`: pick a direction with Taste or Hallmark, build the hero first, choose palette and type with the UI/UX Pro Max local search, polish with Jakub’s rules, run Hallmark `sloplint` statically, and take desktop and mobile screenshots if a browser is available.

### License

Original work (`skills/design-site` and the root docs) is MIT. Vendored skills keep the licenses in their own folders. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
