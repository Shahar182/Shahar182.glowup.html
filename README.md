# Shahar182.glowup.html

<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Glow-Up RPG ✨ המסע הזוהר שלך</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;500;700;800;900&family=Silkscreen:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #fff0f6 0%, #ffe3ee 50%, #fff7fa 100%);
      --card-bg: #fffdfd;
      --cream: #fff9f5;
      --pink-pastel: #ffd6e7;
      --pink-soft: #ffb3d1;
      --pink-bubble: #ff6ea9;
      --pink-deep: #e04687;
      --berry: #7d2852;
      --text-main: #4a2436;
      --text-muted: #8b5c72;
      --border-pixel: #f29ec0;
      --border-dark: #c96490;
      --gold: #f5b324;
      --shadow-pixel: 0 4px 0 #f4b7cf, 0 8px 20px rgba(224, 70, 135, 0.12);
      --radius-lg: 20px;
      --radius-md: 14px;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      font-family: 'Heebo', system-ui, -apple-system, sans-serif;
      background: var(--bg-gradient);
      background-attachment: fixed;
      color: var(--text-main);
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    /* Subtle pixel polka dots background */
    body::before {
      content: "";
      position: fixed;
      inset: 0;
      background-image: radial-gradient(#ff9ec6 1.2px, transparent 1.2px);
      background-size: 24px 24px;
      opacity: 0.25;
      pointer-events: none;
      z-index: 0;
    }

    .pixel-font {
      font-family: 'Silkscreen', 'Heebo', monospace;
    }

    /* Confetti canvas overlay */
    #confettiCanvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 9999;
    }

    .app-container {
      position: relative;
      z-index: 1;
      max-width: 1200px;
      margin: 0 auto;
      padding: 16px;
      padding-bottom: 48px;
    }

    /* Pixel-styled Cards */
    .pixel-card {
      background: var(--card-bg);
      border: 3px solid var(--border-pixel);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-pixel);
      position: relative;
    }

    /* Header */
    .top-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 20px;
      margin-bottom: 18px;
      background: linear-gradient(180deg, #ffffff 0%, #fff2f8 100%);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-icon {
      width: 46px;
      height: 46px;
      border-radius: 14px;
      background: linear-gradient(135deg, #ff85b8, #ff5498);
      border: 3px solid #fff;
      box-shadow: 0 3px 0 #d6407f;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      animation: floatGentle 3s ease-in-out infinite;
    }

    @keyframes floatGentle {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-4px); }
    }

    .brand h1 {
      margin: 0;
      font-size: 1.45rem;
      font-weight: 900;
      color: var(--pink-deep);
      letter-spacing: -0.3px;
    }

    .brand-sub {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .header-badges {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .hud-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 7px 13px;
      border-radius: 999px;
      background: #fff0f6;
      border: 2px solid #f7a6c8;
      box-shadow: 0 2px 0 #f2b4cd;
      font-weight: 700;
      font-size: 0.9rem;
      color: var(--berry);
    }

    .hud-pill.coins {
      background: #fff9e6;
      border-color: #f6cf67;
      box-shadow: 0 2px 0 #e6b843;
      color: #8a5b00;
    }

    .hud-pill.streak {
      background: #fff1ec;
      border-color: #ff9c82;
      box-shadow: 0 2px 0 #ec7f63;
      color: #9e3117;
    }

    .icon-btn {
      cursor: pointer;
      border: 2px solid var(--border-pixel);
      background: #fff;
      color: var(--berry);
      border-radius: 12px;
      padding: 7px 11px;
      font-size: 1rem;
      font-family: inherit;
      font-weight: 700;
      box-shadow: 0 3px 0 #f2b4cd;
      transition: transform 0.1s, box-shadow 0.1s;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .icon-btn:active {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #f2b4cd;
    }

    .btn-pink {
      cursor: pointer;
      border: 2px solid #d94684;
      background: linear-gradient(180deg, #ff88b9 0%, #ff5c9e 100%);
      color: #fff;
      border-radius: 14px;
      padding: 9px 16px;
      font-family: inherit;
      font-weight: 800;
      font-size: 0.92rem;
      box-shadow: 0 3px 0 #c93774;
      transition: transform 0.1s, filter 0.15s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn-pink:hover {
      filter: brightness(1.04);
    }

    .btn-pink:active {
      transform: translateY(2px);
      box-shadow: 0 1px 0 #c93774;
    }

    .btn-soft {
      cursor: pointer;
      border: 2px solid var(--border-pixel);
      background: #fff3f8;
      color: var(--berry);
      border-radius: 12px;
      padding: 8px 14px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.88rem;
      box-shadow: 0 2px 0 #f2b4cd;
      transition: transform 0.1s;
    }

    .btn-soft:active {
      transform: translateY(2px);
    }

    /* Quote Banner */
    .quote-banner {
      padding: 10px 18px;
      margin-bottom: 18px;
      background: linear-gradient(90deg, #fff5fa, #ffe9f3, #fff5fa);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      text-align: center;
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--berry);
    }

    /* Main Grid */
    .main-grid {
      display: grid;
      grid-template-columns: 380px 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 940px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    /* Avatar Stage */
    .avatar-card {
      padding: 18px;
      text-align: center;
    }

    .stage-wrapper {
      position: relative;
      background: #ffe8f2;
      border: 3px solid #f4a4c4;
      border-radius: 18px;
      padding: 10px;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      box-shadow: inset 0 4px 12px rgba(201, 100, 144, 0.15);
    }

    #avatarCanvas {
      width: 100%;
      max-width: 280px;
      height: auto;
      aspect-ratio: 80 / 88;
      image-rendering: pixelated;
      image-rendering: crisp-edges;
      border-radius: 12px;
      display: block;
    }

    .level-title-badge {
      display: inline-block;
      margin-top: 12px;
      padding: 4px 14px;
      border-radius: 999px;
      background: linear-gradient(90deg, #ffd6e7, #ffeaf3);
      border: 2px solid #f59ec1;
      font-weight: 800;
      font-size: 0.9rem;
      color: var(--pink-deep);
    }

    .xp-container {
      margin-top: 12px;
      text-align: right;
    }

    .xp-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.83rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 5px;
    }

    .pixel-progress-track {
      height: 16px;
      background: #ffe5f0;
      border: 2px solid #e89bb9;
      border-radius: 999px;
      overflow: hidden;
      padding: 2px;
    }

    .pixel-progress-fill {
      height: 100%;
      border-radius: 999px;
      background: linear-gradient(90deg, #ff8ac0, #ff4f97);
      transition: width 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
      position: relative;
    }

    .pixel-progress-fill::after {
      content: "";
      position: absolute;
      top: 2px;
      left: 6px;
      right: 6px;
      height: 3px;
      background: rgba(255, 255, 255, 0.45);
      border-radius: 999px;
    }

    .avatar-quick-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 14px;
    }

    /* Toast bubble over avatar */
    .avatar-toast {
      position: absolute;
      top: 12px;
      left: 50%;
      transform: translateX(-50%) translateY(-10px);
      background: rgba(255, 255, 255, 0.96);
      border: 2px solid var(--pink-bubble);
      color: var(--pink-deep);
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 800;
      white-space: nowrap;
      opacity: 0;
      pointer-events: none;
      transition: all 0.3s ease;
      box-shadow: 0 4px 10px rgba(255, 110, 169, 0.25);
      z-index: 5;
    }

    .avatar-toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* Stats Card */
    .stats-card {
      padding: 18px;
      margin-top: 18px;
    }

    .section-title {
      margin: 0 0 14px 0;
      font-size: 1.1rem;
      font-weight: 800;
      color: var(--berry);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .stat-row {
      margin-bottom: 11px;
    }

    .stat-row:last-child {
      margin-bottom: 0;
    }

    .stat-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.86rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .stat-track {
      height: 12px;
      background: #fff0f6;
      border: 2px solid #f0b5cc;
      border-radius: 999px;
      overflow: hidden;
    }

    .stat-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.4s ease;
    }

    /* Right Panel Navigation Tabs */
    .nav-tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 16px;
      flex-wrap: wrap;
    }

    .tab-btn {
      flex: 1;
      min-width: 120px;
      cursor: pointer;
      padding: 11px 14px;
      border-radius: 16px;
      border: 3px solid var(--border-pixel);
      background: #fff5fa;
      color: var(--text-muted);
      font-family: inherit;
      font-weight: 800;
      font-size: 0.95rem;
      box-shadow: 0 3px 0 #f2b4cd;
      transition: all 0.15s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
    }

    .tab-btn.active {
      background: linear-gradient(180deg, #ff87b9 0%, #ff5e9f 100%);
      border-color: #d6407f;
      color: #fff;
      box-shadow: 0 3px 0 #b82c68;
    }

    .tab-content {
      display: none;
    }

    .tab-content.active {
      display: block;
    }

    /* Daily Goal & Journal Card */
    .daily-goal-box {
      padding: 16px 18px;
      margin-bottom: 16px;
      background: linear-gradient(180deg, #fff 0%, #fff6fa 100%);
    }

    .daily-goal-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 8px;
      font-weight: 800;
      font-size: 0.95rem;
    }

    /* Category Filters */
    .filter-pills {
      display: flex;
      gap: 7px;
      overflow-x: auto;
      padding-bottom: 6px;
      margin-bottom: 12px;
      scrollbar-width: thin;
    }

    .filter-pill {
      cursor: pointer;
      white-space: nowrap;
      padding: 6px 12px;
      border-radius: 999px;
      border: 2px solid #f4b7cf;
      background: #fff;
      color: var(--text-muted);
      font-family: inherit;
      font-weight: 700;
      font-size: 0.83rem;
      transition: all 0.15s;
    }

    .filter-pill.active {
      background: var(--pink-bubble);
      border-color: var(--pink-deep);
      color: #fff;
    }

    /* Quest List */
    .quests-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      gap: 10px;
      flex-wrap: wrap;
    }

    .quest-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .quest-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      background: #fff;
      border: 2px solid #f6bed4;
      border-radius: 16px;
      box-shadow: 0 3px 0 #fae0eb;
      transition: transform 0.15s, background 0.2s, opacity 0.2s;
    }

    .quest-item:hover {
      transform: translateY(-1px);
    }

    .quest-item.completed {
      background: #fff6fa;
      border-color: #f8d2e2;
      opacity: 0.78;
    }

    .quest-check {
      width: 28px;
      height: 28px;
      min-width: 28px;
      border-radius: 9px;
      border: 3px solid #eb77a8;
      background: #fff;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      color: #fff;
      transition: all 0.15s;
    }

    .quest-item.completed .quest-check {
      background: linear-gradient(135deg, #ff7eb6, #ff4f97);
      border-color: #d63d7d;
    }

    .quest-info {
      flex: 1;
      min-width: 0;
    }

    .quest-title {
      font-weight: 800;
      font-size: 0.96rem;
      color: var(--text-main);
      margin-bottom: 3px;
      word-break: break-word;
    }

    .quest-item.completed .quest-title {
      text-decoration: line-through;
      color: var(--text-muted);
    }

    .quest-meta {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .cat-tag {
      padding: 2px 8px;
      border-radius: 999px;
      color: #fff;
    }

    .reward-tag {
      padding: 2px 8px;
      border-radius: 999px;
      background: #fff2f8;
      color: var(--pink-deep);
      border: 1px solid #f6c2d7;
    }

    .quest-actions {
      display: flex;
      gap: 4px;
    }

    .mini-btn {
      cursor: pointer;
      background: #fff4f9;
      border: 1.5px solid #f3bfd4;
      color: var(--text-muted);
      width: 30px;
      height: 30px;
      border-radius: 9px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.85rem;
    }

    .mini-btn:hover {
      background: #ffe1ef;
      color: var(--pink-deep);
    }

    /* Journal Box */
    .journal-card {
      padding: 16px 18px;
      margin-top: 16px;
    }

    .journal-input-row {
      display: flex;
      gap: 8px;
      margin-top: 8px;
    }

    .pixel-input {
      width: 100%;
      padding: 10px 14px;
      border-radius: 12px;
      border: 2px solid #f2b4cd;
      background: #fffafd;
      font-family: inherit;
      font-size: 0.94rem;
      color: var(--text-main);
      outline: none;
    }

    .pixel-input:focus {
      border-color: var(--pink-bubble);
      background: #fff;
    }

    /* Shop & Wardrobe Grid */
    .shop-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(175px, 1fr));
      gap: 12px;
    }

    .shop-item {
      background: #fff;
      border: 2.5px solid #f5bfd6;
      border-radius: 16px;
      padding: 12px;
      text-align: center;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 8px;
      box-shadow: 0 3px 0 #f9dbe7;
      transition: transform 0.15s;
    }

    .shop-item.equipped {
      border-color: var(--pink-bubble);
      background: #fff4f9;
      box-shadow: 0 3px 0 #f49ac0;
    }

    .shop-icon {
      font-size: 2rem;
      height: 48px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #fff7fb;
      border-radius: 12px;
      border: 1.5px dashed #f4b7cf;
    }

    .shop-name {
      font-weight: 800;
      font-size: 0.93rem;
      color: var(--berry);
    }

    .shop-desc {
      font-size: 0.78rem;
      color: var(--text-muted);
      line-height: 1.3;
    }

    /* Calendar */
    .calendar-card {
      padding: 18px;
    }

    .cal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 6px;
      text-align: center;
    }

    .cal-weekday {
      font-weight: 800;
      font-size: 0.8rem;
      color: var(--text-muted);
      padding-bottom: 6px;
    }

    .cal-day {
      aspect-ratio: 1;
      border-radius: 12px;
      border: 2px solid #f7d5e4;
      background: #fffafc;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      position: relative;
      transition: transform 0.1s;
    }

    .cal-day:hover {
      transform: scale(1.05);
      border-color: var(--pink-bubble);
    }

    .cal-day.empty {
      border: none;
      background: transparent;
      cursor: default;
    }

    .cal-day.empty:hover {
      transform: none;
    }

    .cal-day.today {
      border-color: var(--pink-deep);
      background: #fff0f6;
    }

    .cal-day.goal-met {
      background: linear-gradient(180deg, #ffe3f0, #ffd1e6);
      border-color: #ff85b8;
    }

    .cal-heart {
      font-size: 0.85rem;
      line-height: 1;
      margin-top: 2px;
    }

    .day-detail-box {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 14px;
      background: #fff5fa;
      border: 2px dashed #f2a9c7;
      font-size: 0.9rem;
    }

    /* Modals */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(94, 34, 62, 0.45);
      backdrop-filter: blur(3px);
      z-index: 1000;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      width: 100%;
      max-width: 450px;
      padding: 22px;
      max-height: 90vh;
      overflow-y: auto;
      animation: popIn 0.2s ease-out;
    }

    @keyframes popIn {
      from { transform: scale(0.92); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .modal-header h3 {
      margin: 0;
      font-size: 1.15rem;
      color: var(--pink-deep);
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-weight: 700;
      font-size: 0.86rem;
      margin-bottom: 5px;
      color: var(--berry);
    }

    .settings-actions {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    /* Level Up Banner Modal */
    .levelup-box {
      text-align: center;
      background: linear-gradient(180deg, #fff 0%, #ffe8f2 100%);
    }

    .levelup-emoji {
      font-size: 3.4rem;
      margin-bottom: 8px;
      animation: floatGentle 1.5s infinite;
    }

    @media (max-width: 520px) {
      .top-header { padding: 12px 14px; }
      .brand h1 { font-size: 1.2rem; }
      .tab-btn { font-size: 0.85rem; padding: 9px 8px; min-width: 95px; }
    }
  </style>
</head>
<body>

<canvas id="confettiCanvas"></canvas>

<div class="app-container">
  <!-- Header -->
  <header class="pixel-card top-header">
    <div class="brand">
      <div class="brand-icon">💖</div>
      <div>
        <h1>Glow-Up RPG ✨</h1>
        <div class="brand-sub">המשחק האישי שלך לזוהר, צמיחה ואהבה עצמית</div>
      </div>
    </div>
    <div class="header-badges">
      <div class="hud-pill">⭐ רמה <span id="hdrLevel" class="pixel-font">1</span></div>
      <div class="hud-pill streak">🔥 רצף: <span id="hdrStreak" class="pixel-font">0</span></div>
      <div class="hud-pill coins">🪙 <span id="hdrCoins" class="pixel-font">0</span></div>
      <button class="icon-btn" id="soundToggleBtn" title="צלילים">🔊</button>
      <button class="icon-btn" id="openSettingsBtn" title="הגדרות וגיבוי">⚙️</button>
    </div>
  </header>

  <!-- Daily Quote -->
  <div class="pixel-card quote-banner">
    <span>✨</span>
    <span id="dailyQuoteText">כל צעד קטן היום בונה את הגרסה הכי זוהרת שלך מחר.</span>
    <span>🌸</span>
  </div>

  <!-- Main Grid -->
  <div class="main-grid">
    <!-- Left / Right-in-RTL Column: Avatar & Stats -->
    <div>
      <section class="pixel-card avatar-card">
        <div class="stage-wrapper">
          <div id="avatarToast" class="avatar-toast">+15 XP ✨</div>
          <canvas id="avatarCanvas" width="80" height="88"></canvas>
        </div>

        <div id="levelTitleBadge" class="level-title-badge">✨ מתחילה זוהרת</div>

        <div class="xp-container">
          <div class="xp-labels">
            <span>התקדמות לרמה הבאה</span>
            <span class="pixel-font" id="xpLabel">0 / 100 XP</span>
          </div>
          <div class="pixel-progress-track">
            <div class="pixel-progress-fill" id="xpBar" style="width: 0%"></div>
          </div>
        </div>

        <div class="avatar-quick-actions">
          <button class="btn-soft" onclick="switchTab('wardrobe')">👗 ארון בגדים</button>
          <button class="btn-soft" onclick="switchTab('shop')">🛍️ חנות הגלואפ</button>
        </div>
      </section>

      <section class="pixel-card stats-card">
        <h2 class="section-title">📊 מדדי הדמות (Stats)</h2>
        <div id="statsContainer"></div>
      </section>
    </div>

    <!-- Second Column: Quests, Wardrobe, Shop, Calendar -->
    <div>
      <div class="nav-tabs">
        <button class="tab-btn active" data-tab="quests" onclick="switchTab('quests')">📝 משימות היום</button>
        <button class="tab-btn" data-tab="wardrobe" onclick="switchTab('wardrobe')">👗 ארון בגדים</button>
        <button class="tab-btn" data-tab="shop" onclick="switchTab('shop')">🛍️ חנות</button>
        <button class="tab-btn" data-tab="calendar" onclick="switchTab('calendar')">📅 לוח שנה</button>
      </div>

      <!-- TAB: QUESTS -->
      <div id="tab-quests" class="tab-content active">
        <div class="pixel-card daily-goal-box">
          <div class="daily-goal-top">
            <span>🩷 יעד הלב היומי (לפחות 3 משימות ביום לשמירה על הרצף):</span>
            <span id="dailyGoalCount" style="color: var(--pink-deep);">0 / 3</span>
          </div>
          <div class="pixel-progress-track">
            <div class="pixel-progress-fill" id="dailyGoalBar" style="width: 0%"></div>
          </div>
        </div>

        <div class="pixel-card" style="padding: 18px;">
          <div class="quests-header">
            <h2 class="section-title" style="margin: 0;">✨ רשימת משימות</h2>
            <button class="btn-pink" onclick="openTaskModal()">+ משימה חדשה</button>
          </div>

          <div class="filter-pills" id="categoryFilters"></div>

          <div class="quest-list" id="questList"></div>
        </div>

        <div class="pixel-card journal-card">
          <h3 class="section-title" style="margin-bottom: 4px;">🌙 הצלחה קטנה של היום</h3>
          <div style="font-size: 0.84rem; color: var(--text-muted);">משפט אחד בערב על משהו טוב שעשית או הצלחת היום:</div>
          <div class="journal-input-row">
            <input type="text" id="dailyWinInput" class="pixel-input" placeholder="לדוגמה: שתיתי 2 ליטר מים ושמרתי על חיוך 🌸" />
            <button class="btn-pink" onclick="saveDailyWin()">שמרי</button>
          </div>
          <div id="dailyWinSavedMsg" style="font-size: 0.8rem; color: var(--pink-deep); margin-top: 6px; font-weight: 700;"></div>
        </div>
      </div>

      <!-- TAB: WARDROBE -->
      <div id="tab-wardrobe" class="tab-content">
        <div class="pixel-card" style="padding: 18px;">
          <h2 class="section-title">👗 ארון הבגדים והאביזרים שלך</h2>
          <p style="font-size: 0.86rem; color: var(--text-muted); margin-top: 0;">בחרי אילו פריטים הדמות שלך תלבש עכשיו. פריטים חדשים נפתחים בחנות או בעליית רמות!</p>
          <div class="filter-pills" id="wardrobeFilters"></div>
          <div class="shop-grid" id="wardrobeGrid"></div>
        </div>
      </div>

      <!-- TAB: SHOP -->
      <div id="tab-shop" class="tab-content">
        <div class="pixel-card" style="padding: 18px;">
          <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:10px;">
            <h2 class="section-title" style="margin:0;">🛍️ חנות הגלואפ</h2>
            <div class="hud-pill coins">היתרה שלך: <span id="shopCoins" class="pixel-font">0</span> 🪙</div>
          </div>
          <p style="font-size: 0.86rem; color: var(--text-muted); margin-top: 0;">השלימי משימות כדי לצבור מטבעות ורודים ולפנק את הדמות שלך בסטייל, חדר משודרג, חיית מחמד והילה זוהרת!</p>
          <div class="filter-pills" id="shopFilters"></div>
          <div class="shop-grid" id="shopGrid"></div>
        </div>
      </div>

      <!-- TAB: CALENDAR -->
      <div id="tab-calendar" class="tab-content">
        <div class="pixel-card calendar-card">
          <div style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:14px;">
            <div class="hud-pill streak">🔥 רצף נוכחי: <span id="calStreak">0</span> ימים</div>
            <div class="hud-pill">🏆 שיא רצף: <span id="calBestStreak">0</span> ימים</div>
            <div class="hud-pill">💖 ימים עם לב: <span id="calTotalHearts">0</span></div>
          </div>

          <div class="cal-header">
            <button class="icon-btn" onclick="changeMonth(-1)">▶</button>
            <h3 id="calMonthTitle" style="margin:0; color: var(--berry);"></h3>
            <button class="icon-btn" onclick="changeMonth(1)">◀</button>
          </div>

          <div class="cal-grid" id="calGrid"></div>

          <div class="day-detail-box" id="calDayDetail">
            לחצי על יום בלוח השנה כדי לראות את ההצלחה היומית וההתקדמות שלך 💖
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- MODAL: Add / Edit Task -->
<div class="modal-backdrop" id="taskModal">
  <div class="pixel-card modal-box">
    <div class="modal-header">
      <h3 id="taskModalTitle">✨ משימה חדשה</h3>
      <button class="mini-btn" onclick="closeModal('taskModal')">✕</button>
    </div>
    <input type="hidden" id="editTaskId" />
    <div class="form-group">
      <label>שם המשימה</label>
      <input type="text" id="taskTitleInput" class="pixel-input" placeholder="לדוגמה: 15 דקות יוגה או קריאה" />
    </div>
    <div class="form-group">
      <label>קטגוריה (מדד)</label>
      <select id="taskCategoryInput" class="pixel-input"></select>
    </div>
    <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
      <div class="form-group">
        <label>נקודות XP</label>
        <input type="number" id="taskXpInput" class="pixel-input" value="20" min="5" max="100" />
      </div>
      <div class="form-group">
        <label>מטבעות 🪙</label>
        <input type="number" id="taskCoinsInput" class="pixel-input" value="15" min="5" max="100" />
      </div>
    </div>
    <div style="display:flex; gap:10px; margin-top:10px;">
      <button class="btn-pink" style="flex:1;" onclick="saveTask()">שמרי משימה 💖</button>
      <button class="btn-soft" onclick="closeModal('taskModal')">ביטול</button>
    </div>
  </div>
</div>

<!-- MODAL: Settings & Backup -->
<div class="modal-backdrop" id="settingsModal">
  <div class="pixel-card modal-box">
    <div class="modal-header">
      <h3>⚙️ הגדרות וגיבוי נתונים</h3>
      <button class="mini-btn" onclick="closeModal('settingsModal')">✕</button>
    </div>
    <p style="font-size: 0.88rem; color: var(--text-muted); margin-top: 0;">
      כל ההתקדמות שלך נשמרת אוטומטית בדפדפן. כאן תוכלי לייצא קובץ גיבוי כדי לשמור או להעביר למכשיר אחר.
    </p>
    <div class="settings-actions">
      <button class="btn-pink" onclick="exportBackup()">📤 ייצוא גיבוי (קובץ JSON)</button>
      <label class="btn-soft" style="text-align:center; display:block; cursor:pointer;">
        📥 ייבוא גיבוי מקובץ
        <input type="file" id="importFileInput" accept=".json" style="display:none;" onchange="importBackup(event)" />
      </label>
      <button class="btn-soft" onclick="resetDailyOnly()">🔄 איפוס ידני של משימות היום</button>
      <button class="btn-soft" style="color:#c92a54; border-color:#f28da8;" onclick="hardResetGame()">🗑️ איפוס מלא של המשחק</button>
    </div>
  </div>
</div>

<!-- MODAL: Level Up -->
<div class="modal-backdrop" id="levelUpModal">
  <div class="pixel-card modal-box levelup-box">
    <div class="levelup-emoji">👑✨</div>
    <h2 style="margin:0 0 8px 0; color:var(--pink-deep);">עלית רמה! כל הכבוד!</h2>
    <p id="levelUpText" style="font-size: 1rem; font-weight: 700; color: var(--berry);"></p>
    <div id="levelUpUnlockMsg" style="font-size:0.9rem; color:var(--text-muted); margin-bottom:16px;"></div>
    <button class="btn-pink" onclick="closeModal('levelUpModal')">המשיכי לזרוח 💖</button>
  </div>
</div>

<script>
// ==========================================
// 1. CONFIG & DATA DEFINITIONS
// ==========================================
const STORAGE_KEY = 'glowUpRpgState_v1';

const CATEGORIES = {
  vitality: { name: 'גוף ובריאות', en: 'Vitality', icon: '💧', color: '#ff6f91' },
  glow:     { name: 'טיפוח ויופי', en: 'Glow', icon: '✨', color: '#ff85b3' },
  mind:     { name: 'מיינדסט ונפש', en: 'Mind', icon: '🧘‍♀️', color: '#b47aea' },
  skill:    { name: 'אינטלקט וצמיחה', en: 'Skill', icon: '📚', color: '#5c9dff' },
  order:    { name: 'סדר וכסף', en: 'Order', icon: '🧺', color: '#45b7a0' },
  charisma: { name: 'חברה וכריזמה', en: 'Charisma', icon: '💬', color: '#f79d5c' }
};

const LEVEL_TITLES = [
  'מתחילה זוהרת',
  'פרח בהתהוות',
  'כוכבת עולה',
  'מאסטרית של הרגלים',
  'מוזת הגלואפ',
  'נסיכת השלווה והסטייל',
  'אלת הזוהר הוורודה'
];

const QUOTES = [
  'מים, שינה, קרם הגנה ונשימה עמוקה — הקסם מתחיל בדברים הפשוטים ✨',
  'עקביות עדינה מנצחת שלמות ליום אחד. כל וי קטן נחשב 💖',
  'דברי אל עצמך היום כמו שהיית מדברת אל החברה הכי טובה שלך 🌸',
  'התלתלים שלך, החיוך שלך, הקצב שלך — את ה-Main Character של החיים שלך 👑',
  'סדר בחדר עושה סדר בלב. 5 דקות בערב משנות את כל הבוקר 🕯️',
  'להתלבש ולהשקיע בעצמך גם ביום רגיל זו הצהרה של אהבה עצמית 💕',
  'את לא צריכה לעשות הכול היום, רק צעד אחד טוב קדימה 🌷'
];

const DEFAULT_TASKS = [
  // Vitality
  { id: 't1', title: 'כוס מים כשקמים + יעד 2 ליטר מים', category: 'vitality', xp: 20, coins: 15, completed: false },
  { id: 't2', title: 'תנועה קבועה: 8,000 צעדים / אימון מהנה', category: 'vitality', xp: 30, coins: 20, completed: false },
  { id: 't3', title: 'שינה איכותית של 7–8 שעות', category: 'vitality', xp: 25, coins: 15, completed: false },
  { id: 't4', title: 'ארוחה מסודרת עם חלבון וירקות', category: 'vitality', xp: 20, coins: 12, completed: false },
  { id: 't5', title: 'תזכורת יציבה: ליישר גב ולהוריד כתפיים', category: 'vitality', xp: 10, coins: 8, completed: false },
  // Glow
  { id: 't6', title: 'שגרת פנים: ניקוי עדין, לחות וקרם הגנה (SPF)', category: 'glow', xp: 25, coins: 18, completed: false },
  { id: 't7', title: 'טיפוח תלתלים: לחות / ציפית סאטן נגד קרזול', category: 'glow', xp: 20, coins: 15, completed: false },
  { id: 't8', title: 'פרטים קטנים: גבות/ציפורניים נקיות, ליפ-גלוס ובושם', category: 'glow', xp: 15, coins: 12, completed: false },
  { id: 't9', title: 'להתלבש בשביל ההרגשה בבגד נקי ומחמיא', category: 'glow', xp: 20, coins: 15, completed: false },
  // Mind
  { id: 't10', title: '15 דקות ראשונות בבוקר בלי רשתות חברתיות', category: 'mind', xp: 25, coins: 18, completed: false },
  { id: 't11', title: 'ניקוי ראש בכתב: 3 דברים טובים מהיום', category: 'mind', xp: 20, coins: 15, completed: false },
  { id: 't12', title: 'גבולות בריאים ודיבור פנימי חומל ואוהב', category: 'mind', xp: 20, coins: 15, completed: false },
  // Skill
  { id: 't13', title: '10 דקות למידה: ספר, פודקאסט או מיומנות חדשה', category: 'skill', xp: 25, coins: 18, completed: false },
  { id: 't14', title: 'חוק המשימה האחת: לסיים משימה חשובה שדחית', category: 'skill', xp: 30, coins: 22, completed: false },
  { id: 't15', title: 'תכנון קצר לשבוע ושיבוץ זמן לעצמך', category: 'skill', xp: 20, coins: 15, completed: false },
  // Order
  { id: 't16', title: 'כלל 5 הדקות בערב: לסדר שולחן ולהחזיר דברים למקום', category: 'order', xp: 20, coins: 15, completed: false },
  { id: 't17', title: 'איפוס שבועי: מצעים, כביסה או סדר בתיק', category: 'order', xp: 25, coins: 18, completed: false },
  { id: 't18', title: 'שליטה בכסף ובטלפון: מעקב הוצאות / סדר דיגיטלי', category: 'order', xp: 20, coins: 15, completed: false },
  // Charisma
  { id: 't19', title: 'ליזום קשר ולשלוח הודעה אוהבת לחברה או משפחה', category: 'charisma', xp: 20, coins: 15, completed: false },
  { id: 't20', title: 'נוכחות מלאה בשיחה, קשר עין והקשבה אמיתית', category: 'charisma', xp: 20, coins: 15, completed: false },
  { id: 't21', title: 'יציאה קטנה מאזור הנוחות השבוע', category: 'charisma', xp: 30, coins: 25, completed: false }
];

const ITEMS_CATALOG = [
  // Outfits
  { id: 'outfit_striped', slot: 'outfit', name: 'חולצת פסים אוף-שולדר', desc: 'לוק ביתי נעים וסטייליש בהשראתך', icon: '👚', price: 0, reqLevel: 1 },
  { id: 'outfit_chocolate', slot: 'outfit', name: 'סוודר שוקולד וג׳ינס פלייר', desc: 'קז׳ואל שיק עם תיק קטן ותכשיטים', icon: '🤎', price: 50, reqLevel: 1 },
  { id: 'outfit_pinkset', slot: 'outfit', name: 'קפוצ׳ון ורוד וחצאית פסטל', desc: 'לוק Cozy Pink חלומי ומתוק', icon: '🎀', price: 85, reqLevel: 2 },
  { id: 'outfit_chic', slot: 'outfit', name: 'בלייזר ורוד ומכנסיים מחויטים', desc: 'ווייב של בוסית אלגנטית ומצליחה', icon: '💼', price: 130, reqLevel: 3 },
  { id: 'outfit_princess', slot: 'outfit', name: 'שמלת נסיכת סאטן ורודה', desc: 'שמלת קסם חגיגית לרמות הגבוהות', icon: '👗', price: 200, reqLevel: 4 },

  // Headwear
  { id: 'head_none', slot: 'head', name: 'ללא אביזר ראש', desc: 'התלתלים הטבעיים והחופשיים שלך', icon: '🌀', price: 0, reqLevel: 1 },
  { id: 'head_clips', slot: 'head', name: 'סיכות כוכבים ורודות', desc: 'סיכות פיקסל מתוקות משני הצדדים', icon: '🌟', price: 35, reqLevel: 1 },
  { id: 'head_bow', slot: 'head', name: 'סרט קטיפה ורוד', desc: 'קשת/סרט נשי ורך לשיער', icon: '🎀', price: 65, reqLevel: 2 },
  { id: 'head_headphones', slot: 'head', name: 'אוזניות ורודות אלחוטיות', desc: 'להליכות עם פודקאסט ומוזיקה', icon: '🎧', price: 110, reqLevel: 3 },
  { id: 'head_tiara', slot: 'head', name: 'כתר נסיכה מנצנץ', desc: 'כתר מלכותי לאלת הגלואפ', icon: '👑', price: 180, reqLevel: 4 },

  // Pets
  { id: 'pet_none', slot: 'pet', name: 'ללא חיית מחמד', desc: 'שטח פנוי ליד הדמות', icon: '⬜', price: 0, reqLevel: 1 },
  { id: 'pet_bunny', slot: 'pet', name: 'ארנבון לבן מתוק', desc: 'מקפץ בעדינות לצידך בחדר', icon: '🐰', price: 90, reqLevel: 2 },
  { id: 'pet_kitty', slot: 'pet', name: 'חתלתול ורוד-שמנת', desc: 'גור קטן עם סרט ורוד', icon: '🐱', price: 140, reqLevel: 3 },

  // Aura
  { id: 'aura_none', slot: 'aura', name: 'ללא הילה', desc: 'מראה נקי טבעי', icon: '🫧', price: 0, reqLevel: 1 },
  { id: 'aura_pink', slot: 'aura', name: 'הילת גלואפ ורודה', desc: 'נצנוצי קסם ורודים סביבך', icon: '✨', price: 120, reqLevel: 2 },
  { id: 'aura_hearts', slot: 'aura', name: 'הילת לבבות וכוכבים', desc: 'אנרגיה זוהרת של אהבה עצמית', icon: '💖', price: 210, reqLevel: 4 },

  // Rooms
  { id: 'room_basic', slot: 'room', name: 'חדר ביתי פשוט', desc: 'חדר התחלה נקי ושלו', icon: '🛏️', price: 0, reqLevel: 1 },
  { id: 'room_fairy', slot: 'room', name: 'חדר עם גרילנדות וצמחים', desc: 'אורות חמים ואווירת אינדי רכה', icon: '🪴', price: 80, reqLevel: 2 },
  { id: 'room_vanity', slot: 'room', name: 'סטודיו ביוטי ורוד', desc: 'מראת איפור מוארת ושידה חלומית', icon: '🪞', price: 150, reqLevel: 3 },
  { id: 'room_royal', slot: 'room', name: 'לופט חלומי עם כוכבים', desc: 'חלון קשת ענק לשמי לילה ורודים', icon: '🏰', price: 240, reqLevel: 5 }
];

const SLOT_LABELS = {
  all: 'הכול',
  outfit: 'תלבושות',
  head: 'שיער וראש',
  pet: 'חיית מחמד',
  aura: 'הילה',
  room: 'רקע חדר'
};

// ==========================================
// 2. STATE MANAGEMENT
// ==========================================
function getTodayStr() {
  const d = new Date();
  const y = d.getFullYear();
  const m = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${y}-${m}-${day}`;
}

function getDefaultState() {
  return {
    level: 1,
    xp: 0,
    coins: 30, // Welcome gift!
    stats: {
      vitality: 10,
      glow: 10,
      mind: 10,
      skill: 10,
      order: 10,
      charisma: 10
    },
    streak: 0,
    bestStreak: 0,
    lastActiveDate: getTodayStr(),
    tasks: JSON.parse(JSON.stringify(DEFAULT_TASKS)),
    unlockedItems: ['outfit_striped', 'head_none', 'pet_none', 'aura_none', 'room_basic'],
    equipped: {
      outfit: 'outfit_striped',
      head: 'head_none',
      pet: 'pet_none',
      aura: 'aura_none',
      room: 'room_basic'
    },
    history: {}, // { 'YYYY-MM-DD': { completedCount: number, goalMet: boolean, winNote: string } }
    soundEnabled: true
  };
}

let state = loadState();
let currentCategoryFilter = 'all';
let currentWardrobeFilter = 'all';
let currentShopFilter = 'all';
let calViewDate = new Date();
let selectedCalDate = getTodayStr();

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return getDefaultState();
    const parsed = JSON.parse(raw);
    const def = getDefaultState();
    return {
      ...def,
      ...parsed,
      stats: { ...def.stats, ...(parsed.stats || {}) },
      equipped: { ...def.equipped, ...(parsed.equipped || {}) },
      history: parsed.history || {},
      tasks: Array.isArray(parsed.tasks) && parsed.tasks.length ? parsed.tasks : def.tasks,
      unlockedItems: Array.isArray(parsed.unlockedItems) ? Array.from(new Set([...def.unlockedItems, ...parsed.unlockedItems])) : def.unlockedItems
    };
  } catch (e) {
    console.error('Error loading state:', e);
    return getDefaultState();
  }
}

function saveState() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
}

function checkNewDayReset() {
  const today = getTodayStr();
  if (state.lastActiveDate !== today) {
    // Check streak continuity
    const prevDate = new Date(state.lastActiveDate + 'T00:00:00');
    const currDate = new Date(today + 'T00:00:00');
    const diffDays = Math.round((currDate - prevDate) / (1000 * 60 * 60 * 24));
    const prevHist = state.history[state.lastActiveDate];

    if (diffDays > 1 || !prevHist || !prevHist.goalMet) {
      // If missed yesterday (or more than 1 day passed without meeting goal yesterday)
      if (diffDays > 1) {
        state.streak = 0;
      } else if (!prevHist || !prevHist.goalMet) {
        state.streak = 0;
      }
    }

    // Reset daily tasks
    state.tasks = state.tasks.map(t => ({ ...t, completed: false }));
    state.lastActiveDate = today;
    saveState();
  }
}

function xpNeededForLevel(lvl) {
  return 100 + (lvl - 1) * 45;
}

// ==========================================
// 3. SOUND & CONFETTI EFFECTS
// ==========================================
let audioCtx = null;
function playChime(type = 'task') {
  if (!state.soundEnabled) return;
  try {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const now = audioCtx.currentTime;
    const notes = type === 'levelup' ? [523.25, 659.25, 783.99, 1046.5] : [659.25, 880];
    notes.forEach((freq, i) => {
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(freq, now + i * 0.08);
      gain.gain.setValueAtTime(0.08, now + i * 0.08);
      gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.25);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start(now + i * 0.08);
      osc.stop(now + i * 0.08 + 0.26);
    });
  } catch (e) {}
}

function launchPinkConfetti() {
  const canvas = document.getElementById('confettiCanvas');
  const ctx = canvas.getContext('2d');
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
  const colors = ['#ff6ea9', '#ffb3d1', '#ffd6e7', '#ffe066', '#ffffff', '#ff4f97'];
  const particles = Array.from({ length: 95 }, () => ({
    x: Math.random() * canvas.width,
    y: -20 - Math.random() * 150,
    vx: (Math.random() - 0.5) * 4,
    vy: 2.5 + Math.random() * 4.5,
    size: 6 + Math.random() * 6,
    color: colors[Math.floor(Math.random() * colors.length)],
    rot: Math.random() * Math.PI * 2,
    vRot: (Math.random() - 0.5) * 0.2
  }));

  let frames = 0;
  function tick() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    particles.forEach(p => {
      p.x += p.vx;
      p.y += p.vy;
      p.rot += p.vRot;
      ctx.save();
      ctx.translate(p.x, p.y);
      ctx.rotate(p.rot);
      ctx.fillStyle = p.color;
      ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.7);
      ctx.restore();
    });
    frames++;
    if (frames < 150) requestAnimationFrame(tick);
    else ctx.clearRect(0, 0, canvas.width, canvas.height);
  }
  tick();
}

// ==========================================
// 4. PIXEL ART AVATAR ENGINE (80 x 88)
// ==========================================
const avatarCanvas = document.getElementById('avatarCanvas');
const avCtx = avatarCanvas.getContext('2d');
let animTick = 0;
let celebrationParticles = [];
let toastTimer = null;

function showAvatarToast(text) {
  const el = document.getElementById('avatarToast');
  el.textContent = text;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 2200);
}

function triggerCelebration() {
  for (let i = 0; i < 14; i++) {
    celebrationParticles.push({
      x: 20 + Math.random() * 40,
      y: 25 + Math.random() * 35,
      vy: -0.35 - Math.random() * 0.45,
      vx: (Math.random() - 0.5) * 0.35,
      life: 45 + Math.random() * 25,
      type: Math.random() > 0.4 ? 'heart' : 'star'
    });
  }
}

function px(x, y, color, w = 1, h = 1) {
  avCtx.fillStyle = color;
  avCtx.fillRect(Math.round(x), Math.round(y), w, h);
}

function drawPixelHeart(cx, cy, color) {
  px(cx - 1, cy - 1, color); px(cx + 1, cy - 1, color);
  px(cx - 2, cy, color, 5, 1);
  px(cx - 1, cy + 1, color, 3, 1);
  px(cx, cy + 2, color);
}

function drawRoomBackground(roomId, tick) {
  // Base wall & floor
  if (roomId === 'room_basic') {
    px(0, 0, '#ffeef5', 80, 72);
    px(0, 72, '#f5d4c3', 80, 16);
    px(0, 71, '#d8a894', 80, 1);
    // Simple window
    px(54, 12, '#d8a894', 18, 24);
    px(56, 14, '#bfe7ff', 14, 20);
    px(62, 14, '#fff', 2, 20);
    px(56, 23, '#fff', 14, 2);
    // Simple pink rug
    px(22, 76, '#ffc2dc', 36, 8);
    px(24, 77, '#ffe0ee', 32, 6);
  } else if (roomId === 'room_fairy') {
    px(0, 0, '#ffe4ef', 80, 72);
    px(0, 72, '#eec6b4', 80, 16);
    px(0, 71, '#c9937e', 80, 1);
    // Window with cozy sky
    px(55, 14, '#c9937e', 18, 24);
    px(57, 16, '#ffd2e4', 14, 20);
    // Fairy lights across top
    for (let x = 4; x < 78; x += 6) {
      const dip = Math.round(Math.sin(x * 0.15) * 2 + 4);
      px(x, dip - 1, '#a9778b', 6, 1);
      const glow = (tick >> 4) % 2 === (x % 2) ? '#fff7a8' : '#ffd269';
      px(x + 2, dip, glow, 2, 2);
    }
    // Hanging plant on left
    px(8, 12, '#7d5a4f', 1, 8);
    px(5, 20, '#e58aa9', 7, 5);
    px(4, 18, '#6bbf7b', 9, 3);
    px(3, 21, '#4ea35e', 2, 4);
    px(11, 21, '#4ea35e', 2, 6);
    // Plush rug
    px(20, 75, '#ffb3d1', 40, 9);
    px(22, 76, '#ffd9e8', 36, 7);
  } else if (roomId === 'room_vanity') {
    px(0, 0, '#ffdceb', 80, 72);
    // Wall stripes subtle
    for (let x = 0; x < 80; x += 8) px(x, 0, '#ffe8f2', 4, 72);
    px(0, 72, '#f7d8df', 80, 16);
    px(0, 71, '#d89ab4', 80, 1);
    // Vanity desk & LED mirror on right
    px(54, 46, '#ffffff', 22, 25);
    px(55, 47, '#ffeef5', 20, 2);
    px(58, 22, '#fff9d6', 14, 22); // glowing mirror frame
    px(60, 24, '#e6f5ff', 10, 18);
    px(62, 27, '#ffffff', 2, 8);
    // Makeup bottles
    px(57, 43, '#ff77ab', 2, 3);
    px(61, 44, '#ffd166', 2, 2);
    // Heart wall art left
    px(7, 18, '#ffffff', 12, 12);
    drawPixelHeart(13, 23, '#ff6ea9');
    // Fluffy rug
    px(18, 75, '#ffffff', 42, 9);
    px(20, 76, '#ffd2e5', 38, 7);
  } else if (roomId === 'room_royal') {
    px(0, 0, '#f5d4e9', 80, 72);
    px(0, 72, '#f3d9e6', 80, 16);
    px(0, 71, '#c988ad', 80, 1);
    // Grand arched twilight window in center-back
    px(22, 6, '#d998bd', 36, 48);
    px(24, 8, '#3d2459', 32, 46);
    px(26, 10, '#5a327a', 28, 30);
    // Twinkling stars & crescent moon
    const st = (tick >> 4) % 2;
    px(29, 14, st ? '#fff7b2' : '#ffd269', 1, 1);
    px(48, 17, !st ? '#fff7b2' : '#ffd269', 1, 1);
    px(35, 22, '#fff', 1, 1);
    px(49, 12, '#ffe89c', 3, 4);
    px(51, 13, '#3d2459', 2, 2);
    // Curtains
    px(18, 6, '#ff9ec8', 6, 65);
    px(56, 6, '#ff9ec8', 6, 65);
    // Royal rug
    px(16, 75, '#ff8fc0', 48, 10);
    px(18, 76, '#ffe6f2', 44, 8);
  }
}

function drawAvatar() {
  animTick++;
  const tick = animTick;
  const bob = Math.sin(tick * 0.08) > 0.35 ? 1 : 0;
  const blink = (tick % 170) > 163;

  avCtx.clearRect(0, 0, 80, 88);

  // 1. Room
  drawRoomBackground(state.equipped.room, tick);

  // 2. Aura behind character
  if (state.equipped.aura === 'aura_pink' || state.equipped.aura === 'aura_hearts') {
    const phase = Math.floor(tick / 12) % 4;
    const spots = [
      [18, 22], [61, 24], [16, 48], [63, 46], [23, 12], [57, 13]
    ];
    spots.forEach(([sx, sy], idx) => {
      const active = (idx + phase) % 2 === 0;
      const col = active ? '#ff70ad' : '#fff5fa';
      if (state.equipped.aura === 'aura_hearts' && idx % 2 === 0) {
        drawPixelHeart(sx, sy + (active ? -1 : 0), '#ff5c9e');
      } else {
        px(sx, sy, col);
        if (active) {
          px(sx - 1, sy, '#ffd6e7'); px(sx + 1, sy, '#ffd6e7');
          px(sx, sy - 1, '#ffd6e7'); px(sx, sy + 1, '#ffd6e7');
        }
      }
    });
  }

  // Palette for her curly honey-brown hair & skin
  const OUTLINE = '#2b1610';
  const HAIR_DARK = '#472a1c';
  const HAIR_MID = '#694029';
  const HAIR_HONEY = '#b98242';
  const HAIR_LIGHT = '#dfb164';

  const SKIN = '#f6ccb6';
  const SKIN_SHADE = '#e2ae95';
  const BLUSH = '#f28fa8';
  const LIP = '#d9697b';
  const SILVER = '#e4edf5';
  const SILVER_DARK = '#9fb2c4';

  // 3. Back Curly Hair (voluminous scalloped curls!)
  const hy = bob;
  // Silhouette outline
  px(25, 11 + hy, OUTLINE, 30, 40);
  px(22, 15 + hy, OUTLINE, 36, 36);
  px(20, 21 + hy, OUTLINE, 40, 28);
  px(21, 47 + hy, OUTLINE, 13, 7);
  px(46, 47 + hy, OUTLINE, 13, 7);
  // Fill dark brown curls
  px(26, 12 + hy, HAIR_DARK, 28, 38);
  px(23, 16 + hy, HAIR_DARK, 34, 34);
  px(21, 22 + hy, HAIR_DARK, 38, 26);
  px(22, 46 + hy, HAIR_DARK, 11, 7);
  px(47, 46 + hy, HAIR_DARK, 11, 7);

  // Curly highlights on back hair (left & right cascading curls)
  const curlOffsets = [
    [22, 24, HAIR_MID], [23, 25, HAIR_HONEY], [22, 32, HAIR_MID], [23, 33, HAIR_HONEY], [24, 34, HAIR_LIGHT],
    [22, 40, HAIR_MID], [23, 41, HAIR_HONEY], [24, 48, HAIR_HONEY], [25, 49, HAIR_LIGHT],
    [55, 24, HAIR_MID], [54, 25, HAIR_HONEY], [56, 32, HAIR_MID], [55, 33, HAIR_HONEY], [54, 34, HAIR_LIGHT],
    [55, 40, HAIR_MID], [54, 41, HAIR_HONEY], [53, 48, HAIR_HONEY], [52, 49, HAIR_LIGHT]
  ];
  curlOffsets.forEach(([cx, cy, c]) => px(cx, cy + hy, c, 3, 3));

  // 4. Legs & Shoes (grounded at y = 55..77)
  const outfit = state.equipped.outfit;
  if (outfit === 'outfit_chocolate') {
    // Dark wash flare jeans + brown platform boots
    px(32, 55, '#252b38', 16, 6);
    px(32, 61, '#2d3545', 7, 13);
    px(41, 61, '#2d3545', 7, 13);
    // Flare wide bottom
    px(30, 68, '#232936', 9, 6);
    px(41, 68, '#232936', 9, 6);
    // Faded denim highlights
    px(34, 59, '#4c576e', 3, 9);
    px(43, 59, '#4c576e', 3, 9);
    // Brown boots
    px(30, 74, '#4e2c1e', 8, 4);
    px(42, 74, '#4e2c1e', 8, 4);
    px(30, 77, '#2d1810', 8, 1);
    px(42, 77, '#2d1810', 8, 1);
  } else if (outfit === 'outfit_pinkset') {
    // Legs + pastel pink skirt + white socks/sneakers
    px(33, 54, '#ffd6e7', 14, 7);
    px(33, 60, '#ffadd1', 14, 1);
    px(34, 61, SKIN, 4, 11);
    px(42, 61, SKIN, 4, 11);
    px(34, 70, '#ffffff', 4, 3);
    px(42, 70, '#ffffff', 4, 3);
    px(33, 73, '#ff88b9', 6, 4);
    px(41, 73, '#ff88b9', 6, 4);
    px(33, 76, '#ffffff', 6, 1);
    px(41, 76, '#ffffff', 6, 1);
  } else if (outfit === 'outfit_chic') {
    // Tailored pink trousers
    px(32, 55, '#d96a98', 16, 5);
    px(32, 60, '#e57ba7', 7, 14);
    px(41, 60, '#e57ba7', 7, 14);
    px(33, 74, '#4a2436', 6, 3);
    px(41, 74, '#4a2436', 6, 3);
  } else if (outfit === 'outfit_princess') {
    // Long flowing pink satin dress skirt
    px(30, 54, '#ffb6d5', 20, 6);
    px(27, 60, '#ffc8e0', 26, 8);
    px(25, 68, '#ffd9ea', 30, 7);
    px(25, 74, '#ff99c6', 30, 1);
    // Shimmer fold lines
    px(34, 58, '#fff', 1, 14);
    px(45, 58, '#fff', 1, 14);
    px(33, 75, '#ff6ea9', 5, 2);
    px(42, 75, '#ff6ea9', 5, 2);
  } else {
    // Starter outfit_striped: soft light-wash comfy jeans + pink sneakers
    px(32, 55, '#7289a8', 16, 5);
    px(32, 60, '#7d95b5', 7, 13);
    px(41, 60, '#7d95b5', 7, 13);
    px(34, 60, '#9cb2cf', 3, 10);
    px(43, 60, '#9cb2cf', 3, 10);
    px(32, 73, '#ff8ebb', 7, 4);
    px(41, 73, '#ff8ebb', 7, 4);
    px(32, 76, '#ffffff', 7, 1);
    px(41, 76, '#ffffff', 7, 1);
  }

  // 5. Torso & Arms (with bob)
  const ty = bob;
  // Neck
  px(38, 37 + ty, SKIN_SHADE, 4, 3);
  px(38, 39 + ty, SKIN, 4, 2);

  if (outfit === 'outfit_chocolate') {
    // Off-shoulder chocolate knit sweater + belt
    px(32, 41 + ty, '#3f2318', 16, 14);
    px(33, 42 + ty, '#573324', 14, 11);
    // Off-shoulder bare left shoulder like reference!
    px(30, 41 + ty, SKIN, 3, 3);
    px(46, 40 + ty, SKIN, 4, 3);
    // Knit sleeves
    px(28, 43 + ty, '#4a2a1d', 4, 12);
    px(48, 43 + ty, '#4a2a1d', 4, 12);
    // Hands
    px(28, 55 + ty, SKIN, 3, 3);
    px(49, 55 + ty, SKIN, 3, 3);
    // Belt & gold buckle
    px(32, 54 + ty, '#381e14', 16, 2);
    px(39, 54 + ty, '#f5c756', 2, 2);
    // Cute brown pixel bag held in right hand (viewer left)
    px(24, 56 + ty, '#381d13', 6, 8);
    px(25, 57 + ty, '#5c3424', 4, 6);
    px(26, 54 + ty, '#381d13', 2, 2); // handle
    px(26, 60 + ty, '#f5c756', 2, 2); // gold charm
  } else if (outfit === 'outfit_pinkset') {
    // Cozy pastel pink hoodie
    px(32, 41 + ty, '#ff7cb3', 16, 14);
    px(33, 42 + ty, '#ff99c5', 14, 12);
    px(38, 44 + ty, '#fff', 1, 4); // drawstrings
    px(41, 44 + ty, '#fff', 1, 4);
    px(28, 42 + ty, '#ff85b8', 4, 12);
    px(48, 42 + ty, '#ff85b8', 4, 12);
    px(28, 54 + ty, SKIN, 3, 3);
    px(49, 54 + ty, SKIN, 3, 3);
    drawPixelHeart(40, 48 + ty, '#fff');
  } else if (outfit === 'outfit_chic') {
    // Cream top + tailored rose blazer
    px(33, 41 + ty, '#fff7f2', 14, 14);
    px(32, 41 + ty, '#e86f9f', 4, 14);
    px(44, 41 + ty, '#e86f9f', 4, 14);
    px(28, 42 + ty, '#e86f9f', 4, 12);
    px(48, 42 + ty, '#e86f9f', 4, 12);
    px(28, 54 + ty, SKIN, 3, 3);
    px(49, 54 + ty, SKIN, 3, 3);
  } else if (outfit === 'outfit_princess') {
    // Sweetheart bodice + puffed sleeves
    px(33, 42 + ty, '#ff8fc0', 14, 13);
    px(35, 43 + ty, '#ffd6e7', 10, 10);
    px(28, 41 + ty, '#ffc2dc', 5, 6);
    px(47, 41 + ty, '#ffc2dc', 5, 6);
    px(29, 47 + ty, SKIN, 3, 7);
    px(48, 47 + ty, SKIN, 3, 7);
  } else {
    // Starter outfit_striped: Grey & white off-shoulder striped top (just like her photo!)
    px(32, 42 + ty, '#e9edf2', 16, 13);
    // Stripes
    px(32, 44 + ty, '#b6bfc9', 16, 2);
    px(32, 48 + ty, '#b6bfc9', 16, 2);
    px(32, 52 + ty, '#b6bfc9', 16, 2);
    // Off-shoulder bare collarbones/shoulder
    px(31, 40 + ty, SKIN, 18, 2);
    px(29, 41 + ty, SKIN, 3, 3);
    px(48, 41 + ty, SKIN, 3, 3);
    // Sleeves
    px(28, 43 + ty, '#d6dce3', 4, 11);
    px(48, 43 + ty, '#d6dce3', 4, 11);
    px(28, 46 + ty, '#b6bfc9', 4, 2);
    px(48, 46 + ty, '#b6bfc9', 4, 2);
    px(28, 50 + ty, '#b6bfc9', 4, 2);
    px(48, 50 + ty, '#b6bfc9', 4, 2);
    // Hands
    px(28, 54 + ty, SKIN, 3, 3);
    px(49, 54 + ty, SKIN, 3, 3);
  }

  // Silver layered necklaces (signature look from her photo!)
  px(37, 40 + ty, SILVER, 6, 1);
  px(38, 41 + ty, SILVER_DARK, 4, 1);
  px(39, 43 + ty, SILVER, 2, 2); // tiny pendant

  // 6. Head & Face (with bob)
  // Face outline & shape
  px(29, 16 + hy, OUTLINE, 22, 21);
  px(31, 36 + hy, OUTLINE, 18, 2);
  px(30, 17 + hy, SKIN, 20, 19);
  px(32, 35 + hy, SKIN, 16, 2);
  // Subtle forehead shadow
  px(30, 17 + hy, SKIN_SHADE, 20, 2);

  // Silver hoop earrings
  px(28, 27 + hy, SILVER, 1, 3);
  px(29, 29 + hy, SILVER_DARK, 1, 1);
  px(51, 27 + hy, SILVER, 1, 3);
  px(50, 29 + hy, SILVER_DARK, 1, 1);

  // Eyebrows
  px(32, 22 + hy, HAIR_DARK, 4, 1);
  px(44, 22 + hy, HAIR_DARK, 4, 1);

  // Expressive Warm Brown Eyes
  if (blink) {
    px(32, 26 + hy, OUTLINE, 5, 1);
    px(43, 26 + hy, OUTLINE, 5, 1);
  } else {
    // Left eye
    px(32, 24 + hy, OUTLINE, 5, 1); // lashes
    px(32, 25 + hy, '#ffffff', 5, 4);
    px(33, 25 + hy, '#4f2918', 3, 4); // rich brown iris
    px(34, 26 + hy, '#754128', 2, 2);
    px(33, 25 + hy, '#ffffff', 1, 1); // sparkle
    // Right eye
    px(43, 24 + hy, OUTLINE, 5, 1);
    px(43, 25 + hy, '#ffffff', 5, 4);
    px(44, 25 + hy, '#4f2918', 3, 4);
    px(44, 26 + hy, '#754128', 2, 2);
    px(44, 25 + hy, '#ffffff', 1, 1);
  }

  // Rosy pixel blush & cute nose & lips
  px(30, 29 + hy, BLUSH, 3, 2);
  px(47, 29 + hy, BLUSH, 3, 2);
  px(39, 30 + hy, SKIN_SHADE, 2, 1); // tiny nose
  px(38, 33 + hy, LIP, 4, 1);
  px(39, 34 + hy, '#f295a5', 2, 1);

  // 7. Front Curly Hair & Honey Highlights
  // Top crown curls
  px(28, 12 + hy, OUTLINE, 24, 5);
  px(29, 13 + hy, HAIR_DARK, 22, 5);
  px(32, 13 + hy, HAIR_MID, 6, 3);
  px(42, 13 + hy, HAIR_MID, 7, 3);
  px(39, 13 + hy, SKIN, 1, 3); // soft center part

  // Framing side curls with honey-blonde streaks
  px(26, 15 + hy, HAIR_DARK, 5, 18);
  px(49, 15 + hy, HAIR_DARK, 5, 18);
  // Curly waves framing face
  px(29, 17 + hy, HAIR_MID, 3, 4);
  px(28, 22 + hy, HAIR_HONEY, 2, 5);
  px(27, 28 + hy, HAIR_LIGHT, 2, 4);
  px(26, 34 + hy, HAIR_HONEY, 3, 5);

  px(48, 17 + hy, HAIR_MID, 3, 4);
  px(50, 22 + hy, HAIR_HONEY, 2, 5);
  px(51, 28 + hy, HAIR_LIGHT, 2, 4);
  px(51, 34 + hy, HAIR_HONEY, 3, 5);

  // 8. Headwear
  const head = state.equipped.head;
  if (head === 'head_clips') {
    px(28, 17 + hy, '#ff77b0', 3, 2);
    px(29, 16 + hy, '#ffe680', 1, 1);
    px(49, 17 + hy, '#ff77b0', 3, 2);
    px(50, 16 + hy, '#ffe680', 1, 1);
  } else if (head === 'head_bow') {
    px(45, 10 + hy, '#ff5c9e', 8, 5);
    px(47, 11 + hy, '#ff9ec8', 4, 3);
    px(48, 12 + hy, '#ffe0ee', 2, 1);
  } else if (head === 'head_headphones') {
    px(27, 10 + hy, '#ff88bb', 26, 3);
    px(29, 9 + hy, '#ffb8d7', 22, 2);
    px(25, 22 + hy, '#ff6ea9', 4, 9);
    px(26, 23 + hy, '#ffe0ee', 2, 7);
    px(51, 22 + hy, '#ff6ea9', 4, 9);
    px(52, 23 + hy, '#ffe0ee', 2, 7);
  } else if (head === 'head_tiara') {
    px(33, 9 + hy, '#f7c948', 14, 3);
    px(34, 7 + hy, '#ffe27a', 2, 3);
    px(39, 6 + hy, '#ffe27a', 2, 4);
    px(44, 7 + hy, '#ffe27a', 2, 3);
    px(39, 9 + hy, '#ff5c9e', 2, 2); // pink gem!
  }

  // 9. Pet beside her
  const pet = state.equipped.pet;
  const petHop = Math.floor(tick / 18) % 2;
  if (pet === 'pet_bunny') {
    const py = 65 - petHop;
    px(10, py, '#ffffff', 2, 5); // left ear
    px(14, py, '#ffffff', 2, 5); // right ear
    px(11, py + 1, '#ffb3d1', 1, 3);
    px(9, py + 5, '#ffffff', 8, 7); // body/head
    px(10, py + 7, '#4a2436', 1, 1); // eye
    px(14, py + 7, '#4a2436', 1, 1); // eye
    px(12, py + 8, '#ff7eb6', 1, 1); // nose
    px(8, py + 10, '#f5e6ed', 2, 2); // tail
  } else if (pet === 'pet_kitty') {
    const py = 66 - petHop;
    px(9, py + 1, '#ffe6f0', 2, 3); // ear
    px(15, py + 1, '#ffe6f0', 2, 3); // ear
    px(9, py + 3, '#fff5f9', 8, 8);
    px(10, py + 5, '#4a2436', 1, 1);
    px(15, py + 5, '#4a2436', 1, 1);
    px(12, py + 6, '#ff7eb6', 2, 1);
    px(11, py + 8, '#ff5c9e', 4, 1); // pink collar
    px(17, py + 7 + petHop, '#ffd6e7', 2, 3); // tail
  }

  // 10. Celebration particles
  celebrationParticles = celebrationParticles.filter(p => p.life > 0);
  celebrationParticles.forEach(p => {
    p.x += p.vx;
    p.y += p.vy;
    p.life--;
    if (p.type === 'heart') {
      drawPixelHeart(Math.round(p.x), Math.round(p.y), '#ff4f97');
    } else {
      px(Math.round(p.x), Math.round(p.y), '#ffe066', 2, 2);
    }
  });

  requestAnimationFrame(drawAvatar);
}

// ==========================================
// 5. CORE GAMEPLAY LOGIC
// ==========================================
function getCompletedTodayCount() {
  return state.tasks.filter(t => t.completed).length;
}

function toggleTask(taskId) {
  checkNewDayReset();
  const task = state.tasks.find(t => t.id === taskId);
  if (!task) return;

  const today = getTodayStr();
  if (!state.history[today]) {
    state.history[today] = { completedCount: 0, goalMet: false, winNote: '' };
  }

  if (!task.completed) {
    task.completed = true;
    state.xp += task.xp;
    state.coins += task.coins;
    state.stats[task.category] = (state.stats[task.category] || 10) + Math.max(1, Math.round(task.xp / 5));

    // Visual & sound feedback
    playChime('task');
    triggerCelebration();
    showAvatarToast(`+${task.xp} XP  +${task.coins} 🪙`);

    // Check daily goal & streak
    const completedCount = getCompletedTodayCount();
    state.history[today].completedCount = completedCount;
    if (completedCount >= 3 && !state.history[today].goalMet) {
      state.history[today].goalMet = true;
      state.streak += 1;
      if (state.streak > state.bestStreak) state.bestStreak = state.streak;
      showAvatarToast('🩷 השגת את הלב היומי!');
    }

    // Check Level Up
    let leveledUp = false;
    while (state.xp >= xpNeededForLevel(state.level)) {
      state.xp -= xpNeededForLevel(state.level);
      state.level += 1;
      state.coins += 25; // Level up bonus!
      leveledUp = true;
    }

    if (leveledUp) {
      playChime('levelup');
      launchPinkConfetti();
      showLevelUpModal();
    }
  } else {
    // Undo completion safely
    task.completed = false;
    state.xp = Math.max(0, state.xp - task.xp);
    state.coins = Math.max(0, state.coins - task.coins);
    state.stats[task.category] = Math.max(0, (state.stats[task.category] || 10) - Math.max(1, Math.round(task.xp / 5)));

    const completedCount = getCompletedTodayCount();
    state.history[today].completedCount = completedCount;
    if (completedCount < 3 && state.history[today].goalMet) {
      state.history[today].goalMet = false;
      state.streak = Math.max(0, state.streak - 1);
    }
  }

  saveState();
  renderAll();
}

function showLevelUpModal() {
  const title = LEVEL_TITLES[Math.min(state.level - 1, LEVEL_TITLES.length - 1)];
  document.getElementById('levelUpText').textContent = `הגעת לרמה ${state.level}: ${title}! (+25 מטבעות בונוס 🪙)`;
  const newlyUnlocked = ITEMS_CATALOG.filter(i => i.reqLevel === state.level && i.price > 0);
  document.getElementById('levelUpUnlockMsg').textContent = newlyUnlocked.length
    ? `נפתחו לך פריטים חדשים לרכישה בחנות: ${newlyUnlocked.map(i => i.name).join(', ')} ✨`
    : 'המשיכי לטפח את ההרגלים שלך ולהצטייד בחנות הגלואפ!';
  document.getElementById('levelUpModal').classList.add('open');
}

function buyItem(itemId) {
  const item = ITEMS_CATALOG.find(i => i.id === itemId);
  if (!item) return;
  if (state.unlockedItems.includes(itemId)) {
    equipItem(itemId);
    return;
  }
  if (state.level < item.reqLevel) {
    alert(`הפריט הזה נפתח ברמה ${item.reqLevel} 🌸`);
    return;
  }
  if (state.coins < item.price) {
    alert('אין לך מספיק מטבעות ורודים כרגע! השלימי עוד משימות ✨');
    return;
  }
  state.coins -= item.price;
  state.unlockedItems.push(itemId);
  state.equipped[item.slot] = itemId;
  playChime('levelup');
  triggerCelebration();
  showAvatarToast(`תתחדשי על ${item.name}! 💖`);
  saveState();
  renderAll();
}

function equipItem(itemId) {
  const item = ITEMS_CATALOG.find(i => i.id === itemId);
  if (!item || !state.unlockedItems.includes(itemId)) return;
  state.equipped[item.slot] = itemId;
  playChime('task');
  saveState();
  renderAll();
}

// ==========================================
// 6. TASK CRUD & DAILY WIN JOURNAL
// ==========================================
function openTaskModal(taskId = null) {
  const modal = document.getElementById('taskModal');
  const catSel = document.getElementById('taskCategoryInput');
  catSel.innerHTML = Object.entries(CATEGORIES).map(([k, v]) => `<option value="${k}">${v.icon} ${v.name}</option>`).join('');

  if (taskId) {
    const t = state.tasks.find(x => x.id === taskId);
    if (!t) return;
    document.getElementById('taskModalTitle').textContent = '✏️ עריכת משימה';
    document.getElementById('editTaskId').value = t.id;
    document.getElementById('taskTitleInput').value = t.title;
    catSel.value = t.category;
    document.getElementById('taskXpInput').value = t.xp;
    document.getElementById('taskCoinsInput').value = t.coins;
  } else {
    document.getElementById('taskModalTitle').textContent = '✨ משימה חדשה';
    document.getElementById('editTaskId').value = '';
    document.getElementById('taskTitleInput').value = '';
    catSel.value = currentCategoryFilter !== 'all' ? currentCategoryFilter : 'vitality';
    document.getElementById('taskXpInput').value = 20;
    document.getElementById('taskCoinsInput').value = 15;
  }
  modal.classList.add('open');
}

function saveTask() {
  const id = document.getElementById('editTaskId').value;
  const title = document.getElementById('taskTitleInput').value.trim();
  const category = document.getElementById('taskCategoryInput').value;
  const xp = Math.max(5, Math.min(100, parseInt(document.getElementById('taskXpInput').value, 10) || 20));
  const coins = Math.max(5, Math.min(100, parseInt(document.getElementById('taskCoinsInput').value, 10) || 15));

  if (!title) {
    alert('נא לכתוב שם למשימה 🌸');
    return;
  }

  if (id) {
    const idx = state.tasks.findIndex(t => t.id === id);
    if (idx !== -1) {
      state.tasks[idx] = { ...state.tasks[idx], title, category, xp, coins };
    }
  } else {
    state.tasks.unshift({
      id: 'custom_' + Date.now(),
      title,
      category,
      xp,
      coins,
      completed: false
    });
  }

  closeModal('taskModal');
  saveState();
  renderAll();
}

function deleteTask(taskId) {
  if (!confirm('למחוק את המשימה הזו?')) return;
  state.tasks = state.tasks.filter(t => t.id !== taskId);
  saveState();
  renderAll();
}

function saveDailyWin() {
  const val = document.getElementById('dailyWinInput').value.trim();
  const today = getTodayStr();
  if (!state.history[today]) {
    state.history[today] = { completedCount: getCompletedTodayCount(), goalMet: getCompletedTodayCount() >= 3, winNote: '' };
  }
  state.history[today].winNote = val;
  saveState();
  const msg = document.getElementById('dailyWinSavedMsg');
  msg.textContent = val ? 'נשמר ביומן ההצלחות שלך! 💖' : '';
  setTimeout(() => { msg.textContent = ''; }, 3000);
  renderCalendar();
}

// ==========================================
// 7. RENDERING UI
// ==========================================
function renderHeaderAndAvatarUI() {
  document.getElementById('hdrLevel').textContent = state.level;
  document.getElementById('hdrStreak').textContent = state.streak;
  document.getElementById('hdrCoins').textContent = state.coins;
  document.getElementById('shopCoins').textContent = state.coins;
  document.getElementById('soundToggleBtn').textContent = state.soundEnabled ? '🔊' : '🔇';

  const needed = xpNeededForLevel(state.level);
  const pct = Math.min(100, Math.round((state.xp / needed) * 100));
  document.getElementById('xpLabel').textContent = `${state.xp} / ${needed} XP`;
  document.getElementById('xpBar').style.width = `${pct}%`;

  const title = LEVEL_TITLES[Math.min(state.level - 1, LEVEL_TITLES.length - 1)];
  document.getElementById('levelTitleBadge').textContent = `✨ רמה ${state.level}: ${title}`;

  // Daily quote based on day of year
  const dayNum = Math.floor(Date.now() / (1000 * 60 * 60 * 24));
  document.getElementById('dailyQuoteText').textContent = QUOTES[dayNum % QUOTES.length];
}

function renderStats() {
  const container = document.getElementById('statsContainer');
  container.innerHTML = Object.entries(CATEGORIES).map(([key, cat]) => {
    const val = state.stats[key] || 10;
    const levelStat = Math.floor(val / 25) + 1;
    const pct = Math.min(100, ((val % 25) / 25) * 100 || 12);
    return `
      <div class="stat-row">
        <div class="stat-header">
          <span>${cat.icon} ${cat.name} <small style="color:var(--text-muted)">(${cat.en})</small></span>
          <span class="pixel-font" style="color:${cat.color}">LV.${levelStat} (${val})</span>
        </div>
        <div class="stat-track">
          <div class="stat-fill" style="width:${pct}%; background:${cat.color};"></div>
        </div>
      </div>
    `;
  }).join('');
}

function renderQuests() {
  const doneCount = getCompletedTodayCount();
  document.getElementById('dailyGoalCount').textContent = `${doneCount} / 3 ${doneCount >= 3 ? '🩷 הושג!' : ''}`;
  document.getElementById('dailyGoalBar').style.width = `${Math.min(100, Math.round((doneCount / 3) * 100))}%`;

  // Category filter pills
  const filtersEl = document.getElementById('categoryFilters');
  const filterItems = [['all', 'הכול ✨'], ...Object.entries(CATEGORIES).map(([k, v]) => [k, `${v.icon} ${v.name}`])];
  filtersEl.innerHTML = filterItems.map(([k, label]) => `
    <button class="filter-pill ${currentCategoryFilter === k ? 'active' : ''}" onclick="setCategoryFilter('${k}')">${label}</button>
  `).join('');

  // List
  const listEl = document.getElementById('questList');
  const filtered = state.tasks.filter(t => currentCategoryFilter === 'all' || t.category === currentCategoryFilter);
  // Sort incomplete first
  const sorted = [...filtered].sort((a, b) => Number(a.completed) - Number(b.completed));

  if (!sorted.length) {
    listEl.innerHTML = `<div style="text-align:center; padding:24px; color:var(--text-muted);">אין משימות בקטגוריה זו עדיין. לחצי על "+ משימה חדשה" 🌸</div>`;
  } else {
    listEl.innerHTML = sorted.map(t => {
      const cat = CATEGORIES[t.category] || CATEGORIES.vitality;
      return `
        <div class="quest-item ${t.completed ? 'completed' : ''}">
          <div class="quest-check" onclick="toggleTask('${t.id}')">${t.completed ? '✓' : ''}</div>
          <div class="quest-info">
            <div class="quest-title">${escapeHtml(t.title)}</div>
            <div class="quest-meta">
              <span class="cat-tag" style="background:${cat.color}">${cat.icon} ${cat.name}</span>
              <span class="reward-tag">+${t.xp} XP</span>
              <span class="reward-tag">+${t.coins} 🪙</span>
            </div>
          </div>
          <div class="quest-actions">
            <button class="mini-btn" onclick="openTaskModal('${t.id}')" title="עריכה">✏️</button>
            <button class="mini-btn" onclick="deleteTask('${t.id}')" title="מחיקה">🗑️</button>
          </div>
        </div>
      `;
    }).join('');
  }

  // Daily win input
  const today = getTodayStr();
  document.getElementById('dailyWinInput').value = (state.history[today] && state.history[today].winNote) || '';
}

function renderWardrobeAndShop() {
  // Wardrobe filters
  document.getElementById('wardrobeFilters').innerHTML = Object.entries(SLOT_LABELS).map(([k, label]) => `
    <button class="filter-pill ${currentWardrobeFilter === k ? 'active' : ''}" onclick="setWardrobeFilter('${k}')">${label}</button>
  `).join('');

  const ownedItems = ITEMS_CATALOG.filter(i => state.unlockedItems.includes(i.id) && (currentWardrobeFilter === 'all' || i.slot === currentWardrobeFilter));
  document.getElementById('wardrobeGrid').innerHTML = ownedItems.map(item => {
    const isEq = state.equipped[item.slot] === item.id;
    return `
      <div class="shop-item ${isEq ? 'equipped' : ''}">
        <div class="shop-icon">${item.icon}</div>
        <div>
          <div class="shop-name">${item.name}</div>
          <div class="shop-desc">${item.desc}</div>
        </div>
        <button class="${isEq ? 'btn-soft' : 'btn-pink'}" onclick="equipItem('${item.id}')">
          ${isEq ? '✓ לבוש כרגע' : 'הלבישי ✨'}
        </button>
      </div>
    `;
  }).join('');

  // Shop filters
  document.getElementById('shopFilters').innerHTML = Object.entries(SLOT_LABELS).map(([k, label]) => `
    <button class="filter-pill ${currentShopFilter === k ? 'active' : ''}" onclick="setShopFilter('${k}')">${label}</button>
  `).join('');

  const shopItems = ITEMS_CATALOG.filter(i => i.price > 0 && (currentShopFilter === 'all' || i.slot === currentShopFilter));
  document.getElementById('shopGrid').innerHTML = shopItems.map(item => {
    const owned = state.unlockedItems.includes(item.id);
    const isEq = state.equipped[item.slot] === item.id;
    const lockedByLvl = state.level < item.reqLevel;
    let btnHtml = '';
    if (isEq) {
      btnHtml = `<button class="btn-soft" disabled>✓ בשימוש</button>`;
    } else if (owned) {
      btnHtml = `<button class="btn-soft" onclick="equipItem('${item.id}')">נרכש • הלבישי</button>`;
    } else if (lockedByLvl) {
      btnHtml = `<button class="btn-soft" onclick="buyItem('${item.id}')">🔒 דרוש רמה ${item.reqLevel}</button>`;
    } else {
      btnHtml = `<button class="btn-pink" onclick="buyItem('${item.id}')">קני ב-${item.price} 🪙</button>`;
    }

    return `
      <div class="shop-item ${isEq ? 'equipped' : ''}">
        <div class="shop-icon">${item.icon}</div>
        <div>
          <div class="shop-name">${item.name}</div>
          <div class="shop-desc">${item.desc}</div>
        </div>
        ${btnHtml}
      </div>
    `;
  }).join('');
}

function renderCalendar() {
  document.getElementById('calStreak').textContent = state.streak;
  document.getElementById('calBestStreak').textContent = state.bestStreak;
  const totalHearts = Object.values(state.history).filter(h => h && h.goalMet).length;
  document.getElementById('calTotalHearts').textContent = totalHearts;

  const year = calViewDate.getFullYear();
  const month = calViewDate.getMonth();
  const monthNames = ['ינואר', 'פברואר', 'מרץ', 'אפריל', 'מאי', 'יוני', 'יולי', 'אוגוסט', 'ספטמבר', 'אוקטובר', 'נובמבר', 'דצמבר'];
  document.getElementById('calMonthTitle').textContent = `${monthNames[month]} ${year}`;

  const weekdays = ['א׳', 'ב׳', 'ג׳', 'ד׳', 'ה׳', 'ו׳', 'ש׳'];
  let html = weekdays.map(w => `<div class="cal-weekday">${w}</div>`).join('');

  const firstDay = new Date(year, month, 1).getDay();
  const daysInMonth = new Date(year, month + 1, 0).getDate();
  const todayStr = getTodayStr();

  for (let i = 0; i < firstDay; i++) {
    html += `<div class="cal-day empty"></div>`;
  }

  for (let d = 1; d <= daysInMonth; d++) {
    const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
    const hist = state.history[dateStr];
    const goalMet = hist && hist.goalMet;
    const isToday = dateStr === todayStr;
    html += `
      <div class="cal-day ${goalMet ? 'goal-met' : ''} ${isToday ? 'today' : ''}" onclick="selectCalDay('${dateStr}')">
        <span>${d}</span>
        ${goalMet ? '<span class="cal-heart">🩷</span>' : (hist && hist.winNote ? '<span class="cal-heart">✨</span>' : '')}
      </div>
    `;
  }

  document.getElementById('calGrid').innerHTML = html;
  selectCalDay(selectedCalDate, false);
}

function selectCalDay(dateStr, scroll = true) {
  selectedCalDate = dateStr;
  const hist = state.history[dateStr];
  const box = document.getElementById('calDayDetail');
  const [y, m, d] = dateStr.split('-');
  const niceDate = `${d}/${m}/${y}`;

  if (!hist) {
    box.innerHTML = `<strong>📅 ${niceDate}:</strong> לא נרשמה פעילות ביום זה עדיין 🌸`;
  } else {
    box.innerHTML = `
      <div><strong>📅 ${niceDate}</strong> ${hist.goalMet ? '• 🩷 הושג יעד הלב היומי!' : ''}</div>
      <div style="margin-top:4px;">משימות שהושלמו: <strong>${hist.completedCount || 0}</strong></div>
      ${hist.winNote ? `<div style="margin-top:6px; color:var(--pink-deep);">🌙 <strong>הצלחה קטנה:</strong> ${escapeHtml(hist.winNote)}</div>` : ''}
    `;
  }
}

function changeMonth(delta) {
  calViewDate = new Date(calViewDate.getFullYear(), calViewDate.getMonth() + delta, 1);
  renderCalendar();
}

function renderAll() {
  renderHeaderAndAvatarUI();
  renderStats();
  renderQuests();
  renderWardrobeAndShop();
  renderCalendar();
}

// ==========================================
// 8. NAVIGATION, SETTINGS & BACKUP
// ==========================================
function switchTab(tabName) {
  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.classList.toggle('active', btn.dataset.tab === tabName);
  });
  document.querySelectorAll('.tab-content').forEach(c => {
    c.classList.toggle('active', c.id === `tab-${tabName}`);
  });
}

function setCategoryFilter(cat) {
  currentCategoryFilter = cat;
  renderQuests();
}

function setWardrobeFilter(slot) {
  currentWardrobeFilter = slot;
  renderWardrobeAndShop();
}

function setShopFilter(slot) {
  currentShopFilter = slot;
  renderWardrobeAndShop();
}

function closeModal(id) {
  document.getElementById(id).classList.remove('open');
}

document.getElementById('openSettingsBtn').addEventListener('click', () => {
  document.getElementById('settingsModal').classList.add('open');
});

document.getElementById('soundToggleBtn').addEventListener('click', () => {
  state.soundEnabled = !state.soundEnabled;
  saveState();
  renderHeaderAndAvatarUI();
});

// Close modals when clicking backdrop
document.querySelectorAll('.modal-backdrop').forEach(bg => {
  bg.addEventListener('click', (e) => {
    if (e.target === bg) bg.classList.remove('open');
  });
});

function exportBackup() {
  const dataStr = JSON.stringify(state, null, 2);
  const blob = new Blob([dataStr], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `glow-up-rpg-backup-${getTodayStr()}.json`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
}

function importBackup(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    try {
      const parsed = JSON.parse(e.target.result);
      if (!parsed || typeof parsed.level !== 'number' || !Array.isArray(parsed.tasks)) {
        alert('קובץ הגיבוי אינו תקין 🙁');
        return;
      }
      const def = getDefaultState();
      state = {
        ...def,
        ...parsed,
        stats: { ...def.stats, ...(parsed.stats || {}) },
        equipped: { ...def.equipped, ...(parsed.equipped || {}) }
      };
      saveState();
      renderAll();
      closeModal('settingsModal');
      launchPinkConfetti();
      alert('הגיבוי שוחזר בהצלחה! 💖');
    } catch (err) {
      alert('שגיאה בקריאת קובץ הגיבוי.');
    }
  };
  reader.readAsText(file);
  event.target.value = '';
}

function resetDailyOnly() {
  if (!confirm('לאפס את סימוני המשימות של היום? (הנקודות, הרמה והפריטים יישמרו)')) return;
  state.tasks = state.tasks.map(t => ({ ...t, completed: false }));
  saveState();
  renderAll();
  closeModal('settingsModal');
}

function hardResetGame() {
  if (!confirm('האם את בטוחה שברצונך לאפס את כל המשחק מהתחלה? פעולה זו תמחק רמות, מטבעות והיסטוריה.')) return;
  state = getDefaultState();
  saveState();
  renderAll();
  closeModal('settingsModal');
}

function escapeHtml(str) {
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

// ==========================================
// 9. INIT
// ==========================================
checkNewDayReset();
renderAll();
requestAnimationFrame(drawAvatar);

// Periodically check if midnight passed while tab is open
setInterval(() => {
  const prev = state.lastActiveDate;
  checkNewDayReset();
  if (prev !== state.lastActiveDate) renderAll();
}, 60000);
</script>
</body>
</html>
