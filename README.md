<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anil Kumar | Cloud &amp; Big Data Engineer — OLTP to Databricks Lakehouse</title>
  <meta name="description" content="Data Engineering portfolio of Anil Kumar specializing in OLTP-to-Databricks Lakehouse pipelines, Delta Lake, PySpark, AWS DMS/S3, and Redshift-to-Databricks modernization." />

  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />

  <style>
    /* ==========================================================================
       DESIGN TOKENS & THEME VARIABLES
       ========================================================================== */
    :root {
      --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;

      /* Accent Palette */
      --accent-cyan: #06b6d4;
      --accent-cyan-soft: rgba(6, 182, 212, 0.14);
      --accent-cyan-glow: rgba(6, 182, 212, 0.35);
      --accent-amber: #f97316;
      --accent-amber-soft: rgba(249, 115, 22, 0.14);
      --accent-emerald: #10b981;
      --accent-emerald-soft: rgba(16, 185, 129, 0.15);
      --accent-indigo: #6366f1;
      --accent-indigo-soft: rgba(99, 102, 241, 0.15);

      /* Layout */
      --max-w: 1200px;
      --radius-sm: 8px;
      --radius-md: 14px;
      --radius-lg: 20px;
      --transition: 0.25s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* Dark Theme (Default) */
    [data-theme="dark"] {
      --bg-primary: #090f1e;
      --bg-secondary: #0f172a;
      --bg-card: rgba(15, 23, 42, 0.76);
      --bg-card-solid: #111c33;
      --bg-elevated: rgba(30, 41, 59, 0.65);
      --bg-code: #070c18;
      --border-subtle: rgba(148, 163, 184, 0.14);
      --border-strong: rgba(148, 163, 184, 0.26);
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;
      --dot-color: rgba(148, 163, 184, 0.11);
      --nav-bg: rgba(9, 15, 30, 0.82);
      --shadow-card: 0 12px 32px -12px rgba(0, 0, 0, 0.55);
      --chart-grid: rgba(148, 163, 184, 0.14);
      --chart-text: #94a3b8;
    }

    /* Light Theme */
    [data-theme="light"] {
      --bg-primary: #f8fafc;
      --bg-secondary: #f1f5f9;
      --bg-card: rgba(255, 255, 255, 0.9);
      --bg-card-solid: #ffffff;
      --bg-elevated: rgba(241, 245, 249, 0.92);
      --bg-code: #0f172a;
      --border-subtle: rgba(15, 23, 42, 0.09);
      --border-strong: rgba(15, 23, 42, 0.18);
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;
      --dot-color: rgba(15, 23, 42, 0.08);
      --nav-bg: rgba(248, 250, 252, 0.86);
      --shadow-card: 0 12px 30px -14px rgba(15, 23, 42, 0.12);
      --chart-grid: rgba(15, 23, 42, 0.1);
      --chart-text: #475569;
    }

    /* ==========================================================================
       BASE RESET & GLOBAL STYLES
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      font-size: 16px;
    }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-primary);
      color: var(--text-primary);
      line-height: 1.6;
      overflow-x: hidden;
      transition: background-color 0.3s ease, color 0.3s ease;
      background-image: radial-gradient(var(--dot-color) 1px, transparent 1px);
      background-size: 26px 26px;
    }

    a { color: inherit; text-decoration: none; }
    button { font-family: inherit; cursor: pointer; border: none; background: none; color: inherit; }

    .container {
      width: 100%;
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    .mono { font-family: var(--font-mono); }

    .ambient-glow {
      position: fixed;
      top: -180px;
      left: 50%;
      transform: translateX(-50%);
      width: 860px;
      height: 440px;
      background: radial-gradient(ellipse at center, rgba(6, 182, 212, 0.14) 0%, rgba(249, 115, 22, 0.07) 45%, transparent 72%);
      pointer-events: none;
      z-index: -1;
    }

    /* ==========================================================================
       NAVIGATION BAR
       ========================================================================== */
    .navbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--nav-bg);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 70px;
      gap: 1rem;
    }

    .brand { display: flex; align-items: baseline; gap: 0.65rem; }
    .brand-logo { font-size: 1.45rem; font-weight: 800; letter-spacing: -0.04em; }
    .brand-logo span { color: var(--accent-cyan); }
    .brand-sub {
      font-family: var(--font-mono);
      font-size: 0.68rem;
      font-weight: 600;
      letter-spacing: 0.14em;
      color: var(--text-muted);
      text-transform: uppercase;
      border-left: 1px solid var(--border-strong);
      padding-left: 0.65rem;
    }

    .nav-links { display: flex; align-items: center; gap: 1.5rem; }
    .nav-links a {
      font-size: 0.88rem;
      font-weight: 500;
      color: var(--text-secondary);
      transition: color var(--transition);
    }
    .nav-links a:hover { color: var(--text-primary); }

    .nav-actions { display: flex; align-items: center; gap: 0.7rem; }

    .icon-btn {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      border: 1px solid var(--border-subtle);
      background: var(--bg-card);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      color: var(--text-secondary);
      transition: all var(--transition);
    }
    .icon-btn:hover { border-color: var(--accent-cyan); color: var(--accent-cyan); }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.62rem 1.15rem;
      border-radius: 10px;
      font-size: 0.88rem;
      font-weight: 600;
      transition: all var(--transition);
      white-space: nowrap;
    }
    .btn-primary {
      background: linear-gradient(135deg, var(--accent-cyan), #0284c7);
      color: #ffffff;
      box-shadow: 0 6px 20px -6px var(--accent-cyan-glow);
    }
    .btn-primary:hover { transform: translateY(-1px); filter: brightness(1.06); }
    .btn-secondary {
      background: var(--bg-card);
      border: 1px solid var(--border-strong);
      color: var(--text-primary);
    }
    .btn-secondary:hover { border-color: var(--accent-cyan); color: var(--accent-cyan); transform: translateY(-1px); }
    .btn-amber {
      background: linear-gradient(135deg, var(--accent-amber), #ea580c);
      color: #ffffff;
      box-shadow: 0 6px 20px -6px rgba(249, 115, 22, 0.4);
    }
    .btn-amber:hover { transform: translateY(-1px); filter: brightness(1.06); }

    .mobile-toggle { display: none; }
    .mobile-menu {
      display: none;
      flex-direction: column;
      gap: 0.4rem;
      padding: 1rem 1.25rem 1.25rem;
      border-top: 1px solid var(--border-subtle);
      background: var(--bg-secondary);
    }
    .mobile-menu.open { display: flex; }
    .mobile-menu a { padding: 0.65rem 0.75rem; border-radius: 8px; font-weight: 500; color: var(--text-secondary); }
    .mobile-menu a:hover { background: var(--bg-elevated); color: var(--text-primary); }

    /* ==========================================================================
       SECTIONS & CARDS
       ========================================================================== */
    section { padding: 4.75rem 0; }

    .section-header { margin-bottom: 2.25rem; max-width: 760px; }
    .section-eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-family: var(--font-mono);
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent-cyan);
      margin-bottom: 0.6rem;
    }
    .section-title {
      font-size: clamp(1.75rem, 3vw, 2.35rem);
      font-weight: 800;
      letter-spacing: -0.03em;
      line-height: 1.2;
      margin-bottom: 0.7rem;
    }
    .section-desc { color: var(--text-secondary); font-size: 1rem; }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      box-shadow: var(--shadow-card);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      transition: border-color var(--transition), transform var(--transition);
    }

    /* ==========================================================================
       HERO SECTION
       ========================================================================== */
    .hero { padding: 4.25rem 0 3.75rem; }
    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 2.75rem;
      align-items: center;
    }

    .role-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.55rem;
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      background: var(--accent-cyan-soft);
      border: 1px solid rgba(6, 182, 212, 0.28);
      color: var(--accent-cyan);
      font-family: var(--font-mono);
      font-size: 0.76rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-emerald);
      animation: pulse 2s infinite;
    }
    @keyframes pulse {
      0% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.65); }
      70% { box-shadow: 0 0 0 8px rgba(16, 185, 129, 0); }
      100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0); }
    }

    .hero-title {
      font-size: clamp(2.15rem, 4.2vw, 3.35rem);
      font-weight: 800;
      letter-spacing: -0.035em;
      line-height: 1.1;
      margin-bottom: 1.2rem;
    }
    .hero-title .gradient-text {
      background: linear-gradient(120deg, var(--accent-cyan) 0%, #38bdf8 48%, var(--accent-amber) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-bio { font-size: 1.04rem; color: var(--text-secondary); max-width: 590px; margin-bottom: 1.75rem; }
    .hero-ctas { display: flex; flex-wrap: wrap; gap: 0.8rem; margin-bottom: 1.85rem; }
    .stack-pills { display: flex; flex-wrap: wrap; gap: 0.5rem; }
    .pill {
      font-family: var(--font-mono);
      font-size: 0.74rem;
      font-weight: 500;
      padding: 0.34rem 0.72rem;
      border-radius: 8px;
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
    }

    /* Monitor Card */
    .monitor-card {
      background: #070d1c;
      color: #e2e8f0;
      border: 1px solid rgba(56, 189, 248, 0.24);
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: 0 24px 55px -18px rgba(0, 0, 0, 0.65);
    }
    .monitor-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.85rem 1.15rem;
      background: rgba(15, 23, 42, 0.92);
      border-bottom: 1px solid rgba(148, 163, 184, 0.14);
    }
    .window-dots { display: flex; gap: 0.42rem; }
    .window-dots span { width: 10px; height: 10px; border-radius: 50%; }
    .dot-r { background: #ef4444; }
    .dot-y { background: #f59e0b; }
    .dot-g { background: #10b981; }
    .monitor-title { font-family: var(--font-mono); font-size: 0.74rem; color: #94a3b8; }
    .monitor-status {
      display: inline-flex; align-items: center; gap: 0.4rem;
      font-family: var(--font-mono); font-size: 0.7rem; color: #34d399;
      background: rgba(16, 185, 129, 0.14); padding: 0.2rem 0.55rem; border-radius: 999px;
    }
    .monitor-body { padding: 1.2rem; display: flex; flex-direction: column; gap: 0.8rem; }
    .monitor-row {
      display: flex; align-items: center; justify-content: space-between; gap: 0.75rem;
      padding: 0.7rem 0.9rem; border-radius: 10px;
      background: rgba(30, 41, 59, 0.48); border: 1px solid rgba(148, 163, 184, 0.1);
    }
    .monitor-label { font-family: var(--font-mono); font-size: 0.76rem; color: #94a3b8; }
    .monitor-val { font-family: var(--font-mono); font-size: 0.76rem; font-weight: 600; }
    .val-green { color: #34d399; }
    .val-cyan { color: #38bdf8; }
    .val-amber { color: #fb923c; }
    .monitor-footer {
      padding: 0.72rem 0.9rem; border-radius: 10px;
      background: rgba(6, 182, 212, 0.08); border: 1px dashed rgba(6, 182, 212, 0.28);
      font-family: var(--font-mono); font-size: 0.72rem; color: #7dd3fc;
      display: flex; justify-content: space-between; align-items: center;
    }

    /* ==========================================================================
       INTERACTIVE ARCHITECTURE PIPELINE + OLTP VS DATABRICKS COMPARISON
       ========================================================================== */
    .pipeline-controls {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
      gap: 1rem; margin-bottom: 1.35rem;
    }
    .pipeline-hint { font-size: 0.88rem; color: var(--text-secondary); display: inline-flex; align-items: center; gap: 0.45rem; }

    .pipeline-track {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 0.8rem;
      margin-bottom: 1.35rem;
    }

    .pipe-node {
      padding: 1.05rem 0.85rem;
      border-radius: var(--radius-md);
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      text-align: left;
      transition: all var(--transition);
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
    }
    .pipe-node:hover { border-color: var(--accent-cyan); transform: translateY(-3px); }
    .pipe-node.active {
      border-color: var(--accent-cyan);
      background: linear-gradient(180deg, var(--accent-cyan-soft), var(--bg-card));
      box-shadow: 0 0 0 1px var(--accent-cyan), 0 12px 28px -12px var(--accent-cyan-glow);
    }
    .pipe-node.running {
      border-color: var(--accent-amber);
      box-shadow: 0 0 0 1px var(--accent-amber), 0 0 24px -4px rgba(249, 115, 22, 0.45);
      transform: translateY(-3px);
    }
    .pipe-node.completed { border-color: var(--accent-emerald); }

    .pipe-step-num {
      font-family: var(--font-mono); font-size: 0.66rem; font-weight: 600; color: var(--text-muted);
      display: flex; justify-content: space-between; align-items: center;
    }
    .pipe-icon {
      width: 34px; height: 34px; border-radius: 9px;
      background: var(--bg-elevated); border: 1px solid var(--border-subtle);
      display: inline-flex; align-items: center; justify-content: center; color: var(--accent-cyan);
    }
    .pipe-node.running .pipe-icon { color: var(--accent-amber); background: var(--accent-amber-soft); }
    .pipe-node.completed .pipe-icon { color: var(--accent-emerald); background: var(--accent-emerald-soft); }
    .pipe-name { font-size: 0.88rem; font-weight: 700; line-height: 1.25; }
    .pipe-sub { font-family: var(--font-mono); font-size: 0.68rem; color: var(--text-secondary); line-height: 1.35; }

    .flow-bar-wrap { height: 4px; width: 100%; background: var(--border-subtle); border-radius: 999px; overflow: hidden; margin-bottom: 1.35rem; }
    .flow-bar-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--accent-cyan), var(--accent-amber), var(--accent-emerald)); transition: width 0.45s ease; }

    .arch-bottom-grid {
      display: grid;
      grid-template-columns: 1.35fr 0.65fr;
      gap: 1.25rem;
      margin-bottom: 2rem;
    }

    .inspector-card { padding: 1.45rem; }
    .inspector-head {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
      gap: 0.75rem; margin-bottom: 1rem; padding-bottom: 0.8rem; border-bottom: 1px solid var(--border-subtle);
    }
    .inspector-title { font-size: 1.1rem; font-weight: 700; }
    .inspector-badge {
      font-family: var(--font-mono); font-size: 0.7rem; padding: 0.24rem 0.65rem;
      border-radius: 999px; background: var(--accent-cyan-soft); color: var(--accent-cyan); font-weight: 600;
    }
    .inspector-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1rem; }
    .inspector-item h4 {
      font-family: var(--font-mono); font-size: 0.7rem; text-transform: uppercase;
      letter-spacing: 0.08em; color: var(--text-muted); margin-bottom: 0.3rem;
    }
    .inspector-item p { font-size: 0.86rem; color: var(--text-secondary); }

    .log-panel {
      background: #070d1c; color: #cbd5e1; border: 1px solid rgba(148, 163, 184, 0.16);
      border-radius: var(--radius-md); padding: 1.1rem; display: flex; flex-direction: column; min-height: 230px;
    }
    .log-header {
      display: flex; align-items: center; justify-content: space-between;
      font-family: var(--font-mono); font-size: 0.72rem; color: #94a3b8;
      padding-bottom: 0.6rem; margin-bottom: 0.6rem; border-bottom: 1px solid rgba(148, 163, 184, 0.14);
    }
    .log-body {
      font-family: var(--font-mono); font-size: 0.72rem; line-height: 1.65;
      overflow-y: auto; max-height: 195px; display: flex; flex-direction: column; gap: 0.35rem;
    }
    .log-line .ts { color: #64748b; }
    .log-line .ok { color: #34d399; }
    .log-line .info { color: #38bdf8; }
    .log-line .warn { color: #fb923c; }

    /* OLTP vs Databricks Comparison Card */
    .comparison-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.25rem;
    }
    .comp-card { padding: 1.5rem; }
    .comp-header {
      display: flex; align-items: center; justify-content: space-between; gap: 0.75rem;
      margin-bottom: 1rem; padding-bottom: 0.75rem; border-bottom: 1px solid var(--border-subtle);
    }
    .comp-header h3 { font-size: 1.05rem; font-weight: 700; }
    .comp-pill {
      font-family: var(--font-mono); font-size: 0.68rem; font-weight: 600;
      padding: 0.22rem 0.6rem; border-radius: 999px;
    }
    .comp-pill-oltp { background: var(--accent-indigo-soft); color: #818cf8; }
    .comp-pill-dbx { background: var(--accent-amber-soft); color: var(--accent-amber); }

    .comp-list { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }
    .comp-list li { font-size: 0.88rem; color: var(--text-secondary); padding-left: 1.1rem; position: relative; }
    .comp-list li::before {
      content: ""; position: absolute; left: 0; top: 0.55rem;
      width: 6px; height: 6px; border-radius: 50%; background: var(--accent-cyan);
    }
    .comp-list.amber li::before { background: var(--accent-amber); }

    .modernization-banner {
      margin-top: 1.25rem;
      padding: 1.15rem 1.4rem;
      border-radius: var(--radius-md);
      background: linear-gradient(90deg, var(--accent-amber-soft), var(--accent-cyan-soft));
      border: 1px solid rgba(249, 115, 22, 0.28);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }
    .modernization-banner strong { color: var(--text-primary); }
    .modernization-banner p { font-size: 0.88rem; color: var(--text-secondary); max-width: 820px; }

    /* ==========================================================================
       DEDICATED REPORTING DASHBOARD (3 VISIBLE INTERACTIVE GRAPHS)
       ============================
