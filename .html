<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>AUTOFORGE 3D — Photo-to-Drivable-3D Vehicle Studio</title>

  <!-- Tailwind CSS & Inter Font -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Three.js r170 ES Modules via jsDelivr CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
      }
    }
  </script>

  <style>
    :root {
      --ink: #12161a;
      --ink-soft: #4a545e;
      --ink-muted: #76818c;
      --glass: rgba(255, 255, 255, 0.78);
      --glass-strong: rgba(255, 255, 255, 0.90);
      --glass-dark: rgba(15, 20, 26, 0.86);
      --border: rgba(18, 22, 26, 0.10);
      --blue: #38bdf8;
      --orange: #f97316;
    }

    * { box-sizing: border-box; }
    html, body {
      width: 100%;
      height: 100%;
      margin: 0;
      padding: 0;
      overflow: hidden;
      background: #cfd9e2;
      font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: var(--ink);
      user-select: none;
      -webkit-font-smoothing: antialiased;
    }

    /* Fullscreen WebGL Viewport */
    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      cursor: grab;
      touch-action: none;
    }
    #canvas-container:active { cursor: grabbing; }
    #canvas-container.driving { cursor: default; }

    /* Architectural Glassmorphism Panels */
    .glass-panel {
      background: var(--glass);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border);
      box-shadow: 0 14px 38px rgba(15, 23, 34, 0.10);
    }
    .glass-strong {
      background: var(--glass-strong);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border);
      box-shadow: 0 16px 40px rgba(15, 23, 34, 0.13);
    }
    .glass-dark {
      background: var(--glass-dark);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.14);
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.22);
    }

    /* Exploded View Callouts & SVG Leader Lines */
    #callout-overlay {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 8;
    }
    #callout-lines {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
    }
    .part-label {
      position: absolute;
      font-size: 10.5px;
      font-weight: 700;
      letter-spacing: 0.09em;
      text-transform: uppercase;
      color: #f8fafc;
      background: rgba(15, 20, 26, 0.88);
      border: 1px solid rgba(255, 255, 255, 0.18);
      padding: 4px 9px;
      border-radius: 6px;
      white-space: nowrap;
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.22);
      will-change: transform, opacity;
    }

    /* Showroom Panel Slide Transitions in Drive Mode */
    .showroom-left,
    .showroom-right {
      transition: opacity 0.4s ease, transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
    }
    body.drive-mode .showroom-left {
      opacity: 0;
      transform: translateX(-42px);
      pointer-events: none !important;
    }
    body.drive-mode .showroom-right {
      opacity: 0;
      transform: translateX(42px);
      pointer-events: none !important;
    }
    body.drive-mode .showroom-interactive {
      pointer-events: none !important;
    }

    /* Digital Speedometer Entrance */
    .speedo {
      opacity: 0;
      transform: translateY(22px);
      pointer-events: none;
      transition: opacity 0.35s ease, transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }
    body.drive-mode .speedo {
      opacity: 1;
      transform: translateY(0);
    }

    /* Exterior Paint Swatches */
    .paint-swatch {
      width: 32px;
      height: 32px;
      border-radius: 9999px;
      border: 2px solid rgba(255, 255, 255, 0.92);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.18), inset 0 1px 3px rgba(255, 255, 255, 0.35);
      cursor: pointer;
      transition: transform 0.16s ease, box-shadow 0.16s ease;
      flex-shrink: 0;
    }
    .paint-swatch:hover { transform: scale(1.1); }
    .paint-swatch.active {
      transform: scale(1.12);
      box-shadow: 0 0 0 2.5px var(--ink), 0 4px 12px rgba(0, 0, 0, 0.24);
    }

    /* Trim Level Cards */
    .trim-card {
      width: 100%;
      text-align: left;
      background: rgba(255, 255, 255, 0.56);
      border: 1.5px solid rgba(18, 22, 26, 0.09);
      border-radius: 12px;
      padding: 9px 11px;
      cursor: pointer;
      transition: background 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
    }
    .trim-card:hover {
      background: rgba(255, 255, 255, 0.88);
      border-color: rgba(18, 22, 26, 0.22);
    }
    .trim-card.active {
      background: #ffffff;
      border-color: var(--ink);
      box-shadow: 0 6px 18px rgba(15, 23, 34, 0.08);
    }

    /* Studio Garage Preset Pills */
    .preset-pill {
      padding: 5px 10px;
      font-size: 11px;
      font-weight: 700;
      border-radius: 9999px;
      border: 1px solid rgba(18, 22, 26, 0.12);
      background: rgba(255, 255, 255, 0.72);
      color: var(--ink-soft);
      cursor: pointer;
      transition: all 0.16s ease;
      white-space: nowrap;
    }
    .preset-pill:hover {
      background: #ffffff;
      color: var(--ink);
    }
    .preset-pill.active {
      background: var(--ink);
      color: #ffffff;
      border-color: var(--ink);
      box-shadow: 0 4px 12px rgba(18, 22, 26, 0.22);
    }

    /* Segmented View Mode Buttons */
    .view-btn {
      padding: 7px 14px;
      font-size: 12px;
      font-weight: 600;
      color: #cbd5e1;
      background: transparent;
      border: none;
      border-radius: 9999px;
      cursor: pointer;
      transition: background 0.2s ease, color 0.2s ease;
    }
    .view-btn:hover { color: #ffffff; }
    .view-btn.active {
      color: #ffffff;
      background: #2563eb;
      box-shadow: 0 2px 10px rgba(37, 99, 235, 0.45);
    }

    /* Legend Swatches */
    .legend-item {
      opacity: 0.42;
      transition: opacity 0.25s ease;
    }
    .legend-item.active { opacity: 1; }
    .sw-wire {
      background: var(--blue);
      box-shadow: 0 0 7px rgba(56, 189, 248, 0.75);
    }
    .sw-shell {
      background: rgba(148, 163, 184, 0.30);
      border: 1px solid rgba(226, 232, 240, 0.78);
    }
    .sw-orange {
      background: var(--orange);
      box-shadow: 0 0 7px rgba(249, 115, 22, 0.78);
    }

    /* Photo Scanner Laser Sweep */
    @keyframes scanSweep {
      0%   { top: 4%; opacity: 0.25; }
      18%  { opacity: 1; }
      82%  { opacity: 1; }
      100% { top: 92%; opacity: 0.25; }
    }
    .scan-laser {
      position: absolute;
      left: 0;
      right: 0;
      height: 3px;
      background: linear-gradient(90deg, transparent, #38bdf8, #ffffff, #38bdf8, transparent);
      box-shadow: 0 0 18px 3px rgba(56, 189, 248, 0.75);
      animation: scanSweep 1.65s ease-in-out infinite alternate;
    }

    /* Subtle Scrollbar */
    .thin-scroll::-webkit-scrollbar { width: 5px; }
    .thin-scroll::-webkit-scrollbar-track { background: transparent; }
    .thin-scroll::-webkit-scrollbar-thumb { background: rgba(18, 22, 26, 0.16); border-radius: 999px; }

    /* Touch Drive Controls (Shown on touch devices in Drive Mode) */
    .touch-drive-ui { display: none; }
    body.drive-mode.is-touch .touch-drive-ui { display: flex; }

    /* Floating Toast */
    #toast {
      transition: opacity 0.28s ease, transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
    #toast.hidden-toast {
      opacity: 0;
      transform: translate(-50%, -16px);
      pointer-events: none;
    }

    /* High-contrast showroom hero typography during Night sky mode */
    body.night-sky #vehicle-title {
      color: #f8fafc;
      text-shadow: 0 4px 24px rgba(15, 23, 42, 0.85);
    }
    body.night-sky #vehicle-category,
    body.night-sky #vehicle-tagline,
    body.night-sky .brand-chip .text-slate-900,
    body.night-sky .brand-chip .text-slate-500 {
      color: #cbd5e1;
      text-shadow: 0 2px 12px rgba(15, 23, 42, 0.85);
    }

    /* Responsive Breakpoints */
    @media (max-width: 1060px) {
      .showroom-left { width: 280px !important; left: 16px !important; }
      .showroom-right { width: 248px !important; right: 16px !important; }
    }
    @media (max-width: 780px) {
      .showroom-left {
        top: 66px !important;
        left: 12px !important;
        right: 12px !important;
        bottom: auto !important;
        width: auto !important;
      }
      .desktop-config { display: none !important; }
      .showroom-right {
        top: auto !important;
        bottom: 66px !important;
        left: 12px !important;
        right: 12px !important;
        width: auto !important;
      }
      .desktop-specs { display: none !important; }
      .hero-title { font-size: 32px !important; }
      .hero-sub { display: none !important; }
      .brand-chip { display: none !important; }
    }
  </style>
</head>
<body>
  <!-- Fullscreen 3D Canvas -->
  <div id="canvas-container"></div>

  <!-- Exploded View Screen-Space Callouts & SVG Leader Lines -->
  <div id="callout-overlay">
    <svg id="callout-lines"></svg>
  </div>

  <!-- Top-Left Brand Watermark -->
  <div class="brand-chip fixed top-4 left-6 z-20 pointer-events-none hidden lg:flex items-center gap-2.5">
    <div class="w-8 h-8 rounded-xl bg-slate-900 text-white flex items-center justify-center shadow-lg">
      <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
        <path d="M12 2L2 7l10 5 10-5-10-5z" />
        <path d="M2 17l10 5 10-5" />
        <path d="M2 12l10 5 10-5" />
      </svg>
    </div>
    <div class="leading-tight">
      <div class="text-xs font-black tracking-[0.14em] text-slate-900">AUTOFORGE 3D</div>
      <div class="text-[10px] font-semibold tracking-wider text-slate-500 uppercase">Photo-to-Drivable Studio</div>
    </div>
  </div>

  <!-- Top Floating Toolbar -->
  <header class="fixed top-4 left-1/2 -translate-x-1/2 z-30 flex items-center gap-2 max-w-[96vw] flex-wrap justify-center pointer-events-none">
    <!-- Upload Photo CTA (Left side of toolbar) -->
    <button id="open-upload-btn" type="button"
      class="pointer-events-auto bg-gradient-to-r from-sky-500 to-blue-600 hover:from-sky-400 hover:to-blue-500 text-white px-4 py-2 rounded-full text-xs font-bold tracking-wide shadow-lg shadow-blue-600/30 transition active:scale-95 flex items-center gap-2 border border-white/25">
      <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
        <polyline points="17 8 12 3 7 8" />
        <line x1="12" y1="3" x2="12" y2="15" />
      </svg>
      <span>Upload Photo</span>
    </button>

    <!-- Three-View Segmented Switcher (Center) -->
    <div id="view-modes" role="group" aria-label="Vehicle View Modes"
      class="pointer-events-auto glass-dark inline-flex items-center gap-1 p-1 rounded-full">
      <button class="view-btn active" data-mode="showcase" type="button">Showcase</button>
      <button class="view-btn" data-mode="wireframe" type="button">Wireframe</button>
      <button class="view-btn" data-mode="xray" type="button">X-Ray</button>
    </div>

    <!-- Exploded View Toggle & Drive Mode Actions (Right side of toolbar) -->
    <button id="explode-btn" type="button"
      class="pointer-events-auto glass-dark text-slate-100 hover:bg-slate-800 px-4 py-2 rounded-full text-xs font-bold tracking-wide transition active:scale-95">
      Exploded View
    </button>
    <button id="time-cycle-btn" type="button" title="Cycle Time of Day (T)"
      class="pointer-events-auto glass-dark text-amber-200 hover:bg-slate-800 px-3.5 py-2 rounded-full text-xs font-bold tracking-wide transition active:scale-95 flex items-center gap-1.5">
      <span id="time-icon">☀</span><span id="time-label">Day</span>
    </button>
    <button id="exit-drive-btn" type="button"
      class="hidden pointer-events-auto glass-dark text-slate-100 hover:bg-slate-800 px-3.5 py-2 rounded-full text-xs font-bold tracking-wide transition active:scale-95 flex items-center gap-1.5">
      <span>←</span><span>Showroom</span>
    </button>
    <button id="reset-btn" type="button"
      class="hidden pointer-events-auto glass-dark text-slate-100 hover:bg-slate-800 px-3.5 py-2 rounded-full text-xs font-bold tracking-wide transition active:scale-95">
      Reset Truck
    </button>
  </header>

  <!-- Floating Status Toast -->
  <div id="toast" class="hidden-toast fixed top-16 left-1/2 z-40 glass-dark text-white px-4 py-2 rounded-full text-xs font-semibold flex items-center gap-2 shadow-xl">
    <span class="w-2 h-2 rounded-full bg-sky-400"></span>
    <span id="toast-text">Vehicle ready</span>
  </div>

  <!-- Left Showroom Panel: Hero Title, Tagline, Studio Garage, 5 Paints & 3 Trims -->
  <aside class="showroom-left fixed top-[74px] left-6 bottom-[78px] w-[326px] z-20 flex flex-col justify-between gap-3 pointer-events-none">
    <!-- Hero Block -->
    <div class="pointer-events-none">
      <div class="inline-flex items-center gap-2 text-[10.5px] font-extrabold tracking-[0.18em] uppercase text-slate-600 mb-1">
        <span class="w-4 h-[2px] bg-slate-900 inline-block"></span>
        <span id="vehicle-category">4×4 Armored Tactical</span>
      </div>
      <h1 id="vehicle-title" class="hero-title text-[42px] font-black leading-[0.94] tracking-[-0.035em] text-slate-950 drop-shadow-[0_2px_20px_rgba(255,255,255,0.75)]">
        INSURGENT
      </h1>
      <p id="vehicle-tagline" class="hero-sub mt-2 text-[12.5px] leading-relaxed font-medium text-slate-700 max-w-[295px] drop-shadow-[0_1px_10px_rgba(255,255,255,0.85)]">
        Hollow ballistic steel shell over solid-axle 4×4 poise. Engineered with a full tactical cockpit to conquer rocks, hills, and mud basins.
      </p>
    </div>

    <!-- Configurator Card -->
    <div class="desktop-config showroom-interactive pointer-events-auto glass-panel rounded-2xl p-4 flex flex-col gap-3.5 max-h-[calc(100vh-278px)] overflow-y-auto thin-scroll">
      <!-- Studio Garage Preset Switcher -->
      <div>
        <div class="flex justify-between items-baseline mb-2">
          <span class="text-[10px] font-extrabold tracking-[0.12em] uppercase text-slate-500">Studio Garage</span>
          <span id="garage-source" class="text-[10.5px] font-bold text-slate-700">4 Presets + AI</span>
        </div>
        <div id="preset-bar" class="flex flex-wrap gap-1.5"></div>
      </div>

      <!-- 5 Exterior Paint Swatches -->
      <div>
        <div class="flex justify-between items-baseline mb-2">
          <span class="text-[10px] font-extrabold tracking-[0.12em] uppercase text-slate-500">Exterior Paint</span>
          <span id="paint-name" class="text-[11px] font-bold text-slate-900">Olive Drab</span>
        </div>
        <div id="paint-picker" class="flex items-center gap-2.5" role="radiogroup" aria-label="Exterior Paint Colours"></div>
      </div>

      <!-- 3 Trim Levels with Prices -->
      <div>
        <div class="flex justify-between items-baseline mb-2">
          <span class="text-[10px] font-extrabold tracking-[0.12em] uppercase text-slate-500">Trim Level</span>
          <span id="trim-badge" class="text-[11px] font-bold text-slate-900">Standard Spec</span>
        </div>
        <div id="trim-list" class="flex flex-col gap-1.5"></div>
      </div>
    </div>
  </aside>

  <!-- Right Showroom Panel: 4 Count-Up Specs + Live Price + Big Drive It CTA -->
  <aside class="showroom-right fixed top-[74px] right-6 bottom-5 w-[276px] z-20 flex flex-col justify-between gap-3 pointer-events-none">
    <!-- 4 Key Specs Panel -->
    <div class="desktop-specs showroom-interactive pointer-events-auto glass-panel rounded-2xl p-4">
      <div class="flex justify-between items-baseline">
        <span class="text-[10px] font-extrabold tracking-[0.12em] uppercase text-slate-500">Key Specs</span>
        <span id="archetype-tag" class="text-[10.5px] font-bold text-slate-700 uppercase tracking-wider">Tactical • 4×4</span>
      </div>
      <div class="grid grid-cols-2 gap-2.5 mt-2.5">
        <div class="bg-white/65 border border-slate-900/5 rounded-xl p-2.5">
          <div class="flex items-baseline gap-1">
            <span id="spec-hp" class="text-2xl font-black tracking-tight tabular-nums text-slate-950">0</span>
            <span class="text-[10px] font-bold text-slate-500 uppercase">HP</span>
          </div>
          <div class="mt-0.5 text-[10px] font-semibold text-slate-500">Peak Output</div>
        </div>
        <div class="bg-white/65 border border-slate-900/5 rounded-xl p-2.5">
          <div class="flex items-baseline gap-1">
            <span id="spec-speed" class="text-2xl font-black tracking-tight tabular-nums text-slate-950">0</span>
            <span class="text-[10px] font-bold text-slate-500 uppercase">KM/H</span>
          </div>
          <div class="mt-0.5 text-[10px] font-semibold text-slate-500">Top Speed</div>
        </div>
        <div class="bg-white/65 border border-slate-900/5 rounded-xl p-2.5">
          <div class="flex items-baseline gap-1">
            <span id="spec-clearance" class="text-2xl font-black tracking-tight tabular-nums text-slate-950">0</span>
            <span class="text-[10px] font-bold text-slate-500 uppercase">CM</span>
          </div>
          <div class="mt-0.5 text-[10px] font-semibold text-slate-500">Ground Clearance</div>
        </div>
        <div class="bg-white/65 border border-slate-900/5 rounded-xl p-2.5">
          <div class="flex items-baseline gap-1">
            <span id="spec-length" class="text-2xl font-black tracking-tight tabular-nums text-slate-950">0.00</span>
            <span class="text-[10px] font-bold text-slate-500 uppercase">M</span>
          </div>
          <div class="mt-0.5 text-[10px] font-semibold text-slate-500">Overall Length</div>
        </div>
      </div>
    </div>

    <!-- Live Configured Price + Drive It CTA -->
    <div class="showroom-interactive pointer-events-auto glass-strong rounded-2xl p-4">
      <div class="flex justify-between items-baseline mb-3">
        <span class="text-[10.5px] font-extrabold tracking-[0.09em] uppercase text-slate-500">Configured Price</span>
        <span id="configured-price" class="text-2xl font-black tracking-tight tabular-nums text-slate-950">$185,000</span>
      </div>
      <button id="drive-cta" type="button"
        class="w-full py-3.5 px-5 rounded-xl bg-gradient-to-r from-slate-900 via-slate-800 to-slate-900 hover:from-slate-800 hover:to-slate-700 text-white font-extrabold text-sm tracking-[0.1em] uppercase shadow-xl shadow-slate-900/25 flex items-center justify-center gap-2.5 transition transform hover:-translate-y-0.5 active:translate-y-0 active:scale-[0.98]">
        <span>Drive It</span>
        <span aria-hidden="true" class="text-base">→</span>
      </button>
      <div class="mt-2.5 text-center text-[10.5px] font-medium text-slate-500">
        Drag to spin • Scroll to zoom • Full hollow cockpit
      </div>
    </div>
  </aside>

  <!-- Bottom-Left Stack: Drive Hints & Colour Legend -->
  <div class="fixed bottom-4 left-6 z-20 flex flex-col gap-2 pointer-events-none max-w-[90vw]">
    <!-- Drive Mode Controls Hint -->
    <div id="drive-hints" class="hidden items-center flex-wrap gap-2 px-3 py-1.5 rounded-xl glass-strong text-[11px] font-semibold text-slate-800">
      <span class="flex items-center gap-1">
        <kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">W</kbd>
        <kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">A</kbd>
        <kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">S</kbd>
        <kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">D</kbd>
        <span class="text-slate-500">/ Arrows</span>
      </span>
      <span class="text-slate-400">•</span>
      <span><kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">Space</kbd> Brake</span>
      <span class="text-slate-400">•</span>
      <span><kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">R</kbd> Reset</span>
      <span class="text-slate-400">•</span>
      <span><kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">T</kbd> Day/Night</span>
      <span class="text-slate-400">•</span>
      <span><kbd class="px-1.5 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold">Esc</kbd> Showroom</span>
      <span id="gp-pill" class="hidden px-2 py-0.5 rounded-full bg-emerald-600 text-white text-[10px] font-bold">Gamepad</span>
    </div>

    <!-- Bottom-Left Colour Legend -->
    <div id="color-legend" aria-label="View Mode Colour Legend"
      class="glass-dark flex flex-wrap items-center gap-3 px-3.5 py-2 rounded-xl text-[11px] font-semibold text-slate-200">
      <div class="legend-item flex items-center gap-1.5" data-modes="wireframe">
        <span class="w-2.5 h-2.5 rounded-[3px] sw-wire shrink-0"></span>
        <span>Wireframe</span>
      </div>
      <div class="legend-item flex items-center gap-1.5" data-modes="xray">
        <span class="w-2.5 h-2.5 rounded-[3px] sw-shell shrink-0"></span>
        <span>X-Ray Outer Shell</span>
      </div>
      <div class="legend-item flex items-center gap-1.5" data-modes="xray">
        <span class="w-2.5 h-2.5 rounded-[3px] sw-orange shrink-0"></span>
        <span>Engine, Mechanisms &amp; Suspension</span>
      </div>
    </div>
  </div>

  <!-- Bottom-Right Digital Speedometer (KMPH) -->
  <div class="speedo fixed bottom-4 right-6 z-20 min-w-[154px] glass-dark rounded-2xl px-4 py-3 text-right text-slate-100">
    <div class="flex justify-between items-baseline gap-3">
      <span id="gear-pill" class="text-xs font-extrabold tracking-wider px-2 py-0.5 rounded-md bg-slate-600 text-white">P</span>
      <span id="speed-value" class="text-[40px] font-black leading-none tracking-tight tabular-nums">0</span>
    </div>
    <div class="text-[10.5px] font-bold tracking-[0.16em] text-slate-400 mt-0.5">KMPH</div>
    <div class="mt-2 w-full h-1.5 rounded-full bg-white/15 overflow-hidden">
      <div id="rpm-fill" class="h-full w-0 rounded-full bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500 transition-[width] duration-75 ease-linear"></div>
    </div>
  </div>

  <!-- Mobile On-Screen Touch Driving Controls -->
  <div class="touch-drive-ui fixed bottom-24 inset-x-4 z-25 justify-between items-end pointer-events-none">
    <div class="flex gap-2.5 pointer-events-auto">
      <button id="touch-left" type="button" class="w-14 h-14 rounded-2xl glass-dark text-white text-xl font-black active:scale-95">◀</button>
      <button id="touch-right" type="button" class="w-14 h-14 rounded-2xl glass-dark text-white text-xl font-black active:scale-95">▶</button>
    </div>
    <div class="flex gap-2.5 pointer-events-auto">
      <button id="touch-brake" type="button" class="w-16 h-14 rounded-2xl glass-dark text-rose-300 text-xs font-black uppercase tracking-wider active:scale-95">Brake</button>
      <button id="touch-gas" type="button" class="w-16 h-14 rounded-2xl bg-sky-600/90 border border-white/25 text-white text-xs font-black uppercase tracking-wider shadow-lg active:scale-95">Gas</button>
    </div>
  </div>

  <!-- =========================================================================
       PHOTO-TO-3D GEMINI MULTIMODAL UPLOADER MODAL
       ========================================================================= -->
  <div id="upload-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-slate-950/60 backdrop-blur-md">
    <div class="relative w-full max-w-lg rounded-3xl bg-white/95 border border-slate-200/80 shadow-2xl p-6 text-slate-900">
      <button id="close-upload-btn" type="button" aria-label="Close uploader"
        class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center font-bold transition">
        ✕
      </button>

      <div class="flex items-center gap-2.5 mb-1">
        <span class="px-2.5 py-0.5 rounded-full bg-sky-100 text-sky-700 text-[10px] font-extrabold uppercase tracking-wider">Gemini Vision AI</span>
        <span class="text-[11px] font-semibold text-slate-400">Single Photo → Hollow 7-Part 3D Rig</span>
      </div>
      <h2 class="text-2xl font-black tracking-tight text-slate-950">Turn Any Vehicle Photo Into 3D</h2>
      <p class="mt-1 text-xs text-slate-500 leading-relaxed">
        Drop, browse, or paste a photo of any vehicle. Gemini extracts its archetype, dimensions, matched paints, trims, and features to build a hollow, explodable, drivable 3D rig.
      </p>

      <!-- Drag & Drop Zone / Scanning HUD -->
      <div id="drop-zone"
        class="mt-4 relative rounded-2xl border-2 border-dashed border-slate-300 hover:border-sky-500 bg-slate-50/80 transition cursor-pointer overflow-hidden min-h-[210px] flex flex-col items-center justify-center p-5 text-center">
        <input id="photo-input" type="file" accept="image/*" class="hidden" />

        <div id="drop-empty" class="flex flex-col items-center gap-2">
          <div class="w-12 h-12 rounded-2xl bg-sky-500/10 text-sky-600 flex items-center justify-center">
            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="3" width="18" height="18" rx="3" />
              <circle cx="8.5" cy="8.5" r="1.5" />
              <polyline points="21 15 16 10 5 21" />
            </svg>
          </div>
          <div class="text-sm font-bold text-slate-800">Drop a vehicle photo here, or click to browse</div>
          <div class="text-[11px] text-slate-400">PNG, JPG, WebP • Paste an image directly with Ctrl+V</div>
        </div>

        <div id="drop-preview-wrap" class="hidden relative w-full h-[210px] rounded-xl overflow-hidden bg-slate-900">
          <img id="photo-preview" alt="Uploaded vehicle preview" class="w-full h-full object-contain" />
          <div id="scan-hud" class="hidden absolute inset-0 bg-slate-950/55 backdrop-blur-[1px] flex flex-col items-center justify-end p-4">
            <div class="scan-laser"></div>
            <div class="absolute top-3 left-3 px-2.5 py-1 rounded-md bg-slate-900/80 border border-sky-400/40 text-sky-300 text-[10px] font-mono font-bold tracking-wider">
              AI BLUEPRINT SCANNER
            </div>
            <div class="w-full bg-slate-900/90 border border-white/15 rounded-xl px-3.5 py-2.5 text-left">
              <div class="flex items-center justify-between text-[11px] font-bold text-white">
                <span id="scan-step-text">Analyzing vehicle silhouette &amp; proportions...</span>
                <span class="w-2 h-2 rounded-full bg-sky-400 animate-ping"></span>
              </div>
              <div class="mt-2 h-1.5 w-full rounded-full bg-white/15 overflow-hidden">
                <div id="scan-progress" class="h-full w-1/5 rounded-full bg-gradient-to-r from-sky-400 to-blue-500 transition-all duration-500"></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Inline Error Message Box (Never uses alert()) -->
      <div id="upload-error" class="hidden mt-3 px-3.5 py-2.5 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-xs font-semibold"></div>

      <!-- Modal Footer -->
      <div class="mt-4 flex items-center justify-between gap-3">
        <button id="change-photo-btn" type="button"
          class="hidden px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">
          Choose Another
        </button>
        <div class="flex-1"></div>
        <button id="forge-3d-btn" type="button" disabled
          class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 disabled:opacity-40 disabled:cursor-not-allowed text-white text-xs font-extrabold tracking-wider uppercase shadow-lg transition flex items-center gap-2">
          <span>✦ Forge Drivable 3D Model</span>
        </button>
      </div>
    </div>
  </div>

  <!-- =========================================================================
       CORE APPLICATION: THREE.JS ENGINE, HOLLOW VEHICLE BUILDER, GEMINI & PHYSICS
       ========================================================================= -->
  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // =========================================================================
    // 1. STUDIO GARAGE PRESETS (4 HOLLOW PARAMETRIC ARCHETYPES)
    // =========================================================================
    const PRESETS = [
      {
        id: 'insurgent',
        shortLabel: 'Insurgent 4×4',
        name: 'INSURGENT',
        category: '4×4 Armored Tactical',
        tagline: 'Hollow ballistic steel shell over solid-axle 4×4 poise. Engineered with a full tactical cockpit to conquer rocks, hills, and mud basins.',
        archetype: 'tactical',
        dimensions: { lengthM: 5.64, widthM: 2.50, heightM: 2.44, clearanceCm: 40, wheelbaseM: 3.40, tireRadiusM: 0.525 },
        performance: { hp: 420, topKmh: 85, accel: 5.4 },
        paints: [
          { name: 'Olive Drab',     baseHex: '#5A5D4C', highlightHex: '#6F735E' },
          { name: 'Desert Sand',    baseHex: '#A6977B', highlightHex: '#BEB094' },
          { name: 'Obsidian Matte', baseHex: '#2B2F31', highlightHex: '#414649' },
          { name: 'Arctic Slate',   baseHex: '#7A878E', highlightHex: '#95A4AC' },
          { name: 'Crimson Oxide',  baseHex: '#6E332D', highlightHex: '#87443D' }
        ],
        trims: [
          { name: 'Standard',     badge: 'Standard Spec', price: 185000, desc: 'Hollow ballistic shell, 41" MT tires, 420 HP V8 diesel.', hp: 420, topKmh: 85,  clearanceCm: 40, accel: 5.4, rimHex: '#3B3E3D', roofKit: false, lightbarKit: false, spoilerKit: false },
          { name: 'Recon',        badge: 'Recon Package', price: 218500, desc: '510 HP tune, expedition roof rails, reinforced axles.',    hp: 510, topKmh: 96,  clearanceCm: 43, accel: 6.4, rimHex: '#585D5B', roofKit: true,  lightbarKit: false, spoilerKit: false },
          { name: 'Apex Armored', badge: 'Apex Edition',  price: 264000, desc: '620 HP twin-turbo V8, roof LED lightbar, desert lift.',    hp: 620, topKmh: 108, clearanceCm: 46, accel: 7.5, rimHex: '#242625', roofKit: true,  lightbarKit: true,  spoilerKit: false }
        ],
        features: { bullBar: true, splitWindshield: true, openBed: false, wideFenders: true, roundHeadlights: true }
      },
      {
        id: 'apex-gtr',
        shortLabel: 'Apex GT-R',
        name: 'APEX GT-R',
        category: 'Widebody Sports Coupe',
        tagline: 'Low-slung sculpted aero around a hollow racing cockpit and twin-turbo V8. Built for razor-sharp cornering and rally-grade speed.',
        archetype: 'coupe',
        dimensions: { lengthM: 4.68, widthM: 2.04, heightM: 1.34, clearanceCm: 16, wheelbaseM: 2.78, tireRadiusM: 0.355 },
        performance: { hp: 640, topKmh: 155, accel: 9.8 },
        paints: [
          { name: 'Track Crimson',  baseHex: '#9E1F24', highlightHex: '#C23238' },
          { name: 'Midnight Carbon',baseHex: '#1E2228', highlightHex: '#343A44' },
          { name: 'Glacier White',  baseHex: '#DCE2E8', highlightHex: '#F2F6FA' },
          { name: 'Cobalt Aero',    baseHex: '#1F4E8C', highlightHex: '#326BB3' },
          { name: 'Solar Amber',    baseHex: '#C97B1A', highlightHex: '#E39634' }
        ],
        trims: [
          { name: 'GT Base',    badge: 'Grand Tourer', price: 142000, desc: '640 HP twin-turbo V8, widebody shell, forged alloys.',  hp: 640, topKmh: 155, clearanceCm: 16, accel: 9.8,  rimHex: '#8E969E', roofKit: false, lightbarKit: false, spoilerKit: false },
          { name: 'Track Spec', badge: 'Track Aero',   price: 174000, desc: '710 HP calibration, carbon GT wing, stiff dampers.',    hp: 710, topKmh: 168, clearanceCm: 15, accel: 11.0, rimHex: '#2A2D30', roofKit: false, lightbarKit: false, spoilerKit: true },
          { name: 'Safari Evo', badge: 'Rally Raid',   price: 196000, desc: '740 HP rally tune, lifted stance, roof rally lightbar.',hp: 740, topKmh: 162, clearanceCm: 24, accel: 11.4, rimHex: '#B69553', roofKit: true,  lightbarKit: true,  spoilerKit: true }
        ],
        features: { bullBar: false, splitWindshield: false, openBed: false, wideFenders: true, roundHeadlights: false }
      },
      {
        id: 'nomad-trail',
        shortLabel: 'Nomad Trail',
        name: 'NOMAD TRAIL',
        category: 'Lifted 4×4 Off-Road Pickup',
        tagline: 'Crew-cab utility with a full 4-seat cabin, open steel cargo bed, tubular roll bar, and long-travel coil-overs.',
        archetype: 'pickup',
        dimensions: { lengthM: 5.56, widthM: 2.22, heightM: 2.18, clearanceCm: 36, wheelbaseM: 3.44, tireRadiusM: 0.485 },
        performance: { hp: 465, topKmh: 105, accel: 6.6 },
        paints: [
          { name: 'Canyon Rust',    baseHex: '#9C4A2B', highlightHex: '#B85E3D' },
          { name: 'Forest Pine',    baseHex: '#354A39', highlightHex: '#48634D' },
          { name: 'Boulder Grey',   baseHex: '#63696E', highlightHex: '#7D848A' },
          { name: 'Dune Khaki',     baseHex: '#B09D7C', highlightHex: '#C7B596' },
          { name: 'Stealth Black',  baseHex: '#222528', highlightHex: '#373C40' }
        ],
        trims: [
          { name: 'Trail 4×4',  badge: 'Trail Ready',  price: 78500,  desc: '465 HP V8, open cargo bed, 38" mud-terrain tires.',       hp: 465, topKmh: 105, clearanceCm: 36, accel: 6.6, rimHex: '#3D4042', roofKit: false, lightbarKit: false, spoilerKit: false },
          { name: 'Outback',    badge: 'Outback Rig',  price: 94000,  desc: '530 HP tune, heavy roof rack rails, beadlock wheels.',    hp: 530, topKmh: 112, clearanceCm: 39, accel: 7.4, rimHex: '#595D5E', roofKit: true,  lightbarKit: false, spoilerKit: false },
          { name: 'Baja Pro',   badge: 'Desert Runner',price: 116500, desc: '630 HP supercharged V8, LED lightbar, 42 cm desert lift.',hp: 630, topKmh: 124, clearanceCm: 42, accel: 8.6, rimHex: '#1F2123', roofKit: true,  lightbarKit: true,  spoilerKit: false }
        ],
        features: { bullBar: true, splitWindshield: false, openBed: true, wideFenders: true, roundHeadlights: false }
      },
      {
        id: 'atlas-overland',
        shortLabel: 'Atlas Overland',
        name: 'ATLAS OVERLAND',
        category: 'Expedition Luxury 4×4 SUV',
        tagline: 'Refined panoramic all-terrain SUV combining a spacious hollow interior with tailgate spare and solid-axle off-road poise.',
        archetype: 'suv',
        dimensions: { lengthM: 4.98, widthM: 2.12, heightM: 2.04, clearanceCm: 32, wheelbaseM: 3.02, tireRadiusM: 0.445 },
        performance: { hp: 480, topKmh: 118, accel: 7.0 },
        paints: [
          { name: 'Sahara Sand',    baseHex: '#B6A587', highlightHex: '#CCC0A6' },
          { name: 'British Moss',   baseHex: '#3A4C41', highlightHex: '#4E6356' },
          { name: 'Alpine White',   baseHex: '#DDE2E6', highlightHex: '#F0F4F7' },
          { name: 'Graphite Satin', baseHex: '#43484E', highlightHex: '#5C636B' },
          { name: 'Deep Navy',      baseHex: '#25354A', highlightHex: '#364C69' }
        ],
        trims: [
          { name: 'Touring',    badge: 'Luxury 4×4',     price: 112000, desc: '480 HP twin-turbo V8, panoramic glass, tailgate spare.', hp: 480, topKmh: 118, clearanceCm: 32, accel: 7.0, rimHex: '#7A8085', roofKit: false, lightbarKit: false, spoilerKit: false },
          { name: 'Expedition', badge: 'Overland Spec',  price: 134500, desc: '540 HP tune, full expedition roof rack, lifted coils.',  hp: 540, topKmh: 125, clearanceCm: 35, accel: 7.8, rimHex: '#3B3F42', roofKit: true,  lightbarKit: false, spoilerKit: false },
          { name: 'Summit V8',  badge: 'Summit Flagship',price: 159000, desc: '615 HP V8, roof LED lightbar, heavy-duty beadlocks.',    hp: 615, topKmh: 132, clearanceCm: 38, accel: 8.8, rimHex: '#222426', roofKit: true,  lightbarKit: true,  spoilerKit: false }
        ],
        features: { bullBar: false, splitWindshield: false, openBed: false, wideFenders: true, roundHeadlights: true }
      }
    ];

    const galleryBlueprints = [...PRESETS];
    let activeBlueprint = galleryBlueprints[0];
    let activePaintIdx  = 0;
    let activeTrimIdx   = 0;

    // =========================================================================
    // 2. THREE.JS SCENE, RENDERER & PROCEDURAL STUDIO ENVIRONMENT
    // =========================================================================
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xc5d8ea);
    scene.fog = new THREE.FogExp2(0xc5d8ea, 0.0068);

    const camera = new THREE.PerspectiveCamera(40, window.innerWidth / window.innerHeight, 0.15, 520);
    const INITIAL_CAM_OFFSET = new THREE.Vector3(5.9, 2.42, 6.6);
    camera.position.copy(INITIAL_CAM_OFFSET);

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2)); // Smooth frame rates on standard laptops
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.08;
    renderer.outputColorSpace = THREE.SRGBColorSpace;
    container.appendChild(renderer.domElement);

    // Procedural PMREM Studio Reflections (zero external image files)
    function createProceduralEnvMap() {
      const pmrem = new THREE.PMREMGenerator(renderer);
      const envScene = new THREE.Scene();
      envScene.background = new THREE.Color(0xd7e1e9);

      const overhead = new THREE.Mesh(
        new THREE.PlaneGeometry(24, 24),
        new THREE.MeshBasicMaterial({ color: 0xffffff })
      );
      overhead.position.set(0, 14, 0);
      overhead.rotation.x = Math.PI / 2;
      envScene.add(overhead);

      const warmKey = new THREE.Mesh(
        new THREE.PlaneGeometry(14, 10),
        new THREE.MeshBasicMaterial({ color: 0xfff5e2 })
      );
      warmKey.position.set(12, 9, 9);
      warmKey.lookAt(0, 0, 0);
      envScene.add(warmKey);

      const coolFill = new THREE.Mesh(
        new THREE.PlaneGeometry(14, 10),
        new THREE.MeshBasicMaterial({ color: 0xcfe4f8 })
      );
      coolFill.position.set(-12, 6, -6);
      coolFill.lookAt(0, 0, 0);
      envScene.add(coolFill);

      const groundBounce = new THREE.Mesh(
        new THREE.PlaneGeometry(28, 28),
        new THREE.MeshBasicMaterial({ color: 0x8b7e68 })
      );
      groundBounce.position.set(0, -6, 0);
      groundBounce.rotation.x = -Math.PI / 2;
      envScene.add(groundBounce);

      const envTex = pmrem.fromScene(envScene, 0.04).texture;
      pmrem.dispose();
      return envTex;
    }
    scene.environment = createProceduralEnvMap();
    scene.environmentIntensity = 0.72;

    const hemiLight = new THREE.HemisphereLight(0xf3f8fc, 0x857b68, 1.12);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xfff7ea, 1.85);
    sunLight.position.set(16, 24, 15);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.set(1024, 1024);
    sunLight.shadow.camera.near = 4;
    sunLight.shadow.camera.far = 70;
    const sBound = 13.5;
    sunLight.shadow.camera.left   = -sBound;
    sunLight.shadow.camera.right  =  sBound;
    sunLight.shadow.camera.top    =  sBound;
    sunLight.shadow.camera.bottom = -sBound;
    sunLight.shadow.bias = -0.0007;
    sunLight.shadow.normalBias = 0.03;
    sunLight.shadow.radius = 4;
    scene.add(sunLight);
    scene.add(sunLight.target);

    const fillLight = new THREE.DirectionalLight(0xcfe2f6, 0.58);
    fillLight.position.set(-14, 9, -11);
    scene.add(fillLight);

    // =========================================================================
    // 2B. DYNAMIC SKY DOME, HORIZON SUN & MOON, STARFIELD & DAY/NIGHT SYSTEM
    // =========================================================================
    const skyGroup = new THREE.Group();
    scene.add(skyGroup);

    const skyUniforms = {
      topColor:     { value: new THREE.Color(0x5288c4) },
      horizonColor: { value: new THREE.Color(0xdbe8f4) },
      groundColor:  { value: new THREE.Color(0x8e8b7d) },
      sunDir:       { value: new THREE.Vector3(0.55, 0.38, 0.74).normalize() },
      sunGlowColor: { value: new THREE.Color(0xfff1cc) },
      sunGlowPower: { value: 0.42 }
    };

    const skyDome = new THREE.Mesh(
      new THREE.SphereGeometry(380, 32, 20),
      new THREE.ShaderMaterial({
        side: THREE.BackSide,
        depthWrite: false,
        fog: false,
        uniforms: skyUniforms,
        vertexShader: `
          varying vec3 vLocalDir;
          void main() {
            vLocalDir = normalize(position);
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          uniform vec3 topColor;
          uniform vec3 horizonColor;
          uniform vec3 groundColor;
          uniform vec3 sunDir;
          uniform vec3 sunGlowColor;
          uniform float sunGlowPower;
          varying vec3 vLocalDir;
          void main() {
            float h = vLocalDir.y;
            vec3 col = h >= 0.0
              ? mix(horizonColor, topColor, pow(clamp(h, 0.0, 1.0), 0.52))
              : mix(horizonColor, groundColor, pow(clamp(-h, 0.0, 1.0), 0.45));
            float sunAmt = max(dot(normalize(vLocalDir), normalize(sunDir)), 0.0);
            col += sunGlowColor * pow(sunAmt, 14.0) * sunGlowPower;
            col += sunGlowColor * pow(sunAmt, 3.0) * (sunGlowPower * 0.25) * smoothstep(-0.15, 0.25, h);
            gl_FragColor = vec4(col, 1.0);
          }
        `
      })
    );
    skyGroup.add(skyDome);

    // Visible Glowing Sun on the Horizon
    const sunOrbGroup = new THREE.Group();
    const sunDiscMat = new THREE.MeshBasicMaterial({ color: 0xfff8dc, fog: false, transparent: true, opacity: 1 });
    const sunHalo1Mat = new THREE.MeshBasicMaterial({ color: 0xffd27d, fog: false, transparent: true, opacity: 0.36, depthWrite: false });
    const sunHalo2Mat = new THREE.MeshBasicMaterial({ color: 0xff9e4a, fog: false, transparent: true, opacity: 0.16, depthWrite: false });
    sunOrbGroup.add(new THREE.Mesh(new THREE.SphereGeometry(13, 20, 16), sunDiscMat));
    sunOrbGroup.add(new THREE.Mesh(new THREE.SphereGeometry(21, 20, 16), sunHalo1Mat));
    sunOrbGroup.add(new THREE.Mesh(new THREE.SphereGeometry(33, 18, 14), sunHalo2Mat));
    skyGroup.add(sunOrbGroup);

    // Visible Glowing Moon on the Opposite Horizon
    const moonOrbGroup = new THREE.Group();
    const moonDiscMat = new THREE.MeshBasicMaterial({ color: 0xe6f0ff, fog: false, transparent: true, opacity: 0 });
    const moonHaloMat = new THREE.MeshBasicMaterial({ color: 0x8bb8f8, fog: false, transparent: true, opacity: 0, depthWrite: false });
    const moonCraterMat = new THREE.MeshBasicMaterial({ color: 0xb8cae2, fog: false, transparent: true, opacity: 0 });
    moonOrbGroup.add(new THREE.Mesh(new THREE.SphereGeometry(11.5, 20, 16), moonDiscMat));
    moonOrbGroup.add(new THREE.Mesh(new THREE.SphereGeometry(20.5, 18, 14), moonHaloMat));
    const craterOffsets = [[-3.5, 3.2, 9.8, 2.4], [4.2, -2.5, 9.6, 3.1], [-1.0, -4.4, 9.9, 1.8], [2.4, 4.1, 9.7, 1.6]];
    for (const [cx, cy, cz, cr] of craterOffsets) {
      const cMesh = new THREE.Mesh(new THREE.SphereGeometry(cr, 10, 8), moonCraterMat);
      cMesh.position.set(cx, cy, cz);
      moonOrbGroup.add(cMesh);
    }
    skyGroup.add(moonOrbGroup);

    // Procedural Twinkling Starfield (visible at Sunset/Night)
    const starCount = 850;
    const starPositions = new Float32Array(starCount * 3);
    for (let i = 0; i < starCount; i++) {
      const theta = Math.random() * Math.PI * 2;
      const phi = Math.acos(0.06 + Math.random() * 0.94);
      const r = 345;
      starPositions[i * 3]     = r * Math.sin(phi) * Math.cos(theta);
      starPositions[i * 3 + 1] = r * Math.cos(phi);
      starPositions[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta);
    }
    const starGeo = new THREE.BufferGeometry();
    starGeo.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
    const starMat = new THREE.PointsMaterial({ color: 0xf1f5ff, size: 2.2, sizeAttenuation: true, transparent: true, opacity: 0, fog: false, depthWrite: false });
    const starField = new THREE.Points(starGeo, starMat);
    skyGroup.add(starField);

    const TIME_PRESETS = {
      day: {
        label: 'Day', icon: '☀',
        topColor: new THREE.Color(0x4b83c3),
        horizonColor: new THREE.Color(0xd5e4f0),
        groundColor: new THREE.Color(0x8e8a7c),
        fogColor: new THREE.Color(0xd0dfe9),
        fogDensity: 0.0058,
        sunGlowColor: new THREE.Color(0xfff1c9),
        sunGlowPower: 0.40,
        sunElev: 0.42, sunAzim: 0.62,
        moonElev: -0.40, moonAzim: -2.42,
        sunDiscHex: 0xfff8dc, sunHaloHex: 0xffd680,
        sunVisible: 1.0, moonVisible: 0.0, starOpacity: 0.0,
        dirColor: new THREE.Color(0xfff6e5), dirIntensity: 1.95,
        hemiSky: new THREE.Color(0xf0f7ff), hemiGround: new THREE.Color(0x857a67), hemiIntensity: 1.15,
        fillColor: new THREE.Color(0xcce2f8), fillIntensity: 0.58,
        envIntensity: 0.74, exposure: 1.08,
        headlightBeam: 0.0, headlightEmissive: 0.42,
        isNightUI: false
      },
      sunset: {
        label: 'Sunset', icon: '🌇',
        topColor: new THREE.Color(0x283566),
        horizonColor: new THREE.Color(0xf28b4b),
        groundColor: new THREE.Color(0x4a342c),
        fogColor: new THREE.Color(0xd98456),
        fogDensity: 0.0072,
        sunGlowColor: new THREE.Color(0xff7e33),
        sunGlowPower: 0.88,
        sunElev: 0.095, sunAzim: 0.36,
        moonElev: 0.14, moonAzim: -2.70,
        sunDiscHex: 0xffb357, sunHaloHex: 0xff6229,
        sunVisible: 1.0, moonVisible: 0.45, starOpacity: 0.32,
        dirColor: new THREE.Color(0xff944d), dirIntensity: 1.65,
        hemiSky: new THREE.Color(0xffb480), hemiGround: new THREE.Color(0x3a2d36), hemiIntensity: 0.78,
        fillColor: new THREE.Color(0x7c8cc4), fillIntensity: 0.45,
        envIntensity: 0.44, exposure: 1.02,
        headlightBeam: 22.0, headlightEmissive: 1.45,
        isNightUI: false
      },
      night: {
        label: 'Night', icon: '🌙',
        topColor: new THREE.Color(0x050918),
        horizonColor: new THREE.Color(0x162442),
        groundColor: new THREE.Color(0x0b101b),
        fogColor: new THREE.Color(0x121d33),
        fogDensity: 0.0086,
        sunGlowColor: new THREE.Color(0x6fa6eb),
        sunGlowPower: 0.30,
        sunElev: -0.45, sunAzim: 0.36,
        moonElev: 0.32, moonAzim: 0.44,
        sunDiscHex: 0xff9944, sunHaloHex: 0xff5522,
        sunVisible: 0.0, moonVisible: 1.0, starOpacity: 0.94,
        dirColor: new THREE.Color(0x9ec0f5), dirIntensity: 0.68,
        hemiSky: new THREE.Color(0x283e68), hemiGround: new THREE.Color(0x0f141e), hemiIntensity: 0.46,
        fillColor: new THREE.Color(0x304a78), fillIntensity: 0.28,
        envIntensity: 0.22, exposure: 0.96,
        headlightBeam: 58.0, headlightEmissive: 2.35,
        isNightUI: true
      }
    };

    const TIME_ORDER = ['day', 'sunset', 'night'];
    let timeIndex = 0;
    const skyCurr = {
      topColor: TIME_PRESETS.day.topColor.clone(),
      horizonColor: TIME_PRESETS.day.horizonColor.clone(),
      groundColor: TIME_PRESETS.day.groundColor.clone(),
      fogColor: TIME_PRESETS.day.fogColor.clone(),
      fogDensity: TIME_PRESETS.day.fogDensity,
      sunGlowColor: TIME_PRESETS.day.sunGlowColor.clone(),
      sunGlowPower: TIME_PRESETS.day.sunGlowPower,
      sunElev: TIME_PRESETS.day.sunElev,
      sunAzim: TIME_PRESETS.day.sunAzim,
      moonElev: TIME_PRESETS.day.moonElev,
      moonAzim: TIME_PRESETS.day.moonAzim,
      sunVisible: TIME_PRESETS.day.sunVisible,
      moonVisible: TIME_PRESETS.day.moonVisible,
      starOpacity: TIME_PRESETS.day.starOpacity,
      dirColor: TIME_PRESETS.day.dirColor.clone(),
      dirIntensity: TIME_PRESETS.day.dirIntensity,
      hemiSky: TIME_PRESETS.day.hemiSky.clone(),
      hemiGround: TIME_PRESETS.day.hemiGround.clone(),
      hemiIntensity: TIME_PRESETS.day.hemiIntensity,
      fillColor: TIME_PRESETS.day.fillColor.clone(),
      fillIntensity: TIME_PRESETS.day.fillIntensity,
      envIntensity: TIME_PRESETS.day.envIntensity,
      exposure: TIME_PRESETS.day.exposure,
      headlightBeam: TIME_PRESETS.day.headlightBeam,
      headlightEmissive: TIME_PRESETS.day.headlightEmissive
    };

    const timeCycleBtn = document.getElementById('time-cycle-btn');
    const timeIconEl   = document.getElementById('time-icon');
    const timeLabelEl  = document.getElementById('time-label');

    function setTimeOfDay(idx, announce = true) {
      timeIndex = ((idx % TIME_ORDER.length) + TIME_ORDER.length) % TIME_ORDER.length;
      const preset = TIME_PRESETS[TIME_ORDER[timeIndex]];
      timeIconEl.textContent = preset.icon;
      timeLabelEl.textContent = preset.label;
      document.body.classList.toggle('night-sky', preset.isNightUI);
      sunDiscMat.color.setHex(preset.sunDiscHex);
      sunHalo1Mat.color.setHex(preset.sunHaloHex);
      if (announce) showToast(`${preset.icon} Switched lighting to ${preset.label} mode`);
    }

    timeCycleBtn.addEventListener('click', () => setTimeOfDay(timeIndex + 1, true));

    const activeLightDir = new THREE.Vector3();
    function updateDayNightCycle(dt) {
      const target = TIME_PRESETS[TIME_ORDER[timeIndex]];
      const alpha = Math.min(1, dt * 2.8);

      skyCurr.topColor.lerp(target.topColor, alpha);
      skyCurr.horizonColor.lerp(target.horizonColor, alpha);
      skyCurr.groundColor.lerp(target.groundColor, alpha);
      skyCurr.fogColor.lerp(target.fogColor, alpha);
      skyCurr.sunGlowColor.lerp(target.sunGlowColor, alpha);
      skyCurr.dirColor.lerp(target.dirColor, alpha);
      skyCurr.hemiSky.lerp(target.hemiSky, alpha);
      skyCurr.hemiGround.lerp(target.hemiGround, alpha);
      skyCurr.fillColor.lerp(target.fillColor, alpha);

      skyCurr.fogDensity        += (target.fogDensity - skyCurr.fogDensity) * alpha;
      skyCurr.sunGlowPower      += (target.sunGlowPower - skyCurr.sunGlowPower) * alpha;
      skyCurr.sunElev           += (target.sunElev - skyCurr.sunElev) * alpha;
      skyCurr.sunAzim           += (target.sunAzim - skyCurr.sunAzim) * alpha;
      skyCurr.moonElev          += (target.moonElev - skyCurr.moonElev) * alpha;
      skyCurr.moonAzim          += (target.moonAzim - skyCurr.moonAzim) * alpha;
      skyCurr.sunVisible        += (target.sunVisible - skyCurr.sunVisible) * alpha;
      skyCurr.moonVisible       += (target.moonVisible - skyCurr.moonVisible) * alpha;
      skyCurr.starOpacity       += (target.starOpacity - skyCurr.starOpacity) * alpha;
      skyCurr.dirIntensity      += (target.dirIntensity - skyCurr.dirIntensity) * alpha;
      skyCurr.hemiIntensity     += (target.hemiIntensity - skyCurr.hemiIntensity) * alpha;
      skyCurr.fillIntensity     += (target.fillIntensity - skyCurr.fillIntensity) * alpha;
      skyCurr.envIntensity      += (target.envIntensity - skyCurr.envIntensity) * alpha;
      skyCurr.exposure          += (target.exposure - skyCurr.exposure) * alpha;
      skyCurr.headlightBeam     += (target.headlightBeam - skyCurr.headlightBeam) * alpha;
      skyCurr.headlightEmissive += (target.headlightEmissive - skyCurr.headlightEmissive) * alpha;

      // Keep sky dome, sun, moon & stars centered around the camera on the horizon
      skyGroup.position.copy(camera.position);

      const celDist = 310;
      const sunVec = new THREE.Vector3(
        Math.cos(skyCurr.sunElev) * Math.sin(skyCurr.sunAzim),
        Math.sin(skyCurr.sunElev),
        Math.cos(skyCurr.sunElev) * Math.cos(skyCurr.sunAzim)
      ).normalize();
      sunOrbGroup.position.copy(sunVec).multiplyScalar(celDist);
      sunOrbGroup.visible = skyCurr.sunVisible > 0.02;
      sunDiscMat.opacity = skyCurr.sunVisible;
      sunHalo1Mat.opacity = 0.36 * skyCurr.sunVisible;
      sunHalo2Mat.opacity = 0.16 * skyCurr.sunVisible;

      const moonVec = new THREE.Vector3(
        Math.cos(skyCurr.moonElev) * Math.sin(skyCurr.moonAzim),
        Math.sin(skyCurr.moonElev),
        Math.cos(skyCurr.moonElev) * Math.cos(skyCurr.moonAzim)
      ).normalize();
      moonOrbGroup.position.copy(moonVec).multiplyScalar(celDist);
      moonOrbGroup.lookAt(camera.position);
      moonOrbGroup.visible = skyCurr.moonVisible > 0.02;
      moonDiscMat.opacity = skyCurr.moonVisible;
      moonHaloMat.opacity = 0.24 * skyCurr.moonVisible;
      moonCraterMat.opacity = 0.45 * skyCurr.moonVisible;

      starMat.opacity = skyCurr.starOpacity;
      starField.visible = skyCurr.starOpacity > 0.02;

      // Sky shader & fog synchronization
      skyUniforms.topColor.value.copy(skyCurr.topColor);
      skyUniforms.horizonColor.value.copy(skyCurr.horizonColor);
      skyUniforms.groundColor.value.copy(skyCurr.groundColor);
      skyUniforms.sunGlowColor.value.copy(skyCurr.sunGlowColor);
      skyUniforms.sunGlowPower.value = skyCurr.sunGlowPower;
      skyUniforms.sunDir.value.copy(skyCurr.moonVisible > skyCurr.sunVisible ? moonVec : sunVec);

      scene.background.copy(skyCurr.fogColor);
      scene.fog.color.copy(skyCurr.fogColor);
      scene.fog.density = skyCurr.fogDensity;

      // Directional shadow light follows active celestial body (Sun or Moon)
      activeLightDir.copy(skyCurr.moonVisible > skyCurr.sunVisible ? moonVec : sunVec);
      if (activeLightDir.y < 0.24) { activeLightDir.y = 0.24; activeLightDir.normalize(); }

      sunLight.color.copy(skyCurr.dirColor);
      sunLight.intensity = skyCurr.dirIntensity;
      hemiLight.color.copy(skyCurr.hemiSky);
      hemiLight.groundColor.copy(skyCurr.hemiGround);
      hemiLight.intensity = skyCurr.hemiIntensity;
      fillLight.color.copy(skyCurr.fillColor);
      fillLight.intensity = skyCurr.fillIntensity;
      scene.environmentIntensity = skyCurr.envIntensity;
      renderer.toneMappingExposure = skyCurr.exposure;

      // Update vehicle headlight beams & lamp glow for Sunset / Night driving
      MAT.headlight.emissiveIntensity = skyCurr.headlightEmissive;
      MAT.ledBar.emissiveIntensity = 0.90 + (skyCurr.headlightBeam / 58.0) * 1.8;
      if (activeRig && activeRig.headlights) {
        const beamPower = skyCurr.headlightBeam;
        for (const sl of activeRig.headlights) {
          sl.intensity = beamPower;
          sl.visible = beamPower > 0.5;
        }
      }
    }

    // =========================================================================
    // 3. PROCEDURAL 280m × 280m OFF-ROAD TERRAIN & CONCRETE SHOWROOM PAD
    // =========================================================================
    const TERRAIN_SIZE = 280;
    const TERRAIN_HALF = TERRAIN_SIZE / 2;
    const TERRAIN_SEGS = 160;

    function mulberry32(seed) {
      return function () {
        let t = (seed += 0x6d2b79f5);
        t = Math.imul(t ^ (t >>> 15), t | 1);
        t ^= t + Math.imul(t ^ (t >>> 7), t | 61);
        return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
      };
    }
    const rng = mulberry32(42091);

    function smoothstep(e0, e1, x) {
      const t = Math.max(0, Math.min(1, (x - e0) / (e1 - e0)));
      return t * t * (3 - 2 * t);
    }

    const driveOverRocks = [];
    const bigBoulders = [];

    function getBaseTerrainHeight(x, z) {
      const dist = Math.hypot(x, z);
      const flatFactor = smoothstep(9.5, 22.0, dist);

      let h =
        Math.sin(x * 0.045 + 0.4) * Math.cos(z * 0.04 - 0.2) * 4.2 +
        Math.sin((x + z) * 0.028) * 3.0 +
        Math.cos(x * 0.085 - z * 0.065) * 1.55;

      h +=
        Math.sin(x * 0.21) * Math.sin(z * 0.19) * 0.50 +
        Math.cos(x * 0.36 + z * 0.28) * 0.20;

      // Articulation mogul track straight ahead along +Z
      if (z > 13 && z < 84 && Math.abs(x) < 16) {
        const mask = smoothstep(13, 21, z) * (1 - smoothstep(74, 84, z)) * (1 - smoothstep(8, 16, Math.abs(x)));
        const lr = x >= 0 ? 0 : Math.PI;
        h += Math.sin(z * 0.85 + lr) * 0.34 * mask;
      }

      h += Math.sin(x * 0.75 + z * 0.6) * 0.06;

      // Natural raised perimeter hills
      const rim = smoothstep(TERRAIN_HALF - 26, TERRAIN_HALF - 4, Math.max(Math.abs(x), Math.abs(z)));
      h += rim * 9.5;

      return h * flatFactor;
    }

    function getGroundHeight(x, z) {
      let h = getBaseTerrainHeight(x, z);
      for (let i = 0; i < driveOverRocks.length; i++) {
        const r = driveOverRocks[i];
        const dx = x - r.x;
        const dz = z - r.z;
        const d2 = dx * dx + dz * dz;
        if (d2 < r.r2) {
          const f = Math.cos((Math.sqrt(d2) / r.radius) * (Math.PI * 0.5));
          const top = r.baseY + r.height * f * f;
          if (top > h) h = top;
        }
      }
      return h;
    }

    function buildTerrain() {
      const geo = new THREE.PlaneGeometry(TERRAIN_SIZE, TERRAIN_SIZE, TERRAIN_SEGS, TERRAIN_SEGS);
      geo.rotateX(-Math.PI / 2);

      const pos = geo.attributes.position;
      const colors = new Float32Array(pos.count * 3);

      const cPad   = new THREE.Color(0xd2d8de);
      const cMud   = new THREE.Color(0x5c4b3a);
      const cDirt  = new THREE.Color(0x8e795e);
      const cGrass = new THREE.Color(0x707755);
      const cRock  = new THREE.Color(0x81807b);
      const tmp    = new THREE.Color();

      for (let i = 0; i < pos.count; i++) {
        const vx = pos.getX(i);
        const vz = pos.getZ(i);
        const vy = getBaseTerrainHeight(vx, vz);
        pos.setY(i, vy);

        const hx = getBaseTerrainHeight(vx + 0.6, vz);
        const hz = getBaseTerrainHeight(vx, vz + 0.6);
        const slope = Math.hypot(hx - vy, hz - vy) / 0.6;

        const trailDist = Math.abs(vx - Math.sin(vz * 0.055) * 14);
        const onTrail = 1 - smoothstep(4.5, 11.0, trailDist);
        const mudMask = smoothstep(-0.2, -2.4, vy) * 0.72 + onTrail * 0.34;
        const noise = 0.5 + 0.5 * Math.sin(vx * 0.17) * Math.cos(vz * 0.15);

        tmp.copy(cGrass).lerp(cDirt, Math.min(1, onTrail * 0.88 + noise * 0.35));
        tmp.lerp(cMud, Math.min(0.85, mudMask));
        if (slope > 0.28 || vy > 3.8) {
          tmp.lerp(cRock, Math.min(0.86, smoothstep(0.25, 0.72, slope) + smoothstep(3.5, 7.5, vy) * 0.5));
        }

        const dist = Math.hypot(vx, vz);
        const padBlend = 1 - smoothstep(6.4, 12.0, dist);
        tmp.lerp(cPad, padBlend);

        const jitter = Math.sin(vx * 1.9 + vz * 2.3) * 0.025 * (1 - padBlend);
        colors[i * 3]     = Math.max(0, Math.min(1, tmp.r + jitter));
        colors[i * 3 + 1] = Math.max(0, Math.min(1, tmp.g + jitter));
        colors[i * 3 + 2] = Math.max(0, Math.min(1, tmp.b + jitter));
      }

      geo.setAttribute('color', new THREE.BufferAttribute(colors, 3));
      geo.computeVertexNormals();

      const mesh = new THREE.Mesh(
        geo,
        new THREE.MeshStandardMaterial({ vertexColors: true, roughness: 0.92, metalness: 0.02 })
      );
      mesh.receiveShadow = true;
      scene.add(mesh);

      // Architectural showroom pad floor rings
      const ringOuter = new THREE.Mesh(
        new THREE.RingGeometry(4.40, 4.49, 72),
        new THREE.MeshBasicMaterial({ color: 0x84909b, transparent: true, opacity: 0.42, side: THREE.DoubleSide })
      );
      ringOuter.rotation.x = -Math.PI / 2;
      ringOuter.position.y = 0.012;
      scene.add(ringOuter);

      const ringInner = new THREE.Mesh(
        new THREE.RingGeometry(3.45, 3.49, 64),
        new THREE.MeshBasicMaterial({ color: 0x9aa6b1, transparent: true, opacity: 0.28, side: THREE.DoubleSide })
      );
      ringInner.rotation.x = -Math.PI / 2;
      ringInner.position.y = 0.011;
      scene.add(ringInner);
    }
    buildTerrain();

    function makeRockGeo(radius, detail = 0, flatten = 0.65) {
      const g = new THREE.DodecahedronGeometry(radius, detail);
      const p = g.attributes.position;
      for (let i = 0; i < p.count; i++) {
        const vx = p.getX(i), vy = p.getY(i), vz = p.getZ(i);
        const n = 0.8 + 0.35 * Math.sin(vx * 3.7 + vy * 2.1) * Math.cos(vz * 3.3);
        p.setXYZ(i, vx * n, vy * n * flatten, vz * n);
      }
      g.computeVertexNormals();
      return g;
    }

    const rockMatDark = new THREE.MeshStandardMaterial({ color: 0x67655f, roughness: 0.92, flatShading: true });
    const rockMatLite = new THREE.MeshStandardMaterial({ color: 0x807c72, roughness: 0.90, flatShading: true });
    const bushMat     = new THREE.MeshStandardMaterial({ color: 0x5c6443, roughness: 0.95, flatShading: true });

    for (let i = 0; i < 96; i++) {
      const a = rng() * Math.PI * 2;
      const d = 14 + rng() * (TERRAIN_HALF - 26);
      const rx = Math.cos(a) * d, rz = Math.sin(a) * d;
      const radius = 0.65 + rng() * 0.72;
      const height = 0.16 + rng() * 0.24;
      const baseY = getBaseTerrainHeight(rx, rz);
      driveOverRocks.push({ x: rx, z: rz, radius, r2: radius * radius, height, baseY });
      const m = new THREE.Mesh(makeRockGeo(radius, 0, (height / radius) * 1.15), rng() > 0.5 ? rockMatDark : rockMatLite);
      m.position.set(rx, baseY + height * 0.14, rz);
      m.rotation.set((rng() - 0.5) * 0.3, rng() * Math.PI * 2, (rng() - 0.5) * 0.3);
      m.castShadow = true;
      m.receiveShadow = true;
      scene.add(m);
    }

    for (const [rx, rz, radius, height] of [[1.3, 15.5, 0.75, 0.24], [-1.4, 22.0, 0.85, 0.28], [1.6, 28.5, 0.90, 0.30], [-1.1, 35.0, 0.80, 0.26]]) {
      const baseY = getBaseTerrainHeight(rx, rz);
      driveOverRocks.push({ x: rx, z: rz, radius, r2: radius * radius, height, baseY });
      const m = new THREE.Mesh(makeRockGeo(radius, 0, (height / radius) * 1.15), rockMatDark);
      m.position.set(rx, baseY + height * 0.12, rz);
      m.castShadow = true;
      m.receiveShadow = true;
      scene.add(m);
    }

    for (let i = 0; i < 58; i++) {
      const a = rng() * Math.PI * 2;
      const d = 21 + rng() * (TERRAIN_HALF - 30);
      const bx = Math.cos(a) * d, bz = Math.sin(a) * d;
      if (bz > -8 && bz < 48 && Math.abs(bx) < 9) continue;
      const radius = 1.2 + rng() * 1.85;
      const baseY = getBaseTerrainHeight(bx, bz);
      bigBoulders.push({ x: bx, z: bz, radius: radius * 0.88 });
      const m = new THREE.Mesh(makeRockGeo(radius, 1, 0.7 + rng() * 0.32), rng() > 0.45 ? rockMatLite : rockMatDark);
      m.position.set(bx, baseY + radius * 0.32, bz);
      m.rotation.set((rng() - 0.5) * 0.5, rng() * Math.PI * 2, (rng() - 0.5) * 0.5);
      m.castShadow = true;
      m.receiveShadow = true;
      scene.add(m);
    }

    const bushGeo = new THREE.IcosahedronGeometry(0.45, 0);
    for (let i = 0; i < 110; i++) {
      const a = rng() * Math.PI * 2;
      const d = 15 + rng() * (TERRAIN_HALF - 24);
      const sx = Math.cos(a) * d, sz = Math.sin(a) * d;
      const sy = getBaseTerrainHeight(sx, sz);
      const sc = 0.6 + rng() * 1.05;
      const b = new THREE.Mesh(bushGeo, bushMat);
      b.position.set(sx, sy + 0.18 * sc, sz);
      b.scale.set(sc * 1.3, sc * 0.72, sc * 1.15);
      b.rotation.y = rng() * Math.PI * 2;
      b.castShadow = true;
      b.receiveShadow = true;
      scene.add(b);
    }

    // =========================================================================
    // 3B. LIVELIER FOREST ENVIRONMENT (INSTANCED PINE & OAK TREES + TRAIL POSTS)
    // =========================================================================
    function buildForestScenery() {
      const pineSpots = [];
      const oakSpots = [];
      const postSpots = [];

      // Distribute pine/conifer trees across rolling hills (clear of showroom pad & straight mogul lane)
      for (let i = 0; i < 165; i++) {
        const a = rng() * Math.PI * 2;
        const d = 17 + rng() * (TERRAIN_HALF - 24);
        const tx = Math.cos(a) * d;
        const tz = Math.sin(a) * d;
        if (tz > -10 && tz < 66 && Math.abs(tx) < 12) continue;
        const ty = getBaseTerrainHeight(tx, tz);
        const sc = 0.85 + rng() * 0.95;
        pineSpots.push({ x: tx, y: ty, z: tz, sc, rot: rng() * Math.PI * 2 });
        bigBoulders.push({ x: tx, z: tz, radius: 0.42 * sc });
      }

      // Distribute broadleaf / oak trees in lower valleys and grassy plateaus
      for (let i = 0; i < 62; i++) {
        const a = rng() * Math.PI * 2;
        const d = 20 + rng() * (TERRAIN_HALF - 26);
        const tx = Math.cos(a) * d;
        const tz = Math.sin(a) * d;
        if (tz > -10 && tz < 66 && Math.abs(tx) < 13) continue;
        const ty = getBaseTerrainHeight(tx, tz);
        const sc = 0.9 + rng() * 0.8;
        oakSpots.push({ x: tx, y: ty, z: tz, sc, rot: rng() * Math.PI * 2 });
        bigBoulders.push({ x: tx, z: tz, radius: 0.48 * sc });
      }

      // Wooden trail marker posts lining the off-road articulation corridor
      for (let pz = 15; pz <= 75; pz += 12) {
        for (const side of [-1, 1]) {
          const px = side * 9.5 + Math.sin(pz * 0.08) * 1.4;
          const py = getBaseTerrainHeight(px, pz);
          postSpots.push({ x: px, y: py, z: pz });
        }
      }

      const dObj = new THREE.Object3D();
      const trunkMat = new THREE.MeshStandardMaterial({ color: 0x523b28, roughness: 0.94, flatShading: true });
      const pineMat1 = new THREE.MeshStandardMaterial({ color: 0x2f4d31, roughness: 0.90, flatShading: true });
      const pineMat2 = new THREE.MeshStandardMaterial({ color: 0x3b6138, roughness: 0.88, flatShading: true });
      const oakMat   = new THREE.MeshStandardMaterial({ color: 0x4d6b38, roughness: 0.90, flatShading: true });

      // Instanced Pine Trunks + 3 Stacked Foliage Cones
      const pCount = pineSpots.length;
      const pineTrunks = new THREE.InstancedMesh(new THREE.CylinderGeometry(0.16, 0.28, 2.2, 7), trunkMat, pCount);
      const pineCone1  = new THREE.InstancedMesh(new THREE.ConeGeometry(1.75, 3.0, 7), pineMat1, pCount);
      const pineCone2  = new THREE.InstancedMesh(new THREE.ConeGeometry(1.38, 2.7, 7), pineMat2, pCount);
      const pineCone3  = new THREE.InstancedMesh(new THREE.ConeGeometry(0.95, 2.2, 7), pineMat1, pCount);
      [pineTrunks, pineCone1, pineCone2, pineCone3].forEach((m) => {
        m.castShadow = true;
        m.receiveShadow = true;
        scene.add(m);
      });

      const tmpCol = new THREE.Color();
      for (let i = 0; i < pCount; i++) {
        const t = pineSpots[i];
        dObj.rotation.set((rng() - 0.5) * 0.06, t.rot, (rng() - 0.5) * 0.06);
        dObj.scale.set(t.sc, t.sc, t.sc);

        dObj.position.set(t.x, t.y + 1.0 * t.sc, t.z);
        dObj.updateMatrix();
        pineTrunks.setMatrixAt(i, dObj.matrix);

        dObj.position.set(t.x, t.y + 2.7 * t.sc, t.z);
        dObj.updateMatrix();
        pineCone1.setMatrixAt(i, dObj.matrix);

        dObj.position.set(t.x, t.y + 4.3 * t.sc, t.z);
        dObj.updateMatrix();
        pineCone2.setMatrixAt(i, dObj.matrix);

        dObj.position.set(t.x, t.y + 5.7 * t.sc, t.z);
        dObj.updateMatrix();
        pineCone3.setMatrixAt(i, dObj.matrix);

        const shade = 0.85 + rng() * 0.30;
        tmpCol.setRGB(0.22 * shade, 0.37 * shade, 0.21 * shade);
        pineCone1.setColorAt(i, tmpCol);
        tmpCol.setRGB(0.27 * shade, 0.44 * shade, 0.24 * shade);
        pineCone2.setColorAt(i, tmpCol);
      }
      pineCone1.instanceColor.needsUpdate = true;
      pineCone2.instanceColor.needsUpdate = true;

      // Instanced Broadleaf / Oak Trees (Trunk + Dual Canopy)
      const oCount = oakSpots.length;
      const oakTrunks = new THREE.InstancedMesh(new THREE.CylinderGeometry(0.22, 0.34, 2.8, 7), trunkMat, oCount);
      const oakCrown1 = new THREE.InstancedMesh(new THREE.DodecahedronGeometry(1.85, 0), oakMat, oCount);
      const oakCrown2 = new THREE.InstancedMesh(new THREE.DodecahedronGeometry(1.35, 0), oakMat, oCount);
      [oakTrunks, oakCrown1, oakCrown2].forEach((m) => {
        m.castShadow = true;
        m.receiveShadow = true;
        scene.add(m);
      });

      for (let i = 0; i < oCount; i++) {
        const t = oakSpots[i];
        dObj.rotation.set(0, t.rot, 0);
        dObj.scale.set(t.sc, t.sc, t.sc);
        dObj.position.set(t.x, t.y + 1.35 * t.sc, t.z);
        dObj.updateMatrix();
        oakTrunks.setMatrixAt(i, dObj.matrix);

        dObj.scale.set(t.sc * 1.15, t.sc * 0.88, t.sc * 1.12);
        dObj.position.set(t.x, t.y + 3.45 * t.sc, t.z);
        dObj.updateMatrix();
        oakCrown1.setMatrixAt(i, dObj.matrix);

        dObj.scale.set(t.sc * 0.95, t.sc * 0.82, t.sc * 0.95);
        dObj.position.set(t.x + Math.cos(t.rot) * 0.75 * t.sc, t.y + 4.35 * t.sc, t.z + Math.sin(t.rot) * 0.75 * t.sc);
        dObj.updateMatrix();
        oakCrown2.setMatrixAt(i, dObj.matrix);

        const hueShift = rng();
        if (hueShift > 0.78) tmpCol.setRGB(0.56, 0.42, 0.20); // Warm autumn-olive accent tree
        else tmpCol.setRGB(0.32 + rng() * 0.10, 0.46 + rng() * 0.12, 0.22);
        oakCrown1.setColorAt(i, tmpCol);
        oakCrown2.setColorAt(i, tmpCol);
      }
      oakCrown1.instanceColor.needsUpdate = true;
      oakCrown2.instanceColor.needsUpdate = true;

      // Reflective Trail Marker Posts along the mogul track
      const postMat = new THREE.MeshStandardMaterial({ color: 0x6b513a, roughness: 0.92 });
      const reflectorMat = new THREE.MeshStandardMaterial({ color: 0xffa024, emissive: 0xff7b00, emissiveIntensity: 0.85, roughness: 0.3 });
      const postGeo = new THREE.CylinderGeometry(0.08, 0.10, 1.15, 6);
      const refGeo  = new THREE.BoxGeometry(0.18, 0.14, 0.18);
      for (const p of postSpots) {
        const pm = new THREE.Mesh(postGeo, postMat);
        pm.position.set(p.x, p.y + 0.55, p.z);
        pm.castShadow = true;
        pm.receiveShadow = true;
        scene.add(pm);
        const rm = new THREE.Mesh(refGeo, reflectorMat);
        rm.position.set(p.x, p.y + 0.96, p.z);
        scene.add(rm);
      }
    }
    buildForestScenery();

    // =========================================================================
    // 4. SHARED VEHICLE MATERIALS (INCLUDING SEE-THROUGH TINTED GLASS & INTERIOR)
    // =========================================================================
    const MAT = {
      armor: new THREE.MeshStandardMaterial({ color: 0x5A5D4C, roughness: 0.68, metalness: 0.15 }),
      armorHighlight: new THREE.MeshStandardMaterial({ color: 0x6F735E, roughness: 0.62, metalness: 0.17 }),
      interiorTrim: new THREE.MeshStandardMaterial({ color: 0x262a2e, roughness: 0.78, metalness: 0.12 }),
      interiorSeat: new THREE.MeshStandardMaterial({ color: 0x32373c, roughness: 0.85, metalness: 0.06 }),
      interiorBolster: new THREE.MeshStandardMaterial({ color: 0x1e2226, roughness: 0.72, metalness: 0.14 }),
      dashScreen: new THREE.MeshStandardMaterial({ color: 0x0ea5e9, emissive: 0x0284c7, emissiveIntensity: 0.95, roughness: 0.18, metalness: 0.2 }),
      blackTrim: new THREE.MeshStandardMaterial({ color: 0x202325, roughness: 0.58, metalness: 0.28 }),
      gunmetal: new THREE.MeshStandardMaterial({ color: 0x3B3E3D, roughness: 0.44, metalness: 0.64 }),
      rimMetal: new THREE.MeshStandardMaterial({ color: 0x3B3E3D, roughness: 0.34, metalness: 0.74 }),
      caliper: new THREE.MeshStandardMaterial({ color: 0xd94826, roughness: 0.38, metalness: 0.45 }),
      engineBlock: new THREE.MeshStandardMaterial({ color: 0x454a4d, roughness: 0.52, metalness: 0.72 }),
      engineAlloy: new THREE.MeshStandardMaterial({ color: 0xaab2b8, roughness: 0.32, metalness: 0.85 }),
      engineAccent: new THREE.MeshStandardMaterial({ color: 0xb84a27, roughness: 0.45, metalness: 0.45 }),
      rubber: new THREE.MeshStandardMaterial({ color: 0x262828, roughness: 0.88, metalness: 0.04 }),
      // Realistic translucent tinted glass so the hollow interior is clearly visible in Showcase mode
      glass: new THREE.MeshStandardMaterial({
        color: 0x16242c,
        roughness: 0.08,
        metalness: 0.15,
        transparent: true,
        opacity: 0.32,
        depthWrite: false,
        side: THREE.DoubleSide
      }),
      mirrorGlass: new THREE.MeshStandardMaterial({ color: 0x9aa2a6, roughness: 0.06, metalness: 0.95 }),
      headlight: new THREE.MeshStandardMaterial({ color: 0xd8e0dc, emissive: 0xedf6f0, emissiveIntensity: 0.42, roughness: 0.12, metalness: 0.72 }),
      ledBar: new THREE.MeshStandardMaterial({ color: 0xf4f8ff, emissive: 0xdbeeff, emissiveIntensity: 0.90, roughness: 0.1, metalness: 0.3 }),
      silverMetal: new THREE.MeshStandardMaterial({ color: 0xC8CCC8, roughness: 0.28, metalness: 0.88 }),
      amberLens: new THREE.MeshStandardMaterial({ color: 0xd98a2b, emissive: 0xb86614, emissiveIntensity: 0.28, roughness: 0.22, metalness: 0.2 }),
      brakeLight: new THREE.MeshStandardMaterial({ color: 0x9e1f1f, emissive: 0x6e1010, emissiveIntensity: 0.30, roughness: 0.22, metalness: 0.2 }),
      wheelWell: new THREE.MeshStandardMaterial({ color: 0x181a1b, roughness: 0.92, metalness: 0.06 })
    };

    function parseHexColor(hexStr, fallback = 0x5A5D4C) {
      if (typeof hexStr !== 'string') return fallback;
      const clean = hexStr.trim().replace(/^#/, '');
      if (/^[0-9a-fA-F]{6}$/.test(clean)) return parseInt(clean, 16);
      return fallback;
    }

    function addMesh(parent, geo, mat, x = 0, y = 0, z = 0, rx = 0, ry = 0, rz = 0, cast = true) {
      const m = new THREE.Mesh(geo, mat);
      m.position.set(x, y, z);
      m.rotation.set(rx, ry, rz);
      m.castShadow = cast;
      m.receiveShadow = true;
      parent.add(m);
      return m;
    }

    /**
     * Connects two 3D points p1 -> p2 with an exact structural box beam (used for hollow A/B/C/D pillars & roof rails)
     */
    function addStructuralBeam(parent, p1, p2, thickX, thickZ, mat, cast = true) {
      const dir = new THREE.Vector3().subVectors(p2, p1);
      const len = dir.length();
      if (len < 0.001) return null;
      const mid = new THREE.Vector3().addVectors(p1, p2).multiplyScalar(0.5);
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(thickX, len + 0.03, thickZ), mat);
      mesh.position.copy(mid);
      mesh.quaternion.setFromUnitVectors(new THREE.Vector3(0, 1, 0), dir.normalize());
      mesh.castShadow = cast;
      mesh.receiveShadow = true;
      parent.add(mesh);
      return mesh;
    }

    /**
     * Builds an oriented thin quad pane (glass or armored panel) from 4 corner Vector3s (BL, BR, TR, TL)
     */
    function addQuadPane(parent, bl, br, tr, tl, thickness, mat, cast = false) {
      const center = new THREE.Vector3().add(bl).add(br).add(tr).add(tl).multiplyScalar(0.25);
      const uVec = new THREE.Vector3().subVectors(br, bl);
      const uTop = new THREE.Vector3().subVectors(tr, tl);
      const width = (uVec.length() + uTop.length()) * 0.5;
      const vVec = new THREE.Vector3().subVectors(tl, bl);
      const vRight = new THREE.Vector3().subVectors(tr, br);
      const height = (vVec.length() + vRight.length()) * 0.5;

      const xAxis = uVec.clone().normalize();
      const yAxis = vVec.clone().normalize();
      const zAxis = new THREE.Vector3().crossVectors(xAxis, yAxis).normalize();
      // Re-orthogonalize yAxis so basis is strictly orthonormal
      yAxis.crossVectors(zAxis, xAxis).normalize();

      const rotMat = new THREE.Matrix4().makeBasis(xAxis, yAxis, zAxis);
      const mesh = new THREE.Mesh(new THREE.BoxGeometry(width, height, thickness), mat);
      mesh.position.copy(center);
      mesh.quaternion.setFromRotationMatrix(rotMat);
      mesh.castShadow = cast;
      mesh.receiveShadow = true;
      parent.add(mesh);
      return mesh;
    }

    function addBoltRow(parent, count, x1, y1, z1, x2, y2, z2, r = 0.013) {
      const boltGeo = new THREE.CylinderGeometry(r, r, 0.015, 6);
      for (let i = 0; i < count; i++) {
        const t = count === 1 ? 0.5 : i / (count - 1);
        addMesh(parent, boltGeo, MAT.gunmetal, x1 + (x2 - x1) * t, y1 + (y2 - y1) * t, z1 + (z2 - z1) * t, 0, 0, 0, false);
      }
    }

    // =========================================================================
    // 5. PARAMETRIC HOLLOW 7-PART VEHICLE BUILDER (ALL 4 ARCHETYPES)
    // =========================================================================
    let activeRig = null;
    let activeViewModes = null;
    let activeExploded = null;
    let currentViewModeName = 'showcase';

    function disposeRig(rig) {
      if (!rig) return;
      if (rig.root) {
        rig.root.traverse((obj) => {
          if (obj.geometry) obj.geometry.dispose();
        });
        scene.remove(rig.root);
      }
      if (activeViewModes) {
        activeViewModes.dispose();
        activeViewModes = null;
      }
      if (activeExploded) {
        activeExploded.dispose();
        activeExploded = null;
      }
    }

    function buildWheelVisual(isLeftSide, tireR, tireW, rimR, isOffroad) {
      const w = new THREE.Group();
      const dir = isLeftSide ? 1 : -1;

      addMesh(w, new THREE.CylinderGeometry(tireR - 0.022, tireR - 0.022, tireW - 0.035, 24), MAT.rubber, 0, 0, 0, 0, 0, Math.PI / 2);
      const shoulderGeo = new THREE.TorusGeometry(tireR - 0.075, isOffroad ? 0.072 : 0.052, 8, 24);
      addMesh(w, shoulderGeo, MAT.rubber,  (tireW / 2 - 0.072), 0, 0, 0, Math.PI / 2, 0);
      addMesh(w, shoulderGeo, MAT.rubber, -(tireW / 2 - 0.072), 0, 0, 0, Math.PI / 2, 0);

      if (isOffroad) {
        const lugCount = 20;
        const sLug = new THREE.BoxGeometry(tireW * 0.28, 0.038, 0.078);
        const cLug = new THREE.BoxGeometry(tireW * 0.34, 0.032, 0.068);
        for (let i = 0; i < lugCount; i++) {
          const a = (i / lugCount) * Math.PI * 2;
          const rOut = tireR - 0.012;
          const cy = Math.cos(a) * rOut, cz = Math.sin(a) * rOut;
          const stag = (i % 2 === 0) ? 0.018 : -0.018;
          addMesh(w, sLug, MAT.rubber,  tireW * 0.32, cy, cz, -a,  0.22, 0, false);
          addMesh(w, sLug, MAT.rubber, -tireW * 0.32, cy, cz, -a, -0.22, 0, false);
          addMesh(w, cLug, MAT.rubber, stag, cy, cz, -a, (i % 2 ? 0.18 : -0.18), 0, false);
        }
      } else {
        for (const gx of [-tireW * 0.22, 0, tireW * 0.22]) {
          addMesh(w, new THREE.TorusGeometry(tireR - 0.012, 0.008, 6, 24), MAT.wheelWell, gx, 0, 0, 0, Math.PI / 2, 0, false);
        }
      }

      addMesh(w, new THREE.CylinderGeometry(rimR, rimR, tireW - 0.045, 20), MAT.rimMetal, 0, 0, 0, 0, 0, Math.PI / 2);
      addMesh(w, new THREE.TorusGeometry(rimR - 0.014, 0.020, 8, 20), MAT.rimMetal, dir * (tireW / 2 - 0.026), 0, 0, 0, Math.PI / 2, 0);
      addMesh(w, new THREE.CylinderGeometry(rimR - 0.03, rimR - 0.03, 0.055, 18), MAT.blackTrim, dir * (tireW / 2 - 0.075), 0, 0, 0, 0, Math.PI / 2);

      const spokeCount = isOffroad ? 3 : 5;
      const spokeGeo = new THREE.BoxGeometry(0.028, isOffroad ? 0.068 : 0.036, rimR * 1.82);
      for (let i = 0; i < spokeCount; i++) {
        addMesh(w, spokeGeo, MAT.rimMetal, dir * (tireW / 2 - 0.055), 0, 0, (i * Math.PI) / spokeCount, 0, 0, false);
      }

      if (isOffroad) {
        const beadGeo = new THREE.CylinderGeometry(0.008, 0.008, 0.02, 6);
        for (let i = 0; i < 12; i++) {
          const a = (i / 12) * Math.PI * 2;
          addMesh(w, beadGeo, MAT.silverMetal, dir * (tireW / 2 - 0.012), Math.cos(a) * (rimR - 0.016), Math.sin(a) * (rimR - 0.016), 0, 0, Math.PI / 2, false);
        }
      } else {
        addMesh(w, new THREE.CylinderGeometry(rimR * 0.72, rimR * 0.72, 0.024, 18), MAT.silverMetal, dir * (tireW / 2 - 0.095), 0, 0, 0, 0, Math.PI / 2, false);
        addMesh(w, new THREE.BoxGeometry(0.05, 0.13, 0.07), MAT.caliper, dir * (tireW / 2 - 0.085), 0.05, -rimR * 0.56, 0, 0, 0, false);
      }

      addMesh(w, new THREE.CylinderGeometry(0.068, 0.078, 0.08, 12), MAT.blackTrim, dir * (tireW / 2 - 0.026), 0, 0, 0, 0, Math.PI / 2);
      addMesh(w, new THREE.CylinderGeometry(0.04, 0.046, 0.10, 8), MAT.gunmetal, dir * (tireW / 2 - 0.012), 0, 0, 0, 0, Math.PI / 2);
      return w;
    }

    /**
     * Builds a single bolstered tactical/sport bucket seat inside the hollow cabin
     */
    function buildBucketSeat(parent, x, y, z, scale = 1.0) {
      const s = new THREE.Group();
      s.position.set(x, y, z);
      s.scale.setScalar(scale);

      // Seat mount pedestal
      addMesh(s, new THREE.BoxGeometry(0.36, 0.12, 0.36), MAT.blackTrim, 0, 0.06, 0, 0, 0, 0, false);
      // Base cushion + side thigh bolsters
      addMesh(s, new THREE.BoxGeometry(0.42, 0.10, 0.48), MAT.interiorSeat, 0, 0.16, 0.02);
      for (const side of [-1, 1]) {
        addMesh(s, new THREE.BoxGeometry(0.08, 0.14, 0.46), MAT.interiorBolster, side * 0.22, 0.20, 0.02, 0, 0, -side * 0.14, false);
      }
      // Angled backrest + side shoulder bolsters
      addMesh(s, new THREE.BoxGeometry(0.40, 0.56, 0.10), MAT.interiorSeat, 0, 0.46, -0.22, -0.20, 0, 0);
      for (const side of [-1, 1]) {
        addMesh(s, new THREE.BoxGeometry(0.085, 0.52, 0.15), MAT.interiorBolster, side * 0.21, 0.45, -0.19, -0.20, side * 0.18, 0, false);
      }
      // Headrest + twin chrome posts
      for (const px of [-0.07, 0.07]) {
        addMesh(s, new THREE.CylinderGeometry(0.012, 0.012, 0.12, 6), MAT.silverMetal, px, 0.74, -0.28, -0.20, 0, 0, false);
      }
      addMesh(s, new THREE.BoxGeometry(0.24, 0.17, 0.09), MAT.interiorBolster, 0, 0.84, -0.30, -0.14, 0, 0);

      parent.add(s);
      return s;
    }

    /**
     * Constructs a TRUE HOLLOW 7-part procedural vehicle rig from any blueprint:
     * 1. Frame (+Drivetrain)  2. Engine (V8 + Fan)  3. Hollow Body & Full Interior
     * 4. Hollow Cab (Pillars + Roof + Translucent Glass + Trim Kits)
     * 5. Solid Axles  6. 4-Corner Coil-Over Suspension  7. 4 Wheels
     */
    function buildVehicleFromBlueprint(bp) {
      const arch = bp.archetype || 'tactical';
      const isCoupe    = arch === 'coupe';
      const isPickup   = arch === 'pickup';
      const isSuv      = arch === 'suv';
      const isTactical = arch === 'tactical';
      const isOffroad  = isTactical || isPickup || isSuv;
      const f = bp.features || {};

      // Safe metric dimensions
      const L = THREE.MathUtils.clamp(bp.dimensions.lengthM || 5.2, 4.1, 6.2);
      const W = THREE.MathUtils.clamp(bp.dimensions.widthM || 2.1, 1.78, 2.65);
      const H = THREE.MathUtils.clamp(bp.dimensions.heightM || 1.9, 1.22, 2.65);
      const tireR = THREE.MathUtils.clamp(bp.dimensions.tireRadiusM || (isOffroad ? 0.48 : 0.35), 0.30, 0.58);
      const tireW = isOffroad ? THREE.MathUtils.clamp(tireR * 0.72, 0.30, 0.40) : THREE.MathUtils.clamp(tireR * 0.78, 0.25, 0.34);
      const rimR  = tireR * (isOffroad ? 0.48 : 0.65);
      const wb    = THREE.MathUtils.clamp(bp.dimensions.wheelbaseM || L * 0.60, L * 0.50, L * 0.68);
      const frontZ =  wb * 0.505;
      const rearZ  = -wb * 0.495;
      const hullW  = Math.min(W * 0.85, W - (f.wideFenders ? 0.30 : 0.14));
      const trackHalfX = Math.max(hullW * 0.45, (W - tireW) * 0.465);
      const trackWidth = trackHalfX * 2;
      const baseClearance = THREE.MathUtils.clamp((bp.dimensions.clearanceCm || (isOffroad ? 35 : 16)) / 100, 0.13, 0.52);

      // Paint material finish per archetype
      MAT.armor.roughness = isTactical ? 0.70 : (isCoupe ? 0.24 : 0.42);
      MAT.armor.metalness = isTactical ? 0.15 : (isCoupe ? 0.48 : 0.28);
      MAT.armorHighlight.roughness = Math.max(0.15, MAT.armor.roughness - 0.05);
      MAT.armorHighlight.metalness = MAT.armor.metalness + 0.04;

      const root = new THREE.Group();
      scene.add(root);

      const sprungBody = new THREE.Group();
      root.add(sprungBody);

      const frameGroup      = new THREE.Group();
      const drivetrainGroup = new THREE.Group();
      const engineGroup     = new THREE.Group();
      const bodyGroup       = new THREE.Group();
      const hoodGroup       = new THREE.Group(); // Dedicated hood lid so it opens & lets V8 pop UP in Exploded View!
      const interiorGroup   = new THREE.Group(); // Child of bodyGroup so lifting Cab reveals the interior!
      const cabGroup        = new THREE.Group();
      const axlesGroup      = new THREE.Group();
      const suspensionGroup = new THREE.Group();
      const wheelsGroup     = new THREE.Group();

      bodyGroup.add(interiorGroup, hoodGroup);
      sprungBody.add(frameGroup, engineGroup, bodyGroup, cabGroup);
      frameGroup.add(drivetrainGroup);
      root.add(axlesGroup, suspensionGroup, wheelsGroup);

      // Key architectural coordinates
      const wallT   = 0.085;
      const frameY  = Math.max(tireR * 0.72, baseClearance + 0.14);
      const bodyBotY = frameY + 0.08;
      const beltY   = isCoupe ? Math.max(frameY + 0.54, H * 0.65)
                    : Math.max(frameY + 0.86, H * 0.61);
      const bodyH   = beltY - bodyBotY;
      const roofY   = Math.max(beltY + (isCoupe ? 0.44 : 0.76), H);
      const noseZ   = L * 0.48;
      const tailZ   = -L * 0.48;

      const hoodLen     = isCoupe ? L * 0.34 : (isTactical ? L * 0.28 : L * 0.30);
      const hoodStartZ  = noseZ - hoodLen;
      const hoodCenterZ = noseZ - hoodLen * 0.5;
      const engZ        = frontZ - 0.04;

      // -----------------------------------------------------------------------
      // 1. FRAME & DRIVETRAIN MECHANISMS (Drivetrain Highlighted Orange in X-Ray)
      // -----------------------------------------------------------------------
      const railSpan = L * 0.86;
      const railX = hullW * 0.22;
      for (const side of [-1, 1]) {
        addMesh(frameGroup, new THREE.BoxGeometry(0.13, 0.14, railSpan), MAT.blackTrim, side * railX, frameY, 0);
      }
      for (const frac of [-0.40, -0.18, 0.0, 0.18, 0.40]) {
        addMesh(frameGroup, new THREE.BoxGeometry(railX * 2.1, 0.09, 0.11), MAT.blackTrim, 0, frameY - 0.01, frac * L);
      }
      // Thin underbody skid tray / floor pan reinforcement
      addMesh(frameGroup, new THREE.BoxGeometry(hullW * 0.68, 0.045, wb * 0.68), MAT.blackTrim, 0, frameY - 0.09, 0);
      if (isOffroad) {
        addMesh(frameGroup, new THREE.BoxGeometry(hullW * 0.56, 0.042, 0.58), MAT.blackTrim, 0, frameY - 0.04, noseZ - 0.26, 0.34, 0, 0);
      } else {
        addMesh(frameGroup, new THREE.BoxGeometry(hullW * 0.96, 0.038, 0.42), MAT.blackTrim, 0, frameY - 0.09, noseZ - 0.10);
      }

      // Exhaust piping
      if (isCoupe) {
        for (const side of [-1, 1]) {
          addMesh(frameGroup, new THREE.CylinderGeometry(0.042, 0.042, L * 0.42, 10), MAT.gunmetal, side * (hullW * 0.26), frameY - 0.05, -L * 0.24, Math.PI / 2, 0, 0);
          addMesh(frameGroup, new THREE.CylinderGeometry(0.052, 0.052, 0.24, 12), MAT.silverMetal, side * (hullW * 0.28), frameY - 0.05, tailZ - 0.04, Math.PI / 2, 0, 0);
        }
      } else {
        addMesh(frameGroup, new THREE.CylinderGeometry(0.048, 0.048, L * 0.34, 10), MAT.gunmetal, -railX - 0.12, frameY - 0.07, -L * 0.30, Math.PI / 2, 0, 0);
        addMesh(frameGroup, new THREE.CylinderGeometry(0.056, 0.056, 0.26, 12), MAT.silverMetal, -railX - 0.14, frameY - 0.08, tailZ - 0.05, Math.PI / 2 + 0.1, 0, 0);
      }

      // Drivetrain Mechanisms: Transmission, Transfer Case, Front & Rear Driveshafts
      addMesh(drivetrainGroup, new THREE.CylinderGeometry(0.16, 0.20, 0.66, 12), MAT.engineBlock, 0, frameY + 0.08, engZ - 0.72, Math.PI / 2, 0, 0);
      addMesh(drivetrainGroup, new THREE.BoxGeometry(0.46, 0.22, 0.56), MAT.gunmetal, 0, frameY + 0.02, 0.06);
      addMesh(drivetrainGroup, new THREE.CylinderGeometry(0.046, 0.046, frontZ * 0.92, 10), MAT.engineAlloy, 0, frameY, frontZ * 0.52, Math.PI / 2, 0, 0);
      addMesh(drivetrainGroup, new THREE.CylinderGeometry(0.046, 0.046, Math.abs(rearZ) * 0.94, 10), MAT.engineAlloy, 0, frameY, rearZ * 0.52, Math.PI / 2, 0, 0);

      // -----------------------------------------------------------------------
      // 2. TWIN-TURBO V8 ENGINE (Sits Inside Open Hollow Engine Bay -> X-Ray Orange)
      // -----------------------------------------------------------------------
      const engBaseY = frameY + 0.14;
      const engScale = isCoupe ? 0.80 : 0.96;
      const engHolder = new THREE.Group();
      engHolder.position.set(0, engBaseY, engZ);
      engHolder.scale.setScalar(engScale);
      engineGroup.add(engHolder);

      // Block & oil pan
      addMesh(engHolder, new THREE.BoxGeometry(0.56, 0.38, 0.82), MAT.engineBlock, 0, 0.20, 0);
      addMesh(engHolder, new THREE.BoxGeometry(0.44, 0.14, 0.68), MAT.blackTrim, 0, -0.02, 0);
      // Angled V8 heads, valve covers, twin turbos & charge pipes
      for (const side of [-1, 1]) {
        addMesh(engHolder, new THREE.BoxGeometry(0.22, 0.20, 0.78), MAT.engineAlloy, side * 0.29, 0.40, 0, 0, 0, -side * 0.52);
        addMesh(engHolder, new THREE.BoxGeometry(0.18, 0.07, 0.74), MAT.engineAccent, side * 0.34, 0.49, 0, 0, 0, -side * 0.52);
        addMesh(engHolder, new THREE.TorusGeometry(0.085, 0.04, 8, 14), MAT.engineAlloy, side * 0.36, 0.30, 0.30, 0, Math.PI / 2, 0);
        addMesh(engHolder, new THREE.CylinderGeometry(0.032, 0.032, 0.38, 8), MAT.silverMetal, side * 0.26, 0.50, 0.22, 0.55, 0, side * 0.32);
      }
      // Central intake plenum
      addMesh(engHolder, new THREE.BoxGeometry(0.34, 0.13, 0.70), MAT.engineAlloy, 0, 0.56, -0.02);

      // Spinning cooling fan + radiator core
      const engineFan = new THREE.Group();
      engineFan.position.set(0, 0.28, 0.46);
      addMesh(engineFan, new THREE.CylinderGeometry(0.065, 0.065, 0.055, 12), MAT.blackTrim, 0, 0, 0, Math.PI / 2, 0, 0);
      for (let i = 0; i < 6; i++) {
        const a = (i / 6) * Math.PI * 2;
        addMesh(engineFan, new THREE.BoxGeometry(0.055, 0.20, 0.015), MAT.gunmetal, Math.sin(a) * 0.12, Math.cos(a) * 0.12, 0, 0, 0, -a, false);
      }
      engHolder.add(engineFan);
      addMesh(engHolder, new THREE.BoxGeometry(0.86, 0.46, 0.07), MAT.gunmetal, 0, 0.28, 0.60);

      // -----------------------------------------------------------------------
      // 3. HOLLOW LOWER HULL TUB (`bodyGroup`) + OPEN ENGINE BAY + BEVELED HOOD LID
      // -----------------------------------------------------------------------
      const tubRearLen = hoodStartZ - tailZ;
      const tubRearZ   = hoodStartZ - tubRearLen * 0.5;
      const sideXPos   = hullW * 0.5 - wallT * 0.5;

      // 3A. Thin Cabin Floor Pan (hollow above!)
      const floorY = bodyBotY + 0.04;
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW - wallT * 1.4, 0.075, tubRearLen - 0.08), MAT.interiorTrim, 0, floorY, tubRearZ);

      // 3B. Front Firewall Bulkhead separating hollow cabin from open engine bay
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW - wallT * 1.2, bodyH - 0.02, 0.08), MAT.interiorTrim, 0, bodyBotY + bodyH * 0.5, hoodStartZ);

      // 3C. Left & Right Thin Outer Side Wall Panels (with door seams & handles)
      if (isPickup || f.openBed) {
        const cabEndZ = rearZ + 0.56;
        const cabTubLen = hoodStartZ - cabEndZ;
        const cabTubZ   = hoodStartZ - cabTubLen * 0.5;
        const bedLen    = Math.max(1.30, cabEndZ - tailZ);
        const bedZ      = cabEndZ - bedLen * 0.5;

        // Crew cab side walls + rear cab bulkhead
        for (const side of [-1, 1]) {
          addMesh(bodyGroup, new THREE.BoxGeometry(wallT, bodyH, cabTubLen), MAT.armor, side * sideXPos, bodyBotY + bodyH * 0.5, cabTubZ);
          // Open pickup bed walls + dark top bed caps
          addMesh(bodyGroup, new THREE.BoxGeometry(wallT + 0.03, bodyH * 0.88, bedLen), MAT.armor, side * sideXPos, bodyBotY + bodyH * 0.44, bedZ);
          addMesh(bodyGroup, new THREE.BoxGeometry(wallT + 0.04, 0.04, bedLen), MAT.blackTrim, side * sideXPos, bodyBotY + bodyH * 0.90, bedZ, 0, 0, 0, false);
        }
        // Rear cab bulkhead separating cabin from open bed
        addMesh(bodyGroup, new THREE.BoxGeometry(hullW - wallT * 1.2, bodyH, 0.08), MAT.armor, 0, bodyBotY + bodyH * 0.5, cabEndZ);
        // Bed floor mat + Rear Tailgate
        addMesh(bodyGroup, new THREE.BoxGeometry(hullW - wallT * 2.0, 0.06, bedLen - 0.10), MAT.blackTrim, 0, floorY + 0.04, bedZ);
        addMesh(bodyGroup, new THREE.BoxGeometry(hullW, bodyH * 0.86, 0.09), MAT.armor, 0, bodyBotY + bodyH * 0.45, tailZ + 0.05);

        // Tubular Roll Bar in pickup bed
        const rbZ = cabEndZ - 0.22;
        for (const side of [-1, 1]) {
          addMesh(bodyGroup, new THREE.CylinderGeometry(0.036, 0.036, 0.72, 10), MAT.blackTrim, side * (hullW * 0.40), beltY + 0.28, rbZ);
          addMesh(bodyGroup, new THREE.CylinderGeometry(0.032, 0.032, 0.92, 10), MAT.blackTrim, side * (hullW * 0.40), beltY + 0.26, rbZ - 0.38, -0.78, 0, 0);
        }
        addMesh(bodyGroup, new THREE.CylinderGeometry(0.036, 0.036, hullW * 0.82, 10), MAT.blackTrim, 0, beltY + 0.63, rbZ, 0, 0, Math.PI / 2);
      } else {
        // Hollow side walls spanning full cabin + trunk
        for (const side of [-1, 1]) {
          addMesh(bodyGroup, new THREE.BoxGeometry(wallT, bodyH, tubRearLen), MAT.armor, side * sideXPos, bodyBotY + bodyH * 0.5, tubRearZ);
          // Interior door card trim
          addMesh(bodyGroup, new THREE.BoxGeometry(0.025, bodyH * 0.76, tubRearLen - 0.24), MAT.interiorTrim, side * (sideXPos - wallT * 0.55), bodyBotY + bodyH * 0.48, tubRearZ, 0, 0, 0, false);
        }
        // Thin rear bulkhead / tailgate wall
        addMesh(bodyGroup, new THREE.BoxGeometry(hullW, bodyH, 0.09), MAT.armor, 0, bodyBotY + bodyH * 0.5, tailZ + 0.045);

        // On Coupe, add a thin sloped rear decklid over the trunk behind the cabin
        if (isCoupe) {
          const deckLen = L * 0.17;
          addMesh(bodyGroup, new THREE.BoxGeometry(hullW - 0.04, 0.06, deckLen), MAT.armorHighlight, 0, beltY - 0.02, tailZ + deckLen * 0.5 + 0.02);
        }
      }

      // 3D. Open Engine Bay Side Fenders & Front Core Bulkhead (wide open inside for V8!)
      for (const side of [-1, 1]) {
        addMesh(bodyGroup, new THREE.BoxGeometry(wallT, bodyH * 0.82, hoodLen - 0.04), MAT.armor, side * sideXPos, bodyBotY + bodyH * 0.41, hoodCenterZ);
        // Door panel seam lines & handles along exterior side wall
        const seamZs = isCoupe ? [hoodStartZ - 0.18, hoodStartZ - 1.48] : [hoodStartZ - 0.18, hoodStartZ - 1.12, hoodStartZ - 2.08];
        for (const sz of seamZs) {
          if (sz > tailZ + 0.2) {
            addMesh(bodyGroup, new THREE.BoxGeometry(0.014, bodyH * 0.90, 0.014), MAT.blackTrim, side * (hullW * 0.5 + 0.004), bodyBotY + bodyH * 0.48, sz, 0, 0, 0, false);
          }
        }
        for (const dz of (isCoupe ? [hoodStartZ - 1.25] : [hoodStartZ - 0.94, hoodStartZ - 1.88])) {
          if (dz > tailZ + 0.4) {
            addMesh(bodyGroup, new THREE.BoxGeometry(0.036, 0.062, 0.15), MAT.blackTrim, side * (hullW * 0.5 + 0.015), beltY - 0.13, dz);
          }
        }
      }
      // Front nose fascia bulkhead (thin panel)
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW - 0.04, bodyH * 0.78, 0.09), MAT.armor, 0, bodyBotY + bodyH * 0.39, noseZ - 0.045);

      // 3E. Separate Thin Hinged-Style Beveled Hood Lid inside `hoodGroup` (Pops Open in Exploded View!)
      const hoodLidY = beltY + (isCoupe ? -0.10 : 0.01);
      const hoodDrop = isCoupe ? -0.12 : -0.05;
      const hoodFrontY = hoodLidY + hoodDrop;
      const hoodTopW = hullW * (isCoupe ? 0.78 : 0.74);

      // Center thin hood skin
      addQuadPane(
        hoodGroup,
        new THREE.Vector3(-hoodTopW * 0.5, hoodFrontY, noseZ - 0.04),
        new THREE.Vector3( hoodTopW * 0.5, hoodFrontY, noseZ - 0.04),
        new THREE.Vector3( hoodTopW * 0.5, hoodLidY,   hoodStartZ + 0.02),
        new THREE.Vector3(-hoodTopW * 0.5, hoodLidY,   hoodStartZ + 0.02),
        0.05,
        MAT.armor,
        true
      );
      // Raised tactical / power-dome hood plate
      addQuadPane(
        hoodGroup,
        new THREE.Vector3(-hoodTopW * 0.36, hoodFrontY + 0.04, noseZ - 0.14),
        new THREE.Vector3( hoodTopW * 0.36, hoodFrontY + 0.04, noseZ - 0.14),
        new THREE.Vector3( hoodTopW * 0.38, hoodLidY + 0.045,  hoodStartZ + 0.14),
        new THREE.Vector3(-hoodTopW * 0.38, hoodLidY + 0.045,  hoodStartZ + 0.14),
        0.035,
        MAT.armorHighlight,
        true
      );
      // Left & Right thin beveled hood shoulder skirts (connects hood lid down to engine bay side walls, keeping engine bay hollow!)
      for (const side of [-1, 1]) {
        const outerX = side * (hullW * 0.5);
        const innerX = side * (hoodTopW * 0.5);
        const skirtBotY = bodyBotY + bodyH * 0.80;
        const p1 = new THREE.Vector3(side > 0 ? innerX : outerX, side > 0 ? hoodFrontY : skirtBotY, noseZ - 0.04);
        const p2 = new THREE.Vector3(side > 0 ? outerX : innerX, side > 0 ? skirtBotY : hoodFrontY, noseZ - 0.04);
        const p3 = new THREE.Vector3(side > 0 ? outerX : innerX, side > 0 ? skirtBotY + 0.04 : hoodLidY, hoodStartZ + 0.02);
        const p4 = new THREE.Vector3(side > 0 ? innerX : outerX, side > 0 ? hoodLidY : skirtBotY + 0.04, hoodStartZ + 0.02);
        addQuadPane(hoodGroup, p1, p2, p3, p4, 0.045, MAT.armor, true);

        // Hood side louver vent
        const vent = new THREE.Group();
        vent.position.set(side * (hullW * 0.43), (hoodLidY + skirtBotY) * 0.5 + 0.01, hoodCenterZ - 0.05);
        vent.rotation.z = -side * 0.56;
        addMesh(vent, new THREE.BoxGeometry(0.022, 0.14, 0.52), MAT.blackTrim, 0, 0, 0, 0, 0, 0, false);
        for (let i = 0; i < 5; i++) {
          addMesh(vent, new THREE.BoxGeometry(0.032, 0.10, 0.028), MAT.gunmetal, 0, 0, -0.18 + i * 0.09, 0, 0, 0, false);
        }
        hoodGroup.add(vent);
      }
      if (isTactical) {
        addBoltRow(hoodGroup, 6,  hoodTopW * 0.34, hoodLidY + 0.048, hoodStartZ + 0.22,  hoodTopW * 0.34, hoodFrontY + 0.044, noseZ - 0.20, 0.011);
        addBoltRow(hoodGroup, 6, -hoodTopW * 0.34, hoodLidY + 0.048, hoodStartZ + 0.22, -hoodTopW * 0.34, hoodFrontY + 0.044, noseZ - 0.20, 0.011);
      }

      // 3F. Thin Flared Wheel Arch Fenders (NO bulky solid wheel-well blocks!)
      const flareOut = f.wideFenders ? Math.max(0.14, (W - hullW) * 0.48) : 0.08;
      for (const side of [-1, 1]) {
        for (const zc of [frontZ, rearZ]) {
          const fg = new THREE.Group();
          const xMid = side * (hullW * 0.5 + flareOut * 0.46);
          const archTopY = Math.min(beltY - 0.06, tireR * 2.08 + (isOffroad ? 0.22 : 0.08));
          const spanZ = tireR * 1.64;

          // Thin fender top lip + front/rear angled flare skirts
          addMesh(fg, new THREE.BoxGeometry(flareOut + 0.06, 0.075, spanZ), MAT.armor, xMid, archTopY, zc);
          addMesh(fg, new THREE.BoxGeometry(flareOut + 0.05, 0.075, tireR * 1.12), MAT.armor, xMid, archTopY - tireR * 0.46, zc + spanZ * 0.62,  1.05, 0, 0);
          addMesh(fg, new THREE.BoxGeometry(flareOut + 0.05, 0.075, tireR * 1.12), MAT.armor, xMid, archTopY - tireR * 0.46, zc - spanZ * 0.62, -1.05, 0, 0);
          // Slim inner top wheel-arch splash liner only (keeps underside hollow & X-Ray crystal clear)
          addMesh(fg, new THREE.BoxGeometry(tireW * 0.85, 0.035, spanZ * 0.92), MAT.wheelWell, side * (hullW * 0.48), archTopY - 0.045, zc, 0, 0, 0, false);

          if (isOffroad) {
            addBoltRow(fg, 4, side * (hullW * 0.5 + flareOut * 0.5), archTopY + 0.045, zc - spanZ * 0.34, side * (hullW * 0.5 + flareOut * 0.5), archTopY + 0.045, zc + spanZ * 0.34, 0.011);
          }
          if (zc > 0) {
            addMesh(fg, new THREE.BoxGeometry(0.03, 0.055, 0.11), MAT.amberLens, side * (hullW * 0.5 + flareOut * 0.92), archTopY - 0.10, zc + spanZ * 0.52, 0, 0, 0, false);
          }
          bodyGroup.add(fg);
        }
      }

      // 3G. Front Bumper, Optional Bull Bar, Grille & Headlights
      const bumperY = bodyBotY + 0.05;
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW * 0.80, isCoupe ? 0.22 : 0.26, 0.22), MAT.blackTrim, 0, bumperY, noseZ + 0.06);
      for (const side of [-1, 1]) {
        addMesh(bodyGroup, new THREE.BoxGeometry(0.40, isCoupe ? 0.20 : 0.24, 0.20), MAT.blackTrim, side * (hullW * 0.46), bumperY + 0.01, noseZ - 0.01, 0, -side * 0.25, 0);
        if (isOffroad) {
          addMesh(bodyGroup, new THREE.TorusGeometry(0.05, 0.017, 8, 14), MAT.gunmetal, side * (hullW * 0.22), bumperY - 0.06, noseZ + 0.18, Math.PI / 2, 0, 0);
        }
      }
      if (f.bullBar) {
        const bbZ = noseZ + 0.20;
        const bbY = bumperY + 0.36;
        for (const side of [-1, 1]) {
          addMesh(bodyGroup, new THREE.BoxGeometry(0.06, 0.58, 0.12), MAT.blackTrim, side * (hullW * 0.25), bbY, bbZ, 0.10, 0, side * 0.13);
          addMesh(bodyGroup, new THREE.CylinderGeometry(0.024, 0.024, hullW * 0.28, 10), MAT.blackTrim, side * (hullW * 0.38), bbY + 0.18, bbZ - 0.04, 0, -side * 0.10, Math.PI / 2);
          addMesh(bodyGroup, new THREE.CylinderGeometry(0.024, 0.024, hullW * 0.30, 10), MAT.blackTrim, side * (hullW * 0.39), bbY - 0.14, bbZ - 0.04, 0, -side * 0.10, Math.PI / 2);
          addMesh(bodyGroup, new THREE.CylinderGeometry(0.024, 0.024, 0.36, 10), MAT.blackTrim, side * (hullW * 0.53), bbY + 0.02, bbZ - 0.09, 0.08, 0, -side * 0.10);
        }
        addMesh(bodyGroup, new THREE.CylinderGeometry(0.028, 0.028, hullW * 0.48, 12), MAT.blackTrim, 0, bbY + 0.26, bbZ + 0.02, 0, 0, Math.PI / 2);
        addMesh(bodyGroup, new THREE.CylinderGeometry(0.026, 0.026, hullW * 0.52, 12), MAT.blackTrim, 0, bbY + 0.02, bbZ + 0.04, 0, 0, Math.PI / 2);
        addMesh(bodyGroup, new THREE.CylinderGeometry(0.026, 0.026, hullW * 0.54, 12), MAT.blackTrim, 0, bbY - 0.16, bbZ + 0.05, 0, 0, Math.PI / 2);
      }

      const grilleY = bodyBotY + bodyH * 0.46;
      const grilleH = Math.min(0.40, bodyH * 0.48);
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW * 0.50, grilleH, 0.06), MAT.wheelWell, 0, grilleY, noseZ + 0.01);
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW * 0.53, grilleH + 0.04, 0.04), MAT.blackTrim, 0, grilleY, noseZ - 0.01);
      for (let i = 0; i < 4; i++) {
        addMesh(bodyGroup, new THREE.BoxGeometry(hullW * 0.47, 0.028, 0.05), MAT.gunmetal, 0, grilleY - grilleH * 0.35 + i * (grilleH * 0.24), noseZ + 0.025, 0, 0, 0, false);
      }
      addMesh(bodyGroup, new THREE.BoxGeometry(0.14, 0.055, 0.03), MAT.silverMetal, 0, grilleY + grilleH * 0.60, noseZ - 0.01, -0.30, 0, 0, false);

      for (const side of [-1, 1]) {
        const hl = new THREE.Group();
        hl.position.set(side * (hullW * 0.37), grilleY + 0.02, noseZ + 0.01);
        if (f.roundHeadlights) {
          addMesh(hl, new THREE.BoxGeometry(0.38, 0.20, 0.05), MAT.blackTrim, 0, 0, 0);
          for (const ox of [-0.088, 0.088]) {
            addMesh(hl, new THREE.TorusGeometry(0.062, 0.010, 8, 16), MAT.silverMetal, ox, 0, 0.026, 0, 0, 0, false);
            addMesh(hl, new THREE.CylinderGeometry(0.058, 0.058, 0.024, 16), MAT.headlight, ox, 0, 0.022, Math.PI / 2, 0, 0, false);
          }
        } else {
          addMesh(hl, new THREE.BoxGeometry(0.38, 0.11, 0.06), MAT.blackTrim, 0, 0, 0, 0, -side * 0.14, 0);
          addMesh(hl, new THREE.BoxGeometry(0.34, 0.055, 0.04), MAT.headlight, 0, 0.01, 0.024, 0, -side * 0.14, 0, false);
        }
        bodyGroup.add(hl);
      }

      // Real Forward Headlight SpotLights (automatically light up terrain & trees at Sunset/Night)
      const headlights = [];
      for (const side of [-1, 1]) {
        const spot = new THREE.SpotLight(0xfff4dc, 0, 52, Math.PI * 0.24, 0.52, 1.35);
        spot.position.set(side * (hullW * 0.36), grilleY + 0.02, noseZ + 0.12);
        spot.visible = false;
        const tgt = new THREE.Object3D();
        tgt.position.set(side * (hullW * 0.42), grilleY - 1.45, noseZ + 18.0);
        bodyGroup.add(spot, tgt);
        spot.target = tgt;
        headlights.push(spot);
      }

      // Side running boards / aero skirts
      for (const side of [-1, 1]) {
        const skirt = new THREE.Group();
        skirt.position.set(side * (hullW * 0.53), bodyBotY - 0.08, 0.0);
        addMesh(skirt, new THREE.BoxGeometry(isOffroad ? 0.22 : 0.14, 0.07, wb * 0.56), MAT.blackTrim, 0, 0, 0);
        if (isOffroad) {
          addMesh(skirt, new THREE.CylinderGeometry(0.028, 0.028, wb * 0.56, 10), MAT.blackTrim, side * 0.10, 0, 0, Math.PI / 2, 0, 0);
        }
        bodyGroup.add(skirt);
      }

      // Rear Bumper, Taillights & SUV Tailgate Spare Tire
      addMesh(bodyGroup, new THREE.BoxGeometry(hullW * 1.02, 0.22, 0.20), MAT.blackTrim, 0, bumperY, tailZ - 0.05);
      for (const side of [-1, 1]) {
        const tl = new THREE.Group();
        tl.position.set(side * (hullW * 0.39), bodyBotY + bodyH * 0.45, tailZ - 0.02);
        if (isTactical) {
          addMesh(tl, new THREE.BoxGeometry(0.24, 0.15, 0.04), MAT.blackTrim, 0, 0, 0);
          addMesh(tl, new THREE.BoxGeometry(0.14, 0.10, 0.046), MAT.brakeLight, -side * 0.03, 0, -0.005, 0, 0, 0, false);
          addMesh(tl, new THREE.BoxGeometry(0.06, 0.10, 0.046), MAT.amberLens, side * 0.075, 0, -0.005, 0, 0, 0, false);
          for (const cy of [-0.04, 0.04]) addMesh(tl, new THREE.BoxGeometry(0.26, 0.014, 0.02), MAT.blackTrim, 0, cy, -0.032, 0, 0, 0, false);
        } else {
          addMesh(tl, new THREE.BoxGeometry(0.42, 0.10, 0.04), MAT.blackTrim, 0, 0, 0);
          addMesh(tl, new THREE.BoxGeometry(0.36, 0.06, 0.048), MAT.brakeLight, 0, 0, -0.006, 0, 0, 0, false);
        }
        bodyGroup.add(tl);
      }
      if (isCoupe) {
        addMesh(bodyGroup, new THREE.BoxGeometry(hullW * 0.86, 0.045, 0.04), MAT.brakeLight, 0, bodyBotY + bodyH * 0.45, tailZ - 0.03, 0, 0, 0, false);
        for (const fx of [-0.42, -0.14, 0.14, 0.42]) {
          addMesh(bodyGroup, new THREE.BoxGeometry(0.03, 0.15, 0.16), MAT.blackTrim, fx, bumperY - 0.06, tailZ - 0.04);
        }
      }
      if (isSuv) {
        const spare = new THREE.Group();
        spare.position.set(0.12, bodyBotY + bodyH * 0.60, tailZ - 0.22);
        spare.rotation.y = Math.PI / 2;
        addMesh(spare, new THREE.CylinderGeometry(tireR * 0.84, tireR * 0.84, tireW * 0.85, 20), MAT.rubber, 0, 0, 0, 0, 0, Math.PI / 2);
        addMesh(spare, new THREE.CylinderGeometry(rimR * 0.85, rimR * 0.85, tireW * 0.88, 16), MAT.rimMetal, 0, 0, 0, 0, 0, Math.PI / 2);
        bodyGroup.add(spare);
      }

      // -----------------------------------------------------------------------
      // 3H. DETAILED INTERIOR INSIDE HOLLOW CABIN (`interiorGroup`)
      //     (Dashboard, Instrument Cluster, Live-Turning Steering Wheel,
      //      Center Console + Shifter, 4 Tactical/Sport Bucket Seats, Roll Bar)
      // -----------------------------------------------------------------------
      const innerW  = hullW - wallT * 2.4;
      const dashZ   = hoodStartZ - 0.22;
      const dashY   = beltY - (isCoupe ? 0.14 : 0.20);
      const seatX   = Math.min(0.46, innerW * 0.26);
      const seatScale = isCoupe ? 0.84 : 1.0;

      // Full-width sculpted dashboard & driver instrument hood
      addMesh(interiorGroup, new THREE.BoxGeometry(innerW, 0.26, 0.40), MAT.interiorTrim, 0, dashY, dashZ);
      addMesh(interiorGroup, new THREE.BoxGeometry(0.56, 0.12, 0.30), MAT.interiorBolster, seatX, dashY + 0.14, dashZ - 0.02);
      // Glowing digital instrument cluster screen + center tactical infotainment display
      addMesh(interiorGroup, new THREE.BoxGeometry(0.42, 0.09, 0.02), MAT.dashScreen, seatX, dashY + 0.12, dashZ - 0.18, 0.18, 0, 0, false);
      addMesh(interiorGroup, new THREE.BoxGeometry(0.28, 0.16, 0.025), MAT.dashScreen, 0, dashY + 0.09, dashZ - 0.20, 0.15, 0, 0, false);

      // Steering Column & Animated Steering Wheel (driver left side = +X)
      const swGroup = new THREE.Group();
      swGroup.position.set(seatX, dashY + 0.08, dashZ - 0.22);
      swGroup.rotation.x = 0.34; // Angled toward driver
      interiorGroup.add(swGroup);
      // Steering column shaft
      addMesh(swGroup, new THREE.CylinderGeometry(0.038, 0.044, 0.28, 10), MAT.blackTrim, 0, 0, 0.06, Math.PI / 2, 0, 0, false);

      const steeringWheelPivot = new THREE.Group();
      steeringWheelPivot.position.set(0, 0, -0.10);
      swGroup.add(steeringWheelPivot);
      // Steering wheel rim + center horn hub + 3 spokes + top center stripe
      addMesh(steeringWheelPivot, new THREE.TorusGeometry(0.175, 0.020, 10, 24), MAT.interiorBolster, 0, 0, 0, 0, 0, 0, false);
      addMesh(steeringWheelPivot, new THREE.CylinderGeometry(0.055, 0.055, 0.036, 12), MAT.gunmetal, 0, 0, 0, Math.PI / 2, 0, 0, false);
      addMesh(steeringWheelPivot, new THREE.BoxGeometry(0.32, 0.026, 0.020), MAT.silverMetal, 0, 0, 0, 0, 0, 0, false);
      addMesh(steeringWheelPivot, new THREE.BoxGeometry(0.028, 0.16, 0.020), MAT.silverMetal, 0, -0.085, 0, 0, 0, 0, false);
      // Top red/orange 12-o'clock rally marker so steering rotation is super visible!
      addMesh(steeringWheelPivot, new THREE.BoxGeometry(0.026, 0.046, 0.046), MAT.caliper, 0, 0.175, 0, 0, 0, 0, false);

      // Center Console Tunnel & Tactical Gear Shifter
      const consoleLen = isCoupe ? 1.25 : 1.50;
      const consoleZ   = dashZ - consoleLen * 0.5 - 0.10;
      addMesh(interiorGroup, new THREE.BoxGeometry(0.28, 0.26, consoleLen), MAT.interiorTrim, 0, floorY + 0.17, consoleZ);
      addMesh(interiorGroup, new THREE.BoxGeometry(0.22, 0.03, 0.42), MAT.gunmetal, 0, floorY + 0.31, dashZ - 0.44, 0, 0, 0, false);
      // Gear shifter stalk & ergonomic knob
      addMesh(interiorGroup, new THREE.CylinderGeometry(0.014, 0.016, 0.18, 8), MAT.silverMetal, 0.02, floorY + 0.39, dashZ - 0.40, 0.18, 0, 0, false);
      addMesh(interiorGroup, new THREE.SphereGeometry(0.032, 10, 8), MAT.blackTrim, 0.02, floorY + 0.48, dashZ - 0.38, 0, 0, 0, false);
      // Handbrake lever
      addMesh(interiorGroup, new THREE.CylinderGeometry(0.012, 0.012, 0.19, 8), MAT.blackTrim, -0.06, floorY + 0.37, dashZ - 0.58, 0.65, 0, 0, false);

      // Front Driver & Passenger Bucket Seats
      const frontSeatZ = dashZ - 0.68;
      buildBucketSeat(interiorGroup,  seatX, floorY + 0.04, frontSeatZ, seatScale);
      buildBucketSeat(interiorGroup, -seatX, floorY + 0.04, frontSeatZ, seatScale);

      // Rear Row Bucket Seats (for Tactical, SUV, Pickup — Coupe gets sleek racing half-cage & parcel deck)
      if (!isCoupe) {
        const rearSeatZ = frontSeatZ - 0.92;
        buildBucketSeat(interiorGroup,  seatX, floorY + 0.04, rearSeatZ, seatScale * 0.96);
        buildBucketSeat(interiorGroup, -seatX, floorY + 0.04, rearSeatZ, seatScale * 0.96);
      }

      // Interior Tubular Roll-Bar Framing (sits cleanly inside hollow cabin)
      const hoopZ = frontSeatZ - 0.34;
      const hoopH = (roofY - floorY) - 0.22;
      const hoopX = innerW * 0.45;
      for (const side of [-1, 1]) {
        addMesh(interiorGroup, new THREE.CylinderGeometry(0.026, 0.026, hoopH, 8), MAT.gunmetal, side * hoopX, floorY + hoopH * 0.5, hoopZ, 0, 0, 0, false);
        // Rear diagonal strut
        addStructuralBeam(
          interiorGroup,
          new THREE.Vector3(side * hoopX, floorY + hoopH - 0.04, hoopZ),
          new THREE.Vector3(side * (hoopX * 0.88), floorY + 0.18, hoopZ - 0.72),
          0.042, 0.042, MAT.gunmetal, false
        );
      }
      // Upper crossbar + diagonal cross-brace
      addMesh(interiorGroup, new THREE.CylinderGeometry(0.026, 0.026, hoopX * 2.02, 8), MAT.gunmetal, 0, floorY + hoopH, hoopZ, 0, 0, Math.PI / 2, false);
      addStructuralBeam(
        interiorGroup,
        new THREE.Vector3(-hoopX, floorY + hoopH - 0.04, hoopZ),
        new THREE.Vector3( hoopX, floorY + 0.28, hoopZ),
        0.036, 0.036, MAT.gunmetal, false
      );

      // -----------------------------------------------------------------------
      // 4. TRUE HOLLOW UPPER GREENHOUSE (`cabGroup`):
      //    Angled A/B/C/D Pillars + Roof Rails + Separate Thin Roof + Tinted Glass
      // -----------------------------------------------------------------------
      const cabStartZ = hoodStartZ - (isCoupe ? 0.10 : 0.02);
      const cabEndZ   = isPickup || f.openBed ? (rearZ + 0.56)
                      : isCoupe               ? (tailZ + L * 0.18)
                      : tailZ + 0.04;
      const cabLen     = Math.max(1.55, cabStartZ - cabEndZ);
      const cabCenterZ = cabStartZ - cabLen * 0.5;
      const cabH       = (roofY - beltY) * (isCoupe ? 0.84 : 0.86);
      const roofBaseY  = beltY + cabH;
      const roofCapH   = Math.max(0.06, roofY - roofBaseY);

      const cabTopLen  = cabLen * (isCoupe ? 0.54 : 0.86);
      const cabTopZOff = isCoupe ? -0.18 : -0.10;
      const cabTopW    = hullW * (isCoupe ? 0.78 : 0.88);
      const wsBotZ     = cabStartZ;
      const wsTopZ     = cabCenterZ + cabTopZOff + cabTopLen * 0.5;
      const rBotZ      = cabEndZ;
      const rTopZ      = cabCenterZ + cabTopZOff - cabTopLen * 0.5;

      const botHalfX = hullW * 0.5 - 0.04;
      const topHalfX = cabTopW * 0.5 - 0.03;
      const pillarT  = isTactical ? 0.105 : 0.075;

      // Helper to interpolate along lower sill / upper roof rail
      function lerpZ(a, b, t) { return a + (b - a) * t; }

      // Determine pillar stations along Z (A, B, [C], D)
      const pillarFracs = isCoupe ? [0.0, 0.56, 1.0]
                        : isPickup ? [0.0, 0.50, 1.0]
                        : [0.0, 0.34, 0.68, 1.0];

      // Build A, B, C, D Structural Pillars + Upper Header Rails + Lower Window Sills
      for (const side of [-1, 1]) {
        const bx = side * botHalfX;
        const tx = side * topHalfX;

        for (let p = 0; p < pillarFracs.length; p++) {
          const frac = pillarFracs[p];
          const pBot = new THREE.Vector3(bx, beltY, lerpZ(wsBotZ, rBotZ, frac));
          const pTop = new THREE.Vector3(tx, roofBaseY, lerpZ(wsTopZ, rTopZ, frac));
          const pW = (p === 0 || p === pillarFracs.length - 1) ? pillarT * 1.15 : pillarT;
          addStructuralBeam(cabGroup, pBot, pTop, pW, pW, MAT.armor, true);
        }

        // Upper longitudinal roof header rail & lower window sill rail
        addStructuralBeam(
          cabGroup,
          new THREE.Vector3(tx, roofBaseY, wsTopZ),
          new THREE.Vector3(tx, roofBaseY, rTopZ),
          pillarT, pillarT * 1.05, MAT.armor, true
        );
        addStructuralBeam(
          cabGroup,
          new THREE.Vector3(bx, beltY + 0.02, wsBotZ),
          new THREE.Vector3(bx, beltY + 0.02, rBotZ),
          pillarT * 0.9, 0.06, MAT.blackTrim, false
        );

        // Translucent Tinted Side Window Panes between each adjacent pair of pillars
        for (let p = 0; p < pillarFracs.length - 1; p++) {
          const f0 = pillarFracs[p];
          const f1 = pillarFracs[p + 1];
          const bl = new THREE.Vector3(bx, beltY + 0.04, lerpZ(wsBotZ, rBotZ, side > 0 ? f1 : f0));
          const br = new THREE.Vector3(bx, beltY + 0.04, lerpZ(wsBotZ, rBotZ, side > 0 ? f0 : f1));
          const tr = new THREE.Vector3(tx, roofBaseY - 0.03, lerpZ(wsTopZ, rTopZ, side > 0 ? f0 : f1));
          const tl = new THREE.Vector3(tx, roofBaseY - 0.03, lerpZ(wsTopZ, rTopZ, side > 0 ? f1 : f0));
          addQuadPane(cabGroup, bl, br, tr, tl, 0.016, MAT.glass, false);
        }

        // Side Wing Mirrors mounted near A-pillar base
        const mir = new THREE.Group();
        mir.position.set(side * (hullW * 0.50), beltY + cabH * 0.22, wsBotZ - 0.18);
        if (isTactical) {
          addMesh(mir, new THREE.CylinderGeometry(0.013, 0.013, 0.28, 8), MAT.blackTrim, side * 0.14,  0.14, 0.02, 0, 0, Math.PI / 2);
          addMesh(mir, new THREE.CylinderGeometry(0.013, 0.013, 0.28, 8), MAT.blackTrim, side * 0.14, -0.12, 0.02, 0, 0, Math.PI / 2);
          addMesh(mir, new THREE.BoxGeometry(0.14, 0.32, 0.05), MAT.blackTrim, side * 0.29, 0.01, 0.02, 0, -side * 0.12, 0);
          addMesh(mir, new THREE.BoxGeometry(0.115, 0.28, 0.012), MAT.mirrorGlass, side * 0.29, 0.01, -0.006, 0, -side * 0.12, 0, false);
        } else {
          addMesh(mir, new THREE.BoxGeometry(0.18, 0.09, 0.11), MAT.armor, side * 0.12, 0.02, 0, 0, -side * 0.15, 0);
          addMesh(mir, new THREE.BoxGeometry(0.14, 0.07, 0.015), MAT.mirrorGlass, side * 0.12, 0.02, -0.055, 0, -side * 0.15, 0, false);
        }
        cabGroup.add(mir);
      }

      // Front & Rear Transverse Header Beams (top & bottom of windshield & rear window)
      addStructuralBeam(cabGroup, new THREE.Vector3(-topHalfX, roofBaseY, wsTopZ), new THREE.Vector3(topHalfX, roofBaseY, wsTopZ), pillarT, pillarT, MAT.armor, true);
      addStructuralBeam(cabGroup, new THREE.Vector3(-botHalfX, beltY + 0.02, wsBotZ), new THREE.Vector3(botHalfX, beltY + 0.02, wsBotZ), 0.06, 0.07, MAT.blackTrim, false);
      addStructuralBeam(cabGroup, new THREE.Vector3(-topHalfX, roofBaseY, rTopZ), new THREE.Vector3(topHalfX, roofBaseY, rTopZ), pillarT, pillarT, MAT.armor, true);
      addStructuralBeam(cabGroup, new THREE.Vector3(-botHalfX, beltY + 0.02, rBotZ), new THREE.Vector3(botHalfX, beltY + 0.02, rBotZ), 0.06, 0.07, MAT.blackTrim, false);

      // Front Translucent Windshield (Split Tactical vs Single Panoramic) + Wipers
      if (f.splitWindshield) {
        addStructuralBeam(cabGroup, new THREE.Vector3(0, beltY, wsBotZ), new THREE.Vector3(0, roofBaseY, wsTopZ), 0.10, 0.09, MAT.armor, true);
        // Left & Right panes
        addQuadPane(
          cabGroup,
          new THREE.Vector3(0.05, beltY + 0.04, wsBotZ),
          new THREE.Vector3(botHalfX - 0.04, beltY + 0.04, wsBotZ),
          new THREE.Vector3(topHalfX - 0.04, roofBaseY - 0.03, wsTopZ),
          new THREE.Vector3(0.05, roofBaseY - 0.03, wsTopZ),
          0.018, MAT.glass, false
        );
        addQuadPane(
          cabGroup,
          new THREE.Vector3(-botHalfX + 0.04, beltY + 0.04, wsBotZ),
          new THREE.Vector3(-0.05, beltY + 0.04, wsBotZ),
          new THREE.Vector3(-0.05, roofBaseY - 0.03, wsTopZ),
          new THREE.Vector3(-topHalfX + 0.04, roofBaseY - 0.03, wsTopZ),
          0.018, MAT.glass, false
        );
      } else {
        addQuadPane(
          cabGroup,
          new THREE.Vector3(-botHalfX + 0.04, beltY + 0.04, wsBotZ),
          new THREE.Vector3( botHalfX - 0.04, beltY + 0.04, wsBotZ),
          new THREE.Vector3( topHalfX - 0.04, roofBaseY - 0.03, wsTopZ),
          new THREE.Vector3(-topHalfX + 0.04, roofBaseY - 0.03, wsTopZ),
          0.018, MAT.glass, false
        );
      }
      // Wipers
      for (const wx of [botHalfX * 0.36, -botHalfX * 0.42]) {
        addMesh(cabGroup, new THREE.BoxGeometry(botHalfX * 0.52, 0.018, 0.018), MAT.blackTrim, wx, beltY + 0.06, wsBotZ + 0.025, 0, 0, 0.06, false);
      }

      // Rear Translucent Window Pane (split on tactical, full on others)
      if (isTactical) {
        addStructuralBeam(cabGroup, new THREE.Vector3(0, beltY, rBotZ), new THREE.Vector3(0, roofBaseY, rTopZ), 0.09, 0.08, MAT.armor, true);
      }
      addQuadPane(
        cabGroup,
        new THREE.Vector3( botHalfX - 0.04, beltY + 0.04, rBotZ),
        new THREE.Vector3(-botHalfX + 0.04, beltY + 0.04, rBotZ),
        new THREE.Vector3(-topHalfX + 0.04, roofBaseY - 0.03, rTopZ),
        new THREE.Vector3( topHalfX - 0.04, roofBaseY - 0.03, rTopZ),
        0.016, MAT.glass, false
      );

      // Separate Thin Roof Panel (leaves the entire underside of cabGroup hollow!)
      const roofZCenter = (wsTopZ + rTopZ) * 0.5;
      addMesh(cabGroup, new THREE.BoxGeometry(cabTopW, 0.065, cabTopLen), MAT.armor, 0, roofBaseY + 0.032, roofZCenter);
      addMesh(cabGroup, new THREE.BoxGeometry(cabTopW * 0.86, roofCapH * 0.65, cabTopLen * 0.90), MAT.armorHighlight, 0, roofBaseY + 0.065 + roofCapH * 0.30, roofZCenter);

      if (isTactical) {
        // Tactical roof circular turret hatch, rivets & comms antenna
        const hatchY = roofBaseY + 0.065 + roofCapH * 0.62;
        addMesh(cabGroup, new THREE.CylinderGeometry(0.38, 0.41, 0.042, 12), MAT.armor, 0, hatchY + 0.02, roofZCenter);
        addMesh(cabGroup, new THREE.CylinderGeometry(0.32, 0.34, 0.022, 12), MAT.armorHighlight, 0, hatchY + 0.045, roofZCenter);
        addMesh(cabGroup, new THREE.CylinderGeometry(0.008, 0.014, 0.34, 8), MAT.blackTrim, cabTopW * 0.32, hatchY + 0.16, rTopZ + 0.35, -0.08, 0, 0);
        for (const side of [-1, 1]) {
          addBoltRow(cabGroup, 8, side * (cabTopW * 0.40), hatchY + 0.01, wsTopZ - 0.15, side * (cabTopW * 0.40), hatchY + 0.01, rTopZ + 0.15, 0.012);
        }
      }

      // Live Trim Accessory Kits (pre-built inside cabGroup so Wireframe/X-Ray index them cleanly)
      const roofTopSurfaceY = roofBaseY + 0.065 + roofCapH * 0.65;

      // 1) Roof Expedition Rack Rails
      const roofKitGroup = new THREE.Group();
      roofKitGroup.visible = false;
      cabGroup.add(roofKitGroup);
      const rackLen = cabTopLen * 0.78;
      const rackHalfX = cabTopW * 0.36;
      for (const sx of [-rackHalfX, rackHalfX]) {
        addMesh(roofKitGroup, new THREE.CylinderGeometry(0.022, 0.022, rackLen, 8), MAT.blackTrim, sx, roofTopSurfaceY + 0.08, roofZCenter, Math.PI / 2, 0, 0);
        for (const frac of [-0.42, 0, 0.42]) {
          addMesh(roofKitGroup, new THREE.BoxGeometry(0.045, 0.09, 0.065), MAT.blackTrim, sx, roofTopSurfaceY + 0.035, roofZCenter + frac * rackLen);
        }
      }
      for (const frac of [-0.38, 0.38]) {
        addMesh(roofKitGroup, new THREE.BoxGeometry(rackHalfX * 2.02, 0.032, 0.045), MAT.gunmetal, 0, roofTopSurfaceY + 0.09, roofZCenter + frac * rackLen);
      }

      // 2) Roof LED Lightbar
      const lightbarKitGroup = new THREE.Group();
      lightbarKitGroup.visible = false;
      cabGroup.add(lightbarKitGroup);
      const lbZ = wsTopZ - 0.06;
      addMesh(lightbarKitGroup, new THREE.BoxGeometry(cabTopW * 0.68, 0.08, 0.10), MAT.blackTrim, 0, roofTopSurfaceY + 0.06, lbZ);
      addMesh(lightbarKitGroup, new THREE.BoxGeometry(cabTopW * 0.62, 0.045, 0.025), MAT.ledBar, 0, roofTopSurfaceY + 0.06, lbZ + 0.052, 0, 0, 0, false);

      // 3) Carbon GT Aero Rear Wing (for Coupe Track/Rally trims)
      const spoilerKitGroup = new THREE.Group();
      spoilerKitGroup.visible = false;
      cabGroup.add(spoilerKitGroup);
      const spZ = tailZ + 0.18;
      const spY = beltY + 0.28;
      addMesh(spoilerKitGroup, new THREE.BoxGeometry(hullW * 0.96, 0.04, 0.24), MAT.blackTrim, 0, spY, spZ, 0.12, 0, 0);
      for (const side of [-1, 1]) {
        addMesh(spoilerKitGroup, new THREE.BoxGeometry(0.035, 0.26, 0.16), MAT.blackTrim, side * (hullW * 0.32), spY - 0.14, spZ + 0.02);
        addMesh(spoilerKitGroup, new THREE.BoxGeometry(0.025, 0.14, 0.28), MAT.blackTrim, side * (hullW * 0.48), spY + 0.01, spZ);
      }

      // -----------------------------------------------------------------------
      // 5. SOLID AXLES (Highlighted Orange in X-Ray)
      // -----------------------------------------------------------------------
      function buildAxle(zPos) {
        const axle = new THREE.Group();
        axle.position.set(0, tireR, zPos);
        addMesh(axle, new THREE.CylinderGeometry(0.056, 0.056, trackHalfX * 1.88, 12), MAT.blackTrim, 0, 0, 0, 0, 0, Math.PI / 2);
        addMesh(axle, new THREE.SphereGeometry(0.14, 12, 10), MAT.gunmetal, 0.10, -0.01, 0);
        axlesGroup.add(axle);
        return axle;
      }
      const frontAxleMesh = buildAxle(frontZ);
      const rearAxleMesh  = buildAxle(rearZ);

      // -----------------------------------------------------------------------
      // 6 & 7. 4-CORNER COIL-OVER SUSPENSION & INDEPENDENT WHEELS
      // -----------------------------------------------------------------------
      const wheelConfigs = [
        { id: 'FL', lx:  trackHalfX, lz: frontZ, isFront: true,  isLeft: true  },
        { id: 'FR', lx: -trackHalfX, lz: frontZ, isFront: true,  isLeft: false },
        { id: 'RL', lx:  trackHalfX, lz: rearZ,  isFront: false, isLeft: true  },
        { id: 'RR', lx: -trackHalfX, lz: rearZ,  isFront: false, isLeft: false }
      ];

      const wheels = wheelConfigs.map((cfg) => {
        const suspNode = new THREE.Group();
        suspNode.position.set(cfg.lx, tireR, cfg.lz);
        wheelsGroup.add(suspNode);

        const steerPivot = new THREE.Group();
        suspNode.add(steerPivot);

        const spinHub = buildWheelVisual(cfg.isLeft, tireR, tireW, rimR, isOffroad);
        steerPivot.add(spinHub);

        // Coil-over shock strut + spring rings + control link in suspensionGroup
        const strut = new THREE.Group();
        const sx = cfg.isLeft ? trackHalfX * 0.66 : -trackHalfX * 0.66;
        strut.position.set(sx, tireR + 0.22, cfg.lz);
        addMesh(strut, new THREE.CylinderGeometry(0.072, 0.072, 0.36, 10), MAT.blackTrim, 0, 0, 0);
        for (let r = -2; r <= 2; r++) {
          addMesh(strut, new THREE.TorusGeometry(0.078, 0.014, 6, 12), MAT.gunmetal, 0, r * 0.06, 0, Math.PI / 2, 0, 0, false);
        }
        addMesh(strut, new THREE.CylinderGeometry(0.028, 0.028, 0.42, 8), MAT.silverMetal, cfg.isLeft ? 0.085 : -0.085, 0.02, -0.05);
        suspensionGroup.add(strut);

        // Dynamic articulating control arm (stored on wheel & updated every frame so it never floats!)
        const controlArm = addMesh(
          suspensionGroup,
          new THREE.BoxGeometry(0.055, 0.055, 0.58),
          MAT.gunmetal,
          sx,
          tireR + 0.02,
          cfg.isFront ? cfg.lz - 0.28 : cfg.lz + 0.28
        );

        return {
          ...cfg,
          suspNode,
          steerPivot,
          spinHub,
          strut,
          controlArm,
          armX: sx,
          worldY: tireR,
          velY: 0,
          spinAngle: 0,
          grounded: true,
          wasGrounded: true
        };
      });

      return {
        root,
        sprungBody,
        groups: { frameGroup, drivetrainGroup, engineGroup, bodyGroup, hoodGroup, interiorGroup, cabGroup, axlesGroup, suspensionGroup, wheelsGroup },
        kits: { roofKitGroup, lightbarKitGroup, spoilerKitGroup },
        headlights,
        engineFan,
        steeringWheelPivot,
        frontAxleMesh,
        rearAxleMesh,
        wheels,
        metrics: { L, W, H, tireR, wb, frontZ, rearZ, trackHalfX, trackWidth, hullW, beltY, roofY, frameY, engZ, hoodStartZ, baseClearance }
      };
    }

    // =========================================================================
    // 6. THREE-VIEW MODES (SHOWCASE / WIREFRAME / CRYSTAL-CLEAR HOLLOW X-RAY)
    // =========================================================================
    function easeInOutCubic(t) {
      return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
    }

    function createViewModes({ root, highlightObjects, fadeDuration = 0.35, edgeThreshold = 22, initialMode = 'showcase' }) {
      const buttons = Array.from(document.querySelectorAll('#view-modes .view-btn'));
      const legendItems = Array.from(document.querySelectorAll('#color-legend .legend-item'));

      // Pre-built shared line materials (zero per-click shader stutter)
      const wireframeLineMat = new THREE.LineBasicMaterial({
        color: 0x38bdf8,
        transparent: true,
        opacity: 0
      });
      // Subtle cyan/slate silhouette edges shown on outer shell in X-Ray mode so hollow form stays crisp
      const xrayEdgeMat = new THREE.LineBasicMaterial({
        color: 0x7dd3fc,
        transparent: true,
        opacity: 0
      });

      // Crystal-clear hollow X-Ray shell (FrontSide + depthWrite: false avoids murky overlapping layers)
      const xrayShellMat = new THREE.MeshLambertMaterial({
        color: 0x94a3b8,
        emissive: 0x1e293b,
        transparent: true,
        opacity: 0.10,
        depthWrite: false,
        side: THREE.FrontSide
      });

      // Glowing vibrant orange highlight for Engine, Drivetrain, Axles & Suspension
      const xrayHighlightMat = new THREE.MeshLambertMaterial({
        color: 0xf97316,
        emissive: 0xea580c,
        emissiveIntensity: 0.72,
        transparent: true,
        opacity: 0.96,
        depthWrite: true
      });

      const hiddenSurfaceMat = new THREE.MeshBasicMaterial({ visible: false });

      const highlightedMeshes = new Set();
      for (const obj of highlightObjects) {
        if (!obj) continue;
        obj.traverse((c) => { if (c.isMesh) highlightedMeshes.add(c); });
      }

      const fadeMaterialCache = new Map();
      const fadeMaterials = [];
      function getFadeVariant(material) {
        if (Array.isArray(material)) return material.map(getFadeVariant);
        if (!fadeMaterialCache.has(material)) {
          const clone = material.clone();
          clone.transparent = true;
          clone.userData.baseOpacity = material.opacity ?? 1;
          fadeMaterialCache.set(material, clone);
          fadeMaterials.push(clone);
        }
        return fadeMaterialCache.get(material);
      }

      const entries = [];
      const shellLines = [];
      const highlightLines = [];

      root.traverse((child) => {
        if (!child.isMesh || !child.geometry) return;
        const isHighlighted = highlightedMeshes.has(child);

        // Compile EdgesGeometry once per mesh at vehicle build time
        const edgesGeo = new THREE.EdgesGeometry(child.geometry, edgeThreshold);
        const lines = new THREE.LineSegments(edgesGeo, wireframeLineMat);
        lines.visible = false;
        lines.raycast = () => {};
        child.add(lines);

        if (isHighlighted) highlightLines.push(lines);
        else shellLines.push(lines);

        entries.push({
          mesh: child,
          originalMaterial: child.material,
          fadeMaterial: getFadeVariant(child.material),
          originalRenderOrder: child.renderOrder,
          isHighlighted
        });
      });

      let targetMode = 'showcase';
      let surfaceMode = 'showcase';
      let surfaceAlpha = 1;
      let wireframeAlpha = 0;
      let activeTag = 'original';
      let activeLineMode = 'none';
      let isTransitioning = false;

      function applyTag(tag) {
        if (activeTag === tag) return;
        activeTag = tag;
        for (let i = 0; i < entries.length; i++) {
          const e = entries[i];
          if (tag === 'original') {
            e.mesh.material = e.originalMaterial;
            e.mesh.renderOrder = e.originalRenderOrder;
          } else if (tag === 'fade') {
            e.mesh.material = e.fadeMaterial;
            e.mesh.renderOrder = e.originalRenderOrder;
          } else if (tag === 'xray') {
            e.mesh.material = e.isHighlighted ? xrayHighlightMat : xrayShellMat;
            e.mesh.renderOrder = e.isHighlighted ? 3 : 1;
          } else if (tag === 'hidden') {
            e.mesh.material = hiddenSurfaceMat;
            e.mesh.renderOrder = e.originalRenderOrder;
          }
        }
      }

      function applyLineState(mode, opacityVal) {
        if (mode === 'wireframe') {
          wireframeLineMat.opacity = opacityVal * 0.88;
          if (activeLineMode !== 'wireframe') {
            activeLineMode = 'wireframe';
            for (let i = 0; i < shellLines.length; i++) {
              shellLines[i].material = wireframeLineMat;
              shellLines[i].visible = true;
            }
            for (let i = 0; i < highlightLines.length; i++) {
              highlightLines[i].material = wireframeLineMat;
              highlightLines[i].visible = true;
            }
          }
        } else if (mode === 'xray') {
          xrayEdgeMat.opacity = opacityVal * 0.24;
          if (activeLineMode !== 'xray') {
            activeLineMode = 'xray';
            for (let i = 0; i < shellLines.length; i++) {
              shellLines[i].material = xrayEdgeMat;
              shellLines[i].visible = true;
            }
            for (let i = 0; i < highlightLines.length; i++) {
              highlightLines[i].visible = false; // Keep glowing orange internals clean
            }
          }
        } else {
          if (activeLineMode !== 'none') {
            activeLineMode = 'none';
            for (let i = 0; i < shellLines.length; i++) shellLines[i].visible = false;
            for (let i = 0; i < highlightLines.length; i++) highlightLines[i].visible = false;
          }
        }
      }

      function updateUI(mode) {
        for (const b of buttons) b.classList.toggle('active', b.dataset.mode === mode);
        for (const item of legendItems) {
          const modes = item.dataset.modes.split(',');
          item.classList.toggle('active', mode === 'showcase' || modes.includes(mode));
        }
      }

      function setMode(mode) {
        currentViewModeName = mode;
        if (mode === targetMode) { updateUI(mode); return; }
        targetMode = mode;
        isTransitioning = true;
        updateUI(mode);
      }

      function syncColorChange(srcMat) {
        const clone = fadeMaterialCache.get(srcMat);
        if (clone) {
          clone.color.copy(srcMat.color);
          clone.roughness = srcMat.roughness;
          clone.metalness = srcMat.metalness;
        }
      }

      function update(dt) {
        if (!isTransitioning) return;
        const step = Math.min(dt, 0.1) / fadeDuration;

        if (targetMode === 'wireframe') {
          wireframeAlpha = Math.min(1, wireframeAlpha + step);
          surfaceAlpha = Math.max(0, surfaceAlpha - step);
        } else {
          wireframeAlpha = Math.max(0, wireframeAlpha - step);
          if (surfaceMode !== targetMode) {
            surfaceAlpha = Math.max(0, surfaceAlpha - step * 2);
            if (surfaceAlpha === 0) surfaceMode = targetMode;
          } else {
            const ramp = wireframeAlpha > 0 ? step : step * 2;
            surfaceAlpha = Math.min(1, surfaceAlpha + ramp);
          }
        }

        const ew = easeInOutCubic(wireframeAlpha);
        const es = easeInOutCubic(surfaceAlpha);

        // Update surfaces
        if (surfaceAlpha <= 0.005) {
          applyTag('hidden');
        } else if (surfaceMode === 'xray') {
          applyTag('xray');
          xrayShellMat.opacity = 0.10 * es;
          xrayHighlightMat.opacity = 0.96 * es;
        } else if (surfaceAlpha >= 0.995 && targetMode === 'showcase' && wireframeAlpha === 0) {
          applyTag('original');
        } else {
          applyTag('fade');
          for (let i = 0; i < fadeMaterials.length; i++) {
            fadeMaterials[i].opacity = fadeMaterials[i].userData.baseOpacity * es;
          }
        }

        // Update edge lines (Wireframe bright blue vs X-Ray subtle hollow silhouette edges)
        if (ew > 0.005) {
          applyLineState('wireframe', ew);
        } else if (surfaceMode === 'xray' && es > 0.02) {
          applyLineState('xray', es);
        } else {
          applyLineState('none', 0);
        }

        const done =
          (targetMode === 'wireframe' && wireframeAlpha === 1 && surfaceAlpha === 0) ||
          (targetMode !== 'wireframe' && wireframeAlpha === 0 && surfaceMode === targetMode && surfaceAlpha === 1);
        if (done) isTransitioning = false;
      }

      function dispose() {
        wireframeLineMat.dispose();
        xrayEdgeMat.dispose();
        xrayShellMat.dispose();
        xrayHighlightMat.dispose();
        hiddenSurfaceMat.dispose();
        for (const m of fadeMaterials) m.dispose();
      }

      updateUI(initialMode);
      if (initialMode !== 'showcase') setMode(initialMode);

      return { setMode, update, syncColorChange, dispose };
    }

    document.querySelectorAll('#view-modes .view-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        if (activeViewModes) activeViewModes.setMode(btn.dataset.mode);
      });
    });

    // =========================================================================
    // 7. 3-SECOND EXPLODED VIEW CONTROLLER (7 ASSEMBLIES + LIVE SVG CALLOUTS)
    // =========================================================================
    const SVG_NS = 'http://www.w3.org/2000/svg';
    const explodeBtn     = document.getElementById('explode-btn');
    const calloutOverlay = document.getElementById('callout-overlay');
    const calloutSvg     = document.getElementById('callout-lines');

    function createExplodedController(rig) {
      calloutOverlay.querySelectorAll('.part-label').forEach((el) => el.remove());
      calloutSvg.innerHTML = '';

      const m = rig.metrics;
      const g = rig.groups;
      const stateEx = { active: false, progress: 0, eased: 0, duration: 3.0 };

      // 7 Canonical Assemblies — Engine pops straight UP out of the open hood bay!
      const parts = [
        { name: 'Cab',             object: g.cabGroup,           offset: new THREE.Vector3(0,  1.92, -0.16), anchor: new THREE.Vector3(m.hullW * 0.36, m.roofY - 0.16, -0.25), labelOffset: { x:  72, y: -32 } },
        { name: 'Body & Interior', object: g.bodyGroup,          offset: new THREE.Vector3(0,  0.46,  0.00), anchor: new THREE.Vector3(-m.hullW * 0.44, m.beltY - 0.18, -0.45), labelOffset: { x: -78, y: -16 } },
        { name: 'Engine',          object: g.engineGroup,        offset: new THREE.Vector3(0,  1.42,  0.08), anchor: new THREE.Vector3(0, m.frameY + 0.56, m.engZ),               labelOffset: { x:  72, y: -30 } },
        { name: 'Frame',           object: g.frameGroup,         offset: new THREE.Vector3(0, -0.06,  0.00), anchor: new THREE.Vector3(-m.hullW * 0.22, m.frameY, 0.15),          labelOffset: { x: -78, y:  10 } },
        { name: 'Suspension',      object: g.suspensionGroup,    offset: new THREE.Vector3(0, -0.46,  0.00), anchor: new THREE.Vector3(m.trackHalfX * 0.66, m.tireR + 0.24, m.frontZ), labelOffset: { x: 74, y: 12 } },
        { name: 'Axles',           object: g.axlesGroup,         offset: new THREE.Vector3(0, -0.88,  0.00), anchor: new THREE.Vector3(0, m.tireR, m.rearZ),                      labelOffset: { x: -76, y:  28 } },
        { name: 'Wheels',          object: rig.wheels[0].suspNode, offset: null,                             anchor: new THREE.Vector3(0.05, 0, 0),                               labelOffset: { x:  70, y:  30 } }
      ];

      const entries = parts.map((p) => {
        const labelEl = document.createElement('div');
        labelEl.className = 'part-label';
        labelEl.textContent = p.name;
        labelEl.style.opacity = '0';
        calloutOverlay.appendChild(labelEl);

        const dot = document.createElementNS(SVG_NS, 'circle');
        dot.setAttribute('r', '3.2');
        dot.setAttribute('fill', '#f8fafc');
        dot.setAttribute('stroke', '#12161a');
        dot.setAttribute('stroke-width', '1.2');

        const line = document.createElementNS(SVG_NS, 'polyline');
        line.setAttribute('fill', 'none');
        line.setAttribute('stroke', 'rgba(18, 22, 26, 0.72)');
        line.setAttribute('stroke-width', '1.25');

        const sg = document.createElementNS(SVG_NS, 'g');
        sg.style.opacity = '0';
        sg.appendChild(line);
        sg.appendChild(dot);
        calloutSvg.appendChild(sg);

        return { ...p, labelEl, dot, line, svgGroup: sg };
      });

      const tmpProj = new THREE.Vector3();

      function setActive(flag) {
        if (flag && isDriveMode) setDriveMode(false);
        stateEx.active = flag;
        explodeBtn.textContent = flag ? 'Assemble' : 'Exploded View';
        explodeBtn.classList.toggle('bg-blue-600', flag);
      }

      function update(dt) {
        const target = stateEx.active ? 1 : 0;
        if (stateEx.progress !== target) {
          const step = Math.min(dt, 0.1) / stateEx.duration;
          stateEx.progress = stateEx.active
            ? Math.min(1, stateEx.progress + step)
            : Math.max(0, stateEx.progress - step);
        }
        const eased = easeInOutCubic(stateEx.progress);
        stateEx.eased = eased;

        for (let i = 0; i < entries.length; i++) {
          const e = entries[i];
          if (e.offset) e.object.position.copy(e.offset).multiplyScalar(eased);
        }

        // Lift & tilt the hood lid cleanly above the engine bay so the V8 pops up realistically
        if (g.hoodGroup) {
          g.hoodGroup.position.set(0, 1.18 * eased, 0.28 * eased);
          g.hoodGroup.rotation.x = -0.18 * eased;
        }

        const opacity = THREE.MathUtils.clamp((eased - 0.30) / 0.45, 0, 1);
        const rect = renderer.domElement.getBoundingClientRect();

        for (let i = 0; i < entries.length; i++) {
          const e = entries[i];
          if (opacity <= 0.01) {
            e.labelEl.style.opacity = '0';
            e.svgGroup.style.opacity = '0';
            continue;
          }
          e.object.updateWorldMatrix(true, false);
          tmpProj.copy(e.anchor).applyMatrix4(e.object.matrixWorld);
          tmpProj.project(camera);

          if (tmpProj.z > 1) {
            e.labelEl.style.opacity = '0';
            e.svgGroup.style.opacity = '0';
            continue;
          }
          const x = rect.left + (tmpProj.x * 0.5 + 0.5) * rect.width;
          const y = rect.top + (-tmpProj.y * 0.5 + 0.5) * rect.height;
          const { x: dx, y: dy } = e.labelOffset;

          // Keep callout endpoints cleanly inside the viewport bounds
          const endX = THREE.MathUtils.clamp(x + dx, 84, rect.width - 110);
          const endY = THREE.MathUtils.clamp(y + dy, 74, rect.height - 64);
          const elbowX = x + (endX - x) * 0.58;

          e.dot.setAttribute('cx', x);
          e.dot.setAttribute('cy', y);
          e.line.setAttribute('points', `${x},${y} ${elbowX},${endY} ${endX},${endY}`);
          e.svgGroup.style.opacity = opacity.toFixed(3);

          e.labelEl.style.opacity = opacity.toFixed(3);
          e.labelEl.style.top = `${endY}px`;
          if (endX >= x) {
            e.labelEl.style.left = `${endX + 6}px`;
            e.labelEl.style.transform = 'translate(0, -50%)';
          } else {
            e.labelEl.style.left = `${endX - 6}px`;
            e.labelEl.style.transform = 'translate(-100%, -50%)';
          }
        }
      }

      function dispose() {
        setActive(false);
        calloutOverlay.querySelectorAll('.part-label').forEach((el) => el.remove());
        calloutSvg.innerHTML = '';
      }

      return { state: stateEx, setActive, update, dispose };
    }

    explodeBtn.addEventListener('click', () => {
      if (activeExploded) activeExploded.setActive(!activeExploded.state.active);
    });

    // =========================================================================
    // 8. INSTANCED 3D MUD, DIRT & DEBRIS PARTICLE SYSTEM
    // =========================================================================
    const MAX_PARTICLES = 240;
    const pMesh = new THREE.InstancedMesh(
      new THREE.DodecahedronGeometry(0.085, 0),
      new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.95, flatShading: true }),
      MAX_PARTICLES
    );
    pMesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage);
    pMesh.frustumCulled = false;
    scene.add(pMesh);

    const mudPalette = [
      new THREE.Color(0x473829),
      new THREE.Color(0x5e4c3a),
      new THREE.Color(0x7d6b54),
      new THREE.Color(0x696760)
    ];
    const particles = [];
    const dummy = new THREE.Object3D();
    for (let i = 0; i < MAX_PARTICLES; i++) {
      particles.push({ active: false, x: 0, y: -50, z: 0, vx: 0, vy: 0, vz: 0, rx: 0, ry: 0, rz: 0, vrx: 0, vry: 0, vrz: 0, scale: 1, life: 0, maxLife: 1, isDust: false });
      pMesh.setColorAt(i, mudPalette[i % mudPalette.length]);
      dummy.position.set(0, -50, 0);
      dummy.scale.setScalar(0.0001);
      dummy.updateMatrix();
      pMesh.setMatrixAt(i, dummy.matrix);
    }
    pMesh.instanceColor.needsUpdate = true;

    let pCursor = 0;
    function spawnTireDebris(wx, wy, wz, fwdX, fwdZ, speed, throttleMag, isDust) {
      const p = particles[pCursor];
      pCursor = (pCursor + 1) % MAX_PARTICLES;
      const rightX = -fwdZ, rightZ = fwdX;
      const dirSign = speed >= -0.2 ? 1 : -1;
      const kick = (2.2 + Math.abs(speed) * 0.42 + throttleMag * 2.5) * (0.7 + Math.random() * 0.6);
      const spread = (Math.random() - 0.5) * 2.1;

      p.active = true;
      p.isDust = isDust;
      p.x = wx - fwdX * dirSign * 0.36 + rightX * (Math.random() - 0.5) * 0.28;
      p.y = wy + 0.08 + Math.random() * 0.14;
      p.z = wz - fwdZ * dirSign * 0.36 + rightZ * (Math.random() - 0.5) * 0.28;
      p.vx = -fwdX * dirSign * kick + rightX * spread;
      p.vy = (isDust ? 1.4 : 2.1) + Math.min(3.8, Math.abs(speed) * 0.18 + throttleMag * 1.4) * (0.5 + Math.random() * 0.8);
      p.vz = -fwdZ * dirSign * kick + rightZ * spread;
      p.rx = Math.random() * Math.PI; p.ry = Math.random() * Math.PI; p.rz = Math.random() * Math.PI;
      p.vrx = (Math.random() - 0.5) * 14; p.vry = (Math.random() - 0.5) * 14; p.vrz = (Math.random() - 0.5) * 14;
      p.scale = isDust ? (1.2 + Math.random() * 1.3) : (0.45 + Math.random() * 0.85);
      p.life = 0;
      p.maxLife = isDust ? (0.55 + Math.random() * 0.42) : (0.5 + Math.random() * 0.52);
    }

    function updateParticles(dt) {
      let dirty = false;
      for (let i = 0; i < MAX_PARTICLES; i++) {
        const p = particles[i];
        if (!p.active) continue;
        dirty = true;
        p.life += dt;
        if (p.life >= p.maxLife) {
          p.active = false;
          dummy.position.set(0, -50, 0);
          dummy.scale.setScalar(0.0001);
          dummy.updateMatrix();
          pMesh.setMatrixAt(i, dummy.matrix);
          continue;
        }
        const grav = p.isDust ? -2.2 : -11.5;
        const drag = p.isDust ? 0.94 : 0.985;
        p.vx *= drag; p.vz *= drag; p.vy += grav * dt;
        p.x += p.vx * dt; p.y += p.vy * dt; p.z += p.vz * dt;

        const gh = getBaseTerrainHeight(p.x, p.z);
        if (!p.isDust && p.y < gh + 0.04) {
          p.y = gh + 0.04;
          p.vy = -p.vy * 0.25;
          p.vx *= 0.55; p.vz *= 0.55;
        }
        p.rx += p.vrx * dt; p.ry += p.vry * dt; p.rz += p.vrz * dt;
        const t = p.life / p.maxLife;
        const s = p.isDust ? p.scale * (0.6 + t * 1.4) * (1 - t) : p.scale * (1 - t * t);
        dummy.position.set(p.x, p.y, p.z);
        dummy.rotation.set(p.rx, p.ry, p.rz);
        dummy.scale.setScalar(Math.max(0.001, s));
        dummy.updateMatrix();
        pMesh.setMatrixAt(i, dummy.matrix);
      }
      if (dirty) pMesh.instanceMatrix.needsUpdate = true;
    }

    // =========================================================================
    // 9. SHOWROOM UI, COUNT-UP SPECS, PAINTS, TRIMS & STUDIO GARAGE
    // =========================================================================
    const elCategory  = document.getElementById('vehicle-category');
    const elTitle     = document.getElementById('vehicle-title');
    const elTagline   = document.getElementById('vehicle-tagline');
    const elArchTag   = document.getElementById('archetype-tag');
    const elPresetBar = document.getElementById('preset-bar');
    const elPaintPick = document.getElementById('paint-picker');
    const elPaintName = document.getElementById('paint-name');
    const elTrimList  = document.getElementById('trim-list');
    const elTrimBadge = document.getElementById('trim-badge');
    const elPrice     = document.getElementById('configured-price');
    const elGarageSrc = document.getElementById('garage-source');

    const specEls = {
      hp:        document.getElementById('spec-hp'),
      speed:     document.getElementById('spec-speed'),
      clearance: document.getElementById('spec-clearance'),
      length:    document.getElementById('spec-length')
    };

    const specAnim = {
      from: { hp: 0, speed: 0, clearance: 0, length: 0 },
      to:   { hp: 420, speed: 85, clearance: 40, length: 5.64 },
      curr: { hp: 0, speed: 0, clearance: 0, length: 0 },
      t: 0,
      duration: 1.35,
      running: true
    };

    function animateSpecsTo(trim, lengthM, duration = 0.75, fromZero = false) {
      specAnim.from = fromZero ? { hp: 0, speed: 0, clearance: 0, length: 0 } : { ...specAnim.curr };
      specAnim.to = {
        hp: trim.hp,
        speed: trim.topKmh,
        clearance: trim.clearanceCm,
        length: lengthM
      };
      specAnim.t = 0;
      specAnim.duration = duration;
      specAnim.running = true;
    }

    function updateSpecCounters(dt) {
      if (!specAnim.running) return;
      specAnim.t = Math.min(1, specAnim.t + dt / specAnim.duration);
      const e = 1 - Math.pow(1 - specAnim.t, 4);
      for (const k of ['hp', 'speed', 'clearance', 'length']) {
        specAnim.curr[k] = specAnim.from[k] + (specAnim.to[k] - specAnim.from[k]) * e;
      }
      specEls.hp.textContent = Math.round(specAnim.curr.hp).toString();
      specEls.speed.textContent = Math.round(specAnim.curr.speed).toString();
      specEls.clearance.textContent = Math.round(specAnim.curr.clearance).toString();
      specEls.length.textContent = specAnim.curr.length.toFixed(2);
      if (specAnim.t >= 1) specAnim.running = false;
    }

    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-text').textContent = msg;
      toast.classList.remove('hidden-toast');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.add('hidden-toast'), 3400);
    }

    function applyPaint(idx) {
      const paint = activeBlueprint.paints[idx] || activeBlueprint.paints[0];
      activePaintIdx = idx;
      elPaintName.textContent = paint.name;
      MAT.armor.color.setHex(parseHexColor(paint.baseHex, 0x5A5D4C));
      MAT.armorHighlight.color.setHex(parseHexColor(paint.highlightHex, 0x6F735E));
      if (activeViewModes) {
        activeViewModes.syncColorChange(MAT.armor);
        activeViewModes.syncColorChange(MAT.armorHighlight);
      }
      Array.from(elPaintPick.children).forEach((b, i) => b.classList.toggle('active', i === idx));
    }

    function applyTrim(idx, fromZero = false) {
      const trim = activeBlueprint.trims[idx] || activeBlueprint.trims[0];
      activeTrimIdx = idx;
      elTrimBadge.textContent = trim.badge;
      elPrice.textContent = '$' + Math.round(trim.price).toLocaleString('en-US');

      MAT.rimMetal.color.setHex(parseHexColor(trim.rimHex, 0x3B3E3D));
      if (activeViewModes) activeViewModes.syncColorChange(MAT.rimMetal);

      if (activeRig) {
        activeRig.kits.roofKitGroup.visible     = !!trim.roofKit;
        activeRig.kits.lightbarKitGroup.visible = !!trim.lightbarKit;
        activeRig.kits.spoilerKitGroup.visible  = !!trim.spoilerKit;
      }

      PHYS.maxForwardSpeed = THREE.MathUtils.clamp((trim.topKmh || 90) / 3.6, 15, 55);
      PHYS.engineAccel     = THREE.MathUtils.clamp(trim.accel || 6.0, 4.0, 14.5);

      Array.from(elTrimList.children).forEach((c, i) => c.classList.toggle('active', i === idx));
      animateSpecsTo(trim, activeBlueprint.dimensions.lengthM, fromZero ? 1.35 : 0.65, fromZero);
    }

    function renderPresetBar() {
      elPresetBar.innerHTML = '';
      elGarageSrc.textContent = galleryBlueprints.length > 4
        ? `${galleryBlueprints.length} Vehicles • AI Active`
        : '4 Presets + AI';

      galleryBlueprints.forEach((bp) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'preset-pill' + (bp.id === activeBlueprint.id ? ' active' : '');
        btn.textContent = bp.isCustomAI ? `✦ ${bp.shortLabel}` : bp.shortLabel;
        btn.addEventListener('click', () => {
          if (bp.id !== activeBlueprint.id) loadVehicleBlueprint(bp);
        });
        elPresetBar.appendChild(btn);
      });
    }

    function loadVehicleBlueprint(bp, isInitialLoad = false) {
      activeBlueprint = bp;
      activePaintIdx = 0;
      activeTrimIdx = 0;

      elCategory.textContent = bp.category;
      elTitle.textContent = bp.name;
      elTagline.textContent = bp.tagline;
      elArchTag.textContent = `${bp.archetype} • 4×4`;

      elPaintPick.innerHTML = '';
      bp.paints.slice(0, 5).forEach((p, idx) => {
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'paint-swatch' + (idx === 0 ? ' active' : '');
        b.title = p.name;
        b.setAttribute('aria-label', p.name);
        b.style.background = p.baseHex;
        b.addEventListener('click', () => applyPaint(idx));
        elPaintPick.appendChild(b);
      });

      elTrimList.innerHTML = '';
      bp.trims.slice(0, 3).forEach((t, idx) => {
        const card = document.createElement('button');
        card.type = 'button';
        card.className = 'trim-card' + (idx === 0 ? ' active' : '');
        card.innerHTML = `
          <div class="flex justify-between items-center mb-0.5">
            <span class="text-xs font-extrabold text-slate-950">${t.name}</span>
            <span class="text-xs font-extrabold text-slate-950 tabular-nums">$${Math.round(t.price).toLocaleString('en-US')}</span>
          </div>
          <div class="text-[10.5px] leading-snug text-slate-500">${t.desc}</div>
        `;
        card.addEventListener('click', () => applyTrim(idx, false));
        elTrimList.appendChild(card);
      });

      renderPresetBar();

      // Dispose previous 3D rig cleanly & build new hollow parametric rig
      disposeRig(activeRig);
      activeRig = buildVehicleFromBlueprint(bp);

      // Re-attach View Modes (Showcase / Wireframe / Crystal-Clear X-Ray) & Exploded View
      activeViewModes = createViewModes({
        root: activeRig.root,
        highlightObjects: [
          activeRig.groups.engineGroup,
          activeRig.groups.drivetrainGroup,
          activeRig.groups.axlesGroup,
          activeRig.groups.suspensionGroup
        ],
        fadeDuration: 0.35,
        initialMode: currentViewModeName
      });

      activeExploded = createExplodedController(activeRig);

      applyPaint(0);
      applyTrim(0, true);
      resetVehicle(true);

      if (!isInitialLoad) {
        showToast(`Loaded ${bp.name} on showroom pad`);
      }
    }

    // =========================================================================
    // 10. HEAVY 4×4 VEHICLE PHYSICS, SUSPENSION, CONTROLS & GAMEPAD
    // =========================================================================
    const state = {
      x: 0, z: 0, yaw: 0,
      speed: 0, prevSpeed: 0, steerAngle: 0,
      bodyY: 0, bodyVelY: 0,
      pitch: 0, pitchVel: 0,
      roll: 0, rollVel: 0,
      airTime: 0, camShake: 0,
      throttleInput: 0, brakeInput: 0, steerInput: 0, handbrake: false
    };

    const PHYS = {
      maxForwardSpeed: 23.6,
      maxReverseSpeed: -8.5,
      maxSteerAngle: 0.54,
      steerSpeed: 2.6,
      steerReturn: 3.6,
      engineAccel: 5.4,
      brakeDecel: 22.5,
      handbrakeDecel: 28.0,
      rollingDrag: 0.92,
      aeroDrag: 0.010,
      slopeGravity: 9.2,
      gravity: 24.5,
      wheelSpringK: 138.0,
      wheelDamperC: 17.5,
      bodySpringK: 58.0,
      bodyDamperC: 9.8,
      pitchSpringK: 56.0,
      pitchDamperC: 8.6,
      rollSpringK: 58.0,
      rollDamperC: 9.0,
      maxSuspTravel: 0.28
    };

    let isDriveMode = false;
    const keys = {};
    const touchInput = { left: false, right: false, gas: false, brake: false };

    if ('ontouchstart' in window || navigator.maxTouchPoints > 0) {
      document.body.classList.add('is-touch');
    }

    const driveCtaBtn  = document.getElementById('drive-cta');
    const exitDriveBtn = document.getElementById('exit-drive-btn');
    const resetBtn     = document.getElementById('reset-btn');
    const driveHintsEl = document.getElementById('drive-hints');
    const speedValueEl = document.getElementById('speed-value');
    const gearPillEl   = document.getElementById('gear-pill');
    const rpmFillEl    = document.getElementById('rpm-fill');
    const gpPillEl     = document.getElementById('gp-pill');

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.06;
    controls.enablePan = false;
    controls.minDistance = 4.2;
    controls.maxDistance = 19.5;
    controls.minPolarAngle = 0.14;
    controls.maxPolarAngle = Math.PI / 2 - 0.04;
    controls.autoRotate = true;
    controls.autoRotateSpeed = 0.62;

    let idleTimer = null;
    controls.addEventListener('start', () => {
      if (isDriveMode) return;
      if (idleTimer) clearTimeout(idleTimer);
      controls.autoRotate = false;
    });
    controls.addEventListener('end', () => {
      if (isDriveMode) return;
      if (idleTimer) clearTimeout(idleTimer);
      idleTimer = setTimeout(() => { if (!isDriveMode) controls.autoRotate = true; }, 2800);
    });

    function setDriveMode(enable) {
      isDriveMode = enable;
      document.body.classList.toggle('drive-mode', enable);
      container.classList.toggle('driving', enable);
      controls.enabled = !enable;
      exitDriveBtn.classList.toggle('hidden', !enable);
      resetBtn.classList.toggle('hidden', !enable);
      driveHintsEl.classList.toggle('hidden', !enable);
      driveHintsEl.classList.toggle('inline-flex', enable);

      if (enable) {
        if (activeExploded && activeExploded.state.active) activeExploded.setActive(false);
        if (idleTimer) clearTimeout(idleTimer);
        controls.autoRotate = false;
      } else {
        controls.target.set(state.x, state.bodyY + 1.15, state.z);
        controls.autoRotate = true;
      }
    }

    function resetVehicle(toOrigin = true) {
      if (!activeRig) return;
      if (toOrigin) { state.x = 0; state.z = 0; state.yaw = 0; }
      state.speed = 0; state.prevSpeed = 0; state.steerAngle = 0;
      const g0 = getGroundHeight(state.x, state.z);
      state.bodyY = g0; state.bodyVelY = 0;
      state.pitch = 0; state.pitchVel = 0;
      state.roll = 0; state.rollVel = 0;
      state.airTime = 0; state.camShake = 0;
      const tireR = activeRig.metrics.tireR;
      for (const w of activeRig.wheels) {
        const wx = state.x + w.lx * Math.cos(state.yaw) + w.lz * Math.sin(state.yaw);
        const wz = state.z - w.lx * Math.sin(state.yaw) + w.lz * Math.cos(state.yaw);
        w.worldY = getGroundHeight(wx, wz) + tireR;
        w.velY = 0;
        w.grounded = true;
        w.wasGrounded = true;
      }
      syncVehicleTransforms();
    }

    driveCtaBtn.addEventListener('click', () => setDriveMode(true));
    exitDriveBtn.addEventListener('click', () => {
      setDriveMode(false);
      resetVehicle(true);
      camera.position.copy(INITIAL_CAM_OFFSET);
      controls.target.set(0, 1.15, 0);
      controls.update();
    });
    resetBtn.addEventListener('click', () => resetVehicle(true));

    function bindTouchPad(id, prop) {
      const el = document.getElementById(id);
      if (!el) return;
      const on = (e) => { e.preventDefault(); touchInput[prop] = true; };
      const off = (e) => { e.preventDefault(); touchInput[prop] = false; };
      el.addEventListener('touchstart', on, { passive: false });
      el.addEventListener('touchend', off, { passive: false });
      el.addEventListener('touchcancel', off, { passive: false });
      el.addEventListener('mousedown', on);
      el.addEventListener('mouseup', off);
      el.addEventListener('mouseleave', off);
    }
    bindTouchPad('touch-left', 'left');
    bindTouchPad('touch-right', 'right');
    bindTouchPad('touch-gas', 'gas');
    bindTouchPad('touch-brake', 'brake');

    window.addEventListener('keydown', (e) => {
      if (!document.getElementById('upload-modal').classList.contains('hidden')) {
        if (e.code === 'Escape') closeUploadModal();
        return;
      }
      if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Space'].includes(e.code)) e.preventDefault();
      keys[e.code] = true;
      if (e.code === 'KeyT') setTimeOfDay(timeIndex + 1, true);
      if (e.code === 'KeyR' && isDriveMode) resetVehicle(true);
      if (e.code === 'Escape' && isDriveMode) setDriveMode(false);
      if (!isDriveMode && ['KeyW', 'KeyA', 'KeyS', 'KeyD', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(e.code)) {
        setDriveMode(true);
      }
    });
    window.addEventListener('keyup', (e) => { keys[e.code] = false; });

    function readInputs() {
      let throttle = touchInput.gas ? 1 : 0;
      let brake    = touchInput.brake ? 1 : 0;
      let steer    = (touchInput.left ? 1 : 0) - (touchInput.right ? 1 : 0);
      let handbrake = !!keys['Space'];

      if (keys['KeyW'] || keys['ArrowUp'])    throttle = 1;
      if (keys['KeyS'] || keys['ArrowDown'])  brake = 1;
      if (keys['KeyA'] || keys['ArrowLeft'])  steer += 1;
      if (keys['KeyD'] || keys['ArrowRight']) steer -= 1;

      const pads = navigator.getGamepads ? navigator.getGamepads() : [];
      let padConnected = false;
      for (let i = 0; i < pads.length; i++) {
        const gp = pads[i];
        if (!gp) continue;
        padConnected = true;
        const ax = gp.axes[0] || 0;
        if (Math.abs(ax) > 0.12) {
          const norm = (Math.abs(ax) - 0.12) / 0.88;
          steer = -Math.sign(ax) * Math.pow(norm, 1.25);
        }
        if (gp.buttons[14]?.pressed) steer = 1;
        if (gp.buttons[15]?.pressed) steer = -1;
        const rt = gp.buttons[7]?.value || 0;
        const lt = gp.buttons[6]?.value || 0;
        throttle = Math.max(throttle, rt, gp.buttons[0]?.pressed ? 1 : 0, gp.buttons[12]?.pressed ? 1 : 0);
        brake    = Math.max(brake, lt, gp.buttons[1]?.pressed ? 1 : 0, gp.buttons[13]?.pressed ? 1 : 0);
        if (gp.buttons[2]?.pressed || gp.buttons[4]?.pressed || gp.buttons[5]?.pressed) handbrake = true;
        if (!isDriveMode && (rt > 0.18 || lt > 0.18 || Math.abs(ax) > 0.4)) setDriveMode(true);
        break;
      }
      gpPillEl.classList.toggle('hidden', !padConnected);
      state.throttleInput = throttle;
      state.brakeInput = brake;
      state.steerInput = Math.max(-1, Math.min(1, steer));
      state.handbrake = handbrake;
    }

    let debrisAccum = 0;
    function stepPhysics(dt) {
      if (!activeRig) return;
      readInputs();

      const m = activeRig.metrics;
      const wheels = activeRig.wheels;

      // Spin procedural V8 cooling fan
      activeRig.engineFan.rotation.z += (6 + Math.abs(state.speed) * 1.4 + state.throttleInput * 14) * dt;

      const speedRatio = Math.min(1, Math.abs(state.speed) / PHYS.maxForwardSpeed);
      const maxDynSteer = PHYS.maxSteerAngle * (1.0 - speedRatio * 0.42);
      const targetSteer = isDriveMode ? state.steerInput * maxDynSteer : 0;
      const sRate = Math.abs(state.steerInput) > 0.05 ? PHYS.steerSpeed : PHYS.steerReturn;
      state.steerAngle += (targetSteer - state.steerAngle) * Math.min(1, sRate * dt);

      let accel = 0;
      const isBrakingVisual = isDriveMode && (state.handbrake || (state.brakeInput > 0.1 && state.speed > 0.6));

      if (isDriveMode) {
        if (state.handbrake) {
          if (Math.abs(state.speed) > 0.15) accel -= Math.sign(state.speed) * PHYS.handbrakeDecel;
          else state.speed = 0;
        } else {
          if (state.throttleInput > 0.02) {
            if (state.speed < -0.4) accel += PHYS.brakeDecel * state.throttleInput;
            else {
              const torque = Math.max(0.18, 1.0 - Math.pow(Math.max(0, state.speed) / PHYS.maxForwardSpeed, 1.35));
              accel += PHYS.engineAccel * torque * state.throttleInput;
            }
          }
          if (state.brakeInput > 0.02) {
            if (state.speed > 0.45) accel -= PHYS.brakeDecel * state.brakeInput;
            else {
              const rev = Math.max(0.2, 1.0 - Math.abs(Math.min(0, state.speed)) / Math.abs(PHYS.maxReverseSpeed));
              accel -= PHYS.engineAccel * 0.68 * rev * state.brakeInput;
            }
          }
        }
      } else {
        if (Math.abs(state.speed) > 0.05) accel -= Math.sign(state.speed) * 6.0;
        else state.speed = 0;
      }

      MAT.brakeLight.emissiveIntensity = isBrakingVisual ? 2.4 : 0.30;

      // Rolling resistance, aerodynamic drag & hill slope gravity
      if (Math.abs(state.speed) > 0.02) {
        accel -= Math.sign(state.speed) * PHYS.rollingDrag;
        accel -= state.speed * Math.abs(state.speed) * PHYS.aeroDrag;
      }
      accel += Math.sin(state.pitch) * PHYS.slopeGravity;

      state.prevSpeed = state.speed;
      state.speed += accel * dt;
      state.speed = THREE.MathUtils.clamp(state.speed, PHYS.maxReverseSpeed, PHYS.maxForwardSpeed);
      if (isDriveMode && state.throttleInput < 0.02 && state.brakeInput < 0.02 && Math.abs(state.speed) < 0.08) {
        state.speed = 0;
      }

      // Bicycle-model steering & world position update
      const yawRate = (state.speed / m.wb) * Math.tan(state.steerAngle);
      state.yaw += yawRate * dt;

      state.x += Math.sin(state.yaw) * state.speed * dt;
      state.z += Math.cos(state.yaw) * state.speed * dt;

      // Keep vehicle inside terrain basin
      const limit = TERRAIN_HALF - 8;
      if (Math.abs(state.x) > limit) { state.x = Math.sign(state.x) * limit; state.speed *= -0.25; }
      if (Math.abs(state.z) > limit) { state.z = Math.sign(state.z) * limit; state.speed *= -0.25; }

      // Tree trunk & large boulder collisions
      const vehRad = Math.max(1.05, m.W * 0.56);
      for (let i = 0; i < bigBoulders.length; i++) {
        const b = bigBoulders[i];
        const dx = state.x - b.x;
        const dz = state.z - b.z;
        const minD = b.radius + vehRad;
        const d2 = dx * dx + dz * dz;
        if (d2 < minD * minD && d2 > 0.0001) {
          const d = Math.sqrt(d2);
          const nx = dx / d, nz = dz / d;
          state.x = b.x + nx * minD;
          state.z = b.z + nz * minD;
          state.speed *= -0.22;
          state.camShake = Math.min(0.26, state.camShake + 0.12);
        }
      }

      // Independent 4-wheel snappy suspension, gravity droop & forceful touchdown impacts
      const cY = Math.cos(state.yaw), sY = Math.sin(state.yaw);
      let sumGroundY = 0;
      let groundedCount = 0;
      let totalImpactVel = 0;
      let frontImpact = 0;
      let rearImpact = 0;

      for (let i = 0; i < wheels.length; i++) {
        const w = wheels[i];
        w.wasGrounded = w.grounded;
        const wx = state.x + w.lx * cY + w.lz * sY;
        const wz = state.z - w.lx * sY + w.lz * cY;
        const groundY = getGroundHeight(wx, wz);
        const targetY = groundY + m.tireR;
        const gap = w.worldY - targetY;

        if (gap > 0.025) {
          w.grounded = false;
          // Gravity + unsprung suspension droop pushes wheel decisively down toward terrain
          const droopForce = Math.max(0, (state.bodyY + m.tireR - PHYS.maxSuspTravel * 0.65) - w.worldY) * 18.0;
          w.velY -= (PHYS.gravity + Math.max(0, -droopForce)) * dt;
          w.worldY += w.velY * dt;
          if (w.worldY <= targetY) {
            const impactSpeed = Math.max(0, -w.velY);
            w.worldY = targetY;
            w.grounded = true;
            // Snappy damped impact (no floaty moon-bounce)
            w.velY = Math.min(1.4, impactSpeed * 0.08);
            if (!w.wasGrounded && impactSpeed > 1.8) {
              totalImpactVel += impactSpeed;
              if (w.isFront) frontImpact += impactSpeed;
              else rearImpact += impactSpeed;
              const burst = Math.min(8, Math.floor(impactSpeed * 1.1));
              for (let k = 0; k < burst; k++) {
                spawnTireDebris(wx, groundY, wz, sY, cY, state.speed + 2.5, 0.9, k % 2 === 0);
              }
            }
          }
        } else {
          w.grounded = true;
          w.velY += ((targetY - w.worldY) * PHYS.wheelSpringK - w.velY * PHYS.wheelDamperC) * dt;
          w.worldY += w.velY * dt;
          if (w.worldY < targetY - 0.045) {
            w.worldY = targetY - 0.045;
            if (w.velY < 0) w.velY = 0;
          }
        }

        if (w.grounded) groundedCount++;
        sumGroundY += (w.worldY - m.tireR);

        const slip = (isDriveMode && state.throttleInput > 0.4 && Math.abs(state.speed) < 12) ? 1.18 : 1.0;
        w.spinAngle += (state.speed * slip * dt) / m.tireR;

        if (w.grounded && Math.abs(state.speed) > 1.2) {
          const intensity = (Math.abs(state.speed) / PHYS.maxForwardSpeed) + state.throttleInput * 0.45 + Math.abs(w.velY) * 0.35;
          debrisAccum += intensity * dt * 26;
          while (debrisAccum >= 1) {
            debrisAccum -= 1;
            spawnTireDebris(wx, groundY, wz, sY, cY, state.speed, state.throttleInput, Math.random() < 0.38);
          }
        }
      }

      // Sprung chassis heave: real gravity when airborne + forceful suspension compression on touchdown
      const avgGroundY = sumGroundY / 4;
      const trim = activeBlueprint.trims[activeTrimIdx] || activeBlueprint.trims[0];
      const baseClearCm = activeBlueprint.dimensions.clearanceCm || 35;
      const trimLift = THREE.MathUtils.clamp(((trim.clearanceCm || baseClearCm) - baseClearCm) * 0.01, -0.05, 0.14);
      const targetBodyY = avgGroundY + trimLift;

      if (groundedCount === 0) {
        state.airTime += dt;
        state.bodyVelY -= PHYS.gravity * dt;
        state.bodyY += state.bodyVelY * dt;
      } else {
        // Transfer landing impact momentum sharply into chassis suspension compression + camera thud
        if (totalImpactVel > 0.5 || state.airTime > 0.08) {
          const avgImp = totalImpactVel / Math.max(1, groundedCount);
          const airPunch = Math.min(8.5, avgImp * 0.62 + state.airTime * 4.2);
          state.bodyVelY -= airPunch;
          state.pitchVel += (frontImpact - rearImpact) * 0.075;
          state.camShake = Math.min(0.32, state.camShake + airPunch * 0.038);
          state.airTime = 0;
        }
        const supportScale = 0.55 + 0.45 * (groundedCount / 4);
        state.bodyVelY += ((targetBodyY - state.bodyY) * PHYS.bodySpringK * supportScale - state.bodyVelY * PHYS.bodyDamperC) * dt;
        state.bodyY += state.bodyVelY * dt;
      }

      // Hard bump-stop clamp so heavy landings visibly compress without clipping underground
      const maxCompress = 0.22;
      if (state.bodyY < targetBodyY - maxCompress) {
        state.bodyY = targetBodyY - maxCompress;
        if (state.bodyVelY < 0) state.bodyVelY = -state.bodyVelY * 0.12;
      }

      const frontAvg = (wheels[0].worldY + wheels[1].worldY) * 0.5;
      const rearAvg  = (wheels[2].worldY + wheels[3].worldY) * 0.5;
      const leftAvg  = (wheels[0].worldY + wheels[2].worldY) * 0.5;
      const rightAvg = (wheels[1].worldY + wheels[3].worldY) * 0.5;

      const longAccel = (state.speed - state.prevSpeed) / Math.max(dt, 0.001);
      const latAccel  = state.speed * yawRate;

      // Snappy shock-brake nose dive & acceleration squat
      const brakeShockGain = isBrakingVisual ? 0.0145 : 0.0085;
      const targetPitch = -Math.atan2(frontAvg - rearAvg, m.wb) - Math.max(-0.12, Math.min(0.14, longAccel * brakeShockGain));
      const targetRoll  =  Math.atan2(leftAvg - rightAvg, m.trackWidth) + Math.max(-0.13, Math.min(0.13, latAccel * 0.016));

      if (isBrakingVisual && Math.abs(state.speed) > 2.5) {
        state.bodyVelY -= 1.4 * dt; // Crisp front suspension load under hard braking
      }

      state.pitchVel += ((targetPitch - state.pitch) * PHYS.pitchSpringK - state.pitchVel * PHYS.pitchDamperC) * dt;
      state.pitch += state.pitchVel * dt;

      state.rollVel += ((targetRoll - state.roll) * PHYS.rollSpringK - state.rollVel * PHYS.rollDamperC) * dt;
      state.roll += state.rollVel * dt;

      state.camShake = Math.max(0, state.camShake - dt * 1.45);

      syncVehicleTransforms();
    }

    function syncVehicleTransforms() {
      if (!activeRig) return;
      const m = activeRig.metrics;
      const wheels = activeRig.wheels;
      const ex = activeExploded ? activeExploded.state.eased : 0;

      // Lift rig cleanly into air during Exploded View
      activeRig.root.position.set(state.x, ex * 0.94, state.z);
      activeRig.root.rotation.set(0, state.yaw, 0);

      activeRig.sprungBody.position.set(0, state.bodyY, 0);
      activeRig.sprungBody.rotation.set(state.pitch, 0, state.roll);

      // Rotate interior steering wheel inside the hollow cockpit live with steering input!
      if (activeRig.steeringWheelPivot) {
        activeRig.steeringWheelPivot.rotation.z = -state.steerAngle * 3.4;
      }

      for (let i = 0; i < wheels.length; i++) {
        const w = wheels[i];
        const restLocalY = state.bodyY + m.tireR;
        const clampedY = Math.max(restLocalY - PHYS.maxSuspTravel, Math.min(restLocalY + PHYS.maxSuspTravel, w.worldY));

        w.suspNode.position.x = w.lx + Math.sign(w.lx) * 1.02 * ex;
        w.suspNode.position.y = clampedY - 0.62 * ex;

        if (w.isFront) {
          const ack = (state.steerAngle > 0 && w.isLeft) || (state.steerAngle < 0 && !w.isLeft) ? 1.08 : 0.94;
          w.steerPivot.rotation.y = state.steerAngle * ack;
        }
        w.spinHub.rotation.x = w.spinAngle;

        const topY = state.bodyY + m.frameY + 0.28;
        const botY = clampedY + 0.06;
        const len = Math.max(0.14, topY - botY);
        w.strut.position.y = (topY + botY) * 0.5;
        w.strut.scale.y = len / 0.36;

        // Articulate each suspension control arm between frame rail and wheel hub (fixes floating bars!)
        if (w.controlArm) {
          const mountY = state.bodyY + m.frameY - 0.05;
          const hubY   = clampedY;
          w.controlArm.position.set(w.armX, (mountY + hubY) * 0.5, w.isFront ? w.lz - 0.28 : w.lz + 0.28);
          w.controlArm.rotation.x = Math.atan2(hubY - mountY, 0.56) * (w.isFront ? -1 : 1);
        }
      }

      const flY = wheels[0].suspNode.position.y + 0.62 * ex;
      const frY = wheels[1].suspNode.position.y + 0.62 * ex;
      activeRig.frontAxleMesh.position.y = (flY + frY) * 0.5;
      activeRig.frontAxleMesh.rotation.z = Math.atan2(flY - frY, m.trackWidth);

      const rlY = wheels[2].suspNode.position.y + 0.62 * ex;
      const rrY = wheels[3].suspNode.position.y + 0.62 * ex;
      activeRig.rearAxleMesh.position.y = (rlY + rrY) * 0.5;
      activeRig.rearAxleMesh.rotation.z = Math.atan2(rlY - rrY, m.trackWidth);
    }

    // =========================================================================
    // 11. CHASE CAMERA, SHADOW FOLLOW & SPEEDOMETER HUD
    // =========================================================================
    const camLookSmooth = new THREE.Vector3();
    const desiredCamPos = new THREE.Vector3();
    const desiredLookAt = new THREE.Vector3();
    let camYaw = 0;

    function updateCameraAndHUD(dt) {
      sunLight.position.set(
        state.x + activeLightDir.x * 34,
        state.bodyY + activeLightDir.y * 34,
        state.z + activeLightDir.z * 34
      );
      sunLight.target.position.set(state.x, state.bodyY + 1.0, state.z);
      sunLight.target.updateMatrixWorld();

      const ex = activeExploded ? activeExploded.state.eased : 0;

      if (isDriveMode) {
        let diff = state.yaw - camYaw;
        while (diff >  Math.PI) diff -= Math.PI * 2;
        while (diff < -Math.PI) diff += Math.PI * 2;
        camYaw += diff * Math.min(1, 5.2 * dt);

        const pullback = Math.min(2.2, Math.abs(state.speed) * 0.075);
        desiredCamPos.set(
          state.x - Math.sin(camYaw) * (7.4 + pullback),
          state.bodyY + 2.85 + pullback * 0.14,
          state.z - Math.cos(camYaw) * (7.4 + pullback)
        );
        const camGround = getBaseTerrainHeight(desiredCamPos.x, desiredCamPos.z);
        if (desiredCamPos.y < camGround + 1.15) desiredCamPos.y = camGround + 1.15;

        desiredLookAt.set(
          state.x + Math.sin(state.yaw) * 2.4,
          state.bodyY + 1.35,
          state.z + Math.cos(state.yaw) * 2.4
        );
        camera.position.lerp(desiredCamPos, Math.min(1, 6.5 * dt));
        if (state.camShake > 0.004) {
          camera.position.y += (Math.random() - 0.5) * state.camShake * 0.45;
          camera.position.x += (Math.random() - 0.5) * state.camShake * 0.28;
        }
        camLookSmooth.lerp(desiredLookAt, Math.min(1, 9.5 * dt));
        camera.lookAt(camLookSmooth);
      } else {
        camYaw = state.yaw;
        const focusH = activeRig ? activeRig.metrics.H * 0.48 : 1.15;
        camLookSmooth.set(state.x, state.bodyY + focusH + ex * 0.85, state.z);
        controls.target.lerp(camLookSmooth, Math.min(1, 7.5 * dt));
        controls.update();
      }

      // Live KMPH Speedometer + Gear + RPM
      const kmph = Math.abs(state.speed) * 3.6;
      speedValueEl.textContent = Math.round(kmph).toString();

      let gear = 'P', rpmPct = 0;
      if (!isDriveMode && kmph < 0.5) {
        gear = 'P'; rpmPct = 0;
      } else if (state.speed < -0.3) {
        gear = 'R'; rpmPct = Math.min(100, (kmph / 28) * 90 + 12);
      } else if (kmph < 0.6 && state.throttleInput < 0.05) {
        gear = 'N'; rpmPct = 10;
      } else {
        const top = PHYS.maxForwardSpeed * 3.6;
        const thresholds = [top * 0.22, top * 0.42, top * 0.64, top * 0.84, top * 1.05];
        let g = 0;
        while (g < thresholds.length - 1 && kmph > thresholds[g]) g++;
        gear = 'D' + (g + 1);
        const lo = g === 0 ? 0 : thresholds[g - 1] * 0.72;
        const hi = thresholds[g];
        rpmPct = Math.min(100, Math.max(18, ((kmph - lo) / Math.max(1, hi - lo)) * 88 + state.throttleInput * 14));
      }
      gearPillEl.textContent = gear;
      rpmFillEl.style.width = rpmPct.toFixed(0) + '%';
    }

    // =========================================================================
    // 12. PHOTO-TO-3D GEMINI MULTIMODAL BLUEPRINT GENERATOR
    // =========================================================================
    const uploadModal     = document.getElementById('upload-modal');
    const openUploadBtn   = document.getElementById('open-upload-btn');
    const closeUploadBtn  = document.getElementById('close-upload-btn');
    const dropZone        = document.getElementById('drop-zone');
    const photoInput      = document.getElementById('photo-input');
    const dropEmpty       = document.getElementById('drop-empty');
    const dropPreviewWrap = document.getElementById('drop-preview-wrap');
    const photoPreview    = document.getElementById('photo-preview');
    const scanHud         = document.getElementById('scan-hud');
    const scanStepText    = document.getElementById('scan-step-text');
    const scanProgress    = document.getElementById('scan-progress');
    const uploadError     = document.getElementById('upload-error');
    const changePhotoBtn  = document.getElementById('change-photo-btn');
    const forge3dBtn      = document.getElementById('forge-3d-btn');

    let selectedImageData = null;
    let isForging = false;

    function openUploadModal() {
      if (isDriveMode) setDriveMode(false);
      uploadModal.classList.remove('hidden');
      uploadError.classList.add('hidden');
    }

    function closeUploadModal() {
      if (isForging) return;
      uploadModal.classList.add('hidden');
    }

    openUploadBtn.addEventListener('click', openUploadModal);
    closeUploadBtn.addEventListener('click', closeUploadModal);
    uploadModal.addEventListener('click', (e) => {
      if (e.target === uploadModal) closeUploadModal();
    });

    function processImageFile(file) {
      if (!file || !file.type.startsWith('image/')) {
        uploadError.textContent = 'Please select a valid image file (JPG, PNG, or WebP).';
        uploadError.classList.remove('hidden');
        return;
      }
      uploadError.classList.add('hidden');
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          const maxDim = 1024;
          let w = img.width, h = img.height;
          if (w > maxDim || h > maxDim) {
            const scale = maxDim / Math.max(w, h);
            w = Math.round(w * scale);
            h = Math.round(h * scale);
          }
          const c = document.createElement('canvas');
          c.width = w; c.height = h;
          const ctx = c.getContext('2d');
          ctx.drawImage(img, 0, 0, w, h);
          const dataUrl = c.toDataURL('image/jpeg', 0.86);
          const base64 = dataUrl.split(',')[1];
          selectedImageData = { base64, mimeType: 'image/jpeg', dataUrl };

          photoPreview.src = dataUrl;
          dropEmpty.classList.add('hidden');
          dropPreviewWrap.classList.remove('hidden');
          changePhotoBtn.classList.remove('hidden');
          forge3dBtn.disabled = false;
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    }

    dropZone.addEventListener('click', () => {
      if (!isForging && !selectedImageData) photoInput.click();
    });
    changePhotoBtn.addEventListener('click', () => {
      if (!isForging) photoInput.click();
    });
    photoInput.addEventListener('change', (e) => {
      if (e.target.files?.[0]) processImageFile(e.target.files[0]);
      photoInput.value = '';
    });

    dropZone.addEventListener('dragover', (e) => {
      e.preventDefault();
      dropZone.classList.add('border-sky-500', 'bg-sky-50/70');
    });
    dropZone.addEventListener('dragleave', () => {
      dropZone.classList.remove('border-sky-500', 'bg-sky-50/70');
    });
    dropZone.addEventListener('drop', (e) => {
      e.preventDefault();
      dropZone.classList.remove('border-sky-500', 'bg-sky-50/70');
      if (e.dataTransfer.files?.[0]) processImageFile(e.dataTransfer.files[0]);
    });

    window.addEventListener('paste', (e) => {
      if (uploadModal.classList.contains('hidden') || isForging) return;
      const items = e.clipboardData?.items || [];
      for (const item of items) {
        if (item.type.startsWith('image/')) {
          processImageFile(item.getAsFile());
          break;
        }
      }
    });

    // Gemini Multimodal API call with exponential backoff
    async function callGeminiVehicleBlueprint(base64Data, mimeType) {
      const apiKey = "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      const promptText = `Analyze this vehicle photo carefully and output a complete, realistic 3D showroom & off-road physics blueprint in strict JSON.
Identify the vehicle's name (or create a fitting model name if custom/unbadged), category, short 2-sentence editorial tagline, closest structural archetype ("tactical", "coupe", "pickup", or "suv"), realistic metric dimensions, performance specs, 5 curated paint options (the FIRST paint MUST closely match the primary exterior body color visible in the photo), 3 realistic trim levels with prices, and visual feature flags.`;

      const payload = {
        contents: [
          {
            role: "user",
            parts: [
              { text: promptText },
              { inlineData: { mimeType, data: base64Data } }
            ]
          }
        ],
        generationConfig: {
          responseMimeType: "application/json",
          responseSchema: {
            type: "OBJECT",
            properties: {
              name:      { type: "STRING" },
              category:  { type: "STRING" },
              tagline:   { type: "STRING" },
              archetype: { type: "STRING", enum: ["tactical", "coupe", "pickup", "suv"] },
              dimensions: {
                type: "OBJECT",
                properties: {
                  lengthM:     { type: "NUMBER" },
                  widthM:      { type: "NUMBER" },
                  heightM:     { type: "NUMBER" },
                  clearanceCm: { type: "NUMBER" },
                  wheelbaseM:  { type: "NUMBER" },
                  tireRadiusM: { type: "NUMBER" }
                },
                required: ["lengthM", "widthM", "heightM", "clearanceCm", "wheelbaseM", "tireRadiusM"]
              },
              performance: {
                type: "OBJECT",
                properties: {
                  hp:     { type: "NUMBER" },
                  topKmh: { type: "NUMBER" },
                  accel:  { type: "NUMBER" }
                },
                required: ["hp", "topKmh", "accel"]
              },
              paints: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    name:         { type: "STRING" },
                    baseHex:      { type: "STRING" },
                    highlightHex: { type: "STRING" }
                  },
                  required: ["name", "baseHex", "highlightHex"]
                }
              },
              trims: {
                type: "ARRAY",
                items: {
                  type: "OBJECT",
                  properties: {
                    name:        { type: "STRING" },
                    badge:       { type: "STRING" },
                    price:       { type: "NUMBER" },
                    desc:        { type: "STRING" },
                    hp:          { type: "NUMBER" },
                    topKmh:      { type: "NUMBER" },
                    clearanceCm: { type: "NUMBER" },
                    accel:       { type: "NUMBER" },
                    rimHex:      { type: "STRING" },
                    roofKit:     { type: "BOOLEAN" },
                    lightbarKit: { type: "BOOLEAN" },
                    spoilerKit:  { type: "BOOLEAN" }
                  },
                  required: ["name", "badge", "price", "desc", "hp", "topKmh", "clearanceCm", "accel", "rimHex", "roofKit", "lightbarKit", "spoilerKit"]
                }
              },
              features: {
                type: "OBJECT",
                properties: {
                  bullBar:         { type: "BOOLEAN" },
                  splitWindshield: { type: "BOOLEAN" },
                  openBed:         { type: "BOOLEAN" },
                  wideFenders:     { type: "BOOLEAN" },
                  roundHeadlights: { type: "BOOLEAN" }
                },
                required: ["bullBar", "splitWindshield", "openBed", "wideFenders", "roundHeadlights"]
              }
            },
            required: ["name", "category", "tagline", "archetype", "dimensions", "performance", "paints", "trims", "features"]
          }
        }
      };

      const delays = [1000, 2000, 4000, 8000, 16000];
      let lastErr = null;
      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const resp = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });
          if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
          const result = await resp.json();
          const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!rawText) throw new Error('Empty response');
          return JSON.parse(rawText);
        } catch (err) {
          lastErr = err;
          if (attempt < delays.length) {
            await new Promise((r) => setTimeout(r, delays[attempt]));
          }
        }
      }
      throw lastErr || new Error('Gemini API request failed');
    }

    function normalizeAIBlueprint(raw) {
      const archMap = { armored: 'tactical', tactical: 'tactical', sports: 'coupe', sedan: 'coupe', coupe: 'coupe', pickup: 'pickup', suv: 'suv' };
      const arch = archMap[String(raw.archetype || '').toLowerCase()] || 'suv';
      const fallback = PRESETS.find((p) => p.archetype === arch) || PRESETS[0];

      const cleanName = (raw.name || 'CUSTOM PROTOTYPE').toUpperCase().slice(0, 24);
      const paints = Array.isArray(raw.paints) && raw.paints.length >= 3
        ? raw.paints.slice(0, 5)
        : fallback.paints;
      while (paints.length < 5) paints.push(fallback.paints[paints.length % fallback.paints.length]);

      const trims = Array.isArray(raw.trims) && raw.trims.length >= 3
        ? raw.trims.slice(0, 3)
        : fallback.trims;

      return {
        id: 'ai-' + Date.now(),
        isCustomAI: true,
        shortLabel: cleanName.split(' ').slice(0, 2).join(' '),
        name: cleanName,
        category: raw.category || fallback.category,
        tagline: raw.tagline || fallback.tagline,
        archetype: arch,
        dimensions: {
          lengthM:     THREE.MathUtils.clamp(Number(raw.dimensions?.lengthM)     || fallback.dimensions.lengthM, 4.1, 6.2),
          widthM:      THREE.MathUtils.clamp(Number(raw.dimensions?.widthM)      || fallback.dimensions.widthM, 1.78, 2.65),
          heightM:     THREE.MathUtils.clamp(Number(raw.dimensions?.heightM)     || fallback.dimensions.heightM, 1.22, 2.65),
          clearanceCm: THREE.MathUtils.clamp(Number(raw.dimensions?.clearanceCm) || fallback.dimensions.clearanceCm, 13, 52),
          wheelbaseM:  THREE.MathUtils.clamp(Number(raw.dimensions?.wheelbaseM)  || fallback.dimensions.wheelbaseM, 2.4, 3.9),
          tireRadiusM: THREE.MathUtils.clamp(Number(raw.dimensions?.tireRadiusM) || fallback.dimensions.tireRadiusM, 0.30, 0.56)
        },
        performance: {
          hp:     Number(raw.performance?.hp)     || trims[0].hp,
          topKmh: Number(raw.performance?.topKmh) || trims[0].topKmh,
          accel:  Number(raw.performance?.accel)  || trims[0].accel
        },
        paints,
        trims,
        features: {
          bullBar:         !!raw.features?.bullBar,
          splitWindshield: !!raw.features?.splitWindshield,
          openBed:         !!raw.features?.openBed,
          wideFenders:     raw.features?.wideFenders ?? true,
          roundHeadlights: !!raw.features?.roundHeadlights
        }
      };
    }

    forge3dBtn.addEventListener('click', async () => {
      if (!selectedImageData || isForging) return;
      isForging = true;
      forge3dBtn.disabled = true;
      changePhotoBtn.disabled = true;
      uploadError.classList.add('hidden');
      scanHud.classList.remove('hidden');

      const steps = [
        { pct: '22%', msg: 'Analyzing vehicle silhouette & proportions...' },
        { pct: '48%', msg: 'Extracting matched exterior paint & trim specs...' },
        { pct: '76%', msg: 'Engineering hollow 7-part shell, interior & V8...' },
        { pct: '92%', msg: 'Compiling drivable off-road physics rig...' }
      ];
      let stepIdx = 0;
      scanProgress.style.width = steps[0].pct;
      scanStepText.textContent = steps[0].msg;
      const stepInterval = setInterval(() => {
        stepIdx = Math.min(steps.length - 1, stepIdx + 1);
        scanProgress.style.width = steps[stepIdx].pct;
        scanStepText.textContent = steps[stepIdx].msg;
      }, 1150);

      try {
        const rawJson = await callGeminiVehicleBlueprint(selectedImageData.base64, selectedImageData.mimeType);
        const newBp = normalizeAIBlueprint(rawJson);

        clearInterval(stepInterval);
        scanProgress.style.width = '100%';
        scanStepText.textContent = `Forged ${newBp.name}! Spawning in showroom...`;

        await new Promise((r) => setTimeout(r, 420));

        galleryBlueprints.push(newBp);
        isForging = false;
        scanHud.classList.add('hidden');
        uploadModal.classList.add('hidden');
        changePhotoBtn.disabled = false;
        forge3dBtn.disabled = false;

        loadVehicleBlueprint(newBp);
        showToast(`✦ AI Forged ${newBp.name} (${newBp.archetype.toUpperCase()})`);
      } catch (err) {
        clearInterval(stepInterval);
        isForging = false;
        scanHud.classList.add('hidden');
        changePhotoBtn.disabled = false;
        forge3dBtn.disabled = false;
        uploadError.textContent = 'Could not reach the Gemini Vision API right now. Please try again in a moment, or switch between the 4 Studio Garage presets.';
        uploadError.classList.remove('hidden');
      }
    });

    // =========================================================================
    // 13. INITIALIZATION, RESIZE HANDLING & MAIN ANIMATION LOOP
    // =========================================================================
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      updateDayNightCycle(dt);
      updateSpecCounters(dt);
      stepPhysics(dt);
      if (activeExploded)  activeExploded.update(dt);
      if (activeViewModes) activeViewModes.update(dt);
      updateParticles(dt);
      updateCameraAndHUD(dt);

      renderer.render(scene, camera);
    }

    window.onload = function () {
      loadVehicleBlueprint(galleryBlueprints[0], true);
      setTimeOfDay(0, false);
      camera.position.copy(INITIAL_CAM_OFFSET);
      camLookSmooth.set(0, 1.18, 0);
      controls.target.copy(camLookSmooth);
      controls.update();

      animate();
    };
  </script>
</body>
</html>
