# Figma 와이어프레임 생성

> **전제: `use_figma` 호출 전에 항상 `figma-use` 스킬을 로드한다.** (멀티섹션 화면이면 `figma-generate-design`도 함께.) `use_figma` 호출 시 `skillNames`에 `figma-use`를 넣는다.

## 핵심 규칙 (figma-use 요약)

- 코드는 plain JS. **`return`으로 결과 반환**, async IIFE로 감싸지 않는다. `figma.notify()`/`console.log` 사용 금지.
- 색은 **0~1 범위** `{r,g,b}`. fills/strokes는 read-only 배열 → 새 배열로 재할당.
- **페이지 전환**은 `await figma.setCurrentPageAsync(page)` (동기 setter 금지), 호출당 1회.
- **모든 비동기 호출 await.** 폰트·페이지·import 전부.
- 생성/수정한 **노드 ID를 매 호출 `return`**.
- 새 top-level 노드는 (0,0) 피하고, 기존 자식 bounding box를 스캔해 빈 위치에 둔다.
- **호출당 논리 작업 ~10개 이내.** 골격→영역별 채우기→`placeholder=false` 증분.

## auto-layout 함정 (자주 터지는 것)

- `HUG`는 **auto-layout 프레임 자신** 또는 그 **TEXT 자식**에만. 빈 `createFrame()`에 `HUG` 설정하면 에러 → 스페이서는 빈 frame + `FILL`(또는 FIXED) 사용.
- `FILL`/`HUG`는 **부모에 append한 뒤** 설정.
- `counterAxisAlignItems`는 `MIN/MAX/CENTER/BASELINE`만. 자식을 교차축으로 늘리려면 자식에 `layoutAlign='STRETCH'`.
- 긴 본문 TEXT는 `layoutSizingHorizontal='FILL'` + `textAutoResize='HEIGHT'`. (FILL만 주면 폭이 0으로 붕괴) 폭>0 확인.
- `resize()`는 sizing 모드를 FIXED로 되돌리니 모드 설정 전에 호출.

## 한글 텍스트 recipe

```js
const REG={family:'Noto Sans KR',style:'Regular'},
      MED={family:'Noto Sans KR',style:'Medium'},
      BOLD={family:'Noto Sans KR',style:'Bold'};
await figma.loadFontAsync(REG); await figma.loadFontAsync(MED); await figma.loadFontAsync(BOLD);
```
- **매 `use_figma` 호출마다 폰트 재로드**(컨텍스트 초기화). Inter는 한글이 □로 깨지니 쓰지 않는다.
- 디자인 시스템 family가 있으면 `listAvailableFontsAsync()`로 가용 확인 후 사용, 없으면 위 대체.

## 재사용 헬퍼 (각 호출에 인라인)

```js
function hex(h){h=h.replace('#','');return {r:parseInt(h.slice(0,2),16)/255,g:parseInt(h.slice(2,4),16)/255,b:parseInt(h.slice(4,6),16)/255};}
const SOL=h=>({type:'SOLID',color:hex(h)});

// 텍스트
function txt(s,font,fs,col,parent){const t=figma.createText();t.fontName=font;t.fontSize=fs;
  t.fills=[SOL(col)];t.characters=s;t.lineHeight={unit:'PERCENT',value:140};if(parent)parent.appendChild(t);return t;}

// 영역 밴드 (세로 auto-layout, 부모 body에 append, FILL 폭)
function band(body,name,fill,stroke){const f=figma.createAutoLayout('VERTICAL',{name});body.appendChild(f);
  f.layoutSizingHorizontal='FILL';f.layoutSizingVertical='HUG';f.fills=[SOL(fill)];
  if(stroke){f.strokes=[SOL(stroke.c)];f.strokeWeight=stroke.w;}f.cornerRadius=8;
  f.paddingTop=12;f.paddingBottom=12;f.paddingLeft=12;f.paddingRight=12;f.itemSpacing=8;return f;}

// 풀폭 버튼/CTA
function cta(parent,label,font,opt){opt=opt||{};const b=figma.createAutoLayout('HORIZONTAL',{name:label});
  parent.appendChild(b);b.layoutSizingHorizontal='FILL';b.primaryAxisAlignItems='CENTER';b.counterAxisAlignItems='CENTER';
  b.paddingTop=14;b.paddingBottom=14;b.cornerRadius=8;b.fills=[SOL(opt.fill||'#ffffff')];
  if(opt.stroke){b.strokes=[SOL(opt.stroke)];b.strokeWeight=opt.sw||1;}
  txt(label,font,14,opt.tcol||'#0a0a0a',b);return b;}

// 가로 FILL 스페이서 (행에서 우측 정렬용)
function hspacer(parent){const s=figma.createFrame();s.fills=[];parent.appendChild(s);
  s.layoutSizingHorizontal='FILL';s.layoutSizingVertical='FIXED';s.resize(s.width,6);return s;}
```

## 권장 빌드 순서

1. (읽기) **대상 페이지 = `와이어프레임 생성`** 으로 전환 + 폰트 가용 확인 + 빈 배치 위치 계산.
   ```js
   // 고정 출력 위치: fileKey 0jyom58R06lyjx4p05yXBH 의 '와이어프레임 생성' 페이지
   let page=figma.root.children.find(p=>p.name==='와이어프레임 생성');
   if(!page) return {error:"'와이어프레임 생성' 페이지를 찾지 못함 — 사용자에게 확인 필요"};
   await figma.setCurrentPageAsync(page); // 호출당 1회. 새 페이지 생성 금지
   let maxY=0;for(const c of page.children){if('y'in c&&'height'in c)maxY=Math.max(maxY,c.y+c.height);}
   const baseY=maxY+240; // 기존 콘텐츠 아래
   ```
   사용자가 다른 Figma 링크/페이지를 명시한 경우에만 그 페이지로 대체한다.
2. 화면 프레임(고정 폭, 세로 HUG) + 영역 placeholder(헤더/본문/하단) 골격. 출처 캡션 텍스트도 프레임 위에.
3. 영역별로 요소 채우기(시트 행 → 요소, `No.x` 네이밍). 완료 시 `placeholder=false`.
4. `await root.screenshot()` 또는 `get_screenshot`으로 검증.

## 검증 체크

- 한글 깨짐 / 텍스트 잘림 / 요소 겹침 / 행 누락(개수 대조) / 폭 규칙 / 강조 표시 / 네이밍.
- 문제는 해당 노드만 찾아 수정(`findAll`로 텍스트 검색 후 `FILL`+`HEIGHT` 지정 등). 전체 재생성 금지.
- 끝나면 노드 링크 `https://www.figma.com/design/<fileKey>/...?node-id=<a>-<b>` 형태로 전달.
