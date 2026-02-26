[index (4).html](https://github.com/user-attachments/files/25585896/index.4.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Lenguajes Visuales — Unidad 2</title>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=Space+Mono:ital@0;1&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --bg: #0a0a0f;
      --accent: #c8ff00;
      --accent2: #ff4d6d;
      --text: #f0f0f0;
      --muted: #555;
      --card: #111118;
    }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'Syne', sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* GRID BACKGROUND */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(200,255,0,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(200,255,0,0.03) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
      z-index: 0;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 0 2rem;
      position: relative;
      z-index: 1;
    }

    /* HEADER */
    header {
      padding: 3rem 0 2rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid #222;
    }
    .logo {
      font-size: 0.75rem;
      font-family: 'Space Mono', monospace;
      color: var(--muted);
      letter-spacing: 0.2em;
      text-transform: uppercase;
    }
    .badge {
      background: var(--accent);
      color: #000;
      font-size: 0.7rem;
      font-family: 'Space Mono', monospace;
      padding: 4px 10px;
      font-weight: 700;
      letter-spacing: 0.1em;
    }

    /* HERO */
    .hero {
      padding: 5rem 0 4rem;
      animation: fadeUp 0.8s ease both;
    }
    .hero-tag {
      font-family: 'Space Mono', monospace;
      font-size: 0.7rem;
      color: var(--accent);
      letter-spacing: 0.3em;
      text-transform: uppercase;
      margin-bottom: 1.5rem;
    }
    .hero h1 {
      font-size: clamp(2.5rem, 7vw, 5rem);
      font-weight: 800;
      line-height: 1.05;
      letter-spacing: -0.03em;
    }
    .hero h1 span {
      color: var(--accent);
      display: block;
    }
    .hero p {
      margin-top: 1.5rem;
      font-family: 'Space Mono', monospace;
      font-size: 0.85rem;
      color: #888;
      max-width: 500px;
      line-height: 1.8;
    }

    /* SECTION */
    .section {
      padding: 3rem 0;
      border-top: 1px solid #1a1a1a;
      animation: fadeUp 0.8s ease both;
      animation-delay: 0.15s;
    }
    .section-label {
      font-family: 'Space Mono', monospace;
      font-size: 0.65rem;
      color: var(--muted);
      letter-spacing: 0.3em;
      text-transform: uppercase;
      margin-bottom: 2rem;
    }
    .section h2 {
      font-size: 1.6rem;
      font-weight: 700;
      margin-bottom: 1.5rem;
    }

    /* CARDS */
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1px;
      background: #1a1a1a;
      border: 1px solid #1a1a1a;
    }
    .card {
      background: var(--card);
      padding: 2rem 1.5rem;
      transition: background 0.2s;
    }
    .card:hover { background: #16161e; }
    .card-num {
      font-family: 'Space Mono', monospace;
      font-size: 0.65rem;
      color: var(--accent);
      letter-spacing: 0.2em;
      margin-bottom: 0.75rem;
    }
    .card h3 {
      font-size: 1.1rem;
      font-weight: 700;
      margin-bottom: 0.5rem;
    }
    .card p {
      font-size: 0.8rem;
      color: #666;
      font-family: 'Space Mono', monospace;
      line-height: 1.7;
    }

    /* RAMAS */
    .ramas {
      display: flex;
      flex-direction: column;
      gap: 1px;
      background: #1a1a1a;
      border: 1px solid #1a1a1a;
    }
    .rama {
      background: var(--card);
      padding: 1.25rem 1.5rem;
      display: flex;
      align-items: center;
      gap: 1.5rem;
      transition: background 0.2s;
    }
    .rama:hover { background: #16161e; }
    .rama-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      flex-shrink: 0;
    }
    .rama-name {
      font-family: 'Space Mono', monospace;
      font-size: 0.9rem;
      font-weight: 700;
      color: var(--accent);
      min-width: 80px;
    }
    .rama-desc {
      font-size: 0.8rem;
      color: #666;
      font-family: 'Space Mono', monospace;
    }
    .rama-status {
      margin-left: auto;
      font-size: 0.65rem;
      font-family: 'Space Mono', monospace;
      padding: 3px 8px;
      border: 1px solid #333;
      color: #555;
    }
    .rama-status.active {
      border-color: var(--accent);
      color: var(--accent);
    }

    /* FOOTER */
    footer {
      padding: 3rem 0;
      border-top: 1px solid #1a1a1a;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: 'Space Mono', monospace;
      font-size: 0.7rem;
      color: var(--muted);
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <div class="container">

    <header>
      <span class="logo">Lenguajes Visuales / Unidad 2</span>
      <span class="badge">IST BRANCH</span>
    </header>

    <section class="hero">
      <p class="hero-tag">// Práctica de Control de Versiones</p>
      <h1>
        Gestión de
        <span>Ramas Git</span>
      </h1>
      <p>Evidencia de creación de ramas y manejo de versiones utilizando GitHub como herramienta de control de versiones.</p>
    </section>

    <section class="section">
      <p class="section-label">// 01 — Conceptos Clave</p>
      <div class="cards">
        <div class="card">
          <p class="card-num">001</p>
          <h3>Control de Versiones</h3>
          <p>Sistema que registra los cambios en archivos a lo largo del tiempo, permitiendo recuperar versiones específicas.</p>
        </div>
        <div class="card">
          <p class="card-num">002</p>
          <h3>Rama (Branch)</h3>
          <p>Línea independiente de desarrollo que permite trabajar en nuevas funciones sin afectar el código principal.</p>
        </div>
        <div class="card">
          <p class="card-num">003</p>
          <h3>Commit</h3>
          <p>Instantánea del estado del proyecto en un momento dado. Es la unidad básica del historial de versiones.</p>
        </div>
      </div>
    </section>

    <section class="section">
      <p class="section-label">// 02 — Estructura de Ramas</p>
      <div class="ramas">
        <div class="rama">
          <div class="rama-dot" style="background:#c8ff00"></div>
          <span class="rama-name">main</span>
          <span class="rama-desc">Rama principal de producción. Código estable y listo para desplegar.</span>
          <span class="rama-status">PRODUCCIÓN</span>
        </div>
        <div class="rama">
          <div class="rama-dot" style="background:#ff9f1c"></div>
          <span class="rama-name">uat</span>
          <span class="rama-desc">User Acceptance Testing. Pruebas de aceptación con el cliente final.</span>
          <span class="rama-status">PRUEBAS</span>
        </div>
        <div class="rama">
          <div class="rama-dot" style="background:#ff4d6d"></div>
          <span class="rama-name">ist</span>
          <span class="rama-desc">Integration/System Testing. Entorno de integración y desarrollo activo.</span>
          <span class="rama-status active">ACTIVA ◉</span>
        </div>
      </div>
    </section>

    <section class="section">
      <p class="section-label">// 03 — Flujo de Trabajo</p>
      <div class="cards">
        <div class="card">
          <p class="card-num">01</p>
          <h3>Desarrollar en IST</h3>
          <p>Todo el código nuevo se desarrolla y sube primero a la rama ist para pruebas iniciales.</p>
        </div>
        <div class="card">
          <p class="card-num">02</p>
          <h3>Validar en UAT</h3>
          <p>Una vez probado, el código pasa a uat para validación con usuarios o el equipo de calidad.</p>
        </div>
        <div class="card">
          <p class="card-num">03</p>
          <h3>Fusionar a Main</h3>
          <p>Tras la aprobación final, se hace merge a main/master para su despliegue en producción.</p>
        </div>
      </div>
    </section>

    <footer>
      <span>Lenguajes Visuales — Unidad 2</span>
      <span>Control de Versiones · GitHub</span>
    </footer>

  </div>
</body>
</html>
