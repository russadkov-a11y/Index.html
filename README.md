<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Hero-stats · Полная версия с Бесконечной битвой</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
      background-color: #0d0d0d; color: #eee; min-height: 100vh;
      letter-spacing: -0.01em; transition: background-color 0.3s, color 0.3s;
      display: flex; flex-direction: column;
    }
    body.light { background-color: #f5f5f5; color: #1a1a1a; }
    nav {
      background-color: inherit; display: flex; align-items: center; justify-content: space-between;
      min-height: 52px; padding: 8px 20px; border-bottom: 1px solid rgba(128, 128, 128, 0.15);
      position: sticky; top: 0; z-index: 100; backdrop-filter: blur(8px);
      background-color: rgba(13, 13, 13, 0.8); flex-wrap: wrap; gap: 8px;
    }
    body.light nav { background-color: rgba(255, 255, 255, 0.9); border-bottom: 1px solid rgba(0, 0, 0, 0.15); }
    .logo { font-size: 1.3rem; font-weight: 700; letter-spacing: 0.04em; color: #e94560; cursor: pointer; display: flex; align-items: center; gap: 10px; }
    body.light .logo { color: #a93226; }
    .back-btn { background: none; border: 1px solid rgba(128, 128, 128, 0.3); color: #aaa; font-size: 0.8rem; cursor: pointer; border-radius: 8px; padding: 6px 14px; transition: 0.2s; font-family: inherit; display: none; }
    .back-btn.visible { display: block; }
    body.light .back-btn { color: #666; border-color: rgba(0,0,0,0.2); }
    .back-btn:hover { border-color: #e94560; color: #e94560; }
    .theme-toggle { background: rgba(255,255,255,0.03); border: 1px solid rgba(128, 128, 128, 0.2); color: #aaa; font-size: 0.85rem; cursor: pointer; border-radius: 10px; padding: 6px 12px; transition: 0.2s; display: flex; align-items: center; gap: 6px; font-family: inherit; }
    body.light .theme-toggle { background: rgba(0,0,0,0.03); color: #555; border-color: rgba(0,0,0,0.2); }
    .theme-toggle:hover { border-color: #e94560; color: #e94560; }
    .main-content { flex: 1; display: flex; flex-direction: column; transition: opacity 0.2s; }

    .home-screen { flex: 1; display: flex; align-items: center; justify-content: center; padding: 30px 20px; }
    .home-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; max-width: 600px; width: 100%; }
    .home-card { background: #141414; border-radius: 20px; padding: 40px 24px; text-align: center; cursor: pointer; transition: 0.25s; border: 1px solid rgba(255, 255, 255, 0.06); display: flex; flex-direction: column; align-items: center; gap: 16px; }
    body.light .home-card { background: #ffffff; border: 1px solid rgba(0, 0, 0, 0.1); box-shadow: 0 4px 20px rgba(0,0,0,0.06); }
    .home-card:hover { transform: translateY(-4px); border-color: #e94560; box-shadow: 0 8px 30px rgba(233, 69, 96, 0.2); }
    .home-card-icon { font-size: 3rem; }
    .home-card h3 { font-size: 1.1rem; font-weight: 600; }
    .home-card p { font-size: 0.78rem; color: #888; line-height: 1.5; }

    .game-container { max-width: 700px; margin: 0 auto; padding: 20px; width: 100%; }
    .selection-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin: 20px 0; }
    .select-card { background: #1e1e1e; padding: 15px; border-radius: 12px; text-align: center; cursor: pointer; border: 2px solid transparent; transition: 0.2s; }
    body.light .select-card { background: #ffffff; border: 1px solid rgba(0,0,0,0.1); }
    .select-card:hover { border-color: #e94560; background: #2a2a2a; }
    body.light .select-card:hover { background: #f0f0f0; }
    .select-card.selected { border-color: #2ecc71; background: #1a3a2a; }
    body.light .select-card.selected { background: #d4edda; }
    .arena { background: #141414; border-radius: 20px; padding: 20px; border: 2px solid rgba(255,255,255,0.06); }
    body.light .arena { background: #ffffff; border-color: rgba(0,0,0,0.1); box-shadow: 0 2px 12px rgba(0,0,0,0.05); }
    .fighter-card { background: #1e1e1e; padding: 15px; border-radius: 12px; margin: 10px 0; }
    body.light .fighter-card { background: #f5f5f5; }
    .stat-row { display: flex; justify-content: space-between; align-items: center; margin: 5px 0; }
    .stat-bar { height: 6px; background: #333; border-radius: 3px; flex: 1; margin: 0 10px; overflow: hidden; }
    body.light .stat-bar { background: #ddd; }
    .stat-fill { height: 100%; background: #e94560; transition: width 0.5s ease; }
    .attack-btn { background: #2a2a2a; border: 1px solid #444; color: #eee; padding: 8px 12px; border-radius: 6px; cursor: pointer; transition: 0.2s; font-size: 0.8rem; font-family: inherit; }
    body.light .attack-btn { background: #f0f0f0; border-color: #ccc; color: #1a1a1a; }
    .attack-btn:hover { background: #e94560; border-color: #e94560; color: #fff; }
    .commentary { background: #1a1a1a; padding: 10px; border-radius: 8px; margin: 10px 0; font-style: italic; color: #aaa; }
    body.light .commentary { background: #f0f0f0; color: #555; }
    .btn { padding: 14px 28px; border-radius: 12px; background-color: #e94560; color: #fff; border: none; font-size: 1rem; font-family: inherit; cursor: pointer; transition: 0.2s; font-weight: 600; box-shadow: 0 4px 12px rgba(233, 69, 96, 0.3); }
    .btn:hover { background-color: #c0392b; transform: translateY(-1px); }
    .btn:disabled { opacity: 0.4; cursor: default; transform: none; }

    .game-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; flex-wrap: wrap; gap: 10px; }
    .game-title { font-size: 1.4rem; font-weight: 700; letter-spacing: 0.04em; color: #e94560; text-transform: uppercase; }
    body.light .game-title { color: #a93226; }
    .difficulty-badge { font-size: 0.7rem; padding: 4px 10px; border-radius: 6px; font-weight: 600; }
    .difficulty-badge.easy { background: #2ecc71; color: #000; }
    .difficulty-badge.medium { background: #f39c12; color: #000; }
    .difficulty-badge.hard { background: #e74c3c; color: #fff; }
    .game-card-hint { background-color: #141414; border-radius: 16px; padding: 28px; border: 1px solid rgba(255, 255, 255, 0.06); margin-bottom: 20px; }
    body.light .game-card-hint { background-color: #ffffff; border: 1px solid rgba(0, 0, 0, 0.1); box-shadow: 0 4px 20px rgba(0,0,0,0.06); }
    .stat-display { font-size: 1.4rem; font-weight: 700; color: #e94560; text-align: center; margin: 10px 0 20px; background: rgba(233,69,96,0.08); padding: 12px; border-radius: 10px; }
    body.light .stat-display { color: #a93226; background: rgba(233,69,96,0.06); }
    .game-hero-card { background-color: #1e1e1e; padding: 24px 16px; border-radius: 14px; text-align: center; cursor: pointer; transition: 0.2s; border: 2px solid transparent; }
    body.light .game-hero-card { background-color: #f9f9f9; border: 2px solid rgba(0,0,0,0.08); }
    .game-hero-card:hover { border-color: #e94560; background-color: #2a2a2a; transform: translateY(-2px); }
    body.light .game-hero-card:hover { background-color: #f0f0f0; }
    .game-hero-card.selected { border-color: #2ecc71 !important; background: linear-gradient(145deg, #1a3a2a, #0f2a1a) !important; }
    body.light .game-hero-card.selected { background: linear-gradient(145deg, #d4edda, #c3e6cb) !important; color: #155724; }
    .game-hero-card.wrong { border-color: #e74c3c !important; background: linear-gradient(145deg, #3a1a1a, #2a0f0f) !important; }
    body.light .game-hero-card.wrong { background: linear-gradient(145deg, #f8d7da, #f5c6cb) !important; color: #721c24; }
    .game-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin: 20px 0; }
    .feedback { text-align: center; font-size: 1.1rem; margin: 15px 0; font-weight: 600; min-height: 30px; }
    .score-board { display: flex; justify-content: space-between; margin-bottom: 10px; font-size: 0.85rem; color: #aaa; flex-wrap: wrap; gap: 8px; }
    body.light .score-board { color: #666; }
    .score-badge { background: rgba(233,69,96,0.1); padding: 6px 12px; border-radius: 8px; font-weight: 600; color: #e94560; font-size: 0.8rem; }
    .guess-options { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 20px; }
    .guess-btn { background-color: #1e1e1e; border: 2px solid rgba(255, 255, 255, 0.08); color: #eee; padding: 14px; border-radius: 12px; cursor: pointer; transition: 0.2s; font-family: inherit; font-size: 0.9rem; font-weight: 500; }
    body.light .guess-btn { background-color: #f9f9f9; border: 2px solid rgba(0,0,0,0.1); color: #1a1a1a; }
    .guess-btn:hover { border-color: #e94560; transform: translateY(-1px); }
    .guess-btn:disabled { opacity: 0.6; cursor: default; transform: none; }
    .guess-btn.correct { border-color: #2ecc71 !important; background: #1a3a2a !important; color: #fff !important; }
    body.light .guess-btn.correct { background: #d4edda !important; color: #155724 !important; }
    .guess-btn.incorrect { border-color: #e74c3c !important; background: #3a1a1a !important; color: #fff !important; }
    body.light .guess-btn.incorrect { background: #f8d7da !important; color: #721c24 !important; }
    .hint-text { color: #aaa; font-size: 0.9rem; margin: 8px 0; padding: 10px 14px; background: rgba(255,255,255,0.03); border-radius: 8px; }
    body.light .hint-text { color: #555; background: rgba(0,0,0,0.03); }
    .hint-text strong { color: #e94560; font-weight: 600; }
    body.light .hint-text strong { color: #a93226; }
    .record-text { color: #f39c12; font-weight: 600; }
    .difficulty-select { padding: 7px 10px; border-radius: 8px; background-color: rgba(255, 255, 255, 0.04); color: #ccc; border: 1px solid rgba(255, 255, 255, 0.08); font-size: 0.72rem; font-family: inherit; cursor: pointer; }
    body.light .difficulty-select { background-color: #fff; color: #222; border: 1px solid rgba(0, 0, 0, 0.2); }

    /* Ростер */
    .roster-controls { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; padding: 12px 20px; border-bottom: 1px solid rgba(128, 128, 128, 0.1); }
    body.light .roster-controls { border-bottom-color: rgba(0,0,0,0.1); }
    .universe-select, .faction-select, .sort-select, .btn-reset { padding: 7px 10px; border-radius: 8px; background-color: rgba(255, 255, 255, 0.04); color: #ccc; border: 1px solid rgba(255, 255, 255, 0.08); font-size: 0.72rem; font-family: inherit; cursor: pointer; transition: 0.2s; white-space: nowrap; max-width: 130px; text-overflow: ellipsis; }
    body.light .universe-select, body.light .faction-select, body.light .sort-select, body.light .btn-reset { background-color: #fff; color: #222; border: 1px solid rgba(0, 0, 0, 0.2); }
    .universe-select:hover, .faction-select:hover, .sort-select:hover, .btn-reset:hover { border-color: #e94560; }
    .btn-reset { background-color: rgba(233,69,96,0.1); border-color: rgba(233,69,96,0.3); color: #e94560; }
    .btn-reset:hover { background-color: #e94560; color: #fff; }
    .search-input { padding: 7px 10px; border-radius: 8px; background-color: rgba(255, 255, 255, 0.04); border: 1px solid rgba(255, 255, 255, 0.08); color: #eee; font-size: 0.72rem; width: 110px; outline: none; }
    body.light .search-input { background-color: #fff; color: #111; border: 1px solid rgba(0, 0, 0, 0.2); }
    .roster-section { max-width: 600px; margin: 0 auto; padding: 20px; width: 100%; }
    .hero-list { display: flex; flex-direction: column; gap: 2px; background-color: rgba(255, 255, 255, 0.04); border-radius: 12px; overflow: hidden; }
    body.light .hero-list { background-color: rgba(0, 0, 0, 0.06); }
    .hero-item { background-color: #141414; padding: 14px 18px; display: flex; align-items: center; justify-content: space-between; cursor: pointer; transition: background 0.15s; border: none; gap: 10px; border-left: 3px solid transparent; }
    body.light .hero-item { background-color: #ffffff; border-bottom: 1px solid rgba(0, 0, 0, 0.06); }
    .hero-item:hover { background-color: #1e1e1e; }
    body.light .hero-item:hover { background-color: #f5f5f5; }
    .hero-item.selected { background-color: #1c1c1c; box-shadow: inset 3px 0 0 #e94560; }
    body.light .hero-item.selected { background-color: #f9f9f9; }
    .hero-left { display: flex; align-items: center; gap: 12px; }
    .hero-avatar { width: 38px; height: 38px; border-radius: 8px; background: #1e1e1e; display: flex; align-items: center; justify-content: center; font-size: 0.72rem; font-weight: 700; color: #e94560; border: 1px solid rgba(255, 255, 255, 0.06); text-transform: uppercase; flex-shrink: 0; }
    body.light .hero-avatar { background: #eee; color: #a93226; border-color: rgba(0,0,0,0.12); }
    .hero-name { font-weight: 500; display: flex; flex-direction: column; color: #ddd; }
    body.light .hero-name { color: #1a1a1a; }
    .hero-universe { font-size: 0.6rem; color: #888; }
    .hero-stat-value { font-family: 'JetBrains Mono', monospace; font-weight: 600; color: #e94560; background: rgba(233,69,96,0.1); padding: 4px 10px; border-radius: 6px; font-size: 0.8rem; }
    .hero-details { display: none; background: #181818; padding: 18px; border-top: 1px solid rgba(255,255,255,0.05); }
    body.light .hero-details { background: #f0f0f0; }
    .hero-details.open { display: block; }
    .stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px 8px; }
    .stat-cell { text-align: center; padding: 8px 4px; background: rgba(255,255,255,0.02); border-radius: 8px; }
    body.light .stat-cell { background: rgba(0,0,0,0.02); }
    .stat-label { display: block; font-size: 0.6rem; text-transform: uppercase; color: #777; margin-bottom: 4px; }
    .stat-value { display: block; font-family: 'JetBrains Mono', monospace; font-weight: 700; font-size: 0.9rem; }
    .comparison-panel { background: #141414; border-radius: 12px; margin-bottom: 20px; padding: 18px; display: none; border: 1px solid rgba(255,255,255,0.06); }
    body.light .comparison-panel { background: #fff; border: 1px solid rgba(0,0,0,0.1); }
    .comparison-panel.active { display: block; }
    .comparison-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .progress-bg { background: #2a2a2a; height: 4px; border-radius: 4px; margin-top: 4px; overflow: hidden; }
    body.light .progress-bg { background: #ddd; }
    .progress-fill { height: 4px; border-radius: 4px; background: #e94560; transition: width 0.3s ease; }
    .alignment-indicator { display: inline-block; width: 8px; height: 8px; border-radius: 50%; margin-right: 4px; }
    .alignment-indicator.hero { background-color: #2ecc71; box-shadow: 0 0 6px rgba(46, 204, 113, 0.4); }
    .alignment-indicator.villain { background-color: #e74c3c; box-shadow: 0 0 6px rgba(231, 76, 60, 0.4); }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    .fade-in { animation: fadeIn 0.3s ease; }

    .endless-badge { background: #8e44ad; color: #fff; padding: 4px 10px; border-radius: 6px; font-size: 0.7rem; font-weight: 600; animation: pulse 2s infinite; }
    @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.6; } }

    @media (max-width: 600px) { .home-grid, .selection-grid, .game-grid, .guess-options { grid-template-columns: 1fr; } .stats-grid { grid-template-columns: repeat(3, 1fr); } }
  </style>
</head>
<body>
<nav>
  <div class="logo" id="navLogo">📊 Hero-stats</div>
  <button class="back-btn" id="backBtn">← Назад</button>
  <button id="themeToggle" class="theme-toggle">☀️ Светлая тема</button>
</nav>
<div id="mainContent" class="main-content"></div>
<script>
  (function() {
    const heroes = [
      { name: "Тор", abbr: "Т", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 300, strength: 850, speed: 700, charisma: 650, durability: 880, bloodlust: 620, instinct: 500, tactics: 700, determination: 500 } },
      { name: "Халк", abbr: "Х", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 80, strength: 960, speed: 380, charisma: 150, durability: 990, bloodlust: 920, instinct: 850, tactics: 200, determination: 400 } },
      { name: "Железный человек", abbr: "ЖЧ", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 990, strength: 620, speed: 680, charisma: 720, durability: 650, bloodlust: 280, instinct: 450, tactics: 820, determination: 750 } },
      { name: "Капитан Америка", abbr: "КА", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 350, strength: 350, speed: 300, charisma: 920, durability: 500, bloodlust: 220, instinct: 600, tactics: 950, determination: 880 } },
      { name: "Чёрная вдова", abbr: "ЧВ", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 480, strength: 120, speed: 380, charisma: 680, durability: 150, bloodlust: 450, instinct: 700, tactics: 750, determination: 620 } },
      { name: "Соколиный глаз", abbr: "СГ", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 300, strength: 100, speed: 250, charisma: 280, durability: 120, bloodlust: 350, instinct: 650, tactics: 700, determination: 500 } },
      { name: "Вижн", abbr: "В", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 880, strength: 720, speed: 620, charisma: 350, durability: 780, bloodlust: 80, instinct: 300, tactics: 650, determination: 400 } },
      { name: "Алая ведьма", abbr: "АВ", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 550, strength: 820, speed: 500, charisma: 550, durability: 350, bloodlust: 650, instinct: 600, tactics: 350, determination: 350 } },
      { name: "Человек-муравей", abbr: "ЧМ", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 520, strength: 150, speed: 280, charisma: 600, durability: 250, bloodlust: 120, instinct: 500, tactics: 450, determination: 680 } },
      { name: "Чёрная пантера", abbr: "ЧП", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 620, strength: 500, speed: 650, charisma: 750, durability: 580, bloodlust: 300, instinct: 700, tactics: 800, determination: 600 } },
      { name: "Человек-паук", abbr: "ЧПк", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 650, strength: 450, speed: 820, charisma: 680, durability: 350, bloodlust: 100, instinct: 920, tactics: 500, determination: 720 } },
      { name: "Доктор Стрэндж", abbr: "ДС", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 850, strength: 100, speed: 500, charisma: 600, durability: 350, bloodlust: 80, instinct: 350, tactics: 400, determination: 500 } },
      { name: "Воитель", abbr: "ВТ", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 300, strength: 650, speed: 520, charisma: 400, durability: 620, bloodlust: 380, instinct: 400, tactics: 650, determination: 450 } },
      { name: "Сокол", abbr: "С", universe: "Marvel", faction: "Мстители", alignment: "hero", stats: { intelligence: 350, strength: 250, speed: 620, charisma: 500, durability: 280, bloodlust: 180, instinct: 550, tactics: 600, determination: 520 } },
      { name: "Локи", abbr: "Л", universe: "Marvel", faction: "Мстители", alignment: "villain", stats: { intelligence: 880, strength: 350, speed: 500, charisma: 850, durability: 500, bloodlust: 450, instinct: 700, tactics: 600, determination: 500 } },
      { name: "Танос", abbr: "ТН", universe: "Marvel", faction: "Мстители", alignment: "villain", stats: { intelligence: 820, strength: 985, speed: 350, charisma: 780, durability: 990, bloodlust: 960, instinct: 500, tactics: 900, determination: 700 } },
      { name: "Альтрон", abbr: "А", universe: "Marvel", faction: "Мстители", alignment: "villain", stats: { intelligence: 850, strength: 780, speed: 600, charisma: 180, durability: 850, bloodlust: 850, instinct: 200, tactics: 700, determination: 150 } },
      { name: "Красный Череп", abbr: "КЧ", universe: "Marvel", faction: "Мстители", alignment: "villain", stats: { intelligence: 720, strength: 250, speed: 250, charisma: 500, durability: 220, bloodlust: 820, instinct: 350, tactics: 650, determination: 450 } },
      { name: "Хела", abbr: "ХЛ", universe: "Marvel", faction: "Мстители", alignment: "villain", stats: { intelligence: 550, strength: 900, speed: 650, charisma: 750, durability: 880, bloodlust: 920, instinct: 500, tactics: 750, determination: 280 } },
      { name: "Барон Земо", abbr: "БЗ", universe: "Marvel", faction: "Мстители", alignment: "villain", stats: { intelligence: 820, strength: 120, speed: 220, charisma: 450, durability: 150, bloodlust: 550, instinct: 400, tactics: 780, determination: 350 } },
      { name: "Росомаха", abbr: "Р", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 300, strength: 380, speed: 350, charisma: 350, durability: 880, bloodlust: 820, instinct: 920, tactics: 450, determination: 500 } },
      { name: "Циклоп", abbr: "Ц", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 380, strength: 220, speed: 280, charisma: 600, durability: 250, bloodlust: 250, instinct: 400, tactics: 700, determination: 400 } },
      { name: "Шторм", abbr: "Ш", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 400, strength: 550, speed: 620, charisma: 780, durability: 350, bloodlust: 350, instinct: 600, tactics: 600, determination: 450 } },
      { name: "Джин Грей", abbr: "ДГ", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 550, strength: 820, speed: 550, charisma: 680, durability: 450, bloodlust: 450, instinct: 650, tactics: 400, determination: 380 } },
      { name: "Профессор Икс", abbr: "ПИ", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 990, strength: 5, speed: 5, charisma: 880, durability: 10, bloodlust: 2, instinct: 100, tactics: 850, determination: 600 } },
      { name: "Зверь", abbr: "З", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 900, strength: 350, speed: 450, charisma: 400, durability: 300, bloodlust: 180, instinct: 500, tactics: 500, determination: 380 } },
      { name: "Человек-лёд", abbr: "ЧЛ", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 280, strength: 450, speed: 350, charisma: 500, durability: 500, bloodlust: 150, instinct: 400, tactics: 350, determination: 420 } },
      { name: "Колосс", abbr: "К", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 200, strength: 820, speed: 150, charisma: 280, durability: 850, bloodlust: 300, instinct: 300, tactics: 350, determination: 300 } },
      { name: "Роуг", abbr: "РГ", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 250, strength: 620, speed: 280, charisma: 480, durability: 550, bloodlust: 350, instinct: 500, tactics: 300, determination: 350 } },
      { name: "Гамбит", abbr: "Г", universe: "Marvel", faction: "Люди Икс", alignment: "hero", stats: { intelligence: 300, strength: 150, speed: 500, charisma: 800, durability: 180, bloodlust: 200, instinct: 600, tactics: 550, determination: 600 } },
      { name: "Магнето", abbr: "М", universe: "Marvel", faction: "Люди Икс", alignment: "villain", stats: { intelligence: 850, strength: 800, speed: 500, charisma: 850, durability: 620, bloodlust: 620, instinct: 550, tactics: 700, determination: 400 } },
      { name: "Мистик", abbr: "МС", universe: "Marvel", faction: "Люди Икс", alignment: "villain", stats: { intelligence: 500, strength: 150, speed: 480, charisma: 450, durability: 220, bloodlust: 450, instinct: 750, tactics: 650, determination: 450 } },
      { name: "Саблезубый", abbr: "СЗ", universe: "Marvel", faction: "Люди Икс", alignment: "villain", stats: { intelligence: 120, strength: 550, speed: 500, charisma: 100, durability: 800, bloodlust: 920, instinct: 850, tactics: 350, determination: 250 } },
      { name: "Джаггернаут", abbr: "Д", universe: "Marvel", faction: "Люди Икс", alignment: "villain", stats: { intelligence: 80, strength: 950, speed: 250, charisma: 80, durability: 990, bloodlust: 850, instinct: 200, tactics: 150, determination: 180 } },
      { name: "Апокалипсис", abbr: "АП", universe: "Marvel", faction: "Люди Икс", alignment: "villain", stats: { intelligence: 850, strength: 900, speed: 500, charisma: 780, durability: 960, bloodlust: 920, instinct: 600, tactics: 850, determination: 500 } },
      { name: "Мистер Фантастик", abbr: "МФ", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "hero", stats: { intelligence: 990, strength: 80, speed: 120, charisma: 500, durability: 350, bloodlust: 20, instinct: 300, tactics: 600, determination: 350 } },
      { name: "Невидимая леди", abbr: "НЛ", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "hero", stats: { intelligence: 550, strength: 250, speed: 220, charisma: 550, durability: 400, bloodlust: 100, instinct: 500, tactics: 500, determination: 420 } },
      { name: "Человек-факел", abbr: "ЧФ", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "hero", stats: { intelligence: 250, strength: 300, speed: 820, charisma: 600, durability: 280, bloodlust: 180, instinct: 450, tactics: 300, determination: 380 } },
      { name: "Существо", abbr: "СЩ", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "hero", stats: { intelligence: 120, strength: 850, speed: 100, charisma: 200, durability: 900, bloodlust: 500, instinct: 350, tactics: 300, determination: 180 } },
      { name: "Доктор Дум", abbr: "ДД", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "villain", stats: { intelligence: 990, strength: 450, speed: 280, charisma: 820, durability: 700, bloodlust: 650, instinct: 500, tactics: 850, determination: 350 } },
      { name: "Галактус", abbr: "ГЛ", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "villain", stats: { intelligence: 950, strength: 999, speed: 680, charisma: 880, durability: 999, bloodlust: 750, instinct: 600, tactics: 700, determination: 650 } },
      { name: "Серебряный Сёрфер", abbr: "СС", universe: "Marvel", faction: "Фантастическая четвёрка", alignment: "hero", stats: { intelligence: 650, strength: 850, speed: 999, charisma: 400, durability: 850, bloodlust: 150, instinct: 550, tactics: 400, determination: 400 } },
      { name: "Звёздный Лорд", abbr: "ЗЛ", universe: "Marvel", faction: "Стражи Галактики", alignment: "hero", stats: { intelligence: 300, strength: 150, speed: 280, charisma: 780, durability: 180, bloodlust: 200, instinct: 500, tactics: 450, determination: 820 } },
      { name: "Гамора", abbr: "ГМ", universe: "Marvel", faction: "Стражи Галактики", alignment: "hero", stats: { intelligence: 280, strength: 250, speed: 450, charisma: 300, durability: 250, bloodlust: 500, instinct: 550, tactics: 600, determination: 380 } },
      { name: "Дракс Разрушитель", abbr: "ДР", universe: "Marvel", faction: "Стражи Галактики", alignment: "hero", stats: { intelligence: 80, strength: 800, speed: 200, charisma: 120, durability: 750, bloodlust: 850, instinct: 600, tactics: 200, determination: 200 } },
      { name: "Ракета", abbr: "РК", universe: "Marvel", faction: "Стражи Галактики", alignment: "hero", stats: { intelligence: 820, strength: 50, speed: 250, charisma: 400, durability: 100, bloodlust: 350, instinct: 500, tactics: 600, determination: 550 } },
      { name: "Грут", abbr: "ГР", universe: "Marvel", faction: "Стражи Галактики", alignment: "hero", stats: { intelligence: 100, strength: 750, speed: 80, charisma: 300, durability: 850, bloodlust: 350, instinct: 400, tactics: 150, determination: 250 } },
      { name: "Ронан Обвинитель", abbr: "РО", universe: "Marvel", faction: "Стражи Галактики", alignment: "villain", stats: { intelligence: 400, strength: 800, speed: 250, charisma: 500, durability: 700, bloodlust: 850, instinct: 350, tactics: 600, determination: 150 } },
      { name: "Небула", abbr: "НБ", universe: "Marvel", faction: "Стражи Галактики", alignment: "villain", stats: { intelligence: 280, strength: 300, speed: 500, charisma: 100, durability: 400, bloodlust: 700, instinct: 500, tactics: 500, determination: 200 } },
      { name: "Эго", abbr: "ЭГ", universe: "Marvel", faction: "Стражи Галактики", alignment: "villain", stats: { intelligence: 880, strength: 900, speed: 500, charisma: 650, durability: 950, bloodlust: 820, instinct: 450, tactics: 650, determination: 350 } },
      { name: "Билли Бутчер", abbr: "ББ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 550, strength: 720, speed: 500, charisma: 820, durability: 700, bloodlust: 920, instinct: 650, tactics: 750, determination: 960 } },
      { name: "Хьюи Кэмпбелл", abbr: "ХК", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 300, strength: 30, speed: 250, charisma: 400, durability: 50, bloodlust: 100, instinct: 350, tactics: 200, determination: 750 } },
      { name: "Молоко Матери", abbr: "ММ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 280, strength: 350, speed: 250, charisma: 500, durability: 400, bloodlust: 350, instinct: 400, tactics: 550, determination: 680 } },
      { name: "Французик", abbr: "ФР", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 500, strength: 120, speed: 250, charisma: 500, durability: 150, bloodlust: 400, instinct: 450, tactics: 500, determination: 550 } },
      { name: "Кимико", abbr: "КМ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 150, strength: 620, speed: 500, charisma: 80, durability: 550, bloodlust: 820, instinct: 750, tactics: 350, determination: 750 } },
      { name: "Королева Мейв", abbr: "КМВ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 250, strength: 700, speed: 500, charisma: 400, durability: 700, bloodlust: 450, instinct: 500, tactics: 550, determination: 550 } },
      { name: "Старлайт", abbr: "СТ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 220, strength: 250, speed: 250, charisma: 550, durability: 250, bloodlust: 100, instinct: 400, tactics: 250, determination: 620 } },
      { name: "Солдатик", abbr: "СЛ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 250, strength: 850, speed: 480, charisma: 550, durability: 850, bloodlust: 750, instinct: 500, tactics: 650, determination: 600 } },
      { name: "Райан Бутчер", abbr: "РБ", universe: "Пацаны", faction: "Пацаны", alignment: "hero", stats: { intelligence: 80, strength: 400, speed: 280, charisma: 150, durability: 350, bloodlust: 120, instinct: 300, tactics: 50, determination: 400 } },
      { name: "Хоумлендер", abbr: "ХЛД", universe: "Пацаны", faction: "Пацаны", alignment: "villain", stats: { intelligence: 400, strength: 940, speed: 880, charisma: 650, durability: 950, bloodlust: 990, instinct: 350, tactics: 250, determination: 150 } },
      { name: "Поезд-А", abbr: "ПА", universe: "Пацаны", faction: "Пацаны", alignment: "villain", stats: { intelligence: 120, strength: 250, speed: 990, charisma: 250, durability: 200, bloodlust: 350, instinct: 300, tactics: 100, determination: 180 } },
      { name: "Блэк Нуар", abbr: "БН", universe: "Пацаны", faction: "Пацаны", alignment: "villain", stats: { intelligence: 150, strength: 650, speed: 550, charisma: 30, durability: 750, bloodlust: 850, instinct: 550, tactics: 600, determination: 450 } },
      { name: "Штормфронт", abbr: "ШТ", universe: "Пацаны", faction: "Пацаны", alignment: "villain", stats: { intelligence: 350, strength: 800, speed: 750, charisma: 550, durability: 800, bloodlust: 920, instinct: 450, tactics: 400, determination: 380 } },
      { name: "Глубина", abbr: "ГЛБ", universe: "Пацаны", faction: "Пацаны", alignment: "villain", stats: { intelligence: 100, strength: 300, speed: 350, charisma: 50, durability: 300, bloodlust: 400, instinct: 300, tactics: 150, determination: 200 } }
    ];
    const factionColors = { "Мстители": "#e94560", "Люди Икс": "#f39c12", "Фантастическая четвёрка": "#2980b9", "Стражи Галактики": "#e74c3c", "Пацаны": "#2ecc71" };
    const statLabels = { intelligence: 'Интеллект', strength: 'Сила', speed: 'Скорость', charisma: 'Харизма', durability: 'Стойкость', bloodlust: 'Кровожадность', instinct: 'Инстинкты', tactics: 'Тактика', determination: 'Решимость' };
    const statKeys = Object.keys(statLabels);
    heroes.forEach(h => { const s = h.stats; h.overall = Math.round(Object.values(s).reduce((a,b)=>a+b,0) / Object.keys(s).length / 10); });

    let navigationStack = ['home'];
    const mainContent = document.getElementById('mainContent'), backBtn = document.getElementById('backBtn'), navLogo = document.getElementById('navLogo');
    function pushScreen(s) { navigationStack.push(s); updateBackButton(); }
    function popScreen() { if (navigationStack.length > 1) { navigationStack.pop(); updateBackButton(); return navigationStack[navigationStack.length - 1]; } return 'home'; }
    function updateBackButton() { backBtn.classList.toggle('visible', navigationStack.length > 1); }
    navLogo.addEventListener('click', () => { navigationStack = ['home']; updateBackButton(); renderHome(); });
    backBtn.addEventListener('click', () => { const p = popScreen(); if (p === 'home') renderHome(); else if (p === 'games') renderGames(); else if (p === 'roster') renderRoster(); else if (p === 'rumbleSetup') renderRumbleSetup(); else if (p === 'whoIsStronger') renderWhoIsStronger(); else if (p === 'guessWho') renderGuessWho(); });

    function loadRecord(key) { return parseInt(localStorage.getItem(key) || '0'); }
    function saveRecord(key, val) { localStorage.setItem(key, val); }

    function transition(callback) { mainContent.style.opacity = '0'; setTimeout(() => { callback(); mainContent.style.opacity = '1'; }, 150); }

    function renderHome() {
      transition(() => { mainContent.innerHTML = `<div class="home-screen fade-in"><div class="home-grid"><div class="home-card" id="btnRoster"><div class="home-card-icon">📋</div><h3>Ростер</h3><p>60 персонажей,<br>сравнение и фильтры</p></div><div class="home-card" id="btnGames"><div class="home-card-icon">🎮</div><h3>Мини-игры</h3><p>Три режима<br>для проверки знаний</p></div></div></div>`; document.getElementById('btnRoster').addEventListener('click', () => { pushScreen('roster'); renderRoster(); }); document.getElementById('btnGames').addEventListener('click', () => { pushScreen('games'); renderGames(); }); });
    }

    function renderGames() {
      transition(() => { mainContent.innerHTML = `<div class="home-screen fade-in"><div class="home-grid"><div class="home-card" id="btnWhoIsStronger"><div class="home-card-icon">⚔️</div><h3>Кто сильнее?</h3><p>Угадайте, у кого<br>выше параметр</p></div><div class="home-card" id="btnGuessWho"><div class="home-card-icon">🔍</div><h3>Угадай персонажа</h3><p>Три подсказки,<br>четыре варианта</p></div><div class="home-card" id="btnRumble" style="grid-column: span 2;"><div class="home-card-icon">👑</div><h3>Королевская битва</h3><p>Выберите бойца<br>и выживите!</p></div></div></div>`; document.getElementById('btnWhoIsStronger').addEventListener('click', () => { pushScreen('whoIsStronger'); renderWhoIsStronger(); }); document.getElementById('btnGuessWho').addEventListener('click', () => { pushScreen('guessWho'); renderGuessWho(); }); document.getElementById('btnRumble').addEventListener('click', () => { pushScreen('rumbleSetup'); renderRumbleSetup(); }); });
    }

    // ===== РОСТЕР =====
    let selectedHeroes = [], currentSortKey = 'overall', currentFilter = '', currentUniverse = 'all', currentFaction = 'all';
    function updateFactionFilter() { const ff = document.getElementById('factionFilter'); if (!ff) return; const cv = ff.value; ff.innerHTML = '<option value="all">Все фракции</option>'; let factions = currentUniverse === 'all' ? ['Мстители', 'Люди Икс', 'Стражи Галактики', 'Фантастическая четвёрка', 'Пацаны'] : currentUniverse === 'Marvel' ? ['Мстители', 'Люди Икс', 'Стражи Галактики', 'Фантастическая четвёрка'] : ['Пацаны']; factions.forEach(f => { const o = document.createElement('option'); o.value = f; o.textContent = f; ff.appendChild(o); }); ff.value = factions.includes(cv) ? cv : 'all'; if (!factions.includes(cv)) currentFaction = 'all'; }
    function getStatValue(h, k) { return k === 'overall' ? h.overall : h.stats[k]; }
    function renderComparison() { const cp = document.getElementById('comparisonPanel'); if (!cp) return; if (selectedHeroes.length !== 2) { cp.classList.remove('active'); cp.innerHTML = ''; return; } const [h1, h2] = selectedHeroes; cp.classList.add('active'); let html = `<div style="display:flex; justify-content:space-between; margin-bottom:14px; font-size:1rem;"><strong>${h1.name}</strong><span style="color:#e94560;">VS</span><strong>${h2.name}</strong></div><div class="comparison-grid">`; [h1, h2].forEach(h => { html += `<div>`; statKeys.forEach(k => { const v = h.stats[k], o = h === h1 ? h2.stats[k] : h1.stats[k], w = v > o, tie = v === o; html += `<div style="display:flex; justify-content:space-between; font-size:0.72rem; margin-bottom:2px;"><span style="color:#888;">${statLabels[k]}</span><span style="color:${tie?'#888':(w?'#e94560':'#555')}; font-weight:600;">${v}${tie?' ≈':(w?' ▲':'')}</span></div><div class="progress-bg"><div class="progress-fill" style="width:${v/10}%;"></div></div>`; }); html += `</div>`; }); html += `</div>`; cp.innerHTML = html; }
    function resetSelection() { selectedHeroes = []; document.querySelectorAll('.hero-item').forEach(e => e.classList.remove('selected')); document.querySelectorAll('.hero-details').forEach(e => e.classList.remove('open')); const cp = document.getElementById('comparisonPanel'); if (cp) { cp.classList.remove('active'); cp.innerHTML = ''; } }
    function renderHeroes(list) { const hl = document.getElementById('heroList'); if (!hl) return; hl.innerHTML = ''; list.forEach((hero, idx) => { const item = document.createElement('div'); item.className = 'hero-item fade-in'; const color = factionColors[hero.faction] || '#e94560'; item.style.borderLeftColor = color; if (selectedHeroes.includes(hero)) item.classList.add('selected'); const dv = getStatValue(hero, currentSortKey); let rb = idx === 0 ? '🥇' : idx === 1 ? '🥈' : idx === 2 ? '🥉' : ''; const ac = hero.alignment === 'hero' ? 'hero' : 'villain'; item.innerHTML = `<div class="hero-left"><div class="hero-avatar" style="color:${color}; border-color:${color};">${hero.abbr}</div><div class="hero-name"><span style="display:flex; align-items:center; gap:4px;"><span class="alignment-indicator ${ac}"></span>${hero.name}</span><span class="hero-universe">${hero.universe} · ${hero.faction}</span></div></div><span class="hero-stat-value">${dv} ${rb}</span>`; item.addEventListener('click', () => { if (selectedHeroes.includes(hero)) { resetSelection(); return; } if (selectedHeroes.length >= 2) return; selectedHeroes.push(hero); item.classList.add('selected'); renderComparison(); const d = document.createElement('div'); d.className = 'hero-details open fade-in'; d.innerHTML = '<div class="stats-grid">' + statKeys.map(k => { const v = hero.stats[k]; const cs = v >= 670 ? '#27ae60' : (v >= 340 ? '#d4a017' : '#e94560'); return `<div class="stat-cell"><span class="stat-label">${statLabels[k]}</span><span class="stat-value" style="color:${cs}">${v}</span></div>`; }).join('') + '</div>'; item.after(d); }); hl.appendChild(item); }); }
    function sortAndFilter() { let filtered = heroes.filter(h => h.name.toLowerCase().includes(currentFilter.toLowerCase())); if (currentUniverse !== 'all') filtered = filtered.filter(h => h.universe === currentUniverse); if (currentFaction !== 'all') filtered = filtered.filter(h => h.faction === currentFaction); renderHeroes([...filtered].sort((a,b) => currentSortKey === 'overall' ? b.overall - a.overall : b.stats[currentSortKey] - a.stats[currentSortKey])); }
    function renderRoster() {
      transition(() => { mainContent.innerHTML = `<div class="roster-controls"><input type="text" id="searchInput" class="search-input" placeholder="Поиск..."><select id="universeFilter" class="universe-select"><option value="all">Все вселенные</option><option value="Marvel">Marvel</option><option value="Пацаны">Пацаны</option></select><select id="factionFilter" class="faction-select"><option value="all">Все фракции</option></select><select id="sortSelect" class="sort-select"><option value="overall">Общий</option><option value="intelligence">Интеллект</option><option value="strength">Сила</option><option value="speed">Скорость</option><option value="charisma">Харизма</option><option value="durability">Стойкость</option><option value="bloodlust">Кровожадность</option><option value="instinct">Инстинкты</option><option value="tactics">Тактика</option><option value="determination">Решимость</option></select><button id="btnReset" class="btn-reset">Сброс</button></div><div class="roster-section fade-in"><div id="comparisonPanel" class="comparison-panel"></div><div id="heroList" class="hero-list"></div><div style="text-align:center; color:#888; margin-top:20px;">🟢 Герой · 🔴 Злодей · Выберите двух для сравнения</div></div>`; updateFactionFilter(); document.getElementById('sortSelect').value = currentSortKey; document.getElementById('universeFilter').value = currentUniverse; document.getElementById('factionFilter').value = currentFaction; document.getElementById('searchInput').addEventListener('input', e => { currentFilter = e.target.value; sortAndFilter(); }); document.getElementById('universeFilter').addEventListener('change', e => { currentUniverse = e.target.value; updateFactionFilter(); currentFaction = document.getElementById('factionFilter').value; sortAndFilter(); }); document.getElementById('factionFilter').addEventListener('change', e => { currentFaction = e.target.value; sortAndFilter(); }); document.getElementById('sortSelect').addEventListener('change', e => { currentSortKey = e.target.value; localStorage.setItem('heroSortKey', currentSortKey); sortAndFilter(); }); document.getElementById('btnReset').addEventListener('click', resetSelection); sortAndFilter(); });
    }

    // ===== КТО СИЛЬНЕЕ? =====
    function renderWhoIsStronger() {
      let difficulty = localStorage.getItem('whoIsStrongerDifficulty') || 'easy';
      let record = loadRecord('whoIsStrongerRecord_' + difficulty);
      let state = { score: 0, lives: 3, hero1: null, hero2: null, stat: null, answered: false, streak: 0, bestStreak: loadRecord('whoIsStrongerStreak_' + difficulty) };
      function getPair() {
        let pool = [...heroes];
        if (difficulty === 'easy') { const a = pool.filter(h => h.universe === 'Marvel'); const b = pool.filter(h => h.universe === 'Пацаны'); if (a.length && b.length) return [a[Math.floor(Math.random() * a.length)], b[Math.floor(Math.random() * b.length)]]; }
        else if (difficulty === 'medium') { const factions = [...new Set(pool.map(h => h.faction))]; const f1 = factions[Math.floor(Math.random() * factions.length)]; let f2 = factions[Math.floor(Math.random() * factions.length)]; while (f2 === f1 && factions.length > 1) f2 = factions[Math.floor(Math.random() * factions.length)]; const a = pool.filter(h => h.faction === f1); const b = pool.filter(h => h.faction === f2); if (a.length && b.length) return [a[Math.floor(Math.random() * a.length)], b[Math.floor(Math.random() * b.length)]]; }
        else if (difficulty === 'hard') { const factions = [...new Set(pool.map(h => h.faction))]; const f = factions[Math.floor(Math.random() * factions.length)]; const same = pool.filter(h => h.faction === f); if (same.length >= 2) { const i1 = Math.floor(Math.random() * same.length); let i2 = Math.floor(Math.random() * same.length); while (i2 === i1) i2 = Math.floor(Math.random() * same.length); return [same[i1], same[i2]]; } }
        const s = [...pool].sort(() => Math.random() - 0.5); return [s[0], s[1]];
      }
      function newRound() { state.answered = false; const pair = getPair(); state.hero1 = pair[0]; state.hero2 = pair[1]; state.stat = statKeys[Math.floor(Math.random() * statKeys.length)]; }
      newRound();
      function updateUI() {
        mainContent.innerHTML = `<div class="game-container fade-in"><div class="game-header"><div class="game-title">Кто сильнее?</div><div style="display:flex; gap:8px; align-items:center;"><select id="difficultySelect" class="difficulty-select"><option value="easy" ${difficulty==='easy'?'selected':''}>Лёгкий</option><option value="medium" ${difficulty==='medium'?'selected':''}>Средний</option><option value="hard" ${difficulty==='hard'?'selected':''}>Сложный</option></select><span class="difficulty-badge ${difficulty}">${difficulty==='easy'?'Лёгкий':difficulty==='medium'?'Средний':'Сложный'}</span></div></div><div class="score-board"><div class="score-badge">⭐ ${state.score}</div><div>❤️ ${'❤️'.repeat(state.lives)}</div><div>🔥 Серия: ${state.streak}</div><div class="record-text">🏆 Рекорд: ${record}</div></div><div class="stat-display">${statLabels[state.stat]}</div><div class="game-grid"><div class="game-hero-card" id="hero1" style="pointer-events:${state.answered ? 'none' : 'auto'}"><div class="game-hero-avatar">${state.hero1.abbr}</div><div style="font-weight:600;">${state.hero1.name}</div><div style="font-size:0.75rem; opacity:0.6;">${state.hero1.universe} · ${state.hero1.faction}</div></div><div class="game-hero-card" id="hero2" style="pointer-events:${state.answered ? 'none' : 'auto'}"><div class="game-hero-avatar">${state.hero2.abbr}</div><div style="font-weight:600;">${state.hero2.name}</div><div style="font-size:0.75rem; opacity:0.6;">${state.hero2.universe} · ${state.hero2.faction}</div></div></div><div id="feedback" class="feedback"></div>${state.answered ? '<button class="btn" id="nextRound">Следующий раунд</button>' : ''}</div>`;
        document.getElementById('difficultySelect').addEventListener('change', e => { difficulty = e.target.value; localStorage.setItem('whoIsStrongerDifficulty', difficulty); record = loadRecord('whoIsStrongerRecord_' + difficulty); state.streak = 0; state.bestStreak = loadRecord('whoIsStrongerStreak_' + difficulty); newRound(); updateUI(); });
        if (!state.answered) { document.getElementById('hero1').addEventListener('click', () => handleAnswer(state.hero1)); document.getElementById('hero2').addEventListener('click', () => handleAnswer(state.hero2)); }
        else { document.getElementById('nextRound').addEventListener('click', () => { newRound(); updateUI(); }); const winner = state.hero1.stats[state.stat] > state.hero2.stats[state.stat] ? state.hero1 : state.hero2; if (state.hero1.stats[state.stat] === state.hero2.stats[state.stat]) { document.getElementById('hero1').classList.add('selected'); document.getElementById('hero2').classList.add('selected'); } else if (winner === state.hero1) { document.getElementById('hero1').classList.add('selected'); document.getElementById('hero2').classList.add('wrong'); } else { document.getElementById('hero2').classList.add('selected'); document.getElementById('hero1').classList.add('wrong'); } }
      }
      function handleAnswer(chosen) { if (state.answered) return; state.answered = true; const v1 = state.hero1.stats[state.stat], v2 = state.hero2.stats[state.stat]; const winner = v1 > v2 ? state.hero1 : (v2 > v1 ? state.hero2 : null); const fb = document.getElementById('feedback'); if (winner === null) { state.score++; state.streak++; fb.innerHTML = '🤝 Ничья! Очко засчитано.'; } else if (chosen === winner) { state.score++; state.streak++; fb.innerHTML = `✅ Верно! ${winner.name} (${winner.stats[state.stat]} vs ${winner === state.hero1 ? v2 : v1})`; } else { state.lives--; state.streak = 0; fb.innerHTML = `❌ Неверно! ${winner.name} сильнее (${winner.stats[state.stat]} vs ${chosen.stats[state.stat]})`; } if (state.streak > state.bestStreak) { state.bestStreak = state.streak; saveRecord('whoIsStrongerStreak_' + difficulty, state.bestStreak); } if (state.score > record) { record = state.score; saveRecord('whoIsStrongerRecord_' + difficulty, record); } if (state.lives <= 0) { fb.innerHTML += `<br><br>Игра окончена! Счёт: ${state.score} | 🏆 Рекорд: ${record}`; if (state.score >= record) fb.innerHTML += ' 🎉 Новый рекорд!'; state.lives = 3; state.score = 0; state.streak = 0; } updateUI(); }
      updateUI();
    }

    // ===== УГАДАЙ ПЕРСОНАЖА =====
    function renderGuessWho() {
      let difficulty = localStorage.getItem('guessWhoDifficulty') || 'easy';
      let record = loadRecord('guessWhoRecord_' + difficulty);
      let target, options, hintStat, attempts, score = 0;
      function newRound() { target = heroes[Math.floor(Math.random() * heroes.length)]; options = [target]; while (options.length < 4) { const r = heroes[Math.floor(Math.random() * heroes.length)]; if (!options.includes(r)) options.push(r); } options = options.sort(() => Math.random() - 0.5); hintStat = statKeys[Math.floor(Math.random() * statKeys.length)]; attempts = 0; }
      newRound();
      function getHints() { let hints = ''; if (difficulty === 'easy') hints += `<div class="hint-text">🌌 Вселенная: <strong>${target.universe}</strong></div><div class="hint-text">👥 Фракция: <strong>${target.faction}</strong></div>`; else if (difficulty === 'medium') hints += `<div class="hint-text">🌌 Вселенная: <strong>${target.universe}</strong></div>`; hints += `<div class="hint-text">📊 ${statLabels[hintStat]}: <strong>${target.stats[hintStat]}</strong></div>`; return hints; }
      function updateUI() {
        mainContent.innerHTML = `<div class="game-container fade-in"><div class="game-header"><div class="game-title">Угадай персонажа</div><div style="display:flex; gap:8px; align-items:center;"><select id="difficultySelect" class="difficulty-select"><option value="easy" ${difficulty==='easy'?'selected':''}>Лёгкий</option><option value="medium" ${difficulty==='medium'?'selected':''}>Средний</option><option value="hard" ${difficulty==='hard'?'selected':''}>Сложный</option></select><span class="difficulty-badge ${difficulty}">${difficulty==='easy'?'Лёгкий':difficulty==='medium'?'Средний':'Сложный'}</span></div></div><div class="score-board"><div class="score-badge">⭐ ${score}</div><div class="record-text">🏆 Рекорд: ${record}</div></div><div class="game-card-hint">${getHints()}</div><div class="guess-options" id="guessOptions"></div><div id="guessFeedback" class="feedback"></div><button class="btn" id="newGuessRound" style="margin-top:15px;">Новая загадка</button></div>`;
        document.getElementById('difficultySelect').addEventListener('change', e => { difficulty = e.target.value; localStorage.setItem('guessWhoDifficulty', difficulty); record = loadRecord('guessWhoRecord_' + difficulty); score = 0; newRound(); updateUI(); });
        const optsDiv = document.getElementById('guessOptions');
        options.forEach(h => { const btn = document.createElement('button'); btn.className = 'guess-btn'; btn.textContent = h.name; btn.addEventListener('click', () => { attempts++; document.querySelectorAll('.guess-btn').forEach(b => b.disabled = true); if (h === target) { btn.classList.add('correct'); const earned = attempts === 1 ? 100 : attempts === 2 ? 50 : 25; score += earned; document.getElementById('guessFeedback').textContent = `✅ Верно! +${earned} очков`; if (score > record) { record = score; saveRecord('guessWhoRecord_' + difficulty, record); document.getElementById('guessFeedback').textContent += ' 🎉 Новый рекорд!'; } } else { btn.classList.add('incorrect'); if (attempts >= 3) document.getElementById('guessFeedback').textContent = '❌ Не угадал! Правильный ответ: ' + target.name; else document.getElementById('guessFeedback').textContent = '❌ Неверно! Попробуй ещё раз'; } }); optsDiv.appendChild(btn); });
        document.getElementById('newGuessRound').addEventListener('click', () => { newRound(); updateUI(); });
      }
      updateUI();
    }

    // ===== КОРОЛЕВСКАЯ БИТВА (настройка) =====
    function renderRumbleSetup() {
      mainContent.innerHTML = `<div class="game-container fade-in"><h2 style="text-align:center; margin-bottom:10px;">👑 Королевская битва</h2><p style="text-align:center; color:#888; margin-bottom:20px;">Выберите режим</p><div style="display:grid; gap:15px; max-width:400px; margin:0 auto;"><div class="home-card" id="btnClassic" style="padding:25px;"><div class="home-card-icon">⚔️</div><h3>Классическая</h3><p>Выберите бойца и сразитесь<br>с 5 противниками</p></div><div class="home-card" id="btnEndless" style="padding:25px; border-color: #8e44ad;"><div class="home-card-icon">♾️</div><h3>Бесконечная</h3><p>Сражайтесь, пока не падёте<br><span style="color:#8e44ad; font-weight:600;">Рекорд: ${loadRecord('endlessRecord')} убийств</span></p></div></div></div>`;
      document.getElementById('btnClassic').addEventListener('click', () => { pushScreen('rumble'); renderRumbleStart(false); });
      document.getElementById('btnEndless').addEventListener('click', () => { pushScreen('rumble'); renderRumbleStart(true); });
    }

    function renderRumbleStart(endless) {
      const pool = [...heroes].sort(() => Math.random() - 0.5).slice(0, 6);
      mainContent.innerHTML = `<div class="game-container fade-in"><h2 style="text-align:center;">${endless ? '♾️ Бесконечная битва' : 'Выберите своего бойца'}</h2>${endless ? '<p style="text-align:center; color:#888; margin-bottom:10px;">Сражайтесь, пока не падёте</p>' : ''}<div class="selection-grid" id="selectionGrid"></div><button class="btn" id="confirmBtn" disabled>В бой!</button></div>`;
      let selected = null;
      const grid = document.getElementById('selectionGrid');
      pool.forEach(h => {
        const card = document.createElement('div'); card.className = 'select-card';
        card.innerHTML = `<div style="font-size:2rem;">${h.abbr}</div><div>${h.name}</div><div style="font-size:0.7rem; opacity:0.7;">${h.faction}</div>`;
        card.addEventListener('click', () => { document.querySelectorAll('.select-card').forEach(c => c.classList.remove('selected')); card.classList.add('selected'); selected = h; document.getElementById('confirmBtn').disabled = false; });
        grid.appendChild(card);
      });
      document.getElementById('confirmBtn').addEventListener('click', () => { if (selected) startBattle(selected, pool.filter(h => h !== selected), endless); });
    }

    function startBattle(player, opponents, endless) {
      let playerStats = { ...player.stats };
      let enemies = opponents.map(o => ({ ...o, stats: { ...o.stats }, eliminated: false }));
      let currentEnemy = enemies.shift();
      let log = [];
      let killCount = 0;
      const endlessRecord = loadRecord('endlessRecord');
      function isEliminated(stats) { return Object.values(stats).some(v => v <= 1); }
      function generateEnemy() { const pool = heroes.filter(h => h.name !== player.name); return { ...pool[Math.floor(Math.random() * pool.length)], stats: { ...pool[Math.floor(Math.random() * pool.length)].stats }, eliminated: false }; }
      function render() {
        const isGameOver = isEliminated(playerStats);
        let html = `<div class="game-container fade-in"><h2 style="text-align:center;">👑 ${endless ? 'Бесконечная битва' : 'Выживший'}</h2><div class="arena">`;
        if (endless) html += `<div style="text-align:center; margin-bottom:10px;"><span class="endless-badge">♾️ Убийств: ${killCount}</span> <span class="record-text">🏆 Рекорд: ${endlessRecord}</span></div>`;
        if (isGameOver) {
          html += `<h2 style="color:#e74c3c; text-align:center;">☠️ Вы проиграли</h2>`;
          if (endless) {
            html += `<p style="text-align:center; font-size:1.2rem;">Повержено врагов: <strong>${killCount}</strong></p>`;
            if (killCount > endlessRecord) { saveRecord('endlessRecord', killCount); html += `<p style="text-align:center; color:#f39c12;">🎉 Новый рекорд!</p>`; }
          }
        }
        html += `<div class="fighter-card"><h3>Вы: ${player.name}</h3>`;
        statKeys.forEach(k => { const val = Math.max(0, playerStats[k]), pct = (val / player.stats[k]) * 100; html += `<div class="stat-row"><span style="width:80px; font-size:0.8rem;">${statLabels[k]}</span><div class="stat-bar"><div class="stat-fill" style="width:${pct}%;"></div></div><span style="font-size:0.8rem;">${val}</span></div>`; });
        html += `</div>`;
        if (currentEnemy && !isGameOver) {
          html += `<div class="fighter-card"><h4>Противник: ${currentEnemy.name} <span style="font-size:0.7rem; opacity:0.7;">(${currentEnemy.faction})</span></h4>`;
          statKeys.forEach(k => { const val = Math.max(0, currentEnemy.stats[k]), pct = (val / currentEnemy.stats[k]) * 100; html += `<div class="stat-row"><span style="width:80px; font-size:0.8rem;">${statLabels[k]}</span><div class="stat-bar"><div class="stat-fill" style="width:${pct}%;"></div></div><span style="font-size:0.8rem;">${val}</span></div>`; });
          html += `</div><p style="margin-top:15px; font-weight:600;">Выберите стат для атаки:</p><div style="display:grid; grid-template-columns:repeat(3, 1fr); gap:8px;">`;
          statKeys.forEach(k => { const pVal = playerStats[k] || 0, eVal = currentEnemy.stats[k] || 0, advantage = pVal > eVal ? '✅' : '⚠️'; html += `<button class="attack-btn" onclick="window._attack('${k}')">${advantage} ${statLabels[k]}<br><small>${pVal} vs ${eVal}</small></button>`; });
          html += `</div>`;
        } else if (!isGameOver) { html += `<p>Следующий противник уже на подходе...</p>`; html += `<button class="btn" onclick="window._nextEnemy()" style="margin-top:10px;">Продолжить</button>`; }
        if (isGameOver) html += `<button class="btn" onclick="window._newGame()" style="margin-top:20px;">Новая битва</button>`;
        html += `<div class="commentary">${log.slice(-1)[0] || 'Приготовьтесь к битве...'}</div></div></div>`;
        mainContent.innerHTML = html;
        window._attack = (stat) => { if (!currentEnemy || isGameOver) return; const pVal = playerStats[stat] || 0, eVal = currentEnemy.stats[stat] || 0; if (pVal > eVal) { const drain = Math.floor(eVal * 0.7); currentEnemy.stats[stat] -= drain; playerStats[stat] = Math.max(0, playerStats[stat] - Math.floor(drain * 0.2)); log.push(`✅ Успешная атака! Вы истощили ${statLabels[stat]} врага на ${drain}.`); } else { const drain = Math.floor(pVal * 0.5); playerStats[stat] -= drain; log.push(`❌ Риск не оправдался! Вы потеряли ${drain} в ${statLabels[stat]}.`); } if (isEliminated(currentEnemy.stats)) { currentEnemy.eliminated = true; killCount++; log.push(`💀 ${currentEnemy.name} выбывает! (Убийств: ${killCount})`); currentEnemy = endless ? generateEnemy() : (enemies.length > 0 ? enemies.shift() : null); } if (isEliminated(playerStats)) { log.push(`☠️ Вы проиграли...`); currentEnemy = null; } render(); };
        window._nextEnemy = () => { if (endless) { currentEnemy = generateEnemy(); log.push(`⚔️ Новый противник: ${currentEnemy.name}!`); } else if (enemies.filter(e => !e.eliminated).length > 0) { currentEnemy = enemies.filter(e => !e.eliminated).shift(); log.push(`⚔️ Новый противник: ${currentEnemy.name}!`); } render(); };
        window._newGame = () => { popScreen(); renderRumbleSetup(); };
      }
      render();
    }

    function applyTheme(mode) { document.body.classList.toggle('light', mode === 'light'); document.getElementById('themeToggle').textContent = mode === 'light' ? '🌙 Тёмная тема' : '☀️ Светлая тема'; localStorage.setItem('heroTheme', mode); }
    document.getElementById('themeToggle').addEventListener('click', () => { applyTheme(document.body.classList.contains('light') ? 'dark' : 'light'); });
    applyTheme(localStorage.getItem('heroTheme') || 'dark');
    renderHome();
  })();
</script>
</body>
</html>
