# EnergizeSalem
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Energize Salem – Power Solutions for Salem City</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,300&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --black: #0a0a0c;
    --dark: #111116;
    --card: #16161e;
    --border: rgba(255,255,255,0.08);
    --yellow: #f5c518;
    --yellow-dim: #c09a10;
    --orange: #ff7a1a;
    --white: #f4f2ee;
    --muted: #888890;
    --green: #2ddc72;
    --blue: #2a8fff;
    --radius: 16px;
    --font-display: 'Bebas Neue', sans-serif;
    --font-body: 'DM Sans', sans-serif;
    --font-mono: 'Space Mono', monospace;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--black);
    color: var(--white);
    font-family: var(--font-body);
    font-size: 16px;
    line-height: 1.6;
    overflow-x: hidden;
  }

  /* ── NOISE TEXTURE OVERLAY ── */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 0;
    opacity: 0.5;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 6%;
    height: 72px;
    background: rgba(10,10,12,0.82);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--border);
  }

  .nav-logo {
    display: flex;
    align-items: center;
    gap: 10px;
    text-decoration: none;
  }

  .logo-bolt {
    width: 36px;
    height: 36px;
    background: var(--yellow);
    clip-path: polygon(60% 0%, 100% 0%, 40% 50%, 80% 50%, 0% 100%, 30% 55%, 0% 55%);
  }

  .logo-text {
    font-family: var(--font-display);
    font-size: 1.7rem;
    letter-spacing: 0.04em;
    color: var(--white);
    line-height: 1;
  }

  .logo-text span { color: var(--yellow); }

  .nav-links {
    display: flex;
    gap: 32px;
    list-style: none;
  }

  .nav-links a {
    text-decoration: none;
    color: var(--muted);
    font-size: 0.88rem;
    font-weight: 500;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--yellow); }

  .nav-cta {
    background: var(--yellow);
    color: var(--black) !important;
    padding: 8px 20px;
    border-radius: 8px;
    font-weight: 600 !important;
    transition: background 0.2s !important;
  }

  .nav-cta:hover { background: #ffd740 !important; color: var(--black) !important; }

  /* ── HERO ── */
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 120px 6% 80px;
    overflow: hidden;
  }

  .hero-grid-bg {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(245,197,24,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(245,197,24,0.04) 1px, transparent 1px);
    background-size: 48px 48px;
    pointer-events: none;
  }

  .hero-glow {
    position: absolute;
    top: -20%;
    right: -10%;
    width: 700px;
    height: 700px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(245,197,24,0.12) 0%, transparent 70%);
    pointer-events: none;
  }

  .hero-glow2 {
    position: absolute;
    bottom: -20%;
    left: -10%;
    width: 500px;
    height: 500px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(255,122,26,0.10) 0%, transparent 70%);
    pointer-events: none;
  }

  .hero-tag {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(245,197,24,0.1);
    border: 1px solid rgba(245,197,24,0.25);
    color: var(--yellow);
    font-size: 0.78rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 100px;
    width: fit-content;
    margin-bottom: 28px;
    animation: fadeUp 0.6s ease both;
  }

  .pulse-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--yellow);
    animation: pulse 1.5s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.7); }
  }

  .hero h1 {
    font-family: var(--font-display);
    font-size: clamp(4rem, 9vw, 9rem);
    line-height: 0.9;
    letter-spacing: 0.01em;
    margin-bottom: 28px;
    animation: fadeUp 0.6s 0.1s ease both;
    max-width: 900px;
  }

  .hero h1 .accent { color: var(--yellow); }
  .hero h1 .stroke {
    -webkit-text-stroke: 2px var(--yellow);
    color: transparent;
  }

  .hero-desc {
    font-size: 1.15rem;
    color: var(--muted);
    max-width: 520px;
    margin-bottom: 44px;
    line-height: 1.7;
    animation: fadeUp 0.6s 0.2s ease both;
  }

  .hero-actions {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
    animation: fadeUp 0.6s 0.3s ease both;
  }

  .btn-primary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--yellow);
    color: var(--black);
    padding: 14px 32px;
    border-radius: 10px;
    font-weight: 700;
    font-size: 0.95rem;
    text-decoration: none;
    transition: transform 0.18s, box-shadow 0.18s;
    letter-spacing: 0.02em;
  }

  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 32px rgba(245,197,24,0.35);
  }

  .btn-secondary {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: transparent;
    color: var(--white);
    padding: 14px 32px;
    border-radius: 10px;
    font-weight: 500;
    font-size: 0.95rem;
    text-decoration: none;
    border: 1px solid var(--border);
    transition: border-color 0.2s, background 0.2s;
  }

  .btn-secondary:hover {
    border-color: rgba(255,255,255,0.2);
    background: rgba(255,255,255,0.04);
  }

  .hero-stats {
    display: flex;
    gap: 48px;
    margin-top: 72px;
    padding-top: 40px;
    border-top: 1px solid var(--border);
    animation: fadeUp 0.6s 0.4s ease both;
  }

  .stat-num {
    font-family: var(--font-display);
    font-size: 2.8rem;
    color: var(--yellow);
    line-height: 1;
  }

  .stat-label {
    font-size: 0.82rem;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin-top: 4px;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ── SECTION BASE ── */
  section { position: relative; z-index: 1; }

  .section-label {
    font-family: var(--font-mono);
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--yellow);
    margin-bottom: 14px;
  }

  .section-title {
    font-family: var(--font-display);
    font-size: clamp(2.5rem, 5vw, 4.5rem);
    line-height: 1;
    letter-spacing: 0.02em;
    margin-bottom: 16px;
  }

  .section-sub {
    color: var(--muted);
    font-size: 1rem;
    max-width: 540px;
    line-height: 1.7;
  }

  /* ── TICKER ── */
  .ticker-wrap {
    background: var(--yellow);
    overflow: hidden;
    padding: 10px 0;
  }

  .ticker {
    display: flex;
    gap: 0;
    animation: tickerMove 22s linear infinite;
    white-space: nowrap;
  }

  .ticker-item {
    display: inline-flex;
    align-items: center;
    gap: 20px;
    padding: 0 32px;
    font-family: var(--font-display);
    font-size: 1.1rem;
    color: var(--black);
    letter-spacing: 0.04em;
  }

  .ticker-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: rgba(0,0,0,0.3);
    flex-shrink: 0;
  }

  @keyframes tickerMove {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }

  /* ── SERVICES ── */
  #services {
    padding: 100px 6%;
  }

  .services-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    margin-bottom: 64px;
    flex-wrap: wrap;
    gap: 24px;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
  }

  .service-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 36px 32px;
    transition: border-color 0.25s, transform 0.25s;
    position: relative;
    overflow: hidden;
    cursor: default;
  }

  .service-card::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(245,197,24,0.05) 0%, transparent 60%);
    opacity: 0;
    transition: opacity 0.3s;
  }

  .service-card:hover { border-color: rgba(245,197,24,0.35); transform: translateY(-4px); }
  .service-card:hover::before { opacity: 1; }

  .service-card.featured {
    background: linear-gradient(135deg, rgba(245,197,24,0.12) 0%, rgba(245,197,24,0.03) 100%);
    border-color: rgba(245,197,24,0.3);
  }

  .service-icon {
    width: 52px;
    height: 52px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 24px;
    font-size: 24px;
  }

  .icon-yellow { background: rgba(245,197,24,0.15); }
  .icon-orange { background: rgba(255,122,26,0.15); }
  .icon-blue { background: rgba(42,143,255,0.15); }
  .icon-green { background: rgba(45,220,114,0.15); }

  .service-card h3 {
    font-family: var(--font-display);
    font-size: 1.7rem;
    letter-spacing: 0.02em;
    margin-bottom: 12px;
    color: var(--white);
  }

  .service-card p {
    color: var(--muted);
    font-size: 0.9rem;
    line-height: 1.7;
    margin-bottom: 24px;
  }

  .service-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .tag {
    background: rgba(255,255,255,0.06);
    color: var(--muted);
    font-size: 0.75rem;
    padding: 4px 12px;
    border-radius: 100px;
    border: 1px solid var(--border);
    font-weight: 500;
  }

  .tag-yellow { background: rgba(245,197,24,0.12); color: var(--yellow); border-color: rgba(245,197,24,0.2); }

  /* ── PRODUCTS ── */
  #products {
    padding: 100px 6%;
    background: var(--dark);
  }

  .products-header { margin-bottom: 64px; }

  .products-tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 40px;
    flex-wrap: wrap;
  }

  .tab-btn {
    padding: 8px 20px;
    border-radius: 8px;
    font-size: 0.85rem;
    font-weight: 600;
    cursor: pointer;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--muted);
    transition: all 0.2s;
    letter-spacing: 0.02em;
  }

  .tab-btn.active, .tab-btn:hover {
    background: var(--yellow);
    color: var(--black);
    border-color: var(--yellow);
  }

  .product-panel { display: none; }
  .product-panel.active { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }

  .product-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 28px 24px;
    transition: border-color 0.2s, transform 0.2s;
  }

  .product-card:hover { border-color: rgba(245,197,24,0.3); transform: translateY(-3px); }

  .product-badge {
    display: inline-block;
    background: rgba(45,220,114,0.12);
    color: var(--green);
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 3px 10px;
    border-radius: 100px;
    margin-bottom: 16px;
  }

  .product-badge.hot { background: rgba(255,122,26,0.12); color: var(--orange); }
  .product-badge.new { background: rgba(42,143,255,0.12); color: var(--blue); }

  .product-card h4 {
    font-family: var(--font-display);
    font-size: 1.4rem;
    letter-spacing: 0.02em;
    margin-bottom: 6px;
  }

  .product-card .spec {
    font-size: 0.8rem;
    color: var(--muted);
    margin-bottom: 16px;
    font-family: var(--font-mono);
  }

  .product-features {
    list-style: none;
    margin-bottom: 20px;
  }

  .product-features li {
    font-size: 0.85rem;
    color: var(--muted);
    padding: 4px 0;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .product-features li::before {
    content: '';
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--yellow);
    flex-shrink: 0;
  }

  .product-price {
    font-family: var(--font-display);
    font-size: 1.6rem;
    color: var(--yellow);
    letter-spacing: 0.02em;
  }

  .product-price span {
    font-size: 0.85rem;
    color: var(--muted);
    font-family: var(--font-body);
    font-weight: 400;
    letter-spacing: 0;
  }

  /* ── WHY US ── */
  #why {
    padding: 100px 6%;
  }

  .why-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
    margin-top: 64px;
  }

  .why-visual {
    position: relative;
  }

  .why-bolt-bg {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0.04;
    pointer-events: none;
  }

  .big-bolt {
    font-size: 400px;
    line-height: 1;
    color: var(--yellow);
    font-family: var(--font-display);
    user-select: none;
  }

  .why-cards {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    position: relative;
    z-index: 1;
  }

  .why-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 28px 24px;
  }

  .why-card-icon { font-size: 28px; margin-bottom: 14px; }
  .why-card h4 { font-weight: 600; font-size: 1rem; margin-bottom: 8px; }
  .why-card p { font-size: 0.85rem; color: var(--muted); line-height: 1.6; }

  .why-content { }

  .why-feature {
    display: flex;
    gap: 20px;
    padding: 24px 0;
    border-bottom: 1px solid var(--border);
  }

  .why-feature:last-child { border-bottom: none; }

  .why-num {
    font-family: var(--font-display);
    font-size: 2.5rem;
    color: var(--yellow);
    line-height: 1;
    flex-shrink: 0;
    width: 48px;
    opacity: 0.5;
  }

  .why-feature h4 { font-weight: 600; font-size: 1.05rem; margin-bottom: 6px; }
  .why-feature p { font-size: 0.88rem; color: var(--muted); line-height: 1.6; }

  /* ── TESTIMONIALS ── */
  #testimonials {
    padding: 100px 6%;
    background: var(--dark);
  }

  .testimonials-header { margin-bottom: 56px; }

  .testimonials-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
  }

  .testimonial-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 32px 28px;
  }

  .stars {
    display: flex;
    gap: 4px;
    margin-bottom: 18px;
  }

  .star {
    width: 16px;
    height: 16px;
    background: var(--yellow);
    clip-path: polygon(50% 0%,61% 35%,98% 35%,68% 57%,79% 91%,50% 70%,21% 91%,32% 57%,2% 35%,39% 35%);
  }

  .testimonial-card blockquote {
    font-size: 0.95rem;
    line-height: 1.7;
    color: var(--white);
    margin-bottom: 24px;
    font-style: italic;
  }

  .testimonial-author {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .author-avatar {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 0.85rem;
    color: var(--black);
  }

  .av-y { background: var(--yellow); }
  .av-o { background: var(--orange); }
  .av-g { background: var(--green); }

  .author-name { font-weight: 600; font-size: 0.9rem; }
  .author-loc { font-size: 0.78rem; color: var(--muted); }

  /* ── CONTACT ── */
  #contact {
    padding: 100px 6%;
  }

  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.3fr;
    gap: 80px;
    align-items: start;
    margin-top: 64px;
  }

  .contact-info h3 {
    font-family: var(--font-display);
    font-size: 2rem;
    margin-bottom: 20px;
  }

  .contact-info p { color: var(--muted); font-size: 0.95rem; line-height: 1.7; margin-bottom: 36px; }

  .contact-item {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 20px 0;
    border-bottom: 1px solid var(--border);
  }

  .contact-item:first-of-type { border-top: 1px solid var(--border); }

  .contact-icon {
    width: 40px;
    height: 40px;
    background: rgba(245,197,24,0.1);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    font-size: 18px;
  }

  .contact-item-text { }
  .contact-item-label { font-size: 0.75rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 4px; }
  .contact-item-val { font-weight: 600; font-size: 1rem; }

  .contact-form {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 40px 36px;
  }

  .form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
  }

  .form-group { margin-bottom: 20px; }

  .form-group label {
    display: block;
    font-size: 0.8rem;
    font-weight: 600;
    color: var(--muted);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin-bottom: 8px;
  }

  .form-group input,
  .form-group select,
  .form-group textarea {
    width: 100%;
    background: rgba(255,255,255,0.04);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 12px 16px;
    color: var(--white);
    font-family: var(--font-body);
    font-size: 0.95rem;
    outline: none;
    transition: border-color 0.2s;
  }

  .form-group input:focus,
  .form-group select:focus,
  .form-group textarea:focus {
    border-color: rgba(245,197,24,0.4);
  }

  .form-group select option { background: var(--dark); }
  .form-group textarea { resize: vertical; min-height: 100px; }

  .form-submit {
    width: 100%;
    background: var(--yellow);
    color: var(--black);
    border: none;
    padding: 14px;
    border-radius: 10px;
    font-weight: 700;
    font-size: 1rem;
    cursor: pointer;
    transition: transform 0.18s, box-shadow 0.18s;
    font-family: var(--font-body);
    margin-top: 8px;
  }

  .form-submit:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 28px rgba(245,197,24,0.3);
  }

  /* ── BRANDS ── */
  #brands {
    padding: 60px 6%;
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
  }

  .brands-label {
    text-align: center;
    font-size: 0.78rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--muted);
    margin-bottom: 36px;
    font-family: var(--font-mono);
  }

  .brands-row {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 60px;
    flex-wrap: wrap;
  }

  .brand-pill {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 100px;
    padding: 12px 28px;
    font-family: var(--font-display);
    font-size: 1.1rem;
    letter-spacing: 0.06em;
    color: var(--muted);
    transition: color 0.2s, border-color 0.2s;
  }

  .brand-pill:hover { color: var(--yellow); border-color: rgba(245,197,24,0.3); }

  /* ── FOOTER ── */
  footer {
    padding: 60px 6% 36px;
    border-top: 1px solid var(--border);
  }

  .footer-top {
    display: grid;
    grid-template-columns: 1.5fr 1fr 1fr 1fr;
    gap: 48px;
    margin-bottom: 48px;
  }

  .footer-brand p {
    color: var(--muted);
    font-size: 0.88rem;
    line-height: 1.7;
    margin-top: 14px;
    max-width: 260px;
  }

  .footer-col h5 {
    font-weight: 600;
    font-size: 0.85rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    margin-bottom: 20px;
    color: var(--white);
  }

  .footer-col ul { list-style: none; }

  .footer-col ul li {
    margin-bottom: 10px;
  }

  .footer-col ul li a {
    text-decoration: none;
    color: var(--muted);
    font-size: 0.88rem;
    transition: color 0.2s;
  }

  .footer-col ul li a:hover { color: var(--yellow); }

  .footer-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 28px;
    border-top: 1px solid var(--border);
  }

  .footer-bottom p { font-size: 0.82rem; color: var(--muted); }

  .footer-tagline {
    font-family: var(--font-display);
    font-size: 1rem;
    letter-spacing: 0.06em;
    color: var(--yellow);
  }

  /* ── FLOATING CTA ── */
  .floating-wa {
    position: fixed;
    bottom: 28px;
    right: 28px;
    z-index: 200;
    width: 56px;
    height: 56px;
    background: #25d366;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 6px 24px rgba(37,211,102,0.4);
    cursor: pointer;
    transition: transform 0.2s, box-shadow 0.2s;
    text-decoration: none;
  }

  .floating-wa:hover {
    transform: scale(1.1);
    box-shadow: 0 10px 32px rgba(37,211,102,0.5);
  }

  /* ── SCROLL ANIMATIONS ── */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    .services-grid, .testimonials-grid { grid-template-columns: 1fr 1fr; }
    .product-panel.active { grid-template-columns: 1fr 1fr; }
    .why-grid, .contact-grid, .footer-top { grid-template-columns: 1fr; gap: 48px; }
    .form-row { grid-template-columns: 1fr; }
    .nav-links { display: none; }
    .hero-stats { gap: 32px; flex-wrap: wrap; }
  }

  @media (max-width: 600px) {
    .services-grid, .testimonials-grid, .product-panel.active, .why-cards { grid-template-columns: 1fr; }
    .footer-top { grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">
    <div class="logo-bolt"></div>
    <span class="logo-text">Energize <span>Salem</span></span>
  </a>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#products">Products</a></li>
    <li><a href="#why">Why Us</a></li>
    <li><a href="#testimonials">Reviews</a></li>
    <li><a href="#contact" class="nav-cta">Get Quote</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-grid-bg"></div>
  <div class="hero-glow"></div>
  <div class="hero-glow2"></div>

  <div class="hero-tag">
    <div class="pulse-dot"></div>
    Salem's #1 Power Solutions Provider
  </div>

  <h1>
    POWER UP<br>
    <span class="accent">SALEM</span><br>
    <span class="stroke">CITY</span>
  </h1>

  <p class="hero-desc">
    Sales, Service & Installation of Home, Automotive and Two-Wheeler Batteries & Inverters — delivered to your doorstep, right here in Salem.
  </p>

  <div class="hero-actions">
    <a href="#contact" class="btn-primary">
      ⚡ Get Free Quote
    </a>
    <a href="tel:+914272000000" class="btn-secondary">
      📞 Call Now
    </a>
  </div>

  <div class="hero-stats">
    <div>
      <div class="stat-num">5000+</div>
      <div class="stat-label">Happy Customers</div>
    </div>
    <div>
      <div class="stat-num">12+</div>
      <div class="stat-label">Years in Salem</div>
    </div>
    <div>
      <div class="stat-num">2 hr</div>
      <div class="stat-label">Doorstep Service</div>
    </div>
    <div>
      <div class="stat-num">100%</div>
      <div class="stat-label">Warranty Assured</div>
    </div>
  </div>
</section>

<!-- TICKER -->
<div class="ticker-wrap">
  <div class="ticker">
    <span class="ticker-item">⚡ Quality Power Solutions <span class="ticker-dot"></span></span>
    <span class="ticker-item">🔋 Premium Battery Brands <span class="ticker-dot"></span></span>
    <span class="ticker-item">🏠 Home Inverter Solutions <span class="ticker-dot"></span></span>
    <span class="ticker-item">🚗 Automotive Batteries <span class="ticker-dot"></span></span>
    <span class="ticker-item">🛵 Two-Wheeler Batteries <span class="ticker-dot"></span></span>
    <span class="ticker-item">🔧 Doorstep Installation <span class="ticker-dot"></span></span>
    <span class="ticker-item">✅ Free Home Delivery Salem <span class="ticker-dot"></span></span>
    <!-- duplicate for seamless loop -->
    <span class="ticker-item">⚡ Quality Power Solutions <span class="ticker-dot"></span></span>
    <span class="ticker-item">🔋 Premium Battery Brands <span class="ticker-dot"></span></span>
    <span class="ticker-item">🏠 Home Inverter Solutions <span class="ticker-dot"></span></span>
    <span class="ticker-item">🚗 Automotive Batteries <span class="ticker-dot"></span></span>
    <span class="ticker-item">🛵 Two-Wheeler Batteries <span class="ticker-dot"></span></span>
    <span class="ticker-item">🔧 Doorstep Installation <span class="ticker-dot"></span></span>
    <span class="ticker-item">✅ Free Home Delivery Salem <span class="ticker-dot"></span></span>
  </div>
</div>

<!-- SERVICES -->
<section id="services">
  <div class="services-header">
    <div>
      <div class="section-label">// What We Do</div>
      <h2 class="section-title">Complete Power<br>Solutions</h2>
    </div>
    <p class="section-sub">From selection to installation and after-sales service — we handle everything so you never run out of power.</p>
  </div>

  <div class="services-grid">
    <div class="service-card featured reveal">
      <div class="service-icon icon-yellow">🏠</div>
      <h3>Home Inverter & Battery</h3>
      <p>Complete inverter systems for homes and offices. We assess your load, recommend the right battery backup, and install it professionally.</p>
      <div class="service-tags">
        <span class="tag tag-yellow">Inverters</span>
        <span class="tag tag-yellow">UPS Systems</span>
        <span class="tag tag-yellow">Home Batteries</span>
      </div>
    </div>

    <div class="service-card reveal reveal-delay-1">
      <div class="service-icon icon-orange">🚗</div>
      <h3>Automotive Batteries</h3>
      <p>Car, SUV, truck and heavy-vehicle batteries. We carry top brands in all AH capacities with instant replacement services.</p>
      <div class="service-tags">
        <span class="tag">Cars & SUVs</span>
        <span class="tag">Trucks</span>
        <span class="tag">Heavy Vehicles</span>
      </div>
    </div>

    <div class="service-card reveal reveal-delay-2">
      <div class="service-icon icon-blue">🛵</div>
      <h3>Two-Wheeler Batteries</h3>
      <p>Scooter and motorbike batteries for all brands. Fast replacements and battery health check for your two-wheeler.</p>
      <div class="service-tags">
        <span class="tag">Scooters</span>
        <span class="tag">Motorbikes</span>
        <span class="tag">E-Scooters</span>
      </div>
    </div>

    <div class="service-card reveal">
      <div class="service-icon icon-green">🔧</div>
      <h3>Installation & Setup</h3>
      <p>Our certified technicians visit your location and complete full installation with wiring, testing and handover.</p>
      <div class="service-tags">
        <span class="tag">Doorstep Visit</span>
        <span class="tag">Same-Day Service</span>
      </div>
    </div>

    <div class="service-card reveal reveal-delay-1">
      <div class="service-icon icon-yellow">🛡️</div>
      <h3>AMC & Maintenance</h3>
      <p>Annual Maintenance Contracts to keep your power systems running at peak performance all year round.</p>
      <div class="service-tags">
        <span class="tag">AMC Plans</span>
        <span class="tag">Periodic Checkup</span>
      </div>
    </div>

    <div class="service-card reveal reveal-delay-2">
      <div class="service-icon icon-orange">♻️</div>
      <h3>Battery Exchange</h3>
      <p>Trade in your old battery and get the best exchange value. We follow safe disposal norms and give you a fair deal.</p>
      <div class="service-tags">
        <span class="tag">Old Battery Buyback</span>
        <span class="tag">Eco-Friendly</span>
      </div>
    </div>
  </div>
</section>

<!-- BRANDS -->
<section id="brands">
  <div class="brands-label">Brands We Carry</div>
  <div class="brands-row">
    <div class="brand-pill">EXIDE</div>
    <div class="brand-pill">LIVGUARD</div>
    <div class="brand-pill">LUMINOUS</div>
    <div class="brand-pill">AMARON</div>
    <div class="brand-pill">SF SONIC</div>
    <div class="brand-pill">MICROTEK</div>
  </div>
</section>

<!-- PRODUCTS -->
<section id="products">
  <div class="products-header">
    <div class="section-label">// Products</div>
    <h2 class="section-title">Browse Our Range</h2>
    <p class="section-sub" style="margin-top:12px;">All products come with manufacturer warranty. Prices may vary — call us for latest rates.</p>
  </div>

  <div class="products-tabs">
    <button class="tab-btn active" data-panel="home">🏠 Home Batteries</button>
    <button class="tab-btn" data-panel="auto">🚗 Automotive</button>
    <button class="tab-btn" data-panel="bike">🛵 Two-Wheeler</button>
    <button class="tab-btn" data-panel="inverter">⚡ Inverters</button>
  </div>

  <!-- HOME -->
  <div class="product-panel active" id="panel-home">
    <div class="product-card">
      <div class="product-badge">Best Seller</div>
      <h4>Exide InvaTubular</h4>
      <div class="spec">IT500 · 150Ah · Tubular Plate</div>
      <ul class="product-features">
        <li>5-year full warranty</li>
        <li>Low-water loss technology</li>
        <li>Ideal for areas with long outages</li>
      </ul>
      <div class="product-price">₹12,500 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge hot">Popular</div>
      <h4>Livguard IT 1866TT</h4>
      <div class="spec">180Ah · Tall Tubular · Double Warranty</div>
      <ul class="product-features">
        <li>8+8 year warranty</li>
        <li>High charge acceptance</li>
        <li>Best for Salem's frequent cuts</li>
      </ul>
      <div class="product-price">₹14,200 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge new">New</div>
      <h4>Exide Inva Red</h4>
      <div class="spec">100Ah / 150Ah · Flat Plate</div>
      <ul class="product-features">
        <li>3-year warranty</li>
        <li>Compact & lightweight</li>
        <li>Budget-friendly choice</li>
      </ul>
      <div class="product-price">₹8,800 <span>onwards</span></div>
    </div>
  </div>

  <!-- AUTO -->
  <div class="product-panel" id="panel-auto">
    <div class="product-card">
      <div class="product-badge">Best Seller</div>
      <h4>Exide ForcePro</h4>
      <div class="spec">45Ah – 100Ah · Car Battery</div>
      <ul class="product-features">
        <li>4-year warranty</li>
        <li>Vibration-resistant</li>
        <li>Fits Maruti, Hyundai, Honda</li>
      </ul>
      <div class="product-price">₹4,500 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge hot">Popular</div>
      <h4>Amaron Pro Rat</h4>
      <div class="spec">35Ah – 80Ah · MF Technology</div>
      <ul class="product-features">
        <li>5-year warranty</li>
        <li>Zero maintenance</li>
        <li>Silver alloy technology</li>
      </ul>
      <div class="product-price">₹5,200 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge">Truck / HCV</div>
      <h4>Exide SuperXP</h4>
      <div class="spec">120Ah – 200Ah · Heavy Vehicle</div>
      <ul class="product-features">
        <li>Reinforced grid structure</li>
        <li>Deep discharge recovery</li>
        <li>For trucks, buses, tractors</li>
      </ul>
      <div class="product-price">₹9,800 <span>onwards</span></div>
    </div>
  </div>

  <!-- BIKE -->
  <div class="product-panel" id="panel-bike">
    <div class="product-card">
      <div class="product-badge">Best Seller</div>
      <h4>Exide Bike Sealed</h4>
      <div class="spec">2.5Ah – 9Ah · VRLA / MF</div>
      <ul class="product-features">
        <li>Fits most 100–200cc bikes</li>
        <li>Zero maintenance</li>
        <li>18-month warranty</li>
      </ul>
      <div class="product-price">₹650 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge hot">Popular</div>
      <h4>SF Sonic Flash-Start</h4>
      <div class="spec">5Ah / 7Ah · AGM</div>
      <ul class="product-features">
        <li>High cranking power</li>
        <li>Perfect for scooters</li>
        <li>24-month warranty</li>
      </ul>
      <div class="product-price">₹1,100 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge new">E-Scooter</div>
      <h4>Livguard LS-E</h4>
      <div class="spec">20Ah – 60Ah · Li-Ion / SLA</div>
      <ul class="product-features">
        <li>For electric two-wheelers</li>
        <li>Fast charge compatible</li>
        <li>30-month warranty</li>
      </ul>
      <div class="product-price">₹4,200 <span>onwards</span></div>
    </div>
  </div>

  <!-- INVERTER -->
  <div class="product-panel" id="panel-inverter">
    <div class="product-card">
      <div class="product-badge">Best Seller</div>
      <h4>Livguard LG900i</h4>
      <div class="spec">800VA · Pure Sine Wave</div>
      <ul class="product-features">
        <li>Runs fans, lights, TV</li>
        <li>Digital LCD display</li>
        <li>2-year warranty</li>
      </ul>
      <div class="product-price">₹5,500 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge hot">Popular</div>
      <h4>Exide EX1500</h4>
      <div class="spec">1500VA · Pure Sine Wave</div>
      <ul class="product-features">
        <li>Handles refrigerator + TV</li>
        <li>Intelligent charging</li>
        <li>3-year warranty</li>
      </ul>
      <div class="product-price">₹8,200 <span>onwards</span></div>
    </div>
    <div class="product-card">
      <div class="product-badge new">Heavy Duty</div>
      <h4>Microtek HB 2050</h4>
      <div class="spec">2000VA · Multi-load Pure Sine</div>
      <ul class="product-features">
        <li>Office & shop grade</li>
        <li>Overload protection</li>
        <li>3-year warranty</li>
      </ul>
      <div class="product-price">₹14,000 <span>onwards</span></div>
    </div>
  </div>
</section>

<!-- WHY US -->
<section id="why">
  <div class="section-label">// Why Choose Us</div>
  <h2 class="section-title">Salem's Most Trusted<br>Power Partner</h2>

  <div class="why-grid">
    <div class="why-visual">
      <div class="why-bolt-bg"><span class="big-bolt">⚡</span></div>
      <div class="why-cards">
        <div class="why-card reveal">
          <div class="why-card-icon">🏆</div>
          <h4>100% Genuine Products</h4>
          <p>We stock only authentic batteries and inverters — no duplicates, no compromises.</p>
        </div>
        <div class="why-card reveal reveal-delay-1">
          <div class="why-card-icon">🚀</div>
          <h4>2-Hour Service</h4>
          <p>Book and get a technician at your door within 2 hours inside Salem.</p>
        </div>
        <div class="why-card reveal reveal-delay-2">
          <div class="why-card-icon">💰</div>
          <h4>Best Price</h4>
          <p>Competitive pricing with no hidden charges and transparent quotes.</p>
        </div>
        <div class="why-card reveal reveal-delay-3">
          <div class="why-card-icon">🔁</div>
          <h4>Old Battery Exchange</h4>
          <p>Get maximum value for your old battery when you upgrade.</p>
        </div>
      </div>
    </div>

    <div class="why-content">
      <div class="why-feature reveal">
        <div class="why-num">01</div>
        <div>
          <h4>Serving Salem for Over 12 Years</h4>
          <p>Deep roots in Salem city — we know every neighbourhood and understand local power scenarios. Our team speaks your language and understands your needs.</p>
        </div>
      </div>
      <div class="why-feature reveal reveal-delay-1">
        <div class="why-num">02</div>
        <div>
          <h4>Certified Technicians On-Call</h4>
          <p>All installations and services are done by trained and certified battery & inverter technicians — not just salespeople with a toolkit.</p>
        </div>
      </div>
      <div class="why-feature reveal reveal-delay-2">
        <div class="why-num">03</div>
        <div>
          <h4>End-to-End Warranty Support</h4>
          <p>We handle warranty claims for you directly with the brand. No need to travel to service centers — we take care of it on your behalf.</p>
        </div>
      </div>
      <div class="why-feature reveal reveal-delay-3">
        <div class="why-num">04</div>
        <div>
          <h4>Free Load Assessment at Home</h4>
          <p>Not sure what battery or inverter you need? Our experts visit your home, assess your power load, and give honest recommendations — for free.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section id="testimonials">
  <div class="testimonials-header">
    <div class="section-label">// Customer Reviews</div>
    <h2 class="section-title">Salem Trusts Us</h2>
  </div>

  <div class="testimonials-grid">
    <div class="testimonial-card reveal">
      <div class="stars"><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div></div>
      <blockquote>"Called them at 11 AM, technician arrived by 1 PM. Car battery was replaced in 20 minutes. Very professional and price was exactly as quoted."</blockquote>
      <div class="testimonial-author">
        <div class="author-avatar av-y">RK</div>
        <div>
          <div class="author-name">Rajesh Kumar</div>
          <div class="author-loc">Shevapet, Salem</div>
        </div>
      </div>
    </div>

    <div class="testimonial-card reveal reveal-delay-1">
      <div class="stars"><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div></div>
      <blockquote>"Got a complete inverter + battery setup for my home. They assessed the load, recommended the right size, and did clean wiring. Very happy!"</blockquote>
      <div class="testimonial-author">
        <div class="author-avatar av-o">PM</div>
        <div>
          <div class="author-name">Priya Maheswari</div>
          <div class="author-loc">Suramangalam, Salem</div>
        </div>
      </div>
    </div>

    <div class="testimonial-card reveal reveal-delay-2">
      <div class="stars"><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div><div class="star"></div></div>
      <blockquote>"Exide battery for my Activa. They also handled the old battery exchange and gave good value. Honest dealing and fast service. Highly recommend."</blockquote>
      <div class="testimonial-author">
        <div class="author-avatar av-g">SK</div>
        <div>
          <div class="author-name">Sundar Krishnan</div>
          <div class="author-loc">Fairlands, Salem</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-label">// Get In Touch</div>
  <h2 class="section-title">Ready to Power Up?</h2>

  <div class="contact-grid">
    <div class="contact-info reveal">
      <h3>Visit Us or Request<br>a Doorstep Service</h3>
      <p>We're open every day and ready to help with sales, service and installation anywhere inside Salem city limits.</p>

      <div class="contact-item">
        <div class="contact-icon">📍</div>
        <div class="contact-item-text">
          <div class="contact-item-label">Address</div>
          <div class="contact-item-val">Energize Salem, Salem – 636 001, Tamil Nadu</div>
        </div>
      </div>

      <div class="contact-item">
        <div class="contact-icon">📞</div>
        <div class="contact-item-text">
          <div class="contact-item-label">Phone</div>
          <div class="contact-item-val">+91 96770 00000</div>
        </div>
      </div>

      <div class="contact-item">
        <div class="contact-icon">💬</div>
        <div class="contact-item-text">
          <div class="contact-item-label">WhatsApp</div>
          <div class="contact-item-val">Chat with us on WhatsApp →</div>
        </div>
      </div>

      <div class="contact-item">
        <div class="contact-icon">🕘</div>
        <div class="contact-item-text">
          <div class="contact-item-label">Working Hours</div>
          <div class="contact-item-val">Mon – Sun: 9:00 AM – 8:00 PM</div>
        </div>
      </div>
    </div>

    <div class="contact-form reveal reveal-delay-1">
      <div style="margin-bottom:24px;">
        <div style="font-family:var(--font-display); font-size:1.5rem; letter-spacing:0.02em; margin-bottom:6px;">Request a Free Quote</div>
        <div style="color:var(--muted); font-size:0.85rem;">We'll call you back within 30 minutes.</div>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Your Name</label>
          <input type="text" placeholder="Rajan / Priya">
        </div>
        <div class="form-group">
          <label>Mobile Number</label>
          <input type="tel" placeholder="+91 98765 00000">
        </div>
      </div>

      <div class="form-group">
        <label>Service Required</label>
        <select>
          <option>Home Inverter + Battery Installation</option>
          <option>Car / Automotive Battery</option>
          <option>Two-Wheeler Battery</option>
          <option>Battery Service / AMC</option>
          <option>Battery Exchange / Upgrade</option>
          <option>Other</option>
        </select>
      </div>

      <div class="form-row">
        <div class="form-group">
          <label>Brand Preference</label>
          <select>
            <option>No Preference</option>
            <option>Exide</option>
            <option>Livguard</option>
            <option>Amaron</option>
            <option>Luminous</option>
            <option>Microtek</option>
          </select>
        </div>
        <div class="form-group">
          <label>Area in Salem</label>
          <input type="text" placeholder="e.g. Shevapet, Fairlands…">
        </div>
      </div>

      <div class="form-group">
        <label>Message (Optional)</label>
        <textarea placeholder="Describe your requirement…"></textarea>
      </div>

      <button class="form-submit">⚡ Submit & Get Callback</button>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div class="footer-brand">
      <div class="nav-logo" style="display:flex;align-items:center;gap:10px;text-decoration:none;">
        <div class="logo-bolt"></div>
        <span class="logo-text">Energize <span>Salem</span></span>
      </div>
      <p>Salem's trusted source for batteries and inverters. We power homes, cars, and two-wheelers across Salem city with genuine products and honest service.</p>
    </div>
    <div class="footer-col">
      <h5>Services</h5>
      <ul>
        <li><a href="#">Home Inverter Setup</a></li>
        <li><a href="#">Car Battery Replacement</a></li>
        <li><a href="#">Bike Battery</a></li>
        <li><a href="#">AMC Plans</a></li>
        <li><a href="#">Battery Exchange</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h5>Products</h5>
      <ul>
        <li><a href="#">Exide Batteries</a></li>
        <li><a href="#">Livguard Batteries</a></li>
        <li><a href="#">Amaron Batteries</a></li>
        <li><a href="#">Luminous Inverters</a></li>
        <li><a href="#">Microtek UPS</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h5>Company</h5>
      <ul>
        <li><a href="#">About Us</a></li>
        <li><a href="#">Careers</a></li>
        <li><a href="#">Warranty Policy</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </div>
  </div>

  <div class="footer-bottom">
    <p>© 2025 Energize Salem. All rights reserved. Salem, Tamil Nadu.</p>
    <div class="footer-tagline">POWER. TRUST. SALEM.</div>
  </div>
</footer>

<!-- WhatsApp Floating Button -->
<a href="https://wa.me/919677000000" class="floating-wa" target="_blank" title="WhatsApp Us">
  <svg width="28" height="28" viewBox="0 0 24 24" fill="white" xmlns="http://www.w3.org/2000/svg">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
  </svg>
</a>

<script>
  // Tab switching
  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.querySelectorAll('.product-panel').forEach(p => p.classList.remove('active'));
      btn.classList.add('active');
      document.getElementById('panel-' + btn.dataset.panel).classList.add('active');
    });
  });

  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        observer.unobserve(e.target);
      }
    });
  }, { threshold: 0.12 });

  reveals.forEach(el => observer.observe(el));

  // Nav active state on scroll
  window.addEventListener('scroll', () => {
    const nav = document.querySelector('nav');
    nav.style.borderBottomColor = window.scrollY > 80
      ? 'rgba(245,197,24,0.15)'
      : 'rgba(255,255,255,0.08)';
  });
</script>
</body>
</html>
PowerSource Website
