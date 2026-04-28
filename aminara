<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="AMINARA – Premium tote bags and men's essentials crafted with identity, culture, and modern style. Made in Bangladesh.">
<meta name="keywords" content="AMINARA, Bangladesh fashion, premium tote bags, men's essentials, streetwear, minimal fashion">
<meta property="og:title" content="AMINARA – Made in Bangladesh">
<meta property="og:description" content="Premium tote bags and men's essentials. Crafted with identity, culture, and modern style.">
<title>AMINARA – Made in Bangladesh</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Outfit:wght@200;300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --ink: #0a0a0a;
    --ash: #1c1c1c;
    --stone: #2e2e2e;
    --chalk: #f5f2ed;
    --warm-white: #faf9f7;
    --gold: #c9a96e;
    --gold-light: #e8d5b0;
    --mist: #8a8680;
    --border: rgba(201,169,110,0.2);
    --serif: 'Cormorant Garamond', Georgia, serif;
    --sans: 'Outfit', sans-serif;
    --ease: cubic-bezier(0.16, 1, 0.3, 1);
  }

  html { scroll-behavior: smooth; font-size: 16px; }

  body {
    font-family: var(--sans);
    background: var(--ink);
    color: var(--chalk);
    overflow-x: hidden;
    -webkit-font-smoothing: antialiased;
  }

  /* ANNOUNCEMENT BAR */
  .announce {
    background: var(--gold);
    color: var(--ink);
    text-align: center;
    padding: 10px 20px;
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    position: relative;
    z-index: 100;
  }

  /* NAVBAR */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 999;
    padding: 0 40px;
    height: 72px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    transition: background 0.4s var(--ease), backdrop-filter 0.4s;
  }
  nav.scrolled {
    background: rgba(10,10,10,0.92);
    backdrop-filter: blur(20px);
    border-bottom: 1px solid var(--border);
  }
  .nav-logo {
    font-family: var(--serif);
    font-size: 1.6rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    color: var(--chalk);
    text-decoration: none;
    transition: color 0.3s;
  }
  .nav-logo:hover { color: var(--gold); }
  .nav-links {
    display: flex;
    gap: 36px;
    list-style: none;
  }
  .nav-links a {
    color: rgba(245,242,237,0.7);
    text-decoration: none;
    font-size: 0.72rem;
    font-weight: 400;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    transition: color 0.3s;
    position: relative;
  }
  .nav-links a::after {
    content: '';
    position: absolute;
    bottom: -3px; left: 0; right: 0;
    height: 1px;
    background: var(--gold);
    transform: scaleX(0);
    transition: transform 0.3s var(--ease);
  }
  .nav-links a:hover { color: var(--chalk); }
  .nav-links a:hover::after { transform: scaleX(1); }
  .nav-cta {
    background: transparent;
    border: 1px solid var(--gold);
    color: var(--gold);
    padding: 9px 22px;
    font-size: 0.68rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    cursor: pointer;
    font-family: var(--sans);
    font-weight: 500;
    transition: all 0.3s var(--ease);
    text-decoration: none;
  }
  .nav-cta:hover {
    background: var(--gold);
    color: var(--ink);
  }
  .hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
    padding: 4px;
  }
  .hamburger span {
    display: block;
    width: 24px;
    height: 1.5px;
    background: var(--chalk);
    transition: all 0.3s;
  }
  .mobile-menu {
    display: none;
    position: fixed;
    top: 72px; left: 0; right: 0; bottom: 0;
    background: rgba(10,10,10,0.98);
    backdrop-filter: blur(30px);
    z-index: 998;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 40px;
  }
  .mobile-menu.open { display: flex; }
  .mobile-menu a {
    font-family: var(--serif);
    font-size: 2.5rem;
    font-weight: 300;
    color: var(--chalk);
    text-decoration: none;
    letter-spacing: 0.1em;
    transition: color 0.3s;
  }
  .mobile-menu a:hover { color: var(--gold); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
    padding-top: 72px;
  }
  .hero-left {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 80px 60px 80px 80px;
    position: relative;
    z-index: 2;
  }
  .hero-eyebrow {
    font-size: 0.65rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 28px;
    font-weight: 500;
    display: flex;
    align-items: center;
    gap: 12px;
    opacity: 0;
    animation: fadeUp 1s var(--ease) 0.3s forwards;
  }
  .hero-eyebrow::before {
    content: '';
    width: 40px;
    height: 1px;
    background: var(--gold);
  }
  .hero-title {
    font-family: var(--serif);
    font-size: clamp(5rem, 9vw, 10rem);
    font-weight: 300;
    line-height: 0.9;
    letter-spacing: -0.02em;
    margin-bottom: 32px;
    opacity: 0;
    animation: fadeUp 1.2s var(--ease) 0.5s forwards;
  }
  .hero-title em {
    font-style: italic;
    color: var(--gold);
  }
  .hero-sub {
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--mist);
    margin-bottom: 24px;
    font-weight: 300;
    opacity: 0;
    animation: fadeUp 1s var(--ease) 0.7s forwards;
  }
  .hero-desc {
    font-size: 1.05rem;
    color: rgba(245,242,237,0.65);
    line-height: 1.8;
    max-width: 420px;
    margin-bottom: 52px;
    font-weight: 300;
    opacity: 0;
    animation: fadeUp 1s var(--ease) 0.9s forwards;
  }
  .hero-buttons {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    opacity: 0;
    animation: fadeUp 1s var(--ease) 1.1s forwards;
  }
  .btn-primary {
    background: var(--gold);
    color: var(--ink);
    border: none;
    padding: 16px 40px;
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    font-family: var(--sans);
    font-weight: 600;
    cursor: pointer;
    transition: all 0.4s var(--ease);
    text-decoration: none;
    display: inline-block;
  }
  .btn-primary:hover {
    background: var(--gold-light);
    transform: translateY(-2px);
    box-shadow: 0 20px 40px rgba(201,169,110,0.3);
  }
  .btn-secondary {
    background: transparent;
    color: var(--chalk);
    border: 1px solid rgba(245,242,237,0.3);
    padding: 16px 40px;
    font-size: 0.72rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    font-family: var(--sans);
    font-weight: 400;
    cursor: pointer;
    transition: all 0.4s var(--ease);
    text-decoration: none;
    display: inline-block;
  }
  .btn-secondary:hover {
    border-color: var(--gold);
    color: var(--gold);
    transform: translateY(-2px);
  }
  .hero-stats {
    display: flex;
    gap: 48px;
    margin-top: 64px;
    padding-top: 40px;
    border-top: 1px solid var(--border);
    opacity: 0;
    animation: fadeUp 1s var(--ease) 1.3s forwards;
  }
  .stat-num {
    font-family: var(--serif);
    font-size: 2.2rem;
    font-weight: 300;
    color: var(--gold);
    line-height: 1;
  }
  .stat-label {
    font-size: 0.62rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--mist);
    margin-top: 4px;
  }
  .hero-right {
    position: relative;
    overflow: hidden;
    opacity: 0;
    animation: fadeIn 1.5s var(--ease) 0.8s forwards;
  }
  .hero-img-main {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top center;
    filter: contrast(1.05);
  }
  .hero-img-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to right, var(--ink) 0%, transparent 30%),
                linear-gradient(to top, var(--ink) 0%, transparent 40%);
  }
  .hero-badge {
    position: absolute;
    bottom: 60px;
    right: 40px;
    width: 120px;
    height: 120px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: rgba(10,10,10,0.8);
    backdrop-filter: blur(10px);
    animation: spin 20s linear infinite;
  }
  .hero-badge-text {
    font-size: 0.55rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--gold);
    text-align: center;
    line-height: 1.8;
  }
  .scroll-hint {
    position: absolute;
    bottom: 40px;
    left: 80px;
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 0.62rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--mist);
    opacity: 0;
    animation: fadeUp 1s var(--ease) 1.8s forwards;
  }
  .scroll-line {
    width: 40px;
    height: 1px;
    background: var(--mist);
    position: relative;
    overflow: hidden;
  }
  .scroll-line::after {
    content: '';
    position: absolute;
    left: -100%;
    width: 100%;
    height: 100%;
    background: var(--gold);
    animation: scrollLine 2s ease infinite;
  }

  /* MARQUEE */
  .marquee-section {
    padding: 24px 0;
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    overflow: hidden;
    background: var(--ash);
  }
  .marquee-track {
    display: flex;
    gap: 0;
    animation: marquee 25s linear infinite;
    white-space: nowrap;
  }
  .marquee-item {
    display: inline-flex;
    align-items: center;
    gap: 32px;
    padding: 0 32px;
    font-size: 0.65rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--mist);
    font-weight: 400;
  }
  .marquee-dot {
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: var(--gold);
    flex-shrink: 0;
  }

  /* SECTIONS */
  section { position: relative; }

  .section-label {
    font-size: 0.62rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
  }
  .section-label::before {
    content: '';
    width: 32px;
    height: 1px;
    background: var(--gold);
  }

  /* PRODUCTS */
  #products {
    padding: 120px 80px;
    background: var(--ink);
  }
  .products-header {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    margin-bottom: 72px;
  }
  .products-title {
    font-family: var(--serif);
    font-size: clamp(2.5rem, 5vw, 4.5rem);
    font-weight: 300;
    line-height: 1.05;
    max-width: 420px;
  }
  .products-title em { font-style: italic; color: var(--gold); }
  .products-desc {
    max-width: 300px;
    color: rgba(245,242,237,0.55);
    font-size: 0.88rem;
    line-height: 1.8;
    font-weight: 300;
  }
  .products-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 2px;
  }
  .product-card {
    position: relative;
    overflow: hidden;
    cursor: pointer;
    background: var(--ash);
    aspect-ratio: 3/4;
  }
  .product-card:first-child { grid-row: span 2; aspect-ratio: auto; }
  .product-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.8s var(--ease);
    filter: brightness(0.75);
  }
  .product-card:hover .product-img { transform: scale(1.06); filter: brightness(0.85); }
  .product-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(10,10,10,0.95) 0%, transparent 60%);
  }
  .product-info {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    padding: 32px;
  }
  .product-tag {
    display: inline-block;
    font-size: 0.58rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    border: 1px solid var(--gold);
    padding: 5px 12px;
    margin-bottom: 12px;
  }
  .product-name {
    font-family: var(--serif);
    font-size: 1.5rem;
    font-weight: 300;
    margin-bottom: 8px;
    line-height: 1.2;
  }
  .product-sub {
    font-size: 0.72rem;
    color: var(--mist);
    letter-spacing: 0.1em;
  }
  .coming-soon-badge {
    position: absolute;
    top: 20px;
    right: 20px;
    background: rgba(10,10,10,0.8);
    border: 1px solid var(--gold);
    padding: 8px 16px;
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    backdrop-filter: blur(10px);
  }

  /* WHY AMINARA */
  #about {
    padding: 120px 80px;
    background: var(--chalk);
    color: var(--ink);
  }
  .features-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    margin-top: 80px;
    background: rgba(10,10,10,0.1);
  }
  .feature-card {
    background: var(--warm-white);
    padding: 56px 40px;
    transition: background 0.4s var(--ease), transform 0.4s var(--ease);
  }
  .feature-card:hover {
    background: var(--ink);
    color: var(--chalk);
    transform: translateY(-4px);
  }
  .feature-icon {
    width: 48px;
    height: 48px;
    margin-bottom: 32px;
    position: relative;
  }
  .feature-icon svg { width: 100%; height: 100%; }
  .feature-card:hover .feat-stroke { stroke: var(--gold); }
  .feat-stroke { stroke: var(--ink); transition: stroke 0.4s; }
  .feature-num {
    font-family: var(--serif);
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    color: var(--gold);
    margin-bottom: 16px;
  }
  .feature-title {
    font-family: var(--serif);
    font-size: 1.6rem;
    font-weight: 300;
    margin-bottom: 16px;
    line-height: 1.2;
  }
  .feature-text {
    font-size: 0.83rem;
    line-height: 1.8;
    color: inherit;
    opacity: 0.65;
    font-weight: 300;
  }

  /* STORY */
  #story {
    padding: 160px 80px;
    background: var(--ash);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 100px;
    align-items: center;
    overflow: hidden;
  }
  .story-visual {
    position: relative;
    height: 700px;
  }
  .story-img-1 {
    position: absolute;
    top: 0; left: 0;
    width: 75%;
    height: 85%;
    object-fit: cover;
    object-position: top;
    filter: brightness(0.8) contrast(1.1);
  }
  .story-img-2 {
    position: absolute;
    bottom: 0; right: 0;
    width: 60%;
    height: 55%;
    object-fit: cover;
    filter: brightness(0.8) contrast(1.1);
    border: 6px solid var(--ash);
  }
  .story-float {
    position: absolute;
    top: 50%; right: -20px;
    transform: translateY(-50%);
    background: var(--gold);
    color: var(--ink);
    padding: 24px 20px;
    writing-mode: vertical-rl;
    text-orientation: mixed;
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    font-weight: 600;
  }
  .story-content .section-label { margin-bottom: 32px; }
  .story-headline {
    font-family: var(--serif);
    font-size: clamp(2.5rem, 4vw, 4rem);
    font-weight: 300;
    line-height: 1.1;
    margin-bottom: 36px;
  }
  .story-headline em { font-style: italic; color: var(--gold); }
  .story-text {
    color: rgba(245,242,237,0.6);
    font-size: 0.95rem;
    line-height: 1.95;
    font-weight: 300;
    margin-bottom: 28px;
  }
  .story-quote {
    border-left: 2px solid var(--gold);
    padding: 20px 28px;
    margin: 40px 0;
    font-family: var(--serif);
    font-size: 1.3rem;
    font-style: italic;
    color: rgba(245,242,237,0.8);
    font-weight: 300;
    line-height: 1.6;
  }
  .story-origin {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-top: 48px;
  }
  .origin-flag {
    width: 48px;
    height: 32px;
    background: linear-gradient(to bottom, #006A4E 50%, #F42A41 50%);
    border-radius: 2px;
    position: relative;
    overflow: hidden;
    flex-shrink: 0;
  }
  .origin-flag::after {
    content: '';
    position: absolute;
    top: 50%; left: 42%;
    transform: translate(-50%, -50%);
    width: 14px;
    height: 14px;
    background: #F42A41;
    border-radius: 50%;
  }
  .origin-text {
    font-size: 0.75rem;
    letter-spacing: 0.12em;
    color: var(--mist);
  }
  .origin-text strong {
    display: block;
    color: var(--chalk);
    font-size: 0.85rem;
    margin-bottom: 2px;
  }

  /* GALLERY */
  #gallery {
    padding: 0;
    overflow: hidden;
  }
  .gallery-header {
    padding: 100px 80px 60px;
    background: var(--ink);
  }
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(2, 360px);
    gap: 2px;
  }
  .gallery-item {
    position: relative;
    overflow: hidden;
    cursor: pointer;
  }
  .gallery-item:nth-child(1) { grid-column: span 2; }
  .gallery-item:nth-child(5) { grid-column: span 2; }
  .gallery-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.8s var(--ease), filter 0.4s;
    filter: brightness(0.75) contrast(1.05) saturate(0.9);
  }
  .gallery-item:hover .gallery-img {
    transform: scale(1.08);
    filter: brightness(0.9) contrast(1.05) saturate(1);
  }
  .gallery-item-label {
    position: absolute;
    bottom: 20px; left: 20px;
    font-size: 0.62rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--chalk);
    opacity: 0;
    transform: translateY(8px);
    transition: all 0.4s var(--ease);
  }
  .gallery-item:hover .gallery-item-label {
    opacity: 0.8;
    transform: translateY(0);
  }

  /* WAITLIST */
  #waitlist {
    padding: 160px 80px;
    background: var(--ink);
    position: relative;
    overflow: hidden;
    text-align: center;
  }
  .waitlist-bg {
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 80% 50% at 50% 50%, rgba(201,169,110,0.08) 0%, transparent 70%);
  }
  .waitlist-eyebrow {
    font-size: 0.62rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 28px;
  }
  .waitlist-title {
    font-family: var(--serif);
    font-size: clamp(3rem, 6vw, 6rem);
    font-weight: 300;
    line-height: 1.05;
    margin-bottom: 24px;
    position: relative;
  }
  .waitlist-title em { font-style: italic; color: var(--gold); }
  .waitlist-sub {
    color: rgba(245,242,237,0.55);
    font-size: 1rem;
    line-height: 1.7;
    max-width: 480px;
    margin: 0 auto 64px;
    font-weight: 300;
  }
  .waitlist-form {
    display: flex;
    max-width: 520px;
    margin: 0 auto;
    position: relative;
  }
  .waitlist-input {
    flex: 1;
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(201,169,110,0.3);
    border-right: none;
    color: var(--chalk);
    padding: 18px 24px;
    font-size: 0.85rem;
    font-family: var(--sans);
    outline: none;
    transition: border-color 0.3s;
    letter-spacing: 0.05em;
  }
  .waitlist-input::placeholder { color: rgba(245,242,237,0.3); }
  .waitlist-input:focus { border-color: var(--gold); }
  .waitlist-btn {
    background: var(--gold);
    color: var(--ink);
    border: none;
    padding: 18px 36px;
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    font-family: var(--sans);
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s var(--ease);
    white-space: nowrap;
  }
  .waitlist-btn:hover { background: var(--gold-light); }
  .waitlist-note {
    margin-top: 20px;
    font-size: 0.7rem;
    color: var(--mist);
    letter-spacing: 0.08em;
  }
  .trust-badges {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 48px;
    margin-top: 100px;
    padding-top: 60px;
    border-top: 1px solid var(--border);
  }
  .trust-badge {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
  }
  .trust-icon { font-size: 1.4rem; opacity: 0.6; }
  .trust-label {
    font-size: 0.62rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--mist);
  }

  /* TESTIMONIALS / SOCIAL PROOF */
  .social-proof {
    padding: 100px 80px;
    background: var(--ash);
    text-align: center;
  }
  .sp-title {
    font-family: var(--serif);
    font-size: clamp(1.8rem, 3vw, 2.8rem);
    font-weight: 300;
    margin-bottom: 20px;
  }
  .sp-sub {
    color: var(--mist);
    font-size: 0.85rem;
    letter-spacing: 0.1em;
    margin-bottom: 72px;
  }
  .testimonials {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
  }
  .testimonial {
    background: var(--ink);
    padding: 48px 40px;
    text-align: left;
    transition: transform 0.3s var(--ease);
  }
  .testimonial:hover { transform: translateY(-4px); }
  .testi-stars { color: var(--gold); margin-bottom: 24px; font-size: 0.9rem; letter-spacing: 4px; }
  .testi-text {
    font-family: var(--serif);
    font-size: 1.1rem;
    font-weight: 300;
    font-style: italic;
    color: rgba(245,242,237,0.8);
    line-height: 1.7;
    margin-bottom: 28px;
  }
  .testi-author {
    font-size: 0.7rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--mist);
  }
  .testi-author strong { color: var(--chalk); display: block; margin-bottom: 4px; }

  /* FOOTER */
  footer {
    padding: 80px 80px 40px;
    background: var(--ink);
    border-top: 1px solid var(--border);
  }
  .footer-top {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 60px;
    margin-bottom: 72px;
  }
  .footer-brand-logo {
    font-family: var(--serif);
    font-size: 2.4rem;
    font-weight: 300;
    letter-spacing: 0.1em;
    color: var(--chalk);
    margin-bottom: 20px;
    display: block;
  }
  .footer-brand-text {
    color: var(--mist);
    font-size: 0.85rem;
    line-height: 1.8;
    font-weight: 300;
    max-width: 280px;
    margin-bottom: 32px;
  }
  .footer-social {
    display: flex;
    gap: 16px;
  }
  .footer-social a {
    width: 40px;
    height: 40px;
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--mist);
    text-decoration: none;
    font-size: 0.9rem;
    transition: all 0.3s var(--ease);
  }
  .footer-social a:hover {
    border-color: var(--gold);
    color: var(--gold);
    background: rgba(201,169,110,0.1);
  }
  .footer-col-title {
    font-size: 0.65rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--chalk);
    font-weight: 500;
    margin-bottom: 28px;
  }
  .footer-links {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 14px;
  }
  .footer-links a {
    color: var(--mist);
    text-decoration: none;
    font-size: 0.83rem;
    font-weight: 300;
    transition: color 0.3s;
    letter-spacing: 0.05em;
  }
  .footer-links a:hover { color: var(--gold); }
  .footer-bottom {
    padding-top: 32px;
    border-top: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .footer-copy {
    font-size: 0.72rem;
    color: var(--mist);
    letter-spacing: 0.08em;
  }
  .footer-made {
    font-size: 0.72rem;
    color: var(--mist);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .footer-made span { color: var(--gold); }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  @keyframes marquee {
    from { transform: translateX(0); }
    to { transform: translateX(-50%); }
  }
  @keyframes scrollLine {
    0% { left: -100%; }
    100% { left: 100%; }
  }
  @keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
  }

  /* SCROLL REVEAL */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.9s var(--ease), transform 0.9s var(--ease);
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-left {
    opacity: 0;
    transform: translateX(-40px);
    transition: opacity 0.9s var(--ease), transform 0.9s var(--ease);
  }
  .reveal-left.visible { opacity: 1; transform: translateX(0); }
  .reveal-right {
    opacity: 0;
    transform: translateX(40px);
    transition: opacity 0.9s var(--ease), transform 0.9s var(--ease);
  }
  .reveal-right.visible { opacity: 1; transform: translateX(0); }

  /* COUNTER */
  .counter-section {
    padding: 100px 80px;
    background: var(--chalk);
    color: var(--ink);
  }
  .counters {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    background: rgba(10,10,10,0.1);
  }
  .counter-item {
    background: var(--warm-white);
    padding: 60px 40px;
    text-align: center;
  }
  .counter-num {
    font-family: var(--serif);
    font-size: 3.5rem;
    font-weight: 300;
    color: var(--ink);
    line-height: 1;
    margin-bottom: 8px;
  }
  .counter-label {
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(10,10,10,0.5);
  }

  /* RESPONSIVE */
  @media (max-width: 1024px) {
    .hero { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .hero-left { padding: 80px 40px; }
    #products { padding: 80px 40px; }
    .products-grid { grid-template-columns: repeat(2, 1fr); }
    .product-card:first-child { grid-row: auto; aspect-ratio: 3/4; }
    .features-grid { grid-template-columns: repeat(2, 1fr); }
    #story { grid-template-columns: 1fr; gap: 60px; padding: 100px 40px; }
    .story-visual { height: 400px; }
    .gallery-grid { grid-template-columns: repeat(2, 1fr); grid-template-rows: auto; }
    .gallery-item { aspect-ratio: 1; }
    .gallery-item:nth-child(1), .gallery-item:nth-child(5) { grid-column: auto; }
    .testimonials { grid-template-columns: 1fr; }
    .footer-top { grid-template-columns: 1fr 1fr; gap: 40px; }
    .counters { grid-template-columns: repeat(2, 1fr); }
    #about { padding: 80px 40px; }
    .gallery-header { padding: 80px 40px 60px; }
    #waitlist { padding: 100px 40px; }
    .social-proof { padding: 80px 40px; }
    .counter-section { padding: 80px 40px; }
    footer { padding: 60px 40px 32px; }
    .products-header { flex-direction: column; gap: 24px; align-items: flex-start; }
    .trust-badges { flex-wrap: wrap; gap: 32px; }
  }

  @media (max-width: 640px) {
    nav { padding: 0 24px; }
    .nav-links, .nav-cta { display: none; }
    .hamburger { display: flex; }
    .hero-left { padding: 60px 24px 80px; }
    .hero-title { font-size: 4rem; }
    .hero-stats { gap: 28px; }
    #products { padding: 60px 24px; }
    .products-grid { grid-template-columns: 1fr; gap: 2px; }
    .features-grid { grid-template-columns: 1fr; }
    #story { padding: 80px 24px; }
    .gallery-grid { grid-template-columns: 1fr; }
    .gallery-header { padding: 60px 24px 40px; }
    .gallery-item { aspect-ratio: 1; }
    #waitlist { padding: 80px 24px; }
    .waitlist-form { flex-direction: column; }
    .waitlist-input { border-right: 1px solid rgba(201,169,110,0.3); }
    .trust-badges { flex-direction: column; }
    .social-proof { padding: 60px 24px; }
    .counter-section { padding: 60px 24px; }
    .counters { grid-template-columns: repeat(2, 1fr); }
    footer { padding: 48px 24px 24px; }
    .footer-top { grid-template-columns: 1fr; }
    .footer-bottom { flex-direction: column; gap: 12px; text-align: center; }
    .waitlist-title { font-size: 2.8rem; }
  }
</style>
</head>
<body>

<!-- ANNOUNCEMENT BAR -->
<div class="announce" style="position:relative;z-index:1001;">
  ✦ Pre-Launch Season — Join the Waitlist &nbsp;·&nbsp; Made in Bangladesh &nbsp;·&nbsp; Ships Worldwide ✦
</div>

<!-- NAVBAR -->
<nav id="navbar" style="top:36px;">
  <a href="#" class="nav-logo">AMINARA</a>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#products">Products</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#story">Story</a></li>
    <li><a href="#waitlist">Contact</a></li>
  </ul>
  <a href="#waitlist" class="nav-cta">Join Waitlist</a>
  <div class="hamburger" id="hamburger" onclick="toggleMenu()">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- MOBILE MENU -->
<div class="mobile-menu" id="mobileMenu">
  <a href="#" onclick="toggleMenu()">Home</a>
  <a href="#products" onclick="toggleMenu()">Products</a>
  <a href="#about" onclick="toggleMenu()">About</a>
  <a href="#story" onclick="toggleMenu()">Story</a>
  <a href="#waitlist" onclick="toggleMenu()">Join Waitlist</a>
</div>

<!-- HERO -->
<section class="hero" style="margin-top:36px;">
  <div class="hero-left">
    <div class="hero-eyebrow">Pre-Launch Collection 2025</div>
    <h1 class="hero-title">AMI<em>N</em>ARA</h1>
    <p class="hero-sub">Made in Bangladesh</p>
    <p class="hero-desc">Premium tote bags and men's essentials crafted with identity, culture, and modern style. Where Dhaka craftsmanship meets global fashion.</p>
    <div class="hero-buttons">
      <a href="#products" class="btn-primary">Explore Collection</a>
      <a href="#waitlist" class="btn-secondary">Join Waitlist</a>
    </div>
    <div class="hero-stats">
      <div>
        <div class="stat-num">100%</div>
        <div class="stat-label">Bangladeshi Made</div>
      </div>
      <div>
        <div class="stat-num">4</div>
        <div class="stat-label">Drop Categories</div>
      </div>
      <div>
        <div class="stat-num">∞</div>
        <div class="stat-label">Global Vision</div>
      </div>
    </div>
  </div>
  <div class="hero-right">
    <img src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=900&q=85&fit=crop&crop=center" alt="AMINARA Fashion" class="hero-img-main">
    <div class="hero-img-overlay"></div>
    <div class="hero-badge">
      <div class="hero-badge-text">NEW<br>BRAND<br>2025<br>✦</div>
    </div>
  </div>
  <div class="scroll-hint">
    <div class="scroll-line"></div>
    Scroll to explore
  </div>
</section>

<!-- MARQUEE -->
<div class="marquee-section">
  <div class="marquee-track" id="marquee">
    <div class="marquee-item">AMINARA <span class="marquee-dot"></span></div>
    <div class="marquee-item">Premium Tote Bags <span class="marquee-dot"></span></div>
    <div class="marquee-item">Made in Bangladesh <span class="marquee-dot"></span></div>
    <div class="marquee-item">Men's Essentials <span class="marquee-dot"></span></div>
    <div class="marquee-item">Faith in Your Creator <span class="marquee-dot"></span></div>
    <div class="marquee-item">Minimal Luxury <span class="marquee-dot"></span></div>
    <div class="marquee-item">Coming Soon 2025 <span class="marquee-dot"></span></div>
    <div class="marquee-item">AMINARA <span class="marquee-dot"></span></div>
    <div class="marquee-item">Premium Tote Bags <span class="marquee-dot"></span></div>
    <div class="marquee-item">Made in Bangladesh <span class="marquee-dot"></span></div>
    <div class="marquee-item">Men's Essentials <span class="marquee-dot"></span></div>
    <div class="marquee-item">Faith in Your Creator <span class="marquee-dot"></span></div>
    <div class="marquee-item">Minimal Luxury <span class="marquee-dot"></span></div>
    <div class="marquee-item">Coming Soon 2025 <span class="marquee-dot"></span></div>
  </div>
</div>

<!-- PRODUCTS -->
<section id="products">
  <div class="products-header reveal">
    <div>
      <div class="section-label">The Collection</div>
      <h2 class="products-title">Curated for the<br><em>discerning few</em></h2>
    </div>
    <p class="products-desc">Every piece is intentional. Clean lines, premium materials, and a story rooted in Bangladeshi heritage.</p>
  </div>
  <div class="products-grid">
    <div class="product-card reveal">
      <img src="https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=600&q=85&fit=crop" alt="Tote Collection" class="product-img">
      <div class="product-overlay"></div>
      <div class="product-info">
        <div class="product-tag">Signature Line</div>
        <div class="product-name">Tote Bag<br>Collection</div>
        <div class="product-sub">Structured · Leather-lined</div>
      </div>
      <div class="coming-soon-badge">Coming Soon</div>
    </div>
    <div class="product-card reveal" style="transition-delay:0.1s">
      <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500&q=85&fit=crop" alt="Oversized T-Shirts" class="product-img">
      <div class="product-overlay"></div>
      <div class="product-info">
        <div class="product-tag">Essentials</div>
        <div class="product-name">Oversized T-Shirts</div>
        <div class="product-sub">Cotton · Dropped Shoulder</div>
      </div>
      <div class="coming-soon-badge">Coming Soon</div>
    </div>
    <div class="product-card reveal" style="transition-delay:0.2s">
      <img src="https://images.unsplash.com/photo-1503341504253-dff4815485f1?w=500&q=85&fit=crop&crop=top" alt="Minimal Essentials" class="product-img">
      <div class="product-overlay"></div>
      <div class="product-info">
        <div class="product-tag">Minimal</div>
        <div class="product-name">Minimal Essentials</div>
        <div class="product-sub">Monochrome · Refined</div>
      </div>
      <div class="coming-soon-badge">Coming Soon</div>
    </div>
    <div class="product-card reveal" style="transition-delay:0.3s">
      <img src="https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=500&q=85&fit=crop" alt="New Drops" class="product-img">
      <div class="product-overlay"></div>
      <div class="product-info">
        <div class="product-tag">Exclusive</div>
        <div class="product-name">New Drops<br>Soon</div>
        <div class="product-sub">Limited · Numbered</div>
      </div>
      <div class="coming-soon-badge">Coming Soon</div>
    </div>
  </div>
</section>

<!-- WHY AMINARA -->
<section id="about">
  <div class="reveal">
    <div class="section-label" style="color:var(--ink);">
      <span style="background:var(--ink); display:inline-block; width:32px; height:1px; margin-right:0;"></span>
      Why AMINARA
    </div>
    <h2 style="font-family:var(--serif);font-size:clamp(2.5rem,5vw,4rem);font-weight:300;max-width:500px;line-height:1.1;color:var(--ink);">
      Built different.<br><em style="font-style:italic;color:var(--gold);">By design.</em>
    </h2>
  </div>
  <div class="features-grid">
    <div class="feature-card reveal">
      <div class="feature-num">01</div>
      <div class="feature-icon">
        <svg viewBox="0 0 48 48" fill="none">
          <circle cx="24" cy="24" r="20" class="feat-stroke" stroke-width="1.5"/>
          <path d="M24 14 L34 20 L34 28 L24 34 L14 28 L14 20 Z" class="feat-stroke" stroke-width="1.5"/>
          <circle cx="24" cy="24" r="4" class="feat-stroke" stroke-width="1.5"/>
        </svg>
      </div>
      <h3 class="feature-title">Made in Bangladesh</h3>
      <p class="feature-text">Every stitch tells a story of Bangladeshi craftsmanship. We partner with skilled artisans who bring generations of textile expertise to every piece.</p>
    </div>
    <div class="feature-card reveal" style="transition-delay:0.1s">
      <div class="feature-num">02</div>
      <div class="feature-icon">
        <svg viewBox="0 0 48 48" fill="none">
          <rect x="8" y="12" width="32" height="24" rx="2" class="feat-stroke" stroke-width="1.5"/>
          <path d="M16 20 L32 20 M16 28 L28 28" class="feat-stroke" stroke-width="1.5"/>
          <path d="M8 18 L40 18" class="feat-stroke" stroke-width="1.5"/>
        </svg>
      </div>
      <h3 class="feature-title">Premium Materials</h3>
      <p class="feature-text">Only the finest fabrics make the cut. Heavyweight 100% cotton, structured leather alternatives, and hardware that ages beautifully.</p>
    </div>
    <div class="feature-card reveal" style="transition-delay:0.2s">
      <div class="feature-num">03</div>
      <div class="feature-icon">
        <svg viewBox="0 0 48 48" fill="none">
          <path d="M24 8 L40 20 L40 40 L8 40 L8 20 Z" class="feat-stroke" stroke-width="1.5"/>
          <path d="M24 8 L8 20 M24 8 L40 20" class="feat-stroke" stroke-width="1.5"/>
          <rect x="18" y="28" width="12" height="12" class="feat-stroke" stroke-width="1.5"/>
        </svg>
      </div>
      <h3 class="feature-title">Minimal Design</h3>
      <p class="feature-text">No noise. No excess. Just clean proportions, thoughtful detailing, and a visual language that transcends trends and time.</p>
    </div>
    <div class="feature-card reveal" style="transition-delay:0.3s">
      <div class="feature-num">04</div>
      <div class="feature-icon">
        <svg viewBox="0 0 48 48" fill="none">
          <path d="M24 6 L28 18 L40 18 L30 26 L34 38 L24 30 L14 38 L18 26 L8 18 L20 18 Z" class="feat-stroke" stroke-width="1.5"/>
        </svg>
      </div>
      <h3 class="feature-title">Limited Drops</h3>
      <p class="feature-text">Scarcity is intentional. Each collection drops in limited quantities. When it's gone, it's gone — creating pieces worth owning forever.</p>
    </div>
  </div>
</section>

<!-- COUNTERS -->
<div class="counter-section">
  <div class="counters">
    <div class="counter-item reveal">
      <div class="counter-num" data-target="2500">0</div>
      <div class="counter-label">Waitlist Members</div>
    </div>
    <div class="counter-item reveal" style="transition-delay:0.1s">
      <div class="counter-num" data-target="4">0</div>
      <div class="counter-label">Product Categories</div>
    </div>
    <div class="counter-item reveal" style="transition-delay:0.2s">
      <div class="counter-num" data-target="100">0</div>
      <div class="counter-label">% Bangladeshi Craft</div>
    </div>
    <div class="counter-item reveal" style="transition-delay:0.3s">
      <div class="counter-num" data-target="1">0</div>
      <div class="counter-label">Vision: Global</div>
    </div>
  </div>
</div>

<!-- BRAND STORY -->
<section id="story">
  <div class="story-visual reveal-left">
    <img src="https://images.unsplash.com/photo-1558618047-3c8c76ca7d13?w=600&q=85&fit=crop&crop=top" alt="Bangladesh Craftsmanship" class="story-img-1">
    <img src="https://images.unsplash.com/photo-1529720317453-c8da503f2051?w=500&q=85&fit=crop" alt="AMINARA Style" class="story-img-2">
    <div class="story-float">Bangladesh · Heritage · Modern</div>
  </div>
  <div class="story-content reveal-right">
    <div class="section-label">Our Story</div>
    <h2 class="story-headline">Born in Dhaka.<br><em>Built for</em><br>the World.</h2>
    <p class="story-text">AMINARA didn't start in a boardroom or a design studio in Paris. It started with a belief — that Bangladesh, the country that clothes the world, deserves its own voice in premium fashion.</p>
    <blockquote class="story-quote">
      "We wear our origin with pride. Every label says Bangladesh, and that is our greatest statement."
    </blockquote>
    <p class="story-text">We are a generation that grew up watching Bangladeshi hands craft garments for every luxury brand on the planet. We asked: why not for ourselves? AMINARA is that answer — minimal, intentional, and deeply rooted.</p>
    <div class="story-origin">
      <div class="origin-flag"></div>
      <div class="origin-text">
        <strong>Designed & Made in Bangladesh</strong>
        Dhaka · Est. 2025
      </div>
    </div>
  </div>
</section>

<!-- GALLERY -->
<section id="gallery">
  <div class="gallery-header">
    <div class="section-label reveal">The Aesthetic</div>
    <h2 class="reveal" style="font-family:var(--serif);font-size:clamp(2.2rem,4vw,3.5rem);font-weight:300;max-width:480px;line-height:1.1;">
      Fashion that lives in <em style="font-style:italic;color:var(--gold);">real moments</em>
    </h2>
  </div>
  <div class="gallery-grid">
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?w=900&q=85&fit=crop" alt="AMINARA Look 1" class="gallery-img">
      <div class="gallery-item-label">Street Edit</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1509631179647-0177331693ae?w=600&q=85&fit=crop&crop=top" alt="AMINARA Look 2" class="gallery-img">
      <div class="gallery-item-label">Minimal Carry</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1550246140-29f40b909e5a?w=600&q=85&fit=crop&crop=top" alt="AMINARA Look 3" class="gallery-img">
      <div class="gallery-item-label">Men's Core</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1490481651871-ab68de25d43d?w=600&q=85&fit=crop&crop=top" alt="AMINARA Look 4" class="gallery-img">
      <div class="gallery-item-label">Evening Edit</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=900&q=85&fit=crop" alt="AMINARA Look 5" class="gallery-img">
      <div class="gallery-item-label">Craft Detail</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1560769629-975ec94e6a86?w=600&q=85&fit=crop" alt="AMINARA Look 6" class="gallery-img">
      <div class="gallery-item-label">The Bag</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=600&q=85&fit=crop&crop=top" alt="AMINARA Look 7" class="gallery-img">
      <div class="gallery-item-label">Women's Line</div>
    </div>
    <div class="gallery-item">
      <img src="https://images.unsplash.com/photo-1467043237213-65f2da53396f?w=600&q=85&fit=crop" alt="AMINARA Look 8" class="gallery-img">
      <div class="gallery-item-label">Heritage Stitch</div>
    </div>
  </div>
</section>

<!-- SOCIAL PROOF -->
<div class="social-proof">
  <div class="section-label reveal" style="justify-content:center;">Early Responses</div>
  <h2 class="sp-title reveal">What people are saying</h2>
  <p class="sp-sub reveal">From our pre-launch community</p>
  <div class="testimonials">
    <div class="testimonial reveal">
      <div class="testi-stars">★★★★★</div>
      <p class="testi-text">"Finally a Bangladeshi brand that looks like it belongs on Selfridges. The attention to detail in the mockups alone had me sold."</p>
      <div class="testi-author"><strong>Rafi A.</strong>Dhaka · Fashion Enthusiast</div>
    </div>
    <div class="testimonial reveal" style="transition-delay:0.15s">
      <div class="testi-stars">★★★★★</div>
      <p class="testi-text">"The tote bag design is exactly what the market has been missing. Clean, structured, and actually made here. I've been waiting for this brand."</p>
      <div class="testi-author"><strong>Tasnim K.</strong>Chittagong · Designer</div>
    </div>
    <div class="testimonial reveal" style="transition-delay:0.3s">
      <div class="testi-stars">★★★★★</div>
      <p class="testi-text">"AMINARA represents something bigger than clothes. It's about reclaiming our identity in the global fashion scene. Already on the waitlist."</p>
      <div class="testi-author"><strong>Imran H.</strong>London · Bangladeshi Diaspora</div>
    </div>
  </div>
</div>

<!-- WAITLIST -->
<section id="waitlist">
  <div class="waitlist-bg"></div>
  <div class="reveal" style="position:relative;">
    <p class="waitlist-eyebrow">Pre-Launch Exclusive</p>
    <h2 class="waitlist-title">Be the<br><em>first</em> to know</h2>
    <p class="waitlist-sub">Join the AMINARA waitlist and get early access to the launch collection, exclusive pricing, and a piece of fashion history from Bangladesh.</p>
    <form class="waitlist-form" id="waitlistForm" onsubmit="handleSubmit(event)">
      <input type="email" class="waitlist-input" placeholder="Your email address" required id="emailInput">
      <button type="submit" class="waitlist-btn">Join Waitlist</button>
    </form>
    <p class="waitlist-note" id="formNote">No spam. Just the drop alert when we're ready.</p>
    <div class="trust-badges">
      <div class="trust-badge">
        <div class="trust-icon">🔒</div>
        <div class="trust-label">Privacy First</div>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">🇧🇩</div>
        <div class="trust-label">Made in Bangladesh</div>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">✈️</div>
        <div class="trust-label">Ships Worldwide</div>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">♻️</div>
        <div class="trust-label">Sustainable Craft</div>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">🎯</div>
        <div class="trust-label">Limited Edition</div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-top">
    <div>
      <span class="footer-brand-logo">AMINARA</span>
      <p class="footer-brand-text">A premium fashion brand born in Bangladesh. Crafting tote bags and men's essentials with identity, culture, and modern precision.</p>
      <div class="footer-social">
        <a href="#" title="Instagram">IG</a>
        <a href="#" title="Facebook">FB</a>
        <a href="#" title="Twitter">TW</a>
        <a href="#" title="TikTok">TK</a>
        <a href="#" title="Pinterest">PT</a>
      </div>
    </div>
    <div>
      <h4 class="footer-col-title">Collections</h4>
      <ul class="footer-links">
        <li><a href="#">Tote Bags</a></li>
        <li><a href="#">Men's T-Shirts</a></li>
        <li><a href="#">Polo Collection</a></li>
        <li><a href="#">Limited Drops</a></li>
        <li><a href="#">Coming Soon</a></li>
      </ul>
    </div>
    <div>
      <h4 class="footer-col-title">Brand</h4>
      <ul class="footer-links">
        <li><a href="#">Our Story</a></li>
        <li><a href="#">Craftsmanship</a></li>
        <li><a href="#">Sustainability</a></li>
        <li><a href="#">Careers</a></li>
        <li><a href="#">Press</a></li>
      </ul>
    </div>
    <div>
      <h4 class="footer-col-title">Support</h4>
      <ul class="footer-links">
        <li><a href="#">Contact Us</a></li>
        <li><a href="#">Size Guide</a></li>
        <li><a href="#">Shipping Info</a></li>
        <li><a href="#">Privacy Policy</a></li>
        <li><a href="#">Terms of Service</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <p class="footer-copy">© 2025 AMINARA. All rights reserved.</p>
    <p class="footer-made">Crafted with pride <span>♥</span> Bangladesh</p>
  </div>
</footer>

<script>
  // Navbar scroll effect
  const nav = document.getElementById('navbar');
  const announce = document.querySelector('.announce');
  window.addEventListener('scroll', () => {
    if (window.scrollY > 80) {
      nav.classList.add('scrolled');
      nav.style.top = '0';
    } else {
      nav.classList.remove('scrolled');
      nav.style.top = announce.offsetHeight + 'px';
    }
  });

  // Mobile menu
  function toggleMenu() {
    const menu = document.getElementById('mobileMenu');
    const ham = document.getElementById('hamburger');
    menu.classList.toggle('open');
    const spans = ham.querySelectorAll('span');
    if (menu.classList.contains('open')) {
      spans[0].style.transform = 'rotate(45deg) translate(5px, 5px)';
      spans[1].style.opacity = '0';
      spans[2].style.transform = 'rotate(-45deg) translate(5px, -5px)';
    } else {
      spans[0].style.transform = '';
      spans[1].style.opacity = '';
      spans[2].style.transform = '';
    }
  }

  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal, .reveal-left, .reveal-right');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        observer.unobserve(e.target);
      }
    });
  }, { threshold: 0.12, rootMargin: '0px 0px -60px 0px' });
  reveals.forEach(r => observer.observe(r));

  // Counter animation
  function animateCounter(el, target, duration) {
    let start = 0;
    const step = Math.ceil(target / (duration / 16));
    const suffix = el.dataset.suffix || '';
    const timer = setInterval(() => {
      start += step;
      if (start >= target) {
        el.textContent = target.toLocaleString() + suffix;
        clearInterval(timer);
      } else {
        el.textContent = start.toLocaleString() + suffix;
      }
    }, 16);
  }

  const counters = document.querySelectorAll('.counter-num[data-target]');
  const counterObserver = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        const target = parseInt(e.target.dataset.target);
        animateCounter(e.target, target, 1200);
        counterObserver.unobserve(e.target);
      }
    });
  }, { threshold: 0.5 });
  counters.forEach(c => counterObserver.observe(c));

  // Waitlist form
  function handleSubmit(e) {
    e.preventDefault();
    const email = document.getElementById('emailInput').value;
    const note = document.getElementById('formNote');
    const btn = document.querySelector('.waitlist-btn');
    btn.textContent = '✓ You\'re In!';
    btn.style.background = '#4ade80';
    btn.style.color = '#0a0a0a';
    note.textContent = `We'll notify ${email} when AMINARA launches. Welcome to the family.`;
    note.style.color = '#c9a96e';
    document.getElementById('emailInput').value = '';
    document.getElementById('emailInput').disabled = true;
    setTimeout(() => {
      btn.textContent = 'Join Waitlist';
      btn.style.background = '';
      btn.style.color = '';
      document.getElementById('emailInput').disabled = false;
      note.textContent = 'No spam. Just the drop alert when we\'re ready.';
      note.style.color = '';
    }, 5000);
  }

  // Smooth scroll for anchor links
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      const target = document.querySelector(a.getAttribute('href'));
      if (target) {
        e.preventDefault();
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });
</script>
</body>
</html>
