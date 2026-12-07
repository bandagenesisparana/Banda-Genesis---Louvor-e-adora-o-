<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Banda Gênesis — Louvor e Adoração</title>
  <style>
    :root {
      --bg-black: #070709;
      --bg-surface: #111216;
      --bg-card: #17191f;
      --bg-card-hover: #1e2129;
      --border-metallic: rgba(212, 218, 226, 0.22);
      --border-strong: rgba(226, 232, 240, 0.36);
      --silver-bright: #f4f7fa;
      --silver-main: #c8d0da;
      --silver-muted: #939ca8;
      --accent-steel: #dce3ec;
      --success: #34d399;
      --warning: #fbbf24;
      --danger: #f87171;
      --shadow-card: 0 12px 30px rgba(0, 0, 0, 0.55);
      --radius-lg: 18px;
      --radius-md: 12px;
      --radius-sm: 8px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
      background:
        radial-gradient(circle at top center, rgba(220, 227, 236, 0.11) 0%, rgba(7, 7, 9, 0) 45%),
        linear-gradient(180deg, #090a0d 0%, #050507 100%);
      color: var(--silver-bright);
      min-height: 100vh;
      line-height: 1.5;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    button,
    input,
    select,
    textarea {
      font-family: inherit;
    }

    .app-shell {
      max-width: 1120px;
      margin: 0 auto;
      padding: 24px 16px 72px;
    }

    .hero {
      background: linear-gradient(145deg, rgba(30, 33, 41, 0.92) 0%, rgba(13, 14, 18, 0.96) 100%);
      border: 1px solid var(--border-strong);
      border-radius: 22px;
      padding: 28px 24px;
      box-shadow: var(--shadow-card);
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(120deg, transparent 20%, rgba(255, 255, 255, 0.06) 50%, transparent 80%);
      pointer-events: none;
    }

    .hero-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      position: relative;
      z-index: 1;
    }

    .band-kicker {
      display: inline-block;
      font-size: 0.78rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--silver-main);
      border: 1px solid var(--border-metallic);
      background: rgba(255, 255, 255, 0.04);
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    .hero h1 {
      font-size: clamp(1.8rem, 4vw, 2.7rem);
      font-weight: 800;
      letter-spacing: 0.03em;
      background: linear-gradient(180deg, #ffffff 0%, #cfd6e0 55%, #8f99a6 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1.15;
    }

    .hero-subtitle {
      margin-top: 6px;
      color: var(--silver-muted);
      font-size: 0.98rem;
    }

    .hero-stats {
      display: grid;
      grid-template-columns: repeat(4, minmax(110px, 1fr));
      gap: 12px;
      margin-top: 22px;
      position: relative;
      z-index: 1;
    }

    .stat-box {
      background: rgba(9, 10, 14, 0.72);
      border: 1px solid var(--border-metallic);
      border-radius: var(--radius-md);
      padding: 12px 14px;
    }

    .stat-value {
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--silver-bright);
    }

    .stat-label {
      font-size: 0.78rem;
      color: var(--silver-muted);
      margin-top: 2px;
    }

    .nav-tabs {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding: 6px;
      margin: 20px 0 24px;
      background: rgba(17, 18, 22, 0.92);
      border: 1px solid var(--border-metallic);
      border-radius: 16px;
      scrollbar-width: thin;
    }

    .nav-btn {
      flex: 1 0 auto;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 11px 16px;
      border-radius: 11px;
      border: 1px solid transparent;
      background: transparent;
      color: var(--silver-muted);
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
      white-space: nowrap;
    }

    .nav-btn:hover {
      color: var(--silver-bright);
      background: rgba(255, 255, 255, 0.04);
    }

    .nav-btn.active {
      color: #090a0d;
      background: linear-gradient(180deg, #ffffff 0%, #c6cfd9 100%);
      border-color: rgba(255, 255, 255, 0.65);
      box-shadow: 0 4px 16px rgba(220, 227, 236, 0.2);
    }

    .section-panel {
      display: none;
      animation: fadeIn 0.22s ease;
    }

    .section-panel.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .section-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      margin-bottom: 18px;
    }

    .section-title {
      font-size: 1.35rem;
      font-weight: 700;
      color: var(--silver-bright);
    }

    .section-desc {
      font-size: 0.88rem;
      color: var(--silver-muted);
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 18px;
    }

    .input,
    .select,
    .textarea {
      width: 100%;
      background: var(--bg-surface);
      border: 1px solid var(--border-metallic);
      border-radius: var(--radius-sm);
      color: var(--silver-bright);
      padding: 10px 12px;
      font-size: 0.92rem;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .toolbar .input,
    .toolbar .select {
      width: auto;
      min-width: 190px;
    }

    .toolbar .input.search-grow {
      flex: 1 1 240px;
    }

    .input:focus,
    .select:focus,
    .textarea:focus {
      outline: none;
      border-color: var(--silver-bright);
      box-shadow: 0 0 0 3px rgba(226, 232, 240, 0.14);
    }

    .textarea {
      min-height: 78px;
      resize: vertical;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      padding: 10px 15px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-metallic);
      background: var(--bg-card);
      color: var(--silver-bright);
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn:hover {
      background: var(--bg-card-hover);
      border-color: var(--border-strong);
    }

    .btn-primary {
      background: linear-gradient(180deg, #ffffff 0%, #c6cfd9 100%);
      color: #090a0d;
      border-color: rgba(255, 255, 255, 0.7);
    }

    .btn-primary:hover {
      background: linear-gradient(180deg, #ffffff 0%, #dce3ec 100%);
    }

    .btn-waze {
      background: rgba(56, 189, 248, 0.12);
      border-color: rgba(56, 189, 248, 0.42);
      color: #bae6fd;
    }

    .btn-waze:hover {
      background: rgba(56, 189, 248, 0.22);
    }

    .btn-danger {
      background: rgba(248, 113, 113, 0.1);
      border-color: rgba(248, 113, 113, 0.35);
      color: #fca5a5;
    }

    .btn-danger:hover {
      background: rgba(248, 113, 113, 0.2);
    }

    .btn-sm {
      padding: 7px 11px;
      font-size: 0.8rem;
    }

    .grid-cards {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
      gap: 16px;
    }

    .card {
      background: linear-gradient(160deg, rgba(25, 28, 36, 0.94) 0%, rgba(15, 17, 22, 0.96) 100%);
      border: 1px solid var(--border-metallic);
      border-radius: var(--radius-lg);
      padding: 18px;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
      gap: 12px;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .card:hover {
      transform: translateY(-2px);
      border-color: var(--border-strong);
    }

    .card-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .card-title {
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--silver-bright);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 700;
      border: 1px solid var(--border-metallic);
      background: rgba(255, 255, 255, 0.06);
      color: var(--silver-main);
      white-space: nowrap;
    }

    .badge-confirmado {
      color: #6ee7b7;
      border-color: rgba(52, 211, 153, 0.4);
      background: rgba(52, 211, 153, 0.12);
    }

    .badge-pendente {
      color: #fde68a;
      border-color: rgba(251, 191, 36, 0.4);
      background: rgba(251, 191, 36, 0.12);
    }

    .badge-aniversario {
      color: #ffffff;
      border-color: rgba(255, 255, 255, 0.55);
      background: rgba(220, 227, 236, 0.2);
    }

    .meta-list {
      display: grid;
      gap: 6px;
      font-size: 0.88rem;
      color: var(--silver-main);
    }

    .meta-item strong {
      color: var(--silver-bright);
      font-weight: 600;
    }

    .card-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: auto;
      padding-top: 8px;
      border-top: 1px solid rgba(255, 255, 255, 0.07);
    }

    .social-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 16px;
    }

    .social-card {
      background: linear-gradient(160deg, rgba(25, 28, 36, 0.95) 0%, rgba(14, 16, 20, 0.98) 100%);
      border: 1px solid var(--border-metallic);
      border-radius: var(--radius-lg);
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      box-shadow: var(--shadow-card);
    }

    .social-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .social-name {
      font-size: 1.15rem;
      font-weight: 700;
    }

    .social-url {
      font-size: 0.82rem;
      color: var(--silver-muted);
      word-break: break-all;
      background: rgba(0, 0, 0, 0.35);
      padding: 8px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid rgba(255, 255, 255, 0.06);
    }

    .media-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
      gap: 16px;
    }

    .media-card {
      background: var(--bg-card);
      border: 1px solid var(--border-metallic);
      border-radius: var(--radius-lg);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-card);
    }

    .media-frame {
      width: 100%;
      aspect-ratio: 16 / 10;
      background: #090a0d;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      border-bottom: 1px solid var(--border-metallic);
    }

    .media-frame img,
    .media-frame video,
    .media-frame iframe {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border: 0;
    }

    .media-body {
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex: 1;
    }

    .empty-state {
      text-align: center;
      padding: 40px 20px;
      background: rgba(17, 18, 22, 0.72);
      border: 1px dashed var(--border-metallic);
      border-radius: var(--radius-lg);
      color: var(--silver-muted);
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.78);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      width: 100%;
      max-width: 560px;
      max-height: 90vh;
      overflow-y: auto;
      background: #12141a;
      border: 1px solid var(--border-strong);
      border-radius: 20px;
      padding: 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.85);
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 16px;
    }

    .modal-title {
      font-size: 1.15rem;
      font-weight: 700;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .form-group.full {
      grid-column: 1 / -1;
    }

    .form-label {
      font-size: 0.82rem;
      color: var(--silver-main);
      font-weight: 600;
    }

    .form-hint {
      font-size: 0.75rem;
      color: var(--silver-muted);
    }

    .modal-footer {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 18px;
      padding-top: 14px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
    }

    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #f4f7fa;
      color: #090a0d;
      font-weight: 700;
      font-size: 0.88rem;
      padding: 11px 16px;
      border-radius: 12px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.55);
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: all 0.22s ease;
      z-index: 80;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 720px) {
      .hero-stats {
        grid-template-columns: repeat(2, 1fr);
      }

      .form-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="hero">
      <div class="hero-top">
        <div>
          <span class="band-kicker">Ministério de Música</span>
          <h1>Banda Gênesis</h1>
          <p class="hero-subtitle">Louvor e Adoração — Agenda, Equipe, Repertório, Redes Sociais e Mídia</p>
        </div>
        <div style="display:flex; flex-wrap:wrap; gap:8px;">
          <button type="button" class="btn btn-sm" onclick="openBackupModal()">Backup / JSON</button>
          <button type="button" class="btn btn-sm" onclick="resetSampleData()">Restaurar Exemplos</button>
        </div>
      </div>

      <div class="hero-stats">
        <div class="stat-box">
          <div class="stat-value" id="statEvents">0</div>
          <div class="stat-label">Eventos na Agenda</div>
        </div>
        <div class="stat-box">
          <div class="stat-value" id="statMembers">0</div>
          <div class="stat-label">Componentes</div>
        </div>
        <div class="stat-box">
          <div class="stat-value" id="statSongs">0</div>
          <div class="stat-label">Músicas no Repertório</div>
        </div>
        <div class="stat-box">
          <div class="stat-value" id="statMedia">0</div>
          <div class="stat-label">Fotos e Vídeos</div>
        </div>
      </div>
    </header>

    <nav class="nav-tabs" aria-label="Navegação do aplicativo">
      <button type="button" class="nav-btn active" data-tab="agenda" onclick="switchTab('agenda')">Agenda</button>
      <button type="button" class="nav-btn" data-tab="integrantes" onclick="switchTab('integrantes')">Integrantes</button>
      <button type="button" class="nav-btn" data-tab="repertorio" onclick="switchTab('repertorio')">Repertório</button>
      <button type="button" class="nav-btn" data-tab="redes" onclick="switchTab('redes')">Redes Sociais</button>
      <button type="button" class="nav-btn" data-tab="midia" onclick="switchTab('midia')">Fotos e Vídeos</button>
    </nav>

    <!-- AGENDA -->
    <section id="tab-agenda" class="section-panel active">
      <div class="section-header">
        <div>
          <h2 class="section-title">Agenda de Eventos e Shows</h2>
          <p class="section-desc">Data, horário, local, endereço com rota no Waze, quem convidou e responsável pela marcação.</p>
        </div>
        <button type="button" class="btn btn-primary" onclick="openEventModal()">+ Novo Evento</button>
      </div>

      <div class="toolbar">
        <input id="eventSearch" type="text" class="input search-grow" placeholder="Buscar por evento, local, endereço, quem convidou ou responsável..." oninput="renderEvents()" />
        <select id="eventStatusFilter" class="select" onchange="renderEvents()">
          <option value="todos">Todos os status</option>
          <option value="Confirmado">Confirmado</option>
          <option value="Pendente">Pendente</option>
        </select>
      </div>

      <div id="eventsList" class="grid-cards"></div>
    </section>

    <!-- INTEGRANTES -->
    <section id="tab-integrantes" class="section-panel">
      <div class="section-header">
        <div>
          <h2 class="section-title">Componentes da Banda</h2>
          <p class="section-desc">Função ou instrumento, aniversário, telefone com ligação/WhatsApp e cópia rápida de contato.</p>
        </div>
        <button type="button" class="btn btn-primary" onclick="openMemberModal()">+ Novo Integrante</button>
      </div>

      <div class="toolbar">
        <input id="memberSearch" type="text" class="input search-grow" placeholder="Buscar integrante por nome, função ou instrumento..." oninput="renderMembers()" />
        <select id="memberRoleFilter" class="select" onchange="renderMembers()">
          <option value="todos">Todas as funções</option>
        </select>
      </div>

      <div id="membersList" class="grid-cards"></div>
    </section>

    <!-- REPERTÓRIO -->
    <section id="tab-repertorio" class="section-panel">
      <div class="section-header">
        <div>
          <h2 class="section-title">Repertório de Louvor e Adoração</h2>
          <p class="section-desc">Músicas, ministérios/artistas, tons, BPM e observações para ensaios e cultos.</p>
        </div>
        <button type="button" class="btn btn-primary" onclick="openSongModal()">+ Nova Música</button>
      </div>

      <div class="toolbar">
        <input id="songSearch" type="text" class="input search-grow" placeholder="Buscar música, artista, tom ou observação..." oninput="renderSongs()" />
      </div>

      <div id="songsList" class="grid-cards"></div>
    </section>

    <!-- REDES SOCIAIS -->
    <section id="tab-redes" class="section-panel">
      <div class="section-header">
        <div>
          <h2 class="section-title">Redes Sociais da Banda Gênesis</h2>
          <p class="section-desc">Acesso rápido a Instagram, Facebook e YouTube, com edição direta dos links.</p>
        </div>
      </div>

      <div id="socialsList" class="social-grid"></div>
    </section>

    <!-- FOTOS E VÍDEOS -->
    <section id="tab-midia" class="section-panel">
      <div class="section-header">
        <div>
          <h2 class="section-title">Fotos e Vídeos</h2>
          <p class="section-desc">Registros de ministrações, ensaios e apresentações por link ou arquivo local.</p>
        </div>
        <button type="button" class="btn btn-primary" onclick="openMediaModal()">+ Adicionar Mídia</button>
      </div>

      <div class="toolbar">
        <select id="mediaTypeFilter" class="select" onchange="renderMedia()">
          <option value="todos">Todas as mídias</option>
          <option value="foto">Apenas Fotos</option>
          <option value="video">Apenas Vídeos</option>
        </select>
      </div>

      <div id="mediaList" class="media-grid"></div>
    </section>
  </div>

  <!-- MODAL EVENTO -->
  <div id="eventModal" class="modal-backdrop" onclick="backdropClose(event, 'eventModal')">
    <div class="modal-box">
      <div class="modal-header">
        <h3 id="eventModalTitle" class="modal-title">Novo Evento</h3>
        <button type="button" class="btn btn-sm" onclick="closeModal('eventModal')">✕</button>
      </div>
      <form id="eventForm" onsubmit="saveEvent(event)">
