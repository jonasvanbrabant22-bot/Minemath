# <!doctype html>
<html lang="nl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Tafelblokken">
<style>:root{padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px);background:#171b22}body{margin:0}</style>
<title>Tafelblokken</title>
<meta name="claude:search" content="Tafelblokken is een Nederlandstalig rekenspel voor maal- en deeltafels tot 10. Een kind maakt een blokkenmannetje, verdient punten met oefeningen en koopt kleren, harnas en huisdieren. Ouders kiezen de tafels en zien welke sommen moeilijk gaan.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Pixelify+Sans:wght@600;700&family=Nunito:wght@600;800;900&display=swap">
<style>
/* Layout: één kolom als spelscherm; mannetje in een blokkenwereld, grote duimknoppen. Bewust één (licht) spelthema. */
:root{--sky:#bfe6fb;--paper:#fffdf6;--ink:#23301f;--soft:#5d6b58;--grass:#3f8f36;--grass-d:#2b6526;--dirt:#8a5a36;--stone:#dfe2da;--gold:#ffc83d;--red:#b83a2e;
--display:'Pixelify Sans','Courier New',monospace;--body:'Nunito',system-ui,sans-serif}
*{box-sizing:border-box}
body{background:var(--sky);color:var(--ink);font:600 16px/1.45 var(--body);min-height:100%;-webkit-user-select:none;user-select:none;touch-action:manipulation}
#app{max-width:760px;margin:0 auto;padding-block:14px 28px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));display:flex;flex-direction:column;gap:14px}
h1,h2,h3{font-family:var(--display);margin:0;line-height:1.1;text-wrap:balance}
h1{font-size:2rem}h2{font-size:1.5rem}h3{font-size:1.15rem}p{margin:0}
.bar{display:flex;align-items:center;justify-content:space-between;gap:10px}
.coins{display:inline-flex;align-items:center;gap:8px;background:var(--paper);border:3px solid var(--ink);padding:4px 12px;font:700 1.25rem var(--display);font-variant-numeric:tabular-nums;white-space:nowrap}
.gem{width:14px;height:14px;background:var(--gold);border:3px solid var(--ink);transform:rotate(45deg);display:inline-block}
button{font:800 1rem var(--body);color:var(--ink);background:var(--stone);border:3px solid var(--ink);box-shadow:inset 0 -5px 0 rgba(0,0,0,.18),inset 0 3px 0 rgba(255,255,255,.6);padding:10px 14px 13px;cursor:pointer;min-height:48px}
button:active{transform:translateY(2px)}
button:focus-visible{outline:4px solid #1456c9;outline-offset:2px}
button:disabled{opacity:.45;cursor:default}
button.go{background:var(--grass);color:#fff;font:700 1.6rem var(--display);padding:16px 20px 20px}
button.on{background:var(--gold)}
button.danger{background:var(--red);color:#fff}
.panel{background:var(--paper);border:3px solid var(--ink);padding:14px;display:flex;flex-direction:column;gap:12px;min-width:0}
.stage{border:3px solid var(--ink);position:relative;overflow:hidden}
.stage svg{display:block;width:100%;height:auto;max-height:46vh}
.row{display:flex;flex-wrap:wrap;gap:8px}
.grow{flex:1 1 140px}
.muted{color:var(--soft)}
.track{height:18px;border:3px solid var(--ink);background:var(--stone)}
.track i{display:block;height:100%;background:var(--grass)}
/* oefenen */
.sum{white-space:nowrap;min-width:0;font:900 clamp(2rem,10vw,4.2rem)/1.2 var(--body);text-align:center;font-variant-numeric:tabular-nums}
.ans{display:inline-block;min-width:2.2ch;border-bottom:6px solid var(--ink);text-align:center}
.feedback{text-align:center;min-height:3em;font-weight:800;font-size:1.1rem}
.good{color:var(--grass-d)}.bad{color:var(--red)}
.pad{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;max-width:420px;width:100%;margin:0 auto}
.pad button{font:900 1.7rem var(--body);min-height:62px}
.mini{width:52px;flex:none}.mini svg{display:block;width:100%}
/* winkel */
.tabs{display:flex;flex-wrap:wrap;gap:6px}
.tabs button{flex:1 1 90px}
.items{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:8px}
.item{display:flex;flex-direction:column;align-items:center;gap:4px;padding:8px 6px 11px;background:var(--paper);min-width:0}
.item svg{width:84px;height:84px}
.item small{font-weight:900;font-variant-numeric:tabular-nums}
.try{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--sky);display:flex;flex-direction:column;gap:6px;padding-block:6px}
.try .stage svg{height:26vh}
.try button.go{font-size:1.2rem;padding:10px 12px 14px}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--sky);z-index:10}
/* creator */
.sw{width:48px;height:48px;padding:0}
.sw.on{outline:4px solid var(--ink);outline-offset:2px;background-clip:padding-box}
input[type=text]{font:800 1.1rem var(--body);padding:10px;border:3px solid var(--ink);width:100%;background:#fff;color:var(--ink);-webkit-user-select:text;user-select:text}
.tables{display:grid;grid-template-columns:repeat(5,1fr);gap:8px}
.grid10{display:grid;grid-template-columns:repeat(11,minmax(0,1fr));gap:2px;font:800 .75rem var(--body);text-align:center;max-width:420px}
.grid10 span{aspect-ratio:1;display:flex;align-items:center;justify-content:center;background:var(--stone)}
.grid10 span.h{background:none}
.grid10 .g{background:#8fd07f}.grid10 .m{background:var(--gold)}.grid10 .b{background:#f08a7e}
.legend{display:flex;flex-wrap:wrap;gap:12px;font-size:.85rem}
.legend b{display:inline-block;width:12px;height:12px;margin-right:4px;border:2px solid var(--ink)}
table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}
td,th{text-align:left;padding:4px 6px;border-bottom:2px solid var(--stone)}
@media (prefers-reduced-motion:no-preference){.hop{animation:hop .45s steps(4)}@keyframes hop{40%{transform:translateY(-14px)}}}

/* stoer spelthema: donkere steen met goud */
:root{color-scheme:dark;--sky:#171b22;--paper:#262d38;--ink:#f3f1e7;--soft:#a9b4c2;--grass:#4caf35;--grass-d:#8ee072;--stone:#3b4554;--gold:#ffc83d;--red:#d9443a;--line:#07090c}
body{background:#171b22 repeating-conic-gradient(#1b2029 0 25%,#171b22 0 50%) 0 0/48px 48px}
h1{font-size:2.2rem;color:var(--gold);text-shadow:0 2px 0 #c2741a,0 4px 0 #7a4310,0 7px 0 var(--line);letter-spacing:.02em}
button{border-color:var(--line);box-shadow:inset 0 -6px 0 rgba(0,0,0,.35),inset 0 3px 0 rgba(255,255,255,.18),inset 3px 0 0 rgba(255,255,255,.08)}
button:focus-visible{outline-color:#6fd3ff}
button.go{background:var(--grass);text-shadow:0 3px 0 rgba(0,0,0,.45);text-transform:uppercase;letter-spacing:.04em}
button.on{background:var(--gold);color:#2a1c00}
button.go:disabled{background:var(--stone);opacity:.75}
.panel,.coins,.item{border-color:var(--line);box-shadow:inset 0 3px 0 rgba(255,255,255,.1),inset 0 -4px 0 rgba(0,0,0,.25)}
.coins{color:var(--gold)}
.gem{border-color:#7a4d00}
.stage{border:4px solid var(--line);outline:3px solid #596578}
.track{border-color:var(--line);background:#10141a}
.track i{background:repeating-linear-gradient(90deg,#7ee055 0 14px,#4caf35 14px 17px)}
.ans{border-color:var(--gold);color:var(--gold)}
input[type=text]{background:#10141a;border-color:var(--line)}
.sw.on{outline-color:var(--gold)}
.item{background:var(--paper)}
.item svg{background:#1a2029;border:2px solid var(--line)}
.item.fine{outline:3px solid #5fbf4a;outline-offset:-6px}
.item.rare{outline:3px solid #4aa3ff;outline-offset:-6px}
.item.epic{outline:3px solid #c36bff;outline-offset:-6px}
.item.on{background:#5a4710;color:var(--ink)}
.grid10 .g,.grid10 .m,.grid10 .b{color:#14200f}
.ol rect{fill:#10151a;stroke:#10151a;stroke-width:.9}
.spark{opacity:.9}
@media (prefers-reduced-motion:no-preference){.spark{animation:tw 1.8s steps(3) infinite}@keyframes tw{50%{opacity:0}}}
button.gold{background:var(--gold);color:#2a1c00;text-shadow:none}
button.boss{background:#7a2740}
.item>svg{width:84px;height:84px}
.item.locked svg{filter:brightness(.35) grayscale(1)}
.arena{display:grid;grid-template-columns:1fr 1fr;border:4px solid var(--line);outline:3px solid #596578;background:linear-gradient(#3a1f4d,#8a3b3b 75%,#3d2a22 75%)}
.arena .fighter svg{display:block;width:100%;height:20vh;min-height:110px}
.hearts{color:#ff5468;font-size:1.6rem;letter-spacing:.1em}.hearts s{color:#4a525f;text-decoration:none}
.hp i{background:#e8433a}
.chest svg{margin:0 auto;max-height:34vh}
.panel>svg{width:110px;height:110px;margin:0 auto}
.site{display:grid;grid-template-columns:repeat(10,1fr);border:4px solid var(--line);border-bottom:14px solid var(--grass);background:#72c2f4;max-width:520px;width:100%;margin:0 auto}
.site .cell{aspect-ratio:1;min-height:0;min-width:0;padding:0;border:1px dashed rgba(0,0,0,.15);box-shadow:none;background:none}
.site .cell svg{display:block;width:100%;height:100%}
@media (prefers-reduced-motion:no-preference){.shake{animation:sh .4s steps(5)}@keyframes sh{25%{transform:translateX(-10px);filter:brightness(2)}75%{transform:translateX(10px)}}}
.castle>svg{width:200px;height:210px}
body{background:var(--earth,none) #2a1f18}
button{background-image:var(--speck,none)}
.panel{background-image:var(--speck,none)}
button.sw{background-image:none}
button.atel{background-color:#1f6f6b}
.site{display:flex;flex-direction:column;overflow:auto;height:52vh;max-width:none;width:100%;border:4px solid var(--line);border-bottom:10px solid #4caf35;background:#78bdf2;-webkit-overflow-scrolling:touch}
.site canvas{display:block;flex:none;image-rendering:pixelated;margin:auto auto 0}
.mats{display:grid;grid-template-columns:repeat(auto-fill,minmax(74px,1fr));gap:6px}
.mats button{padding:6px 2px 9px;font-size:.75rem;min-width:0}
.mats img{width:28px;height:28px;image-rendering:pixelated}
.board{position:relative;width:100%;margin:0 auto;border:4px solid var(--line);background:#cfe8fb}
.board svg,.board canvas{position:absolute;inset:0;width:100%;height:100%}
.board svg{opacity:.3}
.board canvas{touch-action:none}
.colors{display:grid;grid-template-columns:repeat(auto-fill,minmax(40px,1fr));gap:7px}
.colors .sw{width:100%;height:40px;min-height:0}
.stage.small svg{height:22vh}
div.item button{width:100%;min-height:40px;padding:4px 6px 8px}
</style>
</head>
<body>
<div id="app"></div>
<script>
(()=>{
'use strict';
const KEY='tafelblokken-v1';
const INK='#23301f';

/* ---------- winkel ---------- */
const MAT={leer:['Leren','#a0673c','#7a4b29'],ijzer:['IJzeren','#cfd5da','#9aa3ab'],goud:['Gouden','#ffd34d','#d99a16'],diamant:['Diamanten','#5fe0d8','#27a9ac'],netherite:['Netherite','#4b3f47','#241d22']};
const ITEMS=[];
const add=(id,cat,slot,name,price,a,b,kind)=>ITEMS.push({id,cat,slot,name,price,a,b,kind});
[['leer',[20,30,25,20]],['ijzer',[60,90,75,55]],['goud',[120,170,140,110]],['diamant',[220,320,260,200]],['netherite',[400,550,480,360]]].forEach(([m,p])=>{
  const [n,a,b]=MAT[m];
  add('helm-'+m,'armour','head',n+' helm',p[0],a,b,'helm');
  add('borst-'+m,'armour','chest',n+' borstplaat',p[1],a,b,'chest');
  add('been-'+m,'armour','legs',n+' beenplaten',p[2],a,b,'legs');
  add('laars-'+m,'armour','boots',n+' laarzen',p[3],a,b,'boots');
});
add('trui-rood','kleren','top','Rode trui',10,'#d4473a','#a53026','shirt');
add('trui-paars','kleren','top','Paarse trui',10,'#8454c4','#5f3896','shirt');
add('trui-streep','kleren','top','Streeptrui',25,'#f4f1e8','#2f6fc9','stripes');
add('broek-zwart','kleren','bottom','Zwarte broek',10,'#3a3d44','#26282d','pants');
add('broek-camo','kleren','bottom','Camobroek',25,'#6f8f45','#46602a','camo');
add('pet','kleren','head','Rode pet',15,'#d4473a','#a53026','cap');
add('muts','kleren','head','Wintermuts',20,'#2f9d8f','#f4f1e8','beanie');
add('kroon','kleren','head','Koningskroon',150,'#ffd34d','#d4473a','crown');
add('cape-rood','kleren','back','Rode cape',40,'#c93a2e','#972a21','cape');
add('cape-nacht','kleren','back','Sterrencape',90,'#2b2f6b','#ffd34d','starcape');
const TIER={hout:['Houten','#b98550','#8a5a36'],ijzer:MAT.ijzer,goud:MAT.goud,diamant:MAT.diamant,netherite:MAT.netherite};
[['hout',15,20],['ijzer',50,60],['goud',100,120],['diamant',200,230],['netherite',400,450]].forEach(([m,z,h])=>{
  const [n,a,b]=TIER[m];
  add('zwaard-'+m,'spullen','hand',n+' zwaard',z,a,b,'sword');
  add('houweel-'+m,'spullen','hand',n+' houweel',h,a,b,'pick');
});
add('fakkel','spullen','hand','Fakkel',15,'#ffb02e','#8a5a36','torch');
add('schild-netherite','spullen','off','Netherite schild',300,'#4b3f47','#ff8a3d','shield');
add('schild','spullen','off','Schild',45,'#2f6fc9','#cfd5da','shield');
add('kuiken','dieren','pet','Kuiken',30,'#ffe15a','#f08a24','chick');
add('hond','dieren','pet','Hond',60,'#d9a45f','#8a5a36','dog');
add('kat','dieren','pet','Kat',60,'#8d9096','#5c5f66','cat');
add('draakje','dieren','pet','Draakje',250,'#63b84a','#e0533d','dragon');
add('bg-nacht','werelden','world','Nacht',null,'#1d2550','#35603a','night');
add('bg-sneeuw','werelden','world','Sneeuwland',null,'#cfe6f5','#f7fbff','snow');
add('bg-grot','werelden','world','Kristalgrot',null,'#3b3542','#6b6675','cave');
add('bg-lava','werelden','world','Lavaland',null,'#4a2320','#f2711c','lava');
[['bg-nacht',1],['bg-sneeuw',2],['bg-grot',4],['bg-lava',6]].forEach(([id,n])=>Object.assign(ITEMS.find(i=>i.id===id),{need:n,how:`Versla ${n} eindbaz${n>1?'en':''}`}));

/* ---------- eindbazen (eigen ontwerpen) ---------- */
const eyes=(y,c,p)=>r(2,y,3,2.5,c)+r(7,y,3,2.5,c)+r(3.5,y+.5,1.3,1.5,p)+r(7.3,y+.5,1.3,1.5,p);
const brows=()=>r(1.5,3.2,3,1,INK)+r(3.5,4,2,1,INK)+r(7.5,3.2,3,1,INK)+r(6.5,4,2,1,INK);
const BOSS={
1:{name:'Slijmklodder',head:()=>r(1,2,10,10,'#9b5de5')+r(2,1,8,1,'#9b5de5')+r(5,-2,2,3,'#9b5de5')+r(4,-3,4,2,'#c9a2f7')+r(3.5,3,5,5,'#fff')+r(5,4.5,2.5,2.5,INK)+r(3,9.5,6,1.5,'#3d1a66')+r(4,9.5,1,.8,'#fff')+r(2,2.5,1,3,'#c9a2f7'),
  body:()=>r(5,12,14,8,'#9b5de5')+r(3,18,18,8,'#9b5de5')+r(1,25,22,4,'#7b3fc4')+r(6,14,2,4,'#c9a2f7')},
2:{name:'Zombie',head:()=>r(0,0,12,12,'#9bab6a')+r(1,-1,3,2,'#5b3a78')+r(5,-2,2,3,'#5b3a78')+r(8,-1,2,2,'#5b3a78')+r(2,4,4,4,'#ffe34d')+r(3.5,5.5,1.5,1.5,INK)+r(8,5,2,2,'#ffe34d')+r(8.8,5.6,.8,.8,INK)+r(3,9.5,7,1.5,'#3a2a20')+r(4,9.5,1,1,'#eee')+r(7,10,1,1,'#eee')+r(8,1,.6,3,'#4d3b2b')+r(7.3,2,2,.5,'#4d3b2b'),
  body:()=>r(6,12,12,10,'#7a5230')+r(10,12,4,10,'#9bab6a')+r(2,13,4,10,'#7a5230')+r(18,13,4,10,'#7a5230')+r(2,22,4,4,'#9bab6a')+r(18,22,4,4,'#9bab6a')+r(6,22,5,7,'#4b3a63')+r(13,22,5,5,'#4b3a63')+r(13,27,5,2,'#9bab6a')},
3:{name:'Skelet',head:()=>r(0,1,12,9,'#e9e4d2')+r(2,10,8,2,'#e9e4d2')+r(2,4,3,3,'#1a1a22')+r(7,4,3,3,'#1a1a22')+r(3,5,1,1,'#ff5a3c')+r(8,5,1,1,'#ff5a3c')+r(5.3,7.5,1.4,1.5,'#1a1a22')+[3,5,7].map(x=>r(x+.6,10,.5,2,'#777')).join('')+r(-.3,0,12.6,3,'#c93a2e')+r(12,1,2,4,'#c93a2e')+r(3,1,1,1,'#fff')+r(7,.5,1,1,'#fff'),
  body:()=>r(11,12,2,11,'#e9e4d2')+[13,16,19].map(y=>r(7,y,10,1.5,'#e9e4d2')).join('')+r(8,22,8,2,'#e9e4d2')+r(3,13,3,2,'#e9e4d2')+r(3,14,2,10,'#e9e4d2')+r(18,13,3,2,'#e9e4d2')+r(19,14,2,10,'#e9e4d2')+r(8,24,2,5,'#e9e4d2')+r(14,24,2,5,'#e9e4d2')},
4:{name:'Spin',head:()=>r(0,1,12,10,'#4a3a5c')+r(2,3,2.5,2.5,'#ff3b3b')+r(7.5,3,2.5,2.5,'#ff3b3b')+r(4.5,2,1,1,'#ff3b3b')+r(6.5,2,1,1,'#ff3b3b')+r(1,6,1.5,1.5,'#ff3b3b')+r(9.5,6,1.5,1.5,'#ff3b3b')+r(3,8,6,2,'#1a1024')+r(3.5,9,1,3,'#fff')+r(7.5,9,1,3,'#fff'),
  body:()=>r(6,12,12,11,'#3a2c49')+r(10,14,4,6,'#d6455d')+[13,17,21].map((y,i)=>r(1,y,5,1.6,'#4a3a5c')+r(0,y+1,1.6,5-i,'#4a3a5c')+r(18,y,5,1.6,'#4a3a5c')+r(22.4,y+1,1.6,5-i,'#4a3a5c')).join('')},
5:{name:'Knalzwam',head:()=>r(2,6,8,7,'#f3e2bd')+r(-2,2,16,5,'#f2711c')+r(0,0,12,2,'#f2711c')+r(1,2,2,2,'#ffe066')+r(8,1,2,2,'#ffe066')+r(5,4,2,1.5,'#ffe066')+r(5.5,-3,1,3,'#555')+r(5,-4.5,2,2,'#ffd34d')+r(3,8,2,2,INK)+r(7,8,2,2,INK)+r(2.5,7.2,3,.8,INK)+r(6.5,7.2,3,.8,INK)+r(4,11,4,1,INK),
  body:()=>r(7,13,10,11,'#f3e2bd')+r(9,16,6,3,'#c93a2e')+r(4,15,3,6,'#e0c995')+r(17,15,3,6,'#e0c995')+r(6,24,5,5,'#8a5a36')+r(13,24,5,5,'#8a5a36')},
6:{name:'Spook',head:()=>r(1,1,10,11,'#e4f3ff')+r(2,0,8,1,'#e4f3ff')+r(2.5,3.5,2.5,3.5,'#26324f')+r(7,3.5,2.5,3.5,'#26324f')+r(4.5,8,3,3,'#26324f')+r(3,4,.8,.8,'#8fe3ff')+r(7.5,4,.8,.8,'#8fe3ff'),
  body:()=>r(5,12,14,12,'#e4f3ff')+r(2,14,3,6,'#cfe6fb')+r(19,14,3,6,'#cfe6fb')+[5,9.7,14.4].map(x=>r(x,24,4.6,4,'#e4f3ff')).join('')+r(7,13,2,9,'#fff')},
7:{name:'Vuurdraak',head:()=>r(0,1,12,11,'#c93a2e')+r(0,-3,2,4,'#ffd9a0')+r(10,-3,2,4,'#ffd9a0')+r(5,-1,2,2,'#ffd9a0')+eyes(3,'#ffe34d',INK)+brows()+r(2,7,8,5,'#e0533d')+r(3,8,1.5,1.5,INK)+r(7.5,8,1.5,1.5,INK)+r(3,10.5,6,1,INK)+r(3.5,10.5,1,1.5,'#fff')+r(7.5,10.5,1,1.5,'#fff'),
  body:()=>r(0,12,7,10,'#8f2a22')+r(17,12,7,10,'#8f2a22')+r(0,11,3,2,'#ffd9a0')+r(21,11,3,2,'#ffd9a0')+r(6,12,12,13,'#c93a2e')+r(9,14,6,10,'#ffc36b')+r(9,17,6,.6,'#d98a3a')+r(9,20,6,.6,'#d98a3a')+r(6,24,5,5,'#a52f25')+r(13,24,5,5,'#a52f25')},
8:{name:'Yeti',head:()=>r(-1,0,14,13,'#f2f7ff')+r(1,-1.5,3,2,'#f2f7ff')+r(8,-1.5,3,2,'#f2f7ff')+r(2,3,8,8,'#7fb6d9')+r(3,4.5,2,2,INK)+r(7,4.5,2,2,INK)+r(2.5,3.5,3,1,'#2c4d68')+r(6.5,3.5,3,1,'#2c4d68')+r(3,8,6,2.5,'#22324a')+r(3.5,8,1,1.5,'#fff')+r(7.5,8,1,1.5,'#fff'),
  body:()=>r(5,12,14,13,'#f2f7ff')+r(0,13,5,13,'#e1ebf8')+r(19,13,5,13,'#e1ebf8')+r(0,25,5,3,'#7fb6d9')+r(19,25,5,3,'#7fb6d9')+r(9,15,6,7,'#d3e2f3')+r(6,25,5,4,'#cbd9ea')+r(13,25,5,4,'#cbd9ea')},
9:{name:'Trol',head:()=>r(0,1,12,11,'#6f8f7a')+r(-2.5,4,2.5,3,'#6f8f7a')+r(12,4,2.5,3,'#6f8f7a')+r(3,-1,6,2,'#3f2f22')+r(2,4,2,2,'#ffe34d')+r(8,4,2,2,'#ffe34d')+r(2.8,4.8,.8,.8,INK)+r(8.4,4.8,.8,.8,INK)+r(1.5,3,3.5,1,INK)+r(7,3,3.5,1,INK)+r(4.5,5,3,4,'#5a7864')+r(2,9.5,8,1.5,'#2d231c')+r(2.5,8,1.2,2.5,'#fff6d5')+r(8.3,8,1.2,2.5,'#fff6d5'),
  body:()=>r(5,12,13,12,'#6f8f7a')+r(5,19,13,6,'#8a5a36')+r(1,13,4,11,'#5f7d69')+r(18,13,3,9,'#5f7d69')+r(20,10,4,11,'#8a5a36')+r(21,21,2,5,'#6e4526')+r(20,12,1,1,'#ddd')+r(23,16,1,1,'#ddd')+r(6,25,5,4,'#5f7d69')+r(12,25,5,4,'#5f7d69')},
10:{name:'Schaduwridder',head:()=>r(0,1,12,11,'#2a2438')+r(-2,-2,2,5,'#ffd34d')+r(12,-2,2,5,'#ffd34d')+r(0,0,12,2,'#ffd34d')+r(1,-2,2,2,'#ffd34d')+r(5,-3,2,3,'#ffd34d')+r(9,-2,2,2,'#ffd34d')+r(1.5,4.5,9,2,'#0d0a14')+r(2.5,5,2.5,1,'#ff3b3b')+r(7,5,2.5,1,'#ff3b3b')+r(5.4,6.5,1.2,5,'#ffd34d')+r(2,9,2,.8,'#554a6e')+r(8,9,2,.8,'#554a6e'),
  body:()=>r(2,13,3,15,'#7a1f3d')+r(19,13,3,15,'#7a1f3d')+r(6,12,12,13,'#2a2438')+r(3,12,5,5,'#453a5e')+r(16,12,5,5,'#453a5e')+r(10,15,4,4,'#c36bff')+r(6,22,12,2,'#ffd34d')+r(6,25,5,4,'#1b1726')+r(13,25,5,4,'#1b1726')}
};
const bossSvg=t=>{const b=BOSS[t],art=b.body()+`<g transform="translate(6,0)">${b.head()}</g>`;
  return `<svg viewBox="-2 -6 28 37" shape-rendering="crispEdges" role="img" aria-label="${b.name}"><g class="ol">${art}</g>${art}</svg>`;};
for(let t=1;t<=10;t++){add('kop-'+t,'koppen','head',BOSS[t].name+'-kop',null,'#000','#000','mob');Object.assign(ITEMS[ITEMS.length-1],{boss:t,how:`Versla de baas van tafel ${t}`});}
for(let t=1;t<=10;t++){add('pak-'+t,'koppen','suit',BOSS[t].name+'-pak',null,'#000','#000','suit');Object.assign(ITEMS[ITEMS.length-1],{boss:t,pak:true,how:`Versla de ${BOSS[t].name} 2 keer`});}
/* schatten uit kisten */
[['piraat','head','Piratenhoed','#23252b','#e9e4d2','pirate'],['ontdek','head','Schatzoekershoed','#b58a4c','#6e4526','explorer'],['vleugels','back','Gouden vleugels','#ffd34d','#d99a16','wings'],['vlam','hand','Vlammenzwaard','#ff7a1f','#ffd34d','sword'],['kristal','hand','Kristalzwaard','#e48bff','#8454c4','sword'],['vos','pet','Vosje','#ee7b2f','#fff2df','fox']]
  .forEach(([id,slot,name,a,b,kind])=>{add('schat-'+id,'schatten',slot,name,null,a,b,kind);Object.assign(ITEMS[ITEMS.length-1],{chest:true,how:'Zit in een schatkist'});});
const byId=Object.fromEntries(ITEMS.map(i=>[i.id,i]));

/* ---------- opslag ---------- */
const all=[1,2,3,4,5,6,7,8,9,10];
const fresh=()=>({made:false,look:{name:'',skin:'#e8b48a',hair:'#c4742c',style:2,theme:1,eyes:'#2f6fc9',shirt:'#2f9d5a'},points:0,blocks:10,chests:0,opened:0,build:{},bosses:{},best:0,owned:[],worn:{},
  set:{mul:[2,5,10],div:[2,5,10],len:10,sound:true},stats:{},days:{}});
let S=fresh();
try{const d=JSON.parse(localStorage.getItem(KEY));if(d){S=Object.assign(fresh(),d);S.look=Object.assign(fresh().look,d.look);S.set=Object.assign(fresh().set,d.set);}}catch(e){}
let canSave=true;
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S));}catch(e){canSave=false;}};

/* ---------- tekenen ---------- */
const r=(x,y,w,h,f)=>`<rect x="${x}" y="${y}" width="${w}" height="${h}" fill="${f}"/>`;
const rnd=(x,y,k=0)=>{const v=Math.sin(x*127.1+y*311.7+k*74.7)*43758.5453;return v-Math.floor(v);};
function noise(x,y,w,h){let s='';for(let i=0;i<w;i++)for(let j=0;j<h;j++){const v=rnd(x+i,y+j);if(v<.2)s+=r(x+i,y+j,1,1,'rgba(0,0,0,.15)');else if(v>.84)s+=r(x+i,y+j,1,1,'rgba(255,255,255,.16)');}return s;}
const PAL=['#ffffff','#c6c6c6','#7d7d7d','#3b3b3b','#111111','#8a1f1f','#d93a2e','#ff8a3d','#ffd34d','#fff3a0','#2f6b2a','#5fbf4a','#b7f07a','#1f7f7a','#5fe0d8','#a8e6ff','#2f6fc9','#1f2b6b','#5b3a9e','#c36bff','#ff7ac0','#f0c29a','#a0673c','#5c3a22','#4b3f47','#241d22'];
const DT={hoed:{name:'Helm of hoed',slot:'head',ox:10,oy:0,w:12,h:10},trui:{name:'Trui of harnas',slot:'top',ox:7,oy:14,w:18,h:12},broek:{name:'Broek',slot:'bottom',ox:11,oy:26,w:10,h:12},wapen:{name:'Wapen',slot:'hand',ox:20,oy:6,w:12,h:20},dier:{name:'Huisdier',slot:'pet',ox:26,oy:26,w:12,h:12}};
const pixels=d=>{const t=DT[d.type];return Object.entries(d.px).map(([k,c])=>{const [x,y]=k.split(',').map(Number);return r(t.ox+x,t.oy+y,1,1,PAL[c]);}).join('');};
function world(it){
  const k=it?it.kind:'day';
  let s=r(-60,-4,152,50,it?it.a:'#8fd3f7');
  if(k==='day'){
    s=r(-60,-4,152,16,'#4aa8ec')+r(-60,12,152,10,'#72c2f4')+r(-60,22,152,24,'#a6dcfa');
    s+=r(-4,4,8,3,'#fff')+r(-2,2,4,2,'#fff')+r(30,11,9,3,'#fff')+r(32,9,4,2,'#fff')+r(31,2,5,5,'#ffe066')+r(32,3,3,3,'#fff3b0');
    [[-44,24],[-22,20],[-2,27],[24,22],[46,26],[68,21]].forEach(([x,y])=>{for(let i=0;i*2<38-y;i++)s+=r(x+8-i*2-2,y+i*2,4+i*4,2,i<2?'#eef7ff':'#6f8fb5');});
  }
  if(k!=='cave'&&k!=='lava')[[-34,29],[-9,31],[37,28],[58,30]].forEach(([x,y])=>{const g=k==='snow'?'#dcefff':k==='night'?'#1f4a33':'#2f7d32';s+=r(x+2,y+5,2,38-y-5,'#5c3a22')+r(x-1,y+1,8,5,g)+r(x+1,y-1,4,2,g)+r(x,y+2,2,2,'rgba(255,255,255,.18)')+r(x+4,y+4,3,2,'rgba(0,0,0,.2)');});
  if(k==='night'){[[-5,3],[0,12],[5,5],[27,2],[35,10],[31,18],[-3,22]].forEach(p=>s+=r(p[0],p[1],1,1,'#fff'));s+=r(29,4,5,5,'#f4f1d0')+r(31,4,3,3,it.a);}
  if(k==='snow')[[-5,4],[1,10],[6,2],[26,6],[34,3],[30,16],[-2,20],[37,24]].forEach(p=>s+=r(p[0],p[1],1,1,'#fff'));
  if(k==='cave')[[-6,6,'#5fe0d8'],[3,3,'#c58cf5'],[29,5,'#5fe0d8'],[34,18,'#ffd34d'],[-4,24,'#c58cf5']].forEach(p=>s+=r(p[0],p[1],2,3,p[2])+r(p[0]+2,p[1]+1,1,2,p[2]));
  if(k==='lava')[[-5,8],[2,14],[30,6],[35,20],[27,14]].forEach(p=>s+=r(p[0],p[1],1,1,'#ffb02e'));
  const top=it?it.b:'#5aae45', soil=k==='lava'?'#7a2a16':k==='cave'?'#4d4857':'#8a5a36';
  s+=r(-60,38,152,2,top)+r(-60,40,152,6,soil);
  for(let x=-60;x<92;x+=4)s+=r(x,38,.4,8,'rgba(0,0,0,.22)')+r(x+1,41,1.5,1,'rgba(0,0,0,.28)')+r(x+2.5,43,1,1,'rgba(255,255,255,.18)')+r(x+1,40,1,1+(x&4?1:0),top)+r(x+1,38,2,.6,'rgba(255,255,255,.35)');
  for(let x=-22;x<54;x++)for(let y=38;y<46;y++){const v=rnd(x,y,3);if(v<.25)s+=r(x,y,1,1,'rgba(0,0,0,.2)');else if(v>.85)s+=r(x,y,1,1,'rgba(255,255,255,.14)');}
  return s;
}
function hero(look,worn){
  const g=k=>byId[worn[k]];
  const back=g('back'),top=g('top'),bot=g('bottom'),head=g('head'),ch=g('chest'),lg=g('legs'),bt=g('boots'),hand=g('hand'),off=g('off'),pet=g('pet');
  let s='';
  const suit=g('suit');
  if(back&&back.kind==='wings'){[[1,13,9,4],[2,17,8,4],[4,21,6,4],[6,25,4,3]].forEach(([x,y,w,h])=>{s+=r(x,y,w,h,back.a)+r(32-x-w,y,w,h,back.a)+r(x,y+h-1,w,1,back.b)+r(32-x-w,y+h-1,w,1,back.b);});}
  else if(back){s+=r(8,15,16,19,back.a)+r(8,32,16,2,back.kind==='cape'?back.b:'#1c1f4a');if(back.kind==='starcape')[[9,28],[22,24],[9,19],[21,31]].forEach(p=>s+=r(p[0],p[1],1,1,back.b));}
  const nb=s.length;
  // benen en schoenen
  const pc=bot&&bot.a?bot.a:'#4a5568';
  s+=r(11,26,10,12,pc)+r(15.75,28,.5,10,INK);
  if(bot&&bot.kind==='camo')s+=r(12,27,3,2,bot.b)+r(17,31,3,2,bot.b)+r(13,33,2,2,bot.b)+r(19,27,2,2,bot.b);
  s+=r(11,36,4.75,2,'#3b2b20')+r(16.25,36,4.75,2,'#3b2b20');
  if(lg)s+=r(11,26,10,3,lg.a)+r(11,28.5,4.5,6,lg.a)+r(16.5,28.5,4.5,6,lg.a)+r(11,33,4.5,1.5,lg.b)+r(16.5,33,4.5,1.5,lg.b)+r(11,26,10,1,lg.b)+r(12,30,2.5,2,lg.b)+r(17.5,30,2.5,2,lg.b);
  if(bt)s+=r(10.5,34,5.25,4,bt.a)+r(16.25,34,5.25,4,bt.a)+r(10.5,37,5.25,1,bt.b)+r(16.25,37,5.25,1,bt.b);
  // romp en armen
  const sc=top&&top.a?top.a:look.shirt;
  s+=r(11,14,10,12,sc)+r(7,14,4,7,sc)+r(21,14,4,7,sc)+r(7,21,4,5,look.skin)+r(21,21,4,5,look.skin)+r(10.75,15,.5,11,'rgba(0,0,0,.35)')+r(20.75,15,.5,11,'rgba(0,0,0,.35)')+r(14,14,4,1,look.skin);
  if(top&&top.kind==='stripes')[16,19,22].forEach(y=>{s+=r(11,y,10,1.5,top.b);if(y<21)s+=r(7,y,4,1.5,top.b)+r(21,y,4,1.5,top.b);});
  if(look.theme===1&&!top)s+=r(11,14,10,12,'#9aa3ab')+r(7,14,4,7,'#9aa3ab')+r(21,14,4,7,'#9aa3ab')+r(12.5,15,7,13,'#c93a2e')+r(15.3,17,1.4,7,'#ffd34d')+r(13.8,18.5,4.4,1.4,'#ffd34d');
  if(look.theme===2&&!top)s+=r(11,14,10,12,'#e8ecf2')+r(7,14,4,9,'#e8ecf2')+r(21,14,4,9,'#e8ecf2')+r(12.5,16,7,5,'#3d4a66')+r(13.5,17,1.5,1.5,'#ff5a3c')+r(16,17,1.5,1.5,'#7ee055')+r(13.5,19.3,5,1,'#5fe0d8')+r(7,20,4,1.5,'#f08a24')+r(21,20,4,1.5,'#f08a24');
  if(look.theme===3&&!top)s+=r(11,14,10,12,'#262a36')+r(7,14,4,11,'#262a36')+r(21,14,4,11,'#262a36')+r(12,15,2,2,'#c93a2e')+r(13.5,17,2,2,'#c93a2e')+r(15,19,2,2,'#c93a2e')+r(16.5,21,2,2,'#c93a2e');
  if(look.theme>1&&!bot){const c=look.theme===2?'#d5dbe5':'#1d2029';s+=r(11,26,10,10,c)+r(15.75,28,.5,8,INK);}
  s+=r(11,25,10,1.5,'#3b2b20')+r(15,25,2,1.5,'#ffc83d')+r(18.5,15,2.5,10,'rgba(0,0,0,.14)');
  if(ch){const a=ch.a,b=ch.b,hi='rgba(255,255,255,.55)',lo='rgba(0,0,0,.22)';
    s+=r(10.5,15,11,10,a)+r(13,14,1.5,2,a)+r(17.5,14,1.5,2,a)+r(19,15,2.5,10,lo)+r(11,16,1,6,hi)
     +r(12,18,8,.7,b)+r(15.6,18,.8,6,b)+r(14.5,19,3,3,b)+r(15.2,19.7,1.6,1.6,hi)
     +r(10.5,23,11,2.5,b)+r(14.5,23.5,3,1.5,'#ffe9a8')
     +r(5.5,13,6,4.5,a)+r(20.5,13,6,4.5,a)+r(5.5,16.5,6,1,b)+r(20.5,16.5,6,1,b)+r(6,13.5,3,.8,hi)+r(21,13.5,3,.8,hi)+r(6,11.5,1.5,1.5,b)+r(24.5,11.5,1.5,1.5,b)
     +r(6.5,20,4.5,4,a)+r(21,20,4.5,4,a)+r(6.5,23,4.5,1,b)+r(21,23,4.5,1,b)+r(12,16,.8,.8,b)+r(19,16,.8,.8,b);
  }
  s+=noise(11,14,10,24)+noise(7,14,4,7)+noise(21,14,4,7);
  if(bot&&bot.d)s+=pixels(bot.d);
  if(top&&top.d)s+=pixels(top.d);
  // hoofd
  s+=r(11,4,10,10,look.skin);
  const h=look.hair;
  const mask=head&&head.kind==='mob';
  const covered=head||look.theme===2||look.theme===3;
  if(mask){}else if(!covered){
    if(look.style===0)s+=r(11,2.5,10,3.5,h)+r(11,6,1,3,h)+r(20,6,1,3,h)+r(13,6,3,1,h)+r(13,3,4,1,'rgba(255,255,255,.3)');
    if(look.style===1)s+=r(10,2.5,12,3.5,h)+r(10,6,2,10,h)+r(20,6,2,10,h)+r(12,3,4,1,'rgba(255,255,255,.3)');
    if(look.style===2)s+=r(11,4,10,2,h)+r(11,2,2,2,h)+r(14,.5,2,3.5,h)+r(17,1,2,3,h)+r(20,2.5,1,2,h)+r(14,1,1,2,'rgba(255,255,255,.3)');
  }else{
    if(head&&head.kind==='crown'&&look.style!==3)s+=r(11,4,10,2,h);
    if(look.style===1)s+=r(10,7,2,9,h)+r(20,7,2,9,h);
    else if(look.style!==3)s+=r(11,6,1,3,h)+r(20,6,1,3,h);
  }
  s+=r(13,8,2,2,'#fff')+r(17,8,2,2,'#fff')+r(14,8,1,2,look.eyes)+r(17,8,1,2,look.eyes)+r(14,11.5,4,1,'#7a302a')+r(18,10.7,1,1,'#7a302a')+r(12.5,7,2,.7,INK)+r(14.3,7.4,1.2,.7,INK)+r(17.5,7,2,.7,INK)+r(16.5,7.4,1.2,.7,INK)+r(19,4,2,10,'rgba(0,0,0,.14)');
  if(head){const a=head.a,b=head.b;
    if(head.kind==='helm')s+=r(10,2,12,5,a)+r(10,7,2.5,6,a)+r(19.5,7,2.5,6,a)+r(10,6,12,1.2,b)+r(15.3,6,1.4,4,b)+r(14,0,4,2.5,b)+r(15,-1,2,1.5,b)+r(8.5,3,1.5,3,b)+r(22,3,1.5,3,b)+r(7.5,1.5,1.5,2.5,a)+r(23,1.5,1.5,2.5,a)+r(11,3,4,.8,'rgba(255,255,255,.6)')+r(19,2,3,4,'rgba(0,0,0,.15)')+r(10.8,11,.8,.8,b)+r(20.4,11,.8,.8,b);
    if(head.kind==='cap')s+=r(11,2,10,4,a)+r(18,5,6,1.5,b)+r(15,1,2,1,b);
    if(head.kind==='beanie')s+=r(11,2,10,4,a)+r(10.5,5,11,2,b)+r(14.5,0,3,2,b);
    if(head.kind==='crown')s+=r(11,2,10,3,a)+r(11,0,2,2,a)+r(15,0,2,2,a)+r(19,0,2,2,a)+r(13,3,1,1,b)+r(18,3,1,1,b);
  }
  if(!head&&look.theme===2)s+=r(10,.3,12,1.7,'#e8ecf2')+r(9,1.5,2,11,'#e8ecf2')+r(21,1.5,2,11,'#e8ecf2')+r(10,13,12,1.3,'#f08a24')+r(11.3,2.5,.8,4,'rgba(255,255,255,.7)');
  if(!head&&look.theme===3)s+=r(10.5,2,11,4.5,'#262a36')+r(10.5,6,1.5,8,'#262a36')+r(20,6,1.5,8,'#262a36')+r(11,11,10,3,'#262a36')+r(10.5,5,11,1.5,'#c93a2e')+r(21.5,5,3,1,'#c93a2e')+r(21.5,7,2,1,'#c93a2e');
  if(mask)s+=`<g transform="translate(10,2)">${BOSS[head.boss].head()}</g>`;
  if(head&&head.kind==='pirate')s+=r(9,4,14,3,head.a)+r(11,1.5,10,3,head.a)+r(14.8,2.5,2.4,2,head.b)+r(9,6.5,14,.6,'#ffc83d');
  if(head&&head.kind==='explorer')s+=r(8,5.5,16,1.6,head.a)+r(11,1.8,10,4,head.a)+r(11,4.4,10,1.2,head.b)+r(15,4.2,2,1.6,'#5fe0d8');
  if(head&&!mask&&!head.d||(!head&&look.style!==3&&look.theme<2))s+=noise(11,4,10,2);
  if(head&&head.d)s+=pixels(head.d);
  if(suit)s=s.slice(0,nb)+`<g transform="translate(4,${(14-12*24/17).toFixed(2)}) scale(1,${(24/17).toFixed(3)})">${BOSS[suit.boss].body()}</g><g transform="translate(10,2)">${BOSS[suit.boss].head()}</g>`;
  if(off)s+=r(3,17,8,10,off.b)+r(4,18,6,8,off.a)+r(5,27,4,1,off.b)+r(6,20,2,4,off.b)+r(5,21,4,2,off.b);
  if(hand){const a=hand.a,b=hand.b,w='#6e4526';
    if(hand.kind==='sword'){for(let i=0;i<7;i++)s+=r(25+i*.9,19-i*1.9,2.2,2.4,i%2?a:b);s+=r(31,6,1.6,2,a)+r(23,20,6,1.8,b)+r(23,21,2,4,w);}
    if(hand.kind==='pick')s+=r(24,12,2,15,w)+r(19.5,10,11,2.5,a)+r(19.5,12.5,2,2,b)+r(28.5,12.5,2,2,b);
    if(hand.d)s+=pixels(hand.d);
    if(hand.kind==='torch')s+=r(24,16,2,10,b)+r(23,12,4,4,a)+r(24,13,2,2,'#fff3a0')+r(24,10,2,2,a);
    s+=r(22,22,4,3,look.skin);
  }
  if(pet){const a=pet.a,b=pet.b,k=pet.kind,e=INK;
    s+='<g transform="translate(-1,0)">';
    if(k==='fox')s+=r(27,32,7,4,a)+r(27,36,1.5,2,INK)+r(32.5,36,1.5,2,INK)+r(31,28,6,5,a)+r(31,26,2,2,a)+r(35,26,2,2,a)+r(34,31,3,2,b)+r(33,30,1,1,INK)+r(35.5,30,1,1,INK)+r(23.5,29,3.5,4,a)+r(23.5,27,2,2,b);
    if(k==='chick')s+=r(28,33,5,4,a)+r(30,30,4,4,a)+r(34,32,2,1,b)+r(32,31,1,1,e)+r(29,37,1,1,b)+r(31,37,1,1,b);
    if(k==='dog'||k==='cat'){s+=r(27,32,7,4,a)+r(27,36,1.5,2,b)+r(32.5,36,1.5,2,b)+r(31,28,6,5,a)+r(33,30,1,1,e)+r(35.5,30,1,1,e)+r(34,31.5,2,1,e)+r(25,k==='cat'?27:30,2,k==='cat'?7:3,b);
      s+=k==='cat'?r(31,26,2,2,b)+r(35,26,2,2,b):r(30,28,2,4,b)+r(36,28,2,4,b);}
    if(k==='dragon')s+=r(27,31,7,5,a)+r(31,27,6,5,a)+r(35,29,1,1,e)+r(32,25,1,2,b)+r(35,25,1,2,b)+r(26,27,4,5,b)+r(24,34,3,2,a)+r(28,36,2,2,a)+r(32,36,2,2,a)+r(29,34,4,2,'#ffe38a');
    s+='</g>';
  }
  if(pet&&pet.d)s+=pixels(pet.d);
  return s;
}
const sparks=worn=>Object.values(worn).some(id=>/diamant|goud|kroon|netherite/.test(id))?[[3,9],[29,14],[6,32],[27,3],[2,21]].map(([x,y],i)=>`<g class="spark" style="animation-delay:${i*.37}s">${r(x+.6,y-.6,.8,3,'#fff')+r(x-.5,y+.5,3,.8,'#fff')}</g>`).join(''):'';
const svg=(look,worn,vb='-6 -2 44 46')=>`<svg viewBox="${vb}" shape-rendering="crispEdges" preserveAspectRatio="xMidYMax meet" role="img" aria-label="Jouw mannetje">${world(byId[worn.world])}<rect x="7" y="37.6" width="18" height="1.6" fill="rgba(0,0,0,.3)"/><g class="ol">${hero(look,worn)}</g>${hero(look,worn)}${sparks(worn)}</svg>`;
const thumb=it=>{
  if(it.slot==='world')return `<svg viewBox="-6 0 44 44" shape-rendering="crispEdges" aria-hidden="true">${world(it)}</svg>`;
  const vb={head:'6 -2 20 20',chest:'6 10 20 20',top:'6 10 20 20',legs:'7 23 18 18',bottom:'7 23 18 18',boots:'9 28 14 14',hand:it.d?'18 6 16 20':'16 4 20 24',off:'1 15 12 14',pet:it.d?'25 25 14 14':'23 24 15 15',back:'6 12 20 24',suit:'2 0 28 40'}[it.slot];
  return `<svg viewBox="${vb}" shape-rendering="crispEdges" aria-hidden="true">${hero(S.look,{[it.slot]:it.id})}</svg>`;
};

/* ---------- geluid ---------- */
let ac;
function beep(notes){
  if(!S.set.sound)return;
  try{ac=ac||new (window.AudioContext||window.webkitAudioContext)();ac.resume();
    notes.forEach((f,i)=>{const o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime+i*.09;o.type='square';o.frequency.value=f;g.gain.setValueAtTime(.05,t);g.gain.exponentialRampToValueAtTime(.001,t+.12);o.connect(g).connect(ac.destination);o.start(t);o.stop(t+.13);});
  }catch(e){}
}

/* ---------- oefeningen ---------- */
const keyOf=(op,t,n)=>op+':'+t+':'+n;
function pool(only){
  const p=[];
  S.set.mul.filter(t=>!only||t===only).forEach(t=>all.forEach(n=>p.push({op:'m',t,n,q:`${n} × ${t}`,a:n*t})));
  S.set.div.filter(t=>!only||t===only).forEach(t=>all.forEach(n=>p.push({op:'d',t,n,q:`${n*t} : ${t}`,a:n})));
  p.forEach(f=>f.k=keyOf(f.op,f.t,f.n));
  return p;
}
function pick(p,used,last){
  let c=p.filter(f=>!used.has(f.k));
  if(!c.length)c=p.filter(f=>f.k!==last);
  if(!c.length)c=p;
  const w=c.map(f=>1+((S.stats[f.k]||{}).hard||0)*1.5);
  let x=Math.random()*w.reduce((a,b)=>a+b,0);
  for(let i=0;i<c.length;i++){x-=w[i];if(x<=0)return c[i];}
  return c[c.length-1];
}

/* ---------- schermen ---------- */
const app=document.getElementById('app');
let view='home',G=null,tab='armour',sel=null,parentTab='tafels',confirmReset=false,timer=null,clock=null,mat=0,loot=null;
const BLOCKS=[['Hout','#b98550'],['Steen','#9aa3ab'],['Baksteen','#b9503f'],['Dak','#5b3a9e'],['Glas','#a8e6ff'],['Goud','#ffd34d'],['Deur','#6e4526'],['Vlag','#e8433a'],['Fakkel','#ff9d1c'],['Blad','#3f8f36'],['Boomstam','#6b4a2b'],['Gras','#8a5a36'],['Aarde','#8a5a36'],['Water','#2f7fd6'],['Lava','#f2711c'],['Zand','#e6d596'],['Netherite','#4b3f47'],['Diamant','#5fe0d8'],['Witte wol','#eeeeee'],['Rode wol','#c4352c'],['Blauwe wol','#2f55b8'],['Zwarte wol','#26242a'],['Kassei','#7d8288']];
const W=40,H=24,ZOOM=[9,14,22,32,46];
let zi=2,pos=null;
function tile(m){
  const c=document.createElement('canvas');c.width=c.height=8;const x=c.getContext('2d');
  const f=(a,b,w,h,col)=>{x.fillStyle=col;x.fillRect(a,b,w,h);},col=BLOCKS[m][1];
  if(m===3){f(0,6,8,2,col);f(1,4,6,2,col);f(2,2,4,2,col);f(3,0,2,2,col);f(0,7,8,1,'rgba(0,0,0,.3)');return c;}
  if(m===7){f(2,0,1,8,'#ddd');f(3,0,5,4,col);return c;}
  if(m===8){f(3,3,2,5,'#8a5a36');f(2,0,4,4,col);f(3,1,2,2,'#fff3a0');return c;}
  f(0,0,8,8,col);
  for(let a=0;a<8;a++)for(let b=0;b<8;b++){const v=rnd(a,b,m+5);if(v<.22)f(a,b,1,1,'rgba(0,0,0,.2)');else if(v>.82)f(a,b,1,1,'rgba(255,255,255,.18)');}
  if(m===0)[2,5].forEach(y=>f(0,y,8,1,'rgba(0,0,0,.3)'));
  if(m===2){[3,7].forEach(y=>f(0,y,8,1,'#d9c9bd'));f(3,0,1,3,'#d9c9bd');f(6,4,1,3,'#d9c9bd');}
  if(m===4){x.clearRect(1,1,6,6);f(1,1,6,6,'rgba(190,235,255,.45)');f(2,2,1,3,'#fff');}
  if(m===6){f(1,0,1,8,'rgba(0,0,0,.25)');f(5,4,1,1,'#ffd34d');}
  if(m===10)[1,4,6].forEach(a=>f(a,0,1,8,'rgba(0,0,0,.3)'));
  if(m===11){f(0,0,8,2,'#5aae45');[1,4,6].forEach(a=>f(a,2,1,1,'#5aae45'));}
  if(m===13)[2,6].forEach(y=>f(1,y,4,1,'rgba(255,255,255,.4)'));
  if(m===14){f(1,1,3,2,'#ffd34d');f(4,5,3,2,'#ffd34d');}
  if(m===16){f(1,2,2,1,'#ff8a3d');f(5,5,2,1,'#ff8a3d');}
  if(m===17){f(1,1,2,2,'#e4fffd');f(5,4,2,2,'#e4fffd');}
  if(m===22){f(0,3,8,1,'rgba(0,0,0,.35)');f(3,0,1,3,'rgba(0,0,0,.35)');f(5,4,1,4,'rgba(0,0,0,.35)');}
  f(0,7,8,1,'rgba(0,0,0,.18)');return c;
}
const TILES=BLOCKS.map((_,m)=>tile(m)),TEX=TILES.map(c=>c.toDataURL());
(()=>{const mk=(a,b)=>{const c=document.createElement('canvas');c.width=c.height=64;const x=c.getContext('2d');for(let i=0;i<16;i++)for(let j=0;j<16;j++){const v=rnd(i,j,9);if(v<.3){x.fillStyle=a;x.fillRect(i*4,j*4,4,4);}else if(v>.75){x.fillStyle=b;x.fillRect(i*4,j*4,4,4);}}return `url(${c.toDataURL()})`;};
  const st=document.documentElement.style;st.setProperty('--speck',mk('rgba(0,0,0,.13)','rgba(255,255,255,.09)'));st.setProperty('--earth',mk('rgba(0,0,0,.28)','rgba(160,110,70,.22)'));})();
if(Object.keys(S.build).some(k=>!k.includes(','))){const n={};Object.entries(S.build).forEach(([k,m])=>{if(k.includes(','))n[k]=m;else n[(k%10+15)+','+(Math.floor(k/10)+H-10)]=m;});S.build=n;save();}
S.designs=S.designs||[];S.designs.forEach(register);
function drawSite(){
  const cv=document.getElementById('bouw');if(!cv)return;const z=ZOOM[zi],x=cv.getContext('2d');
  cv.width=W*z;cv.height=H*z;x.imageSmoothingEnabled=false;
  x.fillStyle='#78bdf2';x.fillRect(0,0,cv.width,cv.height);
  x.fillStyle='rgba(0,0,0,.09)';for(let i=1;i<W;i++)x.fillRect(i*z,0,1,H*z);for(let j=1;j<H;j++)x.fillRect(0,j*z,W*z,1);
  Object.entries(S.build).forEach(([k,m])=>{const [a,b]=k.split(',').map(Number);x.drawImage(TILES[m],a*z,b*z,z,z);});
}

const beaten=()=>Object.keys(S.bosses).length;
const has=it=>!!it.d||S.owned.includes(it.id)||(it.need&&beaten()>=it.need)||(it.pak&&S.bosses[it.boss]>=2);
function wear(it){
  S.worn[it.slot]=it.id;
  if(['head','chest','legs','boots','top','bottom'].includes(it.slot))delete S.worn.suit;
  if(it.d&&it.slot==='top')delete S.worn.chest;
  if(it.d&&it.slot==='bottom'){delete S.worn.legs;}
}
function register(d){
  let it=byId[d.id];
  if(!it){it={id:d.id,cat:'eigen',slot:DT[d.type].slot,name:'Eigen '+DT[d.type].name.split(' ')[0].toLowerCase(),price:null,a:null,b:null,kind:'own',d};byId[d.id]=it;ITEMS.push(it);}
  it.d=d;
}
const coins=()=>`<span class="coins" aria-label="${S.points} punten"><span class="gem"></span>${S.points}</span>`;
const head=(title,back='home')=>`<div class="bar"><button data-go="${back}">‹ Terug</button><h2>${title}</h2>${coins()}</div>`;
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const blockArt=(m,x,y)=>`<image href="${TEX[m]}" x="${x}" y="${y}" width="4" height="4" preserveAspectRatio="none" style="image-rendering:pixelated"/>`;
function castle(){
  const e=Object.entries(S.build).map(([k,m])=>[...k.split(',').map(Number),m]);
  const xs=e.map(v=>v[0]),x0=Math.min(...xs),x1=Math.max(...xs)+1,y0=Math.min(...e.map(v=>v[1]));
  const w=Math.max(10,x1-x0),h=Math.max(8,H-y0),left=x0-(w-(x1-x0))/2;
  return `<svg viewBox="${left*4} ${(H-h)*4} ${w*4} ${h*4+2}" aria-label="Jouw bouwwerk">${r(left*4,(H-h)*4,w*4,h*4,'#78bdf2')+r(left*4,H*4,w*4,2,'#4caf35')+e.map(([x,y,m])=>blockArt(m,x*4,y*4)).join('')}</svg>`;
}
function home(){
  const open=ITEMS.filter(i=>i.price&&!has(i)).sort((a,b)=>a.price-b.price),nxt=open.find(i=>i.price>S.points),can=open.some(i=>i.price<=S.points);
  return `<div class="bar"><h1>Tafelblokken</h1>${coins()}</div>
  <div class="stage">${svg(S.look,S.worn)}</div>
  <h2 style="text-align:center">${esc(S.look.name||'Jouw bouwer')}</h2>
  ${S.chests?`<button class="go gold" data-go="chest">Open schatkist (${S.chests})</button>`:''}
  <button class="go" data-go="play">Start oefenen</button>
  <div class="row"><button class="grow boss" data-go="bosses">Eindbazen ${beaten()}/10</button><button class="grow" data-go="speed">Snelheidsronde</button></div>
  <div class="row"><button class="grow" data-go="build">Bouwen (${S.blocks} blokken)</button><button class="grow ${can?'on':''}" data-go="shop">Winkel</button></div>
  <button class="atel" data-go="atelier">Mijn atelier: zelf tekenen</button>
  <div class="row"><button class="grow" data-go="make">Mijn mannetje</button><button class="grow" data-go="settings">Voor ouders</button></div>
  ${Object.keys(S.build).length?`<div class="panel castle"><h3>Jouw bouwwerk</h3>${castle()}</div>`:''}
  ${nxt?`<div class="panel"><p>Nog <b>${nxt.price-S.points}</b> punten voor: <b>${nxt.name}</b></p><div class="track"><i style="width:${Math.round(S.points/nxt.price*100)}%"></i></div></div>`:''}
  ${canSave?'':'<p class="bad">Opgelet: dit toestel bewaart de voortgang niet (privévenster?).</p>'}`;
}
const SKINS=['#f6d0b0','#e8b48a','#c68a5c','#96603c','#5f3b26'],HAIRS=['#1f1712','#6b3f20','#c4742c','#f0cf6a','#b8382c','#3b7dd8'],EYES=['#2f6fc9','#4a8f3c','#6b3f20','#2a2a2a'],SHIRTS=['#2f9d5a','#2f6fc9','#e07b24','#d4578c','#59616e'],STYLES=['Kort','Lang','Stekels','Kaal'],THEMES=['Gewoon','Ridder','Ruimteheld','Ninja'];
function make(){
  const L=S.look;
  const sw=(k,list,label)=>`<div><h3>${label}</h3><div class="row" style="margin-top:6px">${list.map((c,i)=>`<button class="sw ${L[k]===c?'on':''}" style="background:${c}" data-look="${k}" data-val="${c}" aria-label="${label} ${i+1}" aria-pressed="${L[k]===c}"></button>`).join('')}</div></div>`;
  const opts=(k,list,label)=>`<div><h3>${label}</h3><div class="row" style="margin-top:6px">${list.map((n,i)=>`<button class="grow ${L[k]===i?'on':''}" data-look="${k}" data-val="${i}">${n}</button>`).join('')}</div></div>`;
  return `<div class="bar">${S.made?'<button data-go="home">‹ Terug</button>':''}<h2>Maak je mannetje</h2><span></span></div>
  <div class="try"><div class="stage">${svg(L,S.worn)}</div></div>
  <div class="panel">${opts('theme',THEMES,'Stijl')}<label for="name"><h3>Naam</h3></label><input id="name" type="text" maxlength="14" autocomplete="off" value="${esc(L.name)}" placeholder="Typ een naam">
  ${sw('skin',SKINS,'Huid')}${opts('style',STYLES,'Kapsel')}${sw('hair',HAIRS,'Haarkleur')}${sw('eyes',EYES,'Ogen')}${sw('shirt',SHIRTS,'T-shirt (bij Gewoon)')}</div>
  <button class="go" data-act="made">Klaar!</button>`;
}
function shop(){
  const cats={eigen:'Eigen',armour:'Armour',kleren:'Kleren',spullen:'Spullen',dieren:'Dieren',werelden:'Werelden',koppen:'Monsters',schatten:'Schatten'};
  const it=sel&&byId[sel];
  const prevWorn=it?Object.assign({},S.worn,{[it.slot]:it.id}):S.worn;
  let action='<p class="muted" style="text-align:center">Tik op iets om het te bekijken.</p>';
  if(it){
    const on=S.worn[it.slot]===it.id;
    action=has(it)?`<button class="go" data-act="wear">${on?'Uitdoen':'Aandoen'}: ${it.name}</button>`
      :!it.price?`<button class="go" disabled>${it.how}</button>`
      :S.points>=it.price?`<button class="go" data-act="buy">Koop ${it.name} voor ${it.price}</button>`
      :`<button class="go" disabled>Nog ${it.price-S.points} punten nodig</button>`;
  }
  return `${head('Winkel')}<div class="try"><div class="stage">${svg(S.look,prevWorn)}</div>${action}</div>
  <div class="tabs">${Object.entries(cats).map(([k,n])=>`<button class="${tab===k?'on':''}" data-tab="${k}">${n}</button>`).join('')}</div>
  <div class="items">${ITEMS.filter(i=>i.cat===tab).map(i=>{const own=has(i),on=S.worn[i.slot]===i.id;const tier=!i.price||i.price>=200?'epic':i.price>=90?'rare':i.price>=40?'fine':'';
    return `<button class="item ${tier} ${sel===i.id?'on':''} ${!own&&!i.price?'locked':''}" data-item="${i.id}">${thumb(i)}<span>${i.name}</span><small>${on?'✓ Aan':own?'Van jou':i.price?'<span class="gem"></span>&nbsp; '+i.price:'🔒 Op slot'}</small></button>`;}).join('')}</div>`;
}
function bosses(){
  const open=all.filter(t=>S.set.mul.includes(t)||S.set.div.includes(t));
  return `${head('Eindbazen')}<p class="muted">Raak de baas 10 keer. Je hebt 3 hartjes. Win je, dan krijg je zijn kop en een schatkist.</p>
  <div class="items">${all.map(t=>{const on=open.includes(t),w=S.bosses[t];
    return `<button class="item ${w?'fine':''} ${on?'':'locked'}" ${on?`data-boss="${t}"`:'disabled'}>${bossSvg(t)}<span>${BOSS[t].name}</span><small>Tafel van ${t}${w?' · ✓ verslagen':''}</small></button>`;}).join('')}</div>`;
}
const pad=()=>`<div class="pad">${[1,2,3,4,5,6,7,8,9].map(d=>`<button data-d="${d}">${d}</button>`).join('')}<button data-act="del" aria-label="Wissen">⌫</button><button data-d="0">0</button><button data-act="ok" class="on">OK</button></div>`;
const left=()=>Math.max(0,Math.ceil((G.until-Date.now())/1000));
function play(){
  const c=G.cur,me=`<div class="mini ${G.hop?'hop':''}">${svg(S.look,S.worn,'-2 0 40 44')}</div>`;
  let top='';
  if(G.mode==='round')top=`<div class="bar"><button data-go="home">‹ Stop</button><b>Som ${Math.min(G.done+1,G.len)} van ${G.len}</b>${coins()}</div><div class="track"><i style="width:${G.done/G.len*100}%"></i></div>`;
  if(G.mode==='speed')top=`<div class="bar"><button data-go="home">‹ Stop</button><h2 id="time">${left()} s</h2><b>${G.right} juist</b></div>`;
  if(G.mode==='boss')top=`<div class="bar"><button data-go="bosses">‹ Vlucht</button><b class="hearts" aria-label="${G.hearts} hartjes">${'♥'.repeat(G.hearts)}<s>${'♥'.repeat(3-G.hearts)}</s></b>${coins()}</div>
    <div class="arena"><div class="fighter ${G.hurt?'shake':''}">${svg(S.look,S.worn,'-4 -2 40 46')}</div><div class="fighter ${G.hop?'shake':''}">${bossSvg(G.t)}</div></div>
    <div><b>${BOSS[G.t].name}</b><div class="track hp"><i style="width:${G.hp*10}%"></i></div></div>`;
  return `${top}<div class="panel"><div class="bar">${G.mode==='boss'?'':me}<div class="sum" style="flex:1">${c.q} = <span class="ans">${G.input||'&nbsp;'}</span></div></div>
  <div class="feedback ${G.cls}" aria-live="polite">${G.msg}</div></div>${pad()}`;
}
function result(){
  let title='Klaar!',body='',art=svg(S.look,S.worn),again='<button class="go" data-go="play">Nog een ronde</button>';
  if(G.mode==='round')body=`<h2>${G.right} van ${G.len} in één keer juist</h2><p>Je verdiende <b>${G.earned}</b> punten en <b>${G.right*3}</b> blokken${G.right===G.len?', met 5 bonuspunten voor een foutloze ronde':''}.</p>`;
  if(G.mode==='speed'){title='Tijd om!';body=`<h2>${G.right} juist in 60 seconden</h2><p>${G.record?'Nieuw record!':`Jouw record is ${S.best}.`} Je verdiende <b>${G.earned}</b> punten en ${G.right*3} blokken.</p>`;again='<button class="go" data-go="speed">Nog eens</button>';}
  if(G.mode==='boss'){const b=BOSS[G.t];again=`<button class="go" data-boss="${G.t}">${G.won?'Nog eens vechten':'Probeer opnieuw'}</button>`;
    if(G.won){title='Gewonnen!';art=svg(S.look,Object.assign({},S.worn,S.bosses[G.t]>=2?{suit:'pak-'+G.t}:{head:'kop-'+G.t,suit:undefined}));body=`<h2>${b.name} verslagen</h2><p>${G.first?`Je hebt de <b>${b.name}-kop</b> vrijgespeeld. +10 punten. Versla hem nog een keer voor zijn hele lijf.`:S.bosses[G.t]===2?`Je hebt het volledige <b>${b.name}-pak</b> vrijgespeeld! +10 punten.`:'+10 punten.'}</p>${G.first?`<button data-act="puton">Zet de kop op</button>`:''}`;}
    else{title='Bijna!';art=bossSvg(G.t);body=`<h2>De ${b.name} was te sterk</h2><p>${G.cur.q} = <b>${G.cur.a}</b>. De baas had nog ${G.hp} van 10 levens.</p>`;}}
  return `${head(title)}<div class="stage hop">${art}</div><div class="panel" style="text-align:center">${body}</div>
  ${S.chests?`<button class="go gold" data-go="chest">Open schatkist (${S.chests})</button>`:''}${again}<button data-go="home">Naar huis</button>`;
}
function chestArt(open){
  const a=r(4,14,24,14,'#9b6234')+r(4,14,24,2,'#6e4526')+r(7,14,3,14,'#ffc83d')+r(22,14,3,14,'#ffc83d')
    +(open?r(4,2,24,6,'#b97a42')+r(7,2,3,6,'#ffc83d')+r(22,2,3,6,'#ffc83d')+r(6,10,20,4,'#ffe98a')+r(9,7,3,3,'#5fe0d8')+r(15,5,3,3,'#ffd34d')+r(20,8,3,3,'#e48bff')
      :r(4,6,24,8,'#b97a42')+r(7,6,3,8,'#ffc83d')+r(22,6,3,8,'#ffc83d')+r(14,12,4,5,'#ffe066')+r(15.3,13.5,1.4,2,INK));
  return `<svg viewBox="0 0 32 30" shape-rendering="crispEdges" aria-label="Schatkist"><g class="ol">${a}</g>${a}</svg>`;
}
function chest(){
  return `${head('Schatkist')}<div class="stage chest ${loot?'hop':''}">${chestArt(!!loot)}</div>
  ${loot?`<div class="panel" style="text-align:center"><h2>${loot.text}</h2>${loot.id?`${thumb(byId[loot.id])}<button data-act="useloot">Aandoen</button>`:''}</div>
    ${S.chests?'<button class="go gold" data-act="nextchest">Volgende kist</button>':''}<button class="go" data-go="home">Verder</button>`
  :'<button class="go gold" data-act="open">Maak open!</button>'}`;
}
function openChest(){
  if(!S.chests)return;
  S.chests--;S.opened++;
  const rest=ITEMS.filter(i=>i.chest&&!has(i)),x=Math.random();
  if(rest.length&&(S.opened===1||x<.3)){const it=rest[Math.floor(Math.random()*rest.length)];S.owned.push(it.id);loot={id:it.id,text:'Schat gevonden: '+it.name+'!'};}
  else if(x<.6){S.blocks+=30;loot={text:'30 bouwblokken!'};}
  else{const n=5+Math.floor(Math.random()*11);S.points+=n;loot={text:n+' punten!'};}
  beep([523,659,784,1046,1318]);
}
function build(){
  return `${head('Bouwplaats')}<p><b id="nblok">${S.blocks}</b> blokken over. Elke juiste som geeft er 3 bij. Veeg om rond te kijken.</p>
  <div class="row"><button class="grow" data-zoom="-1" ${zi===0?'disabled':''}>🔍 − Uitzoomen</button><button class="grow" data-zoom="1" ${zi===ZOOM.length-1?'disabled':''}>🔍 + Inzoomen</button></div>
  <div class="site" id="site"><canvas id="bouw" role="img" aria-label="Bouwplaats"></canvas></div>
  <div class="mats">${BLOCKS.map(([n],i)=>`<button class="${mat===i?'on':''}" data-mat="${i}"><img src="${TEX[i]}" alt=""><br>${n}</button>`).join('')}<button class="${mat===-1?'on':''}" data-mat="-1"><span style="font-size:1.4rem">✕</span><br>Weg</button></div>`;
}
function atelier(){
  return `${head('Mijn atelier')}<p class="muted">Teken zelf je kleding, wapens en dieren.</p>
  <div class="row">${Object.entries(DT).map(([k,t])=>`<button class="grow" data-new="${k}">+ ${t.name}</button>`).join('')}</div>
  <div class="items">${S.designs.map(d=>{const it=byId[d.id],on=S.worn[it.slot]===d.id;return `<div class="item">${thumb(it)}<span>${it.name}</span><button data-use="${d.id}" class="${on?'on':''}">${on?'✓ Aan':'Aandoen'}</button><button data-edit="${d.id}">Tekenen</button></div>`;}).join('')||'<p class="muted">Nog niets getekend.</p>'}</div>`;
}
let ED=null;
const dressed=()=>{const w=Object.assign({},S.worn);delete w.suit;if(ED.d.type==='trui')delete w.chest;if(ED.d.type==='broek'){delete w.legs;}w[DT[ED.d.type].slot]=ED.d.id;return w;};
function editor(){
  const t=DT[ED.d.type];
  return `<div class="bar"><button data-act="done">‹ Klaar</button><h2>${t.name}</h2><span></span></div>
  <div class="board" style="max-width:min(100%,${(46*t.w/t.h).toFixed(1)}vh);aspect-ratio:${t.w}/${t.h}">
    <svg viewBox="${t.ox} ${t.oy} ${t.w} ${t.h}" preserveAspectRatio="none" shape-rendering="crispEdges" aria-hidden="true">${hero(S.look,{})}</svg>
    <canvas id="teken" width="${t.w*24}" height="${t.h*24}" aria-label="Tekenrooster"></canvas></div>
  <div class="colors">${PAL.map((c,i)=>`<button class="sw ${ED.col===i?'on':''}" style="background:${c}" data-col="${i}" aria-label="kleur ${i+1}"></button>`).join('')}</div>
  <div class="row"><button class="grow ${ED.col<0?'on':''}" data-col="-1">Gom</button><button class="grow ${ED.mirror?'on':''}" data-act="mirror">Spiegel ${ED.mirror?'aan':'uit'}</button><button class="grow" data-act="wipe">${ED.wipe?'Zeker? Tik nog eens':'Alles leeg'}</button></div>
  <div class="stage small" id="eprev">${svg(S.look,dressed())}</div>
  <div class="row"><button class="go grow" data-act="done">Klaar en aandoen</button><button data-act="trash">${ED.trash?'Zeker weggooien?':'Weggooien'}</button></div>`;
}
function drawBoard(){
  const cv=document.getElementById('teken');if(!cv)return;const t=DT[ED.d.type],x=cv.getContext('2d');
  x.clearRect(0,0,cv.width,cv.height);
  Object.entries(ED.d.px).forEach(([k,c])=>{const [a,b]=k.split(',').map(Number);x.fillStyle=PAL[c];x.fillRect(a*24,b*24,24,24);});
  x.fillStyle='rgba(0,0,0,.3)';for(let i=0;i<=t.w;i++)x.fillRect(i*24-1,0,2,cv.height);for(let j=0;j<=t.h;j++)x.fillRect(0,j*24-1,cv.width,2);
}
function paint(ev){
  const cv=ev.target,t=DT[ED.d.type],b=cv.getBoundingClientRect();
  const a=Math.floor((ev.clientX-b.left)/b.width*t.w),c=Math.floor((ev.clientY-b.top)/b.height*t.h);
  if(a<0||c<0||a>=t.w||c>=t.h)return;
  (ED.mirror?[a,t.w-1-a]:[a]).forEach(q=>{if(ED.col<0)delete ED.d.px[q+','+c];else ED.d.px[q+','+c]=ED.col;});
  drawBoard();
}
function openEditor(d){ED={d,col:6,mirror:false,down:false};register(d);show('editor');}
function closeEditor(){
  const d=ED.d;
  if(Object.keys(d.px).length){wear(byId[d.id]);}
  else removeDesign(d.id);
  save();show('atelier');
}
function removeDesign(id){
  S.designs=S.designs.filter(d=>d.id!==id);const i=ITEMS.findIndex(x=>x.id===id);if(i>=0)ITEMS.splice(i,1);delete byId[id];
  Object.keys(S.worn).forEach(k=>{if(S.worn[k]===id)delete S.worn[k];});
}
function settings(){
  const chips=(op)=>`<div class="tables">${all.map(t=>`<button class="${S.set[op].includes(t)?'on':''}" aria-pressed="${S.set[op].includes(t)}" data-tbl="${op}" data-val="${t}">${t}</button>`).join('')}</div>
    <div class="row"><button class="grow" data-bulk="${op}" data-val="all">Alles</button><button class="grow" data-bulk="${op}" data-val="none">Niets</button></div>`;
  const none=!S.set.mul.length&&!S.set.div.length;
  let body='';
  if(parentTab==='tafels')body=`<div class="panel"><h3>Maaltafels (×)</h3>${chips('mul')}</div>
    <div class="panel"><h3>Deeltafels (:)</h3>${chips('div')}</div>
    ${none?'<p class="bad">Kies minstens één tafel, anders kan er niet geoefend worden.</p>':''}
    <div class="panel"><h3>Sommen per ronde</h3><div class="row">${[10,15,20].map(n=>`<button class="grow ${S.set.len===n?'on':''}" data-len="${n}">${n}</button>`).join('')}</div>
    <button data-act="sound">Geluid: ${S.set.sound?'aan':'uit'}</button></div>`;
  else body=overview();
  return `${head('Voor ouders')}<div class="tabs"><button class="${parentTab==='tafels'?'on':''}" data-ptab="tafels">Instellingen</button><button class="${parentTab==='zicht'?'on':''}" data-ptab="zicht">Overzicht</button></div>${body}`;
}
function overview(){
  const e=Object.entries(S.stats);
  let tot=0,ok=0;e.forEach(([,v])=>{tot+=v.n;ok+=v.ok;});
  const days=Object.entries(S.days).sort().slice(-7).reverse();
  const grid=(op,title)=>{
    let h=`<span class="h">${op==='m'?'×':':'}</span>`+all.map(n=>`<span class="h">${n}</span>`).join('');
    all.forEach(t=>{h+=`<span class="h">${t}</span>`;all.forEach(n=>{const v=S.stats[keyOf(op,t,n)];const c=!v?'':v.hard>=2?'b':v.hard>0?'m':'g';
      const label=op==='m'?`${n} × ${t}`:`${n*t} : ${t}`;h+=`<span class="${c}" title="${label}${v?`: ${v.ok}/${v.n} juist`:''}">${c==='b'?'!':c==='m'?'~':c?'✓':''}</span>`;});});
    return `<div class="panel"><h3>${title}</h3><p class="muted">Elke rij is een tafel.</p><div class="grid10">${h}</div></div>`;
  };
  const hard=e.filter(([,v])=>v.hard>0).sort((a,b)=>b[1].hard-a[1].hard).slice(0,8).map(([k,v])=>{const [op,t,n]=k.split(':');return `<tr><td><b>${op==='m'?`${n} × ${t}`:`${n*t} : ${t}`}</b></td><td>${v.ok} van ${v.n} juist</td></tr>`;}).join('');
  return `<div class="panel"><h3>${tot?`${Math.round(ok/tot*100)}% in één keer juist`:'Nog niet geoefend'}</h3><p>${tot} sommen gemaakt. ${beaten()} van 10 eindbazen verslagen. Snelheidsrecord: ${S.best}.</p>
    ${days.length?`<table><tr><th>Dag</th><th>Sommen</th><th>Juist</th></tr>${days.map(([d,v])=>`<tr><td>${d.split('-').reverse().join('/')}</td><td>${v.n}</td><td>${v.ok}</td></tr>`).join('')}</table>`:''}</div>
    <div class="panel"><h3>Moeilijkste sommen</h3>${hard?`<table>${hard}</table>`:'<p class="muted">Hier komen de sommen die fout gingen.</p>'}</div>
    <div class="legend"><span><b style="background:#8fd07f"></b>✓ gaat goed</span><span><b style="background:#ffc83d"></b>~ nog oefenen</span><span><b style="background:#f08a7e"></b>! moeilijk</span><span><b style="background:#dfe2da"></b>nog niet gedaan</span></div>
    ${grid('m','Maaltafels')}${grid('d','Deeltafels')}
    <div class="panel"><h3>Opnieuw beginnen</h3><p>Wist het mannetje, de punten, de aankopen en dit overzicht.</p>
    ${confirmReset?'<div class="row"><button class="danger grow" data-act="reset">Ja, alles wissen</button><button class="grow" data-act="noreset">Nee</button></div>':'<button data-act="askreset">Alles wissen</button>'}</div>`;
}
function render(){
  const old=document.getElementById('site');if(old)pos=[(old.scrollLeft+old.clientWidth/2)/old.scrollWidth,(old.scrollTop+old.clientHeight/2)/old.scrollHeight];
  app.innerHTML=({home,make,shop,play,result,settings,bosses,chest,build,atelier,editor})[view]();
  if(view==='build'){drawSite();const el=document.getElementById('site'),p=pos||[.5,1];el.scrollLeft=p[0]*el.scrollWidth-el.clientWidth/2;el.scrollTop=p[1]*el.scrollHeight-el.clientHeight/2;}
  if(view==='editor')drawBoard();
  if(G){G.hop=false;G.hurt=false;}
}
function stop(){clearTimeout(timer);clearInterval(clock);}
function show(v){view=v;sel=null;confirmReset=false;render();window.scrollTo(0,0);}
function toParents(){parentTab='tafels';show('settings');}
function go(v){
  stop();
  if(v==='play'||v==='speed'){
    const p=pool();
    if(!p.length)return toParents();
    G={mode:v==='play'?'round':'speed',p,len:S.set.len,done:0,right:0,earned:0,used:new Set(),again:[],last:null};
    nextQ();
    if(v==='speed'){G.until=Date.now()+60000;clock=setInterval(()=>{const el=document.getElementById('time');if(el)el.textContent=left()+' s';if(!left())finishSpeed();},250);}
    return show('play');
  }
  if(v==='chest')loot=null;
  show(v);
}
function fight(t){
  stop();const p=pool(t);if(!p.length)return toParents();
  G={mode:'boss',t,p,hp:10,hearts:3,done:0,right:0,earned:0,used:new Set(),again:[],last:null};
  nextQ();show('play');
}
function finishSpeed(){
  stop();G.record=G.right>S.best;if(G.record)S.best=G.right;
  save();beep([523,659,784]);show('result');
}
function nextQ(){
  let f=null;
  const i=G.again.findIndex(a=>a.at<=G.done&&a.f.k!==G.last);
  if(i>=0)f=G.again.splice(i,1)[0].f;
  else{if(G.used.size>=G.p.length)G.used.clear();f=pick(G.p,G.used,G.last);}
  G.used.add(f.k);G.cur=f;G.last=f.k;G.input='';G.msg='';G.cls='';G.failed=false;G.lock=false;
}
function record(f,good){
  const v=S.stats[f.k]||(S.stats[f.k]={n:0,ok:0,hard:0});
  v.n++;if(good){v.ok++;v.hard=Math.max(0,v.hard-1);}else v.hard=Math.min(6,v.hard+2);
  const d=new Date(),day=[d.getFullYear(),d.getMonth()+1,d.getDate()].map(x=>String(x).padStart(2,'0')).join('-');
  const t=S.days[day]||(S.days[day]={n:0,ok:0});t.n++;if(good)t.ok++;
}
const later=(ms,fn)=>{timer=setTimeout(fn,ms);};
const reward=()=>{G.right++;G.earned++;S.points++;S.blocks+=3;};
function answer(){
  if(G.lock||!G.input)return;
  const f=G.cur,good=Number(G.input)===f.a,speed=G.mode==='speed',boss=G.mode==='boss';
  if(!good){
    if(!G.failed){G.failed=true;record(f,false);G.again.push({f,at:G.done+(boss?0:3)});if(boss){G.hearts--;G.hurt=true;}}
    G.input='';G.cls='bad';beep([220,160]);save();
    if(speed){G.lock=true;G.msg=`${f.q} = ${f.a}`;render();return later(1500,()=>{nextQ();render();});}
    if(boss&&!G.hearts){G.lock=true;G.won=false;G.msg=`Au! ${f.q} = ${f.a}.`;render();return later(1500,()=>show('result'));}
    G.msg=`Bijna! ${f.q} = ${f.a}.<br>Typ het juiste antwoord.`;return render();
  }
  G.lock=true;G.hop=true;G.cls='good';
  const clean=!G.failed;
  if(!boss||clean)G.done++;
  if(clean){record(f,true);reward();if(boss)G.hp--;G.msg=boss?'Raak!':'Juist! +1 punt';beep([660,880]);}
  else{G.msg='Goed zo, die komt straks nog eens terug.';beep([520]);}
  let end=false;
  if(G.mode==='round'&&G.done>=G.len){end=true;
    if(G.right===G.len){S.points+=5;G.earned+=5;}
    if(G.right>=Math.ceil(G.len*.8))S.chests++;
  }
  if(boss&&!G.hp){end=true;G.won=true;G.first=!S.bosses[G.t];S.bosses[G.t]=(S.bosses[G.t]||0)+1;S.points+=10;S.chests++;if(G.first)S.owned.push('kop-'+G.t);}
  save();render();
  later(speed?350:850,()=>{if(end){beep([523,659,784,1046]);show('result');}else{nextQ();render();}});
}
function type(d){if(!G.lock&&G.input.length<3){G.input+=d;render();}}
function del(){if(!G.lock){G.input=G.input.slice(0,-1);render();}}

app.addEventListener('click',ev=>{
  if(ev.target.id==='bouw'){
    const box=ev.target.getBoundingClientRect(),k=Math.floor((ev.clientX-box.left)/box.width*W)+','+Math.floor((ev.clientY-box.top)/box.height*H),had=S.build[k]!==undefined;
    if(mat<0){if(had){delete S.build[k];S.blocks++;}}
    else if(had)S.build[k]=mat;
    else if(S.blocks>0){S.build[k]=mat;S.blocks--;beep([330]);}
    save();drawSite();document.getElementById('nblok').textContent=S.blocks;return;}
  const b=ev.target.closest('button');if(!b)return;
  const d=b.dataset;
  if(d.zoom){zi=Math.max(0,Math.min(ZOOM.length-1,zi+Number(d.zoom)));return render();}
  if(d.new){const n={id:'eigen-'+Date.now(),type:d.new,px:{}};S.designs.push(n);return openEditor(n);}
  if(d.edit)return openEditor(S.designs.find(x=>x.id===d.edit));
  if(d.use){const it=byId[d.use];if(S.worn[it.slot]===it.id)delete S.worn[it.slot];else wear(it);save();return render();}
  if(d.col!==undefined){ED.col=Number(d.col);return render();}
  if(d.go)return go(d.go);
  if(d.boss)return fight(Number(d.boss));
  if(d.d!==undefined)return type(d.d);
  if(d.tab){tab=d.tab;sel=null;return render();}
  if(d.item){sel=d.item;return render();}
  if(d.ptab){parentTab=d.ptab;confirmReset=false;return render();}
  if(d.mat!==undefined){mat=Number(d.mat);return render();}
  if(d.look){S.look[d.look]=d.look==='style'||d.look==='theme'?Number(d.val):d.val;save();return render();}
  if(d.tbl){const a=S.set[d.tbl],t=Number(d.val),i=a.indexOf(t);i<0?a.push(t):a.splice(i,1);a.sort((x,y)=>x-y);}
  if(d.bulk)S.set[d.bulk]=d.val==='all'?all.slice():[];
  if(d.len)S.set.len=Number(d.len);
  switch(d.act){
    case 'ok':return answer();
    case 'mirror':ED.mirror=!ED.mirror;return render();
    case 'wipe':if(ED.wipe){ED.d.px={};ED.wipe=false;save();}else ED.wipe=true;return render();
    case 'trash':if(ED.trash){removeDesign(ED.d.id);save();return show('atelier');}ED.trash=true;return render();
    case 'done':return closeEditor();
    case 'del':return del();
    case 'made':S.made=true;save();return go('home');
    case 'buy':{const it=byId[sel];if(it&&it.price&&!has(it)&&S.points>=it.price){S.points-=it.price;S.owned.push(it.id);wear(it);beep([523,784,1046]);}break;}
    case 'wear':{const it=byId[sel];if(S.worn[it.slot]===it.id){delete S.worn[it.slot];sel=null;}else if(has(it))wear(it);break;}
    case 'puton':wear(byId['kop-'+G.t]);save();return go('home');
    case 'useloot':wear(byId[loot.id]);save();return go('home');
    case 'open':openChest();break;
    case 'nextchest':loot=null;break;
    case 'sound':S.set.sound=!S.set.sound;break;
    case 'askreset':confirmReset=true;return render();
    case 'noreset':confirmReset=false;return render();
    case 'reset':(S.designs||[]).slice().forEach(d=>removeDesign(d.id));S=fresh();S.designs=[];save();return go('make');
  }
  save();render();
});
app.addEventListener('pointerdown',ev=>{if(ev.target.id==='teken'){ev.preventDefault();ED.down=true;ED.wipe=ED.trash=false;try{ev.target.setPointerCapture(ev.pointerId);}catch(e){}paint(ev);}});
app.addEventListener('pointermove',ev=>{if(ev.target.id==='teken'&&ED.down)paint(ev);});
const lift=()=>{if(ED&&ED.down){ED.down=false;save();const p=document.getElementById('eprev');if(p)p.innerHTML=svg(S.look,dressed());}};
app.addEventListener('pointerup',lift);app.addEventListener('pointercancel',lift);
app.addEventListener('input',ev=>{if(ev.target.id==='name'){S.look.name=ev.target.value;save();}});
document.addEventListener('keydown',ev=>{
  if(view!=='play')return;
  if(/^\d$/.test(ev.key))type(ev.key);
  else if(ev.key==='Backspace')del();
  else if(ev.key==='Enter'){ev.preventDefault();answer();}
});
view=S.made?'home':'make';
render();
})();
</script>
</body>
</html>
