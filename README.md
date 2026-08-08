<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.5">
  <title>Gudex Shop · Register to Enter</title>
  <style>
    /* ----- RESET & BASE ----- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
    }
    body {
      background: #f4f7fc;
      color: #0b1b2b;
      line-height: 1.5;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
      overflow: hidden;
    }
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 0 1.2rem;
      width: 100%;
    }
    a { text-decoration: none; color: #2563eb; }
    a:hover { color: #1d4ed8; }

    /* ----- HIDE MAIN CONTENT INITIALLY ----- */
    #mainContent {
      display: none;
    }
    #mainContent.visible {
      display: block;
    }

    /* ----- HEADER / NAV ----- */
    header {
      background: #ffffff;
      box-shadow: 0 4px 12px rgba(0,0,0,0.05);
      padding: 0.8rem 0;
      position: sticky;
      top: 0;
      z-index: 20;
      backdrop-filter: blur(6px);
      background: rgba(255,255,255,0.92);
    }
    .nav-wrapper {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.5rem;
    }
    .logo {
      font-size: 1.7rem;
      font-weight: 700;
      color: #0b1b2b;
    }
    .logo span { color: #2563eb; }
    .main-nav {
      display: flex;
      flex-wrap: wrap;
      gap: 1.2rem;
      align-items: center;
    }
    .main-nav a {
      font-weight: 500;
      color: #1e293b;
      padding: 0.3rem 0;
      border-bottom: 2px solid transparent;
      transition: 0.2s;
      font-size: 0.95rem;
      cursor: pointer;
    }
    .main-nav a:hover,
    .main-nav a.active {
      color: #2563eb;
      border-bottom-color: #2563eb;
    }
    .hamburger {
      display: none;
      font-size: 1.8rem;
      background: none;
      border: none;
      cursor: pointer;
      color: #1e293b;
    }

    /* ============================================
       REGISTRATION GATE - FULL SCREEN OVERLAY
       ============================================ */
    #registerGate {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.85);
      backdrop-filter: blur(12px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      padding: 1.5rem;
      transition: opacity 0.5s ease;
    }
    #registerGate.hidden {
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.5s ease;
    }
    #registerGate .gate-box {
      background: white;
      max-width: 440px;
      width: 100%;
      padding: 2.8rem 2.2rem;
      border-radius: 2.5rem;
      box-shadow: 0 30px 80px rgba(0,0,0,0.5);
      text-align: center;
      animation: fadeInUp 0.6s ease;
    }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(40px) scale(0.95); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    #registerGate .gate-box .gate-icon {
      font-size: 3.5rem;
      margin-bottom: 0.5rem;
    }
    #registerGate .gate-box h2 {
      font-size: 1.8rem;
      margin-bottom: 0.3rem;
      color: #0b1b2b;
    }
    #registerGate .gate-box p {
      color: #64748b;
      margin-bottom: 1.5rem;
      font-size: 0.95rem;
    }
    #registerGate .gate-box input {
      width: 100%;
      padding: 0.8rem 1rem;
      border: 2px solid #e2e8f0;
      border-radius: 14px;
      margin: 0.4rem 0;
      font-size: 1rem;
      transition: border 0.2s;
      background: #f8fafc;
    }
    #registerGate .gate-box input:focus {
      outline: none;
      border-color: #2563eb;
      background: white;
    }
    #registerGate .gate-box .btn-primary {
      width: 100%;
      margin-top: 0.8rem;
      padding: 0.9rem;
      font-size: 1.05rem;
    }
    .btn-primary {
      background: #2563eb;
      color: white;
      padding: 0.7rem 2.5rem;
      border: none;
      border-radius: 40px;
      font-weight: 600;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.2s;
    }
    .btn-primary:hover { background: #1d4ed8; transform: scale(1.02); }
    .btn-primary:active { transform: scale(0.98); }

    /* ----- PAGES ----- */
    .page { display: none; }
    #page-home { display: block; }

    /* ----- HERO ----- */
    .hero {
      background: linear-gradient(135deg, #dbeafe, #eff6ff);
      padding: 3rem 1.5rem;
      border-radius: 2rem;
      margin: 1.5rem 0 2rem;
      text-align: center;
    }
    .hero h1 { font-size: 2.6rem; margin-bottom: 0.5rem; }
    .hero p { font-size: 1.1rem; max-width: 600px; margin: 0 auto; color: #1e293b; }
    .hero .btn {
      display: inline-block;
      margin-top: 1.2rem;
      background: #2563eb;
      color: white;
      padding: 0.7rem 2.2rem;
      border-radius: 40px;
      font-weight: 600;
    }

    /* ----- GRID CARDS with images ----- */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 1.8rem;
      margin: 2rem 0;
    }
    .card {
      background: white;
      border-radius: 1.5rem;
      border: 1px solid #eef2f6;
      box-shadow: 0 4px 12px rgba(0,0,0,0.02);
      transition: 0.25s;
      overflow: hidden;
    }
    .card:hover { transform: translateY(-6px); border-color: #bdd3ff; box-shadow: 0 12px 28px rgba(37,99,235,0.08); }
    .card .card-img {
      width: 100%;
      height: 180px;
      object-fit: cover;
      display: block;
      background: #eef2f6;
    }
    .card .card-body {
      padding: 1.2rem 1.2rem 1.2rem;
    }
    .card .tag {
      font-size: 0.7rem;
      font-weight: 600;
      text-transform: uppercase;
      color: #2563eb;
      background: #e0edff;
      padding: 0.2rem 0.8rem;
      border-radius: 30px;
      display: inline-block;
      margin-bottom: 0.5rem;
    }
    .card .vip-tag {
      background: #fef3c7;
      color: #b45309;
    }
    .card h3 { font-size: 1.2rem; margin-bottom: 0.2rem; }
    .card p { color: #334155; font-size: 0.9rem; }
    .card .meta {
      margin-top: 0.7rem;
      font-size: 0.85rem;
      color: #64748b;
      border-top: 1px solid #eef2f6;
      padding-top: 0.6rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .card .btn-sm {
      background: #2563eb;
      color: white;
      padding: 0.3rem 1.2rem;
      border-radius: 30px;
      font-size: 0.8rem;
      font-weight: 600;
      border: none;
      cursor: pointer;
    }
    .card .btn-sm:hover { background: #1d4ed8; }
    .card .price-etb {
      font-weight: 700;
      color: #0b1b2b;
    }

    /* ----- SECTION TITLES ----- */
    .section-title {
      font-size: 2rem;
      font-weight: 600;
      margin: 2rem 0 0.5rem;
      border-bottom: 3px solid #e2e8f0;
      padding-bottom: 0.4rem;
    }

    /* ----- INFO BOX ----- */
    .info-box {
      background: white;
      border-radius: 2rem;
      padding: 2.5rem 2rem;
      margin: 2rem 0;
      border: 1px solid #eef2f6;
      box-shadow: 0 4px 16px rgba(0,0,0,0.02);
    }
    .info-box h2 { margin-bottom: 0.8rem; }
    .info-box p { max-width: 700px; color: #1e293b; font-size: 1.05rem; }
    .info-box .highlight {
      background: #f1f5f9;
      padding: 1.2rem;
      border-radius: 1.2rem;
      margin: 1rem 0;
    }
    .form-group {
      margin: 1.2rem 0;
    }
    .form-group label {
      display: block;
      font-weight: 500;
      margin-bottom: 0.2rem;
    }
    .form-group input, .form-group select {
      width: 100%;
      max-width: 400px;
      padding: 0.7rem 1rem;
      border: 1px solid #d1d9e6;
      border-radius: 12px;
      font-size: 1rem;
      background: white;
    }
    .form-group input:focus {
      outline: 2px solid #2563eb;
      border-color: transparent;
    }

    /* ----- FOOTER ----- */
    footer {
      margin-top: auto;
      background: white;
      border-top: 1px solid #e2e8f0;
      padding: 1.8rem 0 1.2rem;
    }
    .footer-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
    }
    .footer-nav a {
      color: #334155;
      margin-right: 1.5rem;
      font-weight: 450;
      font-size: 0.95rem;
      cursor: pointer;
    }
    .footer-nav a:hover { color: #2563eb; }
    .copy { color: #64748b; font-size: 0.9rem; }

    /* ----- RESPONSIVE ----- */
    @media (max-width: 768px) {
      .hamburger { display: block; }
      .main-nav {
        display: none;
        flex-direction: column;
        width: 100%;
        gap: 0.5rem;
        padding: 0.8rem 0;
      }
      .main-nav.open { display: flex; }
      .nav-wrapper { flex-wrap: wrap; }
      .hero h1 { font-size: 2rem; }
      .grid-3 { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 480px) {
      .grid-3 { grid-template-columns: 1fr; }
      .hero { padding: 2rem 1rem; }
      .info-box { padding: 1.5rem; }
      #registerGate .gate-box { padding: 1.8rem 1.2rem; }
      .card .card-img { height: 150px; }
    }
  </style>
</head>
<body>

<!-- ============================================
     REGISTRATION GATE - ALWAYS SHOWN FIRST
     ============================================ -->
<div id="registerGate">
  <div class="gate-box">
    <div class="gate-icon">🛍️</div>
    <h2>Welcome to Gudex Shop</h2>
    <p>⚠️ <strong>Registration Required</strong> — Please register to access all features.</p>
    <input type="text" id="regName" placeholder="Full Name" required autofocus />
    <input type="email" id="regEmail" placeholder="Email Address" required />
    <input type="password" id="regPass" placeholder="Password (min 6 chars)" required />
    <input type="text" id="regRef" placeholder="Referral code (optional)" />
    <button class="btn-primary" id="registerBtn">🔓 Register & Enter</button>
    <p style="margin-top:0.8rem; font-size:0.85rem; color:#94a3b8;">By registering you agree to our Privacy Policy.</p>
  </div>
</div>

<!-- ============================================
     MAIN CONTENT - HIDDEN UNTIL REGISTERED
     ============================================ -->
<div id="mainContent">

<header>
  <div class="container nav-wrapper">
    <div class="logo">🛍️ Gudex<span>Shop</span></div>
    <button class="hamburger" id="hamburgerBtn" aria-label="Menu">☰</button>
    <nav class="main-nav" id="mainNav">
      <a class="active" data-page="home">Home</a>
      <a data-page="tasks">Tasks</a>
      <a data-page="orders">Orders</a>
      <a data-page="invite">Invite</a>
      <a data-page="recharge">Recharge</a>
      <a data-page="contact">Contact</a>
      <a data-page="privacy">Privacy</a>
    </nav>
  </div>
</header>

<main class="container">
  <!-- ========== HOME ========== -->
  <section id="page-home" class="page">
    <div class="hero">
      <h1>Welcome to Gudex Shop</h1>
      <p>Complete tasks, earn Ethiopian Birr, and level up from VIP1 to VIP10.</p>
      <a class="btn" data-page="tasks">Start Earning</a>
    </div>
    <h2 class="section-title">🔥 Featured Products</h2>
    <div class="grid-3">
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1525547719571-a2d4ac8945e2?w=400&q=80" alt="Laptop" />
        <div class="card-body"><span class="tag">Tech</span><h3>Laptop</h3><p>Powerful, sleek, and portable.</p><div class="meta"><span class="price-etb">₿ 28,500</span><span>⭐ 4.8</span></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=400&q=80" alt="Smart Phone" />
        <div class="card-body"><span class="tag">Tech</span><h3>Smart Phone</h3><p>Latest Android with pro camera.</p><div class="meta"><span class="price-etb">₿ 16,200</span><span>⭐ 4.7</span></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400&q=80" alt="Headphones" />
        <div class="card-body"><span class="tag">Audio</span><h3>Headphones</h3><p>Wireless, noise-cancelling.</p><div class="meta"><span class="price-etb">₿ 4,500</span><span>⭐ 4.6</span></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&q=80" alt="Smart Watch" />
        <div class="card-body"><span class="tag">Wearable</span><h3>Smart Watch</h3><p>Track fitness & notifications.</p><div class="meta"><span class="price-etb">₿ 6,800</span><span>⭐ 4.5</span></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1555255707-c07966088b7b?w=400&q=80" alt="AI Assistant" />
        <div class="card-body"><span class="tag">AI</span><h3>AI Assistant</h3><p>Neural network powered.</p><div class="meta"><span class="price-etb">₿ 11,200</span><span>⭐ 4.9</span></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1507582020474-9a35b7d455d9?w=400&q=80" alt="Drone Pro" />
        <div class="card-body"><span class="tag">Gadget</span><h3>Drone Pro</h3><p>4K camera, GPS, foldable.</p><div class="meta"><span class="price-etb">₿ 19,500</span><span>⭐ 4.4</span></div></div>
      </div>
    </div>
  </section>

  <!-- ========== TASKS (VIP1–VIP10 with images) ========== -->
  <section id="page-tasks" class="page">
    <h2 class="section-title">📋 Tasks · Earn ETB</h2>
    <p style="color:#475569; margin-bottom:1rem;">Complete tasks to level up. Starting from VIP1 (98 ETB) up to VIP10.</p>
    <div class="grid-3">
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=400&q=80" alt="Welcome Task" />
        <div class="card-body"><span class="tag vip-tag">VIP1</span><h3>Welcome Task</h3><p>Watch intro video & confirm.</p><div class="meta"><span class="price-etb">98 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1611162616475-46b635cb6868?w=400&q=80" alt="Social Share" />
        <div class="card-body"><span class="tag vip-tag">VIP2</span><h3>Social Share</h3><p>Share our page on your feed.</p><div class="meta"><span class="price-etb">150 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1519389950473-47ba0277781c?w=400&q=80" alt="Product Review" />
        <div class="card-body"><span class="tag vip-tag">VIP3</span><h3>Product Review</h3><p>Write a review for any product.</p><div class="meta"><span class="price-etb">220 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1434030216411-0b793f4b4173?w=400&q=80" alt="Survey" />
        <div class="card-body"><span class="tag vip-tag">VIP4</span><h3>Survey</h3><p>Complete a 5-min survey.</p><div class="meta"><span class="price-etb">310 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1521791136064-7986c2920216?w=400&q=80" alt="Referral Quest" />
        <div class="card-body"><span class="tag vip-tag">VIP5</span><h3>Referral Quest</h3><p>Invite 2 friends to join.</p><div class="meta"><span class="price-etb">420 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1492619375914-88005aa9e8fb?w=400&q=80" alt="Content Creator" />
        <div class="card-body"><span class="tag vip-tag">VIP6</span><h3>Content Creator</h3><p>Create a short video about us.</p><div class="meta"><span class="price-etb">550 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1491438590914-bc09fcaaf77a?w=400&q=80" alt="Daily Check-in" />
        <div class="card-body"><span class="tag vip-tag">VIP7</span><h3>Daily Check-in</h3><p>Check in for 7 days straight.</p><div class="meta"><span class="price-etb">700 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1531482615713-2afd69097998?w=400&q=80" alt="Mega Survey" />
        <div class="card-body"><span class="tag vip-tag">VIP8</span><h3>Mega Survey</h3><p>Detailed 15-min survey.</p><div class="meta"><span class="price-etb">900 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1557804506-669a67965ba0?w=400&q=80" alt="Ambassador" />
        <div class="card-body"><span class="tag vip-tag">VIP9</span><h3>Ambassador</h3><p>Promote us on 3 platforms.</p><div class="meta"><span class="price-etb">1,200 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
      <div class="card">
        <img class="card-img" src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&q=80" alt="Master Task" />
        <div class="card-body"><span class="tag vip-tag">VIP10</span><h3>Master Task</h3><p>Complete all previous tasks.</p><div class="meta"><span class="price-etb">1,800 ETB</span><button class="btn-sm">Start</button></div></div>
      </div>
    </div>
    <div class="info-box" style="margin-top:1rem;">
      <p><strong>💰 Total earnings available:</strong> 6,348 ETB across all VIP levels.</p>
      <p style="font-size:0.95rem; color:#475569;">Your current level: <strong>VIP3</strong> · Next reward: 220 ETB</p>
    </div>
  </section>

  <!-- ========== ORDERS ========== -->
  <section id="page-orders" class="page">
    <h2 class="section-title">📦 Your Orders</h2>
    <div class="info-box">
      <p style="font-size:1.1rem;">You have <strong>3</strong> active orders.</p>
      <div style="margin-top:1rem; background:#f8fafc; padding:1rem; border-radius:1rem;">
        <div>✅ #ORD-001 · Laptop · 28,500 ETB · <span style="color:#2563eb;">Shipped</span></div>
        <div>✅ #ORD-002 · Headphones · 4,500 ETB · <span style="color:#2563eb;">Processing</span></div>
        <div>✅ #ORD-003 · Smart Watch · 6,800 ETB · <span style="color:#2563eb;">Delivered</span></div>
      </div>
    </div>
  </section>

  <!-- ========== INVITE ========== -->
  <section id="page-invite" class="page">
    <h2 class="section-title">🎉 Invite & Earn</h2>
    <div class="info-box" style="text-align:center;">
      <p style="font-size:1.3rem;">Share your referral link and earn <strong>150 ETB</strong> per friend!</p>
      <div style="background:#f1f5f9; padding:1.2rem; border-radius:1.5rem; margin:1.2rem 0;">
        <code style="font-size:1.2rem;">https://gudex.shop/ref/ANDU23</code>
        <button class="btn-primary" style="margin-left:0.5rem; padding:0.4rem 1.5rem;">Copy</button>
      </div>
      <p>👥 You've invited <strong>12</strong> friends · Earned <strong>1,800 ETB</strong></p>
    </div>
  </section>

  <!-- ========== RECHARGE & WITHDRAW ========== -->
  <section id="page-recharge" class="page">
    <h2 class="section-title">💰 Recharge & Withdraw</h2>
    <div class="grid-3" style="grid-template-columns:1fr 1fr;">
      <div class="info-box">
        <h3>💳 Recharge</h3>
        <div class="form-group"><label>Amount (ETB)</label><input type="number" placeholder="100" value="100" /></div>
        <div class="form-group"><label>Payment Method</label><select><option>Telebirr</option><option>Bank Transfer</option><option>PayPal</option></select></div>
        <button class="btn-primary">Recharge</button>
        <p style="margin-top:0.8rem; color:#475569;">Payment account: <strong>1000719830491</strong></p>
      </div>
      <div class="info-box">
        <h3>🏦 Withdraw</h3>
        <div class="form-group"><label>Amount (ETB)</label><input type="number" placeholder="200" /></div>
        <div class="form-group"><label>Account</label><input type="text" placeholder="Your bank/Telebirr" /></div>
        <button class="btn-primary">Withdraw</button>
        <p style="margin-top:0.8rem; color:#475569;">Min. withdraw: 100 ETB · Fee: 2%</p>
      </div>
    </div>
  </section>

  <!-- ========== CONTACT ========== -->
  <section id="page-contact" class="page">
    <h2 class="section-title">📬 Contact</h2>
    <div class="info-box">
      <p><strong>📞 Phone:</strong> <a href="tel:+251983693486">098 369 3486</a></p>
      <p><strong>✉️ Email:</strong> <a href="mailto:andualemandualem25@gmail.com">andualemandualem25@gmail.com</a></p>
      <p><strong>📍 Address:</strong> Addis Ababa, Ethiopia · Bole Sub-city</p>
      <div class="highlight"><p>📌 We respond within 24 hours.</p></div>
    </div>
  </section>

  <!-- ========== PRIVACY & POLICY ========== -->
  <section id="page-privacy" class="page">
    <h2 class="section-title">🔐 Privacy & Policy</h2>
    <div class="info-box">
      <h3>Data Protection</h3>
      <p>We value your privacy. Your data is encrypted and never shared with third parties without consent.</p>
      <h3 style="margin-top:1.2rem;">Cookies</h3>
      <p>We use cookies to improve your experience. You can opt-out anytime.</p>
      <h3 style="margin-top:1.2rem;">Payment Security</h3>
      <p>All transactions are secured via SSL. Payment account: <strong>1000719830491</strong></p>
      <p style="margin-top:0.8rem; background:#f1f5f9; padding:0.8rem; border-radius:0.8rem;">Last updated: August 2026</p>
    </div>
  </section>
</main>

<footer>
  <div class="container footer-grid">
    <div class="footer-nav">
      <a data-page="home">Home</a>
      <a data-page="tasks">Tasks</a>
      <a data-page="orders">Orders</a>
      <a data-page="invite">Invite</a>
      <a data-page="recharge">Recharge</a>
      <a data-page="contact">Contact</a>
      <a data-page="privacy">Privacy</a>
    </div>
    <div class="copy">© 2026 Gudex Shop · All Rights Reserved</div>
  </div>
</footer>

</div> <!-- end mainContent -->

<script>
  (function() {
    'use strict';

    // =============================================
    // REGISTRATION GATE - ALWAYS SHOW ON LOAD
    // =============================================
    const gate = document.getElementById('registerGate');
    const mainContent = document.getElementById('mainContent');
    const registerBtn = document.getElementById('registerBtn');
    const regName = document.getElementById('regName');
    const regEmail = document.getElementById('regEmail');
    const regPass = document.getElementById('regPass');
    const regRef = document.getElementById('regRef');

    // ALWAYS show gate on load - no session check!
    gate.classList.remove('hidden');
    mainContent.classList.remove('visible');
    document.body.style.overflow = 'hidden';

    // Register function
    function handleRegister() {
      const name = regName.value.trim();
      const email = regEmail.value.trim();
      const pass = regPass.value.trim();

      if (!name) { 
        alert('⚠️ Please enter your full name.'); 
        regName.focus(); 
        return; 
      }
      if (!email) { 
        alert('⚠️ Please enter your email address.'); 
        regEmail.focus(); 
        return; 
      }
      if (!email.includes('@')) {
        alert('⚠️ Please enter a valid email address.');
        regEmail.focus();
        return;
      }
      if (!pass || pass.length < 6) { 
        alert('⚠️ Password must be at least 6 characters.'); 
        regPass.focus(); 
        return; 
      }

      // Save to session storage (optional - for display purposes)
      sessionStorage.setItem('gudexUser', name);
      sessionStorage.setItem('gudexEmail', email);
      if (regRef.value.trim()) {
        sessionStorage.setItem('gudexRef', regRef.value.trim());
      }

      // Hide gate, show content
      gate.classList.add('hidden');
      mainContent.classList.add('visible');
      document.body.style.overflow = 'auto';

      // Welcome message
      alert('✅ Registration successful! Welcome ' + name + '!\n\nStart earning ETHIOPIAN BIRR by completing tasks!');

      console.log('User registered:', name, email);
    }

    // Register button click
    registerBtn.addEventListener('click', handleRegister);

    // Enter key on any input field
    document.querySelectorAll('#registerGate input').forEach(inp => {
      inp.addEventListener('keydown', function(e) {
        if (e.key === 'Enter') {
          e.preventDefault();
          handleRegister();
        }
      });
    });

    // =============================================
    // NAVIGATION
    // =============================================
    const navLinks = document.querySelectorAll('.main-nav a[data-page], .footer-nav a[data-page]');
    const pages = {
      home: document.getElementById('page-home'),
      tasks: document.getElementById('page-tasks'),
      orders: document.getElementById('page-orders'),
      invite: document.getElementById('page-invite'),
      recharge: document.getElementById('page-recharge'),
      contact: document.getElementById('page-contact'),
      privacy: document.getElementById('page-privacy')
    };

    document.querySelector('.hero .btn[data-page]')?.addEventListener('click', function(e) {
      e.preventDefault();
      const page = this.getAttribute('data-page');
      if (page) switchPage(page);
    });

    function switchPage(pageId) {
      Object.values(pages).forEach(p => { if (p) p.style.display = 'none'; });
      if (pages[pageId]) pages[pageId].style.display = 'block';
      document.querySelectorAll('.main-nav a, .footer-nav a').forEach(a => {
        a.classList.remove('active');
        if (a.getAttribute('data-page') === pageId) a.classList.add('active');
      });
      const names = { home:'Home', tasks:'Tasks', orders:'Orders', invite:'Invite', recharge:'Recharge', contact:'Contact', privacy:'Privacy' };
      document.title = 'Gudex Shop · ' + (names[pageId] || 'App');
      document.getElementById('mainNav').classList.remove('open');
    }

    navLinks.forEach(link => {
      link.addEventListener('click', function(e) {
        e.preventDefault();
        const page = this.getAttribute('data-page');
        if (page) switchPage(page);
      });
    });

    // Hamburger
    document.getElementById('hamburgerBtn').addEventListener('click', function() {
      document.getElementById('mainNav').classList.toggle('open');
    });

    // Task buttons
    document.querySelectorAll('.card .btn-sm').forEach(btn => {
      btn.addEventListener('click', function(e) {
        e.stopPropagation();
        alert('✅ Task started! (demo)');
      });
    });

    // Copy referral
    document.querySelector('#page-invite .btn-primary')?.addEventListener('click', function() {
      const code = document.querySelector('#page-invite code');
      if (code) {
        navigator.clipboard?.writeText(code.textContent).then(() => {
          alert('📋 Referral link copied!');
        }).catch(() => {
          alert('📋 Select and copy the link manually.');
        });
      }
    });

    // Default page
    switchPage('home');
    console.log('✅ Gudex Shop - Registration ALWAYS required on load!');
  })();
</script>
</body>
</html>
