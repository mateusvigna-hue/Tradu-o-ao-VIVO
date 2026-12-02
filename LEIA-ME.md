<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#0f1216">
<title>Tradução ao vivo</title>
<style>
:root{--bg:#0f1216;--ink:#f1f3f5;--mute:#9aa3ae;--line:#262b33;--pt:#f2b705;--en:#4f7bff;--fs:26px}
@media(prefers-color-scheme:light){:root{--bg:#fbfbfa;--ink:#15181d;--mute:#5c6470;--line:#e4e6ea;--en:#2f5bea}}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;display:flex;flex-direction:column}
header{display:flex;align-items:center;gap:10px;flex-wrap:wrap;padding:calc(10px + env(safe-area-inset-top)) 16px 10px;border-bottom:1px solid var(--line)}
h1{font-size:20px;margin:0;font-weight:800}
.st{font-size:13px;color:var(--mute);display:flex;align-items:center;gap:6px}
.dot{width:9px;height:9px;border-radius:50%;background:#c62828}.dot.on{background:#1f9d55}
.tools{margin-left:auto;display:flex;gap:6px}
button{font:inherit;font-size:15px;min-height:42px;min-width:42px;padding:0 12px;border-radius:12px;border:1px solid var(--line);background:transparent;color:var(--ink);cursor:pointer}
button[aria-pressed=false]{opacity:.5}
main{flex:1;overflow-y:auto;padding:16px 16px calc(24px + env(safe-area-inset-bottom))}
.wrap{max-width:860px;margin:0 auto}
.ln{border-left:6px solid var(--pt);padding:2px 0 2px 14px;margin-bottom:16px}
.ln.to-en{border-left-color:var(--en)}
.tr{margin:0;font-size:var(--fs);line-height:1.25;font-weight:700;overflow-wrap:anywhere}
.tr.wait{color:var(--mute);font-weight:500;font-size:18px}
.src{margin:2px 0 0;color:var(--mute);font-size:14px}
.noSrc .src{display:none}
.partial{color:var(--mute);font-style:italic;min-height:24px;overflow-wrap:anywhere}
.empty{text-align:center;color:var(--mute);margin-top:12vh}
.empty b{display:block;font-size:28px;color:var(--ink);margin-bottom:6px}
.jump{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom));background:var(--en);color:#fff;border:0;font-weight:700;box-shadow:0 4px 16px #0006}
[hidden]{display:none!important}
</style>
</head>
<body>
<header>
  <h1>Tradução ao vivo</h1>
  <div class="st"><span class="dot" id="dot"></span><span id="st">Conectando…</span></div>
  <div class="tools">
    <button id="menos" aria-label="Diminuir letra">A−</button>
    <button id="mais" aria-label="Aumentar letra">A+</button>
    <button id="orig" aria-pressed="true">Original</button>
  </div>
</header>
<main id="main"><div class="wrap">
  <div id="feed"></div>
  <div class="partial" id="partial"></div>
  <div class="empty" id="empty"><b>Aguardando quem vai falar…</b>A tradução aparece aqui automaticamente. Deixe esta tela aberta.</div>
</div></main>
<button class="jump" id="jump" hidden>↓ Novas frases</button>
<script>
const $=s=>document.getElementById(s);
const feed=$('feed'),main=$('main'),partial=$('partial');
const LS=(k,v)=>{try{if(v===undefined)return localStorage.getItem(k);localStorage.setItem(k,v)}catch(e){}};
let fs=+LS('fs')||26,orig=LS('orig')!=='0';
const prefs=()=>{document.documentElement.style.setProperty('--fs',fs+'px');feed.classList.toggle('noSrc',!orig);$('orig').setAttribute('aria-pressed',orig)};
prefs();
$('mais').onclick=()=>{fs=Math.min(52,fs+3);LS('fs',fs);prefs()};
$('menos').onclick=()=>{fs=Math.max(16,fs-3);LS('fs',fs);prefs()};
$('orig').onclick=()=>{orig=!orig;LS('orig',orig?'1':'0');prefs()};

const els=new Map();
const atBottom=()=>main.scrollHeight-main.scrollTop-main.clientHeight<120;
function show(l){
  const stick=atBottom();
  let r=els.get(l.id);
  if(!r){
    const el=document.createElement('div');el.className='ln';
    const tr=document.createElement('p');tr.className='tr';
    const src=document.createElement('p');src.className='src';
    el.append(tr,src);
    // mantém a ordem certa mesmo se uma tradução chegar antes da outra
    el.dataset.seq=l.seq;
    const after=[...feed.children].find(c=>+c.dataset.seq>l.seq);
    feed.insertBefore(el,after||null);
    r={el,tr,src};els.set(l.id,r);
  }
  r.el.className='ln to-'+l.to;
  r.src.textContent=l.src;
  if(l.done&&l.tr){r.tr.textContent=l.tr;r.tr.classList.remove('wait')}
  else if(l.done){r.tr.textContent='(não foi possível traduzir: '+l.src+')';r.tr.classList.add('wait')}
  else{r.tr.textContent='traduzindo…';r.tr.classList.add('wait')}
  $('empty').hidden=true;
  if(stick)main.scrollTop=main.scrollHeight;else $('jump').hidden=false;
}
main.addEventListener('scroll',()=>{if(atBottom())$('jump').hidden=true});
$('jump').onclick=()=>{main.scrollTop=main.scrollHeight;$('jump').hidden=true};

const es=new EventSource('/events');
es.onopen=()=>{$('dot').className='dot on';$('st').textContent='Conectado'};
es.onerror=()=>{$('dot').className='dot';$('st').textContent='Reconectando…'};
es.addEventListener('history',e=>{const d=JSON.parse(e.data);feed.textContent='';els.clear();d.lines.forEach(show);if(!d.lines.length)$('empty').hidden=false});
es.addEventListener('line',e=>show(JSON.parse(e.data)));
es.addEventListener('partial',e=>{const d=JSON.parse(e.data);partial.textContent=d.text?'🎙 '+d.text:'';if(d.text&&atBottom())main.scrollTop=main.scrollHeight});
es.addEventListener('clear',()=>{feed.textContent='';els.clear();$('empty').hidden=false});
es.addEventListener('count',e=>{const n=JSON.parse(e.data).n;$('st').textContent='Conectado · '+n+' '+(n===1?'pessoa':'pessoas')});

// mantém a tela acesa enquanto a página está aberta (quando o celular permite)
let lock=null;
async function keepAwake(){try{if('wakeLock' in navigator&&document.visibilityState==='visible')lock=await navigator.wakeLock.request('screen')}catch(e){}}
document.addEventListener('visibilitychange',keepAwake);
document.addEventListener('click',keepAwake,{once:true});
keepAwake();
</script>
</body>
</html>
