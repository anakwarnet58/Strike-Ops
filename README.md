# 🎯 STRIKE OPS - Tactical FPS

Game FPS 3D berbasis browser dalam **satu file HTML**, dibuat dengan Three.js. Bisa dimainkan di HP (kontrol sentuh) maupun desktop (keyboard + mouse), tanpa install apa pun.

## ✨ Fitur

- **Wave survival**: musuh datang bergelombang dan makin banyak serta makin cepat tiap wave
- **Musuh mudah terlihat**: rompi oranye, penanda merah melayang, health bar, dan radar di pojok layar
- **AI musuh**: mengejar pemain, menyusuri penghalang, strafing, dan hanya menembak kalau ada garis pandang
- **Peluru terhalang** tembok, gedung, dan peti. Ada headshot, recoil, reload, stamina, sprint, jongkok, dan lompat
- **Efek visual**: peta malam hari dengan lampu, jendela gedung menyala, partikel, tracer, dan muzzle flash
- **Audio prosedural**: semua suara dibuat lewat WebAudio, tanpa file audio eksternal

## 📱 Optimasi untuk HP

- Mode grafis ringan otomatis aktif di perangkat sentuh (tanpa bayangan, material lebih murah, lampu palsu berbasis sprite)
- Resolusi dinamis: turun otomatis saat FPS rendah, naik lagi saat lega
- Object pooling untuk partikel dan tracer (minim lag akibat garbage collection)
- Kontrol multitouch: joystick melayang, geser layar kanan untuk membidik, dan tahan **FIRE** sambil geser untuk membidik
- Mendukung layar dengan notch (safe-area) dan memberi petunjuk untuk memutar ke landscape

## 🎮 Kontrol

| | Desktop | HP |
|---|---|---|
| Bergerak | `W A S D` | Joystick kiri |
| Membidik | Mouse | Geser layar kanan |
| Tembak | Klik kiri | Tombol **FIRE** |
| Reload | `R` | Tombol **RELOAD** |
| Sprint | `Shift` | Tombol **SPRINT** |
| Lompat | `Spasi` | Tombol **LOMPAT** |
| Jongkok | `C` | Tombol **JONGKOK** |

## 🚀 Cara Menjalankan

1. Buka `fps-game.html` langsung di browser (butuh koneksi internet untuk memuat Three.js dari CDN), **atau**
2. Aktifkan **GitHub Pages** di repo ini, lalu buka URL-nya dari HP.

Opsional: tambahkan `?q=low` atau `?q=high` di URL untuk memaksa mode grafis ringan atau tinggi.

## 🛠️ Teknologi

- [Three.js](https://threejs.org/) r128
- HTML5 Canvas, WebGL, WebAudio, dan Pointer Events
- Vanilla JavaScript, tanpa build tool maupun dependensi lain

## 📝 Catatan

Game ini masih dalam pengembangan. Masukan dan pull request sangat diterima.


<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#000000">
<title>STRIKE OPS - Tactical FPS</title>
<meta name="claude:search" content="STRIKE OPS is a 3D first-person shooter that runs in the browser, with touch controls for phones and keyboard and mouse on desktop. You fight waves of orange-vested enemies in a night-time arena with buildings and crates, using a radar to spot them. It looks like a low-poly tactical shooter, similar to a simple Call of Duty style wave survival game.">

<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  :root { --sal: env(safe-area-inset-left, 0px); --sar: env(safe-area-inset-right, 0px); --sat: env(safe-area-inset-top, 0px); --sab: env(safe-area-inset-bottom, 0px); }
  html,body { width:100%; height:100%; overflow:hidden; background:#000; font-family:'Segoe UI',Arial,sans-serif; touch-action:none; overscroll-behavior:none; -webkit-user-select:none; user-select:none; -webkit-touch-callout:none; -webkit-tap-highlight-color:transparent; }
  #game-canvas { display:block; position:fixed; left:0; top:0; }
  body.touch .desk-only { display:none; }
  body:not(.touch) .touch-only { display:none; }

  /* ============ MENU ============ */
  #menu {
    position:fixed; inset:0; z-index:50; display:flex; flex-direction:column;
    align-items:center; justify-content:center; text-align:center; color:#e8e8e8;
    background:radial-gradient(ellipse at center, #1a2f1a 0%, #0a120a 70%, #000 100%);
  }
  #menu h1 {
    font-size:clamp(34px, 9vw, 64px); letter-spacing:.18em; font-weight:900; color:#d8d2b8;
    text-shadow:0 0 30px rgba(210,190,90,.5), 0 4px 0 #2a2416;
  }
  #menu h1 span { color:#c9a227; }
  #menu .sub { margin-top:6px; letter-spacing:6px; font-size:13px; color:#8a9a7a; }
  #menu .controls-info {
    margin-top:30px; font-size:14px; color:#b8b8a8; line-height:1.9;
    background:rgba(0,0,0,.45); padding:18px 40px; border:1px solid #3a4a3a; border-radius:4px;
  }
  #menu .controls-info b { color:#c9a227; }
  #play-btn {
    margin-top:34px; padding:16px 70px; font-size:20px; font-weight:800; letter-spacing:4px;
    color:#111; background:linear-gradient(#d4af37,#a8862a); border:none; border-radius:3px;
    cursor:pointer; box-shadow:0 0 25px rgba(212,175,55,.4); transition:.15s;
  }
  #play-btn:hover { transform:scale(1.05); box-shadow:0 0 40px rgba(212,175,55,.7); }
  @media (max-height:520px) {
    #menu .sub { font-size:11px; letter-spacing:4px; }
    #menu .controls-info { margin-top:12px; padding:10px 22px; font-size:12px; line-height:1.6; }
    #play-btn { margin-top:14px; padding:12px 50px; font-size:17px; }
  }

  /* ============ HUD ============ */
  #hud { position:fixed; inset:0; z-index:10; pointer-events:none; display:none; }
  #crosshair { position:absolute; left:50%; top:50%; transform:translate(-50%,-50%); width:26px; height:26px; }
  #crosshair::before, #crosshair::after { content:''; position:absolute; background:rgba(255,255,255,.85); box-shadow:0 0 4px #000; }
  #crosshair::before { left:50%; top:0; width:2px; height:100%; transform:translateX(-50%); }
  #crosshair::after { top:50%; left:0; height:2px; width:100%; transform:translateY(-50%); }
  .hud-panel { position:absolute; background:rgba(0,0,0,.45); padding:12px 18px; border:1px solid rgba(255,255,255,.15); border-radius:3px; color:#fff; }
  #health-box { left:24px; bottom:24px; min-width:220px; }
  .bar-label { font-size:11px; letter-spacing:2px; color:#aaa; display:flex; justify-content:space-between; }
  .bar { margin-top:5px; height:14px; background:#222; border:1px solid #444; border-radius:2px; overflow:hidden; }
  .bar-fill { height:100%; width:100%; }
  #health-fill { background:linear-gradient(#7ec96a,#4a8a3a); }
  #stamina-fill { background:linear-gradient(#6ab4c9,#3a7a8a); }
  #ammo-box { right:24px; bottom:24px; text-align:right; }
  #ammo-big { font-size:36px; font-weight:900; color:#fff; }
  #ammo-big span { font-size:16px; color:#999; }
  #ammo-label { font-size:11px; letter-spacing:2px; color:#c9a227; }
  #score-box { left:50%; top:14px; transform:translateX(-50%); text-align:center; padding:8px 18px; }
  #wave-label { font-size:11px; letter-spacing:3px; color:#c9a227; }
  #score-num { font-size:26px; font-weight:900; line-height:1.1; }
  #enemy-left { font-size:11px; letter-spacing:2px; color:#ff6b5a; margin-top:2px; }
  #radar { position:absolute; left:calc(var(--sal) + 14px); top:calc(var(--sat) + 14px); width:110px; height:110px; border-radius:50%; }
  #killfeed { position:absolute; right:24px; top:20px; font-size:12px; text-align:right; color:#ffde7a; text-shadow:0 1px 3px #000; }
  #hitmarker { position:absolute; left:50%; top:50%; width:20px; height:20px; transform:translate(-50%,-50%) rotate(45deg); opacity:0; }
  #hitmarker div { position:absolute; background:#fff; box-shadow:0 0 3px #000; }
  #hitmarker .h1 { left:0; top:9px; width:6px; height:2px; }
  #hitmarker .h2 { right:0; top:9px; width:6px; height:2px; }
  #hitmarker .v1 { top:0; left:9px; height:6px; width:2px; }
  #hitmarker .v2 { bottom:0; left:9px; height:6px; width:2px; }
  #damage-overlay { position:fixed; inset:0; z-index:9; pointer-events:none; opacity:0; background:radial-gradient(ellipse at center, transparent 40%, rgba(200,0,0,.55) 100%); }
  #reload-hint { position:absolute; left:50%; bottom:120px; transform:translateX(-50%); color:#ffde7a; font-size:14px; letter-spacing:3px; display:none; text-shadow:0 1px 3px #000; white-space:nowrap; }
  #gameover, #wave-banner { position:fixed; inset:0; z-index:40; display:none; flex-direction:column; align-items:center; justify-content:center; text-align:center; color:#fff; }
  #gameover { background:rgba(0,0,0,.75); }
  #wave-banner { background:rgba(0,0,0,.3); pointer-events:none; }
  #gameover h2 { font-size:clamp(30px,8vw,52px); letter-spacing:8px; color:#c0392b; text-shadow:0 0 30px rgba(200,50,30,.6); }
  #gameover .stats { margin-top:20px; font-size:18px; color:#ccc; line-height:2; }
  #gameover button { margin-top:28px; padding:14px 50px; font-size:16px; letter-spacing:3px; font-weight:700; background:#c9a227; color:#111; border:none; border-radius:3px; cursor:pointer; }
  #wave-banner h2 { font-size:clamp(28px,7vw,44px); letter-spacing:10px; color:#c9a227; }
  #wave-banner p { margin-top:10px; color:#ddd; letter-spacing:3px; }
  #lock-tip { position:fixed; left:50%; top:70%; transform:translateX(-50%); z-index:8; color:rgba(255,255,255,.6); font-size:12px; letter-spacing:2px; display:none; pointer-events:none; }
  #rotate-hint { position:fixed; inset:0; z-index:80; display:none; flex-direction:column; align-items:center; justify-content:center; background:#000; color:#d8d2b8; text-align:center; letter-spacing:3px; font-size:15px; line-height:2; }
  #rotate-hint .ico { font-size:54px; margin-bottom:10px; }
  #err { position:fixed; left:8px; right:8px; top:8px; z-index:200; display:none; background:rgba(150,20,20,.92); color:#fff; font-size:12px; padding:8px 10px; border-radius:4px; pointer-events:none; }

  /* ===== HUD versi HP (lebih ringkas) ===== */
  body.touch #crosshair { width:20px; height:20px; }
  body.touch .hud-panel { padding:6px 10px; }
  body.touch #health-box { left:50%; transform:translateX(-50%); bottom:calc(var(--sab) + 8px); min-width:170px; }
  body.touch #ammo-box { right:calc(var(--sar) + 14px); top:calc(var(--sat) + 14px); bottom:auto; }
  body.touch #ammo-big { font-size:22px; }
  body.touch #killfeed { top:calc(var(--sat) + 70px); right:calc(var(--sar) + 14px); }
  body.touch #radar { width:84px; height:84px; }
  body.touch #score-box { top:calc(var(--sat) + 8px); padding:4px 12px; }
  body.touch #score-num { font-size:20px; }
  body.touch #reload-hint { bottom:80px; }

  /* ============ KONTROL MOBILE ============ */
  #mobile-controls { position:fixed; inset:0; z-index:15; display:none; pointer-events:none; }
  #mobile-controls * { touch-action:none; }
  #joy-zone { position:absolute; left:0; bottom:0; width:42%; height:62%; pointer-events:auto; }
  #look-zone { position:absolute; right:0; top:0; width:58%; height:100%; pointer-events:auto; }
  #joystick { position:absolute; width:110px; height:110px; border-radius:50%; border:2px solid rgba(255,255,255,.35); background:rgba(255,255,255,.08); left:calc(var(--sal) + 60px); bottom:calc(var(--sab) + 50px); pointer-events:none; }
  #joy-stick { position:absolute; width:48px; height:48px; border-radius:50%; background:rgba(255,255,255,.45); left:31px; top:31px; box-shadow:0 0 10px rgba(0,0,0,.5); }
  .mbtn { position:absolute; pointer-events:auto; display:flex; align-items:center; justify-content:center; border-radius:50%; border:2px solid rgba(255,255,255,.35); color:#fff; background:rgba(0,0,0,.35); font-size:9px; font-weight:700; letter-spacing:0; }
  .mbtn.active, .mbtn.down { background:rgba(212,175,55,.55); border-color:#d4af37; }
  #btn-fire { right:calc(var(--sar) + 26px); bottom:calc(var(--sab) + 40px); width:88px; height:88px; font-size:13px; background:rgba(160,40,30,.45); border-color:rgba(255,120,100,.6); }
  #btn-jump { right:calc(var(--sar) + 128px); bottom:calc(var(--sab) + 28px); width:58px; height:58px; }
  #btn-crouch { right:calc(var(--sar) + 120px); bottom:calc(var(--sab) + 98px); width:58px; height:58px; }
  #btn-reload { right:calc(var(--sar) + 32px); bottom:calc(var(--sab) + 140px); width:58px; height:58px; }
  #btn-sprint { left:calc(var(--sal) + 26px); bottom:calc(var(--sab) + 175px); width:58px; height:58px; border-radius:12px; }
</style>
</head>
<body>
<canvas id="game-canvas"></canvas>

<div id="menu">
  <h1>STRIKE <span>OPS</span></h1>
  <div class="sub">TACTICAL COMBAT SIMULATOR</div>
  <div class="controls-info desk-only">
    <b>WASD</b> — Bergerak &nbsp;•&nbsp; <b>MOUSE</b> — Bidik<br>
    <b>KLIK KIRI</b> — Tembak &nbsp;•&nbsp; <b>R</b> — Reload<br>
    <b>SHIFT</b> — Sprint &nbsp;•&nbsp; <b>SPASI</b> — Lompat &nbsp;•&nbsp; <b>C</b> — Jongkok
  </div>
  <div class="controls-info touch-only">
    <b>Joystick kiri</b> — Bergerak &nbsp;•&nbsp; <b>Geser layar kanan</b> — Bidik<br>
    <b>FIRE</b> — Tembak (boleh sambil digeser untuk membidik)<br>
    <b>Radar</b> kiri atas menunjukkan posisi musuh (titik merah)
  </div>
  <button id="play-btn">MULAI MISI</button>
</div>

<div id="hud">
  <div id="crosshair"></div>
  <div id="hitmarker"><div class="h1"></div><div class="h2"></div><div class="v1"></div><div class="v2"></div></div>
  <canvas id="radar" width="110" height="110"></canvas>
  <div class="hud-panel" id="health-box">
    <div class="bar-label"><span>HEALTH</span><span id="health-num">100</span></div>
    <div class="bar"><div class="bar-fill" id="health-fill"></div></div>
    <div class="bar-label" style="margin-top:8px"><span>STAMINA</span></div>
    <div class="bar" style="height:6px"><div class="bar-fill" id="stamina-fill"></div></div>
  </div>
  <div class="hud-panel" id="ammo-box">
    <div id="ammo-label">AMMO</div>
    <div id="ammo-big">30 <span>/ 120</span></div>
  </div>
  <div class="hud-panel" id="score-box">
    <div id="wave-label">WAVE 1</div>
    <div id="score-num">0</div>
    <div id="enemy-left">MUSUH: 0</div>
  </div>
  <div id="killfeed"></div>
  <div id="reload-hint">RELOAD!</div>
</div>
<div id="damage-overlay"></div>
<div id="lock-tip">KLIK UNTUK KEMBALI KE PERMAINAN</div>

<div id="mobile-controls">
  <div id="look-zone"></div>
  <div id="joy-zone"></div>
  <div id="joystick"><div id="joy-stick"></div></div>
  <div class="mbtn" id="btn-fire">FIRE</div>
  <div class="mbtn" id="btn-jump">LOMPAT</div>
  <div class="mbtn" id="btn-reload">RELOAD</div>
  <div class="mbtn" id="btn-crouch">JONGKOK</div>
  <div class="mbtn" id="btn-sprint">SPRINT</div>
</div>

<div id="wave-banner"><h2 id="wave-text">WAVE 1</h2><p>MUSUH DATANG — BERSIAPLAH</p></div>

<div id="gameover">
  <h2>MISSION FAILED</h2>
  <div class="stats" id="final-stats"></div>
  <button id="restart-btn">COBA LAGI</button>
</div>

<div id="rotate-hint"><div class="ico">⟳</div>PUTAR HP KE MODE LANDSCAPE<br>UNTUK BERMAIN</div>
<div id="err"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
/* =====================================================
   STRIKE OPS - Browser FPS (Three.js r128)
   Versi perbaikan: game jalan, musuh terlihat, ringan untuk HP
   ===================================================== */
'use strict';

/* ---------- Penampil error (membantu debug di HP) ---------- */
const errBox = document.getElementById('err');
function showError(msg){ errBox.style.display = 'block'; errBox.textContent = msg; }
window.addEventListener('error', e => showError('Error: ' + e.message + (e.lineno ? ' (baris ' + e.lineno + ')' : '')));
if (typeof THREE === 'undefined') {
  showError('Three.js gagal dimuat. Cek koneksi internet lalu muat ulang halaman.');
  throw new Error('THREE tidak ditemukan');
}

/* ---------- Deteksi perangkat & tingkat kualitas ---------- */
const params = new URLSearchParams(location.search);
const isTouch = params.has('mobile') || matchMedia('(pointer: coarse)').matches ||
                /Android|iPhone|iPad|iPod|Mobile/i.test(navigator.userAgent);
const qParam = params.get('q');                       // ?q=low atau ?q=high untuk memaksa
const LOW = qParam ? qParam === 'low' : isTouch;      // LOW = mode ringan (default di HP)
document.body.classList.toggle('touch', isTouch);

/* ---------- Renderer ---------- */
const canvas = document.getElementById('game-canvas');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: !LOW, powerPreference: 'high-performance', stencil: false });
const MAX_PR = Math.min(window.devicePixelRatio || 1, LOW ? 1.5 : 2);
let curPR = Math.min(MAX_PR, LOW ? 1.25 : 2);
renderer.setPixelRatio(curPR);
renderer.setSize(innerWidth, innerHeight);
if (!LOW) {
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
}

const scene = new THREE.Scene();
const SKY = 0x16213a;
scene.background = new THREE.Color(SKY);
scene.fog = new THREE.FogExp2(SKY, LOW ? 0.015 : 0.012);

const camera = new THREE.PerspectiveCamera(72, innerWidth / innerHeight, 0.1, LOW ? 140 : 220);
camera.rotation.order = 'YXZ';

/* ---------- Helper umum ---------- */
const CENTER = new THREE.Vector2(0, 0);
const UP = new THREE.Vector3(0, 1, 0);
const _a = new THREE.Vector3(), _b = new THREE.Vector3(), _c = new THREE.Vector3();
const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));

// Material: Lambert (ringan) di HP, Standard (realistis) di desktop
function mat(o) {
  if (LOW) {
    const p = {};
    if (o.color !== undefined) p.color = o.color;
    if (o.map) p.map = o.map;
    if (o.emissive !== undefined) p.emissive = o.emissive;
    return new THREE.MeshLambertMaterial(p);
  }
  return new THREE.MeshStandardMaterial(o);
}

/* ---------- Pencahayaan ---------- */
scene.add(new THREE.HemisphereLight(0xa5b8dc, 0x33442a, LOW ? 1.05 : 0.8));
const moon = new THREE.DirectionalLight(0xc8d6f5, LOW ? 0.85 : 0.75);
moon.position.set(60, 90, 40);
if (!LOW) {
  moon.castShadow = true;
  moon.shadow.mapSize.set(2048, 2048);
  moon.shadow.camera.left = -60; moon.shadow.camera.right = 60;
  moon.shadow.camera.top = 60; moon.shadow.camera.bottom = -60;
  moon.shadow.camera.far = 250;
}
scene.add(moon);
const moonBall = new THREE.Mesh(new THREE.SphereGeometry(6, 12, 12), new THREE.MeshBasicMaterial({ color: 0xdde8ff, fog: false }));
moonBall.position.set(140, 160, 90);
scene.add(moonBall);

/* ---------- Tekstur prosedural ---------- */
function makeTex(draw, w = 128, h = 128) {
  const c = document.createElement('canvas');
  c.width = w; c.height = h;
  draw(c.getContext('2d'), w, h);
  const t = new THREE.CanvasTexture(c);
  t.wrapS = t.wrapT = THREE.RepeatWrapping;
  t.anisotropy = LOW ? 1 : 4;
  return t;
}
const groundTex = makeTex((ctx, w, h) => {
  ctx.fillStyle = '#434a34'; ctx.fillRect(0, 0, w, h);
  for (let i = 0; i < 3000; i++) {
    const g = 55 + Math.random() * 45;
    ctx.fillStyle = `rgb(${g},${g + 8},${g - 12})`;
    ctx.fillRect(Math.random() * w, Math.random() * h, 2, 2);
  }
  for (let i = 0; i < 30; i++) {
    ctx.fillStyle = 'rgba(20,25,15,.3)';
    ctx.beginPath(); ctx.arc(Math.random() * w, Math.random() * h, 4 + Math.random() * 14, 0, 7); ctx.fill();
  }
});
groundTex.repeat.set(40, 40);

const crateTex = makeTex((ctx, w, h) => {
  ctx.fillStyle = '#7a643e'; ctx.fillRect(0, 0, w, h);
  ctx.strokeStyle = '#4a3b22'; ctx.lineWidth = 6;
  ctx.strokeRect(5, 5, w - 10, h - 10);
  ctx.strokeRect(w / 2 - 2, 0, 4, h);
  ctx.strokeRect(0, h / 2 - 2, w, 4);
});
const wallTex = makeTex((ctx, w, h) => {
  ctx.fillStyle = '#5a5d5e'; ctx.fillRect(0, 0, w, h);
  for (let y = 0; y < h; y += 16) {
    for (let x = ((y / 16) % 2) * 16; x < w; x += 32) {
      ctx.fillStyle = `rgb(${85 + Math.random() * 20},${87 + Math.random() * 20},${89 + Math.random() * 20})`;
      ctx.fillRect(x + 1, y + 1, 30, 14);
    }
  }
});
const glowTex = makeTex((ctx, w, h) => {
  const g = ctx.createRadialGradient(w / 2, h / 2, 0, w / 2, h / 2, w / 2);
  g.addColorStop(0, 'rgba(255,220,150,1)');
  g.addColorStop(0.3, 'rgba(255,190,110,.45)');
  g.addColorStop(1, 'rgba(255,170,90,0)');
  ctx.fillStyle = g; ctx.fillRect(0, 0, w, h);
}, 64, 64);

/* ---------- Lingkungan ---------- */
const colliders = [];   // kotak tabrakan AABB {x,z,hx,hz}
const occluders = [];   // mesh penghalang peluru (tembok, gedung, peti, batang pohon)
function addCollider(x, z, hx, hz) { colliders.push({ x, z, hx, hz }); }

const ground = new THREE.Mesh(new THREE.PlaneGeometry(200, 200), mat({ map: groundTex, roughness: 1 }));
ground.rotation.x = -Math.PI / 2;
ground.receiveShadow = true;
scene.add(ground);

const boundMat = mat({ map: wallTex, roughness: 0.9 });
function makeWall(x, z, w, d, h = 6) {
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), boundMat);
  m.position.set(x, h / 2, z);
  m.castShadow = m.receiveShadow = !LOW;
  scene.add(m); occluders.push(m);
  addCollider(x, z, w / 2, d / 2);
}
makeWall(0, -45, 95, 2); makeWall(0, 45, 95, 2);
makeWall(-45, 0, 2, 95); makeWall(45, 0, 2, 95);

// Jendela gedung: satu InstancedMesh untuk semua (hemat draw call)
const winLit = [], winDark = [];
function addWindows(x, z, w, h, d) {
  const faces = [
    { nx: 0, nz: 1, ry: 0, len: w }, { nx: 0, nz: -1, ry: Math.PI, len: w },
    { nx: 1, nz: 0, ry: Math.PI / 2, len: d }, { nx: -1, nz: 0, ry: -Math.PI / 2, len: d }
  ];
  const dummy = new THREE.Object3D();
  faces.forEach(f => {
    const cols = Math.max(2, Math.floor(f.len / 3.2));
    const rows = Math.max(1, Math.floor((h - 2) / 3));
    for (let c = 0; c < cols; c++) for (let r = 0; r < rows; r++) {
      const off = (c - (cols - 1) / 2) * (f.len / cols);
      const alongX = f.nz !== 0;
      dummy.position.set(
        alongX ? x + off : x + f.nx * (w / 2 + 0.03),
        2 + r * 3,
        alongX ? z + f.nz * (d / 2 + 0.03) : z + off
      );
      dummy.rotation.set(0, f.ry, 0);
      dummy.updateMatrix();
      (Math.random() > 0.5 ? winLit : winDark).push(dummy.matrix.clone());
    }
  });
}
function makeBuilding(x, z, w, h, d, color) {
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat({ color, roughness: 0.85 }));
  m.position.set(x, h / 2, z);
  m.castShadow = m.receiveShadow = !LOW;
  scene.add(m); occluders.push(m);
  addCollider(x, z, w / 2, d / 2);
  addWindows(x, z, w, h, d);
}
makeBuilding(-25, 5, 10, 9, 12, 0x838990);
makeBuilding(15, -18, 14, 7, 10, 0x7c776b);
makeBuilding(28, 22, 9, 11, 9, 0x8f887c);
makeBuilding(-15, -28, 12, 8, 8, 0x78808a);
function buildWindowMeshes() {
  const geo = new THREE.PlaneGeometry(0.9, 1.2);
  [[winLit, 0xffcc66], [winDark, 0x2a3a50]].forEach(([list, color]) => {
    if (!list.length) return;
    const im = new THREE.InstancedMesh(geo, new THREE.MeshBasicMaterial({ color }), list.length);
    list.forEach((m, i) => im.setMatrixAt(i, m));
    im.instanceMatrix.needsUpdate = true;
    im.frustumCulled = false;
    scene.add(im);
  });
}
buildWindowMeshes();

const crateMat = mat({ map: crateTex, roughness: 0.9 });
function makeCrate(x, z, s = 2) {
  const m = new THREE.Mesh(new THREE.BoxGeometry(s, s, s), crateMat);
  m.position.set(x, s / 2, z);
  m.rotation.y = Math.random() * Math.PI;
  m.castShadow = m.receiveShadow = !LOW;
  scene.add(m); occluders.push(m);
  addCollider(x, z, s * 0.72, s * 0.72);
}
[[-5,-5],[3,12],[-12,16],[20,-5],[-28,-12],[8,-28],[33,5],[-35,20],[18,30],[-3,-20],[35,-35],[-38,-38],[25,35]]
  .forEach(p => makeCrate(p[0], p[1], 1.8 + Math.random() * 1.2));

const trunkMat = mat({ color: 0x4a3826, roughness: 1 });
const leafMat = mat({ color: 0x2f5028, roughness: 1 });
const trunkGeo = new THREE.CylinderGeometry(0.25, 0.4, 3.5, LOW ? 5 : 7);
const leafGeoA = new THREE.ConeGeometry(2.4, 5.2, LOW ? 6 : 8);
const leafGeoB = new THREE.ConeGeometry(3, 6.2, LOW ? 6 : 8);
for (let i = 0, n = LOW ? 9 : 14; i < n; i++) {
  const x = (Math.random() - 0.5) * 85, z = (Math.random() - 0.5) * 85;
  if (Math.abs(x) < 8 && Math.abs(z) < 8) continue;
  const trunk = new THREE.Mesh(trunkGeo, trunkMat);
  trunk.position.set(x, 1.75, z); trunk.castShadow = !LOW;
  scene.add(trunk); occluders.push(trunk);
  const leaves = new THREE.Mesh(Math.random() > 0.5 ? leafGeoA : leafGeoB, leafMat);
  leaves.position.set(x, 5.6, z); leaves.castShadow = !LOW;
  scene.add(leaves);
  addCollider(x, z, 0.5, 0.5);
}

// Lampu: desktop = PointLight asli; HP = sprite cahaya palsu (jauh lebih ringan)
const flickerLights = [];
const poleGeo = new THREE.CylinderGeometry(0.08, 0.1, 5.4, 6);
const poleMat = mat({ color: 0x333333, roughness: 0.6 });
const bulbGeo = new THREE.SphereGeometry(0.25, 8, 8);
const bulbMat = new THREE.MeshBasicMaterial({ color: 0xffcc88 });
const glowMat = new THREE.SpriteMaterial({ map: glowTex, blending: THREE.AdditiveBlending, depthWrite: false, transparent: true, fog: false });
const poolMat = new THREE.MeshBasicMaterial({ map: glowTex, blending: THREE.AdditiveBlending, depthWrite: false, transparent: true, opacity: 0.45, fog: false });
const poolGeo = new THREE.PlaneGeometry(16, 16);
[[-18,-10],[20,8],[-8,25],[30,-22],[-32,-30]].forEach(([x, z]) => {
  const pole = new THREE.Mesh(poleGeo, poleMat); pole.position.set(x, 2.7, z); scene.add(pole);
  const bulb = new THREE.Mesh(bulbGeo, bulbMat); bulb.position.set(x, 5.3, z); scene.add(bulb);
  if (LOW) {
    const s = new THREE.Sprite(glowMat); s.position.set(x, 5.3, z); s.scale.set(6, 6, 1); scene.add(s);
    const p = new THREE.Mesh(poolGeo, poolMat); p.rotation.x = -Math.PI / 2; p.position.set(x, 0.05, z); scene.add(p);
  } else {
    const l = new THREE.PointLight(0xffcc88, 1.2, 24, 2); l.position.set(x, 5.2, z);
    scene.add(l); flickerLights.push(l);
  }
});

/* ---------- Audio (WebAudio prosedural) ---------- */
let audioCtx = null, shotBuf = null;
function initAudio() {
  try {
    if (!audioCtx) {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      shotBuf = audioCtx.createBuffer(1, 2205, 22050);
      const d = shotBuf.getChannelData(0);
      for (let i = 0; i < d.length; i++) d[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / d.length, 2.5);
    }
    if (audioCtx.state === 'suspended') audioCtx.resume();
  } catch (e) { audioCtx = null; }
}
function tone(type, f0, f1, dur, gain, delay = 0) {
  const t = audioCtx.currentTime + delay;
  const o = audioCtx.createOscillator(); o.type = type;
  o.frequency.setValueAtTime(f0, t);
  if (f1 !== f0) o.frequency.exponentialRampToValueAtTime(f1, t + dur);
  const g = audioCtx.createGain();
  g.gain.setValueAtTime(gain, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + dur);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(t); o.stop(t + dur + 0.02);
}
function playSound(type, vol = 1) {
  if (!audioCtx) return;
  if (type === 'shot') {
    const src = audioCtx.createBufferSource(); src.buffer = shotBuf;
    const g = audioCtx.createGain(); g.gain.value = 0.5;
    const f = audioCtx.createBiquadFilter(); f.type = 'lowpass'; f.frequency.value = 1800;
    src.connect(f); f.connect(g); g.connect(audioCtx.destination); src.start();
  } else if (type === 'enemyshot') tone('sawtooth', 180, 60, 0.12, 0.12 * vol);
  else if (type === 'reload') { tone('square', 900, 900, 0.06, 0.07); tone('square', 500, 500, 0.06, 0.07, 0.18); tone('square', 1200, 1200, 0.06, 0.07, 0.4); }
  else if (type === 'hit') tone('triangle', 1200, 800, 0.07, 0.14);
  else if (type === 'hurt') tone('sine', 220, 80, 0.2, 0.25);
  else if (type === 'kill') { tone('sine', 520, 520, 0.15, 0.12); tone('sine', 780, 780, 0.15, 0.12, 0.09); }
}

/* ---------- Senjata pemain ---------- */
const weapon = new THREE.Group();
const gunMetal = mat({ color: 0x2a2a2e, roughness: 0.45, metalness: 0.75 });
const gunDark = mat({ color: 0x15151a, roughness: 0.6, metalness: 0.5 });
function gunPart(geo, m, x, y, z, rx = 0) { const p = new THREE.Mesh(geo, m); p.position.set(x, y, z); p.rotation.x = rx; weapon.add(p); return p; }
gunPart(new THREE.BoxGeometry(0.09, 0.14, 0.55), gunMetal, 0, 0, 0);
gunPart(new THREE.CylinderGeometry(0.025, 0.025, 0.34, 8), gunDark, 0, 0.03, -0.42, Math.PI / 2);
gunPart(new THREE.BoxGeometry(0.07, 0.18, 0.12), gunDark, 0, -0.13, 0.02, 0.15);
gunPart(new THREE.BoxGeometry(0.08, 0.12, 0.22), gunMetal, 0, -0.02, 0.36);
gunPart(new THREE.BoxGeometry(0.02, 0.05, 0.02), gunDark, 0, 0.095, -0.1);
gunPart(new THREE.BoxGeometry(0.06, 0.14, 0.08), gunDark, 0, -0.11, 0.16, 0.3);
const WEAPON_BASE = new THREE.Vector3(LOW ? 0.17 : 0.22, LOW ? -0.17 : -0.22, -0.45);
weapon.scale.setScalar(LOW ? 0.62 : 1);   // di HP senjata dikecilkan agar tidak menutupi layar
weapon.position.copy(WEAPON_BASE);
camera.add(weapon);
scene.add(camera);

const muzzleFlash = new THREE.Mesh(new THREE.SphereGeometry(0.06, 6, 6), new THREE.MeshBasicMaterial({ color: 0xffcc44, transparent: true, opacity: 0 }));
muzzleFlash.position.set(0, 0.03, -0.62);
weapon.add(muzzleFlash);
let flashLight = null;
if (!LOW) { flashLight = new THREE.PointLight(0xffaa33, 0, 8); flashLight.position.copy(muzzleFlash.position); weapon.add(flashLight); }

/* ---------- Partikel & tracer (object pool, tanpa alokasi per tembakan) ---------- */
const PART_N = LOW ? 36 : 72;
const partGeo = new THREE.BoxGeometry(0.06, 0.06, 0.06);
const particles = [];
for (let i = 0; i < PART_N; i++) {
  const mesh = new THREE.Mesh(partGeo, new THREE.MeshBasicMaterial({ color: 0xffffff, transparent: true }));
  mesh.visible = false; scene.add(mesh);
  particles.push({ mesh, vel: new THREE.Vector3(), life: 0 });
}
let partIdx = 0;
function spawnParticles(pos, color, count, speed) {
  for (let i = 0; i < count; i++) {
    const p = particles[partIdx]; partIdx = (partIdx + 1) % PART_N;
    p.mesh.material.color.setHex(color); p.mesh.material.opacity = 1;
    p.mesh.position.copy(pos);
    p.vel.set((Math.random() - 0.5) * speed, Math.random() * speed * 0.8, (Math.random() - 0.5) * speed);
    p.life = 0.5 + Math.random() * 0.4;
    p.mesh.visible = true;
  }
}
function updateParticles(dt) {
  for (let i = 0; i < PART_N; i++) {
    const p = particles[i];
    if (p.life <= 0) continue;
    p.life -= dt;
    if (p.life <= 0) { p.mesh.visible = false; continue; }
    p.vel.y -= 9.8 * dt;
    p.mesh.position.addScaledVector(p.vel, dt);
    p.mesh.material.opacity = Math.min(1, p.life * 2);
  }
}

const TRACER_N = 16;
const tracerGeo = new THREE.CylinderGeometry(1, 1, 1, 4, 1, true);
const tracers = [];
for (let i = 0; i < TRACER_N; i++) {
  const mesh = new THREE.Mesh(tracerGeo, new THREE.MeshBasicMaterial({ color: 0xffee88, transparent: true, opacity: 0 }));
  mesh.visible = false; scene.add(mesh);
  tracers.push({ mesh, life: 0 });
}
let tracerIdx = 0;
function spawnTracer(from, to, color = 0xffee88) {
  const t = tracers[tracerIdx]; tracerIdx = (tracerIdx + 1) % TRACER_N;
  _c.subVectors(to, from);
  const len = _c.length();
  if (len < 0.05) return;
  t.mesh.position.copy(from).addScaledVector(_c, 0.5);
  t.mesh.scale.set(0.018, len, 0.018);
  t.mesh.quaternion.setFromUnitVectors(UP, _c.normalize());
  t.mesh.material.color.setHex(color);
  t.mesh.material.opacity = 0.9;
  t.mesh.visible = true;
  t.life = 0.07;
}
function updateTracers(dt) {
  for (let i = 0; i < TRACER_N; i++) {
    const t = tracers[i];
    if (t.life <= 0) continue;
    t.life -= dt;
    if (t.life <= 0) { t.mesh.visible = false; continue; }
    t.mesh.material.opacity = (t.life / 0.07) * 0.9;
  }
}

/* ---------- STATE GAME ---------- */
const EYE_STAND = 1.7, EYE_CROUCH = 1.1, MAG = 30;
const playerPos = new THREE.Vector3(0, EYE_STAND, 0);
const vel = new THREE.Vector3();
let onGround = true;
let yaw = 0, pitch = 0;
let health = 100, stamina = 100, sinceHit = 99;
let ammo = MAG, reserve = 120, reloading = false, reloadT = 0;
let score = 0, kills = 0, wave = 1;
let gameRunning = false, gameOver = false;
let pausedLock = false, portraitMode = false;
let fireCooldown = 0, bobPhase = 0, recoil = 0, flashT = 0, hitmarkerT = 0;
let spawnLeft = 0, spawnTimer = 0, nextWaveIn = null, waveSpawnIndex = 0;
const keys = {};
let joyVec = { x: 0, y: 0 };
let mobileSprint = false, jumpQueued = false;

const enemies = [];
const MAX_ALIVE = LOW ? 6 : 10;
const aliveCount = () => { let n = 0; for (let i = 0; i < enemies.length; i++) if (!enemies[i].dead) n++; return n; };

/* ---------- Tabrakan ---------- */
function checkCollision(x, z, r) {
  if (x < -43 || x > 43 || z < -43 || z > 43) return true;
  for (let i = 0; i < colliders.length; i++) {
    const c = colliders[i];
    if (x > c.x - c.hx - r && x < c.x + c.hx + r && z > c.z - c.hz - r && z < c.z + c.hz + r) return true;
  }
  return false;
}

/* ---------- MUSUH ---------- */
// Geometri & material dipakai bersama semua musuh (hemat memori)
const EG = {
  torso: new THREE.BoxGeometry(0.55, 0.75, 0.32), vest: new THREE.BoxGeometry(0.62, 0.5, 0.4),
  head: new THREE.SphereGeometry(0.19, LOW ? 8 : 10, LOW ? 6 : 10),
  helm: new THREE.SphereGeometry(0.22, 8, 6, 0, Math.PI * 2, 0, Math.PI / 2),
  gun: new THREE.BoxGeometry(0.07, 0.1, 0.65), leg: new THREE.BoxGeometry(0.18, 0.8, 0.22),
  muzzle: new THREE.SphereGeometry(0.1, 6, 6),
  marker: new THREE.ConeGeometry(0.14, 0.32, 4).rotateX(Math.PI),
  barBg: new THREE.PlaneGeometry(0.8, 0.1), barFg: new THREE.PlaneGeometry(0.8, 0.1).translate(0.4, 0, 0),
  hitBody: new THREE.BoxGeometry(0.9, 1.6, 0.8), hitHead: new THREE.SphereGeometry(0.32, 8, 6)
};
const EM = {
  body: mat({ color: 0x8c4a38, emissive: 0x2a0f08, roughness: 0.8 }),
  vest: mat({ color: 0xff6a2a, emissive: 0x5a2008, roughness: 0.6 }),   // rompi oranye = mudah terlihat malam hari
  skin: mat({ color: 0xc89a78, emissive: 0x20140c, roughness: 0.7 }),
  helm: mat({ color: 0x3a4232, roughness: 0.7 }),
  dark: mat({ color: 0x2c2d33, roughness: 0.5 }),
  flash: new THREE.MeshBasicMaterial({ color: 0xffdd66 }),
  marker: new THREE.MeshBasicMaterial({ color: 0xff3b30, fog: false }),
  barBg: new THREE.MeshBasicMaterial({ color: 0x000000, transparent: true, opacity: 0.6, fog: false }),
  barFg: new THREE.MeshBasicMaterial({ color: 0xff4136, fog: false }),
  proxy: new THREE.MeshBasicMaterial({ visible: false })
};

function makeEnemy(x, z) {
  const root = new THREE.Group();     // tidak berputar (penanda & health bar selalu tegak)
  const body = new THREE.Group();     // visual musuh, berputar menghadap pemain
  root.add(body);
  const add = (geo, m, px, py, pz) => { const o = new THREE.Mesh(geo, m); o.position.set(px, py, pz); body.add(o); return o; };
  const torso = add(EG.torso, EM.body, 0, 1.15, 0);
  add(EG.vest, EM.vest, 0, 1.2, 0);
  const head = add(EG.head, EM.skin, 0, 1.72, 0);
  add(EG.helm, EM.helm, 0, 1.76, 0);
  add(EG.gun, EM.dark, 0.22, 1.25, -0.35);
  const muzzle = add(EG.muzzle, EM.flash, 0.22, 1.25, -0.74); muzzle.visible = false;
  const legL = add(EG.leg, EM.dark, -0.14, 0.4, 0);
  const legR = add(EG.leg, EM.dark, 0.14, 0.4, 0);
  if (!LOW) torso.castShadow = head.castShadow = true;

  // penanda merah melayang + health bar
  const marker = new THREE.Mesh(EG.marker, EM.marker); marker.position.y = 2.6; root.add(marker);
  const bar = new THREE.Group(); bar.position.y = 2.25;
  bar.add(new THREE.Mesh(EG.barBg, EM.barBg));
  const barFg = new THREE.Mesh(EG.barFg, EM.barFg); barFg.position.set(-0.4, 0, 0.004); bar.add(barFg);
  root.add(bar);

  // hitbox tak terlihat (lebih longgar = lebih mudah kena dari layar sentuh)
  const hitBody = new THREE.Mesh(EG.hitBody, EM.proxy); hitBody.position.y = 0.85; root.add(hitBody);
  const hitHead = new THREE.Mesh(EG.hitHead, EM.proxy); hitHead.position.y = 1.74; root.add(hitHead);

  root.position.set(x, 0, z);
  scene.add(root);

  const e = {
    root, body, legL, legR, muzzle, marker, bar, barFg, hitBody, hitHead,
    hp: 100, speed: Math.min(2.2 + Math.random() * 0.9 + wave * 0.08, 4.2),
    shootTimer: 1.6 + Math.random() * 1.6, walkPhase: Math.random() * 6,
    holdDist: 8 + Math.random() * 6, side: Math.random() < 0.5 ? 1 : -1,
    blockedT: 0, flashT: 0, dead: false, deathT: 0
  };
  hitBody.userData.enemy = hitHead.userData.enemy = e;
  hitHead.userData.head = true;
  enemies.push(e);
  return e;
}

function tryMove(e, mx, mz) {
  const p = e.root.position, r = 0.5;
  if (!checkCollision(p.x + mx, p.z + mz, r)) { p.x += mx; p.z += mz; return true; }
  if (!checkCollision(p.x + mx, p.z, r)) { p.x += mx; return true; }
  if (!checkCollision(p.x, p.z + mz, r)) { p.z += mz; return true; }
  const px = -mz * e.side, pz = mx * e.side;           // geser menyusuri penghalang
  if (!checkCollision(p.x + px, p.z + pz, r)) { p.x += px; p.z += pz; return true; }
  e.side = -e.side;
  return false;
}

const losRay = new THREE.Raycaster();
function enemyShoot(e) {
  e.muzzle.getWorldPosition(_a);
  _b.copy(playerPos); _b.y -= 0.25;
  _c.subVectors(_b, _a);
  const dist = _c.length();
  // garis pandang: tembok/gedung/peti menghalangi tembakan musuh
  losRay.set(_a, _c.normalize()); losRay.far = dist;
  if (losRay.intersectObjects(occluders, false).length) { e.blockedT = 1.2; e.shootTimer = 0.4; return false; }
  e.blockedT = 0;
  _b.x += (Math.random() - 0.5) * 1.4; _b.y += (Math.random() - 0.5) * 0.8; _b.z += (Math.random() - 0.5) * 1.4;
  spawnTracer(_a, _b, 0xff5533);
  playSound('enemyshot', clamp(1 - dist / 45, 0.15, 1));
  e.muzzle.visible = true; e.flashT = 0.06;
  const hitChance = Math.max(0.1, 0.45 - dist * 0.01);
  if (Math.random() < hitChance) damagePlayer(6 + Math.random() * 8);
  return true;
}

function killEnemy(e, headshot) {
  e.dead = true; e.deathT = 0;
  e.marker.visible = false; e.bar.visible = false; e.muzzle.visible = false;
  const pts = headshot ? 150 : 100;
  score += pts; kills++;
  document.getElementById('score-num').textContent = score;
  const feed = document.getElementById('killfeed');
  const div = document.createElement('div');
  div.textContent = (headshot ? '+ HEADSHOT  +' : '+ ELIMINASI  +') + pts;
  feed.prepend(div);
  setTimeout(() => div.remove(), 2500);
  while (feed.children.length > 4) feed.lastChild.remove();
  playSound('kill');
  _a.copy(e.root.position); _a.y = 1.2;
  spawnParticles(_a, 0x8a1a1a, 10, 3);
}

function updateEnemies(dt) {
  for (let i = enemies.length - 1; i >= 0; i--) {
    const e = enemies[i];
    if (e.dead) {
      e.deathT += dt;
      e.body.rotation.x = -Math.min(e.deathT * 3.5, Math.PI / 2);
      e.body.position.y = -Math.max(0, e.deathT - 0.7) * 0.6;
      if (e.deathT > 1.5) { scene.remove(e.root); enemies.splice(i, 1); }
      continue;
    }
    const p = e.root.position;
    const dx = playerPos.x - p.x, dz = playerPos.z - p.z;
    const dist = Math.hypot(dx, dz) || 0.001;
    e.body.rotation.y = Math.atan2(-dx, -dz);       // depan model = arah -Z
    e.marker.rotation.y += dt * 3;
    e.marker.position.y = 2.6 + Math.sin(performance.now() * 0.005 + e.walkPhase) * 0.05;
    e.bar.quaternion.copy(camera.quaternion);       // health bar selalu menghadap kamera

    if (e.blockedT > 0) e.blockedT -= dt;
    if (dist > e.holdDist || e.blockedT > 0) {
      const step = e.speed * dt;
      tryMove(e, dx / dist * step, dz / dist * step);
      e.walkPhase += dt * 8;
      e.legL.rotation.x = Math.sin(e.walkPhase) * 0.6;
      e.legR.rotation.x = -Math.sin(e.walkPhase) * 0.6;
    } else {
      const strafe = Math.sin(performance.now() * 0.001 + e.walkPhase) * 0.5 * dt * 2;
      tryMove(e, -dz / dist * strafe, dx / dist * strafe);
      e.legL.rotation.x = e.legR.rotation.x = 0;
    }
    // jaga jarak antar musuh agar tidak menumpuk
    for (let j = 0; j < enemies.length; j++) {
      const o = enemies[j];
      if (o === e || o.dead) continue;
      const ox = p.x - o.root.position.x, oz = p.z - o.root.position.z;
      const d2 = ox * ox + oz * oz;
      if (d2 < 0.8 && d2 > 0.0001) { const d = Math.sqrt(d2); tryMove(e, ox / d * dt * 1.5, oz / d * dt * 1.5); }
    }

    if (e.flashT > 0) { e.flashT -= dt; if (e.flashT <= 0) e.muzzle.visible = false; }
    e.shootTimer -= dt;
    if (e.shootTimer <= 0 && dist < 34) {
      e.shootTimer = 1.0 + Math.random() * 1.5 - Math.min(wave * 0.03, 0.5);
      enemyShoot(e);
    }
  }
}

/* ---------- Pemain: damage, game over ---------- */
function damagePlayer(dmg) {
  if (gameOver) return;
  health -= dmg; sinceHit = 0;
  playSound('hurt');
  document.getElementById('damage-overlay').style.opacity = Math.min(0.9, (100 - health) / 70);
  if (health <= 0) { health = 0; endGame(); }
}
function endGame() {
  gameOver = true;
  keys.FIRE = false;
  if (document.exitPointerLock) document.exitPointerLock();
  document.getElementById('hud').style.display = 'none';
  document.getElementById('mobile-controls').style.display = 'none';
  document.getElementById('gameover').style.display = 'flex';
  document.getElementById('final-stats').innerHTML =
    `Skor Akhir: <b style="color:#c9a227">${score}</b><br>Kill: <b>${kills}</b> &nbsp;•&nbsp; Wave: <b>${wave}</b>`;
}

/* ---------- Tembak & reload ---------- */
const shootRay = new THREE.Raycaster();
const hitTargets = [];
function startReload() {
  if (reloading || ammo === MAG || reserve === 0 || !gameRunning || gameOver) return;
  reloading = true; reloadT = 1.6;
  playSound('reload');
  document.getElementById('reload-hint').style.display = 'none';
}
function shoot() {
  if (ammo <= 0) {
    if (reserve > 0) startReload();
    else { const h = document.getElementById('reload-hint'); h.textContent = 'AMUNISI HABIS'; h.style.display = 'block'; }
    fireCooldown = 0.25;
    return;
  }
  ammo--;
  fireCooldown = 0.11;
  recoil = Math.min(recoil + 0.35, 1.2);
  pitch += 0.005;
  playSound('shot');
  muzzleFlash.material.opacity = 1;
  muzzleFlash.scale.setScalar(0.7 + Math.random() * 0.8);
  if (flashLight) flashLight.intensity = 2.5;
  flashT = 0.05;

  camera.updateMatrixWorld(true);
  muzzleFlash.getWorldPosition(_a);                 // posisi moncong (world)
  shootRay.setFromCamera(CENTER, camera);
  shootRay.far = 150;
  const occ = shootRay.intersectObjects(occluders, false);
  const occDist = occ.length ? occ[0].distance : Infinity;
  hitTargets.length = 0;
  for (let i = 0; i < enemies.length; i++) if (!enemies[i].dead) hitTargets.push(enemies[i].hitHead, enemies[i].hitBody);
  const eh = hitTargets.length ? shootRay.intersectObjects(hitTargets, false) : [];

  if (eh.length && eh[0].distance < occDist) {
    const hit = eh[0];
    const target = hit.object.userData.enemy;
    const head = !!hit.object.userData.head;
    spawnTracer(_a, hit.point);
    spawnParticles(hit.point, 0xaa2222, 6, 2.2);
    target.hp -= head ? 100 : 34;
    target.barFg.scale.x = Math.max(0, target.hp) / 100;
    playSound('hit');
    document.getElementById('hitmarker').style.opacity = 1; hitmarkerT = 0.09;
    if (target.hp <= 0) killEnemy(target, head);
  } else if (occ.length) {
    spawnTracer(_a, occ[0].point);
    spawnParticles(occ[0].point, 0xb0a890, 4, 2);
  } else {
    spawnTracer(_a, shootRay.ray.at(100, _b));
  }
  updateAmmoHUD();
}
function updateAmmoHUD() {
  document.getElementById('ammo-big').innerHTML = `${ammo} <span>/ ${reserve}</span>`;
  if (ammo > 0 || reserve > 0) {
    const h = document.getElementById('reload-hint');
    if (ammo === 0 && reserve > 0) { h.textContent = isTouch ? 'TEKAN RELOAD' : 'TEKAN R UNTUK RELOAD'; h.style.display = 'block'; }
    else h.style.display = 'none';
  }
}

/* ---------- WAVE ---------- */
function findSpawn(front) {
  for (let t = 0; t < 40; t++) {
    let ang, dist;
    if (front && t < 30) {            // beberapa musuh pertama muncul di depan pandangan pemain
      ang = Math.atan2(-Math.cos(yaw), -Math.sin(yaw)) + (Math.random() - 0.5) * 1.5;
      dist = 16 + Math.random() * 10;
    } else {
      ang = Math.random() * Math.PI * 2;
      dist = 24 + Math.random() * 14;
    }
    const x = playerPos.x + Math.cos(ang) * dist, z = playerPos.z + Math.sin(ang) * dist;
    if (!checkCollision(x, z, 1.2)) return { x, z };
  }
  return { x: 0, z: -38 };
}
function startWave() {
  document.getElementById('wave-label').textContent = 'WAVE ' + wave;
  document.getElementById('wave-text').textContent = 'WAVE ' + wave;
  const banner = document.getElementById('wave-banner');
  banner.style.display = 'flex';
  setTimeout(() => banner.style.display = 'none', 1600);
  spawnLeft = Math.min(3 + wave * 2, 24);
  waveSpawnIndex = 0;
  spawnTimer = 0.6;
}
function updateWaves(dt) {
  if (spawnLeft > 0) {
    spawnTimer -= dt;
    if (spawnTimer <= 0 && aliveCount() < MAX_ALIVE) {
      const s = findSpawn(waveSpawnIndex < 2);
      makeEnemy(s.x, s.z);
      waveSpawnIndex++; spawnLeft--; spawnTimer = 0.7;
    }
  } else if (nextWaveIn !== null) {
    nextWaveIn -= dt;
    if (nextWaveIn <= 0) { nextWaveIn = null; startWave(); }
  } else if (aliveCount() === 0) {
    // wave selesai: bonus kecil lalu wave berikutnya
    wave++;
    nextWaveIn = 2.5;
    reserve = Math.min(reserve + 30, 240);
    health = Math.min(100, health + 25);
    updateAmmoHUD();
  }
}

/* ---------- HUD ---------- */
let _hp = -1, _st = -1, _left = -1;
const elHpFill = document.getElementById('health-fill'), elHpNum = document.getElementById('health-num');
const elStFill = document.getElementById('stamina-fill'), elLeft = document.getElementById('enemy-left');
const elOverlay = document.getElementById('damage-overlay'), elHit = document.getElementById('hitmarker');
function updateHUD() {
  const h = Math.ceil(health);
  if (h !== _hp) { _hp = h; elHpFill.style.width = h + '%'; elHpNum.textContent = h; elOverlay.style.opacity = Math.min(0.9, (100 - health) / 70); }
  const s = Math.round(stamina);
  if (s !== _st) { _st = s; elStFill.style.width = s + '%'; }
  const left = aliveCount() + spawnLeft;
  if (left !== _left) { _left = left; elLeft.textContent = 'MUSUH: ' + left; }
}

// Radar: titik merah = musuh, atas = arah pandang
const radar = document.getElementById('radar');
const RS = LOW ? 84 : 110;
radar.width = radar.height = RS;
const rctx = radar.getContext('2d');
let radarT = 0;
function drawRadar() {
  const c = RS / 2, sc = (c - 5) / 40;                // jangkauan 40 meter
  rctx.clearRect(0, 0, RS, RS);
  rctx.fillStyle = 'rgba(0,0,0,.5)';
  rctx.beginPath(); rctx.arc(c, c, c - 1, 0, Math.PI * 2); rctx.fill();
  rctx.strokeStyle = 'rgba(255,255,255,.25)'; rctx.lineWidth = 1;
  rctx.beginPath(); rctx.arc(c, c, c - 1, 0, Math.PI * 2); rctx.stroke();
  rctx.beginPath(); rctx.arc(c, c, (c - 1) / 2, 0, Math.PI * 2); rctx.stroke();
  const fx = -Math.sin(yaw), fz = -Math.cos(yaw), rx = Math.cos(yaw), rz = -Math.sin(yaw);
  rctx.fillStyle = '#ff3b30';
  for (let i = 0; i < enemies.length; i++) {
    const e = enemies[i];
    if (e.dead) continue;
    const dx = e.root.position.x - playerPos.x, dz = e.root.position.z - playerPos.z;
    let px = (dx * rx + dz * rz) * sc, py = -(dx * fx + dz * fz) * sc;
    const d = Math.hypot(px, py);
    if (d > c - 6) { px *= (c - 6) / d; py *= (c - 6) / d; }
    rctx.beginPath(); rctx.arc(c + px, c + py, 3, 0, Math.PI * 2); rctx.fill();
  }
  rctx.fillStyle = '#fff';
  rctx.beginPath(); rctx.moveTo(c, c - 6); rctx.lineTo(c - 4, c + 4); rctx.lineTo(c + 4, c + 4); rctx.closePath(); rctx.fill();
}

/* ---------- LOOP UTAMA ---------- */
const fwd = new THREE.Vector3(), rgt = new THREE.Vector3(), mv = new THREE.Vector3();
function update(dt) {
  if (!gameRunning || pausedLock || portraitMode || gameOver) return;

  const crouching = !!keys.KeyC;
  const targetEye = crouching ? EYE_CROUCH : EYE_STAND;
  const joyForward = -joyVec.y;
  const sprinting = ((keys.ShiftLeft && keys.KeyW) || (mobileSprint && joyForward > 0.5)) && stamina > 1 && !crouching;
  if (sprinting) stamina = Math.max(0, stamina - 22 * dt);
  else stamina = Math.min(100, stamina + 14 * dt);

  const speed = sprinting ? 8.5 : crouching ? 2.6 : 5.2;
  fwd.set(-Math.sin(yaw), 0, -Math.cos(yaw));
  rgt.set(-fwd.z, 0, fwd.x);
  mv.set(0, 0, 0);
  if (keys.KeyW) mv.add(fwd);
  if (keys.KeyS) mv.sub(fwd);
  if (keys.KeyD) mv.add(rgt);
  if (keys.KeyA) mv.sub(rgt);
  mv.addScaledVector(fwd, joyForward);
  mv.addScaledVector(rgt, joyVec.x);
  const moving = mv.lengthSq() > 0.0004;
  if (mv.lengthSq() > 1) mv.normalize();             // joystick analog: dorong sedikit = jalan pelan

  const nx = playerPos.x + mv.x * speed * dt, nz = playerPos.z + mv.z * speed * dt;
  if (!checkCollision(nx, playerPos.z, 0.45)) playerPos.x = nx;
  if (!checkCollision(playerPos.x, nz, 0.45)) playerPos.z = nz;

  // lompat / gravitasi / transisi jongkok
  if ((keys.Space || jumpQueued) && onGround && !crouching) { vel.y = 5.2; onGround = false; }
  jumpQueued = false;
  if (onGround) {
    playerPos.y += (targetEye - playerPos.y) * Math.min(1, 12 * dt);
  } else {
    vel.y -= 14 * dt;
    playerPos.y += vel.y * dt;
    if (playerPos.y <= targetEye) { playerPos.y = targetEye; vel.y = 0; onGround = true; }
  }

  // regenerasi health setelah 2.5 detik tidak terkena tembakan
  sinceHit += dt;
  if (health < 100 && sinceHit > 2.5) health = Math.min(100, health + 8 * dt);

  if (moving && onGround) bobPhase += dt * (sprinting ? 13 : 9);
  recoil = Math.max(0, recoil - dt * 4);
  const bob = moving ? 1 : 0;
  camera.position.set(playerPos.x, playerPos.y + Math.sin(bobPhase) * 0.045 * bob, playerPos.z);
  camera.rotation.y = yaw;
  camera.rotation.x = pitch + recoil * 0.05;
  camera.rotation.z = Math.sin(bobPhase) * 0.004 * bob;

  // animasi senjata
  weapon.position.set(WEAPON_BASE.x, WEAPON_BASE.y + Math.sin(bobPhase * 2) * 0.004 * bob, WEAPON_BASE.z + recoil * 0.06);
  weapon.rotation.x = recoil * 0.25;
  if (reloading) {
    reloadT -= dt;
    const w = Math.abs(Math.sin((1.6 - reloadT) * 4));
    weapon.rotation.x = -w * 0.6;
    weapon.position.y = WEAPON_BASE.y - w * 0.08;
    if (reloadT <= 0) {
      reloading = false;
      const take = Math.min(MAG - ammo, reserve);
      ammo += take; reserve -= take;
      updateAmmoHUD();
    }
  }
  if (flashT > 0) { flashT -= dt; if (flashT <= 0) { muzzleFlash.material.opacity = 0; if (flashLight) flashLight.intensity = 0; } }
  if (hitmarkerT > 0) { hitmarkerT -= dt; if (hitmarkerT <= 0) elHit.style.opacity = 0; }

  fireCooldown -= dt;
  if (keys.FIRE && fireCooldown <= 0 && !reloading) shoot();

  updateWaves(dt);
  updateEnemies(dt);
  updateParticles(dt);
  updateTracers(dt);
  updateHUD();
  radarT -= dt;
  if (radarT <= 0) { radarT = 0.1; drawRadar(); }

  for (let i = 0; i < flickerLights.length; i++) {
    flickerLights[i].intensity = 1.2 + Math.sin(performance.now() * 0.01 + i * 7) * 0.15 + (Math.random() < 0.01 ? -0.6 : 0);
  }
}

// Resolusi dinamis: otomatis turun kalau FPS rendah, naik lagi kalau lega
let frameAcc = 0, frameCnt = 0, scaleCool = 3;
function adaptResolution(rawDt) {
  if (!gameRunning || gameOver || rawDt > 0.25) return;
  frameAcc += rawDt; frameCnt++;
  if (frameCnt < 45) return;
  const avg = frameAcc / frameCnt;
  scaleCool = Math.max(0, scaleCool - frameAcc);
  frameAcc = 0; frameCnt = 0;
  if (scaleCool > 0) return;
  if (avg > 0.026 && curPR > 0.6) { curPR = Math.max(0.6, curPR * 0.85); renderer.setPixelRatio(curPR); scaleCool = 2; }
  else if (avg < 0.0185 && curPR < MAX_PR) { curPR = Math.min(MAX_PR, curPR * 1.1); renderer.setPixelRatio(curPR); scaleCool = 4; }
}

let lastTime = performance.now();
function animate() {
  requestAnimationFrame(animate);
  const now = performance.now();
  const rawDt = (now - lastTime) / 1000;
  const dt = Math.min(rawDt, 0.05);
  lastTime = now;
  try { update(dt); } catch (err) { showError('Error game: ' + err.message); }
  adaptResolution(rawDt);
  renderer.render(scene, camera);
}

/* ---------- INPUT: keyboard & mouse (desktop) ---------- */
document.addEventListener('keydown', e => {
  keys[e.code] = true;
  if (e.code === 'KeyR') startReload();
});
document.addEventListener('keyup', e => { keys[e.code] = false; });
document.addEventListener('mousemove', e => {
  if (document.pointerLockElement !== canvas) return;
  yaw -= e.movementX * 0.0022;
  pitch = clamp(pitch - e.movementY * 0.0022, -1.5, 1.5);
});
document.addEventListener('mousedown', e => {
  if (e.button === 0 && gameRunning && document.pointerLockElement === canvas) keys.FIRE = true;
});
document.addEventListener('mouseup', e => { if (e.button === 0) keys.FIRE = false; });
document.addEventListener('contextmenu', e => e.preventDefault());
document.addEventListener('pointerlockchange', () => {
  const locked = document.pointerLockElement === canvas;
  document.getElementById('lock-tip').style.display = (gameRunning && !gameOver && !locked && !isTouch) ? 'block' : 'none';
  pausedLock = gameRunning && !gameOver && !locked && !isTouch;
  if (!locked) keys.FIRE = false;
});
canvas.addEventListener('click', () => { if (!isTouch && gameRunning && !gameOver) canvas.requestPointerLock(); });
document.addEventListener('visibilitychange', () => { if (document.hidden) { for (const k in keys) keys[k] = false; } });
document.addEventListener('gesturestart', e => e.preventDefault());

/* ---------- INPUT: kontrol sentuh (HP) ---------- */
function setupTouchControls() {
  const SENS = 0.0048;
  const look = (dx, dy) => { yaw -= dx * SENS; pitch = clamp(pitch - dy * SENS, -1.45, 1.45); };
  const capture = (el, id) => { try { el.setPointerCapture(id); } catch (e) {} };

  // --- joystick kiri (melayang: muncul di tempat jempol menyentuh) ---
  const joyZone = document.getElementById('joy-zone');
  const joystick = document.getElementById('joystick');
  const joyStick = document.getElementById('joy-stick');
  let joyId = null, ox = 0, oy = 0;
  joyZone.addEventListener('pointerdown', e => {
    if (joyId !== null) return;
    joyId = e.pointerId; capture(joyZone, joyId);
    ox = e.clientX; oy = e.clientY;
    joystick.style.left = (ox - 55) + 'px'; joystick.style.top = (oy - 55) + 'px'; joystick.style.bottom = 'auto';
    e.preventDefault();
  });
  joyZone.addEventListener('pointermove', e => {
    if (e.pointerId !== joyId) return;
    let dx = e.clientX - ox, dy = e.clientY - oy;
    const len = Math.hypot(dx, dy), max = 55;
    if (len > max) { dx = dx / len * max; dy = dy / len * max; }
    joyStick.style.left = (31 + dx) + 'px'; joyStick.style.top = (31 + dy) + 'px';
    const mag = Math.hypot(dx, dy) / max;
    if (mag < 0.12) { joyVec.x = 0; joyVec.y = 0; } else { joyVec.x = dx / max; joyVec.y = dy / max; }
    e.preventDefault();
  });
  const joyEnd = e => {
    if (e.pointerId !== joyId) return;
    joyId = null; joyVec.x = 0; joyVec.y = 0;
    joyStick.style.left = '31px'; joyStick.style.top = '31px';
    joystick.style.left = ''; joystick.style.top = ''; joystick.style.bottom = '';
  };
  ['pointerup', 'pointercancel', 'lostpointercapture'].forEach(t => joyZone.addEventListener(t, joyEnd));

  // --- geser area kanan untuk membidik ---
  const lookZone = document.getElementById('look-zone');
  let lookId = null, lx = 0, ly = 0;
  lookZone.addEventListener('pointerdown', e => {
    if (lookId !== null) return;
    lookId = e.pointerId; capture(lookZone, lookId); lx = e.clientX; ly = e.clientY; e.preventDefault();
  });
  lookZone.addEventListener('pointermove', e => {
    if (e.pointerId !== lookId) return;
    look(e.clientX - lx, e.clientY - ly); lx = e.clientX; ly = e.clientY; e.preventDefault();
  });
  const lookEnd = e => { if (e.pointerId === lookId) lookId = null; };
  ['pointerup', 'pointercancel', 'lostpointercapture'].forEach(t => lookZone.addEventListener(t, lookEnd));

  // --- tombol aksi ---
  const bindBtn = (id, onDown, onUp, dragLook) => {
    const el = document.getElementById(id);
    let pid = null, bx = 0, by = 0;
    el.addEventListener('pointerdown', e => {
      if (pid !== null) return;
      pid = e.pointerId; capture(el, pid); bx = e.clientX; by = e.clientY;
      el.classList.add('down'); onDown(); e.preventDefault(); e.stopPropagation();
    });
    el.addEventListener('pointermove', e => {
      if (e.pointerId !== pid || !dragLook) return;
      look(e.clientX - bx, e.clientY - by); bx = e.clientX; by = e.clientY; e.preventDefault();
    });
    const end = e => {
      if (e.pointerId !== pid) return;
      pid = null; el.classList.remove('down'); if (onUp) onUp();
    };
    ['pointerup', 'pointercancel', 'lostpointercapture'].forEach(t => el.addEventListener(t, end));
  };
  bindBtn('btn-fire', () => { keys.FIRE = true; }, () => { keys.FIRE = false; }, true);   // tahan FIRE sambil geser = bidik
  bindBtn('btn-jump', () => { jumpQueued = true; });
  bindBtn('btn-reload', () => startReload());
  bindBtn('btn-crouch', () => {
    keys.KeyC = !keys.KeyC;
    document.getElementById('btn-crouch').classList.toggle('active', !!keys.KeyC);
  });
  bindBtn('btn-sprint', () => {
    mobileSprint = !mobileSprint;
    document.getElementById('btn-sprint').classList.toggle('active', mobileSprint);
  });
}
if (isTouch) setupTouchControls();

/* ---------- Layar, orientasi, fullscreen ---------- */
function checkOrientation() {
  portraitMode = isTouch && innerHeight > innerWidth;
  document.getElementById('rotate-hint').style.display = portraitMode ? 'flex' : 'none';
  if (portraitMode) { keys.FIRE = false; joyVec.x = joyVec.y = 0; }
}
function onResize() {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  checkOrientation();
}
addEventListener('resize', onResize);
addEventListener('orientationchange', () => setTimeout(onResize, 250));
checkOrientation();

/* ---------- Mulai / restart ---------- */
function resetGame() {
  enemies.forEach(e => scene.remove(e.root));
  enemies.length = 0;
  particles.forEach(p => { p.life = 0; p.mesh.visible = false; });
  tracers.forEach(t => { t.life = 0; t.mesh.visible = false; });
  health = 100; stamina = 100; sinceHit = 99;
  ammo = MAG; reserve = 120; reloading = false; reloadT = 0;
  score = 0; kills = 0; wave = 1;
  spawnLeft = 0; nextWaveIn = 1.0; waveSpawnIndex = 0;
  playerPos.set(0, EYE_STAND, 0); vel.set(0, 0, 0); onGround = true;
  yaw = 0; pitch = 0; recoil = 0; fireCooldown = 0;
  for (const k in keys) keys[k] = false;
  mobileSprint = false; jumpQueued = false; joyVec.x = joyVec.y = 0;
  document.getElementById('btn-crouch').classList.remove('active');
  document.getElementById('btn-sprint').classList.remove('active');
  document.getElementById('score-num').textContent = '0';
  document.getElementById('wave-label').textContent = 'WAVE 1';
  document.getElementById('killfeed').innerHTML = '';
  document.getElementById('reload-hint').style.display = 'none';
  document.getElementById('damage-overlay').style.opacity = 0;
  document.getElementById('gameover').style.display = 'none';
  document.getElementById('hud').style.display = 'block';
  document.getElementById('mobile-controls').style.display = isTouch ? 'block' : 'none';
  _hp = _st = _left = -1;
  updateAmmoHUD();
  gameOver = false; gameRunning = true;
  camera.position.copy(playerPos); camera.rotation.set(0, 0, 0);
}
document.getElementById('play-btn').onclick = () => {
  initAudio();
  document.getElementById('menu').style.display = 'none';
  if (isTouch) {
    const el = document.documentElement;
    try { (el.requestFullscreen || el.webkitRequestFullscreen || function () {}).call(el); } catch (e) {}
    try { if (screen.orientation && screen.orientation.lock) screen.orientation.lock('landscape').catch(() => {}); } catch (e) {}
  } else {
    canvas.requestPointerLock();
  }
  resetGame();
  checkOrientation();
};
document.getElementById('restart-btn').onclick = () => {
  initAudio();
  resetGame();
  if (!isTouch) canvas.requestPointerLock();
};

animate();
</script>
</body>
</html>
