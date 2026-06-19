<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BISMI - Groceries & Stationery</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Lato:wght@300;400;600&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Lato',sans-serif;background:#FAFAF8;color:#1A1A1A}

/* Header */
header{background:#1B4D2E;padding:0 32px;position:sticky;top:0;z-index:100;box-shadow:0 2px 8px rgba(0,0,0,0.2)}
.header-inner{max-width:1100px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;height:70px}
.logo{display:flex;align-items:center;gap:12px}
.logo-icon{width:44px;height:44px;background:#C4831A;border-radius:8px;display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:20px;font-weight:700;color:#fff}
.logo-text{font-family:'Playfair Display',serif;font-size:26px;font-weight:700;color:#fff;letter-spacing:2px}
.logo-sub{font-size:11px;color:#A8D5B5;letter-spacing:1px;margin-top:2px}
.header-right{display:flex;align-items:center;gap:12px}
nav{display:flex;gap:24px;align-items:center}
nav a{color:#D4EDD9;text-decoration:none;font-size:14px;transition:color 0.2s}
nav a:hover{color:#fff}

/* WhatsApp TOP RIGHT button */
.wa-top-btn{background:#25D366;color:#fff;border:none;padding:8px 16px;border-radius:6px;cursor:pointer;font-family:'Lato',sans-serif;font-size:14px;font-weight:600;display:flex;align-items:center;gap:6px;transition:background 0.2s}
.wa-top-btn:hover{background:#1EBF5A}

/* Notice bar */
.notice-bar{background:#FFF8E7;border-bottom:2px solid #C4831A;padding:10px 32px;text-align:center;font-size:13px;font-weight:600;color:#7A4F00;display:flex;align-items:center;justify-content:center;gap:8px}

/* Hero */
.hero{background:linear-gradient(135deg,#1B4D2E 0%,#2D6B42 60%,#1B4D2E 100%);padding:60px 32px;text-align:center}
.hero h1{font-family:'Playfair Display',serif;font-size:52px;font-weight:700;color:#fff;margin-bottom:12px;letter-spacing:2px}
.hero p{font-size:16px;color:#A8D5B5;margin-bottom:8px}
.hero-location{background:rgba(255,255,255,0.1);border:1px solid rgba(255,255,255,0.2);display:inline-flex;align-items:center;gap:8px;padding:8px 20px;border-radius:20px;margin-top:16px;color:#D4EDD9;font-size:13px}
.hero-tagline{font-family:'Playfair Display',serif;font-size:18px;color:#C4831A;margin-top:16px;font-style:italic}

/* Main */
main{max-width:1100px;margin:0 auto;padding:40px 32px 100px}
.tabs{display:flex;border:2px solid #1B4D2E;border-radius:8px;overflow:hidden;width:fit-content;margin-bottom:32px}
.tab{padding:12px 32px;background:#fff;color:#1B4D2E;border:none;cursor:pointer;font-family:'Lato',sans-serif;font-size:15px;font-weight:600;transition:all 0.2s}
.tab.active{background:#1B4D2E;color:#fff}
.tab:hover:not(.active){background:#EFF7F2}
.section-title{font-family:'Playfair Display',serif;font-size:28px;color:#1B4D2E;margin-bottom:24px;padding-bottom:12px;border-bottom:2px solid #E0DDD8}
.section-title span{color:#C4831A}
.products{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:20px}
.product-card{background:#fff;border:1px solid #E0DDD8;border-radius:10px;overflow:hidden;transition:box-shadow 0.2s,transform 0.2s}
.product-card:hover{box-shadow:0 4px 16px rgba(27,77,46,0.12);transform:translateY(-2px)}
.product-img{width:100%;height:150px;display:flex;align-items:center;justify-content:center;font-size:52px;background:#F5F3EE}
.product-info{padding:14px}
.product-name{font-weight:600;font-size:15px;margin-bottom:4px}
.product-unit{font-size:12px;color:#888;margin-bottom:10px}
.product-footer{display:flex;align-items:center;justify-content:space-between}
.product-price{font-family:'Playfair Display',serif;font-size:18px;font-weight:600;color:#1B4D2E}
.add-btn{background:#1B4D2E;color:#fff;border:none;padding:7px 14px;border-radius:6px;cursor:pointer;font-size:13px;font-weight:600;transition:background 0.2s}
.add-btn:hover,.add-btn.added{background:#C4831A}
.product-section{display:none}
.product-section.active{display:block}

/* FLOATING CART — Bottom Right */
.cart-float{position:fixed;bottom:28px;right:28px;background:#C4831A;color:#fff;border:none;border-radius:50px;padding:14px 22px;font-size:15px;font-weight:600;cursor:pointer;box-shadow:0 4px 16px rgba(196,131,26,0.5);display:flex;align-items:center;gap:8px;z-index:150;transition:transform 0.2s}
.cart-float:hover{transform:scale(1.05)}
.cart-float-count{background:#fff;color:#C4831A;border-radius:50%;width:22px;height:22px;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700}

/* Cart panel */
.cart-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.4);z-index:200}
.cart-overlay.open{display:block}
.cart-panel{position:fixed;right:0;top:0;bottom:0;width:380px;background:#fff;z-index:201;display:flex;flex-direction:column;transform:translateX(100%);transition:transform 0.3s;box-shadow:-4px 0 20px rgba(0,0,0,0.15)}
.cart-panel.open{transform:translateX(0)}
.cart-header{background:#1B4D2E;padding:20px 24px;display:flex;justify-content:space-between;align-items:center}
.cart-header h3{font-family:'Playfair Display',serif;font-size:20px;color:#fff}
.close-cart{background:none;border:none;color:#fff;font-size:22px;cursor:pointer}
.cart-items{flex:1;overflow-y:auto;padding:16px}
.cart-item{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid #E0DDD8;align-items:center}
.cart-item-emoji{font-size:28px;width:40px;text-align:center}
.cart-item-info{flex:1}
.cart-item-name{font-weight:600;font-size:14px}
.cart-item-price{font-size:13px;color:#1B4D2E;font-weight:600;margin-top:2px}
.cart-item-qty{display:flex;align-items:center;gap:8px;margin-top:6px}
.qty-btn{width:24px;height:24px;border:1px solid #E0DDD8;background:#fff;border-radius:4px;cursor:pointer;font-size:14px;display:flex;align-items:center;justify-content:center}
.qty-btn:hover{background:#EFF7F2;border-color:#1B4D2E}
.qty-num{font-weight:600;font-size:14px;min-width:20px;text-align:center}
.remove-btn{color:#E24B4A;background:none;border:none;cursor:pointer;font-size:18px}
.cart-empty{text-align:center;padding:40px 20px;color:#888}
.cart-empty p{font-size:32px;margin-bottom:12px}
.cart-footer{padding:20px 24px;border-top:2px solid #E0DDD8}
.name-label{font-size:11px;color:#888;margin-bottom:4px;font-weight:600;letter-spacing:0.5px}
.cart-name-input{width:100%;border:1px solid #E0DDD8;border-radius:6px;padding:9px 12px;font-family:'Lato',sans-serif;font-size:14px;margin-bottom:12px;outline:none}
.cart-name-input:focus{border-color:#1B4D2E}
.cart-total{display:flex;justify-content:space-between;margin-bottom:8px;font-size:16px;font-weight:600}
.cart-total-price{font-family:'Playfair Display',serif;font-size:20px;color:#1B4D2E}
.pickup-notice{background:#FFF8E7;border:1px solid #C4831A;border-radius:6px;padding:10px 14px;margin-bottom:12px;font-size:12px;color:#7A4F00;line-height:1.5}
.checkout-btn{width:100%;background:#25D366;color:#fff;border:none;padding:13px;border-radius:8px;font-size:15px;font-weight:600;cursor:pointer;font-family:'Lato',sans-serif;display:flex;align-items:center;justify-content:center;gap:8px;margin-bottom:8px;transition:background 0.2s}
.checkout-btn:hover{background:#1EBF5A}
.upi-btn{width:100%;background:#5B2EFF;color:#fff;border:none;padding:13px;border-radius:8px;font-size:15px;font-weight:600;cursor:pointer;font-family:'Lato',sans-serif;display:flex;align-items:center;justify-content:center;gap:8px;transition:background 0.2s}
.upi-btn:hover{background:#4720CC}

/* About */
.about{background:#1B4D2E;color:#fff;padding:50px 32px;margin-top:60px}
.about-inner{max-width:1100px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.about h2{font-family:'Playfair Display',serif;font-size:32px;margin-bottom:16px}
.about h2 span{color:#C4831A}
.about p{color:#A8D5B5;line-height:1.8;font-size:15px}
.about-features{display:flex;flex-direction:column;gap:16px}
.feature{display:flex;align-items:center;gap:14px;background:rgba(255,255,255,0.08);padding:14px 18px;border-radius:8px}
.feature-icon{font-size:28px}
.feature-text{font-size:14px;color:#D4EDD9}
.feature-title{font-weight:600;color:#fff;margin-bottom:2px}

/* Footer */
footer{background:#121212;color:#888;padding:32px;text-align:center}
.footer-inner{max-width:1100px;margin:0 auto}
.footer-logo{font-family:'Playfair Display',serif;font-size:24px;color:#fff;margin-bottom:8px}
.footer-address{font-size:14px;color:#666;margin-bottom:8px;line-height:1.8}
.footer-wa{color:#25D366;font-size:14px;font-weight:600;margin-bottom:16px}
.footer-bottom{border-top:1px solid #222;padding-top:16px;font-size:13px;color:#555}

/* TOKEN Modal */
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.6);z-index:300;align-items:center;justify-content:center}
.modal-overlay.open{display:flex}
.modal-box{background:#fff;border-radius:16px;padding:32px;max-width:440px;width:92%;text-align:center;max-height:90vh;overflow-y:auto}
.modal-emoji{font-size:52px;margin-bottom:10px}
.modal-box h2{font-family:'Playfair Display',serif;font-size:22px;color:#1B4D2E;margin-bottom:6px}
.token-badge{background:#1B4D2E;color:#fff;border-radius:10px;padding:18px 24px;margin:16px 0;display:block;width:100%}
.token-label{font-size:11px;letter-spacing:2px;color:#A8D5B5;margin-bottom:6px}
.token-number{font-family:'Playfair Display',serif;font-size:34px;font-weight:700;color:#C4831A;letter-spacing:4px}
.token-sub{font-size:12px;color:#A8D5B5;margin-top:4px}
.modal-warning{background:#FFF8E7;border:1px solid #C4831A;border-radius:8px;padding:12px;margin:12px 0;color:#7A4F00;font-size:13px;font-weight:600;line-height:1.6}
.modal-info{font-size:13px;color:#888;margin-bottom:14px;line-height:1.6}
.modal-btn{background:#25D366;color:#fff;border:none;padding:13px 28px;border-radius:8px;font-size:15px;font-weight:600;cursor:pointer;width:100%;margin-top:6px;font-family:'Lato',sans-serif}
.modal-close-btn{background:#f0f0f0;color:#555;border:none;padding:10px 28px;border-radius:8px;font-size:14px;cursor:pointer;width:100%;margin-top:8px;font-family:'Lato',sans-serif}

/* UPI Modal */
.upi-modal-box{background:#fff;border-radius:16px;padding:32px;max-width:400px;width:92%;text-align:center}
.upi-modal-box h2{font-family:'Playfair Display',serif;font-size:22px;color:#5B2EFF;margin-bottom:6px}
.upi-id-box{background:#F3F0FF;border:2px dashed #5B2EFF;border-radius:10px;padding:16px;margin:16px 0}
.upi-id-label{font-size:11px;color:#888;letter-spacing:2px;margin-bottom:6px}
.upi-id-value{font-family:'Playfair Display',serif;font-size:24px;font-weight:700;color:#5B2EFF}
.upi-apps{display:flex;justify-content:center;gap:16px;margin:16px 0;flex-wrap:wrap}
.upi-app{background:#f5f5f5;border-radius:8px;padding:10px 14px;font-size:13px;font-weight:600;color:#333}
.upi-amount{background:#EFF7F2;border:1px solid #1B4D2E;border-radius:8px;padding:12px;margin:12px 0;font-size:16px;font-weight:600;color:#1B4D2E}
.upi-steps{text-align:left;background:#f9f9f9;border-radius:8px;padding:14px;margin:12px 0;font-size:13px;color:#555;line-height:2}
.upi-done-btn{background:#5B2EFF;color:#fff;border:none;padding:13px;border-radius:8px;font-size:15px;font-weight:600;cursor:pointer;width:100%;font-family:'Lato',sans-serif;margin-top:8px}
.upi-cancel-btn{background:#f0f0f0;color:#555;border:none;padding:10px;border-radius:8px;font-size:14px;cursor:pointer;width:100%;font-family:'Lato',sans-serif;margin-top:8px}

@media(max-width:768px){
  .hero h1{font-size:36px}
  nav{display:none}
  .about-inner{grid-template-columns:1fr}
  .cart-panel{width:100%}
}
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="logo">
      <div class="logo-icon">B</div>
      <div>
        <div class="logo-text">BISMI</div>
        <div class="logo-sub">GROCERIES & STATIONERY</div>
      </div>
    </div>
    <div class="header-right">
      <nav>
        <a href="#products">Products</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
      <!-- WhatsApp TOP RIGHT -->
      <button class="wa-top-btn" onclick="openWhatsApp()">💬 WhatsApp</button>
    </div>
  </div>
</header>

<div class="notice-bar">⏱️ All orders must be picked up within <strong>&nbsp;1 hour&nbsp;</strong> — orders not collected will be automatically cancelled</div>

<section class="hero">
  <h1>BISMI</h1>
  <p>Your trusted neighbourhood store</p>
  <div class="hero-tagline">Fresh Groceries · Quality Stationery</div>
  <div class="hero-location">📍 Ayikarappadi, Kaidhakunda — Near 4 Season Auditorium</div>
</section>

<main id="products">
  <div class="tabs">
    <button class="tab active" onclick="switchTab('groceries',this)">🛒 Groceries</button>
    <button class="tab" onclick="switchTab('stationery',this)">✏️ Stationery</button>
  </div>
  <div class="product-section active" id="groceries">
    <div class="section-title">Fresh <span>Groceries</span></div>
    <div class="products" id="grocery-grid"></div>
  </div>
  <div class="product-section" id="stationery">
    <div class="section-title">Quality <span>Stationery</span></div>
    <div class="products" id="stationery-grid"></div>
  </div>
</main>

<section class="about" id="about">
  <div class="about-inner">
    <div>
      <h2>Welcome to <span>BISMI</span></h2>
      <p>Your trusted neighbourhood store in Ayikarappadi, Kaidhakunda. We bring you the finest quality groceries and stationery at the best prices.</p>
      <p style="margin-top:12px">Located near the 4 Season Auditorium, we are always here for your daily needs.</p>
      <p style="margin-top:12px;color:#C4831A;font-weight:600">📞 +91 89432 54163</p>
    </div>
    <div class="about-features">
      <div class="feature"><div class="feature-icon">🌿</div><div class="feature-text"><div class="feature-title">Fresh & Quality</div>Best quality groceries sourced fresh daily</div></div>
      <div class="feature"><div class="feature-icon">💳</div><div class="feature-text"><div class="feature-title">UPI Payments</div>Pay instantly via GPay, PhonePe, Paytm & all UPI apps</div></div>
      <div class="feature"><div class="feature-icon">🎟️</div><div class="feature-text"><div class="feature-title">Token System</div>Unique token for every order — no bag confusion</div></div>
      <div class="feature"><div class="feature-icon">⏱️</div><div class="feature-text"><div class="feature-title">Quick Pickup</div>Order ready — collect within 1 hour</div></div>
    </div>
  </div>
</section>

<footer id="contact">
  <div class="footer-inner">
    <div class="footer-logo">BISMI</div>
    <div class="footer-address">Ayikarappadi, Kaidhakunda<br>Near 4 Season Auditorium<br>Open Daily · 8:00 AM – 9:00 PM</div>
    <div class="footer-wa">📱 WhatsApp & UPI: +91 89432 54163</div>
    <div class="footer-bottom">© 2026 BISMI Groceries & Stationery. All rights reserved.</div>
  </div>
</footer>

<!-- FLOATING CART — Bottom Right -->
<button class="cart-float" onclick="openCart()">
  🛒 Cart <span class="cart-float-count" id="cart-count">0</span>
</button>

<!-- Cart Panel -->
<div class="cart-overlay" id="cart-overlay" onclick="closeCart()"></div>
<div class="cart-panel" id="cart-panel">
  <div class="cart-header">
    <h3>Your Cart 🛒</h3>
    <button class="close-cart" onclick="closeCart()">✕</button>
  </div>
  <div class="cart-items" id="cart-items">
    <div class="cart-empty"><p>🛒</p>Your cart is empty</div>
  </div>
  <div class="cart-footer" id="cart-footer" style="display:none">
    <div class="name-label">YOUR NAME (FOR TOKEN)</div>
    <input class="cart-name-input" id="customer-name" type="text" placeholder="Enter your name...">
    <div class="cart-total"><span>Total</span><span class="cart-total-price" id="cart-total">₹0</span></div>
    <div class="pickup-notice">⏱️ <strong>Pickup within 1 hour</strong> — orders not collected will be cancelled.</div>
    <button class="checkout-btn" onclick="checkout('whatsapp')">📲 Order via WhatsApp</button>
    <button class="upi-btn" onclick="checkout('upi')">💳 Pay via UPI & Order</button>
  </div>
</div>

<!-- Order Token Modal -->
<div class="modal-overlay" id="order-modal">
  <div class="modal-box">
    <div class="modal-emoji">✅</div>
    <h2>Order Confirmed!</h2>
    <div class="token-badge">
      <div class="token-label">YOUR ORDER TOKEN</div>
      <div class="token-number" id="display-token">#BISMI-0000</div>
      <div class="token-sub">Show this token when you arrive at the shop</div>
    </div>
    <div class="modal-warning">⏱️ Please collect your order within <strong>1 hour</strong>.<br>Orders not picked up will be cancelled.</div>
    <div class="modal-info">Your order has been sent to BISMI on WhatsApp. Show your token number at the shop to collect your bag.</div>
    <button class="modal-btn" onclick="closeModal('order-modal')">Got it! 👍</button>
    <button class="modal-close-btn" onclick="closeModal('order-modal')">Close</button>
  </div>
</div>

<!-- UPI Payment Modal -->
<div class="modal-overlay" id="upi-modal">
  <div class="upi-modal-box">
    <div class="modal-emoji">💳</div>
    <h2>Pay via UPI</h2>
    <div class="upi-id-box">
      <div class="upi-id-label">UPI ID</div>
      <div class="upi-id-value">rinadh@fam</div>
    </div>
    <div class="upi-amount" id="upi-amount">Amount: ₹0</div>
    <div class="upi-apps">
      <div class="upi-app">📱 GPay</div>
      <div class="upi-app">📱 PhonePe</div>
      <div class="upi-app">📱 Paytm</div>
      <div class="upi-app">📱 Any UPI</div>
    </div>
    <div class="upi-steps">
      <strong>How to pay:</strong><br>
      1️⃣ Open GPay / PhonePe / Paytm<br>
      2️⃣ Send to UPI ID: <strong>rinadh@fam</strong><br>
      3️⃣ Enter the exact amount shown above<br>
      4️⃣ Add your token number in remarks<br>
      5️⃣ Click "Done — Paid" below
    </div>
    <button class="upi-done-btn" onclick="upiDone()">✅ Done — I have Paid</button>
    <button class="upi-cancel-btn" onclick="closeModal('upi-modal')">Cancel</button>
  </div>
</div>

<!-- Token after UPI -->
<div class="modal-overlay" id="upi-token-modal">
  <div class="modal-box">
    <div class="modal-emoji">🎉</div>
    <h2>Payment & Order Sent!</h2>
    <div class="token-badge">
      <div class="token-label">YOUR ORDER TOKEN</div>
      <div class="token-number" id="upi-display-token">#BISMI-0000</div>
      <div class="token-sub">Show this token when you arrive at the shop</div>
    </div>
    <div class="modal-warning">⏱️ Please collect your order within <strong>1 hour</strong>.<br>Orders not picked up will be cancelled.</div>
    <div class="modal-info">Your payment confirmation and order has been sent to BISMI via WhatsApp. Please bring your token number to collect your bag.</div>
    <button class="modal-btn" onclick="closeModal('upi-token-modal')">Got it! 👍</button>
  </div>
</div>

<script>
const SHOP_PHONE = '918943254163';
const UPI_ID = 'rinadh@fam';
const SHOP_NAME = 'BISMI Store';

const GROCERIES = [
  {id:1,name:'Basmati Rice',unit:'Per kg',price:75,emoji:'🍚'},
  {id:2,name:'Wheat Flour (Atta)',unit:'Per kg',price:45,emoji:'🌾'},
  {id:3,name:'Sugar',unit:'Per kg',price:42,emoji:'🍬'},
  {id:4,name:'Cooking Oil',unit:'Per litre',price:180,emoji:'🫙'},
  {id:5,name:'Red Lentils (Dal)',unit:'Per kg',price:95,emoji:'🫘'},
  {id:6,name:'Tea Powder',unit:'Per 250g',price:220,emoji:'🍵'},
  {id:7,name:'Coconut Oil',unit:'Per litre',price:200,emoji:'🥥'},
  {id:8,name:'Table Salt',unit:'Per kg',price:20,emoji:'🧂'},
  {id:9,name:'Vermicelli',unit:'Per 500g',price:35,emoji:'🍜'},
  {id:10,name:'Turmeric Powder',unit:'Per 100g',price:30,emoji:'🌿'},
  {id:11,name:'Chilli Powder',unit:'Per 100g',price:45,emoji:'🌶️'},
  {id:12,name:'Coriander Powder',unit:'Per 100g',price:28,emoji:'🌱'},
];
const STATIONERY = [
  {id:101,name:'A4 Notebook (200 pages)',unit:'Per piece',price:55,emoji:'📓'},
  {id:102,name:'Ball Pen (Blue)',unit:'Per piece',price:10,emoji:'🖊️'},
  {id:103,name:'Pencil Set (12 pcs)',unit:'Per set',price:60,emoji:'✏️'},
  {id:104,name:'Eraser',unit:'Per piece',price:5,emoji:'🧹'},
  {id:105,name:'Ruler (30cm)',unit:'Per piece',price:15,emoji:'📏'},
  {id:106,name:'Stapler',unit:'Per piece',price:85,emoji:'🔧'},
  {id:107,name:'A4 Paper (500 sheets)',unit:'Per ream',price:320,emoji:'📄'},
  {id:108,name:'Marker Set (10 colors)',unit:'Per set',price:120,emoji:'🖌️'},
  {id:109,name:'Scissors',unit:'Per piece',price:45,emoji:'✂️'},
  {id:110,name:'Highlighter Set',unit:'Per set',price:65,emoji:'🖍️'},
  {id:111,name:'Glue Stick',unit:'Per piece',price:25,emoji:'🔨'},
  {id:112,name:'Geometry Box',unit:'Per piece',price:95,emoji:'📐'},
];

let cart = {};
let pendingToken = '';
let pendingTotal = 0;

function generateToken(){return '#BISMI-'+Math.floor(1000+Math.random()*9000);}

function renderProducts(items,cid){
  document.getElementById(cid).innerHTML=items.map(p=>`
    <div class="product-card">
      <div class="product-img">${p.emoji}</div>
      <div class="product-info">
        <div class="product-name">${p.name}</div>
        <div class="product-unit">${p.unit}</div>
        <div class="product-footer">
          <div class="product-price">₹${p.price}</div>
          <button class="add-btn" id="btn-${p.id}" onclick="addToCart(${p.id},'${p.name}',${p.price},'${p.emoji}')">Add</button>
        </div>
      </div>
    </div>`).join('');
}

function addToCart(id,name,price,emoji){
  if(cart[id])cart[id].qty++;else cart[id]={id,name,price,emoji,qty:1};
  const b=document.getElementById('btn-'+id);
  if(b){b.textContent='Added ✓';b.classList.add('added');setTimeout(()=>{b.textContent='Add';b.classList.remove('added');},1000);}
  updateCart();
}
function updateCart(){
  const items=Object.values(cart);
  const total=items.reduce((s,i)=>s+i.price*i.qty,0);
  const count=items.reduce((s,i)=>s+i.qty,0);
  document.getElementById('cart-count').textContent=count;
  const container=document.getElementById('cart-items');
  const footer=document.getElementById('cart-footer');
  if(!items.length){container.innerHTML='<div class="cart-empty"><p>🛒</p>Your cart is empty</div>';footer.style.display='none';return;}
  footer.style.display='block';
  document.getElementById('cart-total').textContent='₹'+total;
  container.innerHTML=items.map(i=>`
    <div class="cart-item">
      <div class="cart-item-emoji">${i.emoji}</div>
      <div class="cart-item-info">
        <div class="cart-item-name">${i.name}</div>
        <div class="cart-item-price">₹${i.price} × ${i.qty} = ₹${i.price*i.qty}</div>
        <div class="cart-item-qty">
          <button class="qty-btn" onclick="changeQty(${i.id},-1)">−</button>
          <span class="qty-num">${i.qty}</span>
          <button class="qty-btn" onclick="changeQty(${i.id},1)">+</button>
        </div>
      </div>
      <button class="remove-btn" onclick="removeItem(${i.id})">🗑</button>
    </div>`).join('');
}
function changeQty(id,d){if(!cart[id])return;cart[id].qty+=d;if(cart[id].qty<=0)delete cart[id];updateCart();}
function removeItem(id){delete cart[id];updateCart();}
function openCart(){document.getElementById('cart-panel').classList.add('open');document.getElementById('cart-overlay').classList.add('open');}
function closeCart(){document.getElementById('cart-panel').classList.remove('open');document.getElementById('cart-overlay').classList.remove('open');}

function checkout(method){
  const items=Object.values(cart);
  if(!items.length)return;
  const name=document.getElementById('customer-name').value.trim()||'Customer';
  const total=items.reduce((s,i)=>s+i.price*i.qty,0);
  const token=generateToken();
  pendingToken=token;
  pendingTotal=total;

  let msg=`🎟️ *New Order ${token}*\n`;
  msg+=`👤 *Customer:* ${name}\n`;
  if(method==='upi') msg+=`💳 *Payment:* UPI (rinadh@fam)\n`;
  else msg+=`💵 *Payment:* Cash on Pickup\n`;
  msg+=`\n*Items:*\n`;
  items.forEach(i=>{msg+=`• ${i.emoji} ${i.name} × ${i.qty} = ₹${i.price*i.qty}\n`;});
  msg+=`\n*Total: ₹${total}*`;
  msg+=`\n⏱️ Customer will collect within 1 hour`;
  msg+=`\n🏷️ *Write token ${token} on the bag*`;

  closeCart();
  cart={};updateCart();
  document.getElementById('customer-name').value='';

  if(method==='upi'){
    document.getElementById('upi-amount').textContent=`Amount to Pay: ₹${total}`;
    document.getElementById('upi-modal').classList.add('open');
    // Store WhatsApp message for after payment
    window._pendingWAMsg=msg;
    window._pendingToken=token;
  } else {
    window.open(`https://wa.me/${SHOP_PHONE}?text=${encodeURIComponent(msg)}`,'_blank');
    document.getElementById('display-token').textContent=token;
    document.getElementById('order-modal').classList.add('open');
  }
}

function upiDone(){
  closeModal('upi-modal');
  // Send WhatsApp notification with payment confirmation
  let msg=window._pendingWAMsg+'\n\n✅ *Customer has completed UPI payment*';
  window.open(`https://wa.me/${SHOP_PHONE}?text=${encodeURIComponent(msg)}`,'_blank');
  document.getElementById('upi-display-token').textContent=window._pendingToken||pendingToken;
  document.getElementById('upi-token-modal').classList.add('open');
}

function closeModal(id){document.getElementById(id).classList.remove('open');}
function openWhatsApp(){window.open(`https://wa.me/${SHOP_PHONE}?text=${encodeURIComponent('👋 Hello BISMI! I would like to place an order.')}`,'_blank');}
function switchTab(tab,el){
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
  document.querySelectorAll('.product-section').forEach(s=>s.classList.remove('active'));
  el.classList.add('active');document.getElementById(tab).classList.add('active');
}

renderProducts(GROCERIES,'grocery-grid');
renderProducts(STATIONERY,'stationery-grid');
</script>
</body>
</html>
