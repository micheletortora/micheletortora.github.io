---
layout: default
title: Bremsstrahlung
permalink: /game/
---
{% raw %}
<div id="vertex-run" lang="en" markdown="0">
  <div class="vr-head">
    <h1>Bremsstrahlung</h1>
    <div class="vr-points">
      <span>Cleared <b id="vr-score">00</b></span>
      <span>Best <b id="vr-best">00</b></span>
    </div>
  </div>
  <div class="vr-board">
    <div class="vr-panel">
      <div class="vr-status"><span id="vr-level">Level 01 / 07</span><span id="vr-speed">1.00×</span></div>
      <div class="vr-row"><h2 id="vr-title">Scalar φ⁴</h2><span id="vr-count">0 / 10</span></div>
      <div id="vr-meter" aria-hidden="true"></div>
    </div>
    <div class="vr-field">
      <canvas width="840" height="336" tabindex="0" aria-label="Bremsstrahlung. Tap or press Space to jump. Cross each U(1) symmetry line to advance. On the return trip, jump the diagrams from right to left. Press P to pause."></canvas>
      <div id="vr-overlay" hidden>
        <span id="vr-result"></span><strong id="vr-message"></strong><span id="vr-prompt"></span>
      </div>
    </div>
    <div class="vr-controls">
      <button id="vr-action" type="button">Start run</button>
      <span class="vr-key"><kbd>Space</kbd> to jump</span>
      <span class="vr-touch">Tap to jump</span>
      <button id="vr-pause" type="button" disabled>Pause</button>
    </div>
  </div>
  <div class="vr-caption" role="status" aria-live="polite">Jump over the diagrams. Cross the line to level up.</div>
</div>

<style>
#vertex-run {--ink:#172e42;--accent:#d74421;--line:#cbd6d6;--paper:#fffef9;color:var(--ink);max-width:900px;margin:1.5rem auto 3rem;text-align:left;letter-spacing:normal}
#vertex-run * {box-sizing:border-box}
#vertex-run [hidden],#vertex-run .vr-touch {display:none}
#vertex-run .vr-head,#vertex-run .vr-points,#vertex-run .vr-row,#vertex-run .vr-status,#vertex-run .vr-controls {display:flex;align-items:center;justify-content:space-between;gap:12px}
#vertex-run .vr-head {margin:0 0 20px}
#vertex-run h1,#vertex-run h2 {border:0;margin:0;padding:0;color:var(--ink)}
#vertex-run .vr-points,#vertex-run .vr-status,#vertex-run #vr-result {font:600 11px/1.3 ui-monospace,Menlo,monospace;text-transform:uppercase;letter-spacing:.1em}
#vertex-run .vr-points {text-align:right;gap:clamp(14px,4vw,36px)}
#vertex-run .vr-points b {display:block;font:600 24px/1.2 ui-monospace,monospace;letter-spacing:0}
#vertex-run #vr-score {color:var(--accent)}
#vertex-run .vr-board {font-size:16px;line-height:1.45;border:1px solid #afc0c5;border-radius:14px;overflow:hidden;background:var(--paper);box-shadow:0 6px 22px #172e4209}
#vertex-run .vr-panel {padding:17px 22px 15px}
#vertex-run .vr-status {color:#465f6e}
#vertex-run #vr-level::before {content:"";display:inline-block;width:8px;height:8px;background:var(--accent);border-radius:50%;margin-right:7px}
#vertex-run #vr-speed,#vertex-run #vr-result {text-transform:none}
#vertex-run #vr-speed {letter-spacing:.01em;font-size:14px}
#vertex-run .vr-row {margin:4px 0 12px}
#vertex-run h2 {font-size:26px;line-height:1.2}
#vertex-run #vr-count {white-space:nowrap;font:14px ui-monospace,monospace}
#vertex-run #vr-meter {display:flex;gap:clamp(1px,0.5vw,4px)}
#vertex-run #vr-meter i {height:4px;flex:1;background:#dae3e3;border-radius:4px}
#vertex-run #vr-meter i.done {background:var(--accent)}
#vertex-run .vr-field {position:relative;border-block:1px solid var(--line);background:#faf9f2}
#vertex-run canvas {display:block;width:100%;height:auto;cursor:pointer;touch-action:none;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent}
#vertex-run #vr-overlay {position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:6px;pointer-events:none;background:#fffef9e8;padding:12px}
#vertex-run #vr-overlay[hidden] {display:none}
#vertex-run #vr-message {color:var(--ink);font:italic 700 clamp(30px,5vw,46px)/1.2 Georgia,serif}
#vertex-run #vr-prompt {font-size:14px}
#vertex-run .vr-controls {padding:12px 18px;font-size:14px}
#vertex-run button {color:var(--ink);cursor:pointer;border:none;background:none;min-height:46px;padding:0 14px;font:600 15px system-ui,sans-serif;touch-action:manipulation}
#vertex-run #vr-action {color:white;background:var(--ink);min-width:120px;border-radius:8px;touch-action:none;user-select:none;-webkit-user-select:none;-webkit-tap-highlight-color:transparent}
#vertex-run #vr-action:disabled ~ span {visibility:hidden}
#vertex-run #vr-action:active {background:#315876}
#vertex-run button:disabled {opacity:.45;cursor:default}
#vertex-run :focus-visible {outline:3px solid #ed974d;outline-offset:-3px}
#vertex-run kbd {font:13px monospace;border:1px solid #bbcacc;border-bottom-width:2px;border-radius:5px;padding:3px 8px}
#vertex-run .vr-caption {font:italic 16px/1.5 Georgia,serif;color:#455c69;margin:16px auto;text-align:center;max-width:45em}
#vertex-run .vr-board,#vertex-run .vr-panel,#vertex-run .vr-status,#vertex-run #vr-action,#vertex-run h2,#vertex-run .vr-controls,#vertex-run .vr-controls button,#vertex-run #vr-meter i {
  transition:background-color .65s,color .65s,border-color .65s,box-shadow .65s;
}
#vertex-run .vr-board.night {--ink:#eef6ff;--paper:#0e142b;--line:#283757;color:var(--ink);border-color:#2d4164;box-shadow:0 10px 28px #0e142b30}
#vertex-run .night .vr-status,#vertex-run .night #vr-count {color:#b4c7e4}
#vertex-run .night #vr-level,#vertex-run .night #vr-speed {color:var(--accent)}
#vertex-run .night #vr-action {background:var(--accent);color:#071124;box-shadow:0 0 16px color-mix(in srgb,var(--accent) 23%,transparent)}
#vertex-run .night #vr-meter i:not(.done) {background:#263453}
#vertex-run .night #vr-meter .done,#vertex-run .night #vr-level::before {box-shadow:0 0 8px var(--accent)}
#vertex-run .night #vr-overlay {background:#070c20de}
#vertex-run .night kbd {border-color:#4b5e80;color:#e4f6ff;background:#172440}
#vertex-run .night .vr-field {background:#090f21}
#vertex-run .night :focus-visible {outline-color:#a4f6ff}
#vertex-run .vr-board.cinematic .vr-controls span {visibility:hidden}
#vertex-run .vr-board.cinematic canvas {cursor:default}
#vertex-run #vr-score {color:var(--score-ink,var(--accent))}
#vertex-run #vr-meter i {min-width:0}
#vertex-run #vr-meter {gap:clamp(1px,.36vw,3px)}
@media (max-width:600px){
  #vertex-run h1 {font-size:clamp(20px,5.95vw,32px);line-height:1.3}
  #vertex-run .vr-head {gap:5px}
  #vertex-run .vr-points {gap:8px;letter-spacing:.04em}
}
@media (pointer:coarse),(max-width:600px) {
  #vertex-run .vr-key {display:none}
  #vertex-run .vr-touch {display:inline}
  #vertex-run button {min-height:50px}
}
@media (max-width:600px) {
  #vertex-run {width:calc(100% + 12px);margin:10px -6px 20px}
  #vertex-run .vr-head {margin:0 3px 14px}
  #vertex-run .vr-points {font-size:9px;gap:10px}
  #vertex-run .vr-head {flex-wrap:wrap}
  #vertex-run #vr-count {font-size:12px}
  #vertex-run .vr-points b {font-size:19px}
  #vertex-run .vr-panel {padding:12px 13px}
  #vertex-run .vr-row {margin:4px 0 10px}
  #vertex-run h2 {font-size:clamp(18px,5.6vw,23px)}
  #vertex-run .vr-controls {padding:8px;gap:5px;font-size:12px}
  #vertex-run button {padding:0 8px;font-size:14px}
  #vertex-run #vr-action {min-width:100px}
  #vertex-run .vr-caption {font-size:15px;margin:12px 6px}
}
@media (max-width:345px) {
  #vertex-run .vr-touch {display:none}
}
@media (orientation:landscape) and (max-height:520px) {
  #vertex-run {max-width:min(95vw,calc((100svh - 120px)*3));margin:0 auto}
  #vertex-run .vr-head,#vertex-run .vr-caption {display:none}
  #vertex-run .vr-panel {padding:4px 14px}
  #vertex-run .vr-row {margin:0 0 4px}
  #vertex-run h2 {font-size:18px}
  #vertex-run .vr-controls {padding:3px 12px}
  #vertex-run button {min-height:44px}
}
</style>

<script>
(() => {
  'use strict';
  const root=document.getElementById('vertex-run');
  const get=id=>root.querySelector('#vr-'+id);
  const canvas=root.querySelector('canvas'), c=canvas.getContext('2d');
  const action=get('action'), pause=get('pause'), note=root.querySelector('.vr-caption');
  const intro=note.textContent, board=root.querySelector('.vr-board'),tau=2*Math.PI;
  let ink='#172e42',paper='#fbfaf3',dark=0;
  const neon=['#ff817f','#ffcf69','#bafe72','#40f7ba','#54dcff','#bfa1ff','#ff7aca'];
  const statsKey='vertex-run.roundtrip.best.v3';
  // [title, color, diagrams required, relative speed, diagram labels]
  const levels=[
    ['Scalar φ⁴','#d74421',10,1,['Four-point vertex','Tadpole','Bubble','Six-point tree','Double bubble']],
    ['One-loop QED','#aa7200',20,1.10,['Electron self-energy','Vacuum polarization','Vertex correction','Light-by-light scattering']],
    ['Two-loop QED','#448112',25,1.20,['Nested self-energy','Vacuum polarization insertion','Crossed photons','Photon exchange inside a loop']],
    ['One-loop QCD','#00866e',30,1.31,['Quark self-energy','Gluon loop','Quark loop','Three-gluon vertex correction']],
    ['Two-loop QCD','#1866b3',35,1.43,['Nested gluons','Quark bubble insertion','Crossed gluons','Gluon bubble insertion']],
    ['Tree-level strings','#7345c8',45,1.56,['String splitting','String joining','Four-string scattering']],
    ['One-loop strings','#bf3171',60,1.70,['Genus one · propagation','Genus one · splitting','Genus one · joining']]
  ];
  const total=levels.reduce((sum,l)=>sum+l[2],0);
  let mode='ready',level=0,cleared=0,checkpoint=0,best=0;
  let W=840,H=336,X=90,floor=270,rate=275;
  let t=0,travel=0,air=-1,alt=0,buffer=0,wallTail=null,flash=0;
  let events=[],dust=[],last=0,frame=0,lostAt=-Infinity;
  const jumpTime=.90, apex=148, radius=17;
  // The trip is generated once, so retries and the return use the same vertices.
  let route=[],back=false,scene='run',clock=0,exitOffset=0;
  const brake=2.38,flip=2.56,turnEnd=3.64;
  const homePan=1.16,meet=2.12,finish=4.88;
  const returnRate=l=>2.05+.10*(levels.length-1-l);
  const multiplier=()=>back?returnRate(level):levels[level][3];
  const speed=()=>rate*multiplier();
  const tint=()=>back?neon[level]:levels[level][1], dir=()=>back?-1:1;
  const px=()=>back?W-X:X;
  const fmt=n=>String(n).padStart(2,'0');
  const clamp=x=>Math.max(0,Math.min(1,x));
  const ease=x=>clamp(x)**2*(3-2*clamp(x));
  const returning='Jump to the left. Retrace the diagrams in reverse order.';
  try { best=Number(localStorage.getItem(statsKey))||0; }catch(_){}
  function hud(){
    const [title,color,count,v]=levels[level];
    board.classList.toggle('night',back);
    board.classList.toggle('cinematic',scene!=='run');
    root.style.setProperty('--score-ink',color);
    root.style.setProperty('--accent',tint());
    get('score').textContent=fmt(checkpoint+cleared);
    get('best').textContent=fmt(best);
    get('title').textContent=back?'← '+title:title;
    get('level').textContent=back?'Special · Positron':'Level '+fmt(level+1)+' / 07';
    get('count').textContent=cleared+' / '+count;
    get('speed').textContent=multiplier().toFixed(2)+'×';
    get('meter').innerHTML='<i class="done"></i>'.repeat(cleared)+'<i></i>'.repeat(count-cleared);
    get('meter').style.flexDirection=back?'row-reverse':'row';
  }
  function resize(){
    const width=canvas.clientWidth||340;
    const wide=window.matchMedia('(orientation:landscape) and (max-height:520px)').matches;
    W=wide?1008:Math.max(426,Math.min(920,Math.round(width*1.18)));
    H=wide?320:width<530?370:336;
    floor=H-62; X=Math.round(Math.min(110,W*.165));
    // Positions use time to contact, so rotation cannot move a hazard into the player.
    rate=Math.min(300,W*.425);
    const scale=Math.min(3,Math.max(1,(window.devicePixelRatio||1)*width/W));
    canvas.width=Math.round(W*scale);canvas.height=Math.round(H*scale);
    c.setTransform(canvas.width/W,0,0,canvas.height/H,0,0);
    draw();
  }
  function line(points,color=ink,size=2){
    c.beginPath();for(const [x,y] of points)c.lineTo(x,y);
    c.strokeStyle=color;c.lineWidth=size;c.stroke();
  }
  function disc(x,y,r,fill){
    c.fillStyle=fill;c.beginPath();c.arc(x,y,r,0,tau);c.fill();
  }
  function text(s,x,y,font,color=ink,align='center'){
    c.fillStyle=color;c.textAlign=align;c.font=font;c.fillText(s,x,y);
  }
  function arrow(x,y,a){
    c.save();c.translate(x,y);c.rotate(a);c.fillStyle=ink;
    c.beginPath();c.moveTo(5,0);c.lineTo(-4,-4);c.lineTo(-4,4);c.fill();c.restore();
  }
  // Draw a photon (sinusoid) or a gluon (coil) along a straight or curved path.
  function gauge(fn,n,gluon){
    const points=[];
    for(let i=0;i<=n*16;i++){
      const u=i/(n*16),[x,y]=fn(u),[a,b]=fn(u+.0001);
      const dir=Math.atan2(b-y,a-x),phase=tau*n*u;
      const along=gluon?3.5*Math.sin(phase):0;
      const side=gluon?4*Math.cos(phase)*Math.min(1,u*2*n,(1-u)*2*n):4*Math.sin(phase);
      points.push([x+along*Math.cos(dir)-side*Math.sin(dir),y+along*Math.sin(dir)+side*Math.cos(dir)]);
    }
    line(points,tint(),2.45);
  }
  function boson(x,y,u,v,gluon){
    gauge(p=>[x+(u-x)*p,y+(v-y)*p],Math.max(2,Math.round(Math.hypot(u-x,v-y)/10)),gluon);
  }
  // Diagram coordinates point upwards. Positive heights arch over the fermion.
  function curve(x,y,w,h,gluon){
    gauge(p=>[x-w*Math.cos(Math.PI*p),y+h*Math.sin(Math.PI*p)],
      Math.max(4,Math.round((w+Math.abs(h))*.15)),gluon);
  }
  function fermion(a,b,x,y){
    line([[a,b],[x,y]],ink,2.7);
    arrow((x+a)/2,(y+b)/2,Math.atan2(y-b,x-a));
  }
  function ring(x,y,r,flow=true){
    c.beginPath();c.arc(x,y,r,0,tau);c.lineWidth=2.7;c.strokeStyle=ink;c.stroke();
    if(flow){arrow(x,y-r,0);arrow(x,y+r,Math.PI);}
  }
  function scalar(k){
    c.save();c.setLineDash([6,4]);
    const d=(...p)=>line(p,tint(),3.2);
    if(k===0){
      for(const i of [-1,1])for(const j of [-1,1]) d([0,31],[32*i,31+30*j]);
    }else if(k===1){
      d([-35,4],[0,9],[35,4]);ring(0,32,23,false);
    }else{
      const half=k===2?18:22;
      for(const side of [-1,1]){
        const x=half*side;
        d([39*side,2],[x,30],[39*side,58]);
        if(k===3)d([x,30],[43*side,30]);
      }
      if(k===2)ring(0,30,18,false);
      if(k===3)d([-22,30],[22,30]);
      if(k===4){ring(-11,30,11,false);ring(11,30,11,false);}
    }
    c.restore();
    if(k<2)disc(0,k===0?31:9,4,ink);
    else{
      const h=k===2?18:22;
      for(const x of [-h,h])disc(x,30,4,ink);
      if(k===4)disc(0,30,4,ink);
    }
  }
  function fieldDiagram(l,k){
    if(l===0){scalar(k);return;}
    const g=l>=3, two=l===2||l===4;
    const B=(...a)=>boson(...a,g), A=(...a)=>curve(...a,g);
    const V=(x,y)=>disc(x,y,3.8,ink);
    if(!two && k===0){
      fermion(-45,6,-26,6);fermion(-26,6,26,6);fermion(26,6,45,6);
      A(0,6,26,47);V(-26,6);V(26,6);
    }else if(!two && (k===1 || (g&&k===2))){
      B(-46,29,-21,29);B(21,29,46,29);
      if(g&&k===1){A(0,29,21,22);A(0,29,21,-22);}
      else ring(0,29,21);
      V(-21,29);V(21,29);
    }else if(!two && k===2){
      fermion(-42,2,-23,14);fermion(-23,14,0,40);
      fermion(0,40,23,14);fermion(23,14,42,2);
      B(-23,14,23,14);B(0,40,0,68);
      V(-23,14);V(23,14);V(0,40);
    }else if(!two){
      const pts=g?[[-22,16],[22,16],[0,51]]:[[-19,16],[19,16],[19,51],[-19,51]];
      pts.forEach(([x,y],i)=>{
        fermion(x,y,...pts[(i+1)%pts.length]);
        B(x,y,x?42*Math.sign(x):0,y<32?2:68);V(x,y);
      });
    }else if(k===0 || k===2){
      const xs=[-48,-32,-12,12,32,48];
      for(let i=0;i<5;i++)fermion(xs[i],6,xs[i+1],6);
      if(k===0){A(0,6,32,58);A(0,6,12,28);}
      else {A(-10,6,22,47);A(10,6,22,47);}
      for(const x of xs.slice(1,-1))V(x,6);
    }else if(k===1 || g){
      fermion(-47,5,-30,5);fermion(-30,5,30,5);fermion(30,5,47,5);
      B(-30,5,-16,44);B(16,44,30,5);
      if(k===1)ring(0,44,16);
      else {A(0,44,16,16);A(0,44,16,-16);}
      for(const i of [-1,1]){V(i*30,5);V(i*16,44);}
    }else{
      B(-48,31,-25,31);B(25,31,48,31);
      ring(0,31,25,false);B(0,6,0,56);
      for(let i=0;i<4;i++){
        const a=(i+.5)*Math.PI/2;
        arrow(25*Math.cos(a),31+25*Math.sin(a),a+Math.PI/2);
        V(25*Math.cos(i*Math.PI/2),31+25*Math.sin(i*Math.PI/2));
      }
    }
  }
  // Closed-string worldsheets. The genus-one surface has a through-hole.
  function worldsheet(loop,k){
    c.save();c.translate(0,37);
    if((!loop&&k===1)||(loop&&k===2))c.scale(-1,1);
    const split=!loop||k!==0, both=!loop&&k===2;
    const left=both?'M-42 -30 C-10 -30 -20 -10 0 -10':'M-42 -11 C-16 -11 -21 -10 0 -10';
    const right=' C20 -10 10 -30 42 -30 L42 -10 Q24 -10 15 0 Q24 10 42 10 L42 30 C10 30 20 10 0 10';
    const tail=both?' C-20 10 -10 30 -42 30 L-42 10 Q-24 10 -15 0 Q-24 -10 -42 -10 Z':' C-20 10 -16 11 -42 11 Z';
    const hole=' M-18 0 C-9 -13 7 -13 17 0 C7 13 -9 13 -18 0Z';
    const tube='M-42 -11 C-23 -11 -20 -27 0 -27 C20 -27 23 -11 42 -11 L42 11 C23 11 20 27 0 27 C-20 27 -23 11 -42 11Z';
    const fork='M-42 -11 C-22 -11 -24 -28 0 -28 Q24 -28 42 -32 L42 -12 Q28 -10 25 0 Q28 10 42 12 L42 32 Q24 28 0 28 C-24 28 -22 11 -42 11Z';
    const shape=new Path2D(loop?(split?fork:tube)+hole:left+right+tail);
    c.fillStyle=paper;c.fill(shape,'evenodd');
    c.save();c.clip(shape,'evenodd');
    c.fillStyle=tint();c.globalAlpha=.16;c.fillRect(-50,-37,100,74);
    c.globalAlpha=.58;
    for(let i=-37;i<=38;i+=9){
      c.beginPath();c.moveTo(i,-38);c.bezierCurveTo(i+8,-10,i+8,10,i,38);
      c.strokeStyle=tint();c.lineWidth=1.5;c.stroke();
    }
    c.restore();c.lineWidth=2.5;c.strokeStyle=ink;c.stroke(shape);
    for(const side of [-1,1]){
      const forks=side===1?split:both;
      for(const y of forks?[-1,1]:[0]){
        c.beginPath();c.ellipse(side*42,y*(loop?22:20),4.8,forks?10:11,0,0,tau);
        c.fillStyle=paper;c.fill();c.strokeStyle=ink;c.lineWidth=2.5;c.stroke();
      }
    }
    c.restore();
  }
  function diagram(o,x){
    c.save();c.translate(x,floor-3);c.scale(1,-1);
    if(back){c.shadowColor=tint()+'88';c.shadowBlur=3.5;}
    if(level<5)fieldDiagram(level,o.k);
    else worldsheet(level===6,o.k);
    c.restore();
  }
  // Generous collision bounds ignore the tips of the external legs.
  const bounds=[
    [[26,58],[27,55],[32,55],[34,55],[32,55]],
    [[28,53],[33,51],[27,64],[32,63]],
    [[33,63],[31,60],[31,55],[33,57]],
    [[28,53],[33,55],[33,51],[31,63]],
    [[33,63],[31,60],[31,55],[31,63]],
    [[38,65],[38,65],[38,65]],[[38,62],[38,67],[38,67]]
  ];
  // The line represents the codimension-one surface Σ. No finite-width collision box.
  // U_g(Σ) = exp(i α ∫_Σ ∗j), g = exp(i α), α = 2π/7.
  // Alternate (ab)c and a(bc) at the top. Only the single stem at x
  // is crossed by the electron. The fusion tree is purely visual.
  function wall(x,n){
    const color=back?neon[n-1]:levels[n][1], side=n%2?-1:1;
    c.save();if(back){c.shadowColor=color;c.shadowBlur=6;}
    const branch=x+side*13;
    line([[x,floor],[x,50]],color,2);
    line([[x-side*24,0],[x-side*24,23],[x,50],[branch,29]],color,2);
    line([[x+side*24,0],[x+side*24,14],[branch,29],[x,14],[x,0]],color,2);
    disc(x,50,3.2,color);
    disc(branch,29,3.2,color);
    text('U',x-39,84,'italic 26px Georgia,serif',color,'left');
    text('g',x-21,90,'italic 18px Georgia,serif',color,'left');c.restore();
  }
  function particle(x,y,positive,color,trail=0,plus=1){
    c.save();
    c.globalAlpha=.13*(1-alt/(apex+15));
    c.beginPath();c.ellipse(x,floor,20,3,0,0,tau);c.fillStyle=ink;c.fill();
    for(let j=1;j<=6 && trail!==0;j++){
      const u=Math.max(0,air-.016*j);
      const h=air<0?0:4*apex*u*(1-u);
      c.globalAlpha=(7-j)*.045*Math.abs(trail);
      disc(x-j*(6+level*.38)*trail,y+alt-h,12-j*1.35,color);
    }
    c.globalAlpha=1;
    if(dark>0){c.shadowColor=color;c.shadowBlur=18*dark;}
    disc(x,y,radius+2,paper);disc(x,y,radius,color);c.shadowBlur=0;
    const sign=dark>.55?'#08132a':'#fff';
    line([[x-7,y],[x+7,y]],sign,3.3);
    if(positive)line([[x,y-7*plus],[x,y+7*plus]],sign,3.3);
    c.restore();
  }
  function ripple(x,y,r,alpha,color){
    c.save();c.globalAlpha=clamp(alpha);
    c.beginPath();c.arc(x,y,r,0,tau);c.strokeStyle=color;c.lineWidth=2.5;c.stroke();c.restore();
  }
  function mix(a,b,u){
    const channel=i=>Math.round(parseInt(a.slice(i,i+2),16)*(1-u)+parseInt(b.slice(i,i+2),16)*u);
    return 'rgb('+[1,3,5].map(channel).join(',')+')';
  }
  function palette(){
    dark=scene==='turn'?ease((clock-1.6)/1.21):Number(back);
    ink=mix('#172e42','#e2f5ff',dark);
    paper=mix('#fbfaf3','#080f21',dark);
  }
  function turn(){
    const stop=clamp(clock/brake),go=clamp((clock-flip)/(turnEnd-flip));
    const x=X+(W-2*X+28)*ease(stop)-28*ease(go);
    const y=floor-19-alt,positive=clock>=brake;
    const v=1-ease(stop)-ease(go);
    const hue=mix(levels[level][1],neon[level],dark);
    const pulse=clamp((clock-brake+.16)/1.23);
    if(pulse>0)ripple(x,y,18+pulse*76,(1-pulse)*Math.min(1,pulse*8),hue);
    particle(x,y,positive,hue,v,ease((clock-brake)/.25));
    c.save();
    c.globalAlpha=ease((clock-.56)/.65)*(1-ease(go));
    text('e⁻  →  e⁺',W/2,floor+42,'italic 24px Georgia,serif',ink);
    c.restore();
  }
  // Opposite photon packets separate in the centre-of-momentum frame.
  function photon(x,y,angle,d,length,color,time){
    c.save();c.translate(x,y);c.rotate(angle);
    const pts=[];
    for(let i=0;i<=120;i++){
      const u=i/120;
      pts.push([d+length*u,13*Math.sin(5*tau*u-time*8)*Math.sin(Math.PI*u)]);
    }
    c.shadowColor=color;c.shadowBlur=10;line(pts,color,3.2);
    const tip=d+length;
    line([[tip-8,-5],[tip,0],[tip-8,5]],color,2.6);
    c.restore();
    text('γ',x+Math.cos(angle)*(tip-14),y+Math.sin(angle)*(tip-14)-21,'italic 25px Georgia,serif',color);
  }
  // Match the incoming scroll velocity, then stop the camera on the electron.
  function pan(u){
    const k=clamp(u),d=W*.5-radius+43;
    return d*ease(k)+speed()*homePan*k*(1-k)**2;
  }
  function finale(){
    const phase=clamp((clock-.62)/(meet-.62));
    const time=clock-meet,cx=W*.5,cy=floor-19;
    const minusX=pan(clock/homePan)-43;
    const plusX=W-X+(cx+radius-W+X)*phase*phase*(1.55-.55*phase);
    const lift=(cy-H*.51)*ease(phase);
    const neg='#59dfff',pos=tint();
    c.save();c.translate(0,-lift);
    background(1-ease(phase));
    if(exitOffset<W+60)diagram(events[events.length-1],exitOffset);
    if(time<0){
      particle(minusX,cy,false,neg);
      particle(plusX,cy-alt,true,pos,-1);
      const glow=ease((time+.44)/.44);
      if(glow>0){
        c.save();c.globalAlpha=.72*glow;c.shadowBlur=30;c.shadowColor='#fff';
        disc(cx,cy,glow*18,'#fff');c.restore();
      }
    }else{
      const k=clamp(time/2.12),reach=Math.min(W*.375,300);
      const length=Math.min(112,reach*.59,reach*k*(2-k)*.85);
      const dist=reach*k*(2-k)-length+6;
      for(const i of [0,1]){
        const u=clamp((time-i*.12)/1.1);
        if(u>0)ripple(cx,cy,12+u*99,.8*(1-u),i?pos:neg);
      }
      if(time<.74){
        const u=time/.74;
        c.save();c.globalAlpha=1-u;
        for(let i=0;i<18;i++){
          const theta=tau*i/18,r=(i%2?54:91)*Math.sqrt(u);
          line([[cx+r*.62*Math.cos(theta),cy+r*.62*Math.sin(theta)],
                [cx+r*Math.cos(theta),cy+r*Math.sin(theta)]],i%2?neg:'#ffe39b',2.4);
        }
        c.shadowBlur=28;c.shadowColor='#ffedb9';
        disc(cx,cy,27*(1-u),'#ffe08c');disc(cx,cy,19*(1-u),'#fff');c.restore();
      }
      if(time>0){
        c.save();c.globalAlpha=ease(time/.30);
        photon(cx,cy,-.245,dist,length,'#ffe491',time);
        photon(cx,cy,Math.PI-.245,dist,length,'#ffe491',time);
        c.restore();
      }
    }
    c.restore();
    c.save();c.globalAlpha=ease(time/.7);
    text('e⁺ + e⁻  →  γ + γ',W/2,56,'italic 30px Georgia,serif',ink);
    c.globalAlpha=ease((time-1.3)/.93);
    text('Round trip complete',W/2,H-33,'bold 18px monospace',ink);
    c.restore();
  }
  // Background notation. Each formula is a row of text, indices and fractions.
  // Local canvas typesetting keeps the standalone file independent of MathJax.
  const sub=s=>({sub:s}),sup=s=>({sup:s}),frac=(a,b)=>({a,b});
  const half=frac('1','2'),quarter=frac('1','4');
  const scalarL=['ℒ = ',half,' ∂',sub('μ'),'ϕ ∂',sup('μ'),'ϕ − ',half,' m²ϕ² − ',frac('λ','4!'),' ϕ⁴'];
  const qedL=['ℒ',sub('QED'),' = −',quarter,' F',sub('μν'),'F',sup('μν'),' + ψ̄ (iγ',sup('μ'),'D',sub('μ'),' − m) ψ'];
  // D = ∂ - i g_s A in the nonabelian theory. Fundamental Dirac fermions.
  const qcdL=['ℒ',sub('QCD'),' = −',quarter,' G',{sub:'μν',sup:'a'},' G',sup('aμν'),' + ∑',sub('f'),' q̄',sub('f'),'(iγ',sup('μ'),'D',sub('μ'),' − m',sub('f'),') q',sub('f')];
  // Lorentzian worldsheet. RNS matter fields in superconformal gauge.
  const poly=['S',sub('P'),' = −',frac('1','4πα′'),' ∫ d²σ √(−h) h',sup('ab'),' ∂',sub('a'),'X · ∂',sub('b'),'X'];
  const rns=['S',sub('RNS'),' = −',frac('1','4πα′'),' ∫ d²σ (∂',sub('a'),'X · ∂',sup('a'),'X − iψ̄ · ρ',sup('a'),' ∂',sub('a'),'ψ)'];
  // I is the unrenormalized scalar integral, with UV regularization understood.
  // β(e)=μ de/dμ, one unit-charge Dirac field. C_F=(N²−1)/(2N), T_F=1/2.
  // On the sphere, fixed vertices carry c and c-bar. Z includes the modular factors.
  const formulas=[
    [scalarL],
    [qedL,['I(p) = ∫ ',frac('d⁴k','(2π)⁴'),' ',frac('1','(k² + iε) ((p − k)² − m² + iε)')]],
    [qedL,['β(e) = ',frac('e³','12π²'),' + ',frac('e⁵','64π⁴'),' + ⋯']],
    [qcdL,['A',sub('μ'),' ↦ U A',sub('μ'),' U⁻¹ + ',frac('i','gₛ'),' U ∂',sub('μ'),' U⁻¹']],
    [qcdL,['β',sub('1'),' = ',frac('34','3'),' N² − (',frac('10','3'),' N + 2C',sub('F'),') n',sub('f')]],
    [['𝒜',sub('0,4'),' ∝ ∫',sub('ℂ'),' d²z ⟨ V̂',sub('1'),'(0) V',sub('2'),'(z) V̂',sub('3'),'(1) V̂',sub('4'),'(∞) ⟩'],poly,rns],
    [['𝒜',sub('1,0'),' ∝ ∫',sub('ℱ'),' ',frac('d²τ','τ₂²'),' Z(τ, τ̄)'],rns,poly]
  ];
  const layouts=new Map();
  function typeset(row){
    if(layouts.has(row))return layouts.get(row);
    let x=0;
    const marks=[];
    function add(str,size,y,at=x){
      const font=(/^(QED|QCD|RNS|P|[0-9!,]+)$/.test(str)?'':'italic ')+size+'px "Times New Roman",serif';
      c.font=font;
      const w=c.measureText(str).width;
      marks.push({str,font,x:at,y});
      return w;
    }
    for(const part of row){
      if(typeof part==='string')x+=add(part,36,11);
      else if(part.a){
        x+=4;
        const a=add(part.a,27,-8),b=add(part.b,27,25),w=Math.max(a,b)+7;
        marks[marks.length-2].x+=(w-a)/2;
        marks[marks.length-1].x+=(w-b)/2;
        marks.push({x,w});x+=w+4;
      }else{
        x+=Math.max(part.sub?add(part.sub,22,20):0,part.sup?add(part.sup,22,-6):0)+2;
      }
    }
    const layout={marks,width:x};
    layouts.set(row,layout);return layout;
  }
  function equation(opacity){
    const rows=formulas[level],stride=W*.94;
    const opening=mode==='ready';
    const shift=travel*.19/stride;
    const start=Math.floor(shift);
    c.save();
    c.globalAlpha=opacity*(.235+.075*dark)*(1-flash*.86);
    c.strokeStyle=c.fillStyle=mix('#2d4d61',neon[level],dark);
    c.textAlign='left';
    for(let i=start-1;i<=start+1;i++){
      const row=rows[((i%rows.length)+rows.length)%rows.length];
      const {marks,width}=typeset(row);
      if(opening&&i!==0)continue;
      const x=W*(opening ? .413 : .5)+(i-shift)*stride,y=floor*(i%2 ? .39 : .30);
      const z=Math.min(W*(opening ? .71 : .84)/width,W<600?.84:1.04);
      if(x+width*z/2<0||x-width*z/2>W)continue;
      c.save();c.translate(x-width*z/2,y);c.scale(z,z);
      for(const m of marks){
        if(m.w)c.fillRect(m.x,0,m.w,1.8);
        else{c.font=m.font;c.fillText(m.str,m.x,m.y);}
      }
      c.restore();
    }
    c.restore();
  }
  function background(opacity=1){
    c.fillStyle=paper;c.fillRect(0,-H,W,H*3);
    const grid=mix('#e4edeb','#182640',dark);
    for(let x=-((travel*.16%24+24)%24);x<W;x+=24)line([[x,-H],[x,H*2]],grid,1);
    for(let y=floor%24;y<H*2;y+=24)line([[0,y],[W,y]],grid,1);
    if(dark>0){
      c.save();c.globalAlpha=dark*.13;
      const g=c.createLinearGradient(0,0,0,floor);
      g.addColorStop(0,neon[level]);g.addColorStop(.52,'transparent');g.addColorStop(1,neon[level]);
      c.fillStyle=g;c.fillRect(0,0,W,floor);c.restore();
    }
    equation(opacity);
    c.save();c.globalAlpha=opacity;
    if(dark){c.shadowColor=neon[level];c.shadowBlur=10*dark;}
    line([[0,floor],[W,floor]],mix('#172e42',neon[level],dark),2);
    c.shadowBlur=0;
    for(let x=-((travel%100+100)%100);x<=W;x+=100){
      for(let i=0;i<10;i++)line([[x+10*i,floor+2],[x+10*i,floor+(i?5:12)]],mix('#90a5aa','#67789d',dark),1);
    }
    c.restore();
  }
  function draw(){
    c.lineCap=c.lineJoin='round';
    palette();
    if(scene==='home'){finale();drawDust();return;}
    background();
    const font=(W<600?'bold 18px':'bold 16px')+' monospace';
    if(mode==='ready'){
      const end=W*.55;
      c.setLineDash([4,7]);
      line(Array.from({length:61},(_,i)=>[X+(end-X)*i/60,floor-19-apex*(1-(i/60-1)**2)]),'#db8b72',2.2);
      c.setLineDash([]);
      text('e⁻',X,floor-56,'italic 24px Georgia');
      diagram({k:0},end);wall(W*.85,1);
      text('Jump',end,floor+42,font,tint());
    }else if(scene==='turn'){
      if(exitOffset>-65)diagram(events[events.length-1],exitOffset);
      turn();
    }else{
      if(wallTail && wallTail.x>-45 && wallTail.x<W+45)wall(wallTail.x,wallTail.n);
      for(const o of events){
        const ahead=(o.at-t)*speed();
        if(ahead>W+60)break;
        const x=px()+dir()*ahead;
        if(x< -60||x>W+60)continue;
        if(o.wall)wall(x,back?level:level+1);
        else diagram(o,x);
      }
      const target=events.find(o=>!o.passed);
      if(target&&!target.wall)text(levels[level][4][target.k],W/2,floor+42,font,ink);
      if(flash>0){
        c.globalAlpha=Math.min(1,flash*3);
        text(back?'←  '+levels[level][0]:'Level '+(level+1)+'   ·   '+levels[level][3].toFixed(2)+'×',W/2,44,'bold 19px monospace',tint());
        c.globalAlpha=1;
        ripple(px(),floor-19-alt,22+(1-flash)*42,.54*flash,tint());
      }
    }
    if(scene==='run')particle(px(),floor-19-alt,back,tint(),mode==='ready'?0:dir());
    drawDust();
  }
  function drawDust(){
    for(const p of dust){
      c.globalAlpha=Math.min(1,p.life*4);
      disc(p.x,p.y,p.r,p.color);
    }
    c.globalAlpha=1;
  }
  function burst(x,y,n){
    for(let i=0;i<n;i++)dust.push({x,y,vx:dir()*(Math.random()*180-130),vy:-40-Math.random()*140,
      r:1+Math.random()*2,life:.42,color:tint()});
  }
  function makeRoute(){
    return levels.map(([,color,count,v,labels],l)=>{
      let bag=[],prev=-1,lastBand=-1;
      return Array.from({length:count},(_,i)=>{
        if(!bag.length)bag=labels.map((_,k)=>k);
        const choices=bag.length>1?bag.filter(k=>k!==prev):bag;
        const k=i===0?0:choices[Math.floor(Math.random()*choices.length)];
        bag.splice(bag.indexOf(k),1);prev=k;
        // Vary cadence without forcing a second jump before landing.
        const r=Math.random();
        let band=r<.34?0:r<.73?1:2;
        if(band===lastBand && Math.random()<.75)band=(band+1+Math.floor(Math.random()*2))%3;
        lastBand=band;
        const spacing=(band+Math.random())/3;
        const gap=1.17-.027*l+spacing*(.89-.05*l);
        return {k,gap,spacing};
      });
    });
  }
  function plan(first=1.64){
    t=0;events=[];let at=first;
    const path=route[level];
    for(let j=0;j<path.length;j++){
      const i=back?path.length-1-j:j;
      events.push({at,k:path[i].k});
      if(j+1<path.length){
        // Reuse each interval's random factor in reverse, scaled to the new pace.
        at+=back ? .87+.014*level+(.39+.013*level)*path[i-1].spacing : path[i].gap;
      }
    }
    if(back?level>0:level<levels.length-1)events.push({wall:true,at:at+1.23});
    hud();
  }
  function show(next){
    mode=next;
    const overlay=get('overlay');
    overlay.hidden=next==='running'||next==='ready'||next==='won';
    action.textContent={ready:'Start run',running:scene==='run'?'Jump':scene==='turn'?'Turning':'Arrival',paused:'Resume',over:'Retry level',won:'Play again'}[mode];
    action.disabled=mode==='running'&&scene!=='run';
    pause.disabled=mode!=='running';
    if(!overlay.hidden){
      get('result').textContent=(back?'Return':'Level '+(level+1))+'  ·  '+levels[level][0];
      get('message').textContent=mode==='paused'?'Paused':'Scattered!';
      get('prompt').textContent=mode==='paused'?'Tap or press Space to resume':back?'Tap or press Space to retry this return section':'Tap or press Space to retry this level';
    }
    if(mode==='running'){
      last=performance.now();frame=requestAnimationFrame(loop);
    }else{cancelAnimationFrame(frame);draw();}
  }
  function fitBoard(){
    if(!window.matchMedia('(max-width: 720px), (max-height: 520px)').matches) return;
    const box=board.getBoundingClientRect();
    if(box.top<0||box.bottom>window.innerHeight) board.scrollIntoView({block:'center',behavior:'instant'});
  }
  function play(){
    if(mode==='paused'){ fitBoard();show('running');return; }
    if((mode==='over'||mode==='won') && performance.now()-lostAt<350)return;
    if(mode!=='running'){
      if(mode!=='over'){level=checkpoint=0;back=false;route=makeRoute();}
      travel=alt=cleared=buffer=flash=clock=0;air=-1;dust=[];wallTail=null;
      scene='run';note.textContent=back?returning:intro;
      plan();fitBoard();show('running');draw();
      return;
    }
    if(scene!=='run')return;
    if(air<0){air=0;burst(px()-6*dir(),floor,5);}
    else if(air>.88)buffer=.12;
  }
  function hold(){
    if(mode==='running')show('paused');
    else if(mode==='paused')show('running');
  }
  function cutscene(){
    scene=back?'home':'turn';clock=buffer=0;
    action.disabled=true;action.textContent=back?'Arrival':'Turning';
    board.classList.toggle('cinematic',true);
    get('level').textContent=back?'Start line':'Special level';
    get('title').textContent=back?'Reunion':'Turning point';
    note.textContent=back?'An electron is waiting at the start.':'The electron slows to a stop…';
    exitOffset=px()+dir()*(events[events.length-1].at-t)*speed();
  }
  function animateScene(dt){
    const was=clock;clock+=dt;
    if(scene==='turn'){
      const ratio=levels[level][3]*(1-ease(clock/brake))-returnRate(level)*ease((clock-flip)/(turnEnd-flip));
      const delta=rate*ratio*dt;
      travel+=delta;exitOffset-=delta;
      get('speed').textContent=Math.abs(ratio).toFixed(2)+'×';
      if(was<1.90 && clock>=1.90){
        board.classList.toggle('night',true);
        root.style.setProperty('--accent',neon[level]);
      }
      if(was<flip && clock>=flip){
        get('title').textContent='Return trip';note.textContent=returning;
      }
      if(clock>=turnEnd){
        checkpoint+=cleared;cleared=0;back=true;scene='run';
        clock=0;dust=[];wallTail=null;
        action.disabled=false;action.textContent='Jump';
        // The last outbound obstacle becomes the first return obstacle.
        plan(Math.max(1.24,(px()-exitOffset)/speed()));
      }
    }else{
      const delta=pan(clock/homePan)-pan(was/homePan);
      travel-=delta;exitOffset+=delta;
      if(was<meet && clock>=meet){
        get('title').textContent='Two photons';get('speed').textContent='γ + γ';
        note.textContent='The electron and positron meet at the starting point.';
      }
      if(clock>=finish){
        lostAt=performance.now();
        note.textContent=2*total+' diagrams cleared. Tap or press Space to play again.';
        get('level').textContent='Finish';get('count').textContent=2*total+' / '+2*total;
        show('won');
      }
    }
  }
  function step(dt){
    flash=Math.max(0,flash-dt/1.03);
    buffer=Math.max(0,buffer-dt);
    if(air>=0){
      air+=dt/(back ? .75 : jumpTime);
      if(air>=1){air=buffer>0?0:-1;buffer=0;}
      alt=air<0?0:4*apex*air*(1-air);
    }
    for(const p of dust){p.x+=p.vx*dt;p.y+=p.vy*dt;p.vy+=400*dt;p.life-=dt;}
    dust=dust.filter(p=>p.life>0);
    if(scene!=='run'){animateScene(dt);return;}
    t+=dt;travel+=dir()*speed()*dt;
    if(wallTail)wallTail.x-=dir()*speed()*dt;
    const o=events.find(q=>!q.passed);
    if(!o)return;
    const dx=(o.at-t)*speed();
    if(o.wall){
      if(dx<=0){
        checkpoint+=cleared;cleared=0;flash=1;
        wallTail={x:px()+dir()*dx,n:back?level:level+1};
        level+=dir();plan();burst(px(),floor-19-alt,22);
        note.textContent=back?returning:intro;
      }
      return;
    }
    const [half,h]=bounds[level][o.k];
    const nearX=Math.max(0,Math.abs(dx)-half),nearY=Math.max(0,alt+19-h);
    if(nearX*nearX+nearY*nearY<13*13){
      lostAt=performance.now();
      note.textContent=levels[level][4][o.k]+' ended this attempt. Your completed sections are safe.';
      show('over');return;
    }
    if(dx< -half-17){
      o.passed=true;cleared++;burst(px()-15*dir(),floor-18-alt,6);
      if(checkpoint+cleared>best){
        best=checkpoint+cleared;
        try{localStorage.setItem(statsKey,String(best));}catch(_){}
      }
      hud();
      if(cleared===levels[level][2]){
        if(back?level===0:level===levels.length-1)cutscene();
        else note.textContent='Next up · '+levels[level+dir()][0];
      }
    }
  }
  function loop(now){
    if(mode!=='running')return;
    let dt=Math.min(.06,(now-last)/1000);last=now;
    while(dt>0 && mode==='running'){
      const delta=Math.min(dt,1/120);step(delta);dt-=delta;
    }
    if(mode==='running'){draw();frame=requestAnimationFrame(loop);}
  }
  // Trigger on finger contact, without a second jump on release.
  for(const el of [canvas,action]){
    if('PointerEvent' in window){
      el.addEventListener('pointerdown',e=>{
        if(e.isPrimary && e.button===0){e.preventDefault();play();}
      });
      el.addEventListener('click',e=>{if(e.detail===0)play();});
    }else{
      el.addEventListener('touchstart',e=>{
        e.preventDefault();if(e.touches.length===1)play();
      },{passive:false});
      el.addEventListener('click',play);
    }
  }
  pause.addEventListener('click',()=>{hold();action.focus({preventScroll:true});});
  document.addEventListener('keydown',e=>{
    if(e.altKey||e.ctrlKey||e.metaKey||e.target.isContentEditable||
       e.target.closest('input, textarea, select, a, button:not(#vr-action)'))return;
    if(e.code==='Space'||e.key===' '||e.code==='KeyP'){
      e.preventDefault();if(!e.repeat)e.code==='KeyP'?hold():play();
    }
  });
  document.addEventListener('visibilitychange',()=>{if(document.hidden&&mode==='running')hold();});
  window.addEventListener('resize',resize);
  window.addEventListener('orientationchange',()=>{
    if(mode==='running') show('paused');
  });
  if('ResizeObserver' in window)new ResizeObserver(()=>{if(canvas.clientWidth)resize();}).observe(root);
  hud();resize();
})();
</script>
{% endraw %}
