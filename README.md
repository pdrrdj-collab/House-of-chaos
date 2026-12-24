
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>HOUSE OF CHAOS</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090911;color:white;font-family:Arial;overflow:hidden;touch-action:none}
canvas{display:block;width:100vw;height:100dvh}
#hud{position:fixed;inset:0;pointer-events:none;padding:14px}
.top{display:flex;justify-content:space-between;align-items:start}
.panel{background:#090911bb;border:1px solid #b99a5a;padding:9px;border-radius:10px;font-size:12px}
.bar{height:8px;width:130px;background:#444;border-radius:8px;margin-top:5px;overflow:hidden}
.fill{height:100%;background:#42dc94;width:100%}
#bossbar{background:#e44}
#message{position:absolute;top:20%;left:50%;transform:translateX(-50%);text-align:center;background:#111b;padding:10px 16px;border-radius:10px;font-weight:bold}
#controls{position:fixed;bottom:20px;left:0;right:0;display:flex;justify-content:space-between;align-items:end;padding:12px;pointer-events:none}
#pad{display:grid;grid-template-columns:repeat(3,48px);gap:5px;pointer-events:auto}
button{background:#30243d;color:white;border:1px solid #a68bba;border-radius:13px;font-weight:bold;min-height:46px;touch-action:none}
#pad button{font-size:20px}
#actions{display:grid;grid-template-columns:repeat(2,65px);gap:7px;pointer-events:auto}
#actions button{font-size:12px}
#start{position:fixed;inset:0;background:#090911ee;display:flex;align-items:center;justify-content:center;text-align:center;padding:25px}
#start button{padding:16px 35px;background:#9a6236;font-size:17px}
.small{font-size:11px;color:#d5c5a5}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
 <div class="top">
  <div class="panel"><b>🏠 HOUSE OF CHAOS</b><br><span id="room">LIVING ROOM</span><div class="bar"><div class="fill" id="hp"></div></div><span id="health">100 HP</span></div>
  <div class="panel">SCORE <b id="score">0000</b><br>BOSS<div class="bar"><div class="fill" id="bossbar"></div></div><span id="bhp">100 HP</span></div>
 </div>
 <div id="message">WELCOME TO THE HOUSE</div>
</div>
<div id="controls">
 <div id="pad">
  <span></span><button data-key="up">▲</button><span></span>
  <button data-key="left">◀</button><button data-key="down">▼</button><button data-key="right">▶</button>
 </div>
 <div id="actions">
  <button id="attack">⚔️<br>ATTACK</button>
  <button id="jump">⬆️<br>JUMP</button>
  <button id="dodge">💨<br>DODGE</button>
  <button id="special">⚡<br>FINISHER</button>
 </div>
</div>
<div id="start">
 <div>
  <div style="font-size:38px">🏆</div>
  <h1 style="color:#e7bd78">HOUSE OF CHAOS</h1>
  <p>THE CREATOR BATTLE BEGINS</p>
  <p class="small">Explore the mansion. Collect coins. Defeat the rival boss.</p>
  <button id="play">START GAME</button>
 </div>
</div>
<script>
const c=document.getElementById('game'),ctx=c.getContext('2d');
let w,h,player,boss,score,room,keys={},coins,started=false,dead=false,won=false;
let attack=0,dodge=0,particles=[],camera=0;
const roomNames=['LIVING ROOM','ROYAL KITCHEN','SECRET GARDEN','CONFESSION ROOM','FINAL ARENA'];
function resize(){w=c.width=innerWidth*devicePixelRatio;h=c.height=innerHeight*devicePixelRatio;ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);w=innerWidth;h=innerHeight}
addEventListener('resize',resize);resize();
function reset(){
 player={x:0,z:0,hp:100,jump:0,face:1};
 boss={x:3,z:-4,hp:100};
 score=0;room=0;dead=false;won=false;attack=0;dodge=0;
 coins=Array.from({length:5},(_,i)=>({x:-5+i*2.5,z:-2-(i%2)*2,got:false}));
 update();
}
function update(){
 document.getElementById('hp').style.width=player.hp+'%';
 document.getElementById('health').textContent=player.hp+' HP';
 document.getElementById('bossbar').style.width=boss.hp+'%';
 document.getElementById('bhp').textContent=boss.hp+' HP';
 document.getElementById('score').textContent=String(score).padStart(4,'0');
 document.getElementById('room').textContent=roomNames[room];
}
function msg(t){document.getElementById('message').textContent=t}
function project(x,z,y=0){
 let scale= Math.min(w,h)*.065/(1+z*.045);
 return {x:w/2+(x-player.x)*scale*1.6,y:h*.54+(player.z-z)*scale*.7-y*scale,s:scale};
}
function polygon(points,color){
 ctx.fillStyle=color;ctx.beginPath();
 points.forEach((p,i)=>{let q=project(...p);i?ctx.lineTo(q.x,q.y):ctx.moveTo(q.x,q.y)});
 ctx.closePath();ctx.fill();
}
function block(x,z,sx,sz,y,color){
 let a=project(x-sx/2,z-sz/2),b=project(x+sx/2,z-sz/2),d=project(x-sx/2,z+sz/2),e=project(x+sx/2,z+sz/2);
 let hh=y*a.s;
 polygon([[x-sx/2,z-sz/2],[x+sx/2,z-sz/2],[x+sx/2,z+sz/2],[x-sx/2,z+sz/2]],color);
 polygon([[x-sx/2,z-sz/2,y],[x+sx/2,z-sz/2,y],[x+sx/2,z-sz/2],[x-sx/2,z-sz/2]],'#ffffff25');
}
function person(x,z,isPlayer){
 let p=project(x,z,0),s=p.s;
 ctx.save();ctx.translate(p.x,p.y);
 ctx.fillStyle='#0008';ctx.beginPath();ctx.ellipse(0,0,s*.38,s*.13,0,0,7);ctx.fill();
 ctx.fillStyle='#171a24';
 ctx.fillRect(-s*.19,-s*.49,s*.15,s*.48);
 ctx.fillRect(s*.04,-s*.49,s*.15,s*.48);
 ctx.fillStyle=isPlayer?'#b44743':'#654b9b';
 ctx.fillRect(-s*.27,-s*1.12,s*.54,s*.65);
 ctx.fillStyle='#b98262';
 ctx.beginPath();ctx.arc(0,-s*1.3,s*.19,0,7);ctx.fill();
 ctx.fillStyle='#211512';ctx.beginPath();ctx.arc(0,-s*1.35,s*.2,Math.PI,Math.PI*2);ctx.fill();
 ctx.strokeStyle='#c69b7b';ctx.lineWidth=s*.12;
 ctx.beginPath();ctx.moveTo(-s*.23,-s*.95);ctx.lineTo(-s*.39,-s*.55);ctx.moveTo(s*.23,-s*.95);ctx.lineTo(s*.4,-s*.6);ctx.stroke();
 ctx.fillStyle='#d8b56c';ctx.fillRect(-s*.28,-s*.56,s*.56,s*.07);
 if(isPlayer){ctx.fillStyle='white';ctx.font='bold 12px Arial';ctx.textAlign='center';ctx.fillText('YOU',0,-s*1.65)}
 if(attack>0&&isPlayer){ctx.strokeStyle='#ffe3a0';ctx.lineWidth=5;ctx.beginPath();ctx.arc(s*.5,-s*.8,s*.5,-1,1);ctx.stroke()}
 ctx.restore();
}
function draw(){
 let g=ctx.createLinearGradient(0,0,0,h);
 g.addColorStop(0,'#171627');g.addColorStop(1,'#65504a');
 ctx.fillStyle=g;ctx.fillRect(0,0,w,h);
 // luxury mansion walls
 polygon([[-12,-12],[12,-12],[12,12],[-12,12]],'#8d7462');
 polygon([[-12,-12],[12,-12],[12,-12,7],[-12,-12,7]],'#393044');
 for(let x=-9;x<=9;x+=4){
  let p=project(x,-11,3);
  ctx.fillStyle='#f5c77b66';ctx.fillRect(p.x-20,p.y-25,40,60);
 }
 // floor decoration
 for(let z=-10;z<12;z+=2){
  let p=project(-10,z),q=project(10,z);
  ctx.strokeStyle='#d4b58b44';ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(p.x,p.y);ctx.lineTo(q.x,q.y);ctx.stroke();
 }
 if(room===0){
  block(-6,-2,4,2,1.2,'#98464e');block(6,-2,4,2,1.2,'#98464e');block(0,-1,3,2,.5,'#564239');
 }else if(room===1){
  for(let x=-6;x<=6;x+=4)block(x,-4,2,1,2,'#658985');
 }else if(room===2){
  for(let x=-7;x<=7;x+=3){block(x,-5,.5,.5,2,'#3d7750')}
 }else{
  block(0,-7,10,1,1,'#a87943');
 }
 coins.forEach(t=>{if(!t.got){let p=project(t.x,t.z,1);ctx.fillStyle='#ffd15c';ctx.beginPath();ctx.arc(p.x,p.y,Math.max(3,p.s*.15),0,7);ctx.fill()}});
 person(boss.x,boss.z,false);
 person(player.x,player.z,true);
 particles.forEach(p=>{let q=project(p.x,p.z,p.y);ctx.fillStyle=p.color;ctx.beginPath();ctx.arc(q.x,q.y,4,0,7);ctx.fill();p.life--});
 particles=particles.filter(p=>p.life>0);
}
function attackNow(finisher=false){
 if(dead||won)return;
 if(Math.hypot(player.x-boss.x,player.z-boss.z)>2.5){msg('GET CLOSER TO THE BOSS!');return}
 if(finisher&&score<100){msg('NEED 100 POINTS FOR FINISHER');return}
 if(finisher)score-=100;
 boss.hp=Math.max(0,boss.hp-(finisher?50:22));attack=12;score+=finisher?100:30;
 for(let i=0;i<12;i++)particles.push({x:boss.x+(Math.random()-.5),z:boss.z+(Math.random()-.5),y:Math.random()*2,life:20,color:'#ffd477'});
 if(boss.hp<=0){
  score+=300;msg('🏆 BOSS DEFEATED!');
  if(room===4){won=true;msg('👑 YOU ARE THE HOUSE CHAMPION!')}
  else setTimeout(nextRoom,1200);
 }else msg(finisher?'⚡ ROYAL FINISHER!':'⚔️ SWORD ATTACK!');
 update();
}
function nextRoom(){
 if(dead||won)return;
 room++;player.hp=Math.min(100,player.hp+25);
 boss={x:3,z:-4,hp:100};
 coins=Array.from({length:5},(_,i)=>({x:-5+i*2.5,z:-2-(i%2)*2,got:false}));
 msg('WELCOME TO '+roomNames[room]);update();
}
function tick(){
 if(started&&!dead&&!won){
  let dx=(keys.right?1:0)-(keys.left?1:0);
  let dz=(keys.up?1:0)-(keys.down?1:0);
  let speed=dodge>0?.24:.09;
  let len=Math.hypot(dx,dz)||1;
  player.x=Math.max(-8,Math.min(8,player.x+dx/len*speed));
  player.z=Math.max(-9,Math.min(9,player.z+dz/len*speed));
  if(dx)player.face=dx;
  if(player.jump>0)player.jump=Math.max(0,player.jump-.07);
  coins.forEach(t=>{if(!t.got&&Math.hypot(player.x-t.x,player.z-t.z)<.8){t.got=true;score+=50;msg('🪙 TREASURE +50');update()}});
  let dxB=player.x-boss.x,dzB=player.z-boss.z,d=Math.hypot(dxB,dzB);
  if(d>1.3){boss.x+=dxB/d*.025;boss.z+=dzB/d*.025}
  if(d<1.2&&Math.random()<.008){player.hp=Math.max(0,player.hp-8);msg('💥 BOSS ATTACK!');if(!player.hp){dead=true;msg('GAME OVER - RESTART')}}
  if(attack>0)attack--;if(dodge>0)dodge--;
  update();
 }
 draw();requestAnimationFrame(tick);
}
document.querySelectorAll('[data-key]').forEach(b=>{
 let k=b.dataset.key;
 b.onpointerdown=e=>{e.preventDefault();keys[k]=true};
 b.onpointerup=b.onpointerleave=b.onpointercancel=()=>keys[k]=false;
});
document.getElementById('attack').onclick=()=>attackNow();
document.getElementById('special').onclick=()=>attackNow(true);
document.getElementById('jump').onclick=()=>{player.jump=1;msg('JUMP!')};
document.getElementById('dodge').onclick=()=>{dodge=15;player.x+=player.face*.9;msg('PERFECT DODGE!')};
document.getElementById('play').onclick=()=>{reset();started=true;document.getElementById('start').style.display='none';msg('DEFEAT THE RIVAL CREATOR!')};
addEventListener('keydown',e=>{
 let k=e.key.toLowerCase();
 if(k==='w'||k==='arrowup')keys.up=true;
 if(k==='s'||k==='arrowdown')keys.down=true;
 if(k==='a'||k==='arrowleft')keys.left=true;
 if(k==='d'||k==='arrowright')keys.right=true;
 if(k==='j')attackNow();if(k==='k')attackNow(true);
 if(k===' ')player.jump=1;
 if(k==='shift')document.getElementById('dodge').click();
});
addEventListener('keyup',e=>{
 let k=e.key.toLowerCase();
 if(k==='w'||k==='arrowup')keys.up=false;
 if(k==='s'||k==='arrowdown')keys.down=false;
 if(k==='a'||k==='arrowleft')keys.left=false;
 if(k==='d'||k==='arrowright')keys.right=false;
});
reset();tick();
</script>
</body>
</html>
