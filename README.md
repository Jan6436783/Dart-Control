<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Claudia & Jannis | Dart Lounge</title>
    <style>
        :root {
            --gold: linear-gradient(135deg, #bf953f, #fcf6ba, #b38728, #fbf5b7, #aa771c);
            --gold-fest: #c5a059;
            --bg: #0a0a0a;
            --karte-glas: rgba(255, 255, 255, 0.03);
            --border: rgba(197, 160, 89, 0.3);
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Inter', 'Segoe UI', sans-serif;
            background: radial-gradient(circle at center, #1a1a1a 0%, #050505 100%);
            background-image: url('https://www.transparenttextures.com/patterns/black-mamba.png');
            color: #e0e0e0;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            letter-spacing: 0.5px;
        }

        header {
            padding: 50px 20px;
            text-align: center;
            border-bottom: 1px solid var(--border);
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(20px);
        }

        header h1 {
            margin: 0;
            font-size: 12px;
            letter-spacing: 8px;
            text-transform: uppercase;
            font-weight: 300;
            color: var(--gold-fest);
            margin-bottom: 10px;
        }

        .lounge-titel {
            font-size: 36px;
            font-family: 'Times New Roman', serif;
            font-style: italic;
            background: var(--gold);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 5px;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.5));
        }

        .container {
            flex: 1;
            max-width: 500px;
            margin: 30px auto;
            padding: 0 20px;
            width: 100%;
            box-sizing: border-box;
        }

        .bereichs-header {
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 4px;
            color: rgba(255,255,255,0.4);
            margin: 30px 0 20px 0;
            text-align: center;
        }

        .spieler-raster {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }

        .knopf {
            background: var(--karte-glas);
            border: 1px solid var(--border);
            border-radius: 0;
            padding: 25px;
            color: white;
            cursor: pointer;
            transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
            text-transform: uppercase;
            font-size: 11px;
            letter-spacing: 2px;
            text-align: center;
        }

        .knopf:hover {
            background: rgba(197, 160, 89, 0.1);
            border-color: var(--gold-fest);
            transform: translateY(-2px);
        }

        .knopf-spiel {
            display: flex;
            flex-direction: column;
            text-align: left;
            margin-bottom: 15px;
            border-left: 3px solid var(--gold-fest);
            padding: 20px;
        }

        .spiel-name {
            font-size: 18px;
            color: var(--gold-fest);
            margin-bottom: 5px;
            font-family: serif;
            text-transform: none;
        }

        .spiel-beschreibung {
            font-size: 11px;
            color: rgba(255,255,255,0.5);
            text-transform: none;
            letter-spacing: 0.5px;
        }

        .nav-zurueck {
            font-size: 10px;
            letter-spacing: 3px;
            text-transform: uppercase;
            color: var(--gold-fest);
            cursor: pointer;
            margin-bottom: 30px;
            display: inline-block;
            border-bottom: 1px solid var(--gold-fest);
            padding-bottom: 2px;
        }

        .detail-karte {
            background: rgba(255,255,255,0.02);
            padding: 40px;
            border: 1px solid var(--border);
            line-height: 1.8;
        }

        .schritt-item {
            margin-bottom: 20px;
            border-bottom: 1px solid rgba(255,255,255,0.05);
            padding-bottom: 10px;
            font-size: 14px;
        }

        .schritt-nummer {
            color: var(--gold-fest);
            font-size: 10px;
            margin-right: 15px;
            font-weight: bold;
        }

        footer {
            padding: 40px;
            text-align: center;
            font-size: 9px;
