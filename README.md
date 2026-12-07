<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CPS Tester – Click Speed Test</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#f3f0ff; --panel:#ffffff; --ink:#1b1840; --muted:#6b6896;
  --accent:#ff4d6d; --accent2:#5b3df5; --line:#d9d3ff; --bar:#5b3df5; --glow:rgba(91,61,245,.25);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#12102b; --panel:#1c1a40; --ink:#f1eeff; --muted:#a29fd0;
    --accent:#ff6b86; --accent2:#8f7bff; --line:#34306b; --bar:#8f7bff; --glow:rgba(143,123,255,.3);
  }
}
:root[data-theme="dark"]{
  --bg:#12102b; --panel:#1c1a40; --ink:#f1eeff; --muted:#a29fd0;
  --accent:#ff6b86; --accent2:#8f7bff; --line:#34306b; --bar:#8f7bff; --glow:rgba(143,123,255,.3);
}
*{box-sizing:border-box;margin:0}
html,body{min-height:100%}
body{
  background:var(--bg);color:var(--ink);
  font-family:"Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif;
  display:flex;justify-content:center;padding:24px 16px 40px;
  -webkit-tap-highlight-color:transparent;
}
main{width:100%;max-width:560px}
header{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px}
h1{font-size:1.6rem;font-weight:800;letter-spacing:-.02em}
.theme{background:var(--panel);color:var(--ink);border:2px solid var(--line);border-radius:999px;padding:6px 14px;font:inherit;font-size:.85rem;cursor:pointer}
.modes{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}
.modes button{
  flex:1;min-width:56px;padding:10px 0;font:inherit;font-weight:700;color:var(--ink);
  background:var(--panel);border:2px solid var(--line);border-radius:12px;cursor:pointer;
  transition:transform .12s, background .12s;
}
.modes button:hover{transform:translateY(-2px)}
.modes button[aria-pressed="true"]{background:var(--accent2);border-color:var(--accent2);color:#fff}
.modes button:disabled{opacity:.5;cursor:not-allowed;transform:none}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:18px}
.stat{background:var(--panel);border:2px solid var(--line);border-radius:16px;padding:12px 8px;text-align:center}
.stat b{display:block;font-size:1.9rem;font-weight:800;font-variant-numeric:tabular-nums;line-height:1.1}
.stat span{font-size:.8rem;color:var(--muted)}
#cps b{color:var(--accent)}
.pad-wrap{position:relative}
#pad{
  position:relative;overflow:hidden;width:100%;height:280px;border:none;border-radius:28px;cursor:pointer;
  background:linear-gradient(145deg,var(--accent2),#8a5cff);color:#fff;font:inherit;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;
  box-shadow:0 10px 0 rgba(0,0,0,.18),0 20px 50px var(--glow);
  transition:transform .06s, box-shadow .06s;user-select:none;-webkit-user-select:none;touch-action:manipulation;
}
#pad:active,#pad.hit{transform:translateY(6px);box-shadow:0 4px 0 rgba(0,0,0,.18),0 10px 30px var(--glow)}
#pad:focus-visible{outline:4px solid var(--accent);outline-offset:4px}
#pad.locked{filter:grayscale(.6);opacity:.7;cursor:default}
#pad.running{background:linear-gradient(145deg,#ff4d6d,#ff8a5c)}
#pad .big{font-size:2.6rem;font-weight:800;letter-spacing:-.02em;pointer-events:none}
#pad .small{font-size:.95rem;opacity:.85;pointer-events:none}
.ripple{position:absolute;border-radius:50%;background:rgba(255,255,255,.55);transform:scale(0);animation:rip .55s ease-out forwards;pointer-events:none}
@keyframes rip{to{transform:scale(1);opacity:0}}
.progress{height:8px;background:var(--line);border-radius:99px;margin:18px 0;overflow:hidden}
.progress i{display:block;height:100%;width:0;background:var(--accent);border-radius:99px}
.panel{background:var(--panel);border:2px solid var(--line);border-radius:20px;padding:16px}
.panel h2{font-size:.95rem;font-weight:700;margin-bottom:10px}
canvas{width:100%;height:110px;display:block}
.result{display:none;text-align:center;margin-top:18px}
.result.show{display:block;animation:pop .35s ease-out}
@keyframes pop{from{transform:scale(.94);opacity:0}to{transform:scale(1);opacity:1}}
.result .score{font-size:3.2rem;font-weight:800;color:var(--accent);line-height:1}
.result .rank{font-size:1.25rem;font-weight:700;margin:6px 0}
.result p{color:var(--muted);font-size:.95rem}
.actions{display:flex;gap:10px;margin-top:14px}
.actions button{flex:1;padding:12px;font:inherit;font-weight:700;border-radius:12px;cursor:pointer;border:2px solid var(--accent2)}
#again{background:var(--accent2);color:#fff}
#clear{background:transparent;color:var(--ink);border-color:var(--line)}
.best{display:flex;flex-wrap:wrap;gap:8px 18px;font-size:.9rem;color:var(--muted);margin-top:16px;justify-content:center}
.best b{color:var(--ink)}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main>
  <header>
    <h1>CPS Tester</h1>
    <button class="theme" id="theme" type="button">Toggle theme</button>
  </header>

  <div class="modes" id="modes" role="group" aria-label="Test duration">
    <button type="button" data-t="1" aria-pressed="false">1s</button>
    <button type="button" data-t="5" aria-pressed="true">5s</button>
    <button type="button" data-t="10" aria-pressed="false">10s</button>
    <button type="button" data-t="30" aria-pressed="false">30s</button>
    <button type="button" data-t="60" aria-pressed="false">60s</button>
  </div>

  <div class="stats">
    <div class="stat" id="cps"><b>0.0</b><span>clicks/sec</span></div>
    <div class="stat" id="clicks"><b>0</b><span>clicks</span></div>
    <div class="stat" id="time"><b>5.0</b><span>seconds left</span></div>
  </div>

  <div class="pad-wrap">
    <button id="pad" type="button" aria-label="Click here as fast as you can">
      <span class="big" id="padBig">Click to start</span>
      <span class="small" id="padSmall">Mouse, tap or press Space</span>
    </button>
  </div>

  <div class="progress" aria-hidden="true"><i id="bar"></i></div>

  <div class="panel">
    <h2>Clicks per second, live</h2>
    <canvas id="graph" aria-label="Chart of clicks per second"></canvas>
  </div>

  <section class="result" id="result" aria-live="polite">
    <div class="score" id="rScore">0.0</div>
    <div>clicks per second</div>
    <div class="rank" id="rRank"></div>
    <p id="rNote"></p>
    <div class="actions">
      <button type="button" id="again">Try again</button>
      <button type="button" id="clear">Clear records</button>
    </div>
  </section>

  <div class="best" id="best"></div>
</main>

<script>
(function(){
  const $ = id => document.getElementById(id);
  const pad=$('pad'), padBig=$('padBig'), padSmall=$('padSmall'), bar=$('bar');
  const cpsEl=$('cps').firstElementChild, clicksEl=$('clicks').firstElementChild, timeEl=$('time').firstElementChild;
  const result=$('result'), modes=$('modes'), canvas=$('graph'), ctx=canvas.getContext('2d');

  let duration=5, state='idle', clicks=0, stamps=[], startT=0, raf=0, samples=[];

  const RANKS=[
    [0,'Sleepy snail'],[3,'Casual clicker'],[5,'Quick finger'],
    [7,'Speed demon'],[9,'Lightning hands'],[11,'Inhuman. Check your mouse']
  ];
  const rankFor = v => RANKS.filter(r=>v>=r[0]).pop()[1];

  /* records (localStorage may be blocked, so guard everything) */
  function loadBest(){ try{ return JSON.parse(localStorage.getItem('cps-best')||'{}'); }catch(e){ return {}; } }
  function saveBest(b){ try{ localStorage.setItem('cps-best', JSON.stringify(b)); }catch(e){} }
  function renderBest(){
    const b=loadBest(), keys=Object.keys(b).sort((x,y)=>x-y);
    $('best').innerHTML = keys.length
      ? 'Personal bests: ' + keys.map(k=>k+'s <b>'+b[k].toFixed(2)+'</b>').join(' · ')
      : 'No records yet. Finish a test to set one.';
  }

  function setDuration(t){
    duration=t;
    [...modes.children].forEach(b=>b.setAttribute('aria-pressed', String(+b.dataset.t===t)));
    timeEl.textContent=t.toFixed(1);
  }
  modes.addEventListener('click',e=>{
    const b=e.target.closest('button'); if(!b||state==='running') return;
    reset(); setDuration(+b.dataset.t);
  });

  function reset(){
    cancelAnimationFrame(raf);
    state='idle'; clicks=0; stamps=[]; samples=[];
    cpsEl.textContent='0.0'; clicksEl.textContent='0'; timeEl.textContent=duration.toFixed(1);
    bar.style.width='0'; pad.classList.remove('running','locked'); pad.removeAttribute('aria-disabled');
    padBig.textContent='Click to start'; padSmall.textContent='Mouse, tap or press Space';
    result.classList.remove('show');
    [...modes.children].forEach(b=>b.disabled=false);
    drawGraph();
  }

  function start(){
    state='running'; startT=performance.now(); clicks=0; stamps=[]; samples=[];
    pad.classList.add('running');
    padBig.textContent='Go go go!'; padSmall.textContent='Keep clicking';
    [...modes.children].forEach(b=>b.disabled=true);
    result.classList.remove('show');
    tick();
  }

  function tick(){
    const now=performance.now(), el=(now-startT)/1000, left=Math.max(0,duration-el);
    timeEl.textContent=left.toFixed(1);
    bar.style.width=Math.min(100,el/duration*100)+'%';
    /* live CPS: average over the last 1s window (or elapsed time if shorter) */
    const win=Math.min(1,el)||1;
    const recent=stamps.filter(s=>now-s<=1000).length;
    cpsEl.textContent=(recent/win).toFixed(1);
    samples.push({t:el,v:recent/win});
    drawGraph();
    if(left<=0) return finish();
    raf=requestAnimationFrame(tick);
  }

  function finish(){
    state='done';
    pad.classList.remove('running');
    const final=clicks/duration;
    cpsEl.textContent=final.toFixed(1);
    pad.classList.add('locked'); pad.setAttribute('aria-disabled','true');
    padBig.textContent='Time!'; padSmall.textContent='Test over. See your result below';
    [...modes.children].forEach(b=>b.disabled=false);
    $('rScore').textContent=final.toFixed(2);
    $('rRank').textContent=rankFor(final);
    const b=loadBest(), prev=b[duration];
    let note=clicks+' clicks in '+duration+' second'+(duration>1?'s':'')+'.';
    if(clicks>0 && (!prev||final>prev)){ b[duration]=final; saveBest(b); note+=' New personal best for '+duration+'s!'; }
    else if(prev){ note+=' Your best for '+duration+'s is '+prev.toFixed(2)+'.'; }
    $('rNote').textContent=note;
    result.classList.add('show');
    renderBest();
    result.scrollIntoView({behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth', block:'center'});
  }

  function ripple(x,y){
    const r=pad.getBoundingClientRect(), s=document.createElement('span'), d=Math.max(r.width,r.height)*1.2;
    s.className='ripple';
    s.style.cssText='width:'+d+'px;height:'+d+'px;left:'+(x-r.left-d/2)+'px;top:'+(y-r.top-d/2)+'px';
    pad.appendChild(s); setTimeout(()=>s.remove(),600);
  }

  function hit(x,y){
    if(state==='done') return;
    if(state==='idle') start();
    if(state!=='running') return;
    clicks++; stamps.push(performance.now());
    clicksEl.textContent=clicks;
    ripple(x,y);
  }

  pad.addEventListener('pointerdown',e=>{
    if(e.pointerType==='mouse' && e.button!==0) return;
    e.preventDefault();
    hit(e.clientX,e.clientY);
  });
  pad.addEventListener('keydown',e=>{
    if(e.code==='Space'||e.code==='Enter'){
      e.preventDefault();
      if(e.repeat) return;
      const r=pad.getBoundingClientRect();
      pad.classList.add('hit');
      hit(r.left+r.width/2, r.top+r.height/2);
    }
  });
  pad.addEventListener('keyup',()=>pad.classList.remove('hit'));
  pad.addEventListener('contextmenu',e=>e.preventDefault());

  $('again').addEventListener('click',()=>{
    reset();
    window.scrollTo({top:0, behavior: matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth'});
    pad.focus({preventScroll:true});
  });
  $('clear').addEventListener('click',()=>{ try{ localStorage.removeItem('cps-best'); }catch(e){} renderBest(); });
  $('theme').addEventListener('click',()=>{
    const root=document.documentElement;
    const dark = root.dataset.theme ? root.dataset.theme==='dark' : matchMedia('(prefers-color-scheme: dark)').matches;
    root.dataset.theme = dark ? 'light' : 'dark';
    drawGraph();
  });

  /* live line graph */
  function drawGraph(){
    const dpr=window.devicePixelRatio||1, w=canvas.clientWidth, h=canvas.clientHeight;
    if(canvas.width!==w*dpr){ canvas.width=w*dpr; canvas.height=h*dpr; }
    ctx.setTransform(dpr,0,0,dpr,0,0); ctx.clearRect(0,0,w,h);
    const cs=getComputedStyle(document.documentElement);
    const line=cs.getPropertyValue('--line').trim(), col=cs.getPropertyValue('--accent').trim(), mut=cs.getPropertyValue('--muted').trim();
    const maxV=Math.max(10,...samples.map(s=>s.v))*1.1;
    ctx.strokeStyle=line; ctx.lineWidth=1; ctx.fillStyle=mut; ctx.font='11px sans-serif';
    for(let i=0;i<=2;i++){
      const y=h-8-(h-16)*i/2; ctx.beginPath(); ctx.moveTo(26,y); ctx.lineTo(w,y); ctx.stroke();
      ctx.fillText(Math.round(maxV*i/2),0,y+4);
    }
    if(samples.length<2) return;
    ctx.beginPath(); ctx.strokeStyle=col; ctx.lineWidth=2.5; ctx.lineJoin='round';
    samples.forEach((s,i)=>{
      const x=26+(w-30)*(s.t/duration), y=h-8-(h-16)*(s.v/maxV);
      i?ctx.lineTo(x,y):ctx.moveTo(x,y);
    });
    ctx.stroke();
  }
  window.addEventListener('resize',drawGraph);

  setDuration(5); renderBest(); drawGraph();
})();
</script>
</body>
</html>
