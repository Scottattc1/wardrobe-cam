<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Wardrobe Cam — Auto-Capture & Export</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --green: #22c55e;
      --amber: #f59e0b;
      --red: #ef4444;
      --border: #334155;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 14px;
      background: var(--panel);
      border-bottom: 1px solid var(--border);
      gap: 8px;
      flex-wrap: wrap;
    }

    .brand {
      font-weight: 700;
      font-size: 1rem;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .status-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--red);
      display: inline-block;
    }
    .status-dot.active { background: var(--green); box-shadow: 0 0 8px var(--green); }

    .mode-switch {
      display: flex;
      background: var(--bg);
      border-radius: 8px;
      padding: 3px;
      border: 1px solid var(--border);
    }

    .mode-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      padding: 7px 14px;
      border-radius: 6px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
    }
    .mode-btn.active {
      background: var(--accent);
      color: #0f172a;
    }

    .header-actions { display: flex; gap: 6px; flex-wrap: wrap; }

    button.ctrl-btn {
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 11px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }
    button.ctrl-btn.primary { background: var(--green); color: #052e16; border-color: var(--green); }
    button.ctrl-btn.accent { background: var(--accent); color: #0f172a; border-color: var(--accent); }
    button.ctrl-btn.danger { background: var(--red); color: #fff; border-color: var(--red); }

    .main-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
      padding: 12px;
      flex: 1;
    }

    @media (min-width: 860px) {
      .main-grid { grid-template-columns: 1.15fr 0.85fr; }
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      min-height: 0;
    }

    .viewport-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background: #000;
      overflow: hidden;
    }

    video, #overlayCanvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    #overlayCanvas { pointer-events: none; }

    .flash {
      position: absolute;
      inset: 0;
      background: rgba(34, 197, 94, 0.45);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s ease;
    }
    .flash.on { opacity: 1; }

    .hud {
      position: absolute;
      left: 10px;
      right: 10px;
      bottom: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      pointer-events: none;
      gap: 6px;
    }

    .badge {
      background: rgba(15, 23, 42, 0.84);
      border: 1px solid rgba(255, 255, 255, 0.16);
      padding: 5px 10px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 600;
      backdrop-filter: blur(4px);
    }
    .badge.warn { border-color: var(--amber); color: #fde68a; }

    .controls-bar {
      padding: 12px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(145px, 1fr));
      gap: 10px;
      border-top: 1px solid var(--border);
    }

    .slider-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.78rem;
      color: var(--muted);
    }
    .slider-group label {
      display: flex;
      justify-content: space-between;
      color: var(--text);
      font-weight: 500;
    }
    input[type="range"] { width: 100%; accent-color: var(--accent); }

    .manual-row {
      padding: 10px 12px;
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      border-top: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.4);
    }

    .export-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      gap: 8px;
      flex-wrap: wrap;
      background: rgba(15, 23, 42, 0.45);
    }

    .export-info { font-size: 0.85rem; font-weight: 600; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(135px, 1fr));
      grid-auto-rows: max-content;
      align-content: start;
      gap: 10px;
      padding: 12px;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      max-height: 65vh;
      min-height: 0;
    }

    .item {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: auto;
    }

    .item img {
      width: 100%;
      aspect-ratio: 4 / 3;
      object-fit: cover;
      display: block;
      background: #020617;
      cursor: zoom-in;
    }

    .item-body {
      padding: 7px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.72rem;
    }

    .item-title {
      font-weight: 600;
      color: var(--text);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .item-meta { color: var(--muted); }

    .item-actions {
      display: flex;
      gap: 4px;
      margin-top: 3px;
    }
    .item-actions button {
      flex: 1;
      padding: 5px 4px;
      font-size: 0.7rem;
      font-weight: 600;
      border-radius: 5px;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--text);
      cursor: pointer;
    }
    .item-actions button.dl-btn { background: #0369a1; border-color: #0284c7; }
    .item-actions button.del-btn { flex: 0 0 28px; color: var(--red); }

    .empty {
      grid-column: 1 / -1;
      text-align: center;
      padding: 36px 12px;
      color: var(--muted);
      font-size: 0.88rem;
      line-height: 1.5;
    }

    /* Fullscreen Image Lightbox */
    #lightbox {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.96);
      display: none;
      flex-direction: column;
      z-index: 1000;
      padding: 12px;
      gap: 10px;
    }
    #lightbox.open { display: flex; }

    .lightbox-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: var(--text);
      font-size: 0.9rem;
      font-weight: 600;
      gap: 8px;
    }

    .lightbox-stage {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: auto;
      -webkit-overflow-scrolling: touch;
      border-radius: 10px;
      background: #000;
    }

    #lightboxImg {
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
      transition: transform 0.2s ease;
      cursor: zoom-in;
      transform-origin: center center;
    }

    #lightboxImg.zoomed {
      transform: scale(2.2);
      cursor: zoom-out;
    }

    .lightbox-meta {
      text-align: center;
      color: var(--muted);
      font-size: 0.82rem;
    }

    /* Dimmer overlay for 24/7 hallway mode */
    #dimOverlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.92);
      color: #475569;
      display: none;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 10px;
      z-index: 999;
      font-size: 0.95rem;
    }
    #dimOverlay.on { display: flex; }

    canvas.hidden { display: none; }
  </style>
</head>
<body>

  <header>
    <div class="brand">
      <span id="statusDot" class="status-dot"></span>
      Wardrobe Cam
    </div>

    <div class="mode-switch">
      <button id="btnLaundry" class="mode-btn active">Laundry Mode</button>
      <button id="btnHallway" class="mode-btn">Hallway Mode</button>
    </div>

    <div class="header-actions">
      <button id="btnStart" class="ctrl-btn primary">Start Camera</button>
      <button id="btnFlip" class="ctrl-btn">Flip Cam</button>
      <button id="btnDim" class="ctrl-btn">Dim</button>
    </div>
  </header>

  <main class="main-grid">
    <!-- Camera Panel -->
    <section class="card">
      <div class="viewport-wrap">
        <video id="video" playsinline muted autoplay></video>
        <canvas id="overlayCanvas"></canvas>
        <div id="flash" class="flash"></div>
        <div class="hud">
          <span id="stateBadge" class="badge">Camera stopped</span>
          <span id="lightBadge" class="badge">Light: --</span>
          <span id="motionBadge" class="badge">Motion: 0%</span>
        </div>
      </div>

      <div class="controls-bar">
        <div class="slider-group">
          <label><span>Sensitivity</span><span id="lblSens">18</span></label>
          <input id="rngSens" type="range" min="5" max="60" value="18" />
        </div>
        <div class="slider-group" id="settleWrap">
          <label><span>Hold-Still (sec)</span><span id="lblSettle">0.7s</span></label>
          <input id="rngSettle" type="range" min="0.2" max="2.5" step="0.1" value="0.7" />
        </div>
        <div class="slider-group" id="tripWrap" style="display:none;">
          <label><span>Tripwire X (%)</span><span id="lblTrip">50%</span></label>
          <input id="rngTrip" type="range" min="15" max="85" value="50" />
        </div>
        <div class="slider-group">
          <label><span>Cooldown (sec)</span><span id="lblCool">2.5s</span></label>
          <input id="rngCool" type="range" min="1" max="20" step="0.5" value="2.5" />
        </div>
      </div>

      <div class="manual-row">
        <button id="btnSnap" class="ctrl-btn">Manual Snap</button>
        <button id="btnAutoSave" class="ctrl-btn">Auto-Save to Device: OFF</button>
        <button id="btnSound" class="ctrl-btn">Beep: ON</button>
        <button id="btnWake" class="ctrl-btn">Wake Lock: OFF</button>
      </div>
    </section>

    <!-- Export Queue Panel -->
    <section class="card">
      <div class="export-toolbar">
        <span class="export-info">Export Queue (<span id="cntTotal">0</span>)</span>
        <div style="display:flex; gap:6px; flex-wrap:wrap;">
          <button id="btnExportAll" class="ctrl-btn accent">Export All JPEGs</button>
          <button id="btnClearAll" class="ctrl-btn danger">Clear All</button>
        </div>
      </div>

      <div id="grid" class="grid">
        <div class="empty">
          No photos yet.<br/>
          Start the camera in <b>Laundry Mode</b> to auto-capture flat garments, or <b>Hallway Mode</b> to snap outfits as you walk by.<br/><br/>
          Tip: Turn on <b>Auto-Save to Device</b> so Google Photos backs them up automatically.
        </div>
      </div>
    </section>
  </main>

  <div id="dimOverlay">
    <div id="dimStatus">Hallway Monitoring Active</div>
    <small>Tap anywhere to wake screen</small>
  </div>

  <!-- Fullscreen Lightbox -->
  <div id="lightbox">
    <div class="lightbox-top">
      <span id="lightboxTitle">Photo</span>
      <div style="display:flex; gap:8px;">
        <button id="btnLightboxDownload" class="ctrl-btn accent">Download</button>
        <button id="btnZoomToggle" class="ctrl-btn">Zoom 2x</button>
        <button id="btnCloseLightbox" class="ctrl-btn danger">Close</button>
      </div>
    </div>
    <div class="lightbox-stage">
      <img id="lightboxImg" src="" alt="Full view" />
    </div>
    <div id="lightboxMeta" class="lightbox-meta">Tap image to toggle zoom</div>
  </div>

  <!-- Offscreen canvases -->
  <canvas id="workCanvas" class="hidden" width="160" height="120"></canvas>
  <canvas id="snapCanvas" class="hidden"></canvas>

  <script>
    // ---------- State ----------
    const DB_NAME = 'WardrobeCamExportDB';
    const STORE_NAME = 'photos';
    let db = null;
    let stream = null;
    let facingMode = 'environment';
    let mode = 'laundry'; // 'laundry' | 'hallway'
    let running = false;
    let soundOn = true;
    let autoSave = false;
    let wakeLock = null;
    let rafId = null;
    let activeLightboxItem = null;

    // Motion state
    let prevFrame = null;
    let laundryPhase = 'idle'; // 'idle' | 'moving' | 'settling'
    let settleStart = 0;
    let lastCaptureTime = 0;

    // ---------- DOM ----------
    const video = document.getElementById('video');
    const overlayCanvas = document.getElementById('overlayCanvas');
    const octx = overlayCanvas.getContext('2d');
    const workCanvas = document.getElementById('workCanvas');
    const wctx = workCanvas.getContext('2d', { willReadFrequently: true });
    const snapCanvas = document.getElementById('snapCanvas');
    const sctx = snapCanvas.getContext('2d');

    const statusDot = document.getElementById('statusDot');
    const stateBadge = document.getElementById('stateBadge');
    const lightBadge = document.getElementById('lightBadge');
    const motionBadge = document.getElementById('motionBadge');
    const flash = document.getElementById('flash');

    const btnStart = document.getElementById('btnStart');
    const btnFlip = document.getElementById('btnFlip');
    const btnDim = document.getElementById('btnDim');
    const dimOverlay = document.getElementById('dimOverlay');
    const dimStatus = document.getElementById('dimStatus');
    const btnLaundry = document.getElementById('btnLaundry');
    const btnHallway = document.getElementById('btnHallway');
    const btnSnap = document.getElementById('btnSnap');
    const btnAutoSave = document.getElementById('btnAutoSave');
    const btnSound = document.getElementById('btnSound');
    const btnWake = document.getElementById('btnWake');
    const btnExportAll = document.getElementById('btnExportAll');
    const btnClearAll = document.getElementById('btnClearAll');

    const settleWrap = document.getElementById('settleWrap');
    const tripWrap = document.getElementById('tripWrap');
    const rngSens = document.getElementById('rngSens');
    const rngSettle = document.getElementById('rngSettle');
    const rngTrip = document.getElementById('rngTrip');
    const rngCool = document.getElementById('rngCool');
    const lblSens = document.getElementById('lblSens');
    const lblSettle = document.getElementById('lblSettle');
    const lblTrip = document.getElementById('lblTrip');
    const lblCool = document.getElementById('lblCool');

    const grid = document.getElementById('grid');
    const cntTotal = document.getElementById('cntTotal');

    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightboxImg');
    const lightboxTitle = document.getElementById('lightboxTitle');
    const lightboxMeta = document.getElementById('lightboxMeta');
    const btnLightboxDownload = document.getElementById('btnLightboxDownload');
    const btnZoomToggle = document.getElementById('btnZoomToggle');
    const btnCloseLightbox = document.getElementById('btnCloseLightbox');

    // ---------- IndexedDB ----------
    function initDB() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(DB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const d = e.target.result;
          if (!d.objectStoreNames.contains(STORE_NAME)) {
            d.createObjectStore(STORE_NAME, { keyPath: 'id', autoIncrement: true });
          }
        };
        req.onsuccess = (e) => {
          db = e.target.result;
          resolve(db);
          renderQueue();
        };
        req.onerror = reject;
      });
    }

    function dbAdd(item) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        const req = tx.objectStore(STORE_NAME).add(item);
        req.onsuccess = () => resolve(req.result);
        req.onerror = reject;
      });
    }

    function dbDelete(id) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        const req = tx.objectStore(STORE_NAME).delete(id);
        req.onsuccess = () => resolve();
        req.onerror = reject;
      });
    }

    function dbClear() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readwrite');
        const req = tx.objectStore(STORE_NAME).clear();
        req.onsuccess = () => resolve();
        req.onerror = reject;
      });
    }

    function dbGetAll() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, 'readonly');
        const req = tx.objectStore(STORE_NAME).getAll();
        req.onsuccess = () => resolve(req.result || []);
        req.onerror = reject;
      });
    }

    // ---------- Download Helper ----------
    function downloadDataUrl(dataUrl, filename) {
      const a = document.createElement('a');
      a.href = dataUrl;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    }

    // ---------- Audio Beep ----------
    function beep(freq = 880, dur = 0.08) {
      if (!soundOn) return;
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.value = freq;
        gain.gain.value = 0.12;
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        setTimeout(() => { osc.stop(); ctx.close(); }, dur * 1000);
      } catch (_) {}
    }

    // ---------- Wake Lock ----------
    async function requestWakeLock() {
      if (!('wakeLock' in navigator)) return;
      try {
        wakeLock = await navigator.wakeLock.request('screen');
        btnWake.textContent = 'Wake Lock: ON';
        wakeLock.addEventListener('release', () => {
          btnWake.textContent = 'Wake Lock: OFF';
        });
      } catch (_) {}
    }

    // ---------- Camera ----------
    async function startCamera() {
      stopCamera();
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode, width: { ideal: 1920 }, height: { ideal: 1080 } },
          audio: false
        });
        video.srcObject = stream;
        await video.play();
        running = true;
        prevFrame = null;
        laundryPhase = 'idle';
        statusDot.classList.add('active');
        btnStart.textContent = 'Stop Camera';
        btnStart.classList.remove('primary');
        btnStart.classList.add('danger');
        stateBadge.textContent = mode === 'laundry' ? 'Waiting for garment…' : 'Watching tripwire…';
        requestWakeLock();
        loop();
      } catch (err) {
        alert('Camera error: ' + err.message + '\n(Serve this file over HTTPS or localhost.)');
      }
    }

    function stopCamera() {
      if (rafId) cancelAnimationFrame(rafId);
      rafId = null;
      running = false;
      if (stream) {
        stream.getTracks().forEach(t => t.stop());
        stream = null;
      }
      statusDot.classList.remove('active');
      btnStart.textContent = 'Start Camera';
      btnStart.classList.add('primary');
      btnStart.classList.remove('danger');
      stateBadge.textContent = 'Camera stopped';
    }

    // ---------- High-Res Capture ----------
    async function captureFrame(source) {
      const now = Date.now();
      lastCaptureTime = now;

      flash.classList.add('on');
      setTimeout(() => flash.classList.remove('on'), 200);
      beep(source === 'laundry' ? 920 : 620, 0.08);

      // Keep crisp resolution capped at 1600px wide for clean AI garment detection
      const vw = video.videoWidth || 1280;
      const vh = video.videoHeight || 960;
      const scale = Math.min(1, 1600 / vw);
      snapCanvas.width = Math.round(vw * scale);
      snapCanvas.height = Math.round(vh * scale);

      sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);
      const dataUrl = snapCanvas.toDataURL('image/jpeg', 0.92);

      const d = new Date(now);
      const stamp = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}_${String(d.getHours()).padStart(2, '0')}-${String(d.getMinutes()).padStart(2, '0')}-${String(d.getSeconds()).padStart(2, '0')}`;
      const filename = `wardrobe_${source}_${stamp}.jpg`;

      const record = {
        img: dataUrl,
        filename,
        mode: source,
        res: `${snapCanvas.width}×${snapCanvas.height}`,
        createdAt: now
      };

      await dbAdd(record);

      if (autoSave) {
        downloadDataUrl(dataUrl, filename);
      }

      stateBadge.textContent = autoSave ? `Saved & exported!` : `Captured (${record.res})`;
      dimStatus.textContent = `Last capture: ${d.toLocaleTimeString()} (${source})`;
      renderQueue();
    }

    // ---------- Vision Loop ----------
    function loop() {
      if (!running) return;

      const W = workCanvas.width;
      const H = workCanvas.height;
      overlayCanvas.width = overlayCanvas.clientWidth || W;
      overlayCanvas.height = overlayCanvas.clientHeight || H;
      octx.clearRect(0, 0, overlayCanvas.width, overlayCanvas.height);

      wctx.drawImage(video, 0, 0, W, H);
      const curr = wctx.getImageData(0, 0, W, H).data;

      // Average brightness check (0–255) for clean AI photo quality
      let lumaSum = 0, lumaSamples = 0;
      for (let i = 0; i < curr.length; i += 64) {
        lumaSum += (curr[i] * 0.299 + curr[i + 1] * 0.587 + curr[i + 2] * 0.114);
        lumaSamples++;
      }
      const avgLuma = Math.round(lumaSum / Math.max(1, lumaSamples));
      if (avgLuma < 65) {
        lightBadge.textContent = `Light: Dim (${avgLuma})`;
        lightBadge.classList.add('warn');
      } else {
        lightBadge.textContent = `Light: Good (${avgLuma})`;
        lightBadge.classList.remove('warn');
      }

      if (prevFrame) {
        const sens = Number(rngSens.value);
        const cooldownMs = Number(rngCool.value) * 1000;
        const settleMs = Number(rngSettle.value) * 1000;
        const now = Date.now();
        const inCooldown = (now - lastCaptureTime) < cooldownMs;

        if (mode === 'laundry') {
          let diffCount = 0;
          const totalPixels = (W * H) / 4;
          for (let i = 0; i < curr.length; i += 16) {
            const d = (
              Math.abs(curr[i] - prevFrame[i]) +
              Math.abs(curr[i + 1] - prevFrame[i + 1]) +
              Math.abs(curr[i + 2] - prevFrame[i + 2])
            ) / 3;
            if (d > sens) diffCount++;
          }
          const pct = (diffCount / totalPixels) * 100;
          motionBadge.textContent = `Motion: ${pct.toFixed(1)}%`;

          // Center garment framing guide
          const ow = overlayCanvas.width;
          const oh = overlayCanvas.height;
          octx.strokeStyle = laundryPhase === 'settling' ? '#22c55e' : 'rgba(56, 189, 248, 0.55)';
          octx.lineWidth = 2;
          octx.strokeRect(ow * 0.22, oh * 0.15, ow * 0.56, oh * 0.70);

          if (!inCooldown) {
            if (pct > 6.5) {
              laundryPhase = 'moving';
              stateBadge.textContent = 'Garment detected… hold still';
            } else if (laundryPhase === 'moving' && pct < 2.2) {
              laundryPhase = 'settling';
              settleStart = now;
            } else if (laundryPhase === 'settling') {
              if (pct > 4.0) {
                laundryPhase = 'moving';
              } else if ((now - settleStart) >= settleMs) {
                laundryPhase = 'idle';
                captureFrame('laundry');
              } else {
                stateBadge.textContent = 'Capturing…';
              }
            }
          }
        } else {
          // Hallway Tripwire Mode
          const tripPct = Number(rngTrip.value) / 100;
          const tx = Math.floor(W * tripPct);
          const band = 6;
          let diffCount = 0;
          let sampled = 0;

          for (let y = 0; y < H; y += 2) {
            for (let x = Math.max(0, tx - band); x < Math.min(W, tx + band); x++) {
              const i = (y * W + x) * 4;
              const d = (
                Math.abs(curr[i] - prevFrame[i]) +
                Math.abs(curr[i + 1] - prevFrame[i + 1]) +
                Math.abs(curr[i + 2] - prevFrame[i + 2])
              ) / 3;
              if (d > sens) diffCount++;
              sampled++;
            }
          }

          const pct = (diffCount / Math.max(1, sampled)) * 100;
          motionBadge.textContent = `Tripwire: ${pct.toFixed(1)}%`;

          const lx = overlayCanvas.width * tripPct;
          octx.strokeStyle = pct > 12 ? '#ef4444' : '#38bdf8';
          octx.lineWidth = 3;
          octx.setLineDash([8, 6]);
          octx.beginPath();
          octx.moveTo(lx, 0);
          octx.lineTo(lx, overlayCanvas.height);
          octx.stroke();
          octx.setLineDash([]);

          if (!inCooldown && pct > 14) {
            captureFrame('hallway');
          }
        }
      }

      prevFrame = new Uint8ClampedArray(curr);
      rafId = requestAnimationFrame(loop);
    }

    // ---------- Queue Rendering ----------
    async function renderQueue() {
      const items = (await dbGetAll()).sort((a, b) => b.createdAt - a.createdAt);
      cntTotal.textContent = items.length;
      grid.innerHTML = '';

      if (items.length === 0) {
        grid.innerHTML = `<div class="empty">No photos yet.<br/>Start the camera in <b>Laundry Mode</b> or <b>Hallway Mode</b> to auto-capture garments.</div>`;
        return;
      }

      for (const item of items) {
        const card = document.createElement('div');
        card.className = 'item';
        const timeStr = new Date(item.createdAt).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });

        card.innerHTML = `
          <img src="${item.img}" alt="${item.filename}" data-view="${item.id}" />
          <div class="item-body">
            <div class="item-title">${item.mode === 'laundry' ? 'Laundry' : 'Hallway'} · ${timeStr}</div>
            <div class="item-meta">${item.res || ''}</div>
            <div class="item-actions">
              <button class="dl-btn" data-dl="${item.id}">Download</button>
              <button class="del-btn" data-del="${item.id}" title="Delete">✕</button>
            </div>
          </div>
        `;
        grid.appendChild(card);
      }

      grid.querySelectorAll('[data-view]').forEach(imgEl => {
        imgEl.addEventListener('click', async () => {
          const id = Number(imgEl.getAttribute('data-view'));
          const all = await dbGetAll();
          const it = all.find(x => x.id === id);
          if (it) openLightbox(it);
        });
      });

      grid.querySelectorAll('[data-dl]').forEach(btn => {
        btn.addEventListener('click', async () => {
          const id = Number(btn.getAttribute('data-dl'));
          const all = await dbGetAll();
          const it = all.find(x => x.id === id);
          if (it) downloadDataUrl(it.img, it.filename);
        });
      });

      grid.querySelectorAll('[data-del]').forEach(btn => {
        btn.addEventListener('click', async () => {
          await dbDelete(Number(btn.getAttribute('data-del')));
          renderQueue();
        });
      });
    }

    // ---------- Lightbox ----------
    function openLightbox(item) {
      activeLightboxItem = item;
      lightboxImg.src = item.img;
      lightboxImg.classList.remove('zoomed');
      btnZoomToggle.textContent = 'Zoom 2x';
      lightboxTitle.textContent = item.filename;
      lightboxMeta.textContent = `${item.mode} · ${item.res || ''} · Tap image to zoom`;
      lightbox.classList.add('open');
    }

    function toggleZoom() {
      const z = lightboxImg.classList.toggle('zoomed');
      btnZoomToggle.textContent = z ? 'Reset Zoom' : 'Zoom 2x';
    }

    lightboxImg.addEventListener('click', toggleZoom);
    btnZoomToggle.addEventListener('click', toggleZoom);
    btnLightboxDownload.addEventListener('click', () => {
      if (activeLightboxItem) downloadDataUrl(activeLightboxItem.img, activeLightboxItem.filename);
    });
    btnCloseLightbox.addEventListener('click', () => lightbox.classList.remove('open'));
    lightbox.addEventListener('click', (e) => {
      if (e.target === lightbox) lightbox.classList.remove('open');
    });

    // ---------- Controls ----------
    btnStart.addEventListener('click', () => (running ? stopCamera() : startCamera()));

    btnFlip.addEventListener('click', () => {
      facingMode = facingMode === 'environment' ? 'user' : 'environment';
      if (running) startCamera();
    });

    btnLaundry.addEventListener('click', () => {
      mode = 'laundry';
      btnLaundry.classList.add('active');
      btnHallway.classList.remove('active');
      settleWrap.style.display = 'flex';
      tripWrap.style.display = 'none';
      rngCool.value = 2.5;
      lblCool.textContent = '2.5s';
      laundryPhase = 'idle';
      if (running) stateBadge.textContent = 'Waiting for garment…';
    });

    btnHallway.addEventListener('click', () => {
      mode = 'hallway';
      btnHallway.classList.add('active');
      btnLaundry.classList.remove('active');
      settleWrap.style.display = 'none';
      tripWrap.style.display = 'flex';
      rngCool.value = 10;
      lblCool.textContent = '10s';
      if (running) stateBadge.textContent = 'Watching tripwire…';
    });

    btnSnap.addEventListener('click', () => {
      if (!running) return alert('Start the camera first.');
      captureFrame(mode);
    });

    btnAutoSave.addEventListener('click', () => {
      autoSave = !autoSave;
      btnAutoSave.textContent = `Auto-Save to Device: ${autoSave ? 'ON' : 'OFF'}`;
      btnAutoSave.classList.toggle('primary', autoSave);
    });

    btnSound.addEventListener('click', () => {
      soundOn = !soundOn;
      btnSound.textContent = `Beep: ${soundOn ? 'ON' : 'OFF'}`;
    });

    btnWake.addEventListener('click', () => requestWakeLock());
    btnDim.addEventListener('click', () => dimOverlay.classList.add('on'));
    dimOverlay.addEventListener('click', () => dimOverlay.classList.remove('on'));

    btnExportAll.addEventListener('click', async () => {
      const items = (await dbGetAll()).sort((a, b) => a.createdAt - b.createdAt);
      if (!items.length) return alert('No photos to export.');
      // Small delay between downloads so Android Chrome doesn't drop files
      items.forEach((item, idx) => {
        setTimeout(() => downloadDataUrl(item.img, item.filename), idx * 350);
      });
    });

    btnClearAll.addEventListener('click', async () => {
      if (!confirm('Clear all photos from the export queue?')) return;
      await dbClear();
      renderQueue();
    });

    rngSens.addEventListener('input', () => (lblSens.textContent = rngSens.value));
    rngSettle.addEventListener('input', () => (lblSettle.textContent = `${Number(rngSettle.value).toFixed(1)}s`));
    rngTrip.addEventListener('input', () => (lblTrip.textContent = `${rngTrip.value}%`));
    rngCool.addEventListener('input', () => (lblCool.textContent = `${rngCool.value}s`));

    initDB();
  </script>
</body>
</html>
