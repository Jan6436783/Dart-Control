<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Claudia & Jannis | Dart Master</title>
    <style>
        :root {
            --primär: #d2a679;
            --akzent: #ffcc00;
            --hintergrund-dunkel: #1a1a1a;
            --karte-bg: rgba(30, 30, 30, 0.95);
            --text: #ffffff;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background: linear-gradient(rgba(0,0,0,0.8), rgba(0,0,0,0.85)), 
                        url('https://images.unsplash.com/photo-1544197150-b99a580bb7a8?q=80&w=2070') center/cover no-repeat fixed;
            color: var(--text);
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        header {
            padding: 35px 20px;
            text-align: center;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(15px);
            border-bottom: 3px solid var(--primär);
        }

        header h1 {
            margin: 0;
            font-size: 28px;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--text);
        }

        header .namen {
            color: var(--primär);
            font-size: 16px;
            margin-top: 8px;
            font-style: italic;
            letter-spacing: 4px;
        }

        .container {
            flex: 1;
            max-width: 600px;
            margin: 15px auto;
            padding: 0 15px;
            width: 100%;
            box-sizing: border-box;
        }

        .bereich-titel {
            font-size: 20px;
            margin: 20px 0 15px 0;
            color: var(--primär);
            display: flex;
            align-items: center;
            gap: 10px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .bereich-titel::after {
            content: "";
            flex: 1;
            height: 1px;
            background: rgba(210, 166, 121, 0.3);
        }

        .auswahl-liste {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .spieler-raster {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
        }

        .knopf {
            background: linear-gradient(145deg, #3a3a3a, #222);
            border: 1px solid var(--primär);
            color: white;
            padding: 18px;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.2s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 5px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.4);
        }

        .spiel-knopf {
            align-items: flex-start;
            padding: 20px;
            text-align: left;
        }

        .spiel-titel {
            font-size: 18px;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .spiel-info {
            font-size: 13px;
            color: rgba(255,255,255,0.6);
            font-weight: normal;
            margin-top: 4px;
            line-height: 1.3;
        }

        .knopf:active {
            transform: scale(0.97);
            background: var(--primär);
            color: #1a1a1a;
        }

        .knopf-zurueck {
            background: transparent;
            border: 1px solid rgba(255,255,255,0.2);
            margin-bottom: 15px;
            width: fit-content;
            padding: 8px 16px;
            font-size: 13px;
            border-radius: 10px;
        }

        .karte {
            background: var(--karte-bg);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.6);
        }

        .schritt-liste {
            padding: 0;
            list-style: none;
        }

        .schritt-liste li {
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 12px;
            background: rgba(255,255,255,0.05);
            padding: 12px;
            border-radius: 12px;
        }

        .zahl-badge {
            background: var(--primär);
            color: #000;
            min-width: 26px;
            height: 26px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
            font-size: 14px;
        }

        .fokus { color: var(--akzent); font-weight: bold; }

        footer {
            text-align: center;
            padding: 20px;
            font-size: 11px;
            color: rgba(255,255,255,0.3);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .seite-animiert {
            animation: slideIn 0.3s ease-out;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<header>
    <h1>🎯 DART KONTROLLE</h1>
    <div class="namen">CLAUDIA & JANNIS</div>
</header>

<div class="container" id="app"></div>

<footer>
    Exklusiv für Claudia & Jannis
</footer>

<script>
    const app = document.getElementById("app");

    function render(inhalt) {
        app.innerHTML = `<div class="seite-animiert">${inhalt}</div>`;
    }

    function zeigeStart() {
        let html = `
            <div style="display: flex; justify-content: flex-end;">
                <div class="knopf-zurueck" onclick="zeigeEinstellungen()">⚙️ Einstellungen</div>
            </div>
            <div class="bereich-titel">Spieler wählen</div>
            <div class="spieler-raster">
        `;

        for (let i = 1; i <= 8; i++) {
            html += `<div class="knopf" onclick="zeigeSpiele(${i})">
                        <span style="font-size: 22px;">👤</span>
                        <b>${i} Spieler</b>
                     </div>`;
        }

        html += `</div>`;
        render(html);
    }

    function zeigeSpiele(anzahl) {
        let html = `
            <div class="knopf-zurueck" onclick="zeigeStart()">← Zurück</div>
            <div class="bereich-titel">Spiele für ${anzahl} Personen</div>
            <div class="auswahl-liste">
                
                <div class="knopf spiel-knopf" onclick="zeigeDetails('301', ${anzahl})">
                    <div class="spiel-titel">🎯 301</div>
                    <div class="spiel-info">Der Klassiker. Von 301 auf exakt Null runterspielen.</div>
                </div>

                <div class="knopf spiel-knopf" onclick="zeigeDetails('501', ${anzahl})">
                    <div class="spiel-titel">🎯 501</div>
                    <div class="spiel-info">Turnier-Modus. Mehr Ausdauer gefragt als bei 301.</div>
                </div>

                <div class="knopf spiel-knopf" onclick="zeigeDetails('Cricket', ${anzahl})">
                    <div class="spiel-titel">🏏 Cricket</div>
                    <div class="spiel-info">Triff die Zahlen 15-20 und das Bullseye je 3-mal.</div>
                </div>

                <div class="knopf spiel-knopf" onclick="zeigeDetails('Die Welt', ${anzahl})">
                    <div class="spiel-titel">🌍 Die Welt</div>
                    <div class="spiel-info">Einmal rundherum: Triff alle Zahlen von 1 bis 20.</div>
                </div>

            </div>
        `;
        render(html);
    }

    function zeigeDetails(spiel, anzahl) {
        let anleitung = "";
        
        if(spiel.includes("01")) {
            anleitung = `
                <ul class="schritt-liste">
                    <li><div class="zahl-badge">1</div> <span>Drücke <span class="fokus">GAME</span> am Schrank.</span></li>
                    <li><div class="zahl-badge">2</div> <span>Wähle <span class="fokus">${spiel}</span> im Menü.</span></li>
                    <li><div class="zahl-badge">3</div> <span>Drücke <span class="fokus">PLAYER</span> bis P${anzahl} erscheint.</span></li>
                    <li><div class="zahl-badge">4</div> <span>Drücke <span class="fokus">START</span>. Viel Erfolg!</span></li>
                </ul>`;
        } else if(spiel === "Cricket") {
            anleitung = `
                <ul class="schritt-liste">
                    <li><div class="zahl-badge">1</div> <span>Drücke die Taste <span class="fokus">CRICKET</span>.</span></li>
                    <li><div class="zahl-badge">2</div> <span>Stelle auf <span class="fokus">${anzahl} Spieler</span> ein.</span></li>
                    <li><div class="zahl-badge">3</div> <span>Taktik-Tipp: Schließe hohe Zahlen zuerst!</span></li>
                </ul>`;
        } else {
            anleitung = `<p style="line-height: 1.5; padding: 10px; background: rgba(255,255,255,0.05); border-radius: 10px;">
                Einfach nacheinander die Zahlen 1, 2, 3 ... bis 20 treffen. Wer zuerst die 20 hat, gewinnt die Runde!
            </p>`;
        }

        let html = `
            <div class="knopf-zurueck" onclick="zeigeSpiele(${anzahl})">← Zurück</div>
            <div class="karte">
                <div style="font-size: 12px; color: var(--primär); letter-spacing: 2px; margin-bottom: 5px;">MODUS AKTIV</div>
                <h2 style="margin: 0 0 20px 0; font-size: 26px;">${spiel}</h2>
                ${anleitung}
            </div>
            <div class="knopf" style="background: var(--primär); color: black; font-weight: bold;" onclick="zeigeStart()">SPIEL BEENDEN</div>
        `;
        render(html);
    }

    function zeigeEinstellungen() {
        let html = `
            <div class="knopf-zurueck" onclick="zeigeStart()">← Zurück</div>
            <div class="karte">
                <h2 style="margin: 0 0 15px 0;">⚙️ Setup</h2>
                <div style="margin-bottom: 10px; font-weight: bold;">Lautstärke:</div>
                <ul class="schritt-liste">
                    <li><div class="zahl-badge">1</div> <span><span class="fokus">OPTION</span> drücken bis "VOL" erscheint.</span></li>
                    <li><div class="zahl-badge">2</div> <span>Mit <span class="fokus">PLAYER</span> Stufe wählen (0-7).</span></li>
                </ul>
            </div>
            <div class="karte">
                <h2 style="margin: 0 0 15px 0;">🔄 Reset</h2>
                <p>Halte <span class="fokus">START/HOLD</span> für 3 Sekunden gedrückt, um das Spiel abzubrechen.</p>
            </div>
        `;
        render(html);
    }

    zeigeStart();
</script>

</body>
</html>
