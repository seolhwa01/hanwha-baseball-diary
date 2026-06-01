# 한화이글스 야구관람 일지 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 서버 없이 `index.html` 파일 하나로 도는 한화이글스 야구관람 웹페이지를 만든다(홈/캘린더/관전일지/통계/설정·백업).

**Architecture:** 단일 HTML 파일에 CSS·JS 인라인. 데이터는 브라우저 localStorage(`hanwha_games`, `hanwha_diaries`)에 저장. 경기 일정은 빌드 시점 데이터를 코드에 내장하고, 최초 실행 시 localStorage에 시드. 화면은 탭으로 전환(SPA 흉내, 라우터 없음).

**Tech Stack:** 순수 HTML/CSS/JavaScript(빌드·설치 없음). 카드 이미지 저장은 브라우저 내장 `canvas`로 직접 그려 `.png` 다운로드(외부 라이브러리 불필요). 백업은 `Blob` + `JSON`.

> **참고(검증 방식):** 사용자가 "설치·빌드 없는 단일 파일"을 명시적으로 선택했으므로 JS 테스트 프레임워크(jest/vitest)는 도입하지 않는다. 각 작업의 검증은 **브라우저로 파일을 열어 동작 확인**(가능하면 Playwright MCP로 스냅샷)으로 한다. 이 환경은 git 저장소가 아니므로 "commit" 대신 "파일 저장 + 동작 확인" 체크포인트를 둔다.

---

## File Structure

- Create: `한화이글스_야구일지/index.html` — 전체 앱(HTML 구조 + `<style>` + `<script>`). 단일 책임이 아닌 단일 산출물이지만, 사용자 요구(파일 하나)에 따른 의도된 구조. 코드는 아래 논리 블록 순서로 작성한다.
  1. `<head>`/메타/`<style>`(테마 변수·레이아웃·컴포넌트)
  2. `<body>` 헤더 + 탭 네비 + 5개 `<section>`(home/calendar/diary/stats/settings)
  3. `<script>` 블록: ① 시드 데이터 상수 → ② store(localStorage 읽기/쓰기) → ③ 탭 라우팅 → ④ 각 화면 렌더 함수 → ⑤ 이벤트 바인딩/초기화

내장 시드 데이터(경기 일정)는 아래 Task 2에 전문(全文)으로 둔다.

---

### Task 1: 뼈대 — 단일 파일, 테마, 탭 전환

**Files:**
- Create: `한화이글스_야구일지/index.html`

- [ ] **Step 1: HTML 뼈대와 한화 테마, 5개 탭/섹션 작성**

`index.html` 전체를 아래로 생성(이후 Task에서 `<script>` 내부를 채운다):

```html
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>한화이글스 야구일지 ⚾</title>
<style>
  :root{ --orange:#FF6600; --orange-d:#cc5200; --black:#1a1a1a; --gray:#f4f4f5; --line:#e4e4e7; }
  *{ box-sizing:border-box; }
  body{ margin:0; font-family:"맑은 고딕","Malgun Gothic",system-ui,sans-serif; color:var(--black); background:#fff; }
  header{ background:var(--black); color:#fff; padding:16px 20px; display:flex; align-items:center; gap:10px; }
  header .logo{ background:var(--orange); color:#fff; font-weight:800; padding:4px 10px; border-radius:8px; }
  header h1{ font-size:18px; margin:0; }
  nav{ display:flex; gap:4px; background:var(--black); padding:0 12px 10px; flex-wrap:wrap; }
  nav button{ border:0; background:#2b2b2b; color:#ddd; padding:8px 14px; border-radius:8px 8px 0 0; cursor:pointer; font-size:14px; }
  nav button.active{ background:var(--orange); color:#fff; font-weight:700; }
  main{ max-width:880px; margin:0 auto; padding:20px; }
  section.page{ display:none; }
  section.page.active{ display:block; }
  h2{ color:var(--orange-d); border-bottom:2px solid var(--orange); padding-bottom:6px; }
  button.primary{ background:var(--orange); color:#fff; border:0; padding:10px 16px; border-radius:8px; cursor:pointer; font-size:14px; }
  button.ghost{ background:#fff; color:var(--orange-d); border:1px solid var(--orange); padding:8px 12px; border-radius:8px; cursor:pointer; }
  input,select,textarea{ padding:8px; border:1px solid var(--line); border-radius:6px; font-size:14px; width:100%; }
  label{ display:block; font-size:13px; color:#555; margin:10px 0 4px; }
  .card{ border:1px solid var(--line); border-radius:10px; padding:14px; margin:10px 0; }
  .grid{ display:grid; grid-template-columns:repeat(7,1fr); gap:4px; }
  .grid .cell{ min-height:64px; border:1px solid var(--line); border-radius:6px; padding:4px; font-size:12px; }
  .grid .head{ text-align:center; font-weight:700; background:var(--gray); min-height:auto; }
  .badge{ display:inline-block; background:var(--orange); color:#fff; border-radius:4px; padding:1px 4px; font-size:11px; }
  .badge.away{ background:#555; }
  .stat-num{ font-size:28px; font-weight:800; color:var(--orange-d); }
</style>
</head>
<body>
  <header>
    <span class="logo">EAGLES</span>
    <h1>한화이글스 야구일지 ⚾</h1>
  </header>
  <nav id="nav">
    <button data-tab="home" class="active">🏠 홈</button>
    <button data-tab="calendar">📅 캘린더</button>
    <button data-tab="diary">✍️ 관전일지</button>
    <button data-tab="stats">📊 통계</button>
    <button data-tab="settings">⚙️ 설정/백업</button>
  </nav>
  <main>
    <section id="home" class="page active"><h2>🏠 홈</h2><div id="home-body"></div></section>
    <section id="calendar" class="page"><h2>📅 캘린더</h2><div id="cal-controls"></div><div id="cal-body"></div></section>
    <section id="diary" class="page"><h2>✍️ 관전일지</h2><div id="diary-form"></div><div id="diary-list"></div></section>
    <section id="stats" class="page"><h2>📊 통계</h2><div id="stats-body"></div></section>
    <section id="settings" class="page"><h2>⚙️ 설정/백업</h2><div id="settings-body"></div></section>
  </main>
<script>
/* ===== Task 2: 시드 데이터 ===== */
/* ===== Task 3: store ===== */
/* ===== Task 1: 탭 라우팅 ===== */
const tabs = document.querySelectorAll('#nav button');
const pages = document.querySelectorAll('section.page');
function showTab(name){
  tabs.forEach(b=>b.classList.toggle('active', b.dataset.tab===name));
  pages.forEach(p=>p.classList.toggle('active', p.id===name));
  if(name==='home') renderHome?.();
  if(name==='calendar') renderCalendar?.();
  if(name==='diary') renderDiary?.();
  if(name==='stats') renderStats?.();
  if(name==='settings') renderSettings?.();
}
tabs.forEach(b=> b.addEventListener('click', ()=> showTab(b.dataset.tab)));
/* ===== Task 4~8: 렌더 함수들이 여기에 추가됨 ===== */
/* ===== 초기화 ===== */
window.addEventListener('DOMContentLoaded', ()=>{ initStore?.(); showTab('home'); });
</script>
</body>
</html>
```

- [ ] **Step 2: 브라우저로 열어 탭 전환 확인**

`index.html`을 더블클릭(또는 Playwright MCP로 `file://` 경로 열기). 기대: 5개 탭 버튼이 보이고, 클릭하면 해당 섹션만 표시되고 active 색(주황)이 바뀐다. (아직 본문은 비어 있음 — 정상)

- [ ] **Step 3: 체크포인트** — 파일 저장됨, 탭 전환 OK 확인.

---

### Task 2: 경기 일정 시드 데이터 내장

**Files:**
- Modify: `한화이글스_야구일지/index.html` (`<script>`의 "Task 2: 시드 데이터" 자리)

> 출처: KBO/한화 2026 시즌 일정(2026-06-01 조사). 시간은 KBO 표준(평일/금 18:30, 토 17:00, 일 14:00) 기본값이며 설정 화면에서 수정 가능. 경기장: 대전=대전(한화생명 볼파크), 잠실, 사직, 고척, 창원=NC파크, 인천=SSG랜더스필드, 광주=기아 챔피언스필드.

- [ ] **Step 1: 시드 배열 작성**

"Task 2: 시드 데이터" 주석 아래에 추가:

```js
const SEED_GAMES = [
  // 6월
  {date:"2026-06-02",time:"18:30",opp:"두산",home:false,stadium:"잠실"},
  {date:"2026-06-03",time:"18:30",opp:"두산",home:false,stadium:"잠실"},
  {date:"2026-06-04",time:"18:30",opp:"두산",home:false,stadium:"잠실"},
  {date:"2026-06-05",time:"18:30",opp:"롯데",home:false,stadium:"사직"},
  {date:"2026-06-06",time:"17:00",opp:"롯데",home:false,stadium:"사직"},
  {date:"2026-06-07",time:"14:00",opp:"롯데",home:false,stadium:"사직"},
  {date:"2026-06-09",time:"18:30",opp:"KIA",home:true,stadium:"대전"},
  {date:"2026-06-10",time:"18:30",opp:"KIA",home:true,stadium:"대전"},
  {date:"2026-06-11",time:"18:30",opp:"KIA",home:true,stadium:"대전"},
  {date:"2026-06-12",time:"18:30",opp:"키움",home:false,stadium:"고척"},
  {date:"2026-06-13",time:"17:00",opp:"키움",home:false,stadium:"고척"},
  {date:"2026-06-14",time:"14:00",opp:"키움",home:false,stadium:"고척"},
  {date:"2026-06-16",time:"18:30",opp:"NC",home:false,stadium:"창원"},
  {date:"2026-06-17",time:"18:30",opp:"NC",home:false,stadium:"창원"},
  {date:"2026-06-18",time:"18:30",opp:"NC",home:false,stadium:"창원"},
  {date:"2026-06-19",time:"18:30",opp:"삼성",home:true,stadium:"대전"},
  {date:"2026-06-20",time:"17:00",opp:"삼성",home:true,stadium:"대전"},
  {date:"2026-06-21",time:"14:00",opp:"삼성",home:true,stadium:"대전"},
  {date:"2026-06-23",time:"18:30",opp:"두산",home:true,stadium:"대전"},
  {date:"2026-06-24",time:"18:30",opp:"두산",home:true,stadium:"대전"},
  {date:"2026-06-25",time:"18:30",opp:"두산",home:true,stadium:"대전"},
  {date:"2026-06-26",time:"18:30",opp:"SSG",home:false,stadium:"인천"},
  {date:"2026-06-27",time:"17:00",opp:"SSG",home:false,stadium:"인천"},
  {date:"2026-06-28",time:"14:00",opp:"SSG",home:false,stadium:"인천"},
  // 7월
  {date:"2026-06-30",time:"18:30",opp:"KT",home:true,stadium:"대전"},
  {date:"2026-07-01",time:"18:30",opp:"KT",home:true,stadium:"대전"},
  {date:"2026-07-02",time:"18:30",opp:"KT",home:true,stadium:"대전"},
  {date:"2026-07-03",time:"18:30",opp:"LG",home:false,stadium:"잠실"},
  {date:"2026-07-04",time:"17:00",opp:"LG",home:false,stadium:"잠실"},
  {date:"2026-07-05",time:"14:00",opp:"LG",home:false,stadium:"잠실"},
  {date:"2026-07-07",time:"18:30",opp:"NC",home:true,stadium:"대전"},
  {date:"2026-07-08",time:"18:30",opp:"NC",home:true,stadium:"대전"},
  {date:"2026-07-09",time:"18:30",opp:"NC",home:true,stadium:"대전"},
  {date:"2026-07-16",time:"18:30",opp:"키움",home:true,stadium:"대전"},
  {date:"2026-07-17",time:"18:30",opp:"키움",home:true,stadium:"대전"},
  {date:"2026-07-18",time:"17:00",opp:"키움",home:true,stadium:"대전"},
  {date:"2026-07-19",time:"14:00",opp:"키움",home:true,stadium:"대전"},
  {date:"2026-07-21",time:"18:30",opp:"KIA",home:false,stadium:"광주"},
  {date:"2026-07-22",time:"18:30",opp:"KIA",home:false,stadium:"광주"},
  {date:"2026-07-23",time:"18:30",opp:"KIA",home:false,stadium:"광주"},
  {date:"2026-07-24",time:"18:30",opp:"LG",home:true,stadium:"대전"},
  {date:"2026-07-25",time:"17:00",opp:"LG",home:true,stadium:"대전"},
  {date:"2026-07-26",time:"14:00",opp:"LG",home:true,stadium:"대전"},
  {date:"2026-07-28",time:"18:30",opp:"롯데",home:true,stadium:"대전"},
  {date:"2026-07-29",time:"18:30",opp:"롯데",home:true,stadium:"대전"},
  {date:"2026-07-30",time:"18:30",opp:"롯데",home:true,stadium:"대전"},
];
```

> 주의(오타 수정): 위 6/2 첫 줄의 키 이름은 `opp`로 통일한다(첫 항목 `opp:"두산"`). 작성 시 모든 항목 키는 `date,time,opp,home,stadium` 5개로 동일해야 한다.

- [ ] **Step 2: 콘솔에서 데이터 확인**

브라우저 개발자도구 콘솔에서 `SEED_GAMES.length` 입력 → 기대: `45`. 키 일관성: `SEED_GAMES.every(g=>g.opp&&g.stadium&&'home' in g)` → `true`.

- [ ] **Step 3: 체크포인트** — 시드 45경기, 키 일관성 OK.

---

### Task 3: 데이터 저장소(store) 함수

**Files:**
- Modify: `한화이글스_야구일지/index.html` ("Task 3: store" 자리)

- [ ] **Step 1: store 함수 작성**

```js
const KEY_GAMES='hanwha_games', KEY_DIARIES='hanwha_diaries';
function load(key,fallback){ try{ return JSON.parse(localStorage.getItem(key)) ?? fallback; }catch(e){ return fallback; } }
function save(key,val){ localStorage.setItem(key, JSON.stringify(val)); }
function getGames(){ return load(KEY_GAMES, []).slice().sort((a,b)=> a.date.localeCompare(b.date)); }
function setGames(arr){ save(KEY_GAMES, arr); }
function getDiaries(){ return load(KEY_DIARIES, []).slice().sort((a,b)=> b.date.localeCompare(a.date)); }
function setDiaries(arr){ save(KEY_DIARIES, arr); }
function initStore(){
  if(localStorage.getItem(KEY_GAMES)===null) setGames(SEED_GAMES);
  if(localStorage.getItem(KEY_DIARIES)===null) setDiaries([]);
}
function uid(){ return 'd'+Date.now()+Math.floor(Math.random()*1000); }
```

- [ ] **Step 2: 초기화 동작 확인**

파일 새로고침 후 콘솔: `getGames().length` → 기대 `45`. `localStorage.getItem('hanwha_games')`가 채워져 있는지 확인. (재현 테스트: `localStorage.clear()` 후 새로고침 → 다시 45.)

- [ ] **Step 3: 체크포인트** — 시드가 localStorage에 들어가고 재방문 시 유지됨.

---

### Task 4: 홈 화면 — D-day + 응원 + 요약

**Files:**
- Modify: `한화이글스_야구일지/index.html` (렌더 함수 영역)

- [ ] **Step 1: renderHome 작성**

```js
function todayStr(){ const d=new Date(); return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0'); }
function nextGame(){ const t=todayStr(); return getGames().find(g=> g.date>=t) || null; }
function diffDays(a,b){ return Math.round((new Date(b)-new Date(a))/86400000); }
const CHEERS = ["최강 한화! 나는 행복합니다~ 한화이기리라!","승리한화! 오늘도 이긴다!","불꽃처럼 타올라라 이글스!"];
function renderHome(){
  const g=nextGame(); const t=todayStr();
  const dd = g ? diffDays(t, g.date) : null;
  const ds = getDiaries();
  const watched = ds.filter(d=>d.place==='직관');
  const wins = watched.filter(d=> Number(d.scoreHanwha) > Number(d.scoreOpp)).length;
  const rate = watched.length ? Math.round(wins/watched.length*100) : 0;
  document.getElementById('home-body').innerHTML = `
    <div class="card" style="background:var(--black);color:#fff;">
      <div style="font-size:15px;">${CHEERS[0]}</div>
    </div>
    <div class="card">
      ${ g ? `<div style="font-size:14px;color:#666;">다음 경기</div>
        <div class="stat-num">${dd===0?'오늘!':'D-'+dd}</div>
        <div>${g.date} ${g.time} · vs ${g.opp} · <span class="badge ${g.home?'':'away'}">${g.home?'홈':'원정'}</span> · ${g.stadium}</div>`
      : '<div>등록된 다음 경기가 없습니다. 설정에서 일정을 추가하세요.</div>' }
    </div>
    <div class="card">
      <b>내 직관 요약</b><br/>
      직관 ${watched.length}회 · 승률 ${rate}% · 전체 기록 ${ds.length}건
    </div>
    <div class="card"><b>응원 문구</b><ul>${CHEERS.map(c=>`<li>${c}</li>`).join('')}</ul></div>`;
}
```

- [ ] **Step 2: 홈 탭 확인**

새로고침 → 홈 탭. 기대: 다음 경기 D-day가 오늘(2026-06-01) 기준 가장 가까운 미래 경기(예: 2026-06-02 두산 원정, D-1)로 표시. 직관 요약은 0회/0%.

- [ ] **Step 3: 체크포인트** — D-day 계산·요약 표시 OK.

---

### Task 5: 캘린더 화면 — 월별 달력

**Files:**
- Modify: `한화이글스_야구일지/index.html`

- [ ] **Step 1: renderCalendar 작성(월 이동 포함)**

```js
let calYM = null; // 'YYYY-MM'
function ymOfToday(){ return todayStr().slice(0,7); }
function shiftMonth(ym, delta){
  let [y,m]=ym.split('-').map(Number); m+=delta;
  if(m<1){m=12;y--;} if(m>12){m=1;y++;}
  return y+'-'+String(m).padStart(2,'0');
}
function renderCalendar(){
  if(!calYM) calYM = ymOfToday();
  const [y,m]=calYM.split('-').map(Number);
  const first=new Date(y,m-1,1); const startDow=first.getDay();
  const days=new Date(y,m,0).getDate();
  const games=getGames(); const diaryDates=new Set(getDiaries().map(d=>d.date));
  document.getElementById('cal-controls').innerHTML =
    `<button class="ghost" id="prevM">◀</button> <b>${y}년 ${m}월</b> <button class="ghost" id="nextM">▶</button>`;
  const heads=['일','월','화','수','목','금','토'].map(h=>`<div class="cell head">${h}</div>`).join('');
  let cells='';
  for(let i=0;i<startDow;i++) cells+='<div class="cell"></div>';
  for(let d=1; d<=days; d++){
    const ds=`${y}-${String(m).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const g=games.find(x=>x.date===ds);
    const mark = g ? `<div class="badge ${g.home?'':'away'}">${g.opp}${g.home?'(홈)':'(원정)'}</div>` : '';
    const watched = diaryDates.has(ds) ? ' ⚾' : '';
    cells+=`<div class="cell"><b>${d}${watched}</b><br/>${mark}</div>`;
  }
  document.getElementById('cal-body').innerHTML = `<div class="grid">${heads}${cells}</div>`;
  document.getElementById('prevM').onclick=()=>{ calYM=shiftMonth(calYM,-1); renderCalendar(); };
  document.getElementById('nextM').onclick=()=>{ calYM=shiftMonth(calYM,1); renderCalendar(); };
}
```

- [ ] **Step 2: 캘린더 확인**

캘린더 탭 → 2026년 6월. 기대: 6/2 두산(원정), 6/9 KIA(홈) 등 표시. ◀▶로 7월 이동 시 7/16 키움(홈) 등 표시. (관전일지 작성 후엔 해당 날짜에 ⚾ 표시 — Task 6 이후 재확인.)

- [ ] **Step 3: 체크포인트** — 월별 달력·경기 표시·월 이동 OK.

---

### Task 6: 관전일지 — 추가/목록/수정/삭제 + 사진

**Files:**
- Modify: `한화이글스_야구일지/index.html`

- [ ] **Step 1: renderDiary 작성**

```js
const TEAMS=["두산","롯데","KIA","키움","NC","삼성","SSG","KT","LG"];
let editingId=null;
function readPhoto(file){ return new Promise(res=>{ if(!file){res('');return;} const r=new FileReader(); r.onload=()=>res(r.result); r.readAsDataURL(file); }); }
function renderDiary(){
  const editing = editingId ? getDiaries().find(d=>d.id===editingId) : null;
  const e = editing || {date:todayStr(),opp:'두산',place:'직관',scoreHanwha:'',scoreOpp:'',mvp:'',memo:''};
  document.getElementById('diary-form').innerHTML = `
    <div class="card">
      <b>${editing?'기록 수정':'새 관전 기록'}</b>
      <label>날짜</label><input type="date" id="f-date" value="${e.date}">
      <label>상대팀</label><select id="f-opp">${TEAMS.map(t=>`<option ${t===e.opp?'selected':''}>${t}</option>`).join('')}</select>
      <label>관전 방식</label><select id="f-place"><option ${e.place==='직관'?'selected':''}>직관</option><option ${e.place==='중계'?'selected':''}>중계</option></select>
      <label>점수 (한화 : 상대)</label>
      <div style="display:flex;gap:8px;"><input id="f-sh" type="number" placeholder="한화" value="${e.scoreHanwha}"><input id="f-so" type="number" placeholder="상대" value="${e.scoreOpp}"></div>
      <label>MVP</label><input id="f-mvp" value="${e.mvp||''}">
      <label>한줄 소감</label><textarea id="f-memo">${e.memo||''}</textarea>
      <label>사진 (1장)</label><input id="f-photo" type="file" accept="image/*">
      <div style="margin-top:10px;"><button class="primary" id="f-save">${editing?'수정 저장':'기록 추가'}</button>
      ${editing?'<button class="ghost" id="f-cancel">취소</button>':''}</div>
    </div>`;
  document.getElementById('f-save').onclick=async ()=>{
    const photoFile=document.getElementById('f-photo').files[0];
    const photo = photoFile ? await readPhoto(photoFile) : (editing? editing.photo : '');
    const rec={ id: editing? editing.id : uid(),
      date:document.getElementById('f-date').value, opp:document.getElementById('f-opp').value,
      place:document.getElementById('f-place').value, scoreHanwha:document.getElementById('f-sh').value,
      scoreOpp:document.getElementById('f-so').value, mvp:document.getElementById('f-mvp').value,
      memo:document.getElementById('f-memo').value, photo };
    let arr=getDiaries().filter(d=>d.id!==rec.id); arr.push(rec); setDiaries(arr);
    editingId=null; renderDiary();
  };
  if(editing) document.getElementById('f-cancel').onclick=()=>{ editingId=null; renderDiary(); };

  const list=getDiaries();
  document.getElementById('diary-list').innerHTML = list.length? list.map(d=>`
    <div class="card">
      <b>${d.date}</b> vs ${d.opp} <span class="badge ${d.place==='직관'?'':'away'}">${d.place}</span>
      ${d.scoreHanwha!==''?` · 한화 ${d.scoreHanwha}:${d.scoreOpp} ${Number(d.scoreHanwha)>Number(d.scoreOpp)?'승':(Number(d.scoreHanwha)<Number(d.scoreOpp)?'패':'무')}`:''}
      ${d.mvp?` · MVP ${d.mvp}`:''}
      <div style="color:#555;margin:6px 0;">${d.memo||''}</div>
      ${d.photo?`<img src="${d.photo}" style="max-width:200px;border-radius:8px;">`:''}
      <div style="margin-top:8px;"><button class="ghost" data-edit="${d.id}">수정</button>
      <button class="ghost" data-card="${d.id}">카드 이미지 저장</button>
      <button class="ghost" data-del="${d.id}">삭제</button></div>
    </div>`).join('') : '<div class="card">아직 기록이 없습니다. 위에서 첫 기록을 추가해보세요!</div>';
  document.querySelectorAll('[data-edit]').forEach(b=> b.onclick=()=>{ editingId=b.dataset.edit; renderDiary(); window.scrollTo(0,0); });
  document.querySelectorAll('[data-del]').forEach(b=> b.onclick=()=>{ if(confirm('이 기록을 삭제할까요?')){ setDiaries(getDiaries().filter(d=>d.id!==b.dataset.del)); renderDiary(); } });
  document.querySelectorAll('[data-card]').forEach(b=> b.onclick=()=> exportCard(getDiaries().find(d=>d.id===b.dataset.card)));
}
```

> `exportCard`는 Task 7에서 정의. Task 6 검증 시에는 "카드 이미지 저장" 버튼 클릭은 Task 7 이후로 미룬다.

- [ ] **Step 2: 추가→목록→수정→삭제 확인**

관전일지 탭. 기록 추가(예: 날짜 2026-06-02, 상대 두산, 직관, 5:3) → 목록에 "승" 표시. 수정 버튼으로 점수 변경 후 저장 반영. 새로고침해도 유지. 삭제 동작. 캘린더 탭에서 2026-06-02에 ⚾ 표시 확인.

- [ ] **Step 3: 체크포인트** — CRUD + 사진 + localStorage 유지 OK.

---

### Task 7: 공유 — 카드 이미지(.png) 저장

**Files:**
- Modify: `한화이글스_야구일지/index.html`

- [ ] **Step 1: exportCard 작성(canvas로 직접 그림)**

```js
function exportCard(d){
  if(!d) return;
  const W=600,H=340; const c=document.createElement('canvas'); c.width=W; c.height=H;
  const x=c.getContext('2d');
  x.fillStyle='#1a1a1a'; x.fillRect(0,0,W,H);
  x.fillStyle='#FF6600'; x.fillRect(0,0,W,70);
  x.fillStyle='#fff'; x.font='bold 28px "맑은 고딕",sans-serif'; x.fillText('한화이글스 직관 기록 ⚾',24,46);
  x.font='20px "맑은 고딕",sans-serif';
  const res = d.scoreHanwha!=='' ? (Number(d.scoreHanwha)>Number(d.scoreOpp)?'승리!':(Number(d.scoreHanwha)<Number(d.scoreOpp)?'패배':'무승부')) : '';
  const lines=[
    `${d.date}  (${d.place})`,
    `한화 vs ${d.opp}`,
    d.scoreHanwha!=='' ? `${d.scoreHanwha} : ${d.scoreOpp}   ${res}` : '',
    d.mvp ? `오늘의 MVP: ${d.mvp}` : '',
    d.memo || ''
  ].filter(Boolean);
  lines.forEach((ln,i)=> x.fillText(ln, 24, 120 + i*40));
  const a=document.createElement('a'); a.href=c.toDataURL('image/png'); a.download=`한화직관_${d.date}.png`; a.click();
}
```

- [ ] **Step 2: 카드 저장 확인**

관전일지 목록의 "카드 이미지 저장" 클릭 → `한화직관_YYYY-MM-DD.png` 다운로드. 파일을 열어 검정 배경+주황 헤더+경기 정보가 보이는지 확인.

- [ ] **Step 3: 체크포인트** — png 다운로드 OK.

---

### Task 8: 통계 화면

**Files:**
- Modify: `한화이글스_야구일지/index.html`

- [ ] **Step 1: renderStats 작성**

```js
function renderStats(){
  const ds=getDiaries();
  const watched=ds.filter(d=>d.place==='직관');
  const decided=watched.filter(d=>d.scoreHanwha!==''&&d.scoreOpp!=='');
  const wins=decided.filter(d=>Number(d.scoreHanwha)>Number(d.scoreOpp)).length;
  const rate=decided.length?Math.round(wins/decided.length*100):0;
  const stadiums=[...new Set(watched.map(d=>d.opp&&d.place==='직관'?d.stadium:null))]; // stadium은 기록에 없으므로 아래 보정
  // 구장 정보는 일지에 없으니 경기일정과 매칭해 추정
  const games=getGames();
  const visited=[...new Set(watched.map(d=>{ const g=games.find(x=>x.date===d.date); return g?g.stadium:null; }).filter(Boolean))];
  const byOpp={}; decided.forEach(d=>{ byOpp[d.opp]=byOpp[d.opp]||{w:0,l:0,t:0}; const r=Number(d.scoreHanwha)-Number(d.scoreOpp); byOpp[d.opp][r>0?'w':r<0?'l':'t']++; });
  const mvpCount={}; ds.forEach(d=>{ if(d.mvp){ mvpCount[d.mvp]=(mvpCount[d.mvp]||0)+1; } });
  const topMvp=Object.entries(mvpCount).sort((a,b)=>b[1]-a[1])[0];
  document.getElementById('stats-body').innerHTML=`
    <div class="card"><div>직관 승률</div><div class="stat-num">${rate}%</div><div>${wins}승 / 직관 ${watched.length}회 (승부 가려진 ${decided.length}경기 기준)</div></div>
    <div class="card"><div>관전 횟수</div>직관 ${watched.length}회 · 중계 ${ds.length-watched.length}회 · 합계 ${ds.length}건</div>
    <div class="card"><b>가본 구장</b><br/>${visited.length?visited.join(', '):'기록 없음'}</div>
    <div class="card"><b>상대팀별 전적(승-무-패)</b><br/>${Object.keys(byOpp).length?Object.entries(byOpp).map(([t,r])=>`${t} ${r.w}-${r.t}-${r.l}`).join('<br/>'):'기록 없음'}</div>
    <div class="card"><b>최다 MVP</b><br/>${topMvp?`${topMvp[0]} (${topMvp[1]}회)`:'기록 없음'}</div>`;
}
```

- [ ] **Step 2: 통계 확인**

기록 2~3건(직관 승/패 섞어, MVP 입력) 입력 후 통계 탭. 기대: 승률·횟수·가본 구장(일정 매칭)·상대팀별 전적·최다 MVP 표시.

- [ ] **Step 3: 체크포인트** — 통계 집계 OK.

---

### Task 9: 설정/백업 — 일정 추가·수정, JSON 백업/복원

**Files:**
- Modify: `한화이글스_야구일지/index.html`

- [ ] **Step 1: renderSettings 작성**

```js
function renderSettings(){
  const games=getGames();
  document.getElementById('settings-body').innerHTML=`
    <div class="card">
      <b>경기 일정 추가</b>
      <label>날짜</label><input type="date" id="s-date">
      <label>시간</label><input id="s-time" value="18:30">
      <label>상대팀</label><select id="s-opp">${TEAMS.map(t=>`<option>${t}</option>`).join('')}</select>
      <label>홈/원정</label><select id="s-home"><option value="true">홈</option><option value="false">원정</option></select>
      <label>경기장</label><input id="s-stadium" value="대전">
      <div style="margin-top:8px;"><button class="primary" id="s-add">일정 추가</button></div>
    </div>
    <div class="card">
      <b>백업 / 복원</b><br/>
      <p style="color:#555;font-size:13px;">모든 기록과 일정을 파일 하나로 저장하거나, 그 파일로 되돌릴 수 있어요.</p>
      <button class="primary" id="s-backup">백업 파일 내보내기(.json)</button>
      <label>복원할 파일 선택</label><input type="file" id="s-restore" accept="application/json">
    </div>
    <div class="card">
      <b>등록된 일정 (${games.length}경기)</b>
      <div style="max-height:240px;overflow:auto;font-size:13px;">
      ${games.map(g=>`<div style="display:flex;justify-content:space-between;border-bottom:1px solid var(--line);padding:4px 0;">
        <span>${g.date} ${g.time} vs ${g.opp} (${g.home?'홈':'원정'}/${g.stadium})</span>
        <button class="ghost" data-gdel="${g.date}">삭제</button></div>`).join('')}
      </div>
    </div>`;
  document.getElementById('s-add').onclick=()=>{
    const date=document.getElementById('s-date').value; if(!date){ alert('날짜를 입력하세요'); return; }
    const g={date, time:document.getElementById('s-time').value, opp:document.getElementById('s-opp').value,
      home:document.getElementById('s-home').value==='true', stadium:document.getElementById('s-stadium').value};
    setGames(getGames().filter(x=>x.date!==date).concat(g)); renderSettings();
  };
  document.querySelectorAll('[data-gdel]').forEach(b=> b.onclick=()=>{ setGames(getGames().filter(g=>g.date!==b.dataset.gdel)); renderSettings(); });
  document.getElementById('s-backup').onclick=()=>{
    const data={games:getGames(), diaries:getDiaries(), exportedAt:todayStr()};
    const blob=new Blob([JSON.stringify(data,null,2)],{type:'application/json'});
    const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download=`한화야구일지_백업_${todayStr()}.json`; a.click();
  };
  document.getElementById('s-restore').onchange=(ev)=>{
    const f=ev.target.files[0]; if(!f) return; const r=new FileReader();
    r.onload=()=>{ try{ const d=JSON.parse(r.result);
      if(d.games) setGames(d.games); if(d.diaries) setDiaries(d.diaries);
      alert('복원 완료!'); renderSettings(); }catch(e){ alert('파일을 읽을 수 없습니다.'); } };
    r.readAsText(f);
  };
}
```

- [ ] **Step 2: 설정 확인**

설정 탭. (a) 일정 추가 → 등록 목록과 캘린더에 반영. (b) 일정 삭제 동작. (c) 백업 내보내기 → `.json` 다운로드. (d) 그 파일을 복원으로 선택 → "복원 완료" 후 데이터 유지.

- [ ] **Step 3: 체크포인트** — 일정 편집·백업·복원 OK.

---

### Task 10: 최종 통합 점검

**Files:**
- (없음 — 전체 동작 확인)

- [ ] **Step 1: 전체 시나리오 점검**

새 프로필/`localStorage.clear()` 상태에서 더블클릭 → 시드 일정 자동 적재 → 홈 D-day → 캘린더 → 일지 추가(사진 포함) → 통계 → 카드 저장 → 백업 → 복원. 5개 탭 전부 정상.

- [ ] **Step 2: 콘솔 오류 확인**

개발자도구 콘솔에 빨간 오류가 없는지 확인.

- [ ] **Step 3: 체크포인트** — 전체 플로우 무오류 완료.

---

## Self-Review 결과

- **Spec 커버리지:** 홈(D-day·응원=②, 요약)·캘린더(월별·경기·⚾)·관전일지(③ CRUD·사진)·통계(④ 승률·구장·상대전적·MVP)·공유(⑤ 카드png)·설정/백업(일정편집·⑥ json) — 스펙 4·5절 전 항목이 Task 4~9에 매핑됨. ① 다음경기 D-day=Task4, 캘린더=Task5.
- **Placeholder 스캔:** TBD/TODO 없음. 모든 코드 블록 완성형.
- **타입 일관성:** 경기 객체 키 `{date,time,opp,home,stadium}`로 전 Task 통일(시드 첫 항목 오타는 Step 주의문으로 교정 지시). 일지 객체 `{id,date,opp,place,scoreHanwha,scoreOpp,mvp,memo,photo}` 전 Task 통일. 함수명 `getGames/setGames/getDiaries/setDiaries/renderHome/renderCalendar/renderDiary/renderStats/renderSettings/exportCard` 정의-호출 일치.
- **주의:** 통계의 "가본 구장"은 일지에 구장 필드가 없어 경기일정(date 매칭)으로 추정. 시드에 없는 날짜의 직관 기록은 구장 미표시될 수 있음(허용 범위).
