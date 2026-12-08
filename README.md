<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saravana Super Store</title>
<style>
:root{--ink:#17211b;--muted:#68736c;--green:#176b43;--green-dark:#123d2a;--pale:#e8f4ec;--line:#e3e9e4;--bg:#f6f8f6;--white:#fff;--red:#b42318}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.55 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
header{background:var(--green-dark);color:white;padding:16px max(16px,calc((100% - 1180px)/2));display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap}
header h1{font-size:21px;margin:0}header p{margin:2px 0 0;color:#d7e9dc;font-size:12px}
main{max-width:1180px;margin:22px auto;padding:0 16px}.toolbar,.panel,.product,.detail,.modal{background:white;border:1px solid var(--line);border-radius:16px}
.toolbar{padding:14px;display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-bottom:18px}
input,select,textarea{font:inherit;padding:11px 12px;border:1px solid #ccd6ce;border-radius:9px;background:white;color:var(--ink);width:100%}
button{font:600 14px system-ui;border:0;border-radius:9px;padding:11px 15px;cursor:pointer;background:var(--green);color:white}
button.secondary{background:#edf3ef;color:#214d35;border:1px solid #d7e4da}button.danger{background:#fff0ef;color:var(--red);border:1px solid #f3cfcc}
button:disabled{opacity:.55;cursor:not--allowed}.toolbar input{flex:1;min-width:180px}.toolbar select{width:auto;min-width:150px}
.status{padding:10px 13px;border-radius:9px;margin:0 0 16px;display:none}.status.show{display:block}.status.error{display:block;background:#fff0ef;color:#9d2018}.status.ok{display:block;background:#e8f4ec;color:#176b43}
.panel{padding:18px;margin-bottom:18px}.panel h2{font-size:18px;margin:0 0 12px}.hidden{display:none!important}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(215px,1fr));gap:16px}
.product{overflow:hidden;display:flex;flex-direction:column}.product img{width:100%;height:185px;object-fit:contain;background:#f0f4f1;padding:8px}.body{padding:13px;display:flex;flex-direction:column;flex:1}.body h3{margin:4px 0;font-size:16px}.sub{color:var(--muted);font-size:13px}.price{font-weight:800;font-size:19px;margin:8px 0 2px}.old{color:#7a847d;text-decoration:line-through;font-size:13px;margin-left:7px}.tag{display:inline-block;background:#fff1d9;color:#875500;border-radius:20px;padding:3px 8px;font-size:12px;width:max-content}.actions{display:flex;gap:7px;margin-top:auto;padding-top:12px}.actions button{flex:1;padding:9px 7px}.formgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.field label{font-size:13px;font-weight:650;display:block;margin:0 0 5px}.field.full{grid-column:1/-1}.form-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}.note{font-size:13px;color:var(--muted)}footer{text-align:center;color:var(--muted);font-size:12px;padding:26px}
.detail{padding:18px}.detail-top{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:22px}.detail-image{width:100%;height:350px;object-fit:contain;background:#f0f4f1;border-radius:12px}.detail h2{margin:0 0 5px}.section{border-top:1px solid var(--line);padding:17px 0}.section h3{margin:0 0 8px}.specs{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}.spec{background:#f6f8f6;padding:9px;border-radius:8px}.cart-count{background:#fff;color:var(--green-dark);border-radius:20px;padding:2px 8px;margin-left:4px}
@media(max-width:650px){.formgrid,.detail-top{grid-template-columns:1fr}.field.full{grid-column:auto}.toolbar select{flex:1}.detail-image{height:250px}.specs{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.product img{height:135px}.body{padding:10px}.actions{flex-direction:column}}
</style>
</head>
<body>
<header>
 <div><h1>சரவணா சூப்பர் ஸ்டோர்</h1><p>Saravana Super Store · Products & Offers</p></div>
 <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
  <button class="secondary" id="cartBtn">Cart <span id="cartCount" class="cart-count">0</span></button>
  <button class="secondary" id="loginToggle">Admin Login</button>
 </div>
</header>
<main>
 <div id="status" class="status" role="status"></div>
 <section id="loginPanel" class="panel hidden">
  <h2>Admin Login</h2><form id="loginForm" class="formgrid">
   <div class="field"><label for="email">Admin email</label><input id="email" type="email" autocomplete="username" required></div>
   <div class="field"><label for="password">Password</label><input id="password" type="password" autocomplete="current-password" required></div>
   <div class="field full form-actions"><button type="submit">Sign in</button><button type="button" class="secondary" id="cancelLogin">Cancel</button></div>
  </form><p class="note">Sign in with the Supabase Auth account authorized by your database policies.</p>
 </section>
 <section id="adminPanel" class="panel hidden">
  <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap"><h2 style="margin:0">Admin Product Management</h2><button id="logoutBtn" class="secondary">Logout</button></div>
  <div class="stats note" style="padding:10px 0">Products: <b id="totalCount">0</b> · Active: <b id="activeCount">0</b> · Discounts: <b id="discountCount">0</b></div>
  <h3 id="formTitle">Add a product</h3>
  <form id="productForm"><input type="hidden" id="productId">
   <div class="formgrid">
    <div class="field"><label for="name">Product name (English) *</label><input id="name" required maxlength="180"></div>
    <div class="field"><label for="tamil_name">Product name (Tamil)</label><input id="tamil_name" maxlength="180"></div>
    <div class="field"><label for="category">Category *</label><input id="category" required maxlength="100" placeholder="e.g. Electronics"></div>
    <div class="field"><label for="brand">Brand</label><input id="brand" maxlength="120"></div>
    <div class="field"><label for="model">Model</label><input id="model" maxlength="120"></div>
    <div class="field"><label for="launch_date">Launch date</label><input id="launch_date" type="date"></div>
    <div class="field"><label for="price">Original price (₹) *</label><input id="price" type="number" min="0" step=".01" required></div>
    <div class="field"><label for="discount_percent">Discount (%)</label><input id="discount_percent" type="number" min="0" max="100" step=".01" value="0"></div>
    <div class="field full"><label for="description">Product description</label><textarea id="description" rows="3"></textarea></div>
    <div class="field full"><label for="features">Features (one per line)</label><textarea id="features" rows="3" placeholder="Feature one&#10;Feature two"></textarea></div>
    <div class="field full"><label for="specifications">Specifications (one per line, format: Name: Value)</label><textarea id="specifications" rows="3" placeholder="Screen: 43 inch&#10;Resolution: 4K"></textarea></div>
    <div class="field"><label for="warranty">Warranty</label><input id="warranty" placeholder="e.g. 1 year manufacturer warranty"></div>
    <div class="field"><label for="image_url">Product image URL</label><input id="image_url" type="url" placeholder="https://..."></div>
    <div class="field full"><label for="image_file">Or choose image from mobile gallery</label><input id="image_file" type="file" accept="image/*"><p class="note">Gallery upload needs a Supabase Storage bucket named product-images and suitable upload policies.</p></div>
    <div class="field full"><img id="imagePreview" class="hidden" alt="Selected product preview" style="max-width:220px;max-height:160px;object-fit:contain;border-radius:10px;background:#f0f4f1"></div>
    <div class="field"><label for="discount_start">Discount start date</label><input id="discount_start" type="date"></div>
    <div class="field"><label for="discount_end">Discount end date</label><input id="discount_end" type="date"></div>
    <div class="field"><label for="is_active">Product status</label><select id="is_active"><option value="true">Active</option><option value="false">Inactive</option></select></div>
   </div>
   <div class="form-actions"><button type="submit" id="saveBtn">Save product</button><button type="button" class="secondary" id="resetBtn">Clear form</button></div>
  </form>
 </section>
 <section id="homePage">
  <section class="toolbar"><input id="search" type="search" placeholder="Search products..."><select id="categoryFilter"><option value="">All categories</option></select><span id="resultCount" class="note"></span></section>
  <h2>Our Products</h2><section id="productGrid" class="grid" aria-live="polite"></section><p id="emptyState" class="note hidden">No products found.</p>
 </section>
 <section id="detailPage" class="hidden"></section>
 <section id="cartPage" class="hidden panel"><button class="secondary" id="backFromCart">← Continue shopping</button><h2>Your Shopping Cart</h2><div id="cartItems"></div><h3 id="cartTotal"></h3><p class="note">Checkout / payment integration can be connected after the store's preferred order method and contact details are confirmed.</p></section>
</main>
<footer>Product details and offers are provided by Saravana Super Store.</footer>
<script type="module">
import { createClient } from 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';
const SUPABASE_URL='https://fygdfvndkptmlwlreyay.supabase.co';
const SUPABASE_PUBLISHABLE_KEY='sb_publishable_OpjRy1pWKD7OUYzQ_P9ESA_tjeI-Glp';
const ADMIN_UID='2f26cb6f-e5c9-491b-b40f-26fe1dea2a40';
const supabase=createClient(SUPABASE_URL,SUPABASE_PUBLISHABLE_KEY);
const $=id=>document.getElementById(id);
let session=null,allProducts=[],cart=[];
function message(t,type='ok'){const e=$('status');e.textContent=t;e.className='status show '+type;window.scrollTo({top:0,behavior:'smooth'});}
function clearMessage(){$('status').className='status';}
function isAdmin(){return !!session?.user&&session.user.id===ADMIN_UID;}
function safeImage(url){try{const u=new URL(url);return ['https:','http:'].includes(u.protocol)?u.href:''}catch{return ''}}
function escapeHtml(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function money(v){return new Intl.NumberFormat('en-IN',{style:'currency',currency:'INR',maximumFractionDigits:2}).format(Number(v||0))}
function activeDiscount(p){const d=new Date().toISOString().slice(0,10);return Number(p.discount_percent||0)>0&&(!p.discount_start||p.discount_start<=d)&&(!p.discount_end||p.discount_end>=d)}
function finalPrice(p){return Number(p.price||0)*(activeDiscount(p)?1-Number(p.discount_percent)/100:1)}
function listLines(v){return String(v||'').split(/\r?\n/).map(x=>x.trim()).filter(Boolean)}
function parseSpecs(v){return listLines(v).map(line=>{const i=line.indexOf(':');return i<0?{key:line,value:''}:{key:line.slice(0,i).trim(),value:line.slice(i+1).trim()}})}
async function loadProducts(){
 clearMessage();let q=supabase.from('products').select('*').order('name');if(!isAdmin())q=q.eq('is_active',true);
 const {data,error}=await q;if(error){message('Could not load products: '+error.message,'error');return}
 allProducts=data||[];renderProducts();
 if(isAdmin()){$('adminPanel').classList.remove('hidden');$('totalCount').textContent=allProducts.length;$('activeCount').textContent=allProducts.filter(p=>p.is_active).length;$('discountCount').textContent=allProducts.filter(activeDiscount).length}
}
function renderProducts(){
 const term=$('search').value.trim().toLowerCase(),cat=$('categoryFilter').value;
 const filtered=allProducts.filter(p=>[p.name,p.tamil_name,p.category,p.brand,p.model].filter(Boolean).join(' ').toLowerCase().includes(term)&&(!cat||p.category===cat)&&(isAdmin()||p.is_active));
 const cats=[...new Set(allProducts.map(p=>p.category).filter(Boolean))].sort(),old=$('categoryFilter').value;
 $('categoryFilter').innerHTML='<option value="">All categories</option>'+cats.map(c=>`<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');$('categoryFilter').value=cats.includes(old)?old:'';
 $('resultCount').textContent=filtered.length+' product(s)';
 $('productGrid').innerHTML=filtered.map(p=>{
  const img=safeImage(p.image_url),disc=activeDiscount(p);
  return `<article class="product">${img?`<img src="${escapeHtml(img)}" alt="${escapeHtml(p.name)}" loading="lazy" onerror="this.style.display='none'">`:'<div style="height:185px;display:grid;place-items:center;background:#edf2ee;color:#718077">No image added</div>'}
  <div class="body"><span class="tag">${escapeHtml(p.category||'Other')}</span><h3>${escapeHtml(p.name||'')}</h3><div class="sub">${escapeHtml([p.brand,p.model].filter(Boolean).join(' · '))}</div>
  <div class="price">${money(finalPrice(p))}${disc?`<span class="old">${money(p.price)}</span>`:''}</div>${disc?`<span class="tag">${Number(p.discount_percent)}% OFF</span>`:''}
  <div class="sub">${escapeHtml(p.warranty||'')}</div><div class="actions"><button data-view="${escapeHtml(p.id)}">View Details</button>${isAdmin()?`<button class="secondary" data-edit="${escapeHtml(p.id)}">Edit</button><button class="danger" data-delete="${escapeHtml(p.id)}">Delete</button>`:''}</div></div></article>`;
 }).join('');
 $('emptyState').classList.toggle('hidden',filtered.length>0);
 $('productGrid').querySelectorAll('[data-view]').forEach(b=>b.onclick=()=>showDetails(b.dataset.view));
 $('productGrid').querySelectorAll('[data-edit]').forEach(b=>b.onclick=()=>editProduct(b.dataset.edit));
 $('productGrid').querySelectorAll('[data-delete]').forEach(b=>b.onclick=()=>deleteProduct(b.dataset.delete));
}
function showHome(){history.pushState({},'',location.pathname);$('homePage').classList.remove('hidden');$('detailPage').classList.add('hidden');$('cartPage').classList.add('hidden');window.scrollTo(0,0)}
function showDetails(id){
 const p=allProducts.find(x=>String(x.id)===String(id));if(!p)return;
 history.pushState({productId:id},'','?product='+encodeURIComponent(id));
 const img=safeImage(p.image_url),disc=activeDiscount(p),features=listLines(p.features),specs=parseSpecs(p.specifications);
 $('homePage').classList.add('hidden');$('cartPage').classList.add('hidden');$('detailPage').classList.remove('hidden');
 $('detailPage').innerHTML=`<div class="detail"><button class="secondary" id="backHome">← Back to products</button><div class="detail-top" style="margin-top:16px"><div>${img?`<img class="detail-image" src="${escapeHtml(img)}" alt="${escapeHtml(p.name)}">`:'<div class="detail-image" style="display:grid;place-items:center">No product image</div>'}</div><div><span class="tag">${escapeHtml(p.category||'Other')}</span><h2>${escapeHtml(p.name)}</h2><div class="sub">${escapeHtml(p.tamil_name||'')}</div><div class="price">${money(finalPrice(p))}${disc?`<span class="old">${money(p.price)}</span>`:''}</div>${disc?`<span class="tag">${Number(p.discount_percent)}% OFF</span>`:''}<p>${escapeHtml(p.description||'Product description not added yet.')}</p><p><b>Brand:</b> ${escapeHtml(p.brand||'Not provided')}</p><p><b>Model:</b> ${escapeHtml(p.model||'Not provided')}</p><p><b>Launch date:</b> ${escapeHtml(p.launch_date||'Not provided')}</p><p><b>Warranty:</b> ${escapeHtml(p.warranty||'Not provided')}</p><div class="actions"><button id="detailAdd">Add to Cart</button><button class="secondary" id="detailBuy">Buy Now</button></div></div></div>
 <section class="section"><h3>Features</h3>${features.length?'<ul>'+features.map(x=>'<li>'+escapeHtml(x)+'</li>').join('')+'</ul>':'<p class="note">Features will be updated by the store.</p>'}</section>
 <section class="section"><h3>Specifications</h3>${specs.length?'<div class="specs">'+specs.map(s=>`<div class="spec"><b>${escapeHtml(s.key)}</b><br>${escapeHtml(s.value)}</div>`).join('')+'</div>':'<p class="note">Specifications will be updated by the store.</p>'}</section>
 <section class="section"><h3>Customer Reviews & Feedback</h3><p class="note">Customer reviews and verified star ratings will appear here when a review system is connected. No sample ratings are displayed.</p></section></div>`;
 $('backHome').onclick=showHome;$('detailAdd').onclick=()=>addToCart(p.id);$('detailBuy').onclick=()=>{addToCart(p.id);showCart()};
 window.scrollTo(0,0);
}
function addToCart(id){const p=allProducts.find(x=>String(x.id)===String(id));if(!p)return;const found=cart.find(x=>String(x.id)===String(id));if(found)found.qty++;else cart.push({id:p.id,qty:1});updateCart();message('Added to cart.')}
function updateCart(){$('cartCount').textContent=cart.reduce((n,x)=>n+x.qty,0)}
function showCart(){$('homePage').classList.add('hidden');$('detailPage').classList.add('hidden');$('cartPage').classList.remove('hidden');$('cartItems').innerHTML=cart.length?cart.map(x=>{const p=allProducts.find(y=>String(y.id)===String(x.id));return p?`<p><b>${escapeHtml(p.name)}</b> · ${x.qty} × ${money(finalPrice(p))} <button class="secondary" data-remove="${escapeHtml(p.id)}">Remove</button></p>`:''}).join(''):'Your cart is empty.';const total=cart.reduce((s,x)=>{const p=allProducts.find(y=>String(y.id)===String(x.id));return s+(p?finalPrice(p)*x.qty:0)},0);$('cartTotal').textContent='Total: '+money(total);$('cartItems').querySelectorAll('[data-remove]').forEach(b=>b.onclick=()=>{cart=cart.filter(x=>String(x.id)!==b.dataset.remove);updateCart();showCart()});window.scrollTo(0,0)}
function resetForm(){$('productForm').reset();$('productId').value='';$('discount_percent').value='0';$('formTitle').textContent='Add a product';$('saveBtn').textContent='Save product';$('imagePreview').classList.add('hidden');$('imagePreview').src=''}
function editProduct(id){const p=allProducts.find(x=>String(x.id)===String(id));if(!p)return;$('productId').value=p.id;for(const k of ['name','tamil_name','category','brand','model','launch_date','price','discount_percent','description','features','specifications','warranty','image_url','discount_start','discount_end'])$(k).value=p[k]??'';$('is_active').value=String(!!p.is_active);$('formTitle').textContent='Edit product';$('saveBtn').textContent='Update product';$('adminPanel').scrollIntoView({behavior:'smooth'})}
async function deleteProduct(id){if(!isAdmin())return;if(!confirm('Delete this product?'))return;const {error}=await supabase.from('products').delete().eq('id',id);if(error)return message('Delete failed: '+error.message,'error');message('Product deleted.');await loadProducts()}
$('image_url').addEventListener('input',()=>{const u=safeImage($('image_url').value);if(u){$('imagePreview').src=u;$('imagePreview').classList.remove('hidden')}else $('imagePreview').classList.add('hidden')});
$('image_file').addEventListener('change',()=>{const f=$('image_file').files[0];if(f){$('imagePreview').src=URL.createObjectURL(f);$('imagePreview').classList.remove('hidden')}});
$('productForm').addEventListener('submit',async e=>{
 e.preventDefault();if(!isAdmin())return message('Admin login required.','error');
 const price=Number($('price').value),discount=Number($('discount_percent').value||0);if(price<0||discount<0||discount>100)return message('Enter valid price and discount.','error');
 let imageUrl=$('image_url').value.trim()||null;const file=$('image_file').files[0];
 $('saveBtn').disabled=true;
 try{
  if(file){const ext=(file.name.split('.').pop()||'jpg').replace(/[^a-z0-9]/gi,'').toLowerCase();const path=`${Date.now()}-${crypto.randomUUID()}.${ext}`;const {error:upErr}=await supabase.storage.from('product-images').upload(path,file,{upsert:false,contentType:file.type});if(upErr)throw new Error('Image upload failed: '+upErr.message);const {data}=supabase.storage.from('product-images').getPublicUrl(path);imageUrl=data.publicUrl}
  const payload={name:$('name').value.trim(),tamil_name:$('tamil_name').value.trim()||null,category:$('category').value.trim(),brand:$('brand').value.trim()||null,model:$('model').value.trim()||null,launch_date:$('launch_date').value||null,price,discount_percent:discount,description:$('description').value.trim()||null,features:$('features').value.trim()||null,specifications:$('specifications').value.trim()||null,warranty:$('warranty').value.trim()||null,image_url:imageUrl,discount_start:$('discount_start').value||null,discount_end:$('discount_end').value||null,is_active:$('is_active').value==='true',updated_at:new Date().toISOString()};
  if(payload.discount_start&&payload.discount_end&&payload.discount_end<payload.discount_start)throw new Error('Discount end date must be on or after start date.');
  const id=$('productId').value;const result=id?await supabase.from('products').update(payload).eq('id',id):await supabase.from('products').insert(payload);if(result.error)throw result.error;
  message(id?'Product updated successfully.':'Product added successfully.');resetForm();await loadProducts();
 }catch(err){message(err.message||'Could not save product.','error')}finally{$('saveBtn').disabled=false}
});
$('loginToggle').onclick=()=>$('loginPanel').classList.toggle('hidden');$('cancelLogin').onclick=()=>$('loginPanel').classList.add('hidden');
$('loginForm').addEventListener('submit',async e=>{e.preventDefault();const {data,error}=await supabase.auth.signInWithPassword({email:$('email').value,password:$('password').value});if(error)return message('Login failed: '+error.message,'error');if(data.user.id!==ADMIN_UID){await supabase.auth.signOut();return message('This account is not the configured store admin.','error')}session=data.session;$('loginPanel').classList.add('hidden');$('loginToggle').classList.add('hidden');message('Admin signed in.');await loadProducts()});
$('logoutBtn').onclick=async()=>{await supabase.auth.signOut();session=null;$('adminPanel').classList.add('hidden');$('loginToggle').classList.remove('hidden');resetForm();await loadProducts()};
$('resetBtn').onclick=resetForm;$('search').oninput=renderProducts;$('categoryFilter').onchange=renderProducts;$('cartBtn').onclick=showCart;$('backFromCart').onclick=showHome;
supabase.auth.onAuthStateChange((_event,s)=>{session=s;if(!isAdmin()){$('adminPanel').classList.add('hidden');$('loginToggle').classList.remove('hidden')}else $('loginToggle').classList.add('hidden');loadProducts()});
const {data:{session:existing}}=await supabase.auth.getSession();session=existing;if(isAdmin())$('loginToggle').classList.add('hidden');await loadProducts();
const productId=new URLSearchParams(location.search).get('product');if(productId)showDetails(productId);
window.addEventListener('popstate',()=>{const id=new URLSearchParams(location.search).get('product');if(id)showDetails(id);else showHome()});
</script>
</body>
</html>
