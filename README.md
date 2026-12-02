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

        /* Top Identity Block (come screenshot) */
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

        /* Category Sections (stile screenshot: titolo a sx, 1-20 a dx, 3 colonne) */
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

        /* Piede & Note */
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
            margin-bottom: 1rem;
        }

        .notes-area:focus {
            border-color: var(--lime);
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

        .p-crest img
