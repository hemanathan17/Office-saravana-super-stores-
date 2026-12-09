<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saravana Super Store</title>
<style>
:root{--ink:#17211b;--muted:#68736c;--green:#176b43;--green-dark:#123d2a;--green-soft:#e8f4ec;--line:#e3e9e4;--bg:#f6f8f6;--white:#fff;--red:#b42318;--accent:#6c33ff;--shadow:0 12px 35px rgba(24,45,31,.08)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
button,input,select,textarea{font:inherit}
button{border:0;border-radius:11px;padding:11px 16px;cursor:pointer;font-weight:700;background:var(--green);color:#fff}
button:disabled{opacity:.55;cursor:not-allowed}
button.secondary{background:#edf3ef;color:#214d35;border:1px solid #d7e4da}
button.danger{background:#fff0ef;color:var(--red);border:1px solid #f3cfcc}
button.dark{background:#17211b}
header{background:linear-gradient(120deg,#123d2a,#176b43);color:white;padding:17px max(18px,calc((100% - 1180px)/2));display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:12px}.brand-mark{width:42px;height:42px;border-radius:14px;background:#ffffff20;display:grid;place-items:center;font-size:22px}
header h1{font-size:20px;margin:0}header p{margin:2px 0 0;color:#d7e9dc;font-size:12px}
.header-actions{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
main{max-width:1180px;margin:24px auto;padding:0 16px}
.hero{border-radius:22px;padding:30px;background:linear-gradient(115deg,#123d2a,#176b43 65%,#2a8a59);color:#fff;margin-bottom:18px;position:relative;overflow:hidden}
.hero:after{content:"";position:absolute;width:230px;height:230px;border-radius:50%;right:-60px;top:-100px;background:#ffffff12}
.hero h2{font-size:clamp(24px,4vw,36px);line-height:1.15;margin:0 0 8px;max-width:620px}
.hero p{color:#e0eee4;margin:0;max-width:600px}
.toolbar,.panel,.modal,.detail-card,.cart-card{background:var(--white);border:1px solid var(--line);border-radius:18px;box-shadow:var(--shadow)}
.toolbar{padding:14px;display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-bottom:18px}
input,select,textarea{padding:11px 12px;border:1px solid #ccd6ce;border-radius:10px;background:#fff;color:var(--ink);width:100%}
input:focus,select:focus,textarea:focus{outline:2px solid #b9a6ff;border-color:var(--accent)}
.toolbar input{flex:1;min-width:180px}.toolbar select{width:auto;min-width:150px}
.status{padding:10px 13px;border-radius:10px;margin:0 0 16px;display:none}.status.show{display:block}.status.error{background:#fff0ef;color:#9d2018}.status.ok{background:#e8f4ec;color:#176b43}
.panel{padding:18px;margin-bottom:18px}.panel h2{font-size:18px;margin:0 0 12px}.hidden{display:none!important}
.stats{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}.stat{background:var(--green-soft);padding:10px 14px;border-radius:12px;font-size:13px}.stat strong{font-size:18px;display:block}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px}
.product{background:#fff;border:1px solid var(--line);border-radius:18px;overflow:hidden;transition:transform .2s,box-shadow .2s;cursor:pointer}
.product:hover{transform:translateY(-3px);box-shadow:var(--shadow)}
.product img{width:100%;height:190px;object-fit:cover;background:#edf2ee;display:block}
.product .body{padding:14px}.product h3{margin:7px 0 3px;font-size:16px}
.sub{color:var(--muted);font-size:13px}.price{font-weight:800;font-size:20px;margin:8px 0 2px}.old{color:#7a847d;text-decoration:line-through;font-size:13px;margin-left:7px;font-weight:500}
.tag{display:inline-block;background:#fff1d9;color:#875500;border-radius:20px;padding:3px 9px;font-size:12px;font-weight:700}
.pill{display:inline-block;background:#f0ebff;color:#5733bb;border-radius:20px;padding:3px 9px;font-size:12px;font-weight:700}
.actions{display:flex;gap:7px;margin-top:12px}.actions button{flex:1;padding:8px 9px}
.formgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.field label{font-size:13px;font-weight:700;display:block;margin:0 0 5px}.field.full{grid-column:1/-1}.form-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}
.note{font-size:13px;color:var(--muted)}footer{text-align:center;color:var(--muted);font-size:12px;padding:26px}
.detail-top{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:0 0 14px;flex-wrap:wrap}
.detail-card{padding:20px}.detail-layout{display:grid;grid-template-columns:minmax(0,1fr) minmax(300px,1fr);gap:28px}
.detail-image{width:100%;height:390px;object-fit:contain;background:#f3f6f3;border-radius:15px}
.detail-title{font-size:28px;line-height:1.2;margin:10px 0 5px}.detail-price{font-size:28px;font-weight:850;margin:15px 0 4px}.detail-section{border-top:1px solid var(--line);padding-top:16px;margin-top:16px}
.detail-section h3{margin:0 0 8px;font-size:16px}.detail-actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:18px}.detail-actions button{flex:1;min-width:130px}
.qty{display:flex;align-items:center;gap:10px;margin-top:14px}.qty button{padding:7px 13px}.qty span{font-weight:800;min-width:22px;text-align:center}
.review-form{display:grid;grid-template-columns:1fr 1fr;gap:10px}.review-form .full{grid-column:1/-1}
.review{padding:13px 0;border-bottom:1px solid var(--line)}.review:last-child{border-bottom:0}.stars{color:#e39a17;letter-spacing:2px}
.cart-row{display:grid;grid-template-columns:70px 1fr auto;gap:12px;align-items:center;padding:12px 0;border-bottom:1px solid var(--line)}
.cart-row img{width:70px;height:70px;object-fit:cover;border-radius:10px;background:#edf2ee}.cart-row h4{margin:0 0 4px}
.cart-total{display:flex;justify-content:space-between;font-size:19px;font-weight:850;padding:16px 0}
.modal{padding:20px;margin:16px 0}.cart-controls{display:flex;gap:6px;align-items:center}.cart-controls button{padding:5px 10px}
.empty{padding:35px;text-align:center;color:var(--muted);background:#fff;border:1px dashed #cbd6ce;border-radius:16px}
@media(max-width:700px){main{margin:14px auto}.detail-layout{grid-template-columns:1fr}.detail-image{height:280px}.detail-title{font-size:23px}.formgrid,.review-form{grid-template-columns:1fr}.field.full,.review-form .full{grid-column:auto}.toolbar select{flex:1}.hero{padding:24px}.cart-row{grid-template-columns:58px 1fr}.cart-row>strong{grid-column:2}.cart-row img{width:58px;height:58px}}
</style>
</head>
<body>
<header>
  <div class="brand"><div class="brand-mark">🛍️</div><div><h1>சரவணா சூப்பர் ஸ்டோர்</h1><p>Saravana Super Store · Products & Offers</p></div></div>
  <div class="header-actions"><button id="cartToggle" class="secondary">🛒 Cart <span id="cartCount">0</span></button><button id="loginToggle" class="secondary">Admin Login</button></div>
</header>
<main>
  <div id="status" class="status" role="status"></div>
  <section id="loginPanel" class="panel hidden">
    <h2>Admin Login</h2>
    <form id="loginForm" class="formgrid">
      <div class="field"><label for="email">Admin email</label><input id="email" type="email" autocomplete="username" required></div>
      <div class="field"><label for="password">Password</label><input id="password" type="password" autocomplete="current-password" required></div>
      <div class="field full form-actions"><button type="submit">Sign in</button><button type="button" class="secondary" id="cancelLogin">Cancel</button></div>
    </form>
    <p class="note">Use the existing Supabase Auth account authorized by your database policies.</p>
  </section>

  <section id="adminPanel" class="panel hidden">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap"><h2 style="margin:0">Admin Product Management</h2><button id="logoutBtn" class="secondary">Logout</button></div>
    <div class="stats"><div class="stat">Products<strong id="totalCount">0</strong></div><div class="stat">Active<strong id="activeCount">0</strong></div><div class="stat">On discount<strong id="discountCount">0</strong></div></div>
    <h3 id="formTitle">Add a product</h3>
    <form id="productForm">
      <input type="hidden" id="productId">
      <div class="formgrid">
        <div class="field"><label for="name">Product name (English) *</label><input id="name" required maxlength="180"></div>
        <div class="field"><label for="tamil_name">Product name (Tamil)</label><input id="tamil_name" maxlength="180"></div>
        <div class="field"><label for="category">Category *</label><input id="category" required maxlength="100" placeholder="e.g. Groceries"></div>
        <div class="field"><label for="brand">Brand</label><input id="brand" maxlength="120"></div>
        <div class="field"><label for="model">Model</label><input id="model" maxlength="120"></div>
        <div class="field"><label for="price">Price (₹) *</label><input id="price" type="number" min="0" step="0.01" required></div>
        <div class="field full"><label for="description">Description</label><textarea id="description" rows="2"></textarea></div>
        <div class="field full"><label for="image_url">Product image URL</label><input id="image_url" type="url" placeholder="https://..."></div>
        <div class="field"><label for="discount_percent">Discount (%)</label><input id="discount_percent" type="number" min="0" max="100" step="0.01" value="0"></div>
        <div class="field"><label for="is_active">Product status</label><select id="is_active"><option value="true">Active</option><option value="false">Inactive</option></select></div>
        <div class="field"><label for="discount_start">Discount start date</label><input id="discount_start" type="date"></div>
        <div class="field"><label for="discount_end">Discount end date</label><input id="discount_end" type="date"></div>
        <div class="field"><label for="warranty">Warranty</label><input id="warranty" placeholder="e.g. 1 year / No warranty"></div>
        <div class="field"><label for="launch_date">Launch date</label><input id="launch_date" type="date"></div>
        <div class="field full"><label for="features">Features</label><textarea id="features" rows="3" placeholder="Enter product features"></textarea></div>
        <div class="field full"><label for="specifications">Specifications</label><textarea id="specifications" rows="3" placeholder="Enter product specifications"></textarea></div>
      </div>
      <div class="form-actions"><button type="submit" id="saveBtn">Save product</button><button type="button" id="resetBtn" class="secondary">Clear form</button></div>
      <p class="note">The four additional fields require matching columns in your Supabase products table: warranty, features, specifications, launch_date.</p>
    </form>
  </section>

  <section id="storeView">
    <div class="hero"><h2>Discover something great for your home.</h2><p>Explore our latest products, special offers and customer favourites at Saravana Super Store.</p></div>
    <section class="toolbar"><input id="search" type="search" placeholder="Search products..."><select id="categoryFilter"><option value="">All categories</option></select><span id="resultCount" class="note"></span></section>
    <section id="productGrid" class="grid" aria-live="polite"></section>
    <p id="emptyState" class="note hidden">No products found.</p>
  </section>

  <section id="detailView" class="hidden">
    <div class="detail-top"><button id="backToStore" class="secondary">← Back to products</button><button id="detailCart" class="secondary">🛒 View cart</button></div>
    <div id="detailContent"></div>
  </section>

  <section id="cartView" class="hidden">
    <div class="detail-top"><button id="backFromCart" class="secondary">← Continue shopping</button><h2 style="margin:0">Your shopping cart</h2></div>
    <div class="cart-card" style="padding:20px"><div id="cartItems"></div><div id="cartSummary"></div></div>
    <section id="checkoutPanel" class="panel hidden">
      <h2>Checkout enquiry</h2>
      <p class="note">Submit your details to send an order enquiry to the store. This page does not process online payments or create a confirmed database order.</p>
      <form id="checkoutForm" class="formgrid">
        <div class="field"><label for="buyerName">Your name *</label><input id="buyerName" required></div>
        <div class="field"><label for="buyerPhone">Mobile number *</label><input id="buyerPhone" required inputmode="tel"></div>
        <div class="field full"><label for="buyerAddress">Delivery address *</label><textarea id="buyerAddress" rows="3" required></textarea></div>
        <div class="field full"><button type="submit">Send order enquiry on WhatsApp</button></div>
      </form>
    </section>
  </section>
</main>
<footer>Product information is loaded from Supabase. Admin changes are protected by database Row Level Security.</footer>

<script type="module">
import { createClient } from 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';
const SUPABASE_URL='https://fygdfvndkptmlwlreyay.supabase.co';
const SUPABASE_PUBLISHABLE_KEY='sb_publishable_OpjRy1pWKD7OUYzQ_P9ESA_tjeI-Glp';
const ADMIN_UID='2f26cb6f-e5c9-491b-b40f-26fe1dea2a40';
const supabase=createClient(SUPABASE_URL,SUPABASE_PUBLISHABLE_KEY);
const $=id=>document.getElementById(id);
let session=null,allProducts=[],currentProduct=null,cart=loadCart();

function message(text,type='ok'){const el=$('status');el.textContent=text;el.className=`status show ${type}`;window.scrollTo({top:0,behavior:'smooth'});}
function clearMessage(){$('status').className='status';}
function isAdmin(){return !!session?.user&&session.user.id===ADMIN_UID;}
function activeDiscount(p){const today=new Date().toISOString().slice(0,10);return Number(p.discount_percent||0)>0&&(!p.discount_start||p.discount_start<=today)&&(!p.discount_end||p.discount_end>=today);}
function safeImage(url){try{const u=new URL(url);return ['https:','http:'].includes(u.protocol)?u.href:'';}catch{return '';}}
function money(v){return new Intl.NumberFormat('en-IN',{style:'currency',currency:'INR',maximumFractionDigits:2}).format(Number(v||0));}
function escapeHtml(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function escapeAttr(s){return escapeHtml(s);}
function finalPrice(p){const price=Number(p.price||0);return activeDiscount(p)?price*(1-Number(p.discount_percent)/100):price;}
function loadCart(){try{return JSON.parse(localStorage.getItem('sss_cart')||'[]');}catch{return [];}}
function saveCart(){localStorage.setItem('sss_cart',JSON.stringify(cart));updateCartCount();}
function updateCartCount(){$('cartCount').textContent=cart.reduce((n,x)=>n+Number(x.quantity||0),0);}
async function loadProducts(){
  clearMessage();
  const {data,error}=await supabase.from('products').select('*').order('name');
  if(error){message(`Could not load products: ${error.message}`,'error');return;}
  allProducts=data||[];renderProducts();
  if(isAdmin()){$('adminPanel').classList.remove('hidden');$('totalCount').textContent=allProducts.length;$('activeCount').textContent=allProducts.filter(p=>p.is_active).length;$('discountCount').textContent=allProducts.filter(activeDiscount).length;}
}
function renderProducts(){
  const term=$('search').value.trim().toLowerCase(),cat=$('categoryFilter').value;
  const filtered=allProducts.filter(p=>{const hay=[p.name,p.tamil_name,p.category,p.brand,p.model].filter(Boolean).join(' ').toLowerCase();return (!term||hay.includes(term))&&(!cat||p.category===cat)&&(isAdmin()||p.is_active);});
  const cats=[...new Set(allProducts.filter(p=>isAdmin()||p.is_active).map(p=>p.category).filter(Boolean))].sort(),old=$('categoryFilter').value;
  $('categoryFilter').innerHTML='<option value="">All categories</option>'+cats.map(c=>`<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
  $('categoryFilter').value=cats.includes(old)?old:'';
  $('resultCount').textContent=`${filtered.length} product(s)`;
  $('productGrid').innerHTML=filtered.map(p=>{
    const discount=activeDiscount(p),img=safeImage(p.image_url);
    return `<article class="product" data-open="${escapeAttr(p.id)}">
      ${img?`<img src="${escapeAttr(img)}" alt="${escapeAttr(p.name)}" loading="lazy" onerror="this.style.display='none'">`:`<div style="height:190px;display:grid;place-items:center;background:#edf2ee;color:#718077">No image</div>`}
      <div class="body"><span class="tag">${escapeHtml(p.category||'Other')}</span><h3>${escapeHtml(p.name||'')}</h3>${p.tamil_name?`<div>${escapeHtml(p.tamil_name)}</div>`:''}
      <div class="sub">${escapeHtml([p.brand,p.model].filter(Boolean).join(' · '))}</div><div class="price">${money(finalPrice(p))}${discount?`<span class="old">${money(p.price)}</span>`:''}</div>
      ${discount?`<span class="tag">${Number(p.discount_percent)}% OFF</span>`:''}<p class="sub">View details, features & customer reviews →</p>
      ${isAdmin()?`<div class="actions"><button class="secondary" data-edit="${escapeAttr(p.id)}">Edit</button><button class="danger" data-delete="${escapeAttr(p.id)}">Delete</button></div>`:''}</div></article>`;
  }).join('');
  $('emptyState').classList.toggle('hidden',filtered.length!==0);
  $('productGrid').querySelectorAll('[data-open]').forEach(card=>card.addEventListener('click',e=>{if(e.target.closest('[data-edit],[data-delete]'))return;openProduct(card.dataset.open);}));
  $('productGrid').querySelectorAll('[data-edit]').forEach(b=>b.addEventListener('click',e=>{e.stopPropagation();editProduct(b.dataset.edit);}));
  $('productGrid').querySelectorAll('[data-delete]').forEach(b=>b.addEventListener('click',e=>{e.stopPropagation();deleteProduct(b.dataset.delete);}));
}
function showView(view){
  $('storeView').classList.toggle('hidden',view!=='store');
  $('detailView').classList.toggle('hidden',view!=='detail');
  $('cartView').classList.toggle('hidden',view!=='cart');
  window.scrollTo({top:0,behavior:'smooth'});
}
async function openProduct(id){
  const p=allProducts.find(x=>String(x.id)===String(id));if(!p)return;
  currentProduct=p;showView('detail');await renderDetail(p);
}
async function renderDetail(p){
  const img=safeImage(p.image_url),discount=activeDiscount(p);
  $('detailContent').innerHTML=`<div class="detail-card"><div class="detail-layout">
    <div>${img?`<img class="detail-image" src="${escapeAttr(img)}" alt="${escapeAttr(p.name)}">`:`<div class="detail-image" style="display:grid;place-items:center;color:#718077">No image available</div>`}</div>
    <div><span class="tag">${escapeHtml(p.category||'Other')}</span><h1 class="detail-title">${escapeHtml(p.name)}</h1>
    ${p.tamil_name?`<div>${escapeHtml(p.tamil_name)}</div>`:''}<p class="sub">${escapeHtml([p.brand,p.model].filter(Boolean).join(' · '))}</p>
    <div class="detail-price">${money(finalPrice(p))}${discount?`<span class="old">${money(p.price)}</span>`:''}</div>${discount?`<span class="tag">${Number(p.discount_percent)}% OFF</span>`:''}
    <p>${escapeHtml(p.description||'Product details and information are shown below.')}</p>
    <div class="qty"><button class="secondary" id="qtyMinus" type="button">−</button><span id="detailQty">1</span><button class="secondary" id="qtyPlus" type="button">+</button></div>
    <div class="detail-actions"><button id="addCartBtn" type="button">Add to cart</button><button id="buyNowBtn" class="dark" type="button">Buy now</button></div>
    <div class="detail-section"><h3>Product information</h3><p><b>Warranty:</b> ${escapeHtml(p.warranty||'Not specified')}</p><p><b>Launch date:</b> ${escapeHtml(p.launch_date||'Not specified')}</p></div>
    </div></div>
    <div class="detail-section"><h3>Features</h3><p>${escapeHtml(p.features||'No features added yet.').replace(/\n/g,'<br>')}</p></div>
    <div class="detail-section"><h3>Specifications</h3><p>${escapeHtml(p.specifications||'No specifications added yet.').replace(/\n/g,'<br>')}</p></div>
    <div class="detail-section"><h3>Customer reviews & ratings</h3><div id="reviewSummary" class="note">Loading reviews…</div><div id="reviewList"></div>
      <h3 style="margin-top:18px">Write a review</h3><form id="reviewForm" class="review-form">
      <div><label class="note" for="reviewCustomer">Your name *</label><input id="reviewCustomer" maxlength="100" required></div>
      <div><label class="note" for="reviewRating">Rating *</label><select id="reviewRating" required><option value="5">★★★★★ - Excellent</option><option value="4">★★★★ - Very good</option><option value="3">★★★ - Good</option><option value="2">★★ - Fair</option><option value="1">★ - Poor</option></select></div>
      <div class="full"><label class="note" for="reviewTitle">Review title</label><input id="reviewTitle" maxlength="160"></div>
      <div class="full"><label class="note" for="reviewText">Your feedback *</label><textarea id="reviewText" rows="3" required maxlength="2000"></textarea></div>
      <div class="full"><button type="submit">Submit review</button></div></form>
      <p class="note">Reviews may appear after store approval.</p>
    </div></div>`;
  let qty=1;$('qtyMinus').onclick=()=>{qty=Math.max(1,qty-1);$('detailQty').textContent=qty;};$('qtyPlus').onclick=()=>{qty=Math.min(99,qty+1);$('detailQty').textContent=qty;};
  $('addCartBtn').onclick=()=>addToCart(p,qty);
  $('buyNowBtn').onclick=()=>{addToCart(p,qty);showCart();};
  $('reviewForm').addEventListener('submit',e=>submitReview(e,p));
  await loadReviews(p.id);
}
async function loadReviews(productId){
  const {data,error}=await supabase.from('product_reviews').select('id,product_id,customer_name,rating,review_title,review_text,is_approved,created_at').eq('product_id',productId).eq('is_approved',true).order('created_at',{ascending:false});
  if(error){$('reviewSummary').textContent=`Reviews unavailable: ${error.message}`;$('reviewList').innerHTML='';return;}
  const reviews=data||[],avg=reviews.length?reviews.reduce((s,r)=>s+Number(r.rating||0),0)/reviews.length:0;
  $('reviewSummary').innerHTML=reviews.length?`<b>${avg.toFixed(1)} / 5</b> <span class="stars">${'★'.repeat(Math.round(avg))}${'☆'.repeat(5-Math.round(avg))}</span> · ${reviews.length} approved review(s)`:'No approved reviews yet. Be the first to share feedback!';
  $('reviewList').innerHTML=reviews.map(r=>`<div class="review"><div><b>${escapeHtml(r.customer_name)}</b> <span class="stars">${'★'.repeat(Math.max(0,Math.min(5,Number(r.rating))))}</span></div>${r.review_title?`<b>${escapeHtml(r.review_title)}</b>`:''}<p style="margin:4px 0">${escapeHtml(r.review_text)}</p><span class="note">${r.created_at?new Date(r.created_at).toLocaleDateString('en-IN'):''}</span></div>`).join('');
}
async function submitReview(e,p){
  e.preventDefault();
  const payload={product_id:p.id,customer_name:$('reviewCustomer').value.trim(),rating:Number($('reviewRating').value),review_title:$('reviewTitle').value.trim()||null,review_text:$('reviewText').value.trim(),is_approved:false};
  if(!payload.customer_name||!payload.review_text)return message('Please enter your name and feedback.','error');
  const {error}=await supabase.from('product_reviews').insert(payload);
  if(error){message(`Could not submit review: ${error.message}`,'error');return;}
  $('reviewForm').reset();message('Thank you! Your review was submitted and is waiting for approval.');await loadReviews(p.id);
}
function addToCart(p,quantity=1){
  const found=cart.find(x=>String(x.id)===String(p.id));
  if(found)found.quantity=Math.min(99,found.quantity+quantity);else cart.push({id:p.id,name:p.name,image_url:p.image_url,price:finalPrice(p),quantity});
  saveCart();message(`${p.name} added to cart.`);
}
function showCart(){
  renderCart();showView('cart');
}
function renderCart(){
  updateCartCount();
  if(!cart.length){$('cartItems').innerHTML='<div class="empty">Your cart is empty. Explore products and add something you like.</div>';$('cartSummary').innerHTML='';$('checkoutPanel').classList.add('hidden');return;}
  $('checkoutPanel').classList.remove('hidden');
  $('cartItems').innerHTML=cart.map(item=>`<div class="cart-row"><img src="${escapeAttr(safeImage(item.image_url)||'')}" onerror="this.style.visibility='hidden'" alt=""><div><h4>${escapeHtml(item.name)}</h4><div class="sub">${money(item.price)} each</div><div class="cart-controls"><button class="secondary" data-minus="${escapeAttr(item.id)}">−</button><b>${item.quantity}</b><button class="secondary" data-plus="${escapeAttr(item.id)}">+</button><button class="danger" data-remove="${escapeAttr(item.id)}">Remove</button></div></div><strong>${money(item.price*item.quantity)}</strong></div>`).join('');
  const total=cart.reduce((s,x)=>s+x.price*x.quantity,0);
  $('cartSummary').innerHTML=`<div class="cart-total"><span>Subtotal</span><span>${money(total)}</span></div>`;
  $('cartItems').querySelectorAll('[data-minus]').forEach(b=>b.onclick=()=>changeQty(b.dataset.minus,-1));
  $('cartItems').querySelectorAll('[data-plus]').forEach(b=>b.onclick=()=>changeQty(b.dataset.plus,1));
  $('cartItems').querySelectorAll('[data-remove]').forEach(b=>b.onclick=()=>{cart=cart.filter(x=>String(x.id)!==b.dataset.remove);saveCart();renderCart();});
}
function changeQty(id,delta){const item=cart.find(x=>String(x.id)===String(id));if(!item)return;item.quantity+=delta;if(item.quantity<1)cart=cart.filter(x=>x!==item);saveCart();renderCart();}
$('checkoutForm').addEventListener('submit',e=>{
  e.preventDefault();if(!cart.length)return message('Your cart is empty.','error');
  const phone='';const name=$('buyerName').value.trim(),mobile=$('buyerPhone').value.trim(),address=$('buyerAddress').value.trim();
  const lines=cart.map(x=>`${x.name} x ${x.quantity} - ${money(x.price*x.quantity)}`).join('\n');
  const total=cart.reduce((s,x)=>s+x.price*x.quantity,0);
  const textMsg=`Order enquiry - Saravana Super Store\nName: ${name}\nMobile: ${mobile}\nAddress: ${address}\n\nItems:\n${lines}\n\nTotal: ${money(total)}`;
  // Replace the number below with the store's WhatsApp number in international format.
  const STORE_WHATSAPP_NUMBER='REPLACE_WITH_STORE_WHATSAPP_NUMBER';
  if(!/^\d{10,15}$/.test(STORE_WHATSAPP_NUMBER)){message('Add your store WhatsApp number in the code before using checkout. No order has been sent.','error');return;}
  window.open(`https://wa.me/${STORE_WHATSAPP_NUMBER}?text=${encodeURIComponent(textMsg)}`,'_blank');
});
function resetForm(){$('productForm').reset();$('productId').value='';$('discount_percent').value='0';$('formTitle').textContent='Add a product';$('saveBtn').textContent='Save product';}
function editProduct(id){
  const p=allProducts.find(x=>String(x.id)===String(id));if(!p)return;
  $('productId').value=p.id;
  for(const key of ['name','tamil_name','category','brand','model','price','description','image_url','discount_percent','discount_start','discount_end','warranty','features','specifications','launch_date'])$(key).value=p[key]??'';
  $('is_active').value=String(!!p.is_active);$('formTitle').textContent='Edit product';$('saveBtn').textContent='Update product';$('adminPanel').scrollIntoView({behavior:'smooth'});
}
async function deleteProduct(id){
  if(!isAdmin())return message('Admin login required.','error');
  const p=allProducts.find(x=>String(x.id)===String(id));if(!p||!confirm(`Delete "${p.name}"? This cannot be undone.`))return;
  const {error}=await supabase.from('products').delete().eq('id',id);if(error)return message(`Delete failed: ${error.message}`,'error');
  message('Product deleted.');await loadProducts();
}
$('productForm').addEventListener('submit',async e=>{
  e.preventDefault();if(!isAdmin())return message('Admin login required.','error');
  const price=Number($('price').value),discount=Number($('discount_percent').value||0);
  if(price<0||discount<0||discount>100)return message('Enter a valid price and discount from 0 to 100.','error');
  const payload={name:$('name').value.trim(),tamil_name:$('tamil_name').value.trim()||null,category:$('category').value.trim(),brand:$('brand').value.trim()||null,model:$('model').value.trim()||null,description:$('description').value.trim()||null,price,image_url:$('image_url').value.trim()||null,discount_percent:discount,discount_start:$('discount_start').value||null,discount_end:$('discount_end').value||null,is_active:$('is_active').value==='true',warranty:$('warranty').value.trim()||null,features:$('features').value.trim()||null,specifications:$('specifications').value.trim()||null,launch_date:$('launch_date').value||null,updated_at:new Date().toISOString()};
  if(payload.discount_start&&payload.discount_end&&payload.discount_end<payload.discount_start)return message('Discount end date must be on or after the start date.','error');
  $('saveBtn').disabled=true;const id=$('productId').value;
  const result=id?await supabase.from('products').update(payload).eq('id',id):await supabase.from('products').insert(payload);
  $('saveBtn').disabled=false;if(result.error)return message(`Save failed: ${result.error.message}`,'error');
  message(id?'Product updated successfully.':'Product added successfully.');resetForm();await loadProducts();
});
$('loginToggle').onclick=()=>$('loginPanel').classList.toggle('hidden');
$('cancelLogin').onclick=()=>$('loginPanel').classList.add('hidden');
$('loginForm').addEventListener('submit',async e=>{
  e.preventDefault();const {data,error}=await supabase.auth.signInWithPassword({email:$('email').value,password:$('password').value});
  if(error)return message(`Login failed: ${error.message}`,'error');
  if(data.user.id!==ADMIN_UID){await supabase.auth.signOut();return message('This account is not the configured store admin.','error');}
  session=data.session;$('loginPanel').classList.add('hidden');$('loginToggle').classList.add('hidden');message('Admin signed in.');await loadProducts();
});
$('logoutBtn').onclick=async()=>{await supabase.auth.signOut();session=null;$('adminPanel').classList.add('hidden');$('loginToggle').classList.remove('hidden');resetForm();message('Logged out.');await loadProducts();};
$('resetBtn').onclick=resetForm;
$('search').oninput=renderProducts;$('categoryFilter').onchange=renderProducts;
$('cartToggle').onclick=showCart;$('detailCart').onclick=showCart;
$('backToStore').onclick=()=>showView('store');$('backFromCart').onclick=()=>showView('store');
supabase.auth.onAuthStateChange((_event,newSession)=>{session=newSession;if(!isAdmin()){$('adminPanel').classList.add('hidden');$('loginToggle').classList.remove('hidden');}else{$('loginToggle').classList.add('hidden');}$('adminPanel').classList.toggle('hidden',!isAdmin());loadProducts();});
const {data:{session:existingSession}}=await supabase.auth.getSession();session=existingSession;
if(isAdmin())$('loginToggle').classList.add('hidden');
updateCartCount();await loadProducts();
</script>
</body>
</html>
