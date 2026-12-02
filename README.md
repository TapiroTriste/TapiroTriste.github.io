# TapiroTriste.github.io
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Il Mio Sito Web</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="navbar">
        <div class="logo">MioSito</div>
        <nav id="nav-menu">
            <a href="#home">Home</a>
            <a href="#servizi">Servizi</a>
            <a href="#contatti">Contatti</a>
        </nav>
        <div class="nav-actions">
            <button id="theme-toggle" aria-label="Cambia tema">🌙</button>
            <button id="menu-btn" class="hamburger" aria-label="Apri menu">☰</button>
        </div>
    </header>

    <section id="home" class="hero">
        <h1>Benvenuto nel mio spazio web</h1>
        <p>Un sito veloce, moderno e ospitato gratuitamente su GitHub Pages.</p>
        <a href="#servizi" class="btn">Scopri di più</a>
    </section>

    <section id="servizi" class="container">
        <h2>Cosa faccio</h2>
        <div class="grid">
            <div class="card">
                <h3>Progetto 1</h3>
                <p>Descrizione breve del primo elemento, servizio o articolo del tuo sito.</p>
            </div>
            <div class="card">
                <h3>Progetto 2</h3>
                <p>Descrizione breve del secondo elemento, personalizzabile a piacere.</p>
            </div>
            <div class="card">
                <h3>Progetto 3</h3>
                <p>Descrizione breve del terzo elemento, pronto per essere aggiornato.</p>
            </div>
        </div>
    </section>

    <section id="contatti" class="container">
        <h2>Contattami</h2>
        <form id="contact-form">
            <input type="text" id="nome" placeholder="Il tuo nome" required>
            <input type="email" id="email" placeholder="La tua email" required>
            <textarea id="messaggio" rows="4" placeholder="Scrivi qui il tuo messaggio..." required></textarea>
            <button type="submit" class="btn">Invia Messaggio</button>
        </form>
        <p id="form-feedback" class="feedback"></p>
    </section>

    <footer>
        <p>© 2026 Il Mio Sito. Tutti i diritti riservati.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>

:root {
    --bg: #ffffff;
    --bg-alt: #f4f6f8;
    --text: #1a1a1a;
    --primary: #2563eb;
    --primary-hover: #1d4ed8;
    --card-bg: #ffffff;
    --border: #e5e7eb;
}

body.dark-mode {
    --bg: #0f172a;
    --bg-alt: #1e293b;
    --text: #f8fafc;
    --primary: #3b82f6;
    --primary-hover: #60a5fa;
    --card-bg: #1e293b;
    --border: #334155;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: system-ui, -apple-system, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background-color: var(--bg);
    color: var(--text);
    line-height: 1.6;
    transition: background-color 0.3s, color 0.3s;
}

/* Navbar */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 5%;
    background: var(--bg);
    border-bottom: 1px solid var(--border);
    position: sticky;
    top: 0;
    z-index: 100;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--primary);
}

nav a {
    margin: 0 1rem;
    text-decoration: none;
    color: var(--text);
    font-weight: 500;
}

nav a:hover {
    color: var(--primary);
}

.nav-actions button {
    background: none;
    border: 1px solid var(--border);
    color: var(--text);
    padding: 0.4rem 0.7rem;
    border-radius: 6px;
    cursor: pointer;
    font-size: 1rem;
}

.hamburger {
    display: none;
}

/* Hero */
.hero {
    text-align: center;
    padding: 6rem 5%;
    background: var(--bg-alt);
}

.hero h1 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
}

.hero p {
    max-width: 600px;
    margin: 0 auto 2rem;
    opacity: 0.85;
}

.btn {
    display: inline-block;
    background: var(--primary);
    color: #ffffff;
    padding: 0.75rem 1.5rem;
    border-radius: 8px;
    text-decoration: none;
    border: none;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
}

.btn:hover {
    background: var(--primary-hover);
}

/* Sezioni & Card */
.container {
    padding: 4rem 5%;
    max-width: 1100px;
    margin: 0 auto;
}

.container h2 {
    text-align: center;
    margin-bottom: 2.5rem;
    font-size: 2rem;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
}

.card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    padding: 1.5rem;
    border-radius: 10px;
    transition: transform 0.2s;
}

.card:hover {
    transform: translateY(-4px);
}

.card h3 {
    margin-bottom: 0.5rem;
    color: var(--primary);
}

/* Form */
form {
    max-width: 500px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

input, textarea {
    padding: 0.8rem;
    border: 1px solid var(--border);
    border-radius: 6px;
    background: var(--bg);
    color: var(--text);
    font-size: 1rem;
}

.feedback {
    text-align: center;
    margin-top: 1rem;
    font-weight: 600;
    color: var(--primary);
}

footer {
    text-align: center;
    padding: 2rem;
    border-top: 1px solid var(--border);
    font-size: 0.9rem;
    opacity: 0.8;
}

/* Mobile */
@media (max-width: 768px) {
    nav {
        display: none;
        flex-direction: column;
        position: absolute;
        top: 65px;
        left: 0;
        width: 100%;
        background: var(--bg);
        border-bottom: 1px solid var(--border);
        padding: 1rem 0;
        text-align: center;
    }
    nav.active {
        display: flex;
    }
    nav a {
        margin: 0.5rem 0;
    }
    .hamburger {
        display: inline-block;
        margin-left: 0.5rem;
    }
}

// 1. Cambio tema Chiaro / Scuro con salvataggio nel browser
const themeToggle = document.getElementById('theme-toggle');
const body = document.body;

if (localStorage.getItem('theme') === 'dark') {
    body.classList.add('dark-mode');
    themeToggle.textContent = '☀️';
}

themeToggle.addEventListener('click', () => {
    body.classList.toggle('dark-mode');
    const isDark = body.classList.contains('dark-mode');
    themeToggle.textContent = isDark ? '☀️' : '🌙';
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
});

// 2. Menu mobile (Hamburger)
const menuBtn = document.getElementById('menu-btn');
const navMenu = document.getElementById('nav-menu');

menuBtn.addEventListener('click', () => {
    navMenu.classList.toggle('active');
});

// Chiudi menu mobile quando si clicca un link
navMenu.querySelectorAll('a').forEach(link => {
    link.addEventListener('click', () => navMenu.classList.remove('active'));
});

// 3. Gestione invio modulo di contatto (simulazione lato client)
const contactForm = document.getElementById('contact-form');
const feedback = document.getElementById('form-feedback');

contactForm.addEventListener('submit', (e) => {
    e.preventDefault();
    const nome = document.getElementById('nome').value;
    feedback.textContent = `Grazie ${nome}! Il tuo messaggio è stato ricevuto.`;
    contactForm.reset();
});
