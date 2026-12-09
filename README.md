
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saravana Super Store</title>

<style>
:root{
  --ink:#17211b;
  --muted:#68736c;
  --green:#176b43;
  --green2:#e8f4ec;
  --line:#e3e9e4;
  --bg:#f6f8f6;
  --white:#fff;
  --red:#b42318;
}
*{box-sizing:border-box}
body{
  margin:0;
  background:var(--bg);
  color:var(--ink);
  font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,sans-serif;
}
header{
  background:#123d2a;
  color:white;
  padding:18px max(18px,calc((100% - 1180px)/2));
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:16px;
  flex-wrap:wrap;
}
header h1{font-size:21px;margin:0}
header p{margin:3px 0 0;color:#d7e9dc;font-size:13px}
main{max-width:1180px;margin:24px auto;padding:0 16px}
.toolbar,.panel,.product{
  background:var(--white);
  border:1px solid var(--line);
  border-radius:16px;
}
.toolbar{
  padding:16px;
  display:flex;
  gap:10px;
  align-items:center;
  flex-wrap:wrap;
  margin-bottom:18px;
}
input,select,textarea{
  font:inherit;
  padding:11px 12px;
  border:1px solid #ccd6ce;
  border-radius:9px;
  background:white;
  color:var(--ink);
  width:100%;
}
input:focus,select:focus,textarea:focus{
  outline:2px solid #9ac9aa;
  border-color:var(--green);
}
.toolbar input{flex:1;min-width:180px}
.toolbar select{width:auto;min-width:150px}
button{
  font:600 14px system-ui;
  border:0;
  border-radius:9px;
  padding:11px 15px;
  cursor:pointer;
  background:var(--green);
  color:white;
}
button.secondary{
  background:#edf3ef;
  color:#214d35;
  border:1px solid #d7e4da;
}
button.danger{
  background:#fff0ef;
  color:var(--red);
  border:1px solid #f3cfcc;
}
button:disabled{opacity:.55;cursor:not-allowed}
.status{
  padding:10px 13px;
  border-radius:9px;
  margin:0 0 16px;
  display:none;
}
.status.show{display:block}
.status.error{background:#fff0ef;color:#9d2018}
.status.ok{background:#e8f4ec;color:#176b43}
.panel{padding:18px;margin-bottom:18px}
.panel h2{font-size:18px;margin:0 0 12px}
.hidden{display:none!important}
.stats{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin-bottom:16px;
}
.stat{
  background:var(--green2);
  padding:10px 14px;
  border-radius:10px;
  font-size:13px;
}
.stat strong{font-size:18px;display:block}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(210px,1fr));
  gap:16px;
}
.product{
  overflow:hidden;
}
.product img{
  width:100%;
  height:180px;
  object-fit:cover;
  background:#edf2ee;
}
.product .body{padding:13px}
.product h3{margin:0 0 4px;font-size:16px}
.sub{color:var(--muted);font-size:13px}
.price{font-weight:750;font-size:18px;margin:8px 0 2px}
.old{
  color:#7a847d;
  text-decoration:line-through;
  font-size:13px;
  margin-left:7px;
}
.tag{
  display:inline-block;
  background:#fff1d9;
  color:#875500;
  border-radius:20px;
  padding:3px 8px;
  font-size:12px;
}
.actions{
  display:flex;
  gap:7px;
  margin-top:12px;
  flex-wrap:wrap;
}
.actions button{flex:1;padding:9px}
.formgrid{
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:12px;
}
.field label{
  font-size:13px;
  font-weight:650;
  display:block;
  margin:0 0 5px;
}
.field.full{grid-column:1/-1}
.form-actions{
  display:flex;
  gap:8px;
  flex-wrap:wrap;
  margin-top:14px;
}
.note{font-size:13px;color:var(--muted)}
.detail-panel{margin-top:18px}
.detail-header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:18px;
}
.detail-image{
  width:100%;
  max-height:350px;
  object-fit:contain;
  border-radius:12px;
  background:#edf2ee;
  margin-bottom:14px;
}
.detail-block{
  background:#f6f8f6;
  border:1px solid #e3e9e4;
  border-radius:12px;
  padding:15px;
  margin:12px 0;
}
.detail-block h3{
  margin:0 0 10px;
  color:#176b43;
}
.detail-block p{
  margin:6px 0;
  white-space:pre-wrap;
  overflow-wrap:anywhere;
}
.detail-label{font-weight:700}
.detail-price{
  font-size:22px;
  font-weight:800;
  color:#176b43;
}
footer{
  text-align:center;
  color:var(--muted);
  font-size:12px;
  padding:26px;
}
@media(max-width:600px){
  .formgrid{grid-template-columns:1fr}
  .field.full{grid-column:auto}
  main{margin:14px auto}
  .toolbar select{flex:1}
}
</style>
</head>

<body>

<header>
  <div>
    <h1>சரவணா சூப்பர் ஸ்டோர்</h1>
    <p>Saravana Super Store · Products & Offers</p>
  </div>
  <button id="loginToggle" class="secondary">Admin Login</button>
</header>

<main>

<div id="status" class="status" role="status"></div>

<!-- ADMIN LOGIN -->
<section id="loginPanel" class="panel hidden">
  <h2>Admin Login</h2>

  <form id="loginForm" class="formgrid">
    <div class="field">
      <label for="email">Admin email</label>
      <input id="email" type="email" autocomplete="username" required>
    </div>

    <div class="field">
      <label for="password">Password</label>
      <input id="password" type="password" autocomplete="current-password" required>
    </div>

    <div class="field full form-actions">
      <button type="submit">Sign in</button>
      <button type="button" class="secondary" id="cancelLogin">Cancel</button>
    </div>
  </form>

  <p class="note">Sign in with your authorized Supabase admin account.</p>
</section>

<!-- ADMIN PANEL -->
<section id="adminPanel" class="panel hidden">

  <div style="display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap">
    <h2 style="margin:0">Admin Product Management</h2>
    <button id="logoutBtn" class="secondary">Logout</button>
  </div>

  <div class="stats">
    <div class="stat">Products<strong id="totalCount">0</strong></div>
    <div class="stat">Active<strong id="activeCount">0</strong></div>
    <div class="stat">On discount<strong id="discountCount">0</strong></div>
  </div>

  <h3 id="formTitle">Add a product</h3>

  <form id="productForm">

    <input type="hidden" id="productId">

    <div class="formgrid">

      <div class="field">
        <label for="name">Product name (English) *</label>
        <input id="name" required maxlength="180">
      </div>

      <div class="field">
        <label for="tamil_name">Product name (Tamil)</label>
        <input id="tamil_name" maxlength="180">
      </div>

      <div class="field">
        <label for="category">Category / Product section *</label>
        <input id="category" required maxlength="100"
          placeholder="e.g. Electronics, Groceries">
      </div>

      <div class="field">
        <label for="brand">Brand name</label>
        <input id="brand" maxlength="120">
      </div>

      <div class="field">
        <label for="model">Model</label>
        <input id="model" maxlength="120">
      </div>

      <div class="field">
        <label for="price">Price (₹) *</label>
        <input id="price" type="number" min="0" step="0.01" required>
      </div>

      <div class="field full">
        <label for="description">Product Description</label>
        <textarea id="description" rows="3"
          placeholder="Enter product description"></textarea>
      </div>

      <div class="field full">
        <label for="features">Product Features</label>
        <textarea id="features" rows="4"
          placeholder="Enter product features"></textarea>
      </div>

      <div class="field full">
        <label for="specifications">Product Specifications</label>
        <textarea id="specifications" rows="5"
          placeholder="Enter RAM, storage, size, material, etc."></textarea>
      </div>

      <div class="field">
        <label for="warranty">Warranty</label>
        <input id="warranty" type="text"
          placeholder="e.g. 1 Year">
      </div>

      <div class="field">
        <label for="launch_date">Launch Date</label>
        <input id="launch_date" type="date">
      </div>

      <div class="field full">
        <label for="image_url">Product image URL</label>
        <input id="image_url" type="url"
          placeholder="https://...">
      </div>

      <div class="field">
        <label for="discount_percent">Discount (%)</label>
        <input id="discount_percent" type="number"
          min="0" max="100" step="0.01" value="0">
      </div>

      <div class="field">
        <label for="is_active">Product status</label>
        <select id="is_active">
          <option value="true">Active</option>
          <option value="false">Inactive</option>
        </select>
      </div>

      <div class="field">
        <label for="discount_start">Discount start date</label>
        <input id="discount_start" type="date">
      </div>

      <div class="field">
        <label for="discount_end">Discount end date</label>
        <input id="discount_end" type="date">
      </div>

    </div>

    <div class="form-actions">
      <button type="submit" id="saveBtn">Save product</button>
      <button type="button" id="resetBtn" class="secondary">Clear form</button>
    </div>

    <p class="note">
      Product information is saved directly to your Supabase products table.
      Product images are entered using image URLs.
    </p>

  </form>
</section>

<!-- SEARCH AND CATEGORY -->
<section id="productToolbar" class="toolbar">
  <input id="search" type="search" placeholder="Search products...">

  <select id="categoryFilter">
    <option value="">All categories</option>
  </select>

  <span id="resultCount" class="note"></span>
</section>

<!-- PRODUCT DETAILS -->
<section id="detailPanel" class="panel detail-panel hidden"
  aria-live="polite"></section>

<!-- PRODUCT GRID -->
<section id="productGrid" class="grid" aria-live="polite"></section>

<p id="emptyState" class="note hidden">No products found.</p>

</main>

<footer>
  Saravana Super Store · Product information powered by Supabase.
</footer>

<script type="module">

import {
  createClient
} from 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';

/* =====================================
   SUPABASE CONFIGURATION
===================================== */

const SUPABASE_URL =
  'https://fygdfvndkptmlwlreyay.supabase.co';

const SUPABASE_PUBLISHABLE_KEY =
  'sb_publishable_OpjRy1pWKD7OUYzQ_P9ESA_tjeI-Glp';

const ADMIN_UID =
  '2f26cb6f-e5c9-491b-b40f-26fe1dea2a40';

const supabase = createClient(
  SUPABASE_URL,
  SUPABASE_PUBLISHABLE_KEY
);

/* =====================================
   GLOBAL VARIABLES
===================================== */

const $ = id => document.getElementById(id);

let session = null;
let allProducts = [];
let loadingProducts = false;

/* =====================================
   MESSAGE
===================================== */

function message(text, type='ok') {
  const el = $('status');

  el.textContent = text;
  el.className = `status show ${type}`;

  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  });
}

function clearMessage() {
  $('status').className = 'status';
}

/* =====================================
   ADMIN AUTHENTICATION
===================================== */

function isAdmin() {
  return !!session?.user &&
    session.user.id === ADMIN_UID;
}

/* =====================================
   SECURITY / FORMATTING HELPERS
===================================== */

function escapeHtml(value) {
  return String(value ?? '').replace(
    /[&<>"']/g,
    c => ({
      '&':'&amp;',
      '<':'&lt;',
      '>':'&gt;',
      '"':'&quot;',
      "'":'&#39;'
    }[c])
  );
}

function escapeAttr(value) {
  return escapeHtml(value);
}

function safeImage(url) {
  try {
    const u = new URL(url);

    return ['https:','http:'].includes(u.protocol)
      ? u.href
      : '';

  } catch {
    return '';
  }
}

function money(value) {
  return new Intl.NumberFormat('en-IN', {
    style:'currency',
    currency:'INR',
    maximumFractionDigits:2
  }).format(Number(value || 0));
}

/* =====================================
   DISCOUNT CALCULATION
===================================== */

function activeDiscount(p) {

  const today = new Date()
    .toISOString()
    .slice(0,10);

  const start =
    !p.discount_start ||
    p.discount_start <= today;

  const end =
    !p.discount_end ||
    p.discount_end >= today;

  return Number(p.discount_percent || 0) > 0 &&
    start && end;
}

function finalPrice(p) {

  const price = Number(p.price || 0);

  if (!activeDiscount(p)) {
    return price;
  }

  return price *
    (1 - Number(p.discount_percent) / 100);
}

/* =====================================
   LOAD PRODUCTS FROM SUPABASE
===================================== */

async function loadProducts() {

  if (loadingProducts) return;

  loadingProducts = true;
  clearMessage();

  try {

    let query = supabase
      .from('products')
      .select('*')
      .order('name');

    if (!isAdmin()) {
      query = query.eq('is_active', true);
    }

    const { data, error } = await query;

    if (error) {
      message(
        `Could not load products: ${error.message}`,
        'error'
      );
      return;
    }

    allProducts = data || [];

    renderProducts();

    if (isAdmin()) {

      $('adminPanel').classList.remove('hidden');

      $('totalCount').textContent =
        allProducts.length;

      $('activeCount').textContent =
        allProducts.filter(p => p.is_active).length;

      $('discountCount').textContent =
        allProducts.filter(activeDiscount).length;
    }

  } catch (error) {

    message(
      `Unexpected error: ${error.message}`,
      'error'
    );

  } finally {

    loadingProducts = false;
  }
}

/* =====================================
   RENDER PRODUCT CARDS
===================================== */

function renderProducts() {

  const term = $('search').value
    .trim()
    .toLowerCase();

  const cat = $('categoryFilter').value;

  const filtered = allProducts.filter(p => {

    const hay = [
      p.name,
      p.tamil_name,
      p.category,
      p.brand,
      p.model
    ]
      .filter(Boolean)
      .join(' ')
      .toLowerCase();

    return (
      (!term || hay.includes(term)) &&
      (!cat || p.category === cat) &&
      (isAdmin() || p.is_active)
    );
  });

  const cats = [
    ...new Set(
      allProducts
        .map(p => p.category)
        .filter(Boolean)
    )
  ].sort();

  const oldCategory = $('categoryFilter').value;

  $('categoryFilter').innerHTML =
    '<option value="">All categories</option>' +
    cats.map(c =>
      `<option value="${escapeAttr(c)}">${escapeHtml(c)}</option>`
    ).join('');

  $('categoryFilter').value =
    cats.includes(oldCategory) ? oldCategory : '';

  $('resultCount').textContent =
    `${filtered.length} product(s)`;

  $('productGrid').innerHTML = filtered.map(p => {

    const discount = activeDiscount(p);

    const price = Number(p.price || 0);

    const final = finalPrice(p);

    const img = safeImage(p.image_url);

    return `
      <article class="product">

        ${
          img
          ? `
            <img
              src="${escapeAttr(img)}"
              alt="${escapeAttr(p.name)}"
              loading="lazy"
              onerror="this.style.display='none'"
            >
          `
          : `
            <div style="
              height:180px;
              display:grid;
              place-items:center;
              background:#edf2ee;
              color:#718077
            ">
              No image
            </div>
          `
        }

        <div class="body">

          <span class="tag">
            ${escapeHtml(p.category || 'Other')}
          </span>

          <h3>${escapeHtml(p.name || '')}</h3>

          ${
            p.tamil_name
            ? `<div>${escapeHtml(p.tamil_name)}</div>`
            : ''
          }

          <div class="sub">
            ${escapeHtml(
              [p.brand,p.model]
                .filter(Boolean)
                .join(' · ')
            )}
          </div>

          <div class="price">
            ${money(final)}

            ${
              discount
              ? `<span class="old">${money(price)}</span>`
              : ''
            }
          </div>

          ${
            discount
            ? `
              <span class="tag">
                ${Number(p.discount_percent)}% OFF
              </span>
            `
            : ''
          }

          ${
            p.description
            ? `
              <p class="sub">
                ${escapeHtml(p.description)}
              </p>
            `
            : ''
          }

          <div class="actions">

            <button
              type="button"
              data-view="${escapeAttr(p.id)}"
            >
              View Details
            </button>

          </div>

          ${
            isAdmin()
            ? `
              <div class="actions">
                <button
                  type="button"
                  class="secondary"
                  data-edit="${escapeAttr(p.id)}"
                >
                  Edit
                </button>

                <button
                  type="button"
                  class="danger"
                  data-delete="${escapeAttr(p.id)}"
                >
                  Delete
                </button>
              </div>
            `
            : ''
          }

        </div>
      </article>
    `;

  }).join('');

  $('emptyState').classList.toggle(
    'hidden',
    filtered.length !== 0
  );

  /* View Details */

  $('productGrid')
    .querySelectorAll('[data-view]')
    .forEach(button => {

      button.addEventListener('click', () => {
        openProduct(button.dataset.view);
      });

    });

  /* Edit */

  $('productGrid')
    .querySelectorAll('[data-edit]')
    .forEach(button => {

      button.addEventListener('click', () => {
        editProduct(button.dataset.edit);
      });

    });

  /* Delete */

  $('productGrid')
    .querySelectorAll('[data-delete]')
    .forEach(button => {

      button.addEventListener('click', () => {
        deleteProduct(button.dataset.delete);
      });

    });
}

/* =====================================
   SHOW PRODUCT GRID
===================================== */

function showProductGrid() {

  $('detailPanel').classList.add('hidden');

  $('productToolbar').classList.remove('hidden');

  $('productGrid').classList.remove('hidden');

  renderProducts();

}

/* =====================================
   OPEN PRODUCT DETAILS
===================================== */

async function openProduct(id) {

  clearMessage();

  const { data: p, error } = await supabase
    .from('products')
    .select('*')
    .eq('id', id)
    .single();

  if (error) {

    return message(
      `Could not load product details: ${error.message}`,
      'error'
    );

  }

  if (!p) {

    return message('Product not found.', 'error');

  }

  const img = safeImage(p.image_url);

  const price = Number(p.price || 0);

  const discount = activeDiscount(p);

  $('detailPanel').innerHTML = `

    <div class="detail-header">

      <h2>
        ${escapeHtml(p.name || 'Product Details')}
      </h2>

      <button
        type="button"
        class="secondary"
        id="backToProducts"
      >
        ← Back to Products
      </button>

    </div>

    ${
      img
      ? `
        <img
          class="detail-image"
          src="${escapeAttr(img)}"
          alt="${escapeAttr(p.name || 'Product')}"
          onerror="this.style.display='none'"
        >
      `
      : ''
    }

    <div class="detail-block">

      <h3>Product Information</h3>

      <p>
        <span class="detail-label">Product Name:</span>
        ${escapeHtml(p.name || 'Not specified')}
      </p>

      <p>
        <span class="detail-label">Tamil Name:</span>
        ${escapeHtml(p.tamil_name || 'Not specified')}
      </p>

      <p>
        <span class="detail-label">Brand:</span>
        ${escapeHtml(p.brand || 'Not specified')}
      </p>

      <p>
        <span class="detail-label">Model:</span>
        ${escapeHtml(p.model || 'Not specified')}
      </p>

      <p>
        <span class="detail-label">Category:</span>
        ${escapeHtml(p.category || 'Not specified')}
      </p>

      <p>
        <span class="detail-label">Warranty:</span>
        ${escapeHtml(p.warranty || 'Not added yet')}
      </p>

      <p>
        <span class="detail-label">Launch Date:</span>
        ${escapeHtml(p.launch_date || 'Not added yet')}
      </p>

    </div>

    <div class="detail-block">

      <h3>Price & Offers</h3>

      <p class="detail-price">
        ${money(finalPrice(p))}
      </p>

      ${
        discount
        ? `
          <p>
            <span class="detail-label">Original Price:</span>
            ${money(price)}
          </p>

          <p>
            <span class="detail-label">Discount:</span>
            ${Number(p.discount_percent)}% OFF
          </p>
        `
        : ''
      }

    </div>

    <div class="detail-block">

      <h3>Product Description</h3>

      <p>${escapeHtml(
        p.description || 'No description added yet.'
      )}</p>

    </div>

    <div class="detail-block">

      <h3>Product Features</h3>

      <p>${escapeHtml(
        p.features || 'No features added yet.'
      )}</p>

    </div>

    <div class="detail-block">

      <h3>Product Specifications</h3>

      <p>${escapeHtml(
        p.specifications || 'No specifications added yet.'
      )}</p>

    </div>

  `;

  $('productToolbar').classList.add('hidden');

  $('productGrid').classList.add('hidden');

  $('emptyState').classList.add('hidden');

  $('detailPanel').classList.remove('hidden');

  $('backToProducts').addEventListener(
    'click',
    showProductGrid
  );

  window.scrollTo({
    top:0,
    behavior:'smooth'
  });
}

/* =====================================
   RESET ADMIN FORM
===================================== */

function resetForm() {

  $('productForm').reset();

  $('productId').value = '';

  $('discount_percent').value = '0';

  $('is_active').value = 'true';

  $('formTitle').textContent = 'Add a product';

  $('saveBtn').textContent = 'Save product';

}

/* =====================================
   EDIT PRODUCT
===================================== */

function editProduct(id) {

  if (!isAdmin()) {
    return message('Admin login required.','error');
  }

  const p = allProducts.find(
    x => String(x.id) === String(id)
  );

  if (!p) return;

  $('productId').value = p.id;

  const fields = [
    'name',
    'tamil_name',
    'category',
    'brand',
    'model',
    'price',
    'description',
    'features',
    'specifications',
    'warranty',
    'launch_date',
    'image_url',
    'discount_percent',
    'discount_start',
    'discount_end'
  ];

  for (const key of fields) {
    $(key).value = p[key] ?? '';
  }

  $('is_active').value = String(!!p.is_active);

  $('formTitle').textContent = 'Edit product';

  $('saveBtn').textContent = 'Update product';

  $('adminPanel').scrollIntoView({
    behavior:'smooth'
  });

}

/* =====================================
   DELETE PRODUCT
===================================== */

async function deleteProduct(id) {

  if (!isAdmin()) {
    return message('Admin login required.','error');
  }

  const p = allProducts.find(
    x => String(x.id) === String(id)
  );

  if (!p || !confirm(
    `Delete "${p.name}"? This cannot be undone.`
  )) return;

  const { error } = await supabase
    .from('products')
    .delete()
    .eq('id',id);

  if (error) {

    return message(
      `Delete failed: ${error.message}`,
      'error'
    );

  }

  message('Product deleted successfully.');

  await loadProducts();

}

/* =====================================
   SAVE / UPDATE PRODUCT
===================================== */

$('productForm').addEventListener(
  'submit',
  async e => {

    e.preventDefault();

    if (!isAdmin()) {
      return message('Admin login required.','error');
    }

    const price = Number($('price').value);

    const discount = Number(
      $('discount_percent').value || 0
    );

    if (
      !Number.isFinite(price) ||
      price < 0 ||
      !Number.isFinite(discount) ||
      discount < 0 ||
      discount > 100
    ) {

      return message(
        'Enter a valid price and discount from 0 to 100.',
        'error'
      );

    }

    const payload = {

      name: $('name').value.trim(),

      tamil_name:
        $('tamil_name').value.trim() || null,

      category:
        $('category').value.trim(),

      brand:
        $('brand').value.trim() || null,

      model:
        $('model').value.trim() || null,

      description:
        $('description').value.trim() || null,

      /* Product detail fields */

      features:
        $('features').value.trim() || null,

      specifications:
        $('specifications').value.trim() || null,

      warranty:
        $('warranty').value.trim() || null,

      launch_date:
        $('launch_date').value || null,

      price,

      image_url:
        $('image_url').value.trim() || null,

      discount_percent: discount,

      discount_start:
        $('discount_start').value || null,

      discount_end:
        $('discount_end').value || null,

      is_active:
        $('is_active').value === 'true',

      updated_at:
        new Date().toISOString()

    };

    if (
      payload.discount_start &&
      payload.discount_end &&
      payload.discount_end < payload.discount_start
    ) {

      return message(
        'Discount end date must be on or after the start date.',
        'error'
      );

    }

    if (!payload.name || !payload.category) {

      return message(
        'Product name and category are required.',
        'error'
      );

    }

    $('saveBtn').disabled = true;

    const id = $('productId').value;

    let result;

    try {

      if (id) {

        result = await supabase
          .from('products')
          .update(payload)
          .eq('id',id)
          .select();

      } else {

        result = await supabase
          .from('products')
          .insert(payload)
          .select();

      }

    } catch (error) {

      $('saveBtn').disabled = false;

      return message(
        `Save failed: ${error.message}`,
        'error'
      );

    }

    $('saveBtn').disabled = false;

    if (result.error) {

      return message(
        `Save failed: ${result.error.message}`,
        'error'
      );

    }

    if (!result.data || result.data.length === 0) {

      return message(
        'No product was returned. Check your Supabase database permissions.',
        'error'
      );

    }

    message(
      id
        ? 'Product updated successfully.'
        : 'Product added successfully.'
    );

    resetForm();

    await loadProducts();

  }
);

/* =====================================
   LOGIN PANEL
===================================== */

$('loginToggle').addEventListener(
  'click',
  () => {

    $('loginPanel').classList.toggle('hidden');

  }
);

$('cancelLogin').addEventListener(
  'click',
  () => {

    $('loginPanel').classList.add('hidden');

  }
);

/* =====================================
   ADMIN SIGN IN
===================================== */

$('loginForm').addEventListener(
  'submit',
  async e => {

    e.preventDefault();

    const { data, error } =
      await supabase.auth.signInWithPassword({

        email: $('email').value,

        password: $('password').value

      });

    if (error) {

      return message(
        `Login failed: ${error.message}`,
        'error'
      );

    }

    if (data.user.id !== ADMIN_UID) {

      await supabase.auth.signOut();

      return message(
        'This account is not the configured store admin.',
        'error'
      );

    }

    session = data.session;

    $('loginPanel').classList.add('hidden');

    $('loginToggle').classList.add('hidden');

    message('Admin signed in successfully.');

    await loadProducts();

  }
);

/* =====================================
   ADMIN LOGOUT
===================================== */

$('logoutBtn').addEventListener(
  'click',
  async () => {

    await supabase.auth.signOut();

    session = null;

    $('adminPanel').classList.add('hidden');

    $('loginToggle').classList.remove('hidden');

    resetForm();

    showProductGrid();

    message('Logged out successfully.');

    await loadProducts();

  }
);

/* =====================================
   OTHER EVENTS
===================================== */

$('resetBtn').addEventListener(
  'click',
  resetForm
);

$('search').addEventListener(
  'input',
  () => {
    if (!$('detailPanel').classList.contains('hidden')) {
      showProductGrid();
    } else {
      renderProducts();
    }
  }
);

$('categoryFilter').addEventListener(
  'change',
  () => {
    if (!$('detailPanel').classList.contains('hidden')) {
      showProductGrid();
    } else {
      renderProducts();
    }
  }
);

/* =====================================
   AUTH SESSION INITIALIZATION
===================================== */

supabase.auth.onAuthStateChange(
  (_event, newSession) => {

    session = newSession;

    if (!isAdmin()) {

      $('adminPanel').classList.add('hidden');

      $('loginToggle').classList.remove('hidden');

      resetForm();

    } else {

      $('loginToggle').classList.add('hidden');

      $('adminPanel').classList.remove('hidden');

    }

    loadProducts();

  }
);

/* =====================================
   INITIAL WEBSITE LOAD
===================================== */

const {
  data: { session: existingSession },
  error: sessionError
} = await supabase.auth.getSession();

if (sessionError) {

  message(
    `Session error: ${sessionError.message}`,
    'error'
  );

}

session = existingSession;

if (isAdmin()) {

  $('loginToggle').classList.add('hidden');

  $('adminPanel').classList.remove('hidden');

}

await loadProducts();

</script>

</body>
</html>
