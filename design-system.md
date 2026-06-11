# 디자인 시스템 토큰 적용

이 플러그인에는 디자인 시스템 토큰이 **`references/design_tokens.json`** 로 번들되어 있다. **작업 시작 시 이 파일을 반드시 읽는다.** (사용자가 별도 토큰 JSON을 주면 그것을 우선한다.)

`design_tokens.json`은 **W3C DTCG 포맷**이다. 모든 토큰은 `$type` + `$value`를 가지며, 색은 직접 HEX 문자열이다(별칭 토큰은 `{color.text.inverse}`처럼 중괄호 경로 참조).

> **색 모드:** 색의 canonical 값(`$value`)은 **Neutral/Violet**(실제 컴포넌트 적용 모드)다. 일부 색은 `$extensions["alic.altMode"]`에 **Slate/Indigo** 대체값을 함께 갖는다. **별도 지시가 없으면 canonical `$value`(Neutral/Violet)를 쓴다.**

## 토큰 구조 (design_tokens.json)

| 경로 | 예시 키 | 와이어프레임 용도 |
| --- | --- | --- |
| `primitive.typography.fontFamily.sans` | `"Pretendard"` | 기본 폰트 family(환경에 없으면 대체 → 아래) |
| `primitive.typography.fontWeight.*` | `regular 400` / `medium 500` / `semibold 600` / `bold 700` / `extrabold 800` | 폰트 weight |
| `primitive.typography.fontSize.*` | `10 ~ 72` (px) | 폰트 크기 |
| `color.essential.{white,black}` | `#ffffff` / `#000000` | 기본 흑/백 |
| `color.primary.{default,strong,heavy}` | `default #3d2dcd` | Primary CTA 배경, 강조 테두리, 활성 탭 |
| `color.secondary.{indigo-light*,blue-light*}` | `blue-light #ebefff` | 강조·안내 박스 배경/보더 |
| `color.tertiary.gray-light*` | `gray-light #f5f5f5` | 보조 버튼·칩 배경 |
| `color.background.{white,light,medium,strong}` | `light #f5f5f5` | 화면·영역 밴드 배경 |
| `color.divider.{light,medium}` | `light #e2e8f0` | 구분선 |
| `color.border.{light,medium,strong,heavy}` | `light #e5e5e5` | 박스·인풋 테두리 |
| `color.text.{inverse,disable,placeholder,caption,tertiary,secondary,body,subtitle,primary}` | `primary #0a0a0a` / `placeholder #a3a3a3` / `inverse #ffffff` | 텍스트 색(인풋 placeholder=`text.placeholder`, primary버튼 글자=`text.inverse`) |
| `color.icon.*` | `medium #64748b` | 아이콘 색 |
| `color.status.{success,warning,danger}` | `danger #ef4444` | 상태 요소 |
| `color.badge-label.*`, `color.banner.*`, `color.graphic.*` | `badge-label.blue #dbeafe` | 뱃지·배너·그래픽 |
| `typography.{display,heading,body,caption,label}.<weight>_<size>` | `body.semibold_16`, `heading.bold_24` | 합성 타이포 토큰(family·weight·size·lineHeight·letterSpacing 일괄) |
| `spacing.scale.{0..60}` | `12 → 12px` | auto-layout gap/padding |
| `spacing.margin.*`, `spacing.gap.wide` | `margin.16` / `gap.wide 100px` | 화면 여백·넓은 간격 |
| `radius.{0..40,full}` | `8 → 8px`, `full 999px` | cornerRadius |
| `icon.{16,20,24,40}` | `20 → 20px` | 아이콘 박스 크기 |
| `borderWidth.{1,2}` | `1 → 1px` | strokeWeight |
| `opacity.{disable,press}` | `disable 0.4` | 비활성·눌림 투명도 |
| `shadow.{low,medium,high,dropshadow.card}` | `medium` | 그림자 효과 |
| `component.button.*` | `color-Default`, `radius-12`, `$extensions["alic.usage"]`, `["alic.states"]` | 버튼 컴포넌트의 역할별 토큰 매핑 + 상태/변형별 색 매핑(실측 빈도 포함). 버튼류 요소를 그릴 때 대표값으로 참고 |

> **합성 타이포 토큰(`typography.*`)을 우선 사용한다.** 예: 본문 16px는 `typography.body.regular_16`(Pretendard / 400 / 16px / lineHeight 22px / letterSpacing -0.25px). 개별 `primitive.*` 값은 합성 토큰에 없는 조합이 필요할 때만 조립한다.

## HEX → RGB (Figma는 0~1 범위)

Figma plugin API의 색은 0~1 범위 `{r,g,b}`. 헬퍼로 변환한다.
```js
function hex(h){h=h.replace('#','');
  return {r:parseInt(h.slice(0,2),16)/255, g:parseInt(h.slice(2,4),16)/255, b:parseInt(h.slice(4,6),16)/255};}
const SOL=h=>({type:'SOLID',color:hex(h)});
// 사용: node.fills=[SOL('#3d2dcd')]
```
8자리 HEX(#rrggbbaa)는 앞 6자리를 색으로, 뒤 2자리를 opacity로 분리: `opacity = parseInt(aa,16)/255` 를 paint의 `opacity`에 넣는다(`color`에는 a를 넣지 않는다). 예: `color.pressed` = `#0000000d` → 검정 + opacity 0.05.

## 별칭 토큰 해석 (`component.*`)

`component.button.color-Default` 처럼 `$value`가 `"{color.primary.default}"` 형태면 **중괄호 경로를 따라가 실제 HEX를 찾는다.** 경로는 점(`.`)으로 분리되며 `color.primary.default` → `color["primary"]["default"]["$value"]` = `#3d2dcd`.

## 폰트 대체 규칙

디자인 시스템 family는 **Pretendard**(`primitive.typography.fontFamily.sans`)다. Figma 환경에 없을 수 있으니 `listAvailableFontsAsync()`로 확인하고, 없으면 **Noto Sans KR**로 대체한다(한글 지원). weight 매핑:

| design_tokens weight | Noto Sans KR 대체 |
| --- | --- |
| regular (400) | Regular |
| medium (500) | Medium |
| semibold (600) / bold (700) / extrabold (800) | Bold |

대체했으면 출처 캡션에 "(Pretendard→Noto Sans KR 대체)"처럼 명시한다.

## 와이어프레임 톤 기본값 (토큰이 없을 때만)

토큰에 매핑되는 값은 토큰을 쓰고, 없는 시각 요소만 저채도 그레이스케일로:
- 영역 밴드: 배경 `color.background.light`(#f5f5f5) + 테두리 `color.border.light`(#e5e5e5), radius `radius.8`
- 플레이스홀더 박스: `color.background.medium`~`strong`(#e5e5e5~#d4d4d4), 텍스트 `color.text.secondary/tertiary`
- 강조: `color.primary.default`(#3d2dcd) 테두리 `borderWidth.2` + `color.secondary.blue-light`(#ebefff) 배경 + 뱃지

와이어프레임은 색을 입히는 단계가 아니라 **구조·배치·요소 확인**이 목적임을 기억하라. 과한 채색·이미지 금지.
