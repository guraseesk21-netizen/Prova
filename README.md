<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arcade Strategico 🎮</title>
    <style>
        /* DESIGN COLORATO E NEON (CSS) */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
            color: #ffffff;
            font-family: 'Poppins', 'Segoe UI', Roboto, sans-serif;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 30px 15px;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
        }

        header h1 {
            font-size: 2.8rem;
            background: linear-gradient(45deg, #ff007f, #7928ca, #00dfd8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 8px;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        header p {
            color: #b8c1ec;
            font-size: 1.1rem;
        }

        /* CONTAINER PRINCIPALE PIÙ GRANDE */
        .main-container {
            background: rgba(255, 255, 255, 0.07);
            backdrop-filter: blur(12px);
            border: 2px solid rgba(255, 255, 255, 0.15);
            border-radius: 24px;
            padding: 35px;
            max-width: 650px;
            width: 100%;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.6);
            text-align: center;
        }

        .game-zone {
            background: #181925;
            border-radius: 18px;
            padding: 25px;
            margin: 20px 0;
            border: 2px solid #ff007f;
            box-shadow: 0 0 15px rgba(255, 0, 127, 0.3);
        }

        .game-title {
            color: #00f2fe;
            font-size: 1.5rem;
            margin-bottom: 12px;
        }

        .instruction {
            color: #d1d5db;
            margin-bottom: 20px;
        }

        /* INPUT E BOTTONI COLORATI */
        .input-group {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin-bottom: 20px;
        }

        input[type="number"] {
            width: 90px;
            padding: 12px;
            font-size: 1.4rem;
            border-radius: 12px;
            border: 2px solid #7928ca;
            background: #0f0c29;
            color: #fff;
            text-align: center;
            outline: none;
        }

        button {
            background: linear-gradient(45deg, #ff007f, #7928ca);
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 12px rgba(255, 0, 127, 0.4);
        }

        button:hover {
            transform: translateY(-3px) scale(1.03);
            box-shadow: 0 6px 20px rgba(255, 0, 127, 0.7);
        }

        .message {
            font-size: 1.2rem;
            font-weight: bold;
            min-height: 30px;
            margin: 15px 0;
            color: #ffea00;
        }

        /* SCOREBOARD */
        .stats {
            display: flex;
            justify-content: space-around;
            background: rgba(0, 0, 0, 0.4);
            padding: 15px;
            border-radius: 12px;
            margin-top: 15px;
        }

        .stat-box {
            font-size: 1rem;
        }

        .stat-box span {
            color: #00dfd8;
            font-weight: bold;
            font-size: 1.2rem;
        }

        /* SEZIONE EXTRA IN BASSO */
        .extra-badges {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 25px;
            flex-wrap: wrap;
        }

        .badge {
            background: rgba(255, 255, 255, 0.1);
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.9rem;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
    </style>
</head>
<body>

    <header>
        <h1>Ayanokoji Game Arcade 🎯</h1>
        <p>Allena la tua mente: Logica, Strategia e Calcolo</p>
    </header>

    <div class="main-container">
        
        <!-- SEZIONE GIOCO -->
        <div class="game-zone" id="gameZone">
            <h2 class="game-title">🔮 Indovina il Codice Segreto</h2>
            <p class="instruction">Ho pensato a un numero tra <b>1</b> e <b>20</b>. Usa la tua logica per trovarlo nel minor numero di tentativi!</p>

            <div class="input-group">
                <input type="number" id="guessInput" min="1" max="20" placeholder="?">
                <button onclick="checkGuess()">TENTA</button>
            </div>

            <div class="message" id="message">Fai la tua prima mossa...</div>

            <div class="stats">
                <div class="stat-box">Tentativi: <span id="attempts">0</span></div>
                <div class="stat-box">Miglior Record: <span id="bestScore">-</span></div>
            </div>
            
            <button onclick="resetGame()" style="margin-top: 20px; background: #333; font-size: 0.9rem;">Riavvia Partita 🔄</button>
        </div>

        <!-- BADGES IN BASSO -->
        <div class="extra-badges">
            <span class="badge">♟️ Strategia</span>
            <span class="badge">🔥 Neon Style</span>
            <span class="badge">🐍 Python & JS Power</span>
        </div>

    </div>

    <!-- LOGICA DEL GIOCO (JAVASCRIPT) -->
    <script>
        let secretNum = Math.floor(Math.random() * 20) + 1;
        let attempts = 0;
        let bestScore = localStorage.getItem('bestScore') || '-';

        document.getElementById('bestScore').innerText = bestScore;

        function checkGuess() {
            const userGuess = parseInt(document.getElementById('guessInput').value);
            const msg = document.getElementById('message');

            if (isNaN(userGuess) || userGuess < 1 || userGuess > 20) {
                msg.innerText = "⚠️ Inserisci un numero valido da 1 a 20!";
                msg.style.color = "#ff4757";
                return;
            }

            attempts++;
            document.getElementById('attempts').innerText = attempts;

            if (userGuess === secretNum) {
                msg.innerText = `🎉 VITTORIA! Hai indovinato il numero ${secretNum} in ${attempts} tentativi!`;
                msg.style.color = "#2ed573";
                document.getElementById('gameZone').style.borderColor = "#2ed573";
                document.getElementById('gameZone').style.boxShadow = "0 0 25px rgba(46, 213, 115, 0.8)";

                if (bestScore === '-' || attempts < bestScore) {
                    bestScore = attempts;
                    localStorage.setItem('bestScore', bestScore);
                    document.getElementById('bestScore').innerText = bestScore;
                }
            } else if (userGuess < secretNum) {
                msg.innerText = "📈 Troppo BASSO! Prova un numero più ALTO.";
                msg.style.color = "#00f2fe";
            } else {
                msg.innerText = "📉 Troppo ALTO! Prova un numero più BASSO.";
                msg.style.color = "#ff79c6";
            }
        }

        function resetGame() {
            secretNum = Math.floor(Math.random() * 20) + 1;
            attempts = 0;
            document.getElementById('attempts').innerText = 0;
            document.getElementById('guessInput').value = '';
            document.getElementById('message').innerText = "Nuovo numero generato! Fai la tua mossa...";
            document.getElementById('message').style.color = "#ffea00";
            document.getElementById('gameZone').style.borderColor = "#ff007f";
            document.getElementById('gameZone').style.boxShadow = "0 0 15px rgba(255, 0, 127, 0.3)";
        }
    </script>
</body>
</html>
