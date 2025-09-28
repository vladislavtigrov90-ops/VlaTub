<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VideoHub - Ваша видеоплатформа</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Roboto', Arial, sans-serif;
        }

        body {
            background-color: #0f0f0f;
            color: #ffffff;
        }

        /* Header Styles */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 16px;
            height: 56px;
            background-color: #0f0f0f;
            border-bottom: 1px solid #272727;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 24px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 2px;
            color: #ffffff;
            font-size: 20px;
            font-weight: bold;
            text-decoration: none;
        }

        .logo-icon {
            color: #ff0000;
            font-size: 24px;
        }

        .search-container {
            display: flex;
            align-items: center;
            width: 540px;
        }

        .search-input {
            flex: 1;
            height: 40px;
            padding: 0 16px;
            background-color: #121212;
            border: 1px solid #303030;
            border-radius: 20px 0 0 20px;
            color: #ffffff;
            font-size: 16px;
        }

        .search-button {
            height: 40px;
            padding: 0 20px;
            background-color: #303030;
            border: 1px solid #303030;
            border-radius: 0 20px 20px 0;
            color: #ffffff;
            cursor: pointer;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .icon-button {
            background: none;
            border: none;
            color: #ffffff;
            font-size: 20px;
            cursor: pointer;
            padding: 8px;
            border-radius: 50%;
        }

        .icon-button:hover {
            background-color: #272727;
        }

        .user-avatar {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background-color: #ff0000;
            color: #ffffff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        /* Sidebar Styles */
        .sidebar {
            position: fixed;
            top: 56px;
            left: 0;
            width: 240px;
            height: calc(100vh - 56px);
            background-color: #0f0f0f;
            overflow-y: auto;
            padding: 12px 0;
        }

        .sidebar-section {
            padding: 8px 0;
            border-bottom: 1px solid #272727;
        }

        .sidebar-item {
            display: flex;
            align-items: center;
            gap: 24px;
            padding: 10px 24px;
            color: #ffffff;
            text-decoration: none;
            font-size: 14px;
            transition: background-color 0.2s;
        }

        .sidebar-item:hover {
            background-color: #272727;
        }

        .sidebar-item.active {
            background-color: #272727;
        }

        .sidebar-icon {
            font-size: 18px;
            width: 24px;
            text-align: center;
        }

        /* Main Content Styles */
        .main-content {
            margin-left: 240px;
            margin-top: 56px;
            padding: 24px;
        }

        .categories {
            display: flex;
            gap: 12px;
            margin-bottom: 24px;
            overflow-x: auto;
            padding-bottom: 12px;
        }

        .category-chip {
            padding: 8px 12px;
            background-color: #272727;
            border: none;
            border-radius: 8px;
            color: #ffffff;
            font-size: 14px;
            cursor: pointer;
            white-space: nowrap;
        }

        .category-chip.active {
            background-color: #ffffff;
            color: #0f0f0f;
        }

        .videos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 24px;
        }

        .video-card {
            cursor: pointer;
            transition: transform 0.2s;
        }

        .video-card:hover {
            transform: scale(1.02);
        }

        .thumbnail {
            position: relative;
            width: 100%;
            aspect-ratio: 16/9;
            border-radius: 12px;
            overflow: hidden;
            background-color: #272727;
            margin-bottom: 12px;
        }

        .thumbnail img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .duration {
            position: absolute;
            bottom: 8px;
            right: 8px;
            background-color: rgba(0, 0, 0, 0.8);
            color: #ffffff;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 12px;
        }

        .video-info {
            display: flex;
            gap: 12px;
        }

        .channel-avatar {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background-color: #ff0000;
            flex-shrink: 0;
        }

        .video-details {
            flex: 1;
        }

        .video-title {
            color: #ffffff;
            font-size: 16px;
            font-weight: 500;
            margin-bottom: 4px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .channel-name {
            color: #aaaaaa;
            font-size: 14px;
            margin-bottom: 2px;
        }

        .video-meta {
            color: #aaaaaa;
            font-size: 14px;
        }

        /* Responsive */
        @media (max-width: 1200px) {
            .sidebar {
                width: 72px;
            }
            .sidebar-item span {
                display: none;
            }
            .main-content {
                margin-left: 72px;
            }
        }

        @media (max-width: 768px) {
            .search-container {
                width: 200px;
            }
            .videos-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="header-left">
            <button class="icon-button">☰</button>
            <a href="#" class="logo">
                <span class="logo-icon">▶</span>
                VideoHub
            </a>
        </div>
        
        <div class="search-container">
            <input type="text" class="search-input" placeholder="Введите запрос">
            <button class="search-button">🔍</button>
        </div>
        
        <div class="header-right">
            <button class="icon-button">📹</button>
            <button class="icon-button">🔔</button>
            <div class="user-avatar">U</div>
        </div>
    </header>

    <!-- Sidebar -->
    <nav class="sidebar">
        <div class="sidebar-section">
            <a href="#" class="sidebar-item active">
                <span class="sidebar-icon">🏠</span>
                <span>Главная</span>
            </a>
            <a href="#" class="sidebar-item">
                <span class="sidebar-icon">🔥</span>
                <span>В тренде</span>
            </a>
            <a href="#" class="sidebar-item">
                <span class="sidebar-icon">📚</span>
                <span>Подписки</span>
            </a>
        </div>
        
        <div class="sidebar-section">
            <a href="#" class="sidebar-item">
                <span class="sidebar-icon">📼</span>
                <span>Библиотека</span>
            </a>
            <a href="#" class="sidebar-item">
                <span class="sidebar-icon">📜</span>
                <span>История</span>
            </a>
            <a href="#" class="sidebar-item">
                <span class="sidebar-icon">⏱️</span>
                <span>Смотреть позже</span>
            </a>
            <a href="#" class="sidebar-item">
                <span class="sidebar-icon">👍</span>
                <span>Понравившиеся</span>
            </a>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="main-content">
        <!-- Categories -->
        <div class="categories">
            <button class="category-chip active">Все</button>
            <button class="category-chip">Музыка</button>
            <button class="category-chip">Игры</button>
            <button class="category-chip">Прямые трансляции</button>
            <button class="category-chip">Спорт</button>
            <button class="category-chip">Новости</button>
            <button class="category-chip">Обучение</button>
            <button class="category-chip">Комиксы</button>
            <button class="category-chip">Кулинария</button>
        </div>

        <!-- Videos Grid -->
        <div class="videos-grid">
            <!-- Video 1 -->
            <div class="video-card">
                <div class="thumbnail">
                    <div style="background: linear-gradient(45deg, #ff6b6b, #ffa726); height: 100%;"></div>
                    <span class="duration">10:25</span>
                </div>
                <div class="video-info">
                    <div class="channel-avatar" style="background-color: #4ecdc4;"></div>
                    <div class="video-details">
                        <h3 class="video-title">Как создать современный веб-сайт с нуля | Полное руководство для начинающих</h3>
                        <p class="channel-name">WebDev Pro</p>
                        <p class="video-meta">125K просмотров • 2 дня назад</p>
                    </div>
                </div>
            </div>

            <!-- Video 2 -->
            <div class="video-card">
                <div class="thumbnail">
                    <div style="background: linear-gradient(45deg, #42a5f5, #478ed1); height: 100%;"></div>
                    <span class="duration">15:42</span>
                </div>
                <div class="video-info">
                    <div class="channel-avatar" style="background-color: #ffa726;"></div>
                    <div class="video-details">
                        <h3 class="video-title">Изучаем JavaScript за 1 час - Быстрый старт для новичков</h3>
                        <p class="channel-name">CodeMaster</p>
                        <p class="video-meta">89K просмотров • 1 неделя назад</p>
                    </div>
                </div>
            </div>

            <!-- Video 3 -->
            <div class="video-card">
                <div class="thumbnail">
                    <div style="background: linear-gradient(45deg, #66bb6a, #4caf50); height: 100%;"></div>
                    <span class="duration">8:17</span>
                </div>
                <div class="video-info">
                    <div class="channel-avatar" style="background-color: #f06292;"></div>
                    <div class="video-details">
                        <h3 class="video-title">Топ 5 фишек CSS которые вы должны знать в 2024</h3>
                        <p class="channel-name">CSS Wizard</p>
                        <p class="video-meta">45K просмотров • 3 дня назад</p>
                    </div>
                </div>
            </div>

            <!-- Video 4 -->
            <div class="video-card">
                <div class="thumbnail">
                    <div style="background: linear-gradient(45deg, #ab47bc, #8e24aa); height: 100%;"></div>
                    <span class="duration">22:35</span>
                </div>
                <div class="video-info">
                    <div class="channel-avatar" style="background-color: #26c6da;"></div>
                    <div class="video-details">
                        <h3 class="video-title">React vs Vue vs Angular - Что выбрать в 2024?</h3>
                        <p class="channel-name">Framework Wars</p>
                        <p class="video-meta">156K просмотров • 2 недели назад</p>
                    </div>
                </div>
            </div>

            <!-- Video 5 -->
            <div class="video-card">
                <div class="thumbnail">
                    <div style="background: linear-gradient(45deg, #ffa726, #fb8c00); height: 100%;"></div>
                    <span class="duration">12:08</span>
                </div>
                <div class="video-info">
                    <div class="channel-avatar" style="background-color: #7e57c2;"></div>
                    <div class="video-details">
                        <h3 class="video-title">Создаем мобильное приложение за 10 минут | Flutter tutorial</h3>
                        <p class="channel-name">Mobile Dev</p>
                        <p class="video-meta">78K просмотров • 5 дней назад</p>
                    </div>
                </div>
            </div>

            <!-- Video 6 -->
            <div class="video-card">
                <div class="thumbnail">
                    <div style="background: linear-gradient(45deg, #ef5350, #e53935); height: 100%;"></div>
                    <span class="duration">18:52</span>
                </div>
                <div class="video-info">
                    <div class="channel-avatar" style="background-color: #d4e157;"></div>
                    <div class="video-details">
                        <h3 class="video-title">Python для анализа данных - Pandas и NumPy основы</h3>
                        <p class="channel-name">Data Science RU</p>
                        <p class="video-meta">92K просмотров • 1 месяц назад</p>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <script>
        // Базовый JavaScript для интерактивности
        document.addEventListener('DOMContentLoaded', function() {
            // Обработка поиска
            const searchInput = document.querySelector('.search-input');
            const searchButton = document.querySelector('.search-button');
            
            searchButton.addEventListener('click', function() {
                const query = searchInput.value.trim();
                if (query) {
                    alert(`Поиск: ${query}`);
                    // Здесь будет реальная логика поиска
                }
            });
            
            searchInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    searchButton.click();
                }
            });
            
            // Обработка кликов по видео
            const videoCards = document.querySelectorAll('.video-card');
            videoCards.forEach(card => {
                card.addEventListener('click', function() {
                    alert('Воспроизведение видео');
                    // Здесь будет переход на страницу просмотра видео
                });
            });
            
            // Обработка категорий
            const categoryChips = document.querySelectorAll('.category-chip');
            categoryChips.forEach(chip => {
                chip.addEventListener('click', function() {
                    categoryChips.forEach(c => c.classList.remove('active'));
                    this.classList.add('active');
                });
            });
        });
    </script>
</body>
</html>
