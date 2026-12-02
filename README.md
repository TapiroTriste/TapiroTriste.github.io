<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Scouting. — Osservazione Giocatori</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        :root {
            --bg-main: #080f09;
            --bg-surface: #0e170f;
            --bg-card: #101a11;
            --bg-input: #0a120b;
            --border: #1e2d20;
            --border-hover: #324a35;
            --lime: #e2f538;
            --lime-hover: #d3e724;
            --gold: #f5c542;
            --text: #f3f6f3;
            --muted: #7f8f80;
            --v-red: #ef4444;
            --v-orange: #f97316;
            --v-yellow: #eab308;
            --v-green: #22c55e;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
        }

        body {
            background: var(--bg-main);
            color: var(--text);
            min-height: 100vh;
            line-height: 1.45;
        }

        .font-display {
            font-family: 'Barlow Condensed', sans-serif;
            letter-spacing: -0.3px;
        }

        /* Topbar */
        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            padding: 0.85rem 3%;
            border-bottom: 1px solid var(--border);
            background: var(--bg-main);
            position: sticky;
            top: 0;
            z-index: 50;
        }

        .topbar-left, .topbar-right {
            display: flex;
            align-items: center;
            gap: 0.9rem;
        }

        .logo {
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 1.75rem;
            font-weight: 800;
            color: #ffffff;
            text-decoration: none;
            cursor: pointer;
        }

        .logo span {
            color: var(--lime);
        }

        .scout-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            color: var(--muted);
            font-size: 0.86rem;
            background: none;
            border: none;
            cursor: pointer;
        }

        .scout-badge:hover {
            color: #ffffff;
        }

        .icon-btn {
            background: transparent;
            border: 1px solid transparent;
            color: var(--muted);
            width: 34px;
            height: 34px;
            border-radius: 7px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.15s ease;
        }

        .icon-btn:hover {
            color: #ffffff;
            border-color: var(--border);
            background: var(--bg-surface);
        }

        .btn-lime {
            background: var(--lime);
            color: #09110a;
            border: none;
            padding: 0.55rem 0.95rem;
            border-radius: 7px;
            font-weight: 700;
            font-size: 0.85rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            transition: background 0.15s ease;
        }

        .btn-lime:hover {
            background: var(--lime-hover);
        }

        .btn-ghost {
            background: transparent;
            color: var(--muted);
            border: 1px solid transparent;
            padding: 0.52rem 0.85rem;
            border-radius: 7px;
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }

        .btn-ghost:hover {
            color: #ffffff;
            background: var(--bg-surface);
            border-color: var(--border);
        }

        .btn-outline {
            background: var(--bg-input);
            color: var(--text);
            border: 1px solid var(--border);
            padding: 0.52rem 0.85rem;
            border-radius: 7px;
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
        }

        .btn-outline:hover {
            border-color: var(--border-hover);
        }

        .btn-danger {
            background: rgba(239, 68, 68, 0.14);
            color: #f87171;
            border: 1px solid rgba(239, 68, 68, 0.35);
            padding: 0.52rem 0.85rem;
            border-radius: 7px;
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
        }

        .page-wrap {
            max-width: 1120px;
            margin: 0 auto;
            padding: 1.75rem 3% 4rem;
        }

        .dash-wide {
            max-width: 1440px;
        }

        /* Back & Header */
        .back-link {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            color: var(--muted);
            font-size: 0.84rem;
            background: none;
            border: none;
            cursor: pointer;
            margin-bottom: 0.65rem;
        }

        .back-link:hover {
            color: #ffffff;
        }

        .eyebrow {
            color: var(--lime);
            font-size: 0.72rem;
            font-weight: 700;
            letter-spacing: 0.85px;
            text-transform: uppercase;
            margin-bottom: 0.25rem;
        }

        .sheet-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            gap: 1rem;
            margin-bottom: 1.5rem;
        }

        .sheet-header h1 {
            font-size: 2.3rem;
            font-weight: 800;
            line-height: 1.05;
        }

        .eval-counter {
            color: var(--muted);
            font-size: 0.8rem;
        }

        /* Top Identity Block */
        .identity-top {
            display: grid;
            grid-template-columns: 92px 1fr 86px;
            gap: 1.15rem;
            align-items: center;
            padding-bottom: 1.75rem;
            border-bottom: 1px solid var(--border);
            margin-bottom: 1.75rem;
        }

        .photo-drop {
            width: 92px;
            height: 92px;
            border: 1px dashed #2b3e2e;
            border-radius: 10px;
            background: var(--bg-input);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: var(--muted);
            cursor: pointer;
            position: relative;
            overflow: hidden;
            transition: border-color 0.15s ease;
        }

        .photo-drop:hover {
            border-color: var(--lime);
            color: #ffffff;
        }

        .photo-drop img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .identity-fields {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.85rem 1rem;
        }

        .field-col label {
            display: block;
            font-size: 0.78rem;
            color: #cbd5cb;
            margin-bottom: 0.35rem;
        }

        .field-col label .opt {
            color: var(--muted);
        }

        .field-input, .field-select {
            width: 100%;
            background: var(--bg-input);
            border: 1px solid var(--border);
            color: var(--text);
            padding: 0.58rem 0.75rem;
            border-radius: 7px;
            font-size: 0.86rem;
            outline: none;
        }

        .field-input:focus, .field-select:focus {
            border-color: var(--lime);
        }

        .official-rating-box {
            width: 86px;
            height: 86px;
            border-radius: 10px;
            background: var(--bg-input);
            border: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 0.35rem;
        }

        .official-rating-box .num {
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 2rem;
            font-weight: 800;
            line-height: 1;
        }

        .official-rating-box .lbl {
            font-size: 0.65rem;
            color: var(--muted);
            margin-top: 0.25rem;
        }

        /* Category Sections */
        .cat-section {
            padding-bottom: 1.65rem;
            margin-bottom: 1.65rem;
            border-bottom: 1px solid var(--border);
        }

        .cat-head {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            margin-bottom: 1rem;
        }

        .cat-head h2 {
            font-size: 1.25rem;
            font-weight: 700;
            color: #ffffff;
        }

        .cat-head .scale-hint {
            font-size: 0.75rem;
            color: var(--muted);
        }

        .attr-three-col {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.65rem 1.35rem;
        }

        .attr-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.5rem;
            padding: 0.22rem 0;
        }

        .attr-row .attr-label {
            font-size: 0.83rem;
            color: #d6dfd7;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .attr-controls {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            flex-shrink: 0;
        }

        .attr-num-input {
            width: 52px;
            height: 32px;
            text-align: center;
            background: var(--bg-input);
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 0.84rem;
            font-weight: 700;
            outline: none;
        }

        .attr-num-input:focus {
            border-color: var(--lime);
        }

        .q-btn {
            width: 28px;
            height: 32px;
            border-radius: 6px;
            border: 1px solid var(--border);
            background: var(--bg-input);
            color: var(--muted);
            font-size: 0.8rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.12s ease;
        }

        .q-btn:hover, .q-btn.active {
            border-color: var(--lime);
            color: var(--lime);
            background: rgba(226, 245, 56, 0.08);
        }

        .v-red { color: var(--v-red); }
        .v-orange { color: var(--v-orange); }
        .v-yellow { color: var(--v-yellow); }
        .v-green { color: var(--v-green); }
        .v-none { color: var(--muted); }

        /* Piede & Note & Media */
        .foot-pills {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1rem;
        }

        .foot-btn {
            padding: 0.42rem 0.9rem;
            border-radius: 6px;
            border: 1px solid var(--border);
            background: var(--bg-input);
            color: #cfd8d0;
            font-size: 0.82rem;
            font-weight: 600;
            cursor: pointer;
        }

        .foot-btn.active {
            background: var(--lime);
            color: #09110a;
            border-color: var(--lime);
        }

        .slider-line {
            width: 100%;
            accent-color: var(--lime);
            cursor: pointer;
            margin-top: 0.35rem;
        }

        .notes-area {
            width: 100%;
            min-height: 115px;
            background: var(--bg-input);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.75rem 0.9rem;
            color: var(--text);
            font-size: 0.86rem;
            resize: vertical;
            outline: none;
            margin-bottom: 1.15rem;
        }

        .notes-area:focus {
            border-color: var(--lime);
        }

        .media-upload-stack {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .file-box {
            width: 100%;
            background: var(--bg-input);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.55rem 0.75rem;
            color: var(--muted);
            font-size: 0.84rem;
        }

        .media-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(175px, 1fr));
            gap: 0.75rem;
            margin-top: 0.65rem;
        }

        .media-thumb {
            background: var(--bg-input);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 0.45rem;
            font-size: 0.74rem;
        }

        .media-thumb img, .media-thumb video {
            width: 100%;
            height: 115px;
            object-fit: cover;
            border-radius: 6px;
            margin-bottom: 0.35rem;
        }

        .sheet-footer {
            display: flex;
            justify-content: flex-end;
            align-items: center;
            gap: 0.75rem;
            padding-top: 1.25rem;
            border-top: 1px solid var(--border);
        }

        .bottom-brand {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 2.5rem;
            padding-top: 1rem;
            border-top: 1px solid var(--border);
            color: var(--muted);
            font-size: 0.75rem;
        }

        /* Dashboard */
        .dash-top {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            flex-wrap: wrap;
            gap: 1rem;
            margin-bottom: 1.35rem;
        }

        .dash-top h1 {
            font-size: 2.4rem;
            font-weight: 800;
            line-height: 1;
        }

        .filter-card {
            background: var(--bg-surface);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 1.1rem;
            margin-bottom: 1.25rem;
        }

        .filter-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(195px, 1fr));
            gap: 0.85rem;
        }

        .players-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 1rem;
        }

        .p-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 10px;
            padding: 1.05rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.9rem;
            cursor: pointer;
            transition: border-color 0.15s ease, transform 0.15s ease;
        }

        .p-card:hover {
            border-color: var(--lime);
            transform: translateY(-2px);
        }

        .p-card-left {
            display: flex;
            align-items: center;
            gap: 0.85rem;
            min-width: 0;
        }

        .p-crest {
            width: 48px;
            height: 48px;
            border-radius: 8px;
            background: #ffffff;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .p-crest img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .ovr-pill {
            width: 56px;
            height: 56px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 1.75rem;
            font-weight: 800;
            flex-shrink: 0;
        }

        /* Modal */
        .panel-box {
            width: 100%;
            max-width: 450px;
            background: var(--bg-surface);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 1.75rem;
        }

        .modal-bg {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.78);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 1rem;
            z-index: 90;
        }

        @media (max-width: 860px) {
            .identity-top {
                grid-template-columns: 1fr;
            }
            .identity-fields, .attr-three-col {
                grid-template-columns: 1fr;
            }
            .official-rating-box {
                width: 100%;
                height: 68px;
                flex-direction: row;
                gap: 0.6rem;
            }
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useMemo } = React;

        const KEYS = {
            PLAYERS: "scouting_all_in_one_players_v1",
            SCOUTS: "scouting_all_in_one_scouts_v1",
            ACTIVE_SCOUT: "scouting_all_in_one_active_scout_v1",
            GEO_CACHE: "scouting_all_in_one_geo_cache_v1",
            SB: "scouting_all_in_one_sb_v1"
        };

        const ATTRS = {
            TECNICA: [
                "Colpi di testa", "Contrasti", "Controllo di palla",
                "Cross", "Dribbling", "Finalizzazione",
                "Marcatura passaggi", "Tecnica", "Tiri da lontano"
            ],
            TECNICA_PORTIERE: [
                "Calci piazzati", "Rigori", "Tecnica"
            ],
            CALCI_PIAZZATI: [
                "Calci d’angolo", "Calci piazzati", "Rigori", "Rimesse lunghe"
            ],
            PSICOLOGIA: [
                "Aggressività", "Carisma", "Concentrazione",
                "Coraggio", "Decisioni", "Determinazione",
                "Fantasia", "Freddezza", "Gioco di squadra",
                "Impegno", "Intuito", "Posizione",
                "Senza palla", "Visione di gioco"
            ],
            FISICO: [
                "Accelerazione", "Agilità", "Equilibrio",
                "Forza", "Integrità fisica", "Elevazione",
                "Resistenza", "Velocità"
            ],
            PORTIERE: [
                "Autorità in area", "Comunicazione", "Controllo di palla",
                "Eccentricità", "Palle alte", "Passaggi",
                "Presa", "Respinte di pugno", "Riflessi",
                "Rimesse", "Rinvii", "Uno contro uno", "Uscite"
            ]
        };

        const ROLE_WEIGHTS = {
            Attaccante: {
                "Finalizzazione": 2.4, "Senza palla": 2.1, "Freddezza": 1.8,
                "Posizione": 1.7, "Velocità": 1.8, "Accelerazione": 1.7,
                "Tecnica": 1.7, "Dribbling": 1.6, "Controllo di palla": 1.6,
                "Tiri da lontano": 1.4, "Marcatura passaggi": 0.35, "Contrasti": 0.35
            },
            Centrocampista: {
                "Visione di gioco": 2.2, "Decisioni": 2.0, "Controllo di palla": 1.9,
                "Tecnica": 1.9, "Resistenza": 1.8, "Gioco di squadra": 1.7,
                "Senza palla": 1.6, "Concentrazione": 1.5, "Contrasti": 1.2, "Marcatura passaggi": 1.2
            },
            Difensore: {
                "Marcatura passaggi": 2.3, "Contrasti": 2.2, "Posizione": 2.1,
                "Concentrazione": 2.0, "Colpi di testa": 1.9, "Forza": 1.8,
                "Elevazione": 1.7, "Integrità fisica": 1.6, "Decisioni": 1.6
            },
            Portiere: {
                "Riflessi": 2.4, "Uno contro uno": 2.1, "Uscite": 2.0,
                "Presa": 1.9, "Autorità in area": 1.9, "Palle alte": 1.8,
                "Comunicazione": 1.7, "Concentrazione": 1.8, "Freddezza": 1.7,
                "Rinvii": 1.4, "Passaggi": 1.4
            }
        };

        function getRoleCategories(role) {
            if (role === "Portiere") {
                return [
                    { id: "PORTIERE", title: "Portiere", items: ATTRS.PORTIERE },
                    { id: "TECNICA_P", title: "Tecnica", items: ATTRS.TECNICA_PORTIERE },
                    { id: "PSICOLOGIA", title: "Psicologia", items: ATTRS.PSICOLOGIA },
                    { id: "FISICO", title: "Fisico", items: ATTRS.FISICO }
                ];
            }
            return [
                { id: "TECNICA", title: "Tecnica", items: ATTRS.TECNICA },
                { id: "CALCI_PIAZZATI", title: "Calci piazzati", items: ATTRS.CALCI_PIAZZATI },
                { id: "PSICOLOGIA", title: "Psicologia", items: ATTRS.PSICOLOGIA },
                { id: "FISICO", title: "Fisico", items: ATTRS.FISICO }
            ];
        }

        function initAttributes() {
            const set = new Set([
                ...ATTRS.TECNICA, ...ATTRS.TECNICA_PORTIERE, ...ATTRS.CALCI_PIAZZATI,
                ...ATTRS.PSICOLOGIA, ...ATTRS.FISICO, ...ATTRS.PORTIERE
            ]);
            const out = {};
            set.forEach(k => { out[k] = null; });
            return out;
        }

        function getAge(dobStr) {
            if (!dobStr) return null;
            const d = new Date(dobStr);
            if (isNaN(d.getTime())) return null;
            const now = new Date();
            let a = now.getFullYear() - d.getFullYear();
            const m = now.getMonth() - d.getMonth();
            if (m < 0 || (m === 0 && now.getDate() < d.getDate())) a--;
            return a;
        }

        function scoreColorClass(val) {
            if (val === null || val === undefined || val === "") return "v-none";
            const n = Number(val);
            if (n <= 5) return "v-red";
            if (n <= 10) return "v-orange";
            if (n <= 15) return "v-yellow";
            return "v-green";
        }

        function countEvaluated(role, attrs) {
            const items = getRoleCategories(role).flatMap(c => c.items);
            const done = items.filter(k => attrs[k] !== null && attrs[k] !== undefined && attrs[k] !== "").length;
            return { done, total: items.length };
        }

        function computeOfficialRating(role, attrs) {
            const items = getRoleCategories(role).flatMap(c => c.items);
            const weights = ROLE_WEIGHTS[role] || {};
            let sum = 0;
            let wSum = 0;
            items.forEach(k => {
                const v = attrs[k];
                if (v !== null && v !== undefined && v !== "") {
                    const num = Math.max(1, Math.min(20, Number(v)));
                    const w = weights[k] || 1.0;
                    sum += num * w;
                    wSum += w;
                }
            });
            if (wSum === 0) return null;
            return Math.max(1, Math.min(100, Math.round((sum / wSum / 20) * 100)));
        }

        function haversineKm(lat1, lon1, lat2, lon2) {
            const R = 6371;
            const toRad = x => (x * Math.PI) / 180;
            const dLat = toRad(lat2 - lat1);
            const dLon = toRad(lon2 - lon1);
            const a =
                Math.sin(dLat / 2) ** 2 +
                Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
            return 2 * R * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        }

        async function geocodePlace(placeStr, cache, setCache) {
            const cleaned = (placeStr || "").trim().toLowerCase();
            if (!cleaned) return null;
            if (cache[cleaned]) return cache[cleaned];
            try {
                const url = `https://nominatim.openstreetmap.org/search?format=json&limit=1&q=${encodeURIComponent(placeStr.trim())}`;
                const res = await fetch(url, { headers: { Accept: "application/json" } });
                const data = await res.json();
                if (Array.isArray(data) && data.length > 0) {
                    const coords = {
                        lat: parseFloat(data[0].lat),
                        lon: parseFloat(data[0].lon)
                    };
                    const nextCache = { ...cache, [cleaned]: coords };
                    setCache(nextCache);
                    localStorage.setItem(KEYS.GEO_CACHE, JSON.stringify(nextCache));
                    return coords;
                }
            } catch {
                // ignora errori di rete
            }
            return null;
        }

        function fallbackCrest(teamName = "FC") {
            const code = (teamName || "FC").replace(/[^a-zA-Z0-9]/g, "").slice(0, 3).toUpperCase() || "FC";
            const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="80" height="80" viewBox="0 0 80 80">
                <rect width="80" height="80" rx="12" fill="#131e14"/>
                <path d="M16 12 H64 V44 C64 60 40 70 40 70 C40 70 16 60 16 44 Z" fill="#d92b2b" stroke="#888" stroke-width="2"/>
                <circle cx="40" cy="38" r="16" fill="#fff"/>
                <text x="40" y="43" font-size="12" font-weight="800" text-anchor="middle" fill="#111" font-family="sans-serif">${code}</text>
            </svg>`;
            return "data:image/svg+xml;utf8," + encodeURIComponent(svg);
        }

        const SEED = [
            {
                id: "seed-cr7",
                firstName: "Cristiano",
                lastName: "Ronaldo",
                birthDate: "1985-02-05",
                team: "Al Nassr",
                location: "Cremona",
                coords: { lat: 45.1332, lon: 10.0227 },
                role: "Attaccante",
                photo: "",
                preferredFoot: "Entrambi",
                footAbility: 8,
                notes: "Riferimento offensivo, attacco del secondo palo e finalizzazione.",
                photos: [],
                videos: [],
                scout: "Sergio Ghitti",
                attributes: {
                    ...initAttributes(),
                    "Finalizzazione": 18,
                    "Colpi di testa": 19,
                    "Elevazione": 19,
                    "Freddezza": 18,
                    "Senza palla": 18
                }
            }
        ];

        function App() {
            const [scouts, setScouts] = useState(() => {
                try {
                    const s = JSON.parse(localStorage.getItem(KEYS.SCOUTS));
                    return Array.isArray(s) && s.length ? s : ["Sergio Ghitti"];
                } catch { return ["Sergio Ghitti"]; }
            });
            const [activeScout, setActiveScout] = useState(() => localStorage.getItem(KEYS.ACTIVE_SCOUT) || "Sergio Ghitti");
            const [loginOpen, setLoginOpen] = useState(false);
            const [newScoutInput, setNewScoutInput] = useState("");

            const [geoCache, setGeoCache] = useState(() => {
                try { return JSON.parse(localStorage.getItem(KEYS.GEO_CACHE)) || {}; }
                catch { return {}; }
            });

            const [sbConfig, setSbConfig] = useState(() => {
                try { return JSON.parse(localStorage.getItem(KEYS.SB)) || { url: "", key: "" }; }
                catch { return { url: "", key: "" }; }
            });
            const [sbModalOpen, setSbModalOpen] = useState(false);

            const [players, setPlayers] = useState(() => {
                try {
                    const p = JSON.parse(localStorage.getItem(KEYS.PLAYERS));
                    return Array.isArray(p) && p.length ? p : SEED;
                } catch { return SEED; }
            });

            const [view, setView] = useState("dashboard");
            const [editingId, setEditingId] = useState(null);

            const emptyForm = {
                firstName: "",
                lastName: "",
                birthDate: "",
                team: "",
                location: "",
                coords: null,
                role: "Attaccante",
                photo: "",
                preferredFoot: "Destro",
                footAbility: 5,
                notes: "",
                photos: [],
                videos: [],
                attributes: initAttributes()
            };

            const [form, setForm] = useState(emptyForm);

            const [qText, setQText] = useState("");
            const [fRole, setFRole] = useState("");
            const [fTeam, setFTeam] = useState("");
            const [fAreaQuery, setFAreaQuery] = useState("");
            const [fRadiusKm, setFRadiusKm] = useState("");
            const [areaCenter, setAreaCenter] = useState(null);
            const [fStat, setFStat] = useState("");
            const [fStatMin, setFStatMin] = useState(1);
            const [sortBy, setSortBy] = useState("ovr");
            const [sortAsc, setSortAsc] = useState(false);

            useEffect(() => {
                localStorage.setItem(KEYS.PLAYERS, JSON.stringify(players));
            }, [players]);

            useEffect(() => {
                localStorage.setItem(KEYS.SCOUTS, JSON.stringify(scouts));
            }, [scouts]);

            useEffect(() => {
                localStorage.setItem(KEYS.SB, JSON.stringify(sbConfig));
            }, [sbConfig]);

            useEffect(() => {
                let active = true;
                const place = fAreaQuery.trim();
                const radius = parseFloat(fRadiusKm);
                if (!place || !radius || radius <= 0) {
                    setAreaCenter(null);
                    return;
                }
                const timer = setTimeout(async () => {
                    const coords = await geocodePlace(place, geoCache, setGeoCache);
                    if (active) setAreaCenter(coords);
                }, 400);
                return () => {
                    active = false;
                    clearTimeout(timer);
                };
            }, [fAreaQuery, fRadiusKm]);

            async function syncSupabaseUpsert(rec) {
                if (!sbConfig.url || !sbConfig.key || !window.supabase) return;
                const client = window.supabase.createClient(sbConfig.url, sbConfig.key);
                await client.from("scouting_players").upsert({
                    id: rec.id,
                    scout_name: rec.scout,
                    payload: rec,
                    updated_at: new Date().toISOString()
                });
            }

            async function syncSupabaseFetch() {
                if (!sbConfig.url || !sbConfig.key || !window.supabase) return;
                const client = window.supabase.createClient(sbConfig.url, sbConfig.key);
                const { data, error } = await client.from("scouting_players").select("*");
                if (!error && Array.isArray(data) && data.length) {
                    setPlayers(data.map(r => r.payload || r));
                }
            }

            function startCreateSheet() {
                setEditingId(null);
                setForm({ ...emptyForm, attributes: initAttributes() });
                setView("sheet");
                window.scrollTo({ top: 0, behavior: "smooth" });
            }

            function startEditSheet(player) {
                setEditingId(player.id);
                setForm({
                    firstName: player.firstName || "",
                    lastName: player.lastName || "",
                    birthDate: player.birthDate || "",
                    team: player.team || "",
                    location: player.location || "",
                    coords: player.coords || null,
                    role: player.role || "Attaccante",
                    photo: player.photo || "",
                    preferredFoot: player.preferredFoot || "Destro",
                    footAbility: player.footAbility ?? 5,
                    notes: player.notes || "",
                    photos: player.photos || [],
                    videos: player.videos || [],
                    attributes: { ...initAttributes(), ...(player.attributes || {}) }
                });
                setView("sheet");
                window.scrollTo({ top: 0, behavior: "smooth" });
            }

            function handleAttrChange(attrName, rawValue) {
                if (rawValue === "" || rawValue === null) {
                    setForm(prev => ({ ...prev, attributes: { ...prev.attributes, [attrName]: null } }));
                    return;
                }
                const parsed = parseInt(rawValue, 10);
                if (isNaN(parsed)) return;
                const clamped = Math.max(1, Math.min(20, parsed));
                setForm(prev => ({ ...prev, attributes: { ...prev.attributes, [attrName]: clamped } }));
            }

            function toggleUnknown(attrName) {
                setForm(prev => {
                    const cur = prev.attributes[attrName];
                    const nextVal = cur === null ? 10 : null;
                    return { ...prev, attributes: { ...prev.attributes, [attrName]: nextVal } };
                });
            }

            function handlePhotoFile(e) {
                const file = e.target.files?.[0];
                if (!file) return;
                const reader = new FileReader();
                reader.onload = () => setForm(prev => ({ ...prev, photo: reader.result }));
                reader.readAsDataURL(file);
            }

            function handleExtraPhotos(e) {
                const files = Array.from(e.target.files || []);
                files.forEach(file => {
                    if (!file.type.startsWith("image/")) return;
                    const reader = new FileReader();
                    reader.onload = () => {
                        setForm(prev => ({
                            ...prev,
                            photos: [
                                ...prev.photos,
                                {
                                    id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
                                    name: file.name,
                                    src: reader.result
                                }
                            ]
                        }));
                    };
                    reader.readAsDataURL(file);
                });
                e.target.value = "";
            }

            function handleExtraVideos(e) {
                const files = Array.from(e.target.files || []);
                files.forEach(file => {
                    if (!file.type.startsWith("video/")) return;
                    const reader = new FileReader();
                    reader.onload = () => {
                        setForm(prev => ({
                            ...prev,
                            videos: [
                                ...prev.videos,
                                {
                                    id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
                                    name: file.name,
                                    src: reader.result
                                }
                            ]
                        }));
                    };
                    reader.readAsDataURL(file);
                });
                e.target.value = "";
            }

            async function handleSaveSheet(e) {
                e.preventDefault();
                if (!form.firstName.trim() || !form.lastName.trim()) return;

                let coords = form.coords;
                if (form.location.trim()) {
                    const found = await geocodePlace(form.location.trim(), geoCache, setGeoCache);
                    if (found) coords = { lat: found.lat, lon: found.lon };
                } else {
                    coords = null;
                }

                const record = {
                    id: editingId || `p-${Date.now()}`,
                    firstName: form.firstName.trim(),
                    lastName: form.lastName.trim(),
                    birthDate: form.birthDate,
                    team: form.team.trim(),
                    location: form.location.trim(),
                    coords,
                    role: form.role,
                    photo: form.photo,
                    preferredFoot: form.preferredFoot,
                    footAbility: Number(form.footAbility),
                    notes: form.notes,
                    photos: form.photos,
                    videos: form.videos,
                    scout: activeScout,
                    attributes: form.attributes
                };

                setPlayers(prev => {
                    if (editingId) return prev.map(item => (item.id === editingId ? record : item));
                    return [record, ...prev];
                });

                syncSupabaseUpsert(record);
                setView("dashboard");
            }

            function handleDeleteCurrent() {
                if (!editingId) return;
                setPlayers(prev => prev.filter(item => item.id !== editingId));
                setView("dashboard");
            }

            const evalStats = useMemo(() => countEvaluated(form.role, form.attributes), [form.role, form.attributes]);
            const liveOvr = useMemo(() => computeOfficialRating(form.role, form.attributes), [form.role, form.attributes]);

            const allAttrNames = useMemo(() => {
                return Array.from(new Set([
                    ...ATTRS.PORTIERE, ...ATTRS.TECNICA, ...ATTRS.CALCI_PIAZZATI,
                    ...ATTRS.PSICOLOGIA, ...ATTRS.FISICO
                ])).sort((a, b) => a.localeCompare(b, "it"));
            }, []);

            const teamsList = useMemo(() => {
                return Array.from(new Set(players.map(p => p.team).filter(Boolean))).sort((a, b) => a.localeCompare(b, "it"));
            }, [players]);

            const filteredList = useMemo(() => {
                const query = qText.trim().toLowerCase();
                const areaStr = fAreaQuery.trim().toLowerCase();
                const radius = parseFloat(fRadiusKm);
                const useRadius = Boolean(areaStr && radius > 0 && areaCenter);

                const rows = players
                    .map(p => {
                        const ovr = computeOfficialRating(p.role, p.attributes || {});
                        const age = getAge(p.birthDate);
                        let distanceKm = null;
                        if (useRadius && p.coords && typeof p.coords.lat === "number") {
                            distanceKm = haversineKm(areaCenter.lat, areaCenter.lon, p.coords.lat, p.coords.lon);
                        }
                        return { ...p, ovr, age, distanceKm };
                    })
                    .filter(p => {
                        const full = `${p.firstName} ${p.lastName}`.toLowerCase();
                        const okText = !query ||
                            full.includes(query) ||
                            (p.team || "").toLowerCase().includes(query) ||
                            (p.role || "").toLowerCase().includes(query) ||
                            (p.location || "").toLowerCase().includes(query);
                        const okRole = !fRole || p.role === fRole;
                        const okTeam = !fTeam || p.team === fTeam;

                        let okArea = true;
                        if (areaStr) {
                            if (useRadius) {
                                const textMatch = (p.location || "").toLowerCase().includes(areaStr);
                                const inRadius = p.distanceKm !== null && p.distanceKm <= radius;
                                okArea = inRadius || textMatch;
                            } else {
                                okArea = (p.location || "").toLowerCase().includes(areaStr);
                            }
                        }

                        let okStat = true;
                        if (fStat) {
                            const raw = p.attributes?.[fStat];
                            const num = raw === null || raw === undefined || raw === "" ? -1 : Number(raw);
                            okStat = num >= Number(fStatMin || 1);
                        }

                        return okText && okRole && okTeam && okArea && okStat;
                    });

                rows.sort((a, b) => {
                    let cmp = 0;
                    if (sortBy === "ovr") cmp = (a.ovr ?? -1) - (b.ovr ?? -1);
                    else if (sortBy === "name") cmp = `${a.lastName} ${a.firstName}`.localeCompare(`${b.lastName} ${b.firstName}`, "it");
                    else if (sortBy === "team") cmp = (a.team || "").localeCompare(b.team || "", "it");
                    else if (sortBy === "age") cmp = (a.age ?? 999) - (b.age ?? 999);
                    else if (sortBy === "distance") cmp = (a.distanceKm ?? 999999) - (b.distanceKm ?? 999999);
                    else if (sortBy === "stat" && fStat) {
                        const na = a.attributes?.[fStat] ?? -1;
                        const nb = b.attributes?.[fStat] ?? -1;
                        cmp = Number(na) - Number(nb);
                    }
                    return sortAsc ? cmp : -cmp;
                });

                return rows;
            }, [players, qText, fRole, fTeam, fAreaQuery, fRadiusKm, areaCenter, fStat, fStatMin, sortBy, sortAsc]);

            function handleAddScout(e) {
                e.preventDefault();
                const name = newScoutInput.trim();
                if (!name) return;
                if (!scouts.includes(name)) setScouts(prev => [name, ...prev]);
                setActiveScout(name);
                localStorage.setItem(KEYS.ACTIVE_SCOUT, name);
                setNewScoutInput("");
                setLoginOpen(false);
            }

            return (
                <div>
                    <header className="topbar">
                        <div className="topbar-left">
                            <span className="logo" onClick={() => setView("dashboard")}>
                                Scouting<span>.</span>
                            </span>
                            <button
                                type="button"
                                className="scout-badge"
                                onClick={() => setLoginOpen(true)}
                                title="Cambia osservatore"
                            >
                                <span>👤</span>
                                <span>{activeScout}</span>
                            </button>
                        </div>

                        <div className="topbar-right">
                            <button type="button" className="icon-btn" title="Dashboard" onClick={() => setView("dashboard")}>
                                ⊞
                            </button>
                            <button type="button" className="btn-lime" onClick={startCreateSheet}>
                                <span>+</span> Nuova osservazione
                            </button>
                            <button type="button" className="icon-btn" title="Osservatori" onClick={() => setLoginOpen(true)}>
                                ⚙
                            </button>
                            <button type="button" className="icon-btn" title="Database Supabase" onClick={() => setSbModalOpen(true)}>
                                ⎆
                            </button>
                        </div>
                    </header>

                    {view === "sheet" && (
                        <div className="page-wrap">
                            <button type="button" className="back-link" onClick={() => setView("dashboard")}>
                                ← Dashboard
                            </button>

                            <div className="sheet-header">
                                <div>
                                    <p className="eyebrow">OSSERVAZIONE GIOCATORE</p>
                                    <h1 className="font-display">
                                        {editingId
                                            ? `${form.firstName} ${form.lastName}`.trim() || "Modifica osservazione"
                                            : "Nuova osservazione"}
                                    </h1>
                                </div>
                                <div className="eval-counter">
                                    {evalStats.done} / {evalStats.total} valutazioni
                                </div>
                            </div>

                            <form onSubmit={handleSaveSheet}>
                                <div className="identity-top">
                                    <label className="photo-drop" title="Carica foto giocatore o stemma squadra">
                                        {form.photo ? (
                                            <img src={form.photo} alt="Foto" />
                                        ) : (
                                            <span style={{ fontSize: "1.35rem" }}>📷</span>
                                        )}
                                        <input type="file" accept="image/*" style={{ display: "none" }} onChange={handlePhotoFile} />
                                    </label>

                                    <div className="identity-fields">
                                        <div className="field-col">
                                            <label>Nome</label>
                                            <input
                                                type="text"
                                                className="field-input"
                                                required
                                                value={form.firstName}
                                                onChange={e => setForm({ ...form, firstName: e.target.value })}
                                            />
                                        </div>

                                        <div className="field-col">
                                            <label>Cognome</label>
                                            <input
                                                type="text"
                                                className="field-input"
                                                required
                                                value={form.lastName}
                                                onChange={e => setForm({ ...form, lastName: e.target.value })}
                                            />
                                        </div>

                                        <div className="field-col">
                                            <label>Data di nascita</label>
                                            <input
                                                type="date"
                                                className="field-input"
                                                value={form.birthDate}
                                                onChange={e => setForm({ ...form, birthDate: e.target.value })}
                                            />
                                        </div>

                                        <div className="field-col">
                                            <label>Squadra</label>
                                            <input
                                                type="text"
                                                className="field-input"
                                                value={form.team}
                                                onChange={e => setForm({ ...form, team: e.target.value })}
                                            />
                                        </div>

                                        <div className="field-col">
                                            <label>Luogo in cui gioca <span className="opt">(città, regione o posto)</span></label>
                                            <input
                                                type="text"
                                                className="field-input"
                                                placeholder="Es. Bergamo"
                                                value={form.location}
                                                onChange={e => setForm({ ...form, location: e.target.value })}
                                            />
                                        </div>

                                        <div className="field-col">
                                            <label>Ruolo</label>
                                            <select
                                                className="field-select"
                                                value={form.role}
                                                onChange={e => setForm({ ...form, role: e.target.value })}
                                            >
                                                <option value="Attaccante">Attaccante</option>
                                                <option value="Centrocampista">Centrocampista</option>
                                                <option value="Difensore">Difensore</option>
                                                <option value="Portiere">Portiere</option>
                                            </select>
                                        </div>
                                    </div>

                                    <div className="official-rating-box">
                                        <span className="num" style={{ color: liveOvr !== null ? "#f5c542" : "#7f8f80" }}>
                                            {liveOvr !== null ? liveOvr : "—"}
                                        </span>
                                        <span className="lbl">voto ufficiale</span>
                                    </div>
                                </div>

                                {getRoleCategories(form.role).map(cat => (
                                    <section key={cat.id} className="cat-section">
                                        <div className="cat-head">
                                            <h2>{cat.title}</h2>
                                            <span className="scale-hint">1-20</span>
                                        </div>
                                        <div className="attr-three-col">
                                            {cat.items.map(attr => {
                                                const v = form.attributes[attr];
                                                const isUnknown = v === null || v === undefined || v === "";
                                                return (
                                                    <div key={attr} className="attr-row">
                                                        <span className="attr-label">{attr}</span>
                                                        <div className="attr-controls">
                                                            <input
                                                                type="number"
                                                                min="1"
                                                                max="20"
                                                                className={`attr-num-input ${scoreColorClass(v)}`}
                                                                value={isUnknown ? "" : v}
                                                                onChange={e => handleAttrChange(attr, e.target.value)}
                                                            />
                                                            <button
                                                                type="button"
                                                                className={`q-btn ${isUnknown ? "active" : ""}`}
                                                                title="Non valutato (?)"
                                                                onClick={() => toggleUnknown(attr)}
                                                            >
                                                                ?
                                                            </button>
                                                        </div>
                                                    </div>
                                                );
                                            })}
                                        </div>
                                    </section>
                                ))}

                                <section className="cat-section">
                                    <div className="cat-head">
                                        <h2>Piede</h2>
                                    </div>
                                    <div className="foot-pills">
                                        {["Destro", "Mancino", "Entrambi"].map(foot => (
                                            <button
                                                key={foot}
                                                type="button"
                                                className={`foot-btn ${form.preferredFoot === foot ? "active" : ""}`}
                                                onClick={() => setForm({ ...form, preferredFoot: foot })}
                                            >
                                                {foot}
                                            </button>
                                        ))}
                                    </div>
                                    <div className="field-col">
                                        <label>Abilità piede {form.preferredFoot.toLowerCase()}: {form.footAbility}</label>
                                        <input
                                            type="range"
                                            min="1"
                                            max="10"
                                            className="slider-line"
                                            value={form.footAbility}
                                            onChange={e => setForm({ ...form, footAbility: Number(e.target.value) })}
                                        />
                                    </div>
                                </section>

                                <section className="cat-section" style={{ borderBottom: "none", marginBottom: "0.5rem" }}>
                                    <div className="cat-head">
                                        <h2>Note e allegati</h2>
                                    </div>
                                    <textarea
                                        className="notes-area"
                                        placeholder="Note libere sull'osservazione..."
                                        value={form.notes}
                                        onChange={e => setForm({ ...form, notes: e.target.value })}
                                    />

                                    <div className="media-upload-stack">
                                        <div className="field-col">
                                            <label>📷 Aggiungi foto</label>
                                            <input
                                                type="file"
                                                accept="image/*"
                                                multiple
                                                className="file-box"
                                                onChange={handleExtraPhotos}
                                            />
                                            {form.photos.length > 0 && (
                                                <div className="media-list">
                                                    {form.photos.map(ph => (
                                                        <div key={ph.id} className="media-thumb">
                                                            <img src={ph.src} alt={ph.name} />
                                                            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", gap: "0.3rem" }}>
                                                                <span style={{ overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{ph.name}</span>
                                                                <button
                                                                    type="button"
                                                                    className="btn-danger"
                                                                    style={{ padding: "0.15rem 0.4rem", fontSize: "0.7rem" }}
                                                                    onClick={() => setForm(prev => ({ ...prev, photos: prev.photos.filter(x => x.id !== ph.id) }))}
                                                                >
                                                                    ✕
                                                                </button>
                                                            </div>
                                                        </div>
                                                    ))}
                                                </div>
                                            )}
                                        </div>

                                        <div className="field-col">
                                            <label>🎬 Aggiungi video</label>
                                            <input
                                                type="file"
                                                accept="video/*"
                                                multiple
                                                className="file-box"
                                                onChange={handleExtraVideos}
                                            />
                                            {form.videos.length > 0 && (
                                                <div className="media-list">
                                                    {form.videos.map(vid => (
                                                        <div key={vid.id} className="media-thumb">
                                                            <video src={vid.src} controls />
                                                            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", gap: "0.3rem" }}>
                                                                <span style={{ overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{vid.name}</span>
                                                                <button
                                                                    type="button"
                                                                    className="btn-danger"
                                                                    style={{ padding: "0.15rem 0.4rem", fontSize: "0.7rem" }}
                                                                    onClick={() => setForm(prev => ({ ...prev, videos: prev.videos.filter(x => x.id !== vid.id) }))}
                                                                >
                                                                    ✕
                                                                </button>
                                                            </div>
                                                        </div>
                                                    ))}
                                                </div>
                                            )}
                                        </div>
                                    </div>
                                </section>

                                <div className="sheet-footer">
                                    {editingId && (
                                        <button
                                            type="button"
                                            className="btn-danger"
                                            style={{ marginRight: "auto" }}
                                            onClick={handleDeleteCurrent}
                                        >
                                            Elimina osservazione
                                        </button>
                                    )}
                                    <button type="button" className="btn-ghost" onClick={() => setView("dashboard")}>
                                        Annulla
                                    </button>
                                    <button type="submit" className="btn-lime">
                                        💾 Salva osservazione
                                    </button>
                                </div>
                            </form>

                            <div className="bottom-brand">
                                <span className="font-display" style={{ fontWeight: 800, letterSpacing: "1px" }}>SCOUTING</span>
                                <span>Archivio osservazioni</span>
                            </div>
                        </div>
                    )}

                    {view === "dashboard" && (
                        <div className="page-wrap dash-wide">
                            <div className="dash-top">
                                <div>
                                    <p className="eyebrow">ARCHIVIO GIOCATORI</p>
                                    <h1 className="font-display">Le tue osservazioni ({filteredList.length})</h1>
                                </div>
                                <div style={{ display: "flex", gap: "0.5rem", alignItems: "center", flexWrap: "wrap" }}>
                                    <select
                                        className="field-select"
                                        style={{ width: "auto" }}
                                        value={sortBy}
                                        onChange={e => setSortBy(e.target.value)}
                                    >
                                        <option value="ovr">Ordina: Voto ufficiale</option>
                                        <option value="name">Ordina: Nome / Cognome</option>
                                        <option value="team">Ordina: Squadra</option>
                                        <option value="age">Ordina: Età</option>
                                        <option value="distance">Ordina: Distanza (km)</option>
                                        {fStat && <option value="stat">Ordina: {fStat}</option>}
                                    </select>
                                    <button type="button" className="btn-outline" onClick={() => setSortAsc(prev => !prev)}>
                                        {sortAsc ? "↑" : "↓"}
                                    </button>
                                </div>
                            </div>

                            <div className="filter-card">
                                <div className="filter-grid">
                                    <div className="field-col">
                                        <label>Cerca nome, squadra, luogo</label>
                                        <input
                                            type="text"
                                            className="field-input"
                                            placeholder="Nome, cognome, squadra..."
                                            value={qText}
                                            onChange={e => setQText(e.target.value)}
                                        />
                                    </div>

                                    <div className="field-col">
                                        <label>Ruolo</label>
                                        <select className="field-select" value={fRole} onChange={e => setFRole(e.target.value)}>
                                            <option value="">Tutti i ruoli</option>
                                            <option value="Attaccante">Attaccante</option>
                                            <option value="Centrocampista">Centrocampista</option>
                                            <option value="Difensore">Difensore</option>
                                            <option value="Portiere">Portiere</option>
                                        </select>
                                    </div>

                                    <div className="field-col">
                                        <label>Squadra</label>
                                        <select className="field-select" value={fTeam} onChange={e => setFTeam(e.target.value)}>
                                            <option value="">Tutte le squadre</option>
                                            {teamsList.map(t => <option key={t} value={t}>{t}</option>)}
                                        </select>
                                    </div>

                                    <div className="field-col">
                                        <label>Città, posto o regione</label>
                                        <input
                                            type="text"
                                            className="field-input"
                                            placeholder="Es. Bergamo o Lombardia"
                                            value={fAreaQuery}
                                            onChange={e => setFAreaQuery(e.target.value)}
                                        />
                                    </div>

                                    <div className="field-col">
                                        <label>Raggio area (km)</label>
                                        <input
                                            type="number"
                                            min="1"
                                            max="2000"
                                            className="field-input"
                                            placeholder="Es. 25"
                                            value={fRadiusKm}
                                            onChange={e => setFRadiusKm(e.target.value)}
                                        />
                                    </div>

                                    <div className="field-col">
                                        <label>Filtra attributo (1-20)</label>
                                        <select className="field-select" value={fStat} onChange={e => setFStat(e.target.value)}>
                                            <option value="">Tutti gli attributi</option>
                                            {allAttrNames.map(a => <option key={a} value={a}>{a}</option>)}
                                        </select>
                                    </div>

                                    {fStat && (
                                        <div className="field-col">
                                            <label>Minimo {fStat}</label>
                                            <select className="field-select" value={fStatMin} onChange={e => setFStatMin(Number(e.target.value))}>
                                                {Array.from({ length: 20 }, (_, i) => i + 1).map(n => (
                                                    <option key={n} value={n}>{n} / 20</option>
                                                ))}
                                            </select>
                                        </div>
                                    )}
                                </div>
                            </div>

                            <div className="players-grid">
                                {filteredList.map(p => {
                                    const age = p.age;
                                    const statVal = fStat ? p.attributes?.[fStat] : null;
                                    return (
                                        <div key={p.id} className="p-card" onClick={() => startEditSheet(p)}>
                                            <div className="p-card-left">
                                                <div className="p-crest">
                                                    <img src={p.photo || fallbackCrest(p.team)} alt={p.firstName} />
                                                </div>
                                                <div style={{ minWidth: 0 }}>
                                                    <div style={{ fontWeight: 700, fontSize: "1.05rem" }}>
                                                        {p.firstName} {p.lastName}
                                                    </div>
                                                    <div style={{ fontSize: "0.83rem", color: "var(--muted)" }}>
                                                        {p.team || "Senza squadra"} · {p.role}
                                                        {p.location ? ` · ${p.location}` : ""}
                                                    </div>
                                                    <div style={{ fontSize: "0.77rem", color: "var(--muted)", marginTop: "0.2rem" }}>
                                                        {age !== null ? `${age} anni` : "Età N/D"} · Piede {p.preferredFoot} ({p.footAbility}/10)
                                                        {p.distanceKm !== null ? ` · ~${Math.round(p.distanceKm)} km` : ""}
                                                    </div>
                                                    {fStat && (
                                                        <div style={{ fontSize: "0.78rem", marginTop: "0.2rem" }}>
                                                            {fStat}:{" "}
                                                            <strong className={scoreColorClass(statVal)}>
                                                                {statVal === null || statVal === undefined ? "?" : `${statVal}/20`}
                                                            </strong>
                                                        </div>
                                                    )}
                                                </div>
                                            </div>
                                            <div
                                                className="ovr-pill"
                                                style={{
                                                    background: p.ovr !== null ? "#f5c542" : "#152016",
                                                    color: p.ovr !== null ? "#141414" : "#7f8f80",
                                                    border: "1px solid var(--border)"
                                                }}
                                            >
                                                {p.ovr !== null ? p.ovr : "—"}
                                            </div>
                                        </div>
                                    );
                                })}
                            </div>
                        </div>
                    )}

                    {loginOpen && (
                        <div className="modal-bg" onClick={() => setLoginOpen(false)}>
                            <div className="panel-box" onClick={e => e.stopPropagation()}>
                                <p className="eyebrow">OSSERVATORI</p>
                                <h2 className="font-display" style={{ fontSize: "1.8rem", marginBottom: "1rem" }}>Seleziona o aggiungi osservatore</h2>
                                <div style={{ display: "flex", flexWrap: "wrap", gap: "0.45rem", marginBottom: "1rem" }}>
                                    {scouts.map(s => (
                                        <button
                                            key={s}
                                            type="button"
                                            className={s === activeScout ? "btn-lime" : "btn-outline"}
                                            onClick={() => {
                                                setActiveScout(s);
                                                localStorage.setItem(KEYS.ACTIVE_SCOUT, s);
                                                setLoginOpen(false);
                                            }}
                                        >
                                            {s}
                                        </button>
                                    ))}
                                </div>
                                <form onSubmit={handleAddScout} style={{ display: "flex", gap: "0.5rem" }}>
                                    <input
                                        type="text"
                                        className="field-input"
                                        placeholder="Nuovo osservatore..."
                                        value={newScoutInput}
                                        onChange={e => setNewScoutInput(e.target.value)}
                                    />
                                    <button type="submit" className="btn-lime">Aggiungi</button>
                                </form>
                            </div>
                        </div>
                    )}

                    {sbModalOpen && (
                        <div className="modal-bg" onClick={() => setSbModalOpen(false)}>
                            <div className="panel-box" onClick={e => e.stopPropagation()}>
                                <p className="eyebrow">DATABASE</p>
                                <h2 className="font-display" style={{ fontSize: "1.8rem", marginBottom: "0.75rem" }}>Supabase</h2>
                                <p style={{ fontSize: "0.82rem", color: "var(--muted)", marginBottom: "1rem" }}>
                                    Tabella richiesta: <code>scouting_players</code> con colonne <code>id</code> (text pk), <code>scout_name</code> (text), <code>payload</code> (jsonb), <code>updated_at</code> (timestamptz).
                                </p>
                                <div className="field-col" style={{ marginBottom: "0.75rem" }}>
                                    <label>Project URL</label>
                                    <input
                                        type="text"
                                        className="field-input"
                                        value={sbConfig.url}
                                        onChange={e => setSbConfig({ ...sbConfig, url: e.target.value.trim() })}
                                    />
                                </div>
                                <div className="field-col" style={{ marginBottom: "1rem" }}>
                                    <label>Anon Key</label>
                                    <input
                                        type="text"
                                        className="field-input"
                                        value={sbConfig.key}
                                        onChange={e => setSbConfig({ ...sbConfig, key: e.target.value.trim() })}
                                    />
                                </div>
                                <div style={{ display: "flex", justifyContent: "flex-end", gap: "0.5rem" }}>
                                    <button type="button" className="btn-ghost" onClick={() => setSbModalOpen(false)}>Chiudi</button>
                                    <button type="button" className="btn-lime" onClick={() => { syncSupabaseFetch(); setSbModalOpen(false); }}>
                                        Sincronizza
                                    </button>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById("root"));
        root.render(<App />);
    </script>
</body>
</html>
