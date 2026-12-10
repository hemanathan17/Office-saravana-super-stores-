<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Saravana Super Store</title>
<meta name="claude:search" content="Online catalogue for Saravana Super Store. Customers browse products, open a detail page with price, discount, specifications, warranty, star ratings and reviews. The shop admin logs in to add, edit and delete products and run a connection check. Looks like a simple e-commerce storefront.">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
:root{--bg:#f5f6fa;--card:#fff;--tx:#1b1f2a;--mu:#6b7280;--pr:#e8590c;--ok:#15803d;--bd:#e5e7eb}
@media (prefers-color-scheme:dark){:root{--bg:#12151c;--card:#1b2030;--tx:#eef0f6;--mu:#9aa3b5;--bd:#2c3347}}
*{box-sizing:border-box}body{margin:0;font-family:system-ui,Segoe UI,Roboto,sans-serif;background:var(--bg);color:var(--tx)}
header{position:sticky;top:0;z-index:5;background:var(--pr);color:#fff;padding:12px 16px;display:flex;gap:8px;align-items:center;flex-wrap:wrap}
header h1{font-size:1.15rem;margin:0;cursor:pointer;flex:1;min-width:150px}
button,input,select,textarea{font:inherit}
.btn{background:var(--pr);color:#fff;border:0;border-radius:8px;padding:9px 14px;cursor:pointer}
.btn.alt{background:transparent;color:inherit;border:1px solid var(--bd)}
header .btn{background:#fff;color:var(--pr);padding:7px 10px;font-size:.85rem}
.wrap{max-width:1100px;margin:auto;padding:16px}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}
input,select,textarea{padding:10px;border:1px solid var(--bd);border-radius:8px;background:var(--card);color:var(--tx);width:100%}
.bar input{flex:2;min-width:180px}.bar select{flex:1;min-width:140px;width:auto}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:14px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;overflow:hidden;cursor:pointer;position:relative}
.card img,.ph{width:100%;aspect-ratio:1;object-fit:cover;background:#8884;display:block}
.in{padding:10px}.card h3{font-size:.95rem;margin:0 0 4px}.ta{color:var(--mu);font-size:.82rem}
.badge{position:absolute;top:8px;left:8px;background:var(--ok);color:#fff;font-size:.75rem;padding:3px 8px;border-radius:6px}
.price{font-weight:700;font-size:1.05rem}.old{color:var(--mu);text-decoration:line-through;font-size:.85rem;margin-left:6px}
.stars{color:#f59e0b;letter-spacing:1px}
.det{display:grid;grid-template-columns:1fr 1fr;gap:20px;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px}
.det img{width:100%;border-radius:10px;object-fit:cover;aspect-ratio:1}
@media(max-width:700px){.det{grid-template-columns:1fr}}
table{width:100%;border-collapse:collapse}td{padding:7px;border-bottom:1px solid var(--bd);vertical-align:top}td:first-child{color:var(--mu);width:40%}
.sec{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px;margin-top:14px}
.rv{border-bottom:1px solid var(--bd);padding:10px 0}
.modal{position:fixed;inset:0;background:#0009;display:none;align-items:center;justify-content:center;z-index:20;padding:10px}
.modal.on{display:flex}.mb{background:var(--card);border-radius:12px;padding:18px;width:100%;max-width:520px;max-height:92vh;overflow:auto}
.mb label,.lb{display:block;margin:8px 0 3px;font-size:.85rem;color:var(--mu)}
.star-in span{font-size:1.9rem;cursor:pointer;color:#999}.star-in span.on{color:#f59e0b}
.row{display:flex;gap:8px}.row>*{flex:1}.adm{display:flex;gap:6px;margin-top:8px}.adm .btn{padding:5px 10px;font-size:.8rem}
.err{color:#dc2626;font-size:.85rem}.warn{background:#f59e0b22;border:1px solid #f59e0b;border-radius:8px;padding:10px;margin-bottom:12px;font-size:.85rem}
#toast{position:fixed;bottom:16px;left:50%;transform:translateX(-50%);background:#111;color:#fff;padding:10px 16px;border-radius:8px;display:none;z-index:30}
pre{white-space:pre-wrap;font-size:.8rem;background:#8882;padding:8px;border-radius:8px}

:root{--bg:#fff9ed;--card:#fffdf8;--tx:#5d2018;--mu:#896e5a;--pr:#ed8a08;--ok:#287b48;--bd:#f0dfc8;--maroon:#971b20}
@media(prefers-color-scheme:dark){:root{--bg:#fff9ed;--card:#fffdf8;--tx:#5d2018;--mu:#896e5a;--bd:#f0dfc8}}
body{font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--tx)}
.site-header{position:relative;top:auto;background:#fffaf1;color:var(--tx);min-height:112px;padding:12px clamp(16px,3vw,48px);display:flex;align-items:center;gap:26px;border-bottom:1px solid #f3e4cf}
.brand{display:flex;align-items:center;gap:14px;min-width:340px;color:inherit;text-decoration:none}.brand img{width:92px;height:88px;object-fit:contain;filter:drop-shadow(0 4px 5px #8c5b1845)}
.brand-copy{display:flex;flex-direction:column;border-left:2px solid #d89b36;padding-left:18px}.brand-copy strong{font:700 clamp(20px,2vw,31px) Georgia,serif;color:#8d211c;white-space:nowrap}.brand-copy small{font:italic 14px Georgia,serif;color:#704331;margin-top:5px}
.header-search{height:54px;max-width:460px;flex:1;display:flex;align-items:center;gap:12px;padding:0 18px;border:1px solid #efdfca;border-radius:30px;background:#fffdfa;box-shadow:0 2px 8px #8a4a1010}.header-search span{font-size:27px;color:#a27c52}.header-search input{border:0!important;background:transparent!important;box-shadow:none!important;padding:8px 0!important;width:100%}.header-actions{display:flex;gap:8px;align-items:center;margin-left:auto}.header-btn{background:#fff8ed!important;color:#8b2b20!important;border:1px solid #ecd6b9!important}
.main-nav{display:flex;align-items:center;gap:4px;padding:10px clamp(12px,3vw,48px);background:linear-gradient(90deg,#f49a0b,#ed7900,#f2a00b);color:#fff;flex-wrap:wrap;box-shadow:0 3px 10px #a94c1420}.main-nav a{color:#fff;text-decoration:none;padding:13px 18px;border-right:1px solid #ffffff38;border-radius:9px;font-weight:700}.main-nav a.nav-active{background:#fffaf2;color:#8f1d20}.main-nav .whatsapp-link{margin-left:auto;background:#971b20;border:0;border-radius:28px;padding-inline:24px}
.wrap{max-width:1500px;padding:18px clamp(14px,2.3vw,36px)}
.hero{min-height:310px;position:relative;overflow:hidden;border-radius:20px;margin:2px 0 18px;padding:34px clamp(22px,4vw,60px);display:flex;align-items:center;background:radial-gradient(ellipse at 75% 35%,#fff8cb 0,#ffe4a7 35%,transparent 67%),linear-gradient(110deg,#ffedcf,#ffe2a0 55%,#ffb84b);box-shadow:0 5px 18px #b56a2220}.hero:after{content:"";position:absolute;left:32%;right:-5%;bottom:-95px;height:180px;border-radius:50%;background:linear-gradient(12deg,#ef7900,#ffb11b,#ffdf72);transform:rotate(-5deg);opacity:.9}
.hero-copy{position:relative;z-index:2;max-width:58%}.hero-kicker{font:italic 26px Georgia,serif;color:#76351d}.hero h2{font:700 clamp(36px,4vw,62px) Georgia,serif;color:#941d22;margin:4px 0 10px;line-height:1.08}.hero-rule{width:min(520px,100%);height:3px;background:linear-gradient(90deg,transparent,#c78321,#f6c85e,#c78321,transparent);margin:18px 0}.hero-copy p{font:italic 25px Georgia,serif;color:#71301e;margin:0 0 22px}.hero-cta{display:inline-block;background:#971b20;color:white;text-decoration:none;padding:14px 24px;border-radius:13px;font-weight:700;box-shadow:0 4px 10px #8a1c2035}.hero-emblem{position:absolute;z-index:2;right:8%;top:50%;transform:translateY(-53%);width:clamp(170px,22vw,290px);height:clamp(170px,22vw,290px);object-fit:contain;filter:drop-shadow(0 12px 9px #82500c55)}
.category-strip{display:grid;grid-template-columns:repeat(8,minmax(0,1fr));gap:12px;margin:18px 0 30px}.category-tile{border:1px solid #f1dfc8;border-radius:17px;background:linear-gradient(145deg,#fffdf8,#fff3e1);padding:12px 8px 10px;text-align:center;cursor:pointer;box-shadow:0 3px 10px #8c5a1510;transition:transform .18s}.category-tile:hover{transform:translateY(-3px)}.category-tile img{width:100%;height:104px;object-fit:contain;mix-blend-mode:multiply;display:block}.category-tile strong{display:block;color:#64251d;font-size:14px;margin-top:6px}
.section-heading{display:flex;align-items:center;justify-content:space-between;margin:22px 0 14px}.section-heading h2{font:700 27px Georgia,serif;margin:0;border-left:5px solid #ed8b12;padding-left:18px;color:#64251d}.section-heading a{border:1px solid #e9a443;border-radius:24px;padding:10px 18px;color:#8c2a20;text-decoration:none;font-weight:700}
.grid{grid-template-columns:repeat(auto-fill,minmax(235px,1fr));gap:16px}.card{border-color:#f0e1d0;border-radius:17px;background:#fffdf9;box-shadow:0 3px 14px #86511b0c}.card img,.ph{aspect-ratio:4/3;object-fit:contain;background:#fffaf1;padding:12px}.card .in{padding:14px}.card h3{font-size:1rem;color:#64251d}.badge{background:#f4a000;border-radius:20px}.price{color:#8e1d21}.btn{background:#a31e22}.sec,.det{background:#fffdf8;border-color:#f0dfc8}
@media(max-width:1050px){.category-strip{grid-template-columns:repeat(4,minmax(0,1fr))}.brand{min-width:280px}.brand img{width:76px;height:76px}.brand-copy strong{white-space:normal}}
@media(max-width:700px){.site-header{gap:10px;min-height:auto;flex-wrap:wrap;padding:10px 14px}.brand{min-width:0;flex:1}.brand img{width:58px;height:58px}.brand-copy{padding-left:10px}.brand-copy strong{font-size:18px}.brand-copy small{font-size:11px}.header-search{order:3;max-width:none;flex-basis:100%;height:44px}.header-actions{margin-left:0}.header-btn{font-size:12px;padding:7px 9px}.main-nav{gap:2px;padding:7px}.main-nav a{padding:9px 10px;font-size:12px}.main-nav .whatsapp-link{margin-left:0}.hero{min-height:260px;padding:24px 20px}.hero-copy{max-width:70%}.hero-kicker{font-size:19px}.hero h2{font-size:clamp(27px,7vw,42px)}.hero-copy p{font-size:17px}.hero-emblem{right:1%;width:34%;height:auto}.category-strip{grid-template-columns:repeat(4,minmax(0,1fr));gap:8px}.category-tile img{height:72px}.category-tile strong{font-size:11px}.section-heading h2{font-size:21px}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}}

</style>
</head>
<body>
<header class="site-header">
  <a class="brand" href="#" aria-label="Saravana Super Stores home"><img src="saravana-peacock-logo.webp" alt="Saravana golden emblem"><span class="brand-copy"><strong>Saravana Super Stores</strong><small>Metals · Home Furniture · Appliances</small></span></a>
  <label class="header-search"><span>⌕</span><input id="globalSearch" type="search" placeholder="Search products..."></label>
  <div class="header-actions"><button class="btn header-btn" id="chkBtn" style="display:none" onclick="runCheck()">Connection check</button><button class="btn header-btn" id="addBtn" style="display:none" onclick="openForm()">+ Add product</button><button class="btn header-btn" id="authBtn" onclick="authClick()">Admin login</button></div>
</header>
<nav class="main-nav"><a class="nav-active" href="#">⌂ &nbsp;Home</a><a href="#catalog">▦ &nbsp;Products</a><a href="#about">▣ &nbsp;About Us</a><a href="#offers">◆ &nbsp;Offers</a><a href="#reviews">★ &nbsp;Customer Reviews</a><a href="#contact">☎ &nbsp;Contact Us</a><a class="whatsapp-link" href="https://wa.me/?text=Hello%20Saravana%20Super%20Stores%2C%20I%20need%20product%20details." target="_blank" rel="noopener">◉ &nbsp;WhatsApp Enquiry</a></nav>
<div class="wrap" id="app">Loading...</div>

<div class="modal" id="loginM"><div class="mb">
  <h3>Admin login</h3>
  <label>Email</label><input id="lEmail" type="email" autocomplete="username">
  <label>Password</label><input id="lPass" type="password" autocomplete="current-password">
  <p class="err" id="lErr"></p>
  <div class="row"><button class="btn alt" onclick="closeM('loginM')">Cancel</button><button class="btn" onclick="login()">Login</button></div>
</div></div>

<div class="modal" id="formM"><div class="mb">
  <h3 id="fTitle">Product</h3><input type="hidden" id="fId">
  <div id="fWarn"></div>
  <label>Name (English)</label><input id="f_name">
  <label>Name (Tamil)</label><input id="f_name_ta">
  <div class="row"><div><label>Category</label><input id="f_category"></div><div><label>Brand</label><input id="f_brand"></div></div>
  <div class="row"><div><label>Price (₹)</label><input id="f_price" type="number" min="0"></div><div><label>Discount (%)</label><input id="f_discount" type="number" min="0" max="100"></div><div><label>Stock</label><input id="f_stock" type="number" min="0"></div></div>
  <label>Warranty</label><input id="f_warranty" placeholder="e.g. 1 year manufacturer warranty">
  <label>Specifications (one per line, Key: Value)</label><textarea id="f_specifications" rows="4"></textarea>
  <label>Description</label><textarea id="f_description" rows="3"></textarea>
  <label>Image (upload)</label><input id="fImg" type="file" accept="image/*">
  <p class="err" id="fErr"></p>
  <div class="row"><button class="btn alt" onclick="closeM('formM')">Cancel</button><button class="btn" id="fSave" onclick="saveProduct()">Save</button></div>
</div></div>

<div class="modal" id="chkM"><div class="mb"><h3>Connection check</h3><div id="chkOut">Running...</div>
  <button class="btn" style="margin-top:10px" onclick="closeM('chkM')">Close</button></div></div>
<div id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
const SUPABASE_URL='https://fygdfvndkptmlwlreyay.supabase.co';
const SUPABASE_KEY='sb_publishable_OpjRy1pWKD7OUYzQ_P9ESA_tjeI-Glp';
const BUCKET='product-images';
/* Logical field -> possible column names in your table (first one found is used) */
const ALIASES={
  name:['name','product_name','title'],
  name_ta:['name_ta','tamil_name','name_tamil','product_name_ta'],
  category:['category','category_name'],
  brand:['brand'],
  price:['price','mrp','selling_price'],
  discount:['discount','discount_percent','discount_percentage','offer_percent'],
  stock:['stock','quantity','qty'],
  warranty:['warranty','warranty_period'],
  specifications:['specifications','specs','specification'],
  description:['description','details'],
  image_url:['image_url','image','img_url','photo_url']
};
const FIELDS=Object.keys(ALIASES);
let sb;try{sb=supabase.createClient(SUPABASE_URL,SUPABASE_KEY)}catch(e){document.getElementById('app').textContent='Supabase library failed to load: '+e.message}
let products=[],user=null,q='',cat='',COL={},MISSING=[],ID='id';
const $=id=>document.getElementById(id);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const inr=n=>'₹'+Number(n||0).toLocaleString('en-IN',{maximumFractionDigits:2});
const v=(p,f)=>COL[f]?p[COL[f]]:undefined;
const final=p=>Number(v(p,'price')||0)*(1-Number(v(p,'discount')||0)/100);
const stars=n=>'★'.repeat(Math.round(n))+'☆'.repeat(5-Math.round(n));
function toast(m){const t=$('toast');t.textContent=m;t.style.display='block';setTimeout(()=>t.style.display='none',3000)}
function closeM(id){$(id).classList.remove('on')}

function detectColumns(){
  COL={};MISSING=[];
  const keys=products.length?Object.keys(products[0]):null;
  if(keys&&!keys.includes('id')){const alt=keys.find(k=>/^(product_)?id$/i.test(k)||/_id$/i.test(k));if(alt)ID=alt}
  FIELDS.forEach(f=>{
    if(!keys){COL[f]=ALIASES[f][0];return}          // empty table: assume standard names
    const hit=ALIASES[f].find(a=>keys.includes(a));
    if(hit)COL[f]=hit;else MISSING.push(f);
  });
}
async function init(){
  if(!sb)return;
  const {data:{session}}=await sb.auth.getSession();setUser(session?.user);
  sb.auth.onAuthStateChange((_e,s)=>{setUser(s?.user);route()});
  await load();window.addEventListener('hashchange',route);route();
}
function setUser(u){user=u||null;$('authBtn').textContent=user?'Logout':'Admin login';
  $('addBtn').style.display=$('chkBtn').style.display=user?'':'none'}
async function load(){
  const {data,error}=await sb.from('products').select('*').order(ID,{ascending:false});
  if(error){const r=await sb.from('products').select('*');
    if(r.error){$('app').innerHTML='<p class="err">Could not load products: '+esc(r.error.message)+'</p><p class="ta">Log in as admin and use "Connection check".</p>';products=[];return}
    products=r.data||[]}
  else products=data||[];
  detectColumns();
}
function route(){const m=location.hash.match(/^#product-(.+)$/);m?showProduct(m[1]):showHome()}
function categoryImage(category){
  const s=String(category||'').toLowerCase();
  if(/tv|television|led/.test(s))return 'saravana-assets/tv.jpg';
  if(/fridge|refrigerator/.test(s))return 'saravana-assets/fridge.jpg';
  if(/wash|washing machine/.test(s))return 'saravana-assets/washing-machine.jpg';
  if(/sofa|furniture/.test(s))return 'saravana-assets/sofa.jpg';
  if(/chair/.test(s))return 'saravana-assets/chairs.jpg';
  if(/vessel|steel|utensil|cookware|metal/.test(s))return 'saravana-assets/metal-vessels.jpg';
  if(/appliance|mixer|grinder/.test(s))return 'saravana-assets/home-appliances.jpg';
  if(/aluminium|aluminum/.test(s))return 'saravana-assets/aluminium-materials.jpg';
  return 'saravana-assets/home-appliances.jpg';
}
function showHome(){
  const cats=[...new Set(products.map(p=>v(p,'category')).filter(Boolean))];
  const list=products.filter(p=>{const t=[v(p,'name'),v(p,'name_ta'),v(p,'brand')].join(' ').toLowerCase();return t.includes(q.toLowerCase())&&(!cat||v(p,'category')===cat)});
  const categoryTiles=cats.map(c=>`<button class="category-tile" type="button" onclick="cat=${JSON.stringify(String(c)).replace(/"/g,'&quot;')};showHome()"><img loading="lazy" src="${categoryImage(c)}" alt="${esc(c)}"><strong>${esc(c)}</strong></button>`).join('');
  $('app').innerHTML=`<section class="hero"><div class="hero-copy"><div class="hero-kicker">Welcome to</div><h2>Saravana Super Stores</h2><div class="hero-rule"></div><p>Quality Products. Better Living.</p><a class="hero-cta" href="#catalog">Explore Our Products&nbsp; →</a></div><img class="hero-emblem" src="saravana-logo.png" alt="Saravana golden peacock and vel emblem"></section>
  ${cats.length?`<section class="category-strip" aria-label="Product categories">${categoryTiles}</section>`:''}
  <section id="catalog"><div class="section-heading"><h2>${cat?esc(cat):'Featured Products'}</h2><a href="#catalog" onclick="cat='';setTimeout(showHome,0)">View All Products&nbsp; →</a></div>
  <div class="bar"><input id="s" placeholder="Search products / தேடுங்கள்..." value="${esc(q)}"><select id="c"><option value="">All categories</option>${cats.map(c=>`<option ${c===cat?'selected':''}>${esc(c)}</option>`).join('')}</select></div>
  <div class="grid">${list.map(card).join('')||'<p>No products found in this category.</p>'}</div></section>
  <section id="about" class="sec"><h3>About Saravana Super Stores</h3><p class="ta">Metals · Home Furniture · Appliances — Quality Products. Better Living.</p></section>
  <section id="contact" class="sec"><h3>Contact Us</h3><p class="ta">For product availability and enquiries, contact Saravana Super Stores.</p><a class="hero-cta" href="https://wa.me/?text=Hello%20Saravana%20Super%20Stores%2C%20I%20need%20product%20details." target="_blank" rel="noopener">WhatsApp Enquiry</a></section>`;
  $('s').oninput=e=>{q=e.target.value;const pos=e.target.selectionStart;showHome();$('s').focus();$('s').setSelectionRange(pos,pos);$('globalSearch').value=q};
  $('c').onchange=e=>{cat=e.target.value;showHome()};
  const gs=$('globalSearch');if(gs){gs.value=q;gs.oninput=e=>{q=e.target.value;showHome();const s=$('s');if(s){s.focus();s.setSelectionRange(q.length,q.length)}}}
}
function card(p){
  const d=Number(v(p,'discount')||0),img=v(p,'image_url');
  return `<div class="card" onclick="location.hash='product-${esc(p[ID])}'">
  ${d>0?`<span class="badge">${d}% OFF</span>`:''}
  ${img?`<img loading="lazy" src="${esc(img)}" alt="${esc(v(p,'name'))}">`:`<img loading="lazy" src="${categoryImage(v(p,'category'))}" alt="${esc(v(p,'name'))}">`}
  <div class="in"><h3>${esc(v(p,'name'))}</h3><div class="ta">${esc(v(p,'name_ta'))}</div>
  <div><span class="price">${inr(final(p))}</span>${d>0?`<span class="old">${inr(v(p,'price'))}</span>`:''}</div>
  ${user?`<div class="adm" onclick="event.stopPropagation()"><button class="btn" onclick="openForm('${esc(p[ID])}')">Edit</button><button class="btn alt" onclick="delProduct('${esc(p[ID])}')">Delete</button></div>`:''}
  </div></div>`;
}
function specRows(s){
  if(!s)return '<p class="ta">No specifications added.</p>';
  let o=s;if(typeof s==='string'){try{o=JSON.parse(s)}catch{o=null}}
  let rows;
  if(o&&typeof o==='object')rows=Object.entries(o);
  else rows=String(s).split('\n').filter(x=>x.trim()).map(l=>{const i=l.indexOf(':');return i<0?[l,'']:[l.slice(0,i),l.slice(i+1)]});
  return '<table>'+rows.map(([k,x])=>`<tr><td>${esc(String(k).trim())}</td><td>${esc(String(x).trim())}</td></tr>`).join('')+'</table>';
}
function showProduct(id){
  const p=products.find(x=>String(x[ID])===String(id));
  if(!p){$('app').innerHTML='<p>Product not found. <a href="#">Back</a></p>';return}
  const d=Number(v(p,'discount')||0),img=v(p,'image_url'),st=v(p,'stock');
  $('app').innerHTML=`<p><a href="#" style="color:var(--pr)">← Back to products</a></p>
  <div class="det"><div>${img?`<img src="${esc(img)}" alt="${esc(v(p,'name'))}">`:`<img src="${categoryImage(v(p,'category'))}" alt="${esc(v(p,'name'))}">`}</div>
  <div><h2 style="margin:0">${esc(v(p,'name'))}</h2><div class="ta">${esc(v(p,'name_ta'))}</div>
  <p class="ta">${esc(v(p,'brand')?'Brand: '+v(p,'brand'):'')} ${esc(v(p,'category')?'• '+v(p,'category'):'')}</p>
  <div id="avg" class="stars"></div>
  <p><span class="price" style="font-size:1.6rem">${inr(final(p))}</span>${d>0?`<span class="old">${inr(v(p,'price'))}</span> <b style="color:var(--ok)">${d}% off</b>`:''}</p>
  ${st==null?'':Number(st)<=0?'<p><b class="err">Out of stock</b></p>':'<p><b style="color:var(--ok)">In stock</b></p>'}
  <p>🛡️ <b>Warranty:</b> ${esc(v(p,'warranty')||'No warranty information')}</p>
  <p>${esc(v(p,'description'))}</p></div></div>
  <div class="sec"><h3>Specifications</h3>${specRows(v(p,'specifications'))}</div>
  <div class="sec"><h3>Customer reviews</h3><div id="rvs">Loading...</div></div>
  <div class="sec"><h3>Write a review / feedback</h3>
    <span class="lb">Your name</span><input id="rName" maxlength="60">
    <span class="lb">Rating</span><div class="star-in" id="rStars">${[1,2,3,4,5].map(i=>`<span data-v="${i}">★</span>`).join('')}</div>
    <span class="lb">Feedback</span><textarea id="rText" rows="3" maxlength="1000"></textarea>
    <p class="err" id="rErr"></p>
    <button class="btn" onclick="submitReview('${esc(p[ID])}')">Submit review</button></div>`;
  window._rating=0;
  document.querySelectorAll('#rStars span').forEach(s=>s.onclick=()=>{window._rating=+s.dataset.v;
    document.querySelectorAll('#rStars span').forEach(x=>x.classList.toggle('on',+x.dataset.v<=window._rating))});
  loadReviews(p[ID]);
}
async function loadReviews(pid){
  const {data,error}=await sb.from('reviews').select('*').eq('product_id',String(pid)).order('created_at',{ascending:false});
  if(error){$('rvs').innerHTML='<p class="err">Reviews unavailable: '+esc(error.message)+'</p><p class="ta">Run setup.sql in Supabase to create the reviews table.</p>';$('avg').innerHTML='';return}
  if(!data.length){$('rvs').innerHTML='<p class="ta">No reviews yet. Be the first!</p>';$('avg').innerHTML='<span class="ta">No ratings yet</span>';return}
  const avg=data.reduce((a,r)=>a+r.rating,0)/data.length;
  $('avg').innerHTML=`${stars(avg)} <span class="ta">${avg.toFixed(1)} (${data.length} review${data.length>1?'s':''})</span>`;
  $('rvs').innerHTML=data.map(r=>`<div class="rv"><b>${esc(r.user_name)}</b> <span class="stars">${stars(r.rating)}</span>
   <span class="ta"> ${new Date(r.created_at).toLocaleDateString('en-IN')}</span><div>${esc(r.comment)}</div>
   ${user?`<button class="btn alt" style="padding:3px 8px;font-size:.75rem" onclick="delReview(${r.id},'${esc(pid)}')">Delete</button>`:''}</div>`).join('');
}
async function submitReview(pid){
  const name=$('rName').value.trim(),text=$('rText').value.trim(),rating=window._rating;
  if(!name||!rating||!text){$('rErr').textContent='Please enter name, rating and feedback.';return}
  const {error}=await sb.from('reviews').insert({product_id:String(pid),user_name:name,rating,comment:text});
  if(error){$('rErr').textContent=error.message;return}
  toast('Thank you for your review!');showProduct(pid);
}
async function delReview(id,pid){
  if(!confirm('Delete this review?'))return;
  const {error}=await sb.from('reviews').delete().eq('id',id);
  error?toast(error.message):loadReviews(pid);
}
/* ---------- Admin ---------- */
function authClick(){
  if(user){sb.auth.signOut().then(()=>toast('Logged out'))}
  else{$('lErr').textContent='';$('loginM').classList.add('on')}
}
async function login(){
  const {error}=await sb.auth.signInWithPassword({email:$('lEmail').value.trim(),password:$('lPass').value});
  if(error){$('lErr').textContent=error.message;return}
  closeM('loginM');toast('Welcome, admin');
}
function openForm(id){
  const p=id?products.find(x=>String(x[ID])===String(id)):{};
  $('fTitle').textContent=id?'Edit product':'Add product';$('fId').value=id||'';
  FIELDS.filter(f=>f!=='image_url').forEach(f=>{
    const el=$('f_'+f),val=COL[f]?p[COL[f]]:'';
    el.disabled=!COL[f];
    el.value=(val&&typeof val==='object')?Object.entries(val).map(([k,x])=>k+': '+x).join('\n'):(val??'');
  });
  $('fWarn').innerHTML=MISSING.length?`<div class="warn">These columns are missing in your products table, so they are skipped: <b>${MISSING.join(', ')}</b>. Run setup.sql to add them.</div>`:'';
  $('fImg').value='';$('fImg').disabled=!!MISSING.includes('image_url');$('fErr').textContent='';
  $('formM').classList.add('on');
}
async function saveProduct(){
  const btn=$('fSave');btn.disabled=true;$('fErr').textContent='';
  try{
    const row={};
    FIELDS.filter(f=>f!=='image_url'&&COL[f]).forEach(f=>{
      let val=$('f_'+f).value.trim();
      if(['price','discount','stock'].includes(f))val=val===''?(f==='stock'?null:0):Number(val);
      row[COL[f]]=val;
    });
    if(!row[COL.name])throw new Error('Product name is required');
    const f=$('fImg').files[0];
    if(f&&COL.image_url){
      const path=Date.now()+'-'+f.name.replace(/[^\w.\-]/g,'_');
      const up=await sb.storage.from(BUCKET).upload(path,f);
      if(up.error)throw new Error('Image upload failed: '+up.error.message+' (run setup.sql to create the bucket)');
      row[COL.image_url]=sb.storage.from(BUCKET).getPublicUrl(path).data.publicUrl;
    }
    const id=$('fId').value;
    const r=id?await sb.from('products').update(row).eq(ID,id).select():await sb.from('products').insert(row).select();
    if(r.error)throw r.error;
    if(id&&!r.data.length)throw new Error('Nothing was updated. You are probably not logged in as the admin, or the update policy blocks it.');
    closeM('formM');toast('Saved');await load();route();
  }catch(e){$('fErr').textContent=e.message||String(e)}
  btn.disabled=false;
}
async function delProduct(id){
  if(!confirm('Delete this product?'))return;
  const r=await sb.from('products').delete().eq(ID,id).select();
  if(r.error){toast(r.error.message);return}
  if(!r.data.length){toast('Not deleted: admin permission missing');return}
  toast('Deleted');await load();route();
}
/* ---------- Connection check ---------- */
async function runCheck(){
  $('chkM').classList.add('on');$('chkOut').textContent='Running...';
  const out=[],ok=(b,t)=>out.push((b?'✅ ':'❌ ')+t);
  const {data:{session}}=await sb.auth.getSession();
  ok(!!session,'Admin session: '+(session?session.user.email:'not logged in'));
  const a=await sb.from('products').select('*').limit(1);
  ok(!a.error,'Read products: '+(a.error?a.error.message:'OK'));
  await load();
  ok(!MISSING.length,'Product columns: '+(MISSING.length?'missing '+MISSING.join(', '):'all found'));
  out.push('   Using: '+Object.entries(COL).map(([k,x])=>k+'→'+x).join(', '));
  const b=await sb.from('reviews').select('id').limit(1);
  ok(!b.error,'Reviews table: '+(b.error?b.error.message:'OK'));
  const c=await sb.storage.from(BUCKET).list('',{limit:1});
  ok(!c.error,'Storage bucket "'+BUCKET+'": '+(c.error?c.error.message:'OK'));
  $('chkOut').innerHTML='<pre>'+esc(out.join('\n'))+'</pre>';
}
init();
</script>
</body>
</html>

