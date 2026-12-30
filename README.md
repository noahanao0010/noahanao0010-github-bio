<!-- ===== BIO GAME : Catch The Shawl ===== -->
<div id="bioGame" style="background:#0B3D2E;color:#F7F1DE;border-radius:24px;padding:20px;max-width:520px;margin:auto;text-align:center;font-family:Inter,sans-serif">
  <h3 style="font-family:'Playfair Display',serif;font-size:24px;margin:0">🧣 Catch The Shawl Game</h3>
  <p style="font-size:13px;opacity:.85;margin:6px 0 10px">Move basket • Catch shawl, honey, tea • Miss = lose life</p>
  <div style="display:flex;justify-content:space-between;font-size:14px;font-weight:700;margin-bottom:8px">
    <span>⭐ Score: <span id="gScore">0</span></span>
    <span>❤️ Lives: <span id="gLives">❤️❤️❤️</span></span>
    <span>🏆 Best: <span id="gBest">0</span></span>
  </div>
  <canvas id="gameCanvas" width="460" height="320" style="background:linear-gradient(180deg,#0E5A4A,#0B3D2E);border:2px solid #C9A227;border-radius:16px;width:100%;height:auto;touch-action:none"></canvas>
  <div style="margin-top:10px;display:flex;gap:8px;justify-content:center;flex-wrap:wrap">
    <button onclick="startGame()" style="background:#C9A227;color:#0B3D2E;border:none;padding:10px 18px;border-radius:99px;font-weight:800;cursor:pointer">▶ Play Game</button>
    <button onclick="moveLeft()" style="background:rgba(255,255,255,.15);color:#F7F1DE;border:1px solid rgba(255,255,255,.3);padding:10px 16px;border-radius:99px;cursor:pointer">⬅ Left</button>
    <button onclick="moveRight()" style="background:rgba(255,255,255,.15);color:#F7F1DE;border:1px solid rgba(255,255,255,.3);padding:10px 16px;border-radius:99px;cursor:pointer">Right ➡</button>
  </div>
  <p id="gMsg" style="font-size:13px;margin-top:8px;color:#C9A227;font-weight:700">Tap Play to start!</p>
</div>

<script>
const cv=document.getElementById('gameCanvas'),ctx=cv.getContext('2d');
let basketX=200,basketW=70,items=[],score=0,lives=3,playing=false,animId,best=+localStorage.getItem('shawlBest')||0;
document.getElementById('gBest').innerText=best;
const emojis=['🧣','🍯','🍵','🎋','🏺'];
const colors=['#C9A227','#F7F1DE','#7ED3B2'];

function drawBasket(){
  ctx.font='42px serif';ctx.textAlign='center';
  ctx.fillText('🧺',basketX+basketW/2,305);
  ctx.fillStyle='#C9A227';ctx.fillRect(basketX,295,basketW,6);
}
function spawn(){
  items.push({x:Math.random()*420+20,y:-20,e:emojis[Math.floor(Math.random()*emojis.length)],s:2+Math.random()*2.2,rot:Math.random()*360});
}
function loop(){
  if(!playing)return;
  ctx.clearRect(0,0,460,320);
  // bg dots
  ctx.fillStyle='rgba(255,255,255,.15)';
  for(let i=0;i<20;i++){ctx.beginPath();ctx.arc((i*73)%460,(i*47)%320,2,0,7);ctx.fill();}
  drawBasket();
  items=items.filter(it=>it.y<330);
  items.forEach(it=>{
    it.y+=it.s; it.rot+=2;
    ctx.save();ctx.translate(it.x,it.y);ctx.rotate(it.rot*Math.PI/180);
    ctx.font='30px serif';ctx.textAlign='center';ctx.fillText(it.e,0,0);ctx.restore();
    // catch check
    if(it.y>275 && it.y<310 && it.x>basketX-10 && it.x<basketX+basketW+10){
      score+=10; it.y=999;
      document.getElementById('gScore').innerText=score;
      document.getElementById('gMsg').innerText='🎉 Caught! +10';
      if(score>best){best=score;localStorage.setItem('shawlBest',best);document.getElementById('gBest').innerText=best;}
    }
    if(it.y>320 && it.y<330){
      lives--; it.y=999;
      document.getElementById('gLives').innerText='❤️'.repeat(lives)||'💔';
      document.getElementById('gMsg').innerText=lives>0?'😢 Missed!':'💀 Game Over!';
      if(lives<=0) endGame();
    }
  });
  animId=requestAnimationFrame(loop);
}
function startGame(){
  score=0;lives=3;items=[];playing=true;
  document.getElementById('gScore').innerText=0;
  document.getElementById('gLives').innerText='❤️❤️❤️';
  document.getElementById('gMsg').innerText='Catch fast! 🧣🍯🍵';
  cancelAnimationFrame(animId); loop();
  clearInterval(window._sp); window._sp=setInterval(()=>{if(playing)spawn()},650);
}
function endGame(){
  playing=false;clearInterval(window._sp);
  document.getElementById('gMsg').innerText=`🏁 Game Over! Score ${score} • Best ${best} — Tap Play again!`;
  // confetti burst
  for(let i=0;i<20;i++) items.push({x:Math.random()*460,y:-Math.random()*100,e:'✨',s:1+Math.random()*2,rot:0});
  ctx.clearRect(0,0,460,320);drawBasket();
  items.forEach(it=>{ctx.font='20px serif';ctx.fillText(it.e,it.x,it.y+100)});
}
function moveLeft(){basketX=Math.max(0,basketX-35)}
function moveRight(){basketX=Math.min(460-basketW,basketX+35)}

// Mouse + Touch + Keys
cv.addEventListener('mousemove',e=>{const r=cv.getBoundingClientRect();basketX=Math.max(0,Math.min(460-basketW,(e.clientX-r.left)*(460/r.width)-basketW/2))});
cv.addEventListener('touchmove',e=>{e.preventDefault();const r=cv.getBoundingClientRect(),t=e.touches[0];basketX=Math.max(0,Math.min(460-basketW,(t.clientX-r.left)*(460/r.width)-basketW/2))},{passive:false});
addEventListener('keydown',e=>{if(e.key=='ArrowLeft')moveLeft();if(e.key=='ArrowRight')moveRight();if(e.key==' ')startGame()});

// idle animation
(function idle(){ctx.clearRect(0,0,460,320);drawBasket();ctx.font='28px serif';ctx.textAlign='center';ctx.fillText('🧣  🍯  🍵',230,160);ctx.font='14px Inter';ctx.fillStyle='#C9A227';ctx.fillText('Press Play / Space',230,190);requestAnimationFrame(idle)})();
</script>