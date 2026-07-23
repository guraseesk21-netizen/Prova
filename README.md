<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Il Mio Spazio Personale</title>
    <style>
        /* CSS: Grafica e Stile */
        body {
            background: linear-gradient(135deg, #1e1e2f, #2a2a40);
            color: #e0e0e0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }

        .card {
            background: #252538;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            max-width: 400px;
            text-align: center;
            border: 1px solid #3b3b58;
        }

        .card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 12px;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        h1 {
            color: #ff79c6;
            font-size: 1.8rem;
            margin-bottom: 10px;
        }

        p {
            color: #a9a9c2;
            font-size: 0.95rem;
            line-height: 1.6;
        }

        .tag-container {
            margin: 20px 0;
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .tag {
            background: #bd93f9;
            color: #1e1e2f;
            padding: 5px 12px;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .btn {
            display: inline-block;
            background: #ff79c6;
            color: #1e1e2f;
            padding: 10px 20px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
            margin-top: 10px;
        }

        .btn:hover {
            background: #ff92d0;
            transform: translateY(-2px);
        }
    </style>
</head>
<body>

    <!-- HTML: Struttura e Contenuti -->
    <div class="card">
        <!-- Immagine di esempio da Unsplash (Scacchi/Aesthetic) -->
        <img src="https://images.unsplash.com/photo-1529699211952-734e80c4d42b?w=600&auto=format&fit=crop" alt="Scacchiera">
        
        <h1>Note & Strategia</h1>
        <p>Uno spazio minimal per esplorare la logica dietro le cose, la struttura del mondo e i dettagli invisibili.</p>
        
        <div class="tag-container">
            <span class="tag">♟️ Scacchi</span>
            <span class="tag">🐍 Python</span>
            <span class="tag">📖 Trama</span>
        </div>

        <a href="#" class="btn">Esplora Progetti</a>
    </div>

</body>
</html>
