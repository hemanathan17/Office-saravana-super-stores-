<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Saravana Super Store</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="claude:search" content="Online catalogue for Saravana Super Store. Customers browse products, open a detail page with price, discount, specifications, warranty, star ratings and reviews. The shop admin logs in to add, edit and delete products. Looks like a simple e-commerce storefront.">
<style>
:root{--bg:#f5f6fa;--card:#fff;--tx:#1b1f2a;--mu:#6b7280;--pr:#e8590c;--ok:#15803d;--bd:#e5e7eb}
@media (prefers-color-scheme:dark){:root{--bg:#12151c;--card:#1b2030;--tx:#eef0f6;--mu:#9aa3b5;--bd:#2c3347}}
*{box-sizing:border-box}body{margin:0;font-family:system-ui,Segoe UI,Roboto,sans-serif;background:var(--bg);color:var(--tx)}
header{position:sticky;top:0;z-index:5;background:var(--pr);color:#fff;padding:12px 16px;display:flex;gap:10px;align-items:center;flex-wrap:wrap}
header h1{font-size:1.2rem;margin:0;cursor:pointer;flex:1}
button,input,select,textarea{font:inherit}
.btn{background:var(--pr);color:#fff;border:0;border-radius:8px;padding:9px 14px;cursor:pointer}
.btn.alt{background:transparent;color:inherit;border:1px solid var(--bd)}
header .btn{background:#fff;color:var(--pr)}
.wrap{max-width:1100px;margin:auto;padding:16px}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px}
input,select,textarea{padding:10px;border:1px solid var(--bd);border-radius:8px;background:var(--card);color:var(--tx);width:100%}
.bar input{flex:2;min-width:180px}.bar select{flex:1;min-width:140px;width:auto}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:14px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;overflow:hidden;cursor:pointer;position:relative}
.card img,.ph{width:100%;aspect-ratio:1;object-fit:cover;background:#ddd;display:block}
.card .in{padding:10px}.card h3{font-size:.95rem;margin:0 0 4px}.ta{color:var(--mu);font-size:.8rem}
.badge{position:absolute;top:8px;left:8px;background:var(--ok);color:#fff;font-size:.75rem;padding:3px 8px;border-radius:6px}
.price{font-weight:700;font-size:1.05rem}.old{color:var(--mu);text-decoration:line-through;font-size:.85rem;margin-left:6px}
.stars{color:#f59e0b;letter-spacing:1px}
.det{display:grid;grid-template-columns:1fr 1fr;gap:20px;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px}
.det img{width:100%;border-radius:10px;object-fit:cover;aspect-ratio:1;background:#ddd}
@media(max-width:700px){.det{grid-template-columns:1fr}}
table{width:100%;border-collapse:collapse}td{padding:7px;border-bottom:1px solid var(--bd)}td:first-child{color:var(--mu);width:40%}
.sec{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px;margin-top:14px}
.rv{border-bottom:1px solid var(--bd);padding:10px 0}
.modal{position:fixed;inset:0;background:#0009;display:none;align-items:center;justify-content:center;z-index:20;padding:10px}
.modal.on{display:flex}.mb{background:var(--card);border-radius:12px;padding:18px;width:100%;max-width:520px;max-height:92vh;overflow:auto}
.mb label{display:block;margin:8px 0 3px;font-size:.85rem;color:var(--mu)}
.star-in span{font-size:1.8rem;cursor:pointer;color:#bbb}.star-in span.on{color:#f59e0b}
.row{display:flex;gap:8px}.row>*{flex:1}.adm{display:flex;gap:6px;margin-top:8px}.adm .btn{padding:5px 10px;font-size:.8rem}
#toast{position:fixed;bottom:16px;left:50%;transform:translateX(-50%);background:#111;color:#fff;padding:10px 16px;border-radius:8px;display:none;z-index:30}
</style>
</head>
<body>
<header>
  <h1 onclick="location.hash=''">🛒 Saravana Super Store</h1>
  <button class="btn" id="addBtn" style="display:none" onclick="openForm()">+ Add product</button>
  <button class="btn" id="authBtn" onclick="authClick()">Admin login</button>
</header>
<div class="wrap" id="app"></div>

<div class="modal" id="loginM"><div class="mb">
  <h3>Admin login</h3>
  <label>Email</label><input id="lEmail" type="email">
  <label>Password</label><input id="lPass" type="password">
  <p class="ta" id="lErr" style="color:#dc2626"></p>
  <div class="row"><button class="btn alt" onclick="closeM('loginM')">Cancel</button><button class="btn" onclick="login()">Login</button></div>
</div></div>

<div class="modal" id="formM"><div class="mb">
  <h3 id="fTitle">Product</h3><input type="hidden" id="fId">
  <label>Name (English)</label><input id="fName">
  <label>Name (Tamil)</label><input id="fTa">
  <div class="row"><div><label>Category</label><input id="fCat"></div><div><label>Brand</label><input id="fBrand"></div></div>
  <div class="row"><div><label>Price (₹)</label><input id="fPrice" type="number" min="0"></div><div><label>Discount (%)</label><input id="fDisc" type="number" min="0" max="100" value="0"></div><div><label>Stock</label><input id="fStock" type="number" min="0"></div></div>
  <label>Warranty</label><input id="fWar" placeholder="e.g. 1 year manufacturer warranty">
  <label>Specifications (one per line, "Key: Value")</label><textarea id="fSpec" rows="4"></textarea>
  <label>Description</label><textarea id="fDesc" rows="3"></textarea>
  <label>Image (upload)</label><input id="fImg" type="file" accept="image/*">
  <p class="ta" id="fErr" style="color:#dc2626"></p>
  <div class="row"><button class="btn alt" onclick="closeM('formM')">Cancel</button><button class="btn" id="fSave" onclick="saveProduct()">Save</button></div>
</div></div>
<div id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
const SUPABASE_URL='https://fygdfvndkptmlwlreyay.supabase.co';
const SUPABASE_KEY='sb_publishable_OpjRy1pWKD7OUYzQ_P9ESA_tjeI-Glp';
const BUCKET='product-images';
const sb=supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
let products=[],user=null,q='',cat='';
const $=id=>document.getElementById(id);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const inr=n=>'₹'+Number(n||0).toLocaleString('en-IN',{maximumFractionDigits:2});
const final=p=>Number(p.price||0)*(1-Number(p.discount||0)/100);
const stars=n=>'★'.repeat(Math.round(n))+'☆'.repeat(5-Math.round(n));
function toast(m){const t=$('toast');t.textContent=m;t.style.display='block';setTimeout(()=>t.style.display='none',2600)}
function closeM(id){$(id).classList.remove('on')}

async function init(){
  const {data:{session}}=await sb.auth.getSession();setUser(session?.user);
  sb.auth.onAuthStateChange((_e,s)=>{setUser(s?.user);route()});
  await load();window.addEventListener('hashchange',route);route();
}
function setUser(u){user=u||null;$('authBtn').textContent=user?'Logout':'Admin login';$('addBtn').style.display=user?'':'none'}
async function load(){
  const {data,error}=await sb.from('products').select('*').order('id',{ascending:false});
  if(error){$('app').innerHTML='<p>Could not load products: '+esc(error.message)+'</p>';return}
  products=data||[];
}
function route(){
  const m=location.hash.match(/^#product-(.+)$/);
  m?showProduct(m[1]):showHome();
}
function showHome(){
  const cats=[...new Set(products.map(p=>p.category).filter(Boolean))];
  const list=products.filter(p=>{
    const t=((p.name||'')+' '+(p.name_ta||'')+' '+(p.brand||'')).toLowerCase();
    return t.includes(q.toLowerCase())&&(!cat||p.category===cat)});
  $('app').innerHTML=`<div class="bar"><input id="s" placeholder="Search products / தேடுங்கள்..." value="${esc(q)}">
  <select id="c"><option value="">All categories</option>${cats.map(c=>`<option ${c===cat?'selected':''}>${esc(c)}</option>`).join('')}</select></div>
  <div class="grid">${list.map(card).join('')||'<p>No products found.</p>'}</div>`;
  $('s').oninput=e=>{q=e.target.value;const pos=e.target.selectionStart;showHome();$('s').focus();$('s').setSelectionRange(pos,pos)};
  $('c').onchange=e=>{cat=e.target.value;showHome()};
}
function card(p){
  const d=Number(p.discount||0);
  return `<div class="card" onclick="location.hash='product-${p.id}'">
  ${d>0?`<span class="badge">${d}% OFF</span>`:''}
  ${p.image_url?`<img loading="lazy" src="${esc(p.image_url)}" alt="${esc(p.name)}">`:'<div class="ph"></div>'}
  <div class="in"><h3>${esc(p.name)}</h3><div class="ta">${esc(p.name_ta)}</div>
  <div><span class="price">${inr(final(p))}</span>${d>0?`<span class="old">${inr(p.price)}</span>`:''}</div>
  ${user?`<div class="adm" onclick="event.stopPropagation()"><button class="btn" onclick="openForm(${p.id})">Edit</button><button class="btn alt" onclick="delProduct(${p.id})">Delete</button></div>`:''}
  </div></div>`;
}
function specRows(s){
  if(!s)return '<p class="ta">No specifications added.</p>';
  let o=s;if(typeof s==='string'){try{o=JSON.parse(s)}catch{o=null}}
  let rows=[];
  if(o&&typeof o==='object')rows=Object.entries(o);
  else rows=String(s).split('\n').filter(x=>x.trim()).map(l=>{const i=l.indexOf(':');return i<0?[l,'']:[l.slice(0,i),l.slice(i+1)]});
  return '<table>'+rows.map(([k,v])=>`<tr><td>${esc(k.trim())}</td><td>${esc(String(v).trim())}</td></tr>`).join('')+'</table>';
}
async function showProduct(id){
  const p=products.find(x=>String(x.id)===String(id));
  if(!p){$('app').innerHTML='<p>Product not found. <a href="#">Back</a></p>';return}
  const d=Number(p.discount||0);
  $('app').innerHTML=`<p><a href="#" style="color:var(--pr)">← Back to products</a></p>
  <div class="det"><div>${p.image_url?`<img src="${esc(p.image_url)}" alt="${esc(p.name)}">`:'<div class="ph"></div>'}</div>
  <div><h2 style="margin:0">${esc(p.name)}</h2><div class="ta">${esc(p.name_ta)}</div>
  <p class="ta">${esc(p.brand?'Brand: '+p.brand:'')} ${esc(p.category?' • '+p.category:'')}</p>
  <div id="avg" class="stars"></div>
  <p><span class="price" style="font-size:1.6rem">${inr(final(p))}</span>${d>0?`<span class="old">${inr(p.price)}</span> <b style="color:var(--ok)">${d}% off</b>`:''}</p>
  <p>${p.stock===0||p.stock==='0'?'<b style="color:#dc2626">Out of stock</b>':'<b style="color:var(--ok)">In stock</b>'}</p>
  <p>🛡️ <b>Warranty:</b> ${esc(p.warranty||'No warranty information')}</p>
  <p>${esc(p.description)}</p></div></div>
  <div class="sec"><h3>Specifications</h3>${specRows(p.specifications)}</div>
  <div class="sec"><h3>Customer reviews</h3><div id="rvs">Loading...</div></div>
  <div class="sec"><h3>Write a review / feedback</h3>
    <label class="ta">Your name</label><input id="rName">
    <label class="ta">Rating</label><div class="star-in" id="rStars">${[1,2,3,4,5].map(i=>`<span data-v="${i}">★</span>`).join('')}</div>
    <label class="ta">Feedback</label><textarea id="rText" rows="3"></textarea>
    <p class="ta" id="rErr" style="color:#dc2626"></p>
    <button class="btn" onclick="submitReview('${p.id}')">Submit review</button></div>`;
  let rating=0;
  document.querySelectorAll('#rStars span').forEach(s=>s.onclick=()=>{rating=+s.dataset.v;window._rating=rating;
    document.querySelectorAll('#rStars span').forEach(x=>x.classList.toggle('on',+x.dataset.v<=rating))});
  window._rating=0;loadReviews(p.id);
}
async function loadReviews(pid){
  const {data,error}=await sb.from('reviews').select('*').eq('product_id',pid).order('created_at',{ascending:false});
  if(error){$('rvs').textContent='Reviews unavailable: '+error.message;return}
  if(!data.length){$('rvs').innerHTML='<p class="ta">No reviews yet. Be the first!</p>';$('avg').innerHTML='<span class="ta">No ratings yet</span>';return}
  const avg=data.reduce((a,r)=>a+r.rating,0)/data.length;
  $('avg').innerHTML=`${stars(avg)} <span class="ta">${avg.toFixed(1)} (${data.length} review${data.length>1?'s':''})</span>`;
  $('rvs').innerHTML=data.map(r=>`<div class="rv"><b>${esc(r.user_name)}</b> <span class="stars">${stars(r.rating)}</span>
   <span class="ta"> ${new Date(r.created_at).toLocaleDateString('en-IN')}</span><div>${esc(r.comment)}</div>
   ${user?`<button class="btn alt" style="padding:3px 8px;font-size:.75rem" onclick="delReview(${r.id},'${pid}')">Delete</button>`:''}</div>`).join('');
}
async function submitReview(pid){
  const name=$('rName').value.trim(),text=$('rText').value.trim(),rating=window._rating;
  if(!name||!rating||!text){$('rErr').textContent='Please enter name, rating and feedback.';return}
  const {error}=await sb.from('reviews').insert({product_id:pid,user_name:name,rating,comment:text});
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
  const p=products.find(x=>x.id===id)||{};
  $('fTitle').textContent=id?'Edit product':'Add product';
  $('fId').value=id||'';$('fName').value=p.name||'';$('fTa').value=p.name_ta||'';
  $('fCat').value=p.category||'';$('fBrand').value=p.brand||'';$('fPrice').value=p.price??'';
  $('fDisc').value=p.discount??0;$('fStock').value=p.stock??'';$('fWar').value=p.warranty||'';
  $('fSpec').value=typeof p.specifications==='object'&&p.specifications?Object.entries(p.specifications).map(([k,v])=>k+': '+v).join('\n'):(p.specifications||'');
  $('fDesc').value=p.description||'';$('fImg').value='';$('fErr').textContent='';
  $('formM').classList.add('on');
}
async function saveProduct(){
  const btn=$('fSave');btn.disabled=true;$('fErr').textContent='';
  try{
    const row={name:$('fName').value.trim(),name_ta:$('fTa').value.trim(),category:$('fCat').value.trim(),
      brand:$('fBrand').value.trim(),price:+$('fPrice').value||0,discount:+$('fDisc').value||0,
      stock:$('fStock').value===''?null:+$('fStock').value,warranty:$('fWar').value.trim(),
      specifications:$('fSpec').value.trim(),description:$('fDesc').value.trim()};
    if(!row.name)throw new Error('Product name is required');
    const f=$('fImg').files[0];
    if(f){
      const path=Date.now()+'-'+f.name.replace(/[^\w.\-]/g,'_');
      const up=await sb.storage.from(BUCKET).upload(path,f);
      if(up.error)throw up.error;
      row.image_url=sb.storage.from(BUCKET).getPublicUrl(path).data.publicUrl;
    }
    const id=$('fId').value;
    const {error}=id?await sb.from('products').update(row).eq('id',id):await sb.from('products').insert(row);
    if(error)throw error;
    closeM('formM');toast('Saved');await load();route();
  }catch(e){$('fErr').textContent=e.message||String(e)}
  btn.disabled=false;
}
async function delProduct(id){
  if(!confirm('Delete this product?'))return;
  const {error}=await sb.from('products').delete().eq('id',id);
  if(error){toast(error.message);return}
  toast('Deleted');await load();route();
}
init();
</script>
</body>
</html>
