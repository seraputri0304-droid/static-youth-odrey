
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STATIC YOUTH ODREY | Alternative Streetwear</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#101010;color:#eee;font-family:Arial,sans-serif}
header{background:#090909;padding:22px 7%;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #333;position:sticky;top:0;z-index:10}
.logo{font-size:22px;font-weight:900;letter-spacing:3px;color:#e53935}
nav a{color:#ddd;text-decoration:none;margin-left:20px;font-size:13px}
.hero{min-height:470px;padding:90px 8%;display:flex;flex-direction:column;justify-content:center;background:linear-gradient(90deg,#080808 15%,#1119),url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?auto=format&fit=crop&w=1600&q=85') center/cover}
.hero small{color:#e53935;letter-spacing:5px;font-weight:bold}
.hero h1{font-size:clamp(42px,8vw,82px);font-weight:900;line-height:1;margin:20px 0;max-width:700px}
.hero p{color:#ccc;max-width:480px;line-height:1.7}
.btn{display:inline-block;background:#c62828;color:white;padding:13px 22px;text-decoration:none;font-weight:bold;margin-top:25px;border:0;cursor:pointer}
section{padding:65px 7%}
.section-title{font-size:30px;margin-bottom:12px;letter-spacing:2px}
.sub{color:#999;margin-bottom:30px;font-size:14px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:22px}
.product{background:#191919;border:1px solid #292929;padding:12px;transition:.2s}
.product:hover{transform:translateY(-5px);border-color:#a52a2a}
.product img{width:100%;height:270px;object-fit:cover;background:#222}
.product h3{font-size:16px;margin:14px 0 7px}
.price{color:#e53935;font-weight:bold}
.product button{width:100%;padding:11px;background:#292929;color:white;border:1px solid #555;margin-top:13px;cursor:pointer}
.product button:hover{background:#b71c1c}
#cart{background:#191919;border:1px solid #333;padding:22px;margin-top:25px}
.cart-row{display:flex;justify-content:space-between;gap:10px;padding:10px 0;border-bottom:1px solid #333;font-size:14px}
.cart-row button{background:none;color:#e55;border:0;cursor:pointer}
.total{font-size:20px;font-weight:bold;margin-top:18px}
.checkout{background:#16834b;color:white;border:0;padding:14px 20px;width:100%;margin-top:18px;font-weight:bold;cursor:pointer}
.about{background:#171717;line-height:1.9;color:#bbb}
.about strong{color:#eee}
.info-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:25px;margin-top:25px}
.info-card{background:#191919;padding:25px;border:1px solid #333;line-height:1.8}
.info-card h3{color:#e53935;margin-bottom:10px}
iframe{width:100%;aspect-ratio:16/9;border:0}
footer{text-align:center;background:#080808;padding:30px;color:#888;font-size:13px;line-height:2}
@media(max-width:600px){header{padding:18px 5%;flex-wrap:wrap;gap:12px}nav a{margin-left:10px;font-size:12px}.hero{padding:70px 7%}section{padding:50px 6%}}
</style>
</head>
<body>

<header>
  <div class="logo">STATIC YOUTH ODREY</div>
  <nav>
    <a href="#home">HOME</a>
    <a href="#products">PRODUCTS</a>
    <a href="#about">ABOUT</a>
    <a href="#contact">CONTACT</a>
  </nav>
</header>

<section class="hero" id="home">
  <small>ALTERNATIVE STREETWEAR</small>
  <h1>STAY DIFFERENT.<br>STAY STATIC.</h1>
  <p>Not made to fit in. Discover alternative streetwear inspired by punk culture, grunge aesthetics, underground music, and the raw energy of the streets.</p>
  <a href="#products" class="btn">EXPLORE COLLECTION</a>
</section>

<section id="products">
  <h2 class="section-title">LATEST COLLECTION</h2>
  <p class="sub">Find your style. Wear your attitude. No rules, no limits.</p>
  <div class="products" id="product-list"></div>

  <div id="cart">
    <h2>YOUR SHOPPING BAG</h2>
    <div id="cart-items">Your cart is currently empty.</div>
    <div class="total" id="total">Total: Rp0</div>
    <button class="checkout" onclick="checkout()">CHECKOUT VIA WHATSAPP</button>
  </div>
</section>

<section class="about" id="about">
  <h2 class="section-title">ABOUT STATIC YOUTH</h2>
  <p><strong>STATIC YOUTH ODREY</strong> is where alternative fashion meets underground culture. Inspired by punk attitude, grunge aesthetics, early 2000s streetwear, and the raw energy of alternative music, we bring together pieces that stand out from ordinary fashion.</p>
  <p>Discover graphic tees, oversized silhouettes, distressed details, dark-toned essentials, and statement pieces designed for those who appreciate individuality and unconventional style.</p>
  <p>Fashion is more than just what you wear. It's an attitude, a statement, and a reflection of who you are.</p>
  <p><strong>STAY DIFFERENT. STAY LOUD. STAY STATIC.</strong></p>
</section>

<section id="contact">
  <h2 class="section-title">CONTACT & LOCATION</h2>
  <div class="info-grid">
    <div class="info-card">
      <h3>STORE LOCATION</h3>
      <p>Perumahan Taman Heulang,<br>Air Mancur, Bogor Kota.</p>
      <a class="btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Perumahan+Taman+Heulang+Air+Mancur+Bogor">VIEW LOCATION</a>
    </div>
    <div class="info-card">
      <h3>GET IN TOUCH</h3>
      <p>Questions about our collection?</p>
      <a class="btn" target="_blank" href="https://wa.me/6289506172560">CONTACT WHATSAPP</a>
    </div>
  </div>
</section>

<section>
  <h2 class="section-title">CUSTOMER TESTIMONIAL</h2>
  <p class="sub">See what people have to say.</p>
  <iframe src="https://www.youtube.com/embed/CxsjV31IZdo" title="Customer testimonial" allowfullscreen></iframe>
</section>

<footer>
  <div class="logo">STATIC YOUTH ODREY</div>
  STAY DIFFERENT. STAY LOUD. STAY STATIC.<br>
  © 2026 STATIC YOUTH ODREY. ALL RIGHTS RESERVED.
</footer>

<script>
const products = [
 {name:"Distorted Graphic Tee",price:125000,img:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=700&q=85"},
 {name:"Oversized Street Tee",price:145000,img:"https://images.unsplash.com/photo-1503342217505-b0a15ec3261c?auto=format&fit=crop&w=700&q=85"},
 {name:"Grunge Layered Outfit",price:185000,img:"https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=700&q=85"},
 {name:"Vintage Denim Jacket",price:275000,img:"https://images.unsplash.com/photo-1551028719-00167b16eac5?auto=format&fit=crop&w=700&q=85"},
 {name:"Classic Dark Tee",price:110000,img:"https://images.unsplash.com/photo-1503341455253-b2e723bb3dbb?auto=format&fit=crop&w=700&q=85"},
 {name:"Urban Graphic Shirt",price:155000,img:"https://images.unsplash.com/photo-1576566588028-4147f3842f27?auto=format&fit=crop&w=700&q=85"},
 {name:"Alternative Streetwear",price:195000,img:"https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=700&q=85"},
 {name:"Everyday Oversized",price:135000,img:"https://images.unsplash.com/photo-1523381210434-271e8be1f52b?auto=format&fit=crop&w=700&q=85"},
 {name:"Punk Inspired Jacket",price:295000,img:"https://images.unsplash.com/photo-1543076447-215ad9ba6923?auto=format&fit=crop&w=700&q=85"},
 {name:"Essential Street Pants",price:225000,img:"https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=700&q=85"}
];

let cart = [];

function rupiah(n){
 return "Rp" + n.toLocaleString("id-ID");
}

function renderProducts(){
 document.getElementById("product-list").innerHTML = products.map((p,i)=>`
  <div class="product">
   <img src="${p.img}" alt="${p.name}" loading="lazy">
   <h3>${p.name}</h3>
   <div class="price">${rupiah(p.price)}</div>
   <button onclick="addToCart(${i})">ADD TO CART</button>
  </div>
 `).join("");
}

function addToCart(i){
 cart.push(products[i]);
 renderCart();
}

function removeItem(i){
 cart.splice(i,1);
 renderCart();
}

function renderCart(){
 const area=document.getElementById("cart-items");
 if(cart.length===0){
  area.innerHTML="Your cart is currently empty.";
 }else{
  area.innerHTML=cart.map((p,i)=>`
   <div class="cart-row">
    <span>${p.name}</span>
    <span>${rupiah(p.price)} <button onclick="removeItem(${i})">✕</button></span>
   </div>
  `).join("");
 }
 const total=cart.reduce((sum,p)=>sum+p.price,0);
 document.getElementById("total").textContent="Total: "+rupiah(total);
}

function checkout(){
 if(cart.length===0){
  alert("Your shopping bag is empty!");
  return;
 }
 const lines=cart.map(p=>"- "+p.name+" ("+rupiah(p.price)+")").join("%0A");
 const total=cart.reduce((sum,p)=>sum+p.price,0);
 const message="Hello STATIC YOUTH ODREY! I would like to order:%0A"+lines+"%0A%0ATotal: "+rupiah(total);
 window.open("https://wa.me/6289506172560?text="+message,"_blank");
}

renderProducts();
renderCart();
</script>
</body>
</html>
