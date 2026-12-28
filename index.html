---

index.html

 html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Петровск-Drive</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { background: #000; overflow: hidden; font-family: 'Arial', sans-serif; }
#canvas { display: block; width: 100vw; height: 100vh; }

/* HUD */
#hud {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  pointer-events: none; z-index: 10;
}
#money {
  position: absolute; top: 16px; right: 16px;
  color: #00ff88; font-size: 22px; font-weight: bold;
  text-shadow: 0 0 8px #00ff88;
}
#wanted {
  position: absolute; top: 48px; right: 16px;
  color: #ff4444; font-size: 18px;
  text-shadow: 0 0 6px #ff0000;
}
#speed-box {
  position: absolute; bottom: 140px; right: 16px;
  color: #fff; font-size: 14px; text-align: right;
  text-shadow: 1px 1px 3px #000;
}
#info-hint {
  position: absolute; top: 16px; left: 16px;
  color: rgba(255,255,255,0.7); font-size: 13px;
  text-shadow: 1px 1px 2px #000;
}
#action-hint {
  position: absolute; bottom: 150px; left: 50%; transform: translateX(-50%);
  color: #ffff00; font-size: 15px; font-weight: bold;
  text-shadow: 0 0 6px #ff8800;
  background: rgba(0,0,0,0.5); padding: 6px 14px; border-radius: 8px;
  display: none;
}
#time-display {
  position: absolute; top: 16px; left: 50%; transform: translateX(-50%);
  color: #fff; font-size: 15px;
  text-shadow: 1px 1px 3px #000;
}

/* Мобильные контролы */
#mobile-controls {
  position: fixed; bottom: 0; left: 0; width: 100%; height: 140px;
  pointer-events: none; z-index: 20; display: none;
}
#joystick-zone {
  position: absolute; bottom: 10px; left: 20px;
  width: 110px; height: 110px; pointer-events: all;
}
#joystick-base {
  width: 110px; height: 110px; border-radius: 50%;
  background: rgba(255,255,255,0.15);
  border: 2px solid rgba(255,255,255,0.3);
  position: relative;
}
#joystick-stick {
  width: 44px; height: 44px; border-radius: 50%;
  background: rgba(255,255,255,0.5);
  border: 2px solid rgba(255,255,255,0.8);
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  transition: none;
}
#right-buttons {
  position: absolute; bottom: 10px; right: 20px;
  display: flex; flex-direction: column; gap: 8px;
  pointer-events: all;
}
.ctrl-btn {
  width: 56px; height: 56px; border-radius: 50%;
  border: 2px solid rgba(255,255,255,0.4);
  background: rgba(0,0,0,0.5);
  color: #fff; font-size: 11px; font-weight: bold;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; user-select: none; -webkit-user-select: none;
  text-align: center; line-height: 1.2;
}
.ctrl-btn:active { background: rgba(255,255,255,0.3); }
#btn-run { background: rgba(255,140,0,0.4); }
#btn-enter { background: rgba(0,180,80,0.4); font-size: 10px; }
#center-buttons {
  position: absolute; bottom: 30px; left: 50%; transform: translateX(-50%);
  display: flex; gap: 12px; pointer-events: all;
}
#cam-left, #cam-right {
  width: 48px; height: 48px; border-radius: 50%;
  border: 2px solid rgba(255,255,255,0.3);
  background: rgba(0,0,0,0.4);
  color: #fff; font-size: 20px;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; user-select: none;
}

/* Экран загрузки */
#loading-screen {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: #0a0a0a; z-index: 100;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center; gap: 20px;
}
#loading-screen h1 {
  color: #fff; font-size: 32px; text-transform: uppercase;
  letter-spacing: 4px;
}
#loading-screen h2 {
  color: #aaa; font-size: 16px; letter-spacing: 2px;
}
#progress-bar {
  width: 300px; height: 6px; background: #333; border-radius: 3px; overflow: hidden;
}
#progress-fill {
  height: 100%; background: linear-gradient(90deg, #00ff88, #00aaff);
  width: 0%; transition: width 0.3s;
}
#loading-screen p { color: #666; font-size: 13px; }
</style>
</head>
<body>

<div id="loading-screen">
  <h1 id="canvas"></canvas>

<div id="hud">
  <div id="money">「 0</div>
  <div id="wanted"></div>
  <div id="time-display">12:00</div>
  <div id="speed-box"></div>
  <div id="info-hint">ПК: WASD + мышь | E — машина | Shift — бег</div>
  <div id="action-hint"></div>
</div>

<div id="mobile-controls">
  <div id="joystick-zone">
    <div id="joystick-base">
      <div id="joystick-stick"></div>
    </div>
  </div>
  <div id="right-buttons">
    <div class="ctrl-btn" id="btn-run">БЕГ</div>
    <div class="ctrl-btn" id="btn-enter">ВОЙТИ/<br>ВЫЙТИ</div>
  </div>
  <div id="center-buttons">
    <div id="cam-left">◀</div>
    <div id="cam-right">▶</div>
  </div>
  <div id="speed-box"></div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="main.js"></script>
</body>
</html>
 

---

main.js

 javascript
// 
// ПЕТРОВСК-DRIVE  v1.0
// Three.js браузерная игра
// 

'use strict';

// --- GLOBALS ---
let scene, camera, renderer, clock;
let player, playerBody;
let cars = [], npcs = [];
let currentCar = null;
let keys = {}, mouse = { x: 0, y: 0, dx: 0, dy: 0, locked: false };
let joystick = { active: false, x: 0, y: 0, id: null };
let mobileRunning = false;
let cameraYaw = 0, cameraPitch = 0.3;
let gameTime = 12 * 60; // минуты с начала суток
let money = 0, wantedLevel = 0;
let nearCar = null;
let isMobile = /Android|iPhone|iPad/i.test(navigator.userAgent);
let ambientLight, sunLight, moonLight;

const PLAYER_SPEED = 6;
const RUN_MULT = 2.0;
const CAR_MAX_SPEED = 28;
const CAR_ACCEL = 12;
const CAR_BRAKE = 20;
const CAR_TURN = 1.8;
const GRAVITY = -20;
const GROUND_Y = 0;

// --- ИНИЦИАЛИЗАЦИЯ ---
function init() {
  // Сцена
  scene = new THREE.Scene();
  scene.fog = new THREE.Fog(0x87ceeb, 60, 280);

  // Камера
  camera = new THREE.PerspectiveCamera(70, innerWidth / innerHeight, 0.1, 500);

  // Рендерер
  const canvas = document.getElementById('canvas');
  renderer = new THREE.WebGLRenderer({ canvas, antialias: !isMobile });
  renderer.setSize(innerWidth, innerHeight);
  renderer.setPixelRatio(isMobile ? 1 : Math.min(devicePixelRatio, 2));
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.0;

  clock = new THREE.Clock();

  // Освещение
  ambientLight = new THREE.AmbientLight(0x404060, 0.5);
  scene.add(ambientLight);

  sunLight = new THREE.DirectionalLight(0xfff5dd, 1.2);
  sunLight.position.set(50, 80, 30);
  sunLight.castShadow = true;
  sunLight.shadow.mapSize.set(isMobile ? 512 : 1024, isMobile ? 512 : 1024);
  sunLight.shadow.camera.near = 1;
  sunLight.shadow.camera.far = 300;
  sunLight.shadow.camera.left = -100;
  sunLight.shadow.camera.right = 100;
  sunLight.shadow.camera.top = 100;
  sunLight.shadow.camera.bottom = -100;
  scene.add(sunLight);

  moonLight = new THREE.DirectionalLight(0x334466, 0.3);
  moonLight.position.set(-50, 60, -30);
  scene.add(moonLight);

  // Строим город
  buildCity();
  createPlayer();
  spawnCars();
  spawnNPCs();
  setupControls();

  if (isMobile) {
    document.getElementById('mobile-controls').style.display = 'block';
    document.getElementById('info-hint').style.display = 'none';
    setupMobileControls();
  }

  // Завершение загрузки
  let p = 0;
  const loadInterval = setInterval(() => {
    p += 8;
    document.getElementById('progress-fill').style.width = p + '%';
    const texts = ['Загрузка города...','Расставляем дома...','Добавляем машины...','Запускаем жителей...','Почти готово...'];
    document.getElementById('loading-text').textContent = texts[Math.min(Math.floor(p/22), texts.length-1)];
    if (p >= 100) {
      clearInterval(loadInterval);
      setTimeout(() => {
        document.getElementById('loading-screen').style.display = 'none';
        renderer.domElement.requestPointerLock?.();
        animate();
      }, 400);
    }
  }, 60);
}

// 
// ПОСТРОЕНИЕ ГОРОДА
// 
function buildCity() {
  // Земля
  const groundGeo = new THREE.PlaneGeometry(600, 600);
  const groundMat = new THREE.MeshLambertMaterial({ color: 0x3a3a3a }); // асфальт
  const ground = new THREE.Mesh(groundGeo, groundMat);
  ground.rotation.x = -Math.PI / 2;
  ground.receiveShadow = true;
  scene.add(ground);

  // Трава по краям
  const grassGeo = new THREE.PlaneGeometry(600, 600);
  const grassMat = new THREE.MeshLambertMaterial({ color: 0x4a7a3a });
  const grass = new THREE.Mesh(grassGeo, grassMat);
  grass.rotation.x = -Math.PI / 2;
  grass.position.y = -0.02;
  scene.add(grass);

  buildRoads();
  buildBlocks();
  buildGarages();
  addStreetDetails();
  addTrees();
}

// --- ДОРОГИ (Петровск-ЗБК планировка) ---
function buildRoads() {
  const roadMat = new THREE.MeshLambertMaterial({ color: 0x222222 });
  const markMat = new THREE.MeshLambertMaterial({ color: 0xffffff });

  // Главные улицы — горизонтальные и вертикальные
  const mainRoads = [
    // [x, z, ширина, длина, горизонталь]
    [0, 0, 10, 300, true],   // ул. Ленина (центральная)
    [0, 40, 8, 300, true],   // ул. Советская
    [0, -40, 8, 300, true],  // ул. Металлургов
    [0, 80, 7, 300, true],   // ул. Кирова
    [0, -80, 7, 300, true],  // ул. Октябрьская
    [0, 0, 10, 300, false],  // пр. Победы (вертикальный)
    [60, 0, 8, 300, false],
    [-60, 0, 8, 300, false],
    [120, 0, 7, 300, false],
    [-120, 0, 7, 300, false],
  ];

  mainRoads.forEach(([x, z, w, l, horiz]) => {
    const geo = new THREE.PlaneGeometry(horiz ? l : w, horiz ? w : l);
    const mesh = new THREE.Mesh(geo, roadMat);
    mesh.rotation.x = -Math.PI / 2;
    mesh.position.set(x, 0.01, z);
    mesh.receiveShadow = true;
    scene.add(mesh);

    // Разметка (пунктир)
    for (let i = -6; i <= 6; i++) {
      const mGeo = new THREE.PlaneGeometry(horiz ? 3 : 0.2, horiz ? 0.2 : 3);
      const mark = new THREE.Mesh(mGeo, markMat);
      mark.rotation.x = -Math.PI / 2;
      mark.position.set(
        horiz ? x + i * 20 : x,
        0.02,
        horiz ? z : z + i * 20
      );
      scene.add(mark);
    }
  });

  // Пешеходные дорожки
  const sidewalkMat = new THREE.MeshLambertMaterial({ color: 0x888880 });
  const sidewalks = [
    [0, 6, 1.5, 300, true],
    [0, -6, 1.5, 300, true],
    [0, 46, 1.2, 300, true],
    [0, 34, 1.2, 300, true],
    [6, 0, 1.5, 300, false],
    [-6, 0, 1.5, 300, false],
  ];
  sidewalks.forEach(([x, z, w, l, horiz]) => {
    const geo = new THREE.PlaneGeometry(horiz ? l : w, horiz ? w : l);
    const m = new THREE.Mesh(geo, sidewalkMat);
    m.rotation.x = -Math.PI / 2;
    m.position.set(x, 0.015, z);
    scene.add(m);
  });

  // Бордюры
  const curbMat = new THREE.MeshLambertMaterial({ color: 0xaaaaaa });
  [-7, 7, -47, 47, 37, -37].forEach(z => {
    const geo = new THREE.BoxGeometry(300, 0.15, 0.4);
    const m = new THREE.Mesh(geo, curbMat);
    m.position.set(0, 0.075, z);
    scene.add(m);
  });
}

// --- КВАРТАЛЬНАЯ ЗАСТРОЙКА ---
function buildBlocks() {
  // Описание кварталов: [centerX, centerZ, кол_домов_X, кол_домов_Z, тип]
  const blocks = [
    [30, 20, 3, 2, 'panel'],
    [-30, 20, 3, 2, 'panel'],
    [30, -20, 3, 2, 'khrush'],
    [-30, -20, 3, 2, 'khrush'],
    [90, 20, 2, 2, 'panel'],
    [-90, 20, 2, 2, 'panel'],
    [90, -20, 2, 2, 'khrush'],
    [-90, -20, 2, 2, 'khrush'],
    [30, 60, 3, 2, 'private'],
    [-30, 60, 3, 2, 'private'],
    [30, -60, 3, 2, 'private'],
    [-30, -60, 3, 2, 'private'],
    [90, 60, 2, 2, 'private'],
    [-90, 60, 2, 2, 'private'],
    [0, 20, 1, 1, 'admin'],    // Администрация
    [0, -20, 1, 1, 'shop'],    // Магазин
    [0, 60, 1, 1, 'school'],
  ];

  blocks.forEach(([cx, cz, nx, nz, type]) => {
    for (let ix = 0; ix < nx; ix++) {
      for (let iz = 0; iz < nz; iz++) {
        const x = cx + (ix - (nx-1)/2) * 18;
        const z = cz + (iz - (nz-1)/2) * 18;
        buildBuilding(x, z, type);
      }
    }
  });
}

function buildBuilding(x, z, type) {
  let w, d, h, color, roofColor;

  const rng = Math.abs(Math.sin(x * 7.3 + z * 3.1));

  switch(type) {
    case 'panel':
      w = 10 + rng * 4; d = 8 + rng * 3; h = 12 + rng * 10;
      color = [0x9e9e9e, 0xb5b5a0, 0xa0a890, 0x8a9080][Math.floor(rng*4)];
      roofColor = 0x666660;
      break;
    case 'khrush':
      w = 9 + rng * 3; d = 7; h = 8 + rng * 5;
      color = [0xd4c8b0, 0xc8c0a8, 0xb8b090][Math.floor(rng*3)];
      roofColor = 0x556655;
      break;
    case 'private':
      w = 6 + rng * 3; d = 6 + rng * 2; h = 3.5 + rng * 2;
      color = [0xd4a060, 0xe0c090, 0xc8906040][Math.floor(rng*3)];
      roofColor = 0x993322;
      break;
    case 'admin':
      w = 14; d = 10; h = 9;
      color = 0xddd8c8; roofColor = 0x445544;
      break;
    case 'shop':
      w = 12; d = 8; h = 5;
      color = 0xf0e8d0; roofColor = 0x224488;
      break;
    case 'school':
      w = 18; d = 10; h = 8;
      color = 0xe8dfc0; roofColor = 0x558855;
      break;
    default:
      w = 8; d = 7; h = 10; color = 0xaaaaaa; roofColor = 0x666666;
  }

  // Основа
  const geo = new THREE.BoxGeometry(w, h, d);
  const mat = new THREE.MeshLambertMaterial({ color });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.position.set(x, h / 2, z);
  mesh.castShadow = true;
  mesh.receiveShadow = true;
  scene.add(mesh);

  // Крыша
  const roofGeo = new THREE.BoxGeometry(w + 0.4, 0.5, d + 0.4);
  const roofMat = new THREE.MeshLambertMaterial({ color: roofColor });
  const roof = new THREE.Mesh(roofGeo, roofMat);
  roof.position.set(x, h + 0.25, z);
  scene.add(roof);

  // Окна
  addWindows(mesh, x, z, w, h, d);

  // Вывески для магазинов
  if (type === 'shop') {
    addSign(x, z, 3.5, '🛒 ПРОДУКТЫ', 0x2244aa);
  }
  if (type === 'admin') {
    addSign(x, z, 5.5, 'АДМИНИСТРАЦИЯ', 0x224422);
  }
}

function addWindows(building, bx, bz, bw, bh, bd) {
  const winMat = new THREE.MeshLambertMaterial({ color: 0x8ab4d8, emissive: 0x112233 });
  const winW = 0.9, winH = 1.1;
  const cols = Math.max(2, Math.floor(bw / 2.5));
  const rows = Math.max(1, Math.floor(bh / 3.5));

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      const wx = bx - bw/2 + (col + 0.5) * (bw / cols) + bw/cols * 0.1;
      const wy = 1.5 + row * 3;
      // Перед
      const geo = new THREE.PlaneGeometry(winW, winH);
      const w1 = new THREE.Mesh(geo, winMat);
      w1.position.set(wx, wy, bz + bd/2 + 0.05);
      scene.add(w1);
      // Зад
      const w2 = new THREE.Mesh(geo, winMat);
      w2.position.set(wx, wy, bz - bd/2 - 0.05);
      w2.rotation.y = Math.PI;
      scene.add(w2);
    }
  }
}

function addSign(x, z, y, text, color) {
  const geo = new THREE.BoxGeometry(5, 0.8, 0.2);
  const mat = new THREE.MeshLambertMaterial({ color });
  const sign = new THREE.Mesh(geo, mat);
  sign.position.set(x, y, z + 4.1);
  scene.add(sign);
}

// --- ГАРАЖИ ---
function buildGarages() {
  const garagePositions = [
    [15, 50], [-15, 50], [35, 50], [-35, 50],
    [15, -50], [-15, -50], [35, -50],
    [75, 50], [85, 50], [95, 50],
    [-75, -50], [-85, -50], [-95, -50],
  ];

  const garageMat = new THREE.MeshLambertMaterial({ color: 0x778899 });
  const doorMat = new THREE.MeshLambertMaterial({ color: 0x556677 });

  garagePositions.forEach(([x, z]) => {
    // Корпус
    const geo = new THREE.BoxGeometry(4, 3, 5);
    const m = new THREE.Mesh(geo, garageMat);
    m.position.set(x, 1.5, z);
    m.castShadow = true;
    scene.add(m);
    // Ворота
    const dGeo = new THREE.BoxGeometry(3, 2.4, 0.15);
    const door = new THREE.Mesh(dGeo, doorMat);
    door.position.set(x, 1.2, z + 2.55);
    scene.add(door);
  });
}

// --- УЛИЧНЫЕ ДЕТАЛИ ---
function addStreetDetails() {
  // Фонари
  const polemat = new THREE.MeshLambertMaterial({ color: 0x888888 });
  const lampMat = new THREE.MeshLambertMaterial({ color: 0xffffaa, emissive: 0x886600 });
  const lampPositions = [
    [8, 0], [-8, 0], [8, 40], [-8, 40], [8, -40], [-8, -40],
    [68, 0], [-68, 0], [68, 40], [-68, 40],
    [8, 80], [-8, 80], [8, -80], [-8, -80],
  ];
  lampPositions.forEach(([x, z]) => {
    for (let i = -6; i <= 6; i += 3) {
      const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.1, 5, 6), polemat);
      pole.position.set(x, 2.5, z + i * 15);
      scene.add(pole);
      const lamp = new THREE.Mesh(new THREE.SphereGeometry(0.3, 8, 6), lampMat);
      lamp.position.set(x, 5.3, z + i * 15);
      scene.add(lamp);
      // Свет от фонаря
      if (Math.abs(i) <= 3) {
        const pl = new THREE.PointLight(0xffee88, 0, 15);
        pl.position.set(x, 5.2, z + i * 15);
        pl.userData.isStreetLamp = true;
        scene.add(pl);
      }
    }
  });

  // Скамейки
  const benchMat = new THREE.MeshLambertMaterial({ color: 0x8B6914 });
  const benchMetal = new THREE.MeshLambertMaterial({ color: 0x444444 });
  [[10, 5],[10, -5],[10, 45],[10, -45],[-10, 5],[-10, -5]].forEach(([x, z]) => {
    const seat = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.1, 0.4), benchMat);
    seat.position.set(x, 0.45, z);
    scene.add(seat);
    const leg1 = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.45, 0.4), benchMetal);
    leg1.position.set(x - 0.65, 0.22, z);
    scene.add(leg1);
    const leg2 = leg1.clone();
    leg2.position.set(x + 0.65, 0.22, z);
    scene.add(leg2);
  });

  // Мусорные баки
  const binMat = new THREE.MeshLambertMaterial({ color: 0x336633 });
  [[12, 8],[12, -8],[-12, 8],[12, 48],[-12, 48]].forEach(([x, z]) => {
    const bin = new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.25, 0.8, 8), binMat);
    bin.position.set(x, 0.4, z);
    scene.add(bin);
  });

  // Заправка
  buildGasStation(100, -60);

  // Рынок / ларьки
  buildMarket(50, 0);
}

function buildGasStation(x, z) {
  // Навес
  const canopyMat = new THREE.MeshLambertMaterial({ color: 0xdd2222 });
  const canopy = new THREE.Mesh(new THREE.BoxGeometry(16, 0.3, 10), canopyMat);
  canopy.position.set(x, 5, z);
  scene.add(canopy);
  // Колонны
  [[x-6, z-3],[x-6, z+3],[x+6, z-3],[x+6, z+3]].forEach(([px, pz]) => {
    const col = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.2, 5, 8),
      new THREE.MeshLambertMaterial({ color: 0xcccccc }));
    col.position.set(px, 2.5, pz);
    scene.add(col);
  });
  // Колонки
  const pumpMat = new THREE.MeshLambertMaterial({ color: 0x226699 });
  [[x-2, z],[x+2, z]].forEach(([px, pz]) => {
    const pump = new THREE.Mesh(new THREE.BoxGeometry(0.6, 1.4, 0.4), pumpMat);
    pump.position.set(px, 0.7, pz);
    scene.add(pump);
  });
  // Здание кассы
  const cashMat = new THREE.MeshLambertMaterial({ color: 0xf5f0e0 });
  const cash = new THREE.Mesh(new THREE.BoxGeometry(5, 3, 4), cashMat);
  cash.position.set(x + 8, 1.5, z);
  scene.add(cash);
}

function buildMarket(x, z) {
  const matGray = new THREE.MeshLambertMaterial({ color: 0xbbbbbb });
  for (let i = 0; i < 4; i++) {
    const stall = new THREE.Mesh(new THREE.BoxGeometry(3, 2.5, 2), matGray);
    stall.position.set(x + i * 4 - 6, 1.25, z);
    stall.castShadow = true;
    scene.add(stall);
    // Крыша ларька
    const roof = new THREE.Mesh(new THREE.BoxGeometry(3.4, 0.2, 2.4),
      new THREE.MeshLambertMaterial({ color: 0x228833 }));
    roof.position.set(x + i * 4 - 6, 2.6, z);
    scene.add(roof);
  }
}

// --- ДЕРЕВЬЯ ---
function addTrees() {
  const trunkMat = new THREE.MeshLambertMaterial({ color: 0x5c3d1a });
  const leafColors = [0x2d7a2d, 0x3a8c3a, 0x4a9e2a, 0x267026];

  const treeSpots = [];
  // Вдоль улиц
  for (let i = -7; i <= 7; i++) {
    treeSpots.push([9, i * 18], [-9, i * 18]);
    treeSpots.push([9, 40 + i * 15], [-9, 40 + i * 15]);
    treeSpots.push([9, -40 + i * 15], [-9, -40 + i * 15]);
  }
  // Во дворах
  for (let x = -130; x <= 130; x += 25) {
    for (let z = -130; z <= 130; z += 25) {
      if (Math.abs(x) > 15 && Math.abs(z) > 15) {
        treeSpots.push([x + (Math.random()-0.5)*8, z + (Math.random()-0.5)*8]);
      }
    }
  }

  treeSpots.forEach(([x, z]) => {
    const h = 3 + Math.random() * 3;
    const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.15, h, 6), trunkMat);
    trunk.position.set(x, h/2, z);
    trunk.castShadow = true;
    scene.add(trunk);

    const leafR = 1.2 + Math.random();
    const leafMat = new THREE.MeshLambertMaterial({
      color: leafColors[Math.floor(Math.random() * leafColors.length)]
    });
    const leaves = new THREE.Mesh(new THREE.SphereGeometry(leafR, 7, 6), leafMat);
    leaves.position.set(x, h + leafR * 0.6, z);
    leaves.castShadow = true;
    scene.add(leaves);
  });
}

// 
// ПЕРСОНАЖ
// 
function createPlayer() {
  const group = new THREE.Group();

  // Тело
  const bodyGeo = new THREE.BoxGeometry(0.5, 0.8, 0.3);
  const bodyMat = new THREE.MeshLambertMaterial({ color: 0x1a3a6e });
  const body = new THREE.Mesh(bodyGeo, bodyMat);
  body.position.y = 0;
  body.castShadow = true;
  group.add(body);

  // Голова
  const headGeo = new THREE.BoxGeometry(0.4, 0.4, 0.4);
  const headMat = new THREE.MeshLambertMaterial({ color: 0xd4a373 });
  const head = new THREE.Mesh(headGeo, headMat);
  head.position.y = 0.6;
  head.castShadow = true;
  group.add(head);

  // Ноги
  const legMat = new THREE.MeshLambertMaterial({ color: 0x222244 });
  [-0.14, 0.14].forEach(lx => {
    const leg = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.5, 0.25), legMat);
    leg.position.set(lx, -0.65, 0);
    leg.castShadow = true;
    group.add(leg);
  });

  group.position.set(2, 0.95, 0);
  scene.add(group);
  player = group;

  playerBody = {
    velY: 0,
    onGround: true,
    moveDir: new THREE.Vector3(),
  };
}

// 
// МАШИНЫ
// 
const CAR_DEFS = [
  { name: 'Приора', color: 0xaa2222, w: 1.8, h: 1.4, l: 4.3 },
  { name: 'Гранта', color: 0x2244aa, w: 1.75, h: 1.4, l: 4.2 },
  { name: 'ВАЗ 2107', color: 0x228822, w: 1.65, h: 1.5, l: 4.1 },
  { name: 'ВАЗ 2114', color: 0x888822, w: 1.7, h: 1.45, l: 4.15 },
  { name: 'Mark II', color: 0x111111, w: 1.8, h: 1.45, l: 4.5 },
  { name: 'Camry', color: 0xdddddd, w: 1.85, h: 1.5, l: 4.7 },
  { name: 'Chaser', color: 0x334455, w: 1.78, h: 1.42, l: 4.6 },
];

const carSpawnPoints = [
  [5, 0, 0],[5, 40, 0],[5, -40, 0],[-5, 20, 0],[-5, -20, 0],
  [65, 0, 0],[65, 40, 0],[-65, 20, 0],[65, -20, 0],
  [0, 10, Math.PI/2],[0, -10, Math.PI/2],[40, 0, Math.PI/2],
  [5, 80, 0],[5, -80, 0],[125, 0, 0],[-125, 0, 0],
];

function spawnCars() {
  carSpawnPoints.forEach(([x, z, rot]) => {
    const def = CAR_DEFS[Math.floor(Math.random() * CAR_DEFS.length)];
    const car = createCar(def, x, z, rot);
    cars.push(car);
  });
}

function createCar(def, x, z, rot = 0) {
  const group = new THREE.Group();

  // Кузов
  const bodyMat = new THREE.MeshLambertMaterial({ color: def.color });
  const body = new THREE.Mesh(new THREE.BoxGeometry(def.w, def.h * 0.55, def.l), bodyMat);
  body.position.y = def.h * 0.3;
  body.castShadow = true;
  group.add(body);

  // Салон/крыша
  const cabinMat = new THREE.MeshLambertMaterial({ color: def.color });
  const cabin = new THREE.Mesh(new THREE.BoxGeometry(def.w * 0.85, def.h * 0.45, def.l * 0.55), cabinMat);
  cabin.position.set(0, def.h * 0.3 + def.h * 0.45 * 0.5, def.l * 0.03);
  cabin.castShadow = true;
  group.add(cabin);

  // Стёкла
  const glassMat = new THREE.MeshLambertMaterial({ color: 0x88bbcc, transparent: true, opacity: 0.5 });
  const windshield = new THREE.Mesh(new THREE.PlaneGeometry(def.w * 0.8, def.h * 0.4), glassMat);
  windshield.rotation.y = Math.PI;
  windshield.position.set(0, def.h * 0.52, def.l * 0.28);
  group.add(windshield);

  // Колёса
  const wheelMat = new THREE.MeshLambertMaterial({ color: 0x222222 });
  const rimMat = new THREE.MeshLambertMaterial({ color: 0xaaaaaa });
  const wheelR = 0.33;
  [[-def.w/2, def.l*0.35],[-def.w/2,-def.l*0.33],[def.w/2,def.l*0.35],[def.w/2,-def.l*0.33]].forEach(([wx, wz]) => {
    const wheel = new THREE.Mesh(new THREE.CylinderGeometry(wheelR, wheelR, 0.22, 12), wheelMat);
    wheel.rotation.z = Math.PI / 2;
    wheel.position.set(wx, wheelR, wz);
    group.add(wheel);
    const rim = new THREE.Mesh(new THREE.CylinderGeometry(wheelR*0.6, wheelR*0.6, 0.23, 8), rimMat);
    rim.rotation.z = Math.PI / 2;
    rim.position.set(wx, wheelR, wz);
    group.add(rim);
  });

  // Фары
  const headlightMat = new THREE.MeshLambertMaterial({ color: 0xffeecc, emissive: 0x332200 });
  [[def.w*0.35, def.l*0.5],[-def.w*0.35, def.l*0.5]].forEach(([hx, hz]) => {
    const hl = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.2, 0.1), headlightMat);
    hl.position.set(hx, def.h * 0.3 + 0.05, hz);
    group.add(hl);
  });

  // Стоп-сигналы
  const stopMat = new THREE.MeshLambertMaterial({ color: 0xdd0000, emissive: 0x440000 });
  [[def.w*0.35, -def.l*0.5],[-def.w*0.35, -def.l*0.5]].forEach(([sx, sz]) => {
    const sl = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.2, 0.1), stopMat);
    sl.position.set(sx, def.h * 0.3, sz);
    group.add(sl);
  });

  group.position.set(x, 0, z);
  group.rotation.y = rot;
  scene.add(group);

  return {
    mesh: group,
    def,
    speed: 0,
    steer: 0,
    driven: false,
  };
}

// 
// NPC
// 
const NPC_PHRASES = [
  'Эй!', 'Смотри куда едешь!', 'Помогите!', 'Вот блин...',
  'Привет!', 'Как дела?', 'Нормально всё...', 'Погода-то...',
  'Ай!', 'Ты чё?!', 'Иди отсюда!', 'Всё нормально',
];

function spawnNPCs() {
  const npcColors = [0xd4a373, 0x9c6b3c, 0xe0c090, 0xc8805a];
  const clothColors = [0x334455, 0x553322, 0x445533, 0x884422, 0x222266];

  for (let i = 0; i < (isMobile ? 15 : 25); i++) {
    const group = new THREE.Group();
    const skinColor = npcColors[Math.floor(Math.random() * npcColors.length)];
    const clothColor = clothColors[Math.floor(Math.random() * clothColors.length)];

    // Тело
    const body = new THREE.Mesh(new THREE.BoxGeometry(0.4, 0.7, 0.25),
      new THREE.MeshLambertMaterial({ color: clothColor }));
    body.position.y = 0;
    body.castShadow = true;
    group.add(body);

    // Голова
    const head = new THREE.Mesh(new THREE.BoxGeometry(0.35, 0.35, 0.35),
      new THREE.MeshLambertMaterial({ color: skinColor }));
    head.position.y = 0.52;
    group.add(head);

    // Ноги
    [-0.11, 0.11].forEach(lx => {
      const leg = new THREE.Mesh(new THREE.BoxGeometry(0.17, 0.44, 0.22),
        new THREE.MeshLambertMaterial({ color: 0x222244 }));
      leg.position.set(lx, -0.57, 0);
      group.add(leg);
    });

    // Случайная позиция на тротуаре
    const paths = [
      [8, 0], [-8, 0], [8, 40], [-8, 40], [8, -40], [-8, -40],
      [0, 6], [0, -6], [0, 46], [0, 34],
    ];
    const path = paths[i % paths.length];
    const spawnX = path[0] + (Math.random() - 0.5) * 2;
    const spawnZ = path[1] + (Math.random() - 0.5) * 30;

    group.position.set(spawnX, 0.9, spawnZ);
    scene.add(group);

    npcs.push({
      mesh: group,
      walkDir: new THREE.Vector3((Math.random()-0.5), 0, (Math.random()-0.5)).normalize(),
      walkSpeed: 0.8 + Math.random() * 0.6,
      walkTime: 0,
      pauseTime: 0,
      state: 'walk',
      phrase: null,
      phraseTimer: 0,
    });
  }
}

// 
// УПРАВЛЕНИЕ
// 
function setupControls() {
  // Клавиши
  document.addEventListener('keydown', e => { keys[e.code] = true; });
  document.addEventListener('keyup', e => { keys[e.code] = false; });

  // Мышь (pointer lock)
  document.addEventListener('click', () => {
    if (!isMobile) renderer.domElement.requestPointerLock?.();
  });
  document.addEventListener('pointerlockchange', () => {
    mouse.locked = document.pointerLockElement === renderer.domElement;
  });
  document.addEventListener('mousemove', e => {
    if (mouse.locked) {
      cameraYaw -= e.movementX * 0.002;
      cameraPitch -= e.movementY * 0.002;
      cameraPitch = Math.max(-0.1, Math.min(0.8, cameraPitch));
    }
  });

  // Клавиша E — войти/выйти из машины
  document.addEventListener('keydown', e => {
    if (e.code === 'KeyE') toggleCar();
  });

  // Ресайз
  window.addEventListener('resize', () => {
    camera.aspect = innerWidth / innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(innerWidth, innerHeight);
  });
}

function setupMobileControls() {
  const zone = document.getElementById('joystick-zone');
  const stick = document.getElementById('joystick-stick');

  zone.addEventListener('touchstart', e => {
    e.preventDefault();
    const t = e.changedTouches[0];
    joystick.active = true;
    joystick.id = t.identifier;
    joystick.startX = t.clientX;
    joystick.startY = t.clientY;
    joystick.x = 0;
    joystick.y = 0;
  }, { passive: false });

  zone.addEventListener('touchmove', e => {
    e.preventDefault();
    for (let t of e.changedTouches) {
      if (t.identifier === joystick.id) {
        const dx = t.clientX - joystick.startX;
        const dy = t.clientY - joystick.startY;
        const dist = Math.hypot(dx, dy);
        const maxR = 35;
        const r = Math.min(dist, maxR);
        const angle = Math.atan2(dy, dx);
        joystick.x = Math.cos(angle) * r / maxR;
        joystick.y = Math.sin(angle) * r / maxR;
        stick.style.transform =  translate(calc(-50% + 」{Math.cos(angle)*r}px), calc(-50% + 「{Math.sin(angle)*r}px)) ;
      }
    }
  }, { passive: false });

  ['touchend', 'touchcancel'].forEach(ev => {
    zone.addEventListener(ev, e => {
      for (let t of e.changedTouches) {
        if (t.identifier === joystick.id) {
          joystick.active = false;
          joystick.x = 0;
          joystick.y = 0;
          stick.style.transform = 'translate(-50%, -50%)';
        }
      }
    });
  });

  document.getElementById('btn-run').addEventListener('touchstart', e => { e.preventDefault(); mobileRunning = true; });
  document.getElementById('btn-run').addEventListener('touchend', () => { mobileRunning = false; });
  document.getElementById('btn-enter').addEventListener('touchstart', e => { e.preventDefault(); toggleCar(); });

  document.getElementById('cam-left').addEventListener('touchstart', e => {
    e.preventDefault(); keys['CamLeft'] = true;
  });
  document.getElementById('cam-left').addEventListener('touchend', () => { keys['CamLeft'] = false; });
  document.getElementById('cam-right').addEventListener('touchstart', e => {
    e.preventDefault(); keys['CamRight'] = true;
  });
  document.getElementById('cam-right').addEventListener('touchend', () => { keys['CamRight'] = false; });
}

function toggleCar() {
  if (currentCar) {
    // Выходим
    player.position.copy(currentCar.mesh.position);
    player.position.x += 2;
    player.position.y = 0.95;
    player.visible = true;
    currentCar.driven = false;
    currentCar = null;
  } else if (nearCar) {
    // Садимся
    currentCar = nearCar;
    currentCar.driven = true;
    player.visible = false;
  }
}

// 
// ГЛАВНЫЙ ЦИКЛ
// 
function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);
  gameTime += dt * 2; // 1 реальная секунда = 2 мин. игрового времени
  if (gameTime >= 24 * 60) gameTime = 0;

  updateDayNight();
  updatePlayer(dt);
  updateCars(dt);
  updateNPCs(dt);
  updateCamera();
  updateHUD();

  renderer.render(scene, camera);
}

// 
// ДЕНЬ/НОЧЬ
// 
function updateDayNight() {
  const hour = gameTime / 60;
  let skyColor, ambIntensity, sunIntensity;

  if (hour < 5) {
    // Ночь
    skyColor = new THREE.Color(0x05080f);
    ambIntensity = 0.08; sunIntensity = 0;
  } else if (hour < 7) {
    // Рассвет
    const t = (hour - 5) / 2;
    skyColor = new THREE.Color(0x05080f).lerp(new THREE.Color(0xff9966), t);
    ambIntensity = 0.08 + t * 0.3;
    sunIntensity = t * 0.8;
  } else if (hour < 17) {
    // День
    skyColor = new THREE.Color(0x87ceeb);
    ambIntensity = 0.5; sunIntensity = 1.2;
  } else if (hour < 20) {
    // Закат
    const t = (hour - 17) / 3;
    skyColor = new THREE.Color(0x87ceeb).lerp(new THREE.Color(0xff5522), t);
    ambIntensity = 0.5 - t * 0.3;
    sunIntensity = 1.2 - t * 0.9;
  } else {
    // Ночь
    const t = Math.min((hour - 20) / 2, 1);
    skyColor = new THREE.Color(0xff5522).lerp(new THREE.Color(0x05080f), t);
    ambIntensity = 0.08; sunIntensity = 0;
  }

  renderer.setClearColor(skyColor);
  scene.fog.color.copy(skyColor);
  ambientLight.intensity = ambIntensity;
  sunLight.intensity = sunIntensity;

  // Уличные фонари
  const isNight = hour < 6 || hour > 19;
  scene.children.forEach(c => {
    if (c.userData.isStreetLamp) {
      c.intensity = isNight ? 0.8 : 0;
    }
  });
  // Фары машин
  cars.forEach(car => {
    car.mesh.children.forEach(ch => {
      if (ch.material && ch.material.emissive) {
        const isHeadlight = ch.material.color?.getHex() === 0xffeecc;
        if (isHeadlight) {
          ch.material.emissiveIntensity = isNight ? 1 : 0;
        }
      }
    });
  });
}

// 
// ОБНОВЛЕНИЕ ИГРОКА
// 
function updatePlayer(dt) {
  if (currentCar) return;

  const running = keys['ShiftLeft'] || keys['ShiftRight'] || mobileRunning;
  const speed = PLAYER_SPEED * (running ? RUN_MULT : 1);

  // Направление движения
  let fx = 0, fz = 0;
  if (joystick.active) {
    // Мобиль — джойстик
    const cos = Math.cos(cameraYaw);
    const sin = Math.sin(cameraYaw);
    fx = joystick.x * cos + joystick.y * sin;
    fz = joystick.y * cos - joystick.x * sin;
  } else {
    // ПК — WASD
    if (keys['KeyW'] || keys['ArrowUp']) { fx -= Math.sin(cameraYaw); fz -= Math.cos(cameraYaw); }
    if (keys['KeyS'] || keys['ArrowDown']) { fx += Math.sin(cameraYaw); fz += Math.cos(cameraYaw); }
    if (keys['KeyA'] || keys['ArrowLeft']) { fx -= Math.cos(cameraYaw); fz += Math.sin(cameraYaw); }
    if (keys['KeyD'] || keys['ArrowRight']) { fx += Math.cos(cameraYaw); fz -= Math.sin(cameraYaw); }
  }

  const len = Math.hypot(fx, fz);
  if (len > 0) {
    fx /= len; fz /= len;
    player.position.x += fx * speed * dt;
    player.position.z += fz * speed * dt;
    player.rotation.y = Math.atan2(fx, fz);

    // Анимация ходьбы (покачивание)
    const walkCycle = Date.now() * 0.008 * (running ? 2 : 1);
    player.children[2].rotation.x = Math.sin(walkCycle) * 0.4;
    player.children[3].rotation.x = -Math.sin(walkCycle) * 0.4;
  }

  // Гравитация
  playerBody.velY += GRAVITY * dt;
  player.position.y += playerBody.velY * dt;
  if (player.position.y <= 0.95) {
    player.position.y = 0.95;
    playerBody.velY = 0;
    playerBody.onGround = true;
  }

  // Вращение камеры кнопками
  if (keys['CamLeft']) cameraYaw += dt * 1.5;
  if (keys['CamRight']) cameraYaw -= dt * 1.5;

  // Граница мира
  player.position.x = Math.max(-280, Math.min(280, player.position.x));
  player.position.z = Math.max(-280, Math.min(280, player.position.z));

  // Проверка близости машины
  nearCar = null;
  let minDist = 3.5;
  cars.forEach(car => {
    if (!car.driven) {
      const dist = player.position.distanceTo(car.mesh.position);
      if (dist < minDist) { nearCar = car; minDist = dist; }
    }
  });
}

// 
// ОБНОВЛЕНИЕ МАШИН
// 
function updateCars(dt) {
  cars.forEach(car => {
    if (car.driven && car === currentCar) {
      updatePlayerCar(car, dt);
    }
    // Физика
    car.mesh.position.y = 0;
  });
}

function updatePlayerCar(car, dt) {
  let accel = 0, steerInput = 0;

  if (joystick.active) {
    accel = -joystick.y;
    steerInput = -joystick.x;
  } else {
    if (keys['KeyW'] || keys['ArrowUp']) accel = 1;
    if (keys['KeyS'] || keys['ArrowDown']) accel = -0.6;
    if (keys['KeyA'] || keys['ArrowLeft']) steerInput = 1;
    if (keys['KeyD'] || keys['ArrowRight']) steerInput = -1;
  }

  // Ускорение
  if (accel !== 0) {
    car.speed += accel * CAR_ACCEL * dt;
  } else {
    car.speed *= (1 - CAR_BRAKE * dt * 0.15);
  }
  car.speed = Math.max(-CAR_MAX_SPEED * 0.4, Math.min(CAR_MAX_SPEED, car.speed));

  // Поворот (только при движении)
  if (Math.abs(car.speed) > 0.5) {
    car.mesh.rotation.y += steerInput * CAR_TURN * dt * Math.sign(car.speed);
  }

  // Движение
  car.mesh.position.x -= Math.sin(car.mesh.rotation.y) * car.speed * dt;
  car.mesh.position.z -= Math.cos(car.mesh.rotation.y) * car.speed * dt;

  // Граница
  car.mesh.position.x = Math.max(-280, Math.min(280, car.mesh.position.x));
  car.mesh.position.z = Math.max(-280, Math.min(280, car.mesh.position.z));

  // Синхронизация персонажа
  player.position.copy(car.mesh.position);
  player.position.y = 0.95;
}

// 
// ОБНОВЛЕНИЕ NPC
// 
function updateNPCs(dt) {
  npcs.forEach(npc => {
    if (npc.state === 'walk') {
      npc.mesh.position.x += npc.walkDir.x * npc.walkSpeed * dt;
      npc.mesh.position.z += npc.walkDir.z * npc.walkSpeed * dt;
      npc.walkTime += dt;

      // Поворот NPC в направлении движения
      if (npc.walkDir.length() > 0) {
        npc.mesh.rotation.y = Math.atan2(npc.walkDir.x, npc.walkDir.z);
      }

      // Анимация ног
      const wc = Date.now() * 0.006;
      if (npc.mesh.children[2]) npc.mesh.children[2].rotation.x = Math.sin(wc) * 0.35;
      if (npc.mesh.children[3]) npc.mesh.children[3].rotation.x = -Math.sin(wc) * 0.35;

      if (npc.walkTime > 3 + Math.random() * 4) {
        npc.state = 'pause';
        npc.pauseTime = 1 + Math.random() * 3;
        npc.walkTime = 0;
      }

      // Держать на тротуаре
      npc.mesh.position.x = Math.max(-280, Math.min(280, npc.mesh.position.x));
      npc.mesh.position.z = Math.max(-280, Math.min(280, npc.mesh.position.z));

    } else if (npc.state === 'pause') {
      npc.pauseTime -= dt;
      if (npc.pauseTime <= 0) {
        npc.state = 'walk';
        npc.walkDir.set(Math.random()-0.5, 0, Math.random()-0.5).normalize();
      }
    }

    // Высота
    npc.mesh.position.y = 0.9;

    // Реакция на игрока (убегать если рядом машина на скорости)
    if (currentCar && Math.abs(currentCar.speed) > 5) {
      const dist = npc.mesh.position.distanceTo(currentCar.mesh.position);
      if (dist < 8) {
        npc.walkDir.copy(npc.mesh.position).sub(currentCar.mesh.position).normalize();
        npc.walkSpeed = 3.5;
        npc.state = 'walk';
      } else {
        npc.walkSpeed = Math.max(0.8, npc.walkSpeed - dt * 1.5);
      }
    }
  });
}

// 
// КАМЕРА
// 
function updateCamera() {
  const target = currentCar ? currentCar.mesh.position : player.position;
  const camDist = currentCar ? 10 : 5;
  const camHeight = currentCar ? 4 : 2.5;

  const cx = target.x + Math.sin(cameraYaw) * Math.cos(cameraPitch) * camDist;
  const cy = target.y + Math.sin(cameraPitch) * camDist + camHeight;
  const cz = target.z + Math.cos(cameraYaw) * Math.cos(cameraPitch) * camDist;

  camera.position.set(cx, cy, cz);
  camera.lookAt(target.x, target.y + (currentCar ? 1 : 0.5), target.z);

  // Обновление позиции солнца вслед за игроком
  sunLight.position.set(target.x + 50, 80, target.z + 30);
  sunLight.target.position.copy(target);
  sunLight.target.updateMatrixWorld();
}

// 
// HUD
// 
function updateHUD() {
  document.getElementById('money').textContent = '」 ' + money.toLocaleString('ru');

  const stars = wantedLevel > 0 ? '★'.repeat(wantedLevel) + '☆'.repeat(5 - wantedLevel) : '';
  document.getElementById('wanted').textContent = stars;

  const hour = Math.floor(gameTime / 60);
  const min = Math.floor(gameTime % 60);
  document.getElementById('time-display').textContent =
    hour.toString().padStart(2, '0') + ':' + min.toString().padStart(2, '0');

  if (currentCar) {
    const kmh = Math.abs(Math.round(currentCar.speed * 3.6));
    document.getElementById('speed-box').textContent = kmh + ' км/ч\n' + currentCar.def.name;
  } else {
    document.getElementById('speed-box').textContent = '';
  }

  // Подсказка «войти в машину»
  const hint = document.getElementById('action-hint');
  if (nearCar && !currentCar) {
    hint.textContent = isMobile ? 'ВОЙТИ/ВЫЙТИ — нажми кнопку' : 'E — сесть в ' + nearCar.def.name;
    hint.style.display = 'block';
  } else if (currentCar) {
    hint.textContent = isMobile ? 'ВОЙТИ/ВЫЙТИ — выйти из машины' : 'E — выйти из машины';
    hint.style.display = 'block';
  } else {
    hint.style.display = 'none';
  }
}

// 
// СТАРТ
// 
window.addEventListener('load', init);
 

---
