<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STARC — Space Technology and Research Community</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Share+Tech+Mono&family=Exo+2:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --cyan: #00e5ff;
    --magenta: #cc00ff;
    --gold: #c9a227;
    --gold-light: #f0c84a;
    --dark: #050a12;
    --darker: #020508;
    --panel: rgba(0,20,40,0.7);
    --panel-border: rgba(0,229,255,0.2);
    --text: #c8e6f0;
    --muted: #5a8aa0;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--dark);
    color: var(--text);
    font-family: 'Exo 2', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
    cursor: crosshair;
  }

  /* SCANLINE OVERLAY */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(0,0,0,0.03) 2px,
      rgba(0,0,0,0.03) 4px
    );
    pointer-events: none;
    z-index: 9999;
  }

  /* STAR FIELD */
  .stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
  }
  .star {
    position: absolute;
    width: 2px; height: 2px;
    background: white;
    border-radius: 50%;
    animation: twinkle var(--d,3s) ease-in-out infinite var(--delay,0s);
    opacity: var(--op, 0.4);
  }
  @keyframes twinkle {
    0%,100% { opacity: var(--op,0.4); transform: scale(1); }
    50% { opacity: 1; transform: scale(1.5); }
  }

  /* GRID BACKGROUND */
  .grid-bg {
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,229,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,229,255,0.03) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  /* LAYOUT */
  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 2rem;
    position: relative;
    z-index: 1;
  }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 4rem 2rem;
    position: relative;
  }

  .hero-emblem {
    width: 140px; height: 140px;
    margin-bottom: 2.5rem;
    position: relative;
  }
  .hero-emblem svg {
    width: 100%; height: 100%;
    animation: spin-slow 20s linear infinite;
  }
  @keyframes spin-slow {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  .hero-emblem-inner {
    position: absolute;
    inset: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    animation: spin-slow 20s linear infinite reverse;
  }
  .hero-emblem-inner svg { animation: none; }

  .hero-tag {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.3em;
    color: var(--cyan);
    margin-bottom: 1rem;
    animation: fadeIn 1s ease 0.3s both;
  }
  .hero-title {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(2.5rem, 7vw, 5.5rem);
    font-weight: 900;
    letter-spacing: 0.05em;
    line-height: 1;
    margin-bottom: 0.4rem;
    animation: fadeIn 1s ease 0.5s both;
    background: linear-gradient(135deg, #fff 30%, var(--cyan) 70%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .hero-sub {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(0.9rem, 2.5vw, 1.4rem);
    font-weight: 400;
    color: var(--gold);
    letter-spacing: 0.2em;
    margin-bottom: 2rem;
    animation: fadeIn 1s ease 0.7s both;
  }
  .hero-desc {
    max-width: 600px;
    font-size: 1.05rem;
    line-height: 1.8;
    color: var(--text);
    margin-bottom: 3rem;
    animation: fadeIn 1s ease 0.9s both;
  }

  .hero-badges {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    justify-content: center;
    margin-bottom: 3rem;
    animation: fadeIn 1s ease 1.1s both;
  }
  .badge {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.15em;
    padding: 0.4rem 1rem;
    border: 1px solid var(--panel-border);
    color: var(--cyan);
    background: rgba(0,229,255,0.05);
    clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
  }
  .badge.gold {
    color: var(--gold);
    border-color: rgba(201,162,39,0.3);
    background: rgba(201,162,39,0.05);
  }

  .hero-cta {
    display: flex; gap: 1.2rem; flex-wrap: wrap; justify-content: center;
    animation: fadeIn 1s ease 1.3s both;
  }
  .btn {
    font-family: 'Orbitron', sans-serif;
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    font-weight: 700;
    padding: 0.85rem 2.2rem;
    text-decoration: none;
    position: relative;
    transition: all 0.2s;
    cursor: pointer;
  }
  .btn-primary {
    color: var(--dark);
    background: var(--cyan);
    clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
  }
  .btn-primary:hover { background: white; }
  .btn-outline {
    color: var(--cyan);
    border: 1px solid var(--cyan);
    background: transparent;
    clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
  }
  .btn-outline:hover { background: rgba(0,229,255,0.08); }

  .scroll-hint {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex; flex-direction: column; align-items: center; gap: 0.4rem;
    color: var(--muted);
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    animation: fadeIn 2s ease 2s both;
  }
  .scroll-arrow {
    width: 1px; height: 40px;
    background: linear-gradient(to bottom, transparent, var(--cyan));
    animation: pulse-down 1.5s ease-in-out infinite;
  }
  @keyframes pulse-down {
    0%,100% { opacity: 0.3; transform: scaleY(0.8); }
    50% { opacity: 1; transform: scaleY(1); }
  }

  /* ── SECTIONS ── */
  section { padding: 6rem 0; }

  .section-header {
    margin-bottom: 3.5rem;
    position: relative;
  }
  .section-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.4em;
    color: var(--cyan);
    margin-bottom: 0.8rem;
  }
  .section-title {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(1.6rem, 4vw, 2.6rem);
    font-weight: 700;
    color: #fff;
  }
  .section-title span { color: var(--cyan); }
  .section-line {
    margin-top: 1rem;
    height: 1px;
    background: linear-gradient(to right, var(--cyan), transparent);
    width: 200px;
  }

  /* ── VAJRA PANEL ── */
  .vajra-section {
    background: rgba(0,10,25,0.5);
    border-top: 1px solid var(--panel-border);
    border-bottom: 1px solid var(--panel-border);
  }

  .vajra-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-items: start;
  }

  .vajra-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .stat-card {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    padding: 1.2rem;
    position: relative;
    overflow: hidden;
  }
  .stat-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 3px; height: 100%;
    background: var(--cyan);
  }
  .stat-card.gold-accent::before { background: var(--gold); }
  .stat-card.magenta-accent::before { background: var(--magenta); }

  .stat-value {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.8rem;
    font-weight: 900;
    color: var(--cyan);
    line-height: 1;
    margin-bottom: 0.3rem;
  }
  .stat-card.gold-accent .stat-value { color: var(--gold); }
  .stat-card.magenta-accent .stat-value { color: var(--magenta); }
  .stat-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.15em;
    color: var(--muted);
    text-transform: uppercase;
  }

  .vajra-desc p {
    font-size: 1rem;
    line-height: 1.9;
    color: var(--text);
    margin-bottom: 1.2rem;
  }

  /* ── COMPONENTS GRID ── */
  .components-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
  }

  .comp-card {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    padding: 1.8rem;
    position: relative;
    transition: border-color 0.2s, transform 0.2s;
    overflow: hidden;
  }
  .comp-card::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(0,229,255,0.03) 0%, transparent 60%);
    pointer-events: none;
  }
  .comp-card:hover {
    border-color: rgba(0,229,255,0.5);
    transform: translateY(-3px);
  }
  .comp-icon {
    width: 44px; height: 44px;
    border: 1px solid var(--panel-border);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 1rem;
    color: var(--cyan);
    font-size: 1.3rem;
  }
  .comp-name {
    font-family: 'Orbitron', sans-serif;
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    color: #fff;
    margin-bottom: 0.6rem;
  }
  .comp-desc {
    font-size: 0.88rem;
    line-height: 1.7;
    color: var(--muted);
  }
  .comp-tag {
    display: inline-block;
    margin-top: 0.8rem;
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.12em;
    color: var(--cyan);
    padding: 0.2rem 0.6rem;
    border: 1px solid rgba(0,229,255,0.2);
    background: rgba(0,229,255,0.04);
  }
  .comp-tag.magenta {
    color: #cc00ff;
    border-color: rgba(204,0,255,0.2);
    background: rgba(204,0,255,0.04);
  }
  .comp-tag.gold {
    color: var(--gold);
    border-color: rgba(201,162,39,0.25);
    background: rgba(201,162,39,0.04);
  }

  /* ── TESTING GRID ── */
  .test-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    margin-bottom: 2rem;
  }
  .test-card {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    padding: 2rem 1.5rem;
    text-align: center;
  }
  .test-number {
    font-family: 'Orbitron', sans-serif;
    font-size: 2.5rem;
    font-weight: 900;
    margin-bottom: 0.4rem;
  }
  .test-unit {
    font-size: 1rem;
    font-weight: 400;
    color: var(--muted);
  }
  .test-name {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    color: var(--muted);
    text-transform: uppercase;
  }

  .checks-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.8rem;
  }
  .check-item {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    padding: 0.8rem 1rem;
    background: var(--panel);
    border: 1px solid var(--panel-border);
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.8rem;
    letter-spacing: 0.05em;
    color: var(--text);
  }
  .check-dot {
    width: 8px; height: 8px;
    background: #0f0;
    border-radius: 50%;
    box-shadow: 0 0 6px #0f0;
    flex-shrink: 0;
    animation: blink 2s ease-in-out infinite;
  }
  @keyframes blink {
    0%,100% { opacity: 1; }
    50% { opacity: 0.3; }
  }

  /* ── PUBLICATIONS ── */
  .pub-card {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    border-left: 3px solid var(--gold);
    padding: 2rem;
    margin-bottom: 1.5rem;
    transition: border-color 0.2s;
  }
  .pub-card:hover { border-left-color: var(--cyan); }
  .pub-venue {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    color: var(--gold);
    margin-bottom: 0.6rem;
  }
  .pub-title {
    font-family: 'Exo 2', sans-serif;
    font-size: 1.05rem;
    font-weight: 600;
    color: #fff;
    margin-bottom: 0.5rem;
    line-height: 1.5;
  }
  .pub-authors {
    font-size: 0.85rem;
    color: var(--muted);
    line-height: 1.6;
  }

  /* ── TEAM ── */
  .team-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 1.2rem;
  }
  .member-card {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    padding: 1.5rem 1rem;
    text-align: center;
    transition: border-color 0.2s, transform 0.2s;
    position: relative;
    overflow: hidden;
  }
  .member-card:hover {
    border-color: rgba(0,229,255,0.4);
    transform: translateY(-4px);
  }
  .member-avatar {
    width: 64px; height: 64px;
    border-radius: 50%;
    border: 2px solid var(--panel-border);
    margin: 0 auto 1rem;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Orbitron', sans-serif;
    font-size: 1.2rem;
    font-weight: 700;
    background: rgba(0,229,255,0.06);
    color: var(--cyan);
  }
  .member-name {
    font-family: 'Exo 2', sans-serif;
    font-size: 0.9rem;
    font-weight: 600;
    color: #fff;
    margin-bottom: 0.3rem;
  }
  .member-role {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.12em;
    color: var(--cyan);
    text-transform: uppercase;
  }

  /* ── FOOTER ── */
  footer {
    border-top: 1px solid var(--panel-border);
    padding: 3rem 0;
    text-align: center;
  }
  .footer-logo {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.4rem;
    font-weight: 900;
    letter-spacing: 0.1em;
    color: #fff;
    margin-bottom: 0.5rem;
  }
  .footer-logo span { color: var(--cyan); }
  .footer-sub {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.25em;
    color: var(--muted);
    margin-bottom: 2rem;
  }
  .footer-links {
    display: flex;
    gap: 2rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 2rem;
  }
  .footer-links a {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 0.15em;
    color: var(--muted);
    text-decoration: none;
    text-transform: uppercase;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--cyan); }
  .footer-copy {
    font-size: 0.78rem;
    color: var(--muted);
  }

  /* ── CORNER DECORATIONS ── */
  .corner-tl, .corner-tr, .corner-bl, .corner-br {
    position: absolute;
    width: 20px; height: 20px;
    pointer-events: none;
  }
  .corner-tl { top: 0; left: 0; border-top: 2px solid var(--cyan); border-left: 2px solid var(--cyan); }
  .corner-tr { top: 0; right: 0; border-top: 2px solid var(--cyan); border-right: 2px solid var(--cyan); }
  .corner-bl { bottom: 0; left: 0; border-bottom: 2px solid var(--cyan); border-left: 2px solid var(--cyan); }
  .corner-br { bottom: 0; right: 0; border-bottom: 2px solid var(--cyan); border-right: 2px solid var(--cyan); }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    padding: 1.2rem 2rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: rgba(5,10,18,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--panel-border);
  }
  .nav-logo {
    font-family: 'Orbitron', sans-serif;
    font-weight: 900;
    font-size: 1.1rem;
    letter-spacing: 0.12em;
    color: #fff;
  }
  .nav-logo span { color: var(--cyan); }
  .nav-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }
  .nav-links a {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    color: var(--muted);
    text-decoration: none;
    text-transform: uppercase;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--cyan); }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(16px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* HEX DECORATION */
  .hex-deco {
    position: absolute;
    opacity: 0.07;
    pointer-events: none;
    z-index: 0;
  }

  /* TRAJECTORY SKETCH */
  .traj-container {
    background: var(--panel);
    border: 1px solid var(--panel-border);
    padding: 1.5rem;
    position: relative;
  }
  .traj-label {
    font-family: 'Share Tech Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    color: var(--cyan);
    margin-bottom: 1rem;
  }

  @media (max-width: 700px) {
    .vajra-grid, .test-grid { grid-template-columns: 1fr; }
    .checks-grid { grid-template-columns: 1fr; }
    .nav-links { display: none; }
    .team-grid { grid-template-columns: repeat(2, 1fr); }
  }
</style>
</head>
<body>

<!-- STAR FIELD -->
<div class="stars" id="stars"></div>
<div class="grid-bg"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">STARC<span>.</span></div>
  <ul class="nav-links">
    <li><a href="#vajra">Vajra</a></li>
    <li><a href="#itr1">Mission Kalpana</a></li>
    <li><a href="#systems">Systems</a></li>
    <li><a href="#testing">Testing</a></li>
    <li><a href="#publications">Research</a></li>
    <li><a href="#team">Team</a></li>
  </ul>
</nav>

<!-- HERO -->
<div class="hero">

  <!-- Animated orbital emblem -->
  <div class="hero-emblem">
    <svg viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="70" cy="70" r="68" stroke="rgba(0,229,255,0.15)" stroke-width="1"/>
      <circle cx="70" cy="70" r="55" stroke="rgba(0,229,255,0.1)" stroke-width="1" stroke-dasharray="4 6"/>
      <!-- Gold orbit ring -->
      <ellipse cx="70" cy="70" rx="60" ry="22" stroke="#c9a227" stroke-width="1.5" stroke-dasharray="180 20" transform="rotate(-15 70 70)"/>
      <!-- Tick marks -->
      <line x1="70" y1="2" x2="70" y2="10" stroke="rgba(0,229,255,0.4)" stroke-width="1.5"/>
      <line x1="70" y1="130" x2="70" y2="138" stroke="rgba(0,229,255,0.4)" stroke-width="1.5"/>
      <line x1="2" y1="70" x2="10" y2="70" stroke="rgba(0,229,255,0.4)" stroke-width="1.5"/>
      <line x1="130" y1="70" x2="138" y2="70" stroke="rgba(0,229,255,0.4)" stroke-width="1.5"/>
    </svg>
    <!-- Inner rocket icon -->
    <div class="hero-emblem-inner">
      <svg width="60" height="60" viewBox="0 0 60 60" fill="none">
        <!-- Rocket -->
        <path d="M30 5 C30 5 40 18 40 32 L30 42 L20 32 C20 18 30 5 30 5Z" fill="none" stroke="#00e5ff" stroke-width="1.5"/>
        <circle cx="30" cy="22" r="5" fill="none" stroke="#00e5ff" stroke-width="1.5"/>
        <!-- Fins -->
        <path d="M20 32 L12 42 L20 38" fill="none" stroke="#c9a227" stroke-width="1.5"/>
        <path d="M40 32 L48 42 L40 38" fill="none" stroke="#c9a227" stroke-width="1.5"/>
        <!-- Flame -->
        <path d="M26 42 Q30 52 34 42" fill="none" stroke="rgba(0,229,255,0.6)" stroke-width="1"/>
      </svg>
    </div>
  </div>

  <p class="hero-tag">// IIITD · SPACE TECHNOLOGY AND RESEARCH COMMUNITY</p>
  <h1 class="hero-title">STARC</h1>
  <p class="hero-sub">VAJRA · MISSION ASCENT</p>
  <p class="hero-desc">
    Engineering tomorrow's rockets today. STARC is IIIT Delhi's student rocketry team — designing, simulating, building, and launching high-power rockets while conducting cutting-edge aerospace research.
  </p>

  <div class="hero-badges">
    <span class="badge">GLEX 2025</span>
    <span class="badge gold">IIITD</span>
    <span class="badge">CANSAT MISSION</span>
    <span class="badge gold">APOGEE ~1003 M</span>
    <span class="badge">ACTIVE CANARDS</span>
  </div>

  <div class="hero-cta">
    <a href="#vajra" class="btn btn-primary">Explore Vajra</a>
    <a href="#publications" class="btn btn-outline">Research Papers</a>
  </div>

  <div class="scroll-hint">
    <span>SCROLL</span>
    <div class="scroll-arrow"></div>
  </div>
</div>

<!-- VAJRA SECTION -->
<section class="vajra-section" id="vajra">
  <div class="container">
    <div class="section-header">
      <p class="section-label">// PRIMARY VEHICLE</p>
      <h2 class="section-title">VAJRA — <span>Design Breakdown</span></h2>
      <div class="section-line"></div>
    </div>

    <div class="vajra-grid">
      <div class="vajra-desc">
        <p>
          Vajra is STARC's flagship high-power rocket — a precision-engineered flight vehicle built to reach apogee at ~1003 m while deploying a CANSAT payload conducting pendulum oscillation experiments to measure gravity variation during flight.
        </p>
        <p>
          The airframe uses PVC tubes with aluminum couplers across three modular sections. Active carbon fiber fins with ±5° servo control provide flight stability, backed by passive redundancy fins. Every fin, mount, and recovery system works in concert.
        </p>
        <p>
          The ogive nosecone minimises drag at Mach 0.412, achieving a peak velocity of 140 m/s and a stability margin of 1.64 calibers — controlled flight from launch to apogee, guaranteed.
        </p>
        <div class="vajra-stats">
          <div class="stat-card">
            <div class="stat-value">1003<span style="font-size:1rem"> m</span></div>
            <div class="stat-label">Target Apogee</div>
          </div>
          <div class="stat-card gold-accent">
            <div class="stat-value">140<span style="font-size:1rem"> m/s</span></div>
            <div class="stat-label">Peak Velocity</div>
          </div>
          <div class="stat-card magenta-accent">
            <div class="stat-value">1.64<span style="font-size:1rem"> cal</span></div>
            <div class="stat-label">Stability Margin</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">0.45</div>
            <div class="stat-label">Drag Coefficient Cd</div>
          </div>
        </div>
      </div>

      <!-- SVG rocket diagram -->
      <div style="position: relative; display: flex; align-items: center; justify-content: center;">
        <svg viewBox="0 0 220 520" width="180" xmlns="http://www.w3.org/2000/svg">
          <!-- Nosecone -->
          <path d="M110 20 C110 20 88 80 88 120 L132 120 C132 80 110 20 110 20Z" fill="none" stroke="#cc00ff" stroke-width="1.5"/>
          <text x="140" y="75" fill="#cc00ff" font-family="Share Tech Mono, monospace" font-size="10" letter-spacing="1">NOSECONE</text>
          <line x1="132" y1="75" x2="145" y2="75" stroke="rgba(204,0,255,0.4)" stroke-width="0.8"/>

          <!-- Upper body -->
          <rect x="88" y="120" width="44" height="80" fill="none" stroke="rgba(0,229,255,0.4)" stroke-width="1.2"/>
          <text x="140" y="163" fill="rgba(0,229,255,0.7)" font-family="Share Tech Mono, monospace" font-size="9" letter-spacing="1">RECOVERY</text>
          <line x1="132" y1="160" x2="142" y2="160" stroke="rgba(0,229,255,0.4)" stroke-width="0.8"/>

          <!-- Coupler -->
          <rect x="84" y="200" width="52" height="18" fill="rgba(0,229,255,0.05)" stroke="rgba(0,229,255,0.3)" stroke-width="1"/>
          <text x="140" y="212" fill="rgba(0,229,255,0.5)" font-family="Share Tech Mono, monospace" font-size="8">COUPLER</text>
          <line x1="136" y1="209" x2="142" y2="209" stroke="rgba(0,229,255,0.3)" stroke-width="0.8"/>

          <!-- Mid body / avionics -->
          <rect x="88" y="218" width="44" height="100" fill="none" stroke="rgba(0,229,255,0.4)" stroke-width="1.2"/>
          <text x="140" y="272" fill="rgba(0,229,255,0.7)" font-family="Share Tech Mono, monospace" font-size="9" letter-spacing="1">CANSAT</text>
          <line x1="132" y1="268" x2="142" y2="268" stroke="rgba(0,229,255,0.4)" stroke-width="0.8"/>

          <!-- Coupler 2 -->
          <rect x="84" y="318" width="52" height="18" fill="rgba(0,229,255,0.05)" stroke="rgba(0,229,255,0.3)" stroke-width="1"/>

          <!-- Lower body / motor -->
          <rect x="88" y="336" width="44" height="100" fill="none" stroke="rgba(0,229,255,0.4)" stroke-width="1.2"/>
          <text x="140" y="390" fill="rgba(0,229,255,0.7)" font-family="Share Tech Mono, monospace" font-size="9" letter-spacing="1">MOTOR</text>
          <line x1="132" y1="386" x2="142" y2="386" stroke="rgba(0,229,255,0.4)" stroke-width="0.8"/>

          <!-- Fins -->
          <path d="M88 380 L60 440 L88 420" fill="none" stroke="#c9a227" stroke-width="1.5"/>
          <path d="M132 380 L160 440 L132 420" fill="none" stroke="#c9a227" stroke-width="1.5"/>
          <text x="14" y="455" fill="#c9a227" font-family="Share Tech Mono, monospace" font-size="9" letter-spacing="1">FINS</text>

          <!-- Nozzle -->
          <path d="M96 436 L88 460 L132 460 L124 436" fill="none" stroke="rgba(0,229,255,0.5)" stroke-width="1.2"/>

          <!-- Flame -->
          <path d="M100 460 Q110 490 120 460" fill="none" stroke="rgba(0,229,255,0.3)" stroke-width="1" stroke-dasharray="3 3"/>

          <!-- Center line -->
          <line x1="110" y1="20" x2="110" y2="460" stroke="rgba(0,229,255,0.1)" stroke-width="0.5" stroke-dasharray="4 4"/>
        </svg>
      </div>
    </div>
  </div>
</section>

<!-- SYSTEMS SECTION -->
<section id="systems">
  <div class="container">
    <div class="section-header">
      <p class="section-label">// SUBSYSTEMS</p>
      <h2 class="section-title">Flight <span>Systems</span></h2>
      <div class="section-line"></div>
    </div>

    <div class="components-grid">
      <div class="comp-card" style="position:relative">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <div class="comp-icon">▲</div>
        <div class="comp-name">NOSECONE</div>
        <div class="comp-desc">Ogive-shaped aerodynamic nose, 58 cm long. Houses the CANSAT ejection mechanism. Minimizes drag during ascent to apogee at Mach 0.412.</div>
        <span class="comp-tag magenta">AERODYNAMICS</span>
      </div>

      <div class="comp-card" style="position:relative">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <div class="comp-icon">⊕</div>
        <div class="comp-name">RECOVERY SYSTEM</div>
        <div class="comp-desc">Dual parachute setup — 5.59 m main, 1.74 m drogue. Bright colors ensure visibility. Safe 3–5 m/s descent rate guaranteed.</div>
        <span class="comp-tag">DUAL CHUTE</span>
      </div>

      <div class="comp-card" style="position:relative">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <div class="comp-icon">◉</div>
        <div class="comp-name">CANSAT PAYLOAD</div>
        <div class="comp-desc">Mission payload with onboard sensors. Deploys at apogee. Conducts pendulum oscillation experiments measuring gravity variation during flight.</div>
        <span class="comp-tag magenta">SCIENCE PAYLOAD</span>
      </div>

      <div class="comp-card" style="position:relative">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <div class="comp-icon">✦</div>
        <div class="comp-name">FINS &amp; MOTOR MOUNT</div>
        <div class="comp-desc">Active carbon fiber fins with ±5° servo control. Passive backup fins ensure redundancy. Motor retention with thrust plate. Stability even if actuation fails.</div>
        <span class="comp-tag gold">ACTIVE CONTROL</span>
      </div>

      <div class="comp-card" style="position:relative">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <div class="comp-icon">⬡</div>
        <div class="comp-name">STRUCTURAL MEMBERS</div>
        <div class="comp-desc">PVC airframe tubes with aluminum couplers. Upper, middle, and lower sections house parachutes, avionics bay, and motor assembly respectively.</div>
        <span class="comp-tag">AIRFRAME</span>
      </div>

      <div class="comp-card" style="position:relative">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <div class="comp-icon">⟁</div>
        <div class="comp-name">AVIONICS BAY</div>
        <div class="comp-desc">Flight computer, barometers, IMU, and telemetry systems. Continuous data logging throughout flight. Real-time ground station communication.</div>
        <span class="comp-tag gold">ELECTRONICS</span>
      </div>
    </div>
  </div>
</section>

<!-- TESTING SECTION -->
<section style="background: rgba(0,10,25,0.4); border-top:1px solid var(--panel-border); border-bottom:1px solid var(--panel-border);" id="testing">
  <div class="container">
    <div class="section-header">
      <p class="section-label">// VERIFICATION</p>
      <h2 class="section-title">Testing &amp; <span>Simulations</span></h2>
      <div class="section-line"></div>
    </div>

    <div class="test-grid">
      <div class="test-card">
        <div class="test-number" style="color: var(--cyan);">~1003<span class="test-unit"> m</span></div>
        <div class="test-name">Simulated Apogee</div>
      </div>
      <div class="test-card">
        <div class="test-number" style="color: var(--magenta);">≈0.45</div>
        <div class="test-name">CFD Drag (Cd)</div>
      </div>
      <div class="test-card">
        <div class="test-number" style="color: var(--gold);">Mach<span class="test-unit"> 0.412</span></div>
        <div class="test-name">Peak Mach Number</div>
      </div>
    </div>

    <!-- SVG trajectory -->
    <div class="traj-container" style="margin-bottom: 1.5rem;">
      <p class="traj-label">// TRAJECTORY SIMULATION — ALTITUDE PROFILE</p>
      <svg viewBox="0 0 700 160" width="100%" xmlns="http://www.w3.org/2000/svg">
        <!-- Grid -->
        <line x1="40" y1="10" x2="40" y2="140" stroke="rgba(0,229,255,0.1)" stroke-width="0.5"/>
        <line x1="40" y1="140" x2="680" y2="140" stroke="rgba(0,229,255,0.1)" stroke-width="0.5"/>
        <!-- Grid lines -->
        <line x1="40" y1="50" x2="680" y2="50" stroke="rgba(0,229,255,0.05)" stroke-width="0.5"/>
        <line x1="40" y1="95" x2="680" y2="95" stroke="rgba(0,229,255,0.05)" stroke-width="0.5"/>
        <!-- Trajectory curve -->
        <path d="M40,140 C60,138 100,120 160,60 C200,25 230,12 260,12 C290,12 320,25 370,60 C440,110 530,135 680,140" fill="none" stroke="#00e5ff" stroke-width="2"/>
        <!-- Fill under curve -->
        <path d="M40,140 C60,138 100,120 160,60 C200,25 230,12 260,12 C290,12 320,25 370,60 C440,110 530,135 680,140 Z" fill="rgba(0,229,255,0.04)"/>
        <!-- Apogee marker -->
        <circle cx="260" cy="12" r="4" fill="#cc00ff"/>
        <line x1="260" y1="12" x2="260" y2="140" stroke="rgba(204,0,255,0.2)" stroke-width="1" stroke-dasharray="4 4"/>
        <text x="266" y="22" fill="#cc00ff" font-family="Share Tech Mono, monospace" font-size="10">~1003 m</text>
        <!-- Launch label -->
        <text x="44" y="155" fill="rgba(0,229,255,0.4)" font-family="Share Tech Mono, monospace" font-size="9">LAUNCH</text>
        <!-- Apogee label -->
        <text x="220" y="155" fill="rgba(204,0,255,0.6)" font-family="Share Tech Mono, monospace" font-size="9">APOGEE</text>
        <!-- Recovery label -->
        <text x="560" y="155" fill="rgba(0,229,255,0.4)" font-family="Share Tech Mono, monospace" font-size="9">RECOVERY</text>
        <!-- Y labels -->
        <text x="2" y="55" fill="rgba(0,229,255,0.35)" font-family="Share Tech Mono, monospace" font-size="8">750m</text>
        <text x="2" y="100" fill="rgba(0,229,255,0.35)" font-family="Share Tech Mono, monospace" font-size="8">375m</text>
        <text x="4" y="144" fill="rgba(0,229,255,0.35)" font-family="Share Tech Mono, monospace" font-size="8">0m</text>
      </svg>
    </div>

    <div class="checks-grid">
      <div class="check-item"><div class="check-dot"></div>Swing Test — PASSED</div>
      <div class="check-item"><div class="check-dot"></div>Spin Test — PASSED</div>
      <div class="check-item"><div class="check-dot"></div>Telemetry Range — VERIFIED</div>
      <div class="check-item"><div class="check-dot"></div>Avionics Check — CLEARED</div>
      <div class="check-item"><div class="check-dot"></div>Structural Test — ALL COMPONENTS</div>
      <div class="check-item"><div class="check-dot"></div>CFD Analysis — Cd ≈ 0.45</div>
    </div>
  </div>
</section>

<!-- ITR-1 / MISSION KALPANA SECTION -->
<section id="itr1" style="background: rgba(0,3,12,0.8); border-top:1px solid rgba(255,153,0,0.25); border-bottom:1px solid rgba(19,136,8,0.25); position:relative; overflow:hidden;">
  <!-- Tricolour glow strip at very top -->
  <div style="position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(to right, #FF9933 33.3%, #fff 33.3% 66.6%, #138808 66.6%);opacity:0.6;"></div>

  <div class="container">
    <div style="display:grid;grid-template-columns:1fr auto;align-items:start;gap:2rem;margin-bottom:0;">

      <!-- Left: header + status -->
      <div class="section-header" style="margin-bottom:0;">
        <p class="section-label" style="color:#FF9933;">// NEXT MISSION · VEHICLE ITR-1 · IN DEVELOPMENT</p>
        <h2 class="section-title" style="font-size:clamp(1.8rem,5vw,3rem);">
          MISSION <span style="color:#FF9933;">KALPANA</span>
        </h2>
        <p style="font-family:'Share Tech Mono',monospace;font-size:0.8rem;letter-spacing:0.25em;color:rgba(255,255,255,0.35);margin-top:0.3rem;">STARC · IIITD · ITR-1 · PASSIVELY STABILIZED</p>
        <div style="margin-top:1rem;height:1px;width:260px;background:linear-gradient(to right, #FF9933 33%, #fff 33% 66%, #138808 66% 90%, transparent);"></div>
      </div>

      <!-- Mission patch SVG (recreated from the uploaded image) -->
      <div style="flex-shrink:0;margin-top:1rem;">
        <svg viewBox="0 0 200 240" width="160" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <clipPath id="patchClip">
              <path d="M100,8 L192,80 L192,170 Q192,192 100,232 Q8,192 8,170 L8,80 Z"/>
            </clipPath>
          </defs>
          <!-- Patch shape background -->
          <path d="M100,8 L192,80 L192,170 Q192,192 100,232 Q8,192 8,170 L8,80 Z" fill="#1a2a5e" stroke="#8899bb" stroke-width="3"/>
          <!-- Stitching dashes -->
          <path d="M100,14 L186,82 L186,170 Q186,188 100,226 Q14,188 14,170 L14,82 Z" fill="none" stroke="#6677aa" stroke-width="1" stroke-dasharray="5 4" opacity="0.6"/>

          <!-- Stars scattered -->
          <g fill="white" opacity="0.7">
            <circle cx="40" cy="50" r="1.5"/><circle cx="55" cy="35" r="1"/><circle cx="70" cy="55" r="1.2"/>
            <circle cx="150" cy="42" r="1.5"/><circle cx="162" cy="60" r="1"/><circle cx="138" cy="65" r="1.2"/>
            <circle cx="30" cy="80" r="1"/><circle cx="170" cy="78" r="1"/>
            <circle cx="35" cy="130" r="1.2"/><circle cx="168" cy="125" r="1.2"/>
            <circle cx="50" cy="155" r="1"/><circle cx="155" cy="148" r="1"/>
          </g>

          <!-- Rocket ascending (top centre) -->
          <g transform="translate(88,20) rotate(15)" opacity="0.55" stroke="white" stroke-width="1.2" fill="none">
            <path d="M12,30 C12,30 6,18 12,5 C18,18 18,30 18,30Z"/>
            <circle cx="15" cy="16" r="2.5"/>
            <path d="M7,28 L2,36 L7,33"/><path d="M23,28 L28,36 L23,33"/>
          </g>
          <!-- Rocket exhaust -->
          <path d="M95,48 Q98,55 95,60 Q100,50 105,48" fill="rgba(255,200,80,0.3)" stroke="none" transform="rotate(15 100 54)"/>

          <!-- Indian tricolour wave -->
          <g clip-path="url(#patchClip)">
            <path d="M8,112 Q50,100 100,108 Q150,116 192,104 L192,118 Q150,130 100,122 Q50,114 8,126 Z" fill="#FF9933"/>
            <path d="M8,118 Q50,106 100,114 Q150,122 192,110 L192,124 Q150,136 100,128 Q50,120 8,132 Z" fill="white"/>
            <!-- Ashoka Chakra -->
            <circle cx="100" cy="122" r="5" fill="none" stroke="#000080" stroke-width="1"/>
            <circle cx="100" cy="122" r="1.5" fill="#000080"/>
            <g stroke="#000080" stroke-width="0.6">
              <line x1="100" y1="117" x2="100" y2="127"/>
              <line x1="95" y1="122" x2="105" y2="122"/>
              <line x1="96.5" y1="118.5" x2="103.5" y2="125.5"/>
              <line x1="103.5" y1="118.5" x2="96.5" y2="125.5"/>
            </g>
            <path d="M8,124 Q50,112 100,120 Q150,128 192,116 L192,130 Q150,142 100,134 Q50,126 8,138 Z" fill="#138808"/>
          </g>

          <!-- Scramjet / hypersonic vehicle silhouette (lower half) -->
          <g transform="translate(42,152)" opacity="0.75">
            <path d="M0,10 L90,4 L112,10 L90,16 L0,10Z" fill="none" stroke="white" stroke-width="1.3"/>
            <path d="M0,10 L-8,7 L-6,13 Z" fill="white"/>
            <path d="M80,4 L90,-2 L94,4" fill="none" stroke="white" stroke-width="1.1"/>
            <path d="M80,16 L90,22 L94,16" fill="none" stroke="white" stroke-width="1.1"/>
          </g>

          <!-- Text: MISSION KALPANA -->
          <text x="100" y="194" text-anchor="middle" font-family="Orbitron, sans-serif" font-size="11" font-weight="700" fill="white" letter-spacing="1">MISSION KALPANA</text>
          <text x="100" y="207" text-anchor="middle" font-family="Share Tech Mono, monospace" font-size="8.5" fill="#8899cc" letter-spacing="2">STARC-IIITD</text>

          <!-- Bottom emblem circle -->
          <circle cx="100" cy="232" r="14" fill="#111" stroke="#888" stroke-width="1.5"/>
          <circle cx="100" cy="232" r="11" fill="none" stroke="#555" stroke-width="0.8"/>
          <text x="100" y="229" text-anchor="middle" font-family="Orbitron, sans-serif" font-size="5.5" fill="#aaa" letter-spacing="1">STARC</text>
          <!-- Mini rocket in emblem -->
          <g transform="translate(97,230)" stroke="#aaa" stroke-width="0.8" fill="none">
            <path d="M3,5 C3,5 1,2 3,0 C5,2 5,5 5,5Z"/>
            <path d="M1.5,4.5 L0,7 L1.5,6"/><path d="M4.5,4.5 L6,7 L4.5,6"/>
          </g>
        </svg>
      </div>
    </div>

    <!-- Status banner -->
    <div style="display:flex; align-items:center; gap:1rem; padding:1rem 1.4rem; background:rgba(255,153,0,0.07); border:1px solid rgba(255,153,0,0.2); margin-bottom:2.5rem;margin-top:1.5rem;">
      <div style="width:10px;height:10px;background:#FF9933;border-radius:50%;animation:blink 1.4s ease-in-out infinite;flex-shrink:0;box-shadow:0 0 8px #FF9933;"></div>
      <span style="font-family:'Share Tech Mono',monospace;font-size:0.75rem;letter-spacing:0.2em;color:#FF9933;">STATUS: ACTIVE DEVELOPMENT</span>
      <span style="font-family:'Share Tech Mono',monospace;font-size:0.7rem;color:var(--muted);margin-left:auto;">FLIGHT CONFIG: K1800ST-P-0</span>
    </div>

    <div class="vajra-grid" style="gap:2.5rem; margin-bottom:2.5rem;">
      <div class="vajra-desc">
        <p>Mission Kalpana — named in honour of Kalpana Chawla, India's first woman in space — is STARC's next high-power rocketry mission. The vehicle, ITR-1, is currently under active development and uses a purely passive stability architecture: larger fixed fins tuned for a 1.64-caliber margin, no servo actuation needed.</p>
        <p>Powered by the K1800ST motor, ITR-1 is designed to punch through Mach 0.511, reaching a peak velocity of 174 m/s and a simulated apogee of 1075 m. At 175 cm length and 13 cm diameter, it is a longer, faster vehicle built to validate passive stability at transonic speeds.</p>
        <p>The rocket carries a CANSAT payload and dual parachute recovery, inheriting the mission architecture from Vajra while proving that elegant simplicity is its own form of engineering excellence.</p>
        <div class="vajra-stats" style="margin-top:1.5rem;">
          <div class="stat-card gold-accent">
            <div class="stat-value" style="color:var(--gold);">1075<span style="font-size:1rem"> m</span></div>
            <div class="stat-label">Simulated Apogee</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">174<span style="font-size:1rem"> m/s</span></div>
            <div class="stat-label">Peak Velocity</div>
          </div>
          <div class="stat-card gold-accent">
            <div class="stat-value" style="color:var(--gold);">Mach<span style="font-size:1rem"> 0.511</span></div>
            <div class="stat-label">Peak Mach</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">152<span style="font-size:1rem"> m/s²</span></div>
            <div class="stat-label">Max Acceleration</div>
          </div>
          <div class="stat-card magenta-accent">
            <div class="stat-value">175<span style="font-size:1rem"> cm</span></div>
            <div class="stat-label">Total Length</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">13<span style="font-size:1rem"> cm</span></div>
            <div class="stat-label">Max Diameter</div>
          </div>
        </div>
      </div>

      <div style="display:flex;flex-direction:column;gap:1.2rem;">
        <div class="traj-container" style="padding:1.2rem 1rem;">
          <p class="traj-label" style="color:var(--gold);">// ITR-1 · SIDE PROFILE · 1:8 SCALE</p>
          <svg viewBox="0 0 560 120" width="100%" xmlns="http://www.w3.org/2000/svg">
            <defs><marker id="arr2" markerWidth="6" markerHeight="6" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 Z" fill="rgba(255,255,255,0.3)"/></marker></defs>
            <!-- Nosecone -->
            <path d="M28,58 C28,58 68,30 118,28 L118,90 C68,88 28,60 28,60Z" fill="none" stroke="#c9a227" stroke-width="1.5"/>
            <!-- Upper body -->
            <rect x="118" y="28" width="100" height="62" fill="none" stroke="rgba(0,229,255,0.4)" stroke-width="1.2"/>
            <!-- Coupler -->
            <rect x="216" y="32" width="14" height="54" fill="rgba(201,162,39,0.06)" stroke="rgba(201,162,39,0.3)" stroke-width="1"/>
            <!-- Mid body -->
            <rect x="230" y="28" width="90" height="62" fill="none" stroke="rgba(0,229,255,0.4)" stroke-width="1.2"/>
            <!-- Coupler 2 -->
            <rect x="318" y="32" width="14" height="54" fill="rgba(201,162,39,0.06)" stroke="rgba(201,162,39,0.3)" stroke-width="1"/>
            <!-- Motor body -->
            <rect x="332" y="28" width="120" height="62" fill="none" stroke="rgba(0,229,255,0.4)" stroke-width="1.2"/>
            <!-- Motor inner -->
            <rect x="370" y="40" width="80" height="38" fill="rgba(0,229,255,0.03)" stroke="rgba(0,229,255,0.15)" stroke-width="0.8" stroke-dasharray="3 3"/>
            <!-- Big passive fins -->
            <path d="M395,28 L440,0 L452,28" fill="rgba(201,162,39,0.04)" stroke="#c9a227" stroke-width="1.8"/>
            <path d="M395,90 L440,118 L452,90" fill="rgba(201,162,39,0.04)" stroke="#c9a227" stroke-width="1.8"/>
            <!-- Nozzle -->
            <path d="M448,42 L462,55 L448,68" fill="none" stroke="rgba(0,229,255,0.5)" stroke-width="1.2"/>
            <!-- CG -->
            <circle cx="330" cy="59" r="5" fill="none" stroke="#3a8fff" stroke-width="1.5"/>
            <text x="312" y="19" fill="#5ab0ff" font-family="Share Tech Mono, monospace" font-size="8">CG 123cm</text>
            <line x1="330" y1="22" x2="330" y2="54" stroke="rgba(90,176,255,0.3)" stroke-width="0.8" stroke-dasharray="2 2"/>
            <!-- CP -->
            <circle cx="382" cy="59" r="5" fill="#ff4040" opacity="0.85"/>
            <text x="364" y="19" fill="#ff6666" font-family="Share Tech Mono, monospace" font-size="8">CP 144cm</text>
            <line x1="382" y1="22" x2="382" y2="54" stroke="rgba(255,80,80,0.3)" stroke-width="0.8" stroke-dasharray="2 2"/>
            <!-- Stability span arrow -->
            <line x1="330" y1="15" x2="382" y2="15" stroke="rgba(255,255,255,0.15)" stroke-width="0.8" marker-end="url(#arr2)"/>
            <text x="348" y="10" fill="rgba(255,255,255,0.3)" font-family="Share Tech Mono, monospace" font-size="7">1.64 cal</text>
            <!-- Bottom labels -->
            <text x="52" y="112" fill="rgba(201,162,39,0.5)" font-family="Share Tech Mono, monospace" font-size="7.5" text-anchor="middle">NOSECONE</text>
            <text x="165" y="112" fill="rgba(0,229,255,0.4)" font-family="Share Tech Mono, monospace" font-size="7.5" text-anchor="middle">CANSAT BAY</text>
            <text x="275" y="112" fill="rgba(0,229,255,0.4)" font-family="Share Tech Mono, monospace" font-size="7.5" text-anchor="middle">AVIONICS</text>
            <text x="392" y="112" fill="rgba(0,229,255,0.4)" font-family="Share Tech Mono, monospace" font-size="7.5" text-anchor="middle">MOTOR</text>
            <text x="436" y="112" fill="rgba(201,162,39,0.6)" font-family="Share Tech Mono, monospace" font-size="7.5" text-anchor="middle">FINS</text>
          </svg>
        </div>

        <div style="background:var(--panel); border:1px solid rgba(201,162,39,0.2); padding:1.2rem;">
          <p style="font-family:'Share Tech Mono',monospace;font-size:0.68rem;letter-spacing:0.2em;color:var(--gold);margin-bottom:0.8rem;">// VS VAJRA — KEY DIFFERENCES</p>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.5rem 1rem;font-size:0.82rem;">
            <div style="color:var(--muted);">Stabilization</div><div style="color:var(--text);">Passive fixed fins</div>
            <div style="color:var(--muted);">Motor</div><div style="color:var(--text);">K1800ST-P-0</div>
            <div style="color:var(--muted);">Apogee</div><div style="color:var(--gold);">1075 m (+72 m)</div>
            <div style="color:var(--muted);">Peak velocity</div><div style="color:var(--gold);">174 m/s (+34 m/s)</div>
            <div style="color:var(--muted);">Max Mach</div><div style="color:var(--gold);">0.511 (+0.099)</div>
            <div style="color:var(--muted);">Dry mass</div><div style="color:var(--text);">10,369 g</div>
            <div style="color:var(--muted);">Launch mass</div><div style="color:var(--text);">13,141 g</div>
            <div style="color:var(--muted);">Dimensions</div><div style="color:var(--text);">175 × 13 cm</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PUBLICATIONS -->
<section id="publications">
  <div class="container">
    <div class="section-header">
      <p class="section-label">// PEER-REVIEWED RESEARCH</p>
      <h2 class="section-title">Publications &amp; <span>Research</span></h2>
      <div class="section-line"></div>
    </div>

    <div class="pub-card">
      <div class="pub-venue">IAF · GLEX 2025 · GLOBAL SPACE EXPLORATION CONFERENCE</div>
      <div class="pub-title">Design, Simulation, and Development of a High-Power Rocket with Active Canard Control and CANSAT Integration — Vajra</div>
      <div class="pub-authors">STARC — Space Technology and Research Community, IIIT Delhi &nbsp;·&nbsp; GLEX-2025 Proceedings</div>
    </div>

    <div class="pub-card">
      <div class="pub-venue">INTERNAL TECHNICAL REPORT · STARC / IIITD</div>
      <div class="pub-title">Gravity Variation Measurement via Pendulum Oscillation Experiment Onboard a CANSAT During High-Power Rocket Flight</div>
      <div class="pub-authors">STARC Avionics &amp; Payload Team, IIIT Delhi &nbsp;·&nbsp; Mission Science Division</div>
    </div>
  </div>
</section>

<!-- TEAM -->
<section id="team" style="background: rgba(0,10,25,0.4); border-top:1px solid var(--panel-border);">
  <div class="container">
    <div class="section-header">
      <p class="section-label">// CREW MANIFEST</p>
      <h2 class="section-title">The <span>Team</span></h2>
      <div class="section-line"></div>
    </div>

    <!-- Core Leadership -->
    <div style="margin-bottom:2.5rem;">
      <p style="font-family:'Share Tech Mono',monospace;font-size:0.7rem;letter-spacing:0.3em;color:var(--cyan);margin-bottom:1rem;">// CORE LEADERSHIP</p>
      <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;">
        <div class="member-card" style="border-color:rgba(201,162,39,0.3);background:rgba(201,162,39,0.04);">
          <div class="member-avatar" style="color:var(--gold);border-color:rgba(201,162,39,0.3);">SS</div>
          <div class="member-name">Sanat Sir</div>
          <div class="member-role" style="color:var(--gold);">Faculty Advisor</div>
        </div>
        <div class="member-card" style="border-color:rgba(201,162,39,0.3);background:rgba(201,162,39,0.04);">
          <div class="member-avatar" style="color:var(--gold);border-color:rgba(201,162,39,0.3);">PC</div>
          <div class="member-name">Partha Chowdhury</div>
          <div class="member-role" style="color:var(--gold);">Team Mentor</div>
        </div>
        <div class="member-card" style="border-color:rgba(0,229,255,0.4);background:rgba(0,229,255,0.05);">
          <div class="member-avatar" style="color:var(--cyan);border-color:rgba(0,229,255,0.4);">AN</div>
          <div class="member-name">Anish</div>
          <div class="member-role">Team Leader</div>
        </div>
      </div>
    </div>

    <!-- Two divisions -->
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin-bottom:2rem;">

      <!-- ROCKETRY DIVISION -->
      <div style="background:var(--panel);border:1px solid var(--panel-border);padding:1.5rem;position:relative;">
        <div class="corner-tl"></div><div class="corner-tr"></div><div class="corner-bl"></div><div class="corner-br"></div>
        <p style="font-family:'Share Tech Mono',monospace;font-size:0.68rem;letter-spacing:0.2em;color:var(--cyan);margin-bottom:1.2rem;">// 🚀 ROCKETRY DIVISION</p>

        <!-- Mentor -->
        <div style="display:flex;align-items:center;gap:0.8rem;padding:0.6rem 0.8rem;background:rgba(0,229,255,0.04);border:1px solid rgba(0,229,255,0.1);margin-bottom:0.8rem;border-left:3px solid rgba(0,229,255,0.3);">
          <div style="font-family:'Orbitron',sans-serif;font-size:0.75rem;font-weight:700;color:var(--cyan);">Advik (IIT2)</div>
          <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);margin-left:auto;">ROCKETRY MENTOR</div>
        </div>

        <!-- Mission Leader -->
        <div style="display:flex;align-items:center;gap:0.8rem;padding:0.7rem 0.8rem;background:rgba(0,229,255,0.07);border:1px solid rgba(0,229,255,0.25);margin-bottom:1rem;border-left:3px solid var(--cyan);">
          <div style="font-family:'Orbitron',sans-serif;font-size:0.8rem;font-weight:700;color:#fff;">Anish</div>
          <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--cyan);margin-left:auto;">MISSION LEADER</div>
        </div>

        <!-- Managers row -->
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:0.5rem;margin-bottom:1rem;">
          <div style="padding:0.5rem;background:rgba(0,0,0,0.3);border:1px solid var(--panel-border);text-align:center;">
            <div style="font-size:0.78rem;font-weight:600;color:var(--text);">Rudra</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.58rem;color:var(--muted);">SAFETY MGR</div>
          </div>
          <div style="padding:0.5rem;background:rgba(0,0,0,0.3);border:1px solid var(--panel-border);text-align:center;">
            <div style="font-size:0.78rem;font-weight:600;color:var(--text);">Sahil</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.58rem;color:var(--muted);">TECH MGR</div>
          </div>
          <div style="padding:0.5rem;background:rgba(0,0,0,0.3);border:1px solid var(--panel-border);text-align:center;">
            <div style="font-size:0.78rem;font-weight:600;color:var(--text);">Himanshu</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.58rem;color:var(--muted);">OPERATIONS</div>
          </div>
        </div>

        <!-- Subsystems -->
        <p style="font-family:'Share Tech Mono',monospace;font-size:0.6rem;letter-spacing:0.15em;color:var(--muted);margin-bottom:0.6rem;">SUBSYSTEMS</p>
        <div style="display:flex;flex-direction:column;gap:0.45rem;">
          <div style="padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid var(--panel-border);border-left:2px solid var(--magenta);">
            <div style="font-size:0.8rem;font-weight:600;color:var(--text);">Rocket Body</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);">Rudra, Shivang, Abhinav</div>
          </div>
          <div style="padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid var(--panel-border);border-left:2px solid var(--cyan);">
            <div style="font-size:0.8rem;font-weight:600;color:var(--text);">Recovery System</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);">Himanshu, Siddharth, Dhruv</div>
          </div>
          <div style="padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid var(--panel-border);border-left:2px solid var(--magenta);">
            <div style="font-size:0.8rem;font-weight:600;color:var(--text);">Avionics &amp; Electronics</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);">Shruti, Nishi, Riddhi, Shambhavi</div>
          </div>
          <div style="padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid var(--panel-border);border-left:2px solid var(--gold);">
            <div style="font-size:0.8rem;font-weight:600;color:var(--text);">Payload &amp; Ejection</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);">Vaibhav, Sahil</div>
          </div>
          <div style="padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid var(--panel-border);border-left:2px solid var(--cyan);">
            <div style="font-size:0.8rem;font-weight:600;color:var(--text);">Fittings</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);">Vaibhav</div>
          </div>
          <div style="padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid var(--panel-border);border-left:2px solid var(--gold);">
            <div style="font-size:0.8rem;font-weight:600;color:var(--text);">Ground Ops</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--muted);">Devaj, Tannistha, Yash</div>
          </div>
        </div>
      </div>

      <!-- CANSAT DIVISION -->
      <div style="background:var(--panel);border:1px solid rgba(201,162,39,0.2);padding:1.5rem;position:relative;">
        <div style="position:absolute;top:0;left:0;width:20px;height:20px;border-top:2px solid var(--gold);border-left:2px solid var(--gold);"></div>
        <div style="position:absolute;top:0;right:0;width:20px;height:20px;border-top:2px solid var(--gold);border-right:2px solid var(--gold);"></div>
        <div style="position:absolute;bottom:0;left:0;width:20px;height:20px;border-bottom:2px solid var(--gold);border-left:2px solid var(--gold);"></div>
        <div style="position:absolute;bottom:0;right:0;width:20px;height:20px;border-bottom:2px solid var(--gold);border-right:2px solid var(--gold);"></div>
        <p style="font-family:'Share Tech Mono',monospace;font-size:0.68rem;letter-spacing:0.2em;color:var(--gold);margin-bottom:1.2rem;">// 🛰️ CANSAT DIVISION</p>

        <!-- Mission Leader -->
        <div style="display:flex;align-items:center;gap:0.8rem;padding:0.7rem 0.8rem;background:rgba(201,162,39,0.07);border:1px solid rgba(201,162,39,0.25);margin-bottom:1rem;border-left:3px solid var(--gold);">
          <div style="font-family:'Orbitron',sans-serif;font-size:0.8rem;font-weight:700;color:#fff;">Vaibhav</div>
          <div style="font-family:'Share Tech Mono',monospace;font-size:0.62rem;color:var(--gold);margin-left:auto;">MISSION LEADER</div>
        </div>

        <!-- Managers row -->
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:0.5rem;margin-bottom:1rem;">
          <div style="padding:0.5rem;background:rgba(0,0,0,0.3);border:1px solid rgba(201,162,39,0.15);text-align:center;">
            <div style="font-size:0.78rem;font-weight:600;color:var(--text);">Sahil</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.58rem;color:var(--muted);">SAFETY MGR</div>
          </div>
          <div style="padding:0.5rem;background:rgba(0,0,0,0.3);border:1px solid rgba(201,162,39,0.15);text-align:center;">
            <div style="font-size:0.78rem;font-weight:600;color:var(--text);">Himanshu</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.58rem;color:var(--muted);">OPERATIONS</div>
          </div>
          <div style="padding:0.5rem;background:rgba(0,0,0,0.3);border:1px solid rgba(201,162,39,0.15);text-align:center;">
            <div style="font-size:0.78rem;font-weight:600;color:var(--text);">Shruti</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.58rem;color:var(--muted);">TECH MGR</div>
          </div>
        </div>

        <!-- Immediate tasks -->
        <p style="font-family:'Share Tech Mono',monospace;font-size:0.6rem;letter-spacing:0.15em;color:var(--muted);margin-bottom:0.6rem;">ACTIVE TASK LIST</p>
        <div style="display:flex;flex-direction:column;gap:0.45rem;">
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--gold);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">Develop Body Tube &amp; Nose Cone</div>
            <div style="font-family:'Share Tech Mono',monospace;font-size:0.6rem;color:var(--muted);margin-left:auto;">Rudra</div>
          </div>
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--gold);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">3D Design of Rocket</div>
          </div>
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--gold);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">Find Propulsion Module</div>
          </div>
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--cyan);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">Test Explosives (In-house &amp; Readymade)</div>
          </div>
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--cyan);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">Build &amp; Test Avionics</div>
          </div>
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--magenta);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">Fix Payload Design</div>
          </div>
          <div style="display:flex;align-items:center;gap:0.6rem;padding:0.5rem 0.7rem;background:rgba(0,0,0,0.2);border:1px solid rgba(201,162,39,0.12);">
            <div style="width:6px;height:6px;background:var(--muted);border-radius:50%;flex-shrink:0;"></div>
            <div style="font-size:0.8rem;color:var(--text);">Domestic Launch Site</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="footer-logo">STARC<span>.</span></div>
    <div class="footer-sub">SPACE TECHNOLOGY AND RESEARCH COMMUNITY · IIIT DELHI</div>
    <div class="footer-links">
      <a href="https://github.com" target="_blank">GitHub</a>
      <a href="https://www.linkedin.com/company/starc-iiitd/posts/?feedView=all" target="_blank">LinkedIn</a>
      <a href="https://www.instagram.com/starc_iiitd/" target="_blank">Instagram</a>
      <a href="#publications">Research</a>
      <a href="mailto:istc.starc.iiitd@gmail.com">istc.starc.iiitd@gmail.com</a>
    </div>
    <div class="footer-copy">© 2025 STARC — IIIT Delhi &nbsp;·&nbsp; Built for the stars.</div>
  </div>
</footer>

<script>
// Generate stars
const starsEl = document.getElementById('stars');
for (let i = 0; i < 180; i++) {
  const s = document.createElement('div');
  s.className = 'star';
  const x = Math.random() * 100;
  const y = Math.random() * 100;
  const d = (2 + Math.random() * 4).toFixed(1);
  const delay = (Math.random() * 4).toFixed(1);
  const op = (0.2 + Math.random() * 0.6).toFixed(2);
  s.style.cssText = `left:${x}%;top:${y}%;--d:${d}s;--delay:-${delay}s;--op:${op}`;
  if (Math.random() > 0.85) {
    s.style.width = s.style.height = '3px';
    s.style.background = Math.random() > 0.5 ? '#00e5ff' : '#c9a227';
    s.style.opacity = '0.3';
  }
  starsEl.appendChild(s);
}

// Smooth scroll
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', e => {
    const target = document.querySelector(a.getAttribute('href'));
    if (target) { e.preventDefault(); target.scrollIntoView({ behavior: 'smooth' }); }
  });
});

// Scroll reveal
const observer = new IntersectionObserver(entries => {
  entries.forEach(en => {
    if (en.isIntersecting) {
      en.target.style.opacity = '1';
      en.target.style.transform = 'translateY(0)';
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.comp-card, .stat-card, .pub-card, .member-card, .test-card, .check-item').forEach(el => {
  el.style.opacity = '0';
  el.style.transform = 'translateY(20px)';
  el.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
  observer.observe(el);
});
</script>
</body>
</html>
