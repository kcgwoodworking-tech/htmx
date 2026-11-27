<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#254b35" />
  <title>Green Basket Farm | Fresh from the farm</title>
  <style>
    :root {
      --green: #254b35;
      --green-dark: #183624;
      --green-light: #e8f0e5;
      --cream: #faf8f1;
      --orange: #e79752;
      --ink: #26352b;
      --muted: #718074;
      --white: #fff;
      --shadow: 0 16px 40px rgba(37, 75, 53, .10);
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: var(--cream);
      color: var(--ink);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    button, input { font: inherit; }
    button { cursor: pointer; }
    a { color: inherit; text-decoration: none; }

    .announcement {
      padding: 9px 16px;
      background: var(--green-dark);
      color: #fff;
      text-align: center;
      font-size: .82rem;
      letter-spacing: .02em;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(250, 248, 241, .94);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(37, 75, 53, .09);
    }
    .nav {
      max-width: 1180px;
      min-height: 76px;
      padding: 0 24px;
      margin: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      font-weight: 850;
      color: var(--green);
      font-size: 1.15rem;
      letter-spacing: -.04em;
    }
    .brand-mark {
      width: 40px;
      height: 40px;
      display: grid;
      place-items: center;
      border-radius: 14px;
      background: var(--green);
      color: #fff;
      font-size: 1.3rem;
    }
    .nav-links {
      display: flex;
      align-items: center;
      gap: 30px;
      color: #526357;
      font-size: .94rem;
      font-weight: 600;
    }
    .nav-links a:hover { color: var(--green); }
    .cart-button {
      border: 0;
      border-radius: 999px;
      padding: 11px 16px;
      background: var(--green);
      color: #fff;
      font-weight: 750;
      transition: transform .2s, background .2s;
    }
    .cart-button:hover { background: var(--green-dark); transform: translateY(-1px); }
    .cart-count {
      display: inline-grid;
      place-items: center;
      min-width: 21px;
      height: 21px;
      margin-left: 5px;
      padding: 0 5px;
      border-radius: 50px;
      background: #dce9d8;
      color: var(--green);
      font-size: .75rem;
    }

    main { overflow: hidden; }
    .hero {
      max-width: 1180px;
      min-height: 545px;
      padding: 60px 24px 70px;
      margin: auto;
      display: grid;
      grid-template-columns: 1.04fr .96fr;
      align-items: center;
      gap: 44px;
    }
    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 18px;
      color: var(--green);
      font-weight: 800;
      font-size: .82rem;
      letter-spacing: .1em;
      text-transform: uppercase;
    }
    .eyebrow::before {
      content: "";
      width: 25px;
      height: 2px;
      background: var(--orange);
    }
    h1 {
      max-width: 620px;
      margin: 0;
      color: var(--green-dark);
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(3.2rem, 6vw, 5.4rem);
      line-height: .99;
      letter-spacing: -.055em;
    }
    h1 em { color: #6f8b5a; font-weight: 500; }
    .hero-copy {
      max-width: 490px;
      margin: 22px 0 28px;
      color: #657369;
      font-size: 1.08rem;
      line-height: 1.75;
    }
    .primary-link {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      border-radius: 999px;
      padding: 15px 21px;
      background: var(--green);
      color: #fff;
      font-weight: 750;
      box-shadow: 0 9px 20px rgba(37, 75, 53, .17);
      transition: transform .2s;
    }
    .primary-link:hover { transform: translateY(-2px); }
    .primary-link span { font-size: 1.15rem; }
    .hero-note {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-top: 24px;
      color: var(--muted);
      font-size: .88rem;
    }
    .avatar-stack { display: flex; padding-left: 5px; }
    .avatar-stack span {
      width: 29px;
      height: 29px;
      display: grid;
      place-items: center;
      margin-left: -5px;
      border: 2px solid var(--cream);
      border-radius: 50%;
      background: #d6e5c7;
      font-size: .85rem;
    }

    .hero-image-wrap {
      position: relative;
      min-height: 410px;
    }
    .hero-image {
      position: absolute;
      inset: 0 0 0 24px;
      overflow: hidden;
      border-radius: 46% 46% 24px 24px;
      background:
        linear-gradient(180deg, rgba(20, 45, 28, .02), rgba(20, 45, 28, .15)),
        url("https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1200&q=85") center/cover;
      box-shadow: var(--shadow);
    }
    .floating-card {
      position: absolute;
      bottom: 28px;
      left: 0;
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 15px 18px;
      border-radius: 18px;
      background: #fff;
      box-shadow: var(--shadow);
    }
    .floating-icon {
      width: 42px;
      height: 42px;
      display: grid;
      place-items: center;
      border-radius: 14px;
      background: #eef4e9;
      font-size: 1.25rem;
    }
    .floating-card strong { display: block; color: var(--green); font-size: .92rem; }
    .floating-card small { color: var(--muted); }

    .benefits {
      background: #eef2e9;
      border-block: 1px solid #e4e9df;
    }
    .benefit-row {
      max-width: 1180px;
      padding: 22px 24px;
      margin: auto;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
    }
    .benefit {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 11px;
      color: var(--green);
      font-size: .92rem;
      font-weight: 700;
    }
    .benefit span:first-child { font-size: 1.35rem; }

    .shop-section {
      max-width: 1180px;
      padding: 88px 24px 96px;
      margin: auto;
    }
    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 20px;
      margin-bottom: 28px;
    }
    .section-heading h2, .story h2 {
      margin: 0;
      color: var(--green-dark);
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(2.2rem, 4vw, 3.4rem);
      letter-spacing: -.045em;
    }
    .section-heading p {
      max-width: 440px;
      margin: 10px 0 0;
      color: var(--muted);
      line-height: 1.6;
    }
    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
      margin-bottom: 25px;
    }
    .filter-btn {
      padding: 9px 15px;
      border: 1px solid #dfe5da;
      border-radius: 999px;
      background: transparent;
      color: #59685c;
      font-weight: 650;
      transition: .2s;
    }
    .filter-btn:hover, .filter-btn.active {
      border-color: var(--green);
      background: var(--green);
      color: #fff;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 19px;
    }
    .product-card {
      overflow: hidden;
      border: 1px solid #e9e9df;
      border-radius: 19px;
      background: #fff;
      transition: transform .2s, box-shadow .2s;
    }
    .product-card:hover { transform: translateY(-4px); box-shadow: var(--shadow); }
    .product-image {
      position: relative;
      height: 205px;
      overflow: hidden;
      background: #e9eee4;
    }
    .product-image img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform .4s;
    }
    .product-card:hover .product-image img { transform: scale(1.05); }
    .tag {
      position: absolute;
      top: 12px;
      left: 12px;
      padding: 6px 10px;
      border-radius: 999px;
      background: rgba(255,255,255,.92);
      color: var(--green);
      font-size: .72rem;
      font-weight: 800;
    }
    .product-info { padding: 16px; }
    .product-category {
      color: #869187;
      font-size: .74rem;
      font-weight: 750;
      letter-spacing: .08em;
      text-transform: uppercase;
    }
    .product-info h3 { margin: 7px 0 4px; color: var(--green-dark); font-size: 1.05rem; }
    .product-info p { margin: 0; color: var(--muted); font-size: .85rem; }
    .product-bottom {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 16px;
    }
    .price { color: var(--green); font-size: 1.1rem; font-weight: 850; }
    .price small { color: #849087; font-size: .76rem; font-weight: 500; }
    .add-btn {
      width: 37px;
      height: 37px;
      border: 0;
      border-radius: 50%;
      background: var(--green-light);
      color: var(--green);
      font-size: 1.35rem;
      font-weight: 600;
      transition: .2s;
    }
    .add-btn:hover { background: var(--green); color: #fff; }

    .story-wrap { background: #f0eee3; }
    .story {
      max-width: 1180px;
      padding: 72px 24px;
      margin: auto;
      display: grid;
      grid-template-columns: .9fr 1.1fr;
      align-items: center;
      gap: 60px;
    }
    .story-photo {
      min-height: 330px;
      border-radius: 22px;
      background: url("https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=1000&q=85") center/cover;
    }
    .story h2 { margin-bottom: 15px; }
    .story p { color: #68756b; line-height: 1.8; }
    .story-link {
      display: inline-block;
      margin-top: 7px;
      color: var(--green);
      font-weight: 800;
      border-bottom: 1px solid #9aaf92;
      padding-bottom: 4px;
    }

    footer {
      padding: 38px 24px;
      background: var(--green-dark);
      color: #fff;
    }
    .footer-inner {
      max-width: 1180px;
      margin: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }
    .footer-inner p { margin: 5px 0 0; color: #c3d0c4; font-size: .88rem; }
    .footer-note { color: #c3d0c4; font-size: .85rem; }

    .toast {
      position: fixed;
      right: 20px;
      bottom: 20px;
      z-index: 30;
      padding: 13px 18px;
      border-radius: 12px;
      background: var(--green-dark);
      color: white;
      box-shadow: var(--shadow);
      opacity: 0;
      transform: translateY(12px);
      pointer-events: none;
      transition: .25s;
    }
    .toast.show { opacity: 1; transform: translateY(0); }

    .cart-overlay {
      position: fixed;
      inset: 0;
      z-index: 20;
      background: rgba(18, 35, 24, .38);
      opacity: 0;
      pointer-events: none;
      transition: opacity .25s;
    }
    .cart-overlay.open { opacity: 1; pointer-events: auto; }
    .cart-panel {
      position: absolute;
      top: 0;
      right: 0;
      width: min(420px, 100%);
      height: 100%;
      padding: 24px;
      display: flex;
      flex-direction: column;
      background: var(--cream);
      transform: translateX(100%);
      transition: transform .3s;
    }
    .cart-overlay.open .cart-panel { transform: translateX(0); }
    .cart-heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: 18px;
      border-bottom: 1px solid #e3e6dc;
    }
    .cart-heading h2 {
      margin: 0;
      color: var(--green-dark);
      font-family: Georgia, serif;
      font-size: 1.8rem;
    }
    .close-cart {
      width: 38px;
      height: 38px;
      border: 0;
      border-radius: 50%;
      background: #e9eee4;
      color: var(--green);
      font-size: 1.3rem;
    }
    .cart-items { flex: 1; overflow: auto; padding: 10px 0; }
    .empty-cart { padding: 35px 5px; color: var(--muted); text-align: center; }
    .cart-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 14px 0;
      border-bottom: 1px solid #e6e8df;
    }
    .cart-item strong { display: block; color: var(--green-dark); }
    .cart-item small { color: var(--muted); }
    .quantity-control { display: flex; align-items: center; gap: 9px; }
    .quantity-control button {
      width: 27px;
      height: 27px;
      border: 1px solid #dce3d8;
      border-radius: 50%;
      background: #fff;
      color: var(--green);
    }
    .cart-footer { padding-top: 18px; border-top: 1px solid #e3e6dc; }
    .total-row { display: flex; justify-content: space-between; margin-bottom: 15px; font-weight: 850; }
    .checkout-btn {
      width: 100%;
      padding: 14px;
      border: 0;
      border-radius: 12px;
      background: var(--green);
      color: #fff;
      font-weight: 800;
    }
    .checkout-btn:hover { background: var(--green-dark); }
    .checkout-note { margin: 10px 0 0; color: var(--muted); font-size: .78rem; text-align: center; }

    @media (max-width: 900px) {
      .hero { min-height: 490px; gap: 24px; }
      .hero-image-wrap { min-height: 340px; }
      .products { grid-template-columns: repeat(2, 1fr); }
      .nav-links { gap: 16px; }
    }
    @media (max-width: 650px) {
      .announcement { font-size: .72rem; }
      .nav { min-height: 66px; padding: 0 17px; }
      .nav-links { display: none; }
      .hero { grid-template-columns: 1fr; padding: 52px 20px 46px; }
      .hero-image-wrap { min-height: 300px; margin-top: 8px; }
      .hero-image { inset: 0 0 0 12px; }
      .floating-card { left: 0; bottom: 17px; }
      .benefit-row { grid-template-columns: 1fr; gap: 15px; }
      .benefit { justify-content: flex-start; }
      .shop-section { padding: 64px 18px; }
      .section-heading { align-items: flex-start; flex-direction: column; }
      .products { gap: 12px; }
      .product-image { height: 155px; }
      .product-info { padding: 12px; }
      .product-info h3 { font-size: .95rem; }
      .price { font-size: 1rem; }
      .story { grid-template-columns: 1fr; gap: 27px; padding: 54px 20px; }
      .story-photo { min-height: 240px; }
      .footer-inner { align-items: flex-start; flex-direction: column; }
    }
    @media (max-width: 380px) {
      .products { grid-template-columns: 1fr; }
      .product-image { height: 210px; }
    }
  </style>
</head>
<body>
  <div class="announcement">Fresh harvest, happy home — local delivery available in our area 🌱</div>

  <header>
    <nav class="nav" aria-label="Main navigation">
      <a class="brand" href="#" aria-label="Green Basket Farm home">
        <span class="brand-mark">🌿</span>
        <span>Green Basket Farm</span>
      </a>
      <div class="nav-links">
        <a href="#shop">Shop</a>
        <a href="#our-farm">Our farm</a>
        <a href="#footer">Contact</a>
      </div>
      <button class="cart-button" id="openCart" aria-label="Open shopping basket">
        Basket <span class="cart-count" id="cartCount">0</span>
      </button>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div>
        <div class="eyebrow">Good food, grown with care</div>
        <h1>Fresh from our farm to <em>your table.</em></h1>
        <p class="hero-copy">
          Shop seasonal fruit, vegetables and farm favourites, picked with care
          and brought to you fresh.
        </p>
        <a class="primary-link" href="#shop">Shop the harvest <span>→</span></a>
        <div class="hero-note">
          <div class="avatar-stack" aria-hidden="true"><span>👩🏽‍🌾</span><span>👨🏾‍🌾</span><span>🌱</span></div>
          <span>Grown locally. Shared with love.</span>
        </div>
      </div>
      <div class="hero-image-wrap">
        <div class="hero-image" role="img" aria-label="Green fields at a local farm"></div>
        <div class="floating-card">
          <span class="floating-icon">🥬</span>
          <span><strong>Picked fresh</strong><small>Seasonal goodness, always</small></span>
        </div>
      </div>
    </section>

    <section class="benefits" aria-label="Why shop with us">
      <div class="benefit-row">
        <div class="benefit"><span>🌱</span><span>Grown with care</span></div>
        <div class="benefit"><span>🧺</span><span>Picked fresh to order</span></div>
        <div class="benefit"><span>🚚</span><span>Local delivery available</span></div>
      </div>
    </section>

    <section class="shop-section" id="shop">
      <div class="section-heading">
        <div>
          <div class="eyebrow">Straight from the soil</div>
          <h2>This week’s harvest</h2>
          <p>Fresh, local favourites for your kitchen. Browse the harvest and add something lovely to your basket.</p>
        </div>
      </div>

      <div class="filters" role="group" aria-label="Filter products">
        <button class="filter-btn active" data-filter="All">Everything</button>
        <button class="filter-btn" data-filter="Vegetables">Vegetables</button>
        <button class="filter-btn" data-filter="Fruit">Fruit</button>
        <button class="filter-btn" data-filter="Farm goods">Farm goods</button>
      </div>

      <div class="products" id="products"></div>
    </section>

    <section class="story-wrap" id="our-farm">
      <div class="story">
        <div class="story-photo" role="img" aria-label="Fresh vegetables growing on a farm"></div>
        <div>
          <div class="eyebrow">A little about us</div>
          <h2>Small farm. Big heart.</h2>
          <p>
            We believe good food starts with healthy soil and thoughtful growing.
            Our farm brings fresh seasonal produce to local homes, one basket at a time.
          </p>
          <p>
            Have a question about our harvest or delivery? Get in touch — we’d love to hear from you.
          </p>
          <a class="story-link" href="mailto:hello@greenbasketfarm.co.za">Say hello →</a>
        </div>
      </div>
    </section>
  </main>

  <footer id="footer">
    <div class="footer-inner">
      <div>
        <a class="brand" href="#" style="color:#fff"><span class="brand-mark" style="background:#45664c">🌿</span>Green Basket Farm</a>
        <p>Fresh from our farm to your table.</p>
      </div>
      <div class="footer-note">© <span id="year"></span> Green Basket Farm · Prices shown in South African rand (ZAR)</div>
    </div>
  </footer>

  <div class="cart-overlay" id="cartOverlay" aria-hidden="true">
    <aside class="cart-panel" role="dialog" aria-modal="true" aria-label="Shopping basket">
      <div class="cart-heading">
        <h2>Your basket</h2>
        <button class="close-cart" id="closeCart" aria-label="Close basket">×</button>
      </div>
      <div class="cart-items" id="cartItems"></div>
      <div class="cart-footer">
        <div class="total-row"><span>Total</span><span id="cartTotal">R0.00</span></div>
        <button class="checkout-btn" id="checkoutBtn">Continue to order</button>
        <p class="checkout-note">This demo basket does not process payments.</p>
      </div>
    </aside>
  </div>
  <div class="toast" id="toast" role="status"></div>

  <script>
    const products = [
      {
        id: 1, name: "Rainbow carrots", category: "Vegetables",
        detail: "A bunch · freshly pulled", price: 28, tag: "Farm fresh",
        image: "https://images.unsplash.com/photo-1445282768818-728615cc910a?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 2, name: "Sweet strawberries", category: "Fruit",
        detail: "250 g punnet", price: 42, tag: "In season",
        image: "https://images.unsplash.com/photo-1464965911861-746a04b4bca6?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 3, name: "Fresh farm eggs", category: "Farm goods",
        detail: "Free-range · 6 eggs", price: 38, tag: "Free range",
        image: "https://images.unsplash.com/photo-1506976785307-8732e854ad03?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 4, name: "Garden tomatoes", category: "Vegetables",
        detail: "500 g · vine-ripened", price: 32, tag: "Farm fresh",
        image: "https://images.unsplash.com/photo-1546094096-0df4bcaaa337?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 5, name: "Green goodness", category: "Vegetables",
        detail: "Fresh leafy spinach bunch", price: 25, tag: "Picked today",
        image: "https://images.unsplash.com/photo-1576045057995-568f588f82fb?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 6, name: "Golden farm honey", category: "Farm goods",
        detail: "Raw local honey · 250 g", price: 75, tag: "Small batch",
        image: "https://images.unsplash.com/photo-1587049352851-8d4e89133924?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 7, name: "Crisp red apples", category: "Fruit",
        detail: "Pack of 4 · locally grown", price: 36, tag: "Local",
        image: "https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?auto=format&fit=crop&w=700&q=80"
      },
      {
        id: 8, name: "Farm potato bag", category: "Vegetables",
        detail: "1 kg · kitchen favourite", price: 30, tag: "Great value",
        image: "https://images.unsplash.com/photo-1518977676601-b53f82aba655?auto=format&fit=crop&w=700&q=80"
      }
    ];

    const money = new Intl.NumberFormat("en-ZA", {
      style: "currency",
      currency: "ZAR",
      minimumFractionDigits: 2
    });

    const basket = {};
    const productGrid = document.getElementById("products");
    const cartOverlay = document.getElementById("cartOverlay");
    const toast = document.getElementById("toast");

    function renderProducts(filter = "All") {
      const shown = filter === "All"
        ? products
        : products.filter(product => product.category === filter);

      productGrid.innerHTML = shown.map(product => `
        <article class="product-card">
          <div class="product-image">
            <img src="${product.image}" alt="${product.name}" loading="lazy">
            <span class="tag">${product.tag}</span>
          </div>
          <div class="product-info">
            <div class="product-category">${product.category}</div>
            <h3>${product.name}</h3>
            <p>${product.detail}</p>
            <div class="product-bottom">
              <span class="price">${money.format(product.price)} <small>/ item</small></span>
              <button class="add-btn" data-add="${product.id}" aria-label="Add ${product.name} to basket">+</button>
            </div>
          </div>
        </article>
      `).join("");
    }

    function renderBasket() {
      const entries = Object.entries(basket);
      const itemCount = entries.reduce((sum, [, quantity]) => sum + quantity, 0);
      const total = entries.reduce((sum, [id, quantity]) => {
        const product = products.find(item => item.id === Number(id));
        return sum + product.price * quantity;
      }, 0);

      document.getElementById("cartCount").textContent = itemCount;
      document.getElementById("cartTotal").textContent = money.format(total);

      const cartItems = document.getElementById("cartItems");
      if (!entries.length) {
        cartItems.innerHTML = '<div class="empty-cart">Your basket is waiting for something fresh 🌿</div>';
        return;
      }

      cartItems.innerHTML = entries.map(([id, quantity]) => {
        const product = products.find(item => item.id === Number(id));
        return `
          <div class="cart-item">
            <div>
              <strong>${product.name}</strong>
              <small>${money.format(product.price)} each</small>
            </div>
            <div class="quantity-control">
              <button data-change="${id}" data-step="-1" aria-label="Remove one ${product.name}">−</button>
              <span>${quantity}</span>
              <button data-change="${id}" data-step="1" aria-label="Add one ${product.name}">+</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function showToast(message) {
      toast.textContent = message;
      toast.classList.add("show");
      window.setTimeout(() => toast.classList.remove("show"), 2100);
    }

    productGrid.addEventListener("click", event => {
      const button = event.target.closest("[data-add]");
      if (!button) return;
      const id = button.dataset.add;
      basket[id] = (basket[id] || 0) + 1;
      renderBasket();
      showToast("Added to your basket 🌱");
    });

    document.getElementById("cartItems").addEventListener("click", event => {
      const button = event.target.closest("[data-change]");
      if (!button) return;
      const id = button.dataset.change;
      basket[id] = (basket[id] || 0) + Number(button.dataset.step);
      if (basket[id] <= 0) delete basket[id];
      renderBasket();
    });

    document.querySelector(".filters").addEventListener("click", event => {
      const button = event.target.closest("[data-filter]");
      if (!button) return;
      document.querySelectorAll(".filter-btn").forEach(item => item.classList.remove("active"));
      button.classList.add("active");
      renderProducts(button.dataset.filter);
    });

    function openBasket() {
      cartOverlay.classList.add("open");
      cartOverlay.setAttribute("aria-hidden", "false");
      document.body.style.overflow = "hidden";
    }
    function closeBasket() {
      cartOverlay.classList.remove("open");
      cartOverlay.setAttribute("aria-hidden", "true");
      document.body.style.overflow = "";
    }

    document.getElementById("openCart").addEventListener("click", openBasket);
    document.getElementById("closeCart").addEventListener("click", closeBasket);
    cartOverlay.addEventListener("click", event => {
      if (event.target === cartOverlay) closeBasket();
    });
    document.addEventListener("keydown", event => {
      if (event.key === "Escape") closeBasket();
    });

    document.getElementById("checkoutBtn").addEventListener("click", () => {
      if (!Object.keys(basket).length) {
        showToast("Add something fresh to your basket first.");
        return;
      }
      showToast("Thanks! Contact the farm to complete your order.");
    });

    document.getElementById("year").textContent = new Date().getFullYear();
    renderProducts();
    renderBasket();
  </script>
</body>
</html>