
# Vou reconstruir o HTML de forma mais limpa, evitando surrogates

html_content = r'''<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Toxinha Salgados - Encomendas Para Festas | Franca-SP</title>
  <meta name="description" content="Toxinha Salgados - O melhor salgado de Franca! Encomendas para festas, esfihas, pastéis e salgados fresquinhos. Peça online ou pelo WhatsApp (16) 99989-0844.">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --vermelho: #C62828;
      --vermelho-escuro: #8E0000;
      --amarelo: #FFC107;
      --amarelo-claro: #FFE082;
      --branco: #FFFFFF;
      --cinza: #F5F5F5;
      --cinza-escuro: #333333;
      --verde: #2E7D32;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { font-family: 'Poppins', sans-serif; background: var(--cinza); color: var(--cinza-escuro); overflow-x: hidden; }
    
    .header {
      position: fixed; top: 0; left: 0; width: 100%; z-index: 1000;
      background: linear-gradient(135deg, var(--vermelho) 0%, var(--vermelho-escuro) 100%);
      padding: 12px 24px; display: flex; justify-content: space-between; align-items: center;
      box-shadow: 0 4px 20px rgba(198,40,40,0.3);
      animation: slideDown 0.8s ease-out;
    }
    @keyframes slideDown { from { transform: translateY(-100%); } to { transform: translateY(0); } }
    
    .logo-area { display: flex; align-items: center; gap: 12px; }
    .logo-icon {
      width: 48px; height: 48px; background: var(--amarelo); border-radius: 50%;
      display: flex; align-items: center; justify-content: center; font-size: 28px;
      animation: pulse 2s infinite;
    }
    @keyframes pulse { 0%,100%{transform:scale(1)} 50%{transform:scale(1.1)} }
    .logo-text h1 { font-size: 1.3rem; color: var(--branco); font-weight: 900; line-height: 1.1; }
    .logo-text span { font-size: 0.75rem; color: var(--amarelo-claro); font-weight: 400; }
    
    .nav-links { display: flex; gap: 24px; list-style: none; }
    .nav-links a {
      color: var(--branco); text-decoration: none; font-weight: 600; font-size: 0.9rem;
      position: relative; transition: color 0.3s;
    }
    .nav-links a::after {
      content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 2px;
      background: var(--amarelo); transition: width 0.3s;
    }
    .nav-links a:hover::after { width: 100%; }
    .nav-links a:hover { color: var(--amarelo); }
    
    .cart-btn {
      background: var(--amarelo); border: none; padding: 10px 20px; border-radius: 30px;
      font-weight: 700; color: var(--vermelho-escuro); cursor: pointer; display: flex; align-items: center; gap: 8px;
      transition: all 0.3s; position: relative;
    }
    .cart-btn:hover { transform: scale(1.05); box-shadow: 0 4px 15px rgba(255,193,7,0.4); }
    .cart-count {
      position: absolute; top: -8px; right: -8px; background: var(--vermelho); color: var(--branco);
      width: 22px; height: 22px; border-radius: 50%; font-size: 0.75rem; display: flex;
      align-items: center; justify-content: center;
    }
    
    .hero {
      margin-top: 72px; min-height: 85vh; display: flex; align-items: center; justify-content: center;
      background: linear-gradient(135deg, var(--vermelho-escuro) 0%, var(--vermelho) 50%, #B71C1C 100%);
      position: relative; overflow: hidden;
    }
    .hero::before {
      content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%;
      background: radial-gradient(circle, rgba(255,193,7,0.1) 0%, transparent 70%);
      animation: rotate 20s linear infinite;
    }
    @keyframes rotate { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
    
    .hero-content { text-align: center; color: var(--branco); position: relative; z-index: 2; padding: 40px; }
    .hero-badge {
      display: inline-block; background: var(--amarelo); color: var(--vermelho-escuro);
      padding: 8px 24px; border-radius: 30px; font-weight: 700; font-size: 0.85rem;
      margin-bottom: 24px; animation: fadeInUp 1s ease-out 0.3s both;
    }
    .hero h2 { font-size: 3.5rem; font-weight: 900; margin-bottom: 16px; line-height: 1.1; animation: fadeInUp 1s ease-out 0.5s both; }
    .hero p { font-size: 1.2rem; margin-bottom: 32px; opacity: 0.9; animation: fadeInUp 1s ease-out 0.7s both; }
    .hero-btns { display: flex; gap: 16px; justify-content: center; animation: fadeInUp 1s ease-out 0.9s both; }
    
    @keyframes fadeInUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
    
    .btn-primary {
      background: var(--amarelo); color: var(--vermelho-escuro); padding: 16px 40px; border-radius: 50px;
      font-weight: 700; font-size: 1rem; border: none; cursor: pointer; text-decoration: none;
      transition: all 0.3s; display: inline-flex; align-items: center; gap: 10px;
    }
    .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 10px 30px rgba(255,193,7,0.4); }
    .btn-secondary {
      background: transparent; color: var(--branco); padding: 16px 40px; border-radius: 50px;
      font-weight: 700; font-size: 1rem; border: 2px solid var(--branco); cursor: pointer; text-decoration: none;
      transition: all 0.3s; display: inline-flex; align-items: center; gap: 10px;
    }
    .btn-secondary:hover { background: var(--branco); color: var(--vermelho); }
    
    .floating-emoji {
      position: absolute; font-size: 3rem; opacity: 0.15; animation: float 6s ease-in-out infinite;
    }
    @keyframes float { 0%,100%{transform:translateY(0) rotate(0deg)} 50%{transform:translateY(-20px) rotate(10deg)} }
    .fe1 { top: 15%; left: 10%; animation-delay: 0s; }
    .fe2 { top: 25%; right: 15%; animation-delay: 1s; }
    .fe3 { bottom: 20%; left: 20%; animation-delay: 2s; }
    .fe4 { bottom: 30%; right: 10%; animation-delay: 3s; }
    
    .highlights { padding: 60px 24px; background: var(--branco); }
    .container { max-width: 1200px; margin: 0 auto; }
    .section-title { text-align: center; margin-bottom: 48px; }
    .section-title h3 { font-size: 2rem; font-weight: 900; color: var(--vermelho-escuro); margin-bottom: 8px; }
    .section-title p { color: #666; font-size: 1rem; }
    
    .highlights-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 24px;
    }
    .highlight-card {
      background: var(--cinza); padding: 32px 24px; border-radius: 20px; text-align: center;
      transition: all 0.4s; border: 2px solid transparent; cursor: default;
    }
    .highlight-card:hover { transform: translateY(-8px); border-color: var(--vermelho); box-shadow: 0 15px 40px rgba(198,40,40,0.1); }
    .highlight-icon { font-size: 3rem; margin-bottom: 16px; }
    .highlight-card h4 { font-size: 1.1rem; font-weight: 700; color: var(--cinza-escuro); margin-bottom: 8px; }
    .highlight-card p { font-size: 0.9rem; color: #666; }
    
    .menu-section { padding: 60px 24px; background: linear-gradient(180deg, var(--cinza) 0%, var(--branco) 100%); }
    .menu-tabs { display: flex; justify-content: center; gap: 12px; margin-bottom: 40px; flex-wrap: wrap; }
    .menu-tab {
      padding: 12px 28px; border-radius: 30px; border: 2px solid var(--vermelho); background: var(--branco);
      color: var(--vermelho); font-weight: 700; cursor: pointer; transition: all 0.3s; font-family: 'Poppins', sans-serif;
    }
    .menu-tab.active { background: var(--vermelho); color: var(--branco); }
    .menu-tab:hover:not(.active) { background: var(--vermelho); color: var(--branco); }
    
    .menu-grid {
      display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 24px;
    }
    .menu-item {
      background: var(--branco); border-radius: 20px; overflow: hidden;
      box-shadow: 0 4px 15px rgba(0,0,0,0.08); transition: all 0.4s; position: relative;
    }
    .menu-item:hover { transform: translateY(-8px); box-shadow: 0 20px 50px rgba(0,0,0,0.15); }
    .menu-item-img {
      height: 180px; background: linear-gradient(135deg, var(--amarelo-claro) 0%, var(--amarelo) 100%);
      display: flex; align-items: center; justify-content: center; font-size: 4rem; position: relative;
    }
    .menu-item-badge {
      position: absolute; top: 12px; left: 12px; background: var(--vermelho); color: var(--branco);
      padding: 4px 12px; border-radius: 20px; font-size: 0.7rem; font-weight: 700;
    }
    .menu-item-info { padding: 20px; }
    .menu-item-info h4 { font-size: 1.1rem; font-weight: 700; margin-bottom: 6px; }
    .menu-item-info p { font-size: 0.85rem; color: #666; margin-bottom: 12px; }
    .menu-item-footer { display: flex; justify-content: space-between; align-items: center; }
    .menu-price { font-size: 1.3rem; font-weight: 900; color: var(--vermelho); }
    .add-btn {
      background: var(--vermelho); color: var(--branco); border: none; width: 40px; height: 40px;
      border-radius: 50%; font-size: 1.3rem; cursor: pointer; transition: all 0.3s; display: flex;
      align-items: center; justify-content: center;
    }
    .add-btn:hover { background: var(--vermelho-escuro); transform: scale(1.1); }
    .qty-control { display: flex; align-items: center; gap: 8px; }
    .qty-control button {
      width: 32px; height: 32px; border-radius: 50%; border: 2px solid var(--vermelho);
      background: var(--branco); color: var(--vermelho); font-weight: 700; cursor: pointer;
    }
    .qty-control span { font-weight: 700; min-width: 24px; text-align: center; }
    
    .about-section { padding: 60px 24px; background: var(--vermelho-escuro); color: var(--branco); }
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: center; }
    .about-text h3 { font-size: 2rem; font-weight: 900; margin-bottom: 16px; }
    .about-text p { font-size: 1rem; line-height: 1.7; opacity: 0.9; margin-bottom: 24px; }
    .about-stats { display: flex; gap: 32px; }
    .stat { text-align: center; }
    .stat-number { font-size: 2.5rem; font-weight: 900; color: var(--amarelo); }
    .stat-label { font-size: 0.85rem; opacity: 0.8; }
    .about-visual {
      background: rgba(255,255,255,0.1); border-radius: 30px; padding: 40px;
      backdrop-filter: blur(10px); text-align: center;
    }
    .about-visual .big-emoji { font-size: 8rem; animation: bounce 2s infinite; }
    @keyframes bounce { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-20px)} }
    
    .reviews-section { padding: 60px 24px; background: var(--cinza); }
    .reviews-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 24px;
    }
    .review-card {
      background: var(--branco); padding: 28px; border-radius: 20px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.05); transition: all 0.3s;
    }
    .review-card:hover { transform: translateY(-5px); box-shadow: 0 15px 40px rgba(0,0,0,0.1); }
    .review-stars { color: var(--amarelo); font-size: 1.2rem; margin-bottom: 12px; }
    .review-text { font-size: 0.95rem; color: #555; line-height: 1.6; margin-bottom: 16px; }
    .review-author { display: flex; align-items: center; gap: 12px; }
    .review-avatar {
      width: 44px; height: 44px; border-radius: 50%; background: linear-gradient(135deg, var(--vermelho), var(--amarelo));
      display: flex; align-items: center; justify-content: center; color: var(--branco); font-weight: 700; font-size: 1.1rem;
    }
    .review-author-info h5 { font-size: 0.95rem; font-weight: 700; }
    .review-author-info span { font-size: 0.8rem; color: #888; }
    
    .cart-overlay {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5);
      z-index: 2000; opacity: 0; visibility: hidden; transition: all 0.3s;
    }
    .cart-overlay.open { opacity: 1; visibility: visible; }
    .cart-sidebar {
      position: fixed; top: 0; right: -420px; width: 420px; max-width: 100%; height: 100%;
      background: var(--branco); z-index: 2001; transition: right 0.4s ease; display: flex; flex-direction: column;
      box-shadow: -10px 0 40px rgba(0,0,0,0.2);
    }
    .cart-sidebar.open { right: 0; }
    .cart-header {
      padding: 24px; background: linear-gradient(135deg, var(--vermelho), var(--vermelho-escuro));
      color: var(--branco); display: flex; justify-content: space-between; align-items: center;
    }
    .cart-header h3 { font-size: 1.2rem; font-weight: 700; }
    .close-cart { background: none; border: none; color: var(--branco); font-size: 1.5rem; cursor: pointer; }
    .cart-items { flex: 1; overflow-y: auto; padding: 20px; }
    .cart-empty { text-align: center; padding: 60px 20px; color: #999; }
    .cart-empty .big-icon { font-size: 4rem; margin-bottom: 16px; }
    .cart-item {
      display: flex; align-items: center; gap: 12px; padding: 16px; background: var(--cinza);
      border-radius: 16px; margin-bottom: 12px;
    }
    .cart-item-img { width: 60px; height: 60px; border-radius: 12px; background: var(--amarelo-claro);
      display: flex; align-items: center; justify-content: center; font-size: 1.8rem; flex-shrink: 0;
    }
    .cart-item-info { flex: 1; }
    .cart-item-info h5 { font-size: 0.95rem; font-weight: 700; }
    .cart-item-info .item-price { color: var(--vermelho); font-weight: 700; font-size: 0.9rem; }
    .remove-item { background: none; border: none; color: #999; cursor: pointer; font-size: 1.2rem; transition: color 0.2s; }
    .remove-item:hover { color: var(--vermelho); }
    .cart-footer { padding: 24px; border-top: 1px solid #eee; }
    .cart-total { display: flex; justify-content: space-between; font-size: 1.2rem; font-weight: 700; margin-bottom: 16px; }
    .cart-total span:last-child { color: var(--vermelho); }
    .checkout-btn {
      width: 100%; padding: 16px; background: var(--verde); color: var(--branco); border: none;
      border-radius: 16px; font-size: 1rem; font-weight: 700; cursor: pointer; transition: all 0.3s;
      display: flex; align-items: center; justify-content: center; gap: 10px;
    }
    .checkout-btn:hover { background: #1B5E20; transform: scale(1.02); }
    
    .modal-overlay {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6);
      z-index: 3000; display: flex; align-items: center; justify-content: center;
      opacity: 0; visibility: hidden; transition: all 0.3s;
    }
    .modal-overlay.open { opacity: 1; visibility: visible; }
    .modal {
      background: var(--branco); border-radius: 24px; width: 90%; max-width: 500px; max-height: 90vh;
      overflow-y: auto; padding: 32px; transform: scale(0.9); transition: transform 0.3s;
    }
    .modal-overlay.open .modal { transform: scale(1); }
    .modal h3 { font-size: 1.4rem; font-weight: 900; margin-bottom: 24px; color: var(--vermelho-escuro); text-align: center; }
    .form-group { margin-bottom: 16px; }
    .form-group label { display: block; font-size: 0.85rem; font-weight: 600; margin-bottom: 6px; color: #555; }
    .form-group input, .form-group textarea, .form-group select {
      width: 100%; padding: 14px 16px; border: 2px solid #e0e0e0; border-radius: 12px;
      font-family: 'Poppins', sans-serif; font-size: 0.95rem; transition: border-color 0.3s;
    }
    .form-group input:focus, .form-group textarea:focus, .form-group select:focus {
      outline: none; border-color: var(--vermelho);
    }
    .form-group textarea { resize: vertical; min-height: 80px; }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .modal-btns { display: flex; gap: 12px; margin-top: 24px; }
    .modal-btns button { flex: 1; padding: 14px; border-radius: 12px; font-weight: 700; cursor: pointer; font-family: 'Poppins', sans-serif; }
    .btn-cancel { background: #eee; color: #555; border: none; }
    .btn-confirm { background: var(--vermelho); color: var(--branco); border: none; }
    .btn-confirm:hover { background: var(--vermelho-escuro); }
    
    .confirm-overlay {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7);
      z-index: 4000; display: flex; align-items: center; justify-content: center;
      opacity: 0; visibility: hidden; transition: all 0.3s;
    }
    .confirm-overlay.open { opacity: 1; visibility: visible; }
    .confirm-box {
      background: var(--branco); border-radius: 30px; padding: 48px; text-align: center; max-width: 400px;
      transform: scale(0.8); transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    .confirm-overlay.open .confirm-box { transform: scale(1); }
    .confirm-box .check-icon { font-size: 5rem; margin-bottom: 16px; }
    .confirm-box h3 { font-size: 1.5rem; font-weight: 900; color: var(--verde); margin-bottom: 12px; }
    .confirm-box p { color: #666; margin-bottom: 24px; }
    .confirm-box .order-num { background: var(--cinza); padding: 12px 24px; border-radius: 12px; font-weight: 700; color: var(--vermelho-escuro); display: inline-block; margin-bottom: 20px; }
    
    .footer {
      background: var(--cinza-escuro); color: var(--branco); padding: 48px 24px 24px;
    }
    .footer-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 32px; max-width: 1200px; margin: 0 auto 32px; }
    .footer-col h4 { font-size: 1.1rem; font-weight: 700; margin-bottom: 16px; color: var(--amarelo); }
    .footer-col p, .footer-col a { font-size: 0.9rem; color: #aaa; line-height: 1.8; text-decoration: none; display: block; transition: color 0.3s; }
    .footer-col a:hover { color: var(--amarelo); }
    .footer-bottom { text-align: center; padding-top: 24px; border-top: 1px solid #444; color: #666; font-size: 0.85rem; }
    
    @media (max-width: 768px) {
      .nav-links { display: none; }
      .hero h2 { font-size: 2.2rem; }
      .about-grid { grid-template-columns: 1fr; }
      .cart-sidebar { width: 100%; }
      .hero-btns { flex-direction: column; }
      .btn-primary, .btn-secondary { width: 100%; justify-content: center; }
    }
    
    .reveal { opacity: 0; transform: translateY(40px); transition: all 0.8s ease-out; }
    .reveal.visible { opacity: 1; transform: translateY(0); }
  </style>
</head>
<body>

<header class="header">
  <div class="logo-area">
    <div class="logo-icon">&#129379;</div>
    <div class="logo-text">
      <h1>TOXINHA SALGADOS</h1>
      <span>Encomendas Para Festas</span>
    </div>
  </div>
  <ul class="nav-links">
    <li><a href="#inicio">Inicio</a></li>
    <li><a href="#cardapio">Cardapio</a></li>
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#avaliacoes">Avaliacoes</a></li>
    <li><a href="#contato">Contato</a></li>
  </ul>
  <button class="cart-btn" onclick="toggleCart()">
    &#128722; Carrinho
    <span class="cart-count" id="cartCount">0</span>
  </button>
</header>

<section class="hero" id="inicio">
  <div class="floating-emoji fe1">&#129379;</div>
  <div class="floating-emoji fe2">&#127829;</div>
  <div class="floating-emoji fe3">&#127789;</div>
  <div class="floating-emoji fe4">&#129360;</div>
  <div class="hero-content">
    <div class="hero-badge">&#11088; 4,7 (37 avaliacoes)</div>
    <h2>O Melhor Salgado<br>de Franca!</h2>
    <p>Salgados fresquinhos, preco justo e entrega rapida.<br>Ideal para festas, eventos e aquele lanche especial.</p>
    <div class="hero-btns">
      <a href="#cardapio" class="btn-primary">&#128203; Ver Cardapio</a>
      <a href="https://wa.me/5516999890844" target="_blank" class="btn-secondary">&#128241; Pedir pelo WhatsApp</a>
    </div>
  </div>
</section>

<section class="highlights">
  <div class="container">
    <div class="section-title reveal">
      <h3>Por que escolher a Toxinha?</h3>
      <p>Qualidade e sabor que voce so encontra aqui</p>
    </div>
    <div class="highlights-grid">
      <div class="highlight-card reveal">
        <div class="highlight-icon">&#128293;</div>
        <h4>Sempre Frescos</h4>
        <p>Salgados preparados na hora do pedido, garantindo maxima qualidade e sabor.</p>
      </div>
      <div class="highlight-card reveal">
        <div class="highlight-icon">&#128176;</div>
        <h4>Preco Justo</h4>
        <p>De R$ 1 a R$ 20 por pessoa. Otimo custo-beneficio para qualquer ocasiao.</p>
      </div>
      <div class="highlight-card reveal">
        <div class="highlight-icon">&#128663;</div>
        <h4>Drive-Through</h4>
        <p>Retire sem sair do carro. Tambem fazemos entrega e refeicao no local.</p>
      </div>
      <div class="highlight-card reveal">
        <div class="highlight-icon">&#127881;</div>
        <h4>Encomendas para Festas</h4>
        <p>Atendemos grandes quantidades para aniversarios, confraternizacoes e eventos.</p>
      </div>
    </div>
  </div>
</section>

<section class="menu-section" id="cardapio">
  <div class="container">
    <div class="section-title reveal">
      <h3>Nosso Cardapio</h3>
      <p>Escolha seus favoritos e faca seu pedido online</p>
    </div>
    <div class="menu-tabs reveal">
      <button class="menu-tab active" onclick="filterMenu('todos', this)">Todos</button>
      <button class="menu-tab" onclick="filterMenu('salgados', this)">Salgados</button>
      <button class="menu-tab" onclick="filterMenu('esfihas', this)">Esfihas</button>
      <button class="menu-tab" onclick="filterMenu('pasteis', this)">Pasteis</button>
      <button class="menu-tab" onclick="filterMenu('bebidas', this)">Bebidas</button>
    </div>
    <div class="menu-grid" id="menuGrid"></div>
  </div>
</section>

<section class="about-section" id="sobre">
  <div class="container">
    <div class="about-grid">
      <div class="about-text reveal">
        <h3>Sobre a Toxinha Salgados</h3>
        <p>Localizada na Av. Ricarte Soares Silva, 1271, no bairro Cambui em Franca/SP, a Toxinha Salgados e referencia em salgados deliciosos e atendimento de qualidade. Somos especialistas em encomendas para festas e eventos, oferecendo uma variedade de salgados, esfihas, pasteis e bebidas.</p>
        <p>Funcionamos de segunda a sabado, com opcoes de retirada no local, drive-through e entrega. Nosso compromisso e levar sabor e satisfacao para cada cliente!</p>
        <div class="about-stats">
          <div class="stat">
            <div class="stat-number">4.7</div>
            <div class="stat-label">Avaliacao Media</div>
          </div>
          <div class="stat">
            <div class="stat-number">37+</div>
            <div class="stat-label">Avaliacoes</div>
          </div>
          <div class="stat">
            <div class="stat-number">500+</div>
            <div class="stat-label">Salgados/Encomenda</div>
          </div>
        </div>
      </div>
      <div class="about-visual reveal">
        <div class="big-emoji">&#129379;</div>
        <p style="margin-top:16px; font-size:1.1rem; font-weight:600;">Tradicao e sabor desde sempre!</p>
      </div>
    </div>
  </div>
</section>

<section class="reviews-section" id="avaliacoes">
  <div class="container">
    <div class="section-title reveal">
      <h3>O que nossos clientes dizem</h3>
      <p>Avaliacoes reais do Google Maps</p>
    </div>
    <div class="reviews-grid">
      <div class="review-card reveal">
        <div class="review-stars">&#11088;&#11088;&#11088;&#11088;&#11088;</div>
        <p class="review-text">"Se voce procura um salgado delicioso, com bons ingredientes esse e o lugar! Os salgados sao uma delicia e o preco melhor ainda!"</p>
        <div class="review-author">
          <div class="review-avatar">DF</div>
          <div class="review-author-info">
            <h5>Dan Ferre</h5>
            <span>Local Guide - 120 avaliacoes</span>
          </div>
        </div>
      </div>
      <div class="review-card reveal">
        <div class="review-stars">&#11088;&#11088;&#11088;&#11088;&#11088;</div>
        <p class="review-text">"Otima qualidade, sempre salgados frescos. Falta variedade nos produtos e nas bebidas! Preco por peca excelente."</p>
        <div class="review-author">
          <div class="review-avatar">FF</div>
          <div class="review-author-info">
            <h5>Facilit Franca</h5>
            <span>15 avaliacoes</span>
          </div>
        </div>
      </div>
      <div class="review-card reveal">
        <div class="review-stars">&#11088;&#11088;&#11088;&#11088;&#11088;</div>
        <p class="review-text">"Excelente atendimento, sem demora nos pedidos, precos muito bons. Pastel delicioso e preco bom!"</p>
        <div class="review-author">
          <div class="review-avatar">IA</div>
          <div class="review-author-info">
            <h5>Isabela Avila</h5>
            <span>3 avaliacoes - 21 fotos</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<footer class="footer" id="contato">
  <div class="footer-grid">
    <div class="footer-col">
      <h4>&#128205; Endereco</h4>
      <p>Av. Ricarte Soares Silva, 1271<br>Cambui, Franca - SP<br>CEP: 14409-648</p>
      <p style="margin-top:8px;"><a href="https://maps.google.com/?q=Av.+Ricarte+Soares+Silva,+1271+-+Cambui,+Franca+-+SP" target="_blank">&#128506; Ver no Google Maps</a></p>
    </div>
    <div class="footer-col">
      <h4>&#128222; Contato</h4>
      <a href="tel:+5516999890844">(16) 99989-0844</a>
      <a href="https://wa.me/5516999890844" target="_blank">&#128172; WhatsApp</a>
      <p style="margin-top:8px;">Funcionamento: Seg a Sab<br>Aberto agora - Fecha 18:30</p>
    </div>
    <div class="footer-col">
      <h4>&#128722; Servicos</h4>
      <p>&#9989; Refeicao no local</p>
      <p>&#9989; Drive-through</p>
      <p>&#9989; Entrega</p>
      <p>&#9989; Encomendas para festas</p>
    </div>
    <div class="footer-col">
      <h4>&#128179; Pagamento</h4>
      <p>&#128181; Dinheiro</p>
      <p>&#128179; Cartao de Debito</p>
      <p>&#128179; Cartao de Credito</p>
      <p>&#128241; Pix</p>
    </div>
  </div>
  <div class="footer-bottom">
    <p>&#169; 2026 Toxinha Salgados - Todos os direitos reservados | Franca - SP</p>
  </div>
</footer>

<div class="cart-overlay" id="cartOverlay" onclick="toggleCart()"></div>
<div class="cart-sidebar" id="cartSidebar">
  <div class="cart-header">
    <h3>&#128722; Seu Carrinho</h3>
    <button class="close-cart" onclick="toggleCart()">&#10005;</button>
  </div>
  <div class="cart-items" id="cartItems">
    <div class="cart-empty">
      <div class="big-icon">&#128722;</div>
      <p>Seu carrinho esta vazio</p>
      <p style="font-size:0.85rem;">Adicione itens do cardapio!</p>
    </div>
  </div>
  <div class="cart-footer">
    <div class="cart-total">
      <span>Total:</span>
      <span id="cartTotal">R$ 0,00</span>
    </div>
    <button class="checkout-btn" onclick="openCheckout()">
      &#128242; Finalizar Pedido no WhatsApp
    </button>
  </div>
</div>

<div class="modal-overlay" id="checkoutModal">
  <div class="modal">
    <h3>&#128203; Finalizar Pedido</h3>
    <div class="form-group">
      <label>Nome completo</label>
      <input type="text" id="custName" placeholder="Seu nome">
    </div>
    <div class="form-group">
      <label>Telefone</label>
      <input type="tel" id="custPhone" placeholder="(16) 99999-9999">
    </div>
    <div class="form-row">
      <div class="form-group">
        <label>Tipo de entrega</label>
        <select id="deliveryType">
          <option value="retirada">Retirada no Local</option>
          <option value="entrega">Entrega</option>
          <option value="drive">Drive-Through</option>
        </select>
      </div>
      <div class="form-group">
        <label>Data/Horario desejado</label>
        <input type="datetime-local" id="deliveryTime">
      </div>
    </div>
    <div class="form-group">
      <label>Endereco (se for entrega)</label>
      <textarea id="custAddress" placeholder="Rua, numero, bairro..."></textarea>
    </div>
    <div class="form-group">
      <label>Observacoes</label>
      <textarea id="custNotes" placeholder="Alguma observacao especial?"></textarea>
    </div>
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeCheckout()">Cancelar</button>
      <button class="btn-confirm" onclick="confirmOrder()">Confirmar Pedido</button>
    </div>
  </div>
</div>

<div class="confirm-overlay" id="confirmOverlay">
  <div class="confirm-box">
    <div class="check-icon">&#9989;</div>
    <h3>Pedido Enviado!</h3>
    <p>Seu pedido foi enviado via WhatsApp. Aguarde nossa confirmacao!</p>
    <div class="order-num" id="orderNum">#TOX-001</div>
    <button class="btn-primary" onclick="closeConfirm()" style="border:none;">Fechar</button>
  </div>
</div>

<script>
  const menuItems = [
    { id: 1, name: "Coxinha de Frango", desc: "Massa crocante e recheio suculento de frango desfiado", price: 3.50, category: "salgados", emoji: "\uD83C\uDF57", badge: "Mais Vendido" },
    { id: 2, name: "Coxinha de Frango c/ Catupiry", desc: "Coxinha com recheio cremoso de catupiry", price: 4.00, category: "salgados", emoji: "\uD83E\uDDC0", badge: "" },
    { id: 3, name: "Bolinha de Queijo", desc: "Massa leve com queijo derretido por dentro", price: 3.00, category: "salgados", emoji: "\uD83E\uDDC0", badge: "" },
    { id: 4, name: "Risole de Presunto e Queijo", desc: "Recheio classico de presunto e mussarela", price: 3.50, category: "salgados", emoji: "\uD83E\uDD6A", badge: "" },
    { id: 5, name: "Risole de Carne", desc: "Recheio temperado de carne moida", price: 3.50, category: "salgados", emoji: "\uD83E\uDD69", badge: "" },
    { id: 6, name: "Kibe", desc: "Trigo para quibe com carne temperada", price: 3.50, category: "salgados", emoji: "\uD83E\uDDC6", badge: "" },
    { id: 7, name: "Esfiha de Carne", desc: "Massa fina com recheio de carne temperada", price: 4.50, category: "esfihas", emoji: "\uD83E\uDD5F", badge: "Especialidade" },
    { id: 8, name: "Esfiha de Frango", desc: "Recheio de frango desfiado com temperos", price: 4.50, category: "esfihas", emoji: "\uD83C\uDF57", badge: "" },
    { id: 9, name: "Esfiha de Calabresa", desc: "Calabresa picante com cebola", price: 4.50, category: "esfihas", emoji: "\uD83C\uDF36", badge: "" },
    { id: 10, name: "Esfiha de Queijo", desc: "Queijo derretido na massa fina", price: 4.00, category: "esfihas", emoji: "\uD83E\uDDC0", badge: "" },
    { id: 11, name: "Pastel de Carne", desc: "Massa crocante com carne moida", price: 5.00, category: "pasteis", emoji: "\uD83E\uDD5F", badge: "" },
    { id: 12, name: "Pastel de Queijo", desc: "Massa crocante com queijo derretido", price: 5.00, category: "pasteis", emoji: "\uD83E\uDDC0", badge: "" },
    { id: 13, name: "Pastel de Pizza", desc: "Queijo, presunto e oregano", price: 5.50, category: "pasteis", emoji: "\uD83C\uDF55", badge: "" },
    { id: 14, name: "Pastel de Palmito", desc: "Palmito temperado com azeitona", price: 5.50, category: "pasteis", emoji: "\uD83C\uDF3F", badge: "" },
    { id: 15, name: "Coca-Cola 350ml", desc: "Lata gelada", price: 5.00, category: "bebidas", emoji: "\uD83E\uDD64", badge: "" },
    { id: 16, name: "Guarana Antarctica 350ml", desc: "Lata gelada", price: 5.00, category: "bebidas", emoji: "\uD83E\uDD64", badge: "" },
    { id: 17, name: "Suco Natural 300ml", desc: "Laranja, maracuja ou uva", price: 6.00, category: "bebidas", emoji: "\uD83E\uDDC3", badge: "" },
    { id: 18, name: "Agua 500ml", desc: "Sem gas", price: 3.00, category: "bebidas", emoji: "\uD83D\uDCA7", badge: "" },
  ];
  
  let cart = {};
  let currentFilter = "todos";
  
  function renderMenu(filter) {
    const grid = document.getElementById("menuGrid");
    const items = filter === "todos" ? menuItems : menuItems.filter(i => i.category === filter);
    grid.innerHTML = items.map(item => {
      const qty = cart[item.id] || 0;
      return `
        <div class="menu-item reveal">
          <div class="menu-item-img">
            ${item.emoji}
            ${item.badge ? `<span class="menu-item-badge">${item.badge}</span>` : ""}
          </div>
          <div class="menu-item-info">
            <h4>${item.name}</h4>
            <p>${item.desc}</p>
            <div class="menu-item-footer">
              <span class="menu-price">R$ ${item.price.toFixed(2).replace(".",",")}</span>
              ${qty === 0 
                ? `<button class="add-btn" onclick="addToCart(${item.id})">+</button>`
                : `<div class="qty-control">
                    <button onclick="updateQty(${item.id}, -1)">-</button>
                    <span>${qty}</span>
                    <button onclick="updateQty(${item.id}, 1)">+</button>
                   </div>`
              }
            </div>
          </div>
        </div>
      `;
    }).join("");
    setTimeout(() => {
      document.querySelectorAll(".menu-item.reveal").forEach(el => {
        el.classList.add("visible");
      });
    }, 50);
  }
  
  function filterMenu(category, btn) {
    currentFilter = category;
    document.querySelectorAll(".menu-tab").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    renderMenu(category);
  }
  
  function addToCart(id) {
    cart[id] = 1;
    updateCartUI();
    renderMenu(currentFilter);
  }
  
  function updateQty(id, delta) {
    cart[id] = (cart[id] || 0) + delta;
    if (cart[id] <= 0) delete cart[id];
    updateCartUI();
    renderMenu(currentFilter);
  }
  
  function updateCartUI() {
    const count = Object.values(cart).reduce((a,b) => a+b, 0);
    document.getElementById("cartCount").textContent = count;
    
    const cartItemsEl = document.getElementById("cartItems");
    const total = Object.entries(cart).reduce((sum, [id, qty]) => {
      const item = menuItems.find(i => i.id == id);
      return sum + (item.price * qty);
    }, 0);
    document.getElementById("cartTotal").textContent = "R$ " + total.toFixed(2).replace(".",",");
    
    if (count === 0) {
      cartItemsEl.innerHTML = `
        <div class="cart-empty">
          <div class="big-icon">&#128722;</div>
          <p>Seu carrinho esta vazio</p>
          <p style="font-size:0.85rem;">Adicione itens do cardapio!</p>
        </div>
      `;
    } else {
      cartItemsEl.innerHTML = Object.entries(cart).map(([id, qty]) => {
        const item = menuItems.find(i => i.id == id);
        return `
          <div class="cart-item">
            <div class="cart-item-img">${item.emoji}</div>
            <div class="cart-item-info">
              <h5>${item.name}</h5>
              <span class="item-price">${qty}x R$ ${item.price.toFixed(2).replace(".",",")} = R$ ${(item.price*qty).toFixed(2).replace(".",",")}</span>
            </div>
            <button class="remove-item" onclick="updateQty(${item.id}, -${qty})">&#128465;</button>
          </div>
        `;
      }).join("");
    }
  }
  
  function toggleCart() {
    document.getElementById("cartOverlay").classList.toggle("open");
    document.getElementById("cartSidebar").classList.toggle("open");
  }
  
  function openCheckout() {
    const count = Object.values(cart).reduce((a,b) => a+b, 0);
    if (count === 0) return;
    document.getElementById("checkoutModal").classList.add("open");
    toggleCart();
  }
  
  function closeCheckout() {
    document.getElementById("checkoutModal").classList.remove("open");
  }
  
  function confirmOrder() {
    const name = document.getElementById("custName").value || "Cliente";
    const phone = document.getElementById("custPhone").value || "";
    const delivery = document.getElementById("deliveryType").value;
    const time = document.getElementById("deliveryTime").value;
    const address = document.getElementById("custAddress").value;
    const notes = document.getElementById("custNotes").value;
    
    const total = Object.entries(cart).reduce((sum, [id, qty]) => {
      const item = menuItems.find(i => i.id == id);
      return sum + (item.price * qty);
    }, 0);
    
    const orderNum = "TOX-" + Math.floor(Math.random() * 900 + 100);
    document.getElementById("orderNum").textContent = "#" + orderNum;
    
    let msg = "*NOVO PEDIDO - TOXINHA SALGADOS*\\n";
    msg += "*Pedido:* #" + orderNum + "\\n\\n";
    msg += "*Cliente:* " + name + "\\n";
    msg += "*Telefone:* " + phone + "\\n";
    msg += "*Entrega:* " + (delivery === "retirada" ? "Retirada no Local" : delivery === "drive" ? "Drive-Through" : "Entrega") + "\\n";
    if (time) msg += "*Data/Hora:* " + time + "\\n";
    if (address) msg += "*Endereco:* " + address + "\\n";
    msg += "\\n*ITENS DO PEDIDO:*\\n";
    Object.entries(cart).forEach(([id, qty]) => {
      const item = menuItems.find(i => i.id == id);
      msg += "- " + qty + "x " + item.name + " - R$ " + (item.price*qty).toFixed(2).replace(".",",") + "\\n";
    });
    msg += "\\n*TOTAL: R$ " + total.toFixed(2).replace(".",",") + "*\\n";
    if (notes) msg += "\\n*Observacoes:* " + notes + "\\n";
    msg += "\\nAguardo confirmacao!";
    
    const encoded = encodeURIComponent(msg);
    window.open("https://wa.me/5516999890844?text=" + encoded, "_blank");
    
    closeCheckout();
    document.getElementById("confirmOverlay").classList.add("open");
    cart = {};
    updateCartUI();
    renderMenu(currentFilter);
  }
  
  function closeConfirm() {
    document.getElementById("confirmOverlay").classList.remove("open");
  }
  
  function revealOnScroll() {
    document.querySelectorAll(".reveal").forEach(el => {
      const rect = el.getBoundingClientRect();
      if (rect.top < window.innerHeight - 80) {
        el.classList.add("visible");
      }
    });
  }
  window.addEventListener("scroll", revealOnScroll);
  
  renderMenu("todos");
  revealOnScroll();
</script>

</body>
</html>'''

with open('/mnt/agents/output/toxinha_salgados_site.html', 'w', encoding='utf-8') as f:
    f.write(html_content)

print("Arquivo gerado com sucesso!")
print(f"Tamanho: {len(html_content)} caracteres")
