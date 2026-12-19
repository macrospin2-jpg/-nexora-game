<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>NEXORA 3D — Prototype 0.3</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#080d13;font-family:Arial,sans-serif;touch-action:none}
#game{position:fixed;inset:0;width:100%;height:100%;display:block}
#hud{position:fixed;inset:0;pointer-events:none;color:white}
#brand{position:absolute;top:12px;left:14px;font-weight:900;letter-spacing:2px;font-size:17px;text-shadow:0 2px 6px #000}
#status{position:absolute;top:38px;left:14px;font-size:11px;color:#c9d4df;text-shadow:0 2px 5px #000}
#topBtns{position:absolute;top:10px;right:12px;display:flex;gap:8px;pointer-events:auto}
button{border:1px solid #ffffff55;background:#101b2acc;color:white;border-radius:12px;padding:10px 13px;font-weight:700}
#joystick{position:absolute;left:22px;bottom:25px;width:126px;height:126px;border:2px solid #ffffff70;border-radius:50%;background:#ffffff18;pointer-events:auto;touch-action:none}
#stick{position:absolute;left:35px;top:35px;width:52px;height:52px;border-radius:50%;background:#dcecffaa;border:2px solid white;box-shadow:0 3px 14px #0008}
#look{position:absolute;right:0;bottom:0;width:52%;height:58%;pointer-events:auto;touch-action:none}
#actions{position:absolute;right:18px;bottom:22px;display:grid;grid-template-columns:repeat(2,66px);gap:9px;pointer-events:auto}
.action{height:58px;border-radius:50%;padding:0;background:#14243bdd;border:1px solid #b9d9ff99;font-size:12px}
#hint{position:absolute;left:50%;bottom:12px;transform:translateX(-50%);font-size:10px;color:#d7e2ee;text-shadow:0 2px 5px #000;white-space:nowrap}
#panel{position:fixed;inset:0;background:#050a10dd;display:none;align-items:center;justify-content:center;padding:18px;color:white}
#panelBox{width:min(440px,100%);background:#142132;border:1px solid #9ab9d455;border-radius:18px;padding:20px;box-shadow:0 18px 60px #000a}
#panel h2{margin:0 0 14px}#panel label{display:block;margin:13px 0 6px;color:#c6d5e5;font-size:13px}
#panel select{width:100%;padding:12px;border-radius:10px;background:#091522;color:white;border:1px solid #607a95}
#panel .row{display:flex;gap:9px;margin-top:18px}#panel .row button{flex:1}
#err{position:fixed;inset:0;display:none;align-items:center;justify-content:center;color:white;padding:24px;text-align:center;background:#080d13;z-index:9}
@media(orientation:portrait){#hint:after{content:" • Rotate phone to landscape for best gameplay"}}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
  <div id="brand">NEXORA <span style="color:#67c7ff">3D</span></div>
  <div id="status">PROTOTYPE 0.3 · FREE ROAM</div>
  <div id="topBtns"><button id="charBtn">CHARACTER</button><button id="resetBtn">RESET</button></div>
  <div id="joystick"><div id="stick"></div></div>
  <div id="look" aria-label="Drag to rotate camera"></div>
  <div id="actions">
    <button class="action" id="runBtn">RUN</button>
    <button class="action" id="jumpBtn">JUMP</button>
    <button class="action" id="punchBtn">PUNCH</button>
    <button class="action" id="walkBtn">WALK</button>
  </div>
  <div id="hint">LEFT JOYSTICK: MOVE · DRAG RIGHT SIDE: CAMERA</div>
</div>
<div id="panel"><div id="panelBox">
  <h2>Character details</h2>
  <label for="gender">Character</label><select id="gender"><option value="male">Male</option><option value="female">Female</option></select>
  <label for="skin">Skin tone</label><select id="skin"><option value="#c98f68">Warm</option><option value="#edc09b">Light</option><option value="#8d5b40">Deep</option></select>
  <label for="outfit">Outfit</label><select id="outfit"><option value="#263d61">Blue streetwear</option><option value="#242424">Black streetwear</option><option value="#7b3434">Red streetwear</option><option value="#526b48">Olive streetwear</option></select>
  <div class="row"><button id="applyBtn">APPLY</button><button id="closeBtn">CLOSE</button></div>
</div></div>
<div id="err"></div>
<script type="module">
const errorBox=document.getElementById('err');
function showError(message){errorBox.style.display='flex';errorBox.textContent=message;}
try{
 const THREE=await import('https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js');
 const canvas=document.getElementById('game');
 const renderer=new THREE.WebGLRenderer({canvas,antialias:true,alpha:false});
 renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));renderer.setSize(innerWidth,innerHeight);
 renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;
 renderer.outputColorSpace=THREE.SRGBColorSpace;
 const scene=new THREE.Scene();scene.background=new THREE.Color(0x91b8d1);scene.fog=new THREE.Fog(0x91b8d1,55,180);
 const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,350);
 scene.add(new THREE.HemisphereLight(0xd9edff,0x566044,2));
 const sun=new THREE.DirectionalLight(0xfff0d5,2.2);sun.position.set(-35,60,25);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);scene.add(sun);
 const mat=(color,roughness=.85)=>new THREE.MeshStandardMaterial({color,roughness});
 const ground=new THREE.Mesh(new THREE.PlaneGeometry(320,320),mat(0x56734e));ground.rotation.x=-Math.PI/2;ground.receiveShadow=true;scene.add(ground);
 // Roads and simple city blocks
 for(let i=-5;i<=5;i++){
   const road1=new THREE.Mesh(new THREE.BoxGeometry(7,.08,300),mat(0x303943));road1.position.set(i*24,.035,0);scene.add(road1);
   const road2=new THREE.Mesh(new THREE.BoxGeometry(300,.08,7),mat(0x303943));road2.position.set(0,.04,i*24);scene.add(road2);
   for(let j=-5;j<=5;j++){
     if((i+j)%3===0)continue;
     const h=5+((i*7+j*11+100)%12),w=9+((i*3+j*5+100)%7);
     const b=new THREE.Mesh(new THREE.BoxGeometry(w,h,10),mat([0x9aa6ad,0xb5a38d,0x778a98,0xb7b7ae][Math.abs(i+j)%4]));
     b.position.set(i*24+12,h/2,j*24+12);b.castShadow=true;b.receiveShadow=true;scene.add(b);
     for(let y=1.5;y<h-1;y+=2.4)for(let x=-w/2+1.4;x<w/2-1;x+=2.5){
       const win=new THREE.Mesh(new THREE.PlaneGeometry(1.1,1.1),new THREE.MeshBasicMaterial({color:0x8ed6ed}));
       win.position.set(b.position.x+x,y,b.position.z+5.01);scene.add(win);
     }
   }
 }
 // road markings
 const lineMat=new THREE.MeshBasicMaterial({color:0xe7dca8});
 for(let i=-5;i<=5;i++)for(let z=-140;z<145;z+=12){const l=new THREE.Mesh(new THREE.BoxGeometry(.16,.025,4),lineMat);l.position.set(i*24,.09,z);scene.add(l);}
 // Player rig
 const player=new THREE.Group();scene.add(player);
 const body=new THREE.Group();player.add(body);
 const skinMat=mat(0xc98f68),shirtMat=mat(0x263d61),pantsMat=mat(0x202936),shoeMat=mat(0x111820),hairMat=mat(0x171719);
 function capsule(parent,r,len,material,x,y,z){const m=new THREE.Mesh(new THREE.CapsuleGeometry(r,len,4,8),material);m.position.set(x,y,z);m.castShadow=true;parent.add(m);return m;}
 let limbs={};
 function buildCharacter(gender='male',skin='#c98f68',outfit='#263d61'){
   while(body.children.length)body.remove(body.children[0]);
   const sm=mat(skin),cl=mat(outfit),tr=mat(0x202936),sh=mat(0x111820);
   const torso=new THREE.Mesh(new THREE.BoxGeometry(gender==='female'?0.72:.82,1.05,.42),cl);torso.position.y=1.55;torso.castShadow=true;body.add(torso);
   const neck=capsule(body,.13,.18,sm,0,2.13,0);
   const head=new THREE.Mesh(new THREE.SphereGeometry(.29,16,12),sm);head.position.y=2.48;head.castShadow=true;body.add(head);
   const hair=new THREE.Mesh(new THREE.SphereGeometry(.30,16,8,0,Math.PI*2,0,Math.PI*.52),hairMat);hair.position.set(0,2.57,0);body.add(hair);
   const armL=new THREE.Group(),armR=new THREE.Group();armL.position.set(-.53,1.92,0);armR.position.set(.53,1.92,0);body.add(armL,armR);
   capsule(armL,.14,.55,sm,0,-.35,0);capsule(armR,.14,.55,sm,0,-.35,0);
   const legL=new THREE.Group(),legR=new THREE.Group();legL.position.set(-.23,1.02,0);legR.position.set(.23,1.02,0);body.add(legL,legR);
   capsule(legL,.17,.65,tr,0,-.42,0);capsule(legR,.17,.65,tr,0,-.42,0);
   const footL=new THREE.Mesh(new THREE.BoxGeometry(.27,.15,.43),sh);footL.position.set(0,-.83,.09);legL.add(footL);
   const footR=new THREE.Mesh(new THREE.BoxGeometry(.27,.15,.43),sh);footR.position.set(0,-.83,.09);legR.add(footR);
   limbs={armL,armR,legL,legR};
 }
 buildCharacter();
 player.position.set(0,0,0);
 // A few street props/trees
 for(let i=0;i<65;i++){
   const x=(Math.sin(i*91.7)*.5+.5)*270-135,z=(Math.cos(i*37.1)*.5+.5)*270-135;
   if(Math.abs(x%24)<5||Math.abs(z%24)<5)continue;
   const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.18,.25,2,7),mat(0x62452d));trunk.position.set(x,1,z);scene.add(trunk);
   const crown=new THREE.Mesh(new THREE.SphereGeometry(1.5,8,7),mat(0x315d38));crown.position.set(x,3,z);crown.castShadow=true;scene.add(crown);
 }
 let yaw=0,cameraYaw=0,cameraPitch=.18,moveX=0,moveY=0,running=false,walking=true,jumping=false,vy=0,punchTime=0,clock=new THREE.Clock();
 const joystick=document.getElementById('joystick'),stick=document.getElementById('stick');let joyPointer=null;
 function joyStart(e){joyPointer=e.pointerId;joystick.setPointerCapture(joyPointer);joyMove(e);}
 function joyMove(e){if(joyPointer!==e.pointerId)return;const r=joystick.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;let dx=e.clientX-cx,dy=e.clientY-cy;const max=43,d=Math.hypot(dx,dy);if(d>max){dx=dx/d*max;dy=dy/d*max;}stick.style.transform=`translate(${dx}px,${dy}px)`;moveX=dx/max;moveY=-dy/max;}
 function joyEnd(e){if(joyPointer!==e.pointerId)return;joyPointer=null;moveX=moveY=0;stick.style.transform='translate(0,0)';}
 joystick.addEventListener('pointerdown',joyStart);joystick.addEventListener('pointermove',joyMove);joystick.addEventListener('pointerup',joyEnd);joystick.addEventListener('pointercancel',joyEnd);
 let lookPointer=null,lastX=0,lastY=0;const look=document.getElementById('look');
 look.addEventListener('pointerdown',e=>{lookPointer=e.pointerId;lastX=e.clientX;lastY=e.clientY;look.setPointerCapture(lookPointer);});
 look.addEventListener('pointermove',e=>{if(lookPointer!==e.pointerId)return;cameraYaw-=(e.clientX-lastX)*.006;cameraPitch=Math.max(-.05,Math.min(.65,cameraPitch+(e.clientY-lastY)*.004));lastX=e.clientX;lastY=e.clientY;});
 function endLook(e){if(lookPointer===e.pointerId)lookPointer=null;}look.addEventListener('pointerup',endLook);look.addEventListener('pointercancel',endLook);
 document.getElementById('runBtn').addEventListener('pointerdown',()=>running=true);['pointerup','pointercancel','pointerleave'].forEach(ev=>document.getElementById('runBtn').addEventListener(ev,()=>running=false));
 document.getElementById('walkBtn').onclick=()=>{walking=!walking;document.getElementById('walkBtn').textContent=walking?'WALK':'FREE';};
 document.getElementById('jumpBtn').onclick=()=>{if(!jumping){vy=7;jumping=true;}};
 document.getElementById('punchBtn').onclick=()=>{punchTime=.35;};
 document.getElementById('resetBtn').onclick=()=>{player.position.set(0,0,0);cameraYaw=0;cameraPitch=.18;};
 const panel=document.getElementById('panel');
 document.getElementById('charBtn').onclick=()=>panel.style.display='flex';
 document.getElementById('closeBtn').onclick=()=>panel.style.display='none';
 document.getElementById('applyBtn').onclick=()=>{buildCharacter(document.getElementById('gender').value,document.getElementById('skin').value,document.getElementById('outfit').value);panel.style.display='none';};
 function animate(){
   requestAnimationFrame(animate);const dt=Math.min(clock.getDelta(),.04);
   const inputLen=Math.min(1,Math.hypot(moveX,moveY));const speed=running?8:walking?3.3:5;
   const forward=new THREE.Vector3(Math.sin(cameraYaw),0,Math.cos(cameraYaw));
   const right=new THREE.Vector3(forward.z,0,-forward.x);
   const dir=forward.clone().multiplyScalar(moveY).add(right.multiplyScalar(moveX));
   if(dir.lengthSq()>.001){dir.normalize();player.position.addScaledVector(dir,speed*dt);yaw=Math.atan2(dir.x,dir.z);player.rotation.y=yaw;}
   if(jumping||player.position.y>0){vy-=18*dt;player.position.y+=vy*dt;if(player.position.y<=0){player.position.y=0;vy=0;jumping=false;}}
   const t=clock.elapsedTime,amp=inputLen>0.08?(running?1.0:.65):0;
   limbs.legL.rotation.x=Math.sin(t*(running?13:8))*amp*.72;limbs.legR.rotation.x=-Math.sin(t*(running?13:8))*amp*.72;
   limbs.armL.rotation.x=-Math.sin(t*(running?13:8))*amp*.55;limbs.armR.rotation.x=Math.sin(t*(running?13:8))*amp*.55;
   if(punchTime>0){punchTime-=dt;limbs.armR.rotation.x=-1.8;limbs.armR.rotation.z=-.25;}
   else limbs.armR.rotation.z=0;
   const target=new THREE.Vector3(player.position.x,player.position.y+2.0,player.position.z);
   const horizontal=7.2*Math.cos(cameraPitch),height=7.2*Math.sin(cameraPitch)+1.6;
   camera.position.set(target.x-Math.sin(cameraYaw)*horizontal,target.y+height,target.z-Math.cos(cameraYaw)*horizontal);
   camera.lookAt(target);
   renderer.render(scene,camera);
 }
 animate();
 addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
}catch(e){showError('NEXORA could not start. Check internet and WebGL support, then reload. Error: '+e.message);}
</script>
</body>
</html>
