<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>КЛИКЕР 3000 | TELEGRAM</title>
    
    <!-- Telegram WebApp SDK -->
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        :root {
            --tg-theme-bg-color: var(--tg-theme-bg-color, #1a1a2e);
            --tg-theme-text-color: var(--tg-theme-text-color, #ffffff);
            --tg-theme-hint-color: var(--tg-theme-hint-color, #8a8aa0);
            --tg-theme-link-color: var(--tg-theme-link-color, #0ff);
            --tg-theme-button-color: var(--tg-theme-button-color, #0ff);
            --tg-theme-button-text-color: var(--tg-theme-button-text-color, #000000);
        }

        body {
            min-height: 100vh;
            background: var(--tg-theme-bg-color);
            background: radial-gradient(circle at 50% 0%, #0a0a1f, #030313);
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 10px;
            color: var(--tg-theme-text-color);
        }

        /* ЗАСТАВКА */
        .splash-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #000;
            z-index: 20000;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: opacity 1s ease;
        }

        .splash-screen.fade-out {
            opacity: 0;
            pointer-events: none;
        }

        .splash-content {
            text-align: center;
            animation: splashZoom 3s ease-in-out;
        }

        @keyframes splashZoom {
            0% { transform: scale(0.3); opacity: 0; }
            20% { transform: scale(1.1); opacity: 1; }
            40% { transform: scale(1); }
            80% { transform: scale(1); opacity: 1; }
            100% { transform: scale(1.5); opacity: 0; }
        }

        .splash-logo {
            font-size: 6rem;
            animation: glowPulse 2s infinite;
            margin-bottom: 20px;
        }

        @keyframes glowPulse {
            0% { text-shadow: 0 0 20px #0ff, 0 0 40px #f0f; }
            50% { text-shadow: 0 0 40px #0ff, 0 0 80px #f0f; }
            100% { text-shadow: 0 0 20px #0ff, 0 0 40px #f0f; }
        }

        .splash-title {
            font-size: 2.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #0ff, #f0f);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        /* МОДАЛЬНОЕ ОКНО ВХОДА */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            backdrop-filter: blur(10px);
            z-index: 10000;
            justify-content: center;
            align-items: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: var(--tg-theme-bg-color);
            border: 2px solid var(--tg-theme-button-color);
            border-radius: 40px;
            padding: 30px;
            max-width: 320px;
            width: 90%;
            text-align: center;
            box-shadow: 0 0 50px var(--tg-theme-button-color);
        }

        .modal h2 {
            color: var(--tg-theme-button-color);
            font-size: 2rem;
            margin-bottom: 20px;
        }

        .tg-login-btn {
            background: #0088cc;
            border: none;
            border-radius: 60px;
            padding: 15px;
            color: white;
            font-weight: bold;
            font-size: 1.2rem;
            border: 2px solid white;
            cursor: pointer;
            width: 100%;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .nickname-input {
            width: 100%;
            padding: 15px;
            border-radius: 60px;
            background: rgba(255,255,255,0.1);
            border: 2px solid var(--tg-theme-button-color);
            color: var(--tg-theme-text-color);
            font-size: 1.2rem;
            margin-bottom: 15px;
            outline: none;
            text-align: center;
        }

        .guest-btn {
            background: rgba(255,255,255,0.1);
            border: 2px solid var(--tg-theme-button-color);
            border-radius: 60px;
            padding: 15px;
            color: var(--tg-theme-text-color);
            font-weight: bold;
            font-size: 1.2rem;
            cursor: pointer;
            width: 100%;
        }

        /* ИГРОВОЙ КОНТЕЙНЕР */
        .game-container {
            background: var(--tg-theme-bg-color);
            border: 2px solid var(--tg-theme-button-color);
            border-radius: 40px;
            padding: 16px;
            max-width: 400px;
            width: 100%;
            box-shadow: 0 0 50px var(--tg-theme-button-color);
            display: none;
        }

        .game-container.visible {
            display: block;
        }

        /* ПРОФИЛЬ */
        .profile-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            background: rgba(0,0,0,0.4);
            border-radius: 30px;
            padding: 8px 15px;
        }

        .player-info {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .player-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: linear-gradient(45deg, #0ff, #f0f);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            border: 2px solid white;
        }

        .tg-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 2px solid #0088cc;
        }

        .player-name {
            color: var(--tg-theme-text-color);
            font-weight: bold;
        }

        .level-badge {
            background: gold;
            color: black;
            border-radius: 20px;
            padding: 2px 8px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .tg-premium-badge {
            background: linear-gradient(45deg, #8774e1, #c85b9c);
            color: white;
            border-radius: 20px;
            padding: 2px 8px;
            font-size: 0.7rem;
            margin-left: 5px;
        }

        /* ТАБЫ */
        .tabs {
            display: flex;
            gap: 5px;
            margin-bottom: 15px;
            background: rgba(0,0,0,0.3);
            padding: 5px;
            border-radius: 40px;
            flex-wrap: wrap;
        }

        .tab {
            flex: 1;
            padding: 8px 5px;
            border-radius: 30px;
            color: var(--tg-theme-hint-color);
            font-weight: bold;
            text-align: center;
            cursor: pointer;
            font-size: 0.8rem;
            transition: all 0.2s;
        }

        .tab.active {
            background: var(--tg-theme-button-color);
            color: var(--tg-theme-button-text-color);
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        /* СЧЕТ */
        .score-container {
            background: rgba(0,0,0,0.6);
            border-radius: 40px;
            padding: 20px;
            margin-bottom: 15px;
            text-align: center;
        }

        .score-label {
            color: var(--tg-theme-hint-color);
            font-size: 0.9rem;
        }

        #score {
            font-size: 3.5rem;
            font-weight: 900;
            color: var(--tg-theme-button-color);
            line-height: 1.2;
        }

        /* КНОПКА КЛИКЕРА */
        .clicker-button {
            width: 220px;
            height: 220px;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, #ff44ff, #a020f0);
            border: 4px solid white;
            margin: 10px auto;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 3rem;
            cursor: pointer;
            box-shadow: 0 0 40px #ff44ff;
            transition: transform 0.1s;
        }

        .clicker-button:active {
            transform: scale(0.95);
        }

        /* ДРОНЫ */
        .drones-container {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin: 20px 0;
        }

        .drone-card {
            background: rgba(0,0,0,0.4);
            border-radius: 25px;
            padding: 15px 10px;
            text-align: center;
            border: 1px solid var(--tg-theme-button-color);
        }

        .drone-name {
            color: var(--tg-theme-text-color);
            font-weight: bold;
        }

        .drone-count {
            font-size: 2rem;
            color: var(--tg-theme-button-color);
        }

        .drone-price {
            color: #0f0;
            font-size: 1rem;
            margin: 5px 0;
        }

        .buy-drone {
            background: var(--tg-theme-button-color);
            border: none;
            border-radius: 30px;
            padding: 10px;
            width: 100%;
            color: var(--tg-theme-button-text-color);
            font-weight: bold;
            font-size: 1rem;
            border: 2px solid white;
            cursor: pointer;
        }

        .buy-drone:disabled {
            opacity: 0.3;
            cursor: not-allowed;
        }

        /* ТУРНИРЫ */
        .tournament-card {
            background: linear-gradient(45deg, #330033, #330000);
            border-radius: 25px;
            padding: 15px;
            margin: 10px 0;
            border: 2px solid gold;
        }

        .tournament-title {
            color: gold;
            font-size: 1.2rem;
            font-weight: bold;
        }

        .tournament-prize {
            color: #0ff;
        }

        .tournament-progress {
            height: 10px;
            background: #333;
            border-radius: 10px;
            margin: 10px 0;
        }

        .tournament-fill {
            height: 100%;
            background: gold;
            border-radius: 10px;
            transition: width 0.3s;
        }

        .join-tournament {
            background: gold;
            border: none;
            border-radius: 30px;
            padding: 10px;
            width: 100%;
            font-weight: bold;
            cursor: pointer;
        }

        /* КЛАН */
        .clan-section {
            background: rgba(0,0,0,0.4);
            border-radius: 30px;
            padding: 15px;
            margin: 15px 0;
        }

        .clan-header {
            display: flex;
            justify-content: space-between;
            color: gold;
            font-size: 1.2rem;
            margin-bottom: 10px;
        }

        .clan-member {
            display: flex;
            justify-content: space-between;
            padding: 8px;
            border-bottom: 1px solid #333;
            color: white;
        }

        .clan-chat {
            background: rgba(0,0,0,0.6);
            border-radius: 20px;
            padding: 10px;
            height: 150px;
            overflow-y: auto;
            margin: 10px 0;
        }

        .clan-message {
            padding: 5px;
            color: #0ff;
            font-size: 0.9rem;
        }

        /* БИТВЫ */
        .boss-battle {
            background: linear-gradient(45deg, #330000, #660000);
            border-radius: 30px;
            padding: 20px;
            text-align: center;
            margin: 15px 0;
        }

        .boss-health {
            height: 20px;
            background: #333;
            border-radius: 10px;
            margin: 10px 0;
        }

        .boss-health-fill {
            height: 100%;
            background: #f00;
            border-radius: 10px;
            transition: width 0.3s;
        }

        .attack-boss {
            background: #f00;
            border: none;
            border-radius: 30px;
            padding: 15px;
            color: white;
            font-weight: bold;
            width: 100%;
            cursor: pointer;
        }

        /* АЧИВКИ */
        .achievement-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin: 15px 0;
        }

        .achievement-card {
            background: rgba(0,0,0,0.4);
            border-radius: 20px;
            padding: 10px;
            text-align: center;
            border: 1px solid gold;
        }

        .achievement-icon {
            font-size: 2rem;
        }

        .achievement-name {
            color: white;
            font-size: 0.9rem;
        }

        .achievement-progress {
            height: 5px;
            background: #333;
            border-radius: 5px;
            margin-top: 5px;
        }

        .achievement-fill {
            height: 100%;
            background: gold;
            border-radius: 5px;
            transition: width 0.3s;
        }

        /* TELEGRAM */
        .tg-story {
            background: linear-gradient(45deg, #0088cc, #00aaff);
            border-radius: 30px;
            padding: 15px;
            margin: 10px 0;
            color: white;
        }

        .tg-poll {
            background: rgba(0,0,0,0.4);
            border-radius: 20px;
            padding: 15px;
            margin: 10px 0;
        }

        .poll-option {
            display: flex;
            justify-content: space-between;
            padding: 10px;
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            margin: 5px 0;
            cursor: pointer;
            transition: background 0.2s;
        }

        .poll-option:hover {
            background: rgba(255,255,255,0.2);
        }

        .poll-option.selected {
            background: var(--tg-theme-button-color);
            color: var(--tg-theme-button-text-color);
        }

        .poll-bar {
            height: 5px;
            background: #333;
            border-radius: 5px;
            margin: 5px 0;
        }

        .poll-bar-fill {
            height: 100%;
            background: #0ff;
            border-radius: 5px;
            transition: width 0.3s;
        }

        /* ЗВУКИ */
        .sound-toggle {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: rgba(0,0,0,0.7);
            border: 2px solid var(--tg-theme-button-color);
            color: var(--tg-theme-button-color);
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 1000;
        }

        /* ПЛАВАЮЩИЕ ЦИФРЫ */
        .floating-number {
            position: fixed;
            font-size: 2rem;
            font-weight: bold;
            pointer-events: none;
            z-index: 1000;
            animation: floatUp 1s ease-out forwards;
        }

        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0); }
            100% { opacity: 0; transform: translateY(-100px); }
        }

        .combo-popup {
            position: fixed;
            top: 20%;
            left: 50%;
            transform: translateX(-50%);
            background: linear-gradient(45deg, #ff00ff, #ffaa00);
            padding: 12px 30px;
            border-radius: 50px;
            color: white;
            font-weight: bold;
            font-size: 1.5rem;
            border: 3px solid white;
            box-shadow: 0 0 50px gold;
            z-index: 2000;
            animation: comboPop 0.5s ease-out;
        }

        @keyframes comboPop {
            0% { transform: translateX(-50%) scale(0); }
            50% { transform: translateX(-50%) scale(1.3); }
            100% { transform: translateX(-50%) scale(1); }
        }

        /* ИНДИКАТОР ЗАГРУЗКИ */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: #0ff;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

<!-- ЗАСТАВКА -->
<div class="splash-screen" id="splashScreen">
    <div class="splash-content">
        <div class="splash-logo">🚀</div>
        <div class="splash-title">КЛИКЕР 3000</div>
        <div style="color: white; margin-top: 20px;" id="loadingText">Загрузка...</div>
        <div class="loading" style="margin-top: 20px;"></div>
    </div>
</div>

<!-- МОДАЛЬНОЕ ОКНО ВХОДА -->
<div class="modal" id="loginModal">
    <div class="modal-content">
        <h2>⚡ ДОБРО ПОЖАЛОВАТЬ ⚡</h2>
        
        <button class="tg-login-btn" id="telegramLoginBtn">
            <span>📱</span>
            <span>Войти через Telegram</span>
        </button>
        
        <input type="text" class="nickname-input" id="nicknameInput" placeholder="Твой никнейм" maxlength="15">
        
        <button class="guest-btn" id="guestLoginBtn">
            👤 Войти как гость
        </button>
    </div>
</div>

<!-- КНОПКА ЗВУКА -->
<div class="sound-toggle" id="soundToggle">🔊</div>

<!-- ИГРОВОЙ КОНТЕЙНЕР -->
<div class="game-container" id="gameContainer">
    <!-- Профиль -->
    <div class="profile-bar">
        <div class="player-info">
            <div class="player-avatar" id="playerAvatar">👤</div>
            <img class="tg-avatar" id="tgAvatar" style="display: none;">
            <div>
                <div class="player-name" id="playerName">Загрузка...</div>
                <div>
                    <span class="level-badge" id="playerLevel">Ур. 1</span>
                    <span class="tg-premium-badge" id="premiumBadge" style="display: none;">⭐ PREMIUM</span>
                </div>
            </div>
        </div>
        <div id="prestigeDisplay">🌟 0</div>
    </div>

    <!-- ТАБЫ -->
    <div class="tabs">
        <div class="tab active" data-tab="game">🎮 Игра</div>
        <div class="tab" data-tab="achievements">🏆 Ачивки</div>
        <div class="tab" data-tab="tournaments">⚔️ Турниры</div>
        <div class="tab" data-tab="clan">👥 Клан</div>
        <div class="tab" data-tab="telegram">📱 TG</div>
        <div class="tab" data-tab="battle">💥 Битвы</div>
    </div>

    <!-- Вкладка ИГРА -->
    <div class="tab-content active" id="tab-game">
        <div class="score-container">
            <div class="score-label">НЕО-ЭНЕРГИЯ</div>
            <div id="score">0</div>
            <div>⚡ Сила: <span id="tapPower">1</span></div>
        </div>

        <div class="clicker-button" id="clickButton">🚀</div>

        <div class="drones-container">
            <div class="drone-card">
                <div class="drone-name">📡 Обычный</div>
                <div class="drone-count" id="commonCount">0</div>
                <div class="drone-price" id="commonPrice">10</div>
                <button class="buy-drone" id="buyCommon">Купить</button>
            </div>
            <div class="drone-card">
                <div class="drone-name">⚡ Редкий</div>
                <div class="drone-count" id="rareCount">0</div>
                <div class="drone-price" id="rarePrice">50</div>
                <button class="buy-drone" id="buyRare">Купить</button>
            </div>
            <div class="drone-card">
                <div class="drone-name">💫 Эпический</div>
                <div class="drone-count" id="epicCount">0</div>
                <div class="drone-price" id="epicPrice">200</div>
                <button class="buy-drone" id="buyEpic">Купить</button>
            </div>
            <div class="drone-card">
                <div class="drone-name">👑 Легендарный</div>
                <div class="drone-count" id="legendaryCount">0</div>
                <div class="drone-price" id="legendaryPrice">1000</div>
                <button class="buy-drone" id="buyLegendary">Купить</button>
            </div>
        </div>

        <button class="buy-drone" id="prestigeBtn" style="background: gold; color: black; margin-top: 10px;">
            🌟 ПРЕСТИЖ (нужно 10,000)
        </button>
    </div>

    <!-- Вкладка АЧИВКИ -->
    <div class="tab-content" id="tab-achievements">
        <div class="achievement-grid">
            <div class="achievement-card">
                <div class="achievement-icon">👆</div>
                <div class="achievement-name">1000 тапов</div>
                <div class="achievement-progress">
                    <div class="achievement-fill" id="achieve1" style="width: 0%"></div>
                </div>
                <div id="achieve1Text">0/1000</div>
            </div>
            <div class="achievement-card">
                <div class="achievement-icon">📡</div>
                <div class="achievement-name">10 дронов</div>
                <div class="achievement-progress">
                    <div class="achievement-fill" id="achieve2" style="width: 0%"></div>
                </div>
                <div id="achieve2Text">0/10</div>
            </div>
            <div class="achievement-card">
                <div class="achievement-icon">🌟</div>
                <div class="achievement-name">Престиж 5</div>
                <div class="achievement-progress">
                    <div class="achievement-fill" id="achieve3" style="width: 0%"></div>
                </div>
                <div id="achieve3Text">0/5</div>
            </div>
            <div class="achievement-card">
                <div class="achievement-icon">👥</div>
                <div class="achievement-name">5 друзей</div>
                <div class="achievement-progress">
                    <div class="achievement-fill" id="achieve4" style="width: 0%"></div>
                </div>
                <div id="achieve4Text">0/5</div>
            </div>
        </div>
    </div>

    <!-- Вкладка ТУРНИРЫ -->
    <div class="tab-content" id="tab-tournaments">
        <div class="tournament-card">
            <div class="tournament-title">🏆 ТУРНИР ЧАТОВ</div>
            <div class="tournament-prize">Приз: 5000 энергии</div>
            <div class="tournament-progress">
                <div class="tournament-fill" id="tournament1" style="width: 75%;"></div>
            </div>
            <button class="join-tournament" onclick="joinTournament('chat')">Участвовать</button>
        </div>

        <div class="tournament-card">
            <div class="tournament-title">⚔️ КЛАНОВАЯ БИТВА</div>
            <div class="tournament-prize">Приз: Легендарный дрон</div>
            <div class="tournament-progress">
                <div class="tournament-fill" id="tournament2" style="width: 30%;"></div>
            </div>
            <button class="join-tournament" onclick="joinTournament('clan')">Участвовать</button>
        </div>

        <div class="tournament-card">
            <div class="tournament-title">👥 ТУРНИР ДРУЗЕЙ</div>
            <div class="tournament-prize">Приз: Эксклюзивный скин</div>
            <button class="join-tournament" onclick="createFriendTournament()">Создать турнир</button>
        </div>
    </div>

    <!-- Вкладка КЛАН -->
    <div class="tab-content" id="tab-clan">
        <div class="clan-section">
            <div class="clan-header">
                <span id="clanName">⚡ КИБЕРПАНКИ</span>
                <span>Уровень 5</span>
            </div>
            
            <div style="margin: 10px 0;">
                <div class="clan-member">
                    <span>👑 Командир</span>
                    <span>150,000</span>
                </div>
                <div class="clan-member">
                    <span>⚔️ Воин 1</span>
                    <span>75,000</span>
                </div>
                <div class="clan-member">
                    <span>⚔️ Воин 2</span>
                    <span>50,000</span>
                </div>
            </div>

            <div class="clan-chat" id="clanChat">
                <div class="clan-message">👑 Командир: В атаку!</div>
                <div class="clan-message">⚔️ Воин 1: Готов!</div>
            </div>

            <div style="display: flex; gap: 5px; margin-top: 10px;">
                <input type="text" id="clanMessageInput" placeholder="Чат..." style="flex: 1; padding: 10px; border-radius: 20px; border: none; background: rgba(255,255,255,0.1); color: white;">
                <button id="sendClanMessage" style="padding: 10px 20px; border-radius: 20px; background: #0ff; border: none; cursor: pointer;">📤</button>
            </div>
        </div>
    </div>

    <!-- Вкладка TELEGRAM -->
    <div class="tab-content" id="tab-telegram">
        <div class="tg-story" id="tgStory">
            <div style="font-size: 1.2rem;">📱 TG STORY</div>
            <div id="storyResult">Ваш результат: 0 энергии</div>
            <div style="font-size: 0.8rem;" id="storyViews">👁 0 просмотров</div>
        </div>

        <div class="tg-poll" id="tgPoll">
            <div style="color: white; margin-bottom: 10px;">📊 Кто победит в турнире?</div>
            <div class="poll-option" onclick="vote('clan1')">
                <span>Клан КИБЕРПАНКИ</span>
                <span id="vote1">45%</span>
            </div>
            <div class="poll-bar">
                <div class="poll-bar-fill" id="voteBar1" style="width: 45%;"></div>
            </div>
            <div class="poll-option" onclick="vote('clan2')">
                <span>Клан НОВИЧКИ</span>
                <span id="vote2">30%</span>
            </div>
            <div class="poll-bar">
                <div class="poll-bar-fill" id="voteBar2" style="width: 30%;"></div>
            </div>
            <div class="poll-option" onclick="vote('clan3')">
                <span>Клан LEGENDS</span>
                <span id="vote3">25%</span>
            </div>
            <div class="poll-bar">
                <div class="poll-bar-fill" id="voteBar3" style="width: 25%;"></div>
            </div>
        </div>

        <button class="join-tournament" id="shareStoryBtn" style="margin-top: 10px; background: #0088cc; color: white;">
            📤 Поделиться в Telegram
        </button>

        <button class="join-tournament" id="inviteFriendsBtn" style="margin-top: 10px; background: gold;">
            👥 Пригласить друзей
        </button>
    </div>

    <!-- Вкладка БИТВЫ -->
    <div class="tab-content" id="tab-battle">
        <div class="boss-battle">
            <div style="font-size: 1.5rem; color: white;">👾 КОСМИЧЕСКИЙ БОСС</div>
            <div style="color: white; margin: 5px 0;" id="bossHealthText">Здоровье: 10000</div>
            <div class="boss-health">
                <div class="boss-health-fill" id="bossHealth" style="width: 100%;"></div>
            </div>
            <div style="color: white; margin: 10px 0;" id="bossPlayers">Участвуют: 5 игроков</div>
            <button class="attack-boss" id="attackBossBtn">⚔️ АТАКОВАТЬ</button>
        </div>

        <div class="clan-section" style="margin-top: 10px;">
            <div style="color: #0ff; margin-bottom: 10px;">🎥 Видеозвонок с друзьями</div>
            <div style="display: flex; gap: 10px; margin-top: 10px; flex-wrap: wrap;" id="videoCallParticipants">
                <div style="width: 60px; text-align: center;">
                    <div style="width: 60px; height: 60px; background: #333; border-radius: 15px; border: 2px solid #0ff;"></div>
                    <div style="color: white; font-size: 0.7rem;">Ты</div>
                </div>
                <div style="width: 60px; text-align: center;">
                    <div style="width: 60px; height: 60px; background: #333; border-radius: 15px;"></div>
                    <div style="color: white; font-size: 0.7rem;">Друг 1</div>
                </div>
                <div style="width: 60px; text-align: center;">
                    <div style="width: 60px; height: 60px; background: #333; border-radius: 15px;"></div>
                    <div style="color: white; font-size: 0.7rem;">Друг 2</div>
                </div>
            </div>
            <button class="join-tournament" id="startVideoCall" style="margin-top: 10px;">📞 Начать звонок</button>
        </div>
    </div>
</div>

<script>
    // ========== ИНИЦИАЛИЗАЦИЯ TELEGRAM ==========
    let tg = window.Telegram?.WebApp;
    
    if (tg) {
        tg.ready();
        tg.expand(); // Растягиваем на весь экран
        
        // Устанавливаем тему Telegram
        document.documentElement.style.setProperty('--tg-theme-bg-color', tg.themeParams.bg_color || '#1a1a2e');
        document.documentElement.style.setProperty('--tg-theme-text-color', tg.themeParams.text_color || '#ffffff');
        document.documentElement.style.setProperty('--tg-theme-hint-color', tg.themeParams.hint_color || '#8a8aa0');
        document.documentElement.style.setProperty('--tg-theme-link-color', tg.themeParams.link_color || '#0ff');
        document.documentElement.style.setProperty('--tg-theme-button-color', tg.themeParams.button_color || '#0ff');
        document.documentElement.style.setProperty('--tg-theme-button-text-color', tg.themeParams.button_text_color || '#000000');
    }

    // ========== ЗВУКИ ==========
    class SoundManager {
        constructor() {
            this.enabled = true;
            this.context = null;
            this.init();
        }

        init() {
            try {
                window.AudioContext = window.AudioContext || window.webkitAudioContext;
                this.context = new AudioContext();
            } catch (e) {
                console.log('Web Audio API not supported');
            }
        }

        playTap() {
            if (!this.enabled || !this.context) return;
            try {
                const osc = this.context.createOscillator();
                const gain = this.context.createGain();
                osc.type = 'sine';
                osc.frequency.value = 400;
                gain.gain.value = 0.1;
                gain.gain.exponentialRampToValueAtTime(0.01, this.context.currentTime + 0.1);
                osc.connect(gain);
                gain.connect(this.context.destination);
                osc.start();
                osc.stop(this.context.currentTime + 0.1);
            } catch (e) {}
        }

        playBuy() {
            if (!this.enabled || !this.context) return;
            try {
                const osc = this.context.createOscillator();
                const gain = this.context.createGain();
                osc.type = 'triangle';
                osc.frequency.value = 600;
                gain.gain.value = 0.1;
                gain.gain.exponentialRampToValueAtTime(0.01, this.context.currentTime + 0.1);
                osc.connect(gain);
                gain.connect(this.context.destination);
                osc.start();
                osc.stop(this.context.currentTime + 0.1);
            } catch (e) {}
        }

        playCombo() {
            if (!this.enabled || !this.context) return;
            for (let i = 0; i < 3; i++) {
                setTimeout(() => {
                    try {
                        const osc = this.context.createOscillator();
                        const gain = this.context.createGain();
                        osc.type = 'square';
                        osc.frequency.value = 600 + i * 200;
                        gain.gain.value = 0.1;
                        gain.gain.exponentialRampToValueAtTime(0.01, this.context.currentTime + 0.1);
                        osc.connect(gain);
                        gain.connect(this.context.destination);
                        osc.start();
                        osc.stop(this.context.currentTime + 0.1);
                    } catch (e) {}
                }, i * 70);
            }
        }

        playAchievement() {
            if (!this.enabled || !this.context) return;
            try {
                const osc = this.context.createOscillator();
                const gain = this.context.createGain();
                osc.type = 'sine';
                osc.frequency.value = 800;
                osc.frequency.exponentialRampToValueAtTime(1200, this.context.currentTime + 0.2);
                gain.gain.value = 0.2;
                gain.gain.exponentialRampToValueAtTime(0.01, this.context.currentTime + 0.3);
                osc.connect(gain);
                gain.connect(this.context.destination);
                osc.start();
                osc.stop(this.context.currentTime + 0.3);
            } catch (e) {}
        }

        toggle() {
            this.enabled = !this.enabled;
            document.getElementById('soundToggle').textContent = this.enabled ? '🔊' : '🔇';
        }
    }

    // ========== ЗАСТАВКА ==========
    setTimeout(() => {
        document.getElementById('splashScreen').classList.add('fade-out');
        setTimeout(() => {
            document.getElementById('splashScreen').style.display = 'none';
        }, 1000);
    }, 2000);

    // ========== ИНИЦИАЛИЗАЦИЯ ==========
    const sound = new SoundManager();
    
    let currentPlayer = {
        nickname: '',
        level: 1,
        exp: 0,
        premium: false,
        taps: 0,
        friends: [],
        telegramId: null,
        telegramName: '',
        telegramPhoto: ''
    };

    let energy = 1000;
    let prestigeLevel = 0;
    let tapCombo = 0;
    
    let drones = {
        common: { count: 0, price: 10 },
        rare: { count: 0, price: 50 },
        epic: { count: 0, price: 200 },
        legendary: { count: 0, price: 1000 }
    };

    let achievements = {
        taps: 0,
        drones: 0,
        prestige: 0,
        friends: 0
    };

    let bossHealth = 10000;
    let bossPlayers = 5;

    let pollVotes = {
        clan1: 45,
        clan2: 30,
        clan3: 25
    };

    // DOM элементы
    const loginModal = document.getElementById('loginModal');
    const gameContainer = document.getElementById('gameContainer');
    const nicknameInput = document.getElementById('nicknameInput');
    const telegramLoginBtn = document.getElementById('telegramLoginBtn');
    const guestLoginBtn = document.getElementById('guestLoginBtn');
    const soundToggle = document.getElementById('soundToggle');
    
    const playerNameEl = document.getElementById('playerName');
    const playerAvatarEl = document.getElementById('playerAvatar');
    const tgAvatar = document.getElementById('tgAvatar');
    const playerLevel = document.getElementById('playerLevel');
    const premiumBadge = document.getElementById('premiumBadge');
    
    const scoreEl = document.getElementById('score');
    const tapPowerEl = document.getElementById('tapPower');
    const clickBtn = document.getElementById('clickButton');
    
    const prestigeDisplay = document.getElementById('prestigeDisplay');
    const prestigeBtn = document.getElementById('prestigeBtn');

    // Дроны
    const commonCount = document.getElementById('commonCount');
    const commonPrice = document.getElementById('commonPrice');
    const buyCommon = document.getElementById('buyCommon');
    const rareCount = document.getElementById('rareCount');
    const rarePrice = document.getElementById('rarePrice');
    const buyRare = document.getElementById('buyRare');
    const epicCount = document.getElementById('epicCount');
    const epicPrice = document.getElementById('epicPrice');
    const buyEpic = document.getElementById('buyEpic');
    const legendaryCount = document.getElementById('legendaryCount');
    const legendaryPrice = document.getElementById('legendaryPrice');
    const buyLegendary = document.getElementById('buyLegendary');

    // ТАБЫ
    const tabs = document.querySelectorAll('.tab');
    const tabContents = document.querySelectorAll('.tab-content');

    tabs.forEach(tab => {
        tab.addEventListener('click', () => {
            tabs.forEach(t => t.classList.remove('active'));
            tab.classList.add('active');
            
            const tabId = tab.dataset.tab;
            tabContents.forEach(content => content.classList.remove('active'));
            document.getElementById(`tab-${tabId}`).classList.add('active');
        });
    });

    // ========== ПРОВЕРКА TELEGRAM АВТОРИЗАЦИИ ==========
    if (tg && tg.initDataUnsafe && tg.initDataUnsafe.user) {
        // Автоматический вход через Telegram
        const user = tg.initDataUnsafe.user;
        loginWithTelegram(user);
    } else {
        // Показываем модалку входа
        loginModal.classList.add('active');
    }

    function loginWithTelegram(user) {
        currentPlayer.telegramId = user.id;
        currentPlayer.telegramName = user.first_name + (user.last_name ? ' ' + user.last_name : '');
        currentPlayer.nickname = user.username || currentPlayer.telegramName;
        currentPlayer.premium = user.is_premium || false;
        
        if (user.photo_url) {
            tgAvatar.src = user.photo_url;
            tgAvatar.style.display = 'block';
            playerAvatarEl.style.display = 'none';
        } else {
            playerAvatarEl.textContent = currentPlayer.nickname.charAt(0).toUpperCase();
        }
        
        playerNameEl.textContent = currentPlayer.nickname;
        
        if (currentPlayer.premium) {
            premiumBadge.style.display = 'inline';
        }
        
        // Отправляем событие в Telegram
        if (tg) {
            tg.sendData(JSON.stringify({
                action: 'login',
                user: currentPlayer.nickname
            }));
        }
        
        loginModal.classList.remove('active');
        gameContainer.classList.add('visible');
        
        // Загружаем сохранение
        loadGame();
        
        // Показываем приветствие
        tg?.showPopup({
            title: 'Добро пожаловать!',
            message: `Привет, ${currentPlayer.nickname}! 👋`,
            buttons: [{type: 'ok'}]
        });
    }

    // ========== ВХОД ==========
    telegramLoginBtn.addEventListener('click', () => {
        if (tg) {
            tg.sendData(JSON.stringify({ action: 'request_auth' }));
            tg.close();
        } else {
            // Демо-режим
            loginWithTelegram({
                id: 12345,
                first_name: 'Telegram',
                last_name: 'User',
                username: 'tg_user',
                is_premium: true
            });
        }
    });

    guestLoginBtn.addEventListener('click', () => {
        const nickname = nicknameInput.value.trim();
        if (!nickname) {
            tg?.showPopup({
                title: 'Ошибка',
                message: 'Введи никнейм!',
                buttons: [{type: 'ok'}]
            });
            return;
        }
        
        currentPlayer.nickname = nickname;
        playerNameEl.textContent = nickname;
        playerAvatarEl.textContent = nickname.charAt(0).toUpperCase();
        
        loginModal.classList.remove('active');
        gameContainer.classList.add('visible');
        
        loadGame();
    });

    // ========== ЗАГРУЗКА/СОХРАНЕНИЕ ==========
    function loadGame() {
        try {
            const saved = localStorage.getItem(`clicker3000_${currentPlayer.nickname}`);
            if (saved) {
                const data = JSON.parse(saved);
                energy = data.energy || 1000;
                prestigeLevel = data.prestigeLevel || 0;
                drones = data.drones || drones;
                currentPlayer.level = data.level || 1;
                currentPlayer.exp = data.exp || 0;
                currentPlayer.taps = data.taps || 0;
                currentPlayer.friends = data.friends || [];
            }
        } catch (e) {}
        updateUI();
    }

    function saveGame() {
        if (currentPlayer.nickname) {
            localStorage.setItem(`clicker3000_${currentPlayer.nickname}`, JSON.stringify({
                energy, prestigeLevel, drones,
                level: currentPlayer.level,
                exp: currentPlayer.exp,
                taps: currentPlayer.taps,
                friends: currentPlayer.friends
            }));
        }
    }

    // ========== ФУНКЦИИ ИГРЫ ==========
    function updateUI() {
        scoreEl.textContent = Math.floor(energy);
        prestigeDisplay.textContent = `🌟 ${prestigeLevel}`;
        tapPowerEl.textContent = 1 + prestigeLevel + (currentPlayer.premium ? 1 : 0);
        
        commonCount.textContent = drones.common.count;
        commonPrice.textContent = drones.common.price;
        rareCount.textContent = drones.rare.count;
        rarePrice.textContent = drones.rare.price;
        epicCount.textContent = drones.epic.count;
        epicPrice.textContent = drones.epic.price;
        legendaryCount.textContent = drones.legendary.count;
        legendaryPrice.textContent = drones.legendary.price;

        buyCommon.disabled = energy < drones.common.price;
        buyRare.disabled = energy < drones.rare.price;
        buyEpic.disabled = energy < drones.epic.price;
        buyLegendary.disabled = energy < drones.legendary.price;

        updateAchievements();
        checkLevelUp();
        
        // Обновляем TG Story
        document.getElementById('storyResult').textContent = `Ваш результат: ${Math.floor(energy)} энергии`;
    }

    function addEnergy(amount) {
        energy += amount;
        currentPlayer.exp += amount;
        updateUI();
        
        scoreEl.style.transform = 'scale(1.1)';
        setTimeout(() => scoreEl.style.transform = 'scale(1)', 100);
    }

    function createFloatingNumber(x, y, value) {
        const div = document.createElement('div');
        div.className = 'floating-number';
        div.textContent = `+${Math.floor(value)}`;
        div.style.left = (x - 20) + 'px';
        div.style.top = (y - 30) + 'px';
        div.style.color = '#0ff';
        document.body.appendChild(div);
        setTimeout(() => div.remove(), 1000);
    }

    function showCombo() {
        const div = document.createElement('div');
        div.className = 'combo-popup';
        div.textContent = '⚡ КОМБО x5! ⚡';
        document.body.appendChild(div);
        sound.playCombo();
        setTimeout(() => div.remove(), 500);
    }

    function checkLevelUp() {
        const expNeeded = currentPlayer.level * 1000;
        if (currentPlayer.exp >= expNeeded) {
            currentPlayer.level++;
            currentPlayer.exp -= expNeeded;
            playerLevel.textContent = `Ур. ${currentPlayer.level}`;
            sound.playAchievement();
            
            tg?.showPopup({
                title: '🎉 Уровень повышен!',
                message: `Поздравляем! Ты достиг ${currentPlayer.level} уровня!`,
                buttons: [{type: 'ok'}]
            });
        }
        playerLevel.textContent = `Ур. ${currentPlayer.level}`;
    }

    function updateAchievements() {
        achievements.taps = currentPlayer.taps;
        achievements.drones = drones.common.count + drones.rare.count + drones.epic.count + drones.legendary.count;
        achievements.prestige = prestigeLevel;
        achievements.friends = currentPlayer.friends.length;

        document.getElementById('achieve1').style.width = Math.min(100, (achievements.taps / 1000) * 100) + '%';
        document.getElementById('achieve1Text').textContent = `${Math.min(achievements.taps, 1000)}/1000`;
        
        document.getElementById('achieve2').style.width = Math.min(100, (achievements.drones / 10) * 100) + '%';
        document.getElementById('achieve2Text').textContent = `${Math.min(achievements.drones, 10)}/10`;
        
        document.getElementById('achieve3').style.width = Math.min(100, (achievements.prestige / 5) * 100) + '%';
        document.getElementById('achieve3Text').textContent = `${Math.min(achievements.prestige, 5)}/5`;
        
        document.getElementById('achieve4').style.width = Math.min(100, (achievements.friends / 5) * 100) + '%';
        document.getElementById('achieve4Text').textContent = `${Math.min(achievements.friends, 5)}/5`;

        // Проверяем завершение ачивок
        if (achievements.taps >= 1000 && !window.achieve1done) {
            window.achieve1done = true;
            addEnergy(5000);
            tg?.showPopup({
                title: '🏆 Достижение!',
                message: '1000 тапов! +5000 энергии',
                buttons: [{type: 'ok'}]
            });
        }
    }

    // ========== КЛИК ==========
    function handleTap(e) {
        e.preventDefault();

        let x, y;
        if (e.touches) {
            x = e.touches[0].clientX;
            y = e.touches[0].clientY;
        } else {
            x = e.clientX;
            y = e.clientY;
        }

        let power = 1 + prestigeLevel;
        
        if (currentPlayer.premium) power *= 2;
        
        currentPlayer.taps++;
        tapCombo++;
        
        if (tapCombo % 5 === 0) {
            power *= 3;
            showCombo();
        }

        addEnergy(power);
        createFloatingNumber(x, y, power);
        sound.playTap();

        // Отправляем вибрацию в Telegram
        if (tg) {
            tg.HapticFeedback?.impactOccurred('light');
        }
    }

    // ========== ПОКУПКА ДРОНОВ ==========
    function buyDrone(type) {
        if (energy >= drones[type].price) {
            energy -= drones[type].price;
            drones[type].count++;
            drones[type].price = Math.floor(drones[type].price * 1.5);
            updateUI();
            sound.playBuy();
            
            if (tg) {
                tg.HapticFeedback?.notificationOccurred('success');
            }
        }
    }

    buyCommon.addEventListener('click', () => buyDrone('common'));
    buyRare.addEventListener('click', () => buyDrone('rare'));
    buyEpic.addEventListener('click', () => buyDrone('epic'));
    buyLegendary.addEventListener('click', () => buyDrone('legendary'));

    // ========== ПРЕСТИЖ ==========
    prestigeBtn.addEventListener('click', () => {
        if (energy >= 10000) {
            prestigeLevel++;
            energy = 0;
            drones = {
                common: { count: 0, price: 10 },
                rare: { count: 0, price: 50 },
                epic: { count: 0, price: 200 },
                legendary: { count: 0, price: 1000 }
            };
            updateUI();
            sound.playAchievement();
            
            tg?.showPopup({
                title: '🌟 ПРЕСТИЖ!',
                message: `Ты достиг ${prestigeLevel} уровня престижа!`,
                buttons: [{type: 'ok'}]
            });
        }
    });

    // ========== ТУРНИРЫ ==========
    window.joinTournament = function(type) {
        addEnergy(1000);
        tg?.showPopup({
            title: '🏆 Участие принято!',
            message: 'Ты в турнире! +1000 энергии',
            buttons: [{type: 'ok'}]
        });
    };

    window.createFriendTournament = function() {
        if (tg) {
            tg.switchInlineQuery('tournament', ['users']);
        } else {
            alert('Пригласи друзей через Telegram!');
        }
    };

    // ========== КЛАН ==========
    document.getElementById('sendClanMessage').addEventListener('click', () => {
        const input = document.getElementById('clanMessageInput');
        const msg = input.value.trim();
        if (msg) {
            const chat = document.getElementById('clanChat');
            chat.innerHTML += `<div class="clan-message">👤 ${currentPlayer.nickname}: ${msg}</div>`;
            input.value = '';
            chat.scrollTop = chat.scrollHeight;
            
            // Отправляем уведомление в Telegram
            if (tg) {
                tg.HapticFeedback?.impactOccurred('light');
            }
        }
    });

    // ========== БИТВА ==========
    document.getElementById('attackBossBtn').addEventListener('click', () => {
        const power = 1000 + (prestigeLevel * 500);
        bossHealth -= power;
        
        if (bossHealth < 0) bossHealth = 0;
        
        const percent = (bossHealth / 10000) * 100;
        document.getElementById('bossHealth').style.width = percent + '%';
        document.getElementById('bossHealthText').textContent = `Здоровье: ${Math.max(0, bossHealth)}`;
        
        // Добавляем игроков
        bossPlayers += Math.floor(Math.random() * 3);
        document.getElementById('bossPlayers').textContent = `Участвуют: ${bossPlayers} игроков`;
        
        if (bossHealth === 0) {
            const reward = 5000 + (prestigeLevel * 1000);
            addEnergy(reward);
            
            tg?.showPopup({
                title: '🎉 БОСС ПОБЕЖДЕН!',
                message: `Ты получил ${reward} энергии!`,
                buttons: [{type: 'ok'}]
            });
            
            bossHealth = 10000;
            bossPlayers = 5;
            document.getElementById('bossHealth').style.width = '100%';
            document.getElementById('bossHealthText').textContent = 'Здоровье: 10000';
            document.getElementById('bossPlayers').textContent = 'Участвуют: 5 игроков';
        }
        
        sound.playBuy();
        
        if (tg) {
            tg.HapticFeedback?.impactOccurred('heavy');
        }
    });

    // ========== ВИДЕОЗВОНОК ==========
    document.getElementById('startVideoCall').addEventListener('click', () => {
        if (currentPlayer.friends.length > 0) {
            tg?.showPopup({
                title: '📞 Видеозвонок',
                message: 'Звонок друзьям... (демо-режим)',
                buttons: [{type: 'ok'}]
            });
            
            // Анимация звонка
            const participants = document.getElementById('videoCallParticipants');
            participants.innerHTML += `
                <div style="width: 60px; text-align: center;">
                    <div style="width: 60px; height: 60px; background: #0ff; border-radius: 15px; animation: pulse 1s infinite;"></div>
                    <div style="color: white; font-size: 0.7rem;">Соединение...</div>
                </div>
            `;
        } else {
            tg?.showPopup({
                title: '👥 Нет друзей',
                message: 'Сначала добавь друзей!',
                buttons: [{type: 'ok'}]
            });
        }
    });

    // ========== TELEGRAM ФУНКЦИИ ==========
    document.getElementById('shareStoryBtn').addEventListener('click', () => {
        if (tg) {
            tg.shareToStory({
                text: `🚀 У меня ${Math.floor(energy)} энергии в КЛИКЕР 3000!`,
                widget_link: {
                    url: 'https://t.me/Clicker3000Bot',
                    name: 'Играть'
                }
            });
            
            // Увеличиваем просмотры
            const views = parseInt(document.getElementById('storyViews').textContent.match(/\d+/)[0]) + 1;
            document.getElementById('storyViews').textContent = `👁 ${views} просмотров`;
        } else {
            window.open('https://t.me/share/url?url=https://t.me/Clicker3000Bot', '_blank');
        }
    });

    document.getElementById('inviteFriendsBtn').addEventListener('click', () => {
        if (tg) {
            tg.switchInlineQuery('play', ['users']);
        } else {
            const link = `https://t.me/share/url?url=https://t.me/Clicker3000Bot&text=${encodeURIComponent('🚀 Заходи в КЛИКЕР 3000!')}`;
            window.open(link, '_blank');
        }
    });

    window.vote = function(clan) {
        // Обновляем голоса
        if (clan === 'clan1') pollVotes.clan1 += 5;
        if (clan === 'clan2') pollVotes.clan2 += 5;
        if (clan === 'clan3') pollVotes.clan3 += 5;
        
        const total = pollVotes.clan1 + pollVotes.clan2 + pollVotes.clan3;
        
        document.getElementById('vote1').textContent = Math.round(pollVotes.clan1 / total * 100) + '%';
        document.getElementById('voteBar1').style.width = (pollVotes.clan1 / total * 100) + '%';
        
        document.getElementById('vote2').textContent = Math.round(pollVotes.clan2 / total * 100) + '%';
        document.getElementById('voteBar2').style.width = (pollVotes.clan2 / total * 100) + '%';
        
        document.getElementById('vote3').textContent = Math.round(pollVotes.clan3 / total * 100) + '%';
        document.getElementById('voteBar3').style.width = (pollVotes.clan3 / total * 100) + '%';
        
        addEnergy(100);
        tg?.HapticFeedback?.impactOccurred('light');
    };

    // ========== ЗВУК ==========
    soundToggle.addEventListener('click', () => sound.toggle());

    // ========== СОБЫТИЯ КЛИКА ==========
    clickBtn.addEventListener('touchstart', handleTap, { passive: false });
    clickBtn.addEventListener('mousedown', handleTap);

    // ========== АВТО-КЛИКЕР ==========
    setInterval(() => {
        let totalPower = 
            drones.common.count * 1 +
            drones.rare.count * 2 +
            drones.epic.count * 5 +
            drones.legendary.count * 15;

        if (totalPower > 0) {
            addEnergy(totalPower);
        }
    }, 1000);

    // ========== АВТОСОХРАНЕНИЕ ==========
    setInterval(() => {
        saveGame();
    }, 30000);

    // ========== TELEGRAM BACK BUTTON ==========
    if (tg) {
        tg.BackButton.onClick(() => {
            tg.close();
        });
    }

    // ========== ИНИЦИАЛИЗАЦИЯ ==========
    updateUI();
</script>
</body>
</html>
