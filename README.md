<!DOCTYPE html><html><body style="background:#05090f;color:white;text-align:center;padding:50px;font-family:sans-serif;"><h1>Prueba de Coreano</h1><button onclick="alert('¡Sí funciona!')" style="padding:15px 30px;background:#10b981;color:#000;font-weight:bold;border:none;border-radius:10px;font-size:18px;">Tócame para probar</button></body></html>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Academia Interactiva de Coreano · De Cero a Avanzado</title>
  <style>
    :root {
      --bg: #05090f;
      --surface: #0c1420;
      --surface-light: #121e2f;
      --border: #1d3048;
      --text: #f8fafc;
      --muted: #94a6bd;
      --blue: #2563eb;
      --blue-glow: #3b82f6;
      --green: #10b981;
      --green-soft: rgba(16, 185, 129, 0.14);
      --blue-soft: rgba(37, 99, 235, 0.16);
      --danger: #ef4444;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background: radial-gradient(circle at top right, #0d2238 0%, var(--bg) 42%, #03060a 100%);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.6;
    }

    header {
      border-bottom: 1px solid var(--border);
      background: rgba(5, 9, 15, 0.9);
      backdrop-filter: blur(12px);
      position: sticky;
      top: 0;
      z-index: 30;
      padding: 14px 22px;
    }

    .header-inner {
      max-width: 1180px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    .brand { display: flex; align-items: center; gap: 12px; }
    .brand-badge {
      width: 42px; height: 42px; border-radius: 11px;
      background: linear-gradient(135deg, var(--blue), var(--green));
      display: grid; place-items: center;
      font-weight: 800; font-size: 1.25rem; color: #fff;
      box-shadow: 0 0 22px rgba(37, 99, 235, 0.35);
    }
    .brand h1 { font-size: 1.15rem; font-weight: 700; }
    .brand span { font-size: 0.78rem; color: var(--muted); display: block; }

    .progress-wrap { min-width: 220px; max-width: 300px; flex: 1; }
    .progress-label { display: flex; justify-content: space-between; font-size: 0.78rem; color: var(--muted); margin-bottom: 5px; }
    .progress-bar { height: 8px; background: var(--surface-light); border-radius: 999px; overflow: hidden; border: 1px solid var(--border); }
    .progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--blue), var(--green)); transition: width 0.35s ease; }

    .container {
      max-width: 1180px;
      margin: 26px auto;
      padding: 0 18px 60px;
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 24px;
    }
    @media (max-width: 880px) { .container { grid-template-columns: 1fr; } }

    aside {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      height: fit-content;
      position: sticky;
      top: 86px;
    }
    .aside-title { font-size: 0.74rem; text-transform: uppercase; letter-spacing: 1px; color: var(--muted); margin: 10px 0 8px 6px; font-weight: 600; }
    .nav-btn {
      width: 100%; text-align: left; background: transparent; border: 1px solid transparent;
      color: var(--text); padding: 10px 12px; border-radius: 11px; cursor: pointer;
      display: flex; align-items: center; gap: 11px; margin-bottom: 6px; transition: all 0.2s ease;
    }
    .nav-btn:hover { background: var(--surface-light); border-color: var(--border); }
    .nav-btn.active { background: linear-gradient(90deg, var(--blue-soft), var(--green-soft)); border-color: var(--blue-glow); }
    .step-num {
      width: 28px; height: 28px; border-radius: 8px; background: var(--surface-light);
      border: 1px solid var(--border); display: grid; place-items: center;
      font-size: 0.8rem; font-weight: 700; flex-shrink: 0;
    }
    .nav-btn.done .step-num { background: var(--green); color: #04130d; border-color: var(--green); }
    .nav-meta strong { display: block; font-size: 0.88rem; }
    .nav-meta small { color: var(--muted); font-size: 0.74rem; }

    main {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 28px;
      box-shadow: 0 20px 44px rgba(0, 0, 0, 0.4);
    }
    .module { display: none; animation: fadeIn 0.25s ease; }
    .module.active { display: block; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

    .pill {
      display: inline-block; padding: 4px 12px; border-radius: 999px; font-size: 0.74rem; font-weight: 600;
      margin-bottom: 10px; background: var(--blue-soft); color: #93c5fd; border: 1px solid rgba(59, 130, 246, 0.35);
    }
    .pill.green { background: var(--green-soft); color: #6ee7b7; border-color: rgba(16, 185, 129, 0.35); }

    h2 { font-size: 1.65rem; margin-bottom: 8px; }
    h3 { font-size: 1.08rem; margin: 22px 0 10px; color: #e2e8f0; border-bottom: 1px solid var(--border); padding-bottom: 6px; }
    .lead { color: var(--muted); margin-bottom: 18px; font-size: 0.96rem; }

    .cards-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(112px, 1fr)); gap: 10px; margin: 12px 0 18px; }
    .char-card {
      background: var(--surface-light); border: 1px solid var(--border); border-radius: 12px;
      padding: 12px 8px; text-align: center; transition: transform 0.15s, border-color 0.2s;
    }
    .char-card:hover { border-color: var(--blue-glow); transform: translateY(-2px); }
    .char-card .glyph { font-size: 1.7rem; font-weight: 700; color: #fff; }
    .char-card .rom { font-size: 0.85rem; color: #6ee7b7; font-weight: 600; }
    .char-card .tip { font-size: 0.7rem; color: var(--muted); margin-top: 2px; }

    .speak-btn {
      margin-top: 4px; background: rgba(37, 99, 235, 0.2); border: 1px solid rgba(59, 130, 246, 0.45);
      color: #bfdbfe; border-radius: 7px; padding: 3px 9px; font-size: 0.75rem; cursor: pointer;
    }
    .speak-btn:hover { background: var(--blue); color: #fff; }

    .table-wrap { overflow-x: auto; margin: 12px 0 18px; border-radius: 12px; border: 1px solid var(--border); }
    table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
    th, td { padding: 10px 12px; text-align: left; border-bottom: 1px solid var(--border); }
    th { background: var(--surface-light); color: #93c5fd; font-weight: 600; }
    tr:last-child td { border-bottom: none; }
    .ko { font-weight: 700; color: #fff; font-size: 1.02rem; }

    .box {
      background: var(--surface-light); border-left: 4px solid var(--green);
      padding: 13px 16px; border-radius: 0 12px 12px 0; margin: 14px 0; font-size: 0.92rem;
    }
    .box.blue { border-left-color: var(--blue-glow); }

    .roadmap-step {
      display: flex; gap: 14px; padding: 14px; background: var(--surface-light);
      border: 1px solid var(--border); border-radius: 12px; margin-bottom: 11px;
    }
    .roadmap-badge {
      min-width: 34px; height: 34px; border-radius: 50%;
      background: linear-gradient(135deg, var(--blue), var(--green));
      display: grid; place-items: center; font-weight: 700; font-size: 0.84rem;
    }

    /* Buscador y Dictado */
    .search-bar {
      display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 14px;
    }
    .input, .select {
      background: #08101a; border: 1px solid var(--border); color: var(--text);
      padding: 10px 14px; border-radius: 10px; font-size: 0.92rem; outline: none;
    }
    .input:focus, .select:focus { border-color: var(--blue-glow); }
    .input { flex: 1; min-width: 200px; }

    .dictation-panel {
      background: #08101a; border: 1px solid var(--border); border-radius: 14px;
      padding: 20px; text-align: center; margin: 16px 0;
    }
    .dict-stats { display: flex; justify-content: center; gap: 20px; font-size: 0.85rem; color: var(--muted); margin-bottom: 14px; }
    .dict-stats strong { color: #6ee7b7; }
    .dict-input-row { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-top: 14px; }

    .quiz-card { background: #08101a; border: 1px solid var(--border); border-radius: 14px; padding: 16px; margin-top: 22px; }
    .quiz-q { font-weight: 600; margin-bottom: 10px; }
    .quiz-opts { display: grid; gap: 8px; }
    .quiz-opt {
      background: var(--surface-light); border: 1px solid var(--border); color: var(--text);
      padding: 9px 13px; border-radius: 9px; cursor: pointer; text-align: left;
    }
    .quiz-opt:hover { border-color: var(--blue-glow); }
    .quiz-opt.correct { background: rgba(16, 185, 129, 0.2); border-color: var(--green); color: #a7f3d0; }
    .quiz-opt.wrong { background: rgba(239, 68, 68, 0.16); border-color: var(--danger); color: #fecaca; }
    .quiz-feedback { margin-top: 8px; font-size: 0.86rem; min-height: 18px; }

    .module-actions {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      margin-top: 26px; padding-top: 18px; border-top: 1px solid var(--border); flex-wrap: wrap;
    }
    .btn {
      padding: 10px 16px; border-radius: 10px; border: 1px solid var(--border);
      background: var(--surface-light); color: #fff; font-weight: 600; cursor: pointer;
    }
    .btn:hover { border-color: var(--blue-glow); }
    .btn-primary { background: linear-gradient(90deg, var(--blue), var(--green)); border: none; }
  </style>
</head>
<body>

  <header>
    <div class="header-inner">
      <div class="brand">
        <div class="brand-badge">한</div>
        <div>
          <h1>Academia Interactiva de Coreano</h1>
          <span>Escritura · Habla · Gramática · Vocabulario · Dictado</span>
        </div>
      </div>
      <div class="progress-wrap">
        <div class="progress-label">
          <span>Progreso guardado</span>
          <span id="progress-text">0 / 8 módulos</span>
        </div>
        <div class="progress-bar"><div class="progress-fill" id="progress-fill"></div></div>
      </div>
    </div>
  </header>

  <div class="container">
    <aside>
      <div class="aside-title">Ruta de Aprendizaje</div>
      <button class="nav-btn active" data-target="m1"><span class="step-num">1</span><span class="nav-meta"><strong>Hangul Completo</strong><small>40 letras + audio</small></span></button>
      <button class="nav-btn" data-target="m2"><span class="step-num">2</span><span class="nav-meta"><strong>Habla y Batchim</strong><small>Pronunciación real</small></span></button>
      <button class="nav-btn" data-target="m3"><span class="step-num">3</span><span class="nav-meta"><strong>Partículas y Base</strong><small>Estructura de frases</small></span></button>
      <button class="nav-btn" data-target="m4"><span class="step-num">4</span><span class="nav-meta"><strong>Verbos y Cortesía</strong><small>Tiempos + 3 registros</small></span></button>
      <button class="nav-btn" data-target="m5"><span class="step-num">5</span><span class="nav-meta"><strong>Nivel Intermedio</strong><small>Conectores y fluidez</small></span></button>
      <button class="nav-btn" data-target="m6"><span class="step-num">6</span><span class="nav-meta"><strong>Huellas a Avanzado</strong><small>Ruta TOPIK 5–6</small></span></button>
      <div class="aside-title">Herramientas de Práctica</div>
      <button class="nav-btn" data-target="m7"><span class="step-num">🔎</span><span class="nav-meta"><strong>Vocabulario</strong><small>Buscador + categorías</small></span></button>
      <button class="nav-btn" data-target="m8"><span class="step-num">🎧</span><span class="nav-meta"><strong>Dictado y Escucha</strong><small>Entrena oído y Hangul</small></span></button>
    </aside>

    <main>
      <!-- M1 -->
      <section class="module active" id="m1">
        <span class="pill">Escritura · Módulo 1 de 8</span>
        <h2>Hangul Completo: Las 40 letras</h2>
        <p class="lead">Pulsa <strong>🔊</strong> para escuchar la pronunciación nativa en coreano.</p>
        <h3>1. Vocales básicas (10)</h3><div class="cards-grid" id="grid-v-basic"></div>
        <h3>2. Vocales compuestas / diptongos (11)</h3><div class="cards-grid" id="grid-v-comp"></div>
        <h3>3. Consonantes básicas (14)</h3><div class="cards-grid" id="grid-c-basic"></div>
        <h3>4. Consonantes dobles / tensas (5)</h3><div class="cards-grid" id="grid-c-double"></div>
        <div class="box"><strong>Bloques silábicos:</strong> Consonante inicial + Vocal (+ Consonante final opcional). Ejemplo: <strong>한</strong> = ㅎ + ㅏ + ㄴ (han).</div>
        <div class="module-actions">
          <button class="btn" onclick="markDone('m1')">Marcar completado ✓</button>
          <button class="btn btn-primary" onclick="goTo('m2')">Siguiente: Habla y Batchim →</button>
        </div>
      </section>

      <!-- M2 -->
      <section class="module" id="m2">
        <span class="pill">Habla Real · Módulo 2 de 8</span>
        <h2>Pronunciación Real: Batchim (받침) y Asimilación</h2>
        <p class="lead">Cuando una consonante va al final de la sílaba (batchim), su sonido se simplifica o se enlaza con la siguiente.</p>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Batchim</th><th>Suena como</th><th>Ejemplo y Audio</th></tr></thead>
            <tbody>
              <tr><td class="ko">ㄱ, ㄲ, ㅋ</td><td>-k</td><td><span class="ko">책</span> (libro) <button class="speak-btn" onclick="speak('책')">🔊</button></td></tr>
              <tr><td class="ko">ㄴ</td><td>-n</td><td><span class="ko">산</span> (montaña) <button class="speak-btn" onclick="speak('산')">🔊</button></td></tr>
              <tr><td class="ko">ㄷ, ㅅ, ㅆ, ㅈ, ㅊ, ㅌ, ㅎ</td><td>-t</td><td><span class="ko">옷</span> (ropa) <button class="speak-btn" onclick="speak('옷')">🔊</button></td></tr>
              <tr><td class="ko">ㄹ</td><td>-l</td><td><span class="ko">물</span> (agua) <button class="speak-btn" onclick="speak('물')">🔊</button></td></tr>
              <tr><td class="ko">ㅁ</td><td>-m</td><td><span class="ko">밤</span> (noche) <button class="speak-btn" onclick="speak('밤')">🔊</button></td></tr>
              <tr><td class="ko">ㅂ, ㅍ</td><td>-p</td><td><span class="ko">밥</span> (arroz) <button class="speak-btn" onclick="speak('밥')">🔊</button></td></tr>
              <tr><td class="ko">ㅇ</td><td>-ng</td><td><span class="ko">방</span> (cuarto) <button class="speak-btn" onclick="speak('방')">🔊</button></td></tr>
            </tbody>
          </table>
        </div>
        <div class="box blue"><strong>Enlace:</strong> <span class="ko">한국어</span> → se pronuncia <strong>한구거</strong> <button class="speak-btn" onclick="speak('한국어')">🔊</button></div>
        <div class="box"><strong>Nasalización:</strong> <span class="ko">감사합니다</span> → se pronuncia <strong>감사함니다</strong> <button class="speak-btn" onclick="speak('감사합니다')">🔊</button></div>
        <div class="module-actions">
          <button class="btn" onclick="goTo('m1')">← Anterior</button>
          <div><button class="btn" onclick="markDone('m2')">Marcar completado ✓</button> <button class="btn btn-primary" onclick="goTo('m3')">Siguiente →</button></div>
        </div>
      </section>

      <!-- M3 -->
      <section class="module" id="m3">
        <span class="pill">Gramática Base · Módulo 3 de 8</span>
        <h2>Partículas Completas y Estructura de Oraciones</h2>
        <p class="lead">Orden base: <strong>Sujeto + Tiempo + Lugar + Objeto + Verbo</strong>.</p>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Partícula</th><th>Función</th><th>Ejemplo</th></tr></thead>
            <tbody>
              <tr><td class="ko">은 / 는</td><td>Tema</td><td><span class="ko">저는 학생이에요</span> <button class="speak-btn" onclick="speak('저는 학생이에요')">🔊</button></td></tr>
              <tr><td class="ko">이 / 가</td><td>Sujeto específico</td><td><span class="ko">시간이 있어요</span> <button class="speak-btn" onclick="speak('시간이 있어요')">🔊</button></td></tr>
              <tr><td class="ko">을 / 를</td><td>Objeto directo</td><td><span class="ko">음악을 들어요</span> <button class="speak-btn" onclick="speak('음악을 들어요')">🔊</button></td></tr>
              <tr><td class="ko">에 / 에서</td><td>Destino / lugar de acción</td><td><span class="ko">집에서 공부해요</span> <button class="speak-btn" onclick="speak('집에서 공부해요')">🔊</button></td></tr>
              <tr><td class="ko">의</td><td>Posesión ("de")</td><td><span class="ko">제 친구의 책</span> <button class="speak-btn" onclick="speak('제 친구의 책')">🔊</button></td></tr>
              <tr><td class="ko">도</td><td>También / tampoco</td><td><span class="ko">저도 좋아요</span> <button class="speak-btn" onclick="speak('저도 좋아요')">🔊</button></td></tr>
            </tbody>
          </table>
        </div>
        <div class="module-actions">
          <button class="btn" onclick="goTo('m2')">← Anterior</button>
          <div><button class="btn" onclick="markDone('m3')">Marcar completado ✓</button> <button class="btn btn-primary" onclick="goTo('m4')">Siguiente →</button></div>
        </div>
      </section>

      <!-- M4 -->
      <section class="module" id="m4">
        <span class="pill">Gramática y Habla · Módulo 4 de 8</span>
        <h2>Verbos, Tiempos, Negación y 3 Niveles de Cortesía</h2>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Tiempo / Forma</th><th>Terminación (-요)</th><th>Ejemplo (먹다 = comer)</th></tr></thead>
            <tbody>
              <tr><td>Presente</td><td class="ko">-아요 / -어요 / -해요</td><td><span class="ko">먹어요</span> <button class="speak-btn" onclick="speak('먹어요')">🔊</button></td></tr>
              <tr><td>Pasado</td><td class="ko">-았어요 / -었어요 / -했어요</td><td><span class="ko">먹었어요</span> <button class="speak-btn" onclick="speak('먹었어요')">🔊</button></td></tr>
              <tr><td>Futuro</td><td class="ko">-(으)ㄹ 거예요</td><td><span class="ko">먹을 거예요</span> <button class="speak-btn" onclick="speak('먹을 거예요')">🔊</button></td></tr>
              <tr><td>Continuo</td><td class="ko">-고 있어요</td><td><span class="ko">먹고 있어요</span> <button class="speak-btn" onclick="speak('먹고 있어요')">🔊</button></td></tr>
              <tr><td>Negación</td><td class="ko">안 / 못 + verbo</td><td><span class="ko">안 먹어요</span> <button class="speak-btn" onclick="speak('안 먹어요')">🔊</button></td></tr>
            </tbody>
          </table>
        </div>
        <div class="box"><strong>3 Registros (하다):</strong> Formal: <strong>합니다</strong> <button class="speak-btn" onclick="speak('합니다')">🔊</button> · Cortés: <strong>해요</strong> <button class="speak-btn" onclick="speak('해요')">🔊</button> · Informal: <strong>해</strong> <button class="speak-btn" onclick="speak('해')">🔊</button></div>
        <div class="module-actions">
          <button class="btn" onclick="goTo('m3')">← Anterior</button>
          <div><button class="btn" onclick="markDone('m4')">Marcar completado ✓</button> <button class="btn btn-primary" onclick="goTo('m5')">Siguiente →</button></div>
        </div>
      </section>

      <!-- M5 -->
      <section class="module" id="m5">
        <span class="pill green">Nivel Intermedio · TOPIK 3–4</span>
        <h2>Conectores Esenciales y Expresión Natural</h2>
        <div class="table-wrap">
          <table>
            <thead><tr><th>Conector</th><th>Significado</th><th>Ejemplo</th></tr></thead>
            <tbody>
              <tr><td class="ko">-아서 / -어서</td><td>Porque / así que</td><td><span class="ko">비가 와서 집에 있었어요.</span> <button class="speak-btn" onclick="speak('비가 와서 집에 있었어요')">🔊</button></td></tr>
              <tr><td class="ko">-지만</td><td>Pero / aunque</td><td><span class="ko">어렵지만 재미있어요.</span> <button class="speak-btn" onclick="speak('어렵지만 재미있어요')">🔊</button></td></tr>
              <tr><td class="ko">-(으)면</td><td>Si... (condicional)</td><td><span class="ko">시간이 있으면 만나요.</span> <button class="speak-btn" onclick="speak('시간이 있으면 만나요')">🔊</button></td></tr>
              <tr><td class="ko">-(으)ㄹ 수 있다</td><td>Poder hacer algo</td><td><span class="ko">한국어를 읽을 수 있어요.</span> <button class="speak-btn" onclick="speak('한국어를 읽을 수 있어요')">🔊</button></td></tr>
              <tr><td class="ko">-(으)ㄴ/는 것 같다</td><td>Creo que / parece que</td><td><span class="ko">오늘 추운 것 같아요.</span> 
</script></body></html>
