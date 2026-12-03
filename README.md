
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STEAL A SHERU BHAI</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#101827;font-family:Arial;color:white}
#ui{
position:absolute;top:12px;left:12px;right:12px;
display:flex;justify-content:space-between;
pointer-events:none;z-index:5;
}
.panel{
background:#101827dd;padding:12px 16px;
border:1px solid #d99a35;border-radius:12px;
font-weight:bold;
}
#message{
position:absolute;top:75px;left:50%;
transform:translateX(-50%);
background:#111c;color:#ffd36a;
padding:9px 15px;border-radius:10px;
z-index:5;white-space:nowrap;
}
#controls{
position:absolute;bottom:25px;left:0;right:0;
display:flex;justify-content:space-between;
padding:0 25px;z-index:6;
}
.pad{display:grid;grid-template-columns:55px 55px 55px;gap:5px}
button{
width:55px;height:55px;border:1px solid #e7b65c;
border-radius:15px;background:#182b3ddd;
color:white;font-size:22px;
touch-action:none;
}
#boost{width:75px;height:75px;border-radius:50%;background:#a54b18}
#start{
position:absolute;inset:0;background:#101827ee;
display:flex;align-items:center;justify-content:center;
flex-direction:column;z-index:10;text-align:center;padding:20px
}
#start h1{color:#ffbd48;font-size:32px}
#start button{width:180px;height:55px;background:#a84c16;font-size:18px}
</style>
</head>
<body>

<div id="ui">
 <div class="panel">🐯 SHERU BHAI</div>
 <div class="panel">🪙 <span id="score">0</span></div>
</div>

<div id="message">Collect gold and find the Sheru characters!</div>

<div id="controls">
 <div class="pad">
  <div></div><button data-dir="up">⬆️</button><div></div>
  <button data-dir="left">⬅️</button>
  <button data-dir="down">⬇️</button>
  <button data-dir="right">➡️</button>
 </div>
 <button id="boost">⚡</button>
</div>

<div id="start">
 <h1>🐯 STEAL A SHERU BHAI</h1>
 <p>Explore the 3D arena, collect coins and find characters!</p>
 <p>Mobile: Use the buttons.<br>PC: Use WASD or arrow keys.</p>
 <button id="play">PLAY GAME</button>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87b9d2);
scene.fog = new THREE.Fog(0x87b9d2,35,85);

const camera = new THREE.PerspectiveCamera(
65,innerWidth/innerHeight,0.1,150
);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,2));
renderer.shadowMap.enabled=true;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x536b35,2));

const sun = new THREE.DirectionalLight(0xffffff,2);
sun.position.set(-10,20,10);
sun.castShadow=true;
scene.add(sun);

// Ground
const ground = new THREE.Mesh(
 new THREE.PlaneGeometry(100,100),
 new THREE.MeshStandardMaterial({color:0x477d43})
);
ground.rotation.x=-Math.PI/2;
ground.receiveShadow=true;
scene.add(ground);

// Arena
const arena = new THREE.Mesh(
 new THREE.CylinderGeometry(27,27,1,48),
 new THREE.MeshStandardMaterial({color:0x719b48})
);
arena.position.y=-0.55;
scene.add(arena);

// Trees
for(let i=0;i<35;i++){
 const a=Math.random()*Math.PI*2;
 const r=30+Math.random()*13;
 const x=Math.cos(a)*r,z=Math.sin(a)*r;
 const trunk=new THREE.Mesh(
  new THREE.CylinderGeometry(.3,.4,2,8),
  new THREE.MeshStandardMaterial({color:0x65401e})
 );
 trunk.position.set(x,1,z);
 scene.add(trunk);
 const leaves=new THREE.Mesh(
  new THREE.SphereGeometry(1.5,10,10),
  new THREE.MeshStandardMaterial({color:0x155c32})
 );
 leaves.position.set(x,3,z);
 scene.add(leaves);
}

// Character creator
function tiger(color=0xff9d22){
 const g=new THREE.Group();
 const fur=new THREE.MeshStandardMaterial({color});
 const black=new THREE.MeshStandardMaterial({color:0x211a16});
 const white=new THREE.MeshStandardMaterial({color:0xffe6bd});

 function ball(x,y,z,sx,sy,sz,mat){
  const m=new THREE.Mesh(
   new THREE.SphereGeometry(1,16,12),mat
  );
  m.position.set(x,y,z);
  m.scale.set(sx,sy,sz);
  m.castShadow=true;
  g.add(m);
  return m;
 }

 ball(0,1,0,.65,.75,.85,fur);
 ball(0,1.85,-.12,.52,.52,.5,fur);
 ball(-.35,2.2,-.12,.17,.2,.14,fur);
 ball(.35,2.2,-.12,.17,.2,.14,fur);
 ball(0,1.72,.35,.3,.2,.15,white);
 ball(0,1.85,.49,.09,.07,.05,black);
 ball(-.2,1.98,.3,.07,.07,.06,black);
 ball(.2,1.98,.3,.07,.07,.06,black);

 for(let i=0;i<3;i++){
  ball(-.3+i*.3,1.25,.65,.045,.28,.035,black);
 }

 for(let i=0;i<4;i++){
  const leg=ball(
   i%2===0?-.4:.4,.45,i<2?-.45:.45,
   .17,.42,.17,fur
  );
 }
 return g;
}

// Player
const player=tiger();
scene.add(player);
player.position.set(0,0,0);

// Other characters
const bots=[];
const colors=[0xffc04b,0xd47b35,0xe7a1a1,0x9e9eeb,0x75c9a0];

for(let i=0;i<5;i++){
 const b=tiger(colors[i]);
 b.position.set(
  (Math.random()-.5)*35,0,
  (Math.random()-.5)*35
 );
 scene.add(b);
 bots.push({
  mesh:b,
  direction:Math.random()*Math.PI*2,
  timer:0
 });
}

// Gold coins
const coins=[];
const gold=new THREE.MeshStandardMaterial({
 color:0xffd21f,metalness:.7,roughness:.25
});

function addCoin(){
 const c=new THREE.Mesh(
  new THREE.TorusGeometry(.4,.13,8,18),gold
 );
 c.position.set(
  (Math.random()-.5)*42,.9,
  (Math.random()-.5)*42
 );
 c.castShadow=true;
 scene.add(c);
 coins.push(c);
}
for(let i=0;i<20;i++)addCoin();

// Movement
const keys={};
let score=0;
let playing=false;
let boosting=false;

addEventListener('keydown',e=>keys[e.key.toLowerCase()]=true);
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);

document.querySelectorAll('[data-dir]').forEach(btn=>{
 const dir=btn.dataset.dir;
 btn.addEventListener('pointerdown',e=>{
  e.preventDefault();keys[dir]=true;
 });
 ['pointerup','pointerleave','pointercancel'].forEach(ev=>{
  btn.addEventListener(ev,()=>keys[dir]=false);
 });
});

const boostBtn=document.getElementById('boost');
boostBtn.addEventListener('pointerdown',()=>boosting=true);
['pointerup','pointerleave','pointercancel'].forEach(ev=>{
 boostBtn.addEventListener(ev,()=>boosting=false);
});

document.getElementById('play').onclick=()=>{
 playing=true;
 document.getElementById('start').style.display='none';
};

// Game loop
const clock=new THREE.Clock();

function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.04);

 if(playing){
  let dx=0,dz=0;
  if(keys['w']||keys['arrowup']||keys['up'])dz-=1;
  if(keys['s']||keys['arrowdown']||keys['down'])dz+=1;
  if(keys['a']||keys['arrowleft']||keys['left'])dx-=1;
  if(keys['d']||keys['arrowright']||keys['right'])dx+=1;

  const length=Math.hypot(dx,dz);
  if(length>0){
   dx/=length;dz/=length;
   const speed=boosting?13:8;
   player.position.x+=dx*speed*dt;
   player.position.z+=dz*speed*dt;
   player.rotation.y=Math.atan2(dx,dz);
  }

  // Arena boundaries
  const dist=Math.hypot(player.position.x,player.position.z);
  if(dist>24){
   player.position.x*=24/dist;
   player.position.z*=24/dist;
  }

  // Move other characters
  bots.forEach(b=>{
   b.timer-=dt;
   if(b.timer<=0){
    b.direction=Math.random()*Math.PI*2;
    b.timer=1+Math.random()*3;
   }
   b.mesh.position.x+=Math.sin(b.direction)*3*dt;
   b.mesh.position.z+=Math.cos(b.direction)*3*dt;
   b.mesh.position.x=Math.max(-22,Math.min(22,b.mesh.position.x));
   b.mesh.position.z=Math.max(-22,Math.min(22,b.mesh.position.z));
   b.mesh.rotation.y=b.direction;
  });

  // Collect coins
  for(let i=coins.length-1;i>=0;i--){
   const c=coins[i];
   c.rotation.y+=dt*3;
   if(player.position.distanceTo(c.position)<1.5){
    scene.remove(c);
    coins.splice(i,1);
    score+=10;
    document.getElementById('score').textContent=score;
    addCoin();
    document.getElementById('message').textContent='🪙 +10 GOLD!';
   }
  }

  // Find characters
  bots.forEach(b=>{
   if(player.position.distanceTo(b.mesh.position)<1.7){
    score+=50;
    document.getElementById('score').textContent=score;
    b.mesh.position.set(
     (Math.random()-.5)*40,0,
     (Math.random()-.5)*40
    );
    document.getElementById('message').textContent=
     '🐯 Sheru character collected! +50';
   }
  });

  // Camera follows player
  camera.position.lerp(
   new THREE.Vector3(
    player.position.x,
    player.position.y+12,
    player.position.z+15
   ),.08
  );
  camera.lookAt(player.position.x,0,player.position.z);
 }

 renderer.render(scene,camera);
}
animate();

addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
