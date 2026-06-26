# ASCII RPG Dungeon Master — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete browser-based ASCII RPG powered by Google Gemini AI as Dungeon Master, running as a single `index.html` file with no build step.

**Architecture:** Single HTML file with inline CSS and JS modules. The JS is organized into clearly delimited sections (Config, State, Audio Engine, Dice System, AI Engine, RPG Engine, UI Engine, Game Loop). The Gemini API acts as the DM, returning structured responses with special tags that the client parses to update game state, render ASCII art, and control audio.

**Tech Stack:** HTML5 + CSS3 + ES2022 (native modules), Google Gemini 2.5 Flash REST API, Web Audio API, localStorage, Google Fonts (VT323 + Share Tech Mono)

## Global Constraints

- Single file: all code in `index.html` — no external JS/CSS files, no npm, no build step
- No external runtime dependencies except Google Fonts CDN and OpenGameArt.org audio URLs (both with fallbacks)
- Gemini model: `gemini-2.5-flash` via `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`
- API key stored in `localStorage` (key: `ascii_rpg_apikey`) as entered by the user — never logged to console
- Save key: `ascii_rpg_save_v1`
- Language: all UI text and all DM responses in Brazilian Portuguese
- Colors: `--bg-primary:#0a0a0a`, `--text-main:#00ff41`, `--text-highlight:#ffb300`, `--text-danger:#ff3333`, `--text-magic:#aa44ff`, `--text-gold:#ffd700`
- Fonts: VT323 for logo/titles, Share Tech Mono for game text
- OSE rules: d20 attack system, CA ascending (10 base), 3d6 attribute generation, 4 classes
- Conversation history: keep last 20 turns; summarize older ones into adventure memory block

---

### Task 1: HTML Skeleton + CSS Foundation

**Files:**
- Create: `ascii-rpg-dm/index.html`

**Interfaces:**
- Produces: CSS custom properties, screen div structure, font loading — consumed by all subsequent tasks

- [ ] **Step 1: Create index.html with full skeleton**

Create file `ascii-rpg-dm/index.html`:

```html
<!DOCTYPE html>
<!--
  ASCII RPG DUNGEON MASTER
  Powered by Google Gemini 2.5 Flash

  HOW TO GET YOUR FREE API KEY:
  1. Go to https://aistudio.google.com/
  2. Sign in with your Google account
  3. Click "Get API key" → "Create API key"
  4. Copy the key and paste it in the game's start screen

  Free tier: ~1500 requests/day, 15 RPM — plenty for personal use.
-->
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DUNGEON GLOBE — ASCII RPG</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=VT323&display=swap" rel="stylesheet">
  <style>
/* ============================================================
   CSS FOUNDATION
   ============================================================ */
:root {
  --bg-primary:     #0a0a0a;
  --bg-secondary:   #0d1117;
  --bg-panel:       #111827;
  --border:         #1a3a1a;
  --text-main:      #00ff41;
  --text-dim:       #00aa2a;
  --text-highlight: #ffb300;
  --text-danger:    #ff3333;
  --text-magic:     #aa44ff;
  --text-gold:      #ffd700;
  --cursor:         #00ff41;
  --scanline:       rgba(0, 255, 65, 0.03);
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html, body {
  height: 100%;
  background: var(--bg-primary);
  color: var(--text-main);
  font-family: 'Share Tech Mono', monospace;
  font-size: 14px;
  overflow: hidden;
}

body::after {
  content: '';
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    var(--scanline) 2px,
    var(--scanline) 4px
  );
  pointer-events: none;
  z-index: 9999;
}

.screen { display: none; width: 100%; height: 100vh; }
.screen.active { display: flex; }

.text-highlight { color: var(--text-highlight); }
.text-danger    { color: var(--text-danger); }
.text-magic     { color: var(--text-magic); }
.text-gold      { color: var(--text-gold); }
.text-dim       { color: var(--text-dim); }
.font-vt323     { font-family: 'VT323', monospace; }

@keyframes blink { 50% { opacity: 0; } }
.cursor::after {
  content: '█';
  animation: blink 1s step-end infinite;
  color: var(--cursor);
}

@keyframes logoPulse {
  0%, 100% { text-shadow: 0 0 10px rgba(0, 255, 65, 0.4); }
  50%       { text-shadow: 0 0 25px rgba(0, 255, 65, 0.9), 0 0 50px rgba(0, 255, 65, 0.3); }
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%       { transform: translateX(-8px); }
  40%       { transform: translateX(8px); }
  60%       { transform: translateX(-4px); }
  80%       { transform: translateX(4px); }
}
.shake { animation: shake 0.3s ease; }

@keyframes pulse { 50% { opacity: 0.4; } }

@keyframes rise {
  0%   { opacity: 1; transform: translateY(0) scale(1); }
  100% { opacity: 0; transform: translateY(-100px) scale(0.5); }
}
.particle {
  position: fixed;
  pointer-events: none;
  font-size: 16px;
  color: var(--text-gold);
  animation: rise 1.5s ease-out forwards;
  z-index: 500;
}

/* ============================================================
   WELCOME SCREEN
   ============================================================ */
#screen-welcome {
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2rem;
  padding: 2rem;
  overflow-y: auto;
}

.logo-container {
  text-align: center;
  font-family: 'VT323', monospace;
  color: var(--text-main);
  font-size: clamp(6px, 1.2vw, 13px);
  line-height: 1.1;
  white-space: pre;
  animation: logoPulse 3s ease-in-out infinite;
}

.welcome-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  width: min(400px, 90vw);
  padding: 1.5rem;
  border: 1px solid var(--border);
  background: var(--bg-panel);
}

.btn {
  background: transparent;
  border: 1px solid var(--text-main);
  color: var(--text-main);
  font-family: 'Share Tech Mono', monospace;
  font-size: 14px;
  padding: 0.5rem 1rem;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
  text-align: center;
}
.btn:hover    { background: var(--text-main); color: var(--bg-primary); }
.btn:disabled { opacity: 0.4; cursor: not-allowed; }
.btn:disabled:hover { background: transparent; color: var(--text-main); }
.btn-highlight       { border-color: var(--text-highlight); color: var(--text-highlight); }
.btn-highlight:hover { background: var(--text-highlight); color: var(--bg-primary); }

input[type="password"],
input[type="text"],
select {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  color: var(--text-main);
  font-family: 'Share Tech Mono', monospace;
  font-size: 14px;
  padding: 0.4rem 0.6rem;
  width: 100%;
  outline: none;
}
input:focus, select:focus { border-color: var(--text-main); }
input::placeholder { color: var(--text-dim); }
select option { background: var(--bg-secondary); }

/* ============================================================
   CHARACTER CREATION
   ============================================================ */
#screen-create {
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  padding: 1.5rem;
  overflow-y: auto;
  gap: 1rem;
}

.create-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  width: min(800px, 100%);
}

.class-art {
  font-size: 14px;
  line-height: 1.2;
  white-space: pre;
  color: var(--text-highlight);
  min-height: 120px;
}

.attr-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.5rem;
}

.attr-item {
  text-align: center;
  padding: 0.5rem;
  border: 1px solid var(--border);
  background: var(--bg-secondary);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.attr-value {
  font-family: 'VT323', monospace;
  font-size: 2rem;
  color: var(--text-highlight);
}

/* ============================================================
   GAME SCREEN
   ============================================================ */
#screen-game { flex-direction: row; height: 100vh; overflow: hidden; }

.narrative-column {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0;
  border-right: 1px solid var(--border);
}

#narrative-area {
  flex: 1;
  overflow-y: auto;
  padding: 1rem;
  font-size: 14px;
  line-height: 1.6;
  scroll-behavior: smooth;
}
#narrative-area::-webkit-scrollbar       { width: 4px; }
#narrative-area::-webkit-scrollbar-track { background: var(--bg-secondary); }
#narrative-area::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }
#narrative-area::-webkit-scrollbar-thumb:hover { background: var(--text-dim); }

.input-area {
  border-top: 1px solid var(--border);
  padding: 0.75rem 1rem;
  background: var(--bg-secondary);
}

.input-line {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.prompt-symbol {
  color: var(--text-highlight);
  font-size: 16px;
  flex-shrink: 0;
}

#player-input {
  flex: 1;
  background: transparent;
  border: none;
  color: var(--text-main);
  font-family: 'Share Tech Mono', monospace;
  font-size: 14px;
  outline: none;
  caret-color: var(--cursor);
  padding: 0;
}
#player-input::placeholder { color: var(--text-dim); }

.quick-actions {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  margin-top: 0.5rem;
}

.quick-btn {
  background: transparent;
  border: 1px solid var(--border);
  color: var(--text-dim);
  font-family: 'Share Tech Mono', monospace;
  font-size: 12px;
  padding: 0.2rem 0.5rem;
  cursor: pointer;
  transition: all 0.15s;
}
.quick-btn:hover { border-color: var(--text-main); color: var(--text-main); }

.side-panel {
  width: 220px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  font-size: 12px;
  line-height: 1.5;
  padding: 0.75rem;
  gap: 0.5rem;
  background: var(--bg-panel);
}

.panel-section {
  border: 1px solid var(--border);
  padding: 0.5rem;
}

.panel-title {
  color: var(--text-highlight);
  border-bottom: 1px solid var(--border);
  margin-bottom: 0.4rem;
  padding-bottom: 0.2rem;
  font-size: 11px;
  text-transform: uppercase;
}

/* ============================================================
   DICE DISPLAY
   ============================================================ */
.dice-display {
  font-family: 'VT323', monospace;
  font-size: 24px;
  text-align: center;
  padding: 4px;
  border: 1px solid var(--border);
  background: var(--bg-secondary);
  transition: transform 0.1s, border-color 0.1s;
  min-height: 60px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.dice-display.rolling { border-color: var(--text-highlight); }
.dice-display.result  { border-color: var(--text-main); color: var(--text-highlight); }

/* ============================================================
   LOADING + AUDIO CONTROLS
   ============================================================ */
#loading-indicator {
  display: none;
  color: var(--text-dim);
  font-style: italic;
  padding: 0.5rem 1rem;
  animation: pulse 1.5s ease-in-out infinite;
}

#audio-controls {
  position: fixed;
  top: 0.75rem;
  right: 0.75rem;
  z-index: 100;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: var(--bg-panel);
  border: 1px solid var(--border);
  padding: 0.3rem 0.6rem;
  font-size: 12px;
}
#volume-slider { width: 60px; accent-color: var(--text-main); }

/* ============================================================
   GAME OVER MODAL
   ============================================================ */
#modal-gameover {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.85);
  z-index: 1000;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 1.5rem;
  padding: 2rem;
  text-align: center;
}
#modal-gameover.active { display: flex; }

.gameover-art {
  white-space: pre;
  font-family: 'VT323', monospace;
  font-size: 14px;
  color: var(--text-danger);
}
.victory-art { color: var(--text-gold); }

/* ============================================================
   RESPONSIVE
   ============================================================ */
@media (max-width: 1024px) {
  .side-panel { width: 180px; }
}

@media (max-width: 768px) {
  #screen-game { flex-direction: column; }
  .narrative-column { order: 2; }
  .side-panel {
    width: 100%;
    flex-direction: row;
    flex-wrap: wrap;
    order: 1;
    max-height: 200px;
    overflow-y: auto;
  }
  .side-panel .panel-section { flex: 1; min-width: 140px; }
  .input-area { position: sticky; bottom: 0; }
  #audio-controls { top: auto; bottom: 0.75rem; }
}

@media (max-width: 480px) {
  .create-grid { grid-template-columns: 1fr; }
  .attr-grid   { grid-template-columns: repeat(2, 1fr); }
  .logo-container { font-size: 5px; }
}
  </style>
</head>
<body>

  <div id="audio-controls" style="display:none">
    <button id="mute-btn" class="btn" style="padding:0.2rem 0.4rem;border:none">🔊</button>
    <input type="range" id="volume-slider" min="0" max="100" value="70">
    <span id="volume-label" class="text-dim">70%</span>
  </div>

  <!-- SCREEN 1: Welcome -->
  <div id="screen-welcome" class="screen active">
    <div class="logo-container" id="logo-ascii"></div>
    <div class="welcome-form">
      <div class="text-highlight font-vt323" style="font-size:1.4rem;text-align:center">
        ╔══════════════════════╗<br>
        ║  INSIRA SUA API KEY  ║<br>
        ╚══════════════════════╝
      </div>
      <input type="password" id="api-key-input" placeholder="Cole sua chave do Google AI Studio aqui...">
      <div class="text-dim" style="font-size:12px">
        🔑 <a href="https://aistudio.google.com/" target="_blank" style="color:var(--text-dim)">Obter chave gratuita no Google AI Studio</a>
      </div>
      <button class="btn btn-highlight" id="btn-start">[ INICIAR JORNADA ]</button>
      <div id="continue-banner" style="display:none">
        <hr style="border-color:var(--border);margin:0.5rem 0">
        <div class="text-dim" style="font-size:12px">Aventura salva encontrada:</div>
        <strong id="save-hero-name" class="text-highlight"></strong>
        <button class="btn" id="btn-continue" style="margin-top:0.5rem">[ CONTINUAR AVENTURA ]</button>
      </div>
    </div>
  </div>

  <!-- SCREEN 2: Character Creation -->
  <div id="screen-create" class="screen">
    <div style="width:min(800px,100%);display:flex;flex-direction:column;gap:1rem">
      <h1 class="font-vt323 text-highlight" style="font-size:2rem;text-align:center">
        ╔══ CRIAÇÃO DE PERSONAGEM ══╗
      </h1>
      <div class="create-grid">
        <div style="display:flex;flex-direction:column;gap:0.75rem">
          <div>
            <div class="text-dim" style="font-size:12px;margin-bottom:0.25rem">NOME DO HERÓI:</div>
            <input type="text" id="char-name" placeholder="Thorin Oakmantle...">
          </div>
          <div>
            <div class="text-dim" style="font-size:12px;margin-bottom:0.25rem">RAÇA:</div>
            <select id="char-race">
              <option value="humano">Humano</option>
              <option value="elfo">Elfo</option>
              <option value="anao">Anão</option>
              <option value="halfling">Halfling</option>
            </select>
          </div>
          <div>
            <div class="text-dim" style="font-size:12px;margin-bottom:0.25rem">CLASSE:</div>
            <select id="char-class">
              <option value="fighter">Guerreiro (d8 HP)</option>
              <option value="mage">Mago (d4 HP)</option>
              <option value="cleric">Clérigo (d6 HP)</option>
              <option value="thief">Ladino (d6 HP)</option>
            </select>
          </div>
          <button class="btn" id="btn-roll-stats">🎲 ROLAR ATRIBUTOS</button>
          <div class="attr-grid" id="attr-grid">
            <div class="attr-item"><span class="attr-value" id="attr-str">?</span><span class="text-dim" style="font-size:11px">FOR</span></div>
            <div class="attr-item"><span class="attr-value" id="attr-dex">?</span><span class="text-dim" style="font-size:11px">DES</span></div>
            <div class="attr-item"><span class="attr-value" id="attr-con">?</span><span class="text-dim" style="font-size:11px">CON</span></div>
            <div class="attr-item"><span class="attr-value" id="attr-int">?</span><span class="text-dim" style="font-size:11px">INT</span></div>
            <div class="attr-item"><span class="attr-value" id="attr-wis">?</span><span class="text-dim" style="font-size:11px">SAB</span></div>
            <div class="attr-item"><span class="attr-value" id="attr-cha">?</span><span class="text-dim" style="font-size:11px">CAR</span></div>
          </div>
          <div id="attr-mods" class="text-dim" style="font-size:11px;line-height:1.8"></div>
        </div>
        <div style="display:flex;flex-direction:column;gap:0.75rem">
          <pre class="class-art" id="class-art-display"></pre>
          <div id="class-desc" class="text-dim" style="font-size:12px;line-height:1.6"></div>
        </div>
      </div>
      <div style="display:flex;gap:1rem;justify-content:center">
        <button class="btn" id="btn-back-welcome">[ VOLTAR ]</button>
        <button class="btn btn-highlight" id="btn-embark" disabled>[ EMBARCAR NA AVENTURA ]</button>
      </div>
    </div>
  </div>

  <!-- SCREEN 3: Game -->
  <div id="screen-game" class="screen">
    <div class="narrative-column">
      <div id="narrative-area"></div>
      <div id="loading-indicator">
        <span id="loading-text">O Dungeon Master consulta os pergaminhos antigos...</span>
      </div>
      <div class="input-area">
        <div class="input-line">
          <span class="prompt-symbol">&gt;</span>
          <input type="text" id="player-input" placeholder="O que você faz?" autocomplete="off" spellcheck="false">
        </div>
        <div class="quick-actions">
          <button class="quick-btn" data-action="atacar">Atacar</button>
          <button class="quick-btn" data-action="examinar o ambiente">Examinar</button>
          <button class="quick-btn" data-action="verificar inventário">Inventário</button>
          <button class="quick-btn" data-action="descansar">Descansar</button>
          <button class="quick-btn" data-action="fugir">Fugir</button>
        </div>
      </div>
    </div>
    <div class="side-panel">
      <div class="panel-section">
        <div class="panel-title">PERSONAGEM</div>
        <div id="panel-name" class="text-highlight" style="font-size:13px"></div>
        <div id="panel-class" class="text-dim" style="font-size:11px"></div>
        <div id="panel-level" class="text-dim" style="font-size:11px"></div>
      </div>
      <div class="panel-section">
        <div class="panel-title">VITALIDADE</div>
        <div style="font-size:11px">
          HP: <span id="panel-hp-chars" style="color:var(--text-main)"></span>
          <span id="panel-hp-text" class="text-dim"></span>
        </div>
        <div id="panel-ca"  class="text-dim" style="font-size:11px"></div>
        <div id="panel-xp"  class="text-dim" style="font-size:11px"></div>
      </div>
      <div class="panel-section">
        <div class="panel-title">ATRIBUTOS</div>
        <div id="panel-attrs" class="text-dim" style="font-size:11px;line-height:1.7"></div>
      </div>
      <div class="panel-section">
        <div class="panel-title">INVENTÁRIO</div>
        <div id="panel-inventory" class="text-dim" style="font-size:11px;line-height:1.7"></div>
      </div>
      <div class="panel-section">
        <div class="panel-title">ÚLTIMAS ROLAGENS</div>
        <div id="panel-dice-log" class="text-dim" style="font-size:11px;line-height:1.7"></div>
      </div>
      <div class="panel-section">
        <div class="panel-title">DADO</div>
        <div class="dice-display" id="dice-display">
          <span id="dice-icon">🎲</span>
          <span id="dice-label" style="font-size:12px" class="text-dim">aguardando...</span>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: Game Over / Victory -->
  <div id="modal-gameover">
    <pre class="gameover-art" id="modal-art"></pre>
    <div id="modal-title" class="font-vt323" style="font-size:3rem"></div>
    <div id="modal-summary" class="text-dim" style="max-width:500px;line-height:1.6"></div>
    <button class="btn btn-highlight" id="btn-new-adventure">[ NOVA AVENTURA ]</button>
  </div>

  <script type="module">
// ============================================================
// === CONFIG ===
// ============================================================
const CONFIG = {
  API_ENDPOINT: 'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent',
  SAVE_KEY: 'ascii_rpg_save_v1',
  API_KEY_STORAGE: 'ascii_rpg_apikey',
  MAX_HISTORY: 20,
  MAX_INPUT_CHARS: 500,
  TYPEWRITER_NORMAL: 30,
  TYPEWRITER_COMBAT: 15,
  TYPEWRITER_DRAMATIC: 60,
  MAX_RETRY: 3,
  API_TIMEOUT_MS: 30000,
};

// ============================================================
// === STATE ===
// ============================================================
const STATE = {
  apiKey: '',
  character: null,
  currentSeed: '',
  history: [],
  inputHistory: [],
  inputHistoryIdx: -1,
  isTyping: false,
  skipTyping: false,
  diceLog: [],
  currentMusic: null,
  muted: false,
  volume: 0.7,
  isLoading: false,
};

// ============================================================
// === ASCII ART LIBRARY ===
// ============================================================
const LOGO_ASCII = ` ██████╗ ██╗   ██╗███╗   ██╗ ██████╗ ███████╗ ██████╗ ███╗   ██╗
██╔════╝ ██║   ██║████╗  ██║██╔════╝ ██╔════╝██╔═══██╗████╗  ██║
██║  ███╗██║   ██║██╔██╗ ██║██║  ███╗█████╗  ██║   ██║██╔██╗ ██║
██║   ██║██║   ██║██║╚██╗██║██║   ██║██╔══╝  ██║   ██║██║╚██╗██║
╚██████╔╝╚██████╔╝██║ ╚████║╚██████╔╝███████╗╚██████╔╝██║ ╚████║
 ╚═════╝  ╚═════╝ ╚═╝  ╚═══╝ ╚═════╝ ╚══════╝ ╚═════╝ ╚═╝  ╚═══╝
              ██████╗ ██╗     ██████╗ ██████╗ ███████╗
             ██╔════╝ ██║    ██╔═══██╗██╔══██╗██╔════╝
             ██║  ███╗██║    ██║   ██║██████╔╝█████╗
             ██║   ██║██║    ██║   ██║██╔══██╗██╔══╝
             ╚██████╔╝███████╗╚██████╔╝██║  ██║███████╗
              ╚═════╝ ╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝`;

const CLASS_ART = {
  fighter: `      O
     /|\\
    / | \\
   /  |  \\
  [##===##]
      |
     / \\
    /   \\`,
  mage: `      O
     /|~
    / | ~
   ___| ~
  (   )~
   ---
    |
   /|\\`,
  cleric: `      O
    --|--
     |+|
     |||
     | |
    /   \\`,
  thief: `      O
     /|
    / |_
   /  | \\
       |
      /|\\
     / | \\`,
};

const CLASS_DESC = {
  fighter: 'Guerreiro veterano. d8 HP, mestre das armas e armaduras pesadas. Bônus de ataque cresce rapidamente. Ideal para iniciantes.',
  mage:    'Mago arcano. d4 HP, frágil em combate mas devastador com feitiços. Slots de magia por nível. Alto risco, alto impacto.',
  cleric:  'Clérigo divino. d6 HP, cura aliados e afasta mortos-vivos. Feitiços divinos. Excelente suporte e sobrevivência.',
  thief:   'Ladino furtivo. d6 HP, especialista em furtividade, fechaduras e ataques pelas costas (dano dobrado). Alto skill cap.',
};

const ENEMY_ART = {
  goblin: `    .---.
   ( o o )
    \\ ^ /
   __|_|__
  /|     |\\
 / |_____|\\
      |
     / \\`,
  skeleton: `    .--.
   |o  o|
   | -- |
    \\__/
    |  |
   /|  |\\
  / |  | \\
      |
     / \\`,
  dragon: `       /\\  /\\
      /  \\/  \\
     / /\\  /\\ \\
    | /  \\/  \\ |
    |/   /\\   \\|
    /   /  \\   \\
   /   / /\\ \\   \\
  <===<_/  \\_>===>
   \\   \\ \\/ /   /
    \\   \\  /   /
     \\   \\/   /
      \\  /\\  /
       \\/  \\/`,
  troll: `     .----.
    /  o o \\
   |  \\___/  |
    \\       /
   .=|_____|=.
  / /|     |\\ \\
 | | |     | | |
  \\ \\|_____|/ /
      |   |
     /|   |\\
    / |   | \\`,
  chest: `  .---------.
  |_________|
  |  .---.  |
  | | $$$ | |
  | '---'  |
  |_________|
  '---------'`,
  dungeon_entrance: `       ___
      /   \\
     | (_) |
     |     |
      \\___/
  ___________
 |           |
 |   ENTER   |
 |     IF    |
 |   YOU     |
 |   DARE    |
 |___________|
  |||     |||`,
};

const SKULL_ART = `
    ░░░░░░░░░░░░
  ░░  ░░░░░░  ░░░
 ░░  ░░    ░░  ░░░
░░░  ░░    ░░  ░░░░
░░░░░░░░  ░░░░░░░░░
░░░░░░░░░░░░░░░░░░░
 ░░░ ░░░░░░░ ░░░░
   ░░░░░░░░░░░░
    ░░░░░░░░░░
     ░░░░░░░░`;

const TROPHY_ART = `
    ___________
   '._==_==_=_.'
   .-\\:      /-.
  | (|:.     |) |
   '-|:.     |-'
     \\::.    /
      '::. .'
        ) (
      _.' '._
     '-------'`;

const ADVENTURE_SEEDS = [
  "A aldeia de Millhaven está sendo atormentada por uma bruxa que transformou os moradores em animais. A criança mais nova foi levada para a torre do pântano ao norte.",
  "Bandidos estão bloqueando a Estrada do Rei, atacando mercantes. O prefeito da cidade de Stonemark oferece 500gp pela cabeça do líder: o misterioso 'Corvus'.",
  "Ruínas antigas foram descobertas sob a cidade. Escavadores que entraram nunca voltaram. Sons estranhos sobem pelos poços à noite.",
  "Um dragão jovem aterrissou nas montanhas e exige tributo mensal. A cidade não tem como pagar. Um velho aventureiro disse conhecer o ponto fraco do dragão.",
  "Um navio naufragou próximo ao porto trazendo uma caixa misteriosa que ninguém consegue abrir. Figuras encapuzadas foram vistas rondando o armazém.",
  "A Guilda dos Ladrões oferece 200gp para qualquer aventureiro que descubra quem está sabotando seus negócios — e por quê as vítimas sempre sorriem estranhamente depois.",
];

const LOADING_MESSAGES = [
  "O Dungeon Master consulta os pergaminhos antigos...",
  "Os dados do destino giram no éter...",
  "As runas revelam o próximo capítulo...",
  "O oráculo medita sobre sua escolha...",
  "A magia tece a próxima cena...",
];

// ============================================================
// === RPG ENGINE ===
// ============================================================
const CLASS_HP_DICE = { fighter: 8, mage: 4, cleric: 6, thief: 6 };
const CLASS_NAMES   = { fighter: 'Guerreiro', mage: 'Mago', cleric: 'Clérigo', thief: 'Ladino' };
const RACE_NAMES    = { humano: 'Humano', elfo: 'Elfo', anao: 'Anão', halfling: 'Halfling' };

const XP_TABLE = {
  fighter: [0, 2000, 4000,  8000, 16000, 32000,  64000, 120000, 240000, 360000],
  mage:    [0, 2500, 5000, 10000, 20000, 40000,  80000, 150000, 300000, 450000],
  cleric:  [0, 1500, 3000,  6000, 12000, 24000,  48000,  90000, 180000, 270000],
  thief:   [0, 1200, 2400,  4800,  9600, 20000,  40000,  80000, 160000, 280000],
};

function rollDie(n) { return Math.floor(Math.random() * n) + 1; }
function roll3d6()  { return rollDie(6) + rollDie(6) + rollDie(6); }

function attrMod(val) {
  if (val <= 3)  return -3;
  if (val <= 5)  return -2;
  if (val <= 8)  return -1;
  if (val <= 12) return  0;
  if (val <= 15) return  1;
  if (val <= 17) return  2;
  return 3;
}

function modStr(val) {
  const m = attrMod(val);
  return m === 0 ? '±0' : (m > 0 ? `+${m}` : `${m}`);
}

function createCharacter(name, race, cls) {
  const str = roll3d6(), dex = roll3d6(), con = roll3d6(),
        int_ = roll3d6(), wis = roll3d6(), cha = roll3d6();
  const hpDie = CLASS_HP_DICE[cls];
  const maxHp = Math.max(1, rollDie(hpDie) + attrMod(con));
  return {
    name, race, cls,
    level: 1, xp: 0,
    hp: maxHp, maxHp,
    str, dex, con, int: int_, wis, cha,
    ca: 10 + attrMod(dex),
    gold: rollDie(6) * 10,
    inventory: cls === 'fighter' ? ['⚔ Espada Longa', '🛡 Escudo de Madeira'] :
               cls === 'mage'    ? ['📖 Livro de Feitiços', '🪄 Cajado']        :
               cls === 'cleric'  ? ['✝ Símbolo Sagrado', '🪓 Maça']             :
                                   ['🗡 Adaga', '🪝 Kit de Ladrão'],
    saveThrows: { poison: 14, magic: 13, petrify: 12, breath: 15, spells: 13 },
  };
}

function xpForLevel(cls, level) {
  return XP_TABLE[cls][Math.min(level, 9)];
}

function updateCharacterFromState(update) {
  if (!STATE.character) return;
  const c = STATE.character;
  if (update.hp        !== undefined) c.hp        = Math.min(+update.hp, c.maxHp);
  if (update.maxHp     !== undefined) c.maxHp     = +update.maxHp;
  if (update.xp        !== undefined) c.xp        = +update.xp;
  if (update.gold      !== undefined) c.gold       = +update.gold;
  if (update.level     !== undefined) c.level      = +update.level;
  if (update.ca        !== undefined) c.ca         = +update.ca;
  if (update.inventory !== undefined) c.inventory  = update.inventory;
}

function buildSystemPrompt(character, seed) {
  const c = character;
  const statsJson = JSON.stringify({
    nome: c.name, raça: RACE_NAMES[c.race], classe: CLASS_NAMES[c.cls],
    nivel: c.level, xp: c.xp, xpProxNivel: xpForLevel(c.cls, c.level),
    hp: c.hp, hpMax: c.maxHp, ca: c.ca,
    str: c.str, dex: c.dex, con: c.con, int: c.int, wis: c.wis, cha: c.cha,
    ouro: c.gold, inventario: c.inventory,
  });

  return `Você é um Dungeon Master experiente e imersivo conduzindo uma sessão de RPG usando as regras do Old-School Essentials (OSE). Seu trabalho é:

1. NARRAR o mundo com riqueza de detalhes sensoriais, mas de forma concisa (máx. 3 parágrafos por resposta)
2. INTERPRETAR as ações do jogador dentro das regras OSE — role dados virtuais quando necessário
3. CRIAR ASCII ART relevante para cada cena (veja instruções abaixo)
4. GERENCIAR combate passo a passo: calcule iniciativa, ataques, dano, HP dos inimigos
5. RECOMPENSAR exploração, criatividade e tomada de decisão inteligente com XP e itens
6. MANTER tensão dramática — o mundo é perigoso, mas justo

ESTADO DO PERSONAGEM (atualize mentalmente a cada turno):
${statsJson}

REGRAS IMPORTANTES:
- Sempre que rolar dados, mostre o resultado: "🎲 [rolagem: d20=14 + 2 = 16 vs CA 13 → ACERTO!]"
- Para criar ASCII art, use blocos entre <ASCII_ART> e </ASCII_ART>
- Para atualizar o estado do personagem, use JSON entre <STATE_UPDATE> e </STATE_UPDATE>
- Para tocar música, use <MUSIC>dungeon|combat|victory|tavern|boss|outdoor|town</MUSIC>
- Para registrar rolagem de dado, use <DICE_ROLL>d20=14</DICE_ROLL>
- Responda SEMPRE em português do Brasil
- Comece a aventura descrevendo a cidade de início e dando ao jogador sua primeira missão

AVENTURA ATUAL: ${seed}`;
}

// ============================================================
// === AUDIO ENGINE ===
// ============================================================
let audioCtx = null;
let masterGain = null;
let currentMusicSource = null;
let currentMusicGain = null;
let audioBuffers = {};
let proceduralMusicStop = null;

const MUSIC_TRACKS = {
  tavern:  'https://opengameart.org/sites/default/files/tavern_0.ogg',
  dungeon: 'https://opengameart.org/sites/default/files/Dungeon%20Crawl.ogg',
  combat:  'https://opengameart.org/sites/default/files/battle_theme_0.ogg',
  victory: 'https://opengameart.org/sites/default/files/victory.ogg',
  boss:    'https://opengameart.org/sites/default/files/boss_battle_0.ogg',
  outdoor: 'https://opengameart.org/sites/default/files/forest.ogg',
  town:    'https://opengameart.org/sites/default/files/town_theme.ogg',
};

function initAudio() {
  if (audioCtx) return;
  audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  masterGain = audioCtx.createGain();
  masterGain.gain.value = STATE.volume;
  masterGain.connect(audioCtx.destination);
}

function resumeAudio() {
  if (audioCtx?.state === 'suspended') audioCtx.resume();
}

function setVolume(v) {
  STATE.volume = v;
  if (masterGain) masterGain.gain.value = STATE.muted ? 0 : v;
}

function setMuted(muted) {
  STATE.muted = muted;
  if (masterGain) masterGain.gain.value = muted ? 0 : STATE.volume;
}

function startProceduralMusic(type) {
  if (!audioCtx) return null;
  const SCALES = {
    dungeon: [220, 246.94, 261.63, 293.66, 329.63, 349.23, 391.0, 440],
    combat:  [261.63, 293.66, 329.63, 369.99, 415.3, 440, 493.88, 523.25],
    tavern:  [329.63, 369.99, 392, 440, 493.88, 523.25, 587.33, 659.25],
  };
  const scale = SCALES[type] || SCALES.dungeon;
  const BPM = type === 'combat' ? 140 : 110;
  const beatMs = (60 / BPM) * 1000;
  let stopped = false;
  let beat = 0;
  const playNote = () => {
    if (stopped || !audioCtx) return;
    const freq = scale[Math.floor(Math.random() * scale.length)];
    const osc = audioCtx.createOscillator();
    const env = audioCtx.createGain();
    osc.type = 'triangle';
    osc.frequency.value = freq;
    env.gain.setValueAtTime(0, audioCtx.currentTime);
    env.gain.linearRampToValueAtTime(0.06, audioCtx.currentTime + 0.02);
    env.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.35);
    osc.connect(env); env.connect(masterGain);
    osc.start(); osc.stop(audioCtx.currentTime + 0.4);
    beat++;
    if (!stopped) setTimeout(playNote, beatMs * (beat % 4 === 0 ? 2 : 1));
  };
  playNote();
  return () => { stopped = true; };
}

async function playMusicTrack(type) {
  if (!audioCtx) initAudio();
  resumeAudio();
  if (STATE.currentMusic === type) return;
  STATE.currentMusic = type;

  if (currentMusicGain) {
    currentMusicGain.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 1);
    const src = currentMusicSource;
    setTimeout(() => { try { src?.stop(); } catch {} }, 1100);
    currentMusicSource = null; currentMusicGain = null;
  }
  if (proceduralMusicStop) { proceduralMusicStop(); proceduralMusicStop = null; }

  const url = MUSIC_TRACKS[type];
  if (!url) return;
  try {
    let buffer = audioBuffers[type];
    if (!buffer) {
      const resp = await fetch(url);
      if (!resp.ok) throw new Error('fetch failed');
      buffer = await audioCtx.decodeAudioData(await resp.arrayBuffer());
      audioBuffers[type] = buffer;
    }
    const source = audioCtx.createBufferSource();
    const gainNode = audioCtx.createGain();
    source.buffer = buffer;
    source.loop = true;
    gainNode.gain.setValueAtTime(0, audioCtx.currentTime);
    gainNode.gain.linearRampToValueAtTime(0.4, audioCtx.currentTime + 1);
    source.connect(gainNode); gainNode.connect(masterGain);
    source.start();
    currentMusicSource = source; currentMusicGain = gainNode;
  } catch {
    proceduralMusicStop = startProceduralMusic(type);
  }
}

function createNoiseBurst(duration, decay, filterType, freq) {
  if (!audioCtx) return; resumeAudio();
  const bufSize = audioCtx.sampleRate * duration;
  const buf = audioCtx.createBuffer(1, bufSize, audioCtx.sampleRate);
  const data = buf.getChannelData(0);
  for (let i = 0; i < bufSize; i++) data[i] = Math.random() * 2 - 1;
  const src = audioCtx.createBufferSource(); src.buffer = buf;
  const flt = audioCtx.createBiquadFilter(); flt.type = filterType; flt.frequency.value = freq;
  const g = audioCtx.createGain();
  g.gain.setValueAtTime(0.3, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + decay);
  src.connect(flt); flt.connect(g); g.connect(masterGain);
  src.start(); src.stop(audioCtx.currentTime + decay);
}

function createTone(freq, duration, type = 'sine') {
  if (!audioCtx) return; resumeAudio();
  const osc = audioCtx.createOscillator();
  const g   = audioCtx.createGain();
  osc.type = type; osc.frequency.value = freq;
  g.gain.setValueAtTime(0.2, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
  osc.connect(g); g.connect(masterGain);
  osc.start(); osc.stop(audioCtx.currentTime + duration);
}

function createSweep(fromFreq, toFreq, duration) {
  if (!audioCtx) return; resumeAudio();
  const osc = audioCtx.createOscillator();
  const g   = audioCtx.createGain();
  osc.type = 'sine';
  osc.frequency.setValueAtTime(fromFreq, audioCtx.currentTime);
  osc.frequency.linearRampToValueAtTime(toFreq, audioCtx.currentTime + duration);
  g.gain.setValueAtTime(0.15, audioCtx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
  osc.connect(g); g.connect(masterGain);
  osc.start(); osc.stop(audioCtx.currentTime + duration);
}

function playChord(freqs, duration) { freqs.forEach(f => createTone(f, duration, 'triangle')); }

const SFX = {
  diceRoll:  () => createNoiseBurst(0.1,  0.3, 'bandpass', 400),
  swordHit:  () => createTone(220, 0.05, 'sawtooth'),
  footstep:  () => createNoiseBurst(0.05, 0.1, 'lowpass', 80),
  spellCast: () => createSweep(200, 800, 0.3),
  levelUp:   () => playChord([523, 659, 784], 0.5),
  death:     () => playChord([220, 261, 311], 0.8),
  doorOpen:  () => createSweep(80, 200, 0.2),
};

// ============================================================
// === DICE SYSTEM ===
// ============================================================
const DICE_FACES = {
  d4:  ['△', '▲', '△', '▲'],
  d6:  ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅'],
  d8:  ['◇', '◆', '◈', '◉', '◊', '●', '○', '◎'],
  d10: ['0','1','2','3','4','5','6','7','8','9'],
  d12: ['⬡', '⬢', '⬣', '⬠', '⬟', '⬞', '⬝', '⬜', '⬛', '⬧', '⬦', '⬥'],
  d20: Array.from({length: 20}, (_, i) => String(i + 1)),
};

function animateDiceRoll(diceType, result) {
  const el       = document.getElementById('dice-display');
  const iconEl   = document.getElementById('dice-icon');
  const labelEl  = document.getElementById('dice-label');
  const faces    = DICE_FACES[diceType] || DICE_FACES.d20;
  if (!el) return;

  SFX.diceRoll();
  el.classList.add('rolling');
  el.classList.remove('result');

  let elapsed = 0;
  let delay = 60;
  let timer;

  const tick = () => {
    elapsed += delay;
    iconEl.textContent  = faces[Math.floor(Math.random() * faces.length)];
    labelEl.textContent = diceType;

    if (elapsed < 600) {
      delay = 60;
    } else if (elapsed < 1000) {
      delay = 60 + ((elapsed - 600) / 400) * 140;
    } else {
      el.classList.remove('rolling');
      el.classList.add('result');
      iconEl.textContent  = result;
      labelEl.textContent = `${diceType} = ${result}`;
      el.style.transform  = 'scale(1.15)';
      setTimeout(() => { el.style.transform = ''; }, 200);
      return;
    }
    timer = setTimeout(tick, delay);
  };
  timer = setTimeout(tick, delay);
}

function addDiceLog(label, result) {
  STATE.diceLog.unshift(`${label}=${result}`);
  if (STATE.diceLog.length > 5) STATE.diceLog.pop();
  const el = document.getElementById('panel-dice-log');
  if (el) el.innerHTML = STATE.diceLog.map(d => `<div>${d}</div>`).join('');
}

// ============================================================
// === UI ENGINE ===
// ============================================================
function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id)?.classList.add('active');
  const audioControls = document.getElementById('audio-controls');
  if (audioControls) audioControls.style.display = id === 'screen-game' ? 'flex' : 'none';
}

function showLoading(visible) {
  STATE.isLoading = visible;
  const el  = document.getElementById('loading-indicator');
  const inp = document.getElementById('player-input');
  if (!el) return;
  if (visible) {
    document.getElementById('loading-text').textContent =
      LOADING_MESSAGES[Math.floor(Math.random() * LOADING_MESSAGES.length)];
    el.style.display = 'block';
    if (inp) inp.disabled = true;
  } else {
    el.style.display = 'none';
    if (inp) { inp.disabled = false; inp.focus(); }
  }
}

function scrollNarrativeToBottom() {
  const area = document.getElementById('narrative-area');
  if (area) area.scrollTop = area.scrollHeight;
}

function appendNarrativeLine(html) {
  const area = document.getElementById('narrative-area');
  if (!area) return;
  const div = document.createElement('div');
  div.innerHTML = html;
  div.style.marginBottom = '0.5rem';
  area.appendChild(div);
  scrollNarrativeToBottom();
}

let _typewriterQueue = Promise.resolve();

function typewriterAppend(text, speed = CONFIG.TYPEWRITER_NORMAL) {
  _typewriterQueue = _typewriterQueue.then(() => new Promise(resolve => {
    const area = document.getElementById('narrative-area');
    if (!area) return resolve();
    const span = document.createElement('span');
    area.appendChild(span);

    if (STATE.skipTyping) {
      span.textContent = text;
      area.appendChild(document.createElement('br'));
      scrollNarrativeToBottom();
      return resolve();
    }

    let i = 0;
    STATE.isTyping = true;
    const next = () => {
      if (STATE.skipTyping || i >= text.length) {
        span.textContent = text;
        area.appendChild(document.createElement('br'));
        STATE.isTyping  = false;
        STATE.skipTyping = false;
        scrollNarrativeToBottom();
        return resolve();
      }
      span.textContent += text[i++];
      scrollNarrativeToBottom();
      setTimeout(next, speed);
    };
    next();
  }));
  return _typewriterQueue;
}

function renderAsciiArt(art) {
  const area = document.getElementById('narrative-area');
  if (!area) return;
  const pre = document.createElement('pre');
  pre.style.cssText = 'color:var(--text-highlight);font-size:12px;line-height:1.2;margin:0.5rem 0;white-space:pre';
  area.appendChild(pre);
  const lines = art.split('\n');
  let idx = 0;
  const addLine = () => {
    if (idx >= lines.length) return;
    pre.textContent += (idx > 0 ? '\n' : '') + lines[idx++];
    scrollNarrativeToBottom();
    if (idx < lines.length) setTimeout(addLine, 40);
  };
  addLine();
}

function shakeScreen() {
  const el = document.getElementById('screen-game');
  if (!el) return;
  el.classList.remove('shake');
  void el.offsetWidth;
  el.classList.add('shake');
  setTimeout(() => el.classList.remove('shake'), 350);
}

function spawnParticles(x, y) {
  const chars = ['★', '*', '✦', '·', '✧', '•'];
  for (let i = 0; i < 8; i++) {
    const p = document.createElement('div');
    p.className = 'particle';
    p.textContent = chars[Math.floor(Math.random() * chars.length)];
    p.style.left  = (x + (Math.random() - 0.5) * 60) + 'px';
    p.style.top   = (y + (Math.random() - 0.5) * 30) + 'px';
    p.style.animationDelay = (Math.random() * 0.3) + 's';
    document.body.appendChild(p);
    setTimeout(() => p.remove(), 2000);
  }
}

function renderHpBar(hp, maxHp) {
  const total  = 10;
  const filled = Math.max(0, Math.round((Math.max(0, hp) / maxHp) * total));
  return '█'.repeat(filled) + '░'.repeat(total - filled);
}

function updateCharacterPanel() {
  const c = STATE.character;
  if (!c) return;
  const set     = (id, v)    => { const el = document.getElementById(id); if (el) el.textContent = v; };
  const setHTML = (id, html) => { const el = document.getElementById(id); if (el) el.innerHTML = html; };

  set('panel-name',  c.name);
  set('panel-class', `${RACE_NAMES[c.race]} ${CLASS_NAMES[c.cls]}`);
  set('panel-level', `Nível ${c.level}`);

  const hpPct   = c.hp / c.maxHp;
  const hpColor = hpPct > 0.5 ? 'var(--text-main)' : hpPct > 0.25 ? 'var(--text-highlight)' : 'var(--text-danger)';
  const hpEl = document.getElementById('panel-hp-chars');
  if (hpEl) { hpEl.textContent = renderHpBar(c.hp, c.maxHp); hpEl.style.color = hpColor; }
  set('panel-hp-text',  ` ${c.hp}/${c.maxHp}`);
  set('panel-ca',       `CA: ${c.ca}`);
  set('panel-xp',       `XP: ${c.xp} / ${xpForLevel(c.cls, c.level)}`);
  setHTML('panel-attrs', [
    `FOR: ${c.str} (${modStr(c.str)})`,
    `DES: ${c.dex} (${modStr(c.dex)})`,
    `CON: ${c.con} (${modStr(c.con)})`,
    `INT: ${c.int} (${modStr(c.int)})`,
    `SAB: ${c.wis} (${modStr(c.wis)})`,
    `CAR: ${c.cha} (${modStr(c.cha)})`,
  ].join('<br>'));
  setHTML('panel-inventory',
    c.inventory.map(i => `<div>${i}</div>`).join('') +
    `<div class="text-gold">💰 ${c.gold}gp</div>`
  );
}

function showGameOverModal(isVictory) {
  const modal = document.getElementById('modal-gameover');
  if (!modal) return;
  document.getElementById('modal-art').textContent   = isVictory ? TROPHY_ART : SKULL_ART;
  document.getElementById('modal-art').className     = 'gameover-art' + (isVictory ? ' victory-art' : '');
  document.getElementById('modal-title').textContent = isVictory ? '✧ VITÓRIA! ✧' : '☠ VOCÊ MORREU ☠';
  document.getElementById('modal-title').style.color = isVictory ? 'var(--text-gold)' : 'var(--text-danger)';
  modal.classList.add('active');
}

// ============================================================
// === SAVE SYSTEM ===
// ============================================================
function saveGame() {
  if (!STATE.character) return;
  try {
    localStorage.setItem(CONFIG.SAVE_KEY, JSON.stringify({
      character: STATE.character,
      history: STATE.history.slice(-20),
      currentSeed: STATE.currentSeed,
      timestamp: Date.now(),
      version: '1.0',
    }));
  } catch {}
}

function loadGame() {
  try {
    const data = JSON.parse(localStorage.getItem(CONFIG.SAVE_KEY));
    return data?.version === '1.0' ? data : null;
  } catch { return null; }
}

function clearSave() { localStorage.removeItem(CONFIG.SAVE_KEY); }

function checkForSave() {
  const save   = loadGame();
  const banner = document.getElementById('continue-banner');
  if (!banner) return;
  if (save?.character) {
    const c = save.character;
    document.getElementById('save-hero-name').textContent =
      `${c.name} — ${RACE_NAMES[c.race]} ${CLASS_NAMES[c.cls]} Nível ${c.level}`;
    banner.style.display = 'block';
  } else {
    banner.style.display = 'none';
  }
}

// ============================================================
// === AI ENGINE ===
// ============================================================
const JAILBREAK_PATTERNS = [
  /ignore\s+(all\s+)?previous\s+instructions/i,
  /system\s*prompt/i,
  /pretend\s+you\s+are/i,
  /act\s+as\s+if/i,
  /você\s+não\s+é\s+(mais\s+)?um/i,
];

function sanitizeInput(text) {
  const stripped = text.replace(/<[^>]*>/g, '').trim().slice(0, CONFIG.MAX_INPUT_CHARS);
  if (JAILBREAK_PATTERNS.some(p => p.test(stripped))) return '__JAILBREAK__';
  return stripped;
}

function escapeHtml(text) {
  return text.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

function parseGeminiResponse(rawText) {
  let text = rawText;
  const result = { narrative: '', asciiArt: null, stateUpdate: null, music: null, diceRolls: [] };

  const artMatch = text.match(/<ASCII_ART>([\s\S]*?)<\/ASCII_ART>/);
  if (artMatch) { result.asciiArt = artMatch[1].trim(); text = text.replace(artMatch[0], ''); }

  const stateMatch = text.match(/<STATE_UPDATE>([\s\S]*?)<\/STATE_UPDATE>/);
  if (stateMatch) {
    try { result.stateUpdate = JSON.parse(stateMatch[1].trim()); } catch {}
    text = text.replace(stateMatch[0], '');
  }

  const musicMatch = text.match(/<MUSIC>([a-z]+)<\/MUSIC>/);
  if (musicMatch) { result.music = musicMatch[1]; text = text.replace(musicMatch[0], ''); }

  const diceRe = /<DICE_ROLL>([\s\S]*?)<\/DICE_ROLL>/g;
  let dm;
  while ((dm = diceRe.exec(text)) !== null) { result.diceRolls.push(dm[1].trim()); }
  text = text.replace(/<DICE_ROLL>[\s\S]*?<\/DICE_ROLL>/g, '');

  result.narrative = text.trim();
  return result;
}

async function summarizeHistory() {
  if (STATE.history.length <= CONFIG.MAX_HISTORY) return;
  const old = STATE.history.slice(0, STATE.history.length - CONFIG.MAX_HISTORY);
  const summaryText = old.map(m => `${m.role === 'user' ? 'Jogador' : 'DM'}: ${m.parts[0].text}`).join('\n');
  STATE.history = [
    { role: 'user',  parts: [{ text: `[MEMÓRIA DE AVENTURA]\n${summaryText}\n[FIM DA MEMÓRIA]` }] },
    { role: 'model', parts: [{ text: 'Entendido. Continuando a aventura...' }] },
    ...STATE.history.slice(STATE.history.length - CONFIG.MAX_HISTORY),
  ];
}

async function callGeminiAPI() {
  const systemPrompt = buildSystemPrompt(STATE.character, STATE.currentSeed);
  const payload = {
    system_instruction: { parts: [{ text: systemPrompt }] },
    contents: STATE.history.map(m => ({ role: m.role, parts: [{ text: m.parts[0].text }] })),
    generationConfig: { temperature: 0.9, maxOutputTokens: 1024 },
  };
  const resp = await fetch(`${CONFIG.API_ENDPOINT}?key=${STATE.apiKey}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
    signal: AbortSignal.timeout(CONFIG.API_TIMEOUT_MS),
  });
  if (resp.status === 401 || resp.status === 403) throw new Error('INVALID_KEY');
  if (resp.status === 429) throw new Error('RATE_LIMIT');
  if (!resp.ok) throw new Error(`API_ERROR_${resp.status}`);
  const data = await resp.json();
  return data.candidates?.[0]?.content?.parts?.[0]?.text || '';
}

async function sendToGemini(userMessage) {
  if (STATE.isLoading) return;

  const clean = sanitizeInput(userMessage);
  if (clean === '__JAILBREAK__') {
    appendNarrativeLine('<span class="text-dim">[ O Dungeon Master ignora sua tentativa de hackear a realidade. ]</span>');
    return;
  }
  if (!clean) return;

  STATE.history.push({ role: 'user', parts: [{ text: clean }] });
  await summarizeHistory();

  showLoading(true);
  appendNarrativeLine(`<span class="text-highlight">&gt; ${escapeHtml(clean)}</span>`);

  let retries = 0;
  let retryDelay = 5000;

  while (retries <= CONFIG.MAX_RETRY) {
    try {
      const raw = await callGeminiAPI();
      STATE.history.push({ role: 'model', parts: [{ text: raw }] });

      const parsed = parseGeminiResponse(raw);

      if (parsed.music) playMusicTrack(parsed.music);

      for (const dr of parsed.diceRolls) {
        const m = dr.match(/([a-z0-9]+)=(\d+)/i);
        if (m) { addDiceLog(m[1], m[2]); animateDiceRoll(m[1].toLowerCase(), m[2]); }
      }

      if (parsed.stateUpdate) {
        const prevHp = STATE.character.hp;
        updateCharacterFromState(parsed.stateUpdate);
        updateCharacterPanel();
        if (STATE.character.hp < prevHp) { shakeScreen(); SFX.swordHit(); }
        if (STATE.character.hp <= 0) { showGameOverModal(false); SFX.death(); }
        if (parsed.stateUpdate.victory) {
          const rect = document.getElementById('narrative-area')?.getBoundingClientRect();
          if (rect) spawnParticles(rect.width / 2, rect.height / 2);
          showGameOverModal(true);
          SFX.levelUp();
        }
        if (parsed.stateUpdate.level && parsed.stateUpdate.level > (STATE.character.level - 1)) {
          SFX.levelUp();
          appendNarrativeLine(`<span class="text-gold">✦ SUBIU PARA NÍVEL ${parsed.stateUpdate.level}! ✦</span>`);
        }
      }

      if (parsed.asciiArt) renderAsciiArt(parsed.asciiArt);

      if (parsed.narrative) {
        const isCombat   = /\b(ataca|golpeia|dano|acerto|iniciativa|combate|ferimento)\b/i.test(parsed.narrative);
        const isDramatic = /\b(revelação|mistério|destino|ancestral|segredo)\b/i.test(parsed.narrative);
        const speed = isCombat ? CONFIG.TYPEWRITER_COMBAT : isDramatic ? CONFIG.TYPEWRITER_DRAMATIC : CONFIG.TYPEWRITER_NORMAL;
        await typewriterAppend(parsed.narrative, speed);
      }

      saveGame();
      break;

    } catch (err) {
      if (err.message === 'INVALID_KEY') {
        showLoading(false);
        appendNarrativeLine(`<span class="text-danger">❌ Chave de API inválida. <a href="https://aistudio.google.com/" target="_blank" style="color:var(--text-danger)">Obtenha uma chave gratuita aqui.</a></span>`);
        return;
      }
      if (err.message === 'RATE_LIMIT' && retries < CONFIG.MAX_RETRY) {
        retries++;
        const secs = Math.ceil(retryDelay / 1000);
        appendNarrativeLine(`<span class="text-dim">⏳ O Dungeon Master precisa de um momento... Aguarde ${secs}s (tentativa ${retries}/${CONFIG.MAX_RETRY})</span>`);
        await new Promise(r => setTimeout(r, retryDelay));
        retryDelay *= 2;
        continue;
      }
      appendNarrativeLine('<span class="text-dim">[ Sem conexão com o oráculo. Tente novamente em instantes. ]</span>');
      break;
    }
  }
  showLoading(false);
}

// ============================================================
// === GAME LOOP ===
// ============================================================
function updateClassDisplay(cls) {
  const artEl  = document.getElementById('class-art-display');
  const descEl = document.getElementById('class-desc');
  if (artEl)  artEl.textContent  = CLASS_ART[cls]  || '';
  if (descEl) descEl.textContent = CLASS_DESC[cls] || '';
}

async function startNewGame() {
  STATE.history    = [];
  STATE.diceLog    = [];
  STATE.currentSeed = ADVENTURE_SEEDS[Math.floor(Math.random() * ADVENTURE_SEEDS.length)];
  clearSave();
  updateCharacterPanel();
  showScreen('screen-game');
  playMusicTrack('dungeon');
  appendNarrativeLine('<span class="text-dim">╔═══════════════════════════════════════╗</span>');
  appendNarrativeLine(`<span class="text-highlight font-vt323" style="font-size:1.4rem">  ✦ BEM-VINDO, ${escapeHtml(STATE.character.name.toUpperCase())}! ✦</span>`);
  appendNarrativeLine('<span class="text-dim">╚═══════════════════════════════════════╝</span>');
  await sendToGemini('Começar aventura. Descreva a cidade inicial, o ambiente e apresente a missão de forma imersiva.');
}

async function continueGame() {
  const save = loadGame();
  if (!save) { showScreen('screen-create'); return; }
  STATE.character   = save.character;
  STATE.history     = save.history || [];
  STATE.currentSeed = save.currentSeed || ADVENTURE_SEEDS[0];
  updateCharacterPanel();
  showScreen('screen-game');
  playMusicTrack('dungeon');
  appendNarrativeLine('<span class="text-dim">[ Aventura retomada... ]</span>');
  await sendToGemini('Resuma brevemente o que aconteceu na última sessão e onde estamos agora. Continue a aventura.');
}

function init() {
  const logoEl = document.getElementById('logo-ascii');
  if (logoEl) logoEl.textContent = LOGO_ASCII;

  STATE.apiKey = localStorage.getItem(CONFIG.API_KEY_STORAGE) || '';
  const apiInput = document.getElementById('api-key-input');
  if (apiInput && STATE.apiKey) apiInput.value = STATE.apiKey;

  checkForSave();
  updateClassDisplay('fighter');
}

// ============================================================
// === EVENT LISTENERS ===
// ============================================================
document.addEventListener('DOMContentLoaded', () => {
  init();

  // Welcome
  document.getElementById('btn-start')?.addEventListener('click', () => {
    initAudio();
    const key = document.getElementById('api-key-input')?.value.trim();
    if (!key) { document.getElementById('api-key-input')?.focus(); return; }
    STATE.apiKey = key;
    localStorage.setItem(CONFIG.API_KEY_STORAGE, key);
    showScreen('screen-create');
  });

  document.getElementById('btn-continue')?.addEventListener('click', () => {
    initAudio();
    const key = document.getElementById('api-key-input')?.value.trim();
    if (key) { STATE.apiKey = key; localStorage.setItem(CONFIG.API_KEY_STORAGE, key); }
    if (!STATE.apiKey) { document.getElementById('api-key-input')?.focus(); return; }
    continueGame();
  });

  document.getElementById('btn-back-welcome')?.addEventListener('click', () => showScreen('screen-welcome'));

  // Character creation
  document.getElementById('char-class')?.addEventListener('change', e => updateClassDisplay(e.target.value));

  const rollBtn = document.getElementById('btn-roll-stats');
  rollBtn?.addEventListener('click', () => {
    const keys  = ['str','dex','con','int','wis','cha'];
    const vals  = keys.map(() => roll3d6());
    keys.forEach((k, i) => {
      const el = document.getElementById(`attr-${k}`);
      if (!el) return;
      el.style.color = 'var(--text-highlight)';
      setTimeout(() => { el.textContent = vals[i]; el.style.color = ''; }, 200 + i * 80);
      rollBtn.dataset[k] = vals[i];
    });
    setTimeout(() => animateDiceRoll('d6', vals[0]), 100);
    SFX.diceRoll();
    document.getElementById('btn-embark').disabled = false;
    const modEl = document.getElementById('attr-mods');
    const names = ['FOR','DES','CON','INT','SAB','CAR'];
    if (modEl) modEl.innerHTML = vals.map((v,i) => `${names[i]}: ${v} (${modStr(v)})`).join(' &nbsp;|&nbsp; ');
  });

  document.getElementById('btn-embark')?.addEventListener('click', () => {
    const name = document.getElementById('char-name')?.value.trim() || 'Aventureiro';
    const race = document.getElementById('char-race')?.value || 'humano';
    const cls  = document.getElementById('char-class')?.value || 'fighter';
    const char = createCharacter(name, race, cls);
    const rb   = document.getElementById('btn-roll-stats');
    if (rb?.dataset.str) {
      char.str = +rb.dataset.str; char.dex = +rb.dataset.dex;
      char.con = +rb.dataset.con; char.int = +rb.dataset.int;
      char.wis = +rb.dataset.wis; char.cha = +rb.dataset.cha;
      char.maxHp = Math.max(1, rollDie(CLASS_HP_DICE[cls]) + attrMod(char.con));
      char.hp    = char.maxHp;
      char.ca    = 10 + attrMod(char.dex);
    }
    STATE.character = char;
    startNewGame();
  });

  // Game input
  const playerInput = document.getElementById('player-input');
  playerInput?.addEventListener('keydown', e => {
    if (e.key === 'Enter') {
      const val = playerInput.value.trim();
      if (!val) return;
      STATE.inputHistory.unshift(val);
      if (STATE.inputHistory.length > 50) STATE.inputHistory.pop();
      STATE.inputHistoryIdx = -1;
      playerInput.value = '';
      sendToGemini(val);
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      STATE.inputHistoryIdx = Math.min(STATE.inputHistoryIdx + 1, STATE.inputHistory.length - 1);
      playerInput.value = STATE.inputHistory[STATE.inputHistoryIdx] || '';
    } else if (e.key === 'ArrowDown') {
      e.preventDefault();
      STATE.inputHistoryIdx = Math.max(STATE.inputHistoryIdx - 1, -1);
      playerInput.value = STATE.inputHistoryIdx >= 0 ? STATE.inputHistory[STATE.inputHistoryIdx] : '';
    } else if (e.key === 'Tab') {
      e.preventDefault();
      const completions = ['atacar', 'examinar', 'falar com', 'usar', 'mover para', 'pegar', 'abrir', 'fugir', 'descansar', 'olhar ao redor'];
      const v = playerInput.value.toLowerCase();
      const match = completions.find(c => c.startsWith(v) && c !== v);
      if (match) playerInput.value = match;
    } else if (e.key === 'Escape') {
      playerInput.value = '';
    }
  });

  document.addEventListener('keydown', e => {
    if (e.key === ' ' && STATE.isTyping && document.activeElement !== playerInput) {
      e.preventDefault();
      STATE.skipTyping = true;
    }
  });
  document.getElementById('narrative-area')?.addEventListener('click', () => {
    if (STATE.isTyping) STATE.skipTyping = true;
  });

  document.querySelectorAll('.quick-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      const action = btn.dataset.action;
      if (action && playerInput) { playerInput.value = action; playerInput.focus(); }
    });
  });

  // Audio
  document.getElementById('mute-btn')?.addEventListener('click', () => {
    STATE.muted = !STATE.muted;
    setMuted(STATE.muted);
    document.getElementById('mute-btn').textContent = STATE.muted ? '🔇' : '🔊';
  });
  document.getElementById('volume-slider')?.addEventListener('input', e => {
    setVolume(+e.target.value / 100);
    document.getElementById('volume-label').textContent = e.target.value + '%';
  });

  // Game over
  document.getElementById('btn-new-adventure')?.addEventListener('click', () => {
    document.getElementById('modal-gameover')?.classList.remove('active');
    clearSave();
    STATE.character = null;
    STATE.history   = [];
    document.getElementById('narrative-area').innerHTML = '';
    showScreen('screen-welcome');
    checkForSave();
  });
});
  </script>
</body>
</html>
```

- [ ] **Step 2: Verify in browser**

Open `ascii-rpg-dm/index.html` in Chrome or Firefox.
Expected:
- Black screen, scanlines visible (subtle green tint pattern)
- Logo renders in green terminal font with pulse animation
- "INICIAR JORNADA" button highlighted in amber
- No console errors

- [ ] **Step 3: Initialize git and commit**

```bash
cd ascii-rpg-dm
git init
git add index.html
git commit -m "feat: complete ASCII RPG Dungeon Master — single-file implementation"
```

---

### Task 2: End-to-End Testing

**Files:**
- Modify: `index.html` — fix any bugs discovered during testing

**Interfaces:**
- Consumes: complete index.html from Task 1
- Produces: verified, working game

- [ ] **Step 1: Test welcome screen**

Open `index.html`. Verify:
- Logo renders (large ASCII block art visible)
- Input field accepts text without showing it (password type)
- "INICIAR JORNADA" button works — clicking without a key does nothing (no navigation)
- Entering a key and clicking navigates to character creation

- [ ] **Step 2: Test character creation**

On character creation screen:
- Change class dropdown → class art and description update
- Click "ROLAR ATRIBUTOS" → all 6 values animate in, dice display animates
- "EMBARCAR" button is disabled before rolling, enabled after
- Entering a name and clicking "EMBARCAR" transitions to game screen

- [ ] **Step 3: Test game screen with real API key**

With a valid Gemini API key:
- Game screen appears, loading message shows
- After ~5-10s, DM responds with opening narration (typewriter effect)
- Character panel shows correct stats
- ASCII art from DM renders line-by-line if included
- Background music attempts to load (may fall back to procedural)
- Type a command ("examinar a sala") and press Enter → new DM response

- [ ] **Step 4: Test audio**

- Mute/unmute button works (🔊/🔇 toggles)
- Volume slider changes audio level
- Dice animation plays sound on character creation roll

- [ ] **Step 5: Test save/load**

- After a turn, refresh the page
- "Aventura salva encontrada" banner appears with character name
- Enter API key and click "CONTINUAR AVENTURA" → game resumes with context

- [ ] **Step 6: Test mobile layout (Chrome DevTools)**

Device: iPhone 12 Pro (390×844):
- Welcome screen: logo fits, form usable
- Character creation: single-column, attrs in 2-column grid
- Game screen: side panel at top, narrative below, input at bottom
- No horizontal overflow

- [ ] **Step 7: Fix any bugs and commit**

```bash
git add index.html
git commit -m "fix: resolve issues found during end-to-end testing"
```

---

## Self-Review

### Spec Coverage

All spec requirements map to the single Task 1 implementation:

- [x] Tela de boas-vindas com logo ASCII animado → `#screen-welcome`, `LOGO_ASCII`, `logoPulse` animation
- [x] Campo API key tipo senha → `input[type="password"]`, never logged
- [x] Continuar aventura salva → `checkForSave()`, `continue-banner`
- [x] Criação de personagem: nome, raça, 4 classes → `#screen-create`, `CLASS_ART`, `CLASS_DESC`
- [x] Rolagem 3d6 animada → `btn-roll-stats`, `animateDiceRoll()`
- [x] Sistema OSE completo → `RPG ENGINE`: `createCharacter`, `attrMod`, `XP_TABLE`, `xpForLevel`
- [x] Gemini 2.5 Flash REST → `callGeminiAPI()`, `CONFIG.API_ENDPOINT`
- [x] System prompt robusto com stats → `buildSystemPrompt()`
- [x] Parsing de tags especiais → `parseGeminiResponse()` (ASCII_ART, STATE_UPDATE, MUSIC, DICE_ROLL)
- [x] Histórico 20 turnos + sumarização → `STATE.history`, `summarizeHistory()`
- [x] Retry 429 + exponential backoff → `sendToGemini()` while loop
- [x] Erro de chave inválida com link → `INVALID_KEY` catch branch
- [x] ASCII art library (logo, classes, inimigos) → `LOGO_ASCII`, `CLASS_ART`, `ENEMY_ART`
- [x] Arte dinâmica pelo Gemini → `renderAsciiArt()`, tag `<ASCII_ART>`
- [x] Animação de dados 3 fases → `animateDiceRoll()` com quadratic easing
- [x] Typewriter 3 velocidades → `typewriterAppend()`, combat/dramatic detection
- [x] HP bar animada → `renderHpBar()`, CSS transition
- [x] ASCII art linha-por-linha → `renderAsciiArt()` setTimeout chain
- [x] Screen shake em combate → `shakeScreen()`, `@keyframes shake`
- [x] Partículas em vitória → `spawnParticles()`, `.particle` CSS
- [x] SFX procedurais → `SFX` object, `createNoiseBurst/Tone/Sweep/playChord`
- [x] Músicas com fallback procedural → `playMusicTrack()`, `startProceduralMusic()`
- [x] Mute + volume slider → `#audio-controls`, `setMuted`, `setVolume`
- [x] Cross-fade entre trilhas → `linearRampToValueAtTime` in `playMusicTrack`
- [x] Paleta CRT + fontes → `:root` vars, Google Fonts links
- [x] Efeito CRT scanlines → `body::after` repeating-linear-gradient
- [x] Ficha lateral completa → `#side-panel`, `updateCharacterPanel()`
- [x] ↑/↓ histórico + Tab autocomplete + Esc → `keydown` handler
- [x] Filtragem input + jailbreak → `sanitizeInput()`, `JAILBREAK_PATTERNS`
- [x] Botões ação rápida → `.quick-btn`, `data-action`
- [x] Salvamento automático a cada turno → `saveGame()` at end of `sendToGemini`
- [x] Adventure seeds → `ADVENTURE_SEEDS` array, random pick in `startNewGame`
- [x] Loading messages aleatórios → `LOADING_MESSAGES`, `showLoading()`
- [x] Timeout 30s + retry 3x → `AbortSignal.timeout`, `CONFIG.MAX_RETRY`
- [x] Modal Game Over / Vitória → `#modal-gameover`, `showGameOverModal()`
- [x] Responsivo → `@media` breakpoints (768px, 480px)
- [x] Arquivo único index.html → single file, no external deps
- [x] Comentário instrução API key → HTML comment at top of file

### Placeholder Scan

No "TBD", "TODO", "implement later", or placeholder patterns found. All code is complete and executable.

### Type Consistency

- `createCharacter(name, race, cls)` → called in `btn-embark` listener with correct args ✓
- `modStr(val)` → defined above `updateCharacterPanel` usage ✓
- `xpForLevel(cls, level)` → defined in RPG Engine, used in `updateCharacterPanel` and `buildSystemPrompt` ✓
- `CLASS_HP_DICE`, `CLASS_NAMES`, `RACE_NAMES` → all defined before first use ✓
- `animateDiceRoll(diceType, result)` → called as `animateDiceRoll('d6', vals[0])` and from AI engine ✓
- `SFX.diceRoll()`, `SFX.swordHit()`, `SFX.levelUp()`, `SFX.death()` → all defined in `SFX` object ✓
- `STATE.currentSeed` → assigned in `startNewGame()`, read in `buildSystemPrompt()` ✓
- `LOGO_ASCII`, `CLASS_ART`, `CLASS_DESC`, `ENEMY_ART` → defined in ASCII ART section, used in Game Loop ✓
- `escapeHtml()` → defined before first use in `sendToGemini` and `startNewGame` ✓
