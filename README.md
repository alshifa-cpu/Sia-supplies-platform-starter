<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>SIA Supplies – Premium E-Commerce</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
<style>
/* --- BODY & BACKGROUND --- */
body{
  margin:0;
  font-family:'Roboto', sans-serif;
  background: linear-gradient(135deg, #fffaf0, #e0f7fa, #ffe0b2);
  overflow-x:hidden;
  scroll-behavior:smooth;
  transition: background 0.5s;
}

/* Navbar */
.navbar{
  position:fixed;
  top:0;
  width:100%;
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:10px 20px;
  background:#0f766e;
  z-index:1000;
  box-shadow:0 2px 8px rgba(0,0,0,0.2);
  color:white;
}
.navbar #logo{font-weight:700;font-size:1.2rem;}
.navbar .categories button{margin:0 5px; transition:0.3s;}
.navbar .categories button:hover{background:#115e59;}
.navbar input[type=text]{padding:5px 8px;border-radius:8px;border:none;width:150px;}

/* Container */
.container{max-width:1100px;margin:100px auto 15px auto;padding:15px;}
h3{margin-top:20px; color:#0f766e;}
.products{display:grid; grid-template-columns:repeat(auto-fit,minmax(160px,1fr)); gap:15px; opacity:0; transform:translateY(30px); transition:0.8s;}
.products.show{opacity:1; transform:translateY(0);}
.card{
  background: linear-gradient(145deg, #ffffff, #f0f8ff);
  padding:12px;
  border-radius:15px;
  text-align:center;
  transition:0.3s;
  box-shadow:0 6px 15px rgba(0,0,0,0.15);
  position:relative;
  overflow:hidden;
}
.card:hover{transform:translateY(-7px) scale(1.03); box-shadow:0 12px 20px rgba(0,0,0,0.25);}
.card img{
  width:100px;
  height:100px;
  object-fit:contain;
  margin-bottom:8px;
  border-radius:12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
  transition: transform 0.3s, filter 0.3s;
}
.card img:hover{transform:scale(1.1);filter: brightness(1.1);}

/* Buttons */
button{
  background:#0f766e;
  color:white;
  border:none;
  padding:8px 12px;
  border-radius:10px;
  cursor:pointer;
  transition:0.3s;
}
button:hover{background:#115e59; transform: scale(1.05);}

/* CART, CHECKOUT, CHATBOT, ADMIN */
.cart,.checkout,.chatbot,.admin{
  background: linear-gradient(145deg, #ffffff, #f0f8ff);
  margin-top:20px;
  padding:15px;
  border-radius:15px;
  box-shadow:0 6px 15px rgba(0,0,0,0.1);
}
.cart-item{display:flex;justify-content:space-between;margin:6px 0;transition:0.3s;}
.cart-item:hover{background:#f1f5f9; border-radius:8px;}
.cart-item span{flex:1;}
input,select{width:100%;padding:8px;margin:5px 0;border-radius:10px;border:1px solid #cbd5e1;}
#chat{height:200px;overflow-y:auto;border:1px solid #ddd;padding:8px;border-radius:10px;margin-bottom:5px;}
.msg-user{color:#0f766e;font-weight:bold;margin-bottom:5px;}
.msg-bot{color:#334155;margin-bottom:5px;}
small{color:gray;display:block;margin-top:4px;}

/* FLOATING PRODUCT CONFETTI */
.splash{
  position:fixed;
  width:40px;
  height:40px;
  opacity:0.6;
  pointer-events:none;
  animation:float linear infinite;
}
@keyframes float{0%{transform:translateY(110vh) rotate(0deg);}100%{transform:translateY(-10vh) rotate(360deg);}}

/* FLOATING BUTTONS */
.floating-btn{
  position:fixed;
  bottom:20px;
  right:20px;
  background:#0f766e;
  color:white;
  padding:12px 16px;
  border-radius:50px;
  box-shadow:0 8px 18px rgba(0,0,0,0.35);
  cursor:pointer;
  z-index:1000;
  transition:0.3s;
}
.floating-btn:hover{background:#115e59; transform:scale(1.1);}
.floating-group{display:flex; flex-direction:column; align-items:flex-end; gap:10px;}

/* FADE-IN */
@keyframes fadeIn{0%{opacity:0;transform:translateY(30px);}100%{opacity:1;transform:translateY(0);}}
</style>
</head>
<body>

<!-- Navbar -->
<div class="navbar">
  <div id="logo">SIA Supplies</div>
  <div class="categories">
    <button onclick="filterCategory('All')">All</button>
    <button onclick="filterCategory('Dairy')">Dairy</button>
    <button onclick="filterCategory('Snacks')">Snacks</button>
    <button onclick="filterCategory('Drinks')">Drinks</button>
    <button onclick="filterCategory('Essentials')">Essentials</button>
  </div>
  <input type="text" id="searchInput" placeholder="Search..." onkeyup="searchProducts()">
</div>

<div class="container">
<h3>🛒 Products</h3>
<div class="products" id="products"></div>

<div class="cart">
<h3>🛒 Cart</h3>
<div id="cartItems"></div>
<b>Total: ₹<span id="total">0</span></b>
</div>

<div class="checkout">
<h3>📦 Checkout (Cash on Delivery)</h3>
<input id="name" placeholder="Full Name">
<input id="address" placeholder="Address">
<input id="phone" placeholder="Phone Number">
<button onclick="placeOrder()">Place Order</button>
<div id="orderMsg" style="margin-top:5px;color:green;"></div>
</div>

<div class="chatbot">
<h3>🤖 AI Chatbot</h3>
<select id="lang">
<option value="English">English</option>
<option value="Tamil">Tamil</option>
<option value="Hindi">Hindi</option>
</select>
<div id="chat"></div>
<input id="userInput" placeholder="Ask about SIA Supplies products...">
<button onclick="send()">Ask</button>
<small>Chatbot answers only product-related questions</small>
</div>

<div class="admin">
<h3>👨‍💼 Admin Orders</h3>
<div id="adminOrders"></div>
<button onclick="copyOrders()">Copy Orders</button>
<small>View and copy all placed orders</small>
</div>

<!-- Floating Buttons -->
<div class="floating-group">
  <div class="floating-btn" onclick="scrollToSection('cartItems')">🛒 Cart</div>
  <div class="floating-btn" onclick="scrollToSection('chat')">💬 Chatbot</div>
</div>

</div>

<script>
// --- FLOATING PRODUCT CONFETTI ---
const productIcons=[
  'https://cdn-icons-png.flaticon.com/512/151/151900.png', 
  'https://cdn-icons-png.flaticon.com/512/1046/1046784.png', 
  'https://cdn-icons-png.flaticon.com/512/890/890703.png'
];
for(let i=0;i<20;i++){
  const splash=document.createElement('div');
  splash.className='splash';
  splash.style.left=Math.random()*100+'vw';
  splash.style.animationDuration=(5+Math.random()*5)+'s';
  splash.style.backgroundImage=`url('${productIcons[Math.floor(Math.random()*productIcons.length)]}')`;
  splash.style.backgroundSize='contain';
  splash.style.backgroundRepeat='no-repeat';
  document.body.appendChild(splash);
}

// --- PRODUCTS ---
const products=[
{id:1,name:"Milk 1L",price:50,img:"https://images.unsplash.com/photo-1580910051073-36b5b0b5a7f2?auto=format&fit=crop&w=80&q=80",category:"Dairy"},
{id:2,name:"Curd 500g",price:40,img:"https://images.unsplash.com/photo-1618085492484-f3ef477f3f77?auto=format&fit=crop&w=80&q=80",category:"Dairy"},
{id:3,name:"Paneer 200g",price:90,img:"https://images.unsplash.com/photo-1617196037590-9d17fc56c1cb?auto=format&fit=crop&w=80&q=80",category:"Dairy"},
{id:4,name:"Chips Pack",price:30,img:"https://images.unsplash.com/photo-1591940086760-6c4b8e6440d0?auto=format&w=80&q=80",category:"Snacks"},
{id:5,name:"Juice Bottle",price:60,img:"https://images.unsplash.com/photo-1582719478185-2d0a2b2d08a0?auto=format&w=80&q=80",category:"Drinks"},
{id:6,name:"Sugar 1kg",price:45,img:"https://images.unsplash.com/photo-1599785209707-5c0725e2b14d?auto=format&w=80&q=80",category:"Essentials"},
{id:7,name:"Napkins Pack",price:25,img:"https://images.unsplash.com/photo-1585238342026-09edcb6d6d43?auto=format&w=80&q=80",category:"Essentials"},
{id:8,name:"Cooking Oil 1L",price:120,img:"https://images.unsplash.com/photo-1600628423461-8a9c02b3b28b?auto=format&w=80&q=80",category:"Essentials"},
{id:9,name:"Peanut Butter 200g",price:150,img:"https://images.unsplash.com/photo-1611846739367-2e3d0d84912d?auto=format&w=80&q=80",category:"Essentials"}
];

let cart=[];
let orders=[];
let filteredProducts = [...products];
const productDiv=document.getElementById("products");

function renderProducts(list){
  productDiv.innerHTML="";
  list.forEach((p,i)=>{
    productDiv.innerHTML+=`
    <div class="card" style="animation:fadeIn 0.6s ease forwards; animation-delay:${i*0.1}s; opacity:0;">
    <img src="${p.img}" alt="${p.name}">
    <b>${p.name}</b>
    <p>₹${p.price}</p>
    <button onclick="addToCart(${p.id})">Add to Cart</button>
    </div>`;
  });
  setTimeout(()=>{productDiv.classList.add("show");},100);
}

renderProducts(filteredProducts);

function filterCategory(cat){filteredProducts=(cat==="All")?[...products]:products.filter(p=>p.category===cat);renderProducts(filteredProducts);}
function searchProducts(){const val=document.getElementById("searchInput").value.toLowerCase(); renderProducts(filteredProducts.filter(p=>p.name.toLowerCase().includes(val)));}

// --- CART ---
function addToCart(id){const product=products.find(p=>p.id===id); const existing=cart.find(c=>c.id===id); if(existing){existing.qty++;}else{cart.push({...product,qty:1});} renderCart();}
function renderCart(){let total=0; const cartDiv=document.getElementById("cartItems"); cartDiv.innerHTML=""; cart.forEach(i=>{total+=i.price*i.qty; cartDiv.innerHTML+=`<div class="cart-item"><span>${i.name} x ${i.qty}</span><span>₹${i.price*i.qty}</span><button onclick="removeItem(${i.id})">❌</button></div>`;}); document.getElementById("total").innerText=total;}
function removeItem(id){cart=cart.filter(c=>c.id!==id); renderCart();}
function placeOrder(){const name=document.getElementById("name").value; const address=document.getElementById("address").value; const phone=document.getElementById("phone").value; if(!cart.length||!name||!address||!phone){alert("Fill all details and add products");return;} orders.push({name,address,phone,items:[...cart],total:cart.reduce((a,b)=>a+b.price*b.qty,0)}); document.getElementById("orderMsg").innerText="✅ Order placed! COD selected"; renderAdmin(); cart=[]; renderCart();}

// --- ADMIN ---
function renderAdmin(){const adminDiv=document.getElementById("adminOrders"); adminDiv.innerHTML=""; orders.forEach((o,i)=>{adminDiv.innerHTML+=`<div style="margin-bottom:8px; padding:5px; border:1px solid #cbd5e1; border-radius:8px;"><b>Order #${i+1}</b><br>Name: ${o.name}<br>Address: ${o.address}<br>Phone: ${o.phone}<br>Total: ₹${o.total}<br>Items: ${o.items.map(it=>it.name+' x'+it.qty).join(', ')}</div>`;});}
function copyOrders(){navigator.clipboard.writeText(JSON.stringify(orders,null,2));alert("Orders copied!");}

// --- CHATBOT ---
const API_KEY="PASTE_YOUR_OPENAI_API_KEY_HERE";
async function send(){
  const input=document.getElementById("userInput"); const chat=document.getElementById("chat"); const lang=document.getElementById("lang").value;
  if(!input.value) return;
  chat.innerHTML+=`<div class="msg-user">You: ${input.value}</div>`;
  const systemPrompt=`You are SIA Supplies assistant. Answer ONLY questions related to products in SIA Supplies. If question is irrelevant, say: "Sorry, I only answer about products in SIA Supplies." Reply in ${lang}. Products: Milk, Curd, Paneer, Chips, Juice, Sugar, Napkins, Cooking Oil, Peanut Butter.`;
  const res=await fetch("https://api.openai.com/v1/chat/completions",{method:"POST", headers:{"Content-Type":"application/json","Authorization":"Bearer "+API_KEY}, body:JSON.stringify({model:"gpt-4o-mini",messages:[{role:"system",content:systemPrompt},{role:"user",content:input.value}]})});
  const data=await res.json();
  const reply=data.choices[0].message.content;
  chat.innerHTML+=`<div class="msg-bot">Bot: ${reply}</div>`; chat.scrollTop=chat.scrollHeight; input.value="";
}

// --- FLOATING BUTTON SCROLL ---
function scrollToSection(id){const elem=document.getElementById(id); if(elem){elem.scrollIntoView({behavior:'smooth', block:'start'});}

}
</script>
</body>
</html>                    
