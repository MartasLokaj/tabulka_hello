<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Sportovní turnaj</title>
<meta name="claude:search" content="Dva interaktivní turnaje na jedné stránce: volejbal čtyř týmů a badminton deseti dvojic ve třech skupinách. Výsledky se píšou přímo do hřišť, tabulky, postupy, semifinále a finále se dopočítají samy. Volejbal má tyrkysovou halu s oranžovými hřišti, badminton fialovou se zelenými kurty. Round-robin standings, bracket, rozpis zápasů.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Barlow:wght@400;500;600&display=swap">
<style>
:root{color-scheme:light dark;
--bg:light-dark(#0a5f6b,#06343c);--deep:light-dark(#084b55,#04262c);--line:#ffffff;--ink:#ffffff;--soft:#cfe9ec;
--court:light-dark(#ef8444,#d9713a);--front:light-dark(#f59a5f,#e5834b);--dark:#1d1410;--ball:#ffd42a}
:root[data-sport=badminton]{--bg:light-dark(#46327f,#231848);--deep:light-dark(#35245f,#170f33);--soft:#ddd4f5;--court:light-dark(#2f9a66,#27805a);--dark:#1b1233;--ball:#dcf23f}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:500 16px/1.5 Barlow,system-ui,sans-serif;overflow-x:clip;transition:background-color .35s}
[hidden]{display:none!important}
h1,h2,h3,.num{font-family:"Barlow Condensed","Arial Narrow",sans-serif;font-weight:700;line-height:1.05;margin:0}
h1{font-size:clamp(32px,5vw,46px)}h2{font-size:26px}
button,input{font:inherit;color:inherit}
button{cursor:pointer;min-height:44px;border:2px solid #ffffff8c;background:none;border-radius:6px;padding:0 16px;font-weight:600}
button:hover{border-color:#fff;background:#ffffff1c}
:focus-visible{outline:3px solid var(--ball);outline-offset:2px}
.wrap{max-width:1240px;margin:auto;padding:clamp(20px,3vw,36px) max(16px,3vw)}
.vh{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%)}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
<script>
// mimo Claude je stránka zamčená, dokud se člověk nepřihlásí
if(location.protocol!=='file:'&&!window.claude?.use)document.documentElement.classList.add('locked');
</script>
</head>
<body>
<style>
.locked .wrap,html:not(.locked) #gate{display:none}
#gate{min-height:100vh;min-height:100dvh;display:grid;place-items:center;padding:24px 16px}
#gate form{width:100%;max-width:420px;display:grid;gap:14px}
#gate svg{width:100%;height:auto;display:block}
#gate h1{margin-top:6px}
#gate label{font-weight:600}
#gate input{width:100%;height:58px;border:3px solid #fff;border-radius:6px;background:#fff;color:var(--dark);padding:0 14px;font-size:20px;margin-top:6px}
#gate button{min-height:58px;font-size:20px;background:var(--ball);border-color:var(--ball);color:var(--dark)}
#gate button:disabled{opacity:.6;cursor:default}
#gate p{margin:0;min-height:24px}
#net{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:12px;font-size:15px}
#net span{display:flex;align-items:center;gap:8px}
#net span::before{content:"";width:12px;height:12px;border-radius:50%;background:#7dffa8;flex:none}
#net .wait::before{background:var(--ball)}#net .off::before{background:#ff8f8f}
#net button{min-height:40px;font-size:15px;border-width:1px;padding:0 12px}
</style>
<div id="gate"><form id="login">
<svg viewBox="0 0 420 150" aria-hidden="true"><g stroke="#fff" stroke-width="3"><path d="M0 2h210v146H2V2" fill="#ef8444"/><path d="M140 2h70v146h-70z" fill="#f59a5f"/><path d="M210 2h208v146H210z" fill="#2f9a66"/><path d="M280 2v146M400 2v146M210 14h208M210 136h208M280 75h138" fill="none" stroke-width="2"/></g><path d="M210 0v150" stroke="#1d1410" stroke-width="7"/><path d="M210 0v150" stroke="#fff" stroke-width="7" stroke-dasharray="4 4"/></svg>
<h1>Sportovní turnaj</h1>
<div><label for="heslo">Heslo</label><input id="heslo" name="heslo" type="password" autocomplete="current-password" autocapitalize="none" spellcheck="false" disabled></div>
<button id="enter" type="submit" disabled>Vstoupit</button>
<p id="gmsg" role="alert">Připojuji se…</p>
</form></div>
<style>
header{display:flex;flex-wrap:wrap;gap:6px 24px;align-items:baseline;justify-content:space-between;margin-bottom:20px}
.st{margin:0;font-size:18px}
.games{margin-top:26px}
@media(min-width:620px) and (min-height:760px){#tab{position:sticky;top:0;z-index:2}html{scroll-padding-top:340px}}
table{width:100%;border-collapse:collapse;table-layout:fixed;background:var(--deep);border:3px solid var(--line)}
th{font-size:14px;font-weight:600;color:var(--soft);padding:10px 4px;text-align:center}
th:nth-child(2){text-align:left;padding-left:10px}
td{border-top:2px solid #ffffff40;height:60px;padding:0 4px;text-align:center;font-size:18px;font-variant-numeric:tabular-nums}
.c-r{width:40px}.c-n{width:auto}.c-s{width:54px}.c-k{width:76px}.c-d{width:54px}.c-b{width:50px}
@media(min-width:900px){.c-r{width:64px}.c-s{width:96px}.c-k{width:130px}.c-d{width:100px}.c-b{width:90px}}
td:first-child{font-size:30px}td:last-child{font-size:30px}
th .s{display:none}
td input{width:100%;height:44px;border:2px solid transparent;border-radius:5px;background:none;padding:0 6px;font-weight:600;font-size:18px;text-overflow:ellipsis}
td input:hover{border-color:#ffffff73}
td input:focus{border-color:currentColor;outline:none;background:#ffffff26}
td input::placeholder{color:inherit;opacity:1}
#rows tr:nth-child(3) td{border-top:4px solid var(--ball)}
tr.lead{background:var(--ball);color:var(--dark)}
tr.lead td{border-color:var(--ball)}
.note{color:var(--soft);font-size:15px;margin:10px 0 0}
@media(max-width:560px){
 th .l{display:none}th .s{display:inline}th,td{padding-inline:1px}
 td{font-size:15px;height:54px}td:first-child,td:last-child{font-size:24px}td input{font-size:16px;padding:0 4px}th:nth-child(2){padding-left:6px}
 .c-r{width:28px}.c-s{width:23px}.c-k{width:62px}.c-d{width:38px}.c-b{width:32px}}
</style>
<div class="wrap">
<div id="net" hidden><span></span><button type="button" id="logout">Odhlásit</button></div>
<style>
#nav{display:grid;grid-template-columns:1fr 1fr;border:3px solid #fff;margin-bottom:clamp(20px,3vw,32px)}
#nav a{display:flex;align-items:center;justify-content:center;gap:12px;min-height:60px;padding:6px 10px;color:#fff;text-decoration:none;font:700 clamp(21px,4vw,28px)/1 "Barlow Condensed","Arial Narrow",sans-serif}
#nav a:hover{background:#ffffff1c}
#nav a[aria-current]{background:#fff;color:var(--dark)}
#nav svg{width:34px;height:34px;flex:none}
</style>
<nav id="nav" aria-label="Sport">
<a href="#volejbal"><svg viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="20" r="17" fill="#ffd42a"/><path d="M20 20C20 11 15 5 9 7.200A17 17 0 0 0 4 26C9 27 16 26 20 20ZM20 20c8-4 16-2 17 3A17 17 0 0 1 24 36.500C21 32 18 26 20 20Z" fill="#1f5fae"/><g fill="none" stroke="#1d1410" stroke-width="1.800"><circle cx="20" cy="20" r="17"/><path d="M20 20C20 11 15 5 9 7M20 20c8-4 16-2 17 3M20 20C16 26 9 27 4 26M20 20c-2 6 1 12 4 16.500M14 5c7 2 10 8 10 13M36 15c-5-2-11-1-16 5M8 32c6 0 11-3 12-12"/></g></svg>Volejbal</a>
<a href="#badminton"><svg viewBox="0 0 40 40" aria-hidden="true"><path d="M15 25 5 6l8 3 3-6 5 6 6-5 1 7 8 0-10 17Z" fill="#fff" stroke="#1b1233" stroke-width="1.800" stroke-linejoin="round"/><path d="M17 25 13 9M20.500 25.500 21 9M24 26 28 11M11 17q10-5 21-1" fill="none" stroke="#1b1233" stroke-width="1.500"/><path d="M14 25.500q6-2.500 12.500 1.500l-1.500 6q-2 4.500-7 3.500t-5-5.500Z" fill="#dcf23f" stroke="#1b1233" stroke-width="1.800"/></svg>Badminton</a>
</nav>
<div id="sport-v">
<header><h1>Volejbalový turnaj</h1><p id="status" class="st" aria-live="polite">Zadej první výsledek</p></header>
<main>
<section id="tab" aria-label="Tabulka">
<table>
<colgroup><col class="c-r"><col class="c-n"><col class="c-s"><col class="c-s"><col class="c-s"><col class="c-k"><col class="c-d"><col class="c-b"></colgroup>
<thead><tr><th><span class="vh">Pořadí</span></th><th>Tým</th>
<th><span class="l">Zápasy</span><span class="s" title="Zápasy">Z</span></th><th><span class="l">Výhry</span><span class="s" title="Výhry">V</span></th><th><span class="l">Prohry</span><span class="s" title="Prohry">P</span></th><th>Skóre</th><th><span class="l">Rozdíl</span><span class="s" title="Rozdíl skóre">+/−</span></th><th><span class="l">Body</span><span class="s" title="Body">B</span></th></tr></thead>
<tbody id="rows"></tbody>
</table>
</section>
<p class="note">Jméno týmu přepíšeš kliknutím přímo v tabulce. O pořadí rozhodují body, potom rozdíl skóre, počet získaných míčů a vzájemný zápas. První dva týmy hrají finále, jeho výsledek se do tabulky nepočítá.</p>

<section id="games" class="games" aria-labelledby="gh">
<style>
.bar{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:center;justify-content:space-between;margin-bottom:14px}
.grid{display:grid;gap:16px 20px;grid-template-columns:minmax(0,1fr)}
.pause{display:flex;flex-wrap:wrap;align-content:center;align-items:baseline;gap:2px 12px;background:var(--deep);padding:12px 16px;border-radius:6px}
.pause[hidden]{display:none}
.pause b{font-weight:600}.pause span{color:var(--soft)}
@media(min-width:620px){.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.pause{margin-top:44px;flex-direction:column;align-items:center;justify-content:center;text-align:center}.final{grid-column:span 2}}
@media(min-width:1080px){.grid{grid-template-columns:repeat(4,minmax(0,1fr))}}
.cap{display:flex;align-items:center;justify-content:space-between;gap:8px;min-height:44px;font-size:15px;line-height:1.3;color:var(--soft)}
.cap b{color:#fff;font-weight:600;font-size:17px;white-space:nowrap}
.cap .x{flex:none;min-height:36px;padding:0 10px;font-size:14px;border-width:1px}
.court{position:relative;display:grid;grid-template-columns:1fr 1fr;border:3px solid #fff;color:var(--dark);
background:linear-gradient(90deg,var(--court) 33.1%,#fff 33.1% 33.9%,var(--front) 33.9% 66.1%,#fff 66.1% 66.9%,var(--court) 66.9%)}
.court::after{content:"";position:absolute;left:calc(50% - 3px);top:-11px;bottom:-11px;width:6px;border-radius:3px;background:repeating-linear-gradient(#1d1410 0 3px,#fff 3px 6px);box-shadow:3px 0 0 #00000030}
.half{display:grid;justify-items:center;gap:8px;padding:14px 12px 18px}
.half span{max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-weight:600;font-size:17px;background:var(--dark);color:#fff;padding:1px 10px;border-radius:4px}
.half input{width:84px;height:68px;text-align:center;font:700 46px/1 "Barlow Condensed","Arial Narrow",sans-serif;background:#fff;color:var(--dark);border:3px solid var(--dark);border-radius:8px;padding:0;transition:background .2s}
.half input::placeholder{color:#6f625a;opacity:1}
.half.win input{background:var(--ball)}
.half input:disabled{background:#ffffff73;border-color:#1d141073}
.half select{max-width:100%;height:44px;font:600 16px Barlow,system-ui,sans-serif;background:var(--dark);color:#fff;border:0;border-radius:4px;padding:0 8px}
.half [hidden]{display:none}
.final .court{border-color:var(--ball)}
.final .cap b+.msg{color:#fff}
.final h3{display:inline;margin:0 8px 0 0;font:700 24px/1 "Barlow Condensed","Arial Narrow",sans-serif;color:var(--ball)}
.half input:focus{outline:4px solid #fff;outline-offset:0}
</style>
<div class="bar"><h2 id="gh">Zápasy</h2><button id="clear" type="button">Smazat výsledky</button></div>
<div id="courts" class="grid"></div>
</section>
</main>

<style>
#set{margin-top:36px;border-top:3px solid #fff;padding-top:22px;display:flex;flex-wrap:wrap;gap:18px 40px;align-items:end}
fieldset{border:0;padding:0;margin:0}legend{padding:0;margin-bottom:6px;font-weight:600}
.seg{display:flex}
.seg label{position:relative;cursor:pointer}
.seg input{position:absolute;inset:0;opacity:0;cursor:pointer;width:100%;height:100%;margin:0}
.seg span{display:grid;place-items:center;min-width:48px;height:44px;padding:0 14px;border:2px solid #ffffff8c;margin-left:-2px;font-weight:600}
.seg label:first-child span{margin:0;border-radius:6px 0 0 6px}.seg label:last-child span{border-radius:0 6px 6px 0}
.seg input:checked+span{background:#fff;color:var(--dark);border-color:#fff}
.seg input:focus-visible+span{outline:3px solid var(--ball);outline-offset:2px}
#save{margin:18px 0 0}
#toast{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);display:flex;align-items:center;gap:14px;background:#fff;color:var(--dark);padding:8px 8px 8px 18px;border-radius:8px;box-shadow:0 6px 24px #0006;width:max-content;max-width:calc(100vw - 32px);z-index:5}
#toast[hidden]{display:none}
#toast button{border-color:var(--dark);background:var(--ball)}
</style>
<section id="set" aria-label="Pravidla turnaje">
<fieldset><legend>Hraje se každý s každým</legend><div class="seg" id="s-rounds"></div></fieldset>
<fieldset><legend>Body za výhru</legend><div class="seg" id="s-win"></div></fieldset>
<fieldset><legend>Body za prohru</legend><div class="seg" id="s-loss"></div></fieldset>
<button id="copy" type="button">Kopírovat tabulku</button>
</section>
</div>

<div id="sport-b" hidden>
<style>
:root{--ga:#cfe0ff;--gb:#c4f4d0;--gc:#ffe7a0}
[data-g=A]{--g:var(--ga)}[data-g=B]{--g:var(--gb)}[data-g=C]{--g:var(--gc)}
.gwrap{display:grid;gap:20px}
.groups{display:grid;gap:20px}
.grp h3,.sec h3{font-size:22px;padding:8px 12px;background:var(--g,#fff);color:var(--dark)}
#sport-b th{padding:7px 1px;font-size:14px}#sport-b th:nth-child(2){padding-left:8px}
#sport-b td{height:46px;font-size:16px;padding:0 1px}
#sport-b td.num{font-size:24px}
#sport-b td input{font-size:16px;height:40px}
.grp .c-r{width:28px}.grp .c-s{width:21px}.grp .c-k{width:56px}.grp .c-d{width:36px}.grp .c-b{width:28px}
#sport-b .grp td{font-size:15px}#sport-b .grp td.num{font-size:22px}#sport-b .grp td input{padding:0 4px}#sport-b .grp th:nth-child(2){padding-left:6px}
.sec .c-r{width:40px}.sec .c-x{width:21%}
.sec td:nth-child(2){text-align:left;padding-left:8px!important;line-height:1.2;font-weight:600}
.chip{display:inline-grid;place-items:center;width:26px;height:26px;border-radius:4px;background:var(--g);color:var(--dark);font-weight:600;font-size:16px}
@media(min-width:860px){.gwrap{grid-template-columns:repeat(2,minmax(0,1fr))}.groups{display:contents}}
@media(min-width:1120px){.gwrap{display:contents}.groups{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));background:var(--bg);padding-bottom:12px}.sec{margin-top:8px}}
@media(min-width:1120px) and (min-height:760px){.groups{position:sticky;top:0;z-index:3}}
#sport-b .cap div{line-height:1.3}
#sport-b .court{--l:linear-gradient(#fff,#fff);background:var(--l) 5.700% 0/2px 100% no-repeat,var(--l) 94.300% 0/2px 100% no-repeat,var(--l) 35.200% 0/2px 100% no-repeat,var(--l) 64.800% 0/2px 100% no-repeat,var(--l) 0 7.500%/100% 2px no-repeat,var(--l) 0 92.500%/100% 2px no-repeat,var(--l) 0 50%/35.200% 2px no-repeat,var(--l) 100% 50%/35.200% 2px no-repeat,var(--court)}
#sport-b .half{padding:18px 8px 20px;align-content:end}
#sport-b .half span{white-space:normal;text-align:center;line-height:1.2;font-size:16px;padding:3px 9px;overflow-wrap:anywhere}
#sport-b .court::after{top:-5px}
#sport-b .half span[data-g]{background:var(--g);color:var(--dark)}
#sport-b .half .tbd{white-space:normal;text-align:center;font-size:15px;line-height:1.25;padding:3px 10px}
.strip{grid-column:1/-1;display:flex;flex-wrap:wrap;align-items:center;gap:6px 14px;background:var(--deep);padding:10px 16px;border-radius:6px;min-height:52px}
.strip b{font-weight:600}.strip span{color:var(--soft)}
.strip button{margin-left:auto;background:var(--ball);color:var(--dark);border-color:var(--ball)}
#sport-b .final .cap h3{font-size:24px}#sport-b .final:not(.gold) .cap h3{color:#fff}#sport-b .final:not(.gold) .court{border-color:#fff}
#podium{grid-column:1/-1;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));align-items:end;gap:6px;max-width:760px;width:100%;margin:20px auto 0;text-align:center}
#podium div{display:grid;align-content:end;gap:8px;font-weight:600;font-size:18px;overflow-wrap:anywhere;line-height:1.25}
#podium b{display:grid;place-items:center;font:700 44px/1 "Barlow Condensed","Arial Narrow",sans-serif;background:#fff;color:var(--dark);height:84px}
#podium div:nth-child(2){font-size:22px}#podium div:nth-child(2) b{height:128px;background:var(--ball);font-size:64px}
#podium div:nth-child(3) b{height:60px}
</style>
<header><h1>Badmintonový turnaj</h1><p id="statusB" class="st" aria-live="polite">Zadej první výsledek</p></header>
<details id="manage"><summary>Správa dvojic · <span id="counts"></span></summary>
<p>Po odebrání se rozpis i tabulky přepočítají. Výsledky ostatních dvojic zůstanou uložené. V každé skupině musí zůstat alespoň dvě dvojice.</p>
<div id="roster"></div></details>
<style>
#manage{background:var(--deep);padding:14px 16px;margin:12px 0;border-radius:8px}
#manage summary{cursor:pointer;font-weight:600}
#counts,#manage p{color:var(--soft)}
#roster{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,290px),1fr));gap:16px}
#roster section>div{display:flex;align-items:center;justify-content:space-between;gap:6px;border-top:1px solid #ffffff30;padding:6px 0;overflow-wrap:anywhere}
#roster button{flex:none;padding:6px 10px}
#roster button:disabled{opacity:.45;cursor:default}
#roster .out span{text-decoration:line-through;opacity:.65}
</style>
<div class="gwrap">
<section class="groups" id="groups" aria-label="Tabulky skupin"></section>
<section class="sec" aria-labelledby="sech"><h3 id="sech">Nejlepší druhé místo</h3>
<table><colgroup><col class="c-r"><col><col class="c-x"><col class="c-x"><col class="c-x"></colgroup>
<thead><tr><th><span class="vh">Skupina</span></th><th>Dvojice</th><th>Výhry</th><th>Rozdíl na zápas</th><th>Míče na zápas</th></tr></thead><tbody id="secs"></tbody></table></section>
</div>
<p class="note">Jména dvojic přepíšeš kliknutím přímo v tabulce. Výhra je za 2 body, prohra za 0. Při rovnosti rozhoduje rozdíl skóre, vzájemný zápas, získané míče a nakonec los. Do semifinále jdou vítězové skupin a nejlepší druhá dvojice, dvojice ze stejné skupiny se v něm nepotkají.</p>
<section class="games" aria-labelledby="ghb">
<div class="bar"><h2 id="ghb">Zápasy</h2><button id="clearB" type="button">Smazat výsledky</button></div>
<div id="courtsB" class="grid"></div>
</section>
<p style="margin:28px 0 0"><button id="copyB" type="button">Kopírovat tabulky</button></p>
</div>
<p class="note" id="save" aria-live="polite">Výsledky se ukládají průběžně.</p>
</div>
<div id="toast" role="status" hidden><span></span><button type="button">Vrátit</button></div>

<script>
{
const $=i=>document.getElementById(i), KEY='volejbal-turnaj-v1';
// rozpis: [číslo v id, tým, tým, čas]; id se nemění, aby uložené výsledky zůstaly u stejné dvojice
const PLAN=[[1,0,1,'8:45–9:10'],[5,0,3,'9:10–9:35'],[4,1,3,'9:35–10:00'],[3,0,2,'10:05–10:30'],[6,1,2,'10:35–11:00'],[2,2,3,'11:05–11:30']];
const PAUSES={3:['10:00–10:05','Přestávka'],4:['10:30–10:35','Přestávka'],5:['11:00–11:05','Přestávka'],6:['11:30–11:40','Vyhodnocení tabulky a odpočinek']};
const FIN={id:'finale',t:'11:40–12:20'};
const GAMES=[1,2].flatMap(r=>PLAN.map(([k,a,b,t],i)=>({id:`z${r}-${k}`,r,n:(r-1)*6+i+1,t:r==1?t:'',a:r==1?a:b,b:r==1?b:a})));
const ALL=[...GAMES,FIN];
// badminton: [skupina, dvojice, dvojice]; dva kurty vedle sebe v každém čase
// Čísla dvojic jsou trvalá, aby se výsledky po změně soupisky nepřesunuly.
const roster={A:[0,1,2],B:[4,5,6,7],C:[8,9,10]};
const possible=Object.entries(roster).flatMap(([k,ids])=>ids.flatMap((a,j)=>
  ids.slice(j+1).map(b=>({k,a,b,id:'b-'+(a+1)+'-'+(b+1)}))));
let GR={},BG=[],BALL=[],signature=null;
function removedList(value){
  const out=[];
  for(const ids of Object.values(roster)){
    if(Array.isArray(value))out.push(...ids.filter(i=>value.includes(i)).slice(0,ids.length-2));
  }
  return out;
}
const KO=[{id:'b-sf1',t:'13:55–14:10',h:1,l:'Semifinále 1',tbd:['Vítěz skupiny','Nejlepší druhé místo']},{id:'b-sf2',t:'13:55–14:10',h:2,l:'Semifinále 2',tbd:['Vítěz skupiny','Vítěz skupiny']},
{id:'b-fin',t:'14:15–14:30',h:1,l:'Finále',gold:1,tbd:['Vítěz semifinále 1','Vítěz semifinále 2']},{id:'b-3',t:'14:15–14:30',h:2,l:'O 3. místo',tbd:['Poražený semifinále 1','Poražený semifinále 2']}];
const allBad=[...possible,...KO];
const OPTS={rounds:[[1,'jednou'],[2,'dvakrát']],win:[[1,'1'],[2,'2'],[3,'3']],loss:[[0,'0'],[1,'1']]};
// stav: nastavení a výsledky podle id zápasu
const st={cfg:{names:['','','',''],rounds:1,win:2,loss:0},bad:{removed:[],names:Array(11).fill(''),lot:null},res:{}};

// ---- výpočet ----
const num=v=>Number.isInteger(v)&&v>=0&&v<=999?v:null;
const team=v=>Number.isInteger(v)&&v>=0&&v<11?v:null;
// u finále se ukládá i to, které týmy (ta, tb) skóre uhrály
const cleanRes=d=>({a:num(d?.a),b:num(d?.b),...(d&&'ta'in d?{ta:team(d.ta),tb:team(d.tb)}:{})});
const cleanBad=d=>({removed:removedList(d?.removed),names:Array.from({length:11},(_,i)=>String(d?.names?.[i]??'').slice(0,30)),lot:Array.isArray(d?.lot)&&d.lot.length===11&&d.lot.every(Number.isFinite)?[...d.lot]:null});
function cleanCfg(d){
  const pick=(k,f)=>OPTS[k].some(o=>o[0]===d?.[k])?d[k]:f;
  return{names:[0,1,2,3].map(i=>String(d?.names?.[i]??'').slice(0,24)),rounds:pick('rounds',1),win:pick('win',2),loss:pick('loss',0)};
}
const name=i=>st.cfg.names[i].trim()||'Tým '+(i+1);
const games=()=>GAMES.filter(g=>g.r<=st.cfg.rounds);
const get=g=>st.res[g.id]||{a:null,b:null};
const done=g=>{const{a,b}=get(g);return a!==null&&b!==null&&a!==b};
function table(){
  const t=[0,1,2,3].map(i=>({i,z:0,v:0,p:0,f:0,s:0,b:0}));
  const add=(x,f,s)=>{x.z++;x.f+=f;x.s+=s;if(f>s){x.v++;x.b+=st.cfg.win}else{x.p++;x.b+=st.cfg.loss}};
  for(const g of games())if(done(g)){const r=get(g);add(t[g.a],r.a,r.b);add(t[g.b],r.b,r.a)}
  const cmp=(x,y)=>y.b-x.b||(y.f-y.s)-(x.f-x.s)||y.f-x.f;
  // vzájemné zápasy: kladné číslo = lepší je y
  const mutual=(x,y)=>{let w=0,d=0;for(const g of games())if(done(g)&&[g.a,g.b].includes(x.i)&&[g.a,g.b].includes(y.i)){const r=get(g),k=(r.b-r.a)*(g.a===x.i?1:-1);w+=Math.sign(k);d+=k}return w||d};
  t.sort((x,y)=>cmp(x,y)||x.i-y.i);
  for(let i=0;i<4;){let j=i+1;while(j<4&&!cmp(t[i],t[j]))j++;
    let split=false;
    if(j-i===2){const m=mutual(t[i],t[i+1]);if(m>0)[t[i],t[i+1]]=[t[i+1],t[i]];split=m!==0}
    for(let k=i;k<j;k++)t[k].rank=split?k+1:i+1;
    i=j}
  return t;
}

// finalisté: null = ještě se neví; pick = úplná shoda o postup, vybírá se ručně
function finale(t=table()){
  const f={a:null,b:null,ta:null,tb:null,pick:{a:null,b:null}};
  if(!games().every(done))return f;
  const o=st.res.finale||{};
  if(t[1].rank===t[2].rank){ // shoda přes hranici postupu
    const tied=t.filter(x=>x.rank===t[1].rank).map(x=>x.i),sure=t[0].rank<t[1].rank;
    const old=[o.ta,o.tb].filter(x=>tied.includes(x));
    if(sure){f.ta=t[0].i;f.pick.b=tied;f.tb=old[0]??null}
    else{f.pick.a=f.pick.b=tied;f.ta=tied.includes(o.ta)?o.ta:null;f.tb=tied.includes(o.tb)&&o.tb!==f.ta?o.tb:null}
  }else{f.ta=t[0].i;f.tb=t[1].i}
  if(f.ta!==null&&f.tb!==null){ // skóre platí jen pro stejnou dvojici
    if(o.ta===f.ta&&o.tb===f.tb){f.a=o.a;f.b=o.b}else if(o.ta===f.tb&&o.tb===f.ta){f.a=o.b;f.b=o.a}}
  return f}
const win=f=>f.a!==null&&f.b!==null&&f.a!==f.b?(f.a>f.b?f.ta:f.tb):null;

// ---- vykreslení ----
const rows=[0,1,2,3].map(i=>{
  const tr=document.createElement('tr');
  tr.innerHTML='<td class="num"></td><td><input id="team'+(i+1)+'" maxlength="24" autocomplete="off" spellcheck="false" aria-label="Jméno týmu '+(i+1)+'" placeholder="Tým '+(i+1)+'"></td>'+'<td></td>'.repeat(5)+'<td class="num"></td>';
  $('rows').append(tr);return tr});
const cards={};
const half=(id,s,x='')=>`<label class="half" data-s="${s}"><span></span>${x}<input id="${id}-${s}" inputmode="numeric" autocomplete="off" maxlength="3" placeholder="–"></label>`;
const cap=(h)=>`<div class="cap"><div>${h}<span class="msg"></span><span class="vh"></span></div><button type="button" class="x" hidden>Smazat</button></div>`;
function wire(g,write){
  cards[g.id].querySelector('.x').onclick=()=>wipe([g],'Výsledek smazán');
  for(const s of['a','b']){
    const inp=$(g.id+'-'+s);let tm=0;
    const commit=()=>{clearTimeout(tm);tm=0;render();push(g.id)};
    inp.oninput=()=>{inp.value=inp.value.replace(/\D/g,'');
      (sides[g.id]??=new Set).add(s);write(s,inp.value===''?null:+inp.value);touch(g.id);
      clearTimeout(tm);tm=setTimeout(commit,600)};
    inp.onblur=()=>tm?commit():render();
    inp.onfocus=()=>inp.select();
    inp.onkeydown=e=>{if(e.key!=='Enter')return;e.preventDefault();if(tm)commit();
      const all=[...inp.closest('.grid').querySelectorAll('article:not([hidden]) input:enabled')],n=all[all.indexOf(inp)+1];
      n?n.focus():inp.blur()};
  }
}
for(const g of GAMES){
  const el=document.createElement('article');
  el.innerHTML=cap(g.t?`<b>${g.t}</b> `:'')+`<div class="court">${half(g.id,'a')}${half(g.id,'b')}</div>`;
  $('courts').append(el);cards[g.id]=el;
  if(PAUSES[g.n]){const p=document.createElement('div');p.className='pause';p.id='pauza-'+g.n;p.innerHTML=`<b>${PAUSES[g.n][0]}</b><span>${PAUSES[g.n][1]}</span>`;$('courts').append(p)}
  wire(g,(s,v)=>st.res[g.id]={...get(g),[s]:v});
}
{ const el=document.createElement('article'),sel=s=>`<select id="finale-t${s}" aria-label="Finalista ${s==='a'?1:2}" hidden></select>`;
  el.className='final';
  el.innerHTML=cap(`<h3>Finále</h3><b>${FIN.t}</b> `)+`<div class="court">${half('finale','a',sel('a'))}${half('finale','b',sel('b'))}</div>`;
  $('courts').append(el);cards.finale=el;
  const keep=ch=>{const{a,b,ta,tb}=finale();st.res.finale={a,b,ta,tb,...ch}};
  wire(FIN,(s,v)=>keep({[s]:v}));
  for(const s of['a','b'])$('finale-t'+s).onchange=e=>{keep({a:null,b:null,['t'+s]:e.target.value===''?null:+e.target.value});touch('finale');render();push('finale')};
}
for(const k in OPTS){
  $('s-'+k).innerHTML=OPTS[k].map(([v,l])=>`<label><input type="radio" name="${k}" id="${k}-${v}" value="${v}"><span>${l}</span></label>`).join('');
  $('s-'+k).onchange=e=>{st.cfg[k]=+e.target.value;touch('nastaveni');render();push('nastaveni')};
}
rows.forEach((tr,i)=>{const inp=tr.querySelector('input');let tm;
  const commit=()=>{clearTimeout(tm);tm=0;push('nastaveni')};
  inp.oninput=()=>{st.cfg.names[i]=inp.value;touch('nastaveni');render();clearTimeout(tm);tm=setTimeout(commit,700)};
  inp.onblur=()=>{if(tm)commit()};
  inp.onkeydown=e=>{if(e.key==='Enter')inp.blur()}});

const put=(el,v)=>{if(document.activeElement!==el&&el.value!==v)el.value=v};
// přerovná řádky tabulky, s plynulým přesunem
function place(tb,trs){
  if(trs.every((x,i)=>tb.children[i]===x))return;
  const was=trs.map(x=>x.getBoundingClientRect().top),act=document.activeElement,first=!tb.dataset.on;
  tb.append(...trs);tb.dataset.on=1;
  if(act&&tb.contains(act)&&document.activeElement!==act)act.focus();
  if(!first&&!matchMedia('(prefers-reduced-motion:reduce)').matches)trs.forEach((x,i)=>{const d=was[i]-x.getBoundingClientRect().top;if(d)x.animate([{transform:`translateY(${d}px)`},{transform:'none'}],{duration:380,easing:'ease-out'})})}
const signed=d=>d>0?'+'+d:d<0?'−'+-d:'0';
function render(){
  const t=table(),gs=games(),n=gs.filter(done).length;
  place($('rows'),t.map(x=>rows[x.i]));
  for(const x of t){const tr=rows[x.i],c=tr.cells,d=x.f-x.s;
    tr.className=n&&x.rank===1?'lead':'';
    [n?x.rank+'.':'–',,x.z,x.v,x.p,x.f+':'+x.s,signed(d),x.b].forEach((v,k)=>{if(k!==1)c[k].textContent=v});
    put(c[1].firstChild,st.cfg.names[x.i])}
  for(const g of GAMES){const el=cards[g.id],r=get(g),ok=done(g);
    el.hidden=g.r>st.cfg.rounds;
    for(const s of['a','b']){const h=el.querySelector(`[data-s=${s}]`),inp=h.lastChild;
      h.firstChild.textContent=name(g[s]);
      inp.setAttribute('aria-label',`Zápas ${g.n}, míče týmu ${name(g[s])}`);
      put(inp,r[s]===null?'':String(r[s]));
      h.classList.toggle('win',ok&&r[s]>r[s==='a'?'b':'a'])}
    const some=r.a!==null||r.b!==null;
    el.querySelector('.msg').textContent=ok||!some?'Zápas '+g.n:r.a===r.b?'Remíza se nepočítá':'Chybí druhé skóre';
    el.querySelector('.cap .vh').textContent=ok?', vyhrává '+name(r.a>r.b?g.a:g.b):'';
    el.querySelector('.x').hidden=!some}
  $('pauza-6').hidden=cards.finale.querySelector('.cap b').hidden=st.cfg.rounds>1;
  const f=finale(t),w=win(f),set=f.ta!==null&&f.tb!==null,ce=cards.finale;
  for(const s of['a','b']){const h=ce.querySelector(`[data-s=${s}]`),i=f['t'+s],o=f['t'+(s==='a'?'b':'a')],sel=$('finale-t'+s),inp=$('finale-'+s),p=f.pick[s];
    h.firstChild.textContent=i===null?(s==='a'?'1. z tabulky':'2. z tabulky'):name(i);
    h.firstChild.hidden=!!p;sel.hidden=!p;
    if(p){sel.replaceChildren(new Option('Vyber tým',''),...p.filter(x=>x!==o).map(x=>new Option(name(x),x)));sel.value=i===null?'':i}
    inp.disabled=!set;inp.setAttribute('aria-label','Finále, skóre týmu '+h.firstChild.textContent);
    put(inp,f[s]===null?'':String(f[s]));
    h.classList.toggle('win',w!==null&&w===i)}
  ce.querySelector('.msg').textContent=f.pick.b&&!set?'Úplná shoda o postup, vyber finalisty':!set?'Týmy se doplní po všech zápasech':f.a===null&&f.b===null?'':f.a===null||f.b===null?'Chybí druhé skóre':w===null?'Remíza se nepočítá':'Vyhrává '+name(w);
  ce.querySelector('.x').hidden=f.a===null&&f.b===null;
  for(const k in OPTS)$(k+'-'+st.cfg[k]).checked=true;
  $('clear').hidden=!ALL.some(g=>get(g).a!==null||get(g).b!==null);
  $('status').textContent=w!==null?'Vítěz turnaje: '+name(w):set?`Finále: ${name(f.ta)} a ${name(f.tb)}`:!n?'Zadej první výsledek':`Odehráno ${n} z ${gs.length} zápasů`;
  renderB();
}

// ---- badminton: výpočet ----
const bname=i=>st.bad.names[i].trim()||'Dvojice '+(i+1);
// postupně dělí seznam podle kritérií; co zůstane pohromadě, je úplná shoda
function chain(list,keys){
  if(list.length<2||!keys.length)return[list];
  const k=keys[0](list),m=list.map(x=>[x,k(x)]).sort((p,q)=>Math.abs(q[1]-p[1])<1e-9?0:q[1]-p[1]),out=[];
  m.forEach(([x,v],i)=>i&&Math.abs(v-m[i-1][1])<1e-9?out.at(-1).push(x):out.push([x]));
  return out.flatMap(p=>chain(p,keys.slice(1)))}
const bound=(id,ta,tb)=>{const o=st.res[id]||{},f={ta,tb,a:null,b:null};
  if(ta!==null&&tb!==null){if(o.ta===ta&&o.tb===tb){f.a=o.a;f.b=o.b}else if(o.ta===tb&&o.tb===ta){f.a=o.b;f.b=o.a}}return f};
const lose=f=>{const w=win(f);return w===null?null:w===f.ta?f.tb:f.ta};
function badm(){
  const S=Array.from({length:11},(_,i)=>({i,z:0,v:0,p:0,f:0,s:0,b:0})),lot=st.bad.lot,last=lot?[()=>x=>lot[x.i]]:[];
  const add=(x,f,s)=>{x.z++;x.f+=f;x.s+=s;if(f>s){x.v++;x.b+=2}else x.p++};
  const won=BG.filter(done).map(g=>{const r=get(g);add(S[g.a],r.a,r.b);add(S[g.b],r.b,r.a);return r.a>r.b?[g.a,g.b]:[g.b,g.a]});
  const mutual=l=>x=>won.filter(([w,o])=>w===x.i&&l.some(y=>y.i===o)).length;
  const groups=Object.entries(GR).map(([k,ids])=>{
    const tiers=chain(ids.map(i=>S[i]),[()=>x=>x.b,()=>x=>x.f-x.s,mutual,()=>x=>x.f,...last]);
    let q=1;for(const p of tiers){for(const x of p)x.rank=q;q+=p.length}
    const l=tiers.flat(),g=BG.filter(m=>m.k===k),n=g.filter(done).length;
    return{k,l,n,full:n===g.length,tie:l[0].rank===l[1].rank||l[1].rank===l[2]?.rank}});
  const per=h=>()=>x=>x.z?h(x)/x.z:0,rate=[per(x=>x.v),per(x=>x.f-x.s),per(x=>x.f),...last];
  const pick=n=>chain(groups.map(g=>({...g.l[n],k:g.k,n:g.n})),rate);
  const st2=pick(1),full=groups.every(g=>g.full),tie=full&&(groups.some(g=>g.tie)||st2[0].length>1);
  const p=[null,null,null,null];
  if(full&&!tie){const x=st2[0][0],w=pick(0).flat(),o=w.find(y=>y.k!==x.k),rest=w.filter(y=>y!==o);
    p[0]=o.i;p[1]=x.i;p[2]=rest[0].i;p[3]=rest[1].i}
  const s1=bound('b-sf1',p[0],p[1]),s2=bound('b-sf2',p[2],p[3]);
  return{groups,seconds:st2.flat(),full,tie,n:won.length,ko:{'b-sf1':s1,'b-sf2':s2,'b-fin':bound('b-fin',win(s1),win(s2)),'b-3':bound('b-3',lose(s1),lose(s2))}}}

// ---- badminton: vykreslení ----
const grpOf=i=>i<4?'A':i<8?'B':'C',brows=[];
const controls=[];
for(const k in roster){
  const block=document.createElement('section');
  block.innerHTML='<h3>Skupina '+k+'</h3>';
  $('roster').append(block);
  for(const i of roster[k]){
    const row=document.createElement('div'),label=document.createElement('span'),btn=document.createElement('button');
    btn.type='button';btn.onclick=()=>toggleTeam(i,k);
    row.append(label,btn);block.append(row);controls.push({i,k,row,label,btn});
  }
  const el=document.createElement('div');el.className='grp';el.dataset.g=k;
  el.innerHTML=`<h3>Skupina ${k}</h3><table><colgroup><col class="c-r"><col><col class="c-s"><col class="c-s"><col class="c-s"><col class="c-k"><col class="c-d"><col class="c-b"></colgroup><thead><tr><th><span class="vh">Pořadí</span></th><th>Dvojice</th><th title="Zápasy">Z</th><th title="Výhry">V</th><th title="Prohry">P</th><th>Skóre</th><th title="Rozdíl skóre">+/−</th><th title="Body">B</th></tr></thead><tbody id="rows-${k}"></tbody></table>`;
  $('groups').append(el);
  for(const i of roster[k]){
    const tr=document.createElement('tr');
    tr.innerHTML=`<td class="num"></td><td><input id="pair${i+1}" maxlength="30" autocomplete="off" spellcheck="false" aria-label="Jména dvojice ${i+1}" placeholder="Dvojice ${i+1}"></td>${'<td></td>'.repeat(5)}<td class="num"></td>`;
    $('rows-'+k).append(tr);brows[i]=tr;
    const inp=tr.querySelector('input');let tm;
    const commit=()=>{clearTimeout(tm);tm=0;push('b-nastaveni')};
    inp.oninput=()=>{st.bad.names[i]=inp.value;touch('b-nastaveni');renderB();clearTimeout(tm);tm=setTimeout(commit,700)};
    inp.onblur=()=>{if(tm)commit()};
    inp.onkeydown=e=>{if(e.key==='Enter')inp.blur()}}
}
$('secs').innerHTML='<tr><td><span class="chip"></span></td><td></td><td></td><td></td><td></td></tr>'.repeat(3);
{ const put=(tag,cls,html)=>{const e=document.createElement(tag);e.className=cls;e.innerHTML=html;$('courtsB').append(e);return e};
  const ko=g=>{cards[g.id]=put('article','final'+(g.gold?' gold':''),cap(`<h3>${g.l}</h3><b>${g.t}</b> `)+`<div class="court">${half(g.id,'a')}${half(g.id,'b')}</div>`);
    wire(g,(s,v)=>{const{a,b,ta,tb}=badm().ko[g.id];st.res[g.id]={a,b,ta,tb,[s]:v}})};
  for(const g of possible){cards[g.id]=put('article','',cap(`<b>${g.t}</b><br>`)+`<div class="court">${half(g.id,'a')}${half(g.id,'b')}</div>`);
    wire(g,(s,v)=>st.res[g.id]={...get(g),[s]:v})}
  put('div','strip','<b></b><span>Rezerva a odpočinek před semifinále</span>').id='reserve';
  put('div','strip','<b>13:50–13:55</b><span id="evalB"></span><button type="button" id="lot">Losovat</button>');
  ko(KO[0]);ko(KO[1]);put('div','strip','<b>14:10–14:15</b><span>Přestávka</span>');ko(KO[2]);ko(KO[3]);
  put('div','','<div><span></span><b>2</b></div><div><span></span><b>1</b></div><div><span></span><b>3</b></div>').id='podium';
}
$('lot').onclick=()=>{st.bad.lot=Array.from({length:11},()=>Math.random());touch('b-nastaveni');render();push('b-nastaveni');toast('Vylosováno, postupující jsou doplnění')};
function toggleTeam(i,k){
  const off=st.bad.removed.includes(i);
  if(!off&&GR[k].length<=2)return;
  if(!off&&!confirm('Odebrat ze skupiny '+k+' dvojici „'+bname(i)+'“? Její zápasy se přestanou počítat. Při obnovení se vrátí i jejich skóre.'))return;
  st.bad.removed=removedList(off?st.bad.removed.filter(n=>n!==i):[...st.bad.removed,i]);
  st.bad.lot=null;
  touch('b-nastaveni');renderB();push('b-nastaveni');
  toast(off?'Dvojice obnovena. Rozpis je aktualizovaný.':'Dvojice odebrána. Rozpis je aktualizovaný.');
}
function schedule(){
  const key=st.bad.removed.join(',');
  if(key===signature)return;
  signature=key;
  for(const [k,ids] of Object.entries(roster)){
    GR[k]=ids.filter(i=>!st.bad.removed.includes(i));
    $('rows-'+k).replaceChildren(...GR[k].map(i=>brows[i]));
  }
  for(const g of possible)cards[g.id].remove();
  $('courtsB').querySelectorAll('.pause').forEach(e=>e.remove());
  // Střídat A+C s koly B. Pro čtyři dvojice hrají současně dvě disjunktní utkání.
  const rounds=k=>{
    const ids=GR[k],pairs=possible.filter(g=>g.k===k&&ids.includes(g.a)&&ids.includes(g.b));
    if(ids.length<4)return pairs.map(g=>[g]);
    return [0,1,2].map(j=>[pairs[j],pairs[5-j]]);
  };
  const A=rounds('A'),B=rounds('B'),C=rounds('C'),slots=[];
  for(let j=0;j<3;j++){
    const ac=[...(A[j]||[]),...(C[j]||[])];
    if(ac.length)slots.push(ac);
    if(B[j])slots.push(B[j]);
  }
  const time=j=>{const m=750+j*10;return Math.floor(m/60)+':'+String(m%60).padStart(2,'0')};
  slots.forEach((slot,j)=>{
    const t=time(j)+'–'+time(j+1);
    slot.forEach((g,h)=>{
      g.t=t;g.h=h+1;
      cards[g.id].querySelector('.cap b').textContent=t;
      $('reserve').before(cards[g.id]);
    });
    if(slot.length===1){
      const free=document.createElement('div');free.className='pause';
      free.innerHTML='<b>'+t+'</b><span>Hřiště 2 je volné</span>';$('reserve').before(free);
    }
  });
  $('reserve').firstChild.textContent=time(slots.length)+'–13:50';
  BG=slots.flat();BALL=[...BG,...KO];
  $('counts').textContent=Object.entries(GR).map(([k,ids])=>k+' ('+ids.length+')').join(' · ');
}
function renderB(){
  schedule();
  for(const {i,k,row,label,btn} of controls){
    const active=GR[k].includes(i);
    row.classList.toggle('out',!active);
    label.textContent=bname(i);
    btn.textContent=active?'Odebrat':'Obnovit';
    btn.setAttribute('aria-label',btn.textContent+' – '+bname(i));
    btn.disabled=active&&GR[k].length<=2;
  }
  const B=badm(),dec=v=>(Math.round(v*10)/10).toLocaleString('cs');
  for(const g of B.groups){place($('rows-'+g.k),g.l.map(x=>brows[x.i]));
    for(const x of g.l){const tr=brows[x.i],c=tr.cells;tr.className=g.n&&x.rank===1?'lead':'';
      [g.n?x.rank+'.':'–',,x.z,x.v,x.p,x.f+':'+x.s,signed(x.f-x.s),x.b].forEach((v,k)=>{if(k!==1)c[k].textContent=v});
      put(c[1].firstChild,st.bad.names[x.i])}}
  B.seconds.forEach((x,i)=>{const tr=$('secs').rows[i],c=tr.cells,on=x.n>0,d=x.z?(x.f-x.s)/x.z:0;
    tr.className=B.full&&!B.tie&&i===0?'lead':'';
    c[0].firstChild.dataset.g=c[0].firstChild.textContent=x.k;
    [on?bname(x.i):'zatím nikdo',x.z?Math.round(x.v/x.z*100)+' %':'–',x.z?(d>0?'+':d<0?'−':'')+dec(Math.abs(d)):'–',x.z?dec(x.f/x.z):'–'].forEach((v,k)=>c[k+1].textContent=v)});
  const label=(h,i,tbd)=>{const e=h.firstChild;e.textContent=i===null?tbd:bname(i);e.className=i===null?'tbd':'';if(i===null)delete e.dataset.g;else e.dataset.g=grpOf(i)};
  for(const g of BALL){const el=cards[g.id],f=g.k?{...get(g),ta:g.a,tb:g.b}:B.ko[g.id],w=win(f),set=f.ta!==null&&f.tb!==null,some=f.a!==null||f.b!==null;
    ['a','b'].forEach((s,q)=>{const h=el.querySelector(`[data-s=${s}]`),inp=h.lastChild;
      label(h,f['t'+s],g.tbd?.[q]);inp.disabled=!set;
      inp.setAttribute('aria-label',`${g.l||'Zápas '+g.t}, skóre: ${h.firstChild.textContent}`);
      put(inp,f[s]===null?'':String(f[s]));h.classList.toggle('win',w!==null&&w===f['t'+s])});
    el.querySelector('.msg').textContent=some&&w===null?(f.a===f.b?'Remíza se nepočítá':'Chybí druhé skóre'):g.k?`Hřiště ${g.h}, sk. ${g.k}`:'Hřiště '+g.h;
    el.querySelector('.cap .vh').textContent=w!==null?', vyhrává '+bname(w):'';
    el.querySelector('.x').hidden=!some}
  $('lot').hidden=!B.tie;
  $('evalB').textContent=B.tie?'Úplná shoda o postup, rozhodne los':'Vyhodnocení skupin a určení postupujících';
  const F=B.ko['b-fin'],w=win(F),third=win(B.ko['b-3']);
  $('podium').hidden=w===null;
  if(w!==null)[lose(F),w,third].forEach((i,q)=>$('podium').children[q].firstChild.textContent=i===null?'Ještě se hraje':bname(i));
  $('clearB').hidden=!allBad.some(g=>get(g).a!==null||get(g).b!==null);
  $('statusB').textContent=w!==null?'Vítězové turnaje: '+bname(w):F.ta!==null&&F.tb!==null?`Finále: ${bname(F.ta)} proti ${bname(F.tb)}`:B.tie?'Skupiny dohrané, zbývá los':B.full?'Skupiny dohrané, hraje se semifinále':!B.n?BG.length+' zápasů ve skupinách · 2 hřiště':`Odehráno ${B.n} z ${BG.length} zápasů ve skupinách`;
}

// ---- mazání s možností vrátit ----
let undo=null,toastT;
function toast(msg,fn){
  undo=fn;$('toast').firstChild.textContent=msg;$('toast').lastChild.hidden=!fn;$('toast').hidden=false;
  clearTimeout(toastT);toastT=setTimeout(()=>$('toast').hidden=true,fn?8000:2500)}
$('toast').lastChild.onclick=()=>{undo?.();$('toast').hidden=true};
function wipe(gs,msg,also){
  const old=gs.filter(g=>get(g).a!==null||get(g).b!==null).map(g=>[g.id,get(g)]);
  const write=f=>{for(const[id,r]of old){st.res[id]=f(r);delete sides[id];touch(id)}render();for(const[id]of old)push(id)};
  also?.(true);write(()=>({a:null,b:null}));toast(msg,()=>{also?.(false);write(r=>r)})}
$('clear').onclick=()=>wipe(ALL,'Všechny výsledky smazány');
$('clearB').onclick=()=>{const lot=st.bad.lot;wipe(allBad,'Všechny výsledky smazány',lot&&(off=>{st.bad.lot=off?null:lot;touch('b-nastaveni');push('b-nastaveni')}))};
const copy=async txt=>{try{await navigator.clipboard.writeText(txt);toast('Tabulka zkopírována')}catch{toast('Kopírování prohlížeč nepovolil')}};
$('copyB').onclick=()=>{const B=badm(),F=B.ko['b-fin'],w=win(F),l=[];
  for(const g of B.groups)l.push(['Skupina '+g.k],['Pořadí','Dvojice','Zápasy','Výhry','Prohry','Skóre','Rozdíl','Body'],...g.l.map(x=>[g.n?x.rank+'.':'–',bname(x.i),x.z,x.v,x.p,x.f+':'+x.s,x.f-x.s,x.b]),[]);
  if(w!==null){const t=win(B.ko['b-3']);l.push(['Konečné pořadí'],['1.',bname(w)],['2.',bname(lose(F))]);if(t!==null)l.push(['3.',bname(t)])}
  copy(l.map(r=>r.join('\t')).join('\n'))};
$('copy').onclick=()=>{
  const n=games().some(done),f=finale(),txt=[['Pořadí','Tým','Zápasy','Výhry','Prohry','Skóre','Rozdíl','Body'],...table().map(x=>[n?x.rank+'.':'–',name(x.i),x.z,x.v,x.p,x.f+':'+x.s,x.f-x.s,x.b]),...(win(f)!==null?[[],['Finále',name(f.ta)+' – '+name(f.tb),f.a+':'+f.b]]:[])].map(r=>r.join('\t')).join('\n');
  copy(txt)};

// ---- ukládání ----
const dirty=new Set(),busy=new Set(),sides={};let db=null,ready=false,cloud=false; // sides: která strana skóre se tu právě píše
function net(){
  if(!cloud)return;
  const e=$('net').firstChild,n=dirty.size,on=navigator.onLine&&ready;
  e.className=!on?'off':n?'wait':'';
  e.textContent=on?(n?'Ukládám…':'Uloženo, všichni vidí totéž'):n?'Bez spojení, změny se odešlou později':'Bez spojení s databází'}
addEventListener('online',net);addEventListener('offline',net);
const local=()=>{try{localStorage.setItem(KEY,JSON.stringify({...st,dirty:[...dirty]}))}catch{}};
const touch=id=>{dirty.add(id);local();net()};
const body=id=>id==='b-nastaveni'?{removed:[...st.bad.removed],names:[...st.bad.names],lot:st.bad.lot&&[...st.bad.lot]}:id==='nastaveni'?{...st.cfg,names:[...st.cfg.names]}:{...(st.res[id]||{a:null,b:null})};
const info=t=>$('save').textContent=t;
const OFF='Výsledky se teď ukládají jen v tomto prohlížeči.';

// ---- přihlášení a společná databáze (Firebase), jen mimo Claude ----
const MAIL='turnaj@example.com',SDK='https://www.gstatic.com/firebasejs/13.4.0/firebase-';
// na velikosti písmen, háčcích, čárkách a mezerách nezáleží
const plain=s=>s.normalize('NFD').toLowerCase().replace(/[^a-z]/g,'');
const gate=(msg,on)=>{$('gmsg').textContent=msg;$('heslo').disabled=$('enter').disabled=!on};
const load=src=>new Promise((ok,no)=>{const e=document.createElement('script');e.src=src;e.onload=ok;e.onerror=()=>no(Error('net'));document.head.append(e)});
async function firebaseDb(){
  if(location.protocol==='file:')return null;
  let cfg={};
  try{const r=await fetch('config.js',{cache:'no-store'});
    if(r.ok)for(const[,k,v]of(await r.text()).matchAll(/["']?(\w+)["']?\s*:\s*["']([^"']*)["']/g))cfg[k]=v;
    else if(r.status!==404)throw 0;
  }catch{gate('Nepodařilo se připojit. Zkontroluj internet a načti stránku znovu.');return null}
  if(!cfg.apiKey||!cfg.projectId){gate('Databáze ještě není nastavená. Doplň údaje z Firebase do souboru config.js.');return null}
  try{await load(SDK+'app-compat.js');await Promise.all([load(SDK+'auth-compat.js'),load(SDK+'firestore-compat.js')])}
  catch{gate('Nepodařilo se připojit. Zkontroluj internet a načti stránku znovu.');return null}
  firebase.initializeApp(cfg);
  const auth=firebase.auth();
  $('login').onsubmit=async e=>{e.preventDefault();
    const p=plain($('heslo').value);
    if(!p)return gate('Zadej heslo.',true);
    gate('Ověřuji…');
    try{await auth.signInWithEmailAndPassword(MAIL,p)}
    catch(x){const c=x?.code||'';
      gate(/credential|password|user-not-found/.test(c)?'Špatné heslo, zkus to znovu.':/network/.test(c)?'Není spojení s internetem.':/too-many/.test(c)?'Moc pokusů za sebou. Počkej chvíli a zkus to znovu.':'Přihlášení nefunguje, zkontroluj nastavení ve Firebase ('+c+').',true);
      $('heslo').select()}};
  $('logout').onclick=async()=>{if(dirty.size&&!$('logout').dataset.sure){$('logout').dataset.sure=1;return toast('Něco ještě není odeslané. Klikni znovu, jestli se chceš odhlásit.')}
    await auth.signOut();location.reload()};
  return new Promise(ok=>auth.onAuthStateChanged(u=>{
    if(!u){document.documentElement.classList.add('locked');gate('',true);$('heslo').focus();return}
    $('heslo').value='';cloud=true;$('net').hidden=false;net();document.documentElement.classList.remove('locked');
    ok(firebase.firestore())}))}
async function push(id,again){
  if(!ready||busy.has(id)||!dirty.has(id))return;
  busy.add(id);const sent=JSON.stringify(body(id));let ok=false;
  try{await db.doc('turnaj/'+id).set(JSON.parse(sent));ok=true;
    if(JSON.stringify(body(id))===sent){dirty.delete(id);delete sides[id]}
    local();net();info(cloud?'Výsledky se ukládají do společné databáze.':'Uloženo. Na jiném zařízení po otevření uvidíš stejné výsledky.')}
  catch(e){if(e?.code==='unavailable'&&!again)setTimeout(()=>push(id,true),1500+Math.random()*1500);else{const m='Změnu se nepodařilo uložit do společné databáze. Zůstává jen v tomto prohlížeči.';info(m);if(cloud)toast(m)}}
  busy.delete(id);
  if(ok&&dirty.has(id))push(id)}
try{const d=JSON.parse(localStorage.getItem(KEY)||'null');
  if(d){st.cfg=cleanCfg(d.cfg);st.bad=cleanBad(d.bad);for(const g of[...ALL,...allBad])if(d.res?.[g.id])st.res[g.id]=cleanRes(d.res[g.id]);
    for(const id of d.dirty||[])if(id==='nastaveni'||id==='b-nastaveni'||cards[id])dirty.add(id)}}catch{}
render();

// ---- přepínání sportů ----
function show(first){
  let v=location.hash.slice(1);
  if(v!=='volejbal'&&v!=='badminton'){v='volejbal';try{if(localStorage.getItem(KEY+'-sport')==='badminton')v='badminton'}catch{}}
  const b=v==='badminton';
  document.documentElement.dataset.sport=v;document.title=b?'Badmintonový turnaj':'Volejbalový turnaj';$('sport-v').hidden=b;$('sport-b').hidden=!b;
  for(const a of $('nav').children)a.hash==='#'+v?a.setAttribute('aria-current','page'):a.removeAttribute('aria-current');
  try{localStorage.setItem(KEY+'-sport',v)}catch{}
  if(first!==true)scrollTo(0,0)}
addEventListener('hashchange',show);show(true);
(async()=>{
  try{db=window.claude?.use?await window.claude.use('db'):await firebaseDb()}catch(e){console.error(e)}
  if(!db)return info(OFF);
  const tm=setTimeout(()=>info('Sdílená data zatím nejdou načíst. '+OFF),10000);
  db.collection('turnaj').onSnapshot(s=>{
    const fresh=!s.metadata.fromCache;
    if(!fresh&&s.empty)return;
    const got=new Map(s.docs.map(d=>[d.id,d.data()]));
    for(const g of[...ALL,...allBad])if(!dirty.has(g.id)&&(got.has(g.id)||fresh))st.res[g.id]=cleanRes(got.get(g.id));
    // někdo jiný mezitím dopsal druhou stranu téhož zápasu: převezmi ji
    for(const g of[...ALL,...allBad])if(dirty.has(g.id)&&sides[g.id]?.size===1&&got.has(g.id)){
      const o=sides[g.id].has('a')?'b':'a',r=cleanRes(got.get(g.id)),m=get(g);
      if(r.ta===m.ta&&r.tb===m.tb)st.res[g.id]={...m,[o]:r[o]}}
    if(!dirty.has('nastaveni')&&(got.has('nastaveni')||fresh))st.cfg=cleanCfg(got.get('nastaveni'));
    if(!dirty.has('b-nastaveni')&&(got.has('b-nastaveni')||fresh))st.bad=cleanBad(got.get('b-nastaveni'));
    render();local();
    if(fresh&&!ready){clearTimeout(tm);ready=true;info('Výsledky se ukládají průběžně.');for(const id of[...dirty])push(id)}
    net();
  },e=>{clearTimeout(tm);ready=false;net();info(OFF);if(cloud)toast(e?.code==='permission-denied'?'Databáze nepovolila přístup, zkontroluj pravidla ve Firebase':'Spojení s databází spadlo, načti stránku znovu')});
})();
addEventListener('claude:export',e=>{e.detail.setRows('#rows',table().map(x=>({Pořadí:x.rank,Tým:name(x.i),Zápasy:x.z,Výhry:x.v,Prohry:x.p,Skóre:x.f+':'+x.s,Rozdíl:x.f-x.s,Body:x.b})));
  for(const g of badm().groups)e.detail.setRows('#rows-'+g.k,g.l.map(x=>({Pořadí:x.rank,Dvojice:bname(x.i),Zápasy:x.z,Výhry:x.v,Prohry:x.p,Skóre:x.f+':'+x.s,Rozdíl:x.f-x.s,Body:x.b})))});
}
</script>
</body>
</html>
</html>
