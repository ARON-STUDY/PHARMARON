```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PHARMARON | نظام إدارة الصيدليات</title>
<meta name="claude:search" content="نظام إدارة صيدلية بالعربية. يتيح بيع الأدوية عبر الكاشير، وإدارة المنتجات والمخزون، ومتابعة مبيعات وأرباح اليوم بالدينار العراقي. تصميم داكن وفاتح بقائمة جانبية، يشبه أنظمة نقاط البيع POS.">
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
:root{--navy:#0b2447;--teal:#1d6fe8;--tl:#e8f0fe;--bg:#f3f6fb;--w:#fff;--text:#1f2f46;--muted:#66768d;--bd:#e3e9f2;--head:#0b2447;--in:#f6f8fc;--red:#e5484d;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0c1626;--w:#13223a;--text:#dbe4f2;--muted:#8b9bb4;--bd:#22344f;--head:#fff;--in:#0f1c31;--tl:#16305c;--teal:#3b82f6;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0c1626;--w:#13223a;--text:#dbe4f2;--muted:#8b9bb4;--bd:#22344f;--head:#fff;--in:#0f1c31;--tl:#16305c;--teal:#3b82f6;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);height:100%}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Tajawal',Tahoma,sans-serif;background:var(--bg);color:var(--text);min-height:100%}
button,input,select{font-family:inherit;font-size:14px}button{cursor:pointer;border:0}
.sidebar{width:250px;background:#0b2447;color:#fff;position:fixed;right:0;top:0;bottom:0;display:flex;flex-direction:column;padding:calc(22px + env(safe-area-inset-top,0px)) 16px calc(22px + env(safe-area-inset-bottom,0px));z-index:10}
.brand{display:flex;align-items:center;gap:12px;padding:4px 8px 22px;border-bottom:1px solid rgba(255,255,255,.1)}
.bi{width:42px;height:42px;border-radius:13px;background:linear-gradient(135deg,#4d8dff,#1558c0);display:grid;place-items:center;font-size:24px;font-weight:800}
.bn{font-size:21px;font-weight:800}.bn span{color:#6ea8ff}.bs{font-size:9px;color:#aab9c8}
.mt{font-size:11px;color:#8298ad;padding:20px 12px 8px}
.menu{display:flex;flex-direction:column;gap:4px}
.mi{display:flex;align-items:center;gap:12px;width:100%;padding:11px 14px;border-radius:10px;color:#c1ceda;background:transparent;text-align:right}
.mi:hover{background:rgba(255,255,255,.07);color:#fff}
.mi.active{background:linear-gradient(90deg,#1558c0,#1d6fe8);color:#fff}
.main{margin-right:250px}
.topbar{position:sticky;top:env(safe-area-inset-top,0px);height:68px;background:var(--w);border-bottom:1px solid var(--bd);display:flex;align-items:center;gap:12px;padding:0 28px;z-index:5}
.topbar h1{font-size:19px;font-weight:800;color:var(--head)}.topbar p{font-size:11px;color:var(--muted)}
.burger{display:none;width:39px;height:39px;border-radius:10px;background:var(--in);color:var(--head);font-size:20px}
.dt{margin-right:auto;font-size:12px;color:var(--muted)}
.content{padding:26px 28px 40px;max-width:1400px;margin:auto}
.stats,.quick{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:15px;margin-bottom:24px}
.card{background:var(--w);border:1px solid var(--bd);border-radius:15px;padding:18px;box-shadow:0 4px 18px rgba(16,43,70,.05)}
.sl{font-size:12px;color:var(--muted)}.sv{font-size:22px;font-weight:800;color:var(--head);margin-top:8px}
h3{font-size:16px;font-weight:800;color:var(--head);margin-bottom:12px}
.qc{text-align:right;color:var(--text);transition:.2s}.qc:hover{transform:translateY(-3px);border-color:#a9c6f7}
.qc b{display:block;font-size:15px;color:var(--head);margin:6px 0 4px}.qc small{color:var(--muted)}
.qi{font-size:24px;color:var(--teal)}
.tw{overflow-x:auto}table{width:100%;border-collapse:collapse;font-size:13px}
th,td{padding:10px 8px;text-align:right;border-bottom:1px solid var(--bd);white-space:nowrap}th{color:var(--muted);font-weight:500}
.btn{background:var(--teal);color:#fff;border-radius:10px;padding:10px 16px;font-weight:700}
.btn.sm{padding:5px 10px;font-size:12px}.btn.red{background:var(--red)}.btn.gray{background:var(--in);color:var(--text);border:1px solid var(--bd)}
input,select{background:var(--in);border:1px solid var(--bd);color:var(--text);border-radius:10px;padding:10px 12px;width:100%;outline:0}
input:focus,select:focus{border-color:var(--teal)}
label{font-size:11px;color:var(--muted);display:block;margin-bottom:4px}
.pos{display:grid;grid-template-columns:1.5fr 1fr;gap:15px;align-items:start}
.pl{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px;margin-top:12px;max-height:60vh;overflow:auto}
.pb{background:var(--in);border:1px solid var(--bd);border-radius:12px;padding:12px;text-align:right;color:var(--text)}
.pb:hover{border-color:var(--teal)}.pb b{display:block;font-size:13px}.pb small{color:var(--muted)}
.ci{display:flex;align-items:center;gap:8px;padding:9px 0;border-bottom:1px solid var(--bd);font-size:13px}.ci span:first-child{flex:1}
.q{background:var(--in);border:1px solid var(--bd);color:var(--text);width:26px;height:26px;border-radius:8px}
.tot{display:flex;justify-content:space-between;font-size:18px;font-weight:800;color:var(--head);margin:14px 0}
.low{color:var(--red);font-weight:700}.empty{color:var(--muted);text-align:center;padding:22px}
.toast{position:fixed;bottom:calc(22px + env(safe-area-inset-bottom,0px));left:50%;transform:translateX(-50%);background:#0b2447;color:#fff;padding:11px 20px;border-radius:12px;z-index:200;display:none;font-size:13px}
.cam{position:fixed;inset:0;background:#000;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px}.cam video{width:100%;max-height:75vh;object-fit:cover}.ov{display:none}
@media(max-width:1000px){.stats,.quick{grid-template-columns:repeat(2,1fr)}.pos{grid-template-columns:1fr}}
@media(max-width:760px){.sidebar{transform:translateX(100%);transition:.25s}.sidebar.open{transform:none}.ov.show{display:block;position:fixed;inset:0;background:rgba(5,20,35,.45);z-index:8}.main{margin-right:0}.burger{display:block}.topbar{padding:0 14px}.dt{display:none}.content{padding:18px 14px 35px}.sv{font-size:18px}}
.big{font-size:16px;padding:14px 16px}
.rs{position:absolute;right:18px;left:18px;top:calc(100% - 6px);background:var(--w);border:1px solid var(--bd);border-radius:12px;box-shadow:0 10px 28px rgba(16,43,70,.18);z-index:20;max-height:50vh;overflow:auto}
.rs:empty{display:none}
.ri{display:flex;justify-content:space-between;align-items:center;gap:12px;width:100%;text-align:right;padding:11px 14px;background:transparent;color:var(--text);border-bottom:1px solid var(--bd)}.ri:last-child{border-bottom:0}.ri em{font-style:normal;font-weight:700;color:var(--teal);white-space:nowrap;background:var(--tl);padding:4px 10px;border-radius:8px;font-size:12px}
.ri:hover{background:var(--in)}.ri b{display:block;font-size:14px}.ri small{color:var(--muted)}
.inv{display:grid;grid-template-columns:minmax(0,1fr) 320px;gap:15px;align-items:start}.inv>*{min-width:0}#sm{position:sticky;top:calc(84px + env(safe-area-inset-top,0px))}
.sr{display:flex;justify-content:space-between;margin:10px 0;font-size:13px}
.qn{width:72px;padding:6px 8px}td select{width:auto;padding:6px 8px}
@media(max-width:1000px){.inv{grid-template-columns:minmax(0,1fr)}#sm{position:static}}
.bg{display:inline-block;padding:3px 10px;border-radius:20px;font-size:11px;font-weight:700}.bg.r{background:#fbe9e9;color:#c24a4a}.bg.o{background:#fff1de;color:#c27a1d}.bg.g{background:#e6f6ef;color:#1b9a6c}.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
#rc{display:none}
@media print{body>*:not(#rc){display:none!important}#rc{display:block;width:72mm;margin:0 auto;color:#000;background:#fff;font-size:12px;line-height:1.6}#rc table{width:100%;border-collapse:collapse}#rc td{padding:3px 0;border-bottom:1px dashed #999;white-space:normal;font-size:12px}#rc td:last-child{text-align:left;white-space:nowrap}@page{margin:4mm}}
.lg{position:fixed;inset:0;background:var(--bg);z-index:100;display:none;align-items:center;justify-content:center;padding:20px}.lg.show{display:flex}.lgc{width:100%;max-width:360px}
.sbot{margin-top:auto;border-top:1px solid rgba(255,255,255,.1);padding-top:14px;display:flex;align-items:center;gap:10px;font-size:13px}.sbot .av{width:36px;height:36px;border-radius:11px;background:#24516b;display:grid;place-items:center;font-weight:700;flex:none}.sbot small{display:block;font-size:10px;color:#aab9c8}.sbot button{margin-right:auto;background:rgba(255,255,255,.12);color:#fff;border-radius:8px;padding:6px 10px;font-size:12px}
@media(max-width:760px){#sy{display:block;margin-right:auto}}
.tg{width:39px;height:39px;border-radius:10px;background:var(--in);color:var(--head);font-size:18px;flex:none;border:1px solid var(--bd)}
#bn{display:none;background:#fff1de;color:#7a4f10;padding:10px 28px;font-size:13px;border-bottom:1px solid #f0d9b5}#bn.show{display:block}#bn a{color:#7a4f10;font-weight:700}
.ic{vertical-align:middle;flex:none}.btn .ic{margin-inline-end:4px}.btn.sm .ic{margin:0}.dt .ic{margin-inline-end:4px}.burger .ic,.tg .ic{display:block;margin:auto}
.dot{display:inline-block;width:8px;height:8px;border-radius:50%;background:currentColor;vertical-align:middle}
.btn[disabled]{opacity:.45;cursor:default}
.md{position:fixed;inset:0;background:rgba(5,20,35,.55);z-index:90;display:none;align-items:center;justify-content:center;padding:16px}.md.show{display:flex}.mdc{width:100%;max-width:560px;max-height:90vh;overflow:auto}
summary{list-style-position:inside}

/* ===== visual polish ===== */
body{font-size:14px;-webkit-font-smoothing:antialiased}
.sidebar{width:276px;transform:translateX(105%);transition:transform .28s cubic-bezier(.4,0,.2,1);z-index:60;border-radius:22px 0 0 22px}
.sidebar.open{transform:none;box-shadow:-14px 0 44px rgba(5,20,35,.38)}
.ov.show{display:block;position:fixed;inset:0;background:rgba(5,20,35,.45);backdrop-filter:blur(2px);z-index:50}
.main{margin-right:0!important;width:100%!important}
.burger{display:block!important;border-radius:12px;border:1px solid var(--bd)}
.cl{margin-right:auto;background:rgba(255,255,255,.1);color:#fff;width:32px;height:32px;border-radius:10px;display:grid;place-items:center;flex:none}
.cl .ic{display:block}
.mi{border-radius:12px;padding:12px 14px;font-weight:500;transition:.15s}
.mi.active{box-shadow:0 8px 18px rgba(29,111,232,.30)}
.mi .ic{opacity:.92}
.topbar{height:66px;box-shadow:0 1px 0 var(--bd)}
.topbar h1{font-size:18px}
.tg{border-radius:12px}
.content{max-width:1280px}
.card{border-radius:16px;box-shadow:0 1px 2px rgba(16,43,70,.04),0 10px 28px rgba(16,43,70,.05)}
.sc{display:flex;align-items:center;gap:14px}
.sico{width:48px;height:48px;border-radius:14px;display:grid;place-items:center;flex:none}
.sico.c1{background:rgba(29,111,232,.12);color:#1d6fe8}.sico.c2{background:rgba(18,163,122,.14);color:#12a37a}
.sico.c3{background:rgba(230,155,73,.16);color:#e69b49}.sico.c4{background:rgba(146,112,203,.16);color:#a283d9}
.sico .ic{display:block}
.sl{font-size:12px;color:var(--muted)}.sv{font-size:21px;margin-top:4px}
.qi{width:48px;height:48px;border-radius:14px;background:var(--tl);display:grid;place-items:center;margin-bottom:10px}
.qi .ic{display:block}
.qc{border-radius:16px}.qc:hover{box-shadow:0 12px 30px rgba(29,111,232,.18)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;border-radius:11px;padding:10px 18px;font-weight:700;transition:filter .15s,transform .1s}
.btn.sm{padding:6px 11px;border-radius:9px}
.btn:hover{filter:brightness(1.07)}.btn:active{transform:scale(.97)}
input,select{height:42px;border-radius:11px;padding:0 13px;transition:border-color .15s,box-shadow .15s}
input[type=checkbox]{height:auto}
input:focus,select:focus{border-color:var(--teal);box-shadow:0 0 0 3px rgba(29,111,232,.18)}
td input,td select,.qn{height:36px;padding:0 10px}
.nt{display:block;width:100%;min-width:210px;margin-top:6px;height:32px;font-size:12px;border-style:dashed}
.big{height:50px;font-size:16px;padding:0 16px}
table{border-collapse:separate;border-spacing:0}
th{font-size:12px;font-weight:700;color:var(--muted);background:var(--in);padding:11px 12px}
th:first-child{border-radius:0 10px 10px 0}th:last-child{border-radius:10px 0 0 10px}
td{padding:12px;border-bottom:1px solid var(--bd)}
tr:last-child td{border-bottom:0}
tr:hover td{background:var(--in)}
.empty{border:1.5px dashed var(--bd);border-radius:14px;margin:6px 0}
summary{list-style:none;display:flex;align-items:center;justify-content:space-between}
summary::-webkit-details-marker{display:none}
summary::after{content:'';width:8px;height:8px;border:solid var(--muted);border-width:0 2px 2px 0;transform:rotate(45deg);transition:transform .2s;margin-left:4px}
details[open]>summary::after{transform:rotate(-135deg)}
.ri{border-radius:0}.rs{border-radius:14px;overflow:hidden}
.toast{border-radius:999px;padding:12px 22px;box-shadow:0 10px 30px rgba(0,0,0,.28)}
.lg{background:linear-gradient(135deg,#0b2447,#1b4f9c)}
.lgc{padding:26px;border-radius:20px;box-shadow:0 24px 60px rgba(0,0,0,.35)}
.sw{display:flex;align-items:center;gap:10px;margin-top:14px;cursor:pointer;font-size:13px;color:var(--text);padding:10px 12px;border:1px solid var(--bd);border-radius:12px;background:var(--in)}
.sw input{position:absolute;opacity:0;width:0;height:0}
.sw em{font-style:normal}
.knob{width:42px;height:24px;border-radius:12px;background:#b9c4cf;position:relative;transition:.2s;flex:none}
.knob::after{content:'';position:absolute;top:3px;right:3px;width:18px;height:18px;border-radius:50%;background:#fff;transition:.2s;box-shadow:0 1px 3px rgba(0,0,0,.3)}
.sw input:checked+.knob{background:var(--teal)}
.sw input:checked+.knob::after{right:21px}
::-webkit-scrollbar{width:8px;height:8px}::-webkit-scrollbar-thumb{background:var(--bd);border-radius:8px}
/* receipt */
#rc{font-family:'Tajawal',Tahoma,sans-serif}
.rc-head{text-align:center;margin-bottom:6px}.rc-name{font-size:19px;font-weight:800}.rc-sub{font-size:11px}
.rc-line{border-top:1px dashed #000;margin:7px 0}
.rc-row{display:flex;justify-content:space-between;gap:8px;font-size:12px;margin:2px 0}
.rc-item{margin:7px 0}.rc-iname{font-weight:700;font-size:12.5px}.rc-irow{display:flex;justify-content:space-between;font-size:12px}
.rc-note{font-size:11px;margin-top:2px;padding-right:7px;border-right:2px solid #000}
.rc-total{font-size:15px;font-weight:800;border-top:1px solid #000;padding-top:4px;margin-top:4px}
.rc-foot{text-align:center;font-size:12px;font-weight:700;line-height:1.7;margin-top:4px}
textarea{width:100%;border-radius:11px;border:1px solid var(--bd);background:var(--in);color:var(--text);padding:10px 13px;font-family:inherit;font-size:14px;outline:0;resize:vertical;line-height:1.8}
textarea:focus{border-color:var(--teal);box-shadow:0 0 0 3px rgba(29,111,232,.18)}
/* cashier layout */
.invt{width:100%}
.invt th,.invt td{padding:10px 12px}
.invt .ix{color:var(--muted);text-align:center;width:44px}
.invt td b{color:var(--head)}
.invt tr.blank td{height:50px;border-bottom:1px dashed var(--bd)}
.invt tr.blank:hover td{background:transparent}
.pay{position:fixed;left:16px;bottom:16px;width:min(640px,calc(100vw - 32px));background:var(--w);border:1px solid var(--bd);border-radius:18px;box-shadow:0 18px 50px rgba(16,43,70,.30);padding:12px 14px;z-index:40}
.pay-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;align-items:end}
.pf label{margin-bottom:3px}.pf input{height:36px}
.pk{display:flex;flex-direction:column;gap:2px;font-size:12px;color:var(--muted)}
.pk b{font-size:14px;color:var(--head)}
.pay-act{display:flex;align-items:center;gap:10px;margin-top:10px;padding-top:10px;border-top:1px dashed var(--bd)}
.ptot{display:flex;flex-direction:column;margin-inline-end:auto;font-size:12px;color:var(--muted)}
.ptot b{font-size:22px;color:var(--head);line-height:1.2}
.pay-act .btn{height:42px;padding:0 16px}
.sw.mini{margin:0;padding:6px 10px}
.pay-sp{height:230px}
@media(max-width:700px){.pay{left:8px;right:8px;bottom:8px;width:auto}.pay-grid{grid-template-columns:1fr 1fr}.pay-act{flex-wrap:wrap}.pay-sp{height:310px}.hl{display:none}}
/* medical blue palette */
.alr{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.al{display:flex;align-items:center;gap:12px;padding:12px 14px;border-radius:12px;border:1px solid var(--bd);background:var(--in);text-align:right;color:var(--text);font-size:13px}
.al b{font-size:24px;line-height:1}
.al.w{background:rgba(245,158,11,.12);border-color:rgba(245,158,11,.35)}.al.w b{color:#c77a06}
.al.r{background:rgba(229,72,77,.10);border-color:rgba(229,72,77,.35)}.al.r b{color:#d63a3f}
.al.g{background:rgba(18,163,122,.10);border-color:rgba(18,163,122,.30)}.al.g b{color:#12a37a}
.ptot b{color:var(--teal);font-size:24px}
/* payment panel attached to the invoice list */
.pay{position:static;width:min(640px,100%);box-shadow:none;background:var(--in);z-index:auto;margin:0}
.pay input{background:var(--w)}
.pay-foot{display:flex;justify-content:flex-end;padding:10px 6px 6px;border-top:1px solid var(--bd);margin-top:4px}
.pay-sp{display:none}
.content.wide{max-width:none;padding:20px 14px 40px}
.content.wide .pay{width:min(720px,100%)}
</style>
<script>try{var t=localStorage.getItem('ph_theme');if(t)document.documentElement.setAttribute('data-theme',t)}catch(e){}</script>
</head>
<body>
<aside class="sidebar" id="sb">
  <div class="brand"><div class="bi">P</div><div><div class="bn">PHARMA<span>RON</span></div><div class="bs">PHARMACY MANAGEMENT SYSTEM</div></div><button class="cl" onclick="menu()" title="إغلاق"><span data-i="x" data-s="16"></span></button></div>
  <div class="mt">القائمة الرئيسية</div>
  <nav class="menu">
    <button class="mi active" data-v="dash" onclick="nav('dash')"><span data-i="dash"></span>لوحة التحكم</button>
    <button class="mi" data-v="pos" onclick="nav('pos')"><span data-i="cashier"></span>الكاشير</button>
    <button class="mi" data-v="prods" onclick="nav('prods')"><span data-i="box"></span>المنتجات</button>
    <button class="mi" data-v="buy" onclick="nav('buy')"><span data-i="cart"></span>المشتريات</button>
    <button class="mi" data-v="stock" onclick="nav('stock')"><span data-i="layers"></span>المخزون</button>
    <button class="mi" data-v="ret" onclick="nav('ret')"><span data-i="undo"></span>المرتجعات</button>
    <button class="mi" data-v="hist" onclick="nav('hist')"><span data-i="chart"></span>سجل المبيعات</button>
  </nav>
  <div class="mt">إدارة النظام</div>
  <nav class="menu">
    <button class="mi" data-v="users" onclick="nav('users')"><span data-i="users"></span>المستخدمون</button>
    <button class="mi" data-v="pharm" onclick="nav('pharm')"><span data-i="home"></span>الصيدليات</button>
    <button class="mi" data-v="set" onclick="nav('set')"><span data-i="gear"></span>الإعدادات</button>
  </nav>
  <div class="sbot" id="ub"></div>
</aside>
<div class="ov" id="ov" onclick="menu()"></div>
<main class="main">
  <header class="topbar">
    <button class="burger" onclick="menu()"><span data-i="menu" data-s="22"></span></button>
    <div><h1 id="pt">لوحة التحكم</h1><p>نظام إدارة الصيدلية</p></div>
    <div class="dt" id="dt"></div>
    <div class="dt" id="sy" style="margin-right:0"></div>
    <button class="tg" id="tg" onclick="toggleTheme()" title="الوضع الليلي / النهاري"></button>
  </header>
  <div id="bn"></div>
  <section class="content" id="c"></section>
</main>
<div class="toast" id="ts"></div>
<div id="rc"></div>
<div class="md" id="md" onclick="if(event.target===this)closeMd()"><div class="card mdc" id="mdc"></div></div>
<div class="lg" id="ex"><div class="card lgc" style="text-align:center"><div class="bi" style="margin:0 auto 12px;color:#fff">P</div><div id="exc"></div></div></div>
<div class="lg" id="lg"><div class="card lgc"><div style="text-align:center;margin-bottom:16px"><div class="bi" style="margin:0 auto 10px;color:#fff">P</div><h3 id="lgn" style="margin:0">PHARMARON</h3></div><label>البريد الإلكتروني</label><input id="lgu" type="email" dir="ltr" autocomplete="username"><label style="margin-top:12px">كلمة المرور</label><input id="lgp" type="password" dir="ltr" autocomplete="current-password" onkeydown="if(event.key==='Enter')doLogin()"><button class="btn" style="width:100%;margin-top:16px" onclick="doLogin()">دخول</button></div></div>
<script>
var $=function(s){return document.querySelector(s)};
var T={dash:'لوحة التحكم',pos:'الكاشير',prods:'المنتجات',buy:'المشتريات',stock:'المخزون',ret:'المرتجعات',hist:'سجل المبيعات',pharm:'الصيدليات',users:'المستخدمون',set:'الإعدادات'};
var db={products:[],sales:[]},cart=[],qs='';
try{var s=JSON.parse(localStorage.getItem('pharmaron'));if(s&&s.products)db=s}catch(e){}
function normalize(){db.purchases=db.purchases||[];db.returns=db.returns||[];db.held=db.held||[];db.users=db.users||[];db.set=Object.assign({name:'PHARMARON',addr:'',phone:'',low:5,soon:90,margin:30},db.set||{})}
normalize();
function save(){try{localStorage.setItem('pharmaron',JSON.stringify(db))}catch(e){}schedPush()}
var ICONS={
  trend:'<polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/>',
  dash:'<rect x="3" y="3" width="7" height="9"/><rect x="14" y="3" width="7" height="5"/><rect x="14" y="12" width="7" height="9"/><rect x="3" y="16" width="7" height="5"/>',
  cashier:'<path d="M4 2v20l2-1 2 1 2-1 2 1 2-1 2 1 2-1 2 1V2l-2 1-2-1-2 1-2-1-2 1-2-1-2 1Z"/><path d="M16 8h-6a2 2 0 1 0 0 4h4a2 2 0 1 1 0 4H8"/><path d="M12 17.5v-11"/>',
  box:'<line x1="16.5" y1="9.4" x2="7.5" y2="4.21"/><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><polyline points="3.27 6.96 12 12.01 20.73 6.96"/><line x1="12" y1="22.08" x2="12" y2="12"/>',
  cart:'<circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/>',
  layers:'<polygon points="12 2 2 7 12 12 22 7 12 2"/><polyline points="2 17 12 22 22 17"/><polyline points="2 12 12 17 22 12"/>',
  undo:'<polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"/>',
  chart:'<line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/>',
  users:'<path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>',
  home:'<path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/>',
  gear:'<circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/>',
  warn:'<path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/>',
  camera:'<path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/>',
  print:'<polyline points="6 9 6 2 18 2 18 9"/><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/><rect x="6" y="14" width="12" height="8"/>',
  pause:'<rect x="6" y="4" width="4" height="16"/><rect x="14" y="4" width="4" height="16"/>',
  x:'<line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>',
  trash:'<polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/><path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/>',
  edit:'<path d="M17 3a2.83 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z"/>',
  moon:'<path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>',
  sun:'<circle cx="12" cy="12" r="5"/><line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/><line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/><line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/><line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>',
  menu:'<line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/>',
  cal:'<rect x="3" y="4" width="18" height="18" rx="2" ry="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>',
  logout:'<path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/>'
};
function ic(n,z){z=z||18;return '<svg class="ic" viewBox="0 0 24 24" width="'+z+'" height="'+z+'" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">'+ICONS[n]+'</svg>'}
function fmt(n){return '\u2066'+Number(n).toLocaleString('en-US')+' IQD\u2069'}
function esc(t){return String(t).replace(/[&<>"']/g,function(c){return '&#'+c.charCodeAt(0)+';'})}
function toast(m,ms){var t=$('#ts');t.textContent=m;t.style.display='block';clearTimeout(t.h);t.h=setTimeout(function(){t.style.display='none'},ms||2200)}
function menu(){$('#sb').classList.toggle('open');$('#ov').classList.toggle('show')}
function nav(v){
  if(!can(v))return toast('ليست لديك صلاحية لهذا القسم');
  curV=v;
  $('#c').classList.toggle('wide',v==='pos');
  document.querySelectorAll('.mi').forEach(function(b){b.classList.toggle('active',b.dataset.v===v)});
  $('#pt').textContent=T[v];$('#sb').classList.remove('open');$('#ov').classList.remove('show');
  var pages={dash:dash,pos:pos,prods:prods,buy:buy,stock:stock,ret:ret,hist:hist,pharm:pharm,users:users,set:settings};
  if(pages[v])pages[v]();
  else $('#c').innerHTML='<div class="card empty">قسم '+T[v]+' قيد التطوير، وسيُبنى في المرحلة التالية.</div>';
}
function alertsHtml(){
  var rows=stRows();
  var low=db.products.filter(function(p){return !p.unlimited&&p.qty<=db.set.low}).length;
  var soon=rows.filter(function(x){return x.d!==null&&x.d>=0&&x.d<=db.set.soon}).length;
  var exp=rows.filter(function(x){return x.d!==null&&x.d<0}).length;
  var it=function(n,label,cls,f){return '<button class="al '+(n?cls:'g')+'" onclick="sf=\''+f+'\';nav(\'stock\')"><b>'+n+'</b><span>'+label+'</span></button>'};
  return '<div class="card" style="margin-bottom:24px"><h3>تنبيهات المخزون</h3><div class="alr">'+it(low,'نواقص المخزون','w','low')+it(soon,'وجبات قريبة الانتهاء','w','soon')+it(exp,'وجبات منتهية الصلاحية','r','exp')+'</div></div>';
}
function dash(){
  var d=new Date().toDateString(),t=db.sales.filter(function(x){return new Date(x.t).toDateString()===d});
  var sum=t.reduce(function(a,x){return a+x.total},0),pr=t.reduce(function(a,x){return a+x.profit},0);
  var rt=db.returns.filter(function(x){return new Date(x.t).toDateString()===d});
  sum-=rt.reduce(function(a,x){return a+x.total},0);pr-=rt.reduce(function(a,x){return a+x.profit},0);
  var low=db.products.filter(function(p){return !p.unlimited&&p.qty<=db.set.low}).length;
  var rec=t.slice().sort(function(x,y){return y.t-x.t}).map(function(x){
    var hasR=x.lines&&x.lines.some(function(l){return l.r>0});
    return '<tr><td>#'+(x.no||x.id)+(hasR?' <span class="bg o">مرتجع</span>':'')+'</td><td>'+new Date(x.t).toLocaleTimeString('ar-IQ-u-nu-latn',{hour:'2-digit',minute:'2-digit'})+'</td><td>'+x.n+' صنف</td><td>'+esc(x.by||'-')+'</td><td>'+fmt(x.total)+'</td><td><button class="btn sm gray" onclick="printSale('+x.id+')" title="طباعة">'+ic('print',16)+'</button></td></tr>';
  }).join('');
  $('#c').innerHTML='<div class="stats">'+
   [['مبيعات اليوم',fmt(sum),'chart','c1'],['أرباح اليوم',fmt(pr),'trend','c2'],['عدد الفواتير',t.length,'cashier','c3'],['المنتجات',db.products.length,'box','c4']].map(function(a){return '<div class="card sc"><div class="sico '+a[3]+'">'+ic(a[2],22)+'</div><div><div class="sl">'+a[0]+'</div><div class="sv">'+a[1]+'</div></div></div>'}).join('')+'</div>'+
   alertsHtml()+'<div class="quick"><button class="card qc" onclick="nav(\'pos\')"><div class="qi">'+ic('cashier',26)+'</div><b>نقطة البيع</b><small>بدء فاتورة جديدة</small></button>'+
   '<button class="card qc" onclick="nav(\'prods\')"><div class="qi">'+ic('box',26)+'</div><b>إدارة المنتجات</b><small>إضافة وتعديل الأدوية</small></button>'+
   '<button class="card qc" onclick="nav(\'stock\')"><div class="qi">'+ic('warn',26)+'</div><b>نواقص المخزون</b><small>'+low+' منتج قارب على النفاد</small></button>'+
   '<button class="card qc" onclick="nav(\'buy\')"><div class="qi">'+ic('cart',26)+'</div><b>المشتريات</b><small>تسجيل فاتورة شراء</small></button></div>'+
   '<details class="card" id="tdinv"'+(tdOpen?' open':'')+' ontoggle="tdOpen=this.open"><summary style="cursor:pointer;font-weight:800;color:var(--head);font-size:16px">مبيعات اليوم · '+t.length+' فاتورة'+(t.length?' · '+fmt(sum):'')+'</summary>'+(rec?'<div class="tw" style="margin-top:12px"><table><tr><th>الفاتورة</th><th>الوقت</th><th>الأصناف</th><th>الكاشير</th><th>الإجمالي</th><th></th></tr>'+rec+'</table></div>':'<div class="empty">لا توجد مبيعات اليوم بعد. ابدأ من الكاشير.</div>')+'</details>';
}

var FORMS=['أقراص','كبسولات','شراب','حقن','قطرة','مرهم','كريم','تحاميل','بخاخ','لصقة','محلول','مسحوق','أخرى'];
var MAJORS=['علبة','باكيت','كرتونة','قنينة','عبوة','أنبوب','كيس'];
var MINORS=['شريط','أمبولة','قنينة','أنبوب','كيس','فيال','عبوة','قطعة'];
function sel(id,arr){
  return '<select id="'+id+'"><option value="">اختر...</option>'+arr.map(function(x){return '<option>'+x+'</option>'}).join('')+'</select>';
}
function prods(){
  $('#c').innerHTML = `
    <div class="card" style="margin-bottom:15px">
      <h3>إضافة منتج جديد</h3>
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px">
        <div style="position:relative"><label>اسم المنتج</label><input id="n" placeholder="اكتب اسم الدواء للبحث في الكتالوج" autocomplete="off" oninput="catQ(this.value)" onblur="setTimeout(function(){var b=$('#crs');if(b)b.innerHTML=''},250)"><div id="crs" class="rs" style="right:0;left:auto;top:100%;min-width:min(460px,86vw)"></div></div>
        <div><label>الباركود</label><div style="display:flex;gap:6px"><input id="bc" placeholder="امسح الباركود بالقارئ" autocomplete="off" onkeydown="bcKey(event)"><button class="btn gray" type="button" onclick="camBc()" title="مسح بالكاميرا">${ic('camera',20)}</button></div></div>
        <div><label>الشكل الدوائي</label>${sel('form',FORMS)}</div>
        <div><label>الوحدة الكبرى</label>${sel('major',MAJORS)}</div>
        <div><label>الوحدة الصغرى</label>${sel('minor',MINORS)}</div>
        <div><label>عدد الوحدات الصغرى داخل الكبرى</label><input id="units" type="number" min="1" placeholder="مثلاً: 10" oninput="calcPrices()"></div>
        <div style="grid-column:1/-1"><label>تعليمات الاستخدام (اختياري، تظهر على الوصل)</label><input id="usage" placeholder="مثال: حبة واحدة 3 مرات يومياً بعد الأكل"></div>
      </div>

      <h3 style="margin-top:22px">الأسعار</h3>
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px">
        <div><label>سعر شراء الوحدة الكبرى</label><input id="buyPrice" type="number" min="0" oninput="calcPrices()"></div><div><label>هامش الربح % (يحسب أسعار البيع تلقائياً)</label><input id="mar" type="number" min="0" value="${db.set.margin}" oninput="calcPrices()"></div>
        <div><label>سعر بيع الوحدة الكبرى</label><input id="majorPrice" type="number" min="250" step="250" onchange="rnd250in(this)"></div>
        <div><label>سعر بيع الوحدة الصغرى</label><input id="minorPrice" type="number" min="250" step="250" onchange="rnd250in(this)"></div>
      </div>

      <h3 style="margin-top:22px">الوجبة الأولى</h3>
      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px">
        <div><label>رقم الوجبة (Batch)</label><input id="batchNo" placeholder="رقم الوجبة"></div>
        <div><label>تاريخ انتهاء الصلاحية</label><input id="expiry" type="date"></div>
        <div><label>الكمية بالوحدة الكبرى</label><input id="batchQty" type="number" min="0" value="0"></div>
      </div>

      <label class="sw" style="margin:14px 0 0"><input type="checkbox" id="unl" onchange="unlToggle(this.checked)"><span class="knob"></span><em>كمية غير محدودة ∞ (متوفر دائماً ولا يُخصم من المخزون)</em></label>
      <p style="font-size:11px;color:var(--muted);margin:12px 0">ستُحوّل الكمية تلقائياً إلى الوحدة الصغرى عند حفظ المنتج.</p>
      <button class="btn" onclick="addP()">حفظ المنتج</button>
    </div>

    <details class="card" ${plOpen?'open':''} ontoggle="plOpen=this.open">
      <summary style="cursor:pointer;font-weight:800;color:var(--head);font-size:16px">قائمة المنتجات (<span id="pcnt">${db.products.length}</span>)</summary>
      <input id="psq" type="search" placeholder="ابحث بالاسم أو الباركود..." style="margin:12px 0" value="${esc(plq)}" oninput="plq=this.value;plPage=0;listP()">
      <div class="tw" id="pl"></div>
      <div id="ppg" style="display:flex;gap:8px;align-items:center;justify-content:center;margin-top:12px"></div>
    </details>
  `;
  listP();
  $('#bc').focus();
}

var plOpen=false,plq='',plPage=0;
function listP(){
  var q=(plq||'').trim().toLowerCase();
  var all=db.products.filter(function(p){return !q||(p.name+' '+(p.barcode||'')+' '+(p.form||'')).toLowerCase().indexOf(q)>-1})
    .sort(function(a,b){return String(a.name).localeCompare(String(b.name),'ar')});
  var pages=Math.max(1,Math.ceil(all.length/100));
  if(plPage>=pages)plPage=pages-1;if(plPage<0)plPage=0;
  var rows=all.slice(plPage*100,plPage*100+100).map(function(p){
    var qty=(p.batches||[]).reduce(function(a,b){return a+Number(b.qtyMinor||0)},0);
    return '<tr><td>'+esc(p.name)+'</td><td>'+esc(p.barcode||'-')+'</td><td>'+esc(p.form||'-')+'</td><td>'+fmt(p.saleMajor||0)+'</td><td>'+fmt(p.saleMinor||0)+'</td><td class="'+(!p.unlimited&&qty<=db.set.low?'low':'')+'">'+(p.unlimited?'∞ غير محدود':qty+' '+esc(p.minorUnit||''))+'</td><td style="white-space:nowrap"><button class="btn sm gray" title="تعديل" onclick="editP('+p.id+')">'+ic('edit',15)+'</button> <button class="btn sm red" title="حذف" onclick="delP('+p.id+')">'+ic('trash',15)+'</button></td></tr>';
  }).join('');
  $('#pl').innerHTML=rows?'<table><tr><th>اسم المنتج</th><th>الباركود</th><th>الشكل الدوائي</th><th>بيع الكبرى</th><th>بيع الصغرى</th><th>المخزون</th><th></th></tr>'+rows+'</table>':'<div class="empty">'+(q?'لا توجد نتائج مطابقة':'لا توجد منتجات مسجلة حتى الآن.')+'</div>';
  var cnt=$('#pcnt');if(cnt)cnt.textContent=q?all.length+' / '+db.products.length:db.products.length;
  $('#ppg').innerHTML=pages>1?'<button class="btn sm gray" onclick="plGo(-1)"'+(plPage===0?' disabled':'')+'>السابق</button><span style="font-size:13px;color:var(--muted)">صفحة '+(plPage+1)+' من '+pages+'</span><button class="btn sm gray" onclick="plGo(1)"'+(plPage>=pages-1?' disabled':'')+'>التالي</button>':'';
}
function unlToggle(on){
  ['batchNo','expiry','batchQty'].forEach(function(id){var e=$('#'+id);if(e){e.disabled=on;e.style.opacity=on?.45:1}});
}
function plGo(d){plPage+=d;listP()}
function sel2(id,arr,cur){
  var o=(cur&&arr.indexOf(cur)<0?[cur]:[]).concat(arr);
  return '<select id="'+id+'">'+o.map(function(x){return '<option'+(x===cur?' selected':'')+'>'+esc(x)+'</option>'}).join('')+'</select>';
}
function closeMd(){$('#md').classList.remove('show')}
function editP(id){
  var p=prod(id);if(!p)return;
  var g=function(v){return esc(v==null?'':v)};
  $('#mdc').innerHTML='<h3>تعديل المنتج</h3><div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px">'+
   '<div style="grid-column:1/-1"><label>اسم المنتج</label><input id="e_n" value="'+g(p.name)+'"></div>'+
   '<div><label>الباركود</label><input id="e_bc" value="'+g(p.barcode)+'" autocomplete="off"></div>'+
   '<div><label>الشكل الدوائي</label>'+sel2('e_form',FORMS,p.form)+'</div>'+
   '<div><label>الوحدة الكبرى</label>'+sel2('e_major',MAJORS,p.majorUnit)+'</div>'+
   '<div><label>الوحدة الصغرى</label>'+sel2('e_minor',MINORS,p.minorUnit)+'</div>'+
   '<div><label>عدد الصغرى داخل الكبرى</label><input id="e_units" type="number" min="1" value="'+(p.unitsPerMajor||1)+'"></div>'+
   '<div style="grid-column:1/-1"><label>تعليمات الاستخدام (تظهر على الوصل)</label><input id="e_usage" value="'+g(p.usage)+'" placeholder="مثال: حبة واحدة 3 مرات يومياً بعد الأكل"></div>'+
   '<div style="grid-column:1/-1"><label class="sw" style="margin:0"><input type="checkbox" id="e_unl" '+(p.unlimited?'checked':'')+'><span class="knob"></span><em>كمية غير محدودة ∞ (متوفر دائماً ولا يُخصم من المخزون)</em></label></div>'+
   '<div><label>سعر شراء الكبرى</label><input id="e_buy" type="number" min="0" value="'+(p.purchasePrice||0)+'"></div>'+
   '<div><label>سعر بيع الكبرى</label><input id="e_smj" type="number" min="250" step="250" value="'+(p.saleMajor||0)+'" onchange="rnd250in(this)"></div>'+
   '<div><label>سعر بيع الصغرى</label><input id="e_smn" type="number" min="250" step="250" value="'+(p.saleMinor||p.price||0)+'" onchange="rnd250in(this)"></div></div>'+
   '<div style="display:flex;gap:10px;margin-top:18px"><button class="btn" onclick="saveEdit('+id+')">حفظ التعديلات</button><button class="btn gray" onclick="closeMd()">إلغاء</button></div>';
  $('#md').classList.add('show');
}
function saveEdit(id){
  var p=prod(id);if(!p)return;
  var n=$('#e_n').value.trim(),bc=$('#e_bc').value.trim(),units=Number($('#e_units').value),buy=Number($('#e_buy').value),smj=Number($('#e_smj').value),smn=Number($('#e_smn').value);
  if(!n)return toast('أدخل اسم المنتج');
  if(!Number.isInteger(units)||units<=0)return toast('أدخل عدد الوحدات بشكل صحيح');
  if(!(buy>=0)||!(smj>0)||!(smn>0))return toast('تحقق من الأسعار');
  if(bc&&db.products.some(function(x){return x.id!==id&&x.barcode===bc}))return toast('هذا الباركود مسجل لمنتج آخر');
  p.name=n;p.barcode=bc;p.form=$('#e_form').value;p.majorUnit=$('#e_major').value;p.minorUnit=$('#e_minor').value;
  p.unitsPerMajor=units;p.usage=$('#e_usage').value.trim();p.unlimited=$('#e_unl').checked;p.purchasePrice=buy;p.saleMajor=rnd250(smj);p.saleMinor=rnd250(smn);
  p.price=p.saleMinor;p.cost=buy/units;
  save();closeMd();listP();toast('تم حفظ التعديلات');
}
function roundAll(){
  if(!confirm('تقريب أسعار البيع لكل المنتجات إلى أقرب مضاعف لـ 250 (للأعلى)؟'))return;
  var n=0;
  db.products.forEach(function(p){
    var a=p.saleMajor>0?cl250(p.saleMajor):p.saleMajor,b=(p.saleMinor||p.price)>0?cl250(p.saleMinor||p.price):p.saleMinor;
    if(a!==p.saleMajor||b!==p.saleMinor){p.saleMajor=a;p.saleMinor=b;p.price=b;n++}
  });
  save();toast('تم تقريب أسعار '+n+' منتج');
}
function addP(){
  var name = $('#n').value.trim();
  var barcode = $('#bc').value.trim();
  var form = $('#form').value.trim();
  var usage = $('#usage').value.trim();
  var major = $('#major').value.trim();
  var minor = $('#minor').value.trim();

  var units = Number($('#units').value);
  var buyPrice = Number($('#buyPrice').value);
  var majorPrice = Number($('#majorPrice').value);
  var minorPrice = Number($('#minorPrice').value);

  var batchNo = $('#batchNo').value.trim();
  var expiry = $('#expiry').value;
  var batchQty = Number($('#batchQty').value || 0);
  var unl = $('#unl').checked;
  if(unl) batchQty = 0;

  if(!name || !form || !major || !minor){
    return toast('أكمل بيانات المنتج والوحدات');
  }
  if(!Number.isInteger(units) || units <= 0){
    return toast('أدخل عدد الوحدات بشكل صحيح');
  }
  if(buyPrice < 0 || majorPrice <= 0 || minorPrice <= 0){
    return toast('تحقق من الأسعار');
  }
  majorPrice = rnd250(majorPrice);
  minorPrice = rnd250(minorPrice);
  if(batchQty < 0 || !Number.isFinite(batchQty)){
    return toast('كمية الوجبة غير صحيحة');
  }
  if(batchQty > 0 && !expiry){
    return toast('أدخل تاريخ انتهاء الوجبة');
  }
  if(barcode && db.products.some(function(p){ return p.barcode === barcode; })){
    return toast('هذا الباركود مسجل مسبقاً');
  }

  var batches = [];
  if(batchQty > 0){
    batches.push({
      id: Date.now(),
      batchNo: batchNo,
      expiry: expiry,
      qtyMinor: batchQty * units
    });
  }

  var product = {
    id: Date.now(),
    name: name,
    barcode: barcode,
    form: form,
    usage: usage,
    unlimited: unl,

    majorUnit: major,
    minorUnit: minor,
    unitsPerMajor: units,

    purchasePrice: buyPrice,
    saleMajor: majorPrice,
    saleMinor: minorPrice,

    batches: batches,

    // توافق مؤقت مع الكاشير
    price: minorPrice,
    cost: buyPrice / units,
    qty: batchQty * units
  };

  db.products.push(product);
  save();

  prods();
  toast('تم حفظ المنتج بنجاح');
}

function delP(id){
  if(!confirm('حذف هذا المنتج نهائياً؟'))return;
  db.products = db.products.filter(function(p){ return p.id !== id; });
  cart = cart.filter(function(c){ return c.id !== id; });
  save();
  listP();
  toast('تم حذف المنتج');
}

function camScan(cb){
  if(!('BarcodeDetector' in window))return toast('هذا المتصفح لا يدعم مسح الباركود بالكاميرا، جرّب Chrome');
  if(!window.isSecureContext||!navigator.mediaDevices)return toast('الكاميرا تعمل فقط من رابط https، افتح الموقع من رابط GitHub Pages',5000);
  navigator.mediaDevices.getUserMedia({video:{facingMode:'environment'}}).catch(function(){return navigator.mediaDevices.getUserMedia({video:true})}).then(function(st){
    var o=document.createElement('div');o.className='cam';
    o.innerHTML='<video autoplay playsinline muted></video><button class="btn red" id="cx">إغلاق</button>';
    document.body.appendChild(o);
    var v=o.firstChild,on=true;v.srcObject=st;
    var det=new BarcodeDetector({formats:['ean_13','ean_8','upc_a','upc_e','code_128','code_39','itf']});
    function stop(){on=false;st.getTracks().forEach(function(t){t.stop()});o.remove()}
    o.querySelector('#cx').onclick=stop;
    (function loop(){
      if(!on)return;
      det.detect(v).then(function(r){
        if(r.length){var val=r[0].rawValue;stop();cb(val)}else setTimeout(loop,200);
      }).catch(function(){setTimeout(loop,300)});
    })();
  }).catch(function(e){
    var m={NotAllowedError:'تم رفض إذن الكاميرا. اضغط على أيقونة القفل بجانب الرابط وفعّل الكاميرا ثم أعد تحميل الصفحة',NotFoundError:'لا توجد كاميرا في هذا الجهاز',NotReadableError:'الكاميرا مستخدمة من تطبيق آخر، أغلقه وحاول مرة أخرى'}[e&&e.name];
    toast(m||('تعذر فتح الكاميرا: '+(e&&e.name||'')),6000);
  });
}
function camBc(){camScan(function(v){var i=$('#bc');i.value=v;bcKey({key:'Enter',preventDefault:function(){},target:i})})}
function camPos(){camScan(function(v){if(!addByCode(v))toast('هذا الباركود غير مسجل')})}
function bcKey(e){
  if(e.key!=='Enter')return;
  e.preventDefault();
  var v=e.target.value.trim(),p=db.products.find(function(x){return x.barcode===v});
  if(p){toast('الباركود مسجل مسبقاً: '+p.name);e.target.select();}
  else if(v)catByCode(v);
}
var pLines=[],pSup='',pNo='',pq='';
function buy(){
  pq='';
  $('#c').innerHTML='<div class="card" style="margin-bottom:15px"><h3>فاتورة شراء جديدة</h3>'+
   '<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;margin-bottom:14px"><div><label>المورد</label><input id="psup" value="'+esc(pSup)+'" oninput="pSup=this.value"></div><div><label>رقم فاتورة المورد</label><input id="pno" value="'+esc(pNo)+'" oninput="pNo=this.value"></div></div>'+
   '<div style="position:relative"><div style="display:flex;gap:8px"><input id="ps" class="big" type="search" placeholder="امسح الباركود أو اكتب اسم الدواء..." autocomplete="off" oninput="pq=this.value;pres()" onkeydown="pscan(event)"><button class="btn gray" onclick="camScan(paddCode)" title="مسح بالكاميرا">'+ic('camera',20)+'</button></div><div id="prs" class="rs" style="right:0;left:0"></div></div></div>'+
   '<div class="card"><h3>أصناف الفاتورة</h3><div class="tw" id="pbody"></div><div class="tot"><span>إجمالي الفاتورة</span><span id="ptot"></span></div><button class="btn" onclick="bsave()">حفظ الفاتورة وإضافة للمخزون</button></div>'+
   '<div class="card" style="margin-top:15px"><h3>آخر فواتير الشراء</h3><div class="tw" id="phist"></div></div>';
  prLines();histR();$('#ps').focus();
}
function histR(){
  var r=db.purchases.slice(-5).reverse().map(function(x){
    return '<tr><td>#'+(x.no||x.id)+'</td><td>'+new Date(x.t).toLocaleDateString('ar-IQ-u-nu-latn')+'</td><td>'+esc(x.supplier||'-')+'</td><td>'+x.n+' صنف</td><td>'+fmt(x.total)+'</td></tr>';
  }).join('');
  $('#phist').innerHTML=r?'<table><tr><th>الفاتورة</th><th>التاريخ</th><th>المورد</th><th>الأصناف</th><th>الإجمالي</th></tr>'+r+'</table>':'<div class="empty">لا توجد فواتير شراء بعد.</div>';
}
function pres(){
  var l=pq.trim()?found(pq.trim()):[];
  $('#prs').innerHTML=l.map(function(p){
    return '<button class="ri" onclick="padd('+p.id+')"><span><b>'+esc(p.name)+'</b><small>'+esc(p.form||'')+' · المخزون '+p.qty+' '+esc(p.minorUnit||'')+'</small></span><em>'+fmt(p.purchasePrice||0)+'</em></button>';
  }).join('');
}
function paddCode(v){
  var p=db.products.find(function(x){return x.barcode&&x.barcode===v});
  if(p)padd(p.id);else toast('هذا الباركود غير مسجل');
}
function pscan(e){
  if(e.key!=='Enter')return;
  var v=e.target.value.trim();
  if(!v)return;
  var p=db.products.find(function(x){return x.barcode&&x.barcode===v});
  if(p)return padd(p.id);
  var l=found(v);
  if(l.length)padd(l[0].id);else toast('لا يوجد منتج مطابق');
}
function padd(id){
  var p=prod(id);
  pLines.push({id:id,batchNo:'',expiry:'',q:1,price:p.purchasePrice||0});
  pq='';var i=$('#ps');if(i){i.value='';i.focus()}
  pres();prLines();
}
function pRm(i){pLines.splice(i,1);prLines()}
function prLines(){
  var rows=pLines.map(function(l,i){
    var p=prod(l.id);
    return '<tr><td>'+esc(p.name)+'<br><small style="color:var(--muted)">'+esc(p.majorUnit||'وحدة')+'</small></td>'+
     '<td><input style="min-width:110px" value="'+esc(l.batchNo)+'" oninput="pLines['+i+'].batchNo=this.value"></td>'+
     '<td><input type="date" value="'+l.expiry+'" onchange="pLines['+i+'].expiry=this.value"></td>'+
     '<td><input class="qn" type="number" min="1" value="'+l.q+'" oninput="pLines['+i+'].q=Number(this.value)||0;pSum()"></td>'+
     '<td><input style="min-width:110px" type="number" min="0" value="'+l.price+'" oninput="pLines['+i+'].price=Number(this.value)||0;pSum()"></td>'+
     '<td id="lt'+i+'"></td><td><button class="btn sm red" onclick="pRm('+i+')">'+ic('x',14)+'</button></td></tr>';
  }).join('');
  $('#pbody').innerHTML=rows?'<table><tr><th>الدواء</th><th>رقم الوجبة</th><th>الانتهاء</th><th>الكمية</th><th>سعر الشراء</th><th>المجموع</th><th></th></tr>'+rows+'</table>':'<div class="empty">امسح باركوداً أو ابحث لإضافة الأدوية إلى الفاتورة</div>';
  pSum();
}
function pSum(){
  var t=0;
  pLines.forEach(function(l,i){var x=l.q*l.price;t+=x;var e=$('#lt'+i);if(e)e.textContent=fmt(x)});
  $('#ptot').textContent=fmt(t);
}
function bsave(){
  if(!pLines.length)return toast('أضف أدوية إلى الفاتورة');
  var today=new Date().toISOString().slice(0,10);
  for(var i=0;i<pLines.length;i++){
    var l=pLines[i],nm=prod(l.id).name;
    if(!(l.q>0)||l.q%1)return toast('الكمية غير صحيحة: '+nm);
    if(!l.expiry)return toast('أدخل تاريخ الانتهاء: '+nm);
    if(l.expiry<today)return toast('تاريخ الانتهاء منتهي: '+nm);
  }
  var total=0;
  pLines.forEach(function(l,i){
    var p=prod(l.id),units=p.unitsPerMajor||1,add=l.q*units;
    total+=l.q*l.price;
    p.batches=p.batches||[];
    var b=l.batchNo&&p.batches.find(function(x){return x.batchNo===l.batchNo&&x.expiry===l.expiry});
    if(b)b.qtyMinor+=add;
    else p.batches.push({id:Date.now()+i,batchNo:l.batchNo,expiry:l.expiry,qtyMinor:add});
    p.qty=(p.qty||0)+add;
    p.purchasePrice=l.price;
    p.cost=l.price/units;
  });
  db.purchases.push({id:Date.now(),no:nextNo(db.purchases),t:Date.now(),supplier:pSup.trim(),no:pNo.trim(),total:total,n:pLines.length});
  save();
  var n=pLines.length;
  pLines=[];pSup='';pNo='';
  buy();toast('تم حفظ فاتورة الشراء وإضافة '+n+' صنف للمخزون');
}
var sf='all',sq2='';
function dLeft(e){var t=new Date();t.setHours(0,0,0,0);return Math.floor((new Date(e+'T00:00:00')-t)/86400000)}
function qtxt(p,n){
  var u=p.unitsPerMajor||1,t=n+' '+(p.minorUnit||'');
  if(u>1&&p.majorUnit){var m=n/u;t+=' ≈ '+(m%1?m.toFixed(1):m)+' '+p.majorUnit}
  return t;
}
function stRows(){
  var rows=[];
  db.products.forEach(function(p){
    if(p.unlimited){rows.push({p:p,b:null,d:null});return}
    var bs=(p.batches||[]).filter(function(b){return b.qtyMinor>0}).sort(function(a,b){return a.expiry>b.expiry?1:-1});
    if(!bs.length)rows.push({p:p,b:null,d:null});
    else bs.forEach(function(b){rows.push({p:p,b:b,d:dLeft(b.expiry)})});
  });
  return rows;
}
function stock(){
  var rows=stRows();
  var low=db.products.filter(function(p){return !p.unlimited&&p.qty<=db.set.low}).length;
  var soon=rows.filter(function(x){return x.d!==null&&x.d>=0&&x.d<=db.set.soon}).length;
  var exp=rows.filter(function(x){return x.d!==null&&x.d<0}).length;
  var tabs=[['all','الكل'],['low','النواقص'],['soon','قريب الانتهاء'],['exp','منتهي']].map(function(t){
    return '<button class="btn sm '+(sf===t[0]?'':'gray')+'" onclick="sf=\''+t[0]+'\';stock()">'+t[1]+'</button>';
  }).join('');
  $('#c').innerHTML='<div class="stats">'+
   [['عدد الأصناف',db.products.length],['نواقص المخزون',low],['قريب الانتهاء ('+db.set.soon+' يوماً)',soon],['وجبات منتهية',exp]].map(function(a){return '<div class="card"><div class="sl">'+a[0]+'</div><div class="sv">'+a[1]+'</div></div>'}).join('')+'</div>'+
   '<div class="card"><div class="tabs">'+tabs+'</div><input id="sqi" type="search" placeholder="ابحث بالاسم أو الباركود أو رقم الوجبة..." value="'+esc(sq2)+'" oninput="sq2=this.value;stList()" style="margin-bottom:12px"><div class="tw" id="sl"></div></div>';
  stList();
}
function stList(){
  var q=sq2.trim().toLowerCase();
  var rows=stRows().filter(function(x){
    if(q&&(x.p.name+' '+(x.p.barcode||'')+' '+(x.b?x.b.batchNo:'')).toLowerCase().indexOf(q)<0)return false;
    if(sf==='low')return !x.p.unlimited&&x.p.qty<=db.set.low;
    if(sf==='soon')return x.d!==null&&x.d>=0&&x.d<=db.set.soon;
    if(sf==='exp')return x.d!==null&&x.d<0;
    return true;
  });
  var h=rows.map(function(x){
    var st,w='';
    if(x.p.unlimited)st='<span class="bg g">غير محدود</span>';
    else if(!x.b)st='<span class="bg r">نفد</span>';
    else if(x.d<0){st='<span class="bg r">منتهي</span>';w='<button class="btn sm red" onclick="stWd('+x.p.id+','+x.b.id+')">سحب</button>'}
    else if(x.d<=db.set.soon)st='<span class="bg o">ينتهي خلال '+x.d+' يوماً</span>';
    else st='<span class="bg g">سليم</span>';
    return '<tr><td>'+esc(x.p.name)+'</td><td>'+esc(x.b?x.b.batchNo||'-':'-')+'</td><td>'+(x.b?esc(x.b.expiry):'-')+'</td><td class="'+(!x.p.unlimited&&x.p.qty<=db.set.low?'low':'')+'">'+(x.p.unlimited?'∞':x.b?esc(qtxt(x.p,x.b.qtyMinor)):'0')+'</td><td>'+st+'</td><td>'+w+'</td></tr>';
  }).join('');
  $('#sl').innerHTML=h?'<table><tr><th>الدواء</th><th>الوجبة</th><th>الانتهاء</th><th>الكمية</th><th>الحالة</th><th></th></tr>'+h+'</table>':'<div class="empty">لا توجد نتائج.</div>';
}
function stWd(pid,bid){
  var p=prod(pid),b=p.batches.find(function(x){return x.id===bid});
  if(!confirm('سحب وجبة '+p.name+' (الكمية '+b.qtyMinor+') من المخزون؟'))return;
  p.qty-=b.qtyMinor;
  p.batches=p.batches.filter(function(x){return x!==b});
  save();stock();toast('تم سحب الوجبة من المخزون');
}
function todayStr(){var d=new Date();return d.getFullYear()+'-'+('0'+(d.getMonth()+1)).slice(-2)+'-'+('0'+d.getDate()).slice(-2)}
function avail(p){
  if(p.unlimited)return Infinity;
  if(!p.batches)return p.qty;
  var t=todayStr();
  return p.batches.reduce(function(a,b){return a+(b.expiry>=t?b.qtyMinor:0)},0);
}
function warn(p){
  if(!p.batches)return '';
  var t=todayStr(),bs=p.batches.filter(function(b){return b.qtyMinor>0&&b.expiry>=t}).sort(function(a,b){return a.expiry>b.expiry?1:-1});
  if(!bs.length)return '';
  var d=dLeft(bs[0].expiry);
  return d<=db.set.soon?'<br><span class="bg o">'+(d===0?'وجبة تنتهي اليوم':'وجبة تنتهي خلال '+d+' يوماً')+'</span>':'';
}
var cu=null,tok=null,rtok=null,texp=0,rp=null,snap={products:{},sales:{},purchases:{},returns:{},set:''},revs={},lastPull='',pushing=false,pulling=false,pushN=0,pt=null,syncT=null,curV='dash';
var SB={url:'https://wfxtmihsuxambqicytci.supabase.co',key:'sb_publishable_JO-cg2lG_ZzQ4dv-zYAJQA_1Qd7Ovgy'};
var ROLES={m:{n:'مدير',a:'all'},p:{n:'صيدلي',a:['dash','pos','prods','buy','stock','ret','hist']},c:{n:'كاشير',a:['pos','ret']}};
function can(v){if(!cu)return false;if(v==='pharm')return !!cu.super;return ROLES[cu.r].a==='all'||ROLES[cu.r].a.indexOf(v)>-1}
function nextNo(a){var m=0;a.forEach(function(x){var n=x.no||(x.id<1e9?x.id:0);if(n>m)m=n});return m+1}
function setSt(ok,m){var e=$('#sy');if(!e)return;e.innerHTML=ok?'<span class="dot"></span> متصل':ic('warn',15)+' '+(m||'غير متصل');e.style.color=ok?'#169d78':'#d95c5c'}

/* ---- REST + auth ---- */
function authPost(path,body){
  return fetch(SB.url+path,{method:'POST',headers:{apikey:SB.key,'Content-Type':'application/json'},body:JSON.stringify(body)}).then(function(r){return r.json().then(function(d){return {ok:r.ok,d:d}})});
}
function setSess(d){
  tok=d.access_token;rtok=d.refresh_token;texp=Date.now()+(d.expires_in||3600)*1000;
  try{localStorage.setItem('ph_sess',JSON.stringify({r:rtok,u:d.user.id}))}catch(e){}
}
function refreshTok(){
  if(!rtok)return Promise.reject(new Error('no session'));
  if(rp)return rp;
  rp=authPost('/auth/v1/token?grant_type=refresh_token',{refresh_token:rtok}).then(function(x){rp=null;if(!x.ok)throw new Error('session expired');setSess(x.d)},function(e){rp=null;throw e});
  return rp;
}
function ensureTok(){return tok&&Date.now()<texp-60000?Promise.resolve():refreshTok()}
function api(path,o){
  o=o||{};
  return ensureTok().then(function(){
    var h={apikey:SB.key,Authorization:'Bearer '+tok,'Content-Type':'application/json'};
    Object.assign(h,o.h||{});
    return fetch(SB.url+path,{method:o.m||'GET',headers:h,body:o.b?JSON.stringify(o.b):undefined});
  }).then(function(r){
    if(!r.ok)return r.text().then(function(t){var e=new Error(t||String(r.status));e.status=r.status;throw e});
    return r.status===204?null:r.text().then(function(t){return t?JSON.parse(t):null});
  });
}
function getAll(path){
  var out=[],from=0;
  function step(){
    return api(path,{h:{'Range-Unit':'items','Range':from+'-'+(from+999)}}).then(function(rows){
      rows=rows||[];out=out.concat(rows);
      if(rows.length===1000){from+=1000;return step()}
      return out;
    },function(e){if(e.status===416)return out;throw e});
  }
  return step();
}

/* ---- session ---- */
function boot(){
  var s0=null;try{s0=JSON.parse(localStorage.getItem('ph_sess'))}catch(e){}
  if(!s0||!s0.r){showLogin();return}
  rtok=s0.r;toast('جاري تسجيل الدخول...');
  refreshTok().then(function(){return startSession(s0.u)}).catch(function(){showLogin()});
}
function showLogin(){
  $('#c').innerHTML='';
  $('#lgn').textContent=db.set.name;
  $('#lgp').value='';$('#lg').classList.add('show');$('#lgu').focus();
}
function doLogin(){
  var em=$('#lgu').value.trim(),pw=$('#lgp').value;
  if(!em||!pw)return toast('أدخل البريد وكلمة المرور');
  authPost('/auth/v1/token?grant_type=password',{email:em,password:pw}).then(function(x){
    if(!x.ok){
      $('#lgp').value='';
      var c=String(x.d&&(x.d.error_code||x.d.msg)||'');
      return toast(/not.?confirmed/i.test(c)?'البريد لم يُفعَّل بعد. تواصل مع المطور لتفعيل حسابك':'البريد أو كلمة المرور غير صحيحة',5000);
    }
    setSess(x.d);toast('جاري تحميل البيانات...');
    return startSession(x.d.user.id,em);
  }).catch(function(){toast('تعذر الاتصال بالخادم')});
}
function startSession(uid,email){
  return Promise.all([
    api('/rest/v1/profiles?user_id=eq.'+uid+'&select=name,role,pharmacy_id'),
    api('/rest/v1/super_admins?select=user_id&user_id=eq.'+uid)
  ]).then(function(r){
    var p=r[0]&&r[0][0],sup=!!(r[1]&&r[1].length);
    if(!p)throw 'noprofile';
    cu={id:uid,name:p.name,r:p.role,ph:p.pharmacy_id,super:sup};
    if(sup)return null;
    return Promise.all([
      api('/rest/v1/pharmacies?id=eq.'+p.pharmacy_id+'&select=name,expires_at,active'),
      api('/rest/v1/app_config?key=eq.payment&select=value').catch(function(){return null})
    ]).then(function(x){payInfo=(x[1]&&x[1][0]&&x[1][0].value)||'';return x[0]});
  }).then(function(rows){
    if(rows&&!applySub(rows[0]))throw 'blocked';
    return loadAll();
  }).then(function(){
    enter();startTimer();sync();
  }).catch(function(e){
    if(e==='blocked')return;
    toast(e==='noprofile'?'حسابك غير مرتبط بصلاحية. اطلب من المدير إضافتك.':'تعذر تحميل البيانات: '+String(e&&e.message||e).slice(0,90),6000);
    logout(true);
  });
}
function logout(skip){
  var done=function(){cu=null;tok=null;rtok=null;clearInterval(syncT);$('#bn').classList.remove('show');$('#ex').classList.remove('show');lastSub=0;try{localStorage.removeItem('ph_sess')}catch(e){}showLogin()};
  if(skip||!cu)return done();
  push().then(done,done);
}
function enter(){
  $('#lg').classList.remove('show');
  document.querySelectorAll('.mi').forEach(function(b){b.style.display=can(b.dataset.v)?'':'none'});
  userBox();
  nav('pos');
}
function userBox(){
  $('#ub').innerHTML='<div class="av">'+esc(cu.name.charAt(0))+'</div><div>'+esc(cu.name)+'<small>'+ROLES[cu.r].n+'</small></div><button onclick="logout()">'+ic('logout',14)+' خروج</button>';
}

/* ---- load, push, pull ---- */
function loadAll(){
  var d90=new Date(Date.now()-90*864e5).toISOString(),t0=new Date(Date.now()-60000).toISOString();
  return Promise.all([
    getAll('/rest/v1/products?select=id,data,rev&order=id.asc'),
    getAll('/rest/v1/sales?select=id,data&order=created_at.asc&created_at=gte.'+d90),
    getAll('/rest/v1/purchases?select=id,data&order=created_at.asc&created_at=gte.'+d90),
    getAll('/rest/v1/returns?select=id,data&order=created_at.asc&created_at=gte.'+d90),
    api('/rest/v1/settings?select=data')
  ]).then(function(r){
    if(db._ph!==cu.ph){db.products=[];db.sales=[];db.purchases=[];db.returns=[];db.held=[];db.set=Object.assign({name:'PHARMARON',addr:'',phone:'',low:5,soon:90,margin:30},{})}
    db._ph=cu.ph;
    var empty=!r[0].length&&!r[1].length&&!r[2].length;
    snap={products:{},sales:{},purchases:{},returns:{},set:''};revs={};
    if(!empty){
      db.products=r[0].map(function(x){snap.products[x.id]=JSON.stringify(x.data);revs[x.id]=x.rev;return x.data});
      ['sales','purchases','returns'].forEach(function(t,i){
        db[t]=r[i+1].map(function(x){snap[t][x.id]=JSON.stringify(x.data);return x.data});
      });
    }
    if(r[4]&&r[4][0]){db.set=Object.assign({name:'PHARMARON',addr:'',phone:'',low:5,soon:90,margin:30},r[4][0].data);snap.set=JSON.stringify(db.set)}
    lastPull=t0;
    try{localStorage.setItem('pharmaron',JSON.stringify(db))}catch(e){}
  });
}
function schedPush(){if(!cu)return;clearTimeout(pt);pt=setTimeout(sync,400)}
function startTimer(){
  clearInterval(syncT);syncT=setInterval(sync,8000);
  if(!window.phVis){window.phVis=1;document.addEventListener('visibilitychange',function(){if(!document.hidden&&cu)sync()})}
}
function sync(){dayCheck();subCheck();return push().then(pull).catch(function(){})}
function bulk(t,rows,mode){
  var jobs=[];
  for(var i=0;i<rows.length;i+=200){
    (function(ch){
      jobs.push(api('/rest/v1/'+t+'?on_conflict=pharmacy_id,id',{m:'POST',h:{Prefer:'resolution='+mode+',return=minimal'},b:ch.map(function(x){return {id:x.o.id,data:x.o}})}).then(function(){
        ch.forEach(function(x){if(t==='products'){revs[x.o.id]=0;snap.products[x.o.id]=x.k}else snap[t][x.o.id]=x.k});
      }));
    })(rows.slice(i,i+200));
  }
  return Promise.all(jobs);
}
function idx(a){var o={};(a||[]).forEach(function(x){o[x.id]=x});return o}
function merge3(b,m,t){
  var res=JSON.parse(JSON.stringify(t));
  Object.keys(m).forEach(function(k){
    if(k==='batches'||k==='qty')return;
    if(JSON.stringify(m[k])!==JSON.stringify(b[k]))res[k]=m[k];
  });
  res.qty=(t.qty||0)+((m.qty||0)-(b.qty||0));
  var bb=idx(b.batches),mb=idx(m.batches),tb=idx(t.batches),out=[];
  Object.keys(mb).concat(Object.keys(tb).filter(function(i){return !mb[i]})).forEach(function(i){
    var x=mb[i],y=tb[i],z=bb[i];
    if(x&&y)out.push(Object.assign({},y,{qtyMinor:Math.max(0,y.qtyMinor+(x.qtyMinor-(z?z.qtyMinor:0)))}));
    else if(x&&!y){if(!z)out.push(x)}
    else if(y&&!z)out.push(y);
  });
  if(out.length||t.batches||m.batches)res.batches=out;
  return res;
}
function casP(o,n){
  var k=JSON.stringify(o),rev=revs[o.id];
  return api('/rest/v1/products?id=eq.'+o.id+'&rev=eq.'+rev,{m:'PATCH',h:{Prefer:'return=representation'},b:{data:o,rev:rev+1,updated_at:new Date().toISOString()}}).then(function(rows){
    if(rows&&rows.length){snap.products[o.id]=k;revs[o.id]=rev+1;return}
    if(n>4)throw new Error('conflict');
    return api('/rest/v1/products?id=eq.'+o.id+'&select=data,rev').then(function(cur){
      if(!cur||!cur.length){delete revs[o.id];delete snap.products[o.id];return}
      var res=merge3(JSON.parse(snap.products[o.id]||'{}'),o,cur[0].data);
      Object.keys(o).forEach(function(x){delete o[x]});Object.assign(o,res);
      snap.products[o.id]=JSON.stringify(cur[0].data);revs[o.id]=cur[0].rev;
      return casP(o,n+1);
    });
  });
}
function push(){
  if(pushing||!cu)return Promise.resolve();
  pushing=true;pushN++;
  var jobs=[],err=null;
  [['sales','merge-duplicates'],['purchases','ignore-duplicates'],['returns','ignore-duplicates']].forEach(function(tm){
    var rows=[];
    db[tm[0]].forEach(function(o){var k=JSON.stringify(o);if(snap[tm[0]][o.id]!==k)rows.push({o:o,k:k})});
    if(rows.length)jobs.push(bulk(tm[0],rows,tm[1]));
  });
  var np=[];
  db.products.forEach(function(o){
    var k=JSON.stringify(o);
    if(revs[o.id]===undefined)np.push({o:o,k:k});
    else if(snap.products[o.id]!==k)jobs.push(casP(o,0));
  });
  if(np.length)jobs.push(bulk('products',np,'ignore-duplicates'));
  Object.keys(snap.products).forEach(function(id){
    if(!db.products.some(function(p){return String(p.id)===id}))
      jobs.push(api('/rest/v1/products?id=eq.'+id,{m:'DELETE'}).then(function(){delete snap.products[id];delete revs[id]}));
  });
  if(cu.r==='m'&&JSON.stringify(db.set)!==snap.set){
    var sk=JSON.stringify(db.set);
    jobs.push(api('/rest/v1/settings?on_conflict=pharmacy_id',{m:'POST',h:{Prefer:'resolution=merge-duplicates,return=minimal'},b:{data:db.set}}).then(function(){snap.set=sk}));
  }
  jobs=jobs.map(function(j){return j.catch(function(e){err=e})});
  return Promise.all(jobs).then(function(){
    pushing=false;
    if(err)setSt(false,'تعذرت المزامنة');
    else if(jobs.length)setSt(true);
  });
}
function pull(){
  if(pulling||pushing||!cu)return Promise.resolve();
  pulling=true;
  var n0=pushN,t0=new Date(Date.now()-60000).toISOString(),since=lastPull||t0,ch=false;
  return Promise.all([
    api('/rest/v1/products?select=id,data,rev&updated_at=gt.'+since),
    api('/rest/v1/products?select=id'),
    api('/rest/v1/sales?select=id,data&created_at=gt.'+since),
    api('/rest/v1/purchases?select=id,data&created_at=gt.'+since),
    api('/rest/v1/returns?select=id,data&created_at=gt.'+since),
    api('/rest/v1/settings?select=data')
  ]).then(function(r){
    (r[0]||[]).forEach(function(x){
      var l=db.products.find(function(p){return p.id===x.id});
      if(l&&JSON.stringify(l)!==snap.products[x.id])return;
      var k=JSON.stringify(x.data);
      if(l){
        if(snap.products[x.id]!==k){Object.keys(l).forEach(function(z){delete l[z]});Object.assign(l,x.data);ch=true}
      }else{db.products.push(x.data);ch=true}
      snap.products[x.id]=k;revs[x.id]=x.rev;
    });
    if(!(r[1]&&r[1].length)&&Object.keys(revs).length){lastSub=0;subCheck()}
    if(!pushing&&pushN===n0&&((r[1]&&r[1].length)||!Object.keys(revs).length)){
      var ids={};(r[1]||[]).forEach(function(x){ids[x.id]=1});
      var before=db.products.length;
      db.products=db.products.filter(function(p){return revs[p.id]===undefined||ids[p.id]});
      if(db.products.length!==before)ch=true;
      Object.keys(revs).forEach(function(k){if(!ids[k]){delete revs[k];delete snap.products[k]}});
    }
    ['sales','purchases','returns'].forEach(function(t,i){
      (r[i+2]||[]).forEach(function(x){
        if(db[t].some(function(o){return o.id===x.id}))return;
        db[t].push(x.data);snap[t][x.id]=JSON.stringify(x.data);ch=true;
      });
    });
    if(r[5]&&r[5][0]){
      var d2=Object.assign({name:'PHARMARON',addr:'',phone:'',low:5,soon:90,margin:30},r[5][0].data),k2=JSON.stringify(d2);
      if(JSON.stringify(db.set)===snap.set&&k2!==snap.set){db.set=d2;snap.set=k2;ch=true}
    }
    lastPull=t0;setSt(true);
    if(ch){try{localStorage.setItem('pharmaron',JSON.stringify(db))}catch(e){}refresh()}
  }).catch(function(){setSt(false,'غير متصل')}).then(function(){pulling=false});
}
function refresh(){
  if(curV==='dash')dash();
  else if(curV==='stock'){if(sq2==='')stock();else stList()}
  else if(curV==='prods'&&$('#pl'))listP();
}

/* ---- users (cloud profiles) ---- */
function users(){
  api('/rest/v1/profiles?select=user_id,name,role&pharmacy_id=eq.'+cu.ph+'&order=name.asc').then(function(list){
    var rows=(list||[]).map(function(u){
      return '<tr><td>'+esc(u.name)+'</td><td>'+(ROLES[u.role]?ROLES[u.role].n:u.role)+'</td><td>'+(u.user_id===cu.id?'<small style="color:var(--muted)">حسابك</small>':'<button class="btn sm red" onclick="uDel(\''+u.user_id+'\')">إزالة</button>')+'</td></tr>';
    }).join('');
    $('#c').innerHTML='<div class="card" style="margin-bottom:15px"><h3>إضافة مستخدم</h3><div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px;align-items:end"><div><label>الاسم</label><input id="un"></div><div><label>البريد الإلكتروني</label><input id="ue" type="email" dir="ltr"></div><div><label>كلمة المرور (6 أحرف أو أكثر)</label><input id="up" type="password" dir="ltr" autocomplete="new-password"></div><div><label>الصلاحية</label><select id="ur"><option value="c">كاشير (البيع والمرتجعات)</option><option value="p">صيدلي</option><option value="m">مدير (كل الصلاحيات)</option></select></div><button class="btn" onclick="uAdd()">إضافة</button></div></div>'+
     '<div class="card"><h3>المستخدمون</h3><div class="tw"><table><tr><th>الاسم</th><th>الصلاحية</th><th></th></tr>'+rows+'</table></div></div>';
  }).catch(function(){toast('تعذر تحميل المستخدمين')});
}
function uAdd(){
  var n=$('#un').value.trim(),em=$('#ue').value.trim(),pw=$('#up').value,role=$('#ur').value;
  if(!n||!em)return toast('أدخل الاسم والبريد');
  if(pw.length<6)return toast('كلمة المرور 6 أحرف على الأقل');
  authPost('/auth/v1/signup',{email:em,password:pw}).then(function(x){
    var id=x.d&&((x.d.user&&x.d.user.id)||x.d.id);
    if(!x.ok||!id)throw new Error(x.d&&(x.d.msg||x.d.error_description)||'فشل إنشاء الحساب');
    return api('/rest/v1/profiles',{m:'POST',h:{Prefer:'return=minimal'},b:{user_id:id,name:n,role:role}});
  }).then(function(){users();toast('تمت إضافة المستخدم')}).catch(function(e){toast(String(e.message||e).slice(0,100),5000)});
}
function uDel(id){
  if(!confirm('إزالة صلاحيات هذا المستخدم؟ لن يتمكن من استخدام النظام.'))return;
  api('/rest/v1/profiles?user_id=eq.'+id,{m:'DELETE'}).then(function(){users();toast('تمت إزالة المستخدم')}).catch(function(){toast('تعذرت الإزالة')});
}
function settings(){
  var z=db.set;
  $('#c').innerHTML='<div class="card" style="margin-bottom:15px"><h3>بيانات الصيدلية</h3><div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px"><div><label>اسم الصيدلية (يظهر على الوصل)</label><input id="sn" value="'+esc(z.name)+'"></div><div><label>العنوان (اختياري)</label><input id="sa" value="'+esc(z.addr)+'"></div><div><label>الهاتف (اختياري)</label><input id="sp" value="'+esc(z.phone)+'"></div></div>'+
   '<h3 style="margin-top:22px">حدود التنبيه</h3><div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px"><div><label>نواقص المخزون: عند وصول الكمية إلى (وحدة صغرى)</label><input id="slow" type="number" min="0" value="'+z.low+'"></div><div><label>قرب الانتهاء: قبل كم يوماً</label><input id="ssoon" type="number" min="1" value="'+z.soon+'"></div><div><label>هامش الربح للأسعار المقترحة من الكتالوج (%)</label><input id="smar" type="number" min="0" value="'+z.margin+'"></div></div><button class="btn" style="margin-top:16px" onclick="setSave()">حفظ الإعدادات</button></div>'+
   (cu.super?'<div class="card" style="margin-bottom:15px"><h3>كتالوج الأدوية المركزي</h3><p style="font-size:12px;color:var(--muted);margin-bottom:12px">ملف CSV يضم أسماء الأدوية وتفاصيلها، فتظهر عند كتابة اسم الدواء في قسم المنتجات. إعادة رفع الملف تحدّث الأدوية الموجودة ولا تكرّرها.</p><label class="btn" style="margin:0;cursor:pointer;display:inline-block;font-size:14px;color:#fff">اختيار ملف الكتالوج<input type="file" accept=".csv,text/csv" style="display:none" onchange="importCatalog(this)"></label><div id="cst" style="margin-top:12px;font-size:13px"></div></div>':'')+
   '<div class="card" style="margin-bottom:15px"><h3>الأسعار</h3><p style="font-size:12px;color:var(--muted);margin-bottom:12px">تقريب أسعار البيع لكل المنتجات الموجودة إلى مضاعفات 250 دينار (للأعلى).</p><button class="btn" onclick="roundAll()">تقريب كل الأسعار</button></div>'+
   '<div class="card"><h3>النسخ الاحتياطي</h3><p style="font-size:12px;color:var(--muted);margin-bottom:12px">بياناتك محفوظة في السحابة وتظهر على كل الأجهزة. يمكنك مع ذلك تحميل نسخة احتياطية منها في ملف.</p><button class="btn" onclick="exportData()">تحميل نسخة احتياطية</button></div>';
}
var catRes=[],catT=null,catSeq=0;
var CATSEL='select=id,name,barcode,maker,sci,form,units,major,minor,buy';
function cl250(x){return Math.ceil(x/250)*250}
function rnd250(x){return Math.max(250,Math.round(x/250)*250)}
function rnd250in(e){var v=Number(e.value);if(v>0)e.value=rnd250(v)}
function calcPrices(){
  var g=function(id){var e=$('#'+id);return e?Number(e.value)||0:0};
  var buy=g('buyPrice'),u=g('units')||1,m=g('mar')/100;
  if(!(buy>0))return;
  var mj=cl250(buy*(1+m));
  $('#majorPrice').value=mj;
  $('#minorPrice').value=g('units')>0?cl250(mj/u):'';
}
function catQ(v){
  clearTimeout(catT);
  v=(v||'').trim();
  if(v.length<2){var b0=$('#crs');if(b0)b0.innerHTML='';return}
  catT=setTimeout(function(){
    var seq=++catSeq,w=v.replace(/[,()*%\\]/g,' ').trim().split(/\s+/).filter(Boolean);
    if(!w.length)return;
    var enc=encodeURIComponent('*'+w.join('*')+'*'),f='name.ilike.'+enc+',sci.ilike.'+enc;
    if(/^\d{6,}$/.test(v))f+=',barcode.eq.'+encodeURIComponent(v);
    api('/rest/v1/catalog?'+CATSEL+'&or=('+f+')&order=name.asc&limit=8').then(function(rows){
      if(seq!==catSeq)return;
      catRes=rows||[];
      var box=$('#crs');if(!box)return;
      box.innerHTML=catRes.length?catRes.map(function(c,i){
        return '<button class="ri" onmousedown="event.preventDefault()" onclick="catPick('+i+')"><span><b>'+esc(c.name)+'</b><small>'+esc([c.maker,c.sci].filter(Boolean).join(' · '))+'</small></span>'+(c.buy?'<em>'+fmt(c.buy)+'</em>':'')+'</button>';
      }).join(''):'<div class="empty" style="padding:12px">لا توجد نتائج في الكتالوج، يمكنك إدخال الدواء يدوياً</div>';
    }).catch(function(){var box=$('#crs');if(box)box.innerHTML='<div class="empty" style="padding:12px">تعذر البحث في الكتالوج</div>'});
  },250);
}
function catPick(i){
  var c=catRes[i];if(!c)return;
  function put(id,v){var e=$('#'+id);if(e)e.value=v==null?'':v}
  put('n',c.name);put('bc',c.barcode);put('form',c.form);put('major',c.major);var tab=(c.minor==='حبة');put('minor',tab?'شريط':c.minor);put('units',tab?'':(c.units||1));
  put('buyPrice',c.buy);
  if(c.buy){calcPrices()}
  var b=$('#crs');if(b)b.innerHTML='';
  if(c.barcode&&db.products.some(function(p){return p.barcode===c.barcode}))toast('هذا الدواء مضاف مسبقاً إلى المنتجات',3500);
  if(tab)toast('أدخل عدد الشرائط داخل العلبة',4500);
  var nx=$(tab?'#units':(c.buy?'#batchNo':'#buyPrice'));if(nx)nx.focus();
}
function catByCode(v){
  api('/rest/v1/catalog?'+CATSEL+'&barcode=eq.'+encodeURIComponent(v)+'&limit=1').then(function(rows){
    if(rows&&rows[0]){catRes=rows;catPick(0);toast('تم جلب بيانات الدواء من الكتالوج')}
    else $('#n').focus();
  }).catch(function(){$('#n').focus()});
}
function csvParse(t){
  var rows=[],row=[],f='',q=false,i=0,n=t.length;
  if(t.charCodeAt(0)===0xFEFF)i=1;
  for(;i<n;i++){
    var ch=t[i];
    if(q){if(ch==='"'){if(t[i+1]==='"'){f+='"';i++}else q=false}else f+=ch}
    else if(ch==='"')q=true;
    else if(ch===','){row.push(f);f=''}
    else if(ch==='\n'||ch==='\r'){if(ch==='\r'&&t[i+1]==='\n')i++;row.push(f);f='';if(row.length>1||row[0]!=='')rows.push(row);row=[]}
    else f+=ch;
  }
  if(f!==''||row.length){row.push(f);rows.push(row)}
  return rows;
}
function importCatalog(inp){
  var f=inp.files[0],st=$('#cst');if(!f)return;
  var rd=new FileReader();
  rd.onload=function(){
    var rows=csvParse(rd.result),h=rows.shift(),ix={};
    h.forEach(function(k,i){ix[k.trim()]=i});
    if(ix.id===undefined||ix.name===undefined){st.textContent='ملف غير صالح: الأعمدة id و name مطلوبة';return}
    var data=rows.map(function(r){
      var num=function(k){var v=r[ix[k]];return v===''||v===undefined?null:Number(v)};
      return {id:Number(r[ix.id]),name:r[ix.name],barcode:r[ix.barcode]||null,maker:r[ix.maker]||null,sci:r[ix.sci]||null,form:r[ix.form]||null,units:num('units'),major:r[ix.major]||null,minor:r[ix.minor]||null,buy:num('buy')};
    }).filter(function(x){return x.id&&x.name});
    var done=0;
    function step(){
      if(done>=data.length){st.textContent='تم استيراد '+done+' دواء إلى الكتالوج';return Promise.resolve()}
      var ch=data.slice(done,done+1000);
      return api('/rest/v1/catalog?on_conflict=id',{m:'POST',h:{Prefer:'resolution=merge-duplicates,return=minimal'},b:ch}).then(function(){
        done+=ch.length;st.textContent='جاري الاستيراد... '+done+' / '+data.length;return step();
      });
    }
    st.textContent='جاري الاستيراد... 0 / '+data.length;
    step().catch(function(e){st.textContent='توقف الاستيراد عند '+done+': '+String(e.message||e).slice(0,140)});
  };
  rd.readAsText(f);inp.value='';
}
var hDay='';
function ymd(d){return d.getFullYear()+'-'+('0'+(d.getMonth()+1)).slice(-2)+'-'+('0'+d.getDate()).slice(-2)}
function hist(){
  if(!hDay)hDay=todayStr();
  $('#c').innerHTML='<div class="card" style="margin-bottom:15px"><div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center"><button class="btn gray" onclick="hShift(-1)">اليوم السابق</button><input id="hd" type="date" style="width:auto" max="'+todayStr()+'" value="'+hDay+'" onchange="hSet(this.value)"><button class="btn gray" onclick="hShift(1)">اليوم التالي</button><button class="btn" onclick="hSet(todayStr())">اليوم</button></div></div><div id="hb"></div>';
  histLoad();
}
function hSet(v){if(!v||v>todayStr())return toast('اختر تاريخاً صحيحاً');hDay=v;hist()}
function hShift(d){var x=new Date(hDay+'T00:00:00');x.setDate(x.getDate()+d);hSet(ymd(x))}
function histLoad(){
  var a=new Date(hDay+'T00:00:00'),b=new Date(a.getTime()+864e5),box=$('#hb');
  box.innerHTML='<div class="empty">جاري التحميل...</div>';
  var inR=function(x){return x.t>=a.getTime()&&x.t<b.getTime()};
  if(Date.now()-a.getTime()<85*864e5){hRender(db.sales.filter(inR),db.returns.filter(inR));return}
  var q='?select=id,data&created_at=gte.'+encodeURIComponent(a.toISOString())+'&created_at=lt.'+encodeURIComponent(b.toISOString());
  Promise.all([api('/rest/v1/sales'+q),api('/rest/v1/returns'+q)]).then(function(r){
    var sl=(r[0]||[]).map(function(x){return x.data}),rl=(r[1]||[]).map(function(x){return x.data});
    sl.forEach(function(x){if(!db.sales.some(function(y){return y.id===x.id})){db.sales.push(x);snap.sales[x.id]=JSON.stringify(x)}});
    hRender(sl,rl);
  }).catch(function(){var e=$('#hb');if(e)e.innerHTML='<div class="empty">تعذر تحميل بيانات هذا اليوم</div>'});
}
function hRender(sl,rl){
  var box=$('#hb');if(!box)return;
  var sum=0,pr=0,rs=0,rp=0;
  sl.forEach(function(x){sum+=x.total;pr+=x.profit});
  rl.forEach(function(x){rs+=x.total;rp+=x.profit});
  var rows=sl.slice().sort(function(x,y){return y.t-x.t}).map(function(x){
    var hasR=x.lines&&x.lines.some(function(l){return l.r>0});
    return '<tr><td>#'+(x.no||x.id)+(hasR?' <span class="bg o">مرتجع</span>':'')+'</td><td>'+new Date(x.t).toLocaleTimeString('ar-IQ-u-nu-latn',{hour:'2-digit',minute:'2-digit'})+'</td><td>'+x.n+' صنف</td><td>'+esc(x.by||'-')+'</td><td>'+fmt(x.total)+'</td><td><button class="btn sm gray" onclick="printSale('+x.id+')" title="طباعة">'+ic('print',16)+'</button> '+(x.lines?'<button class="btn sm" onclick="nav(\'ret\');rOpen('+x.id+')">إرجاع</button>':'')+'</td></tr>';
  }).join('');
  var lbl=new Date(hDay+'T00:00:00').toLocaleDateString('ar-IQ-u-nu-latn',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
  box.innerHTML='<div class="stats">'+[['صافي المبيعات',fmt(sum-rs)],['صافي الأرباح',fmt(pr-rp)],['عدد الفواتير',sl.length],['المرتجعات',fmt(rs)]].map(function(a){return '<div class="card"><div class="sl">'+a[0]+'</div><div class="sv">'+a[1]+'</div></div>'}).join('')+'</div>'+
   '<div class="card"><h3>فواتير '+lbl+'</h3>'+(rows?'<div class="tw"><table><tr><th>الفاتورة</th><th>الوقت</th><th>الأصناف</th><th>الكاشير</th><th>الإجمالي</th><th></th></tr>'+rows+'</table></div>':'<div class="empty">لا توجد مبيعات في هذا اليوم</div>')+'</div>';
}
var lastSub=0,SUPPORT_MAIL='hussian.20h@gmail.com';
function contactLinks(p){
  var sub=encodeURIComponent('تجديد اشتراك'+(p&&p.name?' - '+p.name:''));
  return '<a href="mailto:'+SUPPORT_MAIL+'?subject='+sub+'"><bdi dir="ltr">'+SUPPORT_MAIL+'</bdi></a>';
}
function applySub(p){
  var bn=$('#bn');
  if(!p)return true;
  var d=dLeft(p.expires_at);
  if(!p.active||d<0){showExpired(p,d);return false}
  if(d<=14){bn.innerHTML='ينتهي اشتراك صيدليتك '+(d===0?'اليوم':'خلال '+d+' يوماً')+' (بتاريخ '+esc(p.expires_at)+'). للتجديد راسلنا على: '+contactLinks(p)+(payInfo?' · <a href="#" onclick="showPay();return false">طريقة الدفع</a>':'');bn.classList.add('show')}
  else bn.classList.remove('show');
  return true;
}
function showExpired(p,d){
  clearInterval(syncT);
  $('#lg').classList.remove('show');
  var msg=!p.active?'تم إيقاف حساب صيدلية «'+esc(p.name)+'».':'انتهى اشتراك صيدلية «'+esc(p.name)+'» بتاريخ '+esc(p.expires_at)+'.';
  $('#exc').innerHTML='<h3>'+(p.active?'انتهى الاشتراك':'الحساب موقوف')+'</h3><p style="margin:12px 0;font-size:14px;line-height:1.9">'+msg+'<br>بياناتك محفوظة وتعود فور التجديد.<br>للتجديد راسلنا على:<br>'+contactLinks(p)+'</p>'+payBlock()+'<button class="btn gray" onclick="logout()">تسجيل الخروج</button>';
  $('#ex').classList.add('show');
}
function subCheck(){
  if(!cu||cu.super||Date.now()-lastSub<300000)return;
  lastSub=Date.now();
  api('/rest/v1/pharmacies?id=eq.'+cu.ph+'&select=name,expires_at,active').then(function(rows){if(rows&&rows[0])applySub(rows[0])}).catch(function(){});
}
var payInfo='';
function payBlock(){
  if(!payInfo)return '';
  return '<div style="background:var(--in);border:1px dashed var(--bd);border-radius:14px;padding:14px;margin:0 0 14px;text-align:right"><b style="font-size:13px">طريقة الدفع</b><div style="white-space:pre-wrap;line-height:2;font-size:14px;margin-top:6px;user-select:text">'+esc(payInfo)+'</div><button class="btn sm gray" style="margin-top:8px" onclick="copyPay()">نسخ</button></div>';
}
function showPay(){
  $('#mdc').innerHTML='<h3>طريقة الدفع</h3>'+payBlock().replace('<b style="font-size:13px">طريقة الدفع</b>','')+'<button class="btn gray" onclick="closeMd()">إغلاق</button>';
  $('#md').classList.add('show');
}
function copyPay(){
  var done=function(){toast('تم النسخ')};
  if(navigator.clipboard&&navigator.clipboard.writeText)navigator.clipboard.writeText(payInfo).then(done,function(){toast('تعذر النسخ، حدد النص يدوياً')});
  else toast('حدد النص وانسخه يدوياً');
}
function saveCfg(){
  var v=$('#payt').value.trim();
  api('/rest/v1/app_config?on_conflict=key',{m:'POST',h:{Prefer:'resolution=merge-duplicates,return=minimal'},b:{key:'payment',value:v}}).then(function(){payInfo=v;toast('تم حفظ تعليمات الدفع')}).catch(function(){toast('تعذر الحفظ. تأكد من تشغيل ملف payment-setup.sql',5000)});
}
var pCache=[];
function pharm(){
  Promise.all([
    api('/rest/v1/pharmacies?select=id,name,expires_at,active&order=id.asc'),
    api('/rest/v1/app_config?key=eq.payment&select=value').catch(function(){return []})
  ]).then(function(rs){
    var list=rs[0],cfg=(rs[1]&&rs[1][0]&&rs[1][0].value)||'';
    pCache=list||[];
    var act=0,soon=0,exp=0;
    var rows=pCache.map(function(p){
      var d=dLeft(p.expires_at),st;
      if(!p.active)st='<span class="bg r">موقوفة</span>';
      else if(d<0){st='<span class="bg r">منتهية</span>';exp++}
      else if(d<=14){st='<span class="bg o">ينتهي خلال '+d+' يوماً</span>';soon++;act++}
      else{st='<span class="bg g">نشطة</span>';act++}
      return '<tr><td>'+esc(p.name)+'</td><td>'+st+'</td><td>'+esc(p.expires_at)+'</td><td><button class="btn sm" onclick="pRenew('+p.id+',365)">تجديد سنة</button> <button class="btn sm gray" onclick="pRenew('+p.id+',30)">+30 يوم</button> <button class="btn sm '+(p.active?'red':'gray')+'" onclick="pToggle('+p.id+')">'+(p.active?'إيقاف':'تفعيل')+'</button></td></tr>';
    }).join('');
    $('#c').innerHTML='<div class="stats">'+[['عدد الصيدليات',pCache.length],['نشطة',act],['تنتهي قريباً',soon],['منتهية',exp]].map(function(a){return '<div class="card"><div class="sl">'+a[0]+'</div><div class="sv">'+a[1]+'</div></div>'}).join('')+'</div>'+
     '<div class="card" style="margin-bottom:15px"><h3>إضافة صيدلية جديدة</h3><div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px;align-items:end"><div><label>اسم الصيدلية</label><input id="phn"></div><div><label>اسم المدير</label><input id="phm"></div><div><label>بريد المدير</label><input id="phe" type="email" dir="ltr"></div><div><label>كلمة المرور (6 أحرف أو أكثر)</label><input id="php" type="password" dir="ltr" autocomplete="new-password"></div><div><label>مدة الاشتراك بالأيام (14 تجربة، 365 سنة)</label><input id="phd" type="number" min="1" value="14"></div><button class="btn" onclick="pAdd()">إضافة</button></div></div>'+
     '<div class="card" style="margin-bottom:15px"><h3>تعليمات الدفع (تظهر للصيدليات عند التجديد)</h3><textarea id="payt" rows="4" placeholder="اكتب هنا طريقة الدفع التي تريد أن تظهر للصيدليات، ثم احفظ">'+esc(cfg)+'</textarea><button class="btn" style="margin-top:12px" onclick="saveCfg()">حفظ</button></div>'+
     '<div class="card"><h3>الصيدليات</h3><div class="tw"><table><tr><th>الصيدلية</th><th>الحالة</th><th>ينتهي في</th><th></th></tr>'+rows+'</table></div></div>';
  }).catch(function(){toast('تعذر تحميل الصيدليات')});
}
function pAdd(){
  var n=$('#phn').value.trim(),m=$('#phm').value.trim(),em=$('#phe').value.trim(),pw=$('#php').value,days=Math.floor(Number($('#phd').value));
  if(!n||!m||!em)return toast('أدخل اسم الصيدلية والمدير والبريد');
  if(pw.length<6)return toast('كلمة المرور 6 أحرف على الأقل');
  if(!(days>=1))return toast('مدة الاشتراك غير صحيحة');
  var uid,pid;
  authPost('/auth/v1/signup',{email:em,password:pw}).then(function(x){
    var id=x.d&&((x.d.user&&x.d.user.id)||x.d.id);
    if(!x.ok||!id)throw new Error(x.d&&(x.d.msg||x.d.error_description)||'فشل إنشاء حساب المدير');
    uid=id;
    var e=new Date();e.setDate(e.getDate()+days);
    return api('/rest/v1/pharmacies',{m:'POST',h:{Prefer:'return=representation'},b:{name:n,expires_at:ymd(e)}});
  }).then(function(rows){
    pid=rows[0].id;
    return api('/rest/v1/profiles',{m:'POST',h:{Prefer:'return=minimal'},b:{user_id:uid,name:m,role:'m',pharmacy_id:pid}});
  }).then(function(){
    return api('/rest/v1/settings',{m:'POST',h:{Prefer:'return=minimal'},b:{pharmacy_id:pid,data:{name:n,addr:'',phone:'',low:5,soon:90,margin:30}}});
  }).then(function(){pharm();toast('تمت إضافة الصيدلية')}).catch(function(e){toast(String(e.message||e).slice(0,110),5000)});
}
function pRenew(id,days){
  var p=pCache.find(function(x){return x.id===id});if(!p)return;
  var b=new Date(Math.max(Date.now(),new Date(p.expires_at+'T00:00:00').getTime()));
  b.setDate(b.getDate()+days);
  api('/rest/v1/pharmacies?id=eq.'+id,{m:'PATCH',h:{Prefer:'return=minimal'},b:{expires_at:ymd(b),active:true}}).then(function(){pharm();toast('تم التجديد حتى '+ymd(b))}).catch(function(){toast('تعذر التجديد')});
}
function pToggle(id){
  var p=pCache.find(function(x){return x.id===id});if(!p)return;
  if(id===cu.ph&&p.active)return toast('لا يمكن إيقاف صيدليتك أنت');
  api('/rest/v1/pharmacies?id=eq.'+id,{m:'PATCH',h:{Prefer:'return=minimal'},b:{active:!p.active}}).then(function(){pharm()}).catch(function(){toast('تعذر التعديل')});
}
var tdOpen=false,curDay='';
function setDate(){$('#dt').innerHTML=ic('cal',15)+' '+new Date().toLocaleDateString('ar-IQ-u-nu-latn',{weekday:'long',year:'numeric',month:'long',day:'numeric'})}
function dayCheck(){
  var d=todayStr();
  if(d!==curDay){curDay=d;setDate();if(curV==='dash')dash()}
}
function setSave(){
  var low=Number($('#slow').value),soon=Number($('#ssoon').value);
  if(!(low>=0)||!(soon>=1))return toast('تحقق من قيم التنبيه');
  db.set={name:$('#sn').value.trim()||'PHARMARON',addr:$('#sa').value.trim(),phone:$('#sp').value.trim(),low:Math.floor(low),soon:Math.floor(soon),margin:Math.max(0,Number($('#smar').value)||0)};
  save();toast('تم حفظ الإعدادات');
}
function exportData(){
  var b=new Blob([JSON.stringify(db)],{type:'application/json'}),a=document.createElement('a');
  a.href=URL.createObjectURL(b);a.download='pharmaron-backup-'+todayStr()+'.json';
  document.body.appendChild(a);a.click();a.remove();
  setTimeout(function(){URL.revokeObjectURL(a.href)},1000);
}
function importData(inp){
  var f=inp.files[0];if(!f)return;
  var rd=new FileReader();
  rd.onload=function(){
    try{
      var d=JSON.parse(rd.result);
      if(!d.products||!d.sales)throw 0;
      if(!confirm('سيتم استبدال كل البيانات الحالية بالنسخة الاحتياطية. متابعة؟'))return;
      db=d;normalize();save();
      try{sessionStorage.removeItem('ph_user')}catch(e){}
      location.reload();
    }catch(e){toast('ملف النسخة الاحتياطية غير صالح')}
  };
  rd.readAsText(f);
}
function resetAll(){
  if(!confirm('سيتم حذف جميع البيانات نهائياً. هل أنت متأكد؟'))return;
  if(!confirm('تأكيد أخير: لا يمكن التراجع عن الحذف. متابعة؟'))return;
  try{localStorage.removeItem('pharmaron');sessionStorage.removeItem('ph_user')}catch(e){}
  location.reload();
}
var autoPrint=false,rId=0;
function rcHtml(x){
  var d=new Date(x.t),gross=x.total+(x.discount||0),L='ar-IQ-u-nu-latn';
  var row=function(a,b,c){return '<div class="rc-row'+(c?' '+c:'')+'"><span>'+a+'</span><b>'+b+'</b></div>'};
  var items=x.lines.map(function(l){
    return '<div class="rc-item"><div class="rc-iname">'+esc(l.name)+'</div><div class="rc-irow"><span>'+l.q+' '+esc(l.un||'')+' × '+fmt(l.price)+'</span><b>'+fmt(l.q*l.price)+'</b></div>'+(l.note?'<div class="rc-note">الاستعمال: '+esc(l.note)+'</div>':'')+'</div>';
  }).join('');
  var h='<div class="rc-head"><div class="rc-name">'+esc(db.set.name)+'</div>'+(db.set.addr?'<div class="rc-sub">'+esc(db.set.addr)+'</div>':'')+(db.set.phone?'<div class="rc-sub" dir="ltr">'+esc(db.set.phone)+'</div>':'')+'</div><div class="rc-line"></div>'+
   row('رقم الفاتورة','#'+(x.no||x.id))+
   row('التاريخ',d.toLocaleDateString(L,{year:'numeric',month:'2-digit',day:'2-digit'})+' '+d.toLocaleTimeString(L,{hour:'2-digit',minute:'2-digit'}))+
   (x.by?row('الكاشير',esc(x.by)):'')+
   '<div class="rc-line"></div>'+items+'<div class="rc-line"></div>';
  if(x.discount>0)h+=row('المجموع',fmt(gross))+row('الخصم',fmt(x.discount));
  h+=row('الإجمالي',fmt(x.total),'rc-total');
  if(x.paid>0)h+=row('المدفوع',fmt(x.paid))+row('الباقي',fmt(x.paid-x.total));
  return h+'<div class="rc-line"></div><div class="rc-foot">شكراً لزيارتكم<br>ونتمنى لكم الشفاء العاجل</div>';
}
function printSale(x){
  if(typeof x==='number')x=db.sales.find(function(s){return s.id===x});
  if(!x||!x.lines)return toast('لا تتوفر تفاصيل لهذه الفاتورة');
  $('#rc').innerHTML=rcHtml(x);
  window.print();
}
function hold(){
  if(!cart.length)return toast('السلة فارغة');
  db.held.push({id:Date.now(),t:Date.now(),cart:JSON.parse(JSON.stringify(cart)),disc:disc});
  save();cart=[];disc=0;paid=0;cartR();heldR();toast('تم تعليق الفاتورة');
}
function unhold(id){
  if(cart.length)return toast('أكمل الفاتورة الحالية أو علّقها أولاً');
  var h=db.held.find(function(x){return x.id===id});
  cart=h.cart.filter(function(c){return prod(c.id)});
  disc=h.disc||0;
  db.held=db.held.filter(function(x){return x!==h});
  save();cartR();heldR();
}
function delHeld(id){db.held=db.held.filter(function(x){return x.id!==id});save();heldR()}
function heldR(){
  var e=$('#hd');if(!e)return;
  if(!db.held.length){e.innerHTML='';return}
  var rows=db.held.map(function(h){
    var t=0;h.cart.forEach(function(c){var p=prod(c.id);if(p)t+=uPrice(c,p)*c.q});
    return '<tr><td>'+new Date(h.t).toLocaleTimeString('ar-IQ-u-nu-latn',{hour:'2-digit',minute:'2-digit'})+'</td><td>'+h.cart.length+' صنف</td><td>'+fmt(t)+'</td><td><button class="btn sm" onclick="unhold('+h.id+')">استرجاع</button> <button class="btn sm red" onclick="delHeld('+h.id+')">حذف</button></td></tr>';
  }).join('');
  e.innerHTML='<div class="card" style="margin-top:15px"><h3>فواتير معلّقة ('+db.held.length+')</h3><div class="tw"><table><tr><th>الوقت</th><th>الأصناف</th><th>الإجمالي</th><th></th></tr>'+rows+'</table></div></div>';
}
function ret(){
  var x=rId&&db.sales.find(function(s){return s.id===rId}),det='';
  if(x){
    if(!x.lines)det='<div class="card" style="margin-bottom:15px"><h3>فاتورة #'+(x.no||x.id)+'</h3><div class="empty">هذه الفاتورة قديمة ولا تحتوي تفاصيل الأصناف، فلا يمكن إرجاعها.</div></div>';
    else{
      var rows=x.lines.map(function(l,i){
        var left=l.q-(l.r||0);
        return '<tr><td>'+esc(l.name)+'</td><td>'+esc(l.un||'')+'</td><td>'+l.q+'</td><td>'+(l.r||0)+'</td><td>'+fmt(l.price)+'</td><td><input class="qn" id="rq'+i+'" type="number" min="0" max="'+left+'" value="0"'+(left?'':' disabled')+'></td></tr>';
      }).join('');
      det='<div class="card" style="margin-bottom:15px"><h3>إرجاع من فاتورة #'+(x.no||x.id)+' · '+fmt(x.total)+'</h3><div class="tw"><table><tr><th>الدواء</th><th>الوحدة</th><th>المباع</th><th>المرتجع سابقاً</th><th>السعر</th><th>كمية الإرجاع</th></tr>'+rows+'</table></div><button class="btn" style="margin-top:14px" onclick="doReturn()">تأكيد الإرجاع</button></div>';
    }
  }
  var list=db.sales.slice(-10).reverse().map(function(v){
    var d=new Date(v.t);
    return '<tr><td>#'+(v.no||v.id)+'</td><td>'+d.toLocaleDateString('ar-IQ-u-nu-latn')+' '+d.toLocaleTimeString('ar-IQ-u-nu-latn',{hour:'2-digit',minute:'2-digit'})+'</td><td>'+v.n+' صنف</td><td>'+fmt(v.total)+'</td><td><button class="btn sm" onclick="rOpen('+v.id+')">اختيار</button> <button class="btn sm gray" onclick="printSale('+v.id+')" title="طباعة">'+ic('print',16)+'</button></td></tr>';
  }).join('');
  $('#c').innerHTML='<div class="card" style="margin-bottom:15px"><h3>البحث عن فاتورة</h3><div style="display:flex;gap:8px;max-width:420px"><input id="rsn" type="number" min="1" placeholder="رقم الفاتورة" onkeydown="if(event.key===\'Enter\')rFind()"><button class="btn" onclick="rFind()">فتح</button></div></div>'+det+
   '<div class="card"><h3>آخر الفواتير</h3>'+(list?'<div class="tw"><table><tr><th>الفاتورة</th><th>الوقت</th><th>الأصناف</th><th>الإجمالي</th><th></th></tr>'+list+'</table></div>':'<div class="empty">لا توجد فواتير بعد.</div>')+'</div>';
}
function rOpen(id){
  if(!db.sales.some(function(v){return v.id===id}))return toast('لا توجد فاتورة بهذا الرقم');
  api('/rest/v1/sales?id=eq.'+id+'&select=data').then(function(rows){
    if(rows&&rows[0]){
      var i=db.sales.findIndex(function(v){return v.id===id}),d=rows[0].data;
      if(JSON.stringify(db.sales[i])===snap.sales[id]){db.sales[i]=d;snap.sales[id]=JSON.stringify(d)}
    }
    rId=id;ret();
  }).catch(function(){rId=id;ret()});
}
function rFind(){
  var n=Number($('#rsn').value),x=db.sales.find(function(v){return (v.no||v.id)===n});
  if(!x)return toast('لا توجد فاتورة بهذا الرقم');
  rOpen(x.id);
}
function doReturn(){
  var x=db.sales.find(function(v){return v.id===rId});
  if(!x||!x.lines)return;
  var qs2=[],any=false;
  for(var i=0;i<x.lines.length;i++){
    var l=x.lines[i],e=$('#rq'+i),v=Math.floor(Number(e&&e.value)||0);
    if(v<0||v>l.q-(l.r||0))return toast('كمية الإرجاع غير صحيحة: '+l.name);
    if(v>0)any=true;
    qs2.push(v);
  }
  if(!any)return toast('أدخل كمية الإرجاع');
  var ratio=(x.total+(x.discount||0))>0?x.total/(x.total+(x.discount||0)):1,refund=0,rp=0;
  x.lines.forEach(function(l,i){
    var v=qs2[i];if(!v)return;
    var minor=v*l.m,p=prod(l.id),left=minor;
    if(p){
      (l.ded||[]).slice().reverse().forEach(function(d,k){
        var t=Math.min(left,d.q-(d.rs||0));
        if(t<=0)return;
        p.batches=p.batches||[];
        var b=p.batches.find(function(y){return y.id===d.b});
        if(b)b.qtyMinor+=t;
        else p.batches.push({id:Date.now()+k,batchNo:d.bn,expiry:d.ex,qtyMinor:t});
        d.rs=(d.rs||0)+t;left-=t;
      });
      if(!p.unlimited)p.qty+=minor;
    }
    var g=v*l.price*ratio;
    refund+=g;rp+=g-l.cost*minor;
    l.r=(l.r||0)+v;
  });
  db.returns.push({id:Date.now(),no:nextNo(db.returns),t:Date.now(),saleId:x.id,total:refund,profit:rp});
  save();ret();toast('تم الإرجاع · المبلغ المسترد '+fmt(refund),4000);
}
var disc=0,paid=0;
function prod(id){return db.products.find(function(x){return x.id===id})}
function mult(c,p){return c.u==='M'?(p.unitsPerMajor||1):1}
function uPrice(c,p){return c.u==='M'?(p.saleMajor||p.price*(p.unitsPerMajor||1)):(p.saleMinor||p.price)}
function found(v){
  v=v.toLowerCase();
  return db.products.filter(function(p){return p.name.toLowerCase().indexOf(v)>-1||(p.barcode||'').indexOf(v)>-1}).slice(0,8);
}
function addByCode(v){
  var p=db.products.find(function(x){return x.barcode&&x.barcode===v});
  if(p){add(p.id);return true}
  return false;
}
function scan(e){
  if(e.key!=='Enter')return;
  var v=e.target.value.trim();
  if(!v)return;
  if(addByCode(v))return;
  var l=found(v);
  if(l.length)add(l[0].id);else toast('لا يوجد منتج مطابق');
}
function pos(){
  qs='';
  $('#c').innerHTML='<div class="card" style="margin-bottom:15px;position:relative"><div style="display:flex;gap:8px"><input id="s" class="big" type="search" placeholder="امسح الباركود أو اكتب اسم الدواء..." autocomplete="off" oninput="qs=this.value;res()" onkeydown="scan(event)"><button class="btn gray" onclick="camPos()" title="مسح بالكاميرا">'+ic('camera',20)+'</button></div><div id="rs" class="rs"></div></div>'+
   '<div class="card" style="padding:6px 8px"><div class="tw" id="ct"></div><div class="pay-foot"><div class="pay" id="sm"></div></div></div><div id="hd"></div>';
  cartR();heldR();$('#s').focus();
}
function res(){
  var l=qs.trim()?found(qs.trim()):[];
  $('#rs').innerHTML=l.map(function(p){
    return '<button class="ri" onclick="add('+p.id+')"><span><b>'+esc(p.name)+'</b><small>'+esc(p.form||'')+' · <span class="'+(avail(p)<=db.set.low?'low':'')+'">متوفر '+(p.unlimited?'∞':avail(p))+' '+esc(p.minorUnit||'')+'</span></small></span><em>'+fmt(p.saleMinor||p.price)+'</em></button>';
  }).join('');
}
function add(id){
  var p=prod(id),c=cart.find(function(x){return x.id===id});
  if(c){
    if((c.q+1)*mult(c,p)>avail(p))return toast('لا يوجد مخزون كافٍ من الوجبات الصالحة');
    c.q++;
  }else{
    if(avail(p)<1)return toast(p.qty>0?'كل وجبات هذا الدواء منتهية الصلاحية':'المنتج غير متوفر',3500);
    cart.push({id:id,u:'m',q:1,note:p.usage||''});
  }
  qs='';var i=$('#s');if(i){i.value='';i.focus()}
  res();cartR();
}
function setQ(id,v){
  var c=cart.find(function(x){return x.id===id}),p=prod(id);
  v=Math.floor(Number(v));
  if(!(v>0))cart=cart.filter(function(x){return x!==c});
  else if(v*mult(c,p)>avail(p))toast('لا يوجد مخزون كافٍ من الوجبات الصالحة');
  else c.q=v;
  cartR();
}
function setU(id,u){
  var c=cart.find(function(x){return x.id===id}),p=prod(id);
  c.u=u;
  if(avail(p)<mult(c,p)){c.u='m';toast('المخزون لا يكفي لوحدة كبرى كاملة')}
  else if(c.q*mult(c,p)>avail(p))c.q=Math.floor(avail(p)/mult(c,p));
  cartR();
}
function setNote(id,v){var c=cart.find(function(x){return x.id===id});if(c)c.note=v}
function rm(id){cart=cart.filter(function(x){return x.id!==id});cartR()}
function sums(){
  var t=0;
  cart.forEach(function(c){t+=uPrice(c,prod(c.id))*c.q});
  var d=Math.min(disc,t);
  return [t,d,t-d];
}
function sumVals(){
  var r=sums();
  $('#st').textContent=fmt(r[0]);
  $('#nt').textContent=fmt(r[2]);
  $('#ch').textContent=paid>0?fmt(Math.max(paid-r[2],0)):'-';
}
function cartR(){
  var n=0;
  var rows=cart.map(function(c){
    n++;
    var p=prod(c.id),pr=uPrice(c,p);
    var u=p.majorUnit?'<select onchange="setU('+c.id+',this.value)"><option value="m"'+(c.u==='m'?' selected':'')+'>'+esc(p.minorUnit)+'</option><option value="M"'+(c.u==='M'?' selected':'')+'>'+esc(p.majorUnit)+'</option></select>':esc(p.minorUnit||'قطعة');
    return '<tr><td class="ix">'+n+'</td><td>'+esc(p.name)+warn(p)+'<input class="nt" placeholder="تعليمات الاستخدام (تظهر على الوصل)" value="'+esc(c.note||'')+'" oninput="setNote('+c.id+',this.value)"></td><td>'+u+'</td><td><input class="qn" type="number" min="1" value="'+c.q+'" onchange="setQ('+c.id+',this.value)"></td><td>'+fmt(pr)+'</td><td><b>'+fmt(pr*c.q)+'</b></td><td><button class="btn sm red" title="حذف" onclick="rm('+c.id+')">'+ic('x',14)+'</button></td></tr>';
  }).join('');
  var blank='',nb=Math.max(2,9-cart.length);
  for(var i=0;i<nb;i++)blank+='<tr class="blank"><td class="ix">'+(cart.length+i+1)+'</td><td></td><td></td><td></td><td></td><td></td><td></td></tr>';
  $('#ct').innerHTML='<table class="invt"><tr><th>#</th><th>الدواء</th><th>الوحدة</th><th>الكمية</th><th>السعر</th><th>المجموع</th><th></th></tr>'+rows+blank+'</table>';
  $('#sm').innerHTML='<div class="pay-grid">'+
   '<div class="pf"><label>الخصم</label><input type="number" min="0" value="'+(disc||'')+'" oninput="disc=Number(this.value)||0;sumVals()"></div>'+
   '<div class="pf"><label>المبلغ المدفوع</label><input type="number" min="0" value="'+(paid||'')+'" oninput="paid=Number(this.value)||0;sumVals()"></div>'+
   '<div class="pk"><span>المجموع الفرعي</span><b id="st"></b></div>'+
   '<div class="pk"><span>الباقي للزبون</span><b id="ch"></b></div></div>'+
   '<div class="pay-act"><div class="ptot"><span>الإجمالي</span><b id="nt"></b></div>'+
   '<button class="btn" onclick="pay()">'+ic('cashier',18)+' إتمام البيع</button>'+
   '<button class="btn gray" title="تعليق الفاتورة" onclick="hold()">'+ic('pause',18)+'<span class="hl"> تعليق</span></button>'+
   '<label class="sw mini" title="طباعة وصل لهذه الفاتورة فقط"><input type="checkbox" '+(autoPrint?'checked':'')+' onchange="autoPrint=this.checked"><span class="knob"></span><em>طباعة وصل</em></label></div>';
  sumVals();
}
function pay(){
  if(!cart.length)return toast('السلة فارغة');
  var r=sums(),net=r[2],cost=0,lines=[];
  if(paid>0&&paid<net)return toast('المبلغ المدفوع أقل من الإجمالي');
  for(var i=0;i<cart.length;i++){
    var c0=cart[i],p0=prod(c0.id);
    if(c0.q*mult(c0,p0)>avail(p0))return toast('لا يوجد مخزون كافٍ: '+p0.name);
  }
  cart.forEach(function(c){
    var p=prod(c.id),m=mult(c,p),need=c.q*m,left=need,ded=[];
    cost+=p.cost*need;
    (p.unlimited?[]:(p.batches||[])).filter(function(b){return b.expiry>=todayStr()}).sort(function(a,b){return a.expiry>b.expiry?1:-1}).forEach(function(b){
      var t=Math.min(left,b.qtyMinor);
      if(t>0){b.qtyMinor-=t;left-=t;ded.push({b:b.id,q:t,bn:b.batchNo,ex:b.expiry})}
    });
    if(!p.unlimited)p.qty-=need;
    lines.push({id:p.id,name:p.name,u:c.u,un:c.u==='M'?p.majorUnit:p.minorUnit,q:c.q,price:uPrice(c,p),m:m,cost:p.cost,ded:ded,r:0,note:(c.note||'').trim()});
  });
  var sale={id:Date.now(),no:nextNo(db.sales),t:Date.now(),total:net,discount:r[1],paid:paid,profit:net-cost,n:cart.length,by:cu?cu.name:'',lines:lines};
  db.sales.push(sale);save();
  var doPrint=autoPrint;autoPrint=false;
  cart=[];disc=0;paid=0;cartR();toast('تم البيع بنجاح · '+fmt(net));
  if(doPrint)printSale(sale);
}
curDay=todayStr();setDate();
document.querySelectorAll('[data-i]').forEach(function(e){e.innerHTML=ic(e.dataset.i,+e.dataset.s||18)});
function curTheme(){
  var t=document.documentElement.getAttribute('data-theme');
  return t||(window.matchMedia&&matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');
}
function applyTheme(t){
  document.documentElement.setAttribute('data-theme',t);
  $('#tg').innerHTML=ic(t==='dark'?'sun':'moon',20);
}
function toggleTheme(){
  var t=curTheme()==='dark'?'light':'dark';
  try{localStorage.setItem('ph_theme',t)}catch(e){}
  applyTheme(t);
}
$('#tg').innerHTML=ic(curTheme()==='dark'?'sun':'moon',20);
boot();
</script>
</body>
</html>
```
