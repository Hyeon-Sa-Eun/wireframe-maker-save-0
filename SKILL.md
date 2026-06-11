---
name: wireframe-maker
description: >
  기능내역서(구글 시트)와 디자인 시스템(JSON)을 파악해 Figma 와이어프레임을 자동 생성한다.
  Generates Figma wireframes from a 기능내역서/기능정의서 (Google Sheet feature spec) and a design-system token JSON.
  사용자가 "기능내역서", "기능정의서", "화면 설계서", "와이어프레임", "wireframe", "screen_id", "화면을 figma로 그려",
  "시트로 화면 만들기", "이 행/화면을 와이어프레임으로", "모바일/PC 화면 그려줘" 등을 언급하거나,
  구글 시트의 특정 행·화면을 Figma로 그려 달라고 하면 — 명시적으로 "스킬"을 말하지 않아도 — 반드시 이 스킬을 사용한다.
  디자인 시스템 토큰(brand_a 등)을 적용해 화면을 그릴 때도 사용한다.
---

# wireframe_maker — 기능내역서 → Figma 와이어프레임 생성

기능내역서(구글 시트)의 화면 정의와 디자인 시스템(JSON) 토큰을 읽어, **화면 단위 와이어프레임**을 Figma에 만든다.
시트는 "무엇을 그릴지"(요소·동작)의 출처(SSOT), 디자인 시스템은 "어떻게 보일지"(색·타이포·간격)의 기준이다.

## 전체 흐름

```
1) 사전 점검   → 연결(Drive/Figma/Chrome)·인증 확인, 범위 확정
2) 입력 A 읽기 → 기능내역서 시트에서 대상 행/화면 추출  (references/sheet-extraction.md)
3) 입력 B 읽기 → 디자인 시스템 토큰 파악                  (references/design-system.md)
4) 화면 구조화 → screen_id로 화면 그룹핑, 2Depth로 영역 분할
5) Figma 생성  → auto-layout으로 증분 생성, 토큰 적용     (references/figma-build.md)
6) 검증        → 스크린샷으로 누락·깨짐·겹침 점검 후 링크 전달
```

각 단계의 상세 절차·코드 스니펫은 `references/`에 있다. **시작 전에 세 레퍼런스를 먼저 읽어라.**

---

## 1. 사전 점검 (작업 시작 전)

작업 전에 `AskUserQuestion`으로 **범위**(어떤 시트·어떤 행/화면)와 **플랫폼**(모바일/PC)을 확정한다. **출력 위치는 아래 고정 위치를 기본값으로 한다**(사용자가 다른 Figma 링크를 명시하면 그것을 우선). 그리고 다음 연결을 확인한다.

- **Google Drive** — 기능내역서 시트 접근. 미연결 시 커넥터 연결 안내.
- **Figma(MCP)** — `whoami`로 로그인 계정 확인. 미인증이면 OAuth(`authenticate` → 사용자가 브라우저 로그인 → 콜백 URL을 `complete_authentication`에 전달). 로컬 콜백 페이지의 "This site can't be reached"는 정상 — 주소창 전체 URL을 받으면 된다. 인증 상태가 턴 사이 유실되면 **설정 → Connectors**에서 직접 연결하도록 안내.
- **Claude in Chrome** — 시트 CSV를 인증 세션으로 읽는 데 사용. `list_connected_browsers`로 확인.

### 고정 출력 위치 (기본값)

와이어프레임은 **항상 다음 Figma 파일의 `와이어프레임 생성` 페이지**에 만든다.

| 항목 | 값 |
| --- | --- |
| 파일 | `p620_1차_테스트용` |
| fileKey | `0jyom58R06lyjx4p05yXBH` |
| 페이지 이름 | **와이어프레임 생성** |
| 링크 | `https://www.figma.com/design/0jyom58R06lyjx4p05yXBH/p620_1%EC%B0%A8_%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%9A%A9?node-id=2-2` |

생성 직전, 해당 파일에서 이름이 정확히 `와이어프레임 생성`인 페이지를 찾아 `await figma.setCurrentPageAsync(page)`로 전환한 뒤 그 페이지에 배치한다. **새 페이지를 만들지 않는다.** 페이지가 없으면 사용자에게 알리고(이름 변경/생성 여부 확인) 진행한다. 기존 콘텐츠가 있으면 빈 위치를 스캔해 겹치지 않게 배치한다(`references/figma-build.md`).

> 화면 폭 등 다른 프로젝트 고정 규칙이 `CLAUDE.md`에 있으면 그것을 우선한다. 사용자가 위와 다른 Figma 링크/페이지를 명시하면 그 위치가 최우선.

## 2. 입력 A — 기능내역서 읽기

`read_file_content`는 대형 시트에서 토큰 한도를 넘고 **시트 탭 이름이 사라진다.** 그래서 **인증된 브라우저 세션으로 특정 탭만 gviz CSV로 가져오는 방식**을 쓴다. 절차·CSV 파서·열 스키마는 `references/sheet-extraction.md` 참조.

핵심: ① 시트 파일 ID 확보 → ② Chrome으로 시트 열기 → ③ 페이지 컨텍스트에서 탭 이름 확인 → ④ `gviz/tq?tqx=out:csv&sheet=<탭이름>` 을 same-origin fetch → ⑤ 정식 CSV 파서로 행/열화 → ⑥ 대상 행을 `screen_id_new`로 묶기.

> **⚠️ 행 번호 보정(중요):** CSV 배열 인덱스가 시트 화면상 행번호와 어긋날 수 있다(gviz가 상단 행을 다르게 처리). 사용자가 말한 "N행"은 **시트 화면상 행번호**다 — 인덱스를 N-1로 가정하지 말고, 알려진 앵커 행과 `screen_name`·`no.` 값으로 교차검증해 오프셋을 보정한 뒤 `screen_id_new`로 묶어라. 상세·코드는 `references/sheet-extraction.md`의 "행 번호 보정".

## 3. 입력 B — 디자인 시스템 적용

플러그인에 번들된 **`references/design_tokens.json`**(W3C DTCG 포맷, 또는 사용자가 준 토큰 JSON)을 **작업 시작 시 반드시 읽는다.** 색(primary/배경/보더/텍스트), 타이포(합성 `typography.*` 토큰 + family·scale·weight), 간격(`spacing.scale`)·radius·border 토큰을 추출해 와이어프레임에 적용한다. 구조 매핑 표, 별칭 해석, HEX→RGB 변환, 폰트 대체 규칙은 `references/design-system.md` 참조.

핵심 원칙: 토큰이 정의된 항목은 **반드시 토큰 값** 사용. 토큰에 없는 시각 요소는 **저채도 와이어프레임 톤(그레이스케일)** 으로. 와이어프레임은 색을 입히는 단계가 아니라 **구조·배치·요소 확인**이 목적이다.

## 4. 화면 구조화 규칙 (시트 → 레이아웃)

1. **화면 단위:** `screen_id_new`가 같은 연속 행 = 한 화면. `screen_name`을 화면 제목으로.
2. **영역 분할:** `2Depth` 값으로 상단 영역 밴드를 만든다(보통 **헤더영역 / 본문영역 / 하단영역**). 순서는 시트 등장 순서.
3. **요소 배치:** 각 기능 행(`기능명`)을 해당 영역의 요소로 배치. `기능 세부 설명`의 `[입력]/[출력]/화면이동`은 버튼·링크·이동 주석으로 표현.
4. **요소 네이밍:** 모든 노드 이름에 **`No.{기능번호}`** 를 병기해 시트와 1:1 추적 가능하게 한다. (예: `법인위임대리인 신청 (No.884)`)
5. **누락 금지:** 대상 화면의 모든 기능 행이 한 번 이상 표현돼야 한다. 완료 후 행 개수 ↔ 배치 요소 개수를 대조.
6. **경계 주의:** 같은 행 범위라도 `screen_id_new`가 바뀌면 다른 화면이다. 사용자 지정 범위가 두 화면에 걸치면 의도된 화면을 골라 만들고, 제외/포함한 행을 명시한다.
7. **강조:** 사용자가 특정 행을 지정하면 그 요소를 강조한다 — primary 색 테두리(2px) + 연한 배경 + `행번호 · No.x` 뱃지.

## 5. Figma 생성 규칙

**`use_figma` 호출 전에는 항상 `figma-use` 스킬을 먼저 로드한다.** 상세 패턴·헬퍼·함정은 `references/figma-build.md` 참조. 요약:

- 모든 컨테이너는 **auto-layout**(`figma.createAutoLayout`). 절대좌표 나열 금지.
- 화면 프레임은 **고정 폭**(프로젝트 규칙 우선; 모바일 기본 360px, PC 1280px), 세로 HUG.
- `FILL`/`HUG`는 **부모에 append한 뒤** 설정. 정렬은 `MIN/MAX/CENTER/BASELINE`만(자식 stretch는 `layoutAlign='STRETCH'`).
- 한글은 디자인 시스템 폰트가 환경에 없으면 **Noto Sans KR로 대체**(Inter는 한글 깨짐). 매 호출마다 폰트 재로드.
- 페이지 전환은 `await figma.setCurrentPageAsync(page)` (호출당 1회). 새 페이지는 `figma.createPage()`. 기존 캔버스엔 빈 위치를 스캔해 배치.
- **호출당 논리 작업 ~10개 이내**로 쪼개고, 골격→영역별 채우기→`placeholder=false` 순으로 증분 생성. 생성/수정 노드 ID는 매번 `return`.

## 6. 검증 (마무리 필수)

1. `get_screenshot`(또는 `node.screenshot()`)으로 결과를 본다.
2. 체크: ① 한글 깨짐 없음 ② 텍스트 잘림/요소 겹침 없음(긴 텍스트는 FILL+`textAutoResize='HEIGHT'`) ③ 기능 행 누락 없음(개수 대조) ④ 강조 표시 ⑤ 화면 폭 규칙 ⑥ 영역 순서·네이밍 정확.
3. 문제는 **해당 부분만** 수정(전체 재생성 금지).
4. 완료 후 **Figma 노드 링크** + 구성 요약 + 출처(파일·시트·행 범위·화면 ID)를 전달한다.

## 7. 산출물·추적 규칙

- 화면 프레임 이름: `{screen_name}({채널}) [{screen_id_new}]`.
- 모든 요소에 `No.x` 병기 → 시트 ↔ 와이어프레임 추적성.
- 출처 캡션을 화면 위에 텍스트로 남긴다(파일 · 시트 탭 · 행 범위 · 화면 ID · 폰트 대체 여부).

## 빠른 체크리스트

- [ ] Drive / Figma(인증) / Chrome 연결 확인, 범위·출력 위치·플랫폼 확정
- [ ] 디자인 시스템 JSON 로드 및 토큰 파악
- [ ] gviz CSV로 대상 시트 탭 추출 → 정식 CSV 파싱
- [ ] **행 번호 보정**: 인덱스를 시트 행번호로 가정하지 말고 `screen_name`·`no.`로 교차검증
- [ ] `screen_id_new`로 화면 그룹핑, `2Depth`로 영역 분할
- [ ] `figma-use` 로드 후 auto-layout 증분 생성, 토큰 적용
- [ ] 폰트 로드(필요시 Noto Sans KR 대체), 폭 규칙, `No.x` 네이밍
- [ ] 지정 행 강조 처리
- [ ] 스크린샷 검증(누락·깨짐·겹침) 후 링크·출처 전달

## 레퍼런스

| 파일 | 언제 읽나 | 내용 |
| --- | --- | --- |
| `references/sheet-extraction.md` | 시트 읽기 전 | gviz CSV 인증 fetch, CSV 파서 스니펫, 열 스키마, 행 추출 패턴 |
| `references/design-system.md` | 토큰 적용 전 | 토큰 매핑 표, HEX→RGB, 폰트 대체, 와이어프레임 톤 |
| `references/figma-build.md` | Figma 생성 전 | figma-use 핵심 규칙, 재사용 헬퍼(txt/btn/band), 함정, 검증 |
