
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
  <title>Amor con Oso - By AnthZz</title>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Georgia&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --bear-size: 300px;
      --bear-skin: #fff9f9;
      --bear-belly: #ffebf0;
      --bear-beak: #ff9ec6;
      --bear-mouth: #d46b8c;
      --bear-eyes: #3a1c29;
      --bear-hands: #fff9f9;
      --bear-feet: #fff9f9;
      --word-speed: 2.8s;
      --word-glow: 20px;
      --saturate-level: 2.2;
      --bg-top: #ffafbd;
      --bg-mid: #ffc3a0;
      --bg-bottom: #ffd8e6;
    }

    body {
      background: linear-gradient(135deg, var(--bg-top), var(--bg-mid), var(--bg-bottom));
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      position: relative;
      padding-bottom: 110px;
      font-family: Georgia, serif;
      transition: background 1.2s ease, filter 0.8s ease;
    }

    body.happy {
      filter: saturate(var(--saturate-level)) brightness(1.25);
    }

    /* Partículas románticas flotando */
    .particle {
      position: absolute;
      background: radial-gradient(circle, rgba(255,255,255,0.8), transparent);
      border-radius: 50%;
      pointer-events: none;
      z-index: 1;
      opacity: 0;
    }

    /* Estrellas suaves */
    .stars {
      position: absolute;
      background: rgba(255, 255, 255, 0.9);
      height: 8px;
      width: 8px;
      border-radius: 50%;
      box-shadow: 0 0 10px #ff9ec6, 0 0 20px #ff69b4;
      animation: twinkle 3s infinite ease-in-out;
    }

    .star-1 { top: 8%; left: 80%; animation-duration: 2.8s; }
    .star-2 { top: 12%; left: 20%; animation-duration: 3.2s; }
    .star-3 { top: 6%; left: 50%; animation-duration: 2.5s; }

    @keyframes twinkle {
      0%, 100% { opacity: 0.7; transform: scale(1); }
      50% { opacity: 0.2; transform: scale(0.4); }
    }

    /* Menú */
    .menu-btn {
      position: absolute;
      top: 20px;
      left: 20px;
      background: rgba(255,255,255,0.3);
      border: none;
      width: 46px;
      height: 46px;
      border-radius: 50%;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      padding: 6px;
      cursor: pointer;
      z-index: 200;
      backdrop-filter: blur(8px);
      box-shadow: 0 3px 12px rgba(255, 105, 180, 0.5);
    }
    .menu-btn span {
      width: 100%;
      height: 3px;
      background: white;
      border-radius: 2px;
    }

    .config-panel {
      position: absolute;
      top: 75px;
      left: 20px;
      background: rgba(255, 250, 252, 0.94);
      color: #5a2a45;
      padding: 24px;
      border-radius: 20px;
      width: 310px;
      max-height: 85vh;
      overflow-y: auto;
      display: none;
      flex-direction: column;
      gap: 18px;
      z-index: 199;
      box-shadow: 0 8px 30px rgba(219, 112, 147, 0.4);
      font-family: Georgia, serif;
      border: 1px solid rgba(255, 158, 198, 0.4);
    }

    .config-panel h3 {
      color: #c2185b;
      margin-bottom: 12px;
      font-size: 1.4rem;
      text-align: center;
    }

    .config-group {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    label {
      font-size: 0.95rem;
      font-weight: bold;
      color: #882244;
    }

    input, select {
      padding: 8px;
      border: 1px solid #ffb6c1;
      border-radius: 10px;
      font-family: Georgia, serif;
      font-size: 0.95rem;
      background: #fff5f8;
    }

    .whatsapp-link {
      background: linear-gradient(to right, #25D366, #128C7E);
      color: white;
      text-decoration: none;
      padding: 12px;
      border-radius: 12px;
      text-align: center;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      margin-top: 10px;
      box-shadow: 0 4px 15px rgba(37, 211, 102, 0.5);
      font-family: Georgia, serif;
    }

    /* Oso romántico */
    .bear {
      position: relative;
      width: var(--bear-size);
      height: var(--bear-size);
      margin-bottom: 25px;
      cursor: pointer;
      filter: drop-shadow(0 8px 20px rgba(0,0,0,0.15));
    }

    .bear * {
      position: absolute;
    }

    .bear-top {
      top: 1%;
      left: 25%;
      background: var(--bear-skin);
      width: 50%;
      height: 45%;
      border-radius: 90%;
    }

    .bear-bottom {
      top: 40%;
      left: 23.5%;
      background: var(--bear-skin);
      width: 53%;
      height: 53%;
      border-radius: 100% 100% 120% 120%;
    }

    .belly {
      top: 120%;
      left: 20%;
      background: var(--bear-belly);
      width: 60%;
      height: 70%;
      border-radius: 110% 110% 100% 100%;
      /* Corazón en la panza */
      background-image: radial-gradient(circle at 50% 40%, #ff9ec6 3px, transparent 4px);
      background-repeat: no-repeat;
      background-position: center 35%;
      background-size: 20px 20px;
    }

    /* Mejillas sonrojadas */
    .blush-left, .blush-right {
      width: 18%;
      height: 18%;
      background: rgba(255, 158, 198, 0.4);
      border-radius: 50%;
      top: 55%;
    }
    .blush-left { left: 18%; }
    .blush-right { left: 64%; }

    .left-ear, .right-ear {
      background: var(--bear-skin);
      width: 40%;
      height: 50%;
      border-radius: 50%;
    }

    .left-ear { top: -10%; left: 75%; transform: rotate(-45deg); }
    .right-ear { top: -10%; left: -10%; transform: rotate(45deg); }

    .left-innerear, .right-innerear {
      background: #ff9ec6;
      width: 15%;
      height: 15%;
      border-radius: 50%;
    }

    .left-innerear { top: 5%; left: 90%; transform: rotate(-45deg); }
    .right-innerear { top: 5%; left: 0%; transform: rotate(45deg); }

    .right-hand {
      top: 5%;
      left: 25%;
      background: var(--bear-hands);
      width: 30%;
      height: 50%;
      border-radius: 100%;
      transform: rotate(130deg);
      z-index: -1;
      transform-origin: 0% 0%;
      animation: wave 3s infinite linear;
    }

    .left-hand {
      top: 0%;
      left: 75%;
      background: var(--bear-hands);
      width: 30%;
      height: 50%;
      border-radius: 100%;
      transform: rotate(-45deg);
      z-index: -1;
    }

    .bear.happy .right-hand {
      animation: none;
      transform: rotate(60deg);
      transition: transform 0.7s cubic-bezier(0.68, -0.55, 0.27, 1.55);
    }

    .bear.happy .left-hand {
      transform: rotate(-60deg);
      transition: transform 0.7s cubic-bezier(0.68, -0.55, 0.27, 1.55);
    }

    @keyframes wave {
      10% { transform: rotate(110deg); }
      20% { transform: rotate(130deg); }
      30% { transform: rotate(110deg); }
      40% { transform: rotate(130deg); }
    }

    .right-feet, .left-feet {
      background: var(--bear-feet);
      width: 40%;
      height: 40%;
      z-index: -2222;
    }

    .right-feet { top: 85%; left: 50%; border-radius: 50% 90% 10% 50%; transform: rotate(-95deg); }
    .left-feet { top: 85%; left: 10%; border-radius: 90% 50% 50% 10%; transform: rotate(95deg); }

    .right-eye, .left-eye {
      background: var(--bear-eyes);
      width: 16%;
      height: 18%;
      border-radius: 50%;
    }

    .right-eye { top: 45%; left: 60%; }
    .left-eye { top: 45%; left: 25%; }

    .sparkle {
      background: white;
      width: 40%;
      height: 40%;
      border-radius: 50%;
      top: 20%;
      left: 12%;
    }

    .bear.happy .sparkle {
      width: 55%;
      height: 55%;
      top: 12%;
      left: 8%;
      transition: all 0.5s ease;
    }

    .beak-top {
      top: 60%;
      left: 35%;
      background: var(--bear-beak);
      width: 30%;
      height: 30%;
      border-radius: 50%;
    }

    .beak-bottom {
      top: 65%;
      left: 42%;
      background: var(--bear-mouth);
      width: 16%;
      height: 10%;
      border-radius: 50%;
    }

    /* Botones */
    .btn {
      font-family: Georgia, serif;
      font-weight: bold;
      font-size: 1.4rem;
      background: linear-gradient(to right, rgba(255,255,255,0.4), rgba(255,255,255,0.2));
      color: #882244;
      border: 2px solid rgba(255, 158, 198, 0.7);
      border-radius: 60px;
      padding: 15px 34px;
      cursor: pointer;
      backdrop-filter: blur(6px);
      text-shadow: 0 0 8px rgba(255,255,255,0.9);
      box-shadow: 0 6px 20px rgba(255, 158, 198, 0.5);
      transition: all 0.3s ease;
      margin: 12px 0;
      z-index: 20;
    }

    .btn:hover {
      transform: scale(1.05);
      box-shadow: 0 8px 25px rgba(255, 158, 198, 0.7);
    }

    /* Palabras amorosas */
    .love-word {
      position: absolute;
      font-family: Georgia, serif;
      font-weight: bold;
      font-size: 1.6rem;
      color: #c2185b;
      opacity: 0;
      pointer-events: none;
      text-shadow: 
        0 0 12px rgba(255, 255, 255, 0.98),
        0 0 var(--word-glow) rgba(255, 105, 180, 0.9);
      animation: floatLove var(--word-speed) forwards;
      z-index: 10;
    }

    @keyframes floatLove {
      0% { opacity: 0; transform: translateY(0) scale(0.8); }
      15% { opacity: 1; }
      100% { opacity: 0; transform: translateY(-200px) scale(1.4); }
    }

    /* Créditos */
    .credits {
      position: fixed;
      bottom: 50px;
      width: 100%;
      text-align: center;
      font-family: 'Pacifico', cursive;
      font-size: 1.8rem;
      color: #ffffff;
      text-shadow: 
        0 0 16px rgba(255, 255, 255, 0.98),
        0 0 32px rgba(255, 105, 180, 0.99),
        0 0 48px rgba(255, 69, 169, 0.95);
      z-index: 300;
      animation: glowCredits 2.4s infinite alternate;
    }

    @keyframes glowCredits {
      from {
        text-shadow: 0 0 16px #fff, 0 0 32px #ff69b4;
      }
      to {
        text-shadow: 0 0 20px #fff, 0 0 40px #ff1493, 0 0 60px #ff69b4;
      }
    }

    @media (max-width: 350px) {
      .credits { font-size: 1.45rem; bottom: 45px; }
      .btn { font-size: 1.25rem; padding: 13px 28px; }
      .love-word { font-size: 1.4rem; }
      .config-panel { width: 270px; padding: 20px; }
    }
  </style>
</head>
<body>
  <!-- Menú -->
  <button class="menu-btn" id="menuBtn">
    <span></span>
    <span></span>
    <span></span>
  </button>

  <div class="config-panel" id="configPanel">
    <h3>💖 Temas Románticos</h3>
    <div class="config-group">
      <select id="themeSelect">
        <option value="romantico">Romántico (rosado)</option>
        <option value="estelar">Estelar (noche)</option>
        <option value="dulce">Dulce (pastel)</option>
        <option value="fuego">Fuego de amor</option>
      </select>
    </div>

    <h3>🐻 Personalización del Oso</h3>
    <div class="config-group">
      <label>Tamaño: <span id="sizeValue">300px</span></label>
      <input type="range" id="sizeSlider" min="180" max="420" value="300">
    </div>

    <div class="config-group">
      <label>Color piel:</label>
      <input type="color" id="skinColor" value="#fff9f9">
    </div>

    <div class="config-group">
      <label>Color nariz:</label>
      <input type="color" id="beakColor" value="#ff9ec6">
    </div>

    <h3>💬 Palabras Amorosas</h3>
    <div class="config-group">
      <label>Número por toque: <span id="wordsCountValue">18</span></label>
      <input type="range" id="wordsCount" min="8" max="25" value="18">
    </div>

    <h3>👨‍💻 Desarrollador</h3>
    <p><strong>AnthZz Berrocal</strong><br>BerMatMods</p>
    <a href="https://wa.me/51930569195" target="_blank" class="whatsapp-link">
      💬 WhatsApp: +51 930 569 195
    </a>
  </div>

  <!-- Estrellas -->
  <div class="star-1 stars"></div>
  <div class="star-2 stars"></div>
  <div class="star-3 stars"></div>

  <!-- Oso romántico -->
  <div class="bear" id="oso">
    <div class="bear-bottom">
      <div class="right-hand"></div>
      <div class="left-hand"></div>
      <div class="right-feet"></div>
      <div class="left-feet"></div>
    </div>
    <div class="bear-top">
      <div class="belly"></div>
      <div class="blush-left"></div>
      <div class="blush-right"></div>
      <div class="left-ear"></div>
      <div class="left-innerear"></div>
      <div class="right-ear"></div>
      <div class="right-innerear"></div>
      <div class="right-eye"><div class="sparkle"></div></div>
      <div class="left-eye"><div class="sparkle"></div></div>
      <div class="beak-top"></div>
      <div class="beak-bottom"></div>
    </div>
  </div>

  <!-- Botones -->
  <button class="btn" id="abrazarBtn">¡Click con amor! 💖</button>
  <button class="btn" id="resetBtn" style="display:none;">🔄 Reiniciar</button>

  <!-- Créditos -->
  <div class="credits">By AnthZz Berrocal BerMatMods</div>

  <script>
    // Frases amorosas ampliadas
    const lovePhrases = [
      "Te amo 💖", "Eres mi corazón 💓", "Mi amor eterno 💞", "Eres mi todo 💯",
      "Contigo soy feliz 😇", "Eres mi sueño hecho realidad 🌠", "Mi razón de ser 🌹",
      "Eres mi paz interior 🕊️", "Brillas más que las estrellas ✨", "Eres mi magia 💫",
      "Mi vida contigo es perfecta 💕", "Eres mi sol y mi luna ☀️🌙", "Te adoro con locura 🥰",
      "Eres mi tesoro más preciado 💎", "Mi amor por ti es infinito ♾️", "Eres mi alegría diaria 😊",
      "Eres hermoso/a por dentro y por fuera 💖", "Gracias por amarme 🙏", "Eres mi mundo entero 🌍",
      "Contigo todo es posible 💪", "Eres mi inspiración 🌈", "Mi corazón late por ti 💓",
      "Eres mi felicidad 💖", "Eres mi milagro ✨", "Te elijo hoy y siempre 💍"
    ];

    // Temas predefinidos
    const themes = {
      romantico: {
        bgTop: '#ffafbd',
        bgMid: '#ffc3a0',
        bgBottom: '#ffd8e6',
        skin: '#fff9f9',
        beak: '#ff9ec6',
        eyes: '#3a1c29'
      },
      estelar: {
        bgTop: '#0f0c29',
        bgMid: '#302b63',
        bgBottom: '#24243e',
        skin: '#f0f0ff',
        beak: '#ff7aa2',
        eyes: '#1a1a2e'
      },
      dulce: {
        bgTop: '#ffe6e6',
        bgMid: '#f8ccff',
        bgBottom: '#e6f7ff',
        skin: '#fff0f5',
        beak: '#ffb6c1',
        eyes: '#8b4513'
      },
      fuego: {
        bgTop: '#ff512f',
        bgMid: '#f09819',
        bgBottom: '#ff7e5f',
        skin: '#fff5f0',
        beak: '#ff4d4d',
        eyes: '#5e1700'
      }
    };

    // Elementos
    const oso = document.getElementById('oso');
    const abrazarBtn = document.getElementById('abrazarBtn');
    const resetBtn = document.getElementById('resetBtn');
    const body = document.body;
    const menuBtn = document.getElementById('menuBtn');
    const configPanel = document.getElementById('configPanel');

    // UI
    const sizeValue = document.getElementById('sizeValue');
    const wordsCountValue = document.getElementById('wordsCountValue');

    // Aplicar tema
    function applyTheme(themeName) {
      const t = themes[themeName];
      document.documentElement.style.setProperty('--bg-top', t.bgTop);
      document.documentElement.style.setProperty('--bg-mid', t.bgMid);
      document.documentElement.style.setProperty('--bg-bottom', t.bgBottom);
      document.documentElement.style.setProperty('--bear-skin', t.skin);
      document.documentElement.style.setProperty('--bear-beak', t.beak);
      document.documentElement.style.setProperty('--bear-belly', t.beak);
      document.documentElement.style.setProperty('--bear-eyes', t.eyes);
    }

    // Partículas flotantes
    function createParticles() {
      const colors = ['#ff9ec6', '#ffb6c1', '#ff69b4', '#ffffff'];
      for (let i = 0; i < 15; i++) {
        setTimeout(() => {
          const p = document.createElement('div');
          p.className = 'particle';
          p.style.width = (Math.random() * 6 + 2) + 'px';
          p.style.height = p.style.width;
          p.style.left = Math.random() * 100 + 'vw';
          p.style.top = Math.random() * 100 + 'vh';
          p.style.background = `radial-gradient(circle, ${colors[Math.floor(Math.random()*colors.length)]}80, transparent)`;
          p.style.opacity = '0';
          p.style.animation = `fadeInOut ${Math.random() * 4 + 3}s infinite`;
          document.body.appendChild(p);

          // Eliminar después de un tiempo
          setTimeout(() => p.remove(), 8000);
        }, i * 400);
      }
    }

    // Animación para partículas
    const style = document.createElement('style');
    style.textContent = `
      @keyframes fadeInOut {
        0% { opacity: 0; transform: translateY(0); }
        50% { opacity: 0.7; transform: translateY(-20px); }
        100% { opacity: 0; transform: translateY(-40px); }
      }
    `;
    document.head.appendChild(style);

    // Iniciar partículas
    createParticles();
    setInterval(createParticles, 6000);

    // Configuración
    document.getElementById('themeSelect').addEventListener('change', (e) => {
      applyTheme(e.target.value);
    });

    document.getElementById('sizeSlider').addEventListener('input', (e) => {
      document.documentElement.style.setProperty('--bear-size', e.target.value + 'px');
      sizeValue.textContent = e.target.value + 'px';
    });

    document.getElementById('skinColor').addEventListener('input', (e) => {
      document.documentElement.style.setProperty('--bear-skin', e.target.value);
    });

    document.getElementById('beakColor').addEventListener('input', (e) => {
      document.documentElement.style.setProperty('--bear-beak', e.target.value);
      document.documentElement.style.setProperty('--bear-belly', e.target.value);
    });

    document.getElementById('wordsCount').addEventListener('input', (e) => {
      wordsCountValue.textContent = e.target.value;
    });

    // Crear palabras
    function createWords(count = 18) {
      const bearRect = oso.getBoundingClientRect();
      const centerX = bearRect.left + bearRect.width / 2;
      const centerY = bearRect.top + bearRect.height / 2;

      for (let i = 0; i < count; i++) {
        setTimeout(() => {
          const word = document.createElement('div');
          word.className = 'love-word';
          word.textContent = lovePhrases[Math.floor(Math.random() * lovePhrases.length)];
          
          const angle = Math.random() * Math.PI * 2;
          const radius = 80 + Math.random() * 160;
          
          word.style.left = (centerX + Math.cos(angle) * radius) + 'px';
          word.style.top = (centerY + Math.sin(angle) * radius) + 'px';
          
          document.body.appendChild(word);
          setTimeout(() => word.remove(), 4500);
        }, i * 160);
      }
    }

    // Activar feliz
    function activateHappy() {
      if (oso.classList.contains('happy')) return;
      oso.classList.add('happy');
      body.classList.add('happy');
      abrazarBtn.style.display = 'none';
      resetBtn.style.display = 'block';
      createWords(parseInt(document.getElementById('wordsCount').value));
    }

    // Eventos
    abrazarBtn.addEventListener('click', activateHappy);
    oso.addEventListener('click', activateHappy);
    document.body.addEventListener('click', (e) => {
      if (e.target === body || e.target.classList.contains('stars') || e.target.classList.contains('particle')) {
        activateHappy();
      }
    });

    resetBtn.addEventListener('click', () => {
      oso.classList.remove('happy');
      body.classList.remove('happy');
      abrazarBtn.style.display = 'block';
      resetBtn.style.display = 'none';
    });

    menuBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      configPanel.style.display = configPanel.style.display === 'flex' ? 'none' : 'flex';
    });

    document.addEventListener('click', (e) => {
      if (!menuBtn.contains(e.target) && !configPanel.contains(e.target)) {
        configPanel.style.display = 'none';
      }
    });

    // Aplicar tema inicial
    applyTheme('romantico');
  </script>
</body>
</html>
