<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2027 Yılbaşı Geri Sayım</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: radial-gradient(circle at top, #1e293b 0%, #090d16 70%);
      color: #f8fafc;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow: hidden;
      position: relative;
    }

    #confetti-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 10;
    }

    .card {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 560px;
      background: rgba(15, 23, 42, 0.78);
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 24px;
      padding: 32px 24px;
      text-align: center;
      backdrop-filter: blur(12px);
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.14);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: #7dd3fc;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(1.6rem, 5vw, 2.3rem);
      font-weight: 800;
      margin-bottom: 8px;
      background: linear-gradient(90deg, #f8fafc, #7dd3fc, #facc15);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      color: #94a3b8;
      font-size: 0.95rem;
      margin-bottom: 28px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-bottom: 26px;
    }

    .box {
      background: rgba(30, 41, 59, 0.85);
      border: 1px solid rgba(148, 163, 184, 0.18);
      border-radius: 16px;
      padding: 16px 8px;
    }

    .num {
      font-size: clamp(1.6rem, 6vw, 2.4rem);
      font-weight: 800;
      font-variant-numeric: tabular-nums;
      color: #ffffff;
      line-height: 1.1;
    }

    .label {
      font-size: 0.78rem;
      color: #94a3b8;
      margin-top: 6px;
      text-transform: uppercase;
      letter-spacing: 0.05em;
    }

    .celebration-msg {
      display: none;
      font-size: 1.7rem;
      font-weight: 800;
      color: #facc15;
      margin-bottom: 22px;
      animation: pop 0.5s ease;
    }

    @keyframes pop {
      0% { transform: scale(0.7); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }

    .actions {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    button {
      border: none;
      border-radius: 12px;
      padding: 11px 18px;
      font-size: 0.92rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    button:active {
      transform: scale(0.96);
    }

    .btn-primary {
      background: linear-gradient(135deg, #0ea5e9, #6366f1);
      color: #ffffff;
    }

    .btn-secondary {
      background: rgba(148, 163, 184, 0.16);
      color: #e2e8f0;
      border: 1px solid rgba(148, 163, 184, 0.25);
    }

    @media (max-width: 440px) {
      .grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }
  </style>
</head>
<body>
  <canvas id="confetti-canvas"></canvas>

  <main class="card">
    <div class="badge">1 Ocak 2027 • 00:00 (TSİ)</div>
    <h1>2027 Yılbaşı Sayacı</h1>
    <p class="subtitle">Yeni yıla kalan süre saniye saniye azalıyor</p>

    <div class="grid" id="timer-grid">
      <div class="box">
        <div class="num" id="days">00</div>
        <div class="label">Gün</div>
      </div>
      <div class="box">
        <div class="num" id="hours">00</div>
        <div class="label">Saat</div>
      </div>
      <div class="box">
        <div class="num" id="minutes">00</div>
        <div class="label">Dakika</div>
      </div>
      <div class="box">
        <div class="num" id="seconds">00</div>
        <div class="label">Saniye</div>
      </div>
    </div>

    <div class="celebration-msg" id="celebration-msg">
      🎉 Mutlu Yıllar 2027! 🎆
    </div>

    <div class="actions">
      <button class="btn-primary" id="preview-btn">Kutlama Önizlemesi</button>
      <button class="btn-secondary" id="reset-btn" style="display: none;">Sayaca Dön</button>
    </div>
  </main>

  <script>
    const targetTime = new Date("2027-01-01T00:00:00+03:00").getTime();

    const daysEl = document.getElementById("days");
    const hoursEl = document.getElementById("hours");
    const minutesEl = document.getElementById("minutes");
    const secondsEl = document.getElementById("seconds");
    const timerGrid = document.getElementById("timer-grid");
    const celebrationMsg = document.getElementById("celebration-msg");
    const previewBtn = document.getElementById("preview-btn");
    const resetBtn = document.getElementById("reset-btn");

    let previewMode = false;
    let celebrationTriggered = false;

    function pad(value) {
      return String(value).padStart(2, "0");
    }

    function updateTimer() {
      if (previewMode) return;

      const now = Date.now();
      const diff = targetTime - now;

      if (diff <= 0) {
        timerGrid.style.display = "none";
        celebrationMsg.style.display = "block";
        if (!celebrationTriggered) {
          celebrationTriggered = true;
          launchConfetti();
        }
        return;
      }

      const days = Math.floor(diff / 86400000);
      const hours = Math.floor((diff % 86400000) / 3600000);
      const minutes = Math.floor((diff % 3600000) / 60000);
      const seconds = Math.floor((diff % 60000) / 1000);

      daysEl.textContent = pad(days);
      hoursEl.textContent = pad(hours);
      minutesEl.textContent = pad(minutes);
      secondsEl.textContent = pad(seconds);
    }

    // Konfeti animasyonu
    const canvas = document.getElementById("confetti-canvas");
    const ctx = canvas.getContext("2d");
    let particles = [];
    let animId = null;

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    }
    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    function launchConfetti() {
      const colors = ["#facc15", "#38bdf8", "#f43f5e", "#4ade80", "#a78bfa", "#fb923c"];
      for (let i = 0; i < 140; i++) {
        particles.push({
          x: Math.random() * canvas.width,
          y: -10 - Math.random() * canvas.height * 0.4,
          w: 6 + Math.random() * 6,
          h: 4 + Math.random() * 8,
          vx: (Math.random() - 0.5) * 4,
          vy: 2 + Math.random() * 4,
          rot: Math.random() * Math.PI * 2,
          vrot: (Math.random() - 0.5) * 0.2,
          color: colors[Math.floor(Math.random() * colors.length)]
        });
      }
      if (!animId) animateConfetti();
    }

    function animateConfetti() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      particles = particles.filter((p) => p.y < canvas.height + 20);

      for (const p of particles) {
        p.x += p.vx;
        p.y += p.vy;
        p.rot += p.vrot;

        ctx.save();
        ctx.translate(p.x, p.y);
        ctx.rotate(p.rot);
        ctx.fillStyle = p.color;
        ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
        ctx.restore();
      }

      if (particles.length > 0) {
        animId = requestAnimationFrame(animateConfetti);
      } else {
        animId = null;
      }
    }

    previewBtn.addEventListener("click", () => {
      previewMode = true;
      timerGrid.style.display = "none";
      celebrationMsg.style.display = "block";
      resetBtn.style.display = "inline-block";
      launchConfetti();
    });

    resetBtn.addEventListener("click", () => {
      previewMode = false;
      celebrationMsg.style.display = "none";
      timerGrid.style.display = "grid";
      resetBtn.style.display = "none";
      updateTimer();
    });

    updateTimer();
    setInterval(updateTimer, 1000);
  </script>
</body>
</html>
