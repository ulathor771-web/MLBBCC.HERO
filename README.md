<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mobile Legends: Bang Bang - Official Fan Site</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            background: rgba(0, 0, 0, 0.9);
            color: #fff;
            padding: 2rem;
            text-align: center;
            border-radius: 15px;
            margin-bottom: 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        header h1 {
            font-size: 3rem;
            margin-bottom: 0.5rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        .stat-card {
            background: rgba(255, 255, 255, 0.95);
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            transform: translateY(0);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .stat-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            color: #667eea;
            display: block;
        }

        .stat-label {
            font-size: 1.1rem;
            color: #666;
            margin-top: 0.5rem;
        }

        .section {
            background: rgba(255, 255, 255, 0.95);
            padding: 3rem;
            border-radius: 15px;
            margin-bottom: 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .section h2 {
            color: #333;
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            text-align: center;
        }

        .heroes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .hero-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 1.5rem;
            border-radius: 12px;
            text-align: center;
            transition: all 0.3s ease;
            border: 3px solid transparent;
        }

        .hero-card:hover {
            transform: scale(1.05);
            border-color: #667eea;
            box-shadow: 0 15px 35px rgba(102, 126, 234, 0.4);
        }

        .hero-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(45deg, #667eea, #764ba2);
            border-radius: 50%;
            margin: 0 auto 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            font-weight: bold;
        }

        .hero-name {
            font-size: 1.3rem;
            font-weight: bold;
            color: #333;
            margin-bottom: 0.5rem;
        }

        .hero-role {
            color: #667eea;
            font-weight: bold;
        }

        .features-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            list-style: none;
        }

        .features-list li {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem;
            border-radius: 12px;
            text-align: center;
            font-size: 1.1rem;
        }

        .features-list li::before {
            content: "⭐";
            font-size: 2rem;
            display: block;
            margin-bottom: 1rem;
        }

        footer {
            text-align: center;
            padding: 2rem;
            color: white;
            background: rgba(0, 0, 0, 0.8);
            border-radius: 15px;
            margin-top: 2rem;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2rem;
            }
            
            .container {
                padding: 10px;
            }
            
            .section {
                padding: 2rem 1.5rem;
            }
        }

        .pulse {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1 class="pulse">Mobile Legends: Bang Bang</h1>
            <p>The Ultimate MOBA Experience on Mobile</p>
        </header>

        <div class="stats-grid">
            <div class="stat-card">
                <span class="stat-number">130+</span>
                <div class="stat-label">Unique Heroes</div>
            </div>
            <div class="stat-card">
                <span class="stat-number">10</span>
                <div class="stat-label">Minute Matches</div>
            </div>
            <div class="stat-card">
                <span class="stat-number">5v5</span>
                <div class="stat-label">Epic Team Battles</div>
            </div>
            <div class="stat-card">
                <span class="stat-number">100M+</span>
                <div class="stat-label">Active Players</div>
            </div>
        </div>

        <div class="section">
            <h2>🏆 Game Overview</h2>
            <p style="font-size: 1.2rem; text-align: center; max-width: 800px; margin: 0 auto 2rem; line-height: 1.8;">
                Mobile Legends: Bang Bang is a thrilling 5v5 multiplayer online battle arena (MOBA) game featuring 
                over <strong>130 unique heroes</strong> with diverse abilities. Destroy the enemy’s base while 
                defending your own, work as a team, and prepare for epic team fights!
            </p>
        </div>

        <div class="section">
            <h2>🦸‍♂️ Featured Heroes (Sample of 130+)</h2>
            <div class="heroes-grid">
                <div class="hero-card">
                    <div class="hero-icon">LG</div>
                    <div class="hero-name">Lancelot</div>
                    <div class="hero-role">Assassin</div>
                </div>
                <div class="hero-card">
                    <div class="hero-icon">GS</div>
                    <div class="hero-name">Gusion</div>
                    <div class="hero-role">Assassin</div>
                </div>
                <div class="hero-card">
                    <div class="hero-icon">FM</div>
                    <div class="hero-name">Fanny</div>
                    <div class="hero-role">Assassin</div>
                </div>
                <div class="hero-card">
                    <div class="hero-icon">AK</div>
                    <div class="hero-name">Alucard</div>
                    <div class="hero-role">Fighter</div>
                </div>
                <div class="hero-card">
                    <div class="hero-icon">ES</div>
                    <div class="hero-name">Estes</div>
                    <div class="hero-role">Support</div>
                </div>
                <div class="hero-card">
                    <div class="hero-icon">LY</div>
                    <div class="hero-name">Layla</div>
                    <div class="hero-role">Marksman</div>
                </div>
            </div>
            <p style="text-align: center; margin-top: 2rem; font-style: italic;">
                ...and <strong>124+ more heroes</strong> waiting to be mastered!
            </p>
        </div>

        <div class="section">
            <h2>✨ Key Features</h2>
            <ul class="features-list">
                <li>Lightning-fast 10-minute matches</li>
                <li>130+ unique mobile heroes with powerful skills</li>
                <li>Classic MOBA lane pushing with team strategy</li>
                <li>Smart AI assistant for solo practice</li>
                <li>Multiple game modes including Classic, Arcade, and Brawl</li>
                <li>Fair matchmaking system</li>
                <li>Regular hero balance updates</li>
            </ul>
        </div>

        <footer>
            <p>&copy; 2024 Mobile Legends Fan Site | Play Mobile Legends: Bang Bang on Android & iOS</p>
            <p><strong>Download now and join millions of players worldwide!</strong></p>
        </footer>
    </div>
</body>
</html>
