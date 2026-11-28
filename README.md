
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>PandoSMP | Minecraft SMP</title>

    <style>
        * {
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #050b18, #10251b);
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
        }

        nav {
            background: #101d29;
            border: 1px solid #168b9f;
            padding: 20px;
            border-radius: 15px;
            position: sticky;
            top: 10px;
            z-index: 10;
        }

        nav a {
            color: #55ddff;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: white;
        }

        .logo {
            width: 100%;
            max-width: 650px;
            margin: 40px auto 10px;
            display: block;
            filter: drop-shadow(0 0 18px #008cff);
        }

        h1 {
            font-size: 48px;
            color: #55ddff;
            text-shadow: 0 0 15px #008cff;
        }

        h2 {
            color: #55ddff;
        }

        .server {
            background: #122b29;
            border: 1px solid #168b9f;
            padding: 25px;
            border-radius: 18px;
            max-width: 550px;
            margin: 30px auto;
            box-shadow: 0 0 15px #003c4b;
        }

        button {
            background: #16c8e8;
            color: #06121a;
            padding: 14px 25px;
            border: none;
            border-radius: 10px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            transform: scale(1.06);
            background: white;
        }

        .feature {
            margin: 20px;
        }

        footer {
            margin-top: 60px;
            padding: 20px;
            color: #8bdfff;
        }

        @media (max-width: 600px) {
            nav a {
                display: inline-block;
                margin: 8px;
            }

            h1 {
                font-size: 36px;
            }
        }
    </style>
</head>

<body>

    <nav>
        <a href="#anasayfa">Ana Sayfa</a>
        <a href="#ozellikler">Özellikler</a>
        <a href="#kurallar">Kurallar</a>
    </nav>

    <!-- PANDOSMP LOGOSU -->
    <svg class="logo"
         viewBox="0 0 600 390"
         xmlns="http://www.w3.org/2000/svg"
         role="img"
         aria-label="PandoSMP taçlı panda logosu">

        <defs>
            <linearGradient id="blue" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#7df5ff"/>
                <stop offset="100%" stop-color="#0066ff"/>
            </linearGradient>

            <filter id="glow">
                <feGaussianBlur stdDeviation="5" result="blur"/>
                <feMerge>
                    <feMergeNode in="blur"/>
                    <feMergeNode in="SourceGraphic"/>
                </feMerge>
            </filter>
        </defs>

        <path d="M65 300 L110 100 L300 20 L490 100 L535 300 L300 365 Z"
              fill="#071321" stroke="#00bfff"
              stroke-width="5" filter="url(#glow)"/>

        <circle cx="205" cy="130" r="65" fill="#10131c"
                stroke="#168bff" stroke-width="5"/>
        <circle cx="395" cy="130" r="65" fill="#10131c"
                stroke="#168bff" stroke-width="5"/>

        <path d="M300 85 C190 85 145 155 165 245
                 C180 315 245 325 300 325
                 C355 325 420 315 435 245
                 C455 155 410 85 300 85Z"
              fill="#f3f5ff" stroke="#168bff" stroke-width="5"/>

        <ellipse cx="235" cy="205" rx="48" ry="58"
                 fill="#10131c" transform="rotate(25 235 205)"/>
        <ellipse cx="365" cy="205" rx="48" ry="58"
                 fill="#10131c" transform="rotate(-25 365 205)"/>

        <ellipse cx="245" cy="205" rx="17" ry="24"
                 fill="#00dfff" filter="url(#glow)"/>
        <ellipse cx="355" cy="205" rx="17" ry="24"
                 fill="#00dfff" filter="url(#glow)"/>

        <path d="M280 255 Q300 240 320 255 Q300 280 280 255"
              fill="#10131c"/>
        <path d="M300 270 L300 285 M300 285 Q280 300 270 285 M300 285 Q320 300 330 285"
              fill="none" stroke="#10131c"
              stroke-width="6" stroke-linecap="round"/>

        <path d="M220 95 L205 35 L260 65 L300 5
                 L340 65 L395 35 L380 95 Z"
              fill="#ffc928" stroke="#fff0a0" stroke-width="5"/>
        <path d="M220 95 L380 95 L370 112 L230 112 Z"
              fill="#d99b12"/>
        <path d="M300 45 L315 70 L300 85 L285 70 Z"
              fill="#00bfff"/>

        <text x="300" y="365"
              font-size="57"
              font-weight="900"
              text-anchor="middle"
              fill="url(#blue)"
              stroke="#06121a"
              stroke-width="3"
              paint-order="stroke">
            PandoSMP
        </text>
    </svg>

    <h1 id="anasayfa">PandoSMP</h1>

    <h2>Minecraft SMP Sunucusuna Hoş Geldin!</h2>

    <p>Macera, ekonomi ve PvP seni bekliyor!</p>

    <div class="server">
        <h2>Sunucu Bilgileri</h2>
        <p>Sunucu IP: <strong>PandoSMP.aternos.me</strong></p>

        <button onclick="navigator.clipboard.writeText('PandoSMP.aternos.me').then(() => alert('IP kopyalandı!')).catch(() => alert('IP: PandoSMP.aternos.me'))">
            IP Adresini Kopyala
        </button>
    </div>

    <h2 id="ozellikler">Neden PandoSMP?</h2>

    <div class="server">
        <div class="feature">
            <h3>⚔️ PvP</h3>
            <p>Diğer oyuncularla mücadele et!</p>
        </div>

        <div class="feature">
            <h3>💰 Ekonomi</h3>
            <p>Para kazan ve alışveriş yap!</p>
        </div>

        <div class="feature">
            <h3>🏡 SMP</h3>
            <p>Kendi evini kur, arkadaşlarınla oyna!</p>
        </div>
    </div>

    <h2 id="kurallar">Sunucu Kuralları</h2>

    <div class="server">
        <p>1. Hile kullanmak yasaktır.</p>
        <p>2. Oyunculara saygılı olunmalıdır.</p>
        <p>3. Sunucu kurallarına uyulmalıdır.</p>
    </div>

    <footer>
        <p>© 2026 PandoSMP</p>
        <p>Minecraft SMP Sunucusu</p>
    </footer>

</body>
</html>

