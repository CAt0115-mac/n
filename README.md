<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,viewport-fit=cover">
<title>以考代背</title>
<style>
:root{
  --primary:#E9B44C;
  --primary-deep:#D39A2C;
  --primary-soft:#FDF3DC;
  --bg:#F8F6F1;
  --card:#FFFFFF;
  --text:#2B2927;
  --muted:#8F8981;
  --line:#EFEAE1;
  --pink:#FBE9E6;
  --pink-deep:#E58D7C;
  --blue:#E8F1FA;
  --blue-deep:#6B9BC3;
  --green:#E9F5EC;
  --green-deep:#5FA877;
  --danger:#D96B5B;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{
  margin:0;
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB","Segoe UI",Roboto,sans-serif;
  background:var(--bg);
  color:var(--text);
  font-size:14px;
  padding-bottom:78px;
}
header{
  position:sticky;top:0;z-index:30;
  background:rgba(248,246,241,.92);
  backdrop-filter:blur(14px);
  padding:12px 16px 8px;
  display:flex;align-items:center;justify-content:space-between;
}
header h1{font-size:18px;margin:0;font-weight:800;letter-spacing:.2px}
.header-sub{font-size:11px;color:var(--muted);margin-top:2px}
.page{display:none;padding:8px 12px 16px}
.page.active{display:block}

/* 顶部暖黄横幅 */
.hero{
  background:linear-gradient(135deg,#F6CD78 0%,#EDB753 100%);
  border-radius:22px;
  padding:16px;
  color:#fff;
  display:flex;align-items:center;justify-content:space-between;
  gap:12px;
  box-shadow:0 8px 20px rgba(233,180,76,.25);
  margin-bottom:12px;
  position:relative;overflow:hidden;
}
.hero::after{
  content:"";position:absolute;right:-20px;top:-20px;width:110px;height:110px;
  border-radius:50%;background:rgba(255,255,255,.18);
}
.hero-left{position:relative;z-index:1}
.hero-tag{font-size:11px;background:rgba(255,255,255,.25);display:inline-block;padding:3px 8px;border-radius:999px;margin-bottom:6px}
.hero-title{font-size:18px;font-weight:800;line-height:1.3}
.hero-desc{font-size:12px;opacity:.92;margin-top:4px}
.ring{
  width:62px;height:62px;border-radius:50%;position:relative;z-index:1;
  background:conic-gradient(#fff var(--deg,0deg), rgba(255,255,255,.3) 0deg);
  display:flex;align-items:center;justify-content:center;flex-shrink:0;
}
.ring-inner{
  width:48px;height:48px;border-radius:50%;background:#F3C25C;
  display:flex;align-items:center;justify-content:center;
  font-size:13px;font-weight:800;color:#fff;
}

/* 图3三宫格快捷入口 */
.quick-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:12px}
.quick-card{
  border-radius:16px;padding:12px 8px;text-align:center;cursor:pointer;
  transition:transform .15s;
}
.quick-card:active{transform:scale(.97)}
.quick-card.q1{background:var(--pink)}
.quick-card.q2{background:var(--blue)}
.quick-card.q3{background:var(--primary-soft)}
.quick-icon{
  width:34px;height:34px;border-radius:12px;margin:0 auto 6px;
  display:flex;align-items:center;justify-content:center;
  background:#fff;
}
.quick-card.q1 .quick-icon{color:var(--pink-deep)}
.quick-card.q2 .quick-icon{color:var(--blue-deep)}
.quick-card.q3 .quick-icon{color:var(--primary-deep)}
.quick-label{font-size:12px;font-weight:700;color:#4A4540}
.quick-num{font-size:10px;color:var(--muted);margin-top:2px}

/* 筛选 tabs */
.tabs{display:flex;gap:8px;overflow-x:auto;padding:2px 0 10px;scrollbar-width:none}
.tabs::-webkit-scrollbar{display:none}
.tabs button{
  white-space:nowrap;border:none;background:#EFECE6;color:#756F67;
  border-radius:999px;padding:7px 14px;font-size:12px;font-weight:600;cursor:pointer;
}
.tabs button.active{background:var(--primary);color:#fff;box-shadow:0 3px 10px rgba(233,180,76,.3)}

/* 图2 瀑布流 */
.feed-wrap{display:flex;gap:10px;align-items:flex-start}
.feed-col{flex:1;min-width:0;display:flex;flex-direction:column;gap:10px}
.feed-card{
  background:#fff;border-radius:18px;overflow:hidden;
  box-shadow:0 2px 10px rgba(43,41,39,.05);
  cursor:pointer;transition:transform .15s;
  border:1px solid rgba(239,234,225,.7);
}
.feed-card:active{transform:scale(.985)}
.feed-cover{
  position:relative;padding:14px 12px 10px;min-height:82px;
  display:flex;flex-direction:column;justify-content:space-between;
}
.feed-cover.tall{min-height:112px}
.feed-cover.short{min-height:72px}
.feed-cover .c-icon{font-size:20px;opacity:.9}
.feed-cover .c-badge{
  position:absolute;top:10px;right:10px;font-size:10px;font-weight:700;
  background:rgba(255,255,255,.85);color:#5A5248;padding:2px 7px;border-radius:999px;
}
.feed-cover .c-word{
  font-size:12px;font-weight:800;color:rgba(43,41,39,.55);
  line-height:1.3;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;
}
.feed-body{padding:10px 12px 12px}
.feed-title{
  font-size:14px;font-weight:800;line-height:1.38;margin-bottom:4px;
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;
}
.feed-ans{
  font-size:12px;color:var(--muted);line-height:1.45;margin-bottom:8px;
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;
}
.feed-foot{display:flex;align-items:center;justify-content:space-between;gap:6px}
.feed-tags{display:flex;gap:4px;align-items:center;flex-wrap:wrap;min-width:0}
.tag{
  display:inline-block;border-radius:6px;padding:2px 6px;font-size:10px;font-weight:600;
  background:#F3F0EA;color:#776F65;white-space:nowrap;
}
.tag.gold{background:var(--primary-soft);color:var(--primary-deep)}
.tag.blue{background:var(--blue);color:var(--blue-deep)}
.tag.green{background:var(--green);color:var(--green-deep)}
.tag.pink{background:var(--pink);color:var(--pink-deep)}
.feed-actions{display:flex;align-items:center;gap:6px;flex-shrink:0}
.icon-btn{
  border:none;background:none;padding:2px;cursor:pointer;color:#B5AEA4;
  display:flex;align-items:center;gap:2px;font-size:10px;font-weight:600;
}
.icon-btn.liked{color:#E58D7C}
.icon-btn.starred{color:var(--primary-deep)}

/* 空状态 */
.empty-box{
  background:#fff;border-radius:20px;padding:36px 20px;text-align:center;
  border:1px dashed #E3DDD2;margin-top:8px;
}
.empty-box .emoji{font-size:34px;margin-bottom:8px}
.empty-box .t{font-weight:800;font-size:15px;margin-bottom:4px}
.empty-box .s{font-size:12px;color:var(--muted);line-height:1.6;margin-bottom:14px}

/* 通用卡片与按钮 */
.card{
  background:#fff;border-radius:16px;padding:12px 14px;margin-bottom:10px;
  box-shadow:0 2px 8px rgba(43,41,39,.04);border:1px solid rgba(239,234,225,.6);
}
.btn{
  background:var(--primary);color:#fff;border:none;border-radius:12px;
  padding:10px 15px;font-size:13px;font-weight:700;cursor:pointer;
  box-shadow:0 3px 10px rgba(233,180,76,.24);
}
.btn.secondary{background:#F0ECE4;color:#5A544C;box-shadow:none}
.btn.danger{background:#FBECE9;color:var(--danger);box-shadow:none}
.btn.small{padding:6px 11px;font-size:12px;border-radius:9px}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.muted{color:var(--muted);font-size:12px}
input,textarea,select{
  font-family:inherit;font-size:14px;border:1px solid #E8E2D8;border-radius:12px;
  padding:10px 12px;background:#FDFCFA;color:var(--text);width:100%;outline:none;
}
input:focus,textarea:focus,select:focus{border-color:var(--primary);background:#fff}
textarea{min-height:110px;resize:vertical;line-height:1.55}

/* 考核/训练题卡 */
.q-box{background:#fff;border-radius:20px;padding:18px;box-shadow:0 4px 14px rgba(43,41,39,.05)}
.q-meta{font-size:11px;color:var(--muted);margin-bottom:8px}
.q-title{font-size:17px;font-weight:800;line-height:1.5;margin-bottom:14px}
.answer-reveal{background:#FAF7F1;border-radius:14px;padding:12px;margin-top:10px;border:1px solid #F0EADF}
.answer-reveal .label{font-size:11px;color:var(--muted);margin-bottom:4px}
.answer-reveal .val{font-size:15px;font-weight:700;line-height:1.5}

/* 弹窗 */
.modal-mask{
  position:fixed;inset:0;background:rgba(43,41,39,.42);z-index:100;
  display:flex;align-items:center;justify-content:center;padding:18px;
}
.modal{
  background:#fff;border-radius:22px;padding:18px;width:100%;max-width:430px;
  max-height:84vh;overflow-y:auto;box-shadow:0 12px 32px rgba(0,0,0,.16);
}
.modal h3{margin:0 0 10px;font-size:16px;font-weight:800}

/* 底部导航：统一 SVG */
nav{
  position:fixed;bottom:0;left:0;right:0;z-index:40;
  background:rgba(255,255,255,.96);
  backdrop-filter:blur(14px);
  border-top:1px solid var(--line);
  display:flex;justify-content:space-around;align-items:center;
  padding:6px 4px calc(6px + env(safe-area-inset-bottom));
}
nav button{
  flex:1;background:none;border:none;cursor:pointer;
  display:flex;flex-direction:column;align-items:center;gap:3px;
  color:#A39B90;font-size:10px;font-weight:600;padding:4px 0;
}
nav button svg{width:21px;height:21px;stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
nav button.active{color:var(--primary-deep)}
nav button.active .nav-dot{
  width:4px;height:4px;border-radius:50%;background:var(--primary);
}

/* 列表项 */
.list-item{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:10px 0;border-bottom:1px solid var(--line)}
.list-item:last-child{border-bottom:none}
.ellipsis{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.stat-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
.stat{background:#fff;border-radius:16px;padding:14px;text-align:center;border:1px solid rgba(239,234,225,.7)}
.stat .num{font-size:22px;font-weight:800;color:var(--primary-deep)}
.stat .lbl{font-size:11px;color:var(--muted);margin-top:2px}
.toast{
  position:fixed;bottom:88px;left:50%;transform:translateX(-50%);
  background:rgba(43,41,39,.88);color:#fff;padding:9px 16px;border-radius:999px;
  font-size:12px;font-weight:600;z-index:200;opacity:0;transition:opacity .25s;pointer-events:none;
}
.toast.show{opacity:1}
</style>
</head>
<body>
<header>
  <div>
    <h1 id="pageTitle">浏览</h1>
    <div class="header-sub" id="pageSub">以考代背 · 瀑布流知识点</div>
  </div>
</header>

<!-- 浏览页 -->
<div id="page-browse" class="page active">
  <div class="hero">
    <div class="hero-left">
      <div class="hero-tag">今日以考代背</div>
      <div class="hero-title" id="heroTitle">先考后背，记得更牢</div>
      <div class="hero-desc" id="heroDesc">今日待考 0 题 · 已掌握 0 个</div>
    </div>
    <div class="ring" id="heroRing" style="--deg:0deg">
      <div class="ring-inner" id="heroRingText">0%</div>
    </div>
  </div>

  <div class="quick-grid">
    <div class="quick-card q1" onclick="go('exam')">
      <div class="quick-icon">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
      </div>
      <div class="quick-label">今日考核</div>
      <div class="quick-num" id="qExamNum">待考 0</div>
    </div>
    <div class="quick-card q2" onclick="go('review')">
      <div class="quick-icon">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 1 1-2.64-6.36"></path><polyline points="21 3 21 9 15 9"></polyline></svg>
      </div>
      <div class="quick-label">错题复习</div>
      <div class="quick-num" id="qWrongNum">错题 0</div>
    </div>
    <div class="quick-card q3" onclick="go('bank')">
      <div class="quick-icon">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"></path></svg>
      </div>
      <div class="quick-label">知识点库</div>
      <div class="quick-num" id="qBankNum">共 0 条</div>
    </div>
  </div>

  <div class="tabs" id="browseTabs"></div>
  <div id="browseContainer"></div>
</div>

<!-- 题库页 -->
<div id="page-bank" class="page">
  <div class="row" style="margin-bottom:10px">
    <button class="btn small" onclick="openImport()">导入知识点</button>
    <button class="btn small secondary" onclick="openExport()">导出知识点</button>
    <button class="btn small secondary" onclick="openAdd()">手动新增</button>
  </div>
  <input id="searchInput" placeholder="搜索知识点 / 答案 / 标签 / 科目" oninput="renderBank()" style="margin-bottom:10px">
  <div class="tabs" id="bankTabs"></div>
  <div id="bankList"></div>
</div>

<!-- 考核页 -->
<div id="page-exam" class="page"><div id="examArea"></div></div>

<!-- 训练页 -->
<div id="page-train" class="page">
  <div class="card">
    <div style="font-weight:800;margin-bottom:8px">专项训练</div>
    <div class="row">
      <button class="btn small" onclick="startTrain('all')">全部随机</button>
      <button class="btn small secondary" onclick="startTrain('wrong')">只刷错题</button>
      <button class="btn small secondary" onclick="startTrain('cold')">不常考抽考</button>
    </div>
    <div class="muted" style="margin-top:10px">按科目 / 标签刷</div>
    <div id="trainFilters" class="row" style="margin-top:8px"></div>
  </div>
  <div id="trainArea"></div>
</div>

<!-- 复习页 -->
<div id="page-review" class="page"><div id="reviewArea"></div></div>

<!-- 设置页 -->
<div id="page-settings" class="page">
  <div class="stat-grid" id="statsGrid"></div>
  <div class="card" style="margin-top:10px">
    <div style="font-weight:800;margin-bottom:8px">每日题量设置</div>
    <div class="row">
      <label style="flex:1">每日新题<input type="number" id="dailyNew" min="0" max="100" style="margin-top:4px"></label>
      <label style="flex:1">每日复习上限<input type="number" id="dailyReview" min="0" max="200" style="margin-top:4px"></label>
    </div>
    <button class="btn small" style="margin-top:10px" onclick="saveSettings()">保存设置</button>
  </div>
  <div class="card">
    <div style="font-weight:800;margin-bottom:8px">回收站</div>
    <div id="trashList"></div>
  </div>
  <div class="card">
    <div style="font-weight:800;margin-bottom:8px">数据管理</div>
    <button class="btn small danger" onclick="clearAll()">清空全部数据</button>
  </div>
</div>

<!-- 底部导航：线条 SVG -->
<nav>
  <button class="active" data-page="browse" onclick="go('browse')">
    <svg viewBox="0 0 24 24"><path d="M3 10.5L12 3l9 7.5"></path><path d="M5 9.5V20h14V9.5"></path><path d="M9.5 20v-6h5v6"></path></svg>
    <span>浏览</span>
  </button>
  <button data-page="bank" onclick="go('bank')">
    <svg viewBox="0 0 24 24"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"></path><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"></path></svg>
    <span>题库</span>
  </button>
  <button data-page="exam" onclick="go('exam')">
    <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"></circle><circle cx="12" cy="12" r="5"></circle><circle cx="12" cy="12" r="1.5" fill="currentColor" stroke="none"></circle></svg>
    <span>考核</span>
  </button>
  <button data-page="train" onclick="go('train')">
    <svg viewBox="0 0 24 24"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>
    <span>训练</span>
  </button>
  <button data-page="review" onclick="go('review')">
    <svg viewBox="0 0 24 24"><path d="M21 12a9 9 0 1 1-2.64-6.36"></path><polyline points="21 3 21 9 15 9"></polyline></svg>
    <span>复习</span>
  </button>
  <button data-page="settings" onclick="go('settings')">
    <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9c.26.6.85 1 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path></svg>
    <span>设置</span>
  </button>
</nav>

<div id="toast" class="toast"></div>
<div id="modalRoot"></div>

<script>
const KEY='kaobei_db_v3';
const LEVELS=['新知识点','初学','熟悉','熟练','不常考'];
const SUBJECTS=['主要','英语'];
let db=loadDB();
let curPage='browse';
let browseSubject='全部';
let bankLevel='全部';
let examState=null;
let trainState=null;

function loadDB(){
  try{
    const r=localStorage.getItem(KEY)||localStorage.getItem('kaobei_db_v2');
    if(r){
      const d=JSON.parse(r);
      d.knowledge=d.knowledge||[];
      d.questions=d.questions||[];
      d.settings=Object.assign({dailyNew:10,dailyReview:20},d.settings||{});
      d.stats=Object.assign({totalAttempts:0,streak:0,lastDate:''},d.stats||{});
      d.trash=d.trash||[];
      return d;
    }
  }catch(e){}
  return{knowledge:[],questions:[],settings:{dailyNew:10,dailyReview:20},stats:{totalAttempts:0,streak:0,lastDate:''},trash:[]};
}
function saveDB(){try{localStorage.setItem(KEY,JSON.stringify(db))}catch(e){toast('保存失败：存储空间不足')}}
function uid(p){return p+'_'+Date.now().toString(36)+Math.random().toString(36).slice(2,6)}
function today(){return new Date().toISOString().slice(0,10)}
function esc(s){return String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function shuffle(a){for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}}

function levelOf(k){
  if(k.cold)return '不常考';
  const c=k.correctCount||0;
  if(c>=10)return '不常考';
  if(c>=6)return '熟练';
  if(c>=3)return '熟悉';
  if(c>=1)return '初学';
  return '新知识点';
}
function nextDue(box){
  const days=[0,1,1,3,7,14,30];
  const d=new Date();
  d.setDate(d.getDate()+(days[box]||0));
  return d.toISOString().slice(0,10);
}
function toast(m){
  const t=document.getElementById('toast');
  t.textContent=m;t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),1800);
}

function showModal(html,onMount){
  document.getElementById('modalRoot').innerHTML=
    '<div class="modal-mask" onclick="if(event.target===this)closeModal()"><div class="modal">'+html+'</div></div>';
  if(onMount)onMount(document.getElementById('modalRoot'));
}
function closeModal(){document.getElementById('modalRoot').innerHTML=''}
function askConfirm(title,msg,onYes,yesText,onNo){
  showModal(
    '<h3>'+esc(title)+'</h3>'+
    '<div style="font-size:14px;line-height:1.65;color:#4A4540;margin-bottom:16px">'+msg+'</div>'+
    '<div class="row" style="justify-content:flex-end">'+
    '<button class="btn secondary" id="confirmNo">取消</button>'+
    '<button class="btn" id="confirmYes">'+esc(yesText||'确定')+'</button>'+
    '</div>',
    root=>{
      root.querySelector('#confirmYes').onclick=()=>{closeModal();onYes()};
      root.querySelector('#confirmNo').onclick=()=>{closeModal();if(onNo)onNo()};
    }
  );
}

/* 答对满10次：移入不常考前先询问 */
function askCold(k){
  askConfirm(
    '移入「不常考」前确认',
    '知识点「'+esc(k.title)+'」已累计答对 '+(k.correctCount||0)+' 次。<br><br>是否现在将它移入「不常考」分类？<br>移入后仍可抽考，只是降低出现频率；若之后答错会自动退回。',
    ()=>{
      k.cold=true;k.coldAsked=true;
      saveDB();toast('已移入「不常考」');renderAll();
    },
    '移入不常考',
    ()=>{
      k.coldAsked=true;
      saveDB();toast('已保留原分类');renderAll();
    }
  );
}

function recordAnswer(q,correct){
  q.attemptCount=(q.attemptCount||0)+1;
  q.lastResult=correct?'correct':'wrong';
  if(correct){
    q.correctCount=(q.correctCount||0)+1;
    q.box=Math.min((q.box||0)+1,6);
  }else{
    q.wrongCount=(q.wrongCount||0)+1;
    q.box=1;
  }
  q.dueDate=nextDue(q.box||0);

  const k=db.knowledge.find(x=>x.id===q.kid);
  if(k){
    k.attemptCount=(k.attemptCount||0)+1;
    k.lastResult=q.lastResult;
    if(correct){
      k.correctCount=(k.correctCount||0)+1;
      if(k.correctCount>=10&&!k.cold&&!k.coldAsked){
        setTimeout(()=>askCold(k),280);
      }
    }else{
      k.wrongCount=(k.wrongCount||0)+1;
      if(k.cold){k.cold=false;k.coldAsked=false}
    }
  }
  db.stats.totalAttempts=(db.stats.totalAttempts||0)+1;
  updateStreak();
  saveDB();
}
function updateStreak(){
  const t=today();
  if(db.stats.lastDate===t)return;
  const y=new Date();y.setDate(y.getDate()-1);
  const ymd=y.toISOString().slice(0,10);
  if(db.stats.lastDate===ymd)db.stats.streak=(db.stats.streak||0)+1;
  else db.stats.streak=1;
  db.stats.lastDate=t;
}

function toggleLike(id,e){
  if(e)e.stopPropagation();
  const k=db.knowledge.find(x=>x.id===id);
  if(!k)return;
  k.liked=!k.liked;
  saveDB();renderBrowse();
}
function toggleStar(id,e){
  if(e)e.stopPropagation();
  const k=db.knowledge.find(x=>x.id===id);
  if(!k)return;
  k.starred=!k.starred;
  saveDB();renderBrowse();
}

function go(page){
  curPage=page;
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.getElementById('page-'+page).classList.add('active');
  document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===page));
  const titles={
    browse:['浏览','以考代背 · 瀑布流知识点'],
    bank:['知识点题库','管理知识点与对应题目'],
    exam:['今日考核','到期复习 + 新题混合抽考'],
    train:['专项训练','按科目、标签、错题突击'],
    review:['错题复习','间隔重复，答错回流'],
    settings:['统计设置','进度、回收站与数据']
  };
  document.getElementById('pageTitle').textContent=titles[page][0];
  document.getElementById('pageSub').textContent=titles[page][1];
  renderAll();
}

function coverTheme(i){
  const themes=[
    {bg:'linear-gradient(135deg,#FDF0D5,#F7D794)',icon:'📘'},
    {bg:'linear-gradient(135deg,#FBE9E6,#F5C6BE)',icon:'📗'},
    {bg:'linear-gradient(135deg,#E8F1FA,#C9DFF5)',icon:'📙'},
    {bg:'linear-gradient(135deg,#E9F5EC,#C7E6D0)',icon:'📕'},
    {bg:'linear-gradient(135deg,#F3ECFA,#DDD0F2)',icon:'📔'},
    {bg:'linear-gradient(135deg,#FFF4E0,#FFE0B2)',icon:'🧠'}
  ];
  return themes[i%themes.length];
}

/* 渲染浏览页：顶部进度 + 三宫格 + 瀑布流 */
function renderBrowse(){
  // 顶部进度
  const totalK=db.knowledge.length;
  const coldK=db.knowledge.filter(k=>levelOf(k)==='不常考').length;
  const pct=totalK?Math.round(coldK/totalK*100):0;
  const ring=document.getElementById('heroRing');
  ring.style.setProperty('--deg',(pct*3.6)+'deg');
  document.getElementById('heroRingText').textContent=pct+'%';
  const pending=buildExam().length;
  document.getElementById('heroDesc').textContent='今日待考 '+pending+' 题 · 不常考 '+coldK+' 个';
  document.getElementById('qExamNum').textContent='待考 '+pending;
  document.getElementById('qWrongNum').textContent='错题 '+db.questions.filter(q=>(q.wrongCount||0)>0).length;
  document.getElementById('qBankNum').textContent='共 '+totalK+' 条';

  const tabs=document.getElementById('browseTabs');
  const subs=['全部',...SUBJECTS];
  tabs.innerHTML=subs.map(s=>
    '<button class="'+(browseSubject===s?'active':'')+'" onclick="browseSubject=\''+s+'\';renderBrowse()">'+s+'</button>'
  ).join('');

  const container=document.getElementById('browseContainer');
  let ks=db.knowledge.slice();
  if(browseSubject!=='全部'){
    ks=ks.filter(k=>(k.subject||'主要')===browseSubject);
  }
  ks.sort((a,b)=>{
    const sa=(b.starred?1:0)-(a.starred?1:0);
    if(sa!==0)return sa;
    return (b.createdAt||'').localeCompare(a.createdAt||'');
  });

  if(!ks.length){
    container.innerHTML=
      '<div class="empty-box">'+
      '<div class="emoji">📚</div>'+
      '<div class="t">还没有知识点</div>'+
      '<div class="s">每个帖子就是一个知识点，支持“知识点 / 答案 / 题目”一一对应导入。</div>'+
      '<button class="btn" onclick="openImport()">去导入知识点</button>'+
      '</div>';
    return;
  }

  // 生成卡片HTML
  const cardsHtml=ks.map((k,idx)=>{
    const lvl=levelOf(k);
    const qn=db.questions.filter(q=>q.kid===k.id).length;
    const theme=coverTheme(idx);
    const sizeClass=idx%5===0?'tall':(idx%3===0?'short':'');
    const lvlClass=lvl==='不常考'?'green':(lvl==='熟练'?'blue':(lvl==='熟悉'?'gold':'pink'));
    return (
      '<div class="feed-card" onclick="openKDetail(\''+k.id+'\')">'+
        '<div class="feed-cover '+sizeClass+'" style="background:'+theme.bg+'">'+
          '<div class="c-icon">'+theme.icon+'</div>'+
          '<span class="c-badge">'+lvl+'</span>'+
          '<div class="c-word">'+esc(k.subject||'主要')+' · '+(k.tag?esc(k.tag):'知识点')+'</div>'+
        '</div>'+
        '<div class="feed-body">'+
          '<div class="feed-title">'+esc(k.title)+'</div>'+
          '<div class="feed-ans">答：'+esc(k.answer)+'</div>'+
          '<div class="feed-foot">'+
            '<div class="feed-tags">'+
              '<span class="tag '+lvlClass+'">'+lvl+'</span>'+
              '<span class="tag">✓'+(k.correctCount||0)+'</span>'+
              '<span class="tag">题'+qn+'</span>'+
            '</div>'+
            '<div class="feed-actions">'+
              '<button class="icon-btn '+(k.liked?'liked':'')+'" onclick="toggleLike(\''+k.id+'\',event)">'+
                '<svg width="13" height="13" viewBox="0 0 24 24" fill="'+(k.liked?'currentColor':'none')+'" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>'+
              '</button>'+
              '<button class="icon-btn '+(k.starred?'starred':'')+'" onclick="toggleStar(\''+k.id+'\',event)">'+
                '<svg width="13" height="13" viewBox="0 0 24 24" fill="'+(k.starred?'currentColor':'none')+'" stroke="currentColor" stroke-width="2"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon></svg>'+
              '</button>'+
            '</div>'+
          '</div>'+
        '</div>'+
      '</div>'
    );
  });

  // 真正两列瀑布流分配
  const left=[],right=[];
  cardsHtml.forEach((html,i)=>(i%2===0?left:right).push(html));
  container.innerHTML=
    '<div class="feed-wrap">'+
      '<div class="feed-col">'+left.join('')+'</div>'+
      '<div class="feed-col">'+right.join('')+'</div>'+
    '</div>';
}

function openKDetail(id){
  const k=db.knowledge.find(x=>x.id===id);
  if(!k)return;
  const qs=db.questions.filter(q=>q.kid===id);
  const lvl=levelOf(k);
  showModal(
    '<h3>'+esc(k.title)+'</h3>'+
    '<div class="row" style="margin-bottom:10px">'+
      '<span class="tag gold">'+lvl+'</span>'+
      '<span class="tag">'+esc(k.tag||'未分类')+'</span>'+
      '<span class="tag blue">'+esc(k.subject||'主要')+'</span>'+
      '<span class="tag">对 '+(k.correctCount||0)+' / 错 '+(k.wrongCount||0)+'</span>'+
    '</div>'+
    '<div class="answer-reveal">'+
      '<div class="label">知识点答案</div>'+
      '<div class="val">'+esc(k.answer)+'</div>'+
    '</div>'+
    '<div style="margin-top:14px;font-weight:800;font-size:13px">关联题目（'+qs.length+'）</div>'+
    (qs.map(q=>
      '<div class="list-item">'+
        '<div style="flex:1;min-width:0">'+
          '<div style="font-size:13px;font-weight:700;line-height:1.4">'+esc(q.question)+'</div>'+
          '<div class="muted">答案：'+esc(q.answer)+' · 对'+(q.correctCount||0)+' 错'+(q.wrongCount||0)+'</div>'+
        '</div>'+
      '</div>'
    ).join('')||'<div class="muted" style="padding:8px 0">暂无题目</div>')+
    '<div class="row" style="margin-top:14px;justify-content:flex-end">'+
      '<button class="btn secondary small" onclick="closeModal();startTrainByKid(\''+k.id+'\')">考它</button>'+
      '<button class="btn danger small" onclick="closeModal();deleteK(\''+k.id+'\')">删除</button>'+
      '<button class="btn small" onclick="closeModal()">关闭</button>'+
    '</div>'
  );
}

/* 题库页 */
function renderBank(){
  const tabs=document.getElementById('bankTabs');
  tabs.innerHTML=['全部',...LEVELS].map(l=>
    '<button class="'+(bankLevel===l?'active':'')+'" onclick="bankLevel=\''+l+'\';renderBank()">'+l+'</button>'
  ).join('');

  const kw=(document.getElementById('searchInput').value||'').trim().toLowerCase();
  let ks=db.knowledge.slice();
  if(bankLevel!=='全部')ks=ks.filter(k=>levelOf(k)===bankLevel);
  if(kw)ks=ks.filter(k=>(k.title+' '+k.answer+' '+(k.tag||'')+' '+(k.subject||'')).toLowerCase().includes(kw));
  ks.sort((a,b)=>(b.createdAt||'').localeCompare(a.createdAt||''));

  const list=document.getElementById('bankList');
  if(!ks.length){
    list.innerHTML='<div class="empty-box"><div class="emoji">🔍</div><div class="t">没有匹配的知识点</div><div class="s">换个关键词或分类试试</div></div>';
    return;
  }
  list.innerHTML=ks.map(k=>{
    const qn=db.questions.filter(q=>q.kid===k.id).length;
    const lvl=levelOf(k);
    return (
      '<div class="card" style="padding:11px 13px">'+
        '<div class="row" style="justify-content:space-between;align-items:flex-start">'+
          '<div style="flex:1;min-width:0">'+
            '<div style="font-weight:800;font-size:14px;line-height:1.4">'+esc(k.title)+'</div>'+
            '<div class="muted" style="margin-top:2px">'+esc(k.answer)+'</div>'+
            '<div style="margin-top:7px">'+
              '<span class="tag '+(lvl==='不常考'?'green':'gold')+'">'+lvl+'</span>'+
              '<span class="tag blue">'+esc(k.subject||'主要')+'</span>'+
              (k.tag?'<span class="tag">'+esc(k.tag)+'</span>':'')+
              '<span class="tag">✓'+(k.correctCount||0)+'</span>'+
              '<span class="tag">题'+qn+'</span>'+
            '</div>'+
          '</div>'+
          '<button class="btn danger small" onclick="deleteK(\''+k.id+'\')">删除</button>'+
        '</div>'+
      '</div>'
    );
  }).join('');
}

function openAdd(){
  showModal(
    '<h3>手动新增知识点</h3>'+
    '<div style="display:grid;gap:8px">'+
      '<input id="addTitle" placeholder="知识点问题（标题）">'+
      '<textarea id="addAnswer" placeholder="知识点答案" style="min-height:70px"></textarea>'+
      '<input id="addTag" placeholder="标签，如：历史">'+
      '<select id="addSubject">'+SUBJECTS.map(s=>'<option value="'+s+'">'+s+'</option>').join('')+'</select>'+
      '<textarea id="addQs" placeholder="关联题目，每行一道：题目|答案" style="min-height:80px"></textarea>'+
    '</div>'+
    '<div class="row" style="margin-top:12px;justify-content:flex-end">'+
      '<button class="btn secondary" onclick="closeModal()">取消</button>'+
      '<button class="btn" id="addSave">保存</button>'+
    '</div>',
    root=>{
      root.querySelector('#addSave').onclick=()=>{
        const title=root.querySelector('#addTitle').value.trim();
        const answer=root.querySelector('#addAnswer').value.trim();
        if(!title||!answer){toast('标题和答案不能为空');return}
        const tag=root.querySelector('#addTag').value.trim();
        const subject=root.querySelector('#addSubject').value;
        const qLines=root.querySelector('#addQs').value.split('\n').map(s=>s.trim()).filter(Boolean);
        addKnowledge({title,answer,tag,subject,questions:qLines});
        closeModal();toast('已添加');renderAll();
      };
    }
  );
}

function addKnowledge({title,answer,tag,subject,questions}){
  const kid=uid('k');
  const now=new Date().toISOString();
  db.knowledge.push({
    id:kid,title,answer,tag:tag||'',subject:subject||'主要',
    correctCount:0,wrongCount:0,attemptCount:0,lastResult:'new',
    cold:false,coldAsked:false,liked:false,starred:false,createdAt:now
  });
  (questions||[]).forEach(line=>{
    const p=line.split('|');
    if(p.length<2)return;
    const q=p[0].trim(),a=p[1].trim();
    if(q&&a){
      db.questions.push({
        id:uid('q'),kid,question:q,answer:a,
        correctCount:0,wrongCount:0,attemptCount:0,lastResult:'new',
        box:0,dueDate:today()
      });
    }
  });
  saveDB();
  return kid;
}

/* 删除知识点：先确认，再级联删除关联题目 */
function deleteK(id){
  const k=db.knowledge.find(x=>x.id===id);
  if(!k)return;
  const qs=db.questions.filter(q=>q.kid===id);
  askConfirm(
    '删除知识点前确认',
    '将删除知识点「'+esc(k.title)+'」以及其关联的 <b>'+qs.length+'</b> 道题目。<br><br>删除后会放进回收站，可在「设置 → 回收站」恢复。确定删除吗？',
    ()=>{
      db.trash.push({type:'knowledge',data:k,questions:qs,deletedAt:new Date().toISOString()});
      db.knowledge=db.knowledge.filter(x=>x.id!==id);
      db.questions=db.questions.filter(q=>q.kid!==id);
      saveDB();toast('已删除，可在回收站恢复');renderAll();
    },
    '确认删除'
  );
}

/* 导入 */
function openImport(){
  showModal(
    '<h3>导入知识点（一对一）</h3>'+
    '<div class="muted" style="margin-bottom:8px;line-height:1.65">'+
      '每个知识点一个块，块之间用 <b>---</b> 分隔。<br>'+
      '<code>知识点：标题</code><br>'+
      '<code>答案：知识点答案</code><br>'+
      '<code>题目：题目|答案</code>（可多行）<br>'+
      '<code>标签：历史</code>（可选）<br>'+
      '<code>科目：主要 / 英语</code>（可选）'+
    '</div>'+
    '<textarea id="importText" placeholder="知识点：唐朝建立时间&#10;答案：618年&#10;题目：唐朝建立于哪一年？|618年&#10;题目：唐朝开国皇帝是谁？|李渊&#10;标签：历史&#10;科目：主要&#10;---&#10;知识点：apple&#10;答案：苹果&#10;题目：apple 的中文？|苹果&#10;科目：英语"></textarea>'+
    '<div class="row" style="margin-top:10px;justify-content:space-between">'+
      '<button class="btn secondary small" id="fillDemo">填入示例</button>'+
      '<div class="row">'+
        '<button class="btn secondary" onclick="closeModal()">取消</button>'+
        '<button class="btn" id="importBtn">解析并预览</button>'+
      '</div>'+
    '</div>',
    root=>{
      root.querySelector('#fillDemo').onclick=()=>{
        root.querySelector('#importText').value=
          '知识点：唐朝建立时间\n答案：618年\n题目：唐朝建立于哪一年？|618年\n题目：唐朝开国皇帝是谁？|李渊\n标签：历史\n科目：主要\n---\n知识点：apple\n答案：苹果\n题目：apple 的中文意思？|苹果\n题目：apple 的复数？|apples\n标签：词汇\n科目：英语';
      };
      root.querySelector('#importBtn').onclick=()=>{
        const result=parseImport(root.querySelector('#importText').value);
        if(!result.blocks.length){toast('没有解析到有效知识点');return}
        closeModal();previewImport(result);
      };
    }
  );
}

function parseImport(text){
  const rawBlocks=text.split(/\n\s*---\s*\n/).map(s=>s.trim()).filter(Boolean);
  const blocks=[];
  rawBlocks.forEach(b=>{
    const lines=b.split('\n').map(s=>s.trim()).filter(Boolean);
    let title='',answer='',tag='',subject='主要',currentKey='';
    const questions=[];
    lines.forEach(line=>{
      const m=line.match(/^(知识点|标题|答案|题目|标签|科目)[：:]\s*(.*)$/);
      if(m){
        currentKey=m[1];
        const val=m[2].trim();
        if(currentKey==='知识点'||currentKey==='标题')title=val;
        else if(currentKey==='答案')answer=val;
        else if(currentKey==='标签')tag=val;
        else if(currentKey==='科目')subject=val;
        else if(currentKey==='题目')questions.push(val);
      }else if(currentKey==='题目')questions.push(line);
      else if(currentKey==='答案')answer+=(answer?'\n':'')+line;
    });
    if(title&&answer){
      blocks.push({
        title,answer,tag,
        subject:SUBJECTS.includes(subject)?subject:'主要',
        questions
      });
    }
  });
  return{blocks};
}

function previewImport(result){
  const blocks=result.blocks;
  const totalQ=blocks.reduce((n,b)=>n+b.questions.filter(l=>l.includes('|')).length,0);
  showModal(
    '<h3>导入预览</h3>'+
    '<div style="margin-bottom:10px">将导入 <b>'+blocks.length+'</b> 个知识点，<b>'+totalQ+'</b> 道关联题目。</div>'+
    '<div style="max-height:220px;overflow:auto;border:1px solid #EFEAE1;border-radius:12px;padding:8px;font-size:12px">'+
      blocks.map(b=>
        '<div style="padding:7px 0;border-bottom:1px solid #F3F0EA">'+
          '<b>'+esc(b.title)+'</b> <span class="tag blue">'+esc(b.subject)+'</span>'+
          '<br><span class="muted">答案：'+esc(b.answer).slice(0,90)+'</span>'+
          '<br><span class="muted">题目：'+b.questions.length+' 道</span>'+
        '</div>'
      ).join('')+
    '</div>'+
    '<div class="row" style="margin-top:12px;justify-content:flex-end">'+
      '<button class="btn secondary" onclick="closeModal()">取消</button>'+
      '<button class="btn" id="confirmImport">确认导入</button>'+
    '</div>',
    root=>{
      root.querySelector('#confirmImport').onclick=()=>{
        let imported=0,skipped=0;
        blocks.forEach(b=>{
          const dup=db.knowledge.find(k=>k.title===b.title&&(k.subject||'主要')===b.subject);
          if(dup){skipped++;return}
          addKnowledge({title:b.title,answer:b.answer,tag:b.tag,subject:b.subject,questions:b.questions});
          imported++;
        });
        saveDB();closeModal();
        toast('已导入 '+imported+' 个知识点'+(skipped?'，跳过重复 '+skipped+' 个':''));
        renderAll();
      };
    }
  );
}

/* 导出 */
function exportText(){
  return db.knowledge.map(k=>{
    const qs=db.questions.filter(q=>q.kid===k.id);
    const lines=['知识点：'+k.title,'答案：'+k.answer];
    qs.forEach(q=>lines.push('题目：'+q.question+'|'+q.answer));
    if(k.tag)lines.push('标签：'+k.tag);
    lines.push('科目：'+(k.subject||'主要'));
    return lines.join('\n');
  }).join('\n---\n');
}
function openExport(){
  showModal(
    '<h3>导出知识点</h3>'+
    '<div class="muted" style="margin-bottom:8px">复制下方文本即可备份，格式与导入完全一致。</div>'+
    '<textarea id="exportText" style="min-height:220px" readonly>'+esc(exportText())+'</textarea>'+
    '<div class="row" style="margin-top:12px;justify-content:flex-end">'+
      '<button class="btn secondary" onclick="copyExport()">复制文本</button>'+
      '<button class="btn" onclick="closeModal()">关闭</button>'+
    '</div>'
  );
}
function copyExport(){
  const ta=document.getElementById('exportText');
  ta.select();
  try{document.execCommand('copy');toast('已复制')}catch(e){toast('请手动复制')}
}

/* 今日考核 */
function buildExam(){
  const t=today();
  const due=db.questions.filter(q=>q.dueDate&&q.dueDate<=t&&(q.attemptCount||0)>0);
  const newQs=db.questions.filter(q=>(q.attemptCount||0)===0);
  const review=due.slice(0,db.settings.dailyReview);
  const fresh=newQs.slice(0,db.settings.dailyNew);
  const ids=new Set(),list=[];
  [...review,...fresh].forEach(q=>{
    if(!ids.has(q.id)){ids.add(q.id);list.push(q)}
  });
  if(!list.length&&db.questions.length){
    list.push(...db.questions.slice(0,db.settings.dailyNew||10));
  }
  return list;
}

function renderExam(){
  const area=document.getElementById('examArea');
  if(!db.questions.length){
    area.innerHTML='<div class="empty-box"><div class="emoji">🎯</div><div class="t">还没有题目</div><div class="s">先去「题库」导入知识点和题目，再进行今日考核。</div><button class="btn" onclick="openImport()">导入知识点</button></div>';
    return;
  }
  if(!examState){
    examState={list:buildExam(),idx:0,correct:0,revealed:false,userAnswer:''};
  }
  const st=examState;
  if(st.idx>=st.list.length){
    area.innerHTML=
      '<div class="q-box" style="text-align:center">'+
        '<div style="font-size:40px;margin-bottom:8px">🎉</div>'+
        '<h2 style="margin:0 0 8px;font-size:19px">今日考核完成</h2>'+
        '<div class="muted" style="margin-bottom:16px">共 '+st.list.length+' 题，答对 '+st.correct+' 题，正确率 '+(st.list.length?Math.round(st.correct/st.list.length*100):0)+'%</div>'+
        '<button class="btn" onclick="examState=null;renderExam()">再来一轮</button>'+
      '</div>';
    return;
  }
  const q=st.list[st.idx];
  const k=db.knowledge.find(x=>x.id===q.kid);
  area.innerHTML=
    '<div class="q-box">'+
      '<div class="q-meta">第 '+(st.idx+1)+' / '+st.list.length+' 题 · '+esc(k?k.subject:'主要')+' · '+esc(k?k.tag:'')+'</div>'+
      '<div class="q-title">'+esc(q.question)+'</div>'+
      (!st.revealed
        ? '<input id="examInput" placeholder="输入答案" autocomplete="off" onkeydown="if(event.key===\'Enter\')submitExam()">'+
          '<div class="row" style="margin-top:12px">'+
            '<button class="btn" onclick="submitExam()">提交</button>'+
            '<button class="btn secondary" onclick="revealExam()">不会，看答案</button>'+
          '</div>'
        : '<div class="answer-reveal"><div class="label">正确答案</div><div class="val">'+esc(q.answer)+'</div></div>'+
          '<div class="muted" style="margin-top:8px">你的答案：'+esc(st.userAnswer||'（未作答）')+'</div>'+
          '<div class="row" style="margin-top:12px">'+
            '<button class="btn" onclick="selfEval(true)">我答对了</button>'+
            '<button class="btn secondary" onclick="selfEval(false)">我答错了</button>'+
          '</div>'
      )+
    '</div>';
}
function submitExam(){
  const st=examState;
  if(!st||st.revealed)return;
  st.userAnswer=document.getElementById('examInput').value;
  st.revealed=true;
  renderExam();
}
function revealExam(){
  const st=examState;
  if(!st)return;
  st.userAnswer=document.getElementById('examInput')?.value||'';
  st.revealed=true;
  renderExam();
}
function selfEval(correct){
  const st=examState;
  if(!st)return;
  recordAnswer(st.list[st.idx],correct);
  if(correct)st.correct++;
  st.idx++;
  st.revealed=false;
  st.userAnswer='';
  renderExam();
  renderBrowse();
}

/* 专项训练 */
function renderTrainFilters(){
  const el=document.getElementById('trainFilters');
  const tags=[...new Set(db.knowledge.map(k=>k.tag).filter(Boolean))];
  el.innerHTML=
    SUBJECTS.map(s=>'<button class="btn small secondary" onclick="startTrainBySubject(\''+s+'\')">'+s+'</button>').join('')+
    tags.map(t=>'<button class="btn small secondary" onclick="startTrainByTag(\''+esc(t)+'\')">#'+esc(t)+'</button>').join('');
}
function startTrain(mode){
  let qs=db.questions.slice();
  if(mode==='wrong')qs=qs.filter(q=>(q.wrongCount||0)>0);
  else if(mode==='cold')qs=qs.filter(q=>{
    const k=db.knowledge.find(x=>x.id===q.kid);
    return k&&k.cold;
  });
  shuffle(qs);
  if(!qs.length){toast('没有符合条件的题目');return}
  trainState={list:qs.slice(0,20),idx:0,correct:0,revealed:false,userAnswer:''};
  renderTrain();
}
function startTrainByKid(kid){
  const qs=db.questions.filter(q=>q.kid===kid);
  if(!qs.length){toast('该知识点没有题目');return}
  trainState={list:qs,idx:0,correct:0,revealed:false,userAnswer:''};
  go('train');renderTrain();
}
function startTrainBySubject(s){
  const kids=new Set(db.knowledge.filter(k=>(k.subject||'主要')===s).map(k=>k.id));
  const qs=db.questions.filter(q=>kids.has(q.kid));
  if(!qs.length){toast('该科目没有题目');return}
  shuffle(qs);
  trainState={list:qs.slice(0,20),idx:0,correct:0,revealed:false,userAnswer:''};
  renderTrain();
}
function startTrainByTag(t){
  const kids=new Set(db.knowledge.filter(k=>k.tag===t).map(k=>k.id));
  const qs=db.questions.filter(q=>kids.has(q.kid));
  if(!qs.length){toast('该标签没有题目');return}
  shuffle(qs);
  trainState={list:qs.slice(0,20),idx:0,correct:0,revealed:false,userAnswer:''};
  renderTrain();
}
function renderTrain(){
  renderTrainFilters();
  const area=document.getElementById('trainArea');
  if(!trainState){
    area.innerHTML='<div class="empty-box"><div class="emoji">⚡</div><div class="t">选择模式开始训练</div><div class="s">可以只刷错题、抽考不常考，或按科目/标签刷。</div></div>';
    return;
  }
  const st=trainState;
  if(st.idx>=st.list.length){
    area.innerHTML=
      '<div class="q-box" style="text-align:center">'+
        '<div style="font-size:36px">✅</div>'+
        '<h3>训练完成</h3>'+
        '<div class="muted">答对 '+st.correct+' / '+st.list.length+'</div>'+
        '<button class="btn" style="margin-top:12px" onclick="trainState=null;renderTrain()">再来</button>'+
      '</div>';
    return;
  }
  const q=st.list[st.idx];
  area.innerHTML=
    '<div class="q-box">'+
      '<div class="q-meta">'+(st.idx+1)+' / '+st.list.length+'</div>'+
      '<div class="q-title">'+esc(q.question)+'</div>'+
      (!st.revealed
        ? '<input id="trainInput" placeholder="输入答案" onkeydown="if(event.key===\'Enter\')submitTrain()">'+
          '<div class="row" style="margin-top:12px">'+
            '<button class="btn" onclick="submitTrain()">提交</button>'+
            '<button class="btn secondary" onclick="revealTrain()">看答案</button>'+
          '</div>'
        : '<div class="answer-reveal"><div class="label">正确答案</div><div class="val">'+esc(q.answer)+'</div></div>'+
          '<div class="muted" style="margin-top:8px">你的答案：'+esc(st.userAnswer||'（未作答）')+'</div>'+
          '<div class="row" style="margin-top:12px">'+
            '<button class="btn" onclick="trainSelf(true)">对</button>'+
            '<button class="btn secondary" onclick="trainSelf(false)">错</button>'+
          '</div>'
      )+
    '</div>';
}
function submitTrain(){
  const st=trainState;
  if(!st||st.revealed)return;
  st.userAnswer=document.getElementById('trainInput').value;
  st.revealed=true;
  renderTrain();
}
function revealTrain(){
  const st=trainState;
  if(!st)return;
  st.userAnswer=document.getElementById('trainInput')?.value||'';
  st.revealed=true;
  renderTrain();
}
function trainSelf(correct){
  const st=trainState;
  if(!st)return;
  recordAnswer(st.list[st.idx],correct);
  if(correct)st.correct++;
  st.idx++;
  st.revealed=false;
  st.userAnswer='';
  renderTrain();
  renderBrowse();
}

/* 错题复习 */
function renderReview(){
  const area=document.getElementById('reviewArea');
  const wrong=db.questions.filter(q=>(q.wrongCount||0)>0);
  wrong.sort((a,b)=>(b.wrongCount||0)-(a.wrongCount||0));
  if(!wrong.length){
    area.innerHTML='<div class="empty-box"><div class="emoji">🌿</div><div class="t">暂无错题</div><div class="s">答错或模糊的题目会回流到这里，按间隔重复复习。</div></div>';
    return;
  }
  area.innerHTML=
    '<div class="card">'+
      '<div class="row" style="justify-content:space-between">'+
        '<div style="font-weight:800">错题本（'+wrong.length+'）</div>'+
        '<button class="btn small" onclick="startTrain(\'wrong\')">开始刷错题</button>'+
      '</div>'+
    '</div>'+
    wrong.map(q=>{
      const k=db.knowledge.find(x=>x.id===q.kid);
      return (
        '<div class="card" style="padding:11px 13px">'+
          '<div style="font-weight:700;font-size:13px;line-height:1.4">'+esc(q.question)+'</div>'+
          '<div class="muted" style="margin-top:4px">答案：'+esc(q.answer)+'</div>'+
          '<div style="margin-top:6px">'+
            '<span class="tag pink">错 '+(q.wrongCount||0)+' 次</span>'+
            '<span class="tag">对 '+(q.correctCount||0)+' 次</span>'+
            (k?'<span class="tag blue">'+esc(k.title)+'</span>':'')+
          '</div>'+
        '</div>'
      );
    }).join('');
}

/* 设置 */
function renderSettings(){
  const ks=db.knowledge;
  const mastered=ks.filter(k=>levelOf(k)==='不常考').length;
  const wrongK=ks.filter(k=>(k.wrongCount||0)>0).length;
  document.getElementById('statsGrid').innerHTML=
    '<div class="stat"><div class="num">'+ks.length+'</div><div class="lbl">知识点</div></div>'+
    '<div class="stat"><div class="num">'+db.questions.length+'</div><div class="lbl">题目</div></div>'+
    '<div class="stat"><div class="num">'+mastered+'</div><div class="lbl">不常考</div></div>'+
    '<div class="stat"><div class="num">'+wrongK+'</div><div class="lbl">有错题知识点</div></div>'+
    '<div class="stat"><div class="num">'+(db.stats.streak||0)+'</div><div class="lbl">连续打卡</div></div>'+
    '<div class="stat"><div class="num">'+(db.stats.totalAttempts||0)+'</div><div class="lbl">累计答题</div></div>';
  document.getElementById('dailyNew').value=db.settings.dailyNew;
  document.getElementById('dailyReview').value=db.settings.dailyReview;

  const trash=document.getElementById('trashList');
  if(!db.trash.length){
    trash.innerHTML='<div class="muted">回收站为空</div>';
  }else{
    trash.innerHTML=db.trash.map((t,i)=>
      '<div class="list-item">'+
        '<div style="flex:1;min-width:0">'+
          '<div class="ellipsis" style="font-weight:700">'+esc(t.data.title)+'</div>'+
          '<div class="muted">'+esc(t.deletedAt.slice(0,16).replace('T',' '))+' · 含 '+t.questions.length+' 题</div>'+
        '</div>'+
        '<button class="btn small secondary" onclick="restoreTrash('+i+')">恢复</button>'+
      '</div>'
    ).join('');
  }
}
function restoreTrash(i){
  const t=db.trash[i];
  if(!t)return;
  db.knowledge.push(t.data);
  t.questions.forEach(q=>db.questions.push(q));
  db.trash.splice(i,1);
  saveDB();toast('已恢复');renderAll();
}
function saveSettings(){
  db.settings.dailyNew=Math.max(0,parseInt(document.getElementById('dailyNew').value)||0);
  db.settings.dailyReview=Math.max(0,parseInt(document.getElementById('dailyReview').value)||0);
  saveDB();toast('已保存');examState=null;
}
function clearAll(){
  askConfirm(
    '清空全部数据',
    '将删除所有知识点、题目、统计和回收站，且不可恢复。确定清空吗？',
    ()=>{
      db={knowledge:[],questions:[],settings:{dailyNew:10,dailyReview:20},stats:{totalAttempts:0,streak:0,lastDate:''},trash:[]};
      saveDB();examState=null;trainState=null;toast('已清空');renderAll();
    },
    '确认清空'
  );
}

function renderAll(){
  if(curPage==='browse')renderBrowse();
  else if(curPage==='bank')renderBank();
  else if(curPage==='exam')renderExam();
  else if(curPage==='train')renderTrain();
  else if(curPage==='review')renderReview();
  else if(curPage==='settings')renderSettings();
}
renderAll();
</script>
</body>
</html>
