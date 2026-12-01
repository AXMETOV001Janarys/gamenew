<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NARUTO: Valley of the End — Remastered</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #070c14; color: #fff; font-family: 'Segoe UI', Arial, sans-serif; overflow: hidden; user-select: none; }
  canvas { display: block; width: 100vw; height: 100vh; }

  #hud {
    position: fixed; top: 16px; left: 20px; right: 20px;
    display: flex; justify-content: space-between; align-items: flex-start;
    pointer-events: none; z-index: 10;
  }
  .panel {
    background: linear-gradient(145deg, rgba(14, 22, 36, 0.9), rgba(8, 13, 22, 0.94));
    border: 2px solid #ff7b00; border-radius: 12px; padding: 10px 16px;
    box-shadow: 0 6px 24px rgba(0, 0, 0, 0.75);
  }
  .bars { display: flex; flex-direction: column; gap: 6px; min-width: 240px; }
  .bar-row { display: flex; align-items: center; gap: 8px; font-size: 12px; font-weight: bold; }
  .bar-bg { flex: 1; height: 12px; background: #181e26; border-radius: 6px; overflow: hidden; border: 1px solid #4a5568; }
  #hp-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #dc2626, #ff7b00); transition: width 0.15s; }
  #chakra-fill { height: 100%; width: 100%; background: linear-gradient(90deg, #0284c7, #38bdf8); transition: width 0.1s; }
  #kyuubi-badge { font-size: 11px; color: #fbbf24; font-weight: bold; display: none; }

  .stats { display: flex; gap: 12px; }
  .stat-box { text-align: center; min-width: 95px; }
  .stat-box small { display: block; color: #ffb366; font-size: 10px; letter-spacing: 1px; }
  .stat-box b { font-size: 22px; }

  #controls-hint {
    position: fixed; bottom: 14px; left: 50%; transform: translateX(-50%);
    background: rgba(10, 15, 25, 0.9); border: 1px solid rgba(255, 123, 0, 0.55);
    padding: 8px 18px; border-radius: 8px; font-size: 12px; white-space: nowrap;
    pointer-events: none; z-index: 10;
  }

  #overlay {
    position: fixed; inset: 0; background: rgba(5, 9, 15, 0.9);
    display: flex; align-items: center; justify-content: center; z-index: 999;
  }
  .card {
    background: linear-gradient(160deg, #162030, #0b1019);
    border: 2px solid #ff7b00; border-radius: 16px; padding: 34px;
    text-align: center; max-width: 540px; box-shadow: 0 0 60px rgba(255, 123, 0, 0.35);
  }
  .card h1 { color: #ff8c1a; font-size: 28px; margin-bottom: 12px; text-shadow: 0 2px 12px rgba(255, 123, 0, 0.6); }
  .card p { color: #cbd5e1; font-size: 14px; line-height: 1.6; margin-bottom: 18px; }

  .upload-box {
    margin-bottom: 20px; padding: 12px;
    background: rgba(255, 123, 0, 0.08); border: 1px dashed #ff7b00; border-radius: 10px;
  }
  .upload-label {
    display: inline-block; background: #1e293b; color: #ffaa44;
    border: 1px solid #ff7b00; padding: 8px 16px; border-radius: 6px;
    cursor: pointer; font-size: 13px; font-weight: bold; transition: 0.2s;
  }
  .upload-label:hover { background: #334155; }
  #bg-status { display: block; margin-top: 6px; font-size: 12px; color: #94a3b8; }

  button.play-btn {
    background: linear-gradient(90deg, #ea580c, #f59e0b); color: #fff; border: none;
    padding: 15px 38px; font-size: 17px; font-weight: bold; border-radius: 8px;
    cursor: pointer; box-shadow: 0 4px 22px rgba(234, 88, 12, 0.55); transition: 0.2s;
  }
  button.play-btn:hover { transform: scale(1.04); filter: brightness(1.1); }
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="hud">
  <div class="panel bars">
    <div style="display:flex; justify-content:space-between; align-items:center;">
      <span style="font-weight:bold; color:#ff9933; font-size:14px;">УЗУМАКИ НАРУТО</span>
      <span id="kyuubi-badge">КЬЮБИ РЕЖИМІ!</span>
    </div>
    <div class="bar-row"><span>HP</span><div class="bar-bg"><div id="hp-fill"></div></div></div>
    <div class="bar-row"><span>ЧАКРА</span><div class="bar-bg"><div id="chakra-fill"></div></div></div>
  </div>
  <div class="stats">
    <div class="panel stat-box"><small>ЖЕҢІЛГЕН ЖАУ</small><b id="kills">0</b></div>
    <div class="panel stat-box"><small>ҰПАЙ</small><b id="score">0</b></div>
  </div>
</div>

<div id="controls-hint">
  <b>A / D</b> — жүру · <b>Space / W</b> — қос секіріс · <b>Z / Тінтуір</b> — РАСЕНГАН · <b>X</b> — КУНАЙ · <b>C</b> — КЬЮБИ ЧАКРАСЫ
</div>

<div id="overlay">
  <div class="card">
    <h1 id="title">NARUTO: VALLEY OF THE END</h1>
    <p id="story">
      Аяқталу аңғарындағы шайқас! Артқы фонда Мадара мен Хаширама тауы.<br><br>
      <b>A / D</b> — жүру · <b>Space</b> — секіру (2 рет) · <b>Z / Тінтуір</b> — Расенган<br>
      <b>X</b> — Кунай · <b>C</b> — Тоғыз құйрықты түлкі чакрасын қосу
    </p>

    <div class="upload-box">
      <label class="upload-label" for="bgUpload">Артқы фон фотосын таңдау (Мадара мен Хаширама)</label>
      <input type="file" id="bgUpload" accept="image/*" style="display:none;">
      <span id="bg-status">Әдепкі көрініс: Аяқталу аңғары мүсіндері</span>
    </div>

    <button class="play-btn" id="startBtn">ШАЙҚАСТЫ БАСТАУ</button>
  </div>
</div>

<script>
// Барлық браузерлер үшін roundRect полифилі
if (!CanvasRenderingContext2D.prototype.roundRect) {
  CanvasRenderingContext2D.prototype.roundRect = function (x, y, w, h, r) {
    if (w < 2 * r) r = w / 2;
    if (h < 2 * r) r = h / 2;
    this.beginPath();
    this.moveTo(x + r, y);
    this.arcTo(x + w, y, x + w, y + h, r);
    this.arcTo(x + w, y + h, x, y + h, r);
    this.arcTo(x, y + h, x, y, r);
    this.arcTo(x, y, x + w, y, r);
    this.closePath();
    return this;
  };
}

const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
let W = canvas.width = window.innerWidth;
let H = canvas.height = window.innerHeight;

window.addEventListener('resize', () => {
  W = canvas.width = window.innerWidth;
  H = canvas.height = window.innerHeight;
});

// Артқы фон суретін жүктеу
let customBgImage = null;
document.getElementById('bgUpload').addEventListener('change', function(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(event) {
    const img = new Image();
    img.onload = function() {
      customBgImage = img;
      document.getElementById('bg-status').textContent = 'Жүктелді: ' + file.name;
      document.getElementById('bg-status').style.color = '#4ade80';
    };
    img.src = event.target.result;
  };
  reader.readAsDataURL(file);
});

const GRAVITY = 0.68;
let playing = false;
let camX = 0, score = 0, kills = 0, shake = 0, waterfallOffset = 0, globalTime = 0;

const naruto = {
  x: 150, y: 200, w: 42, h: 74,
  vx: 0, vy: 0, baseSpeed: 5.8, jumpForce: -15,
  jumpsLeft: 2, facing: 1,
  hp: 100, maxHp: 100, chakra: 100, maxChakra: 100,
  invuln: 0, walkAnim: 0, attackAnim: 0,
  kyuubiTimer: 0
};

let platforms = [], enemies = [], projectiles = [], items = [], particles = [], floatingTexts = [], crows = [];
let lastGeneratedX = 0;
const keys = new Set();

window.addEventListener('keydown', e => {
  keys.add(e.code);
  keys.add(e.key.toLowerCase());

  if (!playing && (e.code === 'Enter' || e.code === 'Space')) {
    startGame();
    return;
  }
  if (!playing) return;

  if (e.code === 'Space' || e.code === 'ArrowUp' || e.code === 'KeyW' || e.key.toLowerCase() === 'ц') jumpNaruto();
  if (e.code === 'KeyZ' || e.key.toLowerCase() === 'я') shootRasengan();
  if (e.code === 'KeyX' || e.key.toLowerCase() === 'ч') shootKunai();
  if (e.code === 'KeyC' || e.key.toLowerCase() === 'с') activateKyuubi();
});

window.addEventListener('keyup', e => {
  keys.delete(e.code);
  keys.delete(e.key.toLowerCase());
});

canvas.addEventListener('mousedown', e => {
  if (!playing) return;
  if (e.button === 0) shootRasengan();
  else shootKunai();
});

function jumpNaruto() {
  if (naruto.jumpsLeft > 0) {
    naruto.vy = naruto.jumpForce;
    naruto.jumpsLeft--;
    spawnParticles(naruto.x + naruto.w / 2, naruto.y + naruto.h, '#e0f2fe', 12);
  }
}

function activateKyuubi() {
  if (naruto.kyuubiTimer > 0) return;
  if (naruto.chakra < 50) {
    addFloatingText(naruto.x, naruto.y - 12, '50 Чакра керек!', '#fbbf24');
    return;
  }
  naruto.chakra -= 50;
  naruto.kyuubiTimer = 360; // 6 секунд
  shake = 12;
  spawnParticles(naruto.x + naruto.w / 2, naruto.y + naruto.h / 2, '#ff4500', 30);
  addFloatingText(naruto.x, naruto.y - 20, 'КЬЮБИ ЧАКРАСЫ!', '#ff6600');
}

function shootRasengan() {
  const cost = naruto.kyuubiTimer > 0 ? 12 : 20;
  if (naruto.chakra < cost) {
    addFloatingText(naruto.x, naruto.y - 10, 'Чакра жетпейді!', '#38bdf8');
    return;
  }
  naruto.chakra -= cost;
  naruto.attackAnim = 16;
  const isKyuubi = naruto.kyuubiTimer > 0;
  projectiles.push({
    type: isKyuubi ? 'odamaRasengan' : 'rasengan',
    owner: 'player',
    x: naruto.facing === 1 ? naruto.x + naruto.w + 18 : naruto.x - 18,
    y: naruto.y + 34,
    vx: naruto.facing * (isKyuubi ? 15 : 13),
    vy: 0,
    r: isKyuubi ? 28 : 20,
    damage: isKyuubi ? 85 : 50,
    life: 75
  });
}

function shootKunai() {
  naruto.attackAnim = 10;
  projectiles.push({
    type: 'kunai',
    owner: 'player',
    dir: naruto.facing,
    x: naruto.facing === 1 ? naruto.x + naruto.w + 8 : naruto.x - 8,
    y: naruto.y + 32,
    vx: naruto.facing * 17,
    vy: 0,
    r: 8,
    damage: naruto.kyuubiTimer > 0 ? 35 : 22,
    life: 60
  });
}

function addFloatingText(x, y, text, color) {
  floatingTexts.push({ x, y, text, color, life: 45 });
}

function spawnParticles(x, y, color, count) {
  for (let i = 0; i < count; i++) {
    particles.push({
      x, y,
      vx: (Math.random() - 0.5) * 9,
      vy: (Math.random() - 0.5) * 9 - 2,
      life: 25 + Math.random() * 15,
      color,
      size: 3 + Math.random() * 4
    });
  }
}

function spawnCrows(x, y, count = 14) {
  for (let i = 0; i < count; i++) {
    crows.push({
      x: x + (Math.random() - 0.5) * 24,
      y: y + (Math.random() - 0.5) * 35,
      vx: (Math.random() - 0.5) * 7.5,
      vy: -2.5 - Math.random() * 4,
      wing: Math.random() * Math.PI,
      life: 45 + Math.random() * 20
    });
  }
}

function generateWorld(upToX) {
  const groundY = H - 90;
  while (lastGeneratedX < upToX) {
    const segW = 360 + Math.random() * 200;
    const hasPit = lastGeneratedX > 650 && Math.random() < 0.22;

    if (!hasPit) {
      platforms.push({ x: lastGeneratedX, y: groundY, w: segW, h: 120, isGround: true });
    } else {
      platforms.push({ x: lastGeneratedX + 40, y: groundY - 40, w: segW - 80, h: 24, isGround: false });
    }

    if (Math.random() < 0.7) {
      const platY = groundY - (120 + Math.random() * 85);
      const platW = 145 + Math.random() * 100;
      const platX = lastGeneratedX + 30;
      platforms.push({ x: platX, y: platY, w: platW, h: 22, isGround: false });

      if (Math.random() < 0.55) {
        items.push({
          type: Math.random() < 0.45 ? 'ramen' : 'scroll',
          x: platX + platW / 2, y: platY - 22, collected: false
        });
      }
    }

    if (lastGeneratedX > 420 && !hasPit) {
      const rand = Math.random();
      let enemyType = rand > 0.66 ? 'sasuke' : (rand > 0.34 ? 'zabuza' : 'itachi');
      enemies.push({
        type: enemyType,
        x: lastGeneratedX + segW * 0.6, y: groundY - 74, w: 42, h: 74,
        vx: -2.0, vy: 0,
        facing: -1,
        hp: enemyType === 'sasuke' ? 95 : (enemyType === 'itachi' ? 70 : 60),
        maxHp: enemyType === 'sasuke' ? 95 : (enemyType === 'itachi' ? 70 : 60),
        patrolStart: lastGeneratedX + 15, patrolEnd: lastGeneratedX + segW - 45,
        groundY: groundY - 74,
        state: 'patrol',
        stateTimer: 60 + Math.random() * 60,
        evadeCooldown: 0,
        walkAnim: 0
      });
    }
    lastGeneratedX += segW;
  }
}

function startGame() {
  playing = true;
  camX = 0; score = 0; kills = 0; shake = 0;
  naruto.x = 150; naruto.y = H - 220; naruto.vx = 0; naruto.vy = 0;
  naruto.hp = 100; naruto.chakra = 100; naruto.jumpsLeft = 2;
  naruto.invuln = 0; naruto.kyuubiTimer = 0;

  platforms = []; enemies = []; projectiles = []; items = []; particles = []; floatingTexts = []; crows = [];
  lastGeneratedX = 0;
  generateWorld(W * 2.5);
  document.getElementById('overlay').style.display = 'none';
  window.focus();
}

document.getElementById('startBtn').addEventListener('click', startGame);

function gameOver() {
  playing = false;
  document.getElementById('title').textContent = 'ШАЙҚАС АЯҚТАЛДЫ';
  document.getElementById('story').innerHTML = `Сен <b>${kills}</b> жауды жеңіп, <b>${Math.floor(score)}</b> ұпай жинадың!`;
  document.getElementById('startBtn').textContent = 'ҚАЙТА БАСТАУ';
  document.getElementById('overlay').style.display = 'flex';
}

// =========================================================================
// 1. АРТҚЫ ФОН: ЖҮКТЕЛГЕН СУРЕТ НЕМЕСЕ МАДАРА МЕН ХАШИРАМА МҮСІНДЕРІ
// =========================================================================
function drawValleyBackground() {
  if (customBgImage) {
    const imgRatio = customBgImage.width / customBgImage.height;
    const winRatio = W / H;
    let drawW, drawH, offsetX, offsetY;

    if (winRatio > imgRatio) {
      drawW = W;
      drawH = W / imgRatio;
      offsetX = 0;
      offsetY = (H - drawH) * 0.5;
    } else {
      drawH = H;
      drawW = H * imgRatio;
      offsetX = (W - drawW) * 0.5;
      offsetY = 0;
    }

    ctx.drawImage(customBgImage, offsetX, offsetY, drawW, drawH);
    ctx.fillStyle = 'rgba(8, 14, 24, 0.25)';
    ctx.fillRect(0, 0, W, H);
    return;
  }

  const skyGrad = ctx.createLinearGradient(0, 0, 0, H);
  skyGrad.addColorStop(0, '#0b1424');
  skyGrad.addColorStop(0.45, '#223c5e');
  skyGrad.addColorStop(1, '#101c2b');
  ctx.fillStyle = skyGrad;
  ctx.fillRect(0, 0, W, H);

  const sunGlow = ctx.createRadialGradient(W * 0.5, H * 0.22, 15, W * 0.5, H * 0.22, 360);
  sunGlow.addColorStop(0, 'rgba(255, 238, 195, 0.42)');
  sunGlow.addColorStop(1, 'rgba(255, 195, 130, 0)');
  ctx.fillStyle = sunGlow;
  ctx.fillRect(0, 0, W, H);

  const wfX = W * 0.5 - 140, wfW = 280;
  const wfGrad = ctx.createLinearGradient(wfX, H * 0.24, wfX + wfW, H * 0.24);
  wfGrad.addColorStop(0, '#0f233b');
  wfGrad.addColorStop(0.5, '#3b7ab5');
  wfGrad.addColorStop(1, '#0f233b');
  ctx.fillStyle = wfGrad;
  ctx.fillRect(wfX, H * 0.25, wfW, H * 0.75);

  waterfallOffset = (waterfallOffset + 5) % 50;
  ctx.fillStyle = 'rgba(220, 245, 255, 0.28)';
  for (let x = wfX + 12; x < wfX + wfW - 12; x += 18) {
    for (let y = H * 0.25 + waterfallOffset; y < H; y += 50) {
      ctx.fillRect(x, y, 4, 30);
    }
  }

  drawDetailedStatue(W * 0.5 - 275, H * 0.16, 1, 'hashirama');
  drawDetailedStatue(W * 0.5 + 275, H * 0.16, -1, 'madara');
}

function drawDetailedStatue(cx, topY, dir, who) {
  ctx.save();
  ctx.translate(cx, topY);

  const baseGrad = ctx.createLinearGradient(-130, 180, 130, 180);
  baseGrad.addColorStop(0, '#161e2b');
  baseGrad.addColorStop(0.5, '#2b394d');
  baseGrad.addColorStop(1, '#121924');
  ctx.fillStyle = baseGrad;
  ctx.beginPath();
  ctx.moveTo(-130, 480); ctx.lineTo(-100, 175); ctx.lineTo(100, 175); ctx.lineTo(130, 480);
  ctx.closePath(); ctx.fill();

  ctx.fillStyle = '#2d3b4e';
  ctx.beginPath();
  ctx.moveTo(-85, 320); ctx.lineTo(-72, 125); ctx.lineTo(72, 125); ctx.lineTo(85, 320);
  ctx.closePath(); ctx.fill();

  ctx.strokeStyle = '#151d28';
  ctx.lineWidth = 3;
  for (let y = 160; y < 305; y += 26) {
    ctx.beginPath(); ctx.moveTo(-76, y); ctx.lineTo(76, y); ctx.stroke();
  }

  ctx.fillStyle = '#36475e';
  ctx.beginPath(); ctx.roundRect(dir === 1 ? 42 : -112, 152, 70, 28, 6); ctx.fill();
  ctx.beginPath(); ctx.roundRect(dir === 1 ? 92 : -116, 108, 24, 52, 5); ctx.fill();
  ctx.beginPath();
  ctx.roundRect(dir === 1 ? 95 : -113, 84, 7, 26, 3);
  ctx.roundRect(dir === 1 ? 105 : -103, 84, 7, 26, 3);
  ctx.fill();

  ctx.fillStyle = '#3f526b';
  ctx.beginPath(); ctx.arc(0, 82, 36, 0, Math.PI * 2); ctx.fill();

  ctx.fillStyle = '#19222e';
  ctx.beginPath();
  if (who === 'madara') {
    ctx.moveTo(-42, 115); ctx.lineTo(-76, 85); ctx.lineTo(-50, 70); ctx.lineTo(-82, 48);
    ctx.lineTo(-46, 40); ctx.lineTo(-62, 15); ctx.lineTo(-24, 28); ctx.lineTo(-8, 4);
    ctx.lineTo(12, 26); ctx.lineTo(48, 12); ctx.lineTo(36, 42); ctx.lineTo(74, 48);
    ctx.lineTo(46, 72); ctx.lineTo(68, 95); ctx.lineTo(38, 118);
  } else {
    ctx.moveTo(-46, 132); ctx.lineTo(-54, 75); ctx.lineTo(-44, 42); ctx.lineTo(-22, 24);
    ctx.lineTo(0, 20); ctx.lineTo(24, 24); ctx.lineTo(46, 42); ctx.lineTo(54, 75); ctx.lineTo(46, 132);
  }
  ctx.closePath(); ctx.fill();
  ctx.strokeStyle = 'rgba(180, 215, 255, 0.25)';
  ctx.lineWidth = 2;
  ctx.stroke();

  ctx.restore();
}

// =========================================================================
// 2. ЖОҒАРЫ САПАЛЫ КЕЙІПКЕРЛЕР (НАРУТО + КЬЮБИ РЕЖИМІ, САСКЕ, ИТАЧИ, ЗАБУЗА)
// =========================================================================
function drawNaruto(p) {
  if (p.invuln > 0 && Math.floor(p.invuln / 3) % 2 === 0) return;

  const isKyuubi = p.kyuubiTimer > 0;

  ctx.save();
  ctx.translate(p.x + p.w / 2, p.y + p.h / 2);

  // Аяқ астындағы көлеңке
  ctx.fillStyle = 'rgba(0,0,0,0.45)';
  ctx.beginPath(); ctx.ellipse(0, 36, 18, 5, 0, 0, Math.PI * 2); ctx.fill();

  // Кьюби чакра аурасы
  if (isKyuubi) {
    const aura = ctx.createRadialGradient(0, 0, 8, 0, 0, 48 + Math.sin(globalTime * 0.4) * 5);
    aura.addColorStop(0, 'rgba(255, 230, 0, 0.45)');
    aura.addColorStop(0.6, 'rgba(255, 85, 0, 0.35)');
    aura.addColorStop(1, 'rgba(220, 38, 38, 0)');
    ctx.fillStyle = aura;
    ctx.beginPath(); ctx.arc(0, 0, 52, 0, Math.PI * 2); ctx.fill();
  }

  ctx.scale(p.facing, 1);

  const legSwing = Math.sin(p.walkAnim) * 8;
  const bodyBob = Math.abs(Math.sin(p.walkAnim)) * 2.5;

  // Артқы қол
  ctx.fillStyle = isKyuubi ? '#ea580c' : '#c2410c';
  ctx.beginPath(); ctx.roundRect(-13 - legSwing * 0.5, -10 - bodyBob, 8, 20, 4); ctx.fill();

  // Сол аяқ
  ctx.fillStyle = '#ea580c';
  ctx.beginPath(); ctx.roundRect(-11 + legSwing, 8, 10, 23, 4); ctx.fill();
  ctx.fillStyle = '#1e3a8a';
  ctx.beginPath(); ctx.roundRect(-12 + legSwing, 29, 13, 6, 2); ctx.fill();

  // Оң аяқ (бинт + сандал)
  ctx.fillStyle = '#f97316';
  ctx.beginPath(); ctx.roundRect(1 - legSwing, 8, 10, 23, 4); ctx.fill();
  ctx.fillStyle = '#f8fafc';
  ctx.fillRect(1 - legSwing, 15, 10, 6);
  ctx.fillStyle = '#1e293b';
  ctx.beginPath(); ctx.roundRect(0 - legSwing, 29, 13, 6, 2); ctx.fill();

  // Денесі (Күртеше)
  ctx.fillStyle = isKyuubi ? '#fb923c' : '#f97316';
  ctx.beginPath(); ctx.roundRect(-14, -14 - bodyBob, 28, 25, 5); ctx.fill();
  ctx.fillStyle = '#18181b';
  ctx.fillRect(-14, 7 - bodyBob, 28, 4);
  ctx.fillStyle = '#3f3f46';
  ctx.beginPath(); ctx.roundRect(-17, 4 - bodyBob, 7, 9, 2); ctx.fill();

  // Иық пен биік ақ жаға
  ctx.fillStyle = '#18181b';
  ctx.beginPath(); ctx.roundRect(-14, -14 - bodyBob, 28, 10, 4); ctx.fill();
  ctx.fillStyle = '#f8fafc';
  ctx.beginPath(); ctx.roundRect(-11, -17 - bodyBob, 22, 5, 2); ctx.fill();

  // Сыдырма
  ctx.strokeStyle = '#e2e8f0';
  ctx.lineWidth = 1.8;
  ctx.beginPath(); ctx.moveTo(5, -13 - bodyBob); ctx.lineTo(5, 10 - bodyBob); ctx.stroke();

  // Узумаки спиралі
  ctx.strokeStyle = '#dc2626';
  ctx.lineWidth = 2;
  ctx.beginPath(); ctx.arc(-9, -2 - bodyBob, 4.5, 0, Math.PI * 1.6); ctx.stroke();

  // Алдыңғы қол
  ctx.fillStyle = '#fb923c';
  ctx.beginPath();
  if (p.attackAnim > 0) ctx.roundRect(4, -8 - bodyBob, 20, 8, 4);
  else ctx.roundRect(-3 + legSwing * 0.5, -9 - bodyBob, 8, 20, 4);
  ctx.fill();

  ctx.fillStyle = '#18181b';
  if (p.attackAnim > 0) ctx.fillRect(19, -8 - bodyBob, 4, 8);
  else ctx.fillRect(-3 + legSwing * 0.5, 7 - bodyBob, 8, 4);

  if (p.attackAnim > 0) {
    const rGrad = ctx.createRadialGradient(28, -4 - bodyBob, 2, 28, -4 - bodyBob, 16);
    rGrad.addColorStop(0, '#ffffff');
    rGrad.addColorStop(0.5, isKyuubi ? '#f97316' : '#38bdf8');
    rGrad.addColorStop(1, 'rgba(56, 189, 248, 0)');
    ctx.fillStyle = rGrad;
    ctx.beginPath(); ctx.arc(28, -4 - bodyBob, 16, 0, Math.PI * 2); ctx.fill();
  }

  // Басы
  ctx.fillStyle = '#fed7aa';
  ctx.fillRect(-5, -19 - bodyBob, 10, 5);
  ctx.beginPath(); ctx.arc(0, -27 - bodyBob, 14, 0, Math.PI * 2); ctx.fill();

  // Көзі (Кьюби режимінде қызыл!)
  ctx.fillStyle = '#ffffff';
  ctx.fillRect(3, -28 - bodyBob, 7, 4.5);
  ctx.fillStyle = isKyuubi ? '#dc2626' : '#0284c7';
  ctx.fillRect(6.5, -28 - bodyBob, 3.5, 4.5);
  ctx.strokeStyle = '#92400e';
  ctx.lineWidth = 1.6;
  ctx.beginPath(); ctx.moveTo(2, -30 - bodyBob); ctx.lineTo(11, -29 - bodyBob); ctx.stroke();

  // Мұрт сызықтары
  ctx.strokeStyle = '#9a3412';
  ctx.lineWidth = isKyuubi ? 1.8 : 1.1;
  ctx.beginPath();
  ctx.moveTo(1, -24 - bodyBob); ctx.lineTo(7, -24 - bodyBob);
  ctx.moveTo(1, -21.5 - bodyBob); ctx.lineTo(7, -21.5 - bodyBob);
  ctx.moveTo(2, -19 - bodyBob); ctx.lineTo(7, -19 - bodyBob);
  ctx.stroke();

  // Коноха таңбасы
  const wave = Math.sin(globalTime * 0.22) * 3.5;
  ctx.strokeStyle = '#1d4ed8';
  ctx.lineWidth = 3.5;
  ctx.beginPath();
  ctx.moveTo(-13, -33 - bodyBob);
  ctx.quadraticCurveTo(-22, -31 - bodyBob + wave, -28, -25 - bodyBob - wave);
  ctx.stroke();

  ctx.fillStyle = '#1e3a8a';
  ctx.fillRect(-14, -35 - bodyBob, 28, 6.5);
  ctx.fillStyle = '#e2e8f0';
  ctx.beginPath(); ctx.roundRect(-2, -35 - bodyBob, 14, 6.5, 1.5); ctx.fill();

  // Сары шаш
  ctx.fillStyle = '#ca8a04';
  ctx.beginPath();
  ctx.moveTo(-16, -33 - bodyBob); ctx.lineTo(-23, -46 - bodyBob); ctx.lineTo(-10, -40 - bodyBob);
  ctx.lineTo(-4, -52 - bodyBob); ctx.lineTo(5, -41 - bodyBob); ctx.lineTo(15, -48 - bodyBob);
  ctx.lineTo(19, -36 - bodyBob); ctx.lineTo(13, -31 - bodyBob);
  ctx.closePath(); ctx.fill();

  ctx.fillStyle = isKyuubi ? '#fef08a' : '#facc15';
  ctx.beginPath();
  ctx.moveTo(-13, -34 - bodyBob); ctx.lineTo(-18, -43 - bodyBob); ctx.lineTo(-7, -38 - bodyBob);
  ctx.lineTo(-1, -48 - bodyBob); ctx.lineTo(6, -39 - bodyBob); ctx.lineTo(13, -43 - bodyBob);
  ctx.lineTo(12, -34 - bodyBob);
  ctx.closePath(); ctx.fill();

  ctx.restore();
}

function drawEnemy(e) {
  e.walkAnim += 0.18;
  const legSwing = Math.sin(e.walkAnim) * 6;
  const bodyBob = Math.abs(Math.sin(e.walkAnim)) * 2;

  ctx.save();
  ctx.translate(e.x + e.w / 2, e.y + e.h / 2);

  ctx.fillStyle = 'rgba(0,0,0,0.45)';
  ctx.beginPath(); ctx.ellipse(0, 36, 18, 5, 0, 0, Math.PI * 2); ctx.fill();

  ctx.scale(e.facing, 1);

  if (e.type === 'itachi') {
    const capeWave = Math.sin(globalTime * 0.15) * 3;
    ctx.fillStyle = '#090a0d';
    ctx.beginPath();
    ctx.moveTo(-16, -16 - bodyBob); ctx.lineTo(-21 - capeWave, 34);
    ctx.lineTo(19 + capeWave, 34); ctx.lineTo(16, -16 - bodyBob);
    ctx.closePath(); ctx.fill();
    ctx.strokeStyle = '#27272a'; ctx.lineWidth = 1.5; ctx.stroke();

    ctx.strokeStyle = '#dc2626'; ctx.lineWidth = 1.5;
    ctx.beginPath(); ctx.moveTo(4, -14 - bodyBob); ctx.lineTo(4, 34); ctx.stroke();

    ctx.fillStyle = '#b91c1c';
    ctx.beginPath();
    ctx.moveTo(-15, -22 - bodyBob); ctx.lineTo(15, -22 - bodyBob);
    ctx.lineTo(17, -11 - bodyBob); ctx.lineTo(-17, -11 - bodyBob);
    ctx.closePath(); ctx.fill();

    for (const [cx, cy] of [[-7, 2], [7, 18], [-6, 23]]) {
      ctx.fillStyle = '#ef4444'; ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 1;
      ctx.beginPath(); ctx.arc(cx, cy, 4.5, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
    }

    if (e.state === 'cast') {
      ctx.fillStyle = 'rgba(249, 115, 22, 0.55)';
      ctx.beginPath(); ctx.arc(18, -16, 18 + Math.sin(globalTime * 0.5) * 4, 0, Math.PI * 2); ctx.fill();
    }

    ctx.fillStyle = '#fed7aa';
    ctx.beginPath(); ctx.arc(0, -27 - bodyBob, 13, 0, Math.PI * 2); ctx.fill();

    ctx.fillStyle = '#ff0000';
    ctx.fillRect(4, -28 - bodyBob, 5, 3.5);

    ctx.fillStyle = '#1e293b'; ctx.fillRect(-13, -35 - bodyBob, 26, 6);
    ctx.fillStyle = '#cbd5e1'; ctx.fillRect(-1, -35 - bodyBob, 12, 6);
    ctx.strokeStyle = '#0f172a'; ctx.lineWidth = 1.5;
    ctx.beginPath(); ctx.moveTo(0, -32 - bodyBob); ctx.lineTo(10, -32 - bodyBob); ctx.stroke();

    ctx.fillStyle = '#090a0d';
    ctx.beginPath();
    ctx.arc(0, -30 - bodyBob, 14, Math.PI, 0);
    ctx.fillRect(-14, -30 - bodyBob, 5, 22);
    ctx.fillRect(8, -29 - bodyBob, 3.5, 16);
    ctx.fill();

  } else if (e.type === 'sasuke') {
    ctx.save();
    ctx.rotate(-0.45);
    ctx.fillStyle = '#1e1b4b'; ctx.fillRect(-26, -3, 46, 5.5);
    ctx.fillStyle = '#94a3b8'; ctx.fillRect(-26, -3, 4, 5.5);
    ctx.restore();

    ctx.fillStyle = '#1e293b';
    ctx.fillRect(-11 + legSwing, 10, 9, 23);
    ctx.fillRect(2 - legSwing, 10, 9, 23);
    ctx.fillStyle = '#1e3a8a';
    ctx.fillRect(-13, 8, 26, 11);

    ctx.fillStyle = '#f8fafc';
    ctx.beginPath(); ctx.roundRect(-14, -14 - bodyBob, 28, 23, 4); ctx.fill();
    ctx.fillStyle = '#fed7aa';
    ctx.beginPath(); ctx.moveTo(1, -14 - bodyBob); ctx.lineTo(7, -4 - bodyBob); ctx.lineTo(11, -14 - bodyBob); ctx.closePath(); ctx.fill();

    ctx.fillStyle = '#7e22ce';
    ctx.beginPath(); ctx.roundRect(-15, 5 - bodyBob, 30, 7, 3); ctx.fill();
    ctx.beginPath(); ctx.arc(-16, 8 - bodyBob, 6, 0, Math.PI * 2); ctx.fill();

    ctx.fillStyle = '#18181b';
    ctx.fillRect(-2 + legSwing * 0.4, -4 - bodyBob, 8, 14);

    if (e.state === 'charge' || e.state === 'dash') {
      const cGrad = ctx.createRadialGradient(20, 2, 2, 20, 2, 24);
      cGrad.addColorStop(0, '#ffffff');
      cGrad.addColorStop(0.5, '#38bdf8');
      cGrad.addColorStop(1, 'rgba(168, 85, 247, 0)');
      ctx.fillStyle = cGrad;
      ctx.beginPath(); ctx.arc(20, 2, 24, 0, Math.PI * 2); ctx.fill();

      ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(10, -12); ctx.lineTo(28, 14);
      ctx.moveTo(30, -10); ctx.lineTo(8, 12);
      ctx.stroke();
    }

    ctx.fillStyle = '#fed7aa';
    ctx.beginPath(); ctx.arc(0, -26 - bodyBob, 13, 0, Math.PI * 2); ctx.fill();

    ctx.fillStyle = '#ff1a1a';
    ctx.fillRect(4, -27 - bodyBob, 5, 3.5);

    ctx.fillStyle = '#0f172a';
    ctx.beginPath();
    ctx.moveTo(-14, -27 - bodyBob); ctx.lineTo(-25, -38 - bodyBob); ctx.lineTo(-12, -43 - bodyBob);
    ctx.lineTo(2, -42 - bodyBob); ctx.lineTo(14, -35 - bodyBob); ctx.lineTo(16, -24 - bodyBob);
    ctx.lineTo(8, -30 - bodyBob); ctx.lineTo(-4, -29 - bodyBob);
    ctx.closePath(); ctx.fill();

  } else {
    ctx.save();
    if (e.state === 'jumpSlash') {
      ctx.rotate(0.85);
      ctx.fillStyle = '#cbd5e1';
      ctx.beginPath();
      ctx.moveTo(4, -7); ctx.lineTo(54, -16); ctx.lineTo(58, 5); ctx.lineTo(4, 7);
      ctx.closePath(); ctx.fill();
      ctx.fillStyle = '#1e293b';
      ctx.beginPath(); ctx.arc(42, -5, 4, 0, Math.PI * 2); ctx.fill();
    } else {
      ctx.fillStyle = '#94a3b8';
      ctx.beginPath();
      ctx.moveTo(-8, -12); ctx.lineTo(-32, -48); ctx.lineTo(-16, -54); ctx.lineTo(2, -14);
      ctx.closePath(); ctx.fill();
    }
    ctx.restore();

    ctx.fillStyle = '#1e293b';
    ctx.fillRect(-11 + legSwing, 8, 9, 24);
    ctx.fillRect(2 - legSwing, 8, 9, 24);
    ctx.fillStyle = '#334155';
    ctx.beginPath(); ctx.roundRect(-13, -14 - bodyBob, 26, 24, 4); ctx.fill();

    ctx.fillStyle = '#f1c29b';
    ctx.beginPath(); ctx.arc(0, -26 - bodyBob, 13, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#e2e8f0';
    ctx.fillRect(-12, -24 - bodyBob, 24, 10);

    ctx.fillStyle = '#1e293b';
    ctx.fillRect(-13, -34 - bodyBob, 26, 6);
    ctx.fillStyle = '#0f172a';
    ctx.beginPath();
    ctx.moveTo(-14, -34 - bodyBob); ctx.lineTo(-18, -45 - bodyBob); ctx.lineTo(-5, -40 - bodyBob);
    ctx.lineTo(3, -46 - bodyBob); ctx.lineTo(15, -39 - bodyBob); ctx.lineTo(13, -34 - bodyBob);
    ctx.closePath(); ctx.fill();
  }

  ctx.restore();

  ctx.fillStyle = 'rgba(0,0,0,0.65)';
  ctx.fillRect(e.x - 4, e.y - 18, e.w + 8, 6);
  ctx.fillStyle = e.type === 'sasuke' ? '#a855f7' : (e.type === 'itachi' ? '#ef4444' : '#38bdf8');
  ctx.fillRect(e.x - 3, e.y - 17, (e.w + 6) * (e.hp / e.maxHp), 4);
}

// =========================================================================
// 3. ОЙЫН ЛОГИКАСЫ
// =========================================================================
function update() {
  globalTime++;
  if (!playing) return;

  if (naruto.kyuubiTimer > 0) {
    naruto.kyuubiTimer--;
    document.getElementById('kyuubi-badge').style.display = 'inline';
  } else {
    document.getElementById('kyuubi-badge').style.display = 'none';
  }

  naruto.chakra = Math.min(naruto.maxChakra, naruto.chakra + 0.16);
  if (naruto.invuln > 0) naruto.invuln--;
  if (naruto.attackAnim > 0) naruto.attackAnim--;

  const currentSpeed = naruto.kyuubiTimer > 0 ? naruto.baseSpeed * 1.3 : naruto.baseSpeed;
  let moveDir = 0;
  if (keys.has('KeyA') || keys.has('ArrowLeft') || keys.has('a') || keys.has('ф')) moveDir -= 1;
  if (keys.has('KeyD') || keys.has('ArrowRight') || keys.has('d') || keys.has('в')) moveDir += 1;

  if (moveDir !== 0) {
    naruto.vx = moveDir * currentSpeed;
    naruto.facing = moveDir;
    naruto.walkAnim += 0.26;
  } else {
    naruto.vx *= 0.78;
    naruto.walkAnim = 0;
  }

  naruto.x += naruto.vx;
  if (naruto.x < camX) naruto.x = camX;
  naruto.vy += GRAVITY;
  naruto.y += naruto.vy;

  for (const p of platforms) {
    if (naruto.vy >= 0 && naruto.x + naruto.w > p.x && naruto.x < p.x + p.w &&
        naruto.y + naruto.h >= p.y && naruto.y + naruto.h - naruto.vy <= p.y + 18) {
      naruto.y = p.y - naruto.h;
      naruto.vy = 0;
      naruto.jumpsLeft = 2;
    }
  }

  if (naruto.y > H + 80) { naruto.hp = 0; gameOver(); return; }

  if (naruto.x - camX > W * 0.42) {
    const diff = (naruto.x - camX) - W * 0.42;
    camX += diff;
    score += diff * 0.05;
  }

  generateWorld(camX + W * 1.8);

  for (const it of items) {
    if (it.collected) continue;
    if (Math.hypot((naruto.x + naruto.w / 2) - it.x, (naruto.y + naruto.h / 2) - it.y) < 42) {
      it.collected = true;
      if (it.type === 'ramen') {
        naruto.hp = Math.min(naruto.maxHp, naruto.hp + 35);
        naruto.chakra = Math.min(naruto.maxChakra, naruto.chakra + 40);
        addFloatingText(it.x, it.y, '+35 HP РАМЕН!', '#ff9900');
      } else {
        score += 100;
        addFloatingText(it.x, it.y, '+100 ҰПАЙ', '#ffdd00');
      }
      spawnParticles(it.x, it.y, '#ffdd00', 14);
    }
  }

  for (let i = projectiles.length - 1; i >= 0; i--) {
    const pr = projectiles[i];
    pr.x += pr.vx;
    pr.y += pr.vy;
    pr.life--;

    if (pr.owner === 'player') {
      for (let j = enemies.length - 1; j >= 0; j--) {
        const en = enemies[j];
        if (pr.x + pr.r > en.x && pr.x - pr.r < en.x + en.w && pr.y + pr.r > en.y && pr.y - pr.r < en.y + en.h) {
          if (en.type === 'itachi' && en.evadeCooldown <= 0 && en.hp > pr.damage) {
            en.evadeCooldown = 180;
            spawnCrows(en.x + en.w / 2, en.y + en.h / 2, 16);
            addFloatingText(en.x, en.y - 20, 'ҚАРҒАЛАР ЕЛЕСІ!', '#ef4444');
            const shift = (en.x < naruto.x ? -115 : 115);
            en.x = Math.max(en.patrolStart, Math.min(en.patrolEnd, en.x + shift));
            pr.life = 0;
            break;
          }

          en.hp -= pr.damage;
          spawnParticles(pr.x, pr.y, pr.type.includes('Rasengan') || pr.type === 'rasengan' ? '#38bdf8' : '#fff', 16);
          addFloatingText(en.x, en.y - 15, `-${pr.damage}`, '#38bdf8');
          pr.life = 0;
          if (en.hp <= 0) {
            kills++; score += en.type === 'sasuke' ? 250 : 150; shake = 8;
            if (en.type === 'itachi') spawnCrows(en.x + en.w / 2, en.y + en.h / 2, 18);
            else spawnParticles(en.x + en.w / 2, en.y + en.h / 2, '#ff5500', 22);
            enemies.splice(j, 1);
          }
          break;
        }
      }
    } else if (naruto.invuln === 0 && pr.x + pr.r > naruto.x && pr.x - pr.r < naruto.x + naruto.w &&
               pr.y + pr.r > naruto.y && pr.y - pr.r < naruto.y + naruto.h) {
      naruto.hp -= pr.damage; naruto.invuln = 45; shake = 10; pr.life = 0;
      addFloatingText(naruto.x, naruto.y - 10, `-${pr.damage} HP`, '#ff3333');
      if (naruto.hp <= 0) { naruto.hp = 0; gameOver(); return; }
    }
    if (pr.life <= 0) projectiles.splice(i, 1);
  }

  for (let i = enemies.length - 1; i >= 0; i--) {
    const en = enemies[i];
    if (en.evadeCooldown > 0) en.evadeCooldown--;

    const distX = naruto.x - en.x;
    const absDist = Math.abs(distX);

    if (en.type === 'sasuke') {
      if (en.state === 'patrol') {
        en.x += en.vx;
        en.facing = en.vx >= 0 ? 1 : -1;
        if (en.x <= en.patrolStart || en.x + en.w >= en.patrolEnd) en.vx *= -1;

        if (absDist < 420) {
          en.stateTimer--;
          if (en.stateTimer <= 0) {
            en.facing = distX >= 0 ? 1 : -1;
            if (Math.random() < 0.55) {
              en.state = 'charge';
              en.stateTimer = 35;
              addFloatingText(en.x, en.y - 22, 'ЧИДОРИ!', '#38bdf8');
            } else {
              en.vy = -12;
              en.state = 'airFire';
              en.stateTimer = 25;
            }
          }
        }
      } else if (en.state === 'charge') {
        en.stateTimer--;
        spawnParticles(en.x + en.w / 2, en.y + 34, '#38bdf8', 1);
        if (en.stateTimer <= 0) {
          en.state = 'dash';
          en.stateTimer = 22;
        }
      } else if (en.state === 'dash') {
        en.x += en.facing * 10.5;
        en.x = Math.max(en.patrolStart, Math.min(en.patrolEnd, en.x));
        spawnParticles(en.x + en.w / 2, en.y + 34, '#a855f7', 2);
        en.stateTimer--;
        if (en.stateTimer <= 0) {
          en.state = 'patrol';
          en.stateTimer = 85;
        }
      } else if (en.state === 'airFire') {
        en.vy += GRAVITY;
        en.y += en.vy;
        en.stateTimer--;
        if (en.stateTimer === 10) {
          for (const vy of [-2.2, 0, 2.2]) {
            projectiles.push({
              type: 'fireball', owner: 'enemy',
              x: en.x + en.w / 2, y: en.y + 28,
              vx: en.facing * 7.5, vy: vy, r: 9, damage: 14, life: 75
            });
          }
        }
        if (en.y >= en.groundY) {
          en.y = en.groundY;
          en.vy = 0;
          en.state = 'patrol';
          en.stateTimer = 80;
        }
      }

    } else if (en.type === 'itachi') {
      if (en.state === 'patrol') {
        en.x += en.vx * 0.85;
        en.facing = absDist < 450 ? (distX >= 0 ? 1 : -1) : (en.vx >= 0 ? 1 : -1);
        if (en.x <= en.patrolStart || en.x + en.w >= en.patrolEnd) en.vx *= -1;

        if (absDist < 460) {
          en.stateTimer--;
          if (en.stateTimer <= 0) {
            en.state = 'cast';
            en.stateTimer = 30;
            en.facing = distX >= 0 ? 1 : -1;
            addFloatingText(en.x, en.y - 22, 'КАТОН: ОТ ШАР!', '#ff5500');
          }
        }
      } else if (en.state === 'cast') {
        en.stateTimer--;
        if (en.stateTimer <= 0) {
          projectiles.push({
            type: 'bigFireball', owner: 'enemy',
            x: en.x + en.w / 2 + en.facing * 15, y: en.y + 28,
            vx: en.facing * 6.8, vy: 0, r: 22, damage: 22, life: 95
          });
          en.state = 'patrol';
          en.stateTimer = 110;
        }
      }

    } else {
      if (en.state === 'patrol') {
        en.x += en.vx * 1.3;
        en.facing = en.vx >= 0 ? 1 : -1;
        if (en.x <= en.patrolStart || en.x + en.w >= en.patrolEnd) en.vx *= -1;

        if (absDist < 260) {
          en.facing = distX >= 0 ? 1 : -1;
          en.state = 'jumpSlash';
          en.vy = -11.5;
          addFloatingText(en.x, en.y - 20, 'ҚЫЛЫШ СОҚҚЫСЫ!', '#94a3b8');
        }
      } else if (en.state === 'jumpSlash') {
        en.x += en.facing * 5.2;
        en.x = Math.max(en.patrolStart, Math.min(en.patrolEnd, en.x));
        en.vy += GRAVITY;
        en.y += en.vy;
        if (en.y >= en.groundY) {
          en.y = en.groundY;
          en.vy = 0;
          en.state = 'patrol';
          spawnParticles(en.x + en.w / 2, en.y + en.h, '#cbd5e1', 12);
        }
      }
    }

    if (naruto.x + naruto.w > en.x && naruto.x < en.x + en.w && naruto.y + naruto.h > en.y && naruto.y < en.y + en.h) {
      if (naruto.vy > 0 && naruto.y + naruto.h - naruto.vy <= en.y + 26 && en.state !== 'dash') {
        naruto.vy = -12.5; naruto.jumpsLeft = 1; en.hp -= 50; shake = 7;
        spawnParticles(en.x + en.w / 2, en.y, '#ffaa00', 16);
        addFloatingText(en.x, en.y - 15, '-50', '#ffdd00');
        if (en.hp <= 0) { kills++; score += 140; enemies.splice(i, 1); }
      } else if (naruto.invuln === 0) {
        const dmg = en.state === 'dash' || en.state === 'jumpSlash' ? 28 : 18;
        naruto.hp -= dmg;
        naruto.invuln = 50;
        naruto.vx = (naruto.x < en.x ? -1 : 1) * 9;
        naruto.vy = -6;
        shake = 14;
        addFloatingText(naruto.x, naruto.y - 10, `-${dmg} HP`, '#ff3333');
        if (naruto.hp <= 0) { naruto.hp = 0; gameOver(); return; }
      }
    }
  }

  for (let i = crows.length - 1; i >= 0; i--) {
    const c = crows[i];
    c.x += c.vx; c.y += c.vy; c.wing += 0.4; c.life--;
    if (c.life <= 0) crows.splice(i, 1);
  }
  for (let i = particles.length - 1; i >= 0; i--) {
    const pt = particles[i]; pt.x += pt.vx; pt.y += pt.vy; pt.life--;
    if (pt.life <= 0) particles.splice(i, 1);
  }
  for (let i = floatingTexts.length - 1; i >= 0; i--) {
    floatingTexts[i].y -= 1; floatingTexts[i].life--;
    if (floatingTexts[i].life <= 0) floatingTexts.splice(i, 1);
  }

  document.getElementById('hp-fill').style.width = (naruto.hp / naruto.maxHp * 100) + '%';
  document.getElementById('chakra-fill').style.width = (naruto.chakra / naruto.maxChakra * 100) + '%';
  document.getElementById('kills').textContent = kills;
  document.getElementById('score').textContent = Math.floor(score);
}

// =========================================================================
// 4. БАРЛЫҚ ЭЛЕМЕНТТЕРДІ СЫЗУ
// =========================================================================
function draw() {
  requestAnimationFrame(draw);
  update();

  ctx.save();
  if (shake > 0) { ctx.translate((Math.random() - 0.5) * shake, (Math.random() - 0.5) * shake); shake *= 0.85; }
  drawValleyBackground();

  ctx.save();
  ctx.translate(-camX, 0);

  for (const p of platforms) {
    if (p.x + p.w < camX - 50 || p.x > camX + W + 50) continue;
    if (p.isGround) {
      const gGrad = ctx.createLinearGradient(0, p.y, 0, p.y + p.h);
      gGrad.addColorStop(0, 'rgba(30, 41, 59, 0.94)');
      gGrad.addColorStop(1, 'rgba(15, 23, 42, 0.98)');
      ctx.fillStyle = gGrad;
      ctx.fillRect(p.x, p.y, p.w, p.h);

      ctx.fillStyle = '#2f4f32';
      ctx.fillRect(p.x, p.y, p.w, 12);
      ctx.fillStyle = '#4ade80';
      ctx.fillRect(p.x, p.y, p.w, 3);
    } else {
      ctx.fillStyle = 'rgba(51, 65, 85, 0.92)';
      ctx.beginPath(); ctx.roundRect(p.x, p.y, p.w, p.h, 6); ctx.fill();
      ctx.strokeStyle = '#94a3b8'; ctx.lineWidth = 2; ctx.stroke();
    }
  }

  for (const it of items) {
    if (it.collected) continue;
    const bob = Math.sin(globalTime * 0.08 + it.x) * 4;
    if (it.type === 'ramen') {
      ctx.fillStyle = '#dc2626';
      ctx.beginPath(); ctx.arc(it.x, it.y + bob, 14, 0, Math.PI); ctx.fill();
      ctx.fillStyle = '#fef08a'; ctx.fillRect(it.x - 12, it.y + bob - 3, 24, 4);
      ctx.fillStyle = '#f472b6'; ctx.beginPath(); ctx.arc(it.x, it.y + bob - 4, 3.5, 0, Math.PI * 2); ctx.fill();
    } else {
      ctx.fillStyle = '#facc15';
      ctx.beginPath(); ctx.roundRect(it.x - 13, it.y + bob - 7, 26, 14, 3); ctx.fill();
      ctx.fillStyle = '#dc2626'; ctx.fillRect(it.x - 2, it.y + bob - 7, 4, 14);
    }
  }

  for (const en of enemies) {
    if (en.x + en.w < camX - 80 || en.x > camX + W + 80) continue;
    drawEnemy(en);
  }

  drawNaruto(naruto);

  for (const pr of projectiles) {
    if (pr.type === 'rasengan' || pr.type === 'odamaRasengan') {
      const isOdama = pr.type === 'odamaRasengan';
      const grad = ctx.createRadialGradient(pr.x, pr.y, 2, pr.x, pr.y, pr.r + 8);
      grad.addColorStop(0, '#ffffff');
      grad.addColorStop(0.5, isOdama ? '#f97316' : '#38bdf8');
      grad.addColorStop(1, 'rgba(2, 132, 199, 0)');
      ctx.fillStyle = grad;
      ctx.beginPath(); ctx.arc(pr.x, pr.y, pr.r + 8, 0, Math.PI * 2); ctx.fill();

      ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 2.2;
      ctx.beginPath();
      ctx.arc(pr.x, pr.y, pr.r * 0.65, globalTime * 0.45, globalTime * 0.45 + Math.PI * 1.4);
      ctx.stroke();
    } else if (pr.type === 'kunai') {
      ctx.save();
      ctx.translate(pr.x, pr.y);
      ctx.scale(pr.dir, 1);
      ctx.fillStyle = '#e2e8f0';
      ctx.beginPath(); ctx.moveTo(-8, -3); ctx.lineTo(13, 0); ctx.lineTo(-8, 3); ctx.closePath(); ctx.fill();
      ctx.strokeStyle = '#ef4444'; ctx.lineWidth = 2;
      ctx.beginPath(); ctx.arc(-11, 0, 3, 0, Math.PI * 2); ctx.stroke();
      ctx.restore();
    } else {
      const fGrad = ctx.createRadialGradient(pr.x, pr.y, 3, pr.x, pr.y, pr.r + 7);
      fGrad.addColorStop(0, '#fef08a');
      fGrad.addColorStop(0.5, '#f97316');
      fGrad.addColorStop(1, 'rgba(220, 38, 38, 0)');
      ctx.fillStyle = fGrad;
      ctx.beginPath(); ctx.arc(pr.x, pr.y, pr.r + 7, 0, Math.PI * 2); ctx.fill();
    }
  }

  ctx.strokeStyle = '#090a0d';
  ctx.lineWidth = 2.5;
  for (const c of crows) {
    const flap = Math.sin(c.wing) * 6;
    ctx.beginPath();
    ctx.moveTo(c.x - 8, c.y - flap);
    ctx.quadraticCurveTo(c.x - 3, c.y - 4, c.x, c.y);
    ctx.quadraticCurveTo(c.x + 3, c.y - 4, c.x + 8, c.y - flap);
    ctx.stroke();
  }

  for (const pt of particles) { ctx.fillStyle = pt.color; ctx.fillRect(pt.x, pt.y, pt.size, pt.size); }
  for (const ft of floatingTexts) {
    ctx.fillStyle = ft.color; ctx.font = 'bold 14px Arial'; ctx.textAlign = 'center';
    ctx.fillText(ft.text, ft.x, ft.y);
  }

  ctx.restore();
  ctx.restore();
}
draw();
</script>
</body>
</html>
