# rpgvsinsurgents
[rpg_vs_insurgent_3d_diff.html](https://github.com/user-attachments/files/36599568/rpg_vs_insurgent_3d_diff.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>RPG vs Insurgent 3D</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Black+Ops+One&family=Inter:wght@500;700;900&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
    body, html {
      margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden;
      background: #0f172a; font-family: 'Inter', sans-serif;
    }
    canvas { display: block; width: 100%; height: 100%; }
    .font-military { font-family: 'Black Ops One', cursive; letter-spacing: 0.06em; }

    /* Vinheta de dano na tela */
    #damage-vignette {
      pointer-events: none; position: fixed; inset: 0;
      box-shadow: inset 0 0 130px rgba(239, 68, 68, 0.9);
      opacity: 0; transition: opacity 0.14s ease-out; z-index: 15;
    }

    /* Botões estilo arcade */
    .btn-gta {
      background: linear-gradient(135deg, #f59e0b 0%, #ea580c 100%);
      border: 2px solid #fef08a;
      box-shadow: 0 8px 25px rgba(234, 88, 12, 0.55), inset 0 2px 0 rgba(255,255,255,0.4);
      transition: transform 0.12s ease, box-shadow 0.12s ease;
    }
    .btn-gta:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 12px 30px rgba(234, 88, 12, 0.75), inset 0 2px 0 rgba(255,255,255,0.6);
    }
    .btn-gta:active { transform: translateY(1px) scale(0.98); }

    /* Crosshair / Mira RPG central */
    #crosshair {
      position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%);
      pointer-events: none; z-index: 18;
      width: 44px; height: 44px;
    }
    .ch-line { position: absolute; background: rgba(254, 240, 138, 0.95); box-shadow: 0 0 6px rgba(0,0,0,0.85); }
    .ch-top { width: 2px; height: 11px; left: 50%; top: 0; transform: translateX(-50%); }
    .ch-bottom { width: 2px; height: 11px; left: 50%; bottom: 0; transform: translateX(-50%); }
    .ch-left { height: 2px; width: 11px; top: 50%; left: 0; transform: translateY(-50%); }
    .ch-right { height: 2px; width: 11px; top: 50%; right: 0; transform: translateY(-50%); }
    .ch-dot {
      position: absolute; width: 5px; height: 5px; border-radius: 9999px;
      background: #ef4444; left: 50%; top: 50%; transform: translate(-50%, -50%);
      box-shadow: 0 0 8px rgba(239, 68, 68, 0.9);
    }

    /* Anel de recarga ao redor da mira */
    #reload-ring {
      position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%) rotate(-90deg);
      pointer-events: none; z-index: 17;
    }

    /* Animação de aviso de abate / impacto */
    @keyframes popKill {
      0% { transform: translate(-50%, 10px) scale(0.65); opacity: 0; }
      20% { transform: translate(-50%, -6px) scale(1.08); opacity: 1; }
      80% { transform: translate(-50%, -18px) scale(1); opacity: 1; }
      100% { transform: translate(-50%, -32px) scale(0.9); opacity: 0; }
    }
    .kill-toast { animation: popKill 1.45s ease-out forwards; }
  </style>
</head>
<body>

  <!-- Canvas Three.js -->
  <div id="game-container" class="w-full h-full relative"></div>

  <!-- Vinheta de dano -->
  <div id="damage-vignette"></div>

  <!-- Feed de Eliminação -->
  <div id="kill-feed" class="pointer-events-none fixed top-24 left-1/2 -translate-x-1/2 z-30"></div>

  <!-- Barras de vida flutuantes dos Insurgents IA -->
  <div id="ai-healthbars" class="pointer-events-none fixed inset-0 z-10 overflow-hidden"></div>

  <!-- Mira e Anel de Recarga (visíveis no jogo) -->
  <div id="crosshair-wrap" class="hidden">
    <svg id="reload-ring" width="60" height="60" viewBox="0 0 60 60">
      <circle cx="30" cy="30" r="24" fill="none" stroke="rgba(15,23,42,0.55)" stroke-width="3.5" />
      <circle id="reload-circle" cx="30" cy="30" r="24" fill="none" stroke="#38bdf8" stroke-width="3.5"
        stroke-dasharray="150.8" stroke-dashoffset="0" stroke-linecap="round" />
    </svg>
    <div id="crosshair">
      <div class="ch-line ch-top"></div>
      <div class="ch-line ch-bottom"></div>
      <div class="ch-line ch-left"></div>
      <div class="ch-line ch-right"></div>
      <div class="ch-dot"></div>
    </div>
  </div>

  <!-- HUD Principal -->
  <div id="hud" class="hidden pointer-events-none fixed inset-0 z-20 p-3 sm:p-5 flex flex-col justify-between">
    <!-- Topo: Onda, Pontuação e Insurgents Restantes -->
    <div class="flex items-start justify-between gap-2">
      <div class="bg-slate-900/75 backdrop-blur-md border border-white/15 rounded-2xl px-4 py-2.5 text-white shadow-xl">
        <div class="flex items-center gap-4">
          <div>
            <div class="text-[10px] uppercase tracking-widest text-amber-400 font-bold">Onda</div>
            <div id="hud-wave" class="font-military text-2xl sm:text-3xl leading-none">1</div>
          </div>
          <div class="w-px h-8 bg-white/15"></div>
          <div>
            <div class="text-[10px] uppercase tracking-widest text-sky-400 font-bold">Pontos</div>
            <div id="hud-score" class="font-military text-2xl sm:text-3xl leading-none">0</div>
          </div>
        </div>
      </div>

      <!-- Inimigos IA restantes -->
      <div class="bg-slate-900/75 backdrop-blur-md border border-red-500/40 rounded-2xl px-4 py-2.5 text-white shadow-xl flex items-center gap-3">
        <div class="w-3 h-3 rounded-full bg-red-500 animate-ping"></div>
        <div class="text-right">
          <div class="text-[10px] uppercase tracking-widest text-red-400 font-bold">Insurgents IA</div>
          <div id="hud-enemies" class="font-military text-2xl sm:text-3xl leading-none text-red-400">1</div>
        </div>
      </div>
    </div>

    <!-- Base: Vida do Jogador, Barra de Recarga e Dicas -->
    <div class="flex flex-col sm:flex-row items-end justify-between gap-3">
      <div class="w-full sm:w-72 bg-slate-900/75 backdrop-blur-md border border-white/15 rounded-2xl p-3 shadow-xl space-y-2.5">
        <div>
          <div class="flex justify-between text-[11px] font-bold uppercase tracking-wider text-emerald-300 mb-1">
            <span>Sua Vida</span>
            <span id="hud-hp-text">100%</span>
          </div>
          <div class="w-full h-3 bg-slate-800 rounded-full overflow-hidden border border-white/10">
            <div id="hud-hp-bar" class="h-full bg-gradient-to-r from-emerald-500 to-lime-400 transition-all duration-150" style="width: 100%"></div>
          </div>
        </div>
        <div>
          <div class="flex justify-between text-[11px] font-bold uppercase tracking-wider text-amber-300 mb-1">
            <span>Recarga RPG</span>
            <span id="hud-reload-text">PRONTO</span>
          </div>
          <div class="w-full h-2.5 bg-slate-800 rounded-full overflow-hidden border border-white/10">
            <div id="hud-reload-bar" class="h-full bg-gradient-to-r from-sky-500 to-cyan-300 transition-all duration-75" style="width: 100%"></div>
          </div>
        </div>
      </div>

      <!-- Dicas de Controles -->
      <div class="hidden md:flex items-center gap-2 bg-slate-900/65 backdrop-blur-md border border-white/10 rounded-xl px-3.5 py-2 text-[11px] text-slate-200 font-semibold">
        <span class="px-1.5 py-0.5 bg-white/15 rounded text-amber-300">WASD</span> Mover
        <span class="opacity-40">|</span>
        <span class="px-1.5 py-0.5 bg-white/15 rounded text-sky-300">MOUSE</span> Mirar
        <span class="opacity-40">|</span>
        <span class="px-1.5 py-0.5 bg-white/15 rounded text-red-300">CLIQUE / F</span> Atirar RPG
      </div>
    </div>
  </div>

  <!-- Tela Inicial / Painel de Escolha de Lado -->
  <div id="start-screen" class="fixed inset-0 z-40 flex items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
    <div class="max-w-lg w-full bg-slate-900/95 border border-white/15 rounded-3xl p-6 sm:p-8 text-center shadow-2xl">
      <div class="inline-block px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs font-bold uppercase tracking-widest mb-3">
        Arena 3D
      </div>
      <h1 class="font-military text-4xl sm:text-5xl text-white drop-shadow-[0_4px_0_rgba(234,88,12,0.9)] mb-3 leading-tight">
        RPG <span class="text-amber-400">vs</span> INSURGENT
      </h1>
      <p class="text-slate-300 text-sm sm:text-base mb-5 leading-relaxed">
        Escolha o seu lado antes de iniciar: use as <span class="text-amber-300 font-bold">rampas</span> com o blindado <span class="text-sky-300 font-bold">Insurgent</span> ou defenda o <span class="text-amber-300 font-bold">contêiner flutuante</span> com o <span class="text-red-400 font-bold">RPG</span>.
      </p>

      <!-- Painel de Escolha de Lado -->
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-5 text-left">
        <button type="button" id="role-rpg" data-role="rpg"
          class="role-card group relative rounded-2xl p-4 bg-slate-800/90 border-2 border-amber-400 ring-2 ring-amber-400/30 transition cursor-pointer">
          <div class="flex items-center justify-between mb-1.5">
            <span class="font-military text-lg text-amber-300">RPG (CIMA)</span>
            <span class="text-[10px] font-black uppercase px-2 py-0.5 rounded-full bg-amber-400 text-slate-950">FPS</span>
          </div>
          <p class="text-xs text-slate-300 leading-snug">
            No topo do contêiner. Mire com o mouse e atire foguetes. Cair do topo = morte!
          </p>
        </button>

        <button type="button" id="role-insurgent" data-role="insurgent"
          class="role-card group relative rounded-2xl p-4 bg-slate-800/60 border-2 border-white/15 hover:border-sky-400/60 transition cursor-pointer">
          <div class="flex items-center justify-between mb-1.5">
            <span class="font-military text-lg text-sky-300">INSURGENT (BAIXO)</span>
            <span class="text-[10px] font-black uppercase px-2 py-0.5 rounded-full bg-sky-500/25 text-sky-200 border border-sky-400/40">VEÍCULO</span>
          </div>
          <p class="text-xs text-slate-300 leading-snug">
            Na arena com Nitro e rampas gigantes. Atropele e derrube os bots RPG.
          </p>
        </button>
      </div>

      <div id="controls-preview" class="grid grid-cols-2 gap-2 text-xs text-slate-300 bg-slate-800/70 rounded-2xl p-3 mb-6 border border-white/10">
        <div><strong class="text-amber-300">WASD / Setas</strong> — Andar</div>
        <div><strong class="text-white">ESPAÇO</strong> — Pular</div>
        <div><strong class="text-sky-300">Mouse</strong> — Mirar (FPS)</div>
        <div><strong class="text-red-300">Clique / F / Enter</strong> — Atirar</div>
      </div>
      <button id="btn-play" class="btn-gta w-full py-4 rounded-2xl font-military text-2xl text-slate-950 cursor-pointer">
        JOGAR COMO RPG
      </button>
    </div>
  </div>

  <!-- Tela de Onda Concluída -->
  <div id="wave-screen" class="hidden fixed inset-0 z-40 flex items-center justify-center bg-slate-950/55 backdrop-blur-sm p-4">
    <div class="max-w-md w-full bg-slate-900/90 border border-emerald-400/40 rounded-3xl p-7 text-center shadow-2xl">
      <div class="text-emerald-400 font-bold uppercase tracking-widest text-xs mb-2">Onda Limpa!</div>
      <h2 id="wave-title" class="font-military text-4xl text-white mb-2">ONDA 1 CONCLUÍDA</h2>
      <p class="text-slate-300 text-sm mb-6">Os Insurgents foram destruídos! Na próxima onda a IA voltará mais rápida e agressiva.</p>
      <button id="btn-next-wave" class="btn-gta w-full py-3.5 rounded-2xl font-military text-xl text-slate-950 cursor-pointer">
        PRÓXIMA ONDA
      </button>
    </div>
  </div>

  <!-- Tela de Game Over -->
  <div id="gameover-screen" class="hidden fixed inset-0 z-40 flex items-center justify-center bg-slate-950/75 backdrop-blur-sm p-4">
    <div class="max-w-md w-full bg-slate-900/95 border border-red-500/45 rounded-3xl p-7 text-center shadow-2xl">
      <div class="text-red-400 font-bold uppercase tracking-widest text-xs mb-2">Fim de Jogo</div>
      <h2 id="gameover-title" class="font-military text-4xl text-white mb-2">DERRUBADO!</h2>
      <p id="gameover-stats" class="text-slate-300 text-sm mb-6">Você chegou na Onda 1 com 0 pontos.</p>
      <button id="btn-restart" class="btn-gta w-full py-3.5 rounded-2xl font-military text-xl text-slate-950 cursor-pointer">
        JOGAR NOVAMENTE
      </button>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. ÁUDIO SINTETIZADO (Web Audio API)
    // =========================================================================
    class SoundFX {
      constructor() {
        this.ctx = null;
        this.initialized = false;
      }

      init() {
        if (this.initialized) return;
        try {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          this.ctx = new AudioCtx();
          this.initialized = true;
        } catch (e) {
          console.warn('Web Audio não suportado:', e);
        }
      }

      playRocketLaunch() {
        if (!this.initialized) return;
        const now = this.ctx.currentTime;
        // Sopro de foguete (ruído filtrado)
        const bufSize = this.ctx.sampleRate * 0.45;
        const buf = this.ctx.createBuffer(1, bufSize, this.ctx.sampleRate);
        const d = buf.getChannelData(0);
        for (let i = 0; i < bufSize; i++) d[i] = (Math.random() * 2 - 1) * (1 - i / bufSize);
        const noise = this.ctx.createBufferSource();
        noise.buffer = buf;
        const filt = this.ctx.createBiquadFilter();
        filt.type = 'bandpass';
        filt.frequency.setValueAtTime(900, now);
        filt.frequency.exponentialRampToValueAtTime(220, now + 0.4);
        const g = this.ctx.createGain();
        g.gain.setValueAtTime(0.28, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.45);
        noise.connect(filt); filt.connect(g); g.connect(this.ctx.destination);
        noise.start(now);

        // Pancada grave do lançamento
        const osc = this.ctx.createOscillator();
        const og = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(190, now);
        osc.frequency.exponentialRampToValueAtTime(48, now + 0.25);
        og.gain.setValueAtTime(0.2, now);
        og.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
        osc.connect(og); og.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.3);
      }

      playExplosion() {
        if (!this.initialized) return;
        const now = this.ctx.currentTime;
        const bufSize = this.ctx.sampleRate * 0.65;
        const buf = this.ctx.createBuffer(1, bufSize, this.ctx.sampleRate);
        const d = buf.getChannelData(0);
        for (let i = 0; i < bufSize; i++) d[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / bufSize, 1.5);
        const noise = this.ctx.createBufferSource();
        noise.buffer = buf;
        const filt = this.ctx.createBiquadFilter();
        filt.type = 'lowpass';
        filt.frequency.setValueAtTime(600, now);
        filt.frequency.exponentialRampToValueAtTime(65, now + 0.6);
        const g = this.ctx.createGain();
        g.gain.setValueAtTime(0.4, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.65);
        noise.connect(filt); filt.connect(g); g.connect(this.ctx.destination);
        noise.start(now);
      }

      playHorn() {
        if (!this.initialized) return;
        const now = this.ctx.currentTime;
        [240, 300].forEach(f => {
          const osc = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.value = f;
          const filt = this.ctx.createBiquadFilter();
          filt.type = 'lowpass'; filt.frequency.value = 900;
          g.gain.setValueAtTime(0.06, now);
          g.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
          osc.connect(filt); filt.connect(g); g.connect(this.ctx.destination);
          osc.start(now); osc.stop(now + 0.36);
        });
      }

      playDamage() {
        if (!this.initialized) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'square';
        osc.frequency.setValueAtTime(140, now);
        osc.frequency.exponentialRampToValueAtTime(40, now + 0.22);
        g.gain.setValueAtTime(0.24, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
        osc.connect(g); g.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.25);
      }

      playFallDeath() {
        if (!this.initialized) return;
        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const g = this.ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(280, now);
        osc.frequency.exponentialRampToValueAtTime(55, now + 0.65);
        g.gain.setValueAtTime(0.26, now);
        g.gain.exponentialRampToValueAtTime(0.001, now + 0.68);
        osc.connect(g); g.connect(this.ctx.destination);
        osc.start(now); osc.stop(now + 0.7);
      }

      playVictory() {
        if (!this.initialized) return;
        const now = this.ctx.currentTime;
        [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
          const osc = this.ctx.createOscillator();
          const g = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.value = freq;
          g.gain.setValueAtTime(0.14, now + i * 0.08);
          g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.35);
          osc.connect(g); g.connect(this.ctx.destination);
          osc.start(now + i * 0.08); osc.stop(now + i * 0.08 + 0.38);
        });
      }
    }
    const sfx = new SoundFX();

    // =========================================================================
    // 2. TEXTURAS PROCEDURAIS
    // =========================================================================
    function createContainerTexture(baseHex, darkHex) {
      const c = document.createElement('canvas');
      c.width = 256; c.height = 128;
      const ctx = c.getContext('2d');
      ctx.fillStyle = baseHex;
      ctx.fillRect(0, 0, 256, 128);
      for (let x = 0; x < 256; x += 12) {
        ctx.fillStyle = darkHex;
        ctx.fillRect(x, 0, 4, 128);
        ctx.fillStyle = 'rgba(255,255,255,0.12)';
        ctx.fillRect(x + 4, 0, 2, 128);
      }
      ctx.strokeStyle = darkHex;
      ctx.lineWidth = 10;
      ctx.strokeRect(0, 0, 256, 128);
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      return tex;
    }

    function createRampTexture() {
      const c = document.createElement('canvas');
      c.width = 256; c.height = 256;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#f59e0b';
      ctx.fillRect(0, 0, 256, 256);
      ctx.fillStyle = '#1e293b';
      for (let i = -256; i < 512; i += 48) {
        ctx.beginPath();
        ctx.moveTo(i, 0);
        ctx.lineTo(i + 24, 0);
        ctx.lineTo(i + 24 + 256, 256);
        ctx.lineTo(i + 256, 256);
        ctx.closePath();
        ctx.fill();
      }
      ctx.fillStyle = 'rgba(255,255,255,0.28)';
      ctx.fillRect(118, 0, 20, 256);
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      return tex;
    }

    function createArenaFloorTexture() {
      const c = document.createElement('canvas');
      c.width = 512; c.height = 512;
      const ctx = c.getContext('2d');
      ctx.fillStyle = '#475569';
      ctx.fillRect(0, 0, 512, 512);
      for (let i = 0; i < 3500; i++) {
        ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,255,255,0.035)' : 'rgba(0,0,0,0.05)';
        ctx.fillRect(Math.random() * 512, Math.random() * 512, 3, 3);
      }
      ctx.strokeStyle = 'rgba(255,255,255,0.12)';
      ctx.lineWidth = 4;
      ctx.strokeRect(2, 2, 508, 508);
      ctx.strokeStyle = 'rgba(245,158,11,0.35)';
      ctx.setLineDash([18, 18]);
      ctx.beginPath();
      ctx.moveTo(256, 0); ctx.lineTo(256, 512);
      ctx.moveTo(0, 256); ctx.lineTo(512, 256);
      ctx.stroke();
      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(16, 16);
      return tex;
    }

    // =========================================================================
    // 3. CENA THREE.JS, ILUMINAÇÃO, OCEANO E CIDADE
    // =========================================================================
    const container = document.getElementById('game-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x6ba6d9);
    scene.fog = new THREE.FogExp2(0x8bb8de, 0.0028);

    const camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.2, 760);
    scene.add(camera);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.06;
    container.appendChild(renderer.domElement);

    // Céu em gradiente atmosférico (domo invertido)
    const skyCanvas = document.createElement('canvas');
    skyCanvas.width = 16; skyCanvas.height = 256;
    const skyCtx = skyCanvas.getContext('2d');
    const skyGrad = skyCtx.createLinearGradient(0, 0, 0, 256);
    skyGrad.addColorStop(0.0, '#1d4ed8');
    skyGrad.addColorStop(0.45, '#60a5fa');
    skyGrad.addColorStop(0.75, '#bae6fd');
    skyGrad.addColorStop(1.0, '#e2e8f0');
    skyCtx.fillStyle = skyGrad;
    skyCtx.fillRect(0, 0, 16, 256);
    const skyDome = new THREE.Mesh(
      new THREE.SphereGeometry(620, 24, 16),
      new THREE.MeshBasicMaterial({ map: new THREE.CanvasTexture(skyCanvas), side: THREE.BackSide, fog: false })
    );
    scene.add(skyDome);

    const hemiLight = new THREE.HemisphereLight(0xdbeafe, 0x334155, 0.85);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xfff7ed, 1.65);
    sunLight.position.set(110, 175, 95);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 2048;
    sunLight.shadow.mapSize.height = 2048;
    sunLight.shadow.camera.near = 10;
    sunLight.shadow.camera.far = 420;
    const sBound = 145;
    sunLight.shadow.camera.left = -sBound;
    sunLight.shadow.camera.right = sBound;
    sunLight.shadow.camera.top = sBound;
    sunLight.shadow.camera.bottom = -sBound;
    sunLight.shadow.bias = -0.0005;
    scene.add(sunLight);

    // Luz de recorte / preenchimento fria para dar volume metálico
    const rimLight = new THREE.DirectionalLight(0x7dd3fc, 0.45);
    rimLight.position.set(-120, 70, -110);
    scene.add(rimLight);
    // =========================================================================
    const ARENA_HALF = 110;
    const arenaFloor = new THREE.Mesh(
      new THREE.BoxGeometry(ARENA_HALF * 2, 4, ARENA_HALF * 2),
      new THREE.MeshStandardMaterial({ map: createArenaFloorTexture(), roughness: 0.85, metalness: 0.05 })
    );
    arenaFloor.position.y = -2;
    arenaFloor.receiveShadow = true;
    scene.add(arenaFloor);

    // Barreiras baixas nas bordas
    const rimMat = new THREE.MeshStandardMaterial({ color: 0xf59e0b, roughness: 0.5 });
    [
      [0, 0.35, ARENA_HALF - 0.6, ARENA_HALF * 2, 0.7, 1.2],
      [0, 0.35, -ARENA_HALF + 0.6, ARENA_HALF * 2, 0.7, 1.2],
      [ARENA_HALF - 0.6, 0.35, 0, 1.2, 0.7, ARENA_HALF * 2],
      [-ARENA_HALF + 0.6, 0.35, 0, 1.2, 0.7, ARENA_HALF * 2]
    ].forEach(([x, y, z, w, h, d]) => {
      const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), rimMat);
      m.position.set(x, y, z);
      m.receiveShadow = true;
      scene.add(m);
    });

    // Único contêiner flutuante central (26 x 4.6 x 14) elevado no ar
    const CONT_W = 26;
    const CONT_H = 4.6;
    const CONT_D = 14;
    const CONT_Y_BOTTOM = 4.6;
    const CONT_TOP = CONT_Y_BOTTOM + CONT_H;

    const mainContainer = new THREE.Mesh(
      new THREE.BoxGeometry(CONT_W, CONT_H, CONT_D),
      new THREE.MeshStandardMaterial({
        map: createContainerTexture('#ea580c', '#7c2d12'),
        roughness: 0.55, metalness: 0.25
      })
    );
    mainContainer.position.set(0, CONT_Y_BOTTOM + CONT_H / 2, 0);
    mainContainer.castShadow = true;
    mainContainer.receiveShadow = true;
    scene.add(mainContainer);

    // Cantoneiras metálicas e piso antiderrapante no topo do contêiner
    const steelTrimMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.45, metalness: 0.82 });
    const topDeck = new THREE.Mesh(
      new THREE.BoxGeometry(CONT_W - 0.6, 0.16, CONT_D - 0.6),
      new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.88, metalness: 0.25 })
    );
    topDeck.position.set(0, CONT_TOP + 0.04, 0);
    topDeck.receiveShadow = true;
    scene.add(topDeck);

    [-CONT_W / 2 + 0.25, CONT_W / 2 - 0.25].forEach(xEdge => {
      [-CONT_D / 2 + 0.25, CONT_D / 2 - 0.25].forEach(zEdge => {
        const post = new THREE.Mesh(new THREE.BoxGeometry(0.5, CONT_H + 0.2, 0.5), steelTrimMat);
        post.position.set(xEdge, CONT_Y_BOTTOM + CONT_H / 2, zEdge);
        post.castShadow = true;
        scene.add(post);
      });
    });

    // 4 Rampas gigantes apontando diretamente para o contêiner central
    const rampTex = createRampTexture();
    const rampMat = new THREE.MeshStandardMaterial({ map: rampTex, roughness: 0.6 });
    const ramps = [];

    function addRamp(x, z, dirX, dirZ, width, length, height) {
      const shape = new THREE.Shape();
      shape.moveTo(-length / 2, 0);
      shape.lineTo(length / 2, 0);
      shape.lineTo(length / 2, height);
      shape.closePath();

      const geo = new THREE.ExtrudeGeometry(shape, { depth: width, bevelEnabled: false });
      geo.translate(0, 0, -width / 2);
      const mesh = new THREE.Mesh(geo, rampMat);
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      mesh.rotation.y = Math.atan2(-dirZ, dirX);
      mesh.position.set(x, 0, z);
      scene.add(mesh);

      ramps.push({ x, z, dirX, dirZ, width, length, height });
    }

    const rWidth = 16;
    const rLength = 28;
    const rHeight = CONT_H + 5.2;
    addRamp(0, 38, 0, -1, rWidth, rLength, rHeight);   // Sul -> Norte
    addRamp(0, -38, 0, 1, rWidth, rLength, rHeight);   // Norte -> Sul
    addRamp(38, 0, -1, 0, rWidth, rLength, rHeight);   // Leste -> Oeste
    addRamp(-38, 0, 1, 0, rWidth, rLength, rHeight);   // Oeste -> Leste

    // =========================================================================
    // 5. ARMA RPG 3D NA MÃO (PRIMEIRA PESSOA)
    // =========================================================================
    const rpgGroup = new THREE.Group();
    camera.add(rpgGroup);

    const metalDark = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.4, metalness: 0.75 });
    const woodMat = new THREE.MeshStandardMaterial({ color: 0x92400e, roughness: 0.75 });
    const oliveMat = new THREE.MeshStandardMaterial({ color: 0x3f6212, roughness: 0.6, metalness: 0.25 });

    // Tubo principal
    const rpgTube = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.085, 1.35, 12), metalDark);
    rpgTube.rotation.x = Math.PI / 2;
    rpgGroup.add(rpgTube);

    // Revestimento de madeira
    const rpgWood = new THREE.Mesh(new THREE.CylinderGeometry(0.105, 0.105, 0.46, 12), woodMat);
    rpgWood.rotation.x = Math.PI / 2;
    rpgWood.position.z = 0.05;
    rpgGroup.add(rpgWood);

    // Empunhadura
    const grip = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.22, 0.09), metalDark);
    grip.position.set(0, -0.15, 0.12);
    grip.rotation.x = 0.2;
    rpgGroup.add(grip);

    // Mira metálica superior
    const sight = new THREE.Mesh(new THREE.BoxGeometry(0.025, 0.12, 0.025), metalDark);
    sight.position.set(0, 0.13, -0.35);
    rpgGroup.add(sight);

    // Ogiva (foguete visível na ponta enquanto carregado)
    const warheadGroup = new THREE.Group();
    const whCone = new THREE.Mesh(new THREE.ConeGeometry(0.13, 0.34, 10), oliveMat);
    whCone.rotation.x = -Math.PI / 2;
    whCone.position.z = -0.82;
    warheadGroup.add(whCone);
    const whBack = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.13, 0.18, 10), oliveMat);
    whBack.rotation.x = Math.PI / 2;
    whBack.position.z = -0.62;
    warheadGroup.add(whBack);
    rpgGroup.add(warheadGroup);

    // Clarão de disparo (muzzle flash)
    const muzzleFlash = new THREE.Mesh(
      new THREE.SphereGeometry(0.28, 8, 8),
      new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0 })
    );
    muzzleFlash.position.z = -0.95;
    rpgGroup.add(muzzleFlash);

    // Posição base no canto inferior direito
    const RPG_BASE_POS = new THREE.Vector3(0.42, -0.34, -0.62);
    rpgGroup.position.copy(RPG_BASE_POS);

    let rpgRecoil = 0;
    let muzzleFlashTimer = 0;
    let bobTime = 0;

    // =========================================================================
    // 6. JOGADOR (PRIMEIRA PESSOA EM CIMA DO CONTÊINER)
    // =========================================================================
    const player = {
      pos: new THREE.Vector3(0, CONT_TOP + 2.2, 0),
      vel: new THREE.Vector3(0, 0, 0),
      yaw: 0,   // rotação horizontal
      pitch: -0.18, // olhando levemente para baixo (rampas e arena)
      grounded: true,
      hp: 100,
      maxHp: 100,
      reloadTimer: 0,
      reloadDuration: 1.15,
      eyeHeight: 2.2
    };

    function resetPlayer() {
      player.pos.set(0, CONT_TOP + player.eyeHeight, 0);
      player.vel.set(0, 0, 0);
      player.yaw = 0;
      player.pitch = -0.18;
      player.grounded = true;
      player.reloadTimer = 0;
    }

    // =========================================================================
    // 7. INSURGENTS CONTROLADOS POR IA
    // =========================================================================
    let insurgents = [];
    let rockets = [];
    let particles = [];
    let shockwaves = [];

    function createInsurgentMesh() {
      const g = new THREE.Group();
      const armorMat = new THREE.MeshStandardMaterial({ color: 0x263238, roughness: 0.52, metalness: 0.52 });
      const trimMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.75, metalness: 0.35 });
      const accentMat = new THREE.MeshStandardMaterial({ color: 0xf59e0b, roughness: 0.38, metalness: 0.35 });
      const glassMat = new THREE.MeshStandardMaterial({ color: 0x0ea5e9, roughness: 0.12, metalness: 0.85, transparent: true, opacity: 0.78 });
      const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111827, roughness: 0.9 });
      const rimMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8, roughness: 0.35, metalness: 0.82 });

      // Chassi blindado principal
      const chassis = new THREE.Mesh(new THREE.BoxGeometry(2.9, 1.25, 5.4), armorMat);
      chassis.position.y = 1.22;
      chassis.castShadow = true; chassis.receiveShadow = true;
      g.add(chassis);

      // Capô inclinado e grade frontal tática
      const hood = new THREE.Mesh(new THREE.BoxGeometry(2.65, 0.38, 1.55), armorMat);
      hood.position.set(0, 1.82, 1.75);
      hood.rotation.x = 0.12;
      hood.castShadow = true;
      g.add(hood);

      const grille = new THREE.Mesh(new THREE.BoxGeometry(2.15, 0.55, 0.22), trimMat);
      grille.position.set(0, 1.48, 2.74);
      g.add(grille);

      // Cabine superior blindada
      const cabin = new THREE.Mesh(new THREE.BoxGeometry(2.55, 1.05, 2.95), armorMat);
      cabin.position.set(0, 2.35, -0.38);
      cabin.castShadow = true;
      g.add(cabin);

      // Rack de teto e barra de LED
      const roofRack = new THREE.Mesh(new THREE.BoxGeometry(2.3, 0.16, 2.4), trimMat);
      roofRack.position.set(0, 2.94, -0.35);
      g.add(roofRack);

      const lightBar = new THREE.Mesh(new THREE.BoxGeometry(2.05, 0.14, 0.22), new THREE.MeshBasicMaterial({ color: 0xe0f2fe }));
      lightBar.position.set(0, 3.02, 0.82);
      g.add(lightBar);

      // Para-brisa blindado
      const windshield = new THREE.Mesh(new THREE.BoxGeometry(2.25, 0.7, 0.18), glassMat);
      windshield.position.set(0, 2.35, 1.13);
      windshield.rotation.x = -0.25;
      g.add(windshield);

      // Para-choque dianteiro reforçado (ram bar) + guincho
      const bumper = new THREE.Mesh(new THREE.BoxGeometry(3.25, 0.72, 0.72), trimMat);
      bumper.position.set(0, 1.02, 2.88);
      bumper.castShadow = true;
      g.add(bumper);

      const winch = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.22, 1.1, 10), rimMat);
      winch.rotation.z = Math.PI / 2;
      winch.position.set(0, 1.15, 3.22);
      g.add(winch);

      // Faixa lateral tática e para-lamas
      const stripe = new THREE.Mesh(new THREE.BoxGeometry(2.98, 0.22, 5.2), accentMat);
      stripe.position.set(0, 1.55, 0);
      g.add(stripe);

      [-1.52, 1.52].forEach(xSide => {
        [1.75, -1.75].forEach(zArch => {
          const arch = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.45, 1.55), trimMat);
          arch.position.set(xSide, 1.38, zArch);
          g.add(arch);
        });
      });

      // Estepe e galões traseiros
      const spareTire = new THREE.Mesh(new THREE.CylinderGeometry(0.62, 0.62, 0.42, 14), wheelMat);
      spareTire.rotation.x = Math.PI / 2;
      spareTire.position.set(0, 1.68, -2.92);
      spareTire.castShadow = true;
      g.add(spareTire);

      const jerryMat = new THREE.MeshStandardMaterial({ color: 0x3f6212, roughness: 0.65 });
      [-1.05, 1.05].forEach(xJerry => {
        const jerry = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.68, 0.26), jerryMat);
        jerry.position.set(xJerry, 1.48, -2.82);
        g.add(jerry);
      });

      // Faróis e lanternas
      const hlMat = new THREE.MeshBasicMaterial({ color: 0xfef08a });
      [-0.98, 0.98].forEach(xo => {
        const hl = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.28, 0.16), hlMat);
        hl.position.set(xo, 1.45, 2.75);
        g.add(hl);
      });
      const tlMat = new THREE.MeshBasicMaterial({ color: 0xef4444 });
      [-0.98, 0.98].forEach(xo => {
        const tl = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.26, 0.16), tlMat);
        tl.position.set(xo, 1.45, -2.74);
        g.add(tl);
      });

      const wheels = [];
      [[-1.58, 0.72, 1.75], [1.58, 0.72, 1.75], [-1.58, 0.72, -1.75], [1.58, 0.72, -1.75]].forEach(([x, y, z]) => {
        const wg = new THREE.Group();
        const tire = new THREE.Mesh(new THREE.CylinderGeometry(0.75, 0.75, 0.68, 16), wheelMat);
        tire.rotation.z = Math.PI / 2; tire.castShadow = true;
        wg.add(tire);
        const hub = new THREE.Mesh(new THREE.CylinderGeometry(0.38, 0.38, 0.72, 8), rimMat);
        hub.rotation.z = Math.PI / 2;
        wg.add(hub);
        wg.position.set(x, y, z);
        g.add(wg);
        wheels.push(wg);
      });

      return { group: g, wheels };
    }

    function createHealthBarEl() {
      const wrap = document.createElement('div');
      wrap.className = 'absolute -translate-x-1/2 -translate-y-full w-20 bg-slate-950/75 border border-white/25 rounded-full p-0.5 hidden';
      const fill = document.createElement('div');
      fill.className = 'h-2 rounded-full bg-gradient-to-r from-red-500 to-amber-400 transition-all duration-100';
      fill.style.width = '100%';
      wrap.appendChild(fill);
      document.getElementById('ai-healthbars').appendChild(wrap);
      return { wrap, fill };
    }

    function spawnWaveInsurgents(waveNum) {
      // Limpar antigos
      insurgents.forEach(ins => {
        scene.remove(ins.mesh);
        ins.hpBar.wrap.remove();
      });
      insurgents = [];
      rockets.forEach(r => scene.remove(r.mesh));
      rockets = [];

      const count = Math.min(1 + Math.floor((waveNum - 1) / 1), 4);
      const maxHp = 100 + (waveNum - 1) * 35;

      for (let i = 0; i < count; i++) {
        const rampIdx = i % ramps.length;
        const r = ramps[rampIdx];
        const spawnDist = 76;
        const sx = r.x - r.dirX * (spawnDist - 38);
        const sz = r.z - r.dirZ * (spawnDist - 38);

        const { group, wheels } = createInsurgentMesh();
        group.position.set(sx, 0, sz);
        scene.add(group);

        const hpBar = createHealthBarEl();

        insurgents.push({
          mesh: group,
          wheels,
          hpBar,
          pos: new THREE.Vector3(sx, 0, sz),
          vel: new THREE.Vector3(0, 0, 0),
          yaw: Math.atan2(r.dirX, r.dirZ),
          pitch: 0,
          roll: 0,
          grounded: true,
          hp: maxHp,
          maxHp,
          alive: true,
          rampIdx,
          aiState: 'approach', // approach | charge | stun
          aiTimer: 0,
          stunTimer: 0,
          nitroTimer: 0,
          hornCooldown: 3 + Math.random() * 4
        });
      }
      updateHUD();
    }

    // =========================================================================
    // 8. PARTÍCULAS, ONDAS DE CHOQUE E FOGUETES
    // =========================================================================
    function spawnParticle(pos, vel, colorHex, size, life) {
      const mat = new THREE.MeshBasicMaterial({ color: colorHex, transparent: true, opacity: 1 });
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(size, size, size), mat);
      mesh.position.copy(pos);
      scene.add(mesh);
      particles.push({ mesh, vel: vel.clone(), life, maxLife: life });
    }

    function spawnExplosion(pos, scale = 1) {
      sfx.playExplosion();
      // Onda de choque esférica expansiva
      const sw = new THREE.Mesh(
        new THREE.SphereGeometry(1, 14, 14),
        new THREE.MeshBasicMaterial({ color: 0xfef08a, transparent: true, opacity: 0.7, wireframe: false })
      );
      sw.position.copy(pos);
      scene.add(sw);
      shockwaves.push({ mesh: sw, life: 0.32, maxLife: 0.32, maxScale: 10.5 * scale });

      // Núcleo incandescente rápido
      spawnParticle(pos, new THREE.Vector3(0, 2.5, 0), 0xfff7ed, 2.4 * scale, 0.16);

      for (let i = 0; i < 32; i++) {
        const isSmoke = i >= 18;
        const vel = new THREE.Vector3(
          (Math.random() - 0.5) * (isSmoke ? 12 : 30) * scale,
          (Math.random() * (isSmoke ? 14 : 20) + (isSmoke ? 4 : 6)) * scale,
          (Math.random() - 0.5) * (isSmoke ? 12 : 30) * scale
        );
        const col = isSmoke
          ? (i % 2 === 0 ? 0x1e293b : 0x475569)
          : (i % 3 === 0 ? 0xfef08a : (i % 3 === 1 ? 0xf97316 : 0xdc2626));
        spawnParticle(
          pos,
          vel,
          col,
          (isSmoke ? 1.8 + Math.random() * 1.9 : 0.45 + Math.random() * 0.7) * scale,
          isSmoke ? 0.85 + Math.random() * 0.65 : 0.35 + Math.random() * 0.3
        );
      }
    }

    function shootRPG() {
      if (gameState !== 'playing' || player.reloadTimer > 0) return;

      player.reloadTimer = player.reloadDuration;
      rpgRecoil = 0.28;
      muzzleFlashTimer = 0.08;
      sfx.playRocketLaunch();

      const dir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion).normalize();
      const right = new THREE.Vector3(1, 0, 0).applyQuaternion(camera.quaternion).normalize();
      const up = new THREE.Vector3(0, 1, 0).applyQuaternion(camera.quaternion).normalize();

      const spawnPos = camera.position.clone()
        .addScaledVector(dir, 1.4)
        .addScaledVector(right, 0.25)
        .addScaledVector(up, -0.18);

      const g = new THREE.Group();
      const body = new THREE.Mesh(
        new THREE.CylinderGeometry(0.16, 0.2, 1.25, 8),
        new THREE.MeshBasicMaterial({ color: 0xf97316 })
      );
      body.rotation.x = Math.PI / 2;
      g.add(body);
      const glow = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 8, 8),
        new THREE.MeshBasicMaterial({ color: 0xfef08a })
      );
      glow.position.z = -0.65;
      g.add(glow);
      g.position.copy(spawnPos);
      g.lookAt(spawnPos.clone().add(dir));
      scene.add(g);

      rockets.push({
        mesh: g,
        pos: spawnPos,
        vel: dir.multiplyScalar(78),
        life: 5.0
      });
    }

    // =========================================================================
    // 9. CONTROLES (TECLADO + MOUSE FPS / ARRASTAR)
    // =========================================================================
    const keys = { w: false, a: false, s: false, d: false, space: false, shift: false };
    let isPointerLocked = false;
    let isDragging = false;
    let lastMouseX = 0, lastMouseY = 0;

    // Touch para girar a câmera arrastando na tela
    let lookTouchId = null;
    let lastTouchX = 0, lastTouchY = 0;

    window.addEventListener('keydown', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'w' || e.key === 'ArrowUp') keys.w = true;
      if (k === 's' || e.key === 'ArrowDown') keys.s = true;
      if (k === 'a' || e.key === 'ArrowLeft') keys.a = true;
      if (k === 'd' || e.key === 'ArrowRight') keys.d = true;
      if (e.code === 'Space') { keys.space = true; e.preventDefault(); }
      if (e.key === 'Shift') keys.shift = true;
      if (k === 'f' || e.key === 'Enter') shootRPG();
      if (k === 'r' && gameState === 'playing' && selectedRole === 'insurgent') resetInsurgentPlayer();
      if (k === 'r' && gameState === 'gameover') startGame();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'w' || e.key === 'ArrowUp') keys.w = false;
      if (k === 's' || e.key === 'ArrowDown') keys.s = false;
      if (k === 'a' || e.key === 'ArrowLeft') keys.a = false;
      if (k === 'd' || e.key === 'ArrowRight') keys.d = false;
      if (e.code === 'Space') keys.space = false;
      if (e.key === 'Shift') keys.shift = false;
    });

    window.addEventListener('blur', () => {
      keys.w = keys.a = keys.s = keys.d = keys.space = keys.shift = false;
      isDragging = false;
      lookTouchId = null;
    });

    // Mira por toque arrastando no canvas
    renderer.domElement.addEventListener('touchstart', (e) => {
      if (gameState !== 'playing') return;
      if (lookTouchId === null && e.changedTouches.length > 0) {
        const t = e.changedTouches[0];
        lookTouchId = t.identifier;
        lastTouchX = t.clientX;
        lastTouchY = t.clientY;
      }
    }, { passive: true });

    renderer.domElement.addEventListener('touchmove', (e) => {
      if (gameState !== 'playing' || lookTouchId === null) return;
      for (const t of e.changedTouches) {
        if (t.identifier === lookTouchId) {
          const dx = t.clientX - lastTouchX;
          const dy = t.clientY - lastTouchY;
          lastTouchX = t.clientX;
          lastTouchY = t.clientY;
          const touchSens = 0.0045;
          player.yaw -= dx * touchSens;
          player.pitch = THREE.MathUtils.clamp(player.pitch - dy * touchSens, -1.25, 1.15);
          break;
        }
      }
    }, { passive: true });

    window.addEventListener('touchend', (e) => {
      for (const t of e.changedTouches) {
        if (t.identifier === lookTouchId) lookTouchId = null;
      }
    });

    document.addEventListener('pointerlockchange', () => {
      isPointerLocked = document.pointerLockElement === renderer.domElement;
      const hint = document.getElementById('lock-hint');
      if (hint) hint.classList.toggle('hidden', isPointerLocked);
    });

    renderer.domElement.addEventListener('mousedown', (e) => {
      if (gameState !== 'playing') return;
      if (e.button === 0) {
        if (!isPointerLocked) {
          renderer.domElement.requestPointerLock?.();
          isDragging = true;
          lastMouseX = e.clientX;
          lastMouseY = e.clientY;
        }
        shootRPG();
      }
    });

    window.addEventListener('mouseup', () => { isDragging = false; });

    window.addEventListener('mousemove', (e) => {
      if (gameState !== 'playing') return;
      const sens = 0.0020;
      if (isPointerLocked) {
        player.yaw -= e.movementX * sens;
        player.pitch = THREE.MathUtils.clamp(player.pitch - e.movementY * sens, -1.25, 1.15);
      } else if (isDragging) {
        const dx = e.clientX - lastMouseX;
        const dy = e.clientY - lastMouseY;
        lastMouseX = e.clientX;
        lastMouseY = e.clientY;
        player.yaw -= dx * sens * 1.5;
        player.pitch = THREE.MathUtils.clamp(player.pitch - dy * sens * 1.5, -1.25, 1.15);
      }
    });

    // =========================================================================
    // 10. ESTADO DO JOGO & UI
    // =========================================================================
    let gameState = 'menu'; // menu | playing | waveclear | gameover
    let selectedRole = 'rpg'; // 'rpg' | 'insurgent'
    let wave = 1;
    let score = 0;
    let screenShake = 0;

    const hudEl = document.getElementById('hud');
    const crosshairWrap = document.getElementById('crosshair-wrap');
    const startScreen = document.getElementById('start-screen');
    const waveScreen = document.getElementById('wave-screen');
    const gameOverScreen = document.getElementById('gameover-screen');
    const dmgVig = document.getElementById('damage-vignette');

    const roleButtons = document.querySelectorAll('.role-card');
    const controlsPreview = document.getElementById('controls-preview');
    const btnPlay = document.getElementById('btn-play');

    function setSelectedRole(role) {
      selectedRole = role;
      roleButtons.forEach(btn => {
        const active = btn.dataset.role === role;
        btn.classList.toggle('border-amber-400', active && role === 'rpg');
        btn.classList.toggle('ring-2', active);
        btn.classList.toggle('ring-amber-400/30', active && role === 'rpg');
        btn.classList.toggle('border-sky-400', active && role === 'insurgent');
        btn.classList.toggle('ring-sky-400/30', active && role === 'insurgent');
        btn.classList.toggle('border-white/15', !active);
        btn.classList.toggle('bg-slate-800/90', active);
        btn.classList.toggle('bg-slate-800/60', !active);
      });

      if (role === 'rpg') {
        controlsPreview.innerHTML = `
          <div><strong class="text-amber-300">WASD / Setas</strong> — Andar</div>
          <div><strong class="text-white">ESPAÇO</strong> — Pular</div>
          <div><strong class="text-sky-300">Mouse</strong> — Mirar (FPS)</div>
          <div><strong class="text-red-300">Clique / F / Enter</strong> — Atirar</div>
        `;
        btnPlay.textContent = 'JOGAR COMO RPG';
      } else {
        controlsPreview.innerHTML = `
          <div><strong class="text-amber-300">WASD / Setas</strong> — Dirigir</div>
          <div><strong class="text-sky-300">SHIFT</strong> — Nitro Boost</div>
          <div><strong class="text-white">ESPAÇO</strong> — Freio de Mão</div>
          <div><strong class="text-red-300">R</strong> — Resetar Veículo</div>
        `;
        btnPlay.textContent = 'JOGAR COMO INSURGENT';
      }
    }

    roleButtons.forEach(btn => {
      btn.addEventListener('click', () => setSelectedRole(btn.dataset.role));
    });
    setSelectedRole('rpg');

    // Grupo do blindado Insurgent (usado quando o jogador escolhe 'insurgent' ou quando a IA controla)
    const insurgentPlayerMesh = createInsurgentMesh();
    insurgentPlayerMesh.group.visible = false;
    scene.add(insurgentPlayerMesh.group);

    let rpgBots = []; // Bots RPG no topo do contêiner (quando o jogador escolhe 'insurgent')

    function clearRpgBots() {
      rpgBots.forEach(b => {
        scene.remove(b.mesh);
        scene.remove(b.laser);
      });
      rpgBots = [];
    }

    function spawnWaveRpgBots(waveNum) {
      clearRpgBots();
      const count = Math.min(3 + waveNum * 2, 10);
      for (let i = 0; i < count; i++) {
        const bx = (Math.random() - 0.5) * (CONT_W - 6);
        const bz = (Math.random() - 0.5) * (CONT_D - 4);
        const g = new THREE.Group();
        const body = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.4, 0.7), new THREE.MeshStandardMaterial({ color: 0xef4444 }));
        body.position.y = 1.4;
        body.castShadow = true;
        g.add(body);
        const head = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.7, 0.7), new THREE.MeshStandardMaterial({ color: 0xfde68a }));
        head.position.y = 2.45;
        g.add(head);
        const tube = new THREE.Mesh(new THREE.CylinderGeometry(0.16, 0.16, 2.2, 8), new THREE.MeshStandardMaterial({ color: 0x1e293b }));
        tube.rotation.x = Math.PI / 2;
        tube.position.set(0.65, 1.9, 0.5);
        g.add(tube);
        g.position.set(bx, CONT_TOP, bz);
        scene.add(g);

        const laserGeo = new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(), new THREE.Vector3(0, 0, 1)]);
        const laser = new THREE.Line(laserGeo, new THREE.LineBasicMaterial({ color: 0xff2222, transparent: true, opacity: 0.65 }));
        laser.visible = false;
        scene.add(laser);

        rpgBots.push({
          mesh: g,
          laser,
          pos: new THREE.Vector3(bx, CONT_TOP, bz),
          vel: new THREE.Vector3(),
          rotVel: new THREE.Vector3(),
          knocked: false,
          alive: true,
          fireCooldown: Math.max(1.5, 3.6 - waveNum * 0.25) + Math.random() * 1.8
        });
      }
    }

    const insurgentState = {
      pos: new THREE.Vector3(0, 0.2, 72),
      vel: new THREE.Vector3(),
      yaw: Math.PI,
      pitch: 0,
      roll: 0,
      grounded: true,
      nitro: 100
    };

    function resetInsurgentPlayer() {
      insurgentState.pos.set(0, 1.2, 72);
      insurgentState.vel.set(0, 0, 0);
      insurgentState.yaw = Math.PI;
      insurgentState.pitch = 0;
      insurgentState.roll = 0;
      insurgentState.grounded = false;
      insurgentState.nitro = 100;
    }

    function showToast(text, colorClass = 'bg-amber-500 text-slate-950') {
      const feed = document.getElementById('kill-feed');
      const div = document.createElement('div');
      div.className = `kill-toast absolute left-1/2 -translate-x-1/2 whitespace-nowrap px-4 py-1.5 rounded-full font-military text-lg shadow-xl border-2 border-yellow-200 ${colorClass}`;
      div.textContent = text;
      feed.appendChild(div);
      setTimeout(() => div.remove(), 1450);
    }

    function updateHUD() {
      document.getElementById('hud-wave').textContent = wave;
      document.getElementById('hud-score').textContent = score;
      const aliveCount = insurgents.filter(i => i.alive).length;
      document.getElementById('hud-enemies').textContent = aliveCount;

      const hpPct = Math.max(0, Math.round((player.hp / player.maxHp) * 100));
      document.getElementById('hud-hp-text').textContent = hpPct + '%';
      const hpBar = document.getElementById('hud-hp-bar');
      hpBar.style.width = hpPct + '%';
      hpBar.className = hpPct > 45
        ? 'h-full bg-gradient-to-r from-emerald-500 to-lime-400 transition-all duration-150'
        : 'h-full bg-gradient-to-r from-red-600 to-amber-500 transition-all duration-150';

      const reloadRatio = 1 - Math.max(0, player.reloadTimer / player.reloadDuration);
      document.getElementById('hud-reload-bar').style.width = (reloadRatio * 100) + '%';
      document.getElementById('hud-reload-text').textContent = player.reloadTimer <= 0 ? 'PRONTO' : 'RECARREGANDO';
      const circle = document.getElementById('reload-circle');
      circle.setAttribute('stroke-dashoffset', (150.8 * (1 - reloadRatio)).toFixed(1));
      circle.setAttribute('stroke', player.reloadTimer <= 0 ? '#38bdf8' : '#f59e0b');
    }

    function startGame() {
      sfx.init();
      wave = 1; score = 0;
      player.hp = player.maxHp;
      resetPlayer();
      resetInsurgentPlayer();
      clearRpgBots();

      // Limpa insurgents IA anteriores
      insurgents.forEach(ins => { scene.remove(ins.mesh); ins.hpBar.wrap.remove(); });
      insurgents = [];

      if (selectedRole === 'rpg') {
        insurgentPlayerMesh.group.visible = false;
        rpgGroup.visible = true;
        crosshairWrap.classList.remove('hidden');
        spawnWaveInsurgents(wave);
        renderer.domElement.requestPointerLock?.();
      } else {
        rpgGroup.visible = false;
        crosshairWrap.classList.add('hidden');
        insurgentPlayerMesh.group.visible = true;
        spawnWaveRpgBots(wave);
        document.exitPointerLock?.();
      }

      gameState = 'playing';
      startScreen.classList.add('hidden');
      waveScreen.classList.add('hidden');
      gameOverScreen.classList.add('hidden');
      hudEl.classList.remove('hidden');
      updateHUD();
    }

    function nextWave() {
      wave++;
      player.hp = Math.min(player.maxHp, player.hp + 40);
      resetPlayer();
      resetInsurgentPlayer();
      if (selectedRole === 'rpg') {
        spawnWaveInsurgents(wave);
        renderer.domElement.requestPointerLock?.();
      } else {
        spawnWaveRpgBots(wave);
      }
      gameState = 'playing';
      waveScreen.classList.add('hidden');
      updateHUD();
    }

    function triggerGameOver(title) {
      gameState = 'gameover';
      document.exitPointerLock?.();
      document.getElementById('gameover-title').textContent = title;
      document.getElementById('gameover-stats').textContent = `Você chegou na Onda ${wave} com ${score} pontos.`;
      gameOverScreen.classList.remove('hidden');
      crosshairWrap.classList.add('hidden');
    }

    document.getElementById('btn-play').addEventListener('click', startGame);
    document.getElementById('btn-next-wave').addEventListener('click', nextWave);
    document.getElementById('btn-restart').addEventListener('click', startGame);

    // =========================================================================
    // 11. ALTURA DO CHÃO, RAMPAS E CONTÊINER
    // =========================================================================
    function getGroundHeightAt(x, z, currentY) {
      let bestY = -999;

      if (Math.abs(x) <= ARENA_HALF && Math.abs(z) <= ARENA_HALF) {
        bestY = 0;
      }

      for (const r of ramps) {
        const dx = x - r.x;
        const dz = z - r.z;
        const localAlong = dx * r.dirX + dz * r.dirZ;
        const localAcross = -dx * r.dirZ + dz * r.dirX;
        if (Math.abs(localAcross) <= r.width / 2 && Math.abs(localAlong) <= r.length / 2) {
          const t = (localAlong + r.length / 2) / r.length;
          const rampY = t * r.height;
          if (currentY >= rampY - 2.8 && rampY > bestY) {
            bestY = rampY;
          }
        }
      }

      if (Math.abs(x) <= CONT_W / 2 + 0.9 && Math.abs(z) <= CONT_D / 2 + 0.9) {
        if (currentY >= CONT_TOP - 1.5 && CONT_TOP > bestY) {
          bestY = CONT_TOP;
        }
      }

      return bestY;
    }

    // =========================================================================
    // 12. ATUALIZAÇÃO DO JOGADOR E DA ARMA
    // =========================================================================
    function updatePlayer(dt) {
      if (player.reloadTimer > 0) {
        player.reloadTimer = Math.max(0, player.reloadTimer - dt);
      }

      // Movimento horizontal relativo à câmera
      const forward = new THREE.Vector3(-Math.sin(player.yaw), 0, -Math.cos(player.yaw));
      const right = new THREE.Vector3(Math.cos(player.yaw), 0, -Math.sin(player.yaw));
      const move = new THREE.Vector3();
      if (keys.w) move.add(forward);
      if (keys.s) move.sub(forward);
      if (keys.d) move.add(right);
      if (keys.a) move.sub(right);
      const isMoving = move.lengthSq() > 0.01;
      if (isMoving) move.normalize();

      const moveSpeed = 12;
      if (player.grounded) {
        player.vel.x = THREE.MathUtils.lerp(player.vel.x, move.x * moveSpeed, dt * 12);
        player.vel.z = THREE.MathUtils.lerp(player.vel.z, move.z * moveSpeed, dt * 12);
        if (keys.space) {
          player.vel.y = 11.5;
          player.grounded = false;
        }
      } else {
        player.vel.x += move.x * 10 * dt;
        player.vel.z += move.z * 10 * dt;
      }

      // Gravidade
      player.vel.y -= 28 * dt;
      player.pos.addScaledVector(player.vel, dt);

      // Checar chão (pés do jogador = pos.y - eyeHeight)
      const feetY = player.pos.y - player.eyeHeight;
      const gHeight = getGroundHeightAt(player.pos.x, player.pos.z, feetY);
      if (feetY <= gHeight) {
        player.pos.y = gHeight + player.eyeHeight;
        if (player.vel.y < -18) {
          player.hp -= 12;
          sfx.playDamage();
          dmgVig.style.opacity = '0.7';
          setTimeout(() => { dmgVig.style.opacity = '0'; }, 150);
        }
        player.vel.y = 0;
        player.grounded = true;
      } else {
        player.grounded = false;
      }

      // Se cair para fora do contêiner flutuante central, morre imediatamente!
      if (feetY < CONT_TOP - 2.0) {
        player.hp = 0;
        updateHUD();
        sfx.playFallDeath();
        dmgVig.style.opacity = '0.95';
        setTimeout(() => { dmgVig.style.opacity = '0'; }, 300);
        triggerGameOver('VOCÊ CAIU DO CONTÊINER!');
        return;
      }

      // Atualizar câmera em primeira pessoa
      camera.position.copy(player.pos);
      if (screenShake > 0.01) {
        camera.position.x += (Math.random() - 0.5) * screenShake;
        camera.position.y += (Math.random() - 0.5) * screenShake;
        screenShake *= Math.pow(0.84, dt * 60);
      }
      camera.rotation.order = 'YXZ';
      camera.rotation.y = player.yaw;
      camera.rotation.x = player.pitch;

      // Animação da RPG (bob ao andar + recuo ao atirar)
      if (isMoving && player.grounded) bobTime += dt * 10;
      else bobTime += dt * 1.5;

      rpgRecoil = THREE.MathUtils.lerp(rpgRecoil, 0, dt * 9);
      rpgGroup.position.set(
        RPG_BASE_POS.x + Math.cos(bobTime * 0.5) * (isMoving ? 0.018 : 0.004),
        RPG_BASE_POS.y + Math.abs(Math.sin(bobTime)) * (isMoving ? 0.022 : 0.005),
        RPG_BASE_POS.z + rpgRecoil
      );
      rpgGroup.rotation.x = rpgRecoil * 0.45;
      warheadGroup.visible = player.reloadTimer <= 0.15;

      if (muzzleFlashTimer > 0) {
        muzzleFlashTimer -= dt;
        muzzleFlash.material.opacity = Math.max(0, muzzleFlashTimer / 0.08);
        muzzleFlash.scale.setScalar(1 + (1 - muzzleFlashTimer / 0.08) * 1.4);
      } else {
        muzzleFlash.material.opacity = 0;
      }
    }

    // =========================================================================
    // 13. ATUALIZAÇÃO DA IA DOS INSURGENTS
    // =========================================================================
    function updateInsurgents(dt) {
      let aliveCount = 0;

      for (const ins of insurgents) {
        if (!ins.alive) continue;
        aliveCount++;

        const r = ramps[ins.rampIdx];
        const forward = new THREE.Vector3(Math.sin(ins.yaw), 0, Math.cos(ins.yaw));
        const right = new THREE.Vector3(Math.cos(ins.yaw), 0, -Math.sin(ins.yaw));
        const horizSpd = Math.hypot(ins.vel.x, ins.vel.z);

        // Atualizar stun (após explosão de RPG)
        if (ins.stunTimer > 0) {
          ins.stunTimer -= dt;
        }

        // Lógica de IA quando no chão e não atordoado
        if (ins.grounded && ins.stunTimer <= 0) {
          const speedBoost = 1 + (wave - 1) * 0.1;
          let targetX = r.x;
          let targetZ = r.z;

          if (ins.aiState === 'approach') {
            // Ponto de alinhamento atrás da base da rampa para pegar embalo
            targetX = r.x - r.dirX * (r.length / 2 + 26);
            targetZ = r.z - r.dirZ * (r.length / 2 + 26);
            const distToApproach = Math.hypot(ins.pos.x - targetX, ins.pos.z - targetZ);
            if (distToApproach < 12) {
              ins.aiState = 'charge';
              ins.aiTimer = 0;
              ins.nitroTimer = 1.6;
              if (ins.hornCooldown <= 0) {
                sfx.playHorn();
                ins.hornCooldown = 5 + Math.random() * 4;
              }
            }
          } else if (ins.aiState === 'charge') {
            // Acelera direto para o centro do contêiner passando pela rampa
            targetX = 0;
            targetZ = 0;
            ins.aiTimer += dt;
            if (ins.aiTimer > 4.5 && ins.pos.y < 1.5) {
              // Se demorou demais ou errou, escolhe outra rampa
              ins.rampIdx = (ins.rampIdx + 1 + Math.floor(Math.random() * 3)) % ramps.length;
              ins.aiState = 'approach';
            }
          }

          ins.hornCooldown -= dt;

          // Direção desejada
          const toTargetX = targetX - ins.pos.x;
          const toTargetZ = targetZ - ins.pos.z;
          const desiredYaw = Math.atan2(toTargetX, toTargetZ);
          let diff = desiredYaw - ins.yaw;
          while (diff > Math.PI) diff -= Math.PI * 2;
          while (diff < -Math.PI) diff += Math.PI * 2;

          const turnRate = ins.aiState === 'charge' ? 3.2 : 2.6;
          ins.yaw += THREE.MathUtils.clamp(diff, -turnRate * dt, turnRate * dt);

          const isNitro = ins.nitroTimer > 0 && ins.aiState === 'charge';
          if (ins.nitroTimer > 0) ins.nitroTimer -= dt;

          const accel = (isNitro ? 52 : (ins.aiState === 'charge' ? 40 : 28)) * speedBoost;
          ins.vel.addScaledVector(forward, accel * dt);

          if (isNitro) {
            const exhaust = ins.pos.clone().addScaledVector(forward, -2.9).add(new THREE.Vector3(0, 0.9, 0));
            spawnParticle(exhaust, forward.clone().multiplyScalar(-12), 0x38bdf8, 0.45, 0.22);
          }

          // Aderência lateral e arrasto
          const latSpd = ins.vel.dot(right);
          ins.vel.addScaledVector(right, -latSpd * 0.25 * 14 * dt);
          ins.vel.x *= Math.pow(0.985, dt * 60);
          ins.vel.z *= Math.pow(0.985, dt * 60);

          const maxSpd = (isNitro ? 54 : 38) * speedBoost;
          if (horizSpd > maxSpd) {
            const s = maxSpd / horizSpd;
            ins.vel.x *= s; ins.vel.z *= s;
          }
        } else if (!ins.grounded) {
          // No ar, após saltar na rampa, volta ao modo approach se errar o contêiner
          if (ins.pos.y < 2.2 && ins.vel.y < 0 && ins.aiState === 'charge') {
            ins.aiState = 'approach';
            ins.rampIdx = (ins.rampIdx + 1 + Math.floor(Math.random() * 2)) % ramps.length;
          }
        }

        // Gravidade
        ins.vel.y -= 28 * dt;
        ins.pos.addScaledVector(ins.vel, dt);

        // Colisão com laterais do contêiner central
        if (ins.pos.y < CONT_TOP - 1.2 && ins.pos.y + 2.5 > CONT_Y_BOTTOM) {
          const halfW = CONT_W / 2 + 1.5;
          const halfD = CONT_D / 2 + 1.5;
          const dx = ins.pos.x;
          const dz = ins.pos.z;
          if (Math.abs(dx) < halfW && Math.abs(dz) < halfD) {
            const ovX = halfW - Math.abs(dx);
            const ovZ = halfD - Math.abs(dz);
            if (ovX < ovZ) {
              ins.pos.x += dx > 0 ? ovX : -ovX;
              ins.vel.x *= -0.45;
            } else {
              ins.pos.z += dz > 0 ? ovZ : -ovZ;
              ins.vel.z *= -0.45;
            }
            ins.aiState = 'approach';
            ins.rampIdx = (ins.rampIdx + 1) % ramps.length;
          }
        }

        // Chão / rampas / topo do contêiner
        const gHeight = getGroundHeightAt(ins.pos.x, ins.pos.z, ins.pos.y);
        if (ins.pos.y <= gHeight) {
          const prevY = ins.pos.y;
          ins.pos.y = gHeight;
          const rampSlope = Math.min(0.42, ramps[ins.rampIdx].height / ramps[ins.rampIdx].length);
          if (ins.grounded && gHeight > prevY + 0.01 && horizSpd > 10) {
            ins.vel.y = Math.max(ins.vel.y, horizSpd * rampSlope * 0.72);
          } else if (ins.vel.y < 0) {
            ins.vel.y = 0;
          }
          ins.grounded = true;
        } else {
          ins.grounded = false;
        }

        ins.pitch = THREE.MathUtils.lerp(
          ins.pitch,
          ins.grounded ? 0 : THREE.MathUtils.clamp(-ins.vel.y * 0.025, -0.4, 0.4),
          dt * 8
        );
        ins.mesh.position.copy(ins.pos);
        ins.mesh.rotation.order = 'YXZ';
        ins.mesh.rotation.y = ins.yaw;
        ins.mesh.rotation.x = ins.pitch;
        ins.mesh.rotation.z = ins.roll;
        ins.wheels.forEach(w => { w.rotation.x += horizSpd * dt * 1.4; });

        // Atualizar barra de vida na tela
        const proj = ins.pos.clone().add(new THREE.Vector3(0, 4.2, 0)).project(camera);
        if (proj.z < 1) {
          const sx = (proj.x * 0.5 + 0.5) * window.innerWidth;
          const sy = (-proj.y * 0.5 + 0.5) * window.innerHeight;
          ins.hpBar.wrap.style.left = `${sx}px`;
          ins.hpBar.wrap.style.top = `${sy}px`;
          ins.hpBar.wrap.classList.remove('hidden');
          ins.hpBar.fill.style.width = `${Math.max(0, (ins.hp / ins.maxHp) * 100)}%`;
        } else {
          ins.hpBar.wrap.classList.add('hidden');
        }
      }

      if (aliveCount === 0 && gameState === 'playing') {
        gameState = 'waveclear';
        document.exitPointerLock?.();
        document.getElementById('wave-title').textContent = `ONDA ${wave} CONCLUÍDA`;
        waveScreen.classList.remove('hidden');
        crosshairWrap.classList.add('hidden');
      }
    }

    function updateInsurgentPlayer(dt) {
      const forward = new THREE.Vector3(Math.sin(insurgentState.yaw), 0, Math.cos(insurgentState.yaw));
      const right = new THREE.Vector3(Math.cos(insurgentState.yaw), 0, -Math.sin(insurgentState.yaw));
      const fwdSpd = insurgentState.vel.dot(forward);
      const latSpd = insurgentState.vel.dot(right);
      const isNitro = keys.shift && insurgentState.nitro > 1 && (keys.w || fwdSpd > 4);

      if (isNitro) {
        insurgentState.nitro = Math.max(0, insurgentState.nitro - 28 * dt);
        spawnParticle(insurgentState.pos.clone().addScaledVector(forward, -2.9).add(new THREE.Vector3(0, 0.9, 0)), forward.clone().multiplyScalar(-12), 0x38bdf8, 0.45, 0.25);
      } else {
        insurgentState.nitro = Math.min(100, insurgentState.nitro + 12 * dt);
      }

      if (insurgentState.grounded) {
        const accel = (keys.w ? 36 : (keys.s ? -24 : 0)) + (isNitro ? 28 : 0);
        insurgentState.vel.addScaledVector(forward, accel * dt);
        const steer = (keys.a ? 1 : 0) - (keys.d ? 1 : 0);
        const sf = Math.min(Math.abs(fwdSpd) / 10, 1);
        const dirSign = fwdSpd >= -1 ? 1 : -1;
        insurgentState.yaw += steer * (keys.space ? 3.1 : 2.15) * sf * dirSign * dt;
        insurgentState.vel.addScaledVector(right, -latSpd * (keys.space ? 0.08 : 0.22) * 14 * dt);
        insurgentState.vel.x *= Math.pow(keys.space ? 0.96 : 0.985, dt * 60);
        insurgentState.vel.z *= Math.pow(keys.space ? 0.96 : 0.985, dt * 60);
        insurgentState.roll = THREE.MathUtils.lerp(insurgentState.roll, steer * sf * 0.08, dt * 10);
      } else {
        insurgentState.yaw += ((keys.a ? 1 : 0) - (keys.d ? 1 : 0)) * 0.7 * dt;
        insurgentState.roll = THREE.MathUtils.lerp(insurgentState.roll, 0, dt * 4);
      }

      insurgentState.vel.y -= 28 * dt;
      const horizSpd = Math.hypot(insurgentState.vel.x, insurgentState.vel.z);
      const maxSpd = isNitro ? 58 : 40;
      if (horizSpd > maxSpd) {
        const s = maxSpd / horizSpd;
        insurgentState.vel.x *= s; insurgentState.vel.z *= s;
      }

      insurgentState.pos.addScaledVector(insurgentState.vel, dt);
      const gHeight = getGroundHeightAt(insurgentState.pos.x, insurgentState.pos.z, insurgentState.pos.y);
      if (insurgentState.pos.y <= gHeight) {
        const prevY = insurgentState.pos.y;
        insurgentState.pos.y = gHeight;
        const activeRamp = ramps.find(r => {
          const dx = insurgentState.pos.x - r.x;
          const dz = insurgentState.pos.z - r.z;
          const localAlong = dx * r.dirX + dz * r.dirZ;
          const localAcross = -dx * r.dirZ + dz * r.dirX;
          return Math.abs(localAcross) <= r.width / 2 && Math.abs(localAlong) <= r.length / 2;
        });
        const rampSlope = activeRamp ? Math.min(0.42, activeRamp.height / activeRamp.length) : 0.25;
        if (insurgentState.grounded && gHeight > prevY + 0.01 && horizSpd > 10) {
          insurgentState.vel.y = Math.max(insurgentState.vel.y, horizSpd * rampSlope * 0.68);
        } else if (insurgentState.vel.y < 0) {
          insurgentState.vel.y = 0;
        }
        insurgentState.grounded = true;
      } else {
        insurgentState.grounded = false;
      }

      insurgentState.pitch = THREE.MathUtils.lerp(insurgentState.pitch, insurgentState.grounded ? 0 : THREE.MathUtils.clamp(-insurgentState.vel.y * 0.025, -0.4, 0.4), dt * 8);
      insurgentPlayerMesh.group.position.copy(insurgentState.pos);
      insurgentPlayerMesh.group.rotation.order = 'YXZ';
      insurgentPlayerMesh.group.rotation.y = insurgentState.yaw;
      insurgentPlayerMesh.group.rotation.x = insurgentState.pitch;
      insurgentPlayerMesh.group.rotation.z = insurgentState.roll;
      insurgentPlayerMesh.wheels.forEach(w => { w.rotation.x += fwdSpd * dt * 1.4; });

      // Câmera em terceira pessoa atrás do Insurgent
      const desiredCam = new THREE.Vector3(
        insurgentState.pos.x - Math.sin(insurgentState.yaw) * 14.5,
        insurgentState.pos.y + 7.2,
        insurgentState.pos.z - Math.cos(insurgentState.yaw) * 14.5
      );
      camera.position.lerp(desiredCam, 1 - Math.exp(-8 * dt));
      camera.lookAt(insurgentState.pos.x, insurgentState.pos.y + 2.0, insurgentState.pos.z);

      if (insurgentState.pos.y < -30) {
        triggerGameOver('CAIU DA ARENA!');
      }
    }

    function updateRpgBots(dt) {
      let alive = 0;
      for (const b of rpgBots) {
        if (!b.alive) continue;
        alive++;

        if (b.knocked) {
          b.vel.y -= 24 * dt;
          b.pos.addScaledVector(b.vel, dt);
          b.mesh.position.copy(b.pos);
          b.mesh.rotation.x += b.rotVel.x * dt;
          b.mesh.rotation.y += b.rotVel.y * dt;
          b.mesh.rotation.z += b.rotVel.z * dt;
          b.laser.visible = false;
          if (b.pos.y < -18) {
            b.alive = false;
            scene.remove(b.mesh);
            scene.remove(b.laser);
            score += 250;
            sfx.playVictory();
            showToast('RPG DERRUBADO! +250');
            updateHUD();
          }
          continue;
        }

        b.mesh.lookAt(insurgentState.pos.x, b.pos.y, insurgentState.pos.z);
        if (b.pos.distanceTo(insurgentState.pos) < 4.4) {
          b.knocked = true;
          const push = b.pos.clone().sub(insurgentState.pos).normalize();
          const spd = Math.max(24, Math.hypot(insurgentState.vel.x, insurgentState.vel.z) * 1.45);
          b.vel.set(push.x * spd, 16 + Math.random() * 6, push.z * spd);
          b.rotVel.set(8, 12, 9);
          screenShake = Math.max(screenShake, 0.55);
          sfx.playDamage();
          spawnExplosion(b.pos.clone().add(new THREE.Vector3(0, 1.2, 0)), 0.45);
          continue;
        }

        b.fireCooldown -= dt;
        if (b.fireCooldown <= 0.75 && b.fireCooldown > 0) {
          b.laser.visible = true;
          const pts = b.laser.geometry.attributes.position.array;
          pts[0] = b.pos.x; pts[1] = b.pos.y + 2.0; pts[2] = b.pos.z;
          pts[3] = insurgentState.pos.x; pts[4] = insurgentState.pos.y + 1.2; pts[5] = insurgentState.pos.z;
          b.laser.geometry.attributes.position.needsUpdate = true;
        } else {
          b.laser.visible = false;
        }

        if (b.fireCooldown <= 0) {
          const start = b.pos.clone().add(new THREE.Vector3(0, 2.0, 0));
          const dir = insurgentState.pos.clone().add(new THREE.Vector3(0, 1.2, 0)).sub(start).normalize();
          const g = new THREE.Group();
          const body = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.22, 1.2, 8), new THREE.MeshBasicMaterial({ color: 0xf97316 }));
          body.rotation.x = Math.PI / 2;
          g.add(body);
          g.position.copy(start);
          g.lookAt(start.clone().add(dir));
          scene.add(g);
          rockets.push({ mesh: g, pos: start, vel: dir.multiplyScalar(34 + wave * 2.2), life: 4.5, fromEnemyBot: true });
          sfx.playRocketLaunch();
          b.fireCooldown = Math.max(1.8, 4.2 - wave * 0.25) + Math.random() * 1.8;
        }
      }

      if (alive === 0 && gameState === 'playing') {
        gameState = 'waveclear';
        document.getElementById('wave-title').textContent = `ONDA ${wave} CONCLUÍDA`;
        waveScreen.classList.remove('hidden');
      }
    }

    // =========================================================================
    // 14. FOGUETES E EFEITOS
    // =========================================================================
    function updateRockets(dt) {
      for (let i = rockets.length - 1; i >= 0; i--) {
        const r = rockets[i];
        r.life -= dt;
        r.pos.addScaledVector(r.vel, dt);
        r.mesh.position.copy(r.pos);

        if (Math.random() < 0.7) {
          spawnParticle(r.pos, new THREE.Vector3((Math.random() - 0.5) * 2, 1, (Math.random() - 0.5) * 2), 0xe2e8f0, 0.42, 0.28);
        }

        const gHeight = getGroundHeightAt(r.pos.x, r.pos.z, r.pos.y);
        let hit = r.life <= 0 || r.pos.y <= gHeight + 0.3;

        if (!hit && !r.fromEnemyBot) {
          for (const ins of insurgents) {
            if (!ins.alive) continue;
            if (r.pos.distanceTo(ins.pos.clone().add(new THREE.Vector3(0, 1.8, 0))) < 3.6) {
              hit = true;
              break;
            }
          }
        } else if (!hit && r.fromEnemyBot) {
          const targetPos = selectedRole === 'rpg' ? player.pos : insurgentState.pos;
          if (r.pos.distanceTo(targetPos) < 3.2) {
            hit = true;
          }
        }

        if (hit) {
          spawnExplosion(r.pos, 0.85);
          screenShake = Math.max(screenShake, 0.45);

          if (!r.fromEnemyBot) {
            // Dano em área reduzido do RPG do jogador
            const blastRadius = 8.5;
            for (const ins of insurgents) {
              if (!ins.alive) continue;
              const dist = r.pos.distanceTo(ins.pos.clone().add(new THREE.Vector3(0, 1.6, 0)));
              if (dist <= blastRadius) {
                const factor = 1 - dist / blastRadius;
                const dmg = Math.round(12 + factor * 28);
                ins.hp -= dmg;
                ins.stunTimer = 0.65;
                const push = ins.pos.clone().sub(r.pos).setY(0).normalize();
                ins.vel.add(new THREE.Vector3(push.x * 16 * factor, 8 * factor, push.z * 16 * factor));
                if (ins.hp <= 0) {
                  ins.alive = false;
                  scene.remove(ins.mesh);
                  ins.hpBar.wrap.remove();
                  spawnExplosion(ins.pos.clone().add(new THREE.Vector3(0, 1.5, 0)), 1.35);
                  score += 300;
                  sfx.playVictory();
                  showToast('INSURGENT DESTRUÍDO! +300');
                }
              }
            }
          } else if (selectedRole === 'insurgent') {
            const dist = r.pos.distanceTo(insurgentState.pos.clone().add(new THREE.Vector3(0, 1.3, 0)));
            if (dist < 6.5) {
              player.hp -= dist < 3.8 ? 16 : 8;
              sfx.playDamage();
              dmgVig.style.opacity = '0.9';
              setTimeout(() => { dmgVig.style.opacity = '0'; }, 160);
              if (player.hp <= 0) {
                player.hp = 0;
                triggerGameOver('BLINDAGEM DESTRUÍDA!');
              }
            }
          }

          scene.remove(r.mesh);
          rockets.splice(i, 1);
        }
      }
    }

    function updateEffects(dt) {
      for (let i = particles.length - 1; i >= 0; i--) {
        const p = particles[i];
        p.life -= dt;
        if (p.life <= 0) {
          scene.remove(p.mesh);
          particles.splice(i, 1);
          continue;
        }
        p.mesh.position.addScaledVector(p.vel, dt);
        p.vel.y -= 10 * dt;
        p.mesh.material.opacity = p.life / p.maxLife;
        p.mesh.scale.setScalar(0.4 + 0.6 * (p.life / p.maxLife));
      }

      for (let i = shockwaves.length - 1; i >= 0; i--) {
        const sw = shockwaves[i];
        sw.life -= dt;
        if (sw.life <= 0) {
          scene.remove(sw.mesh);
          shockwaves.splice(i, 1);
          continue;
        }
        const t = 1 - sw.life / sw.maxLife;
        sw.mesh.scale.setScalar(1 + t * sw.maxScale);
        sw.mesh.material.opacity = (1 - t) * 0.65;
      }
    }

    // =========================================================================
    // 15. LOOP PRINCIPAL
    // =========================================================================
    let lastTime = performance.now();
    let hudTimer = 0;

    function animate() {
      requestAnimationFrame(animate);
      const now = performance.now();
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;

      if (gameState === 'menu') {
        rpgGroup.visible = false;
        insurgentPlayerMesh.group.visible = false;
        const t = now * 0.00022;
        camera.position.set(Math.cos(t) * 90, 32, Math.sin(t) * 90);
        camera.lookAt(0, 8, 0);
      } else if (gameState === 'playing') {
        if (selectedRole === 'rpg') {
          updatePlayer(dt);
          updateInsurgents(dt);
        } else {
          updateInsurgentPlayer(dt);
          updateRpgBots(dt);
        }
        updateRockets(dt);
        hudTimer += dt;
        if (hudTimer >= 0.06) {
          hudTimer = 0;
          updateHUD();
        }
      }

      updateEffects(dt);
      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    window.onload = function () {
      spawnWaveInsurgents(1);
      animate();
    };
  </script>
</body>
</html>
