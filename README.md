<!DOCTYPE html>
<html lang="tr">
<head>
  <script src="https://developer.eitaa.com/eitaa-web-app.js"></script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TankWar</title>
  <style>
#app{font-family:system-ui,sans-serif;background:#161a24;color:#eef;min-height:100dvh;box-sizing:border-box;padding:8px;display:flex;flex-direction:column;gap:8px;max-width:820px;margin:0 auto;position:relative}
.hud{display:flex;justify-content:space-between;flex-wrap:wrap;gap:6px;font-size:14px;background:#222a38;border-radius:10px;padding:8px 10px}
.hud b{color:#ffd23f}
canvas{width:100%;height:auto;aspect-ratio:800/480;border-radius:12px;background:#000;touch-action:none;display:block}
#msg{min-height:22px;font-size:15px;text-align:center;color:#ffd23f}
.panel{background:#222a38;border-radius:12px;padding:10px;display:flex;flex-direction:column;gap:8px}
.panel h3{margin:0;font-size:16px}
label{display:flex;flex-direction:column;gap:4px;font-size:15px}
input[type=range]{width:100%;height:36px;accent-color:#3b7dd8}
.row{display:flex;flex-wrap:wrap;gap:8px}
button{min-height:44px;padding:8px 12px;border:0;border-radius:10px;background:#3a4560;color:#fff;font-size:15px;cursor:pointer;flex:1 1 auto}
button:disabled{opacity:.4}
.wbtn.sel{background:#3b7dd8}
.fire{background:#d9534f;font-size:20px;font-weight:bold;min-height:56px}
.note{font-size:12px;opacity:.6;text-align:center;margin:0}
#overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);display:flex;align-items:center;justify-content:center;z-index:9}
#overlay[hidden]{display:none}
.box{background:#222a38;padding:20px;border-radius:14px;text-align:center;display:flex;flex-direction:column;gap:10px;max-width:300px}
.box h2{margin:0}
</style>
</head>
<body>
<div id='app'>
<header class='hud'>
<span>Round <b id='round'>1</b></span>
<span>$<b id='money'>0</b></span>
<span>Enemies <b id='left'>0</b></span>
<span>HP <b id='hp'>100</b></span>
<span>Blast <b id='blast'>1.00x</b></span>
</header>
<canvas id='game'></canvas>
<div id='msg'></div>
<div class='panel'>
<label>Cannon angle: <b id='angleVal'>45</b>&deg;<input id='angle' type='range' min='0' max='90' value='45'></label>
<label>Shot power: <b id='powerVal'>60</b><input id='power' type='range' min='10' max='100' value='60'></label>
<div id='weapons' class='row'></div>
<button id='fire' class='fire'>FIRE</button>
</div>
<div class='panel'>
<h3>Armory</h3>
<div id='shop' class='row'></div>
</div>
<p class='note'>Enemy tanks are computer-controlled. Blasts grow stronger each round. Progress is saved on this device.</p>
<div id='overlay' hidden><div class='box'><h2>Game Over</h2><p id='overMsg'></p><button id='restart' class='fire'>Play again</button></div></div>
</div>
<script>
function init(){
const W=800,H=480,G=380,STEP=1/120;
const WEAPONS={
std:{name:'Standard',radius:18,dmg:45,price:0,pack:0},
heavy:{name:'Heavy HE',radius:30,dmg:75,price:60,pack:3},
bunker:{name:'Bunker Buster',radius:46,dmg:110,price:150,pack:2}
};
const KEY='tankDuel.v1';
const $=id=>document.getElementById(id);
const cv=$('game'),ctx=cv.getContext('2d');
cv.width=W*2;cv.height=H*2;ctx.scale(2,2);
const clamp=(v,a,b)=>Math.min(b,Math.max(a,v));
const rnd=(a,b)=>a+Math.random()*(b-a);
let S={round:1,money:0,ammo:{heavy:0,bunker:0},sel:'std'};
try{const d=JSON.parse(localStorage.getItem(KEY)||'null');if(d){S.round=Math.max(1,d.round|0);S.money=Math.max(0,d.money|0);S.ammo.heavy=Math.max(0,((d.ammo&&d.ammo.heavy)|0));S.ammo.bunker=Math.max(0,((d.ammo&&d.ammo.bunker)|0));}}catch(e){}
function save(){try{localStorage.setItem(KEY,JSON.stringify({round:S.round,money:S.money,ammo:S.ammo}));}catch(e){}}
let terrain=new Float32Array(W),player,enemies=[],proj=null,phase='aim',queue=[],enemyDelay=0,booms=[],floats=[],acc=0,power=60;
const mult=()=>1+(S.round-1)*0.08;
const tankAt=x=>terrain[clamp(Math.round(x),0,W-1)];
const setMsg=t=>{$('msg').textContent=t;};
const newPlayer=()=>({isPlayer:true,x:90,angle:+$('angle').value,hp:100,max:100,alive:true,dir:1});
function genTerrain(){const p1=rnd(0,6),p2=rnd(0,6),p3=rnd(0,6),base=rnd(260,320);for(let x=0;x<W;x++){const y=base+70*Math.sin(x*0.009+p1)+40*Math.sin(x*0.023+p2)+14*Math.sin(x*0.057+p3);terrain[x]=clamp(y,140,H-30);}}
function muzzle(t){const a=t.angle*Math.PI/180,gy=tankAt(t.x);return{x:t.x+t.dir*Math.cos(a)*24,y:gy-14-Math.sin(a)*24};}
function traj(ox,oy,angle,pw,dir,keep){
const sp=40+pw*5.5,a=angle*Math.PI/180;
let x=ox,y=oy,vx=dir*sp*Math.cos(a),vy=-sp*Math.sin(a);const pts=[];
for(let i=0;i<8000;i++){
vy+=G*STEP;x+=vx*STEP;y+=vy*STEP;
if(keep&&i%10===0)pts.push([x,y]);
if(x<0||x>=W)break;
if(y>=tankAt(x))return{x,y,pts};
}
return{x:null,y:null,pts};
}
function solve(e){
const m=muzzle(e),noise=Math.max(0.25,1-S.round*0.07);
let best=null,bestErr=Infinity;
for(let a=5;a<=85;a+=2)for(let pw=15;pw<=100;pw+=2){
const r=traj(m.x,m.y,a,pw,-1,false);
if(r.x===null)continue;
const err=Math.abs(r.x-player.x);
if(err<bestErr){bestErr=err;best={a,pw};}
}
if(!best)best={a:45,pw:60};
return{a:clamp(best.a+rnd(-3,3)*noise,0,90),pw:clamp(best.pw+rnd(-4,4)*noise,10,100)};
}
function launch(owner,m,angle,pw,dir,w){const sp=40+pw*5.5,a=angle*Math.PI/180;return{owner,x:m.x,y:m.y,vx:dir*sp*Math.cos(a),vy:-sp*Math.sin(a),w,n:0,trail:[]};}
function enemyFire(e){const s=solve(e);e.angle=s.a;proj=launch('ai',muzzle(e),s.a,s.pw,-1,'std');acc=0;setMsg('Enemy tank fires!');}
function endShot(){
if(!player.alive){gameOver();return;}
if(enemies.every(e=>!e.alive)){roundWin();return;}
if(phase==='flying'){phase='enemy';queue=enemies.filter(e=>e.alive);enemyDelay=0.9;}
else if(phase==='enemy'){enemyDelay=0.9;}
renderUI();
}
function explode(x,y,wk,owner){
proj=null;
const w=WEAPONS[wk],m=mult(),r=w.radius*m;
for(let i=Math.max(0,Math.floor(x-r));i<=Math.min(W-1,Math.ceil(x+r));i++){
const dx=i-x,dd=r*r-dx*dx;
if(dd<=0)continue;
const d=Math.sqrt(dd);
if(terrain[i]>y-d)terrain[i]=Math.min(H-10,Math.max(terrain[i],y+d));
}
booms.push({x,y,r,t:0});
let hits=0,kills=0;
for(const t of [player,...enemies]){
if(!t.alive)continue;
const cy=tankAt(t.x)-8,d=Math.hypot(t.x-x,cy-y);
const dmg=Math.round(w.dmg*m*Math.max(0,1-d/(r*2)));
if(dmg<=0)continue;
t.hp=Math.max(0,t.hp-dmg);hits++;
floats.push({x:t.x,y:cy-26,text:'-'+dmg,t:0});
if(!t.isPlayer&&owner==='player')S.money+=Math.round(dmg*0.3);
if(t.hp<=0){t.alive=false;if(!t.isPlayer&&owner==='player'){S.money+=40;kills++;}}
}
if(owner==='player'){
setMsg(kills?'Tank destroyed! +$'+(40*kills):(hits?'Direct hit! Enemy damaged.':'Shell landed, no damage.'));
}else{
setMsg(hits?'Enemy shell hit you!':'Enemy shell landed.');
}
save();renderUI();endShot();
}
function stepProj(){
const p=proj;
p.vy+=G*STEP;p.x+=p.vx*STEP;p.y+=p.vy*STEP;p.n++;
p.trail.push([p.x,p.y]);if(p.trail.length>40)p.trail.shift();
if(p.x<0||p.x>=W){proj=null;setMsg('Shot flew off the map.');endShot();return;}
if(p.n>6){
for(const t of [player,...enemies]){
if(!t.alive)continue;
const gy=tankAt(t.x);
if(Math.abs(p.x-t.x)<=15&&p.y>=gy-16&&p.y<=gy+2){explode(p.x,p.y,p.w,p.owner);return;}
}
}
const gy=tankAt(p.x);
if(p.y>=gy)explode(p.x,gy-2,p.w,p.owner);
}
function roundWin(){
S.round++;S.money+=60+S.round*10;player.hp=Math.min(player.max,player.hp+30);
save();newRound();
setMsg('Round cleared! Bonus paid. Round '+S.round+': blasts are '+mult().toFixed(2)+'x stronger.');
}
function gameOver(){
phase='over';proj=null;
$('overMsg').textContent='You were destroyed in round '+S.round+' with $'+S.money+'.';
$('overlay').hidden=false;save();renderUI();
}
function newRound(){
genTerrain();
player.x=rnd(60,110);
const n=Math.min(4,1+Math.ceil(S.round/2));
enemies=[];
for(let i=0;i<n;i++){
const x=n===1?600:430+i*((740-430)/(n-1))+rnd(-8,8);
enemies.push({x:clamp(x,400,760),hp:100,max:100,alive:true,angle:rnd(35,55),dir:-1,isPlayer:false});
}
proj=null;phase='aim';renderUI();
}
function update(dt){
for(const b of booms)b.t+=dt;
booms=booms.filter(b=>b.t<0.5);
for(const f of floats){f.t+=dt;f.y-=25*dt;}
floats=floats.filter(f=>f.t<1);
if(proj){
acc=Math.min(acc+dt,0.1);
while(acc>=STEP&&proj){acc-=STEP;stepProj();}
}else if(phase==='enemy'){
enemyDelay-=dt;
if(enemyDelay<=0){
let e=null;
while(queue.length&&!e){const c=queue.shift();if(c.alive)e=c;}
if(e){enemyFire(e);}
else{phase='aim';setMsg('Your turn! Adjust angle and power, then fire.');renderUI();}
}
}
}
function drawTank(t){
const gy=tankAt(t.x);
if(!t.alive){ctx.fillStyle='#2a2a2a';ctx.fillRect(t.x-15,gy-6,30,6);return;}
ctx.fillStyle=t.isPlayer?'#3b7dd8':'#c94a3a';ctx.fillRect(t.x-15,gy-12,30,10);
ctx.fillStyle='#222';ctx.fillRect(t.x-16,gy-3,32,4);
ctx.fillStyle='#2b2b2b';ctx.beginPath();ctx.arc(t.x,gy-12,7,Math.PI,0);ctx.fill();
const m=muzzle(t);
ctx.strokeStyle='#222';ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(t.x,gy-12);ctx.lineTo(m.x,m.y);ctx.stroke();
ctx.fillStyle='#5a1a1a';ctx.fillRect(t.x-18,gy-32,36,5);
ctx.fillStyle='#2ecc40';ctx.fillRect(t.x-18,gy-32,36*t.hp/t.max,5);
ctx.strokeStyle='#fff';ctx.lineWidth=1;ctx.strokeRect(t.x-18,gy-32,36,5);
}
function draw(){
const sky=ctx.createLinearGradient(0,0,0,H);sky.addColorStop(0,'#4a90c2');sky.addColorStop(1,'#d6ecf7');
ctx.fillStyle=sky;ctx.fillRect(0,0,W,H);
const gr=ctx.createLinearGradient(0,150,0,H);gr.addColorStop(0,'#5b9b3a');gr.addColorStop(0.3,'#7a5c30');gr.addColorStop(1,'#3e2f1c');
ctx.beginPath();ctx.moveTo(0,H);
for(let x=0;x<W;x++)ctx.lineTo(x,terrain[x]);
ctx.lineTo(W-1,H);ctx.closePath();ctx.fillStyle=gr;ctx.fill();
ctx.beginPath();ctx.moveTo(0,terrain[0]);
for(let x=1;x<W;x++)ctx.lineTo(x,terrain[x]);
ctx.strokeStyle='#3d7a22';ctx.lineWidth=3;ctx.stroke();
for(const t of [player,...enemies])drawTank(t);
if(phase==='aim'&&player.alive){
const m=muzzle(player),r=traj(m.x,m.y,player.angle,power,1,true);
ctx.fillStyle='rgba(255,255,255,0.85)';
for(const [x,y] of r.pts){ctx.beginPath();ctx.arc(x,y,1.8,0,6.283);ctx.fill();}
}
if(proj){
ctx.strokeStyle='rgba(255,255,255,0.6)';ctx.lineWidth=1.5;
ctx.beginPath();
proj.trail.forEach(([x,y],i)=>{if(i)ctx.lineTo(x,y);else ctx.moveTo(x,y);});
ctx.stroke();
ctx.fillStyle='#ffd23f';ctx.beginPath();ctx.arc(proj.x,proj.y,3.5,0,6.283);ctx.fill();
}
for(const b of booms){
const k=b.t/0.5;
ctx.beginPath();ctx.arc(b.x,b.y,b.r*(0.4+k*0.8),0,6.283);
ctx.fillStyle='rgba(255,'+Math.round(200-120*k)+',60,'+(1-k).toFixed(2)+')';
ctx.fill();
}
ctx.font='bold 15px sans-serif';ctx.textAlign='center';
for(const f of floats){ctx.fillStyle='rgba(255,90,90,'+(1-f.t).toFixed(2)+')';ctx.fillText(f.text,f.x,f.y);}
}
function renderUI(){
$('round').textContent=S.round;
$('money').textContent=S.money;
$('blast').textContent=mult().toFixed(2)+'x';
$('left').textContent=enemies.filter(e=>e.alive).length;
$('hp').textContent=Math.max(0,player.hp);
for(const b of document.querySelectorAll('.wbtn')){
const k=b.dataset.k,w=WEAPONS[k];
b.textContent=w.name+' · '+(k==='std'?'∞':S.ammo[k]);
b.classList.toggle('sel',S.sel===k);
}
for(const b of document.querySelectorAll('.shopbtn')){
const k=b.dataset.k,w=WEAPONS[k];
b.textContent='+'+w.pack+' '+w.name+' · $'+w.price;
b.disabled=S.money<w.price;
}
$('fire').disabled=phase!=='aim'||!player.alive;
}
function buy(k){
const w=WEAPONS[k];
if(S.money<w.price){setMsg('Not enough money.');return;}
S.money-=w.price;S.ammo[k]+=w.pack;save();
setMsg('Bought '+w.pack+' x '+w.name+' shells.');
renderUI();
}
const wbox=$('weapons'),shop=$('shop');
for(const k of Object.keys(WEAPONS)){
const b=document.createElement('button');
b.className='wbtn';b.dataset.k=k;
b.addEventListener('click',()=>{S.sel=k;save();renderUI();});
wbox.appendChild(b);
if(k!=='std'){
const s=document.createElement('button');
s.className='shopbtn';s.dataset.k=k;
s.addEventListener('click',()=>buy(k));
shop.appendChild(s);
}
}
$('angle').addEventListener('input',e=>{player.angle=+e.target.value;$('angleVal').textContent=e.target.value;});
$('power').addEventListener('input',e=>{power=+e.target.value;$('powerVal').textContent=e.target.value;});
$('fire').addEventListener('click',()=>{
if(phase!=='aim'||!player.alive)return;
const k=S.sel;
if(k!=='std'){
if(S.ammo[k]<=0){setMsg('No '+WEAPONS[k].name+' shells left. Buy more in the Armory.');return;}
S.ammo[k]--;
}
proj=launch('player',muzzle(player),player.angle,power,1,k);
acc=0;phase='flying';save();
setMsg('Firing...');renderUI();
});
$('restart').addEventListener('click',()=>{
S.round=1;S.money=0;S.ammo={heavy:0,bunker:0};S.sel='std';
player=newPlayer();save();
$('overlay').hidden=true;
newRound();
setMsg('New game. Good luck, commander!');
});
player=newPlayer();
newRound();
setMsg('Round '+S.round+': your turn! Adjust angle and power, then fire.');
let last=performance.now();
function frame(now){
const dt=Math.min(0.05,(now-last)/1000);last=now;
update(dt);draw();
requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
}
if(document.readyState==='loading'){document.addEventListener('DOMContentLoaded',init);}else{init();}
</script>
</body>
</html>
