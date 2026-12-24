<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="utf-8">
<title>Lisboa Crime City</title>
<meta name="claude:search" content="Jogo 3D de mundo aberto no browser, estilo GTA, passado em Lisboa. Conduzes carros, usas armas, assaltas bancos, mudas de roupa, falas com peões e foges da polícia com 5 níveis de procurado. Visual de pôr do sol, minimapa e HUD.">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<style>
html,body{margin:0;height:100%;overflow:hidden;background:#000;font-family:'Segoe UI',Arial,sans-serif;color:#fff;user-select:none;-webkit-user-select:none}
canvas#c{display:block}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
#ov{position:fixed;inset:0;background:radial-gradient(ellipse at 50% 30%,rgba(255,170,80,.35),rgba(10,8,20,.94) 70%);display:flex;align-items:center;justify-content:center;z-index:20;text-align:center}
#ovbox{max-width:760px;padding:24px}
#ovbox h1{font-size:64px;margin:0;letter-spacing:4px;font-style:italic;text-shadow:0 4px 0 #b3261e,0 0 30px rgba(255,150,60,.6)}
#ovbox h1 span{color:#ffcf4a}
#ovbox p{opacity:.85;margin:8px 0}
#ctl{display:grid;grid-template-columns:1fr 1fr;gap:4px 28px;text-align:left;font-size:14px;margin:16px auto;max-width:620px;background:rgba(0,0,0,.45);padding:14px 18px;border-radius:10px}
#ctl b{color:#ffcf4a;display:inline-block;min-width:78px}
#newg{font-size:14px;font-weight:700;padding:10px 18px;border:0;border-radius:8px;background:#444;color:#fff;cursor:pointer}#story{position:absolute;left:20px;top:20px;max-width:360px;font-size:14px;font-weight:700;background:rgba(0,0,0,.55);padding:7px 12px;border-radius:8px;border-left:4px solid #ffcf4a;text-shadow:0 1px 3px #000}#story:empty{display:none}#score{display:none;position:fixed;top:14px;left:50%;transform:translateX(-50%);background:rgba(10,10,14,.82);color:#fff;padding:8px 22px;border-radius:10px;text-align:center;font-size:20px;z-index:30;border-bottom:3px solid #ffcf4a}#goal{display:none;position:fixed;top:30%;left:50%;transform:translateX(-50%);font-size:84px;font-weight:900;color:#ffd24a;text-shadow:0 4px 14px #000,0 0 30px #d01a2c;z-index:31;white-space:nowrap;pointer-events:none}@keyframes goalpop{0%{opacity:0;transform:translateX(-50%) scale(.4)}12%{opacity:1;transform:translateX(-50%) scale(1.15)}25%{transform:translateX(-50%) scale(1)}80%{opacity:1}100%{opacity:0;transform:translateX(-50%) scale(1)}}@media (pointer:coarse){#goal{font-size:44px}}#score small{font-size:12px;opacity:.75}#endov{position:fixed;inset:0;z-index:40;background:rgba(0,0,0,.88);display:none;align-items:center;justify-content:center;text-align:center;color:#fff}#endov h1{font-size:90px;margin:0;color:#ffcf4a}#endov button{font-size:20px;font-weight:800;padding:12px 34px;border:0;border-radius:8px;background:#ffcf4a;cursor:pointer;margin-top:14px}@media (pointer:coarse){#story{top:136px;left:10px;font-size:12px;max-width:210px}}
#play{font-size:22px;font-weight:800;padding:14px 46px;border:0;border-radius:8px;background:#ffcf4a;color:#1b1206;cursor:pointer;letter-spacing:2px}
#play:hover{background:#fff}
#hud{position:fixed;inset:0;pointer-events:none;z-index:10;display:none}
#topr{position:absolute;right:22px;top:16px;text-align:right}
#stars{font-size:34px;letter-spacing:4px;text-shadow:0 2px 6px #000}
#stars i{font-style:normal;color:rgba(255,255,255,.25)}
#stars i.on{color:#ffd22e}
#stars.blink i.on{animation:bl .5s infinite alternate}
@keyframes bl{to{opacity:.15}}
#money{font-size:34px;font-weight:800;color:#8be28b;text-shadow:0 2px 6px #000;margin-top:2px}
#botl{position:absolute;left:20px;bottom:20px}
#botl{pointer-events:auto}#mm{pointer-events:auto;cursor:pointer;width:220px;height:220px;border-radius:50%;border:4px solid rgba(255,255,255,.8);box-shadow:0 0 18px #000;background:#222}
#area{margin-top:6px;font-size:15px;font-weight:700;letter-spacing:1px;text-shadow:0 2px 4px #000}
#botr{position:absolute;right:22px;bottom:22px;width:260px}
#wname{font-size:20px;font-weight:800;text-align:right;text-shadow:0 2px 4px #000;margin-bottom:6px}
.bar{height:12px;background:rgba(0,0,0,.55);border:1px solid rgba(255,255,255,.5);margin-top:5px}
.bar i{display:block;height:100%;background:#4ccf5c;width:100%}
.bar.ar i{background:#4aa3ff;width:0}
#prompt{position:absolute;left:50%;bottom:140px;transform:translateX(-50%);font-size:20px;font-weight:700;background:rgba(0,0,0,.55);padding:8px 18px;border-radius:8px;display:none}
#toast{position:absolute;left:50%;top:16%;transform:translateX(-50%);font-size:24px;font-weight:800;text-shadow:0 2px 8px #000;opacity:0;transition:opacity .3s;text-align:center;max-width:80vw}
#rob{position:absolute;left:50%;bottom:200px;transform:translateX(-50%);width:300px;height:14px;border:2px solid #fff;background:rgba(0,0,0,.6);display:none}
#rob i{display:block;height:100%;width:0;background:#ffd22e}
#cross{position:absolute;left:50%;top:50%;width:6px;height:6px;margin:-3px;border-radius:50%;background:#fff;box-shadow:0 0 0 2px rgba(0,0,0,.6)}
#help{position:fixed;left:20px;top:14px;font-size:13px;line-height:1.55;background:rgba(0,0,0,.5);padding:10px 14px;border-radius:8px;z-index:10;display:none}
#help b{color:#ffcf4a}
#fx{position:fixed;inset:0;z-index:15;display:none;align-items:center;justify-content:center;font-size:110px;font-weight:900;letter-spacing:8px;text-shadow:0 6px 20px #000;background:rgba(0,0,0,.35)}
#mis{position:absolute;left:50%;top:14px;transform:translateX(-50%);font-size:18px;font-weight:700;background:rgba(0,0,0,.5);padding:6px 16px;border-radius:8px;display:none;white-space:nowrap}
#clock{font-size:20px;font-weight:700;opacity:.9;text-shadow:0 2px 4px #000}
#vig{position:fixed;inset:0;z-index:8;pointer-events:none;background:radial-gradient(ellipse at center,rgba(0,0,0,0) 55%,rgba(0,0,0,.42) 100%)}
#touch{position:fixed;inset:0;z-index:12;pointer-events:none;display:none}
#stick{position:absolute;left:30px;bottom:30px;width:140px;height:140px;border-radius:50%;border:2px solid rgba(255,255,255,.55);background:rgba(0,0,0,.25)}
#knob{position:absolute;left:45px;top:45px;width:50px;height:50px;border-radius:50%;background:rgba(255,255,255,.55);display:block}
.tb{position:absolute;width:62px;height:62px;border-radius:50%;border:2px solid rgba(255,255,255,.7);background:rgba(0,0,0,.38);color:#fff;font-size:24px;pointer-events:auto;touch-action:none;padding:0}
.tb:active,.tb.on{background:rgba(255,210,46,.55)}
.sb{width:44px;height:44px;font-size:19px;right:10px}
#bFire{right:24px;bottom:30px;width:88px;height:88px;font-size:34px;background:rgba(220,40,40,.5)}
#bAim{right:124px;bottom:26px}#bJump{right:30px;bottom:136px}#bCar{right:118px;bottom:100px;width:70px;height:70px;font-size:28px}#bWep{right:200px;bottom:34px}
#bE{top:150px}#bT{top:200px}#bC{top:250px}#bR{top:300px}#bB{top:350px}
@media (pointer:coarse){#help{display:none!important}#mm{width:120px;height:120px}#botl{left:10px;bottom:auto;top:10px}#area{font-size:11px}#topr{right:12px;top:8px}#stars{font-size:24px}#money{font-size:22px}#clock{font-size:15px}
#botr{right:auto;left:50%;transform:translateX(-50%);bottom:6px;width:210px}#wname{font-size:15px;text-align:center}#prompt{bottom:170px;font-size:16px}#ovbox h1{font-size:36px}#ctl{font-size:12px;padding:8px 12px}#mis{top:44px;font-size:14px}#toast{font-size:18px}#fx{font-size:56px}#rob{bottom:150px}}
#fade{position:fixed;inset:0;background:#000;opacity:0;transition:opacity .3s;pointer-events:none;z-index:30}#shop,#phone{position:fixed;inset:0;z-index:19;background:rgba(5,8,14,.85);display:none;align-items:center;justify-content:center}#shbox{position:relative;background:#14181f;border:1px solid #3a4250;border-radius:14px;padding:18px;width:min(92vw,420px);max-height:86vh;overflow:auto;color:#eee;font:15px Arial}#shbox h2{margin:0 0 4px;font-size:20px}.xcl{position:absolute;top:8px;right:10px;width:38px;height:38px;border:0;border-radius:50%;background:#b3261e;color:#fff;font-size:20px;line-height:1;cursor:pointer;z-index:2}#shmoney,#phmoney{color:#7dff9a;margin-bottom:10px;font-weight:bold}.shi{display:flex;align-items:center;gap:10px;padding:6px 0;border-bottom:1px solid #262c36}.shi i{width:18px;height:18px;border-radius:4px;border:1px solid #fff4}.shi span{flex:1}.shi button,.shb button{background:#2a62d6;color:#fff;border:0;border-radius:8px;padding:7px 12px;font-size:14px}.shi button:disabled{background:#333;color:#888}.shb{display:flex;gap:10px;margin-top:14px}.shb #shrob{background:#b3261e}.shb button{flex:1;padding:10px}#mapov{position:fixed;inset:0;z-index:18;background:rgba(5,8,14,.93);display:none;flex-direction:column;align-items:center;justify-content:center}
#mapbox{display:flex;gap:14px;align-items:flex-start;max-width:96vw}
#bigmap{width:min(82vh,62vw);height:min(82vh,62vw);border:3px solid #fff;border-radius:6px;cursor:crosshair;background:#123}
#maplist{display:flex;flex-direction:column;gap:4px;max-height:82vh;overflow:auto;font-size:13px}
#maplist button{background:rgba(255,255,255,.12);color:#fff;border:1px solid rgba(255,255,255,.35);border-radius:6px;padding:5px 10px;text-align:left;cursor:pointer}
#maplist button:hover{background:rgba(255,210,46,.5)}
#maphint{margin-top:8px;font-size:14px;opacity:.85}
#mapx{position:absolute;top:12px;right:16px;font-size:22px;background:#c33;color:#fff;border:0;border-radius:8px;padding:6px 12px;cursor:pointer}
#mapclr{margin-top:6px;background:#444;color:#fff;border:0;border-radius:8px;padding:6px 14px;cursor:pointer}
#wp{position:absolute;left:50%;top:48px;transform:translateX(-50%);font-size:16px;font-weight:700;background:rgba(0,0,0,.5);padding:4px 14px;border-radius:8px;color:#ff7bf0;display:none;white-space:nowrap}
#sub{position:absolute;left:50%;bottom:92px;transform:translateX(-50%);max-width:70vw;font-size:19px;background:rgba(0,0,0,.62);padding:7px 16px;border-radius:8px;display:none;text-align:center}
#sub b{color:#ffcf4a}
@media (pointer:coarse){#mapbox{flex-direction:column;align-items:center}#bigmap{width:min(66vh,92vw);height:min(66vh,92vw)}#maplist{flex-direction:row;flex-wrap:wrap;max-height:22vh;font-size:11px}#sub{bottom:60px;font-size:14px}#wp{top:70px}#bN{top:400px}}
#bN{top:400px}
#hurt{position:fixed;inset:0;z-index:9;pointer-events:none;box-shadow:inset 0 0 160px 40px rgba(200,0,0,.0);transition:box-shadow .25s}
</style>

<canvas id="c"></canvas>
<div id="vig"></div><div id="hurt"></div>
<div id="hud">
  <div id="topr"><div id="clock"></div><div id="stars"></div><div id="money">€ 2.500</div></div>
  <div id="botl"><canvas id="mm" width="220" height="220"></canvas><div id="area"></div></div>
  <div id="botr"><div id="wname"></div><div class="bar"><i id="hp"></i></div><div class="bar ar"><i id="ar"></i></div></div>
  <div id="story"></div><div id="score"></div><div id="goal"></div><div id="mis"></div><div id="wp"></div><div id="sub"></div><div id="prompt"></div><div id="toast"></div><div id="rob"><i></i></div><div id="cross"></div>
</div>
<div id="help"><b>WASD</b> mover · <b>Shift</b> correr · <b>Espaço</b> saltar / travão de mão<br><b>Rato</b> câmara · <b>Clique</b> disparar · <b>Botão direito</b> apontar<br><b>1 2 3 4</b> armas (4 = rockets) · <b>0</b> guardar · <b>R</b> rádio · <b>B</b> buzina · <b>N</b> mapa · <b>P</b> telemóvel · <b>F</b> entrar/sair do carro<br><b>E</b> (segurar) assaltar banco · <b>T</b> falar · <b>C</b> mudar de roupa · <b>M</b> som · <b>H</b> ajuda<br>Sem prender o rato: <b>setas</b>/<b>Q</b> rodam a câmara, <b>J</b> dispara</div>
<div id="touch">
 <div id="stick"><i id="knob"></i></div>
 <button class="tb" id="bFire" data-k="KeyJ">🔫</button><button class="tb" id="bAim">🎯</button><button class="tb" id="bJump" data-k="Space">⤒</button><button class="tb" id="bCar" data-k="KeyF">🚗</button><button class="tb" id="bWep">🔁</button>
 <button class="tb sb" id="bE" data-k="KeyE">💰</button><button class="tb sb" id="bT" data-k="KeyT">💬</button><button class="tb sb" id="bC" data-k="KeyC">👕</button><button class="tb sb" id="bR" data-k="KeyR">📻</button><button class="tb sb" id="bB" data-k="KeyB">📯</button><button class="tb sb" id="bN" data-k="KeyN">🗺</button><button class="tb sb" id="bP" data-k="KeyP">📱</button>
</div>
<div id="shop"><div id="shbox"><button class="xcl" id="shxx">✕</button><h2 id="shtitle"></h2><div id="shmoney"></div><div id="shlist"></div><div class="shb"><button id="shrob">💣 Assaltar loja</button><button id="shx">Sair (E)</button></div></div></div>
<div id="fade"></div>
<div id="phone"><div id="shbox"><button class="xcl" id="phxx">✕</button><h2>📱 Telemóvel</h2><div id="phmoney"></div><div id="phlist"></div><div class="shb"><button id="phx">Fechar (P)</button></div></div></div>
<div id="mapov"><div id="mapbox"><canvas id="bigmap" width="720" height="720"></canvas><div id="maplist"></div></div><div id="maphint">Clica / toca no mapa para marcar o destino · N ou ✕ para fechar</div><button id="mapclr">Remover marcador</button><button id="mapx">✕</button></div>
<div id="fx"></div>
<div id="ov"><div id="ovbox">
  <h1>LISBOA <span>CRIME CITY</span></h1>
  <p>Mundo aberto na capital — da Baixa a Belém, do Castelo à ponte 25 de Abril.</p>
  <div id="ctl">
    <div><b>WASD</b> andar / conduzir</div><div><b>Shift</b> correr</div>
    <div><b>Rato</b> câmara</div><div><b>Clique</b> disparar</div>
    <div><b>Botão dir.</b> apontar</div><div><b>1·2·3·4</b> pistola, caçadeira, metralhadora, rockets</div>
    <div><b>F</b> entrar / sair do carro</div><div><b>Espaço</b> saltar / travão</div>
    <div><b>E</b> assaltar banco (segurar)</div><div><b>T</b> falar com peões</div>
    <div><b>C</b> mudar de roupa</div><div><b>N</b> mapa (marcar destino) · <b>P</b> telemóvel (comida, mecânico, táxi) · <b>R</b> rádio · <b>B</b> buzina</div><div><b>M</b> som · <b>H</b> ajuda · <b>V</b> voz: murmúrio / fala · <b>G</b> guardar/sacar arma (também disparas do carro)</div><div><b>E</b> usar multibancos, bancos, máquinas, quiosques · o jogo guarda sozinho</div>
  </div>
  <p style="font-size:13px">Se o rato não prender: setas ou Q rodam a câmara e J dispara.<br>Quanto mais estrelas, mais viaturas, mais visão e mais tempo escondido para escapar.</p>
  <button id="play">JOGAR</button> <button id="newg" style="display:none">NOVO JOGO</button>
</div></div>

<div id="endov"><div><h1>FIM</h1><h2>És o rei de Lisboa 👑</h2><p>Completaste todas as missões da história.</p><p id="endst"></p><button id="endx">CONTINUAR A JOGAR</button></div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function(){
'use strict';
const showErr=m=>{let e=document.getElementById('err');if(!e){e=document.createElement('div');e.id='err';e.style.cssText='position:fixed;left:0;right:0;bottom:0;z-index:99;background:rgba(120,0,0,.9);color:#fff;font:12px monospace;padding:6px 10px;max-height:30vh;overflow:auto;white-space:pre-wrap';document.body.appendChild(e)}e.textContent=(e.textContent+'\n'+m).slice(-900)};
addEventListener('error',ev=>showErr('Erro: '+ev.message+' (linha '+ev.lineno+')'));
if(typeof THREE==='undefined'){showErr('Não foi possível carregar a biblioteca 3D (three.js). Verifica a ligação à internet e recarrega.');return}
const T=THREE;
const isTouch=('ontouchstart' in window)||navigator.maxTouchPoints>0;
const $=id=>document.getElementById(id);
const rnd=(a,b)=>a+Math.random()*(b-a);
const pick=a=>a[Math.floor(Math.random()*a.length)];
const clamp=(v,a,b)=>v<a?a:v>b?b:v;
const wrap=a=>{while(a>Math.PI)a-=2*Math.PI;while(a<-Math.PI)a+=2*Math.PI;return a};
const PI=Math.PI;

// ================= RENDERER / SCENE =================
const canvas=$('c');
const renderer=new T.WebGLRenderer({canvas,antialias:true,powerPreference:'high-performance'});
let PR=Math.min(window.devicePixelRatio||1,isTouch?1.25:1.5);renderer.setPixelRatio(PR);
renderer.setSize(innerWidth,innerHeight);
renderer.shadowMap.enabled=true;renderer.shadowMap.type=T.PCFShadowMap;
renderer.outputEncoding=T.sRGBEncoding;renderer.toneMapping=T.ACESFilmicToneMapping;renderer.toneMappingExposure=1.1;
const scene=new T.Scene();
scene.fog=new T.Fog(0xefcfa2,140,1500);
const camera=new T.PerspectiveCamera(65,innerWidth/innerHeight,0.1,2800);
addEventListener('resize',()=>{renderer.setSize(innerWidth,innerHeight);camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix()});

const sunDir=new T.Vector3(-0.55,0.36,0.5).normalize();const lightDir=sunDir.clone();
const hemi=new T.HemisphereLight(0xcfe2ff,0x8a7258,0.9);scene.add(hemi);
const sun=new T.DirectionalLight(0xffd6a0,2.6);
sun.castShadow=true;sun.shadow.mapSize.set(isTouch?1024:2048,isTouch?1024:2048);
const sc_=sun.shadow.camera;sc_.left=-80;sc_.right=80;sc_.top=80;sc_.bottom=-80;sc_.near=10;sc_.far=500;
sun.shadow.bias=-0.0004;sun.shadow.normalBias=0.06;
scene.add(sun);scene.add(sun.target);
const sky=new T.Mesh(new T.SphereGeometry(2400,32,16),new T.ShaderMaterial({side:T.BackSide,depthWrite:false,fog:false,uniforms:{sd:{value:sunDir},uTop:{value:new T.Color(.1,.3,.65)},uMid:{value:new T.Color(.5,.66,.88)},uHor:{value:new T.Color(.98,.78,.56)},uNight:{value:0},uTime:{value:0}},
vertexShader:'varying vec3 vP;void main(){vP=normalize(position);gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.0);}',
fragmentShader:'varying vec3 vP;uniform vec3 sd;uniform vec3 uTop;uniform vec3 uMid;uniform vec3 uHor;uniform float uNight;uniform float uTime;float hs(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453);}float ns(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.0-2.0*f);return mix(mix(hs(i),hs(i+vec2(1.0,0.0)),f.x),mix(hs(i+vec2(0.0,1.0)),hs(i+vec2(1.0,1.0)),f.x),f.y);}float fb(vec2 p){float v=0.0;float a=0.5;for(int k=0;k<4;k++){v+=a*ns(p);p*=2.0;a*=0.5;}return v;}void main(){float h=clamp(vP.y,0.0,1.0);vec3 c=mix(uHor,uMid,smoothstep(0.0,0.22,h));c=mix(c,uTop,smoothstep(0.2,0.85,h));float vis=smoothstep(-0.08,0.1,sd.y);float s=max(dot(normalize(vP),sd),0.0);c+=(vec3(1.0,0.70,0.35)*pow(s,6.0)*0.45+vec3(1.0,0.95,0.8)*pow(s,500.0)*3.0)*vis;vec2 q=floor(vP.xz/(vP.y+1.2)*170.0);float r=fract(sin(dot(q,vec2(12.9898,78.233)))*43758.5453);c+=vec3(step(0.997,r))*uNight*smoothstep(0.1,0.4,vP.y);if(vP.y>0.02){vec2 cq=vP.xz/(vP.y+0.15)*1.3+vec2(uTime*0.012,0.0);float cl=smoothstep(0.5,0.85,fb(cq));vec3 cc=mix(vec3(1.0),uHor*1.15+vec3(0.12),0.4)*(0.18+0.82*(1.0-uNight));c=mix(c,cc,cl*0.8*smoothstep(0.02,0.25,vP.y));}gl_FragColor=vec4(c,1.0);}'}));
scene.add(sky);

// ================= WORLD CONSTANTS =================
const S=74,RW=16,N=9,HALF=350;
const R=[];for(let k=0;k<=N;k++)R.push((k-N/2)*S);
const BC=[];for(let k=0;k<N;k++)BC.push((k-(N-1)/2)*S);
const BRIDGE_X=R[2];
const NC=N+14;const cells=[];for(let i=0;i<N*NC;i++)cells.push([]);
const cellI=x=>clamp(Math.floor((x-R[0])/S),0,N-1);
const cellJ=z=>z<400?clamp(Math.floor((z-R[0])/S),0,N-1):N+clamp(Math.floor((z-770)/50),0,13);
let stamp=0;
const relCols=[];
function addCol(x0,x1,z0,z1,h,yb){const c={x0,x1,z0,z1,h,y0:yb===undefined?0:yb,st:0};if(yb===undefined)relCols.push(c);for(let a=cellI(x0);a<=cellI(x1);a++)for(let b=cellJ(z0);b<=cellJ(z1);b++)cells[a*NC+b].push(c);return c}
function pushOut(o,r){let hit=0;stamp++;const a0=cellI(o.x-r),a1=cellI(o.x+r),b0=cellJ(o.z-r),b1=cellJ(o.z+r);
 for(let a=a0;a<=a1;a++)for(let b=b0;b<=b1;b++)for(const c of cells[a*NC+b]){if(c.st===stamp)continue;c.st=stamp;
  const cx=clamp(o.x,c.x0,c.x1),cz=clamp(o.z,c.z0,c.z1);const dx=o.x-cx,dz=o.z-cz;const d2=dx*dx+dz*dz;
  if(d2<r*r){if(d2>1e-8){const d=Math.sqrt(d2),p=r-d;o.x+=dx/d*p;o.z+=dz/d*p;hit=Math.max(hit,p)}
   else{const l=o.x-c.x0,rr=c.x1-o.x,t=o.z-c.z0,bt=c.z1-o.z,m=Math.min(l,rr,t,bt);if(m===l)o.x=c.x0-r;else if(m===rr)o.x=c.x1+r;else if(m===t)o.z=c.z0-r;else o.z=c.z1+r;hit=r}}}
 return hit}
function rayBox(c,ox,oy,oz,dx,dy,dz,tmax){let t0=0,t1=tmax;
 let a,b,t;
 if(Math.abs(dx)<1e-8){if(ox<c.x0||ox>c.x1)return Infinity}else{a=(c.x0-ox)/dx;b=(c.x1-ox)/dx;if(a>b){t=a;a=b;b=t}if(a>t0)t0=a;if(b<t1)t1=b;if(t0>t1)return Infinity}
 if(Math.abs(dy)<1e-8){if(oy<c.y0||oy>c.h)return Infinity}else{a=(c.y0-oy)/dy;b=(c.h-oy)/dy;if(a>b){t=a;a=b;b=t}if(a>t0)t0=a;if(b<t1)t1=b;if(t0>t1)return Infinity}
 if(Math.abs(dz)<1e-8){if(oz<c.z0||oz>c.z1)return Infinity}else{a=(c.z0-oz)/dz;b=(c.z1-oz)/dz;if(a>b){t=a;a=b;b=t}if(a>t0)t0=a;if(b<t1)t1=b;if(t0>t1)return Infinity}
 return t0}
function rayCols(ox,oy,oz,dx,dy,dz,maxT){stamp++;let best=maxT;const steps=Math.ceil(maxT/40)+1;
 for(let s=0;s<=steps;s++){const tt=Math.min(maxT,s*40),x=ox+dx*tt,z=oz+dz*tt,ci=cellI(x),cj=cellJ(z);
  for(let a=ci-1;a<=ci+1;a++)for(let b=cj-1;b<=cj+1;b++){if(a<0||b<0||a>=N||b>=NC)continue;
   for(const c of cells[a*NC+b]){if(c.st===stamp)continue;c.st=stamp;const t2=rayBox(c,ox,oy,oz,dx,dy,dz,best);if(t2<best)best=t2}}}
 return best}
function raySphere(ox,oy,oz,dx,dy,dz,cx,cy,cz,r){const lx=cx-ox,ly=cy-oy,lz=cz-oz;const t=lx*dx+ly*dy+lz*dz;if(t<0)return Infinity;
 const d2=lx*lx+ly*ly+lz*lz-t*t;if(d2>r*r)return Infinity;return t-Math.sqrt(r*r-d2)}
function los(ax,az,bx,bz){const dx=bx-ax,dz=bz-az,d=Math.hypot(dx,dz);if(d<1)return true;return rayCols(ax,1.4,az,dx/d,0,dz/d,d)>=d}

// ================= GROUND TEXTURE =================
const SPECIAL={};
[[4,3,'park'],[4,2,'park'],[4,8,'plaza'],[4,6,'rossio'],[3,6,'lift'],[0,8,'belem'],[1,8,'mosteiro'],[6,6,'castle'],[7,3,'hospital'],[1,4,'police'],[3,5,'bank'],[5,5,'bank'],[2,7,'bank'],[8,4,'nacoes'],[3,3,'shopC'],[3,4,'home'],[2,3,'shopB'],[6,2,'shopB'],[5,3,'shopG'],[2,5,'shopM'],[6,4,'shopC'],[1,1,'luz'],[5,1,'alvalade'],[0,1,'forest'],[0,2,'forest'],[0,3,'forest']].forEach(a=>SPECIAL[a[0]+','+a[1]]=a[2]);
const sstep=(a,b,x)=>{const t=clamp((x-a)/(b-a),0,1);return t*t*(3-2*t)};
const Gs=(x,z,cx,cz,A,sg)=>{const dx=x-cx,dz=z-cz;return A*Math.exp(-(dx*dx+dz*dz)/(2*sg*sg))};
function Hraw(x,z){let h=42*sstep(250,-110,z)+Gs(x,z,148,148,30,60)+Gs(x,z,190,40,28,60)+Gs(x,z,-110,100,28,55)+Gs(x,z,-210,170,24,60)+Gs(x,z,-290,-60,52,110)+Gs(x,z,120,-170,16,70);
 h*=1-.92*sstep(180,250,x);h*=sstep(318,230,z);h*=sstep(350,300,Math.max(Math.abs(x),Math.abs(z)));return h}
const FLAT={};for(const k in SPECIAL){if(SPECIAL[k]==='forest')continue;const ij=k.split(',').map(Number);FLAT[k]=0}
function H(x,z){return 0;let h=Hraw(x,z);const i=clamp(Math.round((x-BC[0])/S),0,N-1),j=clamp(Math.round((z-BC[0])/S),0,N-1);const f=FLAT[i+','+j];
 if(f!==undefined){const d=Math.max(Math.abs(x-BC[i]),Math.abs(z-BC[j]));if(d<37){const w=d<29?1:1-sstep(29,37,d);h=h*(1-w)+f*w}}return h}
function rayGround(ox,oy,oz,dx,dy,dz,maxT){if(dy>.05&&oy>H(ox,oz)+2)return Infinity;let prev=0;for(let t=1;t<=maxT;t+=1.5){if(oy+dy*t<H(ox+dx*t,oz+dz*t)){let a=prev,b=t;for(let k=0;k<6;k++){const m=(a+b)/2;if(oy+dy*m<H(ox+dx*m,oz+dz*m))b=m;else a=m}return b}prev=t}return Infinity}
const GS=isTouch?2048:3072,SC=GS/700;
const gc=document.createElement('canvas');gc.width=gc.height=GS;
function calcada(g,px,x,z){g.save();g.beginPath();g.rect(px(x-29),px(z-29),58*SC,58*SC);g.clip();g.fillStyle='#ebe5d4';g.fillRect(px(x-29),px(z-29),58*SC,58*SC);g.strokeStyle='#26262a';g.lineWidth=1.3*SC;
 for(let r=-30;r<30;r+=3.2){g.beginPath();for(let k=-30;k<=30;k+=.8){const yy=z+r+Math.sin(k*.9)*1.0,xx=x+k;if(k===-30)g.moveTo(px(xx),px(yy));else g.lineTo(px(xx),px(yy))}g.stroke()}g.restore()}
(function(){const g=gc.getContext('2d');const px=v=>(v+350)*SC;
 g.fillStyle='#3a3c41';g.fillRect(0,0,GS,GS);
 for(let i=0;i<(isTouch?9000:26000);i++){const v=Math.floor(rnd(40,75));g.fillStyle='rgba('+v+','+v+','+(v+4)+',.5)';g.fillRect(Math.random()*GS,Math.random()*GS,2,2)}
 g.fillStyle='#a9a395';g.fillRect(0,px(341),GS,GS);g.fillRect(0,0,px(-341),GS);g.fillRect(px(341),0,GS,GS);g.fillRect(0,0,GS,px(-341));
 for(let i=0;i<N;i++)for(let j=0;j<N;j++){const t=SPECIAL[i+','+j]||'city';const x=BC[i],z=BC[j];
  const colr={home:'#9fb89a',shopB:'#b8b0c4',shopC:'#b9a8c4',shopG:'#a8a8ae',shopM:'#a8c4ae',park:'#5f8c47',castle:'#6f8b4f',forest:'#4a7a3a',mosteiro:'#d9d0b4',luz:'#c9ced2',alvalade:'#c9ced2',nacoes:'#cfd6dc',lift:'#d3cbb8'}[t]||'#aaa496';
  g.fillStyle=colr;g.fillRect(px(x-29),px(z-29),58*SC,58*SC);
  if(t==='plaza'||t==='rossio'||t==='belem')calcada(g,px,x,z);
  if(t==='mosteiro'){g.fillStyle='#5f8c47';g.fillRect(px(x-28),px(z+4),56*SC,12*SC)}
  if(t==='park'){g.fillStyle='#cdbf9d';g.fillRect(px(x-1.5),px(z-29),3*SC,58*SC);g.fillRect(px(x-29),px(z-1.5),58*SC,3*SC)}
  g.strokeStyle='#d6d1c6';g.lineWidth=.5*SC;g.strokeRect(px(x-29),px(z-29),58*SC,58*SC)}
 g.strokeStyle='#e8d36a';g.lineWidth=.3*SC;g.setLineDash([3*SC,3*SC]);
 for(let k=0;k<=N;k++)for(let m=0;m<N;m++){const a=R[m]+8,b=R[m+1]-8;g.beginPath();g.moveTo(px(R[k]),px(a));g.lineTo(px(R[k]),px(b));g.stroke();g.beginPath();g.moveTo(px(a),px(R[k]));g.lineTo(px(b),px(R[k]));g.stroke()}
 g.setLineDash([]);g.fillStyle='rgba(235,235,235,.9)';
 for(let k=0;k<=N;k++)for(let m=0;m<=N;m++){const cx=R[k],cz=R[m];
  for(const sd of[-1,1]){for(let o=-7;o<=7;o+=1.6){g.fillRect(px(cx+o-.35),px(cz+sd*10-1.5),.7*SC,3*SC);g.fillRect(px(cx+sd*10-1.5),px(cz+o-.35),3*SC,.7*SC)}}}
 // realismo do chão: marcas, rachas, tampas, passeios com lajes e lancil
 g.strokeStyle='rgba(235,235,230,.5)';g.lineWidth=.16*SC;for(let k=0;k<=N;k++)for(let m=0;m<N;m++){const a=R[m]+10,b=R[m+1]-10;for(const o of[-6.6,6.6]){g.beginPath();g.moveTo(px(R[k]+o),px(a));g.lineTo(px(R[k]+o),px(b));g.stroke();g.beginPath();g.moveTo(px(a),px(R[k]+o));g.lineTo(px(b),px(R[k]+o));g.stroke()}}
 g.strokeStyle='rgba(15,15,18,.55)';g.lineWidth=.07*SC;for(let i=0;i<500;i++){let x0=rnd(-340,340),z0=rnd(-340,340);g.beginPath();g.moveTo(px(x0),px(z0));for(let q=0;q<6;q++){x0+=rnd(-1.6,1.6);z0+=rnd(-1.6,1.6);g.lineTo(px(x0),px(z0))}g.stroke()}
 for(let i=0;i<70;i++){const k=Math.floor(rnd(0,N+1)),m=Math.floor(rnd(0,N)),along=rnd(R[m]+12,R[m+1]-12),off=rnd(-4,4)+R[k],hor=Math.random()<.5,x0=hor?along:off,z0=hor?off:along;g.fillStyle='rgba(40,42,46,.6)';g.fillRect(px(x0-1.6),px(z0-1),3.2*SC,2*SC)}
 for(let i=0;i<60;i++){const k=Math.floor(rnd(0,N+1)),m=Math.floor(rnd(0,N)),along=rnd(R[m]+14,R[m+1]-14),off=R[k]+rnd(-3.5,3.5),hor=Math.random()<.5,x0=hor?along:off,z0=hor?off:along;g.fillStyle='#1d1e22';g.beginPath();g.arc(px(x0),px(z0),.55*SC,0,7);g.fill();g.strokeStyle='#4a4c52';g.lineWidth=.08*SC;g.stroke()}
 for(let i=0;i<N;i++)for(let j=0;j<N;j++){const t=SPECIAL[i+','+j]||'city';if(t==='plaza'||t==='rossio'||t==='belem'||t==='forest'||t==='park'||t==='castle')continue;const x=BC[i],z=BC[j];
  g.save();g.beginPath();g.rect(px(x-29),px(z-29),58*SC,58*SC);g.rect(px(x-26),px(z-26),52*SC,52*SC);g.clip('evenodd');g.strokeStyle='rgba(70,66,58,.35)';g.lineWidth=.06*SC;
  for(let v=-29;v<=29;v+=1.2){g.beginPath();g.moveTo(px(x+v),px(z-29));g.lineTo(px(x+v),px(z+29));g.stroke();g.beginPath();g.moveTo(px(x-29),px(z+v));g.lineTo(px(x+29),px(z+v));g.stroke()}g.restore();
  g.strokeStyle='#d9d4c8';g.lineWidth=.45*SC;g.strokeRect(px(x-28.8),px(z-28.8),57.6*SC,57.6*SC);g.strokeStyle='rgba(0,0,0,.35)';g.lineWidth=.12*SC;g.strokeRect(px(x-29.1),px(z-29.1),58.2*SC,58.2*SC)}
})();
const gtex=new T.CanvasTexture(gc);gtex.encoding=T.sRGBEncoding;gtex.anisotropy=16;
const ggeo=new T.PlaneGeometry(700,700,175,175);ggeo.rotateX(-PI/2);{const pa=ggeo.attributes.position;for(let i=0;i<pa.count;i++)pa.setY(i,H(pa.getX(i),pa.getZ(i)));ggeo.computeVertexNormals()}
const ground=new T.Mesh(ggeo,new T.MeshStandardMaterial({map:gtex,roughness:.95}));ground.receiveShadow=true;scene.add(ground);
const terrain=new T.Mesh(new T.PlaneGeometry(6000,3000),new T.MeshStandardMaterial({color:0x76864f,roughness:1}));
terrain.rotation.x=-PI/2;terrain.position.set(0,-0.08,-1500+350);scene.add(terrain);
// water
const wgeo=new T.PlaneGeometry(6000,1700,120,40);wgeo.rotateX(-PI/2);
const water=new T.Mesh(wgeo,new T.MeshPhongMaterial({color:0x1b5a88,specular:0xffe0a8,shininess:140}));
water.position.set(0,-0.9,350+850);scene.add(water);
const wpos=wgeo.attributes.position;
// hills far away (decor)
for(let i=0;i<14;i++){const h=new T.Mesh(new T.SphereGeometry(1,16,10),new T.MeshStandardMaterial({color:0x6f7f55,roughness:1}));
 const a=-PI*0.95+i*(PI*0.9/13)*1.0;const d=900+Math.random()*200;h.position.set(Math.cos(a)*d*1.6,0,-Math.abs(Math.sin(a))*d-320);
 h.scale.set(rnd(180,300),rnd(40,110),rnd(120,200));scene.add(h)}

// ================= BUILDINGS (merged) =================
function Builder(){this.p=[];this.n=[];this.u=[];this.i=[];this.c=[];this.v=0}
Builder.prototype.quad=function(a,b,c,d,nx,ny,nz,u1,v1,col){
 for(const q of[a,b,c,d]){this.p.push(q[0],q[1],q[2]);this.n.push(nx,ny,nz)}
 this.u.push(0,0,u1,0,u1,v1,0,v1);if(col)for(let k=0;k<4;k++)this.c.push(col[0],col[1],col[2]);
 const o=this.v;this.i.push(o,o+1,o+2,o,o+2,o+3);this.v+=4};
Builder.prototype.geo=function(){const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(this.p,3));g.setAttribute('normal',new T.Float32BufferAttribute(this.n,3));g.setAttribute('uv',new T.Float32BufferAttribute(this.u,2));if(this.c.length)g.setAttribute('color',new T.Float32BufferAttribute(this.c,3));g.setIndex(this.i);return g};
const FAC=['#e8c07a','#e3a7a0','#f0eadb','#f0d067','#c98a62','#9dc0d6','#d8b896','#b3c79b','#8e97a6','#f4f6f8','#7c8da6','#e8dfc6'];
function facTex(col,idx){const c=document.createElement('canvas');c.width=192;c.height=128;const x=c.getContext('2d');
 x.fillStyle=col;x.fillRect(0,0,192,128);
 if(idx===5){x.fillStyle='#f3f1e8';x.fillRect(0,0,192,128);x.strokeStyle='#2f5ea8';x.lineWidth=1.2;for(let tx=0;tx<192;tx+=16)for(let ty=0;ty<128;ty+=16){x.strokeRect(tx+1,ty+1,14,14);x.beginPath();x.moveTo(tx+8,ty+3);x.lineTo(tx+13,ty+8);x.lineTo(tx+8,ty+13);x.lineTo(tx+3,ty+8);x.closePath();x.stroke()}}
 for(let i=0;i<500;i++){x.fillStyle='rgba(0,0,0,'+(Math.random()*.05)+')';x.fillRect(Math.random()*192,Math.random()*128,2,2)}
 x.fillStyle='rgba(0,0,0,.14)';x.fillRect(0,122,192,6);x.fillStyle='rgba(255,255,255,.2)';x.fillRect(0,0,192,3);
 for(let k=0;k<2;k++){const wx=24+k*96,wy=16;
  if(idx%2===0){x.fillStyle='#3d6a4b';x.fillRect(wx-14,wy,11,76);x.fillRect(wx+55,wy,11,76)}
  x.fillStyle='#f6f1e7';x.fillRect(wx-4,wy-4,60,84);
  const g=x.createLinearGradient(wx,wy,wx+52,wy+76);g.addColorStop(0,'#6d8fae');g.addColorStop(.5,'#1f2c3c');g.addColorStop(1,'#2e4259');x.fillStyle=g;x.fillRect(wx,wy,52,76);
  x.fillStyle='#f6f1e7';x.fillRect(wx+24,wy,4,76);x.fillRect(wx,wy+34,52,4);
  x.fillStyle='#1d1d1f';x.fillRect(wx-6,wy+66,64,3);for(let b=0;b<10;b++)x.fillRect(wx-5+b*6.5,wy+66,1.6,14)}
 const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.encoding=T.sRGBEncoding;t.anisotropy=8;const ec=document.createElement('canvas');ec.width=192;ec.height=128;const ex=ec.getContext('2d');ex.fillStyle='#000';ex.fillRect(0,0,192,128);for(let k=0;k<2;k++){if((k+idx)%2===0||Math.random()<.3){ex.fillStyle=Math.random()<.5?'#ffc878':'#ffe6b0';ex.fillRect(24+k*96,16,52,76)}}const te=new T.CanvasTexture(ec);te.wrapS=te.wrapT=T.RepeatWrapping;te.encoding=T.sRGBEncoding;return{map:t,em:te}}
const facMats=[];const FB=FAC.map(()=>new Builder());const roofB=new Builder();
const ROOFS=[[.62,.27,.16],[.7,.32,.2],[.55,.24,.15],[.46,.24,.2]];
function addBuilding(fi,x0,x1,hgt,z0,z1,roofCol){const B=FB[fi],w=x1-x0,d=z1-z0,yb=Math.min(H(x0,z0),H(x1,z0),H(x0,z1),H(x1,z1),H((x0+x1)/2,(z0+z1)/2)),y0=yb-1.2,y1=yb+hgt,uw=w/6,ud=d/6,vh=(y1-y0)/4;
 B.quad([x0,y0,z1],[x1,y0,z1],[x1,y1,z1],[x0,y1,z1],0,0,1,uw,vh);
 B.quad([x1,y0,z0],[x0,y0,z0],[x0,y1,z0],[x1,y1,z0],0,0,-1,uw,vh);
 B.quad([x1,y0,z1],[x1,y0,z0],[x1,y1,z0],[x1,y1,z1],1,0,0,ud,vh);
 B.quad([x0,y0,z0],[x0,y0,z1],[x0,y1,z1],[x0,y1,z0],-1,0,0,ud,vh);
 roofB.quad([x0,y1,z1],[x1,y1,z1],[x1,y1,z0],[x0,y1,z0],0,1,0,1,1,roofCol||pick(ROOFS));
 addCol(x0,x1,z0,z1,y1,y0)}
const mats0=(c,r,m)=>new T.MeshStandardMaterial({color:c,roughness:r===undefined?.7:r,metalness:m||0});
function bx(w,h,d,m,x,y,z,parent,shadow){const o=new T.Mesh(boxG,m);o.scale.set(w,h,d);o.position.set(x||0,y||0,z||0);if(shadow!==false)o.castShadow=true;o.receiveShadow=true;if(parent)parent.add(o);return o}
const boxG=new T.BoxGeometry(1,1,1);
function signTex(txt,bg,fg,w,h){const c=document.createElement('canvas');c.width=w||512;c.height=h||128;const x=c.getContext('2d');x.fillStyle=bg;x.fillRect(0,0,c.width,c.height);x.strokeStyle=fg;x.lineWidth=6;x.strokeRect(6,6,c.width-12,c.height-12);x.fillStyle=fg;x.font='bold '+Math.floor(c.height*.5)+'px Arial';x.textAlign='center';x.textBaseline='middle';x.fillText(txt,c.width/2,c.height/2+4);const t=new T.CanvasTexture(c);t.encoding=T.sRGBEncoding;return t}
function sign(txt,bg,fg,w,h,x,y,z,ry){const m=new T.Mesh(new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({map:signTex(txt,bg,fg)}));m.position.set(x,y,z);m.rotation.y=ry||0;scene.add(m);return m}
const banks=[];const shops=[];const doors=[];const treePos=[];
const SBX=[],SBZ=[];for(let j=-2;j<=8;j++)SBX.push(-185+60*j);for(let m=0;m<=9;m++)SBZ.push(830+60*m);
const GS2=isTouch?1536:2048,SC2=GS2/700;const gc2=document.createElement('canvas');gc2.width=gc2.height=GS2;
const respawnHosp={x:BC[7],z:BC[3]+26},respawnPol={x:BC[1],z:BC[4]+26};
(function(){
 const SIGNS=['PASTELARIA','TASCA DO ZÉ','GINJINHA','FARMÁCIA','CAFÉ','PEIXARIA','PADARIA','CASA DE FADOS','MERCEARIA'],SB=['#7a1f1f','#1f4a7a','#1f6b3a','#222222','#7a5a1f'];
 const signMat={},planeG=new T.PlaneGeometry(4.2,.8);let nSigns=0;
 function shopSign(x,z){if(nSigns>90)return;nSigns++;const t=pick(SIGNS),bg=pick(SB),key=t+bg;if(!signMat[key])signMat[key]=new T.MeshBasicMaterial({map:signTex(t,bg,'#fff0c8',384,72)});const m=new T.Mesh(planeG,signMat[key]);m.position.set(x,H(x,z)+3.4,z+.07);scene.add(m);bx(1.3,2.3,.12,mats0(0x5a3a22,.7),x,1.15,z+.08,scene,false);doors.push({x,z:z+1.7,type:t==='FARMÁCIA'?'P':'F',name:t,cool:0,exz:z+1.7})}
 function seatTex(col){const c=document.createElement('canvas');c.width=256;c.height=64;const g=c.getContext('2d'),hex='#'+col.toString(16).padStart(6,'0');g.fillStyle='#2b2d33';g.fillRect(0,0,256,64);
  for(let r=0;r<8;r++){g.fillStyle=r%2?hex:'#e8e8e8';g.globalAlpha=.55;g.fillRect(0,r*8,256,6);g.globalAlpha=1;
   for(let k=0;k<32;k++){const px=k*8+1,py=r*8+1;g.fillStyle=Math.random()<.55?hex:'#d8d8d8';g.fillRect(px,py+3,6,4);const cl=Math.random();if(cl<.82){g.fillStyle=cl<.4?hex:cl<.6?'#ffffff':cl<.72?'#222':'#e8b48f';g.beginPath();g.arc(px+3,py+1,2.4,0,7);g.fill();g.fillStyle=['#e8b48f','#c68863','#8d5a3b'][k%3];g.beginPath();g.arc(px+3,py-1.4,1.5,0,7);g.fill()}}}
  const t=new T.CanvasTexture(c);t.encoding=T.sRGBEncoding;t.anisotropy=4;return t}
 function stadium(cx,cz,col,name,bg){
  const pc=document.createElement('canvas');pc.width=512;pc.height=352;const pg=pc.getContext('2d');
  for(let i=0;i<10;i++){pg.fillStyle=i%2?'#2c8236':'#36963f';pg.fillRect(i*51.2,0,52,352)}
  for(let i=0;i<4000;i++){pg.fillStyle='rgba(20,70,20,.12)';pg.fillRect(Math.random()*512,Math.random()*352,2,2)}
  pg.strokeStyle='#fff';pg.lineWidth=3;pg.strokeRect(16,16,480,320);pg.beginPath();pg.moveTo(256,16);pg.lineTo(256,336);pg.stroke();pg.beginPath();pg.arc(256,176,44,0,7);pg.stroke();
  pg.strokeRect(16,96,72,160);pg.strokeRect(424,96,72,160);pg.strokeRect(16,136,28,80);pg.strokeRect(468,136,28,80);pg.fillStyle='#fff';pg.beginPath();pg.arc(256,176,3,0,7);pg.fill();
  const pt=new T.CanvasTexture(pc);pt.encoding=T.sRGBEncoding;pt.anisotropy=8;
  const apron=new T.Mesh(new T.PlaneGeometry(31,23),mats0(0x2a6a32,.95));apron.rotation.x=-PI/2;apron.position.set(cx,.03,cz);apron.receiveShadow=true;scene.add(apron);
  const pitch=new T.Mesh(new T.PlaneGeometry(26,18),new T.MeshStandardMaterial({map:pt,roughness:.95}));pitch.rotation.x=-PI/2;pitch.position.set(cx,.05,cz);pitch.receiveShadow=true;scene.add(pitch);
  const stm=new T.MeshStandardMaterial({map:seatTex(col),roughness:.8}),conc=mats0(0xcfd3d8,.7),clubM=mats0(col,.5),white=mats0(0xf2f2f2,.5);
  const STEP=1.15,RISE=1.5,K=8;
  // long sides (z), north full, south split by tunnel
  for(const sd of[-1,1])for(let k=0;k<K;k++){const h=(k+1)*RISE,zc=cz+sd*(9.5+k*STEP+STEP/2);
   if(sd<0){bx(46,h,STEP,stm,cx,h/2,zc,scene);addCol(cx-23,cx+23,zc-STEP/2,zc+STEP/2,h)}
   else{for(const hs of[-1,1]){const x0=hs<0?-23:2.5,x1=hs<0?-2.5:23;bx(x1-x0,h,STEP,stm,cx+(x0+x1)/2,h/2,zc,scene);addCol(cx+x0,cx+x1,zc-STEP/2,zc+STEP/2,h)}}}
  // ends (x)
  for(const sd of[-1,1])for(let k=0;k<K;k++){const h=(k+1)*RISE,xc=cx+sd*(13.5+k*STEP+STEP/2);bx(STEP,h,19,stm,xc,h/2,cz,scene);addCol(xc-STEP/2,xc+STEP/2,cz-9.5,cz+9.5,h)}
  // tunnel roof
  bx(5,.5,10,conc,cx,3.4,cz+14,scene);
  // outer walls
  const WH=13;bx(47,WH,.8,conc,cx,WH/2,cz-19.4,scene);addCol(cx-23.5,cx+23.5,cz-19.8,cz-19,WH);
  for(const hs of[-1,1]){const x0=hs<0?-23.5:2.5,x1=hs<0?-2.5:23.5;bx(x1-x0,WH,.8,conc,cx+(x0+x1)/2,WH/2,cz+19.4,scene);addCol(cx+x0,cx+x1,cz+19,cz+19.8,WH)}
  bx(5,WH-5,.8,conc,cx,5+(WH-5)/2,cz+19.4,scene);
  sign('ENTRADA · '+name,'#15151a','#ffffff',8.6,1.6,cx,9,cz+19.85,0);bx(5.4,.25,1,mats0(0xffd24a,.5),cx,5.15,cz+19.9,scene,false);
  for(const sd of[-1,1]){bx(.8,WH,38.8,conc,cx+sd*23.4,WH/2,cz,scene);addCol(cx+sd*23.4-.5,cx+sd*23.4+.5,cz-19.8,cz+19.8,WH)}
  // club coloured band + pillars
  bx(47,1.1,.9,clubM,cx,WH-.55,cz-19.4,scene,false);bx(47,1.1,.9,clubM,cx,WH-.55,cz+19.4,scene,false);for(const sd of[-1,1])bx(.9,1.1,38.8,clubM,cx+sd*23.4,WH-.55,cz,scene,false);
  for(let k=-22;k<=22;k+=5.5){bx(.7,WH,.7,clubM,cx+k,WH/2,cz-19.9,scene);if(Math.abs(k)>3.5)bx(.7,WH,.7,clubM,cx+k,WH/2,cz+19.9,scene)}
  // roofs over stands
  for(const sd of[-1,1]){const r=bx(47,.35,8,white,cx,13.7,cz+sd*15.4,scene);r.rotation.x=-sd*.1;const r2=bx(8,.35,38,white,cx+sd*19.6,13.7,cz,scene);r2.rotation.z=sd*.1;bx(47,.5,.5,clubM,cx,14.4,cz+sd*11.4,scene,false);bx(.5,.5,38,clubM,cx+sd*15.6,14.4,cz,scene,false)}
  // LED ad boards around pitch
  const led=new T.MeshStandardMaterial({color:col,emissive:col,emissiveIntensity:.9});for(const sd of[-1,1]){bx(26,.8,.12,led,cx,.4,cz+sd*9.2,scene,false);bx(.12,.8,18,led,cx+sd*13.2,.4,cz,scene,false)}
  // goals
  for(const sd of[-1,1]){const gx=cx+sd*12.9;bx(.12,2.4,.12,white,gx,1.2,cz-3.65,scene,false);bx(.12,2.4,.12,white,gx,1.2,cz+3.65,scene,false);bx(.12,.12,7.4,white,gx,2.4,cz,scene,false);
   const net=new T.Mesh(new T.PlaneGeometry(7.3,2.4),new T.MeshBasicMaterial({color:0xffffff,transparent:true,opacity:.22,side:T.DoubleSide,depthWrite:false}));net.rotation.y=PI/2;net.position.set(gx+sd*1.1,1.2,cz);scene.add(net)}
  // floodlight towers
  const lamp=new T.MeshStandardMaterial({color:0xffffff,emissive:0xfff4d0,emissiveIntensity:2.2}),pole=mats0(0x777c84,.6);
  for(const sx of[-1,1])for(const sz of[-1,1]){const tx=cx+sx*25.3,tz=cz+sz*21.5;bx(.55,26,.55,pole,tx,13,tz,scene);addCol(tx-.4,tx+.4,tz-.4,tz+.4,26);const lp=bx(4,2.2,.5,lamp,tx-sx*1.2,26.5,tz-sz*.8,scene,false);lp.rotation.y=Math.atan2(-sx,-sz)}
  // scoreboard + name
  sign(name,bg,'#ffffff',14,1.8,cx,10.5,cz+20.05,0)}
 for(let i=0;i<N;i++)for(let j=0;j<N;j++){const t=SPECIAL[i+','+j]||'city',cx=BC[i],cz=BC[j];const n0=scene.children.length,r0=relCols.length;
  if(t==='city'||t==='park'||t==='plaza'||t==='rossio'||t==='lift')for(let k=-24;k<=24;k+=8){if(Math.random()<.6)treePos.push([cx+27.5,cz+k+rnd(-1,1)]);if(Math.random()<.6)treePos.push([cx-27.5,cz+k+rnd(-1,1)]);if(Math.random()<.6)treePos.push([cx+k+rnd(-1,1),cz+27.5]);if(Math.random()<.6)treePos.push([cx+k+rnd(-1,1),cz-27.5])}
  if(t==='city'){const cols=2+(Math.random()<.5?1:0),cw=(52-(cols-1)*2)/cols;
   for(let c=0;c<cols;c++)for(let r=0;r<2;r++){const x0=cx-26+c*(cw+2)+rnd(0,1),z0=cz-26+r*27+rnd(0,1);const x1=x0+cw-rnd(0,1),z1=z0+25-rnd(0,1);
    const tall=Math.random()<.1;const h=tall?rnd(30,46):rnd(14,26);addBuilding(Math.floor(Math.random()*8),x0,x1,h,z0,z1);if(r===1&&Math.random()<.4)shopSign((x0+x1)/2,z1)}}
  else if(t==='bank'){addBuilding(8,cx-18,cx+18,16,cz-14,cz+14,[.3,.32,.36]);
   sign('BANCO DE LISBOA','#13294b','#ffd35a',10,2.5,cx,11,cz+14.1,0);
   const mk=new T.Mesh(new T.CylinderGeometry(1.6,1.6,.12,24),new T.MeshBasicMaterial({color:0x44ff88}));mk.position.set(cx,.08,cz+19);scene.add(mk);
   const bm=new T.Mesh(new T.CylinderGeometry(1.3,1.3,16,16,1,true),new T.MeshBasicMaterial({color:0x44ff88,transparent:true,opacity:.22,depthWrite:false,side:T.DoubleSide}));bm.position.set(cx,8,cz+19);scene.add(bm);
   banks.push({x:cx,z:cz+19,prog:0,cool:0,mk,bm});bx(1.6,2.6,.15,mats0(0x2a62d6,.5),cx+10,1.3,cz+14.1,scene,false);doors.push({x:cx+10,z:cz+16.5,type:'K',name:'BANCO DE LISBOA',cool:0,exz:cz+16.5})}
  else if(t==='shopC'||t==='shopG'||t==='shopM'||t==='shopB'){const nm=t==='shopC'?(i===3?'MODA LISBOA':'ROUPA DO BAIRRO'):t==='shopB'?'BARBEARIA':t==='shopG'?'ARMARIA LUSA':'SUPERMERCADO',bg=t==='shopC'?'#5a1f6b':t==='shopB'?'#1f3f7a':t==='shopG'?'#2a2a2e':'#1f6b3a';
   addBuilding(t==='shopC'?11:t==='shopB'?4:t==='shopG'?10:3,cx-18,cx+18,9,cz-12,cz+12,[.35,.35,.38]);
   sign(nm,bg,'#ffe9a0',12,2.6,cx,6.5,cz+12.1,0);bx(14,.4,3,mats0(t==='shopC'?0x8a2a9a:t==='shopB'?0x2a4a9a:t==='shopG'?0x444448:0x2a9a4a),cx,3.6,cz+13.4,scene,false);
   const col=t==='shopC'?0xff66ff:t==='shopB'?0x66aaff:t==='shopG'?0xffaa33:0x33ddff;
   if(t==='shopB'){const rd=mats0(0xd01818,.5),wh=mats0(0xf2f2f2,.5);for(let q=0;q<6;q++)bx(.5,.45,.5,q%2?rd:wh,cx+8,.3+q*.45,cz+13.2,scene,false)}
   const mk=new T.Mesh(new T.CylinderGeometry(1.6,1.6,.12,24),new T.MeshBasicMaterial({color:col}));mk.position.set(cx,.08,cz+17);scene.add(mk);
   const bm=new T.Mesh(new T.CylinderGeometry(1.3,1.3,14,16,1,true),new T.MeshBasicMaterial({color:col,transparent:true,opacity:.22,depthWrite:false,side:T.DoubleSide}));bm.position.set(cx,7,cz+17);scene.add(bm);
   shops.push({x:cx,z:cz+17,type:t.slice(4),name:nm,cool:0,col:'#'+col.toString(16).padStart(6,'0'),mk,bm})}
  else if(t==='home'){addBuilding(5,cx-16,cx+16,12,cz-12,cz+12,[.74,.38,.22]);sign('A TUA CASA','#1f4f9a','#ffe9a0',9,2,cx,8,cz+12.1,0);
   bx(8,.4,2.4,mats0(0x2a62d6),cx,3.6,cz+13.3,scene,false);for(const sx of[-1,1]){treePos.push([cx+sx*20,cz+16]);bx(.6,1.2,10,mats0(0xf2f2f2,.7),cx+sx*11.5,.6,cz+18,scene,false)}
   const mk=new T.Mesh(new T.CylinderGeometry(1.6,1.6,.12,24),new T.MeshBasicMaterial({color:0xffd24a}));mk.position.set(cx,.08,cz+17);scene.add(mk);
   const bm=new T.Mesh(new T.CylinderGeometry(1.3,1.3,14,16,1,true),new T.MeshBasicMaterial({color:0xffd24a,transparent:true,opacity:.25,depthWrite:false,side:T.DoubleSide}));bm.position.set(cx,7,cz+17);scene.add(bm);
   shops.push({x:cx,z:cz+17,type:'Z',name:'A TUA CASA',cool:0,col:'#ffd24a',mk,bm})}
  else if(t==='hospital'){addBuilding(9,cx-20,cx+20,22,cz-15,cz+15,[.7,.7,.72]);sign('HOSPITAL','#ffffff','#d11a2a',10,2.5,cx,17,cz+15.1,0);bx(1.2,5,.4,mats0(0xd11a2a),cx,19,cz+15.2,scene,false);bx(5,1.2,.4,mats0(0xd11a2a),cx,19,cz+15.2,scene,false);bx(1.8,2.8,.15,mats0(0x2a62d6,.5),cx+12,1.4,cz+15.1,scene,false);doors.push({x:cx+12,z:cz+17.5,type:'H',name:'HOSPITAL',cool:0,exz:cz+17.5})}
  else if(t==='police'){addBuilding(10,cx-18,cx+18,14,cz-13,cz+13,[.2,.22,.28]);sign('POLÍCIA','#10264f','#ffffff',9,2.3,cx,10,cz+13.1,0);
   bx(3,.6,.6,new T.MeshBasicMaterial({color:0x2a6bff}),cx,15.2,cz+12,scene,false)}
  else if(t==='park'){for(let k=0;k<26;k++){const a2=rnd(-25,25),b2=rnd(-25,25);if(Math.abs(a2)<4||Math.abs(b2)<4)continue;treePos.push([cx+a2,cz+b2])}
   if(j===3){const m=mats0(0xd8d2c4,.8);bx(5,3,5,m,cx,1.5,cz,scene);const col=new T.Mesh(new T.CylinderGeometry(1.1,1.5,22,12),m);col.position.set(cx,14,cz);col.castShadow=true;scene.add(col);
    bx(2,4,2,mats0(0x59503f,.6,.3),cx,27,cz,scene);bx(1,1,1,mats0(0x59503f,.6,.3),cx,30,cz,scene);addCol(cx-2.5,cx+2.5,cz-2.5,cz+2.5,26);
    sign('MARQUÊS DE POMBAL','#222','#ffe9a0',6,1.2,cx,4.8,cz+2.6,0)}}
  else if(t==='plaza'){addBuilding(3,cx-29,cx-16,15,cz-26,cz+8,[.55,.28,.17]);addBuilding(3,cx+16,cx+29,15,cz-26,cz+8,[.55,.28,.17]);
   const st=mats0(0xe6d9b5,.8);bx(4,15,4,st,cx-9,7.5,cz+22,scene);bx(4,15,4,st,cx+9,7.5,cz+22,scene);bx(22,5,4.4,st,cx,17.5,cz+22,scene);bx(24,1.4,5,mats0(0xcfc09a),cx,20.7,cz+22,scene);
   bx(8,3,3,mats0(0xb9a77c),cx,23,cz+22,scene);sign('VIRTUTI','#e6d9b5','#6a5a38',8,1.6,cx,17.5,cz+19.7,0);
   addCol(cx-11,cx-7,cz+20,cz+24,16);addCol(cx+7,cx+11,cz+20,cz+24,16);
   bx(6,4,6,st,cx,2,cz-4,scene);bx(1.6,2.4,4,mats0(0x6b5b3a,.5,.4),cx,6,cz-4,scene);bx(1,2,1,mats0(0x6b5b3a,.5,.4),cx,8,cz-3,scene);addCol(cx-3,cx+3,cz-7,cz-1,9)}
  else if(t==='rossio'){const st=mats0(0xe6dcc0,.85),dk=mats0(0x59503f,.6,.3);
   bx(5,3,5,st,cx,1.5,cz+2,scene);const col=new T.Mesh(new T.CylinderGeometry(.9,1.1,13,12),st);col.position.set(cx,9.5,cz+2);col.castShadow=true;scene.add(col);bx(1.6,3.2,1.6,dk,cx,17.2,cz+2,scene);addCol(cx-2.5,cx+2.5,cz-.5,cz+4.5,17);
   sign('D. PEDRO IV','#222','#ffe9a0',4,.9,cx,2,cz+4.6,0);
   for(const sd of[-1,1]){const f=new T.Mesh(new T.CylinderGeometry(3.2,3.6,1,20),st);f.position.set(cx+sd*15,.5,cz+4);scene.add(f);const w=new T.Mesh(new T.CylinderGeometry(2.7,2.7,.2,20),new T.MeshStandardMaterial({color:0x4a8ec2,roughness:.1,metalness:.5}));w.position.set(cx+sd*15,1.05,cz+4);scene.add(w);bx(1,4,1,st,cx+sd*15,3,cz+4,scene);addCol(cx+sd*15-3.6,cx+sd*15+3.6,cz+.4,cz+7.6,5)}
   addBuilding(2,cx-14,cx+14,16,cz-27,cz-18,[.5,.3,.2]);for(let k=-5;k<=5;k++){const c=new T.Mesh(new T.CylinderGeometry(.5,.5,9,8),st);c.position.set(cx+k*2.2,4.5,cz-16.8);c.castShadow=true;scene.add(c)}bx(26,1.2,3,st,cx,9.6,cz-16.8,scene);
   addBuilding(3,cx-29,cx-17,18,cz-27,cz+27,[.55,.28,.17]);addBuilding(0,cx+17,cx+29,18,cz-27,cz+27,[.55,.28,.17]);
   sign('TEATRO NACIONAL D. MARIA II','#222','#ffe9a0',10,1.1,cx,11.5,cz-15.2,0)}
  else if(t==='lift'){const iron=mats0(0x3b342b,.5,.6);
   addBuilding(0,cx-26,cx+26,22,cz-26,cz-12);addBuilding(1,cx-26,cx+26,20,cz+12,cz+26);
   for(const a2 of[-3,3])for(const b2 of[-3,3])bx(1,30,1,iron,cx+a2,15,cz+b2,scene);
   for(const y of[7,14,21])for(const sd of[-1,1]){bx(7,.6,.6,iron,cx,y,cz+sd*3,scene);bx(.6,.6,7,iron,cx+sd*3,y,cz,scene)}
   bx(8,1,8,iron,cx,30.5,cz,scene);bx(6,3,6,mats0(0x6a5a44,.6,.4),cx,32.5,cz,scene);const sp2=new T.Mesh(new T.ConeGeometry(3.4,5,8),iron);sp2.position.set(cx,36.5,cz);scene.add(sp2);
   bx(2,.6,14,iron,cx,28,cz-8,scene);addCol(cx-3.6,cx+3.6,cz-3.6,cz+3.6,34);sign('ELEVADOR DE SANTA JUSTA','#222','#ffe9a0',8,1,cx,5,cz+3.7,0)}
  else if(t==='belem'){const st=mats0(0xe9dcbb,.8);bx(11,6,11,st,cx,3,cz+8,scene);bx(8,16,8,st,cx,14,cz+8,scene);bx(9,1,9,mats0(0xcfc09a),cx,22.5,cz+8,scene);
   for(let k=-1;k<=1;k+=2)for(let m=-1;m<=1;m+=2)bx(1.6,2.4,1.6,st,cx+k*3.6,24,cz+8+m*3.6,scene);
   const tu=new T.Mesh(new T.CylinderGeometry(1.6,1.8,6,10),st);tu.position.set(cx,26,cz+8);tu.castShadow=true;scene.add(tu);
   const cu=new T.Mesh(new T.ConeGeometry(2,2.4,10),mats0(0xb0b0a0));cu.position.set(cx,30,cz+8);scene.add(cu);addCol(cx-5.5,cx+5.5,cz+2.5,cz+13.5,24);
   sign('TORRE DE BELÉM','#2b2b2b','#fff2c0',6,1.2,cx,3,cz+2.3,0)}
  else if(t==='mosteiro'){const lm=mats0(0xe8dfc6,.85);addBuilding(11,cx-27,cx+27,13,cz-14,cz+2,[.6,.6,.55]);
   for(let k=-12;k<=12;k++)bx(1.4,6,1,lm,cx+k*2,3,cz+2.5,scene);bx(54,.8,1.6,lm,cx,6.4,cz+2.5,scene);
   for(const sd of[-1,1]){const tw=new T.Mesh(new T.CylinderGeometry(2,2.3,22,10),lm);tw.position.set(cx+sd*23,11,cz-6);tw.castShadow=true;scene.add(tw);const cp=new T.Mesh(new T.ConeGeometry(2.6,6,10),mats0(0x7e8a8c));cp.position.set(cx+sd*23,25,cz-6);scene.add(cp)}
   const spire=new T.Mesh(new T.ConeGeometry(2.4,10,8),mats0(0x7e8a8c));spire.position.set(cx,18,cz-6);scene.add(spire);
   sign('MOSTEIRO DOS JERÓNIMOS','#2b2b2b','#ffe9a0',10,1.3,cx,8.5,cz+3.1,0);
   const pm=mats0(0xe9e2cf,.85);bx(8,2,16,pm,cx+10,1,cz+20,scene);const mast=bx(2.4,24,3,pm,cx+10,13,cz+19,scene);mast.rotation.x=.45;
   for(let k=0;k<5;k++){bx(.9,2.4,.8,pm,cx+8.6,3.6+k*1.8,cz+16+k*1.2,scene,false);bx(.9,2.4,.8,pm,cx+11.4,3.6+k*1.8,cz+16+k*1.2,scene,false)}
   addCol(cx+6,cx+14,cz+12,cz+28,8);sign('PADRÃO DOS DESCOBRIMENTOS','#2b2b2b','#ffe9a0',9,1.1,cx+10,3,cz+11.8,PI)}
  else if(t==='castle'){const hill=new T.Mesh(new T.CylinderGeometry(25,34,8,28),mats0(0x6d8a4c,1));hill.position.set(cx,4,cz);hill.receiveShadow=true;scene.add(hill);
   const wm=mats0(0xcdbf9c,.85);const y0=8;
   bx(44,12,4,wm,cx,y0+6,cz-20,scene);bx(44,12,4,wm,cx,y0+6,cz+20,scene);bx(4,12,44,wm,cx-20,y0+6,cz,scene);bx(4,12,44,wm,cx+20,y0+6,cz,scene);
   for(const a2 of[-20,20])for(const b2 of[-20,20]){const tw=new T.Mesh(new T.CylinderGeometry(4,4.4,20,12),wm);tw.position.set(cx+a2,y0+10,cz+b2);tw.castShadow=true;scene.add(tw);const cp=new T.Mesh(new T.ConeGeometry(4.6,5,12),mats0(0xa8472a));cp.position.set(cx+a2,y0+22.5,cz+b2);scene.add(cp)}
   bx(12,18,12,wm,cx,y0+9,cz,scene);bx(12.6,1.4,12.6,mats0(0x8c8068),cx,y0+18.5,cz,scene);bx(.3,7,.3,mats0(0x444444),cx,y0+23,cz,scene);bx(3,1.8,.1,mats0(0xd22b2b),cx+1.5,y0+25,cz,scene,false);
   addCol(cx-22,cx+22,cz-22,cz+22,34);sign('CASTELO DE SÃO JORGE','#2b2b2b','#ffe9a0',9,1.4,cx,6,cz+34.6,0)}
  else if(t==='nacoes'){const wh=mats0(0xf2f4f6,.4,.2);bx(5,70,5,wh,cx+10,35,cz-10,scene);
   const sail=new T.Mesh(new T.PlaneGeometry(14,60),new T.MeshStandardMaterial({color:0xf5f7fa,roughness:.5,side:T.DoubleSide}));sail.position.set(cx+10,38,cz-6.5);scene.add(sail);addCol(cx+7.5,cx+12.5,cz-12.5,cz-7.5,70);
   addBuilding(9,cx-26,cx+4,9,cz+2,cz+24,[.45,.55,.62]);sign('OCEANÁRIO DE LISBOA','#0e3b63','#ffffff',9,1.2,cx-11,6,cz+24.1,0);sign('TORRE VASCO DA GAMA','#222','#ffffff',9,1.2,cx+10,4,cz-7.4,0)}
  else if(t==='luz')stadium(cx,cz,0xd01a2c,'ESTÁDIO DA LUZ','#c8102e');
  else if(t==='alvalade')stadium(cx,cz,0x0a7a3a,'ESTÁDIO JOSÉ ALVALADE','#0a7a3a');
  else if(t==='forest'){for(let k=0;k<70;k++)treePos.push([cx+rnd(-27,27),cz+rnd(-27,27)])}
  if(t!=='city'&&t!=='forest'){const Hc=FLAT[i+','+j];for(let q=n0;q<scene.children.length;q++)scene.children[q].position.y+=Hc;for(let q=r0;q<relCols.length;q++){relCols[q].y0=Hc;relCols[q].h+=Hc}}
 }
 // ===== MARGEM SUL (Almada) =====
 {
 const g=gc2.getContext('2d');const p2=v=>(v+350)*SC2,q2=v=>(v-770)*SC2;
 const BTY={'2,0':'cristo','7,0':'ferry','4,0':'miradouro','1,3':'igreja','5,4':'mercado','3,2':'parque','8,1':'parque','5,2':'praca'};
 // fundo e passeio
 g.fillStyle='#7f8c58';g.fillRect(0,0,GS2,GS2);
 g.fillStyle='#b9b19a';g.fillRect(p2(SBX[0]),q2(815),(SBX[10]-SBX[0])*SC2,(1380-815)*SC2);
 g.fillStyle='#e6dfcb';g.fillRect(0,0,GS2,q2(815));
 g.strokeStyle='rgba(60,60,60,.45)';g.lineWidth=.4*SC2;
 for(let z=772;z<815;z+=3){g.beginPath();for(let x=-350;x<=350;x+=4){const yy=z+Math.sin(x*.5)*.8;if(x===-350)g.moveTo(p2(x),q2(yy));else g.lineTo(p2(x),q2(yy))}g.stroke()}
 // quarteirões
 for(let bj=0;bj<10;bj++)for(let m=0;m<9;m++){const ty=BTY[bj+','+m]||'res';const x0=SBX[bj]+5,x1=SBX[bj+1]-5,z0=SBZ[m]+5,z1=SBZ[m+1]-5;
  g.fillStyle=ty==='parque'?'#5f8f40':ty==='praca'||ty==='cristo'||ty==='igreja'||ty==='ferry'||ty==='miradouro'?'#e8e0cc':ty==='mercado'?'#d6cdb5':'#a79f8a';
  g.fillRect(p2(x0),q2(z0),(x1-x0)*SC2,(z1-z0)*SC2);
  if(ty==='parque'){g.strokeStyle='#d8cfa8';g.lineWidth=2.2*SC2;g.beginPath();g.moveTo(p2(x0),q2(z0));g.lineTo(p2(x1),q2(z1));g.moveTo(p2(x1),q2(z0));g.lineTo(p2(x0),q2(z1));g.stroke()}
  if(ty==='cristo'||ty==='praca'||ty==='igreja'){g.strokeStyle='rgba(40,40,40,.35)';g.lineWidth=.35*SC2;for(let a=x0;a<=x1;a+=3){g.beginPath();g.moveTo(p2(a),q2(z0));g.lineTo(p2(a),q2(z1));g.stroke()}}}
 // estradas
 g.fillStyle='#3a3a3f';for(const x of SBX)g.fillRect(p2(x-5),q2(x===-185?770:815),10*SC2,(1380-(x===-185?770:815))*SC2);
 for(const z of SBZ)g.fillRect(p2(SBX[0]-5),q2(z-5),(SBX[10]-SBX[0]+10)*SC2,10*SC2);
 g.strokeStyle='#e8e0a0';g.lineWidth=.35*SC2;g.setLineDash([3*SC2,3*SC2]);
 for(const x of SBX){g.beginPath();g.moveTo(p2(x),q2(x===-185?770:815));g.lineTo(p2(x),q2(1380));g.stroke()}
 for(const z of SBZ){g.beginPath();g.moveTo(p2(SBX[0]),q2(z));g.lineTo(p2(SBX[10]),q2(z));g.stroke()}
 g.setLineDash([]);
 // praia
 const sg=g.createLinearGradient(0,q2(1380),0,q2(1452));sg.addColorStop(0,'#eadcae');sg.addColorStop(.7,'#e4d09a');sg.addColorStop(1,'#bba879');
 g.fillStyle=sg;g.fillRect(0,q2(1380),GS2,(1452-1380)*SC2);g.fillStyle='rgba(255,255,255,.9)';g.fillRect(0,q2(1449.6),GS2,2.4*SC2);
 g.clearRect(0,q2(1452),GS2,GS2-q2(1452));
 const t2=new T.CanvasTexture(gc2);t2.encoding=T.sRGBEncoding;t2.anisotropy=8;
 const gm2=new T.Mesh(new T.PlaneGeometry(700,700),new T.MeshStandardMaterial({map:t2,roughness:.95,alphaTest:.5}));gm2.rotation.x=-PI/2;gm2.position.set(0,0,1120);gm2.receiveShadow=true;scene.add(gm2);
 for(const sx of[-1,1]){const l=new T.Mesh(new T.PlaneGeometry(2650,700),new T.MeshStandardMaterial({color:0x8a8a58,roughness:1}));l.rotation.x=-PI/2;l.position.set(sx*1675,-.04,1120);scene.add(l)}
 // placa de boas-vindas
 sign('BEM-VINDO A ALMADA','#1f4a7a','#fff',12,2,BRIDGE_X,4,774,0);bx(.5,4,.5,mats0(0x444444),BRIDGE_X-6.2,2,774,scene,false);bx(.5,4,.5,mats0(0x444444),BRIDGE_X+6.2,2,774,scene,false);
 // ---- ajudantes
 const stone=mats0(0xefe9dc,.8),wood=mats0(0x7a5a3a,.8),glass=mats0(0x7fb6d8,.2,.3);
 const SSIGN=['PEIXE FRITO','MARISQUEIRA','TASCA DO CACILHEIRO','PASTELARIA ALMADENSE','CAFÉ DO CRISTO','FARMÁCIA ALMADA','PADARIA DO TEJO','CERVEJARIA','GELADARIA'],SBG=['#7a1f1f','#1f4a7a','#1f6b3a','#222222','#7a5a1f'];
 let nSD=0;
 function sdoor(x,zf,name,type,bg){sign(name,bg||pick(SBG),'#fff0c8',4.2,.8,x,3.4,zf+.07,0);bx(1.3,2.3,.12,mats0(0x5a3a22,.7),x,1.15,zf+.08,scene,false);doors.push({x,z:zf+1.7,type,name,cool:0,exz:zf+1.7});nSD++}
 function tree(x,z){treePos.push([x,z])}
 const TERR=[[.7,.33,.2],[.66,.28,.17],[.76,.4,.25],[.6,.27,.18]];
 function resBlock(bj,m){const x0=SBX[bj]+7,x1=SBX[bj+1]-7,z0=SBZ[m]+7,z1=SBZ[m+1]-7,mx=(x0+x1)/2,mz=(z0+z1)/2;const beach=m===8;
  for(const a of[[x0,mx-1.5],[mx+1.5,x1]])for(const b of[[z0,mz-1.5],[mz+1.5,z1]]){
   const hh=beach?rnd(14,24):rnd(8,15);addBuilding(Math.floor(rnd(0,12)),a[0],a[1],hh,b[0],b[1],pick(TERR));
   if(b[1]===z1&&nSD<16&&Math.random()<.38){const t=pick(SSIGN);sdoor((a[0]+a[1])/2,z1,t,t==='FARMÁCIA ALMADA'?'P':'F')}}}
 for(let bj=0;bj<10;bj++)for(let m=0;m<9;m++){if(BTY[bj+','+m])continue;resBlock(bj,m)}
 const C=(bj)=>SBX[bj]+30,Z=(m)=>SBZ[m]+30;
 // ---- CRISTO REI
 {const cx=C(2),cz=Z(0);
  for(let k=0;k<3;k++)bx(30-k*6,.3+k*.3,30-k*6,stone,cx,.15*(k+1)+k*.1,cz,scene,false);
  bx(16,3,16,stone,cx,2.2,cz,scene);bx(11,34,9,stone,cx,20.5,cz,scene);bx(8,5,7,stone,cx,40.5,cz,scene);
  bx(9,.6,8,stone,cx,43.3,cz,scene);
  bx(3.6,7,2.8,stone,cx,47,cz,scene);bx(2.6,9,1.8,stone,cx,54,cz,scene);bx(1.7,2,1.7,stone,cx,59.5,cz,scene);
  bx(24,1.5,1.4,stone,cx,57,cz,scene);bx(3,5,1.2,stone,cx-11,55,cz,scene,false);bx(3,5,1.2,stone,cx+11,55,cz,scene,false);
  addCol(cx-8,cx+8,cz-8,cz+8,45,0);
  sign('SANTUÁRIO DO CRISTO REI','#e8e0cc','#2b2b2b',12,1.6,cx,6,cz+8.1,0);
  for(const sx of[-1,1]){for(const sz of[-1,1]){tree(cx+sx*21,cz+sz*21);tree(cx+sx*21,cz+sz*8)}}
  for(const sx of[-1,1])bx(.5,.5,4,wood,cx+sx*16,.5,cz+12,scene,false);}
 // ---- CACILHAS (terminal fluvial)
 {const cx=C(7),cz=Z(0);addBuilding(9,cx-20,cx+20,9,cz-14,cz+14,[.6,.62,.66]);
  sign('CACILHAS · TRANSTEJO','#1f4a7a','#fff',12,2,cx,7.4,cz+14.1,0);bx(1.6,2.6,.15,mats0(0x2a62d6,.5),cx+10,1.3,cz+14.1,scene,false);doors.push({x:cx+10,z:cz+16.5,type:'F',name:'CAFÉ DO CAIS',cool:0,exz:cz+16.5});
  bx(10,.8,32,wood,cx,-.1,757,scene,false);for(let k=0;k<6;k++)for(const sx of[-1,1])bx(.5,2,.5,wood,cx+sx*5,.4,744+k*6,scene,false);
  for(const sx of[-1,1])tree(cx+sx*22,cz+22)}
 // ---- BOCA DO VENTO (miradouro + elevador)
 {const cx=C(4),cz=Z(0);bx(44,1,26,mats0(0xd2c8ae,.9),cx,.5,cz,scene,false);
  for(let k=-5;k<=5;k++)bx(.3,1.2,.3,mats0(0x333333),cx+k*4,1.6,cz-12.5,scene,false);bx(44,.2,.3,mats0(0x333333),cx,2.2,cz-12.5,scene,false);
  bx(5,24,5,glass,cx+16,12,cz-8,scene);bx(6,1,6,mats0(0x444444),cx+16,24.5,cz-8,scene);addCol(cx+13.5,cx+18.5,cz-10.5,cz-5.5,25,0);
  sign('ELEVADOR BOCA DO VENTO','#1f6b3a','#fff',9,1.4,cx+16,3.5,cz-5.4,0);
  for(let k=-2;k<=2;k++)bx(3,.5,.9,wood,cx-14+k*6,.9,cz-7,scene,false);
  for(let k=0;k<6;k++)tree(cx-20+k*8,cz+10)}
 // ---- IGREJA
 {const cx=C(1),cz=Z(3);addBuilding(5,cx-11,cx+11,13,cz-14,cz+10,[.62,.27,.16]);addBuilding(5,cx-3,cx+3,27,cz+10,cz+16,[.5,.5,.52]);
  sign('IGREJA MATRIZ DE ALMADA','#e8e0cc','#222',8,1.2,cx,9,cz+16.1,0);bx(1.6,3,.12,mats0(0x5a3a22),cx,1.5,cz+16.12,scene,false);
  for(const sx of[-1,1]){tree(cx+sx*20,cz+20);tree(cx+sx*20,cz-6)}}
 // ---- MERCADO
 {const cx=C(5),cz=Z(4);addBuilding(11,cx-20,cx+20,9,cz-14,cz+14,[.7,.3,.2]);
  sign('MERCADO MUNICIPAL','#7a5a1f','#fff0c8',10,1.6,cx,7,cz+14.1,0);bx(1.6,2.6,.15,mats0(0x5a3a22),cx,1.3,cz+14.1,scene,false);doors.push({x:cx,z:cz+16.5,type:'M',name:'MERCADO DE ALMADA',cool:0,exz:cz+16.5});
  for(const sx of[-1,1])tree(cx+sx*22,cz+20)}
 // ---- PARQUES
 for(const [bj,m] of[[3,2],[8,1]]){const cx=C(bj),cz=Z(m);for(let k=0;k<28;k++){const a=rnd(-22,22),b=rnd(-22,22);if(Math.abs(a)<3||Math.abs(b)<3)continue;tree(cx+a,cz+b)}
  for(const s of[-1,1]){bx(3,.5,.9,wood,cx+s*6,.5,cz+4,scene,false);bx(.9,.5,3,wood,cx+4,.5,cz+s*6,scene,false)}}
 // ---- PRAÇA com fonte
 {const cx=C(5),cz=Z(2);bx(10,.8,10,stone,cx,.4,cz,scene);bx(7,1.6,7,stone,cx,.9,cz,scene);bx(6.4,.3,6.4,mats0(0x3f89c6,.1,.2),cx,1.8,cz,scene,false);bx(1,3.5,1,stone,cx,2.5,cz,scene);addCol(cx-5,cx+5,cz-5,cz+5,2,0);
  for(const sx of[-1,1])for(const sz of[-1,1])tree(cx+sx*20,cz+sz*20)}
 // ---- PRAIA (Costa da Caparica)
 {const uc=[0xd8382f,0x2a62d6,0xf0c030,0xffffff,0x2fae4f,0xe0409a];
  for(let k=0;k<46;k++){const x=rnd(-320,320),z=rnd(1405,1440),col=pick(uc);bx(.12,2.4,.12,mats0(0xdddddd),x,1.2,z,scene,false);const c=new T.Mesh(new T.ConeGeometry(1.9,.8,10),mats0(col,.8));c.position.set(x,2.6,z);scene.add(c);bx(1.3,.06,2.2,mats0(pick(uc),.9),x+rnd(-2,2),.04,z+2.2,scene,false)}
  for(const [x,nm,ty,bg] of[[-215,'BAR DA PRAIA','F','#1f6b3a'],[-35,'SURF SHOP CAPARICA','F','#1f4a7a'],[205,'APANHA SOL','F','#7a1f1f']]){const zz=1396;addBuilding(Math.floor(rnd(0,12)),x-6,x+6,4.4,zz-4,zz+4,[.45,.3,.2]);sdoor(x,zz+4,nm,ty,bg)}
  for(const x of[-140,110]){bx(3,.4,3,wood,x,2.6,1420,scene);for(const s of[-1,1])for(const t of[-1,1])bx(.3,2.6,.3,wood,x+s*1.2,1.3,1420+t*1.2,scene,false);bx(3.6,1.6,3.2,mats0(0xd8382f,.8),x,4.5,1420,scene);}
  for(let k=0;k<10;k++){const x=rnd(-300,300),z=1432+rnd(-3,3),b=bx(.4,.12,2.4,mats0(pick(uc),.5),x,.9,z,scene,false);b.rotation.x=-.25}
  sign('PRAIA DA COSTA DA CAPARICA','#1f4a7a','#fff',14,2,0,5.5,1380.6,PI);for(const sx of[-7.4,7.4])bx(.4,6,.4,mats0(0x444444),sx,3,1380.6,scene,false);
  for(let k=-8;k<=8;k++)tree(k*36+rnd(-3,3),1383)}
 }
 FB.forEach((B,k)=>{if(!B.v)return;const ft=facTex(FAC[k],k);const fm=new T.MeshStandardMaterial({map:ft.map,emissiveMap:ft.em,emissive:0xffffff,emissiveIntensity:0,roughness:.85});facMats.push(fm);const m=new T.Mesh(B.geo(),fm);m.castShadow=true;m.receiveShadow=true;scene.add(m)});
 const rm=new T.Mesh(roofB.geo(),new T.MeshStandardMaterial({vertexColors:true,roughness:.9}));rm.castShadow=true;rm.receiveShadow=true;scene.add(rm);
})();
// far shore: Almada + Cristo Rei, Ponte Vasco da Gama
(function(){const land=new T.Mesh(new T.PlaneGeometry(6000,1200),new T.MeshStandardMaterial({color:0x8a8a58,roughness:1}));land.rotation.x=-PI/2;land.position.set(0,-.05,2500);scene.add(land);
 const hg=new T.SphereGeometry(1,20,12),gm=new T.MeshStandardMaterial({color:0x79844f,roughness:1});
 for(let i=0;i<10;i++){const hx=-560+i*125+rnd(-20,20),hz=1960+rnd(0,70),hh=i===3?85:rnd(25,55);const h=new T.Mesh(hg,gm);h.position.set(hx,0,hz);h.scale.set(rnd(150,220),hh,rnd(80,120));scene.add(h);}
 const dm=mats0(0xd9d9d9,.6),py=mats0(0xe8e8e8,.5),X=820;bx(18,2.5,750,dm,X,12,725,scene,false);
 for(let z=380;z<=1080;z+=60)bx(3,12,3,dm,X,6,z,scene,false);
 const seg=[];for(const zp of[600,760,920]){for(const sx of[-9,9])bx(2.6,70,2.6,py,X+sx,35,zp,scene,false);bx(21,2.4,2.6,py,X,66,zp,scene,false);
  for(let dz=-110;dz<=110;dz+=11){if(Math.abs(dz)<6)continue;for(const sx of[-9,9])seg.push(X+sx,64,zp,X+sx,12.5,zp+dz)}}
 const lg=new T.BufferGeometry();lg.setAttribute('position',new T.Float32BufferAttribute(seg,3));scene.add(new T.LineSegments(lg,new T.LineBasicMaterial({color:0xe6e6e6})))})();
// trees
const TU={value:0};
(function(){const n=treePos.length;const tr=new T.InstancedMesh(new T.CylinderGeometry(.18,.26,3,6),mats0(0x5a3f2a,1),n);
 const fm=new T.MeshStandardMaterial({color:0xffffff,roughness:.9});fm.onBeforeCompile=s=>{s.uniforms.uTime=TU;s.vertexShader='uniform float uTime;\n'+s.vertexShader.replace('#include <begin_vertex>','#include <begin_vertex>\n float ph=instanceMatrix[3].x*.31+instanceMatrix[3].z*.23;float hh=max(position.y+2.2,0.);transformed.x+=sin(uTime*1.5+ph)*.065*hh+sin(uTime*4.1+position.y*2.+ph)*.03;transformed.z+=cos(uTime*1.2+ph*1.3)*.055*hh+cos(uTime*3.7+position.x*2.)*.03;')};
const fo=new T.InstancedMesh(new T.SphereGeometry(2.2,8,6),fm,n);
 const d=new T.Object3D(),col=new T.Color();const greens=[0x4f8a3c,0x5f9a45,0x3f7a35,0x6aa04a,0x8a6fc0];
 for(let i=0;i<n;i++){const p=treePos[i],s=rnd(.8,1.3);d.position.set(p[0],H(p[0],p[1])+1.5,p[1]);d.scale.set(1,1,1);d.rotation.set(0,0,0);d.updateMatrix();tr.setMatrixAt(i,d.matrix);
  d.position.set(p[0],H(p[0],p[1])+3.8+s,p[1]);d.scale.set(s,s*rnd(.9,1.2),s);d.updateMatrix();fo.setMatrixAt(i,d.matrix);col.setHex(Math.random()<.08?greens[4]:pick(greens.slice(0,4)));fo.setColorAt(i,col)}
 tr.castShadow=fo.castShadow=true;scene.add(tr);scene.add(fo)})();
const lampMat=new T.MeshBasicMaterial({color:0x777770});let lampGlow=null;
(function(){const pts=[];for(let k=0;k<=N;k++)for(let m=0;m<=N;m++)for(const a of[-1,1])for(const b of[-1,1])pts.push([R[k]+a*9.6,R[m]+b*9.6]);
 const n=pts.length;const poles=new T.InstancedMesh(new T.CylinderGeometry(.09,.12,6,6),mats0(0x2b2d31,.6,.5),n);const heads=new T.InstancedMesh(new T.SphereGeometry(.42,8,6),lampMat,n);const d=new T.Object3D();
 pts.forEach((p,i)=>{const hh=H(p[0],p[1]);d.position.set(p[0],hh+3,p[1]);d.updateMatrix();poles.setMatrixAt(i,d.matrix);d.position.set(p[0],hh+6.2,p[1]);d.updateMatrix();heads.setMatrixAt(i,d.matrix)});poles.castShadow=true;scene.add(poles);scene.add(heads);
 const gcv=document.createElement('canvas');gcv.width=gcv.height=64;const gx=gcv.getContext('2d');const gr=gx.createRadialGradient(32,32,0,32,32,32);gr.addColorStop(0,'rgba(255,225,160,1)');gr.addColorStop(.25,'rgba(255,190,100,.5)');gr.addColorStop(1,'rgba(255,170,80,0)');gx.fillStyle=gr;gx.fillRect(0,0,64,64);
 const gg=new T.BufferGeometry();const gp=[];for(const p of pts)gp.push(p[0],H(p[0],p[1])+6.4,p[1]);gg.setAttribute('position',new T.Float32BufferAttribute(gp,3));
 lampGlow=new T.Points(gg,new T.PointsMaterial({size:8,map:new T.CanvasTexture(gcv),transparent:true,blending:T.AdditiveBlending,depthWrite:false,opacity:0,fog:false}));scene.add(lampGlow)})();
// bridge 25 de Abril
(function(){const red=mats0(0xc0392b,.5,.3);const deckT=(function(){const c=document.createElement('canvas');c.width=64;c.height=256;const x=c.getContext('2d');x.fillStyle='#34363b';x.fillRect(0,0,64,256);x.fillStyle='#e8d36a';x.fillRect(30,0,4,120);x.fillStyle='#ddd';x.fillRect(4,0,2,256);x.fillRect(58,0,2,256);const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(1,40);t.encoding=T.sRGBEncoding;return t})();
 const deck=new T.Mesh(new T.BoxGeometry(16,1.2,330),new T.MeshStandardMaterial({map:deckT,roughness:.9}));deck.position.set(BRIDGE_X,-.6,341+165);deck.receiveShadow=true;scene.add(deck);
 bx(.6,1.2,330,red,BRIDGE_X-8,.6,341+165,scene);bx(.6,1.2,330,red,BRIDGE_X+8,.6,341+165,scene);
 const lineM=new T.LineBasicMaterial({color:0xc0392b});
 for(const tz of[470,640]){for(const s of[-1,1]){bx(3,105,3,red,BRIDGE_X+s*11,52,tz,scene)}for(const y of[40,70,100])bx(25,3,3,red,BRIDGE_X,y,tz,scene)}
 const pts=[];for(const s of[-1,1]){const x=BRIDGE_X+s*11;
  for(let z=470;z<=640;z+=170/24){const t=(z-470)/170,y=104-60*Math.sin(t*PI)*0.9;pts.push(x,y,z)}}
 const seg=[];function line(a,b){seg.push(a[0],a[1],a[2],b[0],b[1],b[2])}
 for(const s of[-1,1]){const x=BRIDGE_X+s*11;let prev=null;for(let z=470;z<=640;z+=170/24){const t=(z-470)/170,y=104-60*Math.sin(t*PI)*0.9;const p=[x,y,z];if(prev)line(prev,p);prev=p;if(Math.abs(z-470)>3&&Math.abs(z-640)>3)line(p,[x,.6,z])}
  let pv=[x,104,470];for(let z=470;z>=341;z-=5.4){const t=(470-z)/129,y=104-102*t;const p=[x,y,z];line(pv,p);pv=p;if(z<465&&z>345)line(p,[x,.6,z])}
  pv=[x,104,640];for(let z=640;z<=760;z+=5.4){const t=(z-640)/120,y=104-102*t;const p=[x,y,z];line(pv,p);pv=p;if(z<755)line(p,[x,.6,z])}}
 const lg=new T.BufferGeometry();lg.setAttribute('position',new T.Float32BufferAttribute(seg,3));scene.add(new T.LineSegments(lg,lineM));
 const deck2=new T.Mesh(new T.BoxGeometry(16,1.2,110),new T.MeshStandardMaterial({map:deckT,roughness:.9}));deck2.position.set(BRIDGE_X,-.6,341+330+55);scene.add(deck2);
 sign('LIMITE DE LISBOA — Ponte 25 de Abril','#b3261e','#fff',12,2,BRIDGE_X,4,662,PI);
 bx(16,3,.5,mats0(0xb3261e),BRIDGE_X,1.5,662,scene)})();

// ================= PEOPLE =================
const OUTFITS=[
 {n:'Casual',shirt:0x2e6fb8,pants:0x2b2f3a,hair:0x3a2a1c,hat:null,price:0,shoe:0xf0f0f0},
 {n:'Benfica',club:'slb',shirt:0xd0102a,pants:0xf2f2f2,hair:0x3a2a1c,hat:null,price:0,short:true,shoe:0xd0102a},
 {n:'Sporting',club:'scp',shirt:0x0a7a3a,pants:0x111111,hair:0x2a1d12,hat:null,price:0,short:true,shoe:0x0a7a3a},
 {n:'Fato preto',shirt:0x15151a,pants:0x15151a,hair:0x222222,hat:0x15151a,price:1200,tie:0xb01020,shoe:0x050505},
 {n:'Turista',shirt:0xf2c94c,pants:0xd8c9a3,hair:0x5a4326,hat:0xe6d3a1,price:250,short:true,shoe:0x7a5a30},
 {n:'Ladrão',shirt:0x0e0e10,pants:0x0e0e10,hair:0x0e0e10,hat:null,mask:true,price:400,shoe:0x050505},
 {n:'Camisa havaiana',shirt:0xf08a24,pants:0xe8dcb8,hair:0x4a3220,hat:null,price:180,short:true,shoe:0xd9c9a0},
 {n:'Casaco de couro',shirt:0x2a1a12,pants:0x1d2a44,hair:0x1c1510,hat:null,price:600,shoe:0x111111},
 {n:'Hoodie cinza',shirt:0x6b6f75,pants:0x22242a,hair:0x3a2a1c,hat:0x6b6f75,price:220,shoe:0xeeeeee},
 {n:'Smoking branco',shirt:0xf4f4f4,pants:0x101014,hair:0x2a1d12,hat:null,price:2500,tie:0x101014,shoe:0x050505},
 {n:'Seleção',shirt:0xc8102e,pants:0x0a6b34,hair:0x3a2a1c,hat:null,price:320,short:true,shoe:0xf0f0f0},
 {n:'Fato de gala',shirt:0x1c2f5c,pants:0x1c2f5c,hair:0x2a1d12,hat:null,price:1800,tie:0xd0102a,shoe:0x050505},
 {n:'Chapéu dourado',shirt:0xffffff,pants:0x222226,hair:0x2a1d12,hat:0xd9b100,price:900,shoe:0xd9b100}];
const gSph=new T.SphereGeometry(1,14,10),gCyl=new T.CylinderGeometry(1,1,1,12);
const gLeg=new T.CylinderGeometry(.095,.062,.86,10),gArm=new T.CylinderGeometry(.062,.047,.6,8),gTorso=new T.CylinderGeometry(.2,.16,.66,14),gNeck=new T.CylinderGeometry(.055,.065,.12,8),gHair=new T.SphereGeometry(.15,14,8,0,PI*2,0,PI*.56);
function mm(geo,m,x,y,z,parent,sx,sy,sz,sh){const o=new T.Mesh(geo,m);o.position.set(x,y,z);if(sx!==undefined)o.scale.set(sx,sy,sz);o.castShadow=!!sh;if(parent)parent.add(o);return o}
const EMB={};
function emblemTex(k){if(EMB[k])return EMB[k];const c=document.createElement('canvas');c.width=c.height=128;const g=c.getContext('2d');
 g.beginPath();g.arc(64,64,58,0,7);g.closePath();
 if(k==='slb'){g.fillStyle='#fff';g.fill();g.lineWidth=9;g.strokeStyle='#c4161c';g.stroke();
  g.save();g.beginPath();g.arc(64,64,50,0,7);g.clip();g.fillStyle='#bfe3f5';g.fillRect(0,0,128,128);
  // raios do farol
  g.fillStyle='rgba(255,222,120,.55)';g.beginPath();g.moveTo(64,36);g.lineTo(0,10);g.lineTo(0,50);g.closePath();g.fill();g.beginPath();g.moveTo(64,36);g.lineTo(128,10);g.lineTo(128,50);g.closePath();g.fill();
  // ondas
  g.fillStyle='#1f5f9a';g.fillRect(0,92,128,40);g.strokeStyle='#fff';g.lineWidth=3;for(let r=0;r<2;r++){g.beginPath();for(let x=-4;x<=132;x+=4)g.lineTo(x,98+r*9+Math.sin(x*.18+r)*3);g.stroke()}
  // torre
  g.fillStyle='#fff';g.beginPath();g.moveTo(52,92);g.lineTo(76,92);g.lineTo(71,48);g.lineTo(57,48);g.closePath();g.fill();
  g.fillStyle='#c4161c';for(const y of[56,72,86]){const w=(92-y)*.2;g.beginPath();g.moveTo(64-6-(92-y)*.1,y);g.lineTo(64+6+(92-y)*.1,y);g.lineTo(64+6+(92-y-9)*.1,y-9>0?y-9:0);g.lineTo(64-6-(92-y-9)*.1,y-9);g.closePath();g.fill()}
  g.fillStyle='#3a3f48';g.fillRect(55,42,18,7);g.fillStyle='#ffd24a';g.fillRect(58,34,12,9);g.fillStyle='#c4161c';g.beginPath();g.moveTo(54,34);g.lineTo(64,24);g.lineTo(74,34);g.closePath();g.fill();
  g.restore();g.fillStyle='#c4161c';g.font='bold 15px sans-serif';g.textAlign='center';g.fillText('CFL',64,116)}
 else{g.fillStyle='#fff';g.fill();g.lineWidth=9;g.strokeStyle='#0b7a3a';g.stroke();
  g.save();g.beginPath();g.arc(64,64,50,0,7);g.clip();g.fillStyle='#0b7a3a';g.fillRect(0,0,128,128);
  // juba de leão
  g.fillStyle='#f2c230';for(let a=0;a<16;a++){const an=a/16*Math.PI*2;g.beginPath();g.moveTo(64+Math.cos(an-.2)*30,60+Math.sin(an-.2)*30);g.lineTo(64+Math.cos(an)*46,60+Math.sin(an)*46);g.lineTo(64+Math.cos(an+.2)*30,60+Math.sin(an+.2)*30);g.closePath();g.fill()}
  g.fillStyle='#e0a820';g.beginPath();g.arc(64,60,30,0,7);g.fill();g.fillStyle='#f7dc8a';g.beginPath();g.ellipse(64,64,20,23,0,0,7);g.fill();
  g.fillStyle='#e0a820';g.beginPath();g.moveTo(48,44);g.lineTo(54,30);g.lineTo(60,44);g.closePath();g.fill();g.beginPath();g.moveTo(80,44);g.lineTo(74,30);g.lineTo(68,44);g.closePath();g.fill();
  g.fillStyle='#222';g.beginPath();g.arc(56,58,3,0,7);g.fill();g.beginPath();g.arc(72,58,3,0,7);g.fill();g.fillStyle='#7a3a22';g.beginPath();g.moveTo(58,68);g.lineTo(70,68);g.lineTo(64,76);g.closePath();g.fill();
  g.strokeStyle='#7a3a22';g.lineWidth=2;g.beginPath();g.moveTo(64,76);g.lineTo(64,82);g.moveTo(56,84);g.quadraticCurveTo(64,90,72,84);g.stroke();
  g.restore();g.fillStyle='#0b7a3a';g.font='bold 15px sans-serif';g.textAlign='center';g.fillText('CDA',64,119)}
 const t=new T.CanvasTexture(c);t.anisotropy=4;return EMB[k]=t}
const gThigh=new T.CylinderGeometry(.097,.07,.44,10),gShin=new T.CylinderGeometry(.068,.05,.41,10),gUp=new T.CylinderGeometry(.062,.052,.31,9),gFore=new T.CylinderGeometry(.05,.04,.3,9),
 gTor2=new T.LatheGeometry([[.001,-.33],[.14,-.33],[.165,-.25],[.162,-.1],[.175,.02],[.2,.15],[.21,.25],[.19,.31],[.1,.35],[.001,.36]].map(p=>new T.Vector2(p[0],p[1])),16);
let _skT=null,_fbT=null;
function skinTex(){if(_skT)return _skT;const c=document.createElement('canvas');c.width=c.height=128;const x=c.getContext('2d');x.fillStyle='#f6f2f0';x.fillRect(0,0,128,128);for(let i=0;i<1100;i++){x.fillStyle='rgba(110,70,60,'+(.03+Math.random()*.06)+')';x.fillRect(Math.random()*128,Math.random()*128,1,1)}for(let i=0;i<46;i++){x.fillStyle='rgba(150,95,70,.12)';x.beginPath();x.arc(Math.random()*128,Math.random()*128,.9,0,7);x.fill()}const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.encoding=T.sRGBEncoding;t.anisotropy=4;return _skT=t}
function fabTex(){if(_fbT)return _fbT;const c=document.createElement('canvas');c.width=c.height=64;const x=c.getContext('2d');x.fillStyle='#8a8a8a';x.fillRect(0,0,64,64);for(let i=0;i<64;i+=2){x.fillStyle='#b4b4b4';x.fillRect(i,0,1,64);x.fillStyle='#6a6a6a';x.fillRect(0,i,64,1)}for(let i=0;i<14;i++){x.strokeStyle='rgba(255,255,255,.22)';x.lineWidth=2;x.beginPath();const y=Math.random()*64;x.moveTo(0,y);x.quadraticCurveTo(32,y+rnd(-8,8),64,y+rnd(-5,5));x.stroke()}const t=new T.CanvasTexture(c);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(3,3);return _fbT=t}
function mkSkin(c){const m=new T.MeshStandardMaterial({color:c,roughness:.52,metalness:0,map:skinTex(),emissive:0x2a0c06,emissiveIntensity:.22});return m}
function makePerson(o,lod){const g=new T.Group(),hi=!lod;g.rotation.order='YXZ';
 const armM=mats0(o.short?(o.skin||0xe0ac84):o.shirt,.85),tieM=mats0(o.tie||0x101014,.6),beltM=mats0(0x111111,.5),skin=hi?mkSkin(o.skin||0xe0ac84):mats0(o.skin||0xe0ac84,.65),shirt=mats0(o.shirt,.85),pants=mats0(o.pants,.85),shoe=mats0(0x111111,.5),hair=mats0(o.hair||0x2b1d12,.9),hat=mats0(o.hat||0x222222,.8),eye=new T.MeshBasicMaterial({color:0x111111}),eyeW=new T.MeshBasicMaterial({color:0xf4f4f4}),lipM=mats0(0x8a3a3a,.6),soleM=mats0(0x1a1a1a,.8);
 if(hi){const fb=fabTex();shirt.bumpMap=pants.bumpMap=armM.bumpMap=fb;shirt.bumpScale=pants.bumpScale=armM.bumpScale=1.1;hair.roughness=.5}
 function leg(x){const p=new T.Group();p.position.set(x,.88,0);mm(gThigh,pants,0,-.22,0,p,1,1,1,true);
  const k=new T.Group();k.position.set(0,-.44,0);p.add(k);mm(gSph,pants,0,0,0,k,.07,.07,.07);mm(gShin,pants,0,-.205,0,k,1,1,1,true);
  mm(gSph,shoe,0,-.41,.05,k,.08,.055,.15);if(hi){mm(gSph,soleM,0,-.44,.05,k,.083,.018,.156);mm(gSph,shoe,0,-.425,-.035,k,.07,.05,.07);mm(boxG,mats0(0xeeeeee,.6),0,-.368,.085,k,.045,.006,.07);for(const zz of[.04,.08,.12])mm(boxG,mats0(0xdddddd,.6),0,-.362,zz,k,.052,.004,.006)}g.add(p);p.userData.k=k;return p}
 function arm(x){const p=new T.Group();p.position.set(x,1.47,0);mm(gUp,armM,0,-.15,0,p,1,1,1,false);mm(gUp,shirt,0,-.07,0,p,1.22,.55,1.22,false);
  const e=new T.Group();e.position.set(0,-.31,0);p.add(e);mm(gSph,armM,0,0,0,e,.05,.05,.05);mm(gFore,armM,0,-.15,0,e,1,1,1,false);
  mm(gSph,skin,0,-.33,.01,e,.04,.06,.03);if(hi&&x>0)mm(gCyl,mats0(0x20242a,.4,.6),0,-.27,0,e,.048,.028,.048);if(hi){mm(boxG,skin,0,-.355,.012,e,.034,.05,.016);for(let f=0;f<4;f++){const fx=(f-1.5)*.0155;mm(boxG,skin,fx,-.405,.026,e,.0072,.032,.0085).rotation.x=-.45;mm(boxG,skin,fx,-.43,.043,e,.0066,.02,.0075).rotation.x=-1.0}}if(hi)mm(gSph,skin,x>0?-.037:.037,-.3,.025,e,.014,.03,.014);
  g.add(p);p.userData.e=e;return p}
 const lp=leg(.1),rp=leg(-.1),la=arm(.31),ra=arm(-.31);
 const torso=mm(gTor2,shirt,0,1.2,0,g,1.25,1,.75,true);
 if(hi){mm(gSph,shirt,0,1.52,-.02,g,.17,.05,.1);mm(gSph,shirt,.07,1.38,.1,g,.085,.07,.06);mm(gSph,shirt,-.07,1.38,.1,g,.085,.07,.06);mm(gSph,shirt,.25,1.46,0,g,.08,.075,.075);mm(gSph,shirt,-.25,1.46,0,g,.08,.075,.075);mm(gCyl,shirt,0,1.545,0,g,.075,.02,.075)}else mm(gSph,shirt,0,1.46,0,g,.27,.1,.14);
 mm(gSph,pants,0,.92,0,g,.2,.13,.14);
 mm(gNeck,skin,0,1.57,0,g);const tie=mm(gSph,tieM,0,1.36,.152,g,.035,.15,.02);tie.visible=!!o.tie;mm(gCyl,beltM,0,.93,0,g,.205,.035,.125);
 const embM=new T.MeshLambertMaterial({transparent:true,polygonOffset:true,polygonOffsetFactor:-2,polygonOffsetUnits:-2});
 const embF=new T.Mesh(new T.PlaneGeometry(.15,.15),embM);embF.position.set(.06,1.36,.157);g.add(embF);
 const embB=new T.Mesh(new T.PlaneGeometry(.26,.26),embM);embB.position.set(0,1.3,-.152);embB.rotation.y=PI;g.add(embB);
 embF.visible=embB.visible=false;
 const head=mm(gSph,skin,0,1.7,0,g,.125,.15,.135,true);const blinkM=[];let lipL=null;
 if(hi){mm(gSph,skin,0,1.645,.018,g,.098,.088,.105);mm(gSph,skin,0,1.612,.07,g,.045,.03,.04);for(const sx of[-1,1]){mm(gSph,skin,sx*.128,1.7,0,g,.02,.036,.022);mm(gSph,skin,sx*.085,1.683,.1,g,.045,.04,.03);mm(gSph,skin,sx*.017,1.668,.142,g,.011,.01,.012)}mm(gSph,skin,0,1.7,.139,g,.017,.03,.02);mm(gSph,skin,0,1.675,.15,g,.024,.02,.02);mm(gSph,lipM,0,1.64,.127,g,.027,.006,.012);lipL=mm(gSph,lipM,0,1.627,.124,g,.025,.009,.012);
  const mtl=mats0(0xc8b070,.3,.8);mm(boxG,mtl,0,.93,.128,g,.04,.032,.01);mm(boxG,shirt,-.045,1.575,.075,g,.05,.022,.04);mm(boxG,shirt,.045,1.575,.075,g,.05,.022,.04);
  const irM=mats0(pick([0x4a3020,0x3b6a8a,0x5a7a3a,0x2a1a10]),.3),wh=new T.MeshBasicMaterial({color:0xffffff});for(const sx of[-1,1]){mm(gSph,skin,sx*.05,1.74,.115,g,.036,.013,.02);mm(gSph,skin,sx*.05,1.73,.121,g,.026,.01,.013);const m1=mm(gSph,eyeW,sx*.05,1.722,.118,g,.022,.015,.012),m3=mm(gSph,irM,sx*.05,1.722,.1275,g,.0125,.0125,.006),m2=mm(gSph,eye,sx*.05,1.722,.1305,g,.006,.006,.004),m4=mm(gSph,wh,sx*.05+.004,1.726,.133,g,.0025,.0025,.002);for(const m of[m1,m2,m3,m4]){m.userData.sy=m.scale.y;blinkM.push(m)}const br=mm(boxG,hair,sx*.05,1.754,.126,g,.046,.009,.01);br.rotation.z=sx*.13}}
 else{mm(gSph,eye,.05,1.72,.122,g,.02,.02,.02);mm(gSph,eye,-.05,1.72,.122,g,.02,.02,.02)}
 if(o.glasses)mm(boxG,mats0(0x0a0a0a,.2,.3),0,1.722,.14,g,.2,.034,.012);if(o.long)mm(boxG,mats0(o.hair||0x2b1d12,.9),0,1.56,-.095,g,.21,.32,.06);if(!hi)mm(gSph,skin,0,1.69,.136,g,.02,.03,.025);
 const hr=new T.Group();g.add(hr);const hCap=mm(gHair,hair,0,1.715,-.01,hr,1,1.1,1.05),hBack=mm(gSph,hair,0,1.69,-.06,hr,.14,.13,.12),hSb=[];if(hi){hSb.push(mm(boxG,hair,.12,1.69,.03,hr,.015,.06,.04),mm(boxG,hair,-.12,1.69,.03,hr,.015,.06,.04));for(let k=0;k<9;k++){const a=k/9*PI*2;hSb.push(mm(gSph,hair,Math.sin(a)*.1,1.775+Math.cos(k*2.3)*.01,Math.cos(a)*.1-.015,hr,.05,.04,.05))}for(let k=-1;k<=1;k++){const fr=mm(boxG,hair,k*.06,1.775,.108,hr,.05,.014,.03);fr.rotation.x=.5;fr.rotation.z=k*.2;hSb.push(fr)}}
 const hMoh=mm(boxG,hair,0,1.84,-.02,hr,.03,.08,.2);hMoh.visible=false;let hStyle='normal',hCol=null,curF=null;
 const ht=mm(gCyl,hat,0,1.83,0,g,.155,.06,.155);const vs=mm(boxG,hat,0,1.8,.14,g,.2,.025,.14);
 ht.visible=vs.visible=!!o.hat;
 const lk=lp.userData.k,rk=rp.userData.k,le=la.userData.e,re=ra.userData.e;
 torso.onBeforeRender=function(){const nw=performance.now(),bl=(nw%4300)<120?.1:1;for(const m of blinkM)m.scale.y=m.userData.sy*bl;torso.scale.y=1+Math.sin(nw/650)*.012;if(lipL){const tk=(g.userData.talkUntil||0)>nw,sn=Math.abs(Math.sin(nw/85));lipL.position.y=1.627-(tk?sn*.011:0);lipL.scale.y=.009+(tk?sn*.006:0)}const sit=g.userData.sit;lk.rotation.x=sit?1.5:Math.max(0,lp.rotation.x)*1.3+.05;rk.rotation.x=sit?1.5:Math.max(0,rp.rotation.x)*1.3+.05;const a=Math.abs(la.rotation.x),b=Math.abs(ra.rotation.x);le.rotation.x=-.2-.2*a;re.rotation.x=b>.8?-.03:-.2-.2*b};
 g.userData={skin,shirt,pants,hair,hat,armM,lp,rp,la,ra,head,hr,ht,vs,tw:torso};
 g.userData.setOutfit=function(f){armM.color.setHex(f.short?0xe0ac84:f.shirt);tieM.color.setHex(f.tie||0x101014);tie.visible=!!f.tie;shoe.color.setHex(f.shoe||0x111111);if(f.club){embM.map=emblemTex(f.club);embM.needsUpdate=true;embF.visible=embB.visible=true}else embF.visible=embB.visible=false;shirt.color.setHex(f.shirt);pants.color.setHex(f.pants);curF=f;hair.color.setHex(hCol!==null?hCol:f.hair);if(f.hat!==null){hat.color.setHex(f.hat);ht.visible=vs.visible=true}else ht.visible=vs.visible=false;
  skin.color.setHex(f.mask?0x0e0e10:0xe0ac84);if(f.mask)armM.color.setHex(0x0e0e10);eye.color.setHex(f.mask?0xffffff:0x111111);hr.visible=!f.mask&&hStyle!=='careca'};
 g.userData.setHair=function(st,col){if(st)hStyle=st;if(col!==undefined&&col!==null)hCol=col;
  hCap.scale.set(1,1.1,1.05);hCap.position.y=1.715;hBack.visible=true;hBack.scale.set(.14,.13,.12);hBack.position.set(0,1.69,-.06);hMoh.visible=false;hSb.forEach(m=>m.visible=true);
  if(hStyle==='rapado'){hCap.scale.set(.92,.9,.92);hCap.position.y=1.71;hBack.visible=false;hSb.forEach(m=>m.visible=false)}
  else if(hStyle==='comprido'){hBack.scale.set(.15,.24,.14);hBack.position.set(0,1.58,-.07)}
  else if(hStyle==='crista'){hCap.scale.set(.92,.9,.92);hCap.position.y=1.71;hBack.visible=false;hSb.forEach(m=>m.visible=false);hMoh.visible=true}
  if(hCol!==null)hair.color.setHex(hCol);hr.visible=!(curF&&curF.mask)&&hStyle!=='careca'};
 return g}
function ragStart(e,ix,iz,pw){const u=e.g.userData;u.sit=false;let dx=ix,dz=iz;const l=Math.hypot(dx,dz)||1;dx/=l;dz/=l;pw=pw||4;
 e.rag={vx:dx*pw*rnd(.7,1.2),vz:dz*pw*rnd(.7,1.2),vy:rnd(2,4)+pw*.35,y:0,wx:rnd(-6,-3)*(Math.random()<.2?-1:1),wz:rnd(-3,3),t:0,rest:false,ph:rnd(0,6)}}
function ragStep(e,dt){const r=e.rag,g=e.g,u=g.userData;r.t+=dt;
 if(!r.rest){r.vy-=22*dt;r.y+=r.vy*dt;e.x+=r.vx*dt;e.z+=r.vz*dt;try{pushOut(e,.3)}catch(er){}
  if(r.y<=0){r.y=0;if(r.vy<-2.5){r.vy=-r.vy*.28;r.vx*=.6;r.vz*=.6;r.wx*=.5}else{r.vy=0;const f=Math.pow(.03,dt);r.vx*=f;r.vz*=f;if(Math.hypot(r.vx,r.vz)<.15)r.rest=true}}}
 const air=r.y>.05;
 if(air){g.rotation.x+=r.wx*dt;g.rotation.z+=r.wz*dt*.4}else{const rx=wrap(g.rotation.x),tg=rx<0?-PI/2:PI/2;g.rotation.x+=(tg-rx)*Math.min(1,dt*7);g.rotation.z+=(0-wrap(g.rotation.z))*Math.min(1,dt*5)}
 const fl=air?Math.sin(r.t*13+r.ph)*1.1:0,k=Math.min(1,dt*(air?14:6));
 u.la.rotation.x+=((air?fl-1.3:-.35)-u.la.rotation.x)*k;u.ra.rotation.x+=((air?-fl-1.3:.25)-u.ra.rotation.x)*k;u.lp.rotation.x+=((air?-fl*.9:.25)-u.lp.rotation.x)*k;u.rp.rotation.x+=((air?fl*.9:-.3)-u.rp.rotation.x)*k;
 u.la.rotation.z+=((air?.8:.95)-u.la.rotation.z)*k;u.ra.rotation.z+=((air?-.8:-.95)-u.ra.rotation.z)*k;u.lp.rotation.z+=(.22-u.lp.rotation.z)*k;u.rp.rotation.z+=(-.22-u.rp.rotation.z)*k;
 g.position.set(e.x,H(e.x,e.z)+r.y+(air?0:.14),e.z)}
function ragReset(g){g.rotation.set(0,g.rotation.y,0);const u=g.userData;for(const l of[u.la,u.ra,u.lp,u.rp])l.rotation.set(0,0,0)}
function setFall(g,t){g.rotation.x=-clamp(t,0,1)*PI/2;g.position.y=clamp(t,0,1)*.15}
// player
const EV={kills:0,banks:0,evaded:0,slept:0,bought:0,hair:0,cars:0,ia:0,sit:0,maxStars:0,enter:{}};
const P={x:-33,y:0,z:74,vy:0,ang:0,hp:100,armor:0,money:2500,veh:null,wi:0,outfit:0,walkT:0,fireCd:0,faceT:0,g:null,arrest:0};
P.g=makePerson(OUTFITS[0]);scene.add(P.g);P.g.userData.setOutfit(OUTFITS[0]);
const gun=bx(.08,.4,.1,mats0(0x15151a,.4,.6),0,-.75,0,P.g.userData.ra);
// weapons
const WEAP=[{n:'Pistola',dmg:34,cd:.26,pel:1,spr:.008,range:110,auto:false,len:.25,heavy:false},{n:'Caçadeira',dmg:16,cd:.8,pel:8,spr:.07,range:45,auto:false,len:.5,heavy:true},{n:'Metralhadora',dmg:17,cd:.085,pel:1,spr:.03,range:120,auto:true,len:.42,heavy:false},{n:'Lança-rockets',dmg:0,cd:1.8,pel:1,spr:.002,range:150,auto:false,len:.6,heavy:true,rocket:true}];
function setWeapon(i){if(i>=0)P.lastW=i;P.wi=i;gun.visible=i>=0;if(i>=0){gun.scale.y=WEAP[i].len/.4*.4;gun.position.y=-.55-WEAP[i].len*.5}$('wname').textContent=i>=0?WEAP[i].n:'Desarmado'}

// ================= VEHICLES =================
const vehicles=[];
const wheelG=new T.CylinderGeometry(.36,.36,.26,14);wheelG.rotateZ(PI/2);
const CARCOLS=[0xb3261e,0x1d4e89,0xe9e9e9,0x222629,0x6b7a8f,0xd8a31a,0x2f7d4f,0x8a8d91,0xf1f1f1];
function dmesh(w,h,d,sx,sy,sz,m,x,y,z,parent,list){const geo=new T.BoxGeometry(w,h,d,sx,sy,sz);const o=new T.Mesh(geo,m);o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;o.userData.orig=geo.attributes.position.array.slice();parent.add(o);list.push(o);return o}
const SCR=new T.Color(0x2a2a2a);
function dent(v,dx,dz,imp){const dm=v.g.userData.dm;if(!dm)return;if(time-(v.dentT||-9)<.12)return;v.dentT=time;
 const depth=clamp((imp-4)*.03,.05,.4),sn=Math.sin(v.h),cs=Math.cos(v.h);let lx=dx*cs-dz*sn,lz=dx*sn+dz*cs;const L=Math.hypot(lx,lz)||1;lx/=L;lz/=L;
 const t=Math.min(1/Math.max(Math.abs(lx),.001),2.15/Math.max(Math.abs(lz),.001)),ix=lx*t*.97,iz=lz*t*.97,iy=.75,sig=.55+depth*1.6,inv=1/(2*sig*sig);
 for(const m of dm){const arr=m.geometry.attributes.position.array,orig=m.userData.orig,px=m.position.x,py=m.position.y,pz=m.position.z;
  for(let i=0;i<arr.length;i+=3){const x=arr[i]+px,y=arr[i+1]+py,z=arr[i+2]+pz;const w=Math.exp(-((x-ix)*(x-ix)+(y-iy)*(y-iy)*.6+(z-iz)*(z-iz))*inv);if(w<.02)continue;
   const ox=orig[i],oy=orig[i+1],oz=orig[i+2],h1=Math.sin(ox*127.1+oy*311.7+oz*74.7)*43758.5453,j=h1-Math.floor(h1)-.5,h2=Math.sin(ox*269.5+oy*183.3+oz*246.1)*43758.5453,j2=h2-Math.floor(h2)-.5,k=depth*w;
   let nx=arr[i]-lx*k*(.8+j*.8)+j2*k*.35,ny=arr[i+1]-k*.2*(.8+j)+j*k*.3,nz=arr[i+2]-lz*k*(.8+j*.8)+j*k*.35;
   const ddx=nx-ox,ddy=ny-oy,ddz=nz-oz,dl=Math.hypot(ddx,ddy,ddz);if(dl>.7){const f=.7/dl;nx=ox+ddx*f;ny=oy+ddy*f;nz=oz+ddz*f}
   arr[i]=nx;arr[i+1]=ny;arr[i+2]=nz}
  m.geometry.attributes.position.needsUpdate=true;m.geometry.computeVertexNormals()}
 const b=v.g.userData.body;if(b)b.color.lerp(SCR,.05*depth/.4+.01)}
function makeCar(color,cls){const g=new T.Group();
 if(cls==='tram'){const y=mats0(0xf2c230,.45,.2),d=mats0(0x14181f,.2,.7),c=mats0(0xf1e8d2,.7);
  bx(2.6,1.9,10,y,0,1.6,0,g);bx(2.62,.8,9.4,d,0,2.1,0,g);bx(2.4,.5,9.8,d,0,.5,0,g);bx(2.4,.2,9.6,c,0,2.65,0,g);bx(.1,.9,.1,d,0,3.1,0,g);bx(1.3,.06,.06,d,0,3.55,0,g);
  const hl=new T.MeshStandardMaterial({color:0xffffff,emissive:0xfff2c0,emissiveIntensity:2});bx(.3,.2,.05,hl,.8,1.2,5.02,g,false);bx(.3,.2,.05,hl,-.8,1.2,5.02,g,false);g.userData={};return g}
 const body=new T.MeshStandardMaterial({color,roughness:.3,metalness:.65}),glass=new T.MeshStandardMaterial({color:0x1b2a3a,roughness:.08,metalness:.9}),dark=mats0(0x0b0e14,.6,.2);
 const dm=[];dmesh(2,.62,4.3,6,2,12,body,0,.62,0,g,dm);dmesh(1.78,.5,2.3,5,2,6,glass,0,1.17,-.15,g,dm);dmesh(1.7,.08,2,5,1,6,body,0,1.45,-.15,g,dm);dmesh(2.02,.06,1,6,1,3,body,0,.97,1.45,g,dm);
 for(const sx of[-1,1])for(const sz of[-1,1]){const w=new T.Mesh(wheelG,dark);w.position.set(sx*1,.36,sz*1.35);w.castShadow=false;g.add(w)}
 const hl=new T.MeshStandardMaterial({color:0xffffff,emissive:0xfff0b8,emissiveIntensity:2.2}),tl=new T.MeshStandardMaterial({color:0x550000,emissive:0xff1010,emissiveIntensity:1.5});
 bx(.45,.16,.05,hl,.65,.7,2.16,g,false);bx(.45,.16,.05,hl,-.65,.7,2.16,g,false);bx(.45,.16,.05,tl,.65,.7,-2.16,g,false);bx(.45,.16,.05,tl,-.65,.7,-2.16,g,false);
 g.userData={dm,body};
 {const pm=new T.MeshStandardMaterial({color:0x8fb4d0,roughness:.05,metalness:.6,transparent:true,opacity:.5,side:T.DoubleSide});g.userData.pane=[1,-1].map(s=>{const m=new T.Mesh(new T.PlaneGeometry(1.25,.4),pm);m.position.set(s*.9,1.17,-.15);m.rotation.y=PI/2;g.add(m);return m})}
 if(cls==='cop'){bx(2.03,.22,2.1,mats0(0x0d1530,.4,.5),0,.64,0,g,false);
  g.userData.lr=bx(.6,.14,.3,new T.MeshStandardMaterial({color:0xff0000,emissive:0xff0000,emissiveIntensity:3}),-.45,1.56,-.1,g,false);
  g.userData.lb=bx(.6,.14,.3,new T.MeshStandardMaterial({color:0x0044ff,emissive:0x0044ff,emissiveIntensity:3}),.45,1.56,-.1,g,false)}
 return g}
function newVeh(ctl,cls,color,x,z,h){const g=makeCar(color,cls);g.rotation.order='YXZ';g.position.set(x,H(x,z),z);g.rotation.y=h;scene.add(g);
 const v={g,ctl,cls,x,z,h,v:0,hp:cls==='tram'?500:cls==='cop'?160:120,r:cls==='tram'?4.2:1.7,maxV:cls==='cop'?50:cls==='tram'?18:46,stop:0,vis:{x:0,z:0},bumpT:0,deployed:false,idleT:0,ai:null,color};
 vehicles.push(v);return v}
const DX=[1,0,-1,0],DZ=[0,1,0,-1];
function aiPlace(v,axis,sgn,rk,nm,s){v.ai={axis,sgn,rk,nm,s,c:R[rk]+(axis===0?sgn:-sgn)*3.4};syncAI(v)}
function syncAI(v){const a=v.ai;if(a.axis===0){v.x=a.s;v.z=a.c;v.h=a.sgn>0?PI/2:-PI/2}else{v.x=a.c;v.z=a.s;v.h=a.sgn>0?0:PI}}
function spawnAI(far){for(let tries=0;tries<30;tries++){const axis=Math.random()<.5?0:1,sgn=Math.random()<.5?1:-1,rk=Math.floor(rnd(0,N+1));let s=rnd(-320,320);
  const nm=(function(){if(sgn>0){for(let m=0;m<=N;m++)if(R[m]>s)return m;return N}else{for(let m=N;m>=0;m--)if(R[m]<s)return m;return 0}})();
  if(nm+sgn>N||nm+sgn<0){if(nm===0&&sgn<0||nm===N&&sgn>0)continue}
  const c=R[rk]+(axis===0?sgn:-sgn)*3.4;const x=axis===0?s:c,z=axis===0?c:s;
  if(Math.hypot(x-P.x,z-P.z)<(far?90:25))continue;
  const tram=Math.random()<.06;const v=newVeh('ai',tram?'tram':'car',tram?0xf2c230:pick(CARCOLS),x,z,0);v.ai=null;aiPlace(v,axis,sgn,rk,nm,s);v.vt=tram?8:rnd(10,15);return v}}
function driveAI(v,dt){const a=v.ai;if(v.stop>0){v.stop-=dt;v.v=Math.max(0,v.v-20*dt)}else{
  v.blkT=(v.blkT||0);
  let tgt=v.vt;const fx=Math.sin(v.h),fz=Math.cos(v.h);
  const chk=(x,z,rad)=>{const dx=x-v.x,dz=z-v.z,f=dx*fx+dz*fz;if(f<1||f>9+v.v*.5)return false;const l=Math.abs(dx*fz-dz*fx);return l<rad};
  for(const o of vehicles){if(o===v||o.dead)continue;if(v.blkT>3&&o.ctl!=='ai')continue;if(chk(o.x,o.z,2.4)){tgt=0;break}}
  if(tgt===0&&v.v<.5)v.blkT+=dt;else if(tgt>0)v.blkT=Math.max(0,v.blkT-dt*2);
  if(v.blkT>12&&!(P.veh===v)){const dx=v.x-P.x,dz=v.z-P.z;if(dx*dx+dz*dz>40*40){scene.remove(v.g);v.dead=true;return}v.blkT=6}
  if(tgt>0){if(!P.veh&&chk(P.x,P.z,1.8))tgt=0;else for(const n of npcs){if(!n.dead&&chk(n.x,n.z,1.6)){tgt=0;break}}}
  v.v+=clamp(tgt-v.v,-24*dt,6*dt)}
 a.s+=a.sgn*v.v*dt;
 const Rn=R[a.nm];
 if((a.s-Rn)*a.sgn>=0){ // at crossing
  const opts=[];if(a.nm+a.sgn>=0&&a.nm+a.sgn<=N)opts.push([0,3]);if(a.rk+1<=N)opts.push([1,1]);if(a.rk-1>=0)opts.push([-1,1]);
  let tot=0;for(const o of opts)tot+=o[1];let r=Math.random()*tot,ch=opts[0];for(const o of opts){r-=o[1];if(r<=0){ch=o;break}}
  const ox=v.x,oz=v.z;
  if(ch[0]===0){a.nm+=a.sgn}else{const nsgn=ch[0];const oldrk=a.rk,oldc=a.c;a.axis=1-a.axis;a.rk=a.nm;a.nm=oldrk+nsgn;a.sgn=nsgn;a.s=oldc;a.c=R[a.rk]+(a.axis===0?a.sgn:-a.sgn)*3.4;syncAI(v);v.vis.x=ox-v.x;v.vis.z=oz-v.z}}
 const oh=v.h;syncAI(v)}
// cops
const cops=[];let heat=0,stars=0,lastKnown={x:0,z:0},unseenT=0,copSeen=false,losT=0,spawnCd=0,heli=null,siren=0;
const THR=[0,20,50,100,180,300];
function driveCop(v,dt){const tx=lastKnown.x,tz=lastKnown.z;const dx=tx-v.x,dz=tz-v.z,d=Math.hypot(dx,dz);
 const want=Math.atan2(dx,dz);let diff=wrap(want-v.h);
 const fx=Math.sin(v.h),fz=Math.cos(v.h);
 const blk=(ang)=>{const px=v.x+Math.sin(ang)*9,pz=v.z+Math.cos(ang)*9;const o={x:px,z:pz};return pushOut(o,1.2)>0};
 if(blk(v.h)){const l=blk(v.h+.7),r=blk(v.h-.7);diff=l&&!r?-1:!l&&r?1:(v.stuckDir||(v.stuckDir=Math.random()<.5?1:-1));}else v.stuckDir=0;
 const sp=Math.abs(v.v);v.h+=clamp(diff,-1,1)*2.4*dt*clamp(sp/6,.3,1.2);
 const top=[0,26,32,38,44,50][Math.max(stars,1)];
 let tv=top;if(d<12&&copSeen)tv=Math.max(8,Math.min(top,P.veh?Math.abs(P.veh.v)+6:6));
 if(d<6&&!P.veh)tv=2;
 if(Math.abs(diff)>1.2)tv=Math.min(tv,12);
 v.v+=clamp(tv-v.v,-30*dt,(top>40?20:15)*dt);
 if(!P.veh&&d<34&&Math.abs(v.v)<14&&!v.deployed&&copCount()<3+stars*2){v.deployed=true;v.ctl='idle';for(let k=0;k<2;k++)spawnCop(v.x+rnd(-2,2),v.z+rnd(-2,2),stars>=4&&k===0)}
 if(stars>=3&&P.veh&&d<38&&copSeen){v.fireT=(v.fireT||0)-dt;if(v.fireT<=0){v.fireT=rnd(.5,.9);tracer(v.x,H(v.x,v.z)+1.5,v.z,P.veh.x+rnd(-1.5,1.5),H(P.veh.x,P.veh.z)+1,P.veh.z+rnd(-1.5,1.5));if(Math.random()<.45)hurtVeh(1.8+stars)}}}
const copCount=()=>cops.filter(c=>!c.dead).length;
function spawnCop(x,z,swat){const o=swat?{shirt:0x1a1d22,pants:0x15171a,hat:0x0f1114,hair:0x222}:{shirt:0x1b2a49,pants:0x14171f,hat:0x14171f,hair:0x222};
 const g=makePerson(o,true);g.position.set(x,H(x,z),z);scene.add(g);const c={g,x,z,hp:swat?140:70,swat,dead:false,t:0,shootT:rnd(.4,1),los:false,rm:0,walkT:0,ang:0};g.userData.ra.rotation.x=-1.4;
 bx(.08,.35,.1,mats0(0x15151a),0,-.7,0,g.userData.ra);cops.push(c);return c}
function spawnCopCar(){for(let tries=0;tries<20;tries++){const a=rnd(0,PI*2),d=rnd(95,150);let x=P.x+Math.sin(a)*d,z=P.z+Math.cos(a)*d;
  if(P.z>650){x=clamp(x,-300,290);z=clamp(z,835,1365);const nr=(A,v)=>A.reduce((b,c)=>Math.abs(c-v)<Math.abs(b-v)?c:b);if(Math.random()<.5)x=nr(SBX,x);else z=nr(SBZ,z)}else{x=clamp(x,-330,330);z=clamp(z,-330,330);
  if(Math.random()<.5)x=R[clamp(Math.round(x/S+4.5),0,N)];else z=R[clamp(Math.round(z/S+4.5),0,N)]}
  if(Math.hypot(x-P.x,z-P.z)<70)continue;const v=newVeh('cop','cop',0xf2f2f2,x,z,Math.atan2(P.x-x,P.z-z));v.v=10;return v}}
function spawnHeli(){const g=new T.Group();const m=mats0(0x151a22,.4,.5);bx(2.2,2,5.5,m,0,0,0,g);bx(.5,.5,5,m,0,.3,-4.6,g);bx(.2,1.6,1,m,0,1,-7,g);
 const rot=new T.Group();rot.position.y=1.5;bx(14,.08,.5,m,0,0,0,rot,false);bx(.5,.08,14,m,0,0,0,rot,false);g.add(rot);bx(.3,.3,.3,new T.MeshBasicMaterial({color:0xfff3b0}),0,-1.1,2.4,g,false);
 g.position.set(P.x+40,35,P.z+40);scene.add(g);heli={g,rot,x:P.x+40,z:P.z+40,y:35,a:0,fireT:1}}
function clearCops(){for(const c of cops)scene.remove(c.g);cops.length=0;for(let i=vehicles.length-1;i>=0;i--){const v=vehicles[i];if(v.cls==='cop'&&v!==P.veh){scene.remove(v.g);vehicles.splice(i,1)}}if(heli){scene.remove(heli.g);heli=null}heat=0;stars=0;unseenT=0}
function setHeat(h){heat=Math.max(0,h);let s=0;for(let i=1;i<THR.length;i++)if(heat>=THR[i])s=i;if(s!==stars){const up=s>stars;stars=s;if(up)toast('★'.repeat(s)+' PROCURADO');if(s===0)endChase();updStars()}}
function crime(a){const was=stars;setHeat(heat+a);if(stars>was||stars>0)unseenT=0;if(!lastKnown.set){lastKnown={x:P.x,z:P.z,set:1}}if(was===0&&stars>0)lastKnown={x:P.x,z:P.z,set:1}}
function endChase(){EV.evaded++;toast('Despistaste a polícia',2500);setTimeout(()=>playerSay('Despistei-os!'),600);for(const c of cops)c.rm=rnd(2,6);for(const v of vehicles)if(v.cls==='cop'&&v!==P.veh&&(v.ctl==='cop'||v.ctl==='idle')){v.ctl='idle';v.idleT=-6}if(heli){heli.leave=true}}
function updStars(){const el=$('stars');if(!el.children.length){for(let i=0;i<5;i++){const s=document.createElement('i');s.textContent='★';el.appendChild(s)}}for(let i=0;i<5;i++)el.children[i].className=i<stars?'on':''}
function copManager(dt){
 if(stars>0){const want=[0,1,2,3,4,6][stars];spawnCd-=dt;const active=vehicles.filter(v=>v.ctl==='cop').length;if(active<want&&spawnCd<=0){spawnCopCar();spawnCd=rnd(2,4)}
  if(stars>=5&&!heli)spawnHeli()}
 // visibility
 losT-=dt;if(losT<=0&&stars>0){losT=.3;const vis=45+stars*35;let seen=false;
  const chk=(x,z,r)=>{const d=Math.hypot(x-P.x,z-P.z);if(d<r&&(d<20||los(x,z,P.x,P.z)))seen=true};
  for(const v of vehicles)if(v.cls==='cop'&&v!==P.veh)chk(v.x,v.z,vis);
  for(const c of cops)if(!c.dead){chk(c.x,c.z,vis);c.los=los(c.x,c.z,P.x,P.z)}
  if(heli&&!heli.leave)chk(heli.x,heli.z,vis*1.6);copSeen=seen}
 if(stars>0){const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;if(copSeen){lastKnown={x:px,z:pz,set:1};unseenT=0}else{unseenT+=dt;const need=5+stars*4;if(unseenT>=need){unseenT=0;setHeat(THR[stars-1]);if(stars>0)toast('Menos 1 estrela — continua escondido')}}}
 $('stars').className=stars>0&&!copSeen&&unseenT>0?'blink':'';
 // foot cops
 const tx=copSeen||stars===0?P.x:lastKnown.x,tz=copSeen||stars===0?P.z:lastKnown.z;let arrestNear=false;
 for(let i=cops.length-1;i>=0;i--){const c=cops[i];
  if(c.rm>0){c.rm-=dt;if(c.rm<=0){scene.remove(c.g);cops.splice(i,1);continue}}
  if(c.dead){c.t+=dt;if(c.rag)ragStep(c,dt);else{setFall(c.g,c.t*2.5);c.g.position.y+=H(c.x,c.z)}if(c.t>14){scene.remove(c.g);cops.splice(i,1)}continue}
  const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;const dx=tx-c.x,dz=tz-c.z,d=Math.hypot(dx,dz);const dp=Math.hypot(px-c.x,pz-c.z);
  c.ang=Math.atan2(dx,dz);c.g.rotation.y=c.ang;
  const sp=c.swat?6.2:5.4+stars*.2;let mv=0;
  if(c.rm>0)mv=0;else if(stars>=2&&c.los&&d<16)mv=0;else if(d>1.6)mv=sp;
  if(mv){c.x+=dx/d*mv*dt;c.z+=dz/d*mv*dt;pushOut(c,.4);c.walkT+=dt*mv*1.6}
  c.g.position.set(c.x,H(c.x,c.z),c.z);
  const u=c.g.userData,sw=mv?Math.sin(c.walkT)*.7:0;u.lp.rotation.x=sw;u.rp.rotation.x=-sw;u.la.rotation.x=-sw;
  if(dp<2.6&&!c.rm)arrestNear=true;
  if(stars>0&&c.los&&dp<30&&Math.random()<dt*.08){const ln=pick(COPS_SAY);subtitle('Polícia',ln);speak(ln,.85,3,1.05)}
  if(stars>=2&&c.los&&dp<48&&!c.rm){c.shootT-=dt;if(c.shootT<=0){c.shootT=rnd(.7,1.3)-stars*.06;const hit=Math.random()<clamp(.42-dp/160,.06,.4);
    tracer(c.x,H(c.x,c.z)+1.3,c.z,px+(hit?0:rnd(-2,2)),H(px,pz)+1.2,pz+(hit?0:rnd(-2,2)));sfxShot(false,dp);if(hit)(P.veh?hurtVeh:hurt)((4+stars*1.6)*(c.swat?1.3:1))}}}
 if(stars>0&&arrestNear&&(!P.veh||Math.abs(P.veh.v)<3)){P.arrest+=dt;if(P.arrest>2.2)busted()}else P.arrest=Math.max(0,P.arrest-dt*1.5);
 // heli
 if(heli){heli.a+=dt*.4;const tx2=P.x+Math.cos(heli.a)*28,tz2=P.z+Math.sin(heli.a)*28;if(heli.leave){heli.y+=dt*14;if(heli.y>200){scene.remove(heli.g);heli=null}}
  if(heli){heli.x+=(tx2-heli.x)*Math.min(1,dt*1.2);heli.z+=(tz2-heli.z)*Math.min(1,dt*1.2);heli.g.position.set(heli.x,heli.y+H(heli.x,heli.z),heli.z);heli.g.rotation.y=Math.atan2(P.x-heli.x,P.z-heli.z);heli.rot.rotation.y+=dt*30;
   if(!heli.leave&&copSeen){heli.fireT-=dt;if(heli.fireT<=0){heli.fireT=.35;const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;const hit=Math.random()<.3;tracer(heli.x,heli.y+H(heli.x,heli.z)-1,heli.z,px+(hit?0:rnd(-3,3)),H(px,pz)+1,pz+(hit?0:rnd(-3,3)));if(hit)(P.veh?hurtVeh:hurt)(5)}}}}
}

// ================= NPCs =================
const npcs=[];
const IDLE=['Bom dia!','Está um dia lindo em Lisboa.','Pastéis de nata, quentinhos!','Ó pá, já viste o trânsito?','Vou a Alfama ver o pôr do sol.','O eléctrico 28 vem sempre cheio.','Bacalhau à Brás ao jantar, pois claro!','Hoje o Benfica ganha!','O Sporting é que é!','Uma bica, se faz favor.','Que bela vista sobre o Tejo!','Estou atrasado para o trabalho!'];
const REPLY=['Então, pá? Tudo bem?','Não tenho trocos, desculpa.','Cuidado com a polícia, hein.','Vai à Baixa, é lindíssima.','Já provaste a ginjinha no Rossio?','Tem cuidado na estrada, isto é só curvas e eléctricos.','Eu? Sou lisboeta de gema!'];
const SCARED=['Socorro!','Chama a polícia!','Ai meu Deus!','Ele tem uma arma!','Fujam!'];
const COPS_SAY=['Parado! Polícia!','Larga a arma!','Mãos no ar!','Está preso!'];
function spawnNPC(far){for(let t=0;t<30;t++){const k=Math.floor(rnd(0,N+1)),side=Math.random()<.5?-1:1,s=rnd(-330,330),axis=Math.random()<.5;const off=R[k]+side*(RW/2+1.5);
  let x=axis?off:s,z=axis?s:off;if(P.z>650){const ax=Math.random()<.5,kk=Math.floor(rnd(0,11)),sd=Math.random()<.5?-1:1;if(ax){x=SBX[kk]+sd*6.2;z=P.z+rnd(-120,120)}else{const k2=Math.floor(rnd(0,10));z=SBZ[k2]+sd*6.2;x=P.x+rnd(-120,120)}if(z<800||z>1440||x<-330||x>330)continue}
  if(Math.hypot(x-P.x,z-P.z)<(far?80:12))continue;
  const o={shirt:pick([0xc94c4c,0x3b7dd8,0x4aa564,0xe0a43a,0x8d5fd0,0xdddddd,0x333333,0xf0f0f0]),pants:pick([0x2b2f3a,0x4a3b2a,0x1d2b4a,0x555555]),skin:pick([0xe0ac84,0xc68863,0x8d5a3b,0xf1c9a5]),hair:pick([0x2b1d12,0x5a4326,0x111,0xb89a5a,0x777]),hat:Math.random()<.15?pick([0xd8c9a3,0x333333]):null};
  o.glasses=Math.random()<.2;o.long=Math.random()<.35;o.short=Math.random()<.3;const g=makePerson(o,true);const sh=rnd(.92,1.08),sw2=rnd(.9,1.1);g.scale.set(sw2,sh,sw2);g.position.set(x,H(x,z),z);scene.add(g);
  const n={g,x,z,hp:55,dir:Math.floor(Math.random()*4)*PI/2,t:rnd(2,8),flee:0,dead:false,dt:0,say:0,sprite:null,idle:rnd(6,20),walkT:Math.random()*6,pitch:rnd(.8,1.3),speed:rnd(1.3,2),vi:Math.floor(Math.random()*6)};npcs.push(n);return n}}
function bubble(n,txt,dur){if(!n.sprite){const c=document.createElement('canvas');c.width=512;c.height=96;const t=new T.CanvasTexture(c);t.encoding=T.sRGBEncoding;const s=new T.Sprite(new T.SpriteMaterial({map:t,depthTest:false,transparent:true}));s.scale.set(4.6,.86,1);s.position.y=2.5;s.renderOrder=20;n.g.add(s);n.sprite=s;n.cv=c}
 const c=n.cv,x=c.getContext('2d');x.clearRect(0,0,512,96);x.fillStyle='rgba(255,255,255,.92)';x.beginPath();x.roundRect?x.roundRect(4,4,504,70,18):x.rect(4,4,504,70);x.fill();x.fillStyle='#111';x.font='bold 34px Arial';x.textAlign='center';x.textBaseline='middle';x.fillText(txt,256,40,490);n.sprite.material.map.needsUpdate=true;n.sprite.visible=true;n.say=dur||3}
let inShop=null,seated=false,iAng=Math.PI,busyFade=false,curShop=null,shopOpen=false,phoneOpen=false,muted=false,subT=0;const ttsQ=[];let voices=[];
function loadVoices(){try{voices=window.speechSynthesis.getVoices().filter(v=>/^pt/i.test(v.lang))}catch(e){}}
if(window.speechSynthesis){loadVoices();try{window.speechSynthesis.onvoiceschanged=loadVoices}catch(e){}}
function subtitle(who,txt){const e=$('sub');e.innerHTML='<b>'+who+':</b> '+txt;e.style.display='block';subT=3.6}
let vmode=1;
function speak(txt,pitch,vi,rate){if(muted)return;const hasT=!!window.speechSynthesis;if(vmode!==1||!hasT)mumble(txt.length,pitch||1,vi||0);if(vmode>=1&&hasT){if(ttsQ.length>1)ttsQ.shift();ttsQ.push({t:txt,p:clamp(pitch||1,.5,2),v:vi||0,r:clamp(rate||1,.7,1.3)})}}
function mumble(len,p,vi){if(!AC)return;try{const syl=clamp(Math.round(len/2.4),4,22),base=(vi%2?150:95)*p;let t=AC.currentTime+.03;
 for(let i=0;i<syl;i++){const d=rnd(.07,.15),f0=base*rnd(.85,1.25);const o=AC.createOscillator(),fl=AC.createBiquadFilter(),g=AC.createGain();o.type='sawtooth';o.frequency.setValueAtTime(f0,t);o.frequency.linearRampToValueAtTime(f0*rnd(.85,1.15),t+d);
  fl.type='bandpass';fl.frequency.value=rnd(400,1900);fl.Q.value=3;g.gain.setValueAtTime(.0001,t);g.gain.linearRampToValueAtTime(.16,t+d*.3);g.gain.exponentialRampToValueAtTime(.0005,t+d);
  o.connect(fl);fl.connect(g);g.connect(AC.destination);o.start(t);o.stop(t+d+.02);t+=d+(Math.random()<.18?rnd(.12,.25):.015)}}catch(e){}}
function babble(len,p){if(!AC)return;try{const n=Math.min(14,Math.ceil(len/3));let t=AC.currentTime+.02;for(let i=0;i<n;i++){tone(p*rnd(150,260),t,.1,'sawtooth',.03);t+=.11}}catch(e){}}
function ttsPump(){setTimeout(ttsPump,250);if(muted||!ttsQ.length)return;const ss=window.speechSynthesis;
 if(!ss){const q=ttsQ.shift();babble(q.t.length,q.p);return}
 if(ss.speaking||ss.pending)return;const q=ttsQ.shift();try{const u=new SpeechSynthesisUtterance(q.t);u.lang='pt-PT';if(voices.length)u.voice=voices[q.v%voices.length];u.pitch=q.p;u.rate=q.r;u.volume=1;ss.speak(u)}catch(e){babble(q.t.length,q.p)}}
function npcSay(n,txt,tts){bubble(n,txt,3.2);if(tts){const d=Math.hypot(n.x-P.x,n.z-P.z);if(d<18){subtitle('Peão',txt);speak(txt,n.pitch,n.vi,.95+(n.pitch-.8)*.2)}}}
function playerSay(txt){P.g.userData.talkUntil=performance.now()+Math.min(3600,txt.length*75);subtitle('Tu',txt);speak(txt,.7,0,1)}
const PGREET=['Bom dia, tudo bem?','Olá! Pode ajudar-me?','Boa tarde, desculpe incomodar.'];
function panic(x,z,r){for(const n of npcs)if(!n.dead&&Math.hypot(n.x-x,n.z-z)<r&&n.flee<=0){n.flee=rnd(6,10);if(Math.random()<.4)npcSay(n,pick(SCARED),true)}}
function killNPC(n,byPlayer,ix,iz,pw){if(n.dead)return;ragStart(n,ix!==undefined?ix:n.x-P.x,iz!==undefined?iz:n.z-P.z,pw);n.dead=true;n.dt=0;n.hp=0;if(byPlayer){EV.kills++;const wit=npcs.some(o=>!o.dead&&o!==n&&Math.hypot(o.x-n.x,o.z-n.z)<40);crime(wit?14:5);P.money+=Math.floor(rnd(10,140));panic(n.x,n.z,35)}
 puff(n.x,H(n.x,n.z)+1,n.z,0xb01010,.8,.5)}
function damageNPC(n,d,head){if(n.dead)return;n.hp-=d*(head?2.5:1);n.flee=Math.max(n.flee,8);puff(n.x,H(n.x,n.z)+(head?1.7:1.2),n.z,0xb01010,.5,.4);if(n.hp<=0)killNPC(n,true);else{crime(2);npcSay(n,pick(SCARED),true);panic(n.x,n.z,25)}}
function damageCop(c,d,head){if(c.dead)return;c.hp-=d*(head?2.5:1);puff(c.x,H(c.x,c.z)+1.3,c.z,0xb01010,.5,.4);if(c.hp<=0){c.dead=true;c.t=0;ragStart(c,c.x-P.x,c.z-P.z,3.5);crime(28);P.money+=Math.floor(rnd(30,120))}}

// ================= FX =================
const fxList=[],sphG=new T.SphereGeometry(1,10,8);
function puff(x,y,z,col,size,dur){const m=new T.Mesh(sphG,new T.MeshBasicMaterial({color:col,transparent:true,opacity:.85,depthWrite:false}));m.position.set(x,y,z);m.scale.setScalar(size*.3);scene.add(m);fxList.push({m,t:0,dur:dur||.4,size})}
const boomLight=new T.PointLight(0xff9a40,0,60);scene.add(boomLight);let boomT=0;
function blast(x,z,skip){const gy=H(x,z);puff(x,gy+1.2,z,0xff8a1e,5,.7);puff(x,gy+2,z,0x222222,6,1.4);boomLight.position.set(x,gy+4,z);boomLight.intensity=8;boomT=.6;sfxShot(true,0);
 const dp=Math.hypot(P.x-x,P.z-z);
 if(!P.veh&&dp<9)hurt(10+60*(1-dp/9));
 else if(P.veh&&P.veh!==skip&&dp<9){P.veh.hp-=60;hurt(12);if(P.veh.hp<=0)explode(P.veh)}
 for(const n of npcs)if(!n.dead&&Math.hypot(n.x-x,n.z-z)<9)killNPC(n,true,n.x-x,n.z-z,9);
 for(const c of cops)if(!c.dead&&Math.hypot(c.x-x,c.z-z)<9){c.dead=true;c.t=0;crime(28)}
 for(const o of vehicles)if(o!==skip&&!o.dead&&o!==P.veh&&Math.hypot(o.x-x,o.z-z)<9){o.hp-=90;if(o.hp<=0)explode(o)}
 crime(15)}
function explode(v){if(v.dead)return;v.dead=true;scene.remove(v.g);let hv=null;if(P.veh===v){P.veh=null;P.g.visible=true;P.x=v.x+2.4;P.z=v.z;hv=v}blast(v.x,v.z,v);if(hv)hurt(20)}
const tracers=[];for(let i=0;i<48;i++){const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(6,3));const l=new T.Line(g,new T.LineBasicMaterial({color:0xffe08a,transparent:true,opacity:.9}));l.visible=false;l.frustumCulled=false;scene.add(l);tracers.push({l,t:0})}
let trI=0;function tracer(x1,y1,z1,x2,y2,z2){const o=tracers[trI++%tracers.length];const p=o.l.geometry.attributes.position;p.setXYZ(0,x1,y1,z1);p.setXYZ(1,x2,y2,z2);p.needsUpdate=true;o.l.visible=true;o.t=.07}
const flash=new T.PointLight(0xffc070,0,18);scene.add(flash);let flashT=0;

// ================= AUDIO =================
let AC=null,noiseBuf,sirenO,sirenG,engO,engG;
function audioInit(){if(AC)return;try{AC=new(window.AudioContext||window.webkitAudioContext)();noiseBuf=AC.createBuffer(1,AC.sampleRate*.5,AC.sampleRate);const d=noiseBuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
 sirenO=AC.createOscillator();sirenO.type='sawtooth';sirenG=AC.createGain();sirenG.gain.value=0;sirenO.connect(sirenG);sirenG.connect(AC.destination);sirenO.start();
 engO=AC.createOscillator();engO.type='sawtooth';engG=AC.createGain();engG.gain.value=0;const f=AC.createBiquadFilter();f.type='lowpass';f.frequency.value=380;engO.connect(f);f.connect(engG);engG.connect(AC.destination);engO.start()}catch(e){AC=null}}
function sfxShot(heavy,dist){if(!AC||muted)return;try{const vol=1/(1+(dist||0)/25);const s=AC.createBufferSource();s.buffer=noiseBuf;const g=AC.createGain(),f=AC.createBiquadFilter();f.type='lowpass';f.frequency.value=heavy?1200:2600;g.gain.setValueAtTime((heavy?.55:.3)*vol,AC.currentTime);g.gain.exponentialRampToValueAtTime(.001,AC.currentTime+(heavy?.4:.16));s.connect(f);f.connect(g);g.connect(AC.destination);s.start();s.stop(AC.currentTime+.45)}catch(e){}}

// ================= INPUT =================
const keys={};let cy=0,cp=.25,locked=false,mouseL=false,mouseR=false,dragging=false,state='menu',lastMouse=0,started=false;
addEventListener('keydown',e=>{if(e.repeat&&['KeyF','KeyC','KeyT','KeyE'].includes(e.code))return;keys[e.code]=true;if(['Space','ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.code))e.preventDefault();if(state!=='play')return;
 if(MT){if(e.code==='KeyE'||e.code==='Escape')endMatch(true);return}
 if(dlgOpen){if(e.code==='Escape'){closeDlg();return}const dn=/^(Digit|Numpad)(\d)$/.exec(e.code);if(dn)dlgPick(+dn[2]-1);return}
 if(phoneOpen){if(e.code==='KeyP'||e.code==='Escape')closePhone();return}if(shopOpen){if(e.code==='KeyE'||e.code==='Escape')closeShop();return}if(inShop){if(SL)return;if(e.code==='KeyE')interiorE();else if(e.code==='KeyP'&&!mapOpen)openPhone();else if(e.code==='KeyC'&&!seated)cycleOutfit();else if(e.code==='KeyN')toggleMap();return}if(e.code==='KeyP'&&!mapOpen){openPhone();return}if(e.code==='KeyE'&&curShop&&!mapOpen&&!P.veh){enterShop(curShop);return}
 if(e.code==='KeyE'&&P.sitW&&!mapOpen){standW();return}if(e.code==='KeyE'&&curIA&&!curShop&&!mapOpen&&!P.veh){useIA(curIA);return}
 if(e.code==='KeyF')toggleCar();else if(e.code==='KeyC')cycleOutfit();else if(e.code==='KeyT')talk();else if(e.code==='Digit1')setWeapon(0);else if(e.code==='Digit2')setWeapon(1);else if(e.code==='Digit3')setWeapon(2);else if(e.code==='Digit0')setWeapon(-1);else if(e.code==='KeyV'){vmode=(vmode+1)%3;toast(['Voz: murmúrio','Voz: fala','Voz: fala + murmúrio'][vmode],1800)}else if(e.code==='KeyG')setWeapon(P.wi>=0?-1:(P.lastW>=0?P.lastW:0));else if(e.code==='Digit4')setWeapon(3);else if(e.code==='KeyN')toggleMap();else if(e.code==='KeyR')cycleRadio();else if(e.code==='KeyB')horn();
 else if(e.code==='KeyM'){muted=!muted;toast(muted?'Som desligado':'Som ligado',1200);if(muted){try{window.speechSynthesis&&window.speechSynthesis.cancel()}catch(er){}ttsQ.length=0}}else if(e.code==='KeyH'){const h=$('help');h.style.display=h.style.display==='block'?'none':'block'}});
addEventListener('keyup',e=>{keys[e.code]=false});
addEventListener('blur',()=>{for(const k in keys)keys[k]=false});
document.addEventListener('pointerlockchange',()=>{locked=document.pointerLockElement===canvas});
canvas.addEventListener('mousedown',e=>{if(state!=='play')return;audioInit();if(e.button===0){if(!locked&&!dragging){try{const p=canvas.requestPointerLock();if(p&&p.catch)p.catch(()=>{})}catch(err){}}mouseL=true;dragging=true}else if(e.button===2)mouseR=true});
addEventListener('mouseup',e=>{if(e.button===0){mouseL=false;dragging=false}else if(e.button===2)mouseR=false});
addEventListener('contextmenu',e=>e.preventDefault());
addEventListener('mousemove',e=>{if(state!=='play')return;if(locked||(dragging&&!locked&&Math.abs(e.movementX)+Math.abs(e.movementY)>0&&!lockedTried())){cy-=e.movementX*.0022;cp=clamp(cp+e.movementY*.0022,-.5,1.1);lastMouse=performance.now()}});
function lockedTried(){return false}
function wantFire(){return mouseL&&locked||keys.KeyJ||(mouseL&&!locked&&false)}
let ngC=0;$('newg').addEventListener('click',()=>{if(!ngC){ngC=1;$('newg').textContent='TENS A CERTEZA?';return}try{localStorage.removeItem(SAVEK);localStorage.removeItem('lcc_az_v1')}catch(e){}location.reload()});
$('play').addEventListener('click',()=>{audioInit();$('ov').style.display='none';$('hud').style.display='block';if(!isTouch)$('help').style.display='block';setTimeout(()=>{if(state==='play')$('help').style.display='none'},14000);state='play';started=true;if(!isTouch)try{const p=canvas.requestPointerLock();if(p&&p.catch)p.catch(()=>{})}catch(e){}
 toast('Bem-vindo a Lisboa. Procura um carro e sai da Baixa.',4000)});


// ================= CONTROLOS TÁTEIS =================
if(isTouch){
 $('touch').style.display='block';
 $('ctl').innerHTML='<div style="grid-column:1/3"><b>Joystick</b> (esquerda) mover / conduzir</div><div style="grid-column:1/3"><b>Arrastar</b> (direita) rodar a câmara</div><div><b>🔫</b> disparar</div><div><b>🎯</b> apontar</div><div><b>🚗</b> entrar/sair</div><div><b>⤒</b> saltar / travão</div><div><b>🔁</b> mudar de arma</div><div><b>💰</b> assaltar banco (segurar)</div><div><b>💬</b> falar</div><div><b>🗺</b> mapa</div><div><b>👕</b> roupa</div><div><b>📻</b> rádio</div><div><b>📯</b> buzina</div>';
 const kfire=(c,d)=>window.dispatchEvent(new KeyboardEvent(d?'keydown':'keyup',{code:c}));
 document.querySelectorAll('[data-k]').forEach(b=>{const c=b.dataset.k;b.addEventListener('touchstart',e=>{e.preventDefault();audioInit();kfire(c,true);b.classList.add('on')},{passive:false});const up=e=>{e.preventDefault();kfire(c,false);b.classList.remove('on')};b.addEventListener('touchend',up,{passive:false});b.addEventListener('touchcancel',up,{passive:false})});
 $('bAim').addEventListener('touchstart',e=>{e.preventDefault();mouseR=!mouseR;$('bAim').classList.toggle('on',mouseR)},{passive:false});
 $('bWep').addEventListener('touchstart',e=>{e.preventDefault();const n=P.wi>=3?-1:P.wi+1,kk=n<0?'Digit0':'Digit'+(n+1);kfire(kk,true);kfire(kk,false)},{passive:false});
 let stickId=null,lookId=null,sx0=0,sy0=0,lx0=0,ly0=0;const st=$('stick'),kn=$('knob');
 const setKey=(c,on)=>{if(!!keys[c]!==on)kfire(c,on)};
 canvas.addEventListener('touchstart',e=>{e.preventDefault();audioInit();for(const t of e.changedTouches){if(t.clientX<innerWidth*.42&&stickId===null){stickId=t.identifier;sx0=t.clientX;sy0=t.clientY;st.style.left=(sx0-70)+'px';st.style.top=(sy0-70)+'px';st.style.bottom='auto'}else if(lookId===null){lookId=t.identifier;lx0=t.clientX;ly0=t.clientY}}},{passive:false});
 canvas.addEventListener('touchmove',e=>{e.preventDefault();for(const t of e.changedTouches){if(t.identifier===stickId){let dx=t.clientX-sx0,dy=t.clientY-sy0;const m=Math.hypot(dx,dy),mx=60;if(m>mx){dx=dx/m*mx;dy=dy/m*mx}kn.style.transform='translate('+dx+'px,'+dy+'px)';const nx=dx/mx,ny=dy/mx;setKey('KeyW',ny<-.3);setKey('KeyS',ny>.3);setKey('KeyA',nx<-.3);setKey('KeyD',nx>.3);setKey('ShiftLeft',Math.hypot(nx,ny)>.92)}else if(t.identifier===lookId){cy-=(t.clientX-lx0)*.0055;cp=clamp(cp+(t.clientY-ly0)*.0045,-.5,1.1);lx0=t.clientX;ly0=t.clientY;lastMouse=performance.now()}}},{passive:false});
 const tend=e=>{e.preventDefault();for(const t of e.changedTouches){if(t.identifier===stickId){stickId=null;kn.style.transform='';['KeyW','KeyS','KeyA','KeyD','ShiftLeft'].forEach(c=>setKey(c,false));st.style.left='';st.style.top='';st.style.bottom=''}else if(t.identifier===lookId)lookId=null}};
 canvas.addEventListener('touchend',tend,{passive:false});canvas.addEventListener('touchcancel',tend,{passive:false});
 document.addEventListener('touchmove',e=>e.preventDefault(),{passive:false});
}
// ================= HUD HELPERS =================
let toastTO=0;function toast(m,ms){const t=$('toast');t.textContent=m;t.style.opacity=1;clearTimeout(toastTO);toastTO=setTimeout(()=>t.style.opacity=0,ms||2200)}
let hurtT=0;
function hurt(d){if(state!=='play')return;if(time-(P.sayHurt||-9)>4&&Math.random()<.5){P.sayHurt=time;playerSay(pick(['Ai!','Isso doeu!','Não!']))}if(P.armor>0){const a=Math.min(P.armor,d*.6);P.armor-=a;d-=a}P.hp-=d;hurtT=.35;$('hurt').style.boxShadow='inset 0 0 160px 40px rgba(200,0,0,.55)';if(P.hp<=0)die()}
function hurtVeh(d){const v=P.veh;if(!v)return;v.hp-=d;hurt(d*.3);if(v.hp<=0)explode(v)}
function bigText(t,col){const f=$('fx');f.textContent=t;f.style.color=col;f.style.display='flex'}
function die(){if(state!=='play')return;state='dead';if(!P.veh)ragStart(P,rnd(-1,1),rnd(-1,1),2.5);bigText('WASTED','#d12020');P.money=Math.max(0,P.money-500);
 setTimeout(()=>{respawn(respawnHosp);$('fx').style.display='none';state='play';toast('Saíste do Hospital de Santa Maria. −€500',3000)},3200)}
function busted(){if(state!=='play')return;state='dead';bigText('BUSTED','#3b82f6');const fine=Math.min(P.money,Math.floor(P.money*.12+200));P.money-=fine;
 setTimeout(()=>{respawn(respawnPol);$('fx').style.display='none';state='play';toast('Preso. Multa de €'+fine,3000)},3200)}
function respawn(pt){P.sitW=null;P.g.userData.sit=false;P.rag=null;ragReset(P.g);clearCops();P.hp=100;P.armor=0;if(P.veh){P.veh.ctl='idle';P.veh=null}P.x=pt.x;P.z=pt.z;P.y=0;P.vy=0;P.g.visible=true;P.arrest=0;cy=0}
const OWN=OUTFITS.map(f=>f.price===0);
function wear(i){P.outfit=i;const f=OUTFITS[i];P.g.userData.setOutfit(f);toast('Roupa: '+f.n,1500);if(f.mask&&stars>0)toast('Balaclava... mas a polícia já te viu',2000)}
function cycleOutfit(){if(P.veh)return;let k=0;do{P.outfit=(P.outfit+1)%OUTFITS.length;k++}while(!OWN[P.outfit]&&k<30);const f=OUTFITS[P.outfit];P.g.userData.setOutfit(f);toast('Roupa: '+f.n,1500);if(f.mask&&stars>0)toast('Balaclava... mas a polícia já te viu',2000)}

// ================= PLAYER ACTIONS =================
function nearestVeh(maxD){let b=null,bd=maxD;for(const v of vehicles){if(v.dead||v===P.veh)continue;const d=Math.hypot(v.x-P.x,v.z-P.z);if(d<bd){bd=d;b=v}}return b}
function toggleCar(){if(P.sitW)standW();
 if(P.veh){const v=P.veh;if(Math.abs(v.v)>9){toast('Pára primeiro!',1200);return}P.veh=null;v.ctl='idle';v.v=0;const lx=Math.cos(v.h),lz=-Math.sin(v.h);P.x=v.x+lx*2.3;P.z=v.z+lz*2.3;P.g.visible=true;pushOut(P,.4);return}
 const v=nearestVeh(5);if(!v){toast('Nenhum carro por perto',1000);return}
 const was=v.ctl;if(was==='ai'){const n=spawnNPC(false);if(n){n.x=v.x+Math.cos(v.h)*2.2;n.z=v.z-Math.sin(v.h)*2.2;n.flee=10;npcSay(n,'Ladrão! Chamem a polícia!',true);setTimeout(()=>playerSay(pick(['Vou pedir emprestado!','Desculpe, preciso do carro!'])),1800)}crime(11)}
 else if(v.cls==='cop'){crime(35);playerSay('Esta viatura é minha agora!')}
 v.ctl='player';v.ai=null;P.veh=v;P.g.visible=false;v.v=0;v.stop=0;toast(v.cls==='cop'?'Roubaste uma viatura da polícia!':v.cls==='tram'?'Eléctrico 28 roubado!':'Carro roubado',1800)}
let cdMelee=0;
function camDir(){return[Math.sin(cy)*Math.cos(cp),-Math.sin(cp),Math.cos(cy)*Math.cos(cp)]}
function fire(){if(P.wi<0){if(cdMelee<=0&&!P.veh){cdMelee=.45;for(const n of npcs)if(!n.dead&&Math.hypot(n.x-P.x,n.z-P.z)<1.9){damageNPC(n,15,false)}for(const c of cops)if(!c.dead&&Math.hypot(c.x-P.x,c.z-P.z)<1.9){damageCop(c,12,false)}}return}
 if(P.veh&&P.wi===3){if(P.fireCd<=0){P.fireCd=1;toast('Os rockets não cabem dentro do carro',1500)}return}const w=WEAP[P.wi];if(P.fireCd>0)return;P.fireCd=w.cd;P.faceT=.8;if(P.veh){DB.hold=2.6;DB.kick=.12}if(time-(P.sayShot||-30)>14){P.sayShot=time;playerSay(pick(['Para trás!','Ninguém se mexe!','Quem se mete comigo...']))}
 sfxShot(w.heavy,0);flash.position.set(P.x+Math.sin(P.ang)*1,H(P.x,P.z)+1.5,P.z+Math.cos(P.ang)*1);flash.intensity=3;flashT=.05;
 const dir=camDir();const ox=camera.position.x,oy=camera.position.y,oz=camera.position.z;
 let mx=P.x+Math.sin(P.ang)*(.8+w.len)-Math.cos(P.ang)*.25,my=H(P.x,P.z)+1.35+P.y,mz=P.z+Math.cos(P.ang)*(.8+w.len)+Math.sin(P.ang)*.25;
 if(P.veh){const q=dbTip();if(q){mx=q.x;my=q.y;mz=q.z}}
 let witness=false;for(const n of npcs)if(!n.dead&&Math.hypot(n.x-P.x,n.z-P.z)<35){witness=true;break}
 if(witness||stars>0)crime(w.pel>1?1.2:.6);panic(P.x,P.z,28);
 for(let p=0;p<w.pel;p++){let dx=dir[0]+rnd(-w.spr,w.spr),dy=dir[1]+rnd(-w.spr,w.spr),dz=dir[2]+rnd(-w.spr,w.spr);const l=Math.hypot(dx,dy,dz);dx/=l;dy/=l;dz/=l;
  let best=w.range,hit=null,head=false;const tb=rayCols(ox,oy,oz,dx,dy,dz,best);if(tb<best)best=tb;
  const gt=rayGround(ox,oy,oz,dx,dy,dz,best);if(gt<best)best=gt;
  for(const n of npcs){if(n.dead)continue;let t=raySphere(ox,oy,oz,dx,dy,dz,n.x,H(n.x,n.z)+1.68,n.z,.24);if(t<best){best=t;hit=n;head=true}t=raySphere(ox,oy,oz,dx,dy,dz,n.x,H(n.x,n.z)+1.0,n.z,.5);if(t<best){best=t;hit=n;head=false}}
  for(const c of cops){if(c.dead)continue;let t=raySphere(ox,oy,oz,dx,dy,dz,c.x,H(c.x,c.z)+1.68,c.z,.24);if(t<best){best=t;hit=c;head=true}t=raySphere(ox,oy,oz,dx,dy,dz,c.x,H(c.x,c.z)+1.0,c.z,.5);if(t<best){best=t;hit=c;head=false}}
  for(const v of vehicles){if(v.dead||v===P.veh)continue;const t=raySphere(ox,oy,oz,dx,dy,dz,v.x,H(v.x,v.z)+1,v.z,v.cls==='tram'?3.6:2.1);if(t<best){best=t;hit=v;head=false}}
  const hx=ox+dx*best,hy=oy+dy*best,hz=oz+dz*best;tracer(mx,my,mz,hx,hy,hz);
  if(w.rocket){if(best<w.range-.5)blast(hx,hz,null);continue}
  if(hit){if(hit.hp!==undefined&&hit.g&&hit.cls){hit.hp-=w.dmg;puff(hx,hy,hz,0xffaa33,.35,.25);if(hit.ctl==='ai'){hit.stop=4;crime(1)}if(hit.hp<=0)explode(hit)}else if(npcs.includes(hit))damageNPC(hit,w.dmg,head);else damageCop(hit,w.dmg,head)}
  else puff(hx,hy,hz,0xcccccc,.25,.2)}}

// ================= UPDATE: PLAYER =================
function updFoot(dt){
 if(P.sitW){const u=P.g.userData;if(keys.KeyW||keys.KeyA||keys.KeyS||keys.KeyD||keys.Space){standW()}else{P.hp=Math.min(100,P.hp+3*dt);u.sit=true;u.lp.rotation.x=u.rp.rotation.x=-1.5;u.la.rotation.x=u.ra.rotation.x=-.4;P.vx=P.vz=0;P.x=P.sitW.x;P.z=P.sitW.z;P.g.position.set(P.x,H(P.x,P.z)-.3,P.z);P.g.rotation.y=P.ang;P.g.rotation.x=0;return}}
 const mx=(keys.KeyW?1:0)-(keys.KeyS?1:0),mz=(keys.KeyA?1:0)-(keys.KeyD?1:0);
 const fx=Math.sin(cy),fz=Math.cos(cy),lx=Math.cos(cy),lz=-Math.sin(cy);let vx=fx*mx+lx*mz,vz=fz*mx+lz*mz;const l=Math.hypot(vx,vz);
 const aim=mouseR||P.faceT>0;const sp=((keys.ShiftLeft||keys.ShiftRight)?8.4:4.6)*(mouseR?.65:1);let moving=false;
 let tvx=0,tvz=0;if(l>0){vx/=l;vz/=l;tvx=vx*sp;tvz=vz*sp;if(!aim)P.ang+=wrap(Math.atan2(vx,vz)-P.ang)*Math.min(1,dt*12)}
 const kk=Math.min(1,dt*(l>0?8:11));P.vx=(P.vx||0)+(tvx-(P.vx||0))*kk;P.vz=(P.vz||0)+(tvz-(P.vz||0))*kk;const spd=Math.hypot(P.vx,P.vz);P.x+=P.vx*dt;P.z+=P.vz*dt;if(spd>.4){moving=true;P.walkT+=dt*spd*1.7}
 if(aim)P.ang+=wrap(cy-P.ang)*Math.min(1,dt*18);
 if(keys.Space&&P.y<=0.001){P.vy=7.5}P.vy-=22*dt;P.y+=P.vy*dt;if(P.y<0){P.y=0;P.vy=0}
 pushOut(P,.42);bounds(P,.4);
 for(const n of npcs){if(n.dead)continue;const dx=P.x-n.x,dz=P.z-n.z,d=Math.hypot(dx,dz);if(d<.6&&d>.001){P.x+=dx/d*(.6-d)*.5;P.z+=dz/d*(.6-d)*.5}}
 const u=P.g.userData,sw=moving?Math.sin(P.walkT)*.75:0;u.lp.rotation.x=sw;u.rp.rotation.x=-sw;u.la.rotation.x=-sw;u.ra.rotation.x=(P.wi>=0&&(aim||P.faceT>0||mouseR))?-1.5:(P.wi>=0?-.9:sw);
 if(P.wi>=0&&!aim)u.ra.rotation.x=-.9;
 u.tw.rotation.y=sw*.14;u.tw.rotation.z=sw*.05;P.g.position.set(P.x,H(P.x,P.z)+P.y+(P.y<.01?Math.abs(sw)*.03:0),P.z);P.g.rotation.y=P.ang;P.g.rotation.x=clamp(Math.hypot(P.vx||0,P.vz||0)*.022,0,.2);P.g.rotation.z=0;actPose(dt)}
function bounds(o,r){o.x=clamp(o.x,-HALF+8+r,HALF-8-r);const onB=Math.abs(o.x-BRIDGE_X)<7;
 if(!onB&&o.z>R[N]+8&&o.z<788){if(o.z<R[N]+22)o.z=R[N]+8;else if(o.z>774)o.z=788;else o.x=clamp(o.x,BRIDGE_X-7,BRIDGE_X+7)}
 o.z=clamp(o.z,-HALF+8,1452)}
function drivePlayer(v,dt){
 const acc=(keys.KeyW?1:0)-(keys.KeyS?1:0);
 if(acc>0)v.v+=(v.v<0?40:(v.cls==='tram'?8:24))*dt;else if(acc<0)v.v-=(v.v>0?38:14)*dt;else v.v-=Math.sign(v.v)*Math.min(Math.abs(v.v),5*dt);
 if(keys.Space)v.v-=Math.sign(v.v)*Math.min(Math.abs(v.v),32*dt);
 v.v=clamp(v.v,-12,v.maxV);
 const st=(keys.KeyA?1:0)-(keys.KeyD?1:0);v.h+=st*1.9*clamp(v.v/9,-1,1)/(1+Math.abs(v.v)*.035)*dt*(keys.Space&&Math.abs(v.v)>8?1.7:1);}
function moveVeh(v,dt){
 if(v.ctl==='ai')return;
 v.x+=Math.sin(v.h)*v.v*dt;v.z+=Math.cos(v.h)*v.v*dt;
 const hit=pushOut(v,v.r);v.bumpT-=dt;
 if(hit>.02&&Math.abs(v.v)>3){if(v.bumpT<=0){v.bumpT=.3;const imp=Math.abs(v.v);if(imp>5){const sg=v.v>=0?1:-1;dent(v,Math.sin(v.h)*sg,Math.cos(v.h)*sg,imp)}if(imp>8){v.hp-=(imp-6)*2.2;if(v===P.veh)hurt((imp-6)*.35);if(v.hp<=0){explode(v);return}}}v.v*=.55}
 const ox=v.x,oz=v.z;bounds(v,v.r);if(Math.abs(ox-v.x)+Math.abs(oz-v.z)>.01)v.v*=.5;
 if(v.ctl==='idle'){v.v*=Math.max(0,1-2.5*dt)}
 // run over pedestrians
 if(Math.abs(v.v)>4&&(v===P.veh||v.ctl==='cop')){for(const n of npcs){if(n.dead)continue;if(Math.hypot(n.x-v.x,n.z-v.z)<v.r+.4){killNPC(n,v===P.veh,Math.sin(v.h)*Math.sign(v.v||1),Math.cos(v.h)*Math.sign(v.v||1),Math.min(14,Math.abs(v.v)*.9));if(v===P.veh)toast('Atropelaste um peão',1200)}}
  for(const c of cops){if(c.dead)continue;if(Math.hypot(c.x-v.x,c.z-v.z)<v.r+.4&&v===P.veh){c.dead=true;c.t=0;crime(28)}}
  if(v.ctl==='cop'&&!P.veh&&Math.hypot(P.x-v.x,P.z-v.z)<v.r+.4&&v.v>3)hurt(v.v*2.5)}}
function vehPairs(){for(let i=0;i<vehicles.length;i++){const a=vehicles[i];if(a.dead)continue;for(let j=i+1;j<vehicles.length;j++){const b=vehicles[j];if(b.dead)continue;if(a.ctl==='ai'&&b.ctl==='ai')continue;
  const dx=b.x-a.x,dz=b.z-a.z,rr=a.r+b.r;if(Math.abs(dx)>rr||Math.abs(dz)>rr)continue;const d=Math.hypot(dx,dz);if(d>=rr||d<.001)continue;
  const nx=dx/d,nz=dz/d,p=rr-d;const wa=a.ctl==='ai'||a.ctl==='idle'?.2:.5,wb=b.ctl==='ai'||b.ctl==='idle'?.2:.5;const tw=wa+wb;
  const mva=a.ctl!=='ai',mvb=b.ctl!=='ai';
  if(mva){a.x-=nx*p*(wb/tw);a.z-=nz*p*(wb/tw)}if(mvb){b.x+=nx*p*(wa/tw);b.z+=nz*p*(wa/tw)}
  const imp=Math.abs(a.v)+Math.abs(b.v);
  if(imp>6){dent(a,nx,nz,imp);dent(b,-nx,-nz,imp);const dmg=(imp-5)*1.6;for(const o of[a,b]){if(o.bumpT<=0||true){o.hp-=dmg;if(o===P.veh)hurt(dmg*.25)}}if(a.hp<=0)explode(a);if(b.hp<=0)explode(b)}
  for(const o of[a,b]){if(o.ctl==='ai'){o.ctl='idle';o.ai=null;o.idleT=0}o.v*=.6}
  if((a===P.veh||b===P.veh)&&imp>8){const other=a===P.veh?b:a;if(other.cls==='cop'&&stars===0)crime(25)}}}}
// ================= CAMERA =================
function updCam(dt){
 const T0=P.veh?P.veh:P;const tx=T0.x,tz=T0.z,gh=H(tx,tz),ty=gh+(P.veh?1.5:1.55+P.y);
 if(P.veh&&performance.now()-lastMouse>1300&&Math.abs(P.veh.v)>3){cy+=wrap(P.veh.h-cy+(P.veh.v<0?PI:0))*Math.min(1,dt*2.2)}
 if(keys.ArrowLeft||keys.KeyQ)cy+=1.8*dt;if(keys.ArrowRight||keys.KeyE&&false)cy-=1.8*dt;
 if(keys.ArrowUp)cp=clamp(cp-1.2*dt,-.5,1.1);if(keys.ArrowDown)cp=clamp(cp+1.2*dt,-.5,1.1);
 const aim=mouseR&&!P.veh;const dist=P.veh?(P.veh.cls==='tram'?15:9.5):(aim?2.4:4.3);
 const d=camDir();let ox=0,oz=0;if(!P.veh){const sh=aim?.85:.65;ox=-Math.cos(cy)*sh;oz=Math.sin(cy)*sh}
 const lx=tx+ox,lz=tz+oz;let wd=dist;const t=rayCols(lx,ty,lz,-d[0],-d[1],-d[2],dist+.3);if(t<wd)wd=Math.max(.5,t-.3);
 let cx=lx-d[0]*wd,cyy=ty-d[1]*wd,cz=lz-d[2]*wd;{const gcy=H(cx,cz)+.6;if(cyy<gcy)cyy=gcy}
 camera.position.set(cx,cyy,cz);camera.lookAt(lx+d[0]*20,ty+d[1]*20,lz+d[2]*20);
 const fov=aim?48:65;camera.fov+=(fov-camera.fov)*Math.min(1,dt*8);camera.updateProjectionMatrix();
 // sun & sky follow
 sun.position.set(tx+lightDir.x*200,gh+lightDir.y*200,tz+lightDir.z*200);sun.target.position.set(tx,gh,tz);sky.position.copy(camera.position)}

// ================= MAIN UPDATE =================
let time=0,spawnT=0,hudT=0;
const AREAS=[[p=>p.z>1385,'Costa da Caparica'],[p=>p.z>788&&p.x>-215&&p.x<-95&&p.z<930,'Cristo Rei'],[p=>p.z>788&&p.x>90&&p.z<930,'Cacilhas'],[p=>p.z>788,'Almada'],[p=>p.z>345,'Ponte 25 de Abril'],[p=>p.x<-200&&p.z>200,'Belém'],[p=>p.x<-120&&p.z>100,'Alcântara'],[p=>p.x<-120&&p.z<-60,'Monsanto / Benfica'],[p=>p.x>240,'Parque das Nações'],[p=>p.x>60&&p.z>60,'Alfama — Castelo'],[p=>Math.abs(p.x)<=90&&p.z>90,'Baixa Pombalina'],[p=>p.z<-130,'Avenidas Novas'],[p=>p.x<0,'Bairro Alto'],[()=>true,'Chiado / Av. da Liberdade']];
const NSN=['Av. de Ceuta','Rua da Junqueira','Av. de Brasília','Calçada da Ajuda','Rua do Alecrim','Av. Almirante Reis','Rua da Madalena','Av. Infante D. Henrique','Rua de São Bento','Av. Marechal Gomes da Costa'];
const EWN=['Estrada de Benfica','Av. Gago Coutinho','Av. da República','Av. Fontes Pereira de Melo','Rua Braamcamp','Av. da Liberdade','Rua Garrett','Rua Augusta','Rua do Ouro','Av. 24 de Julho'];
function areaName(p){for(const a of AREAS)if(a[0](p))return a[1]}
const SNS=['Rua Capitão Leitão','Rua da Cova','Av. Cristo Rei','Rua Cândido dos Reis','Rua do Ginjal','Av. D. Nuno Álvares','Rua Direita','Rua da Liberdade','Rua Elias Garcia','Rua Bernardo Francisco','Av. Dom Afonso'],SEW=['Av. Ribeirinha','Rua Fernão Mendes Pinto','Rua da República','Rua Henriques Nogueira','Rua Almirante Reis','Rua dos Pescadores','Rua Ferreira Borges','Rua Latino Coelho','Av. Marginal','Rua do Mar'];
function streetName(p){if(p.z>560){if(p.z<790)return 'Ponte 25 de Abril';let b=99,bi=0,c=99,ci=0;SBX.forEach((v,i)=>{const d=Math.abs(p.x-v);if(d<b){b=d;bi=i}});SBZ.forEach((v,i)=>{const d=Math.abs(p.z-v);if(d<c){c=d;ci=i}});if(b<7&&b<=c)return SNS[bi];if(c<7)return SEW[ci];return ''}
 let bk=0,bd=99,bz=0,dz=99;for(let k=0;k<=N;k++){const d=Math.abs(p.x-R[k]);if(d<bd){bd=d;bk=k}const e=Math.abs(p.z-R[k]);if(e<dz){dz=e;bz=k}}
 if(bd<9&&bd<=dz)return NSN[bk];if(dz<9)return EWN[bz];return ''}
function update(dt){
 time+=dt;updTime(dt);if(subT>0){subT-=dt;if(subT<=0)$('sub').style.display='none'}P.fireCd=Math.max(0,P.fireCd-dt);P.faceT=Math.max(0,P.faceT-dt);cdMelee-=dt;
 const alive=state==='play';if(!alive&&P.rag&&!P.veh)ragStep(P,dt);
 if(alive){if(P.veh){drivePlayer(P.veh,dt);P.x=P.veh.x;P.z=P.veh.z}else updFoot(dt);
  if(wantFire())fire();updDriveby(dt);
  // bank
  let nearBank=null;for(const b of banks){b.cool=Math.max(0,b.cool-dt);b.mk.visible=b.bm.visible=b.cool<=0;if(!P.veh&&b.cool<=0&&Math.hypot(P.x-b.x,P.z-b.z)<4.5)nearBank=b}
  for(const b of banks){if(b!==nearBank&&b.prog>0)b.prog=Math.max(0,b.prog-dt*.5)}
  const rob=$('rob');if(nearBank&&keys.KeyE){if(nearBank.prog===0){setHeat(Math.max(heat,100));lastKnown={x:P.x,z:P.z,set:1};toast('Alarme! A polícia vem a caminho — aguenta!',2500);playerSay('Isto é um assalto! Todos ao chão!')}nearBank.prog+=dt;
   if(nearBank.prog>=7){const m=Math.floor(rnd(25000,60000));P.money+=m;nearBank.prog=0;nearBank.cool=120;EV.banks++;toast('Assalto concluído: +€'+m.toLocaleString('pt-PT')+'. Foge!',3500)}}
  rob.style.display=nearBank&&nearBank.prog>0?'block':'none';if(nearBank)rob.firstChild.style.width=(nearBank.prog/7*100)+'%';
  // prompt
  let pr='';if(P.veh)pr='F — Sair do carro';else{const v=nearestVeh(5);if(v)pr='F — Entrar no carro';curShop=null;if(!P.veh)for(const sh of shops){sh.mk.visible=sh.bm.visible=true;if(Math.hypot(P.x-sh.x,P.z-sh.z)<4.5)curShop=sh}
  if(!curShop&&!P.veh)for(const d of doors)if(Math.abs(P.x-d.x)<2.3&&Math.abs(P.z-d.z)<2.3){curShop=d;break}
  curIA=null;if(!curShop&&!P.veh&&!P.sitW)for(const a of IA)if(Math.abs(P.x-a.x)<2.1&&Math.abs(P.z-a.z)<2.1){curIA=a;break}
  if(P.sitW)pr='E ou andar — Levantar-te';else if(nearBank)pr='Segura E — Assaltar banco';else if(curShop)pr=(curShop.type==='Z'?'E — Entrar em casa':'E — Entrar na loja: '+curShop.name);else if(curIA)pr=curIA.txt;else if(!v){for(const n of npcs)if(!n.dead&&n.flee<=0&&Math.hypot(n.x-P.x,n.z-P.z)<4){pr='T — Falar';break}}}
  const pe=$('prompt');pe.style.display=pr?'block':'none';pe.textContent=pr}
 // vehicles
 for(let i=vehicles.length-1;i>=0;i--){const v=vehicles[i];if(v.dead){vehicles.splice(i,1);continue}
  if(v.ctl==='ai')driveAI(v,dt);else if(v.ctl==='cop')driveCop(v,dt);
  moveVeh(v,dt);if(v.dead){vehicles.splice(i,1);continue}
  if(v.ctl==='idle'&&v.cls==='cop'&&v.idleT<0&&v.idleT>-1&&false){}
  v.vis.x*=Math.max(0,1-8*dt);v.vis.z*=Math.max(0,1-8*dt);
  v.g.position.set(v.x+v.vis.x,H(v.x,v.z),v.z+v.vis.z);{const sf=Math.sin(v.h),cf=Math.cos(v.h);const sl=(H(v.x+sf*2,v.z+cf*2)-H(v.x-sf*2,v.z-cf*2))/4;v.g.rotation.x+=(-Math.atan(sl)-v.g.rotation.x)*Math.min(1,dt*10)}const hd=v.g.rotation.y;v.g.rotation.y=hd+wrap(v.h-hd)*Math.min(1,dt*12);
  if(v.g.userData.lr){const on=Math.floor(time*6)%2===0;v.g.userData.lr.visible=on;v.g.userData.lb.visible=!on}
  if(v.ctl==='idle'&&v.cls==='cop'&&v.idleT<0){v.idleT+=dt;if(v.idleT>=0){scene.remove(v.g);v.dead=true}}
  if(v===P.veh&&v.hp<45&&Math.random()<dt*8)puff(v.x+Math.sin(v.h)*1.5,1.2,v.z+Math.cos(v.h)*1.5,0x333333,1.2,1);
  if(v!==P.veh&&v.ctl==='idle'&&v.cls!=='cop'&&!v.parked&&Math.hypot(v.x-P.x,v.z-P.z)>260){scene.remove(v.g);v.dead=true}}
 vehPairs();if(alive)updPickups(dt);updMission(dt);
 // npcs
 for(let i=npcs.length-1;i>=0;i--){const n=npcs[i];
  if(n.dead){n.dt+=dt;if(n.rag)ragStep(n,dt);else{setFall(n.g,n.dt*2.5);n.g.position.y+=H(n.x,n.z)}if(n.sprite&&n.dt>.2)n.sprite.visible=false;if(n.dt>22){scene.remove(n.g);npcs.splice(i,1)}continue}
  n.t-=dt;n.idle-=dt;if(n.say>0){n.say-=dt;if(n.say<=0&&n.sprite)n.sprite.visible=false}
  let sp=n.speed;
  if(n.flee>0)n.beh=0;else if(n.talk<=0){n.bt=(n.bt||rnd(2,8))-dt;if(n.bt<=0){if(!n.beh&&Math.random()<.45){n.beh=Math.random()<.5?1:2;n.bt=rnd(4,10)}else{n.beh=0;n.bt=rnd(6,16)}}}
  if(n.talk>0){n.talk-=dt;sp=0}
  else if(n.beh>0){sp=0}
  else if(n.flee>0){n.flee-=dt;sp=6.8;n.dir=Math.atan2(n.x-P.x,n.z-P.z)+(n.fo||(n.fo=rnd(-.6,.6)))}
  else if(n.t<=0){n.t=rnd(3,9);n.dir+=pick([0,0,PI/2,-PI/2])}
  if(sp>0){const ox=n.x,oz=n.z;n.x+=Math.sin(n.dir)*sp*dt;n.z+=Math.cos(n.dir)*sp*dt;if(pushOut(n,.4)>0&&n.flee<=0){n.dir+=PI/2;n.t=rnd(2,5)}
   n.x=clamp(n.x,-338,338);n.z=n.z>600?clamp(n.z,790,1448):clamp(n.z,-338,338);n.walkT+=dt*sp*2;n.g.rotation.y+=wrap(n.dir-n.g.rotation.y)*Math.min(1,dt*10)}
  n.g.position.set(n.x,H(n.x,n.z),n.z);const u=n.g.userData,sw=sp>0?Math.sin(n.walkT)*(sp>3?.9:.55):0;u.lp.rotation.x=sw;u.rp.rotation.x=-sw;u.la.rotation.x=-sw;u.ra.rotation.x=sw;
  if(sp>0){u.tw.rotation.y=sw*.14;n.g.position.y+=Math.abs(sw)*.035}else{u.tw.rotation.y*=.9;if(n.talk>0||n.say>0){const gt=time*5+n.vi;u.la.rotation.x=-.8+Math.sin(gt)*.3;u.ra.rotation.x=-.9+Math.sin(gt*1.3+1)*.35}else if(n.beh===2){u.ra.rotation.x=-2.3;u.la.rotation.x=.1;n.g.rotation.y+=Math.sin(time*.6+n.vi)*dt*.25}else if(n.beh===1){n.g.rotation.y+=Math.sin(time*.8+n.vi)*dt*.9}else{u.la.rotation.x=Math.sin(time*1.1+n.vi)*.04;u.ra.rotation.x=-Math.sin(time*1.1+n.vi)*.04}}
  if(n.idle<=0&&n.flee<=0&&alive){n.idle=rnd(10,24);const d=Math.hypot(n.x-P.x,n.z-P.z);if(d<22)npcSay(n,idleLine(n),d<14)}
  if(Math.hypot(n.x-P.x,n.z-P.z)>320&&Math.random()<.01){scene.remove(n.g);npcs.splice(i,1)}}
 spawnT-=dt;if(spawnT<=0){spawnT=1.2;if(npcs.length<(isTouch?36:60))spawnNPC(true);const ai=vehicles.filter(v=>v.ctl==='ai').length;if(ai<(isTouch?20:30))spawnAI(true)}
 if(alive)copManager(dt);
 // fx
 for(let i=fxList.length-1;i>=0;i--){const f=fxList[i];f.t+=dt;const k=f.t/f.dur;if(k>=1){scene.remove(f.m);f.m.material.dispose();fxList.splice(i,1);continue}f.m.scale.setScalar(f.size*(.3+k*.9));f.m.material.opacity=.85*(1-k)}
 for(const o of tracers)if(o.t>0){o.t-=dt;if(o.t<=0)o.l.visible=false}
 if(flashT>0){flashT-=dt;if(flashT<=0)flash.intensity=0}
 if(boomT>0){boomT-=dt;boomLight.intensity=Math.max(0,boomT/.6*8)}
 if(hurtT>0){hurtT-=dt;if(hurtT<=0)$('hurt').style.boxShadow='inset 0 0 160px 40px rgba(200,0,0,0)'}
 // water
 const wp=wpos;if(((time*30)|0)%2===0){for(let i=0;i<wp.count;i++){const x=wp.getX(i),z=wp.getZ(i);wp.setY(i,Math.sin(x*.06+time*1.3)*.18+Math.cos(z*.09+time*1.1)*.14)}wp.needsUpdate=true;wgeo.computeVertexNormals()}
 // audio
 if(AC&&!muted){let sg=0,sf=700;if(stars>0){let md=999;for(const v of vehicles)if(v.cls==='cop'&&v!==P.veh)md=Math.min(md,Math.hypot(v.x-P.x,v.z-P.z));if(heli)md=Math.min(md,60);sg=md<200?.035*(1-md/200):0;sf=800+Math.sin(time*7)*260}
  sirenG.gain.value=sg;sirenO.frequency.value=sf;
  engG.gain.value=P.veh?.07:0;if(P.veh)engO.frequency.value=40+Math.abs(P.veh.v)*3.2}
 else if(AC){sirenG.gain.value=0;engG.gain.value=0}
 updCam(dt);
}
function hud(){
 const t=P.hp/100*100;$('wname').textContent=P.veh?Math.round(Math.abs(P.veh.v)*3.6)+' km/h':(P.wi>=0?WEAP[P.wi].n:'Desarmado');$('hp').style.width=clamp(P.hp,0,100)+'%';$('ar').style.width=clamp(P.armor,0,100)+'%';
 $('money').textContent='€ '+Math.floor(P.money).toLocaleString('pt-PT');
 {const pp=P.veh||P,sn=streetName(pp);$('area').textContent=areaName(pp)+(sn?' · '+sn:'')}
 // minimap
 const m=$('mm'),x=m.getContext('2d'),span=300,k=220/span,cx=P.veh?P.veh.x:P.x,cz=P.veh?P.veh.z:P.z;
 x.fillStyle='#1b2b3a';x.fillRect(0,0,220,220);
 {const ZO=cz>560?1120:0,sc=ZO?SC2:SC;try{x.drawImage(ZO?gc2:gc,(cx+350-span/2)*sc,(cz-ZO+350-span/2)*sc,span*sc,span*sc,0,0,220,220)}catch(e){}}
 const dot=(px,pz,c,r)=>{const sx=110+(px-cx)*k,sy=110+(pz-cz)*k;if(sx<-5||sy<-5||sx>225||sy>225)return;x.fillStyle=c;x.beginPath();x.arc(sx,sy,r,0,PI*2);x.fill()};
 for(const b of banks)if(b.cool<=0)dot(b.x,b.z,'#44ff88',5);for(const sh of shops)dot(sh.x,sh.z,sh.col,4);for(const o of orders)if(o.mesh)dot(o.x,o.z,'#ffa030',4);
 dot(respawnHosp.x,respawnHosp.z-26,'#ffffff',4);dot(respawnPol.x,respawnPol.z-26,'#3b82f6',4);
 const fl=Math.floor(time*4)%2===0;for(const v of vehicles)if(v.cls==='cop')dot(v.x,v.z,fl?'#ff3030':'#3070ff',4);for(const c of cops)if(!c.dead)dot(c.x,c.z,fl?'#ff3030':'#3070ff',3);if(heli)dot(heli.x,heli.z,'#ffd22e',5);
 const mt=M.state==='active'?M.dest:(M.cd<=0?M.pt:null);if(mt){let sx=110+(mt.x-cx)*k,sy=110+(mt.z-cz)*k;const dd=Math.hypot(sx-110,sy-110);if(dd>100){sx=110+(sx-110)/dd*100;sy=110+(sy-110)/dd*100}x.fillStyle='#ffd22e';x.strokeStyle='#000';x.lineWidth=1.5;x.beginPath();x.moveTo(sx,sy-7);x.lineTo(sx+6,sy);x.lineTo(sx,sy+7);x.lineTo(sx-6,sy);x.closePath();x.fill();x.stroke()}
 const wpe=$('wp');if(WP.active){const dd=Math.hypot(WP.x-cx,WP.z-cz);if(dd<8){clearWaypoint();toast('Chegaste ao destino',2000)}else{wpe.style.display='block';wpe.textContent='📍 '+Math.round(dd)+' m';let sx=110+(WP.x-cx)*k,sy=110+(WP.z-cz)*k;const q=Math.hypot(sx-110,sy-110);if(q>100){sx=110+(sx-110)/q*100;sy=110+(sy-110)/q*100}x.fillStyle='#ff4de8';x.strokeStyle='#000';x.lineWidth=1.5;x.beginPath();x.arc(sx,sy,6,0,PI*2);x.fill();x.stroke()}}else wpe.style.display='none';
 for(const p of pickups)if(p.cool<=0)dot(p.x,p.z,p.t==='h'?'#ff5050':p.t==='a'?'#5aa0ff':'#6ee07a',2.5);
 $('clock').textContent=String(Math.floor(tod)).padStart(2,'0')+':'+String(Math.floor((tod%1)*60)).padStart(2,'0');
 x.save();x.translate(110,110);x.rotate(-(P.veh?P.veh.h:P.ang)+PI);x.fillStyle='#fff';x.strokeStyle='#000';x.lineWidth=2;x.beginPath();x.moveTo(0,-9);x.lineTo(6,7);x.lineTo(0,3);x.lineTo(-6,7);x.closePath();x.fill();x.stroke();x.restore();
 $('cross').style.display=P.veh||P.wi<0?'none':'block'}
// ================= DIA/NOITE =================
let tod=17.4;const NTOP=new T.Color(.004,.008,.03),NMID=new T.Color(.01,.02,.06),NHOR=new T.Color(.03,.04,.09),DTOP=new T.Color(.1,.3,.65),DMID=new T.Color(.5,.66,.88),DHOR=new T.Color(.98,.78,.56),SUNSET=new T.Color(1,.5,.25);
const skyU=sky.material.uniforms;let night=0;
const headSpot=new T.SpotLight(0xfff0c8,0,75,.55,.5,1);scene.add(headSpot);scene.add(headSpot.target);
function updTime(dt){updTime0(dt);weatherPost()}
function updTime0(dt){tod=(tod+dt*.5/60)%24;const sa=(tod-6)/12*PI,e=Math.sin(sa);sunDir.set(Math.cos(sa)*.85,e,.45).normalize();
 const d=clamp((e+.12)/.45,0,1),dd=d*d*(3-2*d);night=1-dd;
 if(e>-.05){lightDir.copy(sunDir);const g=clamp(1-e/.5,0,1);sun.color.setRGB(1,.95-.42*g,.88-.66*g);sun.intensity=2.7*dd+.05}
 else{lightDir.set(-sunDir.x,-sunDir.y,-sunDir.z);sun.color.setRGB(.45,.55,.9);sun.intensity=.5}
 skyU.uTop.value.copy(NTOP).lerp(DTOP,dd);skyU.uMid.value.copy(NMID).lerp(DMID,dd);
 skyU.uHor.value.copy(NHOR).lerp(DHOR,dd).lerp(SUNSET,clamp(1-Math.abs(e)/.35,0,1)*.7);skyU.uNight.value=clamp(night*1.3-.2,0,1);skyU.uTime.value=time;water.material.color.setRGB(.02+.09*dd,.05+.3*dd,.1+.43*dd);if(lampGlow)lampGlow.material.opacity=night*.9;
 scene.fog.color.copy(skyU.uHor.value);
 hemi.intensity=.2+.7*dd;hemi.color.setRGB(.3+.5*dd,.35+.54*dd,.6+.4*dd);
 for(const m of facMats)m.emissiveIntensity=night*1.5;
 lampMat.color.setRGB(.4+.6*night,.4+.45*night,.38+.1*night);
 if(P.veh){const v=P.veh;headSpot.intensity=night*4;headSpot.position.set(v.x+Math.sin(v.h)*2,H(v.x,v.z)+1,v.z+Math.cos(v.h)*2);headSpot.target.position.set(v.x+Math.sin(v.h)*22,H(v.x,v.z),v.z+Math.cos(v.h)*22)}else headSpot.intensity=0}
// ================= CARROS ESTACIONADOS =================
function spawnParkedS(){for(let t=0;t<30;t++){const ax=Math.random()<.5,sd=Math.random()<.5?-1:1;let x,z,hh;if(ax){const k=Math.floor(rnd(0,11));x=SBX[k]+sd*3.2;z=rnd(850,1360);hh=0}else{const k=Math.floor(rnd(0,10));z=SBZ[k]+sd*3.2;x=rnd(-290,285);hh=PI/2}
  let near=false;for(const r of SBX)if(Math.abs(x-r)<7&&!ax)near=true;for(const r of SBZ)if(Math.abs(z-r)<7&&ax)near=true;if(near)continue;if(Math.hypot(x-P.x,z-P.z)<15)continue;
  const v=newVeh('idle','car',pick(CARCOLS),x,z,hh+(Math.random()<.5?0:PI));v.parked=true;return v}}
function spawnParked(){for(let t=0;t<30;t++){const axis=Math.random()<.5?0:1,k=Math.floor(rnd(1,N)),s=rnd(-300,300),side=Math.random()<.5?-1:1;
  let near=false;for(const r of R)if(Math.abs(s-r)<14)near=true;if(near)continue;
  const c=R[k]+side*6.7,x=axis===0?s:c,z=axis===0?c:s;if(Math.hypot(x-P.x,z-P.z)<15)continue;
  const h=(axis===0?PI/2:0)+(Math.random()<.5?0:PI);const v=newVeh('idle','car',pick(CARCOLS),x,z,h);v.parked=true;return v}}
// ================= PICKUPS =================
const pickups=[];const PKM={h:new T.MeshStandardMaterial({color:0xff3b3b,emissive:0xff1010,emissiveIntensity:.9}),a:new T.MeshStandardMaterial({color:0x3b8dff,emissive:0x1060ff,emissiveIntensity:.9}),c:new T.MeshStandardMaterial({color:0x44dd66,emissive:0x10aa30,emissiveIntensity:.8})};
function addPickup(t){const i=Math.floor(rnd(0,N)),j=Math.floor(rnd(0,N));const sx=Math.random()<.5?-1:1,along=rnd(-24,24),alongX=Math.random()<.5;
 const x=alongX?BC[i]+along:BC[i]+sx*27.5,z=alongX?BC[j]+sx*27.5:BC[j]+along;
 const m=new T.Mesh(boxG,PKM[t]);m.scale.set(.55,.55,.55);m.position.set(x,1,z);scene.add(m);pickups.push({m,t,x,z,cool:0,gy:H(x,z)})}
function updPickups(dt){const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;
 for(const p of pickups){p.m.rotation.y+=dt*2;p.m.position.y=p.gy+1+Math.sin(time*2+p.x)*.15;
  if(p.cool>0){p.cool-=dt;p.m.visible=p.cool<=0;continue}
  if(Math.abs(px-p.x)<1.8&&Math.abs(pz-p.z)<1.8){p.cool=60;p.m.visible=false;
   if(p.t==='h'){P.hp=100;toast('Vida restaurada',1200)}else if(p.t==='a'){P.armor=100;toast('Colete recuperado',1200)}else{const v=Math.floor(rnd(100,600));P.money+=v;toast('+€'+v,1000)}}}}
// ================= MISSÃO DE ENTREGAS =================
const MP=[{n:'Praça do Comércio',x:R[4],z:R[8]},{n:'Torre de Belém',x:R[1],z:R[8]},{n:'Castelo de São Jorge',x:R[7],z:R[6]},{n:'Estádio da Luz',x:R[2],z:R[2]},{n:'Hospital de Santa Maria',x:R[7],z:R[3]},{n:'Marquês de Pombal',x:R[4],z:R[3]},{n:'Rossio',x:R[4],z:R[5]},{n:'Alcântara',x:R[2],z:R[7]},{n:'Parque das Nações',x:R[8],z:R[5]}];
const mb=new T.Mesh(new T.CylinderGeometry(2.2,2.2,.15,24),new T.MeshBasicMaterial({color:0xffd22e}));
const mbeam=new T.Mesh(new T.CylinderGeometry(1.8,1.8,40,16,1,true),new T.MeshBasicMaterial({color:0xffd22e,transparent:true,opacity:.22,depthWrite:false,side:T.DoubleSide}));mbeam.position.y=20;mb.add(mbeam);scene.add(mb);
const M={state:'idle',pt:null,dest:null,t:0,reward:0,cd:0};
function missionOffer(){let pt;for(let i=0;i<20;i++){pt=pick(MP);if(Math.hypot(pt.x-P.x,pt.z-P.z)>60)break}M.pt=pt;M.state='idle';mb.position.set(pt.x,H(pt.x,pt.z)+.1,pt.z);mb.visible=true}
function updMission(dt){const el=$('mis');if(state!=='play')return;const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;
 if(M.state==='idle'){if(M.cd>0){M.cd-=dt;mb.visible=false;el.style.display='none';if(M.cd<=0)missionOffer();return}
  el.style.display='block';el.textContent='Entrega disponível: '+M.pt.n;
  if(Math.hypot(px-M.pt.x,pz-M.pt.z)<4.5){let d;for(let i=0;i<30;i++){d=pick(MP);if(d!==M.pt&&Math.hypot(d.x-M.pt.x,d.z-M.pt.z)>250)break}
   M.dest=d;const dist=Math.hypot(d.x-M.pt.x,d.z-M.pt.z);M.t=dist/9+35;M.reward=Math.floor(1500+dist*7);M.state='active';mb.position.set(d.x,H(d.x,d.z)+.1,d.z);toast('Entrega urgente: '+d.n+' — €'+M.reward,3500);playerSay('Vou já a caminho!')}}
 else{M.t-=dt;el.style.display='block';el.textContent='Entrega → '+M.dest.n+' · '+Math.max(0,Math.ceil(M.t))+'s · €'+M.reward;
  if(Math.hypot(px-M.dest.x,pz-M.dest.z)<5){P.money+=M.reward;toast('Entrega concluída! +€'+M.reward,3000);playerSay('Entrega feita!');M.state='idle';M.cd=12;mb.visible=false}
  else if(M.t<=0){toast('Falhaste a entrega a tempo',2500);M.state='idle';M.cd=10;mb.visible=false}}}
// ================= RÁDIO & BUZINA =================
let radio=0,rStep=0;const STATIONS=['Rádio desligada','Rádio Amália — Fado','Tejo FM — Eletrónica'];
const FADO=[57,60,64,69,67,64,60,62,64,60,57,56,57,0,0,0];const mf=m=>440*Math.pow(2,(m-69)/12);
function tone(f,t,d,type,v){const o=AC.createOscillator(),g=AC.createGain();o.type=type;o.frequency.value=f;g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.0008,t+d);o.connect(g);g.connect(AC.destination);o.start(t);o.stop(t+d+.05)}
function radioTick(){setTimeout(radioTick,radio===2?240:430);if(!AC||muted||radio===0||!P.veh)return;try{const t=AC.currentTime+.02;
 if(radio===1){const m=FADO[rStep%FADO.length];if(m)tone(mf(m),t,.9,'triangle',.07);if(rStep%8===0)tone(mf(45),t,1.8,'sine',.09)}
 else{if(rStep%2===0)tone(58,t,.2,'sine',.22);const q=(rStep>>2)%4;if(rStep%2===1)tone(mf([33,33,36,31][q]+12),t,.2,'sawtooth',.05);if(rStep%4===2)tone(mf([69,72,76,72][q]+12),t,.14,'square',.025)}}catch(e){}rStep++}
function cycleRadio(){if(!P.veh){toast('Entra num carro para ouvir rádio',1200);return}radio=(radio+1)%3;toast('📻 '+STATIONS[radio],2000)}
function horn(){if(!P.veh||!AC||muted)return;try{const t=AC.currentTime;tone(420,t,.4,'square',.08);tone(335,t,.4,'square',.08)}catch(e){}}
// ================= MAPA & DESTINO =================
const LM=[{n:'A tua casa',x:BC[3],z:BC[4]+17},{n:'Barbearia (Marquês)',x:BC[2],z:BC[3]+17},{n:'Barbearia (Alvalade)',x:BC[6],z:BC[2]+17},{n:'Loja de roupa (Chiado)',x:BC[3],z:BC[3]+17},{n:'Armaria',x:BC[5],z:BC[3]+17},{n:'Supermercado',x:BC[2],z:BC[5]+17},{n:'Loja de roupa (Mouraria)',x:BC[6],z:BC[4]+17},{n:'Praça do Comércio',x:BC[4],z:BC[8]},{n:'Rossio',x:BC[4],z:BC[6]},{n:'Elevador Sta Justa',x:BC[3],z:BC[6]},{n:'Castelo de S. Jorge',x:BC[6],z:BC[6]},{n:'Marquês de Pombal',x:BC[4],z:BC[3]},{n:'Parque Eduardo VII',x:BC[4],z:BC[2]},{n:'Torre de Belém',x:BC[0],z:BC[8]},{n:'Jerónimos / Padrão',x:BC[1],z:BC[8]},{n:'Ponte 25 de Abril',x:BRIDGE_X,z:330},{n:'Estádio da Luz',x:BC[1],z:BC[1]},{n:'Estádio de Alvalade',x:BC[5],z:BC[1]},{n:'Parque das Nações',x:BC[8],z:BC[4]},{n:'Hospital Sta Maria',x:BC[7],z:BC[3]},{n:'Esquadra PSP',x:BC[1],z:BC[4]},{n:'Monsanto',x:BC[0],z:BC[2]},{n:'Cristo Rei',x:SBX[2]+30,z:SBZ[0]+48},{n:'Cacilhas (ferry)',x:SBX[7]+30,z:SBZ[0]+48},{n:'Miradouro Boca do Vento',x:SBX[4]+30,z:SBZ[0]+30},{n:'Mercado de Almada',x:SBX[5]+30,z:SBZ[4]+48},{n:'Igreja de Almada',x:SBX[1]+30,z:SBZ[3]+36},{n:'Praia da Caparica',x:0,z:1425},{n:'Fim da ponte (Almada)',x:BRIDGE_X,z:800}];
const HC=[0x2b1d12,0x111111,0x5a4326,0xd8b45a,0xb5461f,0xaaaaaa,0x2a62d6,0xe0409a,0x2fae4f];
const hs=(n,price,st)=>({n,price,has:()=>(P.hairStyle||'normal')===st,fn:()=>{P.hairStyle=st;P.g.userData.setHair(st)}}),hc=(n,price,c)=>({n,price,has:()=>P.hairCol===c,fn:()=>{P.hairCol=c;P.g.userData.setHair(null,c)}});
const SHOPS={B:[hs('Corte normal',15,'normal'),hs('Corte rapado',15,'rapado'),hs('Cabelo comprido',25,'comprido'),hs('Crista (moicano)',30,'crista'),hs('Careca',20,'careca'),hc('Cor: castanho escuro',10,HC[0]),hc('Cor: preto',10,HC[1]),hc('Cor: castanho claro',10,HC[2]),hc('Cor: loiro',10,HC[3]),hc('Cor: ruivo',10,HC[4]),hc('Cor: grisalho',10,HC[5]),hc('Cor: azul',12,HC[6]),hc('Cor: rosa',12,HC[7]),hc('Cor: verde',12,HC[8])],
 G:[{n:'Colete anti-bala',price:900,fn:()=>{P.armor=100}},{n:'Kit médico',price:150,fn:()=>{P.hp=100}}],
 M:[{n:'Pastel de nata',price:3,fn:()=>{P.hp=Math.min(100,P.hp+10)}},{n:'Sandes mista',price:8,fn:()=>{P.hp=Math.min(100,P.hp+30)}},{n:'Água',price:2,fn:()=>{P.hp=Math.min(100,P.hp+5)}},{n:'Refeição completa',price:25,fn:()=>{P.hp=100}}]};
const heal=(n,price,hp,full)=>({n,price,fn:()=>{P.hp=full?100:Math.min(100,P.hp+hp)}});
SHOPS.F=[heal('Bica',1,3),heal('Pastel de nata',3,10),heal('Bifana',5,20),heal('Bacalhau à Brás',12,45),heal('Francesinha',14,70)];
SHOPS.P=[heal('Vitaminas',5,15),heal('Compressas',10,25),heal('Kit médico',120,0,true)];
SHOPS.K=[];SHOPS.Z=[heal('Ovos mexidos',0,25),heal('Sandes de queijo',0,15),heal('Bacalhau à Brás caseiro',0,45),heal('Café',0,3)];SHOPS.H=[heal('Pensos e ligaduras',15,30),heal('Consulta e tratamento',50,0,true)];
function renderShop(){const s=curShop;if(!s)return;$('shtitle').textContent=s.name;$('shmoney').textContent='€'+Math.floor(P.money).toLocaleString('pt-PT');let h='';
 if(s.type==='C')OUTFITS.forEach((f,i)=>{const sw='#'+f.shirt.toString(16).padStart(6,'0');const own=OWN[i];h+='<div class="shi"><i style="background:'+sw+'"></i><span>'+f.n+'</span>'+(own?'<button data-a="w'+i+'"'+(P.outfit===i?' disabled':'')+'>'+(P.outfit===i?'Vestido':'Vestir')+'</button>':'<button data-a="b'+i+'"'+(P.money<f.price?' disabled':'')+'>€'+f.price+'</button>')+'</div>'});
 else SHOPS[s.type].forEach((it,i)=>{h+='<div class="shi"><span>'+it.n+'</span><button data-a="i'+i+'"'+(!(it.has&&it.has())&&P.money<it.price?' disabled':'')+'>'+(it.has&&it.has()?'✓ Atual':'€'+it.price)+'</button></div>'});
 $('shlist').innerHTML=h||'<div class="shi"><span>Nada para comprar aqui.</span></div>'}
function openShop(s){curShop=s;shopOpen=true;$('shrob').style.display=s.type==='Z'?'none':'';if(inShop&&!seated&&s.type!=='Z')clerkSay(s.type==='B'?'Barbeiro':'Vendedor',({C:'Boa tarde! Procura alguma coisa em especial?',G:'Olá, ó amigo. Precisa de proteção?',M:'Boa tarde, o que vai ser?',B:'Ó gajo, o que queres hoje?',F:'Boa tarde! O que vai ser?',P:'Boa tarde, em que posso ajudar?',K:'Bom dia, deseja alguma coisa?',H:'Boa tarde, o que se passa?'})[s.type]);$('shop').style.display='flex';try{document.exitPointerLock()}catch(e){}renderShop()}
function closeShop(){shopOpen=false;$('shop').style.display='none';if(inShop&&seated)standUp()}
$('shlist').addEventListener('click',e=>{const b=e.target.closest('button');if(!b||!curShop)return;const a=b.dataset.a,i=+a.slice(1);
 if(a[0]==='b'){const f=OUTFITS[i];if(P.money>=f.price){P.money-=f.price;OWN[i]=true;EV.bought++;wear(i);toast('Compraste: '+f.n,1800);subtitle('Vendedor','Fica-lhe muito bem!');mumble(20,1.1,1)}}
 else if(a[0]==='w')wear(i);
 else if(a[0]==='i'){const it=SHOPS[curShop.type][i];if(it.has&&it.has()){toast('Pá, já tens este cabelo!',2200);clerkSay('Barbeiro','Pá, já tens este cabelo! Escolhe outra coisa.');return}if(P.money>=it.price){P.money-=it.price;it.fn();if(curShop.type==='B')EV.hair++;toast(it.n+' — feito',1500);if(curShop.type==='B')clerkSay('Barbeiro',pick(['Pronto, ficou um brinquedo!','Isso é que é estilo, ó pá!','Está um mimo, vais arrasar!']));else if(curShop.type==='Z')playerSay(pick(['Hmm, que bom!','Cozinho bem, não cozinho?']));else clerkSay('Vendedor','Obrigado, volte sempre!')}}
 renderShop()});
$('shx').addEventListener('click',closeShop);
$('shrob').addEventListener('click',()=>{const s=curShop;if(!s)return;if(P.wi<0){toast('Precisas de uma arma equipada!',2200);return}if(s.cool>0){toast('Esta loja já foi assaltada. Volta mais tarde.',2200);return}
 closeShop();if(inShop)exitShop();s.cool=150;let m=0,ex='';if(s.type==='C'){m=Math.floor(rnd(800,2500));const free=OUTFITS.map((f,i)=>i).filter(i=>!OWN[i]);if(free.length){const k=pick(free);OWN[k]=true;ex=' + roupa: '+OUTFITS[k].n}}else if(s.type==='G'){m=Math.floor(rnd(3000,8000));P.armor=100;ex=' + colete'}else if(s.type==='K'){m=Math.floor(rnd(25000,60000));setHeat(Math.max(heat,100))}else if(s.type==='H')m=Math.floor(rnd(100,500));else m=Math.floor(rnd(200,900));
 P.money+=m;crime(60);lastKnown={x:P.x,z:P.z,set:1};playerSay('Passa o dinheiro todo!');setTimeout(()=>{subtitle('Caixa','Não me faça mal, leve tudo!');mumble(24,1.2,1)},900);toast('Assalto à loja: +€'+m.toLocaleString('pt-PT')+ex+'. Foge!',3500)});
const FOODS=[{n:'Francesinha',emoji:'🥪',price:14,hp:70},{n:'Bacalhau à Brás',emoji:'🐟',price:12,hp:45},{n:'Pastel de nata',emoji:'🥧',price:3,hp:10},{n:'Bifana',emoji:'🍖',price:5,hp:20}];
const orders=[];
function phoneItems(){const a=[];FOODS.forEach((f,i)=>a.push({id:'f'+i,txt:f.emoji+' Pedir '+f.n,price:f.price}));
 a.push({id:'mp',txt:'🗺 Abrir mapa (marcar destino)',price:0});a.push({id:'m',txt:'🔧 Chamar mecânico (arranja o carro)',price:150});a.push({id:'c',txt:'🚗 Mandar trazer um carro',price:300});a.push({id:'t',txt:'🚕 Táxi até ao marcador do mapa',price:40});return a}
function renderPhone(){$('phmoney').textContent='€'+Math.floor(P.money).toLocaleString('pt-PT')+(orders.length?'  ·  '+orders.length+' pedido(s) a caminho':'');
 $('phlist').innerHTML=phoneItems().map(it=>'<div class="shi"><span>'+it.txt+'</span><button data-a="'+it.id+'"'+(P.money<it.price?' disabled':'')+'>€'+it.price+'</button></div>').join('')}
function openPhone(){phoneOpen=true;$('phone').style.display='flex';try{document.exitPointerLock()}catch(e){}renderPhone()}
function closePhone(){phoneOpen=false;$('phone').style.display='none'}
$('phx').addEventListener('click',closePhone);$('mm').addEventListener('click',()=>{if(state==='play'&&!mapOpen&&!shopOpen&&!phoneOpen)toggleMap()});$('phxx').addEventListener('click',closePhone);$('shxx').addEventListener('click',closeShop);
function callSay(who,me,them){playerSay(me);setTimeout(()=>{subtitle(who,them);mumble(them.length,1.1,1)},1400)}
$('phlist').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;const id=b.dataset.a,it=phoneItems().find(o=>o.id===id);if(!it||P.money<it.price)return;
 if(id==='mp'){closePhone();toggleMap();return}
 if(id[0]==='f'){const f=FOODS[+id.slice(1)];P.money-=it.price;orders.push({kind:'food',f,t:rnd(12,20)});callSay('Restaurante','Boa noite, queria uma '+f.n+', por favor.','Já vai a caminho, são uns minutos!');toast('Pedido feito: '+f.n+'. A entrega vem ter contigo.',2800)}
 else if(id==='c'){P.money-=it.price;orders.push({kind:'car',t:10});callSay('Serviço de carros','Preciso de um carro aqui, depressa.','Está a caminho, aguarde dez segundos.');toast('Carro a caminho (~10 s)',2500)}
 else if(id==='m'){const v=P.veh||nearestVeh(10);if(!v){toast('Entra num carro ou fica perto de um!',2200);return}P.money-=it.price;callSay('Mecânico','Preciso de arranjar o carro.','Deixe comigo, já está como novo!');v.hp=v.cls==='cop'?160:120;if(v.burning)v.burning=false;toast('Carro arranjado!',2000)}
 else if(id==='t'){if(!WP.active){toast('Marca primeiro um destino no mapa (N)',2400);return}if(P.veh){toast('Sai do carro para chamar táxi',2200);return}P.money-=it.price;closePhone();P.x=WP.x;P.z=WP.z;callSay('Taxista','Leve-me ali, por favor.','Chegámos! São quarenta euros.');toast('Táxi: chegaste ao destino',2200)}
 renderPhone()});
function phoneTick(dt){if(state!=='play')return;for(let i=orders.length-1;i>=0;i--){const o=orders[i];
  if(!o.mesh){o.t-=dt;if(o.t>0)continue;const q={x:P.x+5,z:P.z+2};try{pushOut(q,2.5)}catch(e){}
   if(o.kind==='car'){const v=newVeh('idle','car',pick(CARCOLS),q.x,q.z,P.ang||0);v.g.position.set(q.x,H(q.x,q.z),q.z);orders.splice(i,1);toast('O teu carro chegou!',2500);subtitle('Serviço de carros','Entrega feita. Boa viagem!');mumble(20,1.1,1);continue}
   const m=new T.Mesh(boxG,new T.MeshStandardMaterial({color:0xffa030,emissive:0xff7a10,emissiveIntensity:.8}));m.scale.set(.6,.5,.4);m.position.set(q.x,.6,q.z);scene.add(m);
   const bm=new T.Mesh(new T.CylinderGeometry(.9,.9,12,14,1,true),new T.MeshBasicMaterial({color:0xffa030,transparent:true,opacity:.22,depthWrite:false,side:T.DoubleSide}));bm.position.set(q.x,6,q.z);scene.add(bm);
   o.mesh=m;o.bm=bm;o.x=q.x;o.z=q.z;toast('A tua '+o.f.n+' chegou! Apanha o saco laranja.',3200);subtitle('Estafeta','A sua encomenda está aqui!');mumble(22,1,0);continue}
  o.mesh.rotation.y+=dt*2;o.mesh.position.y=.7+Math.sin(time*3)*.12;const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;
  if(Math.hypot(px-o.x,pz-o.z)<2.6){P.hp=Math.min(100,P.hp+o.f.hp);scene.remove(o.mesh);scene.remove(o.bm);orders.splice(i,1);toast(o.f.n+' — saúde +'+o.f.hp,2200);playerSay(pick(['Que bom cheirinho!','Estava mesmo a precisar!','Hmm, delícia!']))}}}

// ================= INTERIORES =================
const IY=500,ints={},ip={x:0,z:0},ixit={x:0,z:0,ang:0},IOX={C:0,G:40,M:80,B:120,F:160,P:200,K:240,H:280,Z:320};
function imat(c,r){const m=mats0(c,r===undefined?.8:r);m.emissive=new T.Color(c);m.emissiveIntensity=.45;return m}
function ibox(grp,ox,w,h,d,m,x,y,z){const o=new T.Mesh(boxG,m);o.scale.set(w,h,d);o.position.set(ox+x,IY+y,z);grp.add(o);return o}
function clerkSay(who,txt){subtitle(who,txt);speak(txt,1.1,1,1)}
function withFade(fn){if(busyFade)return;busyFade=true;const f=$('fade');f.style.opacity=1;setTimeout(()=>{try{fn()}catch(e){showErr('Erro na loja: '+(e&&e.message))}f.style.opacity=0;busyFade=false},330)}
function buildInt(type){if(ints[type])return ints[type];const ox=IOX[type],grp=new T.Group(),blocks=[],spots=[];scene.add(grp);
 const wallC={C:0xd9c4e6,G:0xbfbfc6,M:0xdfe8d8,B:0xcfd9ee,F:0xe8d8b8,P:0xeef3f5,K:0xd8cfae,H:0xe8f2f6,Z:0xf0e6d2}[type],floorC={C:0x8a6a9a,G:0x55555c,M:0xc9c2a8,B:0x3a4a6a,F:0x7a5a3a,P:0xdfe6ea,K:0xe8e4da,H:0xb9d6e4,Z:0x9a7a52}[type];
 const wall=imat(wallC),floor=imat(floorC,.5),ceil=imat(0xf2f2f2),wood=imat(0x7a5233),dark=imat(0x222226,.5),glassM=imat(0x9fd0ff,.1),cols=[0xd0102a,0x0a7a3a,0x2e6fb8,0xf2c94c,0x15151a,0xf08a24,0xe0409a,0xffffff];
 ibox(grp,ox,14,.2,12,floor,0,-.1,0);ibox(grp,ox,14,.2,12,ceil,0,4.3,0);
 ibox(grp,ox,14.4,4.4,.2,wall,0,2.1,-6.1);ibox(grp,ox,14.4,4.4,.2,wall,0,2.1,6.1);ibox(grp,ox,.2,4.4,12.4,wall,-7.1,2.1,0);ibox(grp,ox,.2,4.4,12.4,wall,7.1,2.1,0);
 for(let k=-6;k<=6;k+=2)ibox(grp,ox,.08,.02,12,imat(0x000000,.9),k,.01,0);
 ibox(grp,ox,2.2,2.4,.1,imat(0x66b0ff,.2),0,1.2,5.92);const sg=sign('SAÍDA','#1f7a3a','#ffffff',2,.5,ox,IY+2.9,5.88,PI);grp.add(sg);
 const mk=new T.Mesh(new T.CylinderGeometry(1,1,.06,20),new T.MeshBasicMaterial({color:0x44ff88}));mk.position.set(ox,IY+.05,4.9);grp.add(mk);
 function person(o,x,z,ry){const p=makePerson(o);p.position.set(ox+x,IY,z);p.rotation.y=ry;grp.add(p);return p}
 const cnt=(x,z,w,top)=>{ibox(grp,ox,w,1,1.2,wood,x,.5,z);ibox(grp,ox,w+.2,.1,1.4,top||dark,x,1.05,z);blocks.push([ox+x-w/2-.3,ox+x+w/2+.3,z-.9,z+.9])};
 let clerk=null;
 if(type==='C'){for(let r=0;r<3;r++){const rx=-4+r*4;ibox(grp,ox,2.6,.08,.08,dark,rx,1.8,-5.4);for(let k=0;k<8;k++)ibox(grp,ox,.22,.9,.12,imat(cols[(k+r*3)%8],.9),rx-1.1+k*.31,1.3,-5.4)}
  for(let r=0;r<2;r++){const rz=-3+r*3.4;ibox(grp,ox,.08,.08,2.6,dark,-6.4,1.8,rz);for(let k=0;k<8;k++)ibox(grp,ox,.12,.9,.22,imat(cols[(k*3+r)%8],.9),-6.4,1.3,rz-1.1+k*.31)}
  ibox(grp,ox,.1,2.4,2,imat(0xaee0ff,.05),6.95,1.5,1);
  [[6,-1.6,2.8],[8,-3.4,.2]].forEach(m=>{const mq=person(OUTFITS[m[0]],m[1],m[2],0);mq.userData.setOutfit(OUTFITS[m[0]])});
  cnt(3,-3.3,4);clerk=person({shirt:0x111114,pants:0x222226,skin:0xe0ac84,hair:0x2b1d12,tie:0xb01020},3,-4.5,0);spots.push({x:ox+3,z:-1.7,r:2.6,txt:'E — Falar com o vendedor',kind:'shop'})}
 else if(type==='G'){ibox(grp,ox,13,2.4,.2,dark,0,2,-5.85);for(let k=0;k<8;k++){ibox(grp,ox,.95,.14,.14,imat(0x444448,.4),-5.2+k*1.5,2.5,-5.7);ibox(grp,ox,.14,.4,.14,wood,-5.6+k*1.5,2.3,-5.7);ibox(grp,ox,.7,.12,.12,imat(0x666670,.4),-5.2+k*1.5,1.8,-5.7)}
  ibox(grp,ox,2,1.2,2,imat(0x3a4a2a,.9),-5,.6,2);ibox(grp,ox,1.6,1,1.6,imat(0x3a4a2a,.9),-3.2,.5,3.4);
  ibox(grp,ox,4,1,1.2,glassM,3,.5,-3.3);ibox(grp,ox,4.2,.1,1.4,dark,3,1.05,-3.3);blocks.push([ox+.7,ox+5.3,-4.2,-2.4]);blocks.push([ox-6.2,ox-3.8,.9,3.1]);
  clerk=person({shirt:0x3a4a2a,pants:0x222226,skin:0xc68863,hair:0x111111,hat:0x3a4a2a},3,-4.5,0);spots.push({x:ox+3,z:-1.7,r:2.6,txt:'E — Falar com o armeiro',kind:'shop'})}
 else if(type==='M'){for(const sx of[-4.8,-1.8]){ibox(grp,ox,.6,2,4.4,imat(0xb0b0b8,.5),sx,1,-1.5);blocks.push([ox+sx-.5,ox+sx+.5,-3.9,.9]);for(let lv=0;lv<4;lv++)for(let k=0;k<9;k++){ibox(grp,ox,.14,.3,.3,imat(cols[(k+lv)%8],.9),sx+.38,.35+lv*.45,-3.4+k*.5);ibox(grp,ox,.14,.3,.3,imat(cols[(k*2+lv)%8],.9),sx-.38,.35+lv*.45,-3.4+k*.5)}}
  ibox(grp,ox,1,2.2,3,imat(0xdfeaf0,.2),6.4,1.1,2);ibox(grp,ox,.1,2,2.6,imat(0x88b8d8,.1),5.88,1.1,2);blocks.push([ox+5.7,ox+7,.4,3.6]);
  cnt(3.6,-3,3.6);clerk=person({shirt:0x1f6b3a,pants:0x222226,skin:0x8d5a3b,hair:0x111111,short:true},3.6,-4.2,0);spots.push({x:ox+3.6,z:-1.4,r:2.6,txt:'E — Falar com o caixa',kind:'shop'})}
 else if(type==='F'){cnt(3.5,-3.4,5);ibox(grp,ox,3.6,.9,.1,glassM,4,1.1,-2.8);for(let k=0;k<6;k++)ibox(grp,ox,.35,.18,.35,imat(0xe8b45a,.7),2.4+k*.5,1.25,-3.4);
  for(const tp of[[-4,-.5],[-4,2.6],[-.5,2.4],[0,-.8]]){const tx=tp[0],tz=tp[1];ibox(grp,ox,1.1,.08,1.1,wood,tx,.75,tz);ibox(grp,ox,.12,.75,.12,dark,tx,.38,tz);ibox(grp,ox,.5,.06,.5,imat(0x7a1f1f,.6),tx-.9,.45,tz);ibox(grp,ox,.5,.06,.5,imat(0x7a1f1f,.6),tx+.9,.45,tz);blocks.push([ox+tx-.6,ox+tx+.6,tz-.6,tz+.6])}
  ibox(grp,ox,3,.1,.5,imat(0x3a2a1c,.7),-4,2.3,-5.8);for(let k=0;k<10;k++)ibox(grp,ox,.15,.45,.15,imat(cols[k%8],.4),-5.3+k*.28,2.6,-5.75);
  clerk=person({shirt:0xf2f2f2,pants:0x222226,skin:0xe0ac84,hair:0x3a2a1c,hat:0xf2f2f2},3.5,-4.6,0);spots.push({x:ox+3.5,z:-1.7,r:2.6,txt:'E — Pedir ao balcão',kind:'shop'})}
 else if(type==='P'){for(const sx of[-5,-2]){ibox(grp,ox,.5,2.2,5,imat(0xe6ecef,.5),sx,1.1,-1.2);blocks.push([ox+sx-.5,ox+sx+.5,-3.8,1.4]);for(let lv=0;lv<4;lv++)for(let k=0;k<9;k++){ibox(grp,ox,.14,.28,.22,imat(cols[(k+lv)%8],.7),sx+.32,.4+lv*.5,-3.5+k*.5);ibox(grp,ox,.14,.28,.22,imat(cols[(k*2+lv)%8],.7),sx-.32,.4+lv*.5,-3.5+k*.5)}}
  ibox(grp,ox,3.4,.9,.12,imat(0x1fa84a,.3),0,3.2,-5.9);ibox(grp,ox,.9,.3,.14,imat(0xffffff,.3),0,3.2,-5.88);ibox(grp,ox,.3,.9,.14,imat(0xffffff,.3),0,3.2,-5.88);
  cnt(3.5,-3.2,4);clerk=person({shirt:0xffffff,pants:0x333338,skin:0xe0ac84,hair:0x2b1d12},3.5,-4.4,0);spots.push({x:ox+3.5,z:-1.6,r:2.6,txt:'E — Falar com a farmacêutica',kind:'shop'})}
 else if(type==='K'){const sk=[0xe0ac84,0xc68863,0xf1c9a5];[-4,0,4].forEach((tx,i)=>{cnt(tx,-3.4,2.6,glassM);ibox(grp,ox,2.6,.9,.1,glassM,tx,1.6,-2.8);const p=person({shirt:0x1c2f5c,pants:0x1c2f5c,skin:sk[i],hair:0x222222,tie:0xd0102a},tx,-4.5,0);if(i===1)clerk=p});
  const vault=new T.Mesh(new T.CylinderGeometry(1.5,1.5,.4,28),imat(0x8a8e96,.2));vault.rotation.x=PI/2;vault.position.set(ox,IY+1.9,-5.7);grp.add(vault);ibox(grp,ox,.2,1.4,.2,imat(0xd0b040,.3),0,1.9,-5.45);ibox(grp,ox,1.4,.2,.2,imat(0xd0b040,.3),0,1.9,-5.45);
  for(const rx of[-2,2])for(let k=0;k<3;k++)ibox(grp,ox,.08,.9,.08,imat(0x7a1f1f,.5),rx+k*.6,.45,1.2);spots.push({x:ox,z:-1.7,r:4.5,txt:'E — Falar com o caixa',kind:'shop'})}
 else if(type==='H'){cnt(3,-3.4,4,imat(0xffffff,.4));for(let k=0;k<3;k++){const bz=-3+k*3.2;ibox(grp,ox,1,.5,2.2,imat(0xf2f2f2,.6),-5.8,.45,bz);ibox(grp,ox,1,.14,2.2,imat(0x5aa0d8,.7),-5.8,.78,bz);ibox(grp,ox,.1,2.2,2.6,imat(0xbfe0ee,.8),-4.9,1.4,bz);blocks.push([ox-6.4,ox-4.8,bz-1.2,bz+1.2])}
  ibox(grp,ox,1.6,.5,.1,imat(0xd11a2a,.4),0,3.2,-5.9);ibox(grp,ox,.5,1.6,.1,imat(0xd11a2a,.4),0,3.2,-5.9);
  clerk=person({shirt:0x5aa0d8,pants:0x5aa0d8,skin:0xc68863,hair:0x111111},3,-4.5,0);spots.push({x:ox+3,z:-1.7,r:2.6,txt:'E — Falar com a enfermeira',kind:'shop'})}
 else if(type==='Z'){const white=imat(0xf4f4f4,.4),steel=imat(0xb8bcc4,.3);
  ibox(grp,ox,2.2,.5,2.8,wood,-4.5,.25,-4.6);ibox(grp,ox,2.1,.25,2.7,white,-4.5,.62,-4.6);ibox(grp,ox,.8,.15,.5,white,-4.5,.8,-5.6);ibox(grp,ox,2.1,.12,1.5,imat(0x2e6fb8,.8),-4.5,.78,-4.0);blocks.push([ox-5.7,ox-3.3,-6,-3.1]);
  ibox(grp,ox,3,.02,2.4,imat(0xa83a3a,.9),-3.5,.02,-1.8);ibox(grp,ox,.9,2.4,2.2,wood,-6.5,1.2,-1.0);blocks.push([ox-7,ox-6,-2.2,.2]);ibox(grp,ox,.5,.5,.5,wood,-3.2,.25,-5.6);ibox(grp,ox,.25,.35,.25,imat(0xffe9a0,.3),-3.2,.68,-5.6);
  ibox(grp,ox,.2,3.6,1.8,wall,-3.4,1.8,2.3);ibox(grp,ox,.2,3.6,1.2,wall,-3.4,1.8,5.4);ibox(grp,ox,3.6,3.6,.2,wall,-5.2,1.8,1.4);blocks.push([ox-3.55,ox-3.25,1.3,3.2],[ox-3.55,ox-3.25,4.8,6.1],[ox-7,ox-3.4,1.3,1.5]);
  ibox(grp,ox,3.6,.02,4.6,imat(0xbfe0ee,.4),-5.2,.02,3.7);ibox(grp,ox,.6,.4,.8,white,-6.4,.2,5.4);ibox(grp,ox,.6,.6,.25,white,-6.4,.7,5.75);ibox(grp,ox,.7,.9,.5,white,-4.6,.45,5.7);ibox(grp,ox,.7,.9,.06,imat(0xaee0ff,.05),-4.6,1.6,5.95);
  ibox(grp,ox,1.4,.1,1.4,white,-6.2,.05,2.4);ibox(grp,ox,1.4,2.2,.06,glassM,-6.2,1.1,3.15);ibox(grp,ox,.25,.1,.25,dark,-6.85,2.2,2.4);
  ibox(grp,ox,5,1,.9,wood,3.5,.5,-5.4);ibox(grp,ox,5.2,.1,1,dark,3.5,1.05,-5.4);ibox(grp,ox,.5,.04,.5,dark,2.5,1.12,-5.4);ibox(grp,ox,.5,.04,.5,dark,3.2,1.12,-5.4);ibox(grp,ox,1.2,.3,.7,steel,2.8,2.6,-5.6);ibox(grp,ox,1,2.1,.9,imat(0xdfeaf0,.2),6.2,1.05,-5.3);blocks.push([ox+.8,ox+6.8,-6,-4.8]);
  ibox(grp,ox,1.6,.08,1.1,wood,3.5,.75,-1.5);for(const lx of[-.7,.7])for(const lz of[-.45,.45])ibox(grp,ox,.08,.75,.08,dark,3.5+lx,.38,-1.5+lz);ibox(grp,ox,.5,.5,.5,wood,2.4,.25,-1.5);ibox(grp,ox,.5,.5,.5,wood,4.6,.25,-1.5);blocks.push([ox+2.5,ox+4.5,-2.2,-.8]);
  ibox(grp,ox,1,.5,2.6,imat(0x5a4a8a,.8),4.8,.3,2.6);ibox(grp,ox,.25,.9,2.6,imat(0x5a4a8a,.8),5.4,.7,2.6);ibox(grp,ox,.1,1.1,2,dark,6.9,1.5,2.6);blocks.push([ox+4.2,ox+6,1.2,4]);
  spots.push({x:ox-4.5,z:-2.6,r:2.2,txt:'E — Dormir na cama',kind:'bed'},{x:ox-5.4,z:-.3,r:1.7,txt:'E — Abrir o guarda-fatos',kind:'wardrobe'},{x:ox-6.1,z:2.9,r:1.3,txt:'E — Tomar duche',kind:'shower'},{x:ox-5.8,z:4.9,r:1.2,txt:'E — Casa de banho',kind:'toilet'},{x:ox+3.8,z:-3.6,r:3.4,txt:'E — Cozinha: comer algo',kind:'shop'})}
 else{for(const cz of[-1.5,2]){const x=-4;ibox(grp,ox,.9,.5,.9,dark,x,.25,cz);ibox(grp,ox,.9,.14,.9,imat(0x7a1f1f,.5),x,.6,cz);ibox(grp,ox,.14,.95,.9,imat(0x7a1f1f,.5),x+.45,1.1,cz);ibox(grp,ox,.5,.08,.7,dark,x-.2,.2,cz);ibox(grp,ox,.1,1.9,2.2,imat(0xaee0ff,.05),-6.95,1.8,cz);blocks.push([ox-4.6,ox-3.3,cz-.9,cz+.9])}
  ibox(grp,ox,1.4,.5,3.6,imat(0x2a2a30,.8),5.8,.25,1);ibox(grp,ox,.3,.9,3.6,imat(0x2a2a30,.8),6.5,.8,1);blocks.push([ox+5,ox+7,-.9,2.9]);
  ibox(grp,ox,2.4,.15,1,wood,0,1.4,-5.7);for(let k=0;k<6;k++)ibox(grp,ox,.14,.4,.14,imat(cols[k],.7),-.9+k*.35,1.65,-5.7);
  clerk=person({shirt:0xf2f2f2,pants:0x222226,skin:0xe0ac84,hair:0x111111,tie:0x101014},-1.8,-2.6,-PI/2);spots.push({x:ox-3.4,z:-1.5,r:1.7,txt:'E — Sentar na cadeira',kind:'chair'})}
 spots.push({x:ox,z:5.4,r:1.8,txt:'E — Sair da loja',kind:'door'});
 grp.visible=false;return ints[type]={grp,ox,blocks,spots,clerk,type,near:null}}
function enterShop(s){if(P.veh)return;if(stars>=3){toast('A polícia está em cima de ti! Não podes entrar.',2200);return}
 withFade(()=>{const I=buildInt(s.type);I.grp.visible=true;inShop=s;curShop=s;EV.enter[s.type]=(EV.enter[s.type]||0)+1;EV.enter[s.name]=(EV.enter[s.name]||0)+1;seated=false;ixit.x=P.x;ixit.z=P.z;ixit.ang=P.ang;ip.x=I.ox;ip.z=4.3;iAng=PI;gun.visible=false;P.g.visible=true;P.g.userData.sit=false;P.g.position.set(ip.x,IY,ip.z);P.g.rotation.y=iAng;
  $('prompt').style.display='none';if(s.type==='Z')toast('Casa doce casa 🏠',1800);else clerkSay(s.type==='B'?'Barbeiro':s.type==='G'?'Armeiro':s.type==='M'?'Caixa':'Vendedor',pick(['Boa tarde! Entre à vontade.','Olá, bem-vindo!','Boas! Fique à vontade.']))})}
function exitShop(){const s=inShop;if(!s)return;withFade(()=>{const I=ints[s.type];if(seated){seated=false}P.g.userData.sit=false;I.grp.visible=false;inShop=null;P.x=s.x;P.z=s.exz!==undefined?s.exz:s.z+3;P.ang=ixit.ang+PI;P.y=0;P.vy=0;P.g.position.set(P.x,H(P.x,P.z),P.z);P.g.rotation.y=P.ang;if(P.wi>=0)setWeapon(P.wi);$('prompt').style.display='none';if(s.type!=='Z')subtitle(s.type==='B'?'Barbeiro':'Vendedor','Obrigado! Volte sempre!')})}
function sitDown(){const I=ints.B;seated=true;ip.x=I.ox-3.9;ip.z=-1.5;iAng=-PI/2;const u=P.g.userData;u.sit=true;u.lp.rotation.x=u.rp.rotation.x=-1.5;u.la.rotation.x=u.ra.rotation.x=-.4;P.g.position.set(ip.x,IY-.28,ip.z);P.g.rotation.y=iAng;
 $('prompt').style.display='none';clerkSay('Barbeiro','Ó gajo, o que queres hoje?');setTimeout(()=>{if(seated&&inShop&&!shopOpen)openShop(inShop)},1700)}
function standUp(){const I=ints.B;seated=false;const u=P.g.userData;u.sit=false;ip.x=I.ox-2.5;ip.z=-3.2;iAng=PI;u.lp.rotation.x=u.rp.rotation.x=0;P.g.position.set(ip.x,IY,ip.z);P.g.rotation.y=iAng;clerkSay('Barbeiro','Pronto, ficaste um brinquedo! Volta sempre.')}
function interiorE(){const I=inShop&&ints[inShop.type];if(!I||!I.near||busyFade)return;const k=I.near.kind;if(k==='door')exitShop();else if(k==='chair')sitDown();else if(k==='bed')sleepBed();else if(k==='wardrobe')cycleOutfit();
 else if(k==='shower'){P.hp=Math.min(100,P.hp+10);playerSay(pick(['Que bom, um duche quente!','Isto sabe mesmo bem.']));toast('Tomaste um duche (+10 saúde)',1800)}
 else if(k==='toilet'){playerSay(pick(['Ahh, já precisava.','Ufa, que alívio.']));toast('🚽',1200)}
 else openShop(inShop)}
function interiorTick(dt){const I=ints[inShop.type];if(!I)return;if(SL){sleepTick(dt,I);return}const frozen=shopOpen||phoneOpen||mapOpen||seated;const u=P.g.userData;
 if(!frozen&&!busyFade){const mx=(keys.KeyD?1:0)-(keys.KeyA?1:0),mz=(keys.KeyS?1:0)-(keys.KeyW?1:0),l=Math.hypot(mx,mz);let moving=false;
  if(l>0){const sp=(keys.ShiftLeft||keys.ShiftRight)?5.2:3.2;ip.x+=mx/l*sp*dt;ip.z+=mz/l*sp*dt;moving=true;P.walkT+=dt*sp*1.8;iAng+=wrap(Math.atan2(mx/l,mz/l)-iAng)*Math.min(1,dt*12)}
  ip.x=clamp(ip.x,I.ox-6.4,I.ox+6.4);ip.z=clamp(ip.z,-5.4,5.5);
  for(const b of I.blocks)if(ip.x>b[0]&&ip.x<b[1]&&ip.z>b[2]&&ip.z<b[3]){const dl=ip.x-b[0],dr=b[1]-ip.x,dtp=ip.z-b[2],db=b[3]-ip.z,m=Math.min(dl,dr,dtp,db);if(m===dl)ip.x=b[0];else if(m===dr)ip.x=b[1];else if(m===dtp)ip.z=b[2];else ip.z=b[3]}
  const sw=moving?Math.sin(P.walkT)*.75:0;u.lp.rotation.x=sw;u.rp.rotation.x=-sw;u.la.rotation.x=-sw;u.ra.rotation.x=sw;P.g.position.set(ip.x,IY,ip.z);P.g.rotation.y=iAng}
 if(I.type==='B'&&I.clerk){const cu=I.clerk.userData;cu.ra.rotation.x=seated?-1.2+Math.sin(performance.now()/180)*.35:0;cu.la.rotation.x=seated?-.6:0}
 I.near=null;if(!frozen)for(const sp of I.spots)if(Math.hypot(ip.x-sp.x,ip.z-sp.z)<sp.r){I.near=sp;break}
 const pe=$('prompt');if(I.near&&!busyFade){pe.style.display='block';pe.textContent=I.near.txt}else pe.style.display='none';
 camera.position.set(ip.x,IY+2.5,Math.min(ip.z+4,5.7));camera.lookAt(ip.x,IY+1.1,ip.z);if(camera.fov!==60){camera.fov=60;camera.updateProjectionMatrix()}sky.position.copy(camera.position)}
const WP={active:false,x:0,z:0};
const wpb=new T.Mesh(new T.CylinderGeometry(2,2,.15,24),new T.MeshBasicMaterial({color:0xff4de8}));
const wbeam=new T.Mesh(new T.CylinderGeometry(1.5,1.5,60,16,1,true),new T.MeshBasicMaterial({color:0xff4de8,transparent:true,opacity:.25,depthWrite:false,side:T.DoubleSide}));wbeam.position.y=30;wpb.add(wbeam);wpb.visible=false;scene.add(wpb);
function setWaypoint(x,z,label){x=clamp(x,-338,338);z=z>560?clamp(z,790,1448):clamp(z,-338,338);WP.active=true;WP.x=x;WP.z=z;wpb.position.set(x,H(x,z)+.1,z);wpb.visible=true;toast('📍 Destino marcado'+(label?': '+label:''),1800)}
function clearWaypoint(){WP.active=false;wpb.visible=false}
let mapOpen=false,mapT=0,hsC=null,mapZO=0;
function ensureShade(){if(hsC)return;hsC=document.createElement('canvas');const n=256;hsC.width=hsC.height=n;const x=hsC.getContext('2d'),im=x.createImageData(n,n),st=700/n;
 for(let j=0;j<n;j++)for(let i=0;i<n;i++){const wx=-350+i*st,wz=-350+j*st;const gx=H(wx+3,wz)-H(wx-3,wz),gz=H(wx,wz+3)-H(wx,wz-3);const sh=clamp(.62+(-gx-gz)*.045,.15,1.05),o=(j*n+i)*4;const v=Math.min(255,sh*255);im.data[o]=im.data[o+1]=im.data[o+2]=v;im.data[o+3]=255}
 x.putImageData(im,0,0)}
function drawMap(){ensureShade();const c=$('bigmap'),x=c.getContext('2d'),W=c.width,k=W/700,m=v=>(v+350)*k;
 if(mapZO){x.fillStyle='rgba(40,100,150,1)';x.fillRect(0,0,W,W)}x.globalCompositeOperation='source-over';x.globalAlpha=1;x.drawImage(mapZO?gc2:gc,0,0,W,W);x.globalCompositeOperation='multiply';x.globalAlpha=.85;x.drawImage(hsC,0,0,W,W);x.globalCompositeOperation='source-over';x.globalAlpha=1;
 if(!mapZO){x.fillStyle='rgba(40,100,150,.9)';x.fillRect(0,m(341),W,W-m(341))}
 x.save();x.translate(0,-mapZO*k);
 x.font='bold 12px Arial';x.textAlign='center';for(const l of LM){if((l.z>560)!==(mapZO>0))continue;const tw=x.measureText(l.n).width+8;x.fillStyle='rgba(0,0,0,.62)';x.fillRect(m(l.x)-tw/2,m(l.z)-9,tw,15);x.fillStyle='#fff';x.fillText(l.n,m(l.x),m(l.z)+2)}
 for(const sh of shops){x.fillStyle=sh.col;x.fillRect(m(sh.x)-4,m(sh.z)-4,8,8);x.strokeStyle='#000';x.lineWidth=1;x.strokeRect(m(sh.x)-4,m(sh.z)-4,8,8)}
 for(const b of banks)if(b.cool<=0){x.fillStyle='#44ff88';x.beginPath();x.arc(m(b.x),m(b.z),5,0,PI*2);x.fill();x.strokeStyle='#000';x.lineWidth=1;x.stroke()}
 const mt=M.state==='active'?M.dest:(M.cd<=0?M.pt:null);if(mt){const sx=m(mt.x),sy=m(mt.z);x.fillStyle='#ffd22e';x.strokeStyle='#000';x.beginPath();x.moveTo(sx,sy-9);x.lineTo(sx+7,sy);x.lineTo(sx,sy+9);x.lineTo(sx-7,sy);x.closePath();x.fill();x.stroke()}
 for(const v of vehicles)if(v.cls==='cop'&&v.ctl==='cop'){x.fillStyle='#ff3030';x.beginPath();x.arc(m(v.x),m(v.z),4,0,PI*2);x.fill()}
 if(WP.active){const sx=m(WP.x),sy=m(WP.z);x.fillStyle='#ff4de8';x.strokeStyle='#000';x.lineWidth=2;x.beginPath();x.arc(sx,sy-10,8,0,PI*2);x.fill();x.stroke();x.beginPath();x.moveTo(sx-5,sy-5);x.lineTo(sx,sy+2);x.lineTo(sx+5,sy-5);x.fill()}
 const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;x.save();x.translate(m(px),m(pz));x.rotate(PI-(P.veh?P.veh.h:P.ang));x.fillStyle='#fff';x.strokeStyle='#000';x.lineWidth=2;x.beginPath();x.moveTo(0,-11);x.lineTo(8,9);x.lineTo(0,4);x.lineTo(-8,9);x.closePath();x.fill();x.stroke();x.restore();x.restore()}
function toggleMap(){if(state!=='play'&&!mapOpen)return;mapOpen=!mapOpen;$('mapov').style.display=mapOpen?'flex':'none';if(mapOpen){mapZO=(P.veh?P.veh.z:P.z)>560?1120:0;try{document.exitPointerLock()}catch(e){}for(const k in keys)keys[k]=false;mouseL=mouseR=false;drawMap()}}
(function(){const c=$('bigmap');c.addEventListener('click',e=>{const r=c.getBoundingClientRect();setWaypoint(((e.clientX-r.left)/r.width)*700-350,((e.clientY-r.top)/r.height)*700-350+mapZO);drawMap()});
 $('mapx').addEventListener('click',()=>{if(mapOpen)toggleMap()});$('mapclr').addEventListener('click',()=>{clearWaypoint();drawMap()});
 for(const l of LM){const b=document.createElement('button');b.textContent='📍 '+l.n;b.addEventListener('click',()=>{setWaypoint(l.x,l.z,l.n);drawMap()});$('maplist').appendChild(b)}})();
// ================= HISTÓRIA / GUARDAR / INTERATIVOS =================
const ST={i:0,base:null,done:false,prevVeh:false};let saveT=10,saveFlash=0;
const BKP=()=>{let b=null,d=1e9;for(const k of banks){const q=Math.hypot(k.x-P.x,k.z-P.z);if(k.cool<=0&&q<d){d=q;b=k}}return b?{x:b.x,z:b.z,n:'Banco'}:null};
const CRX=SBX[2]+30,CRZ=SBZ[0]+48;
const enterN=(b,k)=>(EV.enter[k]||0)>(b.enter[k]||0);
const MIS=[
 {t:'Apanha um carro (F para entrar)',ok:b=>EV.cars>b.cars,r:300},
 {t:'Vai à tua casa (porta dourada, Marquês de Pombal) e entra',wp:()=>({x:BC[3],z:BC[4]+17,n:'A tua casa'}),ok:b=>enterN(b,'Z'),r:300},
 {t:'Dorme na tua cama',ok:b=>EV.slept>b.slept,r:400},
 {t:'Compra roupa nova na loja do Chiado',wp:()=>({x:BC[3],z:BC[3]+17,n:'Loja de roupa'}),ok:b=>EV.bought>b.bought,r:500},
 {t:'Corta o cabelo no barbeiro (Marquês)',wp:()=>({x:BC[2],z:BC[3]+17,n:'Barbearia'}),ok:b=>EV.hair>b.hair,r:500},
 {t:'Visita a Armaria',wp:()=>({x:BC[5],z:BC[3]+17,n:'Armaria'}),ok:b=>enterN(b,'G'),r:500},
 {t:'Senta-te num banco de jardim (E)',ok:b=>EV.sit>b.sit,r:300},
 {t:'Usa um multibanco, máquina de venda, fonte ou quiosque (E)',ok:b=>EV.ia>b.ia,r:300},
 {t:'Assalta um banco (segura E no marcador verde)',wp:BKP,ok:b=>EV.banks>b.banks,r:5000},
 {t:'Atravessa a ponte e visita o Cristo Rei',wp:()=>({x:CRX,z:CRZ,n:'Cristo Rei'}),ok:b=>Math.hypot(P.x-CRX,P.z-CRZ)<24,r:1500},
 {t:'Vai à praia da Costa da Caparica',wp:()=>({x:0,z:1425,n:'Praia da Caparica'}),ok:b=>P.z>1392,r:800},
 {t:'Toma um café no cais de Cacilhas',wp:()=>({x:SBX[7]+30,z:SBZ[0]+48,n:'Cacilhas'}),ok:b=>enterN(b,'CAFÉ DO CAIS'),r:600},
 {t:'Compra bilhete e vê um jogo no Estádio da Luz (E na bilheteira)',wp:()=>({x:BC[1]-9,z:BC[1]+26,n:'Bilheteira da Luz'}),ok:b=>(EV.matches||0)>(b.matches||0),r:700},
 {t:'Provoca a polícia até ★★★★',ok:b=>stars>=4,r:2000},
 {t:'O Grande Golpe: assalta 2 bancos',wp:BKP,ok:b=>EV.banks>=b.banks+2,r:15000},
 {t:'Viaja de metro (E numa estação, €2)',wp:()=>({x:MET[0].x,z:MET[0].z,n:'Metro Cais do Sodré'}),ok:b=>(EV.metro||0)>0,r:400},
 {t:'Apanha 8 azulejos escondidos (brilham na rua)',ok:b=>AZ.n>=8,r:2500},
 {t:'Reúne €100 000 para te reformares',ok:b=>P.money>=100000,r:0}];
function snap(){return{matches:EV.matches||0,cars:EV.cars,banks:EV.banks,evaded:EV.evaded,slept:EV.slept,bought:EV.bought,hair:EV.hair,ia:EV.ia,sit:EV.sit,enter:Object.assign({},EV.enter)}}
function startMis(){ST.base=snap();const m=MIS[ST.i];if(m&&m.wp){const w=m.wp();if(w)setWaypoint(w.x,w.z,w.n)}}
function storyTick(dt){for(const a of IA)if(a.cool>0)a.cool-=dt;if(tod<lastTod-12){mDay++;STADS.forEach(drawTicket)}lastTod=tod;
 if(stars>EV.maxStars)EV.maxStars=stars;if(P.veh&&!ST.prevVeh)EV.cars++;ST.prevVeh=!!P.veh;
 saveT-=dt;if(saveT<=0){saveT=10;saveGame()}if(saveFlash>0)saveFlash-=dt;
 const el=$('story');if(ST.done){el.textContent='✔ História concluída — modo livre';return}
 if(!ST.base)startMis();const m=MIS[ST.i];if(!m)return;
 if(m.ok(ST.base)){P.money+=m.r;toast('✔ Missão cumprida!'+(m.r?' +€'+m.r.toLocaleString('pt-PT'):''),4200);playerSay(pick(['Boa, mais uma!','Isto está a correr bem.','Missão cumprida!']));if(WP.active&&m.wp)clearWaypoint();ST.i++;ST.base=null;saveGame();if(ST.i>=MIS.length){ST.done=true;showEnd()}return}
 let d='';if(m.wp){const w=m.wp();if(w)d=' · '+Math.round(Math.hypot(w.x-P.x,w.z-P.z))+' m'}
 el.textContent='🎯 '+(ST.i+1)+'/'+MIS.length+' — '+m.t+d+(saveFlash>0?'  💾':'')}
function showEnd(){const e=$('endov');$('endst').textContent='Assaltos: '+EV.banks+' · Peões abatidos: '+EV.kills+' · Fugas à polícia: '+EV.evaded+' · Dinheiro: €'+Math.floor(P.money).toLocaleString('pt-PT');e.style.display='flex';try{document.exitPointerLock()}catch(er){}}
$('endx').addEventListener('click',()=>{$('endov').style.display='none'});
// guardar / carregar
const SAVEK='lcc_save_v1';
function saveGame(){try{if(state!=='play'||P.hp<=0)return;const pos=inShop?{x:ixit.x,z:ixit.z}:{x:P.veh?P.veh.x:P.x,z:P.veh?P.veh.z:P.z};
 localStorage.setItem(SAVEK,JSON.stringify({v:1,money:P.money,hp:P.hp,armor:P.armor,own:OWN,outfit:P.outfit,hs:P.hairStyle,hc:P.hairCol,tod,x:pos.x,z:pos.z,ang:P.ang,st:ST.i,done:ST.done,ev:EV}));saveFlash=1.5}catch(e){}}
function loadGame(){try{const raw=localStorage.getItem(SAVEK);if(!raw)return false;const s=JSON.parse(raw);if(!s||s.v!==1)return false;
 P.money=s.money;P.hp=Math.max(30,s.hp||100);P.armor=s.armor||0;if(Array.isArray(s.own))s.own.forEach((v,i)=>{if(i<OWN.length)OWN[i]=!!v});
 if(s.outfit>=0&&s.outfit<OUTFITS.length&&OWN[s.outfit]){P.outfit=s.outfit;P.g.userData.setOutfit(OUTFITS[s.outfit])}
 if(s.hs){P.hairStyle=s.hs;P.g.userData.setHair(s.hs)}if(s.hc!==undefined&&s.hc!==null){P.hairCol=s.hc;P.g.userData.setHair(null,s.hc)}
 if(typeof s.tod==='number')tod=s.tod;if(isFinite(s.x)&&isFinite(s.z)){P.x=s.x;P.z=s.z;if(isFinite(s.ang))P.ang=s.ang;cy=P.ang+PI;bounds(P,.4);pushOut(P,.42)}
 Object.assign(EV,s.ev||{});EV.enter=EV.enter||{};ST.i=Math.min(s.st||0,MIS.length-1);ST.done=!!s.done;return true}catch(e){return false}}
addEventListener('pagehide',saveGame);addEventListener('beforeunload',saveGame);document.addEventListener('visibilitychange',()=>{if(document.hidden)saveGame()});
// objetos interativos
const IA=[];let curIA=null;
function ptxt(g,txt,bg,fg,w,h,x,y,z,ry){const m=new T.Mesh(new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({map:signTex(txt,bg,fg)}));m.position.set(x,y,z);m.rotation.y=ry||0;g.add(m);return m}
const NEWS=['«Benfica e Sporting empatam em Alvalade. Ninguém percebeu porquê.»','«Pastel de nata eleito o melhor do mundo — outra vez.»','«Elétrico 28 atrasado, turistas em pânico.»','«Assalto misterioso deixa a Baixa em alerta.»','«Ponte 25 de Abril com trânsito. Notícia do século.»','«Gaivota rouba bifana a turista no Cais do Sodré.»'];
function addIA(kind,x,z,ry){const g=new T.Group();g.position.set(x,0,z);g.rotation.y=ry;scene.add(g);const dk=mats0(0x2a2f36,.6),W=mats0(0x7a5a3a,.8);let txt='';const ent={};
 if(kind==='atm'){bx(.9,2.1,.55,mats0(0x3c4650,.5,.4),0,1.05,0,g,false);ent.scr=bx(.55,.38,.05,new T.MeshBasicMaterial({color:0x6cf08a}),0,1.5,.29,g,false);bx(.5,.18,.05,dk,0,1.1,.29,g,false);bx(.9,.2,.6,mats0(0x2a62d6,.5),0,2.2,0,g,false);txt='E — Multibanco'}
 else if(kind==='bench'){bx(1.8,.08,.5,W,0,.5,0,g,false);bx(1.8,.45,.07,W,0,.8,-.22,g,false);for(const sx of[-.8,.8])bx(.08,.5,.45,dk,sx,.25,0,g,false);txt='E — Sentar-te no banco'}
 else if(kind==='vend'){bx(1,1.9,.8,mats0(0xb3261e,.5),0,.95,0,g,false);ent.lt=bx(.7,1.2,.05,new T.MeshBasicMaterial({color:0xbfe6ff}),0,1.1,.41,g,false);bx(.7,.12,.06,dk,0,.25,.41,g,false);txt='E — Máquina de venda (€2)'}
 else if(kind==='fount'){bx(.5,1,.5,mats0(0xcfcfc4,.8),0,.5,0,g,false);bx(1,.14,1,mats0(0xcfcfc4,.8),0,1.04,0,g,false);bx(.8,.04,.8,mats0(0x3f89c6,.1,.2),0,1.14,0,g,false);txt='E — Beber água'}
 else if(kind==='kiosk'){bx(2.2,2.4,1.6,mats0(0x2f7a4a,.7),0,1.2,0,g,false);ent.aw=bx(2.7,.12,1.3,mats0(0xd8382f,.7),0,2.35,.95,g,false);bx(1.6,.9,.1,mats0(0xe8e0cc,.8),0,1.3,.82,g,false);ptxt(g,'JORNAIS','#1f4a2a','#fff0c8',1.8,.4,0,2.6,.81);txt='E — Ler o jornal'}
 else if(kind==='truck'){bx(4,2.4,2,mats0(0xf0e0b0,.7),0,1.6,0,g,false);bx(4.2,.5,2.2,dk,0,.55,0,g,false);bx(2.2,.9,.06,new T.MeshBasicMaterial({color:0x222222}),0,1.9,1.02,g,false);bx(2.6,.1,.8,mats0(0xd8382f,.7),0,2.6,1.35,g,false);ptxt(g,'BIFANAS','#7a1f1f','#fff0c8',2.4,.45,0,2.95,1.03);for(const sx of[-1.3,1.3])bx(.7,.7,.4,dk,sx,.35,1.0,g,false);txt='E — Comprar bifana (€4)'}
 IA.push(Object.assign({kind,x,z,ry,cool:0,txt},ent));return g}
function buildIA(){const q=[['atm',9],['bench',26],['vend',8],['fount',6],['kiosk',6],['truck',5]];
 for(const [k,n] of q)for(let i=0;i<n;i++){const axis=Math.random()<.5,rk=1+Math.floor(Math.random()*(N-1)),side=Math.random()<.5?-1:1,s=BC[Math.floor(rnd(0,N))]+rnd(-14,14),off=R[rk]+side*7.6;
  addIA(k,axis?off:s,axis?s:off,axis?(side>0?-PI/2:PI/2):(side>0?PI:0))}
 for(let k=-4;k<=4;k++)addIA('bench',k*65,792,PI);
 for(let a=1;a<N;a++)for(let b=1;b<N;b++){const sx=(a+b)%2?1:-1,sz=(a*3+b)%3===0?1:-1;addIA((a+b)%2?'atm':'vend',R[a]+sx*7.6,R[b]+sz*7.6,Math.atan2(-sx,-sz));const sx2=-sx,sz2=-sz;if((a*b)%2===0)addIA((a+b)%2?'vend':'atm',R[a]+sx2*7.6,R[b]+sz2*7.6,Math.atan2(-sx2,-sz2))}
 for(let a=1;a<10;a+=1)for(let b=1;b<9;b+=2){const sx=a%2?1:-1;addIA((a+b)%2?'atm':'vend',SBX[a]+sx*5.6,SBZ[b]+5.6,Math.atan2(-sx,-1))}
 for(const [cx,cz] of[[BC[4],BC[3]],[BC[4],BC[2]],[BC[4],BC[6]],[BC[4],BC[8]],[SBX[3]+30,SBZ[2]+30],[SBX[8]+30,SBZ[1]+30],[SBX[5]+30,SBZ[2]+30]]){for(const s of[-1,1]){addIA('bench',cx+s*9,cz+2.2,0);addIA('bench',cx+2.2,cz+s*9,PI/2)}}
 addTicket(BC[1],BC[1],0xd01a2c,'#c8102e','SLB',0);addTicket(BC[5],BC[1],0x0a7a3a,'#0a7a3a','SCP',1);
 for(const [k,x,z,ry] of[['vend',SBX[7]+30+16,800,PI],['vend',-120,800,PI],['kiosk',CRX+14,CRZ+4,0],['kiosk',SBX[7]+30,SBZ[0]+16,0],['fount',CRX-14,CRZ+6,0],['fount',SBX[4]+30,SBZ[0]+10,0],['truck',-110,1394,PI],['truck',130,1394,PI],['atm',SBX[5]+30+14,SBZ[0]+38,0],['atm',-160,845,0]])addIA(k,x,z,ry)}
function standW(){const u=P.g.userData;u.sit=false;u.lp.rotation.x=u.rp.rotation.x=0;P.sitW=null;P.x+=Math.sin(P.ang)*.9;P.z+=Math.cos(P.ang)*.9}
function useIA(a){const k=a.kind;if(a.cool>0){toast(k==='atm'?'Multibanco sem notas por agora':'Aguarda um momento',1500);return}if(k==='ticket'){buyTicket(a);return}if(k==='metro'){useMetro(a);return}if(k==='hide'){useHide(a);return}if(k!=='bench')actStart(k);
 if(k==='atm'){if(P.wi>=0){const m=Math.floor(rnd(400,900));P.money+=m;crime(8);playerSay('Passa o dinheiro!');toast('Assaltaste o multibanco: +€'+m,2200);a.cool=120}else{P.money+=150;toast('Levantaste €150',1800);a.cool=60}EV.ia++}
 else if(k==='bench'){P.sitW=a;P.x=a.x;P.z=a.z;P.ang=a.ry;P.vx=P.vz=0;EV.sit++;toast('Descansas no banco (recuperas saúde). Anda para te levantares.',2600)}
 else if(k==='vend'){if(P.money<2){toast('Sem dinheiro',1500);return}P.money-=2;P.hp=Math.min(100,P.hp+12);toast('Bebida fresca (+12 saúde)',1800);a.cool=3;EV.ia++}
 else if(k==='fount'){P.hp=Math.min(100,P.hp+4);toast('Bebeste água fresquinha',1600);a.cool=5;EV.ia++}
 else if(k==='kiosk'){toast(pick(NEWS),3600);a.cool=3;EV.ia++}
 else if(k==='truck'){if(P.money<4){toast('Sem dinheiro',1500);return}P.money-=4;P.hp=Math.min(100,P.hp+30);toast('Bifana no pão (+30 saúde). Delícia!',2200);playerSay('Uma bifana, se faz favor!');a.cool=6;EV.ia++}}
// dormir (animação)
let SL=null;
function zzSprite(){const c=document.createElement('canvas');c.width=c.height=64;const x=c.getContext('2d');x.font='bold 54px Arial';x.fillStyle='#fff';x.strokeStyle='#223';x.lineWidth=5;x.textAlign='center';x.strokeText('Z',32,50);x.fillText('Z',32,50);const s=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(c),transparent:true,depthTest:false}));s.renderOrder=25;s.visible=false;scene.add(s);return s}
function sleepBed(){if(SL||busyFade)return;const u=P.g.userData;SL={t:0,x0:ip.x,z0:ip.z,a0:iAng,sp:[zzSprite(),zzSprite(),zzSprite()],done:false,woke:false};busyFade=true;$('prompt').style.display='none';u.sit=false;playerSay(pick(['Estou estoirado...','Já é hora de descansar.']))}
function sleepTick(dt,I){const u=P.g.userData,S=SL;S.t+=dt;const t=S.t,bxx=I.ox-4.5,sm=v=>v*v*(3-2*v);
 u.lp.rotation.x=u.rp.rotation.x=u.la.rotation.x=u.ra.rotation.x=0;
 let e,px,py,pz,rx;
 if(t<1.4){e=sm(Math.min(t/1.4,1));px=S.x0+(bxx-S.x0)*e;pz=S.z0+(-3.7-S.z0)*e;py=.87*e;rx=-PI/2*e;iAng=S.a0+wrap(0-S.a0)*e}
 else if(t<5.4){px=bxx;pz=-3.7;py=.87+Math.sin(t*2.2)*.012;rx=-PI/2;iAng=0}
 else{e=sm(Math.min((t-5.4)/1.3,1));px=bxx+(I.ox-2.7-bxx)*e;pz=-3.7+(-3.0+3.7)*e;py=.87*(1-e);rx=-PI/2*(1-e);iAng=0}
 P.g.position.set(px,IY+py,pz);P.g.rotation.x=rx;P.g.rotation.y=iAng;P.g.rotation.z=0;
 for(let k=0;k<3;k++){const s=S.sp[k];if(t>1.4&&t<4.2){const ph=(t*.45+k/3)%1;s.visible=true;s.position.set(bxx+.25+ph*.7,IY+1.5+ph*1.1,-5.7);const sc=.25+.5*ph;s.scale.set(sc,sc,1);s.material.opacity=1-ph}else s.visible=false}
 const f=$('fade');if(t>3.2&&t<5.5)f.style.opacity=1;else if(t>=5.5)f.style.opacity=0;
 if(t>3.7&&!S.done){S.done=true;tod=7;P.hp=100;setHeat(0);clearCops();for(const v of vehicles)if(v.cls==='cop'&&v!==P.veh)v.dead=true;EV.slept++;toast('Dormiste bem — saúde cheia. São 07:00. A polícia perdeu-te o rasto.',3800)}
 if(t>=6.8){SL=null;busyFade=false;for(const s of S.sp){scene.remove(s)}P.g.rotation.x=0;ip.x=I.ox-2.7;ip.z=-3.0;iAng=PI;P.g.position.set(ip.x,IY,ip.z);playerSay('Bom dia! Dormi como um bebé.');saveGame();return}
 camera.position.set(I.ox-1.0,IY+3.0,-1.0);camera.lookAt(bxx,IY+.9,-4.6);if(camera.fov!==60){camera.fov=60;camera.updateProjectionMatrix()}sky.position.copy(camera.position)}
// ================= DRIVE-BY / ANIMAÇÕES =================
const DB={arm:null,fore:null,tip:null,open:0,hold:0,side:1,veh:null,kick:0};
function dbBuild(){const u=P.g.userData;const root=new T.Group();root.rotation.order='YXZ';
 const sl=new T.Mesh(boxG,u.armM);sl.scale.set(.13,.13,.55);sl.position.set(0,0,.275);root.add(sl);
 const fore=new T.Group();fore.rotation.order='YXZ';fore.position.set(0,0,.55);root.add(fore);
 const fa=new T.Mesh(boxG,u.armM);fa.scale.set(.12,.12,.3);fa.position.set(0,0,.15);fore.add(fa);
 const hand=new T.Mesh(sphG,u.skin);hand.scale.set(.07,.07,.08);hand.position.set(0,0,.33);fore.add(hand);
 const gn=new T.Mesh(boxG,mats0(0x15151a,.4,.6));gn.scale.set(.07,.12,.42);gn.position.set(0,.03,.52);fore.add(gn);
 const tip=new T.Object3D();tip.position.set(0,.03,.78);fore.add(tip);
 root.visible=false;DB.arm=root;DB.fore=fore;DB.tip=tip}
const _v3=new T.Vector3();
function dbTip(){if(!DB.tip||!DB.arm.visible)return null;DB.arm.updateWorldMatrix(true,true);DB.tip.getWorldPosition(_v3);return{x:_v3.x,y:_v3.y,z:_v3.z}}
function dbPane(v,side,o){const p=v&&v.g.userData.pane;if(!p)return;const m=p[side>0?0:1];m.scale.y=Math.max(.03,1-o);m.position.y=1.17-.19*o}
function updDriveby(dt){const v=P.veh;if(!DB.arm)dbBuild();
 if(DB.veh&&DB.veh!==v){dbPane(DB.veh,1,0);dbPane(DB.veh,-1,0);DB.arm.visible=false;DB.open=0;DB.hold=0}
 if(!v||v.cls==='tram'){DB.arm.visible=false;DB.veh=null;return}
 if(DB.veh!==v){if(DB.arm.parent)DB.arm.parent.remove(DB.arm);v.g.add(DB.arm);DB.veh=v}
 const armed=P.wi>=0&&P.wi!==3;DB.hold-=dt;const want=armed&&DB.hold>0?1:0;
 const dir=camDir(),ayaw=Math.atan2(dir[0],dir[2]),rel=wrap(ayaw-v.h);
 if(DB.open<.04){DB.side=Math.sin(rel)>=0?1:-1}
 DB.open+=(want-DB.open)*Math.min(1,dt*9);if(want===0&&DB.open<.02)DB.open=0;
 dbPane(v,DB.side,DB.open);dbPane(v,-DB.side,0);
 if(DB.open<.05){DB.arm.visible=false;return}
 DB.arm.visible=true;DB.arm.position.set(DB.side*.72,1.2,-.15);DB.arm.rotation.y=DB.side>0?PI/2:-PI/2;DB.arm.scale.set(1,1,Math.min(1,DB.open*1.2));
 DB.kick*=Math.max(0,1-dt*10);
 DB.fore.rotation.y=wrap(rel-DB.arm.rotation.y);DB.fore.rotation.x=-Math.asin(clamp(dir[1],-1,1))-DB.kick}
// animação ao usar objetos
let propM=null;
function actStart(kind){P.act={k:kind,t:0};if(!propM){propM=bx(.07,.12,.07,mats0(0xd8382f,.5),0,-.36,.05,P.g.userData.ra.userData.e,false)}
 const c={vend:0xd8382f,fount:0x8fd0ff,truck:0xb07a3a,kiosk:0xf2f2f2}[kind];if(c===undefined){propM.visible=false;return}propM.material.color.setHex(c);
 if(kind==='truck')propM.scale.set(.18,.05,.1);else if(kind==='kiosk')propM.scale.set(.24,.3,.012);else propM.scale.set(.07,.12,.07)}
function actPose(dt){const a=P.act;if(!a)return;a.t+=dt;const u=P.g.userData,t=a.t,d=a.k==='truck'?1.9:1.4;
 if(t>d){P.act=null;u.la.rotation.y=0;if(propM)propM.visible=false;gun.visible=P.wi>=0;return}
 gun.visible=false;if(propM)propM.visible=a.k!=='atm';
 if(a.k==='atm'){u.ra.rotation.x=-1.25+Math.sin(t*22)*.08;u.la.rotation.x=-.5}
 else if(a.k==='kiosk'){u.ra.rotation.x=u.la.rotation.x=-1.2;u.la.rotation.y=.25}
 else{const up=Math.min(1,t/.4),dn=t>d-.4?Math.max(0,(d-t)/.4):1;u.ra.rotation.x=-2.45*up*dn-(1-up*dn)*0;if(a.k==='truck'&&t>.5&&t<1.5)u.ra.rotation.x+=Math.sin(t*14)*.1}}
// animações do mundo
let animT=0;const gulls=[];
function buildGulls(){const wm=mats0(0xf4f4f4,.8),dk=mats0(0x3a3f48,.8);const cs=[[-185,470,60],[-60,430,80],[BC[4],BC[8]+10,50],[BC[0]+10,BC[8],45],[CRX,CRZ-60,70],[0,1300,120]];
 for(let i=0;i<14;i++){const c=cs[i%cs.length],g=new T.Group(),body=new T.Mesh(boxG,wm);body.scale.set(.18,.12,.5);g.add(body);const hd=new T.Mesh(boxG,wm);hd.scale.set(.1,.1,.14);hd.position.set(0,.04,.3);g.add(hd);
  const wl=new T.Group(),wr=new T.Group();for(const [w,s] of[[wl,1],[wr,-1]]){const m=new T.Mesh(boxG,i%3?wm:dk);m.scale.set(.7,.025,.22);m.position.set(s*.35,0,0);w.add(m);w.position.set(s*.08,.03,0);g.add(w)}
  g.userData={c,a:rnd(0,PI*2),sp:rnd(.18,.32)*(i%2?1:-1),r:c[2]*rnd(.5,1),y:rnd(14,34),wl,wr,ph:rnd(0,6)};scene.add(g);gulls.push(g)}}
function animWorld(dt){animT+=dt;TU.value=animT;animBoats(dt);const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;
 for(const a of IA){if(Math.abs(a.x-px)>70||Math.abs(a.z-pz)>70)continue;
  if(a.kind==='fount'){a.pt=(a.pt||0)-dt;if(a.pt<=0){a.pt=.1;puff(a.x+rnd(-.12,.12),1.25,a.z+rnd(-.12,.12),0xbfe6ff,.45,.7)}}
  else if(a.kind==='truck'){a.pt=(a.pt||0)-dt;if(a.pt<=0){a.pt=.45;puff(a.x+rnd(-.3,.3),2.9,a.z+rnd(-.3,.3),0xffffff,.9,1.4)}}
  else if(a.kind==='atm'&&a.scr)a.scr.material.color.setHSL(.38,.9,.42+.14*Math.sin(animT*4+a.x));
  else if(a.kind==='vend'&&a.lt)a.lt.material.color.setHex(Math.sin(animT*2.5+a.z)>0?0xbfe6ff:0xfff0b0);
  else if(a.kind==='kiosk'&&a.aw)a.aw.rotation.z=Math.sin(animT*1.6+a.x)*.015}
 for(const g of gulls){const d=g.userData;d.a+=d.sp*dt;const x=d.c[0]+Math.cos(d.a)*d.r,z=d.c[1]+Math.sin(d.a)*d.r;g.position.set(x,d.y+Math.sin(animT*.6+d.ph)*2,z);g.rotation.y=Math.atan2(-Math.sin(d.a)*d.sp,Math.cos(d.a)*d.sp);const f=Math.sin(animT*7+d.ph)*.5;d.wl.rotation.z=f;d.wr.rotation.z=-f}}
// ================= BARCOS =================
const boats=[];
function mkBoat(kind){const g=new T.Group(),wh=mats0(0xf2f2f2,.6),wd=mats0(0x7a5a3a,.8),dk=mats0(0x1f2730,.6);
 if(kind==='ferry'){const bl=mats0(0x1f4a7a,.6);bx(9,3,28,wh,0,.3,0,g);bx(9.2,.8,28.2,bl,0,-.4,0,g,false);bx(7,2.6,16,mats0(0xdde7ee,.4),0,3.6,-2,g);bx(4,2,6,wh,0,5.8,-4,g);bx(7.2,.3,16.2,dk,0,4.95,-2,g,false);bx(.6,3,.6,mats0(0xd8382f,.6),0,7.8,-6,g,false)}
 else if(kind==='sail'){bx(2.4,1,6,wh,0,.3,0,g);bx(2.5,.3,6.1,mats0(0x1f4a7a,.6),0,-.2,0,g,false);bx(1.5,.9,2,wd,0,1.1,-.6,g);bx(.14,7,.14,wd,0,4.5,.6,g);bx(.05,5.2,2.6,mats0(0xfafafa,.9),0,4.3,-.7,g,false);bx(.05,3.6,1.5,mats0(0xe8e0d0,.9),0,3.6,2.1,g,false)}
 else if(kind==='fish'){const c=pick([0x2a62d6,0xd8382f,0x2fae4f,0xf0c030]);bx(3,1.2,8,mats0(c,.6),0,.2,0,g);bx(3.1,.3,8.1,wd,0,.85,0,g,false);bx(2,1.8,2.6,wh,0,1.6,-1.8,g);bx(.12,4.2,.12,wd,0,3,1.4,g,false);bx(2.6,.1,.1,wd,0,3.5,1.4,g,false)}
 else{bx(14,5,70,mats0(0x7a2a2a,.7),0,1.6,0,g);bx(14.2,1,70.2,dk,0,-.8,0,g,false);for(let k=0;k<10;k++)for(let r=0;r<2;r++)bx(5.4,2.4,5.6,mats0(pick([0xd8382f,0x2a62d6,0xf0c030,0x2fae4f,0xdddddd]),.7),-3.2+r*6.4,5.3,-28+k*6.2,g,false);bx(12,9,8,wh,0,9,30,g)}
 return g}
function addBoat(kind,x,z,o){const g=mkBoat(kind);g.rotation.order='YXZ';g.position.set(x,-.55,z);scene.add(g);const b=Object.assign({g,kind,ph:rnd(0,6.28),x,z},o||{});boats.push(b);return b}
function buildBoats(){
 addBoat('ferry',154,716,{route:[[60,372],[154,704]],u:0,dir:1,wait:3});
 [[170,120,520,.07,40],[240,60,640,.09,30],[100,50,430,.06,25],[-290,40,430,.08,20],[-290,35,560,.07,25]].forEach((c,i)=>addBoat('sail',c[0],c[2],{orb:{cx:c[0],cz:c[2],ax:c[1],az:c[4],sp:c[3],ph:i*1.7}}));
 addBoat('fish',300,480,{orb:{cx:300,cz:480,ax:30,az:60,sp:.1,ph:0}});addBoat('fish',-300,650,{orb:{cx:-300,cz:650,ax:20,az:40,sp:.12,ph:2}});
 addBoat('cargo',260,590,{});addBoat('fish',-60,1500,{});addBoat('fish',140,1520,{});addBoat('sail',-200,1560,{orb:{cx:-200,cz:1560,ax:150,az:30,sp:.05,ph:1}})}
function animBoats(dt){const t=animT;for(const b of boats){const g=b.g;
 if(b.route){if(b.wait>0){b.wait-=dt}else{b.u+=b.dir*dt/38;if(b.u>=1||b.u<=0){b.u=clamp(b.u,0,1);b.dir=-b.dir;b.wait=7}}const e=b.u*b.u*(3-2*b.u),A=b.route[0],B=b.route[1];const x=A[0]+(B[0]-A[0])*e,z=A[1]+(B[1]-A[1])*e;g.position.x=x;g.position.z=z;const tg=Math.atan2(B[0]-A[0],B[1]-A[1])+(b.dir>0?0:PI);g.rotation.y+=wrap(tg-g.rotation.y)*Math.min(1,dt*.8)}
 else if(b.orb){const o=b.orb,a=t*o.sp+o.ph,x=o.cx+Math.sin(a)*o.ax,z=o.cz+Math.cos(a*1.3)*o.az,dx=Math.cos(a)*o.ax*o.sp,dz=-Math.sin(a*1.3)*o.az*o.sp*1.3;g.position.x=x;g.position.z=z;g.rotation.y+=wrap(Math.atan2(dx,dz)-g.rotation.y)*Math.min(1,dt*1.5)}
 g.position.y=-.55+Math.sin(t*1.3+b.ph)*.16;g.rotation.z=Math.sin(t*1.1+b.ph)*.045;g.rotation.x=Math.sin(t*.9+b.ph*1.7)*.025}}
// ================= ESTÁDIOS: JOGO DIÁRIO =================
const TEAMS={SLB:{n:'Benfica',c:0xd0102a,p:0xf2f2f2,alt:0xf2f2f2},SCP:{n:'Sporting',c:0x0a7a3a,p:0x111111,alt:0xf2f2f2},FCP:{n:'Porto',c:0x0b3d91,p:0xf2f2f2,alt:0xf2f2f2},SCB:{n:'Braga',c:0xc8202a,p:0xf2f2f2,alt:0xf2f2f2},VSC:{n:'Guimarães',c:0xf2f2f2,p:0x222222,alt:0x222222},FAM:{n:'Famalicão',c:0x1f4a9a,p:0xf2f2f2,alt:0xf2f2f2}};
const STADS=[];let MT=null,mDay=0,lastTod=tod,crowd=null;
function crowdStart(){if(!AC||crowd||muted)return;try{const len=AC.sampleRate*2,b=AC.createBuffer(1,len,AC.sampleRate),d=b.getChannelData(0);for(let i=0;i<len;i++)d[i]=Math.random()*2-1;const s=AC.createBufferSource();s.buffer=b;s.loop=true;const f=AC.createBiquadFilter();f.type='bandpass';f.frequency.value=700;f.Q.value=.6;const g=AC.createGain();g.gain.value=.06;s.connect(f);f.connect(g);g.connect(AC.destination);s.start();crowd={s,g,f}}catch(e){}}
function crowdStop(){if(crowd){try{crowd.s.stop()}catch(e){}crowd=null}}
function crowdCheer(){if(!crowd)return;try{const t=AC.currentTime;crowd.g.gain.cancelScheduleValues(t);crowd.g.gain.setValueAtTime(crowd.g.gain.value,t);crowd.g.gain.linearRampToValueAtTime(.34,t+.4);crowd.g.gain.linearRampToValueAtTime(.06,t+3.4);crowd.f.frequency.setValueAtTime(1200,t);crowd.f.frequency.linearRampToValueAtTime(700,t+3)}catch(e){}}
function goalSfx(){try{if(AC&&!muted){const t=AC.currentTime,out=AC.createGain();out.gain.value=1;out.connect(AC.destination);
 // voz do locutor: "GOOOOOL" (fonte glotal com vibrato + formantes de 'o')
 const src=AC.createOscillator(),vib=AC.createOscillator(),vg=AC.createGain(),sg=AC.createGain();src.type='sawtooth';src.frequency.setValueAtTime(150,t);src.frequency.linearRampToValueAtTime(235,t+.35);src.frequency.linearRampToValueAtTime(285,t+1.4);src.frequency.linearRampToValueAtTime(205,t+2.8);vib.frequency.value=5.8;vg.gain.value=9;vib.connect(vg);vg.connect(src.frequency);
 sg.gain.setValueAtTime(.0001,t);sg.gain.linearRampToValueAtTime(.9,t+.1);sg.gain.setValueAtTime(.9,t+2.2);sg.gain.exponentialRampToValueAtTime(.001,t+3);src.connect(sg);
 for(const [f1,f2,q,gn] of[[480,420,7,1],[860,760,9,.8],[2500,2300,10,.25]]){const bp=AC.createBiquadFilter(),bg=AC.createGain();bp.type='bandpass';bp.Q.value=q;bp.frequency.setValueAtTime(f1+250,t);bp.frequency.linearRampToValueAtTime(f1,t+.3);bp.frequency.setValueAtTime(f1,t+2.2);bp.frequency.linearRampToValueAtTime(f2,t+2.8);bg.gain.value=gn;sg.connect(bp);bp.connect(bg);bg.connect(out)}
 // 'g' inicial (estalido)
 const nb=AC.createBufferSource();nb.buffer=noiseBuf;const nf=AC.createBiquadFilter(),ng=AC.createGain();nf.type='lowpass';nf.frequency.value=900;ng.gain.setValueAtTime(.5,t);ng.gain.exponentialRampToValueAtTime(.001,t+.08);nb.connect(nf);nf.connect(ng);ng.connect(out);nb.start(t);nb.stop(t+.1);
 src.start(t);vib.start(t);src.stop(t+3.1);vib.stop(t+3.1);
 // rugido da multidão
 const cr=AC.createBufferSource();cr.buffer=noiseBuf;cr.loop=true;const cf=AC.createBiquadFilter(),cf2=AC.createBiquadFilter(),cg=AC.createGain();cf.type='bandpass';cf.frequency.value=900;cf.Q.value=.5;cf2.type='lowpass';cf2.frequency.value=3200;cg.gain.setValueAtTime(.0001,t);cg.gain.linearRampToValueAtTime(.75,t+.5);cg.gain.setValueAtTime(.75,t+2.4);cg.gain.exponentialRampToValueAtTime(.001,t+5.5);cr.connect(cf);cf.connect(cf2);cf2.connect(cg);cg.connect(out);cr.start(t);cr.stop(t+5.6);
 // buzina de ar
 for(const fr of[392,494,587]){const h2=AC.createOscillator(),hg=AC.createGain();h2.type='sawtooth';h2.frequency.value=fr;hg.gain.setValueAtTime(.0001,t+.3);hg.gain.linearRampToValueAtTime(.09,t+.4);hg.gain.setValueAtTime(.09,t+1.3);hg.gain.exponentialRampToValueAtTime(.001,t+1.7);h2.connect(hg);hg.connect(out);h2.start(t+.3);h2.stop(t+1.8)}}}catch(e){}
 const b=$('goal');b.style.display='block';b.style.animation='none';void b.offsetWidth;b.style.animation='goalpop 2.6s ease-out forwards'}
function oppOf(S){const ks=Object.keys(TEAMS).filter(k=>k!==S.home);return ks[(mDay+S.idx*2)%ks.length]}
function drawTicket(S){const c=S.cv,x=c.getContext('2d'),opp=oppOf(S);x.fillStyle=S.css;x.fillRect(0,0,c.width,c.height);x.fillStyle='#fff';x.textAlign='center';x.font='bold 40px Arial';x.fillText('BILHETEIRA',256,50);x.font='bold 28px Arial';x.fillText('HOJE: '+S.home+' vs '+opp+' · €15',256,98);S.tex.needsUpdate=true}
function addTicket(cx,cz,col,css,home,idx){const g=new T.Group();g.position.set(cx-9,0,cz+24.5);scene.add(g);bx(2.6,2.6,1.7,mats0(col,.6),0,1.3,-.6,g,false);bx(1.6,.8,.1,new T.MeshBasicMaterial({color:0xbfe6ff}),0,1.5,.27,g,false);bx(3,.12,1.4,mats0(0xf2f2f2,.7),0,2.7,-.1,g,false);
 const cv=document.createElement('canvas');cv.width=512;cv.height=128;const tex=new T.CanvasTexture(cv);tex.encoding=T.sRGBEncoding;const sg=new T.Mesh(new T.PlaneGeometry(3.4,.85),new T.MeshBasicMaterial({map:tex}));sg.position.set(0,3.25,-.1);g.add(sg);
 const S={idx,home,cx,cz,css,cv,tex,ps:null};STADS.push(S);drawTicket(S);IA.push({kind:'ticket',x:cx-9,z:cz+25.2,ry:0,cool:0,txt:'E — Comprar bilhete para o jogo (€15)',stad:S})}
function buyTicket(a){const S=a.stad;if(stars>=3){toast('A polícia está em cima de ti!',1800);return}if(tod<10||tod>=22){toast('Bilheteira fechada (10h–22h)',2200);return}if(P.money<15){toast('Não tens €15 para o bilhete',2000);return}P.money-=15;withFade(()=>startMatch(S))}
function buildTeam(S){S.ps=[];const mk=(team,i)=>{const T0=TEAMS[team===0?S.home:S.opp];let col=T0.c;if(team===1){const H0=TEAMS[S.home];const dr=Math.abs(((col>>16)&255)-((H0.c>>16)&255))+Math.abs(((col>>8)&255)-((H0.c>>8)&255))+Math.abs((col&255)-(H0.c&255));if(dr<150)col=T0.alt}
  const gk=i===0,o={shirt:gk?(team?0x2fae4f:0xf0c030):col,pants:T0.p,skin:pick([0xe0ac84,0xc68863,0x8d5a3b,0xf1c9a5]),hair:pick([0x2b1d12,0x5a4326,0x111111,0xb89a5a]),hat:null,short:true,shoe:0x111111};const g=makePerson(o,true);g.scale.setScalar(.92);scene.add(g);return g};
 const F=[[-11.5,0],[-8,-6],[-8,-2],[-8,2],[-8,6],[-2,-6],[-2,-2],[-2,2],[-2,6],[4,-2.5],[4,2.5]];
 for(let t=0;t<2;t++)for(let i=0;i<11;i++){const d=t?-1:1;S.ps.push({g:mk(t,i),team:t,i,bx:F[i][0]*d,bz:F[i][1]*d,x:0,z:0,px:0,pz:0,wt:Math.random()*6,gk:i===0})}
 S.ball=new T.Mesh(new T.SphereGeometry(.24,10,8),new T.MeshStandardMaterial({color:0xffffff,roughness:.5}));scene.add(S.ball)}
function resetForm(S,kick){for(const p of S.ps){p.x=S.cx+p.bx;p.z=S.cz+p.bz;p.px=p.x;p.pz=p.z}const M=MT;M.car=kick===0?9:20;M.fl=null;const c=S.ps[M.car];c.x=S.cx+(kick===0?-.6:.6);c.z=S.cz;M.ball.x=S.cx;M.ball.z=S.cz;M.dec=1.2}
function startMatch(S){S.opp=oppOf(S);if(!S.ps)buildTeam(S);const home=TEAMS[S.home];
 const hg=[0,1,1,2,2,3][Math.floor(Math.random()*6)],ag=[0,0,1,1,2][Math.floor(Math.random()*5)],ev=[];
 for(let i=0;i<hg;i++)ev.push({t:rnd(10,108),team:0});for(let i=0;i<ag;i++)ev.push({t:rnd(10,108),team:1});ev.sort((a,b)=>a.t-b.t);for(let i=1;i<ev.length;i++)if(ev[i].t-ev[i-1].t<9)ev[i].t=ev[i-1].t+9;
 MT={S,t:0,dur:120,sc:[0,0],ev,evi:0,ball:{x:S.cx,z:S.cz,y:.24},car:9,fl:null,dec:1.2,cel:0,end:0,look:{x:S.cx,z:S.cz}};
 for(const p of S.ps)p.g.visible=true;S.ball.visible=true;resetForm(S,0);P.g.visible=false;$('prompt').style.display='none';crowdStart();
 const sc=$('score');sc.style.display='block';updScore();subtitle('Locutor','Boa tarde! '+home.n+' recebe o '+TEAMS[S.opp].n+'. Começa o jogo!');speak('Começa o jogo',1.1,1,1.1)}
function updScore(){const M=MT;if(!M)return;const mn=Math.min(90,Math.floor(M.t/M.dur*90));$('score').innerHTML='<small>'+TEAMS[M.S.home].n+' vs '+TEAMS[M.S.opp].n+'</small><br><b style="font-size:34px">'+M.S.home+' '+M.sc[0]+' – '+M.sc[1]+' '+M.S.opp+'</b><br>'+(M.end?'FIM':mn+"'")+' · <small>E — sair do estádio</small>'}
function matchShot(M,team,goal){const S=M.S,d=team?-1:1,gx=S.cx+d*12.9;const c=S.ps[M.car];M.fl={kind:goal?'goal':'miss',t:0,d:.7,x0:M.ball.x,z0:M.ball.z,x1:gx,z1:S.cz+rnd(-2.6,2.6),team}}
function matchTick(dt){const M=MT;if(!M)return;const S=M.S;M.t+=dt;const d0=M.dur;
 if(M.t>=d0&&!M.end){M.end=1;M.endT=0;crowdCheer();subtitle('Locutor','Apito final! '+S.home+' '+M.sc[0]+'-'+M.sc[1]+' '+S.opp);speak('Apito final',1.1,1,1.1)}
 if(M.end){M.endT+=dt;if(M.endT>3.5&&!M.leaving){M.leaving=1;endMatch()}}
 const car=S.ps[M.car],cd=car.team?-1:1;
 if(!M.end){
  if(M.cel>0){M.cel-=dt;if(M.cel<=0)resetForm(S,M.lastScored?0:1)}
  else if(M.fl){const f=M.fl;f.t+=dt;const u=Math.min(1,f.t/f.d);M.ball.x=f.x0+(f.x1-f.x0)*u;M.ball.z=f.z0+(f.z1-f.z0)*u;M.ball.y=.24+Math.sin(u*PI)*(f.kind==='pass'?1:1.1);
   if(u>=1){M.ball.y=.24;if(f.kind==='pass'){M.car=f.to;M.dec=rnd(1,2)}else if(f.kind==='goal'){M.sc[f.team]++;M.lastScored=f.team;M.cel=2.6;crowdCheer();goalSfx();const tn=TEAMS[f.team?S.opp:S.home].n;$('goal').textContent='GOOOOLO! '+tn;subtitle('Locutor','GOLOOOO! '+tn+'! '+S.home+' '+M.sc[0]+'-'+M.sc[1]+' '+S.opp);updScore()}
    else{const gk=f.team?0:11;M.car=gk;M.dec=rnd(1,1.6);crowdCheer()}M.fl=null}}
  else{M.dec-=dt;car.x=clamp(car.x+cd*2.4*dt,S.cx-12,S.cx+12);car.z=clamp(car.z+Math.sin(M.t*1.3+M.car)*1.2*dt,S.cz-7.5,S.cz+7.5);
   M.ball.x=car.x+cd*.5;M.ball.z=car.z;M.ball.y=.24;
   const ev=M.ev[M.evi];
   if(ev&&M.t>=ev.t){M.evi++;const att=ev.team,ids=att?[20,21,19]:[9,10,8],idx=pick(ids),c2=S.ps[idx+(att?0:0)];M.car=att?11+(idx-11>=0?(idx-11):0):idx;const cc=S.ps[M.car];cc.x=S.cx+(att?-1:1)*rnd(6,9);cc.z=S.cz+rnd(-4,4);M.ball.x=cc.x;M.ball.z=cc.z;matchShot(M,att,true)}
   else if(M.dec<=0){M.dec=rnd(1.2,2.4);const inAtt=cd*(car.x-S.cx)>3.5;
    if(inAtt&&Math.random()<.5){matchShot(M,car.team,false)}
    else{const mates=S.ps.filter(p=>p.team===car.team&&p!==car&&!p.gk);let to=pick(mates);const intercept=Math.random()<.18;const tgt=intercept?S.ps.filter(p=>p.team!==car.team&&!p.gk).sort((a,b)=>Math.hypot(a.x-to.x,a.z-to.z)-Math.hypot(b.x-to.x,b.z-to.z))[0]:to;
     M.fl={kind:'pass',t:0,d:.65,x0:M.ball.x,z0:M.ball.z,x1:tgt.x,z1:tgt.z,to:S.ps.indexOf(tgt)}}}}
  // jogadores
  for(const p of S.ps){if(p===S.ps[M.car]&&!M.fl&&!M.cel)continue;let tx,tz;
   if(p.gk){tx=S.cx+p.bx;tz=S.cz+clamp((M.ball.z-S.cz)*.35,-3,3)}
   else{tx=S.cx+p.bx+(M.ball.x-S.cx)*.45;tz=S.cz+p.bz+(M.ball.z-S.cz)*.3;const nearB=Math.hypot(p.x-M.ball.x,p.z-M.ball.z);if(nearB<4.5&&M.cel<=0){tx=M.ball.x;tz=M.ball.z}if(M.cel>0&&p.team===M.lastScored){tx=S.cx+(p.team?-1:1)*11;tz=S.cz+p.bz*.6}}
   tx=clamp(tx,S.cx-12.4,S.cx+12.4);tz=clamp(tz,S.cz-8.4,S.cz+8.4);const dx=tx-p.x,dz=tz-p.z,l=Math.hypot(dx,dz);if(l>.15){const sp=Math.min(l*2,p.gk?2.5:4.6);p.x+=dx/l*sp*dt;p.z+=dz/l*sp*dt}}}
 for(const p of S.ps){const sp=Math.hypot(p.x-p.px,p.z-p.pz)/Math.max(dt,.001);p.wt+=dt*Math.min(sp,6)*1.9;const sw=Math.sin(p.wt)*Math.min(sp/4,1)*.85,u=p.g.userData;
  p.g.position.set(p.x,.05,p.z);u.lp.rotation.x=sw;u.rp.rotation.x=-sw;u.la.rotation.x=-sw;u.ra.rotation.x=sw;
  const fx=(M.ball.x-p.x),fz=(M.ball.z-p.z);const ang=sp>.6?Math.atan2(p.x-p.px,p.z-p.pz):Math.atan2(fx,fz);p.g.rotation.y+=wrap(ang-p.g.rotation.y)*Math.min(1,dt*8);p.px=p.x;p.pz=p.z}
 S.ball.position.set(M.ball.x,M.ball.y,M.ball.z);
 updScore();
 M.look.x+=(M.ball.x-M.look.x)*Math.min(1,dt*2.5);M.look.z+=(M.ball.z-M.look.z)*Math.min(1,dt*2.5);
 camera.position.set(S.cx-3+Math.sin(M.t*.15)*1.5,9.4,S.cz-14.2);camera.lookAt(M.look.x,.6,M.look.z);if(camera.fov!==55){camera.fov=55;camera.updateProjectionMatrix()}sky.position.copy(camera.position)}
function endMatch(early){const M=MT;if(!M||busyFade)return;const S=M.S;withFade(()=>{for(const p of S.ps)p.g.visible=false;S.ball.visible=false;P.g.visible=true;P.x=S.cx-9;P.z=S.cz+27.5;P.ang=0;P.vx=P.vz=0;cy=PI;P.g.position.set(P.x,0,P.z);crowdStop();$('score').style.display='none';$('goal').style.display='none';
  if(M.t>=M.dur*.5)EV.matches=(EV.matches||0)+1;const r=M.sc[0]>M.sc[1]?'vitória do '+TEAMS[S.home].n:M.sc[0]<M.sc[1]?'vitória do '+TEAMS[S.opp].n:'empate';
  toast(M.end?'Fim do jogo: '+S.home+' '+M.sc[0]+'-'+M.sc[1]+' '+S.opp+' ('+r+')':'Saíste do estádio antes do fim',3600);MT=null;saveGame()})}
// ================= EXTRAS: meteorologia, metro, azulejos, pombos, esconderijo, monumentos =================
const WX={v:0,tg:0,t:40,fl:0,lt:12,rainSrc:null,rainG:null};
const RAIN_N=1400,rainPos=new Float32Array(RAIN_N*6);
for(let i=0;i<RAIN_N;i++){const x=rnd(-40,40),y=rnd(0,40),z=rnd(-40,40);rainPos.set([x,y,z,x,y-1.1,z],i*6)}
const rainGeo=new T.BufferGeometry();rainGeo.setAttribute('position',new T.BufferAttribute(rainPos,3));
const rainMat=new T.LineBasicMaterial({color:0xb8c8e0,transparent:true,opacity:0,fog:false,depthWrite:false});
const rainMesh=new T.LineSegments(rainGeo,rainMat);rainMesh.frustumCulled=false;rainMesh.visible=false;scene.add(rainMesh);
const GREY=new T.Color(.42,.45,.5);
function thunder(){if(!AC||muted)return;try{const s=AC.createBufferSource();s.buffer=noiseBuf;const g=AC.createGain(),f=AC.createBiquadFilter();f.type='lowpass';f.frequency.value=380;const t=AC.currentTime;g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(.9,t+.15);g.gain.exponentialRampToValueAtTime(.0001,t+3.2);s.connect(f);f.connect(g);g.connect(AC.destination);s.start(t);s.stop(t+3.3)}catch(e){}}
function rainSound(on){if(!AC)return;try{if(on&&!WX.rainSrc){const s=AC.createBufferSource();s.buffer=noiseBuf;s.loop=true;const f=AC.createBiquadFilter();f.type='bandpass';f.frequency.value=3400;f.Q.value=.5;const g=AC.createGain();g.gain.value=0;s.connect(f);f.connect(g);g.connect(AC.destination);s.start();WX.rainSrc=s;WX.rainG=g}
 if(WX.rainG)WX.rainG.gain.value=(on&&!muted&&!inShop)?WX.v*.13:0}catch(e){}}
function weatherTick(dt){
 WX.t-=dt;if(WX.t<=0){WX.t=rnd(70,150);WX.tg=Math.random()<.38?rnd(.55,1):0;if(WX.tg>0)toast('Começou a chover em Lisboa…',2500)}
 WX.v+=(WX.tg-WX.v)*Math.min(1,dt*.25);if(WX.v<.01&&WX.tg===0)WX.v=0;
 const w=WX.v;rainMesh.visible=w>.02&&!inShop;rainSound(w>.02);
 if(w>.02){rainMat.opacity=.42*w;const cx=camera.position.x,cy=camera.position.y,cz=camera.position.z,a=rainPos,sp=46*dt;
  for(let i=0;i<RAIN_N;i++){const o=i*6;let y=a[o+1]-sp;let x=a[o]-4*dt;if(y<cy-12){y=cy+rnd(10,28);x=cx+rnd(-40,40);a[o+2]=a[o+5]=cz+rnd(-40,40)}a[o]=x;a[o+1]=y;a[o+3]=x-.25;a[o+4]=y-1.1}
  rainGeo.attributes.position.needsUpdate=true;
  }
 if(w>.55){WX.lt-=dt;if(WX.lt<=0){WX.lt=rnd(7,22);WX.fl=1;setTimeout(thunder,rnd(300,1800))}}
 if(WX.fl>0)WX.fl=Math.max(0,WX.fl-dt*3.2)}
const FLC=new T.Color(.9,.92,1);
function weatherPost(){const w=WX.v;if(w>.02){scene.fog.color.lerp(GREY,w*.7);scene.fog.near=140*(1-.7*w);scene.fog.far=1500-1050*w;sun.intensity*=(1-.6*w);hemi.intensity*=(1-.25*w)}else{scene.fog.near=140;scene.fog.far=1500}
 if(WX.fl>0){const f=WX.fl>.5?(WX.fl-.5)*2:(WX.fl>.2?.5*(Math.sin(WX.fl*40)>0?1:.2):0);hemi.intensity+=f*3.5;scene.fog.color.lerp(FLC,f*.7)}}
// ---- metro ----
const MET=[];
function addMetro(name,x,z){const g=new T.Group();g.position.set(x,0,z);scene.add(g);const dk=mats0(0x2a2f36,.6),st=mats0(0xd9d4c8,.8);
 bx(3.2,.5,3,st,0,.25,0,g,false);bx(.3,2.6,.3,dk,-1.4,1.3,-1.2,g,false);bx(.3,2.6,.3,dk,1.4,1.3,-1.2,g,false);bx(3.2,.25,2.4,mats0(0x9a1c24,.6),0,2.7,-1.2,g,false);
 bx(2.4,1.7,.1,new T.MeshBasicMaterial({color:0x090909}),0,1.2,-2.2,g,false);ptxt(g,'METRO  M','#9a1c24','#ffffff',2.6,.55,0,3.2,-1.2,0);ptxt(g,name.toUpperCase(),'#1d2630','#ffe9a8',2.6,.3,0,2.62,.03,0);
 const a={kind:'metro',x,z,ry:0,cool:0,txt:'E — Metro: '+name+' (€2, viaja até à próxima estação)',mi:MET.length,name};IA.push(a);MET.push(a);LM.push({n:'Metro '+name,x,z})}
function buildMetro(){const find=(t,d)=>{for(const k in SPECIAL)if(SPECIAL[k]===t){const [i,j]=k.split(',').map(Number);return[i,j]}return d};
 const bel=find('belem',[1,8]),nac=find('nacoes',[8,4]);
 const L=[['Cais do Sodré',4,8],['Marquês de Pombal',3,4],['Rossio',5,7],['Alvalade',6,2],['Belém',bel[0]+1,bel[1]+1],['Oriente',nac[0]+1,nac[1]+1]];
 for(const [n,a,b] of L)addMetro(n,R[Math.min(N-1,a)]+8.2,R[Math.min(N-1,b)]+8.2)}
function useMetro(a){if(P.money<2){toast('Sem dinheiro para o bilhete',1600);return}if(stars>=3){toast('A polícia está à tua espera no metro!',2000);return}
 const d=MET[(a.mi+1)%MET.length];P.money-=2;EV.metro=(EV.metro||0)+1;playerSay('Próxima paragem: '+d.name);
 withFade(()=>{P.x=d.x+1.2;P.z=d.z+3.2;P.vx=P.vz=0;P.g.position.set(P.x,0,P.z);toast('🚇 Chegaste a '+d.name,2600)})}
// ---- azulejos escondidos ----
const AZK='lcc_az_v1';let AZsaved=[];try{AZsaved=JSON.parse(localStorage.getItem(AZK)||'[]')||[]}catch(e){}
const AZ={n:AZsaved.length,list:[],tot:32};
function azTex(){const c=document.createElement('canvas');c.width=c.height=128;const x=c.getContext('2d');x.fillStyle='#f4f1e6';x.fillRect(0,0,128,128);x.strokeStyle='#1f4fa8';x.fillStyle='#1f4fa8';x.lineWidth=6;x.strokeRect(5,5,118,118);
 for(const [px,py] of[[64,64]]){for(let i=0;i<8;i++){x.save();x.translate(px,py);x.rotate(i*PI/4);x.beginPath();x.ellipse(0,26,9,24,0,0,7);x.stroke();x.restore()}x.beginPath();x.arc(px,py,9,0,7);x.fill()}
 for(const [px,py] of[[22,22],[106,22],[22,106],[106,106]]){x.beginPath();x.arc(px,py,7,0,7);x.fill()}return new T.CanvasTexture(c)}
function buildAzulejos(){let s=20241224;const rd=()=>{s=(s*1664525+1013904223)>>>0;return s/4294967296};const tex=azTex();
 const mat=new T.MeshBasicMaterial({map:tex}),beam=new T.MeshBasicMaterial({color:0x6aa8ff,transparent:true,opacity:.22,depthWrite:false,blending:T.AdditiveBlending});
 for(let i=0;i<AZ.tot;i++){let x,z;if(i<26){const axis=rd()<.5,rk=1+Math.floor(rd()*(N-1)),side=rd()<.5?-1:1,sv=-300+rd()*600,off=R[rk]+side*9.5;x=axis?off:sv;z=axis?sv:off}
  else{x=SBX[1+Math.floor(rd()*9)]+(rd()<.5?-6:6);z=SBZ[Math.floor(rd()*9)]+rd()*40}
  const g=new T.Group();g.position.set(x,0,z);const m=new T.Mesh(boxG,mat);m.scale.set(.7,.7,.08);m.position.y=1.2;g.add(m);const b=new T.Mesh(new T.CylinderGeometry(.35,.35,7,10,1,true),beam);b.position.y=3.5;g.add(b);scene.add(g);
  const o={g,m,x,z,i,got:AZsaved.includes(i)};if(o.got)g.visible=false;AZ.list.push(o)}}
function azTick(dt){if(state!=='play'||inShop)return;const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;for(const o of AZ.list){if(o.got)continue;o.m.rotation.y+=dt*2;o.m.position.y=1.2+Math.sin(time*2+o.i)*.15;
  if(Math.abs(px-o.x)<1.8&&Math.abs(pz-o.z)<1.8){o.got=true;o.g.visible=false;AZ.n++;AZsaved.push(o.i);try{localStorage.setItem(AZK,JSON.stringify(AZsaved))}catch(e){}P.money+=500;
   if(AZ.n>=AZ.tot){P.money+=25000;toast('🏆 Apanhaste TODOS os azulejos! +€25 000',5000)}else toast('🟦 Azulejo '+AZ.n+'/'+AZ.tot+'  +€500',2200)}}}
// ---- pombos ----
const PIG=[];
function buildPigeons(){const gm=mats0(0x8d95a0,.9),dm=mats0(0x555c66,.9),bk=mats0(0xd6a05a,.8);const spots=[];
 for(const k in SPECIAL){const t=SPECIAL[k];if(t==='plaza'||t==='rossio'||t==='park'){const [i,j]=k.split(',').map(Number);spots.push([BC[i],BC[j]])}}
 spots.push([CRX,CRZ+30],[SBX[3]+30,SBZ[2]+30],[SBX[8]+30,SBZ[1]+30]);
 for(const [cx,cz] of spots)for(let n=0;n<7;n++){const g=new T.Group(),bd=bx(.34,.2,.2,gm,0,.17,0,g,false),hd=bx(.1,.1,.1,dm,.17,.3,0,g,false);bx(.05,.03,.05,bk,.24,.29,0,g,false);const tl=bx(.2,.04,.1,dm,-.24,.17,0,g,false);
  const wl=bx(.22,.03,.14,dm,0,.24,.13,g,false),wr=bx(.22,.03,.14,dm,0,.24,-.13,g,false);const x=cx+rnd(-14,14),z=cz+rnd(-14,14);g.position.set(x,0,z);g.rotation.y=rnd(0,6.28);scene.add(g);
  PIG.push({g,hd,wl,wr,x,z,hx:x,hz:z,y:0,vy:0,fl:0,ph:rnd(0,6)})}}
function pigTick(dt){if(state!=='play')return;const px=P.veh?P.veh.x:P.x,pz=P.veh?P.veh.z:P.z;
 for(const p of PIG){const d=Math.hypot(px-p.x,pz-p.z);if(d>150){continue}
  if(p.fl<=0&&d<(P.veh?9:4.5)){p.tot=p.fl=rnd(2.2,3.6);const a=Math.atan2(p.x-px,p.z-pz)+rnd(-.5,.5);p.dx=Math.sin(a)*6;p.dz=Math.cos(a)*6;p.g.rotation.y=Math.atan2(-p.dz,p.dx)}
  if(p.fl>0){p.fl-=dt;p.y=4.5*Math.sin(PI*clamp(1-p.fl/p.tot,0,1));p.x+=p.dx*dt;p.z+=p.dz*dt;const f=Math.sin(time*35)*.9;p.wl.rotation.x=f;p.wr.rotation.x=-f;p.wl.position.y=p.wr.position.y=.26;if(p.fl<=0){p.y=0;p.hx=p.x;p.hz=p.z}}
  else{p.wl.rotation.x=p.wr.rotation.x=0;p.ph+=dt;p.hd.position.y=.3-Math.max(0,Math.sin(p.ph*5))*.1;p.hd.position.x=.17+Math.max(0,Math.sin(p.ph*5))*.05;if(Math.sin(p.ph*.7)>.96){p.x+=Math.cos(p.g.rotation.y)*dt*.6;p.z-=Math.sin(p.g.rotation.y)*dt*.6}}
  p.g.position.set(p.x,p.y,p.z)}}
// ---- esconderijo (limpa estrelas) ----
function addHide(x,z,ry){const g=new T.Group();g.position.set(x,0,z);g.rotation.y=ry;scene.add(g);bx(4.2,3.4,3,mats0(0x3a3f4a,.7),0,1.7,0,g,false);bx(2.6,2.6,.1,mats0(0x1a1d22,.6),0,1.3,1.52,g,false);bx(4.5,.3,3.3,mats0(0xe0b020,.6),0,3.5,0,g,false);ptxt(g,'LAVAGEM · PINTURA','#e0b020','#14161a',3.8,.6,0,3.1,1.53);
 IA.push({kind:'hide',x:x+Math.sin(ry)*2.6,z:z+Math.cos(ry)*2.6,ry,cool:0,txt:'E — Esconderijo: €500 para limpar o procurado'});LM.push({n:'Esconderijo (limpa ★)',x,z})}
function useHide(a){if(stars<=0){toast('Não estás a ser procurado',1600);return}if(P.money<500){toast('Precisas de €500',1600);return}P.money-=500;
 withFade(()=>{clearCops();updStars();toast('Esperas lá dentro… o procurado foi limpo',3000);playerSay('Aqui ninguém me vê.')})}
// ---- monumentos ----
function buildMonuments(){const st=mats0(0xe8dcc0,.85),dk=mats0(0x4d4a40,.6,.3),gr=mats0(0x7a5a2a,.5,.5);const pc=[BC[4],BC[8]];
 {const g=new T.Group();g.position.set(pc[0],0,pc[1]+22);scene.add(g);bx(5,12,5,st,-9,6,0,g);bx(5,12,5,st,9,6,0,g);bx(23,5,5,st,0,12.5,0,g);bx(24,1,6,st,0,15.5,0,g);bx(8,5,5.4,st,0,17.8,0,g);bx(3.2,3,.6,gr,0,17.5,2.8,g);ptxt(g,'VICTORIAE','#e8dcc0','#4d3a1a',6,.8,0,13,2.55);
  for(const sx of[-1,1]){bx(1.2,3,1.2,st,sx*3.3,14.8,0,g)}}
 {const g=new T.Group();g.position.set(pc[0],0,pc[1]-6);scene.add(g);bx(5,1.2,9,st,0,.6,0,g);bx(3.6,4,7.4,st,0,3.2,0,g);const b=mats0(0x3f5a45,.5,.4);bx(1.2,1.6,3.2,b,0,6.8,0,g);bx(.9,.9,.9,b,0,7.6,1.6,g);bx(.5,.5,1.2,b,0,8,1.6,g);bx(1,2.2,1,b,0,8.6,-.4,g);bx(.8,.8,.8,b,0,10.2,-.4,g);bx(.3,.3,2,b,0,6.2,1.9,g);for(const sx of[-1,1])for(const sz of[-1,1])bx(.3,1.8,.3,b,sx*.4,5.6,sz*1.1,g)}
 // baloiço de árvores de Natal luminosas no Rossio
 const rz=SPECIAL;for(const k in rz)if(rz[k]==='rossio'){const [i,j]=k.split(',').map(Number);const x=BC[i],z=BC[j];const g=new T.Group();g.position.set(x+10,0,z+10);scene.add(g);const gm=mats0(0x1f6b34,.8);bx(5,1.2,5,gm,0,3,0,g);bx(3.4,1.2,3.4,gm,0,4.2,0,g);bx(2,1.2,2,gm,0,5.4,0,g);bx(.9,.9,.9,new T.MeshBasicMaterial({color:0xffd54a}),0,6.4,0,g);bx(.6,2,.6,mats0(0x4b2f18),0,1,0,g)}}

// ================= DIÁLOGOS COM NPCs =================
let dlgOpen=false,DG=null;
const NAMES=['Joana','Miguel','Inês','Tiago','Beatriz','Rui','Sofia','Nuno','Carla','Pedro','Marta','Duarte','Teresa','Vasco','Rita','Filipe','Ana','Hugo','Cláudia','Zé'];
const PERS=['simpatico','simpatico','turista','rabugento','nervoso','velhote','sporting','benfica','simpatico','turista'];
function getPers(n){if(!n.pers){n.pers=pick(PERS);n.nm=pick(NAMES);n.fan=n.pers==='sporting'?'scp':n.pers==='benfica'?'slb':pick(['slb','scp','nenhum','nenhum']);n.rel=0;n.gave=0}return n.pers}
const PTAG={simpatico:'simpático',turista:'turista',rabugento:'rabugento',nervoso:'nervoso',velhote:'reformado',sporting:'sportinguista',benfica:'benfiquista'};
const D_GREET={simpatico:['Olá! Em que posso ajudar?','Bom dia! Tudo bem consigo?','Boa! Diga lá, diga lá.'],turista:['Hello! Quer dizer, olá! Fala inglês? Brincadeira, fale à vontade.','Olá! Estou perdido, mas a adorar Lisboa!'],rabugento:['Que é que quer?','Hmm. Tenho pressa, seja rápido.','Diga lá, mas não demore.'],nervoso:['Ah! Que susto! Olá… precisa de alguma coisa?','O quê? Quem? Ah, olá.'],velhote:['Então, rapaz? Chega-te para cá, que já não ouço bem.','Ora viva! No meu tempo isto era tudo diferente.'],sporting:['Olá! Leão ao peito, como vê!','Boas! Se for para falar de bola, é comigo.'],benfica:['Boas! Águia ao peito, como vê!','Olá! Ontem a Luz estava um espetáculo.']};
const D_CHAT={simpatico:['Vou andando, a aproveitar o dia. Lisboa nunca desilude.','Não me posso queixar. Fui ao café, comi um pastel de nata, o dia já está ganho.','Tudo bem, obrigado por perguntar! Hoje em dia ninguém pergunta.'],turista:['Fantástico! Já subi ao elétrico 28 e comi mais pastéis do que devia.','Perdi-me três vezes hoje, mas tudo bem, as vistas compensam.','Tudo ótimo! Só estas ladeiras é que me matam as pernas.'],rabugento:['Mal. O trânsito, os turistas, o preço das bicas. Quer mais?','Podia estar melhor. Podia estar em casa.','Ando farto desta cidade… mas não vivia noutra.'],nervoso:['Eu? Bem, bem! Só ando um bocadinho assustado com o que se passa.','Dizem que anda aí gente armada. Eu só quero chegar a casa.','Tenho o coração aos saltos. Muito café, acho eu.'],velhote:['Vou levando. As costas já não ajudam, mas a cabeça está boa.','Hoje fui ver os pombos. É o meu passatempo preferido.','Bem, filho. A reforma dá para o café e pouco mais.'],sporting:['Muito bem! Quando o Sporting ganha, o mundo é mais bonito.','Ótimo! Hoje até o café me soube a título.'],benfica:['Excelente! Quando o Benfica ganha, até o trânsito parece mais leve.','Ótimo! Hoje a Luz vai estar cheia.']};
const D_NOWAY={turista:['Desculpe, também sou de fora! Pergunte a outra pessoa.','Não faço ideia. Eu próprio estou a seguir o telemóvel.'],nervoso:['Eu… não sei, desculpe, não consigo pensar agora!']};
const D_JOKE=['Sabe porque é que o pastel de nata nunca se perde? Porque tem sempre o caminho… da canela.','Um turista pergunta: «Isto é a Baixa?». Respondem: «Não, é a Baixa… de bateria do telemóvel dele.»','Em Lisboa só há duas estações: o verão e o Verão a sério.','Sabe qual é o animal mais rápido de Lisboa? A gaivota que lhe rouba a bifana.','O elétrico 28 chegou a horas… foi o que me disseram. Eu ainda estou à espera.','Porque é que o lisboeta nunca se zanga com as ladeiras? Porque no fim está sempre a descer… ou a queixar-se.','O que diz um semáforo ao outro? «Não olhes, estou a mudar!»','Fui ao médico e disse-me para evitar emoções fortes. Agora só vou ver o Benfica ou o Sporting a meio da tabela.'];
const D_FOOT={slb:['Sou do Benfica até ao fim! A Luz é a minha segunda casa.','Benfica, claro! Já perdi a voz muitas vezes naquele estádio.'],scp:['Sporting! Em Alvalade vive-se o futebol como deve ser.','Leão desde pequenino. E tu, és de que lado?'],nenhum:['Futebol? Prefiro um bom bacalhau. Mas dizem que há jogo todos os dias.','Não sou muito de bola, mas toda a gente aqui tem opinião.']};
const D_RAIN=['Com esta chuva até os pombos se abrigam!','Lisboa à chuva é traiçoeira: a calçada fica um sabão.','Eu avisei que ia chover. Os joelhos nunca falham.'];
const D_NIGHT=['Já é tarde, tenha cuidado nestas ruas.','De noite Lisboa é outra cidade. Mais bonita, mais perigosa.'];
const D_COPS=['Eu vi a polícia à sua procura! Não me meta em sarilhos.','Está a ser perseguido? Afaste-se de mim!'];
const D_IDLE2=['Alguém viu o meu guarda-chuva?','Aquele elétrico vai cheio outra vez.','Tenho de passar no multibanco.','Já provou a ginjinha? Faz milagres.','Este sol dá-me vontade de ir à praia.','As gaivotas estão cada dia mais atrevidas.','Não há nada como um café e um pastel de nata.','Ouvi dizer que escondem azulejos pela cidade…','Que filas no metro hoje!','Desculpe, sabe as horas?','Os preços estão pela hora da morte.','Dizem que há jogo todos os dias na Luz.','Já viu o Cristo Rei do outro lado do rio?','Ai, estas ladeiras vão acabar comigo.'];
for(const l of D_IDLE2)IDLE.push(l);
const D_PIDLE={rabugento:['Isto está uma vergonha…','Cada vez há mais turistas.','Já ninguém tem educação.'],nervoso:['Ouviu aquilo? Foi um tiro?','Há muita gente estranha por aqui.'],velhote:['No meu tempo isto era tudo diferente.','Vou dar de comer aos pombos.'],turista:['Wow, que vista!','Onde fica o Pastéis de Belém?'],sporting:['Hoje o Sporting ganha!','Sporting até morrer!'],benfica:['Hoje a Luz enche!','Benfica é o maior!']};
function idleLine(n){const p=getPers(n);if(WX.v>.3&&Math.random()<.5)return pick(D_RAIN);if(night>.6&&Math.random()<.3)return pick(D_NIGHT);if(stars>0&&Math.random()<.45)return pick(D_COPS);if(D_PIDLE[p]&&Math.random()<.4)return pick(D_PIDLE[p]);return pick(IDLE)}
function nsay(n,txt){bubble(n,txt,4);subtitle(n.nm,txt);speak(txt,n.pitch,n.vi,.95+(n.pitch-.8)*.2);dlgLog(n.nm,txt)}
let dlgEl=null,dlgLogEl,dlgOpts;
function dlgBuild(){dlgEl=document.createElement('div');dlgEl.style.cssText='position:fixed;left:50%;bottom:14px;transform:translateX(-50%);width:min(700px,94vw);background:rgba(10,14,22,.93);border:1px solid #3a4a66;border-radius:12px;color:#fff;font:15px system-ui,sans-serif;padding:12px 14px;z-index:70;display:none;box-shadow:0 8px 30px #000a';
 dlgEl.innerHTML='<div id="dlgH" style="font-weight:700;margin-bottom:6px;color:#ffd77a"></div><div id="dlgL" style="min-height:60px;max-height:120px;overflow:auto;margin-bottom:8px;line-height:1.35"></div><div id="dlgO" style="display:grid;grid-template-columns:1fr 1fr;gap:6px"></div>';document.body.appendChild(dlgEl);dlgLogEl=dlgEl.querySelector('#dlgL');dlgOpts=dlgEl.querySelector('#dlgO');
 dlgOpts.addEventListener('click',e=>{const b=e.target.closest('button');if(b)dlgPick(+b.dataset.i)});dlgEl.addEventListener('pointerdown',e=>e.stopPropagation())}
function dlgLog(who,txt){if(!dlgLogEl)return;const d=document.createElement('div');d.innerHTML='<b style="color:'+(who==='Tu'?'#8fd1ff':'#ffd77a')+'">'+who+':</b> '+txt;dlgLogEl.appendChild(d);while(dlgLogEl.children.length>4)dlgLogEl.removeChild(dlgLogEl.firstChild);dlgLogEl.scrollTop=1e5}
function dlgSet(list){if(!DG)return;DG.opts=list;dlgOpts.innerHTML='';list.forEach((o,i)=>{const b=document.createElement('button');b.dataset.i=i;b.textContent=(i+1)+'. '+o[0];b.style.cssText='background:#1b2740;color:#fff;border:1px solid #3a4a66;border-radius:8px;padding:8px;font:14px system-ui;text-align:left;cursor:pointer';dlgOpts.appendChild(b)})}
function dlgMain(){if(!DG)return;dlgSet([['Perguntar como vai o dia','chat'],['Pedir indicações','dir'],['Perguntar as novidades','news'],['Falar de futebol','foot'],['Pedir uma piada','joke'],['Pedir dinheiro emprestado','beg'],['Ameaçar','threat'],['Despedir-me','bye']])}
function openDlg(n){if(dlgOpen)return;if(!dlgEl)dlgBuild();const p=getPers(n);dlgOpen=true;DG={n,busy:false,opts:[]};n.talk=9999;n.g.rotation.y=Math.atan2(P.x-n.x,P.z-n.z);try{document.exitPointerLock&&document.exitPointerLock()}catch(e){}
 dlgEl.style.display='block';dlgEl.querySelector('#dlgH').textContent=n.nm+' · '+PTAG[p];dlgLogEl.innerHTML='';$('prompt').style.display='none';
 let g=pick(D_GREET[p]||D_GREET.simpatico);if(stars>0)g=pick(D_COPS);nsay(n,g);dlgMain()}
function closeDlg(){if(!dlgOpen)return;dlgOpen=false;if(DG&&DG.n)DG.n.talk=1;dlgEl.style.display='none';DG=null}
function dlgPick(i){if(!DG||DG.busy||!DG.opts[i])return;const [txt,id,arg]=DG.opts[i];const n=DG.n,p=n.pers;
 if(id==='bye'){playerSay(pick(['Obrigado, até logo!','Boa continuação!','Adeus!']));dlgLog('Tu',txt);nsay(n,p==='rabugento'?'Finalmente. Adeus.':pick(['Até à próxima!','Cuidado por aí!','Vá com Deus!']));setTimeout(closeDlg,1800);DG.busy=true;return}
 if(id==='back'){dlgMain();return}
 dlgLog('Tu',txt);DG.busy=true;const reply=()=>{DG.busy=false};
 if(id==='dir'){const L=LM.slice().sort(()=>Math.random()-.5).slice(0,6).map(l=>[l.n,'goto',l]);L.push(['Voltar','back']);DG.busy=false;nsay(n,p==='turista'||p==='nervoso'?pick(D_NOWAY[p]):'Diga lá, para onde quer ir?');if(p==='turista'||p==='nervoso'){dlgMain()}else dlgSet(L);return}
 if(id==='goto'){const l=arg,dx=l.x-P.x,dz=l.z-P.z,d=Math.hypot(dx,dz),dirn=Math.abs(dx)>Math.abs(dz)?(dx>0?'este (direita no mapa)':'oeste (esquerda no mapa)'):(dz>0?'sul (para baixo no mapa)':'norte (para cima no mapa)');
  setWaypoint(l.x,l.z,l.n);setTimeout(()=>{nsay(n,'Ora, '+l.n+'? Fica a uns '+(Math.round(d/10)*10)+' metros para '+dirn+'. Marquei-lhe no mapa!');n.rel++;playerSay('Muito obrigado!');dlgMain();reply()},900);playerSay('Sabe onde fica '+l.n+'?');return}
 let line='',fn=null;
 if(id==='chat'){line=pick(D_CHAT[p]||D_CHAT.simpatico);if(WX.v>.3)line+=' E esta chuva, hã?';n.rel++;playerSay('Então, como vai o dia?')}
 else if(id==='news'){const opts=[()=>pick(NEWS),()=>'Dizem que há azulejos azuis escondidos por aí. Já apanhou '+AZ.n+' de '+AZ.tot+'?',()=>'Se tiver a polícia atrás, há uma lavagem onde limpam tudo por €500.',()=>'O metro leva-o a vários sítios por €2. Prático!',()=>{const w=BKP();if(w){setWaypoint(w.x,w.z,'Banco');return 'Cuidado, vi movimento estranho no banco ali perto… marquei-o no mapa. Não ouviu isto de mim!'}return 'Hoje está tudo calmo, graças a Deus.'},()=>'Há jogo todos os dias na Luz e em Alvalade. Bilhete a €15!'];line=pick(opts)();n.rel++;playerSay('Há novidades?')}
 else if(id==='foot'){const f=n.fan;line=pick(D_FOOT[f]);if(f!=='nenhum'&&Math.random()<.5)line+=' Há jogo todos os dias, a 2 minutos!';n.rel+=f==='nenhum'?0:1;playerSay('Gosta de futebol?')}
 else if(id==='joke'){line=pick(D_JOKE);if(p==='rabugento')line='Piadas? Está bem… '+line;n.rel++;playerSay('Conte-me uma piada.')}
 else if(id==='beg'){playerSay('Podia emprestar-me uns trocos?');const base={simpatico:.5,velhote:.45,turista:.3,sporting:.3,benfica:.3,nervoso:.15,rabugento:.05}[p]||.3;
  if(n.gave){line='Já lhe dei dinheiro! Não abuse.'}
  else if(Math.random()<base+n.rel*.12){const m=Math.floor(rnd(10,45)/5)*5;P.money+=m;n.gave=1;line=pick(['Tome lá €'+m+', mas é só desta vez.','Está bem… aqui tem €'+m+'. Boa sorte!']);toast('+€'+m,1500)}
  else line=p==='rabugento'?'Pedir dinheiro? Vá trabalhar!':pick(['Desculpe, não tenho trocos.','Hoje não posso, a carteira está vazia.'])}
 else if(id==='threat'){playerSay(P.wi>=0?'Passa a carteira, já!':'Dá-me o dinheiro!');
  if(P.wi>=0){const m=Math.floor(rnd(40,220));P.money+=m;crime(10);line='Não me faça mal! Leve tudo, são €'+m+'!';toast('Assaltaste: +€'+m,2000);fn=()=>{n.flee=12;closeDlg()}}
  else line=pick(p==='velhote'?['Ó rapaz, tens alguma coisa na cabeça? Vai-te embora!']:['Tá a gozar comigo? Nem armado vem!','Ahah, essa foi boa. Desapareça!'])}
 setTimeout(()=>{nsay(n,line);if(fn)setTimeout(fn,1600);else{setTimeout(()=>{reply();if(dlgOpen&&DG&&DG.opts.length===0)dlgMain()},700)}},id==='chat'||id==='news'||id==='foot'||id==='joke'||id==='beg'||id==='threat'?1400:200);
 if(!fn&&id!=='dir'&&id!=='goto')dlgMain()}
function talk(){if(P.veh||inShop||dlgOpen)return;let b=null,bd=5;for(const n of npcs){if(n.dead||n.flee>0)continue;const d=Math.hypot(n.x-P.x,n.z-P.z);if(d<bd){bd=d;b=n}}if(b)openDlg(b);else toast('Ninguém por perto para falar',1200)}

// ================= LOOP =================
let last=performance.now();
let fpsAvg=60,qT=0,shadowOff=false;
function adaptQ(rawdt,dt0){fpsAvg+=((1/Math.max(rawdt,.001))-fpsAvg)*.05;qT+=rawdt;if(qT<2)return;qT=0;
 if(fpsAvg<34&&PR>.6){PR=Math.max(.6,PR-.2);renderer.setPixelRatio(PR);renderer.setSize(innerWidth,innerHeight)}
 else if(fpsAvg<24&&!shadowOff){shadowOff=true;sun.castShadow=false;scene.traverse(o=>{if(o.material){const ms=Array.isArray(o.material)?o.material:[o.material];ms.forEach(m=>m.needsUpdate=true)}})}}
function loop(now){requestAnimationFrame(loop);const rawdt=(now-last)/1000;let dt=Math.min(.05,rawdt);last=now;if(rawdt>0&&rawdt<1)adaptQ(rawdt);
 try{if(started||true){if(state==='menu'){time+=dt;animWorld(dt);updTime(dt);const a=time*.1;camera.position.set(Math.sin(a)*120,75,200+Math.cos(a)*120);camera.lookAt(0,12,200);camera.fov=65;camera.updateProjectionMatrix();sun.position.set(lightDir.x*200,lightDir.y*200,lightDir.z*200);sun.target.position.set(0,0,0);sky.position.copy(camera.position);
   for(const v of vehicles)if(v.ctl==='ai'){driveAI(v,dt);v.g.position.set(v.x,H(v.x,v.z),v.z);v.g.rotation.y=v.h}}
  else{if(inShop)interiorTick(dt);else if(MT)matchTick(dt);else if(!mapOpen&&!shopOpen&&!phoneOpen&&!dlgOpen)update(dt);phoneTick(dt);if(state==='play'){storyTick(dt);animWorld(dt);azTick(dt);pigTick(dt)}weatherTick(dt);if(mapOpen){mapT-=dt;if(mapT<=0){mapT=.4;drawMap()}}hudT-=dt;if(hudT<=0){hudT=.05;hud()}}}}catch(e){console.error(e);showErr('Erro no jogo: '+(e&&e.message)+' '+((e&&e.stack)||'').split('\n')[1])}
 renderer.render(scene,camera)}
// init world population
updStars();setWeapon(0);radioTick();ttsPump();
buildIA();buildGulls();buildBoats();buildMetro();buildAzulejos();buildPigeons();buildMonuments();addHide(R[2]+9,R[7]+9,-PI/2);addHide(SBX[6]+8,SBZ[5]+30,PI);const hadSave=loadGame();if(hadSave){$('play').textContent='CONTINUAR';$('newg').style.display='inline-block'}
for(let i=0;i<(isTouch?34:55);i++)spawnNPC(false);
for(let i=0;i<(isTouch?20:30);i++)spawnAI(false);
P.g.position.set(P.x,0,P.z);
for(let i=0;i<30;i++)spawnParked();for(let i=0;i<22;i++)spawnParkedS();for(let i=0;i<12;i++)addPickup('h');for(let i=0;i<10;i++)addPickup('a');for(let i=0;i<28;i++)addPickup('c');
missionOffer();updTime(0);
requestAnimationFrame(loop);
})();
</script>
</body>
</html>
