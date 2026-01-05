# GUIX-website
#!/usr/bin/env bash
set -e

# Pastikan zip terpasang (Debian/Ubuntu)
if ! command -v zip >/dev/null 2>&1; then
  echo "Perhatian: 'zip' tidak ditemukan. Install dulu (contoh: sudo apt install zip) atau gunakan sistem lain."
fi

WORKDIR="guix-website-dist"
rm -rf "$WORKDIR"
mkdir -p "$WORKDIR/images"
cd "$WORKDIR"

cat > index.html <<'EOF'
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>GUIX EVERYWHERE</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <div class="brand">
        <img src="images/logo.svg" alt="GUIX EVERYWHERE logo" class="logo">
        <h1 class="visually-hidden">GUIX EVERYWHERE</h1>
      </div>
      <nav>
        <ul class="nav">
          <li><a href="#home">Beranda</a></li>
          <li><a href="#products">Koleksi</a></li>
          <li><a href="#about">Tentang</a></li>
          <li><a href="#contact">Kontak</a></li>
        </ul>
      </nav>
      <button id="cart-btn" class="cart-btn">Keranjang (<span id="cart-count">0</span>)</button>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="container">
        <h2>GUIX EVERYWHERE</h2>
        <p class="lead">Brand lokal — desain minimalis. Belanja koleksi kami sekarang.</p>
        <a href="#products" class="btn">Lihat Koleksi</a>
      </div>
    </section>

    <section id="products" class="container products-section">
      <h3>Koleksi</h3>
      <div id="products-grid" class="products-grid">
        <!-- Products rendered here -->
      </div>
    </section>

    <section id="about" class="container about">
      <h3>Tentang GUIX EVERYWHERE</h3>
      <p>GUIX EVERYWHERE adalah brand pakaian lokal dengan estetika minimalis hitam-putih. Produk dibuat dengan perhatian pada kualitas dan desain yang clean.</p>
    </section>

    <section id="contact" class="container contact">
      <h3>Kontak</h3>
      <p>Untuk pertanyaan dan pesanan, gunakan formulir checkout atau kirim email ke: <a href="mailto:orders@guix-everywhere.example">orders@guix-everywhere.example</a>.</p>
    </section>
  </main>

  <!-- Cart/Checkout Modal -->
  <div id="cart-modal" class="cart-modal" aria-hidden="true">
    <div class="cart-panel">
      <button id="close-cart" class="close-btn">×</button>
      <h4>Keranjang Anda</h4>
      <div id="cart-items"></div>
      <div class="cart-summary">
        <p>Total: <strong id="cart-total">Rp0</strong></p>
      </div>

      <form id="checkout-form">
        <h5>Form Pemesanan (Bank Transfer)</h5>
        <label>Nama lengkap<br><input name="name" required></label>
        <label>Email<br><input name="email" type="email" required></label>
        <label>No. WhatsApp<br><input name="phone" required></label>
        <label>Alamat<br><textarea name="address" rows="2" required></textarea></label>

        <div class="bank-instructions">
          <p>Instruksi pembayaran: transfer ke rekening berikut setelah melakukan konfirmasi pesanan.</p>
          <p><strong>Bank:</strong> <span id="bank-name">[Isi nama bank]</span></p>
          <p><strong>Nomor:</strong> <span id="bank-account">[Isi nomor rekening]</span></p>
          <p><strong>Atas nama:</strong> <span id="bank-owner">[Isi nama pemilik rekening]</span></p>
        </div>

        <button type="submit" class="btn">Kirim Pesanan</button>
      </form>

      <div id="order-result" class="order-result" hidden>
        <h5>Terima kasih — Pesanan Anda diterima</h5>
        <p id="order-summary"></p>
        <p>Kami akan mengirim konfirmasi melalui email/WhatsApp.</p>
      </div>
    </div>
  </div>

  <footer class="site-footer">
    <div class="container">
      <p>© GUIX EVERYWHERE</p>
    </div>
  </footer>

  <script src="scripts.js"></script>
</body>
</html>
EOF

cat > styles.css <<'EOF'
:root{
  --bg:#000;
  --fg:#fff;
  --muted:#bbb;
  --accent:#000;
}
*{box-sizing:border-box}
html,body{height:100%;margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;color:var(--fg);background:var(--bg)}
.container{max-width:1000px;margin:0 auto;padding:1rem}
.site-header{border-bottom:1px solid rgba(255,255,255,0.06)}
.site-header .container{display:flex;align-items:center;gap:1rem}
.brand{display:flex;align-items:center;gap:0.75rem}
.logo{height:44px}
.nav{list-style:none;margin:0;padding:0;display:flex;gap:1rem}
.nav a{color:var(--fg);text-decoration:none}
.cart-btn{background:transparent;border:1px solid rgba(255,255,255,0.08);color:var(--fg);padding:.5rem .75rem;border-radius:6px}
.hero{padding:3rem 0;text-align:center}
.hero .lead{color:var(--muted)}
.btn{display:inline-block;background:var(--fg);color:var(--bg);padding:.6rem 1rem;border-radius:6px;text-decoration:none}
.products-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:1rem;margin-top:1rem}
.card{background:#111;padding:1rem;border-radius:8px}
.card img{width:100%;height:220px;object-fit:cover;border-radius:6px}
.card h4{margin:.5rem 0}
.price{font-weight:700}
.card .actions{display:flex;justify-content:space-between;align-items:center;margin-top:.5rem}
.cart-modal{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;padding:1rem}
.cart-modal[aria-hidden="false"]{display:flex}
.cart-panel{background:var(--bg);border:1px solid rgba(255,255,255,0.06);padding:1rem;border-radius:8px;max-width:720px;width:100%;}
.close-btn{background:transparent;border:0;color:var(--fg);font-size:1.5rem;float:right}
.cart-items-list{margin:0;padding:0;list-style:none}
.cart-item{display:flex;gap:.75rem;align-items:center;border-bottom:1px solid rgba(255,255,255,0.04);padding:.5rem 0}
.cart-item img{width:60px;height:60px;object-fit:cover;border-radius:6px}
.site-footer{border-top:1px solid rgba(255,255,255,0.04);padding:1rem;text-align:center;color:var(--muted)}
.visually-hidden{position:absolute!important;height:1px;width:1px;overflow:hidden;clip:rect(1px,1px,1px,1px);white-space:nowrap}
@media(max-width:600px){.nav{display:none}}
EOF

cat > scripts.js <<'EOF'
const PRODUCTS_URL = 'products.json'
let products = []
let cart = JSON.parse(localStorage.getItem('guix_cart')||'[]')

function fmtIDR(v){return 'Rp' + v.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.')}

async function loadProducts(){
  try{
    const res = await fetch(PRODUCTS_URL)
    products = await res.json()
    renderProducts()
    updateCartCount()
  }catch(e){
    console.error('Gagal memuat products.json', e)
  }
}

function renderProducts(){
  const grid = document.getElementById('products-grid')
  grid.innerHTML = ''
  products.forEach(p=>{
    const el = document.createElement('article')
    el.className='card'
    el.innerHTML = `
      <img src="${p.image}" alt="${p.name}">
      <h4>${p.name}</h4>
      <p class="muted">${p.description}</p>
      <div class="actions">
        <div class="price">${fmtIDR(p.price)}</div>
        <button class="btn add-btn" data-id="${p.id}">Tambah</button>
      </div>
    `
    grid.appendChild(el)
  })
  document.querySelectorAll('.add-btn').forEach(b=>b.addEventListener('click',e=>{
    addToCart(e.target.dataset.id)
  }))
}

function saveCart(){
  localStorage.setItem('guix_cart',JSON.stringify(cart))
}

function addToCart(id){
  const p = products.find(x=>x.id==id)
  if(!p) return
  const found = cart.find(i=>i.id==id)
  if(found) found.qty += 1
  else cart.push({id:p.id,name:p.name,price:p.price,image:p.image,qty:1})
  saveCart()
  updateCartCount()
  alert('Produk ditambahkan ke keranjang')
}

function updateCartCount(){
  const count = cart.reduce((s,i)=>s+i.qty,0)
  document.getElementById('cart-count').textContent = count
}

function openCart(){
  document.getElementById('cart-modal').setAttribute('aria-hidden','false')
  renderCart()
}
function closeCart(){
  document.getElementById('cart-modal').setAttribute('aria-hidden','true')
}

function renderCart(){
  const container = document.getElementById('cart-items')
  container.innerHTML = ''
  if(cart.length===0){
    container.innerHTML = '<p>Keranjang kosong</p>'
    document.getElementById('cart-total').textContent = 'Rp0'
    return
  }
  const ul = document.createElement('div')
  cart.forEach(item=>{
    const it = document.createElement('div')
    it.className='cart-item'
    it.innerHTML = `
      <img src="${item.image}" alt="${item.name}">
      <div class="cart-item-info">
        <div>${item.name}</div>
        <div>${fmtIDR(item.price)} x ${item.qty}</div>
      </div>
      <div class="cart-item-actions">
        <button class="btn small" data-id="${item.id}" data-action="dec">-</button>
        <button class="btn small" data-id="${item.id}" data-action="inc">+</button>
      </div>
    `
    ul.appendChild(it)
  })
  container.appendChild(ul)
  const total = cart.reduce((s,i)=>s+i.price*i.qty,0)
  document.getElementById('cart-total').textContent = fmtIDR(total)

  // set handlers
  container.querySelectorAll('button[data-action]').forEach(b=>b.addEventListener('click',e=>{
    const id = e.target.dataset.id
    const action = e.target.dataset.action
    const idx = cart.findIndex(x=>x.id==id)
    if(idx===-1) return
    if(action==='inc') cart[idx].qty++
    if(action==='dec'){
      cart[idx].qty--
      if(cart[idx].qty<=0) cart.splice(idx,1)
    }
    saveCart(); renderCart(); updateCartCount()
  }))
}

function handleCheckoutSubmit(e){
  e.preventDefault()
  const form = e.target
  if(cart.length===0){alert('Keranjang kosong');return}
  const data = new FormData(form)
  const customer = {
    name: data.get('name'),
    email: data.get('email'),
    phone: data.get('phone'),
    address: data.get('address')
  }
  const total = cart.reduce((s,i)=>s+i.price*i.qty,0)
  const order = {
    id: 'ORD' + Date.now(),
    customer,
    items: cart,
    total
  }

  // show summary and provide instructions to transfer
  const summaryEl = document.getElementById('order-summary')
  summaryEl.innerHTML = `
    <strong>Order ID:</strong> ${order.id}<br>
    <strong>Nama:</strong> ${customer.name}<br>
    <strong>Total:</strong> ${fmtIDR(order.total)}<br>
    <strong>Items:</strong><br>
    ${order.items.map(it=>'- '+it.name+' x'+it.qty+' = '+fmtIDR(it.price*it.qty)).join('<br>')}
  `
  document.getElementById('order-result').hidden = false
  form.style.display = 'none'

  // prepare mailto for merchant (replace in README with real email)
  const merchantEmail = 'orders@guix-everywhere.example'
  const subject = encodeURIComponent('New order '+order.id)
  const body = encodeURIComponent(`Order ID: ${order.id}\nName: ${customer.name}\nPhone: ${customer.phone}\nEmail: ${customer.email}\nAddress: ${customer.address}\nTotal: ${fmtIDR(order.total)}\nItems:\n${order.items.map(it=>it.name+' x'+it.qty+' = '+fmtIDR(it.price*it.qty)).join('\n')}`)
  const mailto = `mailto:${merchantEmail}?subject=${subject}&body=${body}`

  const openMail = document.createElement('a')
  openMail.href = mailto
  openMail.textContent = 'Kirim konfirmasi lewat email'
  openMail.className = 'btn'
  document.getElementById('order-result').appendChild(openMail)

  // clear cart
  cart = []
  saveCart()
  updateCartCount()
}

// events
document.addEventListener('DOMContentLoaded',()=>{
  loadProducts()
  document.getElementById('cart-btn').addEventListener('click',openCart)
  document.getElementById('close-cart').addEventListener('click',closeCart)
  document.getElementById('checkout-form').addEventListener('submit',handleCheckoutSubmit)
})
EOF

cat > products.json <<'EOF'
[
  {"id":"p1","name":"GUIX Tee - Black","description":"Kaos minimalis, 100% katun.","price":150000,"image":"images/product1.svg"},
  {"id":"p2","name":"GUIX Hoodie - Black","description":"Hoodie hangat dengan potongan relaxed.","price":275000,"image":"images/product2.svg"},
  {"id":"p3","name":"GUIX Cap","description":"Topi hitam minimalis dengan logo.","price":85000,"image":"images/product3.svg"},
  {"id":"p4","name":"GUIX Longsleeve","description":"Longsleeve nyaman untuk daily wear.","price":180000,"image":"images/product4.svg"},
  {"id":"p5","name":"GUIX Tank Top","description":"Tank top ringan, nyaman dipadukan.","price":120000,"image":"images/product5.svg"},
  {"id":"p6","name":"GUIX Jacket","description":"Jaket ringan untuk cuaca dingin.","price":320000,"image":"images/product6.svg"}
]
EOF

cat > README.md <<'EOF'
# GUIX EVERYWHERE — Starter website

Situs statis sederhana untuk brand GUIX EVERYWHERE. Palet: hitam-putih, desain minimalis.

Files:
- `index.html` — Halaman utama, produk dirender dari `products.json`.
- `styles.css` — Styling minimal.
- `scripts.js` — Logika produk, keranjang (localStorage), dan form checkout (bank transfer manual).
- `products.json` — Contoh 6 produk.
- `images/` — Tempat upload `logo` dan foto produk (product1..product6).

Deploy ke GitHub Pages:
1. Pastikan semua file sudah ada di branch `main`.
2. Buka repository Settings -> Pages.
3. Pilih branch `main` dan folder `/ (root)`, lalu Save.
4. Situs akan tersedia di https://<your-username>.github.io/GUIX-website (atau di URL yang GitHub Pages berikan).

Ganti gambar dan data produk:
- Upload logo Anda ke `images/logo.svg` atau `images/logo.png` dan produk ke `images/product1.jpg` ... `product6.jpg`.
- Edit `products.json` untuk mengganti nama, deskripsi, harga, dan path gambar.

Bank transfer:
- Saat ini halaman checkout dibuat untuk pembayaran manual (bank transfer).
- Edit teks pada `index.html` (elemen dengan id `bank-name`, `bank-account`, `bank-owner`) untuk menambahkan detail rekening Anda.
- Setelah menerima pembayaran, konfirmasi manual ke pelanggan.

Catatan:
- Pengaturan email merchant pada `scripts.js` menggunakan `orders@guix-everywhere.example` sebagai placeholder. Ganti dengan email Anda.
EOF

cat > images/logo.svg <<'EOF'
<svg xmlns="http://www.w3.org/2000/svg" width="600" height="120" viewBox="0 0 600 120">
  <rect width="100%" height="100%" fill="#000" />
  <text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" fill="#fff" font-family="Arial, Helvetica, sans-serif" font-size="36">GUIX EVERYWHERE</text>
</svg>
EOF

for i in 1 2 3 4 5 6; do
  cat > images/product${i}.svg <<EOF
<svg xmlns="http://www.w3.org/2000/svg" width="800" height="800" viewBox="0 0 800 800">
  <rect width="100%" height="100%" fill="#111" />
  <text x="50%" y="50%" dominant-baseline="middle" text-anchor="middle" fill="#fff" font-family="Arial" font-size="28">Product ${i}</text>
</svg>
EOF
done

# create zip
cd ..
ZIPNAME="GUIX-website.zip"
rm -f "$ZIPNAME"
zip -r "$ZIPNAME" "$WORKDIR/index.html" "$WORKDIR/styles.css" "$WORKDIR/scripts.js" "$WORKDIR/products.json" "$WORKDIR/README.md" "$WORKDIR/images" >/dev/null
echo "Selesai. File dibuat: $ZIPNAME"
