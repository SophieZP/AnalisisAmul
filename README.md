<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>AMUL MOBA — Simulación Cadena de Suministro Lácteo</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=DM+Sans:wght@300;400;500&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet"/>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --green-dark:   #0a2a1a;
    --green-mid:    #0d3d28;
    --green-bright: #4dffa0;
    --gold:         #f5c842;
    --blue-light:   #7dcfff;
    --text-main:    #1a2e22;
    --text-muted:   #4d6b57;
    --text-soft:    #7a9a84;
    --border:       #c8dfd0;
    --bg-page:      #f4faf6;
    --bg-card:      #ffffff;
    --bg-code:      #f0f7f2;
    --accent-teal:  #0f8060;
  }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg-page);
    color: var(--text-main);
    line-height: 1.75;
    font-size: 15px;
  }

  /* ── HEADER ── */
  .amul-header {
    background: linear-gradient(160deg, #0a2a1a 0%, #0d3d28 40%, #0f4f32 100%);
    position: relative;
    overflow: hidden;
    min-height: 460px;
  }

  .hdr-pattern {
    position: absolute; inset: 0;
    opacity: .07;
    background-image: repeating-linear-gradient(45deg,#fff 0,#fff 1px,transparent 1px,transparent 28px);
  }

  .hdr-glow {
    position: absolute;
    width: 380px; height: 380px; border-radius: 50%;
    background: radial-gradient(circle,#2ecf7a22 0%,transparent 70%);
    top: -90px; right: -70px; pointer-events: none;
  }
  .hdr-glow2 {
    position: absolute;
    width: 220px; height: 220px; border-radius: 50%;
    background: radial-gradient(circle,#d4a01722 0%,transparent 70%);
    bottom: 10px; left: 10px; pointer-events: none;
  }

  .hdr-inner {
    position: relative; z-index: 2;
    display: grid;
    grid-template-columns: 1fr 230px;
    min-height: 420px;
  }

  .hdr-left {
    padding: 44px 40px 36px 48px;
    display: flex; flex-direction: column; justify-content: space-between;
  }

  .badge-row { display: flex; gap: 10px; margin-bottom: 20px; }
  .badge {
    font-size: 11px; font-weight: 500; letter-spacing: .08em;
    text-transform: uppercase; padding: 4px 12px; border-radius: 20px; border: 1px solid;
  }
  .badge-green { color: #6effa8; border-color: #6effa840; background: #6effa810; }
  .badge-gold  { color: #f5c842; border-color: #f5c84240; background: #f5c84210; }

  .hdr-title {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: clamp(28px,4vw,40px);
    font-weight: 700; color: #fff; line-height: 1.18;
    margin-bottom: 10px; letter-spacing: -.01em;
  }
  .hdr-title span { color: #4dffa0; }

  .hdr-sub {
    font-size: 14px; color: #a8c8b8; font-weight: 300;
    line-height: 1.65; margin-bottom: 28px; max-width: 400px;
  }

  .chain-flow {
    display: flex; align-items: center; flex-wrap: nowrap;
    gap: 0; margin-bottom: 28px;
  }
  .chain-node {
    background: #ffffff12; border: 1px solid #ffffff20;
    border-radius: 8px; padding: 7px 12px; text-align: center;
  }
  .chain-node-icon { font-size: 16px; display: block; margin-bottom: 2px; }
  .chain-node-label { font-size: 10px; color: #c0ddd0; font-weight: 500; white-space: nowrap; }
  .chain-arrow { color: #4dffa060; font-size: 14px; padding: 0 5px; }

  .metrics-row { display: flex; gap: 14px; flex-wrap: wrap; }
  .metric-pill {
    background: #ffffff0d; border: 1px solid #ffffff18;
    border-radius: 10px; padding: 10px 16px;
    display: flex; flex-direction: column; gap: 2px;
  }
  .metric-value { font-size: 20px; font-weight: 500; color: #fff; line-height: 1; }
  .metric-value.g { color: #4dffa0; }
  .metric-value.y { color: #f5c842; }
  .metric-value.b { color: #7dcfff; }
  .metric-value.r { color: #ff9f7d; }
  .metric-label  { font-size: 11px; color: #7aa890; font-weight: 400; }

  .hdr-right {
    position: relative; overflow: hidden;
    border-left: 1px solid #ffffff0f;
  }
  .img-stack { position: absolute; inset: 0; display: flex; flex-direction: column; }
  .img-panel { flex: 1; overflow: hidden; position: relative; }
  .img-panel img {
    width: 100%; height: 100%; object-fit: cover; display: block;
    filter: saturate(.75) brightness(.65);
    transition: filter .4s;
  }
  .img-panel:hover img { filter: saturate(.9) brightness(.8); }
  .img-divider { height: 1px; background: #ffffff15; flex-shrink: 0; }
  .img-label {
    position: absolute; bottom: 6px; left: 8px;
    font-size: 9px; color: #9fffd0; font-weight: 500;
    letter-spacing: .06em; text-transform: uppercase;
    background: #00000055; padding: 2px 7px; border-radius: 4px;
  }

  .hdr-footer {
    position: relative; z-index: 2;
    background: #ffffff08; border-top: 1px solid #ffffff10;
    padding: 14px 48px;
    display: flex; align-items: center; justify-content: space-between;
    flex-wrap: wrap; gap: 10px;
  }
  .hdr-footer-uni  { font-size: 12px; color: #7aa890; }
  .hdr-footer-date { font-size: 12px; color: #4d7a60; }
  .team-avatars    { display: flex; gap: 8px; align-items: center; }
  .avatar {
    width: 28px; height: 28px; border-radius: 50%;
    border: 1.5px solid #4dffa050;
    display: flex; align-items: center; justify-content: center;
    font-size: 9px; font-weight: 500;
    color: #4dffa0; background: #4dffa015;
  }

  /* ── CONTENT ── */
  .content { max-width: 860px; margin: 0 auto; padding: 48px 32px 80px; }

  h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 22px; font-weight: 700;
    color: var(--text-main);
    margin: 48px 0 16px;
    padding-bottom: 10px;
    border-bottom: 2px solid var(--green-bright);
    display: flex; align-items: center; gap: 10px;
  }

  h3 {
    font-size: 16px; font-weight: 500;
    color: var(--accent-teal);
    margin: 28px 0 10px;
  }

  p { margin-bottom: 14px; color: var(--text-main); }

  blockquote {
    background: #e8f7ee;
    border-left: 4px solid var(--green-bright);
    border-radius: 0 8px 8px 0;
    padding: 14px 20px;
    margin: 18px 0;
    font-style: italic;
    color: var(--text-muted);
  }

  /* Tables */
  .table-wrap { overflow-x: auto; margin: 18px 0; }
  table {
    width: 100%; border-collapse: collapse;
    font-size: 14px;
  }
  thead tr { background: var(--green-dark); color: #fff; }
  thead th {
    padding: 10px 14px; text-align: left;
    font-weight: 500; font-size: 13px;
    letter-spacing: .04em;
  }
  tbody tr { border-bottom: 1px solid var(--border); }
  tbody tr:nth-child(even) { background: #f0faf4; }
  tbody td { padding: 9px 14px; color: var(--text-main); }
  tbody td code { background: var(--bg-code); padding: 2px 6px; border-radius: 4px; font-size: 12px; }

  /* Code blocks */
  pre {
    background: #1a2e22;
    color: #a8ffca;
    border-radius: 10px;
    padding: 20px 24px;
    overflow-x: auto;
    margin: 18px 0;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    line-height: 1.65;
  }
  code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    background: var(--bg-code);
    padding: 2px 6px;
    border-radius: 4px;
    color: var(--accent-teal);
  }
  pre code { background: none; padding: 0; color: inherit; }

  /* Cards for agents */
  .agent-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 18px;
    margin: 20px 0;
  }
  .agent-card {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    transition: box-shadow .2s, transform .2s;
  }
  .agent-card:hover { box-shadow: 0 4px 20px #0f4f3215; transform: translateY(-2px); }
  .agent-card-icon { font-size: 28px; margin-bottom: 10px; display: block; }
  .agent-card-title {
    font-size: 15px; font-weight: 500;
    color: var(--text-main); margin-bottom: 6px;
  }
  .agent-card-desc { font-size: 13px; color: var(--text-muted); line-height: 1.6; }

  /* Metrics cards */
  .metrics-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 14px;
    margin: 18px 0;
  }
  .metric-card {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px 18px;
    text-align: center;
  }
  .metric-card-value {
    font-size: 26px; font-weight: 500;
    display: block; margin-bottom: 4px;
  }
  .metric-card-value.green { color: #1a9e60; }
  .metric-card-value.red   { color: #d93a3a; }
  .metric-card-value.gold  { color: #c08010; }
  .metric-card-label { font-size: 12px; color: var(--text-soft); }

  /* Flow path */
  .flow-path {
    display: flex; align-items: center;
    gap: 0; flex-wrap: wrap;
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px 20px;
    margin: 16px 0;
  }
  .flow-step {
    background: #e8f7ee; border: 1px solid #b8e8cc;
    border-radius: 8px; padding: 8px 14px;
    font-size: 13px; font-weight: 500; color: var(--accent-teal);
    white-space: nowrap;
  }
  .flow-arrow { color: #60c090; padding: 0 8px; font-size: 16px; }

  /* Badges inline */
  .tag {
    display: inline-block;
    background: #e8f7ee; color: var(--accent-teal);
    border: 1px solid #b8e8cc;
    border-radius: 20px; padding: 2px 10px;
    font-size: 12px; font-weight: 500;
    margin: 2px;
  }

  /* Result pills */
  .result-success {
    display: inline-flex; align-items: center; gap: 6px;
    background: #e8f7ee; border: 1px solid #88e0a8;
    border-radius: 8px; padding: 8px 16px;
    font-size: 13px; color: #1a7a48; font-weight: 500;
    margin-right: 10px;
  }
  .result-fail {
    display: inline-flex; align-items: center; gap: 6px;
    background: #fdf0f0; border: 1px solid #f0a8a8;
    border-radius: 8px; padding: 8px 16px;
    font-size: 13px; color: #9a2020; font-weight: 500;
  }

  /* Divider */
  .divider {
    border: none; border-top: 1px solid var(--border);
    margin: 40px 0;
  }

  /* Links */
  a { color: var(--accent-teal); text-decoration: none; }
  a:hover { text-decoration: underline; }

  /* Section intro */
  .section-intro {
    font-size: 15px; color: var(--text-muted);
    margin-bottom: 24px; line-height: 1.7;
  }
</style>
</head>
<body>

<!-- ══════════════════════════════════════
     HEADER
══════════════════════════════════════ -->
<header class="amul-header">
  <div class="hdr-pattern"></div>
  <div class="hdr-glow"></div>
  <div class="hdr-glow2"></div>

  <div class="hdr-inner">
    <div class="hdr-left">
      <div>
        <div class="badge-row">
          <span class="badge badge-green">Proyecto Final</span>
          <span class="badge badge-gold">NetLogo · ABM</span>
        </div>
        <h1 class="hdr-title">
          Simulación <span>AMUL</span><br>
          Cadena de Suministro<br>Lácteo
        </h1>
        <p class="hdr-sub">
          Optimización del transporte y distribución de leche mediante simulación
          multi-agente (MOBA) — monitoreo de temperatura, calidad y tiempos de entrega.
        </p>
        <div class="chain-flow">
          <div class="chain-node">
            <span class="chain-node-icon">🏡</span>
            <span class="chain-node-label">Productor</span>
          </div>
          <span class="chain-arrow">→</span>
          <div class="chain-node">
            <span class="chain-node-icon">📦</span>
            <span class="chain-node-label">Recolección</span>
          </div>
          <span class="chain-arrow">→</span>
          <div class="chain-node">
            <span class="chain-node-icon">🚛</span>
            <span class="chain-node-label">Distribución</span>
          </div>
          <span class="chain-arrow">→</span>
          <div class="chain-node">
            <span class="chain-node-icon">🏪</span>
            <span class="chain-node-label">Tienda</span>
          </div>
        </div>
      </div>
      <div class="metrics-row">
        <div class="metric-pill">
          <span class="metric-value g">95%</span>
          <span class="metric-label">Calidad inicial</span>
        </div>
        <div class="metric-pill">
          <span class="metric-value y">&lt;32h</span>
          <span class="metric-label">Tiempo límite</span>
        </div>
        <div class="metric-pill">
          <span class="metric-value b">4°C</span>
          <span class="metric-label">Temp. objetivo</span>
        </div>
        <div class="metric-pill">
          <span class="metric-value r">6</span>
          <span class="metric-label">Tipos de agentes</span>
        </div>
      </div>
    </div>

    <div class="hdr-right">
      <div class="img-stack">
        <div class="img-panel">
          <img src="https://images.unsplash.com/photo-1581091012184-7cd5ef15b8f5?w=400&q=80" alt="Transporte refrigerado"/>
          <span class="img-label">Transporte</span>
        </div>
        <div class="img-divider"></div>
        <div class="img-panel">
          <img src="https://images.unsplash.com/photo-1550583724-b2692b85b150?w=400&q=80" alt="Producción láctea"/>
          <span class="img-label">Producción</span>
        </div>
        <div class="img-divider"></div>
        <div class="img-panel">
          <img src="https://images.unsplash.com/photo-1563636619-e9143da7973b?w=400&q=80" alt="Distribución"/>
          <span class="img-label">Distribución</span>
        </div>
      </div>
    </div>
  </div>

  <div class="hdr-footer">
    <span class="hdr-footer-uni">Universidad Distrital Francisco José De Caldas · Análisis y Diseño de Sistemas</span>
    <div class="team-avatars">
      <div class="avatar">AV</div>
      <div class="avatar">WR</div>
      <div class="avatar">DM</div>
      <div class="avatar">SZ</div>
      <div class="avatar">AD</div>
    </div>
    <span class="hdr-footer-date">Mayo 2026</span>
  </div>
</header>

<!-- ══════════════════════════════════════
     CONTENT
══════════════════════════════════════ -->
<main class="content">

  <!-- Equipo -->
  <h2>👥 Equipo</h2>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Nombre</th><th>Código</th></tr></thead>
      <tbody>
        <tr><td>Ana Sofía Villalobos Pérez</td><td>20242020063</td></tr>
        <tr><td>William Stiven Rubio Gomez</td><td>20242020066</td></tr>
        <tr><td>Stefany Daniela Morales Márquez</td><td>20242020238</td></tr>
        <tr><td>Sofia Zambrano Paez</td><td>20242020054</td></tr>
        <tr><td>Angel Andres Diaz Vergara</td><td>20231020056</td></tr>
      </tbody>
    </table>
  </div>

  <hr class="divider"/>

  <!-- Descripción -->
  <h2>📌 Descripción del Proyecto</h2>
  <p class="section-intro">
    Este proyecto implementa una <strong>simulación multi-agente (MOBA)</strong> del proceso de transporte
    y distribución de leche dentro de la cadena de suministro de <strong>AMUL</strong>, una de las
    cooperativas lácteas más grandes del mundo, con sede en India.
  </p>
  <p>
    La simulación modela el recorrido del producto desde las zonas rurales de producción hasta las tiendas
    finales de consumo, monitoreando en tiempo real variables críticas como
    <span class="tag">temperatura</span> <span class="tag">calidad del producto</span>
    <span class="tag">tiempos de entrega</span>.
  </p>

  <hr class="divider"/>

  <!-- Pregunta de investigación -->
  <h2>❓ Pregunta de Investigación</h2>
  <blockquote>
    ¿Cómo optimizar el proceso de transporte de leche en la cadena de suministro de AMUL para minimizar
    los tiempos de transporte y evitar la pérdida de calidad (cadena de frío)?
  </blockquote>

  <hr class="divider"/>

  <!-- Objetivo general -->
  <h2>🎯 Objetivo General</h2>
  <p>
    Diseñar y ejecutar una simulación basada en agentes que permita identificar cuellos de botella
    logísticos, medir el impacto de fallos en la cadena de frío, y proponer estrategias de optimización
    para garantizar que el producto llegue a su destino final dentro de los estándares de calidad y tiempo
    establecidos.
  </p>

  <hr class="divider"/>

  <!-- Arquitectura -->
  <h2>🏗️ Arquitectura del Sistema</h2>
  <p class="section-intro">
    El sistema está compuesto por <strong>6 tipos de agentes</strong> que interactúan en un mapa
    geográfico abstracto inspirado en la red logística real de AMUL en India.
  </p>
  <div class="flow-path">
    <div class="flow-step">🏡 Productores</div>
    <span class="flow-arrow">→</span>
    <div class="flow-step">📦 Centros de Recolección</div>
    <span class="flow-arrow">→</span>
    <div class="flow-step">🏭 Distribuidor Principal (Delhi)</div>
    <span class="flow-arrow">→</span>
    <div class="flow-step">🏬 Distribuidores Locales</div>
    <span class="flow-arrow">→</span>
    <div class="flow-step">🏪 Tiendas Finales</div>
  </div>

  <h3>Relaciones principales</h3>
  <p><strong>Productores</strong> → Son la fuente de recolección local de leche.</p>
  <p><strong>Rutas de Camiones</strong> → Transportan los productos lácteos entre nodos.</p>
  <p><strong>Distribuidores / Cooperativas</strong> → Verifican la calidad del producto y organizan las rutas de transporte.</p>

  <hr class="divider"/>

  <!-- Agentes -->
  <h2>🤖 Agentes del Sistema</h2>
  <div class="agent-grid">
    <div class="agent-card">
      <span class="agent-card-icon">🏡</span>
      <div class="agent-card-title">Agente Productor</div>
      <div class="agent-card-desc">Origen de la leche en zonas rurales (Punjab, UP, Haryana). Genera lotes con calidad 95% y temperatura 4°C.</div>
    </div>
    <div class="agent-card">
      <span class="agent-card-icon">🚛</span>
      <div class="agent-card-title">Centro de Distribución Principal</div>
      <div class="agent-card-desc">Transporta la leche hacia distribuidores locales. Crítico para el mantenimiento de la cadena de frío.</div>
    </div>
    <div class="agent-card">
      <span class="agent-card-icon">🏭</span>
      <div class="agent-card-title">Agente Distribuidor Local</div>
      <div class="agent-card-desc">Nodo de distribución regional. Evalúa calidad (umbral ≥ 85%) y asigna rutas a Noida, Gurgaon y Faridabad.</div>
    </div>
    <div class="agent-card">
      <span class="agent-card-icon">🏪</span>
      <div class="agent-card-title">Agente Tienda Final</div>
      <div class="agent-card-desc">Punto de consumo final. Verifica calidad, temperatura y tiempo total antes de aceptar el lote.</div>
    </div>
    <div class="agent-card">
      <span class="agent-card-icon">📦</span>
      <div class="agent-card-title">Agente Lote</div>
      <div class="agent-card-desc">Unidad de leche que se desplaza por la cadena. Registra calidad, temperatura, tiempo total y estado del producto.</div>
    </div>
    <div class="agent-card">
      <span class="agent-card-icon">🚐</span>
      <div class="agent-card-title">Agente Vehículo</div>
      <div class="agent-card-desc">Transporta lotes entre nodos. Solo puede llevar un lote a la vez. Actualiza el tiempo y temperatura del lote en tránsito.</div>
    </div>
  </div>

  <!-- Agente Productor detalle -->
  <h3>1. 🏡 Agente Productor</h3>
  <p>Representa el origen de la leche en las zonas rurales (Punjab, UP, Haryana).</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Estado</th><th>Descripción</th></tr></thead>
      <tbody>
        <tr><td><code>Inactivo</code></td><td>Esperando el siguiente ciclo de producción</td></tr>
        <tr><td><code>Produciendo</code></td><td>Generando el lote (Calidad = 95%, Temperatura = 4°C)</td></tr>
        <tr><td><code>Listo para Despacho</code></td><td>Lote en centro de recolección esperando transporte</td></tr>
      </tbody>
    </table>
  </div>

  <!-- Agente Distribuidor -->
  <h3>2. 🚛 Centro de Distribución Principal</h3>
  <p>Agente crítico para el mantenimiento de la cadena de frío. Transporta la leche hacia los distribuidores locales.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Estado</th><th>Descripción</th></tr></thead>
      <tbody>
        <tr><td><code>Esperando Carga</code></td><td>Estacionado en el centro de recolección</td></tr>
        <tr><td><code>En Tránsito</code></td><td>Viajando hacia el distribuidor (se aplica degradación de calidad)</td></tr>
        <tr><td><code>En Alerta</code></td><td>Temperatura &gt; 4°C o tiempo excede el límite</td></tr>
        <tr><td><code>Entregando</code></td><td>Descargando en el Distribuidor de Delhi</td></tr>
      </tbody>
    </table>
  </div>

  <!-- Distribuidor Local -->
  <h3>3. 🏭 Agente Distribuidor Local</h3>
  <p>Nodo de distribución regional que asigna rutas hacia las tiendas finales.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Estado</th><th>Descripción</th></tr></thead>
      <tbody>
        <tr><td><code>Recepción</code></td><td>Momento de llegada del camión</td></tr>
        <tr><td><code>Control de Calidad</code></td><td>Evaluación de parámetros (umbral: Calidad ≥ 85%)</td></tr>
        <tr><td><code>Almacenamiento</code></td><td>Espera logística de 4–12 horas</td></tr>
        <tr><td><code>Despacho</code></td><td>Envío a tiendas finales</td></tr>
        <tr><td><code>Rechazado</code></td><td>Estado final para lotes que fallaron el control</td></tr>
      </tbody>
    </table>
  </div>

  <!-- Tienda Final -->
  <h3>4. 🏪 Agente Tienda Final</h3>
  <p>Punto de consumo final. Agente "sumidero" donde termina el proceso y se miden los resultados del sistema.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Estado</th><th>Descripción</th></tr></thead>
      <tbody>
        <tr><td><code>Esperando Stock</code></td><td>Inventario bajo o sin disponibilidad de producto</td></tr>
        <tr><td><code>Recibiendo</code></td><td>Recepción del lote y validación de métricas</td></tr>
        <tr><td><code>Venta / Exhibición</code></td><td>Producto aprobado y disponible para el consumidor</td></tr>
      </tbody>
    </table>
  </div>

  <!-- Lote -->
  <h3>5. 📦 Agente Lote</h3>
  <p>Representa la unidad de leche que se desplaza a través de toda la cadena. Creado con <code>calidad = 95</code> y <code>temperatura = 4°C</code>.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Atributo</th><th>Descripción</th></tr></thead>
      <tbody>
        <tr><td><code>calidad</code></td><td>Porcentaje de calidad del producto</td></tr>
        <tr><td><code>temperatura</code></td><td>Temperatura actual del lote</td></tr>
        <tr><td><code>tiempo-total</code></td><td>Tiempo acumulado desde la producción</td></tr>
        <tr><td><code>estado</code></td><td>Estado actual: en tránsito, aceptado o rechazado</td></tr>
        <tr><td><code>destino</code></td><td>Nodo destino asignado dentro de la red logística</td></tr>
      </tbody>
    </table>
  </div>

  <!-- Vehículo -->
  <h3>6. 🚐 Agente Vehículo</h3>
  <p>Transporta los lotes entre nodos. Solo puede llevar un lote a la vez. Actualiza <code>tiempo-total</code> y puede modificar la temperatura según fallos logísticos.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Estado</th><th>Descripción</th></tr></thead>
      <tbody>
        <tr><td><code>inactivo</code></td><td>Disponible sin carga asignada</td></tr>
        <tr><td><code>en-recorrido</code></td><td>Transportando un lote hacia un destino</td></tr>
      </tbody>
    </table>
  </div>

  <hr class="divider"/>

  <!-- Métricas -->
  <h2>📏 Métricas de Éxito y Fallo</h2>
  <div style="margin: 20px 0;">
    <span class="result-success">✅ Éxito — Tiempo Total &lt; 32h Y Calidad Final &gt; 80%</span>
    <span class="result-fail">❌ Fallo — Tiempo Total ≥ 32h O Calidad Final ≤ 80%</span>
  </div>

  <hr class="divider"/>

  <!-- Mapa y entorno -->
  <h2>🗺️ Mapa y Entorno</h2>
  <blockquote>1 unidad de simulación = 1 hora real</blockquote>
  <h3>Geografía de la red AMUL</h3>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Tramo</th><th>Tiempo estimado</th></tr></thead>
      <tbody>
        <tr><td>Zona Rural → Centro de Recolección</td><td>1 – 4 horas</td></tr>
        <tr><td>Centro de Recolección → Distribuidor Delhi</td><td>4 – 6 horas</td></tr>
        <tr><td>Distribuidor Delhi → Tiendas (Noida, Gurgaon, Faridabad)</td><td>1 – 5 horas</td></tr>
      </tbody>
    </table>
  </div>

  <hr class="divider"/>

  <!-- Tecnología -->
  <h2>⚙️ Tecnología y Herramientas</h2>
  <div class="metrics-grid">
    <div class="metric-card">
      <span class="metric-card-value green" style="font-size:18px">ABM</span>
      <span class="metric-card-label">Paradigma de Simulación</span>
    </div>
    <div class="metric-card">
      <span class="metric-card-value gold" style="font-size:18px">NetLogo</span>
      <span class="metric-card-label">Plataforma</span>
    </div>
    <div class="metric-card">
      <span class="metric-card-value" style="font-size:18px;color:#1a6ab0">MOBA</span>
      <span class="metric-card-label">Enfoque</span>
    </div>
    <div class="metric-card">
      <span class="metric-card-value" style="font-size:14px;color:#6a1a8a">Análisis y Diseño</span>
      <span class="metric-card-label">Metodología</span>
    </div>
  </div>

  <hr class="divider"/>

  <!-- Estructura del proyecto -->
  <h2>📁 Estructura del Proyecto</h2>
<pre><code>AMUL_MOBA/
│
├── README.md
├── docs/
│   ├── AMUL_MOBA.docx
│   └── diagramas/
│       ├── red_geografica.png
│       ├── diagrama_secuencia.png
│       ├── modelos_estado.png
│       └── diagrama_global.png
│
├── simulacion/
│   └── AMUL_MOBA.nlogo
│
└── resultados/
    └── metricas.csv</code></pre>

  <hr class="divider"/>

  <!-- Cómo ejecutar -->
  <h2>🚀 Cómo Ejecutar la Simulación</h2>
  <ol style="padding-left:24px; line-height:2.2; color:var(--text-main);">
    <li>Descargar e instalar <a href="https://ccl.northwestern.edu/netlogo/" target="_blank">NetLogo</a>.</li>
    <li>Abrir el archivo <code>simulacion/AMUL_MOBA.nlogo</code>.</li>
    <li>Configurar los parámetros iniciales en la interfaz (número de productores, velocidad de camiones, etc.).</li>
    <li>Presionar <strong>Setup</strong> para inicializar el entorno.</li>
    <li>Presionar <strong>Go</strong> para correr la simulación.</li>
    <li>Observar las métricas en los monitores de calidad, tiempo y tasa de rechazo.</li>
  </ol>

  <hr class="divider"/>

  <!-- Resultados esperados -->
  <h2>📈 Resultados Esperados</h2>
  <p>Al finalizar la simulación se generan los siguientes indicadores por cada lote procesado:</p>
  <div class="metrics-grid" style="margin-top:16px">
    <div class="metric-card">
      <span class="metric-card-value gold" style="font-size:16px">Tránsito</span>
      <span class="metric-card-label">Tiempo total (horas)</span>
    </div>
    <div class="metric-card">
      <span class="metric-card-value green" style="font-size:16px">Calidad %</span>
      <span class="metric-card-label">Al llegar a tienda</span>
    </div>
    <div class="metric-card">
      <span class="metric-card-value red" style="font-size:16px">Rechazo</span>
      <span class="metric-card-label">Tasa en distribuidores</span>
    </div>
    <div class="metric-card">
      <span class="metric-card-value green" style="font-size:16px">+95%</span>
      <span class="metric-card-label">Disponibilidad inventario</span>
    </div>
  </div>

  <hr class="divider"/>

  <!-- Referencias -->
  <h2>📚 Referencias</h2>
  <ul style="padding-left:24px; line-height:2.2; color:var(--text-muted);">
    <li>Cooperativa AMUL — <a href="https://www.amul.com" target="_blank">amul.com</a></li>
    <li>NetLogo — <a href="https://ccl.northwestern.edu/netlogo/" target="_blank">ccl.northwestern.edu/netlogo</a></li>
    <li>Metodología de Simulación Basada en Agentes (ABM)</li>
    <li>Cadena de frío en productos lácteos — FAO / OMS</li>
  </ul>

  <hr class="divider"/>
  <p style="text-align:center; color:var(--text-soft); font-size:13px; padding-bottom:20px;">
    Universidad Distrital Francisco José De Caldas · Análisis y Diseño de Sistemas · Mayo 2026
  </p>

</main>
</body>
</html>
