<!DOCTYPE html>
<html lang="en"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STARK // Archive Table — Offline HUD</title>
<style>
  :root {
    --bg-void: #030c14;
    --bg-table: #061b2c;
    --bg-radial: #0b2d47;
    --glass-1: rgba(82, 204, 255, 0.065);
    --glass-2: rgba(105, 218, 255, 0.11);
    --glass-3: rgba(12, 42, 66, 0.78);
    --glass-solid: rgba(7, 25, 40, 0.92);
    --line-soft: rgba(114, 224, 255, 0.18);
    --line-mid: rgba(114, 224, 255, 0.36);
    --line-bright: rgba(145, 237, 255, 0.76);
    --cyan: #63e2ff;
    --cyan-ice: #c8f4ff;
    --text-main: #e9faff;
    --text-dim: #8cc2d6;
    --text-muted: #5d91a6;
    --amber: #ffae42;
    --amber-soft: rgba(255, 174, 66, 0.16);
    --crimson: #ff5d6c;
    --crimson-soft: rgba(255, 93, 108, 0.16);
    --mint: #5effc8;
    --mint-soft: rgba(94, 255, 200, 0.13);
    --custom: #a792ff;
    --custom-soft: rgba(167, 146, 255, 0.16);
    --shadow-glow: 0 0 28px rgba(72, 206, 255, 0.12), inset 0 1px 0 rgba(210, 246, 255, 0.22);
    --font-ui: 'Bahnschrift', 'DIN Alternate', 'Segoe UI', system-ui, -apple-system, sans-serif;
    --font-mono: 'Cascadia Mono', 'SFMono-Regular', 'Consolas', 'Liberation Mono', monospace;
    --radius-cut: polygon(0 0, calc(100% - 14px) 0, 100% 14px, 100% 100%, 14px 100%, 0 calc(100% - 14px));
    --radius-cut-sm: polygon(0 0, calc(100% - 9px) 0, 100% 9px, 100% 100%, 9px 100%, 0 calc(100% - 9px));
  }

  * { box-sizing: border-box; }
  html, body { height: 100%; margin: 0; }

  body {
    font-family: var(--font-ui);
    color: var(--text-main);
    background:
      radial-gradient(ellipse 90% 65% at 50% 12%, rgba(16, 74, 114, 0.55) 0%, transparent 62%),
      radial-gradient(circle at 86% 82%, rgba(35, 130, 178, 0.18) 0%, transparent 40%),
      linear-gradient(160deg, var(--bg-void) 0%, var(--bg-table) 48%, #041320 100%);
    background-attachment: fixed;
    overflow-x: hidden;
    line-height: 1.4;
  }

  /* Glass-table hologram grid & rings backdrop */
  .hud-backdrop {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }
  .hud-backdrop::before {
    content: "";
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(to right, rgba(99, 226, 255, 0.045) 1px, transparent 1px),
      linear-gradient(to bottom, rgba(99, 226, 255, 0.045) 1px, transparent 1px);
    background-size: 48px 48px;
    mask-image: radial-gradient(circle at 50% 42%, black 22%, transparent 88%);
  }
  .hud-backdrop::after {
    content: "";
    position: absolute;
    width: 980px;
    height: 980px;
    left: 50%;
    top: 44%;
    transform: translate(-50%, -50%);
    border-radius: 50%;
    border: 1px solid rgba(99, 226, 255, 0.075);
    box-shadow:
      0 0 0 90px rgba(99, 226, 255, 0.014),
      inset 0 0 0 110px rgba(99, 226, 255, 0.015),
      inset 0 0 0 220px rgba(99, 226, 255, 0.01);
  }
  .hud-scanline {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 1;
    background: repeating-linear-gradient(
      to bottom,
      rgba(255, 255, 255, 0.012) 0px,
      rgba(255, 255, 255, 0.012) 1px,
      transparent 1px,
      transparent 4px
    );
    opacity: 0.45;
  }

  /* App shell */
  .app-shell {
    position: relative;
    z-index: 2;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  /* Slanted Stark Header */
  .stark-header {
    position: sticky;
    top: 0;
    z-index: 40;
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 10px 18px;
    background: linear-gradient(180deg, rgba(6, 26, 43, 0.92) 0%, rgba(5, 20, 34, 0.78) 100%);
    backdrop-filter: blur(18px) saturate(135%);
    -webkit-backdrop-filter: blur(18px) saturate(135%);
    border-bottom: 1px solid var(--line-mid);
    box-shadow: 0 8px 32px rgba(0, 8, 18, 0.55), inset 0 -1px 0 rgba(160, 238, 255, 0.16);
    flex-wrap: wrap;
  }

  .stark-brand {
    position: relative;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 6px 26px 6px 14px;
    background: linear-gradient(105deg, rgba(99, 226, 255, 0.18), rgba(99, 226, 255, 0.04));
    border: 1px solid var(--line-mid);
    clip-path: polygon(0 0, 100% 0, calc(100% - 18px) 100%, 0 100%);
    cursor: pointer;
    flex-shrink: 0;
  }
  .stark-brand::before {
    content: "";
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    width: 3px;
    background: var(--cyan);
    box-shadow: 0 0 12px var(--cyan);
  }
  .brand-wordmark {
    transform: skewX(-12deg);
    display: flex;
    flex-direction: column;
    line-height: 1.05;
  }
  .brand-title {
    font-size: 1.18rem;
    font-weight: 800;
    letter-spacing: 0.22em;
    color: var(--cyan-ice);
    text-shadow: 0 0 14px rgba(99, 226, 255, 0.55);
  }
  .brand-sub {
    font-family: var(--font-mono);
    font-size: 0.62rem;
    letter-spacing: 0.16em;
    color: var(--cyan);
    margin-top: 2px;
  }

  .header-search {
    position: relative;
    flex: 1 1 220px;
    max-width: 360px;
    min-width: 170px;
  }
  .header-search input {
    width: 100%;
    height: 36px;
    padding: 0 34px 0 34px;
    background: rgba(5, 22, 36, 0.72);
    border: 1px solid var(--line-soft);
    clip-path: var(--radius-cut-sm);
    color: var(--text-main);
    font-family: var(--font-ui);
    font-size: 0.88rem;
    outline: none;
    transition: border-color 0.18s, box-shadow 0.18s;
  }
  .header-search input:focus {
    border-color: var(--cyan);
    box-shadow: 0 0 0 2px rgba(99, 226, 255, 0.18), inset 0 0 12px rgba(99, 226, 255, 0.08);
  }
  .header-search svg {
    position: absolute;
    left: 11px;
    top: 50%;
    transform: translateY(-50%);
    width: 15px;
    height: 15px;
    stroke: var(--text-dim);
    pointer-events: none;
  }
  .header-search .clear-btn {
    position: absolute;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: none;
    color: var(--text-dim);
    cursor: pointer;
    font-size: 1rem;
    padding: 2px 5px;
    display: none;
  }
  .header-search .clear-btn.visible { display: block; }

  .header-actions {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-left: auto;
    flex-wrap: wrap;
  }

  .save-pill {
    font-family: var(--font-mono);
    font-size: 0.68rem;
    color: var(--text-dim);
    padding: 4px 9px;
    border: 1px solid rgba(114, 224, 255, 0.16);
    background: rgba(99, 226, 255, 0.05);
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .save-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--mint);
    box-shadow: 0 0 8px var(--mint);
  }

  /* Buttons */
  .btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    height: 34px;
    padding: 0 12px;
    font-family: var(--font-ui);
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    color: var(--cyan-ice);
    background: rgba(99, 226, 255, 0.09);
    border: 1px solid var(--line-soft);
    clip-path: var(--radius-cut-sm);
    cursor: pointer;
    transition: background 0.15s, border-color 0.15s, box-shadow 0.15s, transform 0.1s;
    white-space: nowrap;
  }
  .btn:hover {
    background: rgba(99, 226, 255, 0.18);
    border-color: var(--line-bright);
    box-shadow: 0 0 14px rgba(99, 226, 255, 0.22);
  }
  .btn:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible {
    outline: 2px solid var(--cyan);
    outline-offset: 2px;
  }
  .btn:active { transform: translateY(1px); }
  .btn-primary {
    background: linear-gradient(135deg, rgba(99, 226, 255, 0.28), rgba(45, 165, 220, 0.24));
    border-color: var(--cyan);
    color: #fff;
    box-shadow: 0 0 16px rgba(99, 226, 255, 0.2);
  }
  .btn-primary:hover {
    background: linear-gradient(135deg, rgba(99, 226, 255, 0.4), rgba(55, 185, 240, 0.34));
  }
  .btn-amber {
    background: var(--amber-soft);
    border-color: rgba(255, 174, 66, 0.55);
    color: #ffd79e;
  }
  .btn-amber:hover {
    background: rgba(255, 174, 66, 0.26);
    border-color: var(--amber);
  }
  .btn-danger {
    background: var(--crimson-soft);
    border-color: rgba(255, 93, 108, 0.5);
    color: #ffc2c8;
  }
  .btn-danger:hover {
    background: rgba(255, 93, 108, 0.28);
    border-color: var(--crimson);
  }
  .btn-ghost {
    background: transparent;
    border-color: transparent;
    color: var(--text-dim);
  }
  .btn-ghost:hover {
    background: rgba(99, 226, 255, 0.08);
    border-color: var(--line-soft);
    color: var(--text-main);
  }
  .btn-active {
    background: rgba(99, 226, 255, 0.26);
    border-color: var(--cyan);
    color: #fff;
    box-shadow: 0 0 16px rgba(99, 226, 255, 0.28);
  }
  .btn-sm { height: 28px; padding: 0 9px; font-size: 0.72rem; }
  .btn svg { width: 14px; height: 14px; flex-shrink: 0; }

  /* Workspace Grid */
  .workspace {
    display: grid;
    grid-template-columns: 266px minmax(0, 1fr);
    flex: 1;
    min-height: 0;
    position: relative;
  }
  .workspace.json-open {
    grid-template-columns: 248px minmax(0, 1fr) minmax(350px, 415px);
  }

  /* Left Category Deck */
  .rail {
    background: linear-gradient(180deg, rgba(6, 24, 39, 0.78), rgba(4, 15, 25, 0.85));
    backdrop-filter: blur(14px);
    border-right: 1px solid var(--line-soft);
    padding: 14px 12px 24px;
    display: flex;
    flex-direction: column;
    gap: 14px;
    overflow-y: auto;
    max-height: calc(100vh - 60px);
    position: sticky;
    top: 60px;
  }
  .rail-title {
    font-family: var(--font-mono);
    font-size: 0.66rem;
    letter-spacing: 0.14em;
    color: var(--text-muted);
    padding: 0 6px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .cat-list { display: flex; flex-direction: column; gap: 4px; }
  .cat-btn {
    width: 100%;
    display: flex;
    align-items: center;
    gap: 9px;
    padding: 8px 10px;
    background: transparent;
    border: 1px solid transparent;
    border-left: 2px solid transparent;
    color: var(--text-dim);
    font-family: var(--font-ui);
    font-size: 0.79rem;
    text-align: left;
    cursor: pointer;
    transition: background 0.14s, color 0.14s, border-color 0.14s;
  }
  .cat-btn:hover {
    background: rgba(99, 226, 255, 0.08);
    color: var(--text-main);
    border-color: rgba(99, 226, 255, 0.15);
  }
  .cat-btn.active {
    background: linear-gradient(90deg, rgba(99, 226, 255, 0.2), rgba(99, 226, 255, 0.04));
    border-color: var(--line-mid);
    border-left: 3px solid var(--cyan);
    color: #fff;
    box-shadow: inset 0 0 18px rgba(99, 226, 255, 0.08);
  }
  .cat-btn .cat-icon {
    width: 18px;
    height: 18px;
    display: grid;
    place-items: center;
    color: var(--cyan);
    opacity: 0.85;
    flex-shrink: 0;
  }
  .cat-btn .cat-label { flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .cat-count {
    font-family: var(--font-mono);
    font-size: 0.68rem;
    padding: 1px 6px;
    background: rgba(99, 226, 255, 0.09);
    border: 1px solid rgba(99, 226, 255, 0.16);
    color: var(--cyan-ice);
  }

  .telemetry-box {
    margin-top: auto;
    padding: 11px;
    background: var(--glass-1);
    border: 1px solid var(--line-soft);
    clip-path: var(--radius-cut-sm);
    font-family: var(--font-mono);
    font-size: 0.68rem;
    color: var(--text-dim);
    display: grid;
    gap: 6px;
  }
  .telemetry-row { display: flex; justify-content: space-between; gap: 8px; }
  .telemetry-val { color: var(--cyan-ice); font-weight: 700; }

  /* Main Stage */
  .stage {
    padding: 16px 20px 44px;
    display: flex;
    flex-direction: column;
    gap: 14px;
    min-width: 0;
  }

  /* Filter Toolbar */
  .toolbar {
    background: linear-gradient(135deg, rgba(11, 38, 60, 0.72), rgba(6, 22, 37, 0.72));
    backdrop-filter: blur(14px);
    border: 1px solid var(--line-soft);
    box-shadow: var(--shadow-glow);
    clip-path: var(--radius-cut);
    padding: 12px 14px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .toolbar-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    flex-wrap: wrap;
  }
  .stage-heading {
    display: flex;
    align-items: baseline;
    gap: 10px;
    min-width: 0;
  }
  .stage-heading h1 {
    margin: 0;
    font-size: 1.24rem;
    letter-spacing: 0.08em;
    font-weight: 700;
    color: var(--cyan-ice);
  }
  .stage-heading .result-meta {
    font-family: var(--font-mono);
    font-size: 0.72rem;
    color: var(--text-dim);
  }

  .toolbar-controls {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
  }
  .filter-group {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    background: rgba(4, 18, 30, 0.65);
    border: 1px solid var(--line-soft);
    padding: 2px 6px 2px 8px;
    height: 30px;
  }
  .filter-group label {
    font-family: var(--font-mono);
    font-size: 0.64rem;
    color: var(--text-muted);
    letter-spacing: 0.08em;
    white-space: nowrap;
  }
  .filter-group select {
    background: transparent;
    border: none;
    color: var(--cyan-ice);
    font-family: var(--font-ui);
    font-size: 0.73rem;
    outline: none;
    cursor: pointer;
    max-width: 128px;
  }
  .filter-group select option { background: #071f33; color: var(--text-main); }

  /* Stacked Dossier Card Grid */
  .dossier-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(292px, 1fr));
    gap: 18px;
    padding-top: 6px;
  }

  .dossier-stack {
    position: relative;
    transition: transform 0.18s ease;
  }
  /* Stacked hologram layers behind each dossier card */
  .dossier-stack::before,
  .dossier-stack::after {
    content: "";
    position: absolute;
    inset: 0;
    clip-path: var(--radius-cut);
    border: 1px solid rgba(99, 226, 255, 0.18);
    background: rgba(20, 76, 110, 0.16);
    pointer-events: none;
    transition: transform 0.2s ease, border-color 0.2s ease;
  }
  .dossier-stack::before {
    transform: translate(6px, 6px);
    z-index: 0;
  }
  .dossier-stack::after {
    transform: translate(3px, 3px);
    background: rgba(14, 58, 86, 0.26);
    border-color: rgba(99, 226, 255, 0.26);
    z-index: 1;
  }
  .dossier-stack:hover {
    transform: translateY(-2px);
  }
  .dossier-stack:hover::before {
    transform: translate(9px, 9px);
    border-color: rgba(99, 226, 255, 0.34);
  }
  .dossier-stack:hover::after {
    transform: translate(4px, 4px);
    border-color: rgba(99, 226, 255, 0.48);
  }

  .dossier-card {
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    height: 100%;
    padding: 13px;
    background: linear-gradient(155deg, rgba(14, 50, 76, 0.78) 0%, rgba(6, 24, 39, 0.84) 60%, rgba(4, 17, 29, 0.9) 100%);
    backdrop-filter: blur(14px);
    border: 1px solid var(--line-mid);
    clip-path: var(--radius-cut);
    box-shadow: var(--shadow-glow);
    cursor: pointer;
    gap: 10px;
  }
  .dossier-card.selected {
    border-color: var(--cyan);
    box-shadow: 0 0 24px rgba(99, 226, 255, 0.3), inset 0 0 22px rgba(99, 226, 255, 0.12);
  }
  .dossier-card.is-redacted {
    border-color: rgba(255, 174, 66, 0.48);
  }

  .card-head {
    display: grid;
    grid-template-columns: 68px minmax(0, 1fr);
    gap: 11px;
    align-items: start;
  }
  .portrait-slot {
    width: 68px;
    height: 82px;
    position: relative;
    border: 1px solid var(--line-mid);
    background:
      radial-gradient(circle at 50% 35%, rgba(99, 226, 255, 0.22), rgba(3, 15, 25, 0.92));
    overflow: hidden;
    clip-path: var(--radius-cut-sm);
    display: grid;
    place-items: center;
    flex-shrink: 0;
  }
  .portrait-slot img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    filter: saturate(0.88) contrast(1.06);
  }
  .portrait-slot .portrait-reticle {
    position: absolute;
    inset: 3px;
    border: 1px dashed rgba(99, 226, 255, 0.24);
    pointer-events: none;
  }
  .portrait-slot.locked img,
  .portrait-slot.locked svg {
    filter: blur(8px) brightness(0.6);
  }

  .card-id-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    margin-bottom: 3px;
  }
  .rec-id {
    font-family: var(--font-mono);
    font-size: 0.64rem;
    letter-spacing: 0.1em;
    color: var(--cyan);
  }
  .cat-tag {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    padding: 1px 6px;
    background: rgba(99, 226, 255, 0.1);
    border: 1px solid rgba(99, 226, 255, 0.22);
    color: var(--cyan-ice);
    white-space: nowrap;
    max-width: 132px;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .card-title {
    margin: 0;
    font-size: 1rem;
    font-weight: 700;
    color: var(--text-main);
    line-height: 1.2;
  }
  .card-sub {
    margin: 2px 0 0;
    font-size: 0.76rem;
    color: var(--text-dim);
    line-height: 1.28;
  }
  .card-summary {
    margin: 0;
    font-size: 0.78rem;
    color: #c7e8f5;
    line-height: 1.42;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .redacted-veil {
    padding: 7px 9px;
    background: repeating-linear-gradient(
      -45deg,
      rgba(255, 174, 66, 0.08) 0 8px,
      rgba(0, 0, 0, 0.26) 8px 16px
    );
    border: 1px dashed rgba(255, 174, 66, 0.45);
    font-family: var(--font-mono);
    font-size: 0.68rem;
    color: #ffd79e;
  }

  /* Compact Telemetry Bars */
  .metrics-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
  }
  .metric-cell {
    background: rgba(3, 15, 25, 0.6);
    border: 1px solid rgba(114, 224, 255, 0.14);
    padding: 5px 6px;
    min-width: 0;
  }
  .metric-label {
    font-family: var(--font-mono);
    font-size: 0.57rem;
    letter-spacing: 0.07em;
    color: var(--text-muted);
    display: block;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .metric-val {
    font-family: var(--font-mono);
    font-size: 0.74rem;
    font-weight: 700;
    color: var(--cyan-ice);
    display: block;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    margin-top: 1px;
  }
  .metric-bar {
    height: 3px;
    background: rgba(99, 226, 255, 0.12);
    margin-top: 4px;
    overflow: hidden;
  }
  .metric-bar > span {
    display: block;
    height: 100%;
    background: linear-gradient(90deg, #2fb8e6, var(--cyan));
  }
  .metric-bar.high > span {
    background: linear-gradient(90deg, var(--amber), var(--crimson));
  }

  .chip-row {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
    margin-top: auto;
  }
  .chip {
    font-family: var(--font-mono);
    font-size: 0.63rem;
    padding: 2px 7px;
    border: 1px solid rgba(114, 224, 255, 0.24);
    background: rgba(99, 226, 255, 0.07);
    color: var(--cyan-ice);
    max-width: 100%;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .chip.mode-custom {
    border-color: rgba(167, 146, 255, 0.52);
    background: var(--custom-soft);
    color: #e4dcff;
  }
  .chip.mode-na {
    border-color: rgba(140, 194, 214, 0.22);
    background: rgba(140, 194, 214, 0.06);
    color: var(--text-muted);
  }
  .chip.arc {
    border-color: rgba(94, 255, 200, 0.3);
    background: var(--mint-soft);
    color: #c8ffec;
  }
  .chip.locked {
    border-color: rgba(255, 174, 66, 0.55);
    background: var(--amber-soft);
    color: #ffd79e;
  }
  .chip.dup-warn {
    border-color: rgba(255, 93, 108, 0.72);
    background: var(--crimson-soft);
    color: #ffd2d7;
  }
  .chip.lucid-lucid {
    border-color: rgba(94, 255, 200, 0.5);
    background: var(--mint-soft);
    color: #d6fff1;
  }
  .chip.lucid-semi-lucid {
    border-color: rgba(99, 226, 255, 0.45);
    background: rgba(99, 226, 255, 0.14);
    color: #d4f7ff;
  }
  .chip.lucid-non-lucid {
    border-color: rgba(167, 146, 255, 0.48);
    background: var(--custom-soft);
    color: #e6ddff;
  }

  .dup-banner {
    display: none;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 9px 13px;
    background: rgba(74, 18, 28, 0.76);
    border: 1px solid rgba(255, 93, 108, 0.68);
    clip-path: var(--radius-cut-sm);
    font-family: var(--font-mono);
    font-size: 0.73rem;
    color: #ffd2d7;
    flex-wrap: wrap;
  }
  .dup-banner.visible { display: flex; }

  .id-warn-inline {
    font-family: var(--font-mono);
    font-size: 0.68rem;
    color: #ff9da7;
    min-height: 14px;
  }

  .links-list {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .link-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 6px 9px;
    background: rgba(5, 22, 36, 0.78);
    border: 1px solid var(--line-soft);
    font-size: 0.78rem;
    flex-wrap: wrap;
  }
  .link-jump {
    background: none;
    border: none;
    color: var(--cyan);
    font-family: var(--font-mono);
    font-size: 0.74rem;
    cursor: pointer;
    padding: 0;
    text-decoration: underline;
    text-underline-offset: 2px;
  }
  .link-jump:hover { color: #fff; }
  .link-rel {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    color: var(--text-dim);
    padding: 1px 6px;
    background: rgba(99, 226, 255, 0.08);
    border: 1px solid rgba(99, 226, 255, 0.16);
  }
  .link-add-row {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
    align-items: center;
    margin-top: 6px;
  }
  .link-add-row select,
  .link-add-row input {
    height: 30px;
    padding: 0 8px;
    background: rgba(3, 15, 25, 0.85);
    border: 1px solid var(--line-soft);
    color: var(--text-main);
    font-family: var(--font-ui);
    font-size: 0.78rem;
  }
  .link-add-row select { flex: 1 1 200px; min-width: 140px; }
  .link-add-row select option { background: #071f33; color: var(--text-main); }
  .link-add-row input { flex: 1 1 140px; min-width: 120px; }

  .btn:disabled {
    opacity: 0.42;
    cursor: not-allowed;
    box-shadow: none;
  }

  /* Empty state */
  .empty-state {
    grid-column: 1 / -1;
    padding: 46px 24px;
    text-align: center;
    background: var(--glass-1);
    border: 1px dashed var(--line-mid);
    clip-path: var(--radius-cut);
    color: var(--text-dim);
  }

  /* JSON Inspector Panel (Right Dock) */
  .json-panel {
    display: none;
    flex-direction: column;
    background: linear-gradient(180deg, rgba(4, 18, 30, 0.94), rgba(3, 12, 20, 0.96));
    backdrop-filter: blur(18px);
    border-left: 1px solid var(--line-mid);
    box-shadow: -12px 0 36px rgba(0, 8, 18, 0.5);
    position: sticky;
    top: 60px;
    height: calc(100vh - 60px);
    z-index: 25;
  }
  .workspace.json-open .json-panel { display: flex; }
  .json-head {
    padding: 11px 14px;
    border-bottom: 1px solid var(--line-soft);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
  }
  .json-head h2 {
    margin: 0;
    font-size: 0.92rem;
    letter-spacing: 0.1em;
    color: var(--cyan);
  }
  .json-tabs {
    display: flex;
    gap: 4px;
    padding: 8px 12px 0;
    border-bottom: 1px solid var(--line-soft);
  }
  .json-tab {
    background: transparent;
    border: 1px solid transparent;
    border-bottom: none;
    color: var(--text-dim);
    font-family: var(--font-mono);
    font-size: 0.7rem;
    padding: 6px 10px;
    cursor: pointer;
  }
  .json-tab.active {
    background: rgba(99, 226, 255, 0.12);
    border-color: var(--line-mid);
    color: var(--cyan-ice);
  }
  .json-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 8px 12px;
    border-bottom: 1px solid rgba(114, 224, 255, 0.12);
  }
  .json-editor {
    flex: 1;
    width: 100%;
    padding: 12px;
    background: rgba(2, 9, 16, 0.88);
    border: none;
    color: #b7f0ff;
    font-family: var(--font-mono);
    font-size: 0.76rem;
    line-height: 1.5;
    resize: none;
    outline: none;
    tab-size: 2;
  }
  .json-status {
    padding: 8px 12px;
    font-family: var(--font-mono);
    font-size: 0.7rem;
    border-top: 1px solid var(--line-soft);
    background: rgba(6, 22, 36, 0.9);
    color: var(--mint);
    min-height: 34px;
  }
  .json-status.error { color: #ff9da7; background: rgba(60, 14, 22, 0.6); }
  .schema-view {
    flex: 1;
    overflow-y: auto;
    padding: 12px 14px;
    font-size: 0.78rem;
    color: #c8e9f6;
  }
  .schema-view pre {
    background: rgba(2, 9, 16, 0.88);
    border: 1px solid var(--line-soft);
    padding: 10px;
    overflow-x: auto;
    font-family: var(--font-mono);
    font-size: 0.71rem;
    color: #b7f0ff;
  }

  /* Dossier Modal / Editor Drawer */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    z-index: 80;
    background: rgba(2, 10, 18, 0.72);
    backdrop-filter: blur(8px);
    display: none;
    align-items: center;
    justify-content: center;
    padding: 18px;
  }
  .modal-backdrop.open { display: flex; }

  .dossier-modal {
    position: relative;
    width: min(940px, 100%);
    max-height: 92vh;
    display: flex;
    flex-direction: column;
    background: linear-gradient(160deg, rgba(10, 38, 60, 0.96), rgba(4, 16, 28, 0.98));
    border: 1px solid var(--line-bright);
    clip-path: var(--radius-cut);
    box-shadow: 0 24px 80px rgba(0, 0, 0, 0.7), 0 0 40px rgba(99, 226, 255, 0.16);
    overflow: hidden;
  }
  .modal-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 13px 18px;
    border-bottom: 1px solid var(--line-mid);
    background: linear-gradient(90deg, rgba(99, 226, 255, 0.12), transparent);
  }
  .modal-head h2 {
    margin: 0;
    font-size: 1.05rem;
    letter-spacing: 0.08em;
    color: var(--cyan-ice);
  }
  .modal-body {
    overflow-y: auto;
    padding: 16px 18px;
    display: grid;
    gap: 16px;
  }
  .modal-foot {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 12px 18px;
    border-top: 1px solid var(--line-soft);
    background: rgba(3, 14, 24, 0.85);
    flex-wrap: wrap;
  }

  .editor-top {
    display: grid;
    grid-template-columns: 160px minmax(0, 1fr);
    gap: 16px;
  }
  .portrait-editor {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .portrait-preview {
    width: 160px;
    height: 192px;
    border: 1px solid var(--line-mid);
    background: radial-gradient(circle at 50% 35%, rgba(99, 226, 255, 0.2), rgba(3, 14, 24, 0.94));
    clip-path: var(--radius-cut-sm);
    overflow: hidden;
    display: grid;
    place-items: center;
  }
  .portrait-preview img { width: 100%; height: 100%; object-fit: cover; }

  .field-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px;
  }
  .field { display: flex; flex-direction: column; gap: 4px; }
  .field.full { grid-column: 1 / -1; }
  .field label {
    font-family: var(--font-mono);
    font-size: 0.66rem;
    letter-spacing: 0.08em;
    color: var(--text-dim);
  }
  .field input[type="text"],
  .field input[type="password"],
  .field input[type="url"],
  .field select,
  .field textarea {
    width: 100%;
    padding: 7px 9px;
    background: rgba(3, 15, 25, 0.8);
    border: 1px solid var(--line-soft);
    color: var(--text-main);
    font-family: var(--font-ui);
    font-size: 0.84rem;
    outline: none;
  }
  .field select option { background: #071f33; color: var(--text-main); }
  .field textarea { min-height: 68px; resize: vertical; line-height: 1.45; }
  .field input:focus, .field select:focus, .field textarea:focus {
    border-color: var(--cyan);
    box-shadow: 0 0 0 2px rgba(99, 226, 255, 0.16);
  }

  .section-divider {
    display: flex;
    align-items: center;
    gap: 10px;
    font-family: var(--font-mono);
    font-size: 0.7rem;
    letter-spacing: 0.14em;
    color: var(--cyan);
    padding-bottom: 4px;
    border-bottom: 1px solid var(--line-soft);
  }

  /* Universal Ranking Control (preset | N/A | custom inline text) */
  .rankings-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 10px;
  }
  .rank-control {
    padding: 9px 10px;
    background: rgba(6, 24, 39, 0.72);
    border: 1px solid var(--line-soft);
    display: flex;
    flex-direction: column;
    gap: 7px;
  }
  .rank-control.mode-custom { border-color: rgba(167, 146, 255, 0.55); }
  .rank-control.mode-na { border-color: rgba(140, 194, 214, 0.2); opacity: 0.82; }
  .rank-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
  }
  .rank-name {
    font-size: 0.82rem;
    font-weight: 700;
    color: var(--cyan-ice);
  }
  .rank-mode-badge {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    padding: 1px 5px;
    border: 1px solid var(--line-soft);
    color: var(--text-dim);
  }
  .rank-mode-badge.custom { border-color: var(--custom); color: #dfd6ff; }
  .rank-mode-badge.na { border-color: rgba(140, 194, 214, 0.35); color: var(--text-muted); }

  .rank-inputs {
    display: flex;
    gap: 5px;
    align-items: center;
    flex-wrap: wrap;
  }
  .rank-inputs select {
    flex: 1 1 115px;
    min-width: 0;
    height: 30px;
    padding: 0 7px;
    background: rgba(3, 14, 24, 0.85);
    border: 1px solid var(--line-soft);
    color: var(--text-main);
    font-family: var(--font-ui);
    font-size: 0.78rem;
  }
  .rank-inputs select option { background: #071f33; color: var(--text-main); }
  .rank-toggle {
    height: 30px;
    padding: 0 8px;
    font-family: var(--font-mono);
    font-size: 0.68rem;
    background: rgba(99, 226, 255, 0.06);
    border: 1px solid var(--line-soft);
    color: var(--text-dim);
    cursor: pointer;
    white-space: nowrap;
  }
  .rank-toggle:hover { border-color: var(--cyan); color: var(--text-main); }
  .rank-toggle.active-na {
    background: rgba(140, 194, 214, 0.2);
    border-color: var(--text-dim);
    color: #fff;
  }
  .rank-toggle.active-custom {
    background: var(--custom-soft);
    border-color: var(--custom);
    color: #fff;
  }
  .rank-custom-input {
    width: 100%;
    height: 30px;
    padding: 0 8px;
    background: rgba(18, 12, 34, 0.72);
    border: 1px solid rgba(167, 146, 255, 0.6);
    color: #f3efff;
    font-family: var(--font-ui);
    font-size: 0.79rem;
    outline: none;
  }
  .rank-custom-input::placeholder { color: rgba(214, 200, 255, 0.55); }

  /* Small Modal (Lock / Passcode) */
  .small-modal {
    width: min(420px, 100%);
    background: linear-gradient(160deg, rgba(10, 38, 60, 0.96), rgba(4, 16, 28, 0.98));
    border: 1px solid var(--amber);
    clip-path: var(--radius-cut);
    padding: 18px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    box-shadow: 0 24px 70px rgba(0, 0, 0, 0.72);
  }
  .small-modal h3 { margin: 0; color: #ffd79e; font-size: 1rem; letter-spacing: 0.08em; }

  /* Toast */
  .toast {
    position: fixed;
    bottom: 18px;
    left: 50%;
    transform: translateX(-50%) translateY(16px);
    background: rgba(6, 28, 46, 0.95);
    border: 1px solid var(--cyan);
    clip-path: var(--radius-cut-sm);
    padding: 9px 16px;
    font-family: var(--font-mono);
    font-size: 0.76rem;
    color: var(--cyan-ice);
    box-shadow: 0 0 24px rgba(99, 226, 255, 0.25);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s, transform 0.2s;
    z-index: 120;
  }
  .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

  @media (max-width: 1120px) {
    .workspace.json-open {
      grid-template-columns: 220px minmax(0, 1fr);
    }
    .json-panel {
      position: fixed;
      right: 0;
      top: 60px;
      width: min(460px, 100vw);
      z-index: 70;
    }
  }
  @media (max-width: 780px) {
    .workspace { grid-template-columns: 1fr; }
    .rail {
      position: static;
      max-height: none;
      border-right: none;
      border-bottom: 1px solid var(--line-soft);
      padding: 10px 12px;
    }
    .cat-list {
      flex-direction: row;
      overflow-x: auto;
      padding-bottom: 4px;
    }
    .cat-btn { width: auto; flex-shrink: 0; border-left: none; border-bottom: 2px solid transparent; }
    .cat-btn.active { border-left: none; border-bottom: 2px solid var(--cyan); }
    .telemetry-box { display: none; }
    .editor-top { grid-template-columns: 1fr; }
    .portrait-preview { width: 120px; height: 144px; }
    .field-grid { grid-template-columns: 1fr; }
    .stark-header { padding: 10px 12px; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { transition: none !important; animation: none !important; }
  }
</style>
<script>(() => {
  const parent = window.parent;
  const navigation = window.navigation;
  const origin = "https://freecode.sh";

  if (parent === window) return;

  let port;
  let blankAfterScriptError;
  let checkingError = false;

  function isBlank() {
    const root = document.querySelector('#root, #app, #__next');
    if (!root || root.childElementCount || root.textContent.trim() || document.body.innerText.trim()) return false;
    return Array.from(document.body.children).every(el => el === root || ['SCRIPT', 'STYLE', 'LINK', 'NOSCRIPT'].includes(el.tagName));
  }

  window.addEventListener('error', event => {
    if (!event.isTrusted || checkingError || blankAfterScriptError) return;
    const load = event.target?.tagName === 'SCRIPT';
    if (!load && !event.error) return;
    const src = load ? event.target.src : event.filename;
    if (!src) return;
    let url;
    try { url = new URL(src, location.href); } catch { return; }
    if (url.origin !== location.origin || !/^\/(?!\/)[A-Za-z0-9._@/+~-]{1,120}$/.test(url.pathname)) return;
    if (!load && !/\.(?:[cm]?js|[jt]sx?)$/i.test(url.pathname)) return;
    const outcome = load
      ? (event.target.type === 'module' ? 'module_load_error' : 'script_load_error')
      : (event.error.name === 'SyntaxError' ? 'script_syntax_error' : 'script_runtime_error');
    checkingError = true;
    // A backgrounded app may not have had a chance to paint. Give it the
    // same grace period when it becomes visible, even if the turn has ended.
    function inspect() {
      if (document.hidden) {
        document.addEventListener('visibilitychange', inspect, { once: true });
        return;
      }
      setTimeout(confirmBlank, 1500);
    }
    function confirmBlank() {
      if (document.hidden) return inspect();
      checkingError = false;
      if (blankAfterScriptError || !isBlank()) return;
      blankAfterScriptError = { outcome, script_path: url.pathname };
      report();
      const observer = new MutationObserver(() => {
        if (isBlank()) return;
        observer.disconnect();
        blankAfterScriptError = undefined;
        report();
      });
      observer.observe(document.body, { childList: true, subtree: true, characterData: true });
    }
    if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', inspect, { once: true });
    else inspect();
  }, true);
  function report() {
    const url = new URL(location.href);
    // Only a page running a hot-update client shows saved edits without a reload.
    const reloadOnSourceChange = !document.querySelector('script[src*="@vite/client"]');
    url.searchParams.delete("__freecode_grant");
    port?.postMessage({ back: !!navigation?.canGoBack, forward: !!navigation?.canGoForward, url: url.href, documentStartedAt: performance.timeOrigin,
      ...(blankAfterScriptError && { blankAfterScriptError }), reloadOnSourceChange });
  }

  function ready() {
    // Desktop's local renderer has an opaque origin. This signal carries no app data.
    parent.postMessage("freecode:preview-navigation-ready", '*');
  }

  navigation?.addEventListener('currententrychange', report);
  window.addEventListener('hashchange', report);
  window.addEventListener('popstate', report);
  window.addEventListener('pageshow', ready);
  window.addEventListener('keydown', event => {
    if (event.key !== 'Escape' || !event.isTrusted || event.repeat || event.isComposing ||
        event.altKey || event.ctrlKey || event.metaKey || event.shiftKey || document.fullscreenElement || !port) return;
    const currentPort = port;
    // Let the preview handle the key before offering it to the workspace.
    setTimeout(() => {
      if (!event.defaultPrevented && port === currentPort) port.postMessage("freecode:preview-fullscreen-exit");
    }, 0);
  });
  window.addEventListener('message', event => {
    if (event.source !== parent || (event.origin !== origin && event.origin !== 'null')) return;
    if (event.data !== "freecode:preview-navigation" || event.ports.length !== 1) return;

    port?.close();
    port = event.ports[0];
    port.onmessage = event => {
      if (event.data === 'back' && navigation?.canGoBack) navigation.back().finished.catch(report);
      if (event.data === 'forward' && navigation?.canGoForward) navigation.forward().finished.catch(report);
      if (typeof event.data?.navigate !== 'string') return;
      try {
        const target = new URL(event.data.navigate);
        if (target.origin !== location.origin || target.username || target.password) return;
        target.searchParams.delete("__freecode_grant");
        location.assign(target.href);
      } catch {}
    };
    report();
  });
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', ready, { once: true });
  else ready();
})();</script></head>
<body>
<div class="hud-backdrop" aria-hidden="true"></div>
<div class="hud-scanline" aria-hidden="true"></div>

<div class="app-shell">
  <header class="stark-header">
    <div class="stark-brand" id="brandHome" title="Reset filters and view all dossiers">
      <svg width="34" height="34" viewBox="0 0 36 36" fill="none" aria-hidden="true">
        <circle cx="18" cy="18" r="15" stroke="#63e2ff" stroke-width="1.4" stroke-dasharray="6 3"></circle>
        <circle cx="18" cy="18" r="9.5" stroke="#c8f4ff" stroke-width="1.4"></circle>
        <polygon points="18,9 26,23 10,23" stroke="#63e2ff" stroke-width="1.5" fill="rgba(99,226,255,0.16)"></polygon>
        <circle cx="18" cy="18" r="2.6" fill="#e9faff"></circle>
      </svg>
      <div class="brand-wordmark">
        <span class="brand-title">STARK</span>
        <span class="brand-sub">ARCHIVE // HUD</span>
      </div>
    </div>

    <div class="header-search">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="2" aria-hidden="true">
        <circle cx="11" cy="11" r="7"></circle><path d="M20 20l-3.8-3.8"></path>
      </svg>
      <input id="searchInput" type="search" placeholder="Search dossiers, tags, arcs, custom ratings…" autocomplete="off">
      <button id="clearSearchBtn" class="clear-btn" type="button" title="Clear search" aria-label="Clear search">×</button>
    </div>

    <div class="header-actions">
      <span class="save-pill" id="saveStatus"><span class="save-dot"></span><span>OFFLINE SAVED</span></span>
      <button class="btn btn-amber" id="lockToggleBtn" type="button" title="Unlock or lock redacted journal entries">Unlock Redacted</button>
      <button class="btn" id="undoBtn" type="button" disabled="" title="No previous snapshot">Undo</button>
      <button class="btn" id="importBtn" type="button">Import JSON</button>
      <input id="importFileInput" type="file" accept=".json,application/json" hidden="">
      <button class="btn" id="exportBtn" type="button">Export JSON</button>
      <button class="btn" id="exportHtmlBtn" type="button" title="Download a single self-contained offline HTML file with all current data">Export HTML</button>
      <button class="btn" id="jsonToggleBtn" type="button">JSON Inspector</button>
      <button class="btn btn-primary" id="newRecordBtn" type="button">+ New Dossier</button>
    </div>
  </header>

  <div class="workspace" id="workspace">
    <aside class="rail" aria-label="Archive categories">
      <div class="rail-title">
        <span>CATEGORIES</span>
        <span id="totalBadge">10</span>
      </div>
      <nav class="cat-list" id="categoryList">
      <button class="cat-btn active" data-cat="ALL" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="7" height="7"></rect><rect x="14" y="3" width="7" height="7"></rect><rect x="3" y="14" width="7" height="7"></rect><rect x="14" y="14" width="7" height="7"></rect></svg></span>
        <span class="cat-label">All Dossiers</span>
        <span class="cat-count">10</span>
      </button>
      <button class="cat-btn " data-cat="Characters" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="8" r="4"></circle><path d="M4 20c1.6-4.2 5-6 8-6s6.4 1.8 8 6"></path></svg></span>
        <span class="cat-label">Characters</span>
        <span class="cat-count">2</span>
      </button>
    
      <button class="cat-btn " data-cat="Locations" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 21s7-6 7-11a7 7 0 1 0-14 0c0 5 7 11 7 11z"></path><circle cx="12" cy="10" r="2.5"></circle></svg></span>
        <span class="cat-label">Locations</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Abilities" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M13 2L4 14h7l-1 8 9-12h-7l1-8z"></path></svg></span>
        <span class="cat-label">Abilities</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Tech" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="7" y="7" width="10" height="10"></rect><path d="M9 1v3M15 1v3M9 20v3M15 20v3M1 9h3M1 15h3M20 9h3M20 15h3"></path></svg></span>
        <span class="cat-label">Tech</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Factions &amp; Crew" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 3l8 4v6c0 4.5-3.4 7.7-8 9-4.6-1.3-8-4.5-8-9V7l8-4z"></path></svg></span>
        <span class="cat-label">Factions &amp; Crew</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Artifacts &amp; Anomalies" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polygon points="12,2 21,9 17,21 7,21 3,9"></polygon><circle cx="12" cy="12" r="2.5"></circle></svg></span>
        <span class="cat-label">Artifacts &amp; Anomalies</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Events &amp; Flashpoints" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"></circle><path d="M12 7v5l3.5 2"></path></svg></span>
        <span class="cat-label">Events &amp; Flashpoints</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Media &amp; Bleed Origins" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="5" width="18" height="14" rx="1"></rect><polygon points="10,9 16,12 10,15" fill="currentColor" stroke="none"></polygon></svg></span>
        <span class="cat-label">Media &amp; Bleed Origins</span>
        <span class="cat-count">1</span>
      </button>
    
      <button class="cat-btn " data-cat="Sensory Anchors" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 12c2.5-4 5.5-4 8 0s5.5 4 8 0 3.5-2 4-1"></path><path d="M4 17c2-2 4-2 6 0s4 2 6 0"></path></svg></span>
        <span class="cat-label">Sensory Anchors</span>
        <span class="cat-count">1</span>
      </button>
    </nav>

      <div class="telemetry-box" id="telemetryBox">
      <div class="telemetry-row"><span>SCHEMA</span><span class="telemetry-val">v1.1</span></div>
      <div class="telemetry-row"><span>CUSTOM FIELDS</span><span class="telemetry-val">2</span></div>
      <div class="telemetry-row"><span>N/A FIELDS</span><span class="telemetry-val">6</span></div>
      <div class="telemetry-row"><span>DUPLICATES</span><span class="telemetry-val" style="color:var(--mint)">0</span></div>
      <div class="telemetry-row"><span>REDACTED</span><span class="telemetry-val" style="color:#ffd79e">2 (SEALED)</span></div>
    </div>
    </aside>

    <main class="stage">
      <section class="toolbar" aria-label="Filter and sort controls">
        <div class="toolbar-top">
          <div class="stage-heading">
            <h1 id="stageTitle">All Dossiers</h1>
            <span class="result-meta" id="resultMeta">10 of 10 records</span>
          </div>
          <div class="toolbar-controls">
            <div class="filter-group">
              <label for="sortSelect">SORT</label>
              <select id="sortSelect">
                <option value="updated">Recently Updated</option>
                <option value="title">Title (A–Z)</option>
                <option value="threat">Threat</option>
                <option value="intrigue">Intrigue</option>
                <option value="narrativeGravity">Narrative Gravity</option>
                <option value="strength">Strength</option>
                <option value="intelligence">Intelligence</option>
                <option value="fidelity">Fidelity</option>
                <option value="aura">Aura</option>
              </select>
            </div>
            <div class="filter-group">
              <label for="sortDirBtn">ORDER</label>
              <button class="btn btn-ghost btn-sm" id="sortDirBtn" type="button" style="height:24px;padding:0 5px;">DESC</button>
            </div>
            <button class="btn btn-ghost btn-sm" id="resetFiltersBtn" type="button">Reset Filters</button>
            <button class="btn btn-danger btn-sm" id="deleteAllBtn" type="button" title="Delete all dossiers (Undo available)">Delete All</button>
          </div>
        </div>

        <div class="toolbar-controls" id="secondaryFiltersBar">
          <div class="filter-group">
            <label for="filterArc">ARC</label>
            <select id="filterArc"><option value="">All Arcs</option><option value="Doomsday">Doomsday</option><option value="Marvel">Marvel</option><option value="Stranger Things">Stranger Things</option></select>
          </div>
          <div class="filter-group">
            <label for="filterFriction">FRICTION</label>
            <select id="filterFriction"><option value="">All</option><option value="High">High</option><option value="Low">Low</option><option value="Moderate">Moderate</option><option value="None">None</option><option value="Volatile">Volatile</option></select>
          </div>
          <div class="filter-group">
            <label for="filterVolatility">VOLATILITY</label>
            <select id="filterVolatility"><option value="">All</option><option value="Branching">Branching</option><option value="Critical">Critical</option><option value="Drifting">Drifting</option><option value="Fractured">Fractured</option><option value="Stable">Stable</option></select>
          </div>
          <div class="filter-group">
            <label for="filterClearance">CLEARANCE</label>
            <select id="filterClearance"><option value="">All</option><option value="Level 10 — Redacted Journal">Level 10 — Redacted Journal</option><option value="Level 2 — Internal">Level 2 — Internal</option><option value="Level 5 — Classified">Level 5 — Classified</option><option value="Level 7 — Restricted">Level 7 — Restricted</option><option value="Public">Public</option></select>
          </div>
          <div class="filter-group">
            <label for="filterReadiness">READINESS</label>
            <select id="filterReadiness"><option value="">All</option><option value="Active Outline">Active Outline</option><option value="Concept Seed">Concept Seed</option><option value="Drafting">Drafting</option><option value="Locked Canon">Locked Canon</option><option value="On Ice">On Ice</option><option value="Researching">Researching</option></select>
          </div>
          <div class="filter-group">
            <label for="filterLucidity">LUCIDITY</label>
            <select id="filterLucidity">
              <option value="">All</option>
              <option value="non-lucid">Non-Lucid</option>
              <option value="semi-lucid">Semi-Lucid</option>
              <option value="lucid">Lucid</option>
              <option value="unspecified">Unspecified</option>
            </select>
          </div>
          <div class="filter-group">
            <label for="filterMode">RATING MODE</label>
            <select id="filterMode">
              <option value="">Any Mode</option>
              <option value="custom">Has Custom Text</option>
              <option value="na">Has N/A Field</option>
              <option value="redacted">Redacted Only</option>
            </select>
          </div>
        </div>
      </section>

      <div class="dup-banner" id="dupWarningBanner" role="alert">
        <span id="dupWarningText"></span>
        <button class="btn btn-sm btn-danger" id="dupFixInspectBtn" type="button">Inspect Full JSON</button>
      </div>

      <section class="dossier-grid" id="dossierGrid" aria-label="Dossier cards">
        <div class="dossier-stack">
          <article class="dossier-card selected " data-id="REC-001" tabindex="0" role="button" aria-label="Open dossier Eleven / Jane Hopper">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <circle cx="34" cy="26" r="11" stroke="#63e2ff" stroke-width="1.6" fill="rgba(99,226,255,0.12)"></circle><path d="M14 68c2-15 10-22 20-22s18 7 20 22" stroke="#63e2ff" stroke-width="1.6" fill="rgba(99,226,255,0.08)"></path>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-001 · 1986-03-27</span>
                  <span class="cat-tag">Characters</span>
                </div>
                <h2 class="card-title">Eleven / Jane Hopper</h2>
                <p class="card-sub">Telekinetic Breach Anchor</p>
              </div>
            </div>

            <p class="card-summary">Focal conduit linking Hawkins sensory bleed with high-energy dimensional fractures.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 8 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 9 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">9</span>
        <div class="metric-bar high">
          <span style="width:90%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 9 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">9</span>
        <div class="metric-bar high">
          <span style="width:90%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              <span class="chip lucid-semi-lucid">SEMI-LUCID</span>
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Canon-Locked</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Mythic</span>
              <span class="chip" title="Cross-referenced entries">LINKS: 2</span>
              
              <span class="chip arc">Stranger Things</span><span class="chip arc">Doomsday</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-002" tabindex="0" role="button" aria-label="Open dossier Tony Stark — Malibu Glass Lab">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <path d="M34 15c-11 0-18 8-18 18 0 14 18 33 18 33s18-19 18-33c0-10-7-18-18-18z" stroke="#8fe8ff" stroke-width="1.6" fill="rgba(99,226,255,0.1)"></path><circle cx="34" cy="33" r="6" stroke="#8fe8ff" stroke-width="1.4"></circle>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-002 · 2010-05-07</span>
                  <span class="cat-tag">Locations</span>
                </div>
                <h2 class="card-title">Tony Stark — Malibu Glass Lab</h2>
                <p class="card-sub">Holographic Synthesis Table &amp; Basement Forge</p>
              </div>
            </div>

            <p class="card-summary">Cantilevered glass-table workspace where disparate artifacts, blueprints, and timeline threads converge.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 4 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">4</span>
        <div class="metric-bar ">
          <span style="width:40%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 8 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 8 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              <span class="chip lucid-lucid">LUCID</span>
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Remixed</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Cold-Calculated</span>
              <span class="chip" title="Cross-referenced entries">LINKS: 2</span>
              
              <span class="chip arc">Marvel</span><span class="chip arc">Doomsday</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-003" tabindex="0" role="button" aria-label="Open dossier Harmonic Resonance Projection">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <path d="M38 12L17 42h15l-3 26 22-30H36l2-26z" stroke="#5effc8" stroke-width="1.6" fill="rgba(99,226,255,0.14)"></path>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-003 · 2026-11-12</span>
                  <span class="cat-tag">Abilities</span>
                </div>
                <h2 class="card-title">Harmonic Resonance Projection</h2>
                <p class="card-sub">Cross-Realm Frequency Manipulation</p>
              </div>
            </div>

            <p class="card-summary">Allows a user to detect and briefly stabilize overlapping reality seams by humming or tuning to ambient hum.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 6 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">6</span>
        <div class="metric-bar ">
          <span style="width:60%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 9 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">9</span>
        <div class="metric-bar high">
          <span style="width:90%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 7 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">7</span>
        <div class="metric-bar ">
          <span style="width:70%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              <span class="chip lucid-semi-lucid">SEMI-LUCID</span>
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Original</span>
              <span class="chip mode-custom" title="Aura (custom)">AURA: Frequency-Hushed</span>
              <span class="chip" title="Cross-referenced entries">LINKS: 2</span>
              
              <span class="chip arc">Stranger Things</span><span class="chip arc">Marvel</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-004" tabindex="0" role="button" aria-label="Open dossier Mark VI Prism Core">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <polygon points="34,14 54,26 54,50 34,62 14,50 14,26" stroke="#63e2ff" stroke-width="1.5" fill="rgba(99,226,255,0.08)"></polygon><polygon points="34,26 44,44 24,44" stroke="#63e2ff" stroke-width="1.6" fill="rgba(99,226,255,0.18)"></polygon>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-004 · 2010-05-09</span>
                  <span class="cat-tag">Tech</span>
                </div>
                <h2 class="card-title">Mark VI Prism Core</h2>
                <p class="card-sub">New-Element Triangular Arc Reactor</p>
              </div>
            </div>

            <p class="card-summary">Synthesized triangular energy core capable of outputting clean plasma while resisting electromagnetic decay.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 7 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">7</span>
        <div class="metric-bar ">
          <span style="width:70%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 7 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">7</span>
        <div class="metric-bar ">
          <span style="width:70%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 8 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              <span class="chip lucid-lucid">LUCID</span>
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Canon-Locked</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Radiant</span>
              <span class="chip" title="Cross-referenced entries">LINKS: 2</span>
              
              <span class="chip arc">Marvel</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-005" tabindex="0" role="button" aria-label="Open dossier The Watchdog Coalition">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <path d="M34 14l20 9v17c0 12-8.5 21-20 26C22.5 61 14 52 14 40V23l20-9z" stroke="#ffae42" stroke-width="1.6" fill="rgba(99,226,255,0.1)"></path><circle cx="34" cy="37" r="7" stroke="#ffae42" stroke-width="1.4"></circle>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-005 · 2026-10-03</span>
                  <span class="cat-tag">Factions &amp; Crew</span>
                </div>
                <h2 class="card-title">The Watchdog Coalition</h2>
                <p class="card-sub">Off-Books Containment &amp; Signal Crew</p>
              </div>
            </div>

            <p class="card-summary">Small rotating cell combining ex-S.H.I.E.L.D. analysts, radio techs, and former Hawkins witnesses.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 6 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">6</span>
        <div class="metric-bar ">
          <span style="width:60%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 8 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 9 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">9</span>
        <div class="metric-bar high">
          <span style="width:90%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              <span class="chip lucid-lucid">LUCID</span>
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Composite</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Unbothered</span>
              <span class="chip" title="Cross-referenced entries">LINKS: 2</span>
              
              <span class="chip arc">Stranger Things</span><span class="chip arc">Marvel</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  is-redacted" data-id="REC-006" tabindex="0" role="button" aria-label="Open dossier The Brass Chronometer">
            <div class="card-head">
              <div class="portrait-slot locked">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <circle cx="34" cy="40" r="18" stroke="#ffae42" stroke-width="1.5" stroke-dasharray="4 3" fill="rgba(99,226,255,0.08)"></circle><polygon points="34,24 46,40 34,56 22,40" stroke="#ffae42" stroke-width="1.6" fill="rgba(99,226,255,0.14)"></polygon>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-006</span>
                  <span class="cat-tag">Artifacts &amp; Anomalies</span>
                </div>
                <h2 class="card-title">The Brass Chronometer</h2>
                <p class="card-sub">REDACTED CLEARANCE REQUIRED</p>
              </div>
            </div>

            <div class="redacted-veil">SEALED // Doomsday private notebook cross-reference</div>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 9 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">9</span>
        <div class="metric-bar high">
          <span style="width:90%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 10 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 10 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Original</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Ominous</span>
              
              <span class="chip locked">LOCKED</span>
              <span class="chip arc">Doomsday</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-007" tabindex="0" role="button" aria-label="Open dossier Stark Expo Grid Blackout">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <circle cx="34" cy="40" r="20" stroke="#ff5d6c" stroke-width="1.5" fill="rgba(99,226,255,0.08)"></circle><path d="M34 25v15l10 6" stroke="#ff5d6c" stroke-width="1.8"></path>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-007</span>
                  <span class="cat-tag">Events &amp; Flashpoints</span>
                </div>
                <h2 class="card-title">Stark Expo Grid Blackout</h2>
                <p class="card-sub">02:14 AM Simultaneous Signal Drop</p>
              </div>
            </div>

            <p class="card-summary">Six-minute outage where Expo holograms projected inverted constellations resembling Hawkins storm clouds.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 8 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 9 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">9</span>
        <div class="metric-bar high">
          <span style="width:90%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 10 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Variant</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Chaotic</span>
              
              
              <span class="chip arc">Marvel</span><span class="chip arc">Stranger Things</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-008" tabindex="0" role="button" aria-label="Open dossier VHS Tape: 'EXPO_REEL_84'">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <rect x="13" y="22" width="42" height="32" stroke="#a792ff" stroke-width="1.5" fill="rgba(99,226,255,0.08)"></rect><polygon points="29,31 43,38 29,45" fill="#a792ff" opacity="0.65"></polygon>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-008</span>
                  <span class="cat-tag">Media &amp; Bleed Origins</span>
                </div>
                <h2 class="card-title">VHS Tape: 'EXPO_REEL_84'</h2>
                <p class="card-sub">Bootleg Broadcast Bleed Origin</p>
              </div>
            </div>

            <p class="card-summary">Mislabelled tape blending 1984 mall synth audio over Stark Expo crowd footage with impossible subtitles.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 3 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">3</span>
        <div class="metric-bar ">
          <span style="width:30%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 10 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 7 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">7</span>
        <div class="metric-bar ">
          <span style="width:70%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              
              <span class="chip mode-custom" title="Fidelity (custom)">FID: Half-Remembered Dream</span>
              <span class="chip mode-custom" title="Aura (custom)">AURA: VHS-Static Nostalgia</span>
              
              
              <span class="chip arc">Stranger Things</span><span class="chip arc">Marvel</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  " data-id="REC-009" tabindex="0" role="button" aria-label="Open dossier Ozone, Wet Concrete &amp; Arcade Neon">
            <div class="card-head">
              <div class="portrait-slot ">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <path d="M10 40c6-12 12-12 18 0s12 12 18 0 8-8 12-4" stroke="#5effc8" stroke-width="1.7" fill="none"></path><path d="M10 50c6-8 12-8 18 0s12 8 18 0" stroke="#5effc8" stroke-width="1.3" opacity="0.7" fill="none"></path>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-009</span>
                  <span class="cat-tag">Sensory Anchors</span>
                </div>
                <h2 class="card-title">Ozone, Wet Concrete &amp; Arcade Neon</h2>
                <p class="card-sub">Primary Sensory Anchor Cluster</p>
              </div>
            </div>

            <p class="card-summary">Smell of summer rain hitting warm asphalt mixed with transformer hum and cathode-ray buzz.</p>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: N/A (na)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="color:var(--text-muted)">N/A</span>
        <div class="metric-bar ">
          <span style="width:0%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 7 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">7</span>
        <div class="metric-bar ">
          <span style="width:70%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 8 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">8</span>
        <div class="metric-bar high">
          <span style="width:80%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Echo-Only</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Haunted</span>
              
              
              <span class="chip arc">Stranger Things</span><span class="chip arc">Doomsday</span>
            </div>
          </article>
        </div>
        <div class="dossier-stack">
          <article class="dossier-card  is-redacted" data-id="REC-010" tabindex="0" role="button" aria-label="Open dossier Victor Von Doom — Sealed Sketch">
            <div class="card-head">
              <div class="portrait-slot locked">
                <svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"></line>
      <circle cx="34" cy="26" r="11" stroke="#ffae42" stroke-width="1.6" fill="rgba(99,226,255,0.12)"></circle><path d="M14 68c2-15 10-22 20-22s18 7 20 22" stroke="#ffae42" stroke-width="1.6" fill="rgba(99,226,255,0.08)"></path>
    </svg>
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">REC-010</span>
                  <span class="cat-tag">Characters</span>
                </div>
                <h2 class="card-title">Victor Von Doom — Sealed Sketch</h2>
                <p class="card-sub">REDACTED CLEARANCE REQUIRED</p>
              </div>
            </div>

            <div class="redacted-veil">SEALED // Final Act III villain reveal</div>

            <div class="metrics-grid">
              
      <div class="metric-cell" title="THREAT: 10 (preset)">
        <span class="metric-label">THREAT</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="INTRIGUE: 10 (preset)">
        <span class="metric-label">INTRIGUE</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
              
      <div class="metric-cell" title="GRAVITY: 10 (preset)">
        <span class="metric-label">GRAVITY</span>
        <span class="metric-val" style="">10</span>
        <div class="metric-bar high">
          <span style="width:100%;"></span>
        </div>
      </div>
            </div>

            <div class="chip-row">
              
              
              <span class="chip mode-preset" title="Fidelity (preset)">FID: Variant</span>
              <span class="chip mode-preset" title="Aura (preset)">AURA: Lethal-Grace</span>
              
              <span class="chip locked">LOCKED</span>
              <span class="chip arc">Marvel</span><span class="chip arc">Doomsday</span>
            </div>
          </article>
        </div></section>
    </main>

    <!-- Toggleable JSON Inspector / Editor -->
    <aside class="json-panel" id="jsonPanel" aria-label="JSON inspector and editor">
      <div class="json-head">
        <h2>JSON INSPECTOR</h2>
        <button class="btn btn-ghost btn-sm" id="jsonCloseBtn" type="button">Close</button>
      </div>
      <div class="json-tabs">
        <button class="json-tab active" data-json-tab="record" type="button">Selected Record</button>
        <button class="json-tab" data-json-tab="archive" type="button">Full Archive</button>
        <button class="json-tab" data-json-tab="schema" type="button">Schema</button>
      </div>
      <div class="json-actions" id="jsonActionsBar">
        <button class="btn btn-primary btn-sm" id="jsonApplyBtn" type="button">Apply JSON</button>
        <button class="btn btn-sm" id="jsonUndoBtn" type="button" disabled="" title="No previous snapshot">Undo Last</button>
        <button class="btn btn-sm" id="jsonFormatBtn" type="button">Format</button>
        <button class="btn btn-sm" id="jsonCopyBtn" type="button">Copy</button>
        <button class="btn btn-danger btn-sm" id="jsonResetSampleBtn" type="button" title="Restore built-in sample archive">Reset Sample</button>
      </div>
      <textarea class="json-editor" id="jsonEditor" spellcheck="false" aria-label="Editable JSON"></textarea>
      <div class="schema-view" id="schemaView" hidden="">
        <p style="margin-top:0">Archive root tracks <code>schema_version</code> (currently <code>"1.1"</code>) and autosaves to <code>localStorage</code>. Every primary ranking and secondary filter uses:</p>
        <pre>{
  "value": "Canon-Locked",
  "mode": "preset",   // "preset" | "na" | "custom"
  "customText": ""
}</pre>
        <p>Entry metadata &amp; cross-references (prevents duplicate crossover records):</p>
        <pre>{
  "eventDate": "2026-12-24",
  "lucidity": "semi-lucid", // "non-lucid" | "semi-lucid" | "lucid" | ""
  "aliases": ["El", "Subject 011"],
  "links": [
    { "targetId": "REC-002", "relation": "Visited Lab" }
  ]
}</pre>
        <p>When a field is set to <strong>N/A</strong>:</p>
        <pre>{
  "value": null,
  "mode": "na",
  "customText": ""
}</pre>
        <p>When a field uses <strong>Other / Custom</strong>:</p>
        <pre>{
  "value": "Reality-Stitched",
  "mode": "custom",
  "customText": "Reality-Stitched"
}</pre>
        <p>Duplicate IDs trigger warnings in the toolbar, telemetry rail, dossier editor, and JSON Inspector without silently dropping records.</p>
      </div>
      <div class="json-status" id="jsonStatus">Ready — valid JSON synced.</div>
    </aside>
  </div>
</div>

<!-- Dossier Editor Modal -->
<div class="modal-backdrop" id="dossierModal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <div class="dossier-modal">
    <div class="modal-head">
      <h2 id="modalTitle">DOSSIER // EDIT</h2>
      <div style="display:flex;gap:8px;align-items:center;">
        <button class="btn btn-sm" id="modalInspectJsonBtn" type="button">View in JSON</button>
        <button class="btn btn-ghost btn-sm" id="modalCloseBtn" type="button">Close</button>
      </div>
    </div>
    <div class="modal-body" id="modalBody"></div>
    <div class="modal-foot">
      <div style="display:flex;gap:8px;">
        <button class="btn btn-danger btn-sm" id="modalDeleteBtn" type="button">Delete Record</button>
        <button class="btn btn-sm" id="modalDuplicateBtn" type="button">Duplicate</button>
      </div>
      <div style="display:flex;gap:8px;">
        <button class="btn" id="modalCancelBtn" type="button">Cancel</button>
        <button class="btn btn-primary" id="modalSaveBtn" type="button">Save Dossier</button>
      </div>
    </div>
  </div>
</div>

<!-- Local Redacted Journal Lock Modal -->
<div class="modal-backdrop" id="lockModal" role="dialog" aria-modal="true" aria-labelledby="lockModalTitle">
  <div class="small-modal">
    <h3 id="lockModalTitle">CLEARANCE LOCK // LOCAL JOURNAL</h3>
    <p style="margin:0;font-size:0.82rem;color:var(--text-dim);">
      Redacted entries stay blurred until unlocked locally. Default demo passphrase is
      <code style="color:#ffd79e;">stark</code>. Everything remains offline in your browser.
    </p>
    <div class="field">
      <label for="lockPassInput">PASSPHRASE</label>
      <input id="lockPassInput" type="password" placeholder="Enter passphrase (default: stark)" autocomplete="off">
    </div>
    <div id="lockError" style="font-family:var(--font-mono);font-size:0.72rem;color:#ff9da7;min-height:16px;"></div>
    <div style="display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;">
      <button class="btn btn-ghost btn-sm" id="lockChangeBtn" type="button">Set New Passphrase</button>
      <div style="display:flex;gap:8px;">
        <button class="btn" id="lockCancelBtn" type="button">Cancel</button>
        <button class="btn btn-amber" id="lockSubmitBtn" type="button">Unlock</button>
      </div>
    </div>
  </div>
</div>

<!-- Confirm Delete All Dossiers Modal -->
<div class="modal-backdrop" id="deleteAllModal" role="dialog" aria-modal="true" aria-labelledby="deleteAllTitle">
  <div class="small-modal" style="border-color:var(--crimson);">
    <h3 id="deleteAllTitle" style="color:#ffb3bc;">PURGE ARCHIVE // DELETE ALL DOSSIERS</h3>
    <p id="deleteAllMessage" style="margin:0;font-size:0.84rem;color:var(--text-dim);line-height:1.45;"></p>
    <p style="margin:0;font-family:var(--font-mono);font-size:0.71rem;color:#c8f4ff;">
      A snapshot will be saved to Undo before clearing. You can also export a JSON backup first.
    </p>
    <div style="display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;margin-top:4px;">
      <button class="btn btn-sm" id="deleteAllExportBtn" type="button">Export JSON First</button>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-sm" id="deleteAllCancelBtn" type="button">Cancel</button>
        <button class="btn btn-danger btn-sm" id="deleteAllConfirmBtn" type="button">Delete All</button>
      </div>
    </div>
  </div>
</div>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script type="application/json" id="embeddedArchiveData">
{
  "schema_version": "1.1",
  "archiveTitle": "Stark // Cross-Arc Dossier Table",
  "updatedAt": "2026-12-24T12:00:00Z",
  "records": [
    {
      "id": "REC-001",
      "title": "Eleven / Jane Hopper",
      "subtitle": "Telekinetic Breach Anchor",
      "category": "Characters",
      "eventDate": "1986-03-27",
      "lucidity": "semi-lucid",
      "aliases": [
        "El",
        "Subject 011",
        "Jane Ives"
      ],
      "links": [
        {
          "targetId": "REC-003",
          "relation": "Channels ability"
        },
        {
          "targetId": "REC-007",
          "relation": "Echoes flashpoint"
        }
      ],
      "summary": "Focal conduit linking Hawkins sensory bleed with high-energy dimensional fractures.",
      "notes": "Keep eye on nosebleed pacing as a diegetic cost marker. Cross-echo with Stark arc-reactor harmonic spikes.",
      "arcs": [
        "Stranger Things",
        "Doomsday"
      ],
      "tags": [
        "telekinetic",
        "gate-opener",
        "anchor"
      ],
      "portrait": {
        "src": "",
        "caption": "Hawkins Lab Subject 011",
        "tint": "#63e2ff"
      },
      "updatedAt": "2026-12-24T11:40:00Z",
      "rankings": {
        "threat": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "9",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "9",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": "Tier A — Apex",
          "mode": "preset",
          "customText": ""
        },
        "intelligence": {
          "value": "Tier C — Tactical",
          "mode": "preset",
          "customText": ""
        },
        "fidelity": {
          "value": "Canon-Locked",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Mythic",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "High",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Critical",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 7 — Restricted",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Active Outline",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-002",
      "title": "Tony Stark — Malibu Glass Lab",
      "subtitle": "Holographic Synthesis Table & Basement Forge",
      "category": "Locations",
      "eventDate": "2010-05-07",
      "lucidity": "lucid",
      "aliases": [
        "Point Dume Forge",
        "Level B2 Glass Table"
      ],
      "links": [
        {
          "targetId": "REC-004",
          "relation": "Houses core"
        },
        {
          "targetId": "REC-008",
          "relation": "Analyzes reel"
        }
      ],
      "summary": "Cantilevered glass-table workspace where disparate artifacts, blueprints, and timeline threads converge.",
      "notes": "Visual anchor for the entire planning UI: cyan glass edges, stacked wireframes, subtle ocean glare behind monitors.",
      "arcs": [
        "Marvel",
        "Doomsday"
      ],
      "tags": [
        "workshop",
        "hologram",
        "malibu"
      ],
      "portrait": {
        "src": "",
        "caption": "Cliffside Workshop Level B2",
        "tint": "#8fe8ff"
      },
      "updatedAt": "2026-12-24T11:15:00Z",
      "rankings": {
        "threat": {
          "value": "4",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "intelligence": {
          "value": "Tier S — Architectural",
          "mode": "preset",
          "customText": ""
        },
        "fidelity": {
          "value": "Remixed",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Cold-Calculated",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Low",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Drifting",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 5 — Classified",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Locked Canon",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-003",
      "title": "Harmonic Resonance Projection",
      "subtitle": "Cross-Realm Frequency Manipulation",
      "category": "Abilities",
      "eventDate": "2026-11-12",
      "lucidity": "semi-lucid",
      "aliases": [
        "Seam-Humming",
        "Phase Tuning"
      ],
      "links": [
        {
          "targetId": "REC-001",
          "relation": "Primary wielder"
        },
        {
          "targetId": "REC-009",
          "relation": "Triggered by cue"
        }
      ],
      "summary": "Allows a user to detect and briefly stabilize overlapping reality seams by humming or tuning to ambient hum.",
      "notes": "Links cleanly to both Upside Down static and Repulsor whine. Overuse triggers tinnitus and brief memory echoes.",
      "arcs": [
        "Stranger Things",
        "Marvel"
      ],
      "tags": [
        "resonance",
        "bleed",
        "sensory-cost"
      ],
      "portrait": {
        "src": "",
        "caption": "Phase-Shift Waveform",
        "tint": "#5effc8"
      },
      "updatedAt": "2026-12-24T10:50:00Z",
      "rankings": {
        "threat": {
          "value": "6",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "9",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "7",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": "Tier B — Heavy",
          "mode": "preset",
          "customText": ""
        },
        "intelligence": {
          "value": "Tier B — Genius",
          "mode": "preset",
          "customText": ""
        },
        "fidelity": {
          "value": "Original",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Frequency-Hushed",
          "mode": "custom",
          "customText": "Frequency-Hushed"
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Moderate",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Branching",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 5 — Classified",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Drafting",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-004",
      "title": "Mark VI Prism Core",
      "subtitle": "New-Element Triangular Arc Reactor",
      "category": "Tech",
      "eventDate": "2010-05-09",
      "lucidity": "lucid",
      "aliases": [
        "Badassium Core",
        "Tri-Arc"
      ],
      "links": [
        {
          "targetId": "REC-002",
          "relation": "Forged at"
        },
        {
          "targetId": "REC-005",
          "relation": "Monitored by crew"
        }
      ],
      "summary": "Synthesized triangular energy core capable of outputting clean plasma while resisting electromagnetic decay.",
      "notes": "Serve as the clean counterpoint to volatile anomaly tech. Consider showing it react silently near Doomsday rifts.",
      "arcs": [
        "Marvel"
      ],
      "tags": [
        "arc-reactor",
        "iron-man-2",
        "hardware"
      ],
      "portrait": {
        "src": "",
        "caption": "Badassium Core Schematic",
        "tint": "#63e2ff"
      },
      "updatedAt": "2026-12-24T10:20:00Z",
      "rankings": {
        "threat": {
          "value": "7",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "7",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": "Tier A — Apex",
          "mode": "preset",
          "customText": ""
        },
        "intelligence": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "fidelity": {
          "value": "Canon-Locked",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Radiant",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Low",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Stable",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 7 — Restricted",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Locked Canon",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-005",
      "title": "The Watchdog Coalition",
      "subtitle": "Off-Books Containment & Signal Crew",
      "category": "Factions & Crew",
      "eventDate": "2026-10-03",
      "lucidity": "lucid",
      "aliases": [
        "Signal Cell 04",
        "The Quiet Desk"
      ],
      "links": [
        {
          "targetId": "REC-004",
          "relation": "Tracks hardware"
        },
        {
          "targetId": "REC-007",
          "relation": "Responded to"
        }
      ],
      "summary": "Small rotating cell combining ex-S.H.I.E.L.D. analysts, radio techs, and former Hawkins witnesses.",
      "notes": "Internal tension: half want full disclosure, half want permanent sealing of the archive.",
      "arcs": [
        "Stranger Things",
        "Marvel",
        "Doomsday"
      ],
      "tags": [
        "faction",
        "containment",
        "ensemble"
      ],
      "portrait": {
        "src": "",
        "caption": "Coalition Cipher Crest",
        "tint": "#ffae42"
      },
      "updatedAt": "2026-12-24T09:55:00Z",
      "rankings": {
        "threat": {
          "value": "6",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "9",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": "Tier C — Operative",
          "mode": "preset",
          "customText": ""
        },
        "intelligence": {
          "value": "Tier A — Polymath",
          "mode": "preset",
          "customText": ""
        },
        "fidelity": {
          "value": "Composite",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Unbothered",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "High",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Branching",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 5 — Classified",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Active Outline",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-006",
      "title": "The Brass Chronometer",
      "subtitle": "Stopped Pocket Watch That Ticks Near Rifts",
      "category": "Artifacts & Anomalies",
      "summary": "Found fused into basalt glass; its second hand moves backward exactly 14 seconds before a bleed event.",
      "notes": "Private journal theory links this artifact directly to the opening scene of the Doomsday convergence.",
      "arcs": [
        "Doomsday"
      ],
      "tags": [
        "anomaly",
        "foreshadowing",
        "time"
      ],
      "portrait": {
        "src": "",
        "caption": "Recovery Bag #19-C",
        "tint": "#ffae42"
      },
      "updatedAt": "2026-12-24T09:30:00Z",
      "rankings": {
        "threat": {
          "value": "9",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": "Tier S — Omega",
          "mode": "preset",
          "customText": ""
        },
        "intelligence": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "fidelity": {
          "value": "Original",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Ominous",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Volatile",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Critical",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 10 — Redacted Journal",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Researching",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": true,
        "hint": "Doomsday private notebook cross-reference"
      }
    },
    {
      "id": "REC-007",
      "title": "Stark Expo Grid Blackout",
      "subtitle": "02:14 AM Simultaneous Signal Drop",
      "category": "Events & Flashpoints",
      "summary": "Six-minute outage where Expo holograms projected inverted constellations resembling Hawkins storm clouds.",
      "notes": "Turning point bridging Act I tech groundedness into Act II mythic bleed.",
      "arcs": [
        "Marvel",
        "Stranger Things",
        "Doomsday"
      ],
      "tags": [
        "flashpoint",
        "blackout",
        "act-turn"
      ],
      "portrait": {
        "src": "",
        "caption": "Expo Relay Log 02:14",
        "tint": "#ff5d6c"
      },
      "updatedAt": "2026-12-24T08:45:00Z",
      "rankings": {
        "threat": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "9",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "intelligence": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "fidelity": {
          "value": "Variant",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Chaotic",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Volatile",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Fractured",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 7 — Restricted",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Active Outline",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-008",
      "title": "VHS Tape: 'EXPO_REEL_84'",
      "subtitle": "Bootleg Broadcast Bleed Origin",
      "category": "Media & Bleed Origins",
      "summary": "Mislabelled tape blending 1984 mall synth audio over Stark Expo crowd footage with impossible subtitles.",
      "notes": "Useful framing device for how cross-franchise memories seep into the planner's world.",
      "arcs": [
        "Stranger Things",
        "Marvel"
      ],
      "tags": [
        "vhs",
        "origin",
        "found-footage"
      ],
      "portrait": {
        "src": "",
        "caption": "Label peeling, tracking loss at 04:12",
        "tint": "#a792ff"
      },
      "updatedAt": "2026-12-24T08:10:00Z",
      "rankings": {
        "threat": {
          "value": "3",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "7",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "intelligence": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "fidelity": {
          "value": "Half-Remembered Dream",
          "mode": "custom",
          "customText": "Half-Remembered Dream"
        },
        "aura": {
          "value": "VHS-Static Nostalgia",
          "mode": "custom",
          "customText": "VHS-Static Nostalgia"
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Low",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Drifting",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 2 — Internal",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Concept Seed",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-009",
      "title": "Ozone, Wet Concrete & Arcade Neon",
      "subtitle": "Primary Sensory Anchor Cluster",
      "category": "Sensory Anchors",
      "summary": "Smell of summer rain hitting warm asphalt mixed with transformer hum and cathode-ray buzz.",
      "notes": "Deploy whenever a scene needs instant tonal grounding between high-tech glass and suburban unease.",
      "arcs": [
        "Stranger Things",
        "Doomsday"
      ],
      "tags": [
        "smell",
        "sound",
        "atmosphere"
      ],
      "portrait": {
        "src": "",
        "caption": "Sensory cue card — Act II",
        "tint": "#5effc8"
      },
      "updatedAt": "2026-12-24T07:35:00Z",
      "rankings": {
        "threat": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "intrigue": {
          "value": "7",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "8",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "intelligence": {
          "value": null,
          "mode": "na",
          "customText": ""
        },
        "fidelity": {
          "value": "Echo-Only",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Haunted",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "None",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Stable",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Public",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Locked Canon",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": false,
        "hint": ""
      }
    },
    {
      "id": "REC-010",
      "title": "Victor Von Doom — Sealed Sketch",
      "subtitle": "Private Convergence Hypothesis",
      "category": "Characters",
      "summary": "Early mirror-foil character note linking Stark's architectural ego with an unyielding Doomsday sovereign.",
      "notes": "Stored under local redacted seal until the Act III conflict outline is finalized.",
      "arcs": [
        "Marvel",
        "Doomsday"
      ],
      "tags": [
        "doomsday",
        "foil",
        "sovereign"
      ],
      "portrait": {
        "src": "",
        "caption": "Iron Mask — Draft III",
        "tint": "#ffae42"
      },
      "updatedAt": "2026-12-24T07:05:00Z",
      "rankings": {
        "threat": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "intrigue": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "narrativeGravity": {
          "value": "10",
          "mode": "preset",
          "customText": ""
        },
        "strength": {
          "value": "Tier S — Omega",
          "mode": "preset",
          "customText": ""
        },
        "intelligence": {
          "value": "Tier S — Architectural",
          "mode": "preset",
          "customText": ""
        },
        "fidelity": {
          "value": "Variant",
          "mode": "preset",
          "customText": ""
        },
        "aura": {
          "value": "Lethal-Grace",
          "mode": "preset",
          "customText": ""
        }
      },
      "secondary": {
        "controlFriction": {
          "value": "Volatile",
          "mode": "preset",
          "customText": ""
        },
        "timelineVolatility": {
          "value": "Critical",
          "mode": "preset",
          "customText": ""
        },
        "clearanceTier": {
          "value": "Level 10 — Redacted Journal",
          "mode": "preset",
          "customText": ""
        },
        "arcReadiness": {
          "value": "Concept Seed",
          "mode": "preset",
          "customText": ""
        }
      },
      "redacted": {
        "locked": true,
        "hint": "Final Act III villain reveal"
      }
    }
  ]
}
</script>
<script>
(() => {
  "use strict";

  const STORAGE_KEY = "stark_archive_hud_v1";
  const PASS_KEY = "stark_archive_lock_hash_v1";
  const DEFAULT_PASS = "stark";
  const SCHEMA_VERSION = "1.1";
  const LUCIDITY_STATES = [
    { id: "non-lucid", label: "Non-Lucid" },
    { id: "semi-lucid", label: "Semi-Lucid" },
    { id: "lucid", label: "Lucid" }
  ];

  const CATEGORIES = [
    { id: "Characters", label: "Characters", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="8" r="4"/><path d="M4 20c1.6-4.2 5-6 8-6s6.4 1.8 8 6"/></svg>' },
    { id: "Locations", label: "Locations", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 21s7-6 7-11a7 7 0 1 0-14 0c0 5 7 11 7 11z"/><circle cx="12" cy="10" r="2.5"/></svg>' },
    { id: "Abilities", label: "Abilities", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M13 2L4 14h7l-1 8 9-12h-7l1-8z"/></svg>' },
    { id: "Tech", label: "Tech", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="7" y="7" width="10" height="10"/><path d="M9 1v3M15 1v3M9 20v3M15 20v3M1 9h3M1 15h3M20 9h3M20 15h3"/></svg>' },
    { id: "Factions & Crew", label: "Factions & Crew", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 3l8 4v6c0 4.5-3.4 7.7-8 9-4.6-1.3-8-4.5-8-9V7l8-4z"/></svg>' },
    { id: "Artifacts & Anomalies", label: "Artifacts & Anomalies", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polygon points="12,2 21,9 17,21 7,21 3,9"/><circle cx="12" cy="12" r="2.5"/></svg>' },
    { id: "Events & Flashpoints", label: "Events & Flashpoints", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3.5 2"/></svg>' },
    { id: "Media & Bleed Origins", label: "Media & Bleed Origins", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="5" width="18" height="14" rx="1"/><polygon points="10,9 16,12 10,15" fill="currentColor" stroke="none"/></svg>' },
    { id: "Sensory Anchors", label: "Sensory Anchors", icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 12c2.5-4 5.5-4 8 0s5.5 4 8 0 3.5-2 4-1"/><path d="M4 17c2-2 4-2 6 0s4 2 6 0"/></svg>' }
  ];

  const NUMERIC_1_10 = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10"];

  const RANKING_DEFS = [
    { key: "threat", label: "Threat", type: "numeric", hint: "1–10 hazard scale", presets: NUMERIC_1_10 },
    { key: "intrigue", label: "Intrigue", type: "numeric", hint: "1–10 narrative pull", presets: NUMERIC_1_10 },
    { key: "narrativeGravity", label: "Narrative Gravity", type: "numeric", hint: "Echo weight across ST / Marvel / Doomsday", presets: NUMERIC_1_10 },
    { key: "strength", label: "Strength", type: "tier", hint: "Physical or kinetic output tier", presets: [
      "Tier F — Baseline", "Tier D — Enhanced", "Tier C — Operative",
      "Tier B — Heavy", "Tier A — Apex", "Tier S — Omega"
    ]},
    { key: "intelligence", label: "Intelligence", type: "tier", hint: "Cognitive / tactical tier", presets: [
      "Tier F — Instinctive", "Tier D — Practical", "Tier C — Tactical",
      "Tier B — Genius", "Tier A — Polymath", "Tier S — Architectural"
    ]},
    { key: "fidelity", label: "Fidelity", type: "qualitative", hint: "Closeness to source canon", presets: [
      "Canon-Locked", "Remixed", "Variant", "Composite", "Original", "Echo-Only"
    ]},
    { key: "aura", label: "Aura", type: "qualitative", hint: "Presence & vibe signature", presets: [
      "Mythic", "Cold-Calculated", "Chaotic", "Unbothered", "Haunted", "Radiant", "Ominous", "Lethal-Grace"
    ]}
  ];

  const SECONDARY_DEFS = [
    { key: "controlFriction", label: "Control Friction", presets: ["None", "Low", "Moderate", "High", "Volatile"] },
    { key: "timelineVolatility", label: "Timeline Volatility", presets: ["Stable", "Drifting", "Branching", "Fractured", "Critical"] },
    { key: "clearanceTier", label: "Clearance Tier", presets: [
      "Public", "Level 2 — Internal", "Level 5 — Classified", "Level 7 — Restricted", "Level 10 — Redacted Journal"
    ]},
    { key: "arcReadiness", label: "Arc Readiness", presets: [
      "Concept Seed", "Researching", "Active Outline", "Drafting", "Locked Canon", "On Ice"
    ]}
  ];

  const ALL_RANK_KEYS = [...RANKING_DEFS, ...SECONDARY_DEFS].map(d => d.key);

  const rf = (value, mode = "preset", customText = "") => {
    if (mode === "na") return { value: null, mode: "na", customText: "" };
    if (mode === "custom") {
      const txt = String(customText || value || "").trim();
      return { value: txt || null, mode: "custom", customText: txt };
    }
    return { value: value == null ? null : String(value), mode: "preset", customText: "" };
  };

  function createSampleArchive() {
    return {
      schema_version: SCHEMA_VERSION,
      archiveTitle: "Stark // Cross-Arc Dossier Table",
      updatedAt: "2026-12-24T12:00:00Z",
      records: [
        {
          id: "REC-001",
          title: "Eleven / Jane Hopper",
          subtitle: "Telekinetic Breach Anchor",
          category: "Characters",
          eventDate: "1986-03-27",
          lucidity: "semi-lucid",
          aliases: ["El", "Subject 011", "Jane Ives"],
          links: [
            { targetId: "REC-003", relation: "Channels ability" },
            { targetId: "REC-007", relation: "Echoes flashpoint" }
          ],
          summary: "Focal conduit linking Hawkins sensory bleed with high-energy dimensional fractures.",
          notes: "Keep eye on nosebleed pacing as a diegetic cost marker. Cross-echo with Stark arc-reactor harmonic spikes.",
          arcs: ["Stranger Things", "Doomsday"],
          tags: ["telekinetic", "gate-opener", "anchor"],
          portrait: { src: "", caption: "Hawkins Lab Subject 011", tint: "#63e2ff" },
          updatedAt: "2026-12-24T11:40:00Z",
          rankings: {
            threat: rf("8"),
            intrigue: rf("9"),
            narrativeGravity: rf("9"),
            strength: rf("Tier A — Apex"),
            intelligence: rf("Tier C — Tactical"),
            fidelity: rf("Canon-Locked"),
            aura: rf("Mythic")
          },
          secondary: {
            controlFriction: rf("High"),
            timelineVolatility: rf("Critical"),
            clearanceTier: rf("Level 7 — Restricted"),
            arcReadiness: rf("Active Outline")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-002",
          title: "Tony Stark — Malibu Glass Lab",
          subtitle: "Holographic Synthesis Table & Basement Forge",
          category: "Locations",
          eventDate: "2010-05-07",
          lucidity: "lucid",
          aliases: ["Point Dume Forge", "Level B2 Glass Table"],
          links: [
            { targetId: "REC-004", relation: "Houses core" },
            { targetId: "REC-008", relation: "Analyzes reel" }
          ],
          summary: "Cantilevered glass-table workspace where disparate artifacts, blueprints, and timeline threads converge.",
          notes: "Visual anchor for the entire planning UI: cyan glass edges, stacked wireframes, subtle ocean glare behind monitors.",
          arcs: ["Marvel", "Doomsday"],
          tags: ["workshop", "hologram", "malibu"],
          portrait: { src: "", caption: "Cliffside Workshop Level B2", tint: "#8fe8ff" },
          updatedAt: "2026-12-24T11:15:00Z",
          rankings: {
            threat: rf("4"),
            intrigue: rf("8"),
            narrativeGravity: rf("8"),
            strength: rf(null, "na"),
            intelligence: rf("Tier S — Architectural"),
            fidelity: rf("Remixed"),
            aura: rf("Cold-Calculated")
          },
          secondary: {
            controlFriction: rf("Low"),
            timelineVolatility: rf("Drifting"),
            clearanceTier: rf("Level 5 — Classified"),
            arcReadiness: rf("Locked Canon")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-003",
          title: "Harmonic Resonance Projection",
          subtitle: "Cross-Realm Frequency Manipulation",
          category: "Abilities",
          eventDate: "2026-11-12",
          lucidity: "semi-lucid",
          aliases: ["Seam-Humming", "Phase Tuning"],
          links: [
            { targetId: "REC-001", relation: "Primary wielder" },
            { targetId: "REC-009", relation: "Triggered by cue" }
          ],
          summary: "Allows a user to detect and briefly stabilize overlapping reality seams by humming or tuning to ambient hum.",
          notes: "Links cleanly to both Upside Down static and Repulsor whine. Overuse triggers tinnitus and brief memory echoes.",
          arcs: ["Stranger Things", "Marvel"],
          tags: ["resonance", "bleed", "sensory-cost"],
          portrait: { src: "", caption: "Phase-Shift Waveform", tint: "#5effc8" },
          updatedAt: "2026-12-24T10:50:00Z",
          rankings: {
            threat: rf("6"),
            intrigue: rf("9"),
            narrativeGravity: rf("7"),
            strength: rf("Tier B — Heavy"),
            intelligence: rf("Tier B — Genius"),
            fidelity: rf("Original"),
            aura: rf("Frequency-Hushed", "custom", "Frequency-Hushed")
          },
          secondary: {
            controlFriction: rf("Moderate"),
            timelineVolatility: rf("Branching"),
            clearanceTier: rf("Level 5 — Classified"),
            arcReadiness: rf("Drafting")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-004",
          title: "Mark VI Prism Core",
          subtitle: "New-Element Triangular Arc Reactor",
          category: "Tech",
          eventDate: "2010-05-09",
          lucidity: "lucid",
          aliases: ["Badassium Core", "Tri-Arc"],
          links: [
            { targetId: "REC-002", relation: "Forged at" },
            { targetId: "REC-005", relation: "Monitored by crew" }
          ],
          summary: "Synthesized triangular energy core capable of outputting clean plasma while resisting electromagnetic decay.",
          notes: "Serve as the clean counterpoint to volatile anomaly tech. Consider showing it react silently near Doomsday rifts.",
          arcs: ["Marvel"],
          tags: ["arc-reactor", "iron-man-2", "hardware"],
          portrait: { src: "", caption: "Badassium Core Schematic", tint: "#63e2ff" },
          updatedAt: "2026-12-24T10:20:00Z",
          rankings: {
            threat: rf("7"),
            intrigue: rf("7"),
            narrativeGravity: rf("8"),
            strength: rf("Tier A — Apex"),
            intelligence: rf(null, "na"),
            fidelity: rf("Canon-Locked"),
            aura: rf("Radiant")
          },
          secondary: {
            controlFriction: rf("Low"),
            timelineVolatility: rf("Stable"),
            clearanceTier: rf("Level 7 — Restricted"),
            arcReadiness: rf("Locked Canon")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-005",
          title: "The Watchdog Coalition",
          subtitle: "Off-Books Containment & Signal Crew",
          category: "Factions & Crew",
          eventDate: "2026-10-03",
          lucidity: "lucid",
          aliases: ["Signal Cell 04", "The Quiet Desk"],
          links: [
            { targetId: "REC-004", relation: "Tracks hardware" },
            { targetId: "REC-007", relation: "Responded to" }
          ],
          summary: "Small rotating cell combining ex-S.H.I.E.L.D. analysts, radio techs, and former Hawkins witnesses.",
          notes: "Internal tension: half want full disclosure, half want permanent sealing of the archive.",
          arcs: ["Stranger Things", "Marvel", "Doomsday"],
          tags: ["faction", "containment", "ensemble"],
          portrait: { src: "", caption: "Coalition Cipher Crest", tint: "#ffae42" },
          updatedAt: "2026-12-24T09:55:00Z",
          rankings: {
            threat: rf("6"),
            intrigue: rf("8"),
            narrativeGravity: rf("9"),
            strength: rf("Tier C — Operative"),
            intelligence: rf("Tier A — Polymath"),
            fidelity: rf("Composite"),
            aura: rf("Unbothered")
          },
          secondary: {
            controlFriction: rf("High"),
            timelineVolatility: rf("Branching"),
            clearanceTier: rf("Level 5 — Classified"),
            arcReadiness: rf("Active Outline")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-006",
          title: "The Brass Chronometer",
          subtitle: "Stopped Pocket Watch That Ticks Near Rifts",
          category: "Artifacts & Anomalies",
          summary: "Found fused into basalt glass; its second hand moves backward exactly 14 seconds before a bleed event.",
          notes: "Private journal theory links this artifact directly to the opening scene of the Doomsday convergence.",
          arcs: ["Doomsday"],
          tags: ["anomaly", "foreshadowing", "time"],
          portrait: { src: "", caption: "Recovery Bag #19-C", tint: "#ffae42" },
          updatedAt: "2026-12-24T09:30:00Z",
          rankings: {
            threat: rf("9"),
            intrigue: rf("10"),
            narrativeGravity: rf("10"),
            strength: rf("Tier S — Omega"),
            intelligence: rf(null, "na"),
            fidelity: rf("Original"),
            aura: rf("Ominous")
          },
          secondary: {
            controlFriction: rf("Volatile"),
            timelineVolatility: rf("Critical"),
            clearanceTier: rf("Level 10 — Redacted Journal"),
            arcReadiness: rf("Researching")
          },
          redacted: { locked: true, hint: "Doomsday private notebook cross-reference" }
        },
        {
          id: "REC-007",
          title: "Stark Expo Grid Blackout",
          subtitle: "02:14 AM Simultaneous Signal Drop",
          category: "Events & Flashpoints",
          summary: "Six-minute outage where Expo holograms projected inverted constellations resembling Hawkins storm clouds.",
          notes: "Turning point bridging Act I tech groundedness into Act II mythic bleed.",
          arcs: ["Marvel", "Stranger Things", "Doomsday"],
          tags: ["flashpoint", "blackout", "act-turn"],
          portrait: { src: "", caption: "Expo Relay Log 02:14", tint: "#ff5d6c" },
          updatedAt: "2026-12-24T08:45:00Z",
          rankings: {
            threat: rf("8"),
            intrigue: rf("9"),
            narrativeGravity: rf("10"),
            strength: rf(null, "na"),
            intelligence: rf(null, "na"),
            fidelity: rf("Variant"),
            aura: rf("Chaotic")
          },
          secondary: {
            controlFriction: rf("Volatile"),
            timelineVolatility: rf("Fractured"),
            clearanceTier: rf("Level 7 — Restricted"),
            arcReadiness: rf("Active Outline")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-008",
          title: "VHS Tape: 'EXPO_REEL_84'",
          subtitle: "Bootleg Broadcast Bleed Origin",
          category: "Media & Bleed Origins",
          summary: "Mislabelled tape blending 1984 mall synth audio over Stark Expo crowd footage with impossible subtitles.",
          notes: "Useful framing device for how cross-franchise memories seep into the planner's world.",
          arcs: ["Stranger Things", "Marvel"],
          tags: ["vhs", "origin", "found-footage"],
          portrait: { src: "", caption: "Label peeling, tracking loss at 04:12", tint: "#a792ff" },
          updatedAt: "2026-12-24T08:10:00Z",
          rankings: {
            threat: rf("3"),
            intrigue: rf("10"),
            narrativeGravity: rf("7"),
            strength: rf(null, "na"),
            intelligence: rf(null, "na"),
            fidelity: rf("Half-Remembered Dream", "custom", "Half-Remembered Dream"),
            aura: rf("VHS-Static Nostalgia", "custom", "VHS-Static Nostalgia")
          },
          secondary: {
            controlFriction: rf("Low"),
            timelineVolatility: rf("Drifting"),
            clearanceTier: rf("Level 2 — Internal"),
            arcReadiness: rf("Concept Seed")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-009",
          title: "Ozone, Wet Concrete & Arcade Neon",
          subtitle: "Primary Sensory Anchor Cluster",
          category: "Sensory Anchors",
          summary: "Smell of summer rain hitting warm asphalt mixed with transformer hum and cathode-ray buzz.",
          notes: "Deploy whenever a scene needs instant tonal grounding between high-tech glass and suburban unease.",
          arcs: ["Stranger Things", "Doomsday"],
          tags: ["smell", "sound", "atmosphere"],
          portrait: { src: "", caption: "Sensory cue card — Act II", tint: "#5effc8" },
          updatedAt: "2026-12-24T07:35:00Z",
          rankings: {
            threat: rf(null, "na"),
            intrigue: rf("7"),
            narrativeGravity: rf("8"),
            strength: rf(null, "na"),
            intelligence: rf(null, "na"),
            fidelity: rf("Echo-Only"),
            aura: rf("Haunted")
          },
          secondary: {
            controlFriction: rf("None"),
            timelineVolatility: rf("Stable"),
            clearanceTier: rf("Public"),
            arcReadiness: rf("Locked Canon")
          },
          redacted: { locked: false, hint: "" }
        },
        {
          id: "REC-010",
          title: "Victor Von Doom — Sealed Sketch",
          subtitle: "Private Convergence Hypothesis",
          category: "Characters",
          summary: "Early mirror-foil character note linking Stark's architectural ego with an unyielding Doomsday sovereign.",
          notes: "Stored under local redacted seal until the Act III conflict outline is finalized.",
          arcs: ["Marvel", "Doomsday"],
          tags: ["doomsday", "foil", "sovereign"],
          portrait: { src: "", caption: "Iron Mask — Draft III", tint: "#ffae42" },
          updatedAt: "2026-12-24T07:05:00Z",
          rankings: {
            threat: rf("10"),
            intrigue: rf("10"),
            narrativeGravity: rf("10"),
            strength: rf("Tier S — Omega"),
            intelligence: rf("Tier S — Architectural"),
            fidelity: rf("Variant"),
            aura: rf("Lethal-Grace")
          },
          secondary: {
            controlFriction: rf("Volatile"),
            timelineVolatility: rf("Critical"),
            clearanceTier: rf("Level 10 — Redacted Journal"),
            arcReadiness: rf("Concept Seed")
          },
          redacted: { locked: true, hint: "Final Act III villain reveal" }
        }
      ]
    };
  }

  /* State */
  let archive = loadArchive();
  let state = {
    category: "ALL",
    search: "",
    sortBy: "updated",
    sortDir: "desc",
    filterArc: "",
    filterFriction: "",
    filterVolatility: "",
    filterClearance: "",
    filterReadiness: "",
    filterLucidity: "",
    filterMode: "",
    selectedId: archive.records[0]?.id || null,
    jsonOpen: false,
    jsonTab: "record",
    redactedUnlocked: false
  };
  let undoStack = [];
  let editingDraft = null;
  let toastTimer = null;

  function pushUndoSnapshot(label = "change") {
    undoStack.push({ label, snapshot: JSON.stringify(archive) });
    if (undoStack.length > 15) undoStack.shift();
    syncUndoButtons();
  }

  function syncUndoButtons() {
    const hasUndo = undoStack.length > 0;
    const tip = hasUndo ? `Revert before: ${undoStack[undoStack.length - 1].label}` : "No previous snapshot";
    const hBtn = $("undoBtn");
    const jBtn = $("jsonUndoBtn");
    if (hBtn) { hBtn.disabled = !hasUndo; hBtn.title = tip; hBtn.textContent = hasUndo ? `Undo (${undoStack.length})` : "Undo"; }
    if (jBtn) { jBtn.disabled = !hasUndo; jBtn.title = tip; }
  }

  function undoLastChange() {
    const prev = undoStack.pop();
    if (!prev) return;
    try {
      archive = normalizeArchive(JSON.parse(prev.snapshot));
      if (!archive.records.some(r => r.id === state.selectedId)) {
        state.selectedId = archive.records[0]?.id || null;
      }
      saveArchive("Reverted");
      syncUndoButtons();
      renderAll();
      showToast(`Reverted: ${prev.label}`);
    } catch (_) {
      showToast("Undo failed — snapshot unreadable.");
    }
  }

  function getDuplicateIds(records = archive.records) {
    const counts = new Map();
    records.forEach(r => {
      const id = String(r.id || "").trim();
      if (!id) return;
      counts.set(id, (counts.get(id) || 0) + 1);
    });
    const dups = new Set();
    counts.forEach((n, id) => { if (n > 1) dups.add(id); });
    return dups;
  }

  /* Helpers */
  const $ = (id) => document.getElementById(id);

  function escapeHtml(str) {
    return String(str ?? "").replace(/[&<>"']/g, ch => ({
      "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
    }[ch]));
  }

  function simpleHash(text) {
    let h = 2166136261;
    for (let i = 0; i < text.length; i++) {
      h ^= text.charCodeAt(i);
      h = Math.imul(h, 16777619);
    }
    return "fnv_" + (h >>> 0).toString(16);
  }

  function getStoredPassHash() {
    return localStorage.getItem(PASS_KEY) || simpleHash(DEFAULT_PASS);
  }

  function normalizeRankField(raw, fallbackPreset = null) {
    if (raw && typeof raw === "object" && !Array.isArray(raw)) {
      const mode = (raw.mode === "na" || raw.mode === "custom" || raw.mode === "preset")
        ? raw.mode
        : (raw.value === null || raw.value === "" || raw.value === "N/A" ? "na" : "preset");
      if (mode === "na") return { value: null, mode: "na", customText: "" };
      if (mode === "custom") {
        const txt = String(raw.customText ?? raw.value ?? "").trim();
        return { value: txt || null, mode: "custom", customText: txt };
      }
      const val = raw.value == null || raw.value === "" ? fallbackPreset : String(raw.value);
      return { value: val, mode: val == null ? "na" : "preset", customText: "" };
    }
    if (raw === null || raw === undefined || raw === "" || raw === "N/A") {
      return { value: null, mode: "na", customText: "" };
    }
    return { value: String(raw), mode: "preset", customText: "" };
  }

  function normalizeRecord(rec, idx = 0) {
    const r = rec && typeof rec === "object" ? rec : {};
    const rankings = {};
    RANKING_DEFS.forEach(def => {
      rankings[def.key] = normalizeRankField(r.rankings?.[def.key], null);
    });
    const secondary = {};
    SECONDARY_DEFS.forEach(def => {
      secondary[def.key] = normalizeRankField(r.secondary?.[def.key], null);
    });
    const rawLuc = String(r.lucidity || "").toLowerCase().trim();
    const lucidity = ["non-lucid", "semi-lucid", "lucid"].includes(rawLuc) ? rawLuc : "";
    const links = Array.isArray(r.links)
      ? r.links
          .filter(l => l && typeof l === "object" && String(l.targetId || "").trim())
          .map(l => ({
            targetId: String(l.targetId).trim(),
            relation: String(l.relation || "Related").trim()
          }))
      : [];
    return {
      id: String(r.id || `REC-${String(idx + 1).padStart(3, "0")}`),
      title: String(r.title || "Untitled Dossier"),
      subtitle: String(r.subtitle || ""),
      category: CATEGORIES.some(c => c.id === r.category) ? r.category : CATEGORIES[0].id,
      eventDate: String(r.eventDate || ""),
      lucidity,
      aliases: Array.isArray(r.aliases) ? r.aliases.map(String).map(s => s.trim()).filter(Boolean) : [],
      links,
      summary: String(r.summary || ""),
      notes: String(r.notes || ""),
      arcs: Array.isArray(r.arcs) ? r.arcs.map(String).filter(Boolean) : [],
      tags: Array.isArray(r.tags) ? r.tags.map(String).filter(Boolean) : [],
      portrait: {
        src: String(r.portrait?.src || ""),
        caption: String(r.portrait?.caption || ""),
        tint: String(r.portrait?.tint || "#63e2ff")
      },
      updatedAt: String(r.updatedAt || new Date().toISOString()),
      rankings,
      secondary,
      redacted: {
        locked: Boolean(r.redacted?.locked),
        hint: String(r.redacted?.hint || "")
      }
    };
  }

  function normalizeArchive(raw) {
    const src = raw && typeof raw === "object" ? raw : createSampleArchive();
    const list = Array.isArray(src.records) ? src.records : (Array.isArray(raw) ? raw : []);
    return {
      schema_version: String(src.schema_version || src.schemaVersion || SCHEMA_VERSION),
      archiveTitle: String(src.archiveTitle || "Stark // Cross-Arc Dossier Table"),
      updatedAt: String(src.updatedAt || new Date().toISOString()),
      records: list.map((rec, i) => normalizeRecord(rec, i))
    };
  }

  function loadArchive() {
    try {
      const embedded = document.getElementById("embeddedArchiveData");
      const rawText = embedded?.textContent?.trim();
      if (rawText && rawText.startsWith("{")) {
        return normalizeArchive(JSON.parse(rawText));
      }
    } catch (_) {}
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) return normalizeArchive(JSON.parse(saved));
    } catch (_) {}
    return createSampleArchive();
  }

  function saveArchive(message = "Saved offline") {
    archive.updatedAt = new Date().toISOString();
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(archive));
      const pill = $("saveStatus").querySelector("span:last-child");
      if (pill) pill.textContent = message.toUpperCase();
    } catch (e) {
      showToast("Storage full — export JSON to back up.");
    }
  }

  function showToast(msg) {
    const t = $("toast");
    t.textContent = msg;
    t.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => t.classList.remove("show"), 2600);
  }

  function displayRankValue(field) {
    const f = normalizeRankField(field);
    if (f.mode === "na" || f.value === null || f.value === "") return "N/A";
    return f.mode === "custom" ? (f.customText || f.value) : f.value;
  }

  function getSortBucket(record, key) {
    const def = RANKING_DEFS.find(d => d.key === key) || SECONDARY_DEFS.find(d => d.key === key);
    const f = normalizeRankField(record.rankings?.[key] ?? record.secondary?.[key]);
    if (f.mode === "na" || f.value === null) {
      return { rank: 3, num: -Infinity, text: "\uffff" };
    }
    if (f.mode === "custom") {
      return { rank: 2, num: 0, text: (f.customText || f.value).toLowerCase() };
    }
    if (def?.type === "numeric") {
      const n = Number(f.value);
      return Number.isFinite(n) ? { rank: 0, num: n, text: f.value } : { rank: 1, num: 0, text: f.value.toLowerCase() };
    }
    if (def?.type === "tier") {
      const idx = def.presets.indexOf(f.value);
      return idx >= 0 ? { rank: 0, num: idx + 1, text: f.value } : { rank: 1, num: 0, text: f.value.toLowerCase() };
    }
    // Qualitative preset ordered by preset list index
    const idx = def?.presets ? def.presets.indexOf(f.value) : -1;
    return { rank: 0, num: idx >= 0 ? def.presets.length - idx : 0, text: f.value.toLowerCase() };
  }

  function portraitPlaceholderSvg(category, tint = "#63e2ff") {
    const c = escapeHtml(tint);
    const shapes = {
      "Characters": `<circle cx="34" cy="26" r="11" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.12)"/><path d="M14 68c2-15 10-22 20-22s18 7 20 22" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.08)"/>`,
      "Locations": `<path d="M34 15c-11 0-18 8-18 18 0 14 18 33 18 33s18-19 18-33c0-10-7-18-18-18z" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.1)"/><circle cx="34" cy="33" r="6" stroke="${c}" stroke-width="1.4"/>`,
      "Abilities": `<path d="M38 12L17 42h15l-3 26 22-30H36l2-26z" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.14)"/>`,
      "Tech": `<polygon points="34,14 54,26 54,50 34,62 14,50 14,26" stroke="${c}" stroke-width="1.5" fill="rgba(99,226,255,0.08)"/><polygon points="34,26 44,44 24,44" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.18)"/>`,
      "Factions & Crew": `<path d="M34 14l20 9v17c0 12-8.5 21-20 26C22.5 61 14 52 14 40V23l20-9z" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.1)"/><circle cx="34" cy="37" r="7" stroke="${c}" stroke-width="1.4"/>`,
      "Artifacts & Anomalies": `<circle cx="34" cy="40" r="18" stroke="${c}" stroke-width="1.5" stroke-dasharray="4 3" fill="rgba(99,226,255,0.08)"/><polygon points="34,24 46,40 34,56 22,40" stroke="${c}" stroke-width="1.6" fill="rgba(99,226,255,0.14)"/>`,
      "Events & Flashpoints": `<circle cx="34" cy="40" r="20" stroke="${c}" stroke-width="1.5" fill="rgba(99,226,255,0.08)"/><path d="M34 25v15l10 6" stroke="${c}" stroke-width="1.8"/>`,
      "Media & Bleed Origins": `<rect x="13" y="22" width="42" height="32" stroke="${c}" stroke-width="1.5" fill="rgba(99,226,255,0.08)"/><polygon points="29,31 43,38 29,45" fill="${c}" opacity="0.65"/>`,
      "Sensory Anchors": `<path d="M10 40c6-12 12-12 18 0s12 12 18 0 8-8 12-4" stroke="${c}" stroke-width="1.7" fill="none"/><path d="M10 50c6-8 12-8 18 0s12 8 18 0" stroke="${c}" stroke-width="1.3" opacity="0.7" fill="none"/>`
    };
    return `<svg viewBox="0 0 68 82" width="100%" height="100%" aria-hidden="true">
      <line x1="0" y1="41" x2="68" y2="41" stroke="rgba(99,226,255,0.12)" stroke-width="1"/>
      <line x1="34" y1="0" x2="34" y2="82" stroke="rgba(99,226,255,0.12)" stroke-width="1"/>
      ${shapes[category] || shapes["Tech"]}
    </svg>`;
  }

  function hasMode(rec, targetMode) {
    const all = [...Object.values(rec.rankings || {}), ...Object.values(rec.secondary || {})];
    return all.some(f => normalizeRankField(f).mode === targetMode);
  }

  function getFilteredRecords() {
    const q = state.search.trim().toLowerCase();
    const list = archive.records.filter(rec => {
      if (state.category !== "ALL" && rec.category !== state.category) return false;
      if (state.filterArc && !rec.arcs.includes(state.filterArc)) return false;
      if (state.filterFriction && displayRankValue(rec.secondary?.controlFriction) !== state.filterFriction) return false;
      if (state.filterVolatility && displayRankValue(rec.secondary?.timelineVolatility) !== state.filterVolatility) return false;
      if (state.filterClearance && displayRankValue(rec.secondary?.clearanceTier) !== state.filterClearance) return false;
      if (state.filterReadiness && displayRankValue(rec.secondary?.arcReadiness) !== state.filterReadiness) return false;
      if (state.filterLucidity === "unspecified" && rec.lucidity) return false;
      if (state.filterLucidity && state.filterLucidity !== "unspecified" && rec.lucidity !== state.filterLucidity) return false;
      if (state.filterMode === "custom" && !hasMode(rec, "custom")) return false;
      if (state.filterMode === "na" && !hasMode(rec, "na")) return false;
      if (state.filterMode === "redacted" && !rec.redacted?.locked) return false;
      if (q) {
        const lockedHidden = rec.redacted?.locked && !state.redactedUnlocked;
        const haystack = [
          rec.id, rec.title, rec.category, rec.eventDate, rec.lucidity,
          lockedHidden ? "" : rec.subtitle,
          lockedHidden ? "" : rec.summary,
          lockedHidden ? "" : rec.notes,
          ...rec.aliases, ...rec.arcs, ...rec.tags,
          ...rec.links.map(l => `${l.targetId} ${l.relation}`),
          ...Object.values(rec.rankings || {}).map(displayRankValue),
          ...Object.values(rec.secondary || {}).map(displayRankValue)
        ].join(" ").toLowerCase();
        if (!haystack.includes(q)) return false;
      }
      return true;
    });

    const dir = state.sortDir === "asc" ? 1 : -1;
    list.sort((a, b) => {
      if (state.sortBy === "updated") {
        return dir * a.updatedAt.localeCompare(b.updatedAt);
      }
      if (state.sortBy === "title") {
        return dir * a.title.localeCompare(b.title);
      }
      const ba = getSortBucket(a, state.sortBy);
      const bb = getSortBucket(b, state.sortBy);
      // Always keep N/A (rank 3) at the bottom and custom (rank 2) cleanly grouped after presets
      if (ba.rank !== bb.rank) return ba.rank - bb.rank;
      if (ba.rank === 0 && ba.num !== bb.num) return dir * (ba.num - bb.num);
      return dir * ba.text.localeCompare(bb.text);
    });
    return list;
  }

  /* Renderers */
  function renderLockButton() {
    const btn = $("lockToggleBtn");
    if (state.redactedUnlocked) {
      btn.textContent = "Lock Redacted";
      btn.classList.remove("btn-amber");
      btn.classList.add("btn-active");
    } else {
      btn.textContent = "Unlock Redacted";
      btn.classList.add("btn-amber");
      btn.classList.remove("btn-active");
    }
  }

  function renderCategories() {
    const el = $("categoryList");
    const counts = {};
    archive.records.forEach(r => { counts[r.category] = (counts[r.category] || 0) + 1; });
    $("totalBadge").textContent = archive.records.length;

    const allBtn = `
      <button class="cat-btn ${state.category === "ALL" ? "active" : ""}" data-cat="ALL" type="button">
        <span class="cat-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg></span>
        <span class="cat-label">All Dossiers</span>
        <span class="cat-count">${archive.records.length}</span>
      </button>`;
    el.innerHTML = allBtn + CATEGORIES.map(cat => `
      <button class="cat-btn ${state.category === cat.id ? "active" : ""}" data-cat="${escapeHtml(cat.id)}" type="button">
        <span class="cat-icon">${cat.icon}</span>
        <span class="cat-label">${escapeHtml(cat.label)}</span>
        <span class="cat-count">${counts[cat.id] || 0}</span>
      </button>
    `).join("");

    el.querySelectorAll(".cat-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        state.category = btn.dataset.cat;
        renderAll();
      });
    });

    const redactedCount = archive.records.filter(r => r.redacted?.locked).length;
    const customCount = archive.records.filter(r => hasMode(r, "custom")).length;
    const naCount = archive.records.filter(r => hasMode(r, "na")).length;
    const dupIds = getDuplicateIds();
    $("telemetryBox").innerHTML = `
      <div class="telemetry-row"><span>SCHEMA</span><span class="telemetry-val">v${escapeHtml(archive.schema_version)}</span></div>
      <div class="telemetry-row"><span>CUSTOM FIELDS</span><span class="telemetry-val">${customCount}</span></div>
      <div class="telemetry-row"><span>N/A FIELDS</span><span class="telemetry-val">${naCount}</span></div>
      <div class="telemetry-row"><span>DUPLICATES</span><span class="telemetry-val" style="color:${dupIds.size ? "#ff9da7" : "var(--mint)"}">${dupIds.size}</span></div>
      <div class="telemetry-row"><span>REDACTED</span><span class="telemetry-val" style="color:${redactedCount ? "#ffd79e" : "var(--cyan-ice)"}">${redactedCount} ${state.redactedUnlocked ? "(OPEN)" : "(SEALED)"}</span></div>
    `;
  }

  function populateSelect(id, label, values, current) {
    const sel = $(id);
    const unique = [...new Set(values.filter(Boolean))].sort((a, b) => a.localeCompare(b));
    sel.innerHTML = `<option value="">${escapeHtml(label)}</option>` +
      unique.map(v => `<option value="${escapeHtml(v)}" ${v === current ? "selected" : ""}>${escapeHtml(v)}</option>`).join("");
  }

  function renderFilterOptions() {
    const arcs = archive.records.flatMap(r => r.arcs);
    populateSelect("filterArc", "All Arcs", arcs, state.filterArc);
    SECONDARY_DEFS.forEach(def => {
      const vals = [...def.presets, ...archive.records.map(r => displayRankValue(r.secondary?.[def.key]))];
      const mapId = {
        controlFriction: "filterFriction",
        timelineVolatility: "filterVolatility",
        clearanceTier: "filterClearance",
        arcReadiness: "filterReadiness"
      }[def.key];
      populateSelect(mapId, "All", vals, state[mapId]);
    });
  }

  function metricBarHtml(label, rawField) {
    const f = normalizeRankField(rawField);
    const text = displayRankValue(f);
    let pct = 0;
    let high = false;
    if (f.mode === "preset" && f.value != null && !isNaN(Number(f.value))) {
      pct = Math.max(0, Math.min(100, Number(f.value) * 10));
      high = Number(f.value) >= 8;
    } else if (f.mode === "custom") {
      pct = 100;
    }
    return `
      <div class="metric-cell" title="${escapeHtml(label)}: ${escapeHtml(text)} (${f.mode})">
        <span class="metric-label">${escapeHtml(label)}</span>
        <span class="metric-val" style="${f.mode === "custom" ? "color:#dfd6ff" : f.mode === "na" ? "color:var(--text-muted)" : ""}">${escapeHtml(text)}</span>
        <div class="metric-bar ${high ? "high" : ""}">
          <span style="width:${pct}%;${f.mode === "custom" ? "background:var(--custom);" : ""}"></span>
        </div>
      </div>`;
  }

  function renderGrid() {
    const dupIds = getDuplicateIds();
    const dupBanner = $("dupWarningBanner");
    if (dupBanner) {
      if (dupIds.size > 0) {
        dupBanner.classList.add("visible");
        $("dupWarningText").textContent = `DUPLICATE ID WARNING: ${[...dupIds].join(", ")} appears multiple times. Resolve IDs to prevent cross-reference collisions.`;
      } else {
        dupBanner.classList.remove("visible");
      }
    }

    const list = getFilteredRecords();
    $("stageTitle").textContent = state.category === "ALL" ? "All Dossiers" : state.category;
    $("resultMeta").textContent = `${list.length} of ${archive.records.length} records`;

    const grid = $("dossierGrid");
    if (!list.length) {
      grid.innerHTML = `<div class="empty-state">
        <p style="margin:0 0 10px;font-size:0.95rem;color:var(--cyan-ice);">No dossiers match the active filter matrix.</p>
        <button class="btn btn-primary btn-sm" id="emptyResetBtn" type="button">Reset Filters</button>
      </div>`;
      $("emptyResetBtn")?.addEventListener("click", resetFilters);
      return;
    }

    grid.innerHTML = list.map(rec => {
      const locked = rec.redacted?.locked && !state.redactedUnlocked;
      const fid = normalizeRankField(rec.rankings.fidelity);
      const aura = normalizeRankField(rec.rankings.aura);
      const isDup = dupIds.has(rec.id);
      const portraitContent = rec.portrait?.src
        ? `<img src="${escapeHtml(rec.portrait.src)}" alt="${escapeHtml(rec.title)} portrait" />`
        : portraitPlaceholderSvg(rec.category, rec.portrait?.tint || "#63e2ff");

      return `
        <div class="dossier-stack">
          <article class="dossier-card ${rec.id === state.selectedId ? "selected" : ""} ${rec.redacted?.locked ? "is-redacted" : ""}" data-id="${escapeHtml(rec.id)}" tabindex="0" role="button" aria-label="Open dossier ${escapeHtml(rec.title)}">
            <div class="card-head">
              <div class="portrait-slot ${locked ? "locked" : ""}">
                ${portraitContent}
                <div class="portrait-reticle"></div>
              </div>
              <div style="min-width:0">
                <div class="card-id-row">
                  <span class="rec-id">${escapeHtml(rec.id)}${rec.eventDate ? ` · ${escapeHtml(rec.eventDate)}` : ""}</span>
                  <span class="cat-tag">${escapeHtml(rec.category)}</span>
                </div>
                <h2 class="card-title">${escapeHtml(rec.title)}</h2>
                <p class="card-sub">${locked ? "REDACTED CLEARANCE REQUIRED" : escapeHtml(rec.subtitle || "—")}</p>
              </div>
            </div>

            ${locked
              ? `<div class="redacted-veil">SEALED // ${escapeHtml(rec.redacted.hint || "Local journal lock active")}</div>`
              : `<p class="card-summary">${escapeHtml(rec.summary || "No summary logged.")}</p>`
            }

            <div class="metrics-grid">
              ${metricBarHtml("THREAT", rec.rankings.threat)}
              ${metricBarHtml("INTRIGUE", rec.rankings.intrigue)}
              ${metricBarHtml("GRAVITY", rec.rankings.narrativeGravity)}
            </div>

            <div class="chip-row">
              ${isDup ? `<span class="chip dup-warn">DUP ID</span>` : ""}
              ${rec.lucidity ? `<span class="chip lucid-${escapeHtml(rec.lucidity)}">${escapeHtml(rec.lucidity.toUpperCase())}</span>` : ""}
              <span class="chip mode-${fid.mode}" title="Fidelity (${fid.mode})">FID: ${escapeHtml(displayRankValue(fid))}</span>
              <span class="chip mode-${aura.mode}" title="Aura (${aura.mode})">AURA: ${escapeHtml(displayRankValue(aura))}</span>
              ${rec.links?.length ? `<span class="chip" title="Cross-referenced entries">LINKS: ${rec.links.length}</span>` : ""}
              ${rec.redacted?.locked ? `<span class="chip locked">${locked ? "LOCKED" : "REDACTED"}</span>` : ""}
              ${rec.arcs.slice(0, 2).map(a => `<span class="chip arc">${escapeHtml(a)}</span>`).join("")}
            </div>
          </article>
        </div>`;
    }).join("");

    grid.querySelectorAll(".dossier-card").forEach(card => {
      const open = () => {
        state.selectedId = card.dataset.id;
        syncJsonEditor();
        renderGrid();
        openDossierModal(card.dataset.id);
      };
      card.addEventListener("click", open);
      card.addEventListener("keydown", (e) => {
        if (e.key === "Enter" || e.key === " ") { e.preventDefault(); open(); }
      });
    });
  }

  function renderAll() {
    renderLockButton();
    renderCategories();
    renderFilterOptions();
    renderGrid();
    syncJsonEditor();
    syncUndoButtons();
    const delAll = $("deleteAllBtn");
    if (delAll) delAll.disabled = archive.records.length === 0;
  }

  function resetFilters() {
    state.category = "ALL";
    state.search = "";
    state.filterArc = "";
    state.filterFriction = "";
    state.filterVolatility = "";
    state.filterClearance = "";
    state.filterReadiness = "";
    state.filterLucidity = "";
    state.filterMode = "";
    $("searchInput").value = "";
    $("clearSearchBtn").classList.remove("visible");
    $("filterLucidity").value = "";
    $("filterMode").value = "";
    renderAll();
  }

  /* Ranking control builder (Preset + N/A + Other/Custom inline text) */
  function buildRankControl(group, def, fieldObj) {
    const f = normalizeRankField(fieldObj);
    const presetSelected = f.mode === "preset" ? (f.value ?? "") : "";
    const badgeLabel = f.mode === "na" ? "N/A" : f.mode === "custom" ? "CUSTOM" : "PRESET";
    return `
      <div class="rank-control mode-${f.mode}" data-group="${group}" data-key="${def.key}">
        <div class="rank-header">
          <span class="rank-name">${escapeHtml(def.label)}</span>
          <span class="rank-mode-badge ${f.mode}">${badgeLabel}</span>
        </div>
        <div class="rank-inputs">
          <select class="rank-preset-select" aria-label="${escapeHtml(def.label)} preset">
            <option value="">Select preset…</option>
            ${def.presets.map(p => `<option value="${escapeHtml(p)}" ${presetSelected === p ? "selected" : ""}>${escapeHtml(p)}</option>`).join("")}
          </select>
          <button type="button" class="rank-toggle btn-na ${f.mode === "na" ? "active-na" : ""}">N/A</button>
          <button type="button" class="rank-toggle btn-custom ${f.mode === "custom" ? "active-custom" : ""}">Other</button>
        </div>
        <input
          type="text"
          class="rank-custom-input"
          placeholder="Custom ${escapeHtml(def.label.toLowerCase())} label…"
          value="${escapeHtml(f.mode === "custom" ? (f.customText || f.value || "") : "")}"
          ${f.mode === "custom" ? "" : "hidden"}
        />
      </div>`;
  }

  function renderModalBody(draft) {
    const portraitHtml = draft.portrait?.src
      ? `<img src="${escapeHtml(draft.portrait.src)}" alt="Portrait preview" />`
      : portraitPlaceholderSvg(draft.category, draft.portrait?.tint || "#63e2ff");

    $("modalBody").innerHTML = `
      <div class="editor-top">
        <div class="portrait-editor">
          <div class="portrait-preview" id="modalPortraitPreview">${portraitHtml}</div>
          <label class="btn btn-sm" style="justify-content:center;cursor:pointer;">
            Upload Image
            <input type="file" id="portraitFileInput" accept="image/*" hidden />
          </label>
          <button class="btn btn-ghost btn-sm" id="portraitClearBtn" type="button">Clear Image</button>
        </div>

        <div class="field-grid">
          <div class="field">
            <label for="fTitle">TITLE</label>
            <input id="fTitle" type="text" value="${escapeHtml(draft.title)}" />
          </div>
          <div class="field">
            <label for="fCategory">CATEGORY</label>
            <select id="fCategory">
              ${CATEGORIES.map(c => `<option value="${escapeHtml(c.id)}" ${draft.category === c.id ? "selected" : ""}>${escapeHtml(c.label)}</option>`).join("")}
            </select>
          </div>
          <div class="field">
            <label for="fSubtitle">SUBTITLE / ROLE</label>
            <input id="fSubtitle" type="text" value="${escapeHtml(draft.subtitle)}" />
          </div>
          <div class="field">
            <label for="fId">RECORD ID</label>
            <input id="fId" type="text" value="${escapeHtml(draft.id)}" />
            <div class="id-warn-inline" id="idWarnInline"></div>
          </div>
          <div class="field">
            <label for="fEventDate">DATE (canon / dream / log)</label>
            <input id="fEventDate" type="text" value="${escapeHtml(draft.eventDate || "")}" placeholder="e.g. 1986-03-27 or Act II" />
          </div>
          <div class="field">
            <label for="fLucidity">LUCIDITY STATE</label>
            <select id="fLucidity">
              <option value="" ${!draft.lucidity ? "selected" : ""}>Unspecified</option>
              ${LUCIDITY_STATES.map(ls => `<option value="${ls.id}" ${draft.lucidity === ls.id ? "selected" : ""}>${ls.label}</option>`).join("")}
            </select>
          </div>
          <div class="field full">
            <label for="fAliases">ALIASES / VARIANTS (comma-separated)</label>
            <input id="fAliases" type="text" value="${escapeHtml((draft.aliases || []).join(", "))}" placeholder="e.g. El, Subject 011, Jane Ives" />
          </div>
          <div class="field">
            <label for="fArcs">ARCS (comma-separated)</label>
            <input id="fArcs" type="text" value="${escapeHtml(draft.arcs.join(", "))}" placeholder="Stranger Things, Marvel, Doomsday" />
          </div>
          <div class="field">
            <label for="fTags">TAGS (comma-separated)</label>
            <input id="fTags" type="text" value="${escapeHtml(draft.tags.join(", "))}" placeholder="anomaly, anchor, act-turn" />
          </div>
          <div class="field full">
            <label for="fPortraitUrl">PORTRAIT URL OR DATA URL (optional)</label>
            <input id="fPortraitUrl" type="url" value="${escapeHtml(draft.portrait?.src || "")}" placeholder="Paste image URL or upload file on the left" />
          </div>
          <div class="field">
            <label for="fPortraitCaption">PORTRAIT CAPTION</label>
            <input id="fPortraitCaption" type="text" value="${escapeHtml(draft.portrait?.caption || "")}" />
          </div>
          <div class="field">
            <label for="fPortraitTint">HOLOGRAM TINT</label>
            <select id="fPortraitTint">
              ${[["#63e2ff","Stark Cyan"],["#8fe8ff","Ice Blue"],["#5effc8","Mint Telemetry"],["#ffae42","Amber Alert"],["#ff5d6c","Crimson Breach"],["#a792ff","Custom Violet"]].map(([hex, lbl]) =>
                `<option value="${hex}" ${(draft.portrait?.tint || "#63e2ff") === hex ? "selected" : ""}>${lbl}</option>`).join("")}
            </select>
          </div>
        </div>
      </div>

      <div class="field-grid">
        <div class="field full">
          <label for="fSummary">DOSSIER SUMMARY</label>
          <textarea id="fSummary">${escapeHtml(draft.summary)}</textarea>
        </div>
        <div class="field full">
          <label for="fNotes">EXTENDED NOTES &amp; ECHOES</label>
          <textarea id="fNotes">${escapeHtml(draft.notes)}</textarea>
        </div>
      </div>

      <div class="section-divider">PRIMARY RANKINGS (PRESET / N/A / OTHER CUSTOM)</div>
      <div class="rankings-grid" id="primaryRankGrid">
        ${RANKING_DEFS.map(def => buildRankControl("rankings", def, draft.rankings[def.key])).join("")}
      </div>

      <div class="section-divider">SECONDARY FILTERS &amp; CLEARANCE</div>
      <div class="rankings-grid" id="secondaryRankGrid">
        ${SECONDARY_DEFS.map(def => buildRankControl("secondary", def, draft.secondary[def.key])).join("")}
      </div>

      <div class="section-divider">CROSS-REFERENCES &amp; LINKS (AVOID CROSSOVER DUPLICATES)</div>
      <div>
        <div class="links-list" id="modalLinksList"></div>
        <div class="link-add-row">
          <select id="linkTargetSelect" aria-label="Link target dossier">
            <option value="">Choose dossier to link…</option>
            ${archive.records
              .filter(r => r.id !== draft.id)
              .map(r => `<option value="${escapeHtml(r.id)}">${escapeHtml(r.id)} — ${escapeHtml(r.title)} (${escapeHtml(r.category)})</option>`)
              .join("")}
          </select>
          <input id="linkRelationInput" type="text" placeholder="Relation (e.g. Wielded by, Located at)" />
          <button class="btn btn-sm btn-primary" id="addLinkBtn" type="button">+ Link</button>
        </div>
      </div>

      <div class="section-divider">REDACTED JOURNAL LOCK (LOCAL)</div>
      <div class="field-grid">
        <div class="field" style="flex-direction:row;align-items:center;gap:10px;padding-top:16px;">
          <input id="fRedactedLocked" type="checkbox" ${draft.redacted?.locked ? "checked" : ""} style="width:18px;height:18px;accent-color:var(--amber);" />
          <label for="fRedactedLocked" style="margin:0;color:#ffd79e;cursor:pointer;">Seal this dossier under Redacted Clearance</label>
        </div>
        <div class="field">
          <label for="fRedactedHint">REDACTION HINT (shown while locked)</label>
          <input id="fRedactedHint" type="text" value="${escapeHtml(draft.redacted?.hint || "")}" placeholder="Optional label visible while blurred" />
        </div>
      </div>
    `;

    // Bind portrait controls
    const checkDupInline = () => {
      const val = $("fId").value.trim();
      const origId = $("dossierModal").dataset.origId;
      const isNew = $("dossierModal").dataset.isNew === "1";
      const collision = archive.records.some(r => r.id === val && (isNew || r.id !== origId));
      $("idWarnInline").textContent = collision ? `Warning: "${val}" already exists in archive.` : "";
    };
    $("fId").addEventListener("input", checkDupInline);
    checkDupInline();

    const renderDraftLinks = () => {
      const box = $("modalLinksList");
      if (!box) return;
      const links = editingDraft.links || [];
      if (!links.length) {
        box.innerHTML = `<div style="font-family:var(--font-mono);font-size:0.72rem;color:var(--text-muted);padding:4px 0;">No cross-references linked yet.</div>`;
        return;
      }
      box.innerHTML = links.map((lnk, idx) => {
        const target = archive.records.find(r => r.id === lnk.targetId);
        const label = target ? `${target.id} — ${target.title}` : `${lnk.targetId} (missing)`;
        return `
          <div class="link-item">
            <button type="button" class="link-jump" data-jump="${escapeHtml(lnk.targetId)}">${escapeHtml(label)}</button>
            <span class="link-rel">${escapeHtml(lnk.relation || "Related")}</span>
            ${target ? `<span class="cat-tag" style="margin-left:auto;">${escapeHtml(target.category)}</span>` : `<span style="margin-left:auto;"></span>`}
            <button type="button" class="btn btn-ghost btn-sm" data-rm-link="${idx}" style="height:22px;padding:0 6px;">×</button>
          </div>`;
      }).join("");
      box.querySelectorAll("[data-rm-link]").forEach(btn => {
        btn.addEventListener("click", () => {
          editingDraft.links.splice(Number(btn.dataset.rmLink), 1);
          renderDraftLinks();
        });
      });
      box.querySelectorAll("[data-jump]").forEach(btn => {
        btn.addEventListener("click", () => {
          const targetId = btn.dataset.jump;
          if (!archive.records.some(r => r.id === targetId)) {
            showToast(`Linked record ${targetId} not found.`);
            return;
          }
          state.selectedId = targetId;
          closeDossierModal();
          renderGrid();
          openDossierModal(targetId);
        });
      });
    };
    renderDraftLinks();
    $("addLinkBtn").addEventListener("click", () => {
      const targetId = $("linkTargetSelect").value;
      const relation = $("linkRelationInput").value.trim() || "Related";
      if (!targetId) {
        showToast("Choose a dossier to link first.");
        return;
      }
      if (!Array.isArray(editingDraft.links)) editingDraft.links = [];
      if (editingDraft.links.some(l => l.targetId === targetId && l.relation === relation)) {
        showToast("That link already exists.");
        return;
      }
      editingDraft.links.push({ targetId, relation });
      $("linkTargetSelect").value = "";
      $("linkRelationInput").value = "";
      renderDraftLinks();
    });

    const updatePreview = () => {
      const box = $("modalPortraitPreview");
      if (!box) return;
      box.innerHTML = editingDraft.portrait.src
        ? `<img src="${escapeHtml(editingDraft.portrait.src)}" alt="Portrait preview" />`
        : portraitPlaceholderSvg(editingDraft.category, editingDraft.portrait.tint);
    };
    $("fCategory").addEventListener("change", (e) => { editingDraft.category = e.target.value; updatePreview(); });
    $("fPortraitTint").addEventListener("change", (e) => { editingDraft.portrait.tint = e.target.value; updatePreview(); });
    $("fPortraitUrl").addEventListener("input", (e) => { editingDraft.portrait.src = e.target.value.trim(); updatePreview(); });
    $("portraitClearBtn").addEventListener("click", () => {
      editingDraft.portrait.src = "";
      $("fPortraitUrl").value = "";
      updatePreview();
    });
    $("portraitFileInput").addEventListener("change", (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        editingDraft.portrait.src = String(reader.result || "");
        $("fPortraitUrl").value = editingDraft.portrait.src;
        updatePreview();
      };
      reader.readAsDataURL(file);
    });

    // Bind all ranking controls (Preset | N/A | Other custom text)
    $("modalBody").querySelectorAll(".rank-control").forEach(ctrl => {
      const group = ctrl.dataset.group;
      const key = ctrl.dataset.key;
      const select = ctrl.querySelector(".rank-preset-select");
      const btnNa = ctrl.querySelector(".btn-na");
      const btnCustom = ctrl.querySelector(".btn-custom");
      const customInput = ctrl.querySelector(".rank-custom-input");
      const badge = ctrl.querySelector(".rank-mode-badge");

      const applyModeUI = (mode) => {
        ctrl.classList.remove("mode-preset", "mode-na", "mode-custom");
        ctrl.classList.add("mode-" + mode);
        badge.className = "rank-mode-badge " + mode;
        badge.textContent = mode === "na" ? "N/A" : mode === "custom" ? "CUSTOM" : "PRESET";
        btnNa.classList.toggle("active-na", mode === "na");
        btnCustom.classList.toggle("active-custom", mode === "custom");
        customInput.hidden = mode !== "custom";
      };

      select.addEventListener("change", () => {
        if (select.value === "") {
          editingDraft[group][key] = rf(null, "na");
          applyModeUI("na");
        } else {
          editingDraft[group][key] = rf(select.value, "preset");
          applyModeUI("preset");
        }
      });

      btnNa.addEventListener("click", () => {
        editingDraft[group][key] = rf(null, "na");
        select.value = "";
        customInput.value = "";
        applyModeUI("na");
      });

      btnCustom.addEventListener("click", () => {
        const cur = editingDraft[group][key];
        const seed = cur.mode === "custom" ? (cur.customText || "") : (cur.value || "");
        editingDraft[group][key] = rf(seed, "custom", seed);
        select.value = "";
        customInput.value = seed;
        applyModeUI("custom");
        customInput.focus();
      });

      customInput.addEventListener("input", () => {
        editingDraft[group][key] = rf(customInput.value, "custom", customInput.value);
      });
    });
  }

  function openDossierModal(recordId, isNew = false) {
    const rec = isNew ? null : archive.records.find(r => r.id === recordId);
    if (!isNew && !rec) return;
    if (rec?.redacted?.locked && !state.redactedUnlocked) {
      openLockModal(() => openDossierModal(recordId, false));
      return;
    }

    editingDraft = rec
      ? JSON.parse(JSON.stringify(rec))
      : normalizeRecord({
          id: `REC-${String(archive.records.length + 1).padStart(3, "0")}`,
          title: "",
          category: state.category === "ALL" ? "Characters" : state.category,
          arcs: ["Stranger Things"]
        });

    $("modalTitle").textContent = isNew ? "DOSSIER // NEW RECORD" : `DOSSIER // ${editingDraft.id}`;
    $("modalDeleteBtn").style.display = isNew ? "none" : "inline-flex";
    $("modalDuplicateBtn").style.display = isNew ? "none" : "inline-flex";
    $("dossierModal").dataset.isNew = isNew ? "1" : "0";
    $("dossierModal").dataset.origId = isNew ? "" : editingDraft.id;

    renderModalBody(editingDraft);
    $("dossierModal").classList.add("open");
  }

  function closeDossierModal() {
    $("dossierModal").classList.remove("open");
    editingDraft = null;
  }

  function commitModalDraft() {
    if (!editingDraft) return;
    editingDraft.title = $("fTitle").value.trim() || "Untitled Dossier";
    editingDraft.category = $("fCategory").value;
    editingDraft.subtitle = $("fSubtitle").value.trim();
    editingDraft.id = $("fId").value.trim() || editingDraft.id;
    editingDraft.eventDate = $("fEventDate").value.trim();
    editingDraft.lucidity = $("fLucidity").value;
    editingDraft.aliases = $("fAliases").value.split(",").map(s => s.trim()).filter(Boolean);
    editingDraft.arcs = $("fArcs").value.split(",").map(s => s.trim()).filter(Boolean);
    editingDraft.tags = $("fTags").value.split(",").map(s => s.trim()).filter(Boolean);
    editingDraft.portrait.src = $("fPortraitUrl").value.trim();
    editingDraft.portrait.caption = $("fPortraitCaption").value.trim();
    editingDraft.portrait.tint = $("fPortraitTint").value;
    editingDraft.summary = $("fSummary").value.trim();
    editingDraft.notes = $("fNotes").value.trim();
    editingDraft.redacted.locked = $("fRedactedLocked").checked;
    editingDraft.redacted.hint = $("fRedactedHint").value.trim();
    editingDraft.updatedAt = new Date().toISOString();

    const clean = normalizeRecord(editingDraft);
    const isNew = $("dossierModal").dataset.isNew === "1";
    const origId = $("dossierModal").dataset.origId;

    pushUndoSnapshot(isNew ? `add ${clean.id}` : `edit ${clean.id}`);
    if (isNew) {
      archive.records.unshift(clean);
    } else {
      const idx = archive.records.findIndex(r => r.id === origId);
      if (idx >= 0) archive.records[idx] = clean;
      else archive.records.unshift(clean);
    }
    const dups = getDuplicateIds();
    state.selectedId = clean.id;
    saveArchive("Saved offline");
    closeDossierModal();
    renderAll();
    if (dups.has(clean.id)) {
      showToast(`Saved ${clean.id} — WARNING: duplicate ID detected`);
    } else {
      showToast(`Saved ${clean.id} — ${clean.title}`);
    }
  }

  /* JSON Inspector */
  function setJsonPanelOpen(open) {
    state.jsonOpen = open;
    $("workspace").classList.toggle("json-open", open);
    $("jsonToggleBtn").classList.toggle("btn-active", open);
    if (open) syncJsonEditor();
  }

  function syncJsonEditor() {
    if (!state.jsonOpen) return;
    const editor = $("jsonEditor");
    const schemaView = $("schemaView");
    const actionsBar = $("jsonActionsBar");
    const status = $("jsonStatus");

    if (state.jsonTab === "schema") {
      editor.hidden = true;
      actionsBar.hidden = true;
      schemaView.hidden = false;
      status.className = "json-status";
      status.textContent = "Schema reference — { value, mode, customText }";
      return;
    }

    editor.hidden = false;
    actionsBar.hidden = false;
    schemaView.hidden = true;

    if (state.jsonTab === "record") {
      const rec = archive.records.find(r => r.id === state.selectedId) || archive.records[0];
      if (!rec) {
        editor.value = "{}";
        status.textContent = "No record selected.";
        return;
      }
      if (rec.redacted?.locked && !state.redactedUnlocked) {
        editor.value = JSON.stringify({
          id: rec.id,
          title: rec.title,
          redacted: { locked: true, hint: rec.redacted.hint || "Unlock Redacted to inspect full JSON" }
        }, null, 2);
        status.className = "json-status";
        status.textContent = "Redacted entry sealed — unlock to edit full JSON.";
        return;
      }
      editor.value = JSON.stringify(rec, null, 2);
      status.className = "json-status";
      status.textContent = `Synced ${rec.id} — valid JSON.`;
    } else {
      const safeClone = state.redactedUnlocked
        ? archive
        : {
            ...archive,
            records: archive.records.map(r => r.redacted?.locked
              ? { ...r, summary: "[REDACTED]", notes: "[REDACTED]" }
              : r)
          };
      editor.value = JSON.stringify(safeClone, null, 2);
      status.className = "json-status";
      status.textContent = `Full archive synced (${archive.records.length} records).`;
    }
  }

  function applyJsonEditor() {
    const status = $("jsonStatus");
    let parsed;
    try {
      parsed = JSON.parse($("jsonEditor").value);
    } catch (err) {
      status.className = "json-status error";
      status.textContent = "Invalid JSON: " + err.message;
      return;
    }

    pushUndoSnapshot(state.jsonTab === "record" ? `JSON edit ${state.selectedId || "record"}` : "Full Archive JSON overwrite");

    if (state.jsonTab === "record") {
      const rec = normalizeRecord(parsed);
      const idx = archive.records.findIndex(r => r.id === state.selectedId || r.id === rec.id);
      if (idx >= 0) archive.records[idx] = rec;
      else archive.records.unshift(rec);
      state.selectedId = rec.id;
      saveArchive("JSON applied");
      renderAll();
      const dups = getDuplicateIds();
      status.className = dups.size ? "json-status error" : "json-status";
      status.textContent = dups.size
        ? `Applied ${rec.id} — Warning duplicate ID(s): ${[...dups].join(", ")}`
        : `Applied ${rec.id} to archive (Undo ready).`;
      showToast(`Applied JSON changes to ${rec.id}`);
    } else {
      archive = normalizeArchive(parsed);
      if (!archive.records.some(r => r.id === state.selectedId)) {
        state.selectedId = archive.records[0]?.id || null;
      }
      saveArchive("Archive JSON applied");
      renderAll();
      const dups = getDuplicateIds();
      status.className = dups.size ? "json-status error" : "json-status";
      status.textContent = dups.size
        ? `Applied (${archive.records.length} records) — Duplicate ID(s): ${[...dups].join(", ")}`
        : `Applied full archive (${archive.records.length} records, Undo ready).`;
      showToast(`Updated archive (${archive.records.length} records)`);
    }
  }

  /* Import / Export */
  function exportJsonFile() {
    const blob = new Blob([JSON.stringify(archive, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `stark-archive-${new Date().toISOString().slice(0, 10)}.json`;
    a.click();
    URL.revokeObjectURL(url);
    showToast("Exported JSON archive");
  }

  function exportHtmlFile() {
    const safeJson = JSON.stringify(archive, null, 2).replace(/<\/script/gi, "<\\/script");
    const clone = document.documentElement.cloneNode(true);
    const embedded = clone.querySelector("#embeddedArchiveData");
    if (embedded) embedded.textContent = "\n" + safeJson + "\n";
    // Strip transient modal/toast open states from exported snapshot
    clone.querySelector("#dossierModal")?.classList.remove("open");
    clone.querySelector("#lockModal")?.classList.remove("open");
    clone.querySelector("#toast")?.classList.remove("show");
    const html = "<!DOCTYPE html>\n" + clone.outerHTML;
    const blob = new Blob([html], { type: "text/html;charset=utf-8" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `stark-archive-hud-${new Date().toISOString().slice(0, 10)}.html`;
    a.click();
    URL.revokeObjectURL(url);
    showToast("Exported self-contained HTML snapshot");
  }

  function importJsonFile(file) {
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const parsed = JSON.parse(String(reader.result || ""));
        pushUndoSnapshot("Import JSON file");
        archive = normalizeArchive(parsed);
        state.selectedId = archive.records[0]?.id || null;
        saveArchive("Imported JSON");
        renderAll();
        const dups = getDuplicateIds();
        showToast(dups.size
          ? `Imported ${archive.records.length} dossiers — Duplicate ID warning!`
          : `Imported ${archive.records.length} dossiers (Undo ready)`);
      } catch (err) {
        showToast("Import failed: invalid JSON file");
      }
    };
    reader.readAsText(file);
  }

  /* Local Redacted Lock Modal */
  let pendingUnlockCb = null;
  let settingNewPass = false;

  function openLockModal(onSuccess = null) {
    pendingUnlockCb = onSuccess;
    settingNewPass = false;
    $("lockModalTitle").textContent = "CLEARANCE LOCK // LOCAL JOURNAL";
    $("lockSubmitBtn").textContent = "Unlock";
    $("lockPassInput").value = "";
    $("lockError").textContent = "";
    $("lockModal").classList.add("open");
    setTimeout(() => $("lockPassInput").focus(), 40);
  }

  function closeLockModal() {
    $("lockModal").classList.remove("open");
    pendingUnlockCb = null;
  }

  function submitLockModal() {
    const val = $("lockPassInput").value;
    if (!val) {
      $("lockError").textContent = "Enter a passphrase.";
      return;
    }
    if (settingNewPass) {
      localStorage.setItem(PASS_KEY, simpleHash(val));
      state.redactedUnlocked = true;
      closeLockModal();
      renderAll();
      showToast("Updated local passphrase & unlocked");
      return;
    }
    if (simpleHash(val) === getStoredPassHash()) {
      state.redactedUnlocked = true;
      const cb = pendingUnlockCb;
      closeLockModal();
      renderAll();
      showToast("Redacted clearance unlocked");
      if (typeof cb === "function") cb();
    } else {
      $("lockError").textContent = "Access denied — passphrase mismatch.";
    }
  }

  /* Event Wiring */
  $("brandHome").addEventListener("click", resetFilters);
  $("resetFiltersBtn").addEventListener("click", resetFilters);

  $("searchInput").addEventListener("input", (e) => {
    state.search = e.target.value;
    $("clearSearchBtn").classList.toggle("visible", !!state.search);
    renderGrid();
  });
  $("clearSearchBtn").addEventListener("click", () => {
    state.search = "";
    $("searchInput").value = "";
    $("clearSearchBtn").classList.remove("visible");
    renderGrid();
  });

  $("sortSelect").addEventListener("change", (e) => { state.sortBy = e.target.value; renderGrid(); });
  $("sortDirBtn").addEventListener("click", () => {
    state.sortDir = state.sortDir === "desc" ? "asc" : "desc";
    $("sortDirBtn").textContent = state.sortDir.toUpperCase();
    renderGrid();
  });

  ["filterArc", "filterFriction", "filterVolatility", "filterClearance", "filterReadiness", "filterLucidity", "filterMode"].forEach(id => {
    $(id).addEventListener("change", (e) => {
      state[id] = e.target.value;
      renderGrid();
    });
  });

  $("newRecordBtn").addEventListener("click", () => openDossierModal(null, true));
  $("undoBtn").addEventListener("click", undoLastChange);
  $("jsonUndoBtn").addEventListener("click", undoLastChange);
  $("exportBtn").addEventListener("click", exportJsonFile);
  $("exportHtmlBtn").addEventListener("click", exportHtmlFile);
  $("dupFixInspectBtn").addEventListener("click", () => {
    state.jsonTab = "archive";
    document.querySelectorAll(".json-tab").forEach(t => t.classList.toggle("active", t.dataset.jsonTab === "archive"));
    setJsonPanelOpen(true);
  });
  $("importBtn").addEventListener("click", () => $("importFileInput").click());
  $("importFileInput").addEventListener("change", (e) => {
    importJsonFile(e.target.files?.[0]);
    e.target.value = "";
  });

  $("jsonToggleBtn").addEventListener("click", () => setJsonPanelOpen(!state.jsonOpen));
  $("jsonCloseBtn").addEventListener("click", () => setJsonPanelOpen(false));
  document.querySelectorAll(".json-tab").forEach(tab => {
    tab.addEventListener("click", () => {
      document.querySelectorAll(".json-tab").forEach(t => t.classList.remove("active"));
      tab.classList.add("active");
      state.jsonTab = tab.dataset.jsonTab;
      syncJsonEditor();
    });
  });
  $("jsonApplyBtn").addEventListener("click", applyJsonEditor);
  $("jsonFormatBtn").addEventListener("click", () => {
    try {
      const obj = JSON.parse($("jsonEditor").value);
      $("jsonEditor").value = JSON.stringify(obj, null, 2);
      $("jsonStatus").className = "json-status";
      $("jsonStatus").textContent = "Formatted JSON.";
    } catch (err) {
      $("jsonStatus").className = "json-status error";
      $("jsonStatus").textContent = "Format failed: " + err.message;
    }
  });
  $("jsonCopyBtn").addEventListener("click", async () => {
    try {
      await navigator.clipboard.writeText($("jsonEditor").value);
      showToast("Copied JSON to clipboard");
    } catch (_) {
      $("jsonEditor").select();
      showToast("Selected JSON — press Ctrl/Cmd+C");
    }
  });
  $("jsonResetSampleBtn").addEventListener("click", () => {
    pushUndoSnapshot("Reset sample archive");
    archive = createSampleArchive();
    state.selectedId = archive.records[0]?.id || null;
    saveArchive("Sample restored");
    renderAll();
    showToast("Restored sample Stark archive (Undo ready)");
  });

  $("modalCloseBtn").addEventListener("click", closeDossierModal);
  $("modalCancelBtn").addEventListener("click", closeDossierModal);
  $("modalSaveBtn").addEventListener("click", commitModalDraft);
  $("modalInspectJsonBtn").addEventListener("click", () => {
    if (editingDraft?.id) state.selectedId = editingDraft.id;
    state.jsonTab = "record";
    document.querySelectorAll(".json-tab").forEach(t => t.classList.toggle("active", t.dataset.jsonTab === "record"));
    closeDossierModal();
    setJsonPanelOpen(true);
  });
  $("modalDeleteBtn").addEventListener("click", () => {
    const id = $("dossierModal").dataset.origId;
    pushUndoSnapshot(`delete ${id}`);
    archive.records = archive.records.filter(r => r.id !== id);
    if (state.selectedId === id) state.selectedId = archive.records[0]?.id || null;
    saveArchive("Record deleted");
    closeDossierModal();
    renderAll();
    showToast(`Deleted ${id} (Undo ready)`);
  });
  $("modalDuplicateBtn").addEventListener("click", () => {
    if (!editingDraft) return;
    pushUndoSnapshot(`duplicate ${editingDraft.id}`);
    const copy = normalizeRecord(JSON.parse(JSON.stringify(editingDraft)));
    copy.id = `REC-${String(archive.records.length + 1).padStart(3, "0")}`;
    copy.title = `${copy.title} (Copy)`;
    copy.updatedAt = new Date().toISOString();
    archive.records.unshift(copy);
    state.selectedId = copy.id;
    saveArchive("Duplicated");
    closeDossierModal();
    renderAll();
    showToast(`Duplicated as ${copy.id}`);
  });

  $("lockToggleBtn").addEventListener("click", () => {
    if (state.redactedUnlocked) {
      state.redactedUnlocked = false;
      renderAll();
      showToast("Redacted dossiers locked");
    } else {
      openLockModal();
    }
  });
  $("lockCancelBtn").addEventListener("click", closeLockModal);
  $("lockSubmitBtn").addEventListener("click", submitLockModal);
  $("lockPassInput").addEventListener("keydown", (e) => { if (e.key === "Enter") submitLockModal(); });
  $("lockChangeBtn").addEventListener("click", () => {
    settingNewPass = true;
    $("lockModalTitle").textContent = "SET NEW LOCAL PASSPHRASE";
    $("lockSubmitBtn").textContent = "Save & Unlock";
    $("lockPassInput").value = "";
    $("lockError").textContent = "";
    $("lockPassInput").focus();
  });

  function closeDeleteAllModal() {
    $("deleteAllModal").classList.remove("open");
  }
  $("deleteAllBtn").addEventListener("click", () => {
    const count = archive.records.length;
    if (!count) return;
    $("deleteAllMessage").textContent = `This will remove all ${count} dossier${count === 1 ? "" : "s"} from your current offline archive.`;
    $("deleteAllModal").classList.add("open");
  });
  $("deleteAllCancelBtn").addEventListener("click", closeDeleteAllModal);
  $("deleteAllExportBtn").addEventListener("click", () => {
    exportJsonFile();
  });
  $("deleteAllConfirmBtn").addEventListener("click", () => {
    const count = archive.records.length;
    pushUndoSnapshot(`Delete all (${count} dossiers)`);
    archive.records = [];
    state.selectedId = null;
    saveArchive("Archive cleared");
    closeDeleteAllModal();
    renderAll();
    showToast(`Deleted all ${count} dossiers (Undo ready)`);
  });

  // Escape closes modals
  document.addEventListener("keydown", (e) => {
    if (e.key === "Escape") {
      if ($("deleteAllModal").classList.contains("open")) closeDeleteAllModal();
      else if ($("lockModal").classList.contains("open")) closeLockModal();
      else if ($("dossierModal").classList.contains("open")) closeDossierModal();
    }
  });

  // Backdrop click closes modals
  $("dossierModal").addEventListener("click", (e) => { if (e.target === $("dossierModal")) closeDossierModal(); });
  $("lockModal").addEventListener("click", (e) => { if (e.target === $("lockModal")) closeLockModal(); });
  $("deleteAllModal").addEventListener("click", (e) => { if (e.target === $("deleteAllModal")) closeDeleteAllModal(); });

  // Initial render
  renderAll();
})();
</script>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon="{&quot;version&quot;:&quot;2024.11.0&quot;,&quot;token&quot;:&quot;cfc72c1caf814a9d8302b0d10de23da9&quot;,&quot;r&quot;:1,&quot;spa&quot;:2}" crossorigin="anonymous"></script>


</body></html>
