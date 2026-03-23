# index.html
Página web profesional para Barber Frank en Tepexpan con servicios, precios y contacto.
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Barber Frank – Tepexpan</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --black: #0a0a0a;
    --cream: #f5f0e8;
    --gold: #c9a84c;
    --gold-light: #e8c97a;
    --dark: #141414;
    --mid: #1e1e1e;
    --text-muted: #888;
    --border: rgba(201,168,76,0.2);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--black);
    color: var(--cream);
    font-family: 'DM Sans', sans-serif;
    font-weight: 300;
    overflow-x: hidden;
  }

  /* ── CURSOR ── */
  body { cursor: none; }
  .cursor {
    position: fixed;
    width: 10px; height: 10px;
    background: var(--gold);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%,-50%);
    transition: width .2s, height .2s, background .2s;
  }
  .cursor.big {
    width: 36px; height: 36px;
    background: transparent;
    border: 1.5px solid var(--gold);
  }

  /* ── NOISE OVERLAY ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 1000;
    opacity: .5;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    z-index: 500;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 24px 60px;
    background: linear-gradient(to bottom, rgba(10,10,10,.95), transparent);
  }

  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    letter-spacing: 4px;
    color: var(--gold);
    text-decoration: none;
  }

  .nav-links {
    display: flex; gap: 40px; list-style: none;
  }

  .nav-links a {
    color: var(--cream);
    text-decoration: none;
    font-size: .78rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    opacity: .7;
    transition: opacity .3s, color .3s;
  }

  .nav-links a:hover { opacity: 1; color: var(--gold); }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 160px 80px 80px 80px;
    position: relative;
    z-index: 2;
  }

  .hero-tag {
    font-size: .7rem;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 24px;
    display: flex; align-items: center; gap: 14px;
  }

  .hero-tag::before {
    content: '';
    display: block;
    width: 40px; height: 1px;
    background: var(--gold);
  }

  .hero-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(5rem, 10vw, 9rem);
    line-height: .92;
    letter-spacing: 2px;
    margin-bottom: 32px;
  }

  .hero-title span {
    color: var(--gold);
    display: block;
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: clamp(2.5rem, 5vw, 4.5rem);
    font-weight: 400;
    letter-spacing: 0;
  }

  .hero-desc {
    color: var(--text-muted);
    font-size: 1rem;
    line-height: 1.8;
    max-width: 380px;
    margin-bottom: 48px;
  }

  .hero-cta {
    display: inline-flex;
    align-items: center;
    gap: 16px;
    background: var(--gold);
    color: var(--black);
    font-size: .75rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    font-weight: 500;
    padding: 18px 36px;
    text-decoration: none;
    transition: background .3s;
    font-family: 'DM Sans', sans-serif;
  }

  .hero-cta:hover { background: var(--gold-light); }

  .hero-cta svg { transition: transform .3s; }
  .hero-cta:hover svg { transform: translateX(6px); }

  .hero-right {
    position: relative;
    overflow: hidden;
  }

  .hero-right::before {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(to right, var(--black) 0%, transparent 40%);
    z-index: 1;
  }

  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse at 60% 40%, rgba(201,168,76,.12) 0%, transparent 60%),
      linear-gradient(135deg, #1a1400 0%, #0a0a0a 100%);
  }

  .hero-img {
    position: absolute; inset: 0;
    width: 100%; height: 100%;
    object-fit: cover;
    opacity: .35;
    filter: grayscale(30%);
  }

  .hero-scissors {
    position: absolute;
    right: -20px; top: 50%;
    transform: translateY(-50%);
    font-size: 22rem;
    opacity: .04;
    z-index: 0;
    line-height: 1;
  }

  .hero-illustration {
    position: absolute;
    inset: 0; z-index: 0;
    display: flex; align-items: center; justify-content: center;
  }

  .barber-pole-wrap {
    position: absolute;
    right: 80px; top: 50%;
    transform: translateY(-50%);
    z-index: 2;
  }

  .barber-pole {
    width: 60px; height: 260px;
    border-radius: 30px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 0 60px rgba(201,168,76,.2);
  }

  .barber-pole-inner {
    width: 100%; height: 100%;
    background: repeating-linear-gradient(
      -45deg,
      #fff 0px, #fff 12px,
      #c41e3a 12px, #c41e3a 24px,
      #c9a84c 24px, #c9a84c 36px,
      #c41e3a 36px, #c41e3a 48px,
      #fff 48px, #fff 60px
    );
    animation: spin 4s linear infinite;
    background-size: 100% 80px;
  }

  @keyframes spin {
    from { background-position: 0 0; }
    to { background-position: 0 80px; }
  }

  /* rating badge */
  .rating-badge {
    position: absolute;
    bottom: 80px; right: 80px;
    background: var(--mid);
    border: 1px solid var(--border);
    padding: 20px 28px;
    z-index: 3;
    animation: float 3s ease-in-out infinite;
  }

  @keyframes float {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-8px); }
  }

  .rating-badge .stars { color: var(--gold); font-size: 1rem; letter-spacing: 2px; }
  .rating-badge .score {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 3rem;
    line-height: 1;
    color: var(--gold);
  }
  .rating-badge .count {
    font-size: .7rem;
    letter-spacing: 2px;
    color: var(--text-muted);
    text-transform: uppercase;
  }

  /* ── DIVIDER ── */
  .divider {
    height: 1px;
    background: linear-gradient(to right, transparent, var(--gold), transparent);
    margin: 0 60px;
    opacity: .3;
  }

  /* ── ABOUT ── */
  .about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0;
    padding: 120px 80px;
  }

  .about-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 12rem;
    color: var(--mid);
    line-height: 1;
    position: absolute;
    top: -40px; left: -20px;
    pointer-events: none;
  }

  .about-left { position: relative; padding-right: 80px; }

  .section-label {
    font-size: .68rem;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 24px;
    display: flex; align-items: center; gap: 14px;
  }

  .section-label::before {
    content: '';
    width: 30px; height: 1px;
    background: var(--gold);
  }

  .about-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2.2rem, 4vw, 3.5rem);
    line-height: 1.2;
    margin-bottom: 28px;
  }

  .about-title em { font-style: italic; color: var(--gold); }

  .about-text {
    color: var(--text-muted);
    line-height: 1.9;
    margin-bottom: 20px;
    font-size: .95rem;
  }

  .about-right {
    display: flex;
    flex-direction: column;
    gap: 32px;
    padding-left: 40px;
    border-left: 1px solid var(--border);
  }

  .stat {
    padding-bottom: 32px;
    border-bottom: 1px solid var(--border);
  }

  .stat:last-child { border-bottom: none; padding-bottom: 0; }

  .stat-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 4rem;
    color: var(--gold);
    line-height: 1;
  }

  .stat-label {
    font-size: .72rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-top: 4px;
  }

  /* ── SERVICES ── */
  .services {
    padding: 80px;
    background: var(--dark);
    position: relative;
    overflow: hidden;
  }

  .services::before {
    content: 'SERVICIOS';
    position: absolute;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 18rem;
    color: rgba(201,168,76,.03);
    top: 50%; left: 50%;
    transform: translate(-50%,-50%);
    white-space: nowrap;
    pointer-events: none;
  }

  .services-header {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    margin-bottom: 64px;
  }

  .services-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 6vw, 5rem);
    letter-spacing: 3px;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
  }

  .service-card {
    background: var(--black);
    padding: 48px 40px;
    position: relative;
    overflow: hidden;
    transition: background .4s;
    cursor: default;
  }

  .service-card::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0;
    height: 2px;
    width: 0;
    background: var(--gold);
    transition: width .4s ease;
  }

  .service-card:hover { background: var(--mid); }
  .service-card:hover::after { width: 100%; }

  .service-icon {
    font-size: 2rem;
    margin-bottom: 20px;
    display: block;
  }

  .service-name {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    margin-bottom: 12px;
  }

  .service-desc {
    color: var(--text-muted);
    font-size: .85rem;
    line-height: 1.7;
  }

  .service-img {
    width: 100%; height: 160px;
    object-fit: cover;
    margin-bottom: 24px;
    filter: grayscale(20%) brightness(.8);
    transition: filter .4s;
  }
  .service-card:hover .service-img {
    filter: grayscale(0%) brightness(1);
  }
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    color: var(--gold);
    letter-spacing: 1px;
  }

  /* ── REVIEWS ── */
  .reviews {
    padding: 120px 80px;
  }

  .reviews-header {
    text-align: center;
    margin-bottom: 80px;
  }

  .reviews-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 6vw, 5.5rem);
    letter-spacing: 3px;
  }

  .reviews-subtitle {
    color: var(--text-muted);
    font-size: .85rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-top: 12px;
  }

  .reviews-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
    max-width: 1000px;
    margin: 0 auto;
  }

  .review-card {
    background: var(--dark);
    border: 1px solid var(--border);
    padding: 40px;
    position: relative;
    transition: border-color .3s;
  }

  .review-card:hover { border-color: var(--gold); }

  .review-quote {
    position: absolute;
    top: 24px; left: 36px;
    font-family: 'Playfair Display', serif;
    font-size: 5rem;
    color: var(--gold);
    opacity: .15;
    line-height: 1;
    pointer-events: none;
  }

  .review-stars { color: var(--gold); font-size: .9rem; margin-bottom: 20px; }

  .review-text {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-size: 1.05rem;
    line-height: 1.7;
    margin-bottom: 28px;
    color: rgba(245,240,232,.85);
  }

  .reviewer {
    display: flex; align-items: center; gap: 14px;
  }

  .reviewer-avatar {
    width: 40px; height: 40px;
    border-radius: 50%;
    background: var(--gold);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.1rem;
    color: var(--black);
    flex-shrink: 0;
  }

  .reviewer-name {
    font-weight: 500;
    font-size: .88rem;
  }

  .reviewer-meta {
    font-size: .72rem;
    color: var(--text-muted);
    letter-spacing: 1px;
    margin-top: 2px;
  }

  /* ── LOCATION ── */
  .location {
    background: var(--dark);
    padding: 120px 80px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }

  .location-info { }

  .location-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 5vw, 4.5rem);
    letter-spacing: 2px;
    margin-bottom: 40px;
    line-height: 1.1;
  }

  .location-item {
    display: flex;
    gap: 20px;
    margin-bottom: 28px;
    align-items: flex-start;
  }

  .location-icon {
    width: 40px; height: 40px;
    border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    font-size: 1rem;
    color: var(--gold);
  }

  .location-label {
    font-size: .68rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 4px;
  }

  .location-value {
    font-size: .92rem;
    line-height: 1.6;
    color: rgba(245,240,232,.8);
  }

  .status-dot {
    display: inline-block;
    width: 8px; height: 8px;
    border-radius: 50%;
    background: #4ade80;
    margin-right: 8px;
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%,100% { opacity: 1; }
    50% { opacity: .4; }
  }

  .map-placeholder {
    background: var(--mid);
    border: 1px solid var(--border);
    height: 360px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
    text-decoration: none;
    transition: border-color .3s;
    position: relative;
    overflow: hidden;
  }

  .map-placeholder::before {
    content: '';
    position: absolute; inset: 0;
    background: radial-gradient(ellipse at 50% 50%, rgba(201,168,76,.06), transparent 70%);
  }

  .map-placeholder:hover { border-color: var(--gold); }

  .map-pin { font-size: 3rem; }
  .map-label {
    font-size: .72rem;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--text-muted);
  }
  .map-action {
    background: var(--gold);
    color: var(--black);
    padding: 12px 28px;
    font-size: .72rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    font-weight: 500;
    margin-top: 8px;
    transition: background .3s;
  }
  .map-placeholder:hover .map-action { background: var(--gold-light); }

  /* ── FOOTER ── */
  footer {
    padding: 60px 80px;
    border-top: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .footer-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.5rem;
    color: var(--gold);
    letter-spacing: 4px;
  }

  .footer-copy {
    font-size: .72rem;
    color: var(--text-muted);
    letter-spacing: 2px;
  }

  .footer-tagline {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    color: var(--text-muted);
    font-size: .9rem;
  }

  /* ── ANIMATIONS ── */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity .8s ease, transform .8s ease;
  }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  /* ── GALLERY ── */
  .gallery {
    padding: 80px;
    background: var(--black);
  }

  .gallery-header {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    margin-bottom: 48px;
  }

  .gallery-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 6vw, 5rem);
    letter-spacing: 3px;
    line-height: 1;
  }

  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: 260px 260px;
    gap: 6px;
  }

  .gallery-item {
    overflow: hidden;
    position: relative;
    cursor: pointer;
  }

  .gallery-item:first-child {
    grid-column: span 2;
    grid-row: span 2;
  }

  .gallery-item img {
    width: 100%; height: 100%;
    object-fit: cover;
    filter: grayscale(20%) brightness(.85);
    transition: transform .6s ease, filter .6s ease;
  }

  .gallery-item:hover img {
    transform: scale(1.06);
    filter: grayscale(0%) brightness(1);
  }

  .gallery-item-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(10,10,10,.7) 0%, transparent 50%);
    opacity: 0;
    transition: opacity .4s;
    display: flex;
    align-items: flex-end;
    padding: 20px;
  }

  .gallery-item:hover .gallery-item-overlay { opacity: 1; }

  .gallery-item-label {
    font-size: .7rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--gold);
  }

  .gallery-item .gold-border {
    position: absolute; inset: 0;
    border: 2px solid var(--gold);
    opacity: 0;
    transition: opacity .4s;
    pointer-events: none;
  }
  .gallery-item:hover .gold-border { opacity: .5; }

  @media (max-width: 900px) {
    .gallery { padding: 40px 28px; }
    .gallery-grid {
      grid-template-columns: 1fr 1fr;
      grid-template-rows: auto;
    }
    .gallery-item:first-child { grid-column: span 2; grid-row: span 1; height: 220px; }
    .gallery-item { height: 160px; }
  }

  /* ── RESPONSIVE (services) ── */
  @media (max-width: 900px) {
    nav { padding: 20px 28px; }
    .nav-links { display: none; }
    .hero { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .hero-left { padding: 120px 28px 60px; }
    .about { grid-template-columns: 1fr; padding: 60px 28px; }
    .about-right { padding-left: 0; border-left: none; border-top: 1px solid var(--border); padding-top: 40px; }
    .services { padding: 60px 28px; }
    .services-grid { grid-template-columns: 1fr; }
    .reviews { padding: 60px 28px; }
    .reviews-grid { grid-template-columns: 1fr; }
    .location { grid-template-columns: 1fr; padding: 60px 28px; gap: 40px; }
    footer { flex-direction: column; gap: 20px; text-align: center; padding: 40px 28px; }
  }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#">FRANK</a>
  <ul class="nav-links">
    <li><a href="#about">Nosotros</a></li>
    <li><a href="#services">Servicios</a></li>
    <li><a href="#galeria">Galería</a></li>
    <li><a href="#reviews">Opiniones</a></li>
    <li><a href="#location">Ubicación</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left reveal">
    <p class="hero-tag">Tepexpan, Estado de México</p>
    <h1 class="hero-title">
      BARBER<br>
      <span>Frank</span>
    </h1>
    <p class="hero-desc">Arte, precisión y estilo en cada corte. La barbería que toda la colonia recomienda, ahora con horario que se adapta a ti.</p>
    <a href="#location" class="hero-cta">
      Visítanos hoy
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
        <path d="M3 8h10M9 4l4 4-4 4" stroke="#0a0a0a" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </a>
  </div>

  <div class="hero-right">
    <div class="hero-bg"></div>
    <img class="hero-img" src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1?w=900&q=80" alt="Barbero profesional" loading="eager">
    <div class="hero-scissors">✂</div>
    <div class="barber-pole-wrap">
      <div class="barber-pole"><div class="barber-pole-inner"></div></div>
    </div>
    <div class="rating-badge reveal">
      <div class="stars">★★★★★</div>
      <div class="score">5.0</div>
      <div class="count">28 opiniones</div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ABOUT -->
<section class="about" id="about">
  <div class="about-left reveal">
    <p class="section-label">Acerca de nosotros</p>
    <h2 class="about-title">El arte del<br><em>corte perfecto</em></h2>
    <p class="about-text">En Barber Frank nos apasiona la barbería como oficio y como arte. Frank y su equipo no solo cortan cabello — crean estilos que definen personalidades, siempre a la moda y con la actitud que mereces.
