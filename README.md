<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#650b16">
<meta name="description" content="Saravana Super Stores - Metals, home essentials, furniture and appliances in Tindivanam.">
<title>Saravana Super Stores | Home Essentials</title>
<style>
:root{--maroon:#650b16;--deep:#3e0710;--gold:#e7b94f;--cream:#fff7e9;--ink:#2d1c18;--muted:#76645d;--line:#ead9c2}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#fffdf9;color:var(--ink)}
button,input{font:inherit}button{cursor:pointer}
.top{background:var(--deep);color:#fff3d8;padding:8px 5%;display:flex;justify-content:space-between;gap:12px;font-size:12px}
header{background:linear-gradient(110deg,var(--deep),var(--maroon));color:white;padding:18px 5%;display:flex;align-items:center;gap:22px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:12px;min-width:245px}
.logo{width:58px;height:58px;border:2px solid var(--gold);border-radius:50%;display:grid;place-items:center;color:var(--gold);font-family:Georgia,serif;font-size:23px;font-weight:bold;outline:1px solid var(--gold);outline-offset:3px}
.brand h1{font:bold 25px Georgia,serif;color:#f6d47c;margin:0;line-height:1.05}
.brand small{display:block;margin-top:5px;color:#fff1d5}
.search{flex:1;display:flex;min-width:220px}
.search input{width:100%;padding:13px 15px;border:0;border-radius:8px 0 0 8px;outline:none}
.search button{border:0;background:var(--gold);color:#35100d;padding:0 18px;border-radius:0 8px 8px 0;font-weight:bold}
.actions{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.pill{border:1px solid #d9b55f;background:transparent;color:white;padding:9px 12px;border-radius:7px}
.pill.active{background:var(--gold);color:#32100c}
.cartbtn{background:var(--gold);border:0;border-radius:8px;padding:10px 14px;color:#32100c;font-weight:bold}
nav{background:#500811;color:white;display:flex;justify-content:center;gap:0;flex-wrap:wrap;border-top:1px solid #9b6829}
nav a{color:white;text-decoration:none;padding:14px 18px;font-size:14px}
nav a:hover,nav a:first-child{background:var(--gold);color:#3a0b0c}
.hero{background:linear-gradient(90deg,rgba(48,9,8,.88),rgba(48,9,8,.35)),radial-gradient(circle at 75% 45%,#b87935,#4b160d 65%);color:white;padding:55px 7%;min-height:285px;display:flex;align-items:center;justify-content:space-between;gap:24px}
.hero h2{font:bold clamp(30px,5vw,48px) Georgia,serif;max-width:570px;margin:0 0 12px;color:#ffe6ad}
.hero p{font-size:17px;line-height:1.5;max-width:520px}
.hero .cta{display:inline-block;background:var(--gold);color:#35100c;padding:13px 22px;border-radius:30px;text-decoration:none;font-weight:bold;margin-top:8px}
.hero-mark{font:bold clamp(42px,8vw,76px) Georgia,serif;color:#f3d17b;text-align:center;text-shadow:0 3px 15px #230600;border:2px solid #d8aa4e;border-radius:50%;width:190px;height:190px;display:grid;place-items:center;flex-shrink:0}
.status{max-width:1200px;margin:12px auto 0;padding:0 20px}
.status p{margin:0;padding:10px 13px;border-radius:8px;font-size:13px;overflow-wrap:anywhere}
.status .loading{background:#fff3d7;color:#70420c}
.status .error{background:#fde8e7;color:#8a1d18}
.status .ok{background:#e7f5e9;color:#17612a}
main{max-width:1200px;margin:auto;padding:28px 20px}
.section-title{text-align:center;font:bold 27px Georgia,serif;color:var(--maroon);margin:8px 0 20px}
.categories{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}
.cat{background:var(--cream);border:1px solid var(--line);border-radius:12px;padding:19px 10px;text-align:center;color:var(--maroon);font-weight:bold;box-shadow:0 3px 12px #5b270d0b;cursor:pointer}
.cat span{display:block;font-size:28px;margin-bottom:8px}
.cat span+span{font-size:14px;margin:0}
.benefits{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;background:#ffedc8;padding:18px;border-radius:12px;margin:28px 0}
.benefit{text-align:center;font-size:13px;font-weight:bold;color:#5a1a13}
.benefit b{display:block;font-size:23px;margin-bottom:5px}
.toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin:25px 0 15px}
.toolbar h2{margin:0;color:var(--maroon);font:bold 25px Georgia,serif}
.filters{display:flex;gap:8px;flex-wrap:wrap}
.filters button{background:white;border:1px solid var(--line);border-radius:20px;padding:8px 13px;color:var(--maroon)}
.filters button.selected{background:var(--maroon);color:white}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.product{border:1px solid var(--line);border-radius:12px;overflow:hidden;background:white;box-shadow:0 4px 16px #4a1b100b}
.photo{height:170px;background:linear-gradient(135deg,#fff7e8,#ead7bb);display:grid;place-items:center;font-size:65px;overflow:hidden}
.photo img{width:100%;height:100%;object-fit:cover}
.product-info{padding:13px}
.product h3{font-size:16px;margin:0 0 7px;color:#4a1514}
.product p{font-size:13px;color:var(--muted);min-height:32px;margin:0 0 10px;line-height:1.45}
.price{font-weight:bold;color:var(--maroon);margin-bottom:11px}
.old-price{color:#8b817b;text-decoration:line-through;font-size:12px;margin-left:7px;font-weight:normal}
.discount{display:inline-block;background:#fff0d1;color:#7b360d;border-radius:12px;padding:3px 8px;font-size:11px;margin-bottom:8px}
.add{width:100%;border:0;background:var(--maroon);color:white;padding:10px;border-radius:7px;font-weight:bold}
.add:hover{background:#8b1726}
.promo{margin:28px 0;background:linear-gradient(110deg,#143b27,#0d261b);color:#f6d57e;border-radius:14px;padding:28px;text-align:center}
.promo h2{font:bold 30px Georgia,serif;margin:0 0 8px}
.promo p{color:#fff4d9;margin:0}
footer{background:var(--deep);color:#fff0d1;padding:30px 5%;display:grid;grid-template-columns:2fr 1fr 1fr;gap:24px}
footer h3{color:var(--gold);font-family:Georgia,serif}
footer a{display:block;color:#fff0d1;text-decoration:none;margin:8px 0;font-size:14px}
.copyright{background:#28050a;color:#f5dfb9;text-align:center;padding:13px;font-size:12px}
.whatsapp{position:fixed;right:18px;bottom:18px;background:#168b51;color:white;text-decoration:none;padding:14px 18px;border-radius:30px;font-weight:bold;box-shadow:0 5px 18px #0003;z-index:5}
.modal{display:none;position:fixed;inset:0;background:#0008;z-index:10;align-items:center;justify-content:center;padding:16px}
.modal.open{display:flex}
.panel{background:white;border-radius:14px;padding:22px;width:min(500px,100%);max-height:85vh;overflow:auto}
.panel h2{color:var(--maroon);margin-top:0}
.cartline{display:flex;justify-content:space-between;align-items:center;gap:12px;border-bottom:1px solid var(--line);padding:10px 0}
.cartline button,.panel button{border:0;border-radius:7px;padding:10px 12px;background:var(--maroon);color:white}
.close{float:right;background:#eee!important;color:#333!important}
.empty{text-align:center;color:var(--muted);padding:25px;grid-column:1/-1}
@media(max-width:800px){.products{grid-template-columns:repeat(2,1fr)}.categories{grid-template-columns:repeat(2,1fr)}.benefits{grid-template-columns:repeat(2,1fr)}.hero-mark{width:125px;height:125px;font-size:48px}.brand h1{font-size:21px}footer{grid-template-columns:1fr 1fr}}
@media(max-width:520px){.top{font-size:10px}header{padding:15px 4%;gap:13px}.brand{width:100%}.search{order:3;flex-basis:100%}.actions{margin-left:auto}.hero{padding:35px 6%;min-height:230px}.hero-mark{display:none}nav a{padding:11px 10px;font-size:12px}.products{gap:10px}.photo{height:125px;font-size:52px}main{padding:22px 13px}footer{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="top"><span>✦ Welcome to Saravana Super Stores</span><span>English • தமிழ் | Customer Support</span></div>

<header>
  <div class="brand">
    <div class="logo">SSS</div>
    <div><h1>SARAVANA<br>SUPER STORES</h1><small>Metals • Home Essentials • Appliances</small></div>
  </div>
  <form class="search" id="searchForm">
    <input id="searchInput" placeholder="Search vessels, furniture, appliances..." aria-label="Search products">
    <button type="submit" aria-label="Search">⌕</button>
  </form>
  <div class="actions">
    <button class="pill active" id="enBtn" type="button">English</button>
    <button class="pill" id="taBtn" type="button">தமிழ்</button>
    <button class="cartbtn" id="openCart" type="button">🛒 Cart (<span id="cartCount">0</span>)</button>
  </div>
</header>

<nav>
  <a href="#home" data-en="Home" data-ta="முகப்பு">Home</a>
  <a href="#categories" data-en="Categories" data-ta="வகைகள்">Categories</a>
  <a href="#offers" data-en="Offers" data-ta="சலுகைகள்">Offers</a>
  <a href="#products" data-en="Products" data-ta="பொருட்கள்">Products</a>
  <a href="#contact" data-en="Contact" data-ta="தொடர்பு">Contact</a>
</nav>

<section class="hero" id="home">
  <div>
    <h2 data-en="Everything for Your Home, All in One Place" data-ta="உங்கள் வீட்டிற்குத் தேவையான அனைத்தும் ஒரே இடத்தில்">Everything for Your Home, All in One Place</h2>
    <p data-en="Explore quality vessels, kitchen essentials, furniture and home appliances at Saravana Super Stores." data-ta="தரமான பாத்திரங்கள், சமையலறை பொருட்கள், மரச்சாமான்கள் மற்றும் வீட்டு உபயோகப் பொருட்களைத் தேர்வு செய்யுங்கள்.">Explore quality vessels, kitchen essentials, furniture and home appliances at Saravana Super Stores.</p>
    <a class="cta" href="#products" data-en="Explore Products →" data-ta="பொருட்களைப் பார்க்க →">Explore Products →</a>
  </div>
  <div class="hero-mark">SSS</div>
</section>

<div class="status" id="dbStatus" aria-live="polite"><p class="loading">Connecting to the product catalogue…</p></div>

<main>
  <h2 class="section-title" id="categories" data-en="Shop by Category" data-ta="வகைகளின்படி வாங்குங்கள்">Shop by Category</h2>
  <div class="categories">
    <div class="cat" data-cat="Stainless Steel"><span>🍲</span><span data-en="Stainless Steel Vessels" data-ta="ஸ்டெயின்லெஸ் ஸ்டீல் பாத்திரங்கள்">Stainless Steel Vessels</span></div>
    <div class="cat" data-cat="Aluminium"><span>🥘</span><span data-en="Aluminium Vessels" data-ta="அலுமினிய பாத்திரங்கள்">Aluminium Vessels</span></div>
    <div class="cat" data-cat="Brass & Copper"><span>🏺</span><span data-en="Brass & Copper" data-ta="பித்தளை மற்றும் செம்பு">Brass & Copper</span></div>
    <div class="cat" data-cat="Kitchen"><span>🍳</span><span data-en="Kitchen Essentials" data-ta="சமையலறை உபகரணங்கள்">Kitchen Essentials</span></div>
    <div class="cat" data-cat="Appliances"><span>🔌</span><span data-en="Home Appliances" data-ta="வீட்டு உபகரணங்கள்">Home Appliances</span></div>
    <div class="cat" data-cat="Furniture"><span>🪑</span><span data-en="Furniture" data-ta="மரச்சாமான்கள்">Furniture</span></div>
    <div class="cat" data-cat="Accessories"><span>🥄</span><span data-en="Kitchen Accessories" data-ta="சமையலறை துணைப் பொருட்கள்">Kitchen Accessories</span></div>
    <div class="cat" data-cat="All"><span>▦</span><span data-en="View All Products" data-ta="அனைத்து பொருட்களும்">View All Products</span></div>
  </div>

  <div class="benefits">
    <div class="benefit"><b>🚚</b><span data-en="Local Store Service" data-ta="உள்ளூர் கடை சேவை">Local Store Service</span></div>
    <div class="benefit"><b>✓</b><span data-en="Quality Products" data-ta="தரமான பொருட்கள்">Quality Products</span></div>
    <div class="benefit"><b>🎁</b><span data-en="Special Offers" data-ta="சிறப்பு சலுகைகள்">Special Offers</span></div>
    <div class="benefit"><b>☎</b><span data-en="WhatsApp Support" data-ta="வாட்ஸ்அப் உதவி">WhatsApp Support</span></div>
  </div>

  <section id="products">
    <div class="toolbar">
      <h2 data-en="Featured Products" data-ta="சிறப்பு பொருட்கள்">Featured Products</h2>
      <div class="filters">
        <button type="button" class="selected" data-filter="All" data-en="All" data-ta="அனைத்தும்">All</button>
        <button type="button" data-filter="Stainless Steel" data-en="Vessels" data-ta="பாத்திரங்கள்">Vessels</button>
        <button type="button" data-filter="Kitchen" data-en="Kitchen" data-ta="சமையலறை">Kitchen</button>
        <button type="button" data-filter="Furniture" data-en="Furniture" data-ta="மரச்சாமான்கள்">Furniture</button>
        <button type="button" data-filter="Appliances" data-en="Appliances" data-ta="உபகரணங்கள்">Appliances</button>
      </div>
    </div>
    <div class="products" id="productGrid"><div class="empty">Loading products…</div></div>
  </section>

  <section class="promo" id="offers">
    <h2 data-en="Special Offers at Our Store" data-ta="எங்கள் கடையில் சிறப்பு சலுகைகள்">Special Offers at Our Store</h2>
    <p data-en="Contact us to know today's prices, availability and current offers." data-ta="இன்றைய விலை, இருப்பு மற்றும் சலுகைகளுக்கு எங்களைத் தொடர்பு கொள்ளுங்கள்.">Contact us to know today's prices, availability and current offers.</p>
  </section>
</main>

<footer id="contact">
  <div>
    <h3>SARAVANA SUPER STORES</h3>
    <p>Metals • Home Essentials • Appliances</p>
    <p>43, Kamakshi Amman Temple Street,<br>Tindivanam – 604001, Tamil Nadu</p>
  </div>
  <div>
    <h3>Quick Links</h3>
    <a href="#home">Home</a><a href="#categories">Categories</a><a href="#products">Products</a><a href="#offers">Offers</a>
  </div>
  <div>
    <h3>Contact & Support</h3>
    <a href="https://wa.me/919842778753" target="_blank" rel="noopener">WhatsApp: 98427 78753</a>
    <a href="https://www.google.com/maps/search/?api=1&query=43%2C+Kamakshi+Amman+Temple+Street%2C+Tindivanam+604001" target="_blank" rel="noopener">View Store Location</a>
    <a href="tel:9842778753">Call the Store</a>
  </div>
</footer>

<div class="copyright">© <span id="year"></span> Saravana Super Stores. All rights reserved.</div>
<a class="whatsapp" href="https://wa.me/919842778753?text=Hello%20Saravana%20Super%20Stores%2C%20I%20have%20a%20product%20enquiry." target="_blank" rel="noopener">☏ WhatsApp</a>

<div class="modal" id="cartModal" role="dialog" aria-modal="true" aria-label="Shopping cart">
  <div class="panel">
    <button class="close" id="closeCart" type="button">✕</button>
    <h2 id="cartHeading">Your Cart</h2>
    <div id="cartItems"></div>
    <p><b><span id="itemsLabel">Items:</span> <span id="cartTotal">0</span></b></p>
    <button id="sendOrder" type="button">Send Order Enquiry on WhatsApp</button>
  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
"use strict";

/* Supabase browser configuration.
   Use only the publishable/anon key here. Never use a secret or service_role key. */
const SUPABASE_URL = "https://fygdfvndkptmlwlreyay.supabase.co";
const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_OpjRy1pWKD7OUYzQ_P9ESA_tjeI-Glp";
const TABLE_NAME = "products";
const WHATSAPP_NUMBER = "919842778753";

let supabaseClient = null;
let products = [];
let cart = [];
let currentFilter = "All";
let lang = "en";

const grid = document.getElementById("productGrid");
const statusBox = document.getElementById("dbStatus");
const cartModal = document.getElementById("cartModal");

function setDbStatus(message, type) {
  statusBox.replaceChildren();
  const p = document.createElement("p");
  p.className = type;
  p.textContent = message;
  statusBox.appendChild(p);
}

function pick(row, names, fallback = "") {
  for (const name of names) {
    if (row[name] !== undefined && row[name] !== null && row[name] !== "") return row[name];
  }
  return fallback;
}

function normalizeProduct(row, index) {
  const activeValue = pick(row, ["is_active", "active", "published"], true);
  const active = !(
    activeValue === false || activeValue === 0 ||
    String(activeValue).toLowerCase() === "false" ||
    String(activeValue) === "0"
  );
  return {
    id: String(pick(row, ["id", "product_id", "uuid"], index + 1)),
    name: String(pick(row, ["name", "product_name", "title"], "Product")),
    name_ta: String(pick(row, ["name_ta", "tamil_name"], "")),
    category: String(pick(row, ["category", "category_name", "type"], "Other")),
    category_ta: String(pick(row, ["category_ta", "tamil_category"], "")),
    desc: String(pick(row, ["description", "desc", "details"], "")),
    desc_ta: String(pick(row, ["description_ta", "tamil_description"], "")),
    price: pick(row, ["price", "selling_price", "sale_price", "amount"], ""),
    originalPrice: pick(row, ["original_price", "mrp", "old_price"], ""),
    discount: pick(row, ["discount", "discount_percent", "discount_percentage"], ""),
    image: String(pick(row, ["image_url", "image", "photo_url", "image_path"], "")),
    icon: String(pick(row, ["icon", "emoji"], "🛍️")),
    active
  };
}

function escapeHtml(value) {
  return String(value ?? "").replace(/[&<>"']/g, ch => ({
    "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;"
  })[ch]);
}

function money(value) {
  const number = Number(value);
  return Number.isFinite(number) ? "₹" + number.toLocaleString("en-IN") : escapeHtml(value);
}

function displayPrice(product) {
  if (product.price === "" || product.price === null) {
    return lang === "en" ? "Ask for price" : "விலைக்கு தொடர்பு கொள்ளவும்";
  }
  return money(product.price);
}

function categoryMatches(productCategory, selectedCategory) {
  if (selectedCategory === "All") return true;
  const actual = String(productCategory).toLowerCase().trim();
  const selected = selectedCategory.toLowerCase().trim();

  if (selected === "stainless steel") {
    return actual.includes("stainless") || actual.includes("steel") || actual.includes("vessel");
  }
  if (selected === "kitchen") {
    return actual.includes("kitchen") || actual.includes("accessor");
  }
  if (selected === "aluminium") return actual.includes("aluminium") || actual.includes("aluminum");
  if (selected === "brass & copper") return actual.includes("brass") || actual.includes("copper");
  return actual === selected || actual.includes(selected);
}

function renderProducts() {
  const query = document.getElementById("searchInput").value.trim().toLowerCase();
  const shown = products.filter(product => {
    const matchesCategory = categoryMatches(product.category, currentFilter);
    const searchable = [
      product.name, product.category, product.desc,
      product.name_ta, product.category_ta, product.desc_ta
    ].join(" ").toLowerCase();
    return matchesCategory && searchable.includes(query);
  });

  if (!shown.length) {
    grid.innerHTML = '<div class="empty">No products found. Check your search or add products to the Supabase products table.</div>';
    return;
  }

  grid.innerHTML = shown.map(product => {
    const name = lang === "ta" && product.name_ta ? product.name_ta : product.name;
    const description = lang === "ta" && product.desc_ta ? product.desc_ta : product.desc;
    const discountNumber = Number(product.discount);
    const discountMarkup = product.discount !== "" && Number.isFinite(discountNumber) && discountNumber > 0
      ? `<div class="discount">${escapeHtml(product.discount)}% OFF</div>` : "";
    const oldPriceMarkup = product.originalPrice !== ""
      ? `<span class="old-price">${money(product.originalPrice)}</span>` : "";
    const imageMarkup = product.image
      ? `<img class="product-image" src="${escapeHtml(product.image)}" alt="${escapeHtml(name)}" loading="lazy">`
      : `<span class="product-icon">${escapeHtml(product.icon)}</span>`;

    return `<article class="product">
      <div class="photo">${imageMarkup}</div>
      <div class="product-info">
        ${discountMarkup}
        <h3>${escapeHtml(name)}</h3>
        <p>${escapeHtml(description || (lang === "en" ? "Contact the store for details." : "விவரங்களுக்கு கடையைத் தொடர்பு கொள்ளவும்."))}</p>
        <div class="price">${displayPrice(product)}${oldPriceMarkup}</div>
        <button class="add" type="button" data-add="${escapeHtml(product.id)}">${lang === "en" ? "＋ Add to Cart" : "＋ கூடையில் சேர்"}</button>
      </div>
    </article>`;
  }).join("");

  grid.querySelectorAll(".product-image").forEach(img => {
    img.addEventListener("error", () => {
      const fallback = document.createElement("span");
      fallback.className = "product-icon";
      fallback.textContent = "🛍️";
      img.replaceWith(fallback);
    }, { once: true });
  });

  grid.querySelectorAll("[data-add]").forEach(button => {
    button.addEventListener("click", () => addToCart(button.dataset.add));
  });
}

async function loadProducts() {
  setDbStatus("Connecting to the product catalogue…", "loading");
  grid.innerHTML = '<div class="empty">Loading products…</div>';

  try {
    if (!window.supabase || typeof window.supabase.createClient !== "function") {
      throw new Error("Supabase library did not load. Check your internet connection and reload the page.");
    }

    supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY);

    const request = supabaseClient.from(TABLE_NAME).select("*");
    const timeout = new Promise((_, reject) => {
      setTimeout(() => reject(new Error("The database request timed out. Please reload and check your internet connection.")), 15000);
    });
    const result = await Promise.race([request, timeout]);

    if (result.error) throw result.error;

    products = (result.data || []).map(normalizeProduct).filter(product => product.active);
    renderProducts();

    if (products.length > 0) {
      setDbStatus(`Connected to Supabase. ${products.length} active product(s) loaded.`, "ok");
    } else {
      setDbStatus("Connected to Supabase, but no active products were returned. Check that the products table has rows and that the SELECT policy allows public reading.", "loading");
    }
  } catch (error) {
    console.error("Supabase product load error:", error);
    setDbStatus(
      "Could not load products: " + (error.message || "Unknown error") +
      " Check the table name, column access, internet connection and Supabase SELECT policy.",
      "error"
    );
    grid.innerHTML = '<div class="empty">Products could not be loaded. Please check the database connection.</div>';
  }
}

function addToCart(id) {
  const product = products.find(item => String(item.id) === String(id));
  if (!product) return;

  const existing = cart.find(item => String(item.id) === String(id));
  if (existing) existing.qty += 1;
  else cart.push({ ...product, qty: 1 });

  updateCart();
  alert(lang === "en" ? "Added to cart" : "கூடையில் சேர்க்கப்பட்டது");
}

function updateCart() {
  const count = cart.reduce((sum, item) => sum + item.qty, 0);
  document.getElementById("cartCount").textContent = count;
  document.getElementById("cartTotal").textContent = count;

  const cartItems = document.getElementById("cartItems");
  if (!cart.length) {
    cartItems.innerHTML = '<div class="empty">Your cart is empty.</div>';
    return;
  }

  cartItems.innerHTML = cart.map(item => `
    <div class="cartline">
      <span>${escapeHtml(lang === "ta" && item.name_ta ? item.name_ta : item.name)} × ${item.qty}</span>
      <button type="button" data-remove="${escapeHtml(item.id)}">Remove</button>
    </div>
  `).join("");

  cartItems.querySelectorAll("[data-remove]").forEach(button => {
    button.addEventListener("click", () => removeFromCart(button.dataset.remove));
  });
}

function removeFromCart(id) {
  const item = cart.find(product => String(product.id) === String(id));
  if (!item) return;
  item.qty -= 1;
  if (item.qty <= 0) cart = cart.filter(product => String(product.id) !== String(id));
  updateCart();
}

function setLanguage(language) {
  lang = language;
  document.documentElement.lang = language === "ta" ? "ta" : "en";

  document.querySelectorAll("[data-en][data-ta]").forEach(element => {
    element.textContent = element.dataset[language];
  });

  document.getElementById("enBtn").classList.toggle("active", language === "en");
  document.getElementById("taBtn").classList.toggle("active", language === "ta");
  document.getElementById("searchInput").placeholder = language === "en"
    ? "Search vessels, furniture, appliances..."
    : "பாத்திரங்கள், மரச்சாமான்கள், உபகரணங்களைத் தேடுங்கள்...";
  document.getElementById("cartHeading").textContent = language === "en" ? "Your Cart" : "உங்கள் கூடை";
  document.getElementById("itemsLabel").textContent = language === "en" ? "Items:" : "பொருட்கள்:";
  document.getElementById("sendOrder").textContent = language === "en"
    ? "Send Order Enquiry on WhatsApp"
    : "வாட்ஸ்அப்பில் விசாரணை அனுப்பவும்";

  renderProducts();
  updateCart();
}

document.getElementById("searchForm").addEventListener("submit", event => {
  event.preventDefault();
  renderProducts();
});
document.getElementById("searchInput").addEventListener("input", renderProducts);

document.querySelectorAll("[data-filter]").forEach(button => {
  button.addEventListener("click", () => {
    currentFilter = button.dataset.filter;
    document.querySelectorAll("[data-filter]").forEach(item => item.classList.toggle("selected", item === button));
    renderProducts();
    document.getElementById("products").scrollIntoView({ behavior: "smooth" });
  });
});

document.querySelectorAll("[data-cat]").forEach(category => {
  category.addEventListener("click", () => {
    currentFilter = category.dataset.cat;
    document.querySelectorAll("[data-filter]").forEach(button => {
      button.classList.toggle("selected", button.dataset.filter === currentFilter);
    });
    renderProducts();
    document.getElementById("products").scrollIntoView({ behavior: "smooth" });
  });
});

document.getElementById("enBtn").addEventListener("click", () => setLanguage("en"));
document.getElementById("taBtn").addEventListener("click", () => setLanguage("ta"));

document.getElementById("openCart").addEventListener("click", () => {
  updateCart();
  cartModal.classList.add("open");
});
document.getElementById("closeCart").addEventListener("click", () => cartModal.classList.remove("open"));
cartModal.addEventListener("click", event => {
  if (event.target === cartModal) cartModal.classList.remove("open");
});

document.getElementById("sendOrder").addEventListener("click", () => {
  if (!cart.length) {
    alert(lang === "en" ? "Your cart is empty." : "உங்கள் கூடை காலியாக உள்ளது.");
    return;
  }

  const lines = cart.map(item => {
    const name = lang === "ta" && item.name_ta ? item.name_ta : item.name;
    return `${name} x ${item.qty}`;
  });
  const heading = lang === "en" ? "Hello Saravana Super Stores, I would like to enquire about:" : "வணக்கம், கீழே உள்ள பொருட்கள் பற்றி விசாரிக்க விரும்புகிறேன்:";
  const message = `${heading}\n${lines.join("\n")}`;
  window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`, "_blank", "noopener");
});

document.getElementById("year").textContent = new Date().getFullYear();
updateCart();
loadProducts();
</script>
</body>
</html>
