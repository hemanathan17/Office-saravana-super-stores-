<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#650b16">
<title>Saravana Super Stores | Home Essentials</title>
<style>
:root{--maroon:#650b16;--deep:#3e0710;--gold:#e7b94f;--cream:#fff7e9;--ink:#2d1c18;--muted:#76645d;--line:#ead9c2}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#fffdf9;color:var(--ink)}button,input{font:inherit}button{cursor:pointer}
.top{background:var(--deep);color:#fff3d8;padding:8px 5%;display:flex;justify-content:space-between;gap:12px;font-size:12px}
header{background:linear-gradient(110deg,var(--deep),var(--maroon));color:white;padding:18px 5%;display:flex;align-items:center;gap:22px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:12px;min-width:245px}.logo{width:58px;height:58px;border:2px solid var(--gold);border-radius:50%;display:grid;place-items:center;color:var(--gold);font-family:Georgia,serif;font-size:23px;font-weight:bold;outline:1px solid var(--gold);outline-offset:3px}.brand h1{font: bold 25px Georgia,serif;color:#f6d47c;margin:0;line-height:1.05}.brand small{display:block;margin-top:5px;color:#fff1d5}
.search{flex:1;display:flex;min-width:220px}.search input{width:100%;padding:13px 15px;border:0;border-radius:8px 0 0 8px;outline:none}.search button{border:0;background:var(--gold);color:#35100d;padding:0 18px;border-radius:0 8px 8px 0;font-weight:bold}
.actions{display:flex;align-items:center;gap:10px}.pill{border:1px solid #d9b55f;background:transparent;color:white;padding:9px 12px;border-radius:7px}.pill.active{background:var(--gold);color:#32100c}.cartbtn{background:var(--gold);border:0;border-radius:8px;padding:10px 14px;color:#32100c;font-weight:bold}
nav{background:#500811;color:white;display:flex;justify-content:center;gap:0;flex-wrap:wrap;border-top:1px solid #9b6829}nav a{color:white;text-decoration:none;padding:14px 18px;font-size:14px}nav a:hover,nav a:first-child{background:var(--gold);color:#3a0b0c}
.hero{background:linear-gradient(90deg,rgba(48,9,8,.88),rgba(48,9,8,.35)),radial-gradient(circle at 75% 45%,#b87935,#4b160d 65%);color:white;padding:55px 7%;min-height:285px;display:flex;align-items:center;justify-content:space-between;gap:24px}.hero h2{font: bold clamp(30px,5vw,48px) Georgia,serif;max-width:570px;margin:0 0 12px;color:#ffe6ad}.hero p{font-size:17px;line-height:1.5;max-width:520px}.hero .cta{display:inline-block;background:var(--gold);color:#35100c;padding:13px 22px;border-radius:30px;text-decoration:none;font-weight:bold;margin-top:8px}.hero-mark{font: bold clamp(42px,8vw,76px) Georgia,serif;color:#f3d17b;text-align:center;text-shadow:0 3px 15px #230600;border:2px solid #d8aa4e;border-radius:50%;width:190px;height:190px;display:grid;place-items:center;flex-shrink:0}
main{max-width:1200px;margin:auto;padding:28px 20px}.section-title{text-align:center;font: bold 27px Georgia,serif;color:var(--maroon);margin:8px 0 20px}.categories{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.cat{background:var(--cream);border:1px solid var(--line);border-radius:12px;padding:19px 10px;text-align:center;color:var(--maroon);font-weight:bold;box-shadow:0 3px 12px #5b270d0b}.cat span{display:block;font-size:28px;margin-bottom:8px}
.benefits{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;background:#ffedc8;padding:18px;border-radius:12px;margin:28px 0}.benefit{text-align:center;font-size:13px;font-weight:bold;color:#5a1a13}.benefit b{display:block;font-size:23px;margin-bottom:5px}
.toolbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin:25px 0 15px}.toolbar h2{margin:0;color:var(--maroon);font: bold 25px Georgia,serif}.filters{display:flex;gap:8px;flex-wrap:wrap}.filters button{background:white;border:1px solid var(--line);border-radius:20px;padding:8px 13px;color:var(--maroon)}.filters button.selected{background:var(--maroon);color:white}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}.product{border:1px solid var(--line);border-radius:12px;overflow:hidden;background:white;box-shadow:0 4px 16px #4a1b100b}.photo{height:150px;background:linear-gradient(135deg,#fff7e8,#ead7bb);display:grid;place-items:center;font-size:65px}.product-info{padding:13px}.product h3{font-size:16px;margin:0 0 7px;color:#4a1514}.product p{font-size:13px;color:var(--muted);min-height:32px;margin:0 0 10px}.price{font-weight:bold;color:var(--maroon);margin-bottom:11px}.add{width:100%;border:0;background:var(--maroon);color:white;padding:10px;border-radius:7px;font-weight:bold}.add:hover{background:#8b1726}
.promo{margin:28px 0;background:linear-gradient(110deg,#143b27,#0d261b);color:#f6d57e;border-radius:14px;padding:28px;text-align:center}.promo h2{font: bold 30px Georgia,serif;margin:0 0 8px}.promo p{color:#fff4d9;margin:0}
footer{background:var(--deep);color:#fff0d1;padding:30px 5%;display:grid;grid-template-columns:2fr 1fr 1fr;gap:24px}footer h3{color:var(--gold);font-family:Georgia,serif}footer a{display:block;color:#fff0d1;text-decoration:none;margin:8px 0;font-size:14px}.copyright{background:#28050a;color:#f5dfb9;text-align:center;padding:13px;font-size:12px}
.whatsapp{position:fixed;right:18px;bottom:18px;background:#168b51;color:white;text-decoration:none;padding:14px 18px;border-radius:30px;font-weight:bold;box-shadow:0 5px 18px #0003;z-index:5}
.modal{display:none;position:fixed;inset:0;background:#0008;z-index:10;align-items:center;justify-content:center;padding:16px}.modal.open{display:flex}.panel{background:white;border-radius:14px;padding:22px;width:min(500px,100%);max-height:85vh;overflow:auto}.panel h2{color:var(--maroon);margin-top:0}.cartline{display:flex;justify-content:space-between;gap:12px;border-bottom:1px solid var(--line);padding:10px 0}.panel button{border:0;border-radius:7px;padding:11px 14px;background:var(--maroon);color:white}.close{float:right;background:#eee!important;color:#333!important}
.empty{text-align:center;color:var(--muted);padding:25px}
@media(max-width:800px){.products{grid-template-columns:repeat(2,1fr)}.categories{grid-template-columns:repeat(2,1fr)}.benefits{grid-template-columns:repeat(2,1fr)}.hero-mark{width:125px;height:125px;font-size:48px}.brand h1{font-size:21px}footer{grid-template-columns:1fr 1fr}}
@media(max-width:520px){.top{font-size:10px}header{padding:15px 4%;gap:13px}.brand{width:100%}.search{order:3;flex-basis:100%}.actions{margin-left:auto}.hero{padding:35px 6%;min-height:230px}.hero-mark{display:none}nav a{padding:11px 10px;font-size:12px}.products{gap:10px}.photo{height:115px;font-size:52px}main{padding:22px 13px}footer{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="top"><span>✦ Welcome to Saravana Super Stores</span><span>English • தமிழ் | Customer Support</span></div>
<header>
  <div class="brand"><div class="logo">SSS</div><div><h1>SARAVANA<br>SUPER STORES</h1><small>Metals • Home Essentials • Appliances</small></div></div>
  <form class="search" id="searchForm"><input id="searchInput" placeholder="Search vessels, furniture, appliances..." aria-label="Search products"><button type="submit" aria-label="Search">⌕</button></form>
  <div class="actions"><button class="pill active" id="enBtn">English</button><button class="pill" id="taBtn">தமிழ்</button><button class="cartbtn" id="openCart">🛒 Cart (<span id="cartCount">0</span>)</button></div>
</header>
<nav><a href="#home" data-en="Home" data-ta="முகப்பு">Home</a><a href="#categories" data-en="Categories" data-ta="வகைகள்">Categories</a><a href="#offers" data-en="Offers" data-ta="சலுகைகள்">Offers</a><a href="#products" data-en="Products" data-ta="பொருட்கள்">Products</a><a href="#contact" data-en="Contact" data-ta="தொடர்பு">Contact</a></nav>
<section class="hero" id="home"><div><h2 data-en="Everything for Your Home, All in One Place" data-ta="உங்கள் வீட்டிற்குத் தேவையான அனைத்தும் ஒரே இடத்தில்">Everything for Your Home, All in One Place</h2><p data-en="Explore quality vessels, kitchen essentials, furniture and home appliances at Saravana Super Stores." data-ta="தரமான பாத்திரங்கள், சமையலறை பொருட்கள், மரச்சாமான்கள் மற்றும் வீட்டு உபயோகப் பொருட்களைத் தேர்வு செய்யுங்கள்.">Explore quality vessels, kitchen essentials, furniture and home appliances at Saravana Super Stores.</p><a class="cta" href="#products" data-en="Explore Products →" data-ta="பொருட்களைப் பார்க்க →">Explore Products →</a></div><div class="hero-mark">SSS</div></section>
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
  <div class="benefits"><div class="benefit"><b>🚚</b><span data-en="Local Store Service" data-ta="உள்ளூர் கடை சேவை">Local Store Service</span></div><div class="benefit"><b>✓</b><span data-en="Quality Products" data-ta="தரமான பொருட்கள்">Quality Products</span></div><div class="benefit"><b>🎁</b><span data-en="Special Offers" data-ta="சிறப்பு சலுகைகள்">Special Offers</span></div><div class="benefit"><b>☎</b><span data-en="WhatsApp Support" data-ta="வாட்ஸ்அப் உதவி">WhatsApp Support</span></div></div>
  <section id="products"><div class="toolbar"><h2 data-en="Featured Products" data-ta="சிறப்பு பொருட்கள்">Featured Products</h2><div class="filters"><button class="selected" data-filter="All">All</button><button data-filter="Stainless Steel">Vessels</button><button data-filter="Kitchen">Kitchen</button><button data-filter="Furniture">Furniture</button><button data-filter="Appliances">Appliances</button></div></div><div class="products" id="productGrid"></div></section>
  <section class="promo" id="offers"><h2 data-en="Special Offers at Our Store" data-ta="எங்கள் கடையில் சிறப்பு சலுகைகள்">Special Offers at Our Store</h2><p data-en="Contact us to know today's prices, availability and current offers." data-ta="இன்றைய விலை, இருப்பு மற்றும் சலுகைகளுக்கு எங்களைத் தொடர்பு கொள்ளுங்கள்.">Contact us to know today's prices, availability and current offers.</p></section>
</main>
<footer id="contact"><div><h3>SARAVANA SUPER STORES</h3><p>Metals • Home Essentials • Appliances</p><p>43, Kamakshi Amman Temple Street,<br>Tindivanam – 604001, Tamil Nadu</p></div><div><h3>Quick Links</h3><a href="#home">Home</a><a href="#categories">Categories</a><a href="#products">Products</a><a href="#offers">Offers</a></div><div><h3>Contact & Support</h3><a href="https://wa.me/919842778753" target="_blank" rel="noopener">WhatsApp: 98427 78753</a><a href="https://www.google.com/maps/search/?api=1&query=43%2C+Kamakshi+Amman+Temple+Street%2C+Tindivanam+604001" target="_blank" rel="noopener">View Store Location</a><a href="tel:9842778753">Call the Store</a></div></footer>
<div class="copyright">© <span id="year"></span> Saravana Super Stores. All rights reserved.</div>
<a class="whatsapp" href="https://wa.me/919842778753?text=Hello%20Saravana%20Super%20Stores%2C%20I%20have%20a%20product%20enquiry." target="_blank" rel="noopener">☏ WhatsApp</a>
<div class="modal" id="cartModal" role="dialog" aria-modal="true" aria-label="Shopping cart"><div class="panel"><button class="close" id="closeCart">✕</button><h2>Your Cart</h2><div id="cartItems"></div><p><b>Items: <span id="cartTotal">0</span></b></p><button id="sendOrder">Send Order Enquiry on WhatsApp</button></div></div>
<script>
// Replace these demo entries with your real shop products and confirmed prices.
const products=[
 {id:1,name:"Stainless Steel Cooking Pot",category:"Stainless Steel",desc:"Everyday cooking vessel • Ask for price",price:"Ask for price",icon:"🍲"},
 {id:2,name:"Stainless Steel Storage Container",category:"Stainless Steel",desc:"Kitchen storage • Ask for price",price:"Ask for price",icon:"🥣"},
 {id:3,name:"Aluminium Cooking Vessel",category:"Aluminium",desc:"Lightweight cookware • Ask for price",price:"Ask for price",icon:"🥘"},
 {id:4,name:"Brass & Copper Items",category:"Brass & Copper",desc:"Traditional home essentials • Ask for price",price:"Ask for price",icon:"🏺"},
 {id:5,name:"Kitchen Utensil Set",category:"Kitchen",desc:"Useful everyday kitchen tools • Ask for price",price:"Ask for price",icon:"🥄"},
 {id:6,name:"Home Appliance",category:"Appliances",desc:"Contact the store for available models",price:"Ask for price",icon:"🔌"},
 {id:7,name:"Home Furniture",category:"Furniture",desc:"Contact the store for available designs",price:"Ask for price",icon:"🪑"},
 {id:8,name:"Kitchen Accessories",category:"Accessories",desc:"Everyday kitchen accessories • Ask for price",price:"Ask for price",icon:"🍴"}
];
let cart=[];let currentFilter="All";let lang="en";
const grid=document.getElementById("productGrid");
function renderProducts(){const q=document.getElementById("searchInput").value.toLowerCase();const shown=products.filter(p=>(currentFilter==="All"||p.category===currentFilter)&&(p.name+" "+p.category+" "+p.desc).toLowerCase().includes(q));grid.innerHTML=shown.length?shown.map(p=>`<article class="product"><div class="photo" aria-hidden="true">${p.icon}</div><div class="product-info"><h3>${p.name}</h3><p>${p.desc}</p><div class="price">${p.price}</div><button class="add" onclick="addToCart(${p.id})">${lang==="en"?"＋ Add to Cart":"＋ கூடையில் சேர்"}</button></div></article>`).join(""):'<div class="empty">No matching products found.</div>'}
function addToCart(id){const p=products.find(x=>x.id===id);const found=cart.find(x=>x.id===id);if(found)found.qty++;else cart.push({...p,qty:1});updateCart();alert(lang==="en"?"Added to cart":"கூடையில் சேர்க்கப்பட்டது")}
function updateCart(){document.getElementById("cartCount").textContent=cart.reduce((s,p)=>s+p.qty,0);document.getElementById("cartTotal").textContent=cart.reduce((s,p)=>s+p.qty,0);document.getElementById("cartItems").innerHTML=cart.length?cart.map(p=>`<div class="cartline"><span>${p.name} × ${p.qty}</span><button onclick="removeFromCart(${p.id})">Remove</button></div>`).join(""):'<div class="empty">Your cart is empty.</div>'}
function removeFromCart(id){cart=cart.filter(p=>p.id!==id);updateCart()}
document.getElementById("searchForm").addEventListener("submit",e=>{e.preventDefault();renderProducts()});
document.getElementById("searchInput").addEventListener("input",renderProducts);
document.querySelectorAll("[data-filter]").forEach(b=>b.addEventListener("click",()=>{currentFilter=b.dataset.filter;document.querySelectorAll("[data-filter]").forEach(x=>x.classList.toggle("selected",x===b));renderProducts()}));
document.querySelectorAll(".cat").forEach(c=>c.addEventListener("click",()=>{currentFilter=c.dataset.cat;document.querySelectorAll("[data-filter]").forEach(x=>x.classList.toggle("selected",x.dataset.filter===currentFilter));document.getElementById("products").scrollIntoView({behavior:"smooth"});renderProducts()}));
document.getElementById("openCart").onclick=()=>document.getElementById("cartModal").classList.add("open");
document.getElementById("closeCart").onclick=()=>document.getElementById("cartModal").classList.remove("open");
document.getElementById("cartModal").addEventListener("click",e=>{if(e.target.id==="cartModal")e.currentTarget.classList.remove("open")});
document.getElementById("sendOrder").onclick=()=>{if(!cart.length){alert("Your cart is empty.");return}const lines=cart.map(p=>`${p.name} x ${p.qty}`).join("%0A");window.open(`https://wa.me/919842778753?text=Hello%20Saravana%20Super%20Stores%2C%20I%20would%20like%20to%20enquire%20about%3A%0A${lines}`,"_blank","noopener")};
function setLanguage(next){lang=next;document.documentElement.lang=next;document.querySelectorAll("[data-en]").forEach(el=>el.textContent=el.dataset[next]);document.getElementById("enBtn").classList.toggle("active",next==="en");document.getElementById("taBtn").classList.toggle("active",next==="ta");renderProducts()}
document.getElementById("enBtn").onclick=()=>setLanguage("en");document.getElementById("taBtn").onclick=()=>setLanguage("ta");
document.getElementById("year").textContent=new Date().getFullYear();renderProducts();updateCart();
</script>
</body>
</html>
</html>
