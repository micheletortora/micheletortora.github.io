---
layout: default
title: Vertex Run
permalink: /game/
---
{% raw %}
<div id="vertex-run" markdown="0" lang="en">
  <div class="vr-head">
    <h1>Vertex Run</h1>
    <div class="vr-score"><span>Cleared<b id="vr-count">00</b></span><span>Best<b id="vr-best">00</b></span></div>
  </div>
  <p>Help the electron jump over Feynman diagrams.</p>
  <div class="vr-board">
    <canvas width="840" height="326" tabindex="0" aria-label="Vertex Run. Press Space or tap to jump. P pauses the game."></canvas>
    <div class="vr-controls">
      <button id="vr-action" type="button">Start run</button>
      <span class="vr-help"><kbd>Space</kbd> or tap to jump</span>
      <button id="vr-pause" type="button" disabled>Pause</button>
    </div>
  </div>
  <div class="vr-note" role="status" aria-live="polite"></div>
</div>
<style>
#vertex-run {--ink:#152f43;--hot:#b83c1e;color:var(--ink);margin:1rem auto 3rem}
#vertex-run .vr-head,#vertex-run .vr-score,#vertex-run .vr-controls {display:flex;align-items:center;justify-content:space-between;gap:12px}
#vertex-run h1 {margin:0;border:0;padding:0;color:var(--ink);font:italic bold clamp(32px,6vw,52px)/1.15 Georgia,serif;letter-spacing:-.05em}
#vertex-run p {font:normal 17px/1.5 Georgia,serif;margin:12px 0 20px;text-align:left}
#vertex-run .vr-score {gap:clamp(14px,4vw,36px);text-align:right;font:600 11px/1.4 monospace;text-transform:uppercase;letter-spacing:.08em}
#vertex-run b {display:block;font:600 24px/1.1 monospace;letter-spacing:0}
#vertex-run #vr-count {color:var(--hot)}
#vertex-run .vr-board {border:1px solid #b1c6cb;border-radius:12px;overflow:hidden;background:#fcfbf5}
#vertex-run canvas {display:block;width:100%;height:auto;touch-action:manipulation;cursor:pointer;user-select:none;-webkit-user-select:none}
#vertex-run .vr-controls {padding:14px 18px;border-top:1px solid #cad7d8;background:#fffefa;font:14px/1.4 system-ui,sans-serif}
#vertex-run button {color:var(--ink);font:600 14px/1.2 system-ui,sans-serif;border:0;background:transparent;cursor:pointer;min-height:44px;padding:0 10px;touch-action:manipulation}
#vertex-run #vr-action {background:var(--ink);border-radius:7px;color:white;min-width:106px}
#vertex-run #vr-action:hover {background:#23536a}
#vertex-run button:disabled {opacity:.4;cursor:default}
#vertex-run :focus-visible {outline:3px solid #eb8b46;outline-offset:-3px}
#vertex-run kbd {font:13px monospace;padding:3px 7px;border:1px solid #b4c6ca;border-bottom-width:2px;border-radius:5px}
#vertex-run .vr-note {text-align:center;min-height:1.6em;margin-top:16px;font:italic 16px/1.45 Georgia,serif}
@media(max-width:550px){
  #vertex-run .vr-controls {gap:4px;padding:8px;font-size:12px}
  #vertex-run #vr-action {min-width:84px}
  #vertex-run button {padding:0 6px;font-size:13px}
  #vertex-run kbd {border:none;padding:0;font:inherit}
  #vertex-run .vr-score {font-size:9px}
  #vertex-run b {font-size:19px}
}
</style>
<script>
(() => {
  'use strict';
  const root = document.getElementById('vertex-run');
  const get = selector => root.querySelector(selector);
  const canvas = get('canvas'), ctx = canvas.getContext('2d');
  const action = get('#vr-action'), pause = get('#vr-pause'), note = get('.vr-note');
  const ink = '#152f43', teal = '#007b7a', red = '#ec5934', paper = '#fcfbf5';
  const ground = 257, H = 326, X = 86, tau = Math.PI * 2;
  const names = ['Photon exchange','Electron self-energy','Vacuum polarization','Vertex correction'];
  const widths = [66,90,90,82], heights = [74,49,46,74];
  const key = 'vertex-run.best.v1';
  let W = 840, mode = 'ready', score = 0, best = 0, travel = 0, clock = 0;
  let height = 0, velocity = 0, buffer = 0, objects = [], sparks = [], last = 0;
  let frame = 0, lostAt = -Infinity;
  try { best = Number(localStorage.getItem(key)) || 0; } catch (_) {}
  function updateScore() {
    get('#vr-count').textContent = String(score).padStart(2,'0');
    get('#vr-best').textContent = String(best).padStart(2,'0');
  }
  function resize() {
    const next = Math.min(900, Math.max(510, Math.round(canvas.clientWidth * 1.23)));
    if (mode === 'ready') W = next;
    const density = Math.max(1, Math.min(3, (window.devicePixelRatio || 1) * canvas.clientWidth / W));
    canvas.width = Math.round(W * density);
    canvas.height = Math.round(H * density);
    ctx.setTransform(canvas.width/W,0,0,canvas.height/H,0,0);
    if (mode === 'ready') objects = [{x:W*.64,k:0}];
    draw();
  }
  function path(points, color=ink, size=2) {
    ctx.beginPath();
    for (const [x,y] of points) ctx.lineTo(x,y);
    ctx.lineWidth=size; ctx.strokeStyle=color; ctx.stroke();
  }
  function dot(x,y,r,color) {
    ctx.beginPath(); ctx.arc(x,y,r,0,tau); ctx.fillStyle=color; ctx.fill();
  }
  function label(str,x,y,font,color=ink) {
    ctx.textAlign='center'; ctx.fillStyle=color; ctx.font=font; ctx.fillText(str,x,y);
  }
  function arrow(x,y,a) {
    ctx.save(); ctx.translate(x,y); ctx.rotate(a);
    ctx.fillStyle=ink; ctx.beginPath(); ctx.moveTo(5,0);
    ctx.lineTo(-4,-4); ctx.lineTo(-4,4); ctx.fill(); ctx.restore();
  }
  function fermion(a,b,c,d) {
    path([[a,b],[c,d]],ink,2.7);
    arrow((a+c)/2,(b+d)/2,Math.atan2(d-b,c-a));
  }
  function photon(x,y,u,v,n) {
    const len=Math.hypot(u-x,v-y);
    ctx.save(); ctx.translate(x,y); ctx.rotate(Math.atan2(v-y,u-x));
    path(Array.from({length:12*n+1},(_,i)=>[i*len/(12*n),3.7*Math.sin(tau*i/12)]),teal,2.6);
    ctx.restore();
  }
  function diagram(o) {
    ctx.save(); ctx.translate(o.x,ground-3);
    const k=o.k;
    let nodes;
    if (k===0) {
      for (const x of [-21,21]) {
        fermion(x*1.55,0,x,-35); fermion(x,-35,x*1.55,-70);
      }
      photon(-21,-35,21,-35,4); nodes=[[-21,-35],[21,-35]];
    } else if (k===1) {
      fermion(-45,-9,-25,-9); fermion(-25,-9,25,-9); fermion(25,-9,45,-9);
      const arc=[];
      for(let i=0;i<=96;i++) {
        const a=i*Math.PI/96, r=25+3.4*Math.sin(16*a);
        arc.push([r*Math.cos(a),-9-1.22*r*Math.sin(a)]);
      }
      path(arc,teal,2.6); nodes=[[-25,-9],[25,-9]];
    } else if(k===2) {
      photon(-45,-21,-20,-21,3); photon(20,-21,45,-21,3);
      ctx.beginPath(); ctx.arc(0,-21,20,0,tau); ctx.lineWidth=2.7; ctx.strokeStyle=ink; ctx.stroke();
      arrow(0,-41,0); arrow(0,-1,Math.PI); nodes=[[-20,-21],[20,-21]];
    } else {
      fermion(-41,-1,-25,-15); fermion(-25,-15,0,-38);
      fermion(0,-38,25,-15); fermion(25,-15,41,-1);
      photon(-25,-15,25,-15,5); photon(0,-38,0,-70,3);
      nodes=[[-25,-15],[0,-38],[25,-15]];
    }
    for(const [x,y] of nodes) dot(x,y,4,ink);
    ctx.restore();
  }
  function electron() {
    const y=ground-31-height, stride=height>0 ? 1 : mode==='running' ? Math.sin(travel/11) : 0;
    ctx.save(); ctx.translate(X,y);
    for(let i=0;i<3;i++) path([[-34-i*6,-8+i*8],[-26,i*8-8]],'#db7951',2);
    for(const side of [-1,1]) {
      const fx=side*(8+9*stride), fy=height>0 ? 22 : 29-Math.max(0,side*stride*8);
      path([[side*7,16],[fx,fy],[fx+6,fy]],ink,3.8);
    }
    dot(0,0,22,ink); dot(0,0,19.5,red);
    path([[-14,-9],[-6,-9]],paper,3);
    for(const x of [4,13]) {
      if(mode==='over') {
        path([[x-2,-5],[x+2,-1]],ink); path([[x-2,-1],[x+2,-5]],ink);
      } else {
        dot(x,-3,3.7,paper); dot(x+1,-3,2,ink);
      }
    }
    path([[3,6],[7,8],[11,6]],ink,1.8);
    ctx.restore();
  }
  function draw() {
    ctx.lineCap=ctx.lineJoin='round';
    ctx.fillStyle=paper; ctx.fillRect(0,0,W,H);
    for(let x=-(travel*.16%24);x<W;x+=24) path([[x,0],[x,H]],'#e4edeb',1);
    for(let y=ground%24;y<H;y+=24) path([[0,y],[W,y]],'#e4edeb',1);
    // Faint tracks in a bubble chamber.
    for(let x=W*.38-(travel*.32%460)-460;x<W+250;x+=460) {
      for(let j=0;j<3;j++) {
        const track=[];
        for(let i=0;i<=150;i++) {
          const a=i*.049, r=(150-i)*(.54+j*.2);
          track.push([x+r*Math.cos(a),98+j*18+r*Math.sin(a)]);
        }
        path(track,'#d7e5e3',1.25);
      }
    }
    path([[0,ground],[W,ground]],ink,2);
    for(let x=-(travel%100);x<=W;x+=100) {
      for(let i=0;i<10;i++) path([[x+10*i,ground+2],[x+10*i,ground+(i===0?12:5)]],'#90a5aa',1);
    }
    if(mode==='ready'){
      const end=objects[0].x;
      ctx.setLineDash([3,7]);
      path(Array.from({length:61},(_,i)=>[X+(end-X)*i/60,ground-31-132*(1-(i/60-1)**2)]),'#d78661',2);
      ctx.setLineDash([]);
      label('e⁻',X,ground-75,'italic 24px Georgia');
    }
    for(const o of objects) diagram(o);
    electron();
    for(const p of sparks) {
      ctx.globalAlpha=Math.min(1,p.life*4);
      dot(p.x,p.y,p.size,p.color);
    }
    ctx.globalAlpha=1;
    const target=objects.find(o=>!o.passed);
    if(target) label(names[target.k],W/2,ground+45,'16px monospace',teal);
    if(mode==='over'||mode==='paused') {
      ctx.fillStyle='rgba(252,251,245,.87)'; ctx.fillRect(0,0,W,H);
      label(mode==='over'?'Scattered!':'Paused',W/2,144,'italic bold 46px Georgia');
      label(mode==='over'?'Space or tap to try again':'Space or tap to resume',W/2,186,'19px system-ui');
    }
  }
  function setMode(next) {
    mode=next;
    action.textContent={ready:'Start run',running:'Jump',paused:'Resume',over:'Try again'}[mode];
    pause.disabled=mode!=='running';
    if(mode!=='running') {
      cancelAnimationFrame(frame);
      draw();
    } else {
      last=performance.now();
      frame=requestAnimationFrame(loop);
    }
  }
  function burst(cx,cy,color) {
    for(let i=0;i<9;i++) sparks.push({
      x:cx,y:cy,vx:Math.random()*160-105,vy:-40-Math.random()*130,
      size:1+Math.random()*2,life:.36,color
    });
  }
  function jump() {
    velocity=648; buffer=0;
    burst(X-8,ground-3,red);
  }
  function play() {
    if(mode==='paused') { setMode('running'); return; }
    if(mode==='over' && performance.now()-lostAt<350) return;
    if(mode!=='running') {
      mode='ready'; score=travel=clock=height=velocity=buffer=0;
      sparks=[]; note.textContent=''; updateScore(); resize();
      objects=[{x:W*.88,k:0}];
      setMode('running');
      return;
    }
    if(height===0) jump();
    else if(velocity<0) buffer=.11;
  }
  function hold() {
    if(mode==='running') setMode('paused');
    else if(mode==='paused') setMode('running');
  }
  function step(dt) {
    clock+=dt;
    const speed=Math.min(445,265+clock*4.5)*(W<640?.91:1);
    travel+=speed*dt;
    buffer=Math.max(0,buffer-dt);
    height+=velocity*dt-780*dt*dt; velocity-=1560*dt;
    if(height<=0) {
      height=velocity=0;
      if(buffer>0) jump();
    }
    for(const p of sparks) {
      p.x+=p.vx*dt; p.y+=p.vy*dt; p.vy+=380*dt; p.life-=dt;
    }
    sparks=sparks.filter(p=>p.life>0);
    for(const o of objects) {
      o.x-=speed*dt;
      const half=widths[o.k]/2;
      if(Math.abs(o.x-X)<half+12 && height+9<heights[o.k]) {
        lostAt=performance.now();
        note.textContent=names[o.k]+' ended your run. You cleared '+score+(score===1?' diagram.':' diagrams.');
        setMode('over'); return;
      }
      if(!o.passed && o.x+half+12<X) {
        o.passed=true;
        score++; burst(X-21,ground-height-15,teal);
        if(score>best) {
          best=score;
          try { localStorage.setItem(key,String(best)); } catch (_) {}
        }
        updateScore();
      }
    }
    objects=objects.filter(o=>o.x>-60);
    const tail=objects[objects.length-1];
    if(!tail || tail.x<W+55-speed*1.48) {
      const k=tail ? (tail.k+1+Math.floor(Math.random()*3))%4 : (score+Math.floor(Math.random()*4))%4;
      objects.push({x:W+55+Math.random()*speed*.21,k});
    }
  }
  function loop(now) {
    if(mode!=='running') return;
    let dt=Math.min(.06,(now-last)/1000);
    last=now;
    while(dt>0 && mode==='running') {
      const delta=Math.min(dt,1/120);
      step(delta); dt-=delta;
    }
    if(mode==='running') {
      draw(); frame=requestAnimationFrame(loop);
    }
  }
  action.addEventListener('click',play);
  canvas.addEventListener('click',play);
  pause.addEventListener('click',()=>{ hold(); action.focus({preventScroll:true}); });
  document.addEventListener('keydown',e=>{
    if(e.altKey||e.ctrlKey||e.metaKey||e.target.isContentEditable||
       e.target.closest('input, textarea, select, a, button:not(#vr-action)')) return;
    if(e.code==='Space'||e.key===' '||e.code==='KeyP') {
      e.preventDefault();
      if(!e.repeat) e.code==='KeyP'?hold():play();
    }
  });
  document.addEventListener('visibilitychange',()=>{ if(document.hidden&&mode==='running') hold(); });
  window.addEventListener('resize',resize);
  updateScore(); resize();
})();
</script>
{% endraw %}
