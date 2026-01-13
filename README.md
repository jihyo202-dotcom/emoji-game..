# emoji-game..
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Emoji Platformer</title>
<style>
body{margin:0;overflow:hidden;background:#000}
canvas{background:#9ad9ff;display:block;margin:auto}
.btn{position:fixed;bottom:20px;width:70px;height:70px;border-radius:50%;
background:rgba(0,0,0,0.5);color:#fff;font-size:30px;
line-height:70px;text-align:center;user-select:none}
#left{left:20px} #right{left:110px} #jump{right:20px}
.hud{position:fixed;top:10px;left:10px;color:white;font-size:18px}
.center{position:fixed;top:50%;left:50%;
transform:translate(-50%,-50%);
font-size:56px;font-weight:bold;color:white;display:none;
text-shadow:3px 3px 0 #000}
</style>
</head>
<body>

<div class="hud" id="hud">1-1 Coins:0 Deaths:0</div>
<div class="center" id="msg"></div>
<canvas id="c" width="800" height="400"></canvas>

<div id="left" class="btn">⬅</div>
<div id="right" class="btn">➡</div>
<div id="jump" class="btn">⬆</div>

<script>
const c=document.getElementById('c'),ctx=c.getContext('2d');
const hud=document.getElementById('hud'),msg=document.getElementById('msg');
const keys={}; let camX=0,coins=0,deaths=0,level=0,gameOver=false;
const maps=['1-1','1-2','1-3'];

const player={x:50,y:0,vy:0,on:false,speed:4,power:false};

const AudioCtx=window.AudioContext||window.webkitAudioContext;
const actx=new AudioCtx();
function beep(f,t){
  const o=actx.createOscillator(),g=actx.createGain();
  o.frequency.value=f;o.connect(g);g.connect(actx.destination);
  o.start();g.gain.setValueAtTime(0.2,actx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001,actx.currentTime+t);
  o.stop(actx.currentTime+t);
}

function btn(id,k){
  const b=document.getElementById(id);
  b.ontouchstart=()=>keys[k]=true;
  b.ontouchend=()=>keys[k]=false;
}
btn('left','l');btn('right','r');btn('jump','j');

let ground,blocks,qblocks,items,mon,flag;

function loadMap(){
  camX=0; coins=0;
  player.x=50; player.y=0; player.vy=0;
  player.power=false; gameOver=false;
  msg.style.display='none';

  ground=[]; let gy=320;
  for(let i=0;i<260;i++){
    gy+=(Math.random()-0.5)*20;
    gy=Math.max(260,Math.min(340,gy));
    ground.push({x:i*40,y:gy});
  }

  qblocks=[]; items=[]; mon=[];
  for(let i=0;i<25;i++)
    qblocks.push({x:400+i*200,y:220,used:false});

  for(let i=0;i<15;i++)
    mon.push({x:600+i*350,y:0,vy:0,
      dir:Math.random()>0.5?1:-1,dead:false});

  flag={x:ground.length*40-120,y:200};
}
loadMap();

function hit(a,b){
  return a.x+40>b.x&&a.x<b.x+40&&a.y+40>b.y&&a.y<b.y+40;
}

function drawEmoji(e,x,y){
  ctx.font='40px serif';
  ctx.fillText(e,x,y+38);
}

c.addEventListener('touchstart',()=>actx.resume(),{once:true});

function loop(){
  ctx.clearRect(0,0,800,400);
  if(gameOver)return;

  if(keys.l)player.x-=player.speed;
  if(keys.r)player.x+=player.speed;

  player.vy+=0.8; player.y+=player.vy; player.on=false;

  ground.forEach(g=>{
    if(hit(player,g)&&player.vy>0){
      player.y=g.y-40; player.vy=0; player.on=true;
    }
  });

  qblocks.forEach(b=>{
    if(!b.used&&hit(player,b)&&player.vy<0){
      b.used=true; beep(600,0.1);
      if(Math.random()<0.8)
        items.push({x:b.x,y:b.y-40,type:'coin'});
      else
        items.push({x:b.x,y:b.y-40,type:'mush'});
    }
  });

  if(keys.j&&player.on){
    player.vy=-14; beep(300,0.05);
  }

  items.forEach(it=>{
    if(hit(player,it)){
      if(it.type==='coin'){coins++; beep(900,0.1);}
      else{player.power=true; player.speed=6; beep(400,0.2);}
      it.x=-999;
    }
  });

  mon.forEach(m=>{
    if(m.dead)return;
    m.vy+=0.8; m.y+=m.vy;
    ground.forEach(g=>{
      if(hit(m,g)&&m.vy>0){m.y=g.y-40; m.vy=0;}
    });
    m.x+=m.dir*1.2;

    if(hit(player,m)){
      if(player.vy>0){
        m.dead=true; player.vy=-10; beep(120,0.2);
      }else{
        deaths++; gameOver=true;
        msg.innerText='GAME OVER';
        msg.style.display='block';
      }
    }
  });

  if(hit(player,flag)){
    beep(700,0.3);
    msg.innerText='CLEAR!';
    msg.style.display='block';
    setTimeout(()=>{
      level++;
      if(level>=3) msg.innerText='ALL CLEAR 🎉';
      else loadMap();
    },1200);
  }

  camX=player.x-120;

  ground.forEach(g=>{
    ctx.fillStyle='#3cb371';
    ctx.fillRect(g.x-camX,g.y,40,40);
  });

  qblocks.forEach(b=>{
    ctx.fillStyle=b.used?'#999':'#f2c94c';
    ctx.fillRect(b.x-camX,b.y,40,40);
  });

  items.forEach(it=>{
    drawEmoji(it.type==='coin'?'🪙':'🍄',it.x-camX,it.y);
  });

  mon.forEach(m=>{
    if(!m.dead) drawEmoji('👾',m.x-camX,m.y);
  });

  drawEmoji('🚩',flag.x-camX,flag.y);
  drawEmoji(player.power?'🏃':'🧍',player.x-camX,player.y);

  hud.innerText=`${maps[level]} Coins:${coins} Deaths:${deaths}`;
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
