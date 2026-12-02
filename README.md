<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Scouting. — Piattaforma Osservatori Calcistici</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        :root {
            --bg-main: #09110a;
            --bg-surface: #111c12;
            --bg-card: #131f14;
            --bg-input: #0c150d;
            --border: #233324;
            --border-hover: #3c573e;
            --lime: #e2f538;
            --lime-hover: #d4e825;
            --gold: #f5c542;
            --text: #ffffff;
            --muted: #8f9e90;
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
            letter-spacing: -0.4px;
        }

        /* Topbar */
        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
            padding: 0.9rem 3%;
            border-bottom: 1px solid var(--border);
            background: rgba(9, 17, 10, 0.95);
            position: sticky;
            top: 0;
            z-index: 60;
        }

        .topbar-left, .topbar-right {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 0.85rem;
        }

        .logo {
            font-family: 'Barlow Condensed', sans-serif;
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--text);
            text-decoration: none;
            cursor: pointer;
        }

        .logo span {
            color: var(--lime);
        }

        .scout-pill {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            background: var(--bg-surface);
            border: 1px solid var(--border);
            padding: 0.38rem 0.75rem;
            border-radius: 999px;
            font-size: 0.84rem;
            color: var(--muted);
        }

        .scout-pill strong {
            color: var(--text);
        }

        .db-badge {
            font-size: 0.74rem;
            padding: 0.25rem 0.6rem;
            border-radius: 6px;
            border: 1px solid var(--border);
            background: var(--bg-input);
            color: var(--muted);
        }

        .db-badge.connected {
            border-color: rgba(34, 197, 94, 0.45);
            color: #4ade80;
        }

        /* Buttons & Inputs */
        button, input, select, textarea {
            font-family: 'Inter', sans-serif;
        }

        .btn {
            border: 1px solid var(--border);
            background: var(--bg-surface);
            color: var(--text);
            padding: 0.58rem 1rem;
            border-radius: 8px;
            font-size: 0.86rem;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            transition: all 0.15s ease;
        }

        .btn:hover {
            border-color: var(--border-hover);
            background: #172618;
        }

        .btn-lime {
            background: var(--lime);
            color: #09110a;
            border-color: var(--lime);
        }

        .btn-lime:hover {
            background: var(--lime-hover);
            border-color: var(--lime-hover);
        }

        .btn-danger {
            background: rgba(239, 68, 68, 0.14);
            color: #f87171;
            border-color: rgba(239, 68, 68, 0.35);
        }

        .btn-danger:hover {
            background: rgba(239
