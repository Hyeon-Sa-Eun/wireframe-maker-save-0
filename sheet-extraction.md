# 기능내역서(Google Sheet) 추출

## 열 스키마 (기능 정의 시트)

기능 정의 시트(예: `Biz_TW_기능내역서(PC)`, `...(MO)`)는 보통 다음 열을 가진다. 상단에 제목/범례 행이 있어 **실제 데이터는 5행 전후부터** 시작한다. "N행"은 스프레드시트 물리적 행 번호로 해석.

| 인덱스(0-base) | 열 | 의미 |
| --- | --- | --- |
| 1 | 채널 | PC / MO |
| 2 | 1DEPTH 메뉴 | 상위 메뉴 |
| 3 | no. | 화면 내 기능 일련번호 |
| 4 | `screen_id_new` | **화면 식별자** (예: `TB-MY-GUIDE-PC-014-PG-001`) — 화면 그룹핑 키 |
| 5 | `screen_name` | 화면명 |
| 6 | 기능명 | 요소/동작 이름 |
| 7 | 기능 세부 설명 | `[조건]/[입력]/[출력]/[예외]` 동작 정의 |
| 8/9/10 | 1Depth/2Depth/3Depth | 화면 내 위치 계층 → 영역 구분 근거 (`2Depth`=헤더/본문/하단) |

> 열 인덱스는 시트마다 1~2칸 다를 수 있다. 헤더 행을 먼저 출력해 실제 인덱스를 확인하라.

## 추출 절차 (대용량 안전 — gviz CSV)

1. **파일 ID 확보:** Google Drive `search_files`로 시트의 네이티브 Google Sheets 파일 ID를 찾는다(.xlsx 사본 말고 `application/vnd.google-apps.spreadsheet`).
2. **시트 열기:** Claude in Chrome으로 `https://docs.google.com/spreadsheets/d/<ID>/edit` 로 이동(같은 출처 fetch를 위해).
3. **탭 이름 확인:** 페이지 컨텍스트에서
   ```js
   [...document.querySelectorAll('.docs-sheet-tab-name')].map(e=>e.textContent)
   ```
   원하는 탭 이름(예: `Biz_TW_기능내역서(PC)`)을 정확히 확보한다. (이름→gid 추정은 틀리기 쉬우니 이름 파라미터를 쓴다.)
4. **CSV fetch (same-origin, 인증 쿠키 사용):** `javascript_tool`로
   ```js
   (async()=>{
     const sheet=encodeURIComponent('Biz_TW_기능내역서(PC)');
     const u='https://docs.google.com/spreadsheets/d/<ID>/gviz/tq?tqx=out:csv&sheet='+sheet+'&headers=0';
     const r=await fetch(u,{credentials:'include'});
     window.__csv=await r.text();
     return 'OK len='+window.__csv.length;
   })()
   ```
   - `read_file_content`/`download_file_content`은 대형 시트에서 토큰 초과·탭이름 소실 → 쓰지 않는다.
   - 결과에 **URL·쿠키 문자열을 그대로 반환하면 차단**될 수 있다. 길이/상태만 반환하고 본문은 `window`에 저장.
5. **정식 CSV 파싱** (따옴표·셀 내 줄바꿈 처리 — 단순 split 금지):
   ```js
   (()=>{const t=window.__csv;const rows=[];let f=[],cur='',q=false;
     for(let i=0;i<t.length;i++){const c=t[i];
       if(q){ if(c=='"'){ if(t[i+1]=='"'){cur+='"';i++;} else q=false; } else cur+=c; }
       else { if(c=='"')q=true; else if(c==','){f.push(cur);cur='';}
              else if(c=='\n'){f.push(cur);rows.push(f);f=[];cur='';}
              else if(c=='\r'){} else cur+=c; } }
     if(cur!==''||f.length){f.push(cur);rows.push(f);}
     window.__rows=rows; return 'rows='+rows.length;})()
   ```
6. **대상 행 추출 / 화면 그룹핑:** 물리적 행 i는 `window.__rows[i-1]`.
   ```js
   // 특정 행 범위 미리보기
   (()=>{const R=window.__rows,o=[];for(let i=884;i<=892;i++){const r=R[i];if(!r)continue;
     o.push('ROW'+(i+1)+' (no.'+r[3]+') sid='+r[4]+' ['+r[9]+'] '+r[6]+' :: '+(r[7]||'').replace(/\n/g,' / ').slice(0,160));}
     return o.join('\n\n');})()

   // 한 화면 전체 모으기 (screen_id_new 기준)
   (()=>{const R=window.__rows,id='TB-MY-GUIDE-PC-014-PG-001',o=[];
     for(let i=3;i<R.length;i++){const r=R[i];if(r[4]===id)o.push({row:i+1,no:r[3],area:r[9],fn:r[6],detail:r[7]});else if(o.length)break;}
     return JSON.stringify(o);})()
   ```

## ⚠️ 행 번호 보정 (필수)

**gviz CSV의 배열 인덱스가 시트 화면상(왼쪽 회색 숫자) 행번호와 어긋날 수 있다.** gviz 내보내기가 상단의 빈/병합 행을 다르게 처리해, `window.__rows[i]` 가 실제 시트 행번호보다 **1~N행 적게(또는 많게)** 잡히는 경우가 있다. 사용자가 "896행"이라고 하면 그건 **시트 화면상 행번호**다 — 배열 인덱스로 그대로 쓰면 한 칸 빗나간 화면을 그릴 수 있다.

**그래서 행 인덱스만 믿지 말고 항상 교차검증한다:**

1. **앵커로 보정:** 알려진 행 하나(사용자가 "이 행은 ○○ 화면"이라고 말한 값, 또는 `no.`/`screen_name`이 명확한 행)를 찾아 **배열 인덱스 ↔ 시트 행번호 오프셋**을 계산한다.
   ```js
   // 예: 사용자가 "896행 = 업무용 이동통신서비스"라고 함
   (()=>{const R=window.__rows;const hits=[];
     for(let i=0;i<R.length;i++){if((R[i][5]||'').includes('업무용 이동통신서비스'))hits.push({idx:i,sheetRowIfPlus1:i+1});}
     return JSON.stringify(hits);})()
   // hits로 "내 인덱스 + offset = 사용자 시트 행번호"를 역산
   ```
2. **screen_name / no. 로 확인:** 대상 행의 `screen_name`(5열)과 `no.`(3열)가 사용자가 말한 화면·맥락과 일치하는지 본다. 어긋나면 ±1, ±2를 시도해 맞춘다.
3. **screen_id로 묶기:** 최종적으로는 행번호가 아니라 `screen_id_new`로 화면을 묶으므로, 보정된 행이 속한 `screen_id_new` 전체를 가져오면 정확한 화면이 된다.
4. **불일치 시 확인:** 사용자 지정 행이 두 `screen_id_new`에 걸치거나 화면이 모호하면 `AskUserQuestion`으로 어느 화면인지 확정한다. (안내 가이드처럼 한 화면이 1~2행짜리인 경우 경계가 특히 잦다.)

> 요약: **"N행"은 시트 화면상 행번호. 배열 인덱스를 N-1로 가정하지 말고, screen_name·no. 값으로 교차검증해 오프셋을 보정하라.**

## 주의

- 브라우저 연결이 끊기면(`Browser connection is unavailable`) `tabs_context_mcp`로 깨운 뒤 재네비게이트·재fetch. `window.__rows`는 탭이 이동/리로드되면 사라지니 재추출.
- 결과가 너무 길면 한 번에 8~10행씩, 또는 필요한 열만 골라 반환한다.
- gviz는 **시트 이름**(`&sheet=`)으로도, **gid**(`&gid=`)로도 가져올 수 있다. 사용자가 특정 gid 링크를 주면 그 gid로 가져와 같은 탭인지 대조하라.
