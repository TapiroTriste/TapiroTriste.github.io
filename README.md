<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Scouting. - Archivio Giocatori</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-main: #09110a;
            --bg-surface: #111c12;
            --bg-card: #131f14;
            --bg-input: #0d160e;
            --border: #233324;
            --border-hover: #364d38;
            --accent-lime: #e2f538;
            --accent-lime-hover: #d4e825;
            --badge-gold: #f5c542;
            --text-primary: #ffffff;
            --text-secondary: #8b9a8c;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-primary);
            min-height: 100vh;
        }

        /* Navbar */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 3%;
            border-bottom: 1px solid var(--border);
            background-color: var(--bg-main);
            position: sticky;
            top: 0;
            z-index: 50;
        }

        .nav-left, .nav-right {
            display: flex;
            align-items: center;
            gap: 1.1rem;
        }

        .logo {
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 1.75rem;
            font-weight: 800;
            color: var(--text-primary);
            text-decoration: none;
            letter-spacing: -0.5px;
        }

        .logo span {
            color: var(--accent-lime);
        }

        .user-badge {
            display: flex;
            align-items: center;
            gap: 0.45rem;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        .btn-primary {
            background-color: var(--accent-lime);
            color: #09110a;
            border: none;
            padding: 0.6rem 1.1rem;
            border-radius: 6px;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: background-color 0.2s;
        }

        .btn-primary:hover {
            background-color: var(--accent-lime-hover);
        }

        .btn-danger {
            background-color: rgba(239, 68, 68, 0.14);
            color: #f87171;
            border: 1px solid rgba(239, 68, 68, 0.35);
            padding: 0.55rem 0.95rem;
            border-radius: 6px;
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
        }

        .btn-danger:hover {
            background-color: rgba(239, 68, 68, 0.25);
        }

        .icon-btn {
            background: none;
            border: 1px solid transparent;
            color: var(--text-secondary);
            cursor: pointer;
            display: flex;
            align-items: center;
            padding: 0.4rem;
            border-radius: 6px;
            transition: color 0.2s, border-color 0.2s;
        }

        .icon-btn:hover {
            color: var(--text-primary);
            border-color: var(--border);
        }

        /* Main Container */
        .container {
            max-width: 1440px;
            margin: 0 auto;
            padding: 2.5rem 3%;
        }

        .header-section {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            margin-bottom: 1.75rem;
        }

        .subtitle {
            color: var(--accent-lime);
            font-size: 0.75rem;
            font-weight: 700;
            letter-spacing: 0.8px;
            margin-bottom: 0.3rem;
        }

        .title-row {
            display: flex;
            align-items: baseline;
            gap: 0.75rem;
        }

        h1 {
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 2.6rem;
            font-weight: 800;
            line-height: 1;
            letter-spacing: -0.5px;
        }

        .count-muted {
            color: var(--text-secondary);
            font-size: 1.2rem;
            font-weight: 500;
        }

        .obs-total {
            color: var(--text-secondary);
            font-size: 0.85rem;
        }

        /* Search Box */
        .search-box {
            display: flex;
            align-items: center;
            gap: 0.75rem;
            background-color: var(--bg-input);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.85rem 1rem;
            margin-bottom: 1.5rem;
        }

        .search-box svg {
            color: var(--text-secondary);
            flex-shrink: 0;
        }

        .search-box input {
            background: transparent;
            border: none;
            color: var(--text-primary);
            width: 100%;
            font-size: 0.95rem;
            outline: none;
        }

        /* Filters */
        .filters-grid {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 1.25rem;
            margin-bottom: 1.25rem;
        }

        .filter-group {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .filter-group label {
            color: var(--text-secondary);
            font-size: 0.82rem;
        }

        select, input[type="number"], .zone-input, textarea {
            background-color: var(--bg-input);
            border: 1px solid var(--border);
            color: var(--text-primary);
            padding: 0.7rem 0.9rem;
            border-radius: 8px;
            font-size: 0.9rem;
            outline: none;
        }

        select:focus, input:focus, textarea:focus {
            border-color: var(--accent-lime);
        }

        .range-wrapper {
            display: flex;
            flex-direction: column;
            gap: 0.4rem;
        }

        .range-val {
            font-weight: 700;
            font-size: 0.9rem;
        }

        input[type="range"] {
            accent-color: var(--accent-lime);
            cursor: pointer;
            width: 100%;
        }

        /* Zona */
        .zone-row {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 1rem;
            padding-bottom: 1.5rem;
            border-bottom: 1px solid var(--border);
            margin-bottom: 1.5rem;
        }

        .btn-outline {
            background-color: var(--bg-input);
            border: 1px solid var(--border);
            color: var(--text-primary);
            padding: 0.65rem 1rem;
            border-radius: 8px;
            font-size: 0.88rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            transition: border-color 0.2s;
        }

        .btn-outline:hover {
            border-color: var(--border-hover);
        }

        .hidden {
            display: none !important;
        }

        /* Sort Bar */
        .sort-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .players-count {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        .players-count strong {
            color: var(--text-primary);
        }

        .sort-controls {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .icon-square-btn {
            background-color: var(--bg-input);
            border: 1px solid var(--border);
            color: var(--text-primary);
            width: 38px;
            height: 38px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
        }

        /* Player Cards Grid */
        .players-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 1.25rem;
        }

        .player-card {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 1.25rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
            cursor: pointer;
            transition: border-color 0.2s, transform 0.2s;
        }

        .player-card:hover {
            border-color: var(--accent-lime);
            transform: translateY(-2px);
        }

        .card-left {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .club-crest {
            width: 48px;
            height: 48px;
            background-color: #ffffff;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            padding: 4px;
        }

        .player-info h3 {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 0.25rem;
        }

        .player-meta {
            color: var(--text-secondary);
            font-size: 0.85rem;
            line-height: 1.4;
        }

        .player-submeta {
            color: var(--text-secondary);
            font-size: 0.78rem;
            margin-top: 0.35rem;
            opacity: 0.8;
        }

        .rating-badge {
            background-color: var(--badge-gold);
            color: #141414;
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 1.85rem;
            font-weight: 800;
            width: 58px;
            height: 58px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        /* Modal */
        .modal {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            padding: 1rem;
        }

        .modal-content {
            background-color: var(--bg-surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            width: 100%;
            max-width: 520px;
            padding: 1.75rem;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-lg {
            max-width: 620px;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .modal-header h2 {
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 1.85rem;
            line-height: 1.1;
        }

        .close-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            font-size: 1.7rem;
            line-height: 1;
            cursor: pointer;
        }

        .close-btn:hover {
            color: var(--text-primary);
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.4rem;
            margin-bottom: 1rem;
        }

        .form-group label {
            font-size: 0.82rem;
            color: var(--text-secondary);
        }

        .full-width {
            width: 100%;
            justify-content: center;
            padding: 0.8rem;
        }

        .detail-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-bottom: 1.25rem;
        }

        .tag {
            background-color: var(--bg-input);
            border: 1px solid var(--border);
            padding: 0.35rem 0.7rem;
            border-radius: 6px;
            font-size: 0.82rem;
            color: var(--text-secondary);
        }

        .tag strong {
            color: var(--accent-lime);
        }

        .obs-log {
            display: flex;
            flex-direction: column;
            gap: 0.75rem;
            margin: 1rem 0 1.25rem;
        }

        .obs-item {
            background-color: var(--bg-input);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.85rem;
        }

        .obs-item-top {
            display: flex;
            justify-content: space-between;
            font-size: 0.78rem;
            color: var(--text-secondary);
            margin-bottom: 0.35rem;
        }

        .detail-actions {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 0.75rem;
            margin-top: 1.25rem;
            padding-top: 1rem;
            border-top: 1px solid var(--border);
        }

        /* Responsive */
        @media (max-width: 960px) {
            .filters-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 600px) {
            .filters-grid, .form-row {
                grid-template-columns: 1fr;
            }
            .user-badge {
                display: none;
            }
            h1 {
                font-size: 2.1rem;
            }
        }
    </style>
</head>
<body>

    <header class="navbar">
        <div class="nav-left">
            <a href="#" id="reset-home" class="logo">Scouting<span>.</span></a>
            <div class="user-badge">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                <span>Sergio Ghitti</span>
            </div>
        </div>
        <div class="nav-right">
            <button id="export-btn" type="button" class="icon-btn" title="Esporta backup JSON">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            </button>
            <button id="import-trigger-btn" type="button" class="icon-btn" title="Importa backup JSON">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
            </button>
            <input type="file" id="import-file-input" accept="application/json" class="hidden">
            <button id="open-modal-btn" type="button" class="btn-primary">
                <span>+</span> Nuova osservazione
            </button>
        </div>
    </header>

    <main class="container">
        <div class="header-section">
            <div>
                <p class="subtitle">ARCHIVIO GIOCATORI</p>
                <div class="title-row">
                    <h1>Le tue osservazioni</h1>
                    <span id="title-count" class="count-muted">1</span>
                </div>
            </div>
            <div class="obs-total"><span id="obs-count">1</span> osservazioni</div>
        </div>

        <div class="search-box">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input type="text" id="search-input" placeholder="Cerca per nome, squadra o ruolo...">
        </div>

        <div class="filters-grid">
            <div class="filter-group">
                <label for="filter-role">Ruolo</label>
                <select id="filter-role">
                    <option value="">Tutti i ruoli</option>
                    <option value="Portiere">Portiere</option>
                    <option value="Difensore">Difensore</option>
                    <option value="Centrocampista">Centrocampista</option>
                    <option value="Attaccante">Attaccante</option>
                </select>
            </div>

            <div class="filter-group">
                <label for="filter-team">Squadra</label>
                <select id="filter-team">
                    <option value="">Tutte le squadre</option>
                </select>
            </div>

            <div class="filter-group">
                <label for="filter-rating">Voto minimo</label>
                <div class="range-wrapper">
                    <span id="rating-value" class="range-val">0</span>
                    <input type="range" id="filter-rating" min="0" max="100" value="0">
                </div>
            </div>

            <div class="filter-group">
                <label for="filter-age">Età massima</label>
                <input type="number" id="filter-age" placeholder="Tutte le età" min="14" max="50">
            </div>

            <div class="filter-group">
                <label for="filter-attr">Attributo</label>
                <select id="filter-attr">
                    <option value="">Tutti gli attributi</option>
                    <option value="Velocità">Velocità</option>
                    <option value="Tecnica">Tecnica</option>
                    <option value="Fisico">Fisico</option>
                    <option value="Finalizzazione">Finalizzazione</option>
                </select>
            </div>
        </div>

        <div class="zone-row">
            <button id="zone-btn" type="button" class="btn-outline">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
                Cerca per zona
            </button>
            <input type="text" id="filter-zone" class="zone-input hidden" placeholder="Inserisci città o zona (es. Cremona)...">
            <button id="reset-filters-btn" type="button" class="btn-outline hidden">Azzera filtri</button>
        </div>

        <div class="sort-bar">
            <div class="players-count">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="4" y1="21" x2="4" y2="14"/><line x1="4" y1="10" x2="4" y2="3"/><line x1="12" y1="21" x2="12" y2="12"/><line x1="12" y1="8" x2="12" y2="3"/><line x1="20" y1="21" x2="20" y2="16"/><line x1="20" y1="12" x2="20" y2="3"/><line x1="1" y1="14" x2="7" y2="14"/><line x1="9" y1="8" x2="15" y2="8"/><line x1="17" y1="16" x2="23" y2="16"/></svg>
                <span><strong id="visible-players">1</strong> giocatori</span>
            </div>

            <div class="sort-controls">
                <select id="sort-by">
                    <option value="rating">Ordina: Voto ufficiale</option>
                    <option value="age">Ordina: Età</option>
                    <option value="name">Ordina: Nome (A-Z)</option>
                </select>
                <button id="sort-dir" type="button" class="icon-square-btn" title="Inverti ordine">↓</button>
            </div>
        </div>

        <div id="players-grid" class="players-grid"></div>
    </main>

    <!-- Modale Nuova Osservazione -->
    <div id="add-modal" class="modal hidden">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Nuova osservazione</h2>
                <button id="close-add-modal" type="button" class="close-btn">×</button>
            </div>
            <form id="add-player-form">
                <div class="form-row">
                    <div class="form-group">
                        <label for="p-name">Nome e Cognome *</label>
                        <input type="text" id="p-name" required placeholder="es. Cristiano Ronaldo">
                    </div>
                    <div class="form-group">
                        <label for="p-team">Squadra *</label>
                        <input type="text" id="p-team" required placeholder="es. Al Nassr">
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label for="p-role">Ruolo *</label>
                        <select id="p-role" required>
                            <option value="Portiere">Portiere</option>
                            <option value="Difensore">Difensore</option>
                            <option value="Centrocampista">Centrocampista</option>
                            <option value="Attaccante" selected>Attaccante</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="p-zone">Città / Zona *</label>
                        <input type="text" id="p-zone" required placeholder="es. Cremona">
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group">
                        <label for="p-age">Età *</label>
                        <input type="number" id="p-age" required min="14" max="50" value="20">
                    </div>
                    <div class="form-group">
                        <label for="p-rating">Voto ufficiale (1-100) *</label>
                        <input type="number" id="p-rating" required min="1" max="100" value="72">
                    </div>
                </div>
                <div class="form-group">
                    <label for="p-attr">Attributo principale</label>
                    <select id="p-attr">
                        <option value="Velocità">Velocità</option>
                        <option value="Tecnica">Tecnica</option>
                        <option value="Fisico">Fisico</option>
                        <option value="Finalizzazione" selected>Finalizzazione</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="p-notes">Note tecniche / osservazione</label>
                    <textarea id="p-notes" rows="3" placeholder="Punti di forza, movimenti senza palla, piede forte..."></textarea>
                </div>
                <button type="submit" class="btn-primary full-width">Salva osservazione</button>
            </form>
        </div>
    </div>

    <!-- Modale Dettaglio Giocatore -->
    <div id="detail-modal" class="modal hidden">
        <div class="modal-content modal-lg">
            <div class="modal-header">
                <div id="detail-header-info"></div>
                <button id="close-detail-modal" type="button" class="close-btn">×</button>
            </div>
            <div id="detail-body"></div>
        </div>
    </div>

    <script>
        const STORAGE_KEY = 'scouting_players_v1';

        const defaultPlayers = [
            {
                id: 1,
                name: "Cristiano Ronaldo",
                team: "Al Nassr",
                role: "Attaccante",
                zone: "Cremona",
                age: 41,
                rating: 72,
                attribute: "Finalizzazione",
                logs: [
                    {
                        date: "02/12/2026",
                        rating: 72,
                        note: "Attacco della profondità, gioco aereo e freddezza sotto porta ancora determinanti."
                    }
                ]
            }
        ];

        let players = loadPlayers();
        let sortAsc = false;

        function loadPlayers() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return [...defaultPlayers];
                const parsed = JSON.parse(raw);
                return Array.isArray(parsed) && parsed.length ? parsed : [...defaultPlayers];
            } catch {
                return [...defaultPlayers];
            }
        }

        function savePlayers() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(players));
        }

        function escapeHTML(str = '') {
            return String(str)
                .replace(/&/g, '&')
                .replace(/</g, '<')
                .replace(/>/g, '>')
                .replace(/"/g, '"');
        }

        const grid = document.getElementById('players-grid');
        const searchInput = document.getElementById('search-input');
        const filterRole = document.getElementById('filter-role');
        const filterTeam = document.getElementById('filter-team');
        const filterRating = document.getElementById('filter-rating');
        const ratingValue = document.getElementById('rating-value');
        const filterAge = document.getElementById('filter-age');
        const filterAttr = document.getElementById('filter-attr');
        const filterZone = document.getElementById('filter-zone');
        const resetFiltersBtn = document.getElementById('reset-filters-btn');
        const sortBy = document.getElementById('sort-by');
        const sortDirBtn = document.getElementById('sort-dir');

        function updateTeamOptions() {
            const currentVal = filterTeam.value;
            const teams = [...new Set(players.map(p => p.team))].sort((a, b) => a.localeCompare(b));
            filterTeam.innerHTML = '<option value="">Tutte le squadre</option>';
            teams.forEach(team => {
                const opt = document.createElement('option');
                opt.value = team;
                opt.textContent = team;
                filterTeam.appendChild(opt);
            });
            filterTeam.value = teams.includes(currentVal) ? currentVal : '';
        }

        function getCrestSVG(teamName) {
            const initials = (teamName || 'FC').replace(/[^a-zA-Z0-9]/g, '').substring(0, 3).toUpperCase() || 'FC';
            return `
            <svg width="38" height="38" viewBox="0 0 40 40" xmlns="http://www.w3.org/2000/svg">
                <path d="M6 4 H34 V22 C34 31 20 37 20 37 C20 37 6 31 6 22 Z" fill="#d92b2b" stroke="#999" stroke-width="1.5"/>
                <path d="M13 4 H20 V36 C17 34 13 30 13 22 Z" fill="#b0b5ba"/>
                <path d="M27 4 H34 V22 C34 30 30 34 27 36 Z" fill="#b0b5ba"/>
                <circle cx="20" cy="19" r="9" fill="#ffffff" stroke="#d92b2b" stroke-width="1.5"/>
                <text x="20" y="22" font-size="7.5" font-weight="800" text-anchor="middle" fill="#1a1a1a" font-family="sans-serif">${escapeHTML(initials)}</text>
            </svg>`;
        }

        function hasActiveFilters() {
            return Boolean(
                searchInput.value.trim() ||
                filterRole.value ||
                filterTeam.value ||
                parseInt(filterRating.value, 10) > 0 ||
                filterAge.value ||
                filterAttr.value ||
                filterZone.value.trim()
            );
        }

        function resetAllFilters() {
            searchInput.value = '';
            filterRole.value = '';
            filterTeam.value = '';
            filterRating.value = 0;
            ratingValue.textContent = '0';
            filterAge.value = '';
            filterAttr.value = '';
            filterZone.value = '';
            filterZone.classList.add('hidden');
            renderPlayers();
        }

        function renderPlayers() {
            const query = searchInput.value.trim().toLowerCase();
            const role = filterRole.value;
            const team = filterTeam.value;
            const minRating = parseInt(filterRating.value, 10) || 0;
            const maxAge = filterAge.value ? parseInt(filterAge.value, 10) : Infinity;
            const attr = filterAttr.value;
            const zone = filterZone.value.trim().toLowerCase();

            resetFiltersBtn.classList.toggle('hidden', !hasActiveFilters());

            const filtered = players.filter(p => {
                const matchQuery = !query ||
                    p.name.toLowerCase().includes(query) ||
                    p.team.toLowerCase().includes(query) ||
                    p.role.toLowerCase().includes(query) ||
                    (p.zone || '').toLowerCase().includes(query);
                const matchRole = !role || p.role === role;
                const matchTeam = !team || p.team === team;
                const matchRating = p.rating >= minRating;
                const matchAge = p.age <= maxAge;
                const matchAttr = !attr || p.attribute === attr;
                const matchZone = !zone || (p.zone || '').toLowerCase().includes(zone);

                return matchQuery && matchRole && matchTeam && matchRating && matchAge && matchAttr && matchZone;
            });

            filtered.sort((a, b) => {
                let comparison = 0;
                if (sortBy.value === 'rating') comparison = a.rating - b.rating;
                if (sortBy.value === 'age') comparison = a.age - b.age;
                if (sortBy.value === 'name') comparison = a.name.localeCompare(b.name);
                return sortAsc ? comparison : -comparison;
            });

            const totalObs = players.reduce((sum, p) => sum + Math.max(1, (p.logs && p.logs.length) || 0), 0);
            document.getElementById('title-count').textContent = players.length;
            document.getElementById('obs-count').textContent = totalObs;
            document.getElementById('visible-players').textContent = filtered.length;

            grid.innerHTML = '';
            if (filtered.length === 0) {
                grid.innerHTML = '<p style="color: var(--text-secondary);">Nessun giocatore trovato con i filtri selezionati.</p>';
                return;
            }

            filtered.forEach(p => {
                const obsCount = Math.max(1, (p.logs && p.logs.length) || 0);
                const card = document.createElement('div');
                card.className = 'player-card';
                card.innerHTML = `
                    <div class="card-left">
                        <div class="club-crest">${getCrestSVG(p.team)}</div>
                        <div class="player-info">
                            <h3>${escapeHTML(p.name)}</h3>
                            <div class="player-meta">${escapeHTML(p.team)} · ${escapeHTML(p.role)} ·<br>${escapeHTML(p.zone)}</div>
                            <div class="player-submeta">${p.age} anni · ${obsCount} oss.</div>
                        </div>
                    </div>
                    <div class="rating-badge">${p.rating}</div>
                `;
                card.addEventListener('click', () => openDetailModal(p.id));
                grid.appendChild(card);
            });
        }

        // Dettaglio Giocatore
        const detailModal = document.getElementById('detail-modal');
        const detailHeader = document.getElementById('detail-header-info');
        const detailBody = document.getElementById('detail-body');

        function openDetailModal(playerId) {
            const p = players.find(item => item.id === playerId);
            if (!p) return;

            const logs = Array.isArray(p.logs) ? p.logs : [];
            detailHeader.innerHTML = `
                <p class="subtitle">SCHEDA OSSERVAZIONE</p>
                <h2>${escapeHTML(p.name)}</h2>
            `;

            const logsHTML = logs.length
                ? logs.map(l => `
                    <div class="obs-item">
                        <div class="obs-item-top">
                            <span>Data: ${escapeHTML(l.date)}</span>
                            <strong>Voto: ${l.rating}/100</strong>
                        </div>
                        <p>${escapeHTML(l.note || 'Nessuna nota aggiuntiva.')}</p>
                    </div>
                `).join('')
                : '<p style="color: var(--text-secondary); font-size: 0.9rem;">Nessuna nota registrata.</p>';

            detailBody.innerHTML = `
                <div class="detail-tags">
                    <span class="tag">Squadra: <strong>${escapeHTML(p.team)}</strong></span>
                    <span class="tag">Ruolo: <strong>${escapeHTML(p.role)}</strong></span>
                    <span class="tag">Zona: <strong>${escapeHTML(p.zone)}</strong></span>
                    <span class="tag">Età: <strong>${p.age} anni</strong></span>
                    <span class="tag">Attributo: <strong>${escapeHTML(p.attribute || 'N/D')}</strong></span>
                    <span class="tag">Voto attuale: <strong>${p.rating}</strong></span>
                </div>

                <h3 style="font-size: 1rem; margin-bottom: 0.5rem;">Storico osservazioni (${logs.length})</h3>
                <div class="obs-log">${logsHTML}</div>

                <form id="add-log-form">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="new-log-rating">Nuovo voto ufficiale (1-100)</label>
                            <input type="number" id="new-log-rating" min="1" max="100" value="${p.rating}" required>
                        </div>
                        <div class="form-group">
                            <label for="new-log-note">Nuova nota partita / allenamento</label>
                            <input type="text" id="new-log-note" placeholder="es. Ottima intensità per 90 minuti..." required>
                        </div>
                    </div>
                    <button type="submit" class="btn-primary full-width">+ Aggiungi osservazione</button>
                </form>

                <div class="detail-actions">
                    <button id="delete-player-btn" type="button" class="btn-danger">Elimina giocatore</button>
                    <button id="close-detail-btn-2" type="button" class="btn-outline">Chiudi</button>
                </div>
            `;

            detailModal.classList.remove('hidden');

            document.getElementById('close-detail-btn-2').addEventListener('click', () => detailModal.classList.add('hidden'));

            document.getElementById('add-log-form').addEventListener('submit', (e) => {
                e.preventDefault();
                const newRating = parseInt(document.getElementById('new-log-rating').value, 10);
                const newNote = document.getElementById('new-log-note').value.trim();
                const today = new Date().toLocaleDateString('it-IT');

                p.rating = newRating;
                p.logs.unshift({ date: today, rating: newRating, note: newNote });
                savePlayers();
                renderPlayers();
                openDetailModal(p.id);
            });

            document.getElementById('delete-player-btn').addEventListener('click', () => {
                players = players.filter(item => item.id !== p.id);
                savePlayers();
                updateTeamOptions();
                renderPlayers();
                detailModal.classList.add('hidden');
            });
        }

        document.getElementById('close-detail-modal').addEventListener('click', () => detailModal.classList.add('hidden'));
        detailModal.addEventListener('click', (e) => {
            if (e.target === detailModal) detailModal.classList.add('hidden');
        });

        // Modale Aggiungi Giocatore
        const addModal = document.getElementById('add-modal');
        document.getElementById('open-modal-btn').addEventListener('click', () => addModal.classList.remove('hidden'));
        document.getElementById('close-add-modal').addEventListener('click', () => addModal.classList.add('hidden'));
        addModal.addEventListener('click', (e) => {
            if (e.target === addModal) addModal.classList.add('hidden');
        });

        document.getElementById('add-player-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const ratingVal = parseInt(document.getElementById('p-rating').value, 10);
            const noteVal = document.getElementById('p-notes').value.trim() || 'Prima osservazione registrata.';

            const newPlayer = {
                id: Date.now(),
                name: document.getElementById('p-name').value.trim(),
                team: document.getElementById('p-team').value.trim(),
                role: document.getElementById('p-role').value,
                zone: document.getElementById('p-zone').value.trim(),
                age: parseInt(document.getElementById('p-age').value, 10),
                rating: ratingVal,
                attribute: document.getElementById('p-attr').value,
                logs: [
                    {
                        date: new Date().toLocaleDateString('it-IT'),
                        rating: ratingVal,
                        note: noteVal
                    }
                ]
            };

            players.unshift(newPlayer);
            savePlayers();
            updateTeamOptions();
            renderPlayers();
            e.target.reset();
            addModal.classList.add('hidden');
        });

        // Esporta / Importa backup JSON
        document.getElementById('export-btn').addEventListener('click', () => {
            const blob = new Blob([JSON.stringify(players, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'scouting-backup.json';
            a.click();
            URL.revokeObjectURL(url);
        });

        const importInput = document.getElementById('import-file-input');
        document.getElementById('import-trigger-btn').addEventListener('click', () => importInput.click());
        importInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const imported = JSON.parse(reader.result);
                    if (Array.isArray(imported)) {
                        players = imported;
                        savePlayers();
                        updateTeamOptions();
                        renderPlayers();
                    }
                } catch {
                    alert('File JSON non valido.');
                }
            };
            reader.readAsText(file);
            importInput.value = '';
        });

        // Eventi filtri e ordinamento
        [searchInput, filterRole, filterTeam, filterAge, filterAttr, filterZone, sortBy].forEach(el => {
            el.addEventListener('input', renderPlayers);
        });

        filterRating.addEventListener('input', () => {
            ratingValue.textContent = filterRating.value;
            renderPlayers();
        });

        sortDirBtn.addEventListener('click', () => {
            sortAsc = !sortAsc;
            sortDirBtn.textContent = sortAsc ? '↑' : '↓';
            renderPlayers();
        });

        document.getElementById('zone-btn').addEventListener('click', () => {
            filterZone.classList.toggle('hidden');
            if (!filterZone.classList.contains('hidden')) {
                filterZone.focus();
            } else {
                filterZone.value = '';
                renderPlayers();
            }
        });

        resetFiltersBtn.addEventListener('click', resetAllFilters);
        document.getElementById('reset-home').addEventListener('click', (e) => {
            e.preventDefault();
            resetAllFilters();
        });

        updateTeamOptions();
        renderPlayers();
    </script>
</body>
</html>
