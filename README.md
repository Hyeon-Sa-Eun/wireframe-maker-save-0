# biz-wireframe-maker

기능내역서(구글 시트)의 화면 정의와 디자인 시스템(JSON) 토큰을 읽어, **화면 단위 와이어프레임**을 Figma에 자동 생성하는 Claude Code 플러그인입니다.

## 포함된 스킬

- **wireframe-maker** — 기능내역서 → Figma 와이어프레임 생성
  - 시트 = "무엇을 그릴지"(요소·동작)의 SSOT
  - 디자인 시스템 = "어떻게 보일지"(색·타이포·간격)의 기준

## 트리거

다음과 같은 표현을 사용하면 스킬이 자동으로 동작합니다:
`기능내역서`, `기능정의서`, `화면 설계서`, `와이어프레임`, `wireframe`, `screen_id`,
"화면을 figma로 그려", "시트로 화면 만들기", "이 행/화면을 와이어프레임으로", "모바일/PC 화면 그려줘" 등.

## 설치

이 플러그인을 마켓플레이스에 추가하거나, 로컬 플러그인 디렉터리로 로드해 사용합니다.

## 구조

```
biz-wireframe-maker/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── wireframe-maker/
│       ├── SKILL.md
│       └── references/
│           ├── sheet-extraction.md
│           ├── design-system.md       # design_tokens.json 적용 가이드
│           ├── design_tokens.json      # 번들된 디자인 시스템 토큰 (W3C DTCG)
│           └── figma-build.md
└── README.md
```

## 출력 위치 (고정)

와이어프레임은 기본적으로 Figma 파일 **`p620_1차_테스트용`**(fileKey `0jyom58R06lyjx4p05yXBH`)의 **`와이어프레임 생성`** 페이지에 생성됩니다. 사용자가 다른 Figma 링크/페이지를 명시하면 그 위치가 우선합니다.
