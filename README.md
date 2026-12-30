<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Northeast To World - Animated 3D</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
<style>
*{font-family:'Inter',sans-serif}
h1,h2,h3{font-family:'Playfair Display',serif}
body{background:#0B3D2E;color:#F7F1DE;overflow-x:hidden}
.gold{background:#C9A227;color:#0B3D2E}
#webgl{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;pointer-events:none;opacity:.55}
.glass{background:rgba(255,255,255,.08);backdrop-filter:blur(16px);border:1px solid rgba(255,255,255,.18);border-radius:24px}
.card3d{transform-style:preserve-3d;transition:transform .2s;cursor:pointer}
.card3d:hover{transform:perspective(900px) rotateY(8deg) rotateX(6deg) scale(1.04)}
.float{animation:float 4s ease-in-out infinite}
.float2{animation:float 5s ease-in-out infinite reverse}
@keyframes float{0%,100%{transform:translateY(0) rotate(-1deg)}50%{transform:translateY(-18px) rotate(2deg)}}
@keyframes marquee{from{transform:translateX(0)}to{transform:translateX(-50%)}}
.marquee{animation:marquee 18s linear infinite}
.spin-slow{animation:spin 14s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
.reveal{opacity:0;transform:translateY(60px)}
.btn{transition:.3s}.btn:hover{transform:translateY(-4px) scale(1.05);box-shadow:0 20px 40px rgba(201,162,39,.4)}
::-webkit-scrollbar{width:8px}::-webkit-scrollbar-thumb{background:#C9A227;border-radius:99px}
</style>
</head>
<body>

<canvas id="webgl"></canvas>

<!-- NAV -->
<nav class="relative z-20 flex justify-between items-center px-5 md:px-10 py-4">
<div class="font-bold text-xl">🌿 Northeast <span class="text-[#C9A227]">To World</span></div>
<div class="hidden md:flex gap-6 text-sm"><a href="#shop">Shop</a><a href="#story">Artisans</a><a href="#logistics">Logistics</a><a href="#dashboard">Seller</a></div>
<div class="flex gap-2"><button onclick="toggleCart()" class="relative bg-white/10 px-4 py-2 rounded-full">🛒 <span id="cartCount" class="absolute -top-2 -right-2 bg-red-500 text-xs px-2 rounded-full">2</span></button><button class="gold px-4 py-2 rounded-full font-bold btn">Sell</button></div>
</nav>

<!-- HERO 3D -->
<section class="relative z-10 max-w-7xl mx-auto px-5 md:px-10 pt-8 pb-16 grid md:grid-cols-2 gap-10 items-center">
<div id="heroText">
<p class="tracking-[3px] text-[#C9A227] text-xs font-bold">ASSAM • MANIPUR • MIZORAM • NAGALAND • ARUNACHAL • TRIPURA • MEGHALAYA</p>
<h1 class="text-6xl md:text-7xl leading-none mt-4">From Hills<br><span class="text-[#C9A227]">To Global</span><br>Homes</h1>
<p class="mt-4 text-lg opacity-90">Handwoven. Homegrown. Handmade with pride.</p>
<p class="font-bold mt-2">Seller keeps 90-98% • Platform only 2-10%</p>
<div class="flex gap-3 mt-6"><a href="#shop" class="gold px-6 py-3 rounded-full font-bold btn">Shop Now →</a><a href="#story" class="border border-white/40 px-6 py-3 rounded-full btn">Meet Makers</a></div>
<div class="flex gap-6 mt-8"><div><b class="text-2xl">1,240+</b><br><small>Artisans</small></div><div><b class="text-2xl">8,500+</b><br><small>Products</small></div><div><b class="text-2xl">28</b><br><small>Countries</small></div></div>
</div>

<!-- 3D FLOATING CARDS -->
<div class="relative h-[480px]" id="stage">
<div class="card3d float absolute left-0 top-6 w-[62%] glass p-3 shadow-2xl" data-tilt>
<img src="https://images.unsplash.com/photo-1558769132-cb1aea458c5e?w=700" class="rounded-2xl h-52 w-full object-cover">
<div class="flex justify-between mt-3 px-1"><div><b>Eri Silk Shawl</b><p class="text-xs opacity-80">Monika Das, Assam</p></div><b class="text-[#C9A227]">₹2,499</b></div>
</div>
<div class="card3d float2 absolute right-0 top-40 w-[52%] glass p-3 shadow-2xl" data-tilt>
<img src="https://images.unsplash.com/photo-1587049352846-4a222e784d38?w=700" class="rounded-2xl h-40 w-full object-cover">
<div class="flex justify-between mt-3 px-1"><div><b>Wild Honey</b><p class="text-xs opacity-80">Assam</p></div><b class="text-[#C9A227]">₹699</b></div>
</div>
<div class="absolute -bottom-2 left-10 glass px-5 py-3 flex items-center gap-3 float"><span class="text-2xl">🚚</span><div><b>Live Tracking</b><p class="text-xs">Guwahati → Delhi • Delivered</p></div></div>
<div class="absolute top-2 right-6 w-16 h-16 rounded-full gold flex items-center justify-center font-bold spin-slow text-center text-xs">90-98%<br>TO SELLER</div>
</div>
</section>

<!-- MARQUEE -->
<div class="relative z-10 bg-[#C9A227] text-[#0B3D2E] py-3 overflow-hidden font-bold">
<div class="flex whitespace-nowrap marquee gap-10"><span>🧣 HANDLOOM ✦ 🍯 WILD HONEY ✦ 🎋 BAMBOO ✦ 🍵 TEA ✦ 🏺 HANDICRAFT ✦ 🌍 SHIPPING WORLDWIDE ✦ 💰 SELLER KEEPS 90-98% ✦&nbsp;</span><span>🧣 HANDLOOM ✦ 🍯 WILD HONEY ✦ 🎋 BAMBOO ✦ 🍵 TEA ✦ 🏺 HANDICRAFT ✦ 🌍 SHIPPING WORLDWIDE ✦ 💰 SELLER KEEPS 90-98% ✦&nbsp;</span></div>
</div>

<!-- SHOP -->
<section id="shop" class="relative z-10 max-w-7xl mx-auto px-5 md:px-10 py-16">
<h2 class="text-5xl reveal">Shop All Products</h2>
<div id="grid" class="grid grid-cols-2 md:grid-cols-4 gap-4 mt-8"></div>
</section>

<!-- STORY + LOGISTICS -->
<section id="story" class="relative z-10 max-w-7xl mx-auto px-5 md:px-10 py-10 grid md:grid-cols-2 gap-6">
<div class="glass p-6 reveal">
<h3 class="text-3xl">Meet Monika Das</h3><p class="italic mt-1">"The hands behind the silk"</p>
<img src="https://images.unsplash.com/photo-1596462502278-27bfdc403348?w=800" class="rounded-2xl h-56 w-full object-cover mt-4">
<p class="mt-3 text-sm opacity-90">3 Generations • Majuli, Assam • 1,200+ products sold to 28 countries.</p>
<button class="gold px-5 py-2 rounded-full font-bold mt-4 btn">▶ A Day At The Loom</button>
</div>
<div id="logistics" class="glass p-6 reveal">
<h3 class="text-3xl">Village → World Logistics</h3>
<div class="mt-5 space-y-4 text-sm">
<p>🏠 <b>Village Pickup</b> — QR scan in 1 tap</p><div class="h-6 border-l-2 border-dashed border-[#C9A227] ml-3"></div>
<p>🏭 <b>District Hub → Guwahati Hub</b></p><div class="h-6 border-l-2 border-dashed border-[#C9A227] ml-3"></div>
<p>🚚 <b>Truck / Train / Plane</b> — AI chooses fastest cheapest</p><div class="h-6 border-l-2 border-dashed border-[#C9A227] ml-3"></div>
<p>🏡 <b>Buyer Doorstep</b> — Photo proof delivered</p>
</div>
<div class="mt-5 bg-white/10 rounded-xl p-3 flex justify-between"><span>Order NTW-2841</span><b class="text-[#C9A227]">Out for Delivery</b></div>
</div>
</section>

<!-- SELLER DASHBOARD -->
<section id="dashboard" class="relative z-10 max-w-7xl mx-auto px-5 md:px-10 py-10">
<div class="glass p-6 md:p-8 grid md:grid-cols-2 gap-6 reveal">
<div>
<h3 class="text-3xl">Namaste Rina 👋</h3><p class="text-4xl font-bold mt-2">₹12,450</p><p class="opacity-80">Payout ₹8,200 in 2 days</p>
<div class="mt-4 bg-white/10 p-4 rounded-2xl">
<b>Charge Bot</b> — Sale <span id="amtTxt">₹1,000</span> → You get <b id="sellerAmt" class="text-[#C9A227]">₹980</b>
<input type="range" min="500" max="5000" value="1000" id="amt" class="w-full accent-[#C9A227] mt-3">
<select id="level" class="bg-[#0B3D2E] border border-white/30 rounded-full px-3 py-1 mt-2"><option value="2">Level 1 - 2%</option><option value="5">Level 2 - 5%</option><option value="9">Level 3 Global - 9%</option></select>
</div>
</div>
<div>
<h3 class="text-2xl">🤖 AI Assets Bot</h3>
<p id="botMsg" class="mt-3 opacity-90 text-sm">Hi! I do Photo → Listing in 2 mins, Voice in Assamese / Hindi / Mizo / Bengali, Auto subtitles.</p>
<input id="botIn" placeholder="Type in your language..." class="w-full mt-3 bg-white/10 border border-white/20 rounded-full px-4 py-3 outline-none">
<button onclick="askBot()" class="gold px-5 py-2 rounded-full font-bold mt-3 btn">Ask AI Bot</button>
</div>
</div>
</section>

<footer class="relative z-10 text-center py-10 border-t border-white/10">
<p class="font-bold text-xl">Northeast To World</p><p class="opacity-80">People • Production • Culture • Commerce • World</p>
<p class="text-sm mt-2 text-[#C9A227]">Post Is Shop. Profile Is Website. Social Is Business.</p>
</footer>

<!-- CART DRAWER -->
<div id="cartBox" class="hidden fixed inset-0 bg-black/60 z-50 flex justify-end">
<div class="bg-white text-[#0B3D2E] w-full max-w-md h-full p-6 overflow-y-auto">
<div class="flex justify-between"><h3 class="text-2xl font-bold">Your Cart</h3><button onclick="toggleCart()">✕</button></div>
<div id="cartItems" class="mt-4 space-y-3"></div>
<p class="font-bold mt-4">Total: <span id="cartTotal">₹0</span></p>
<button class="gold w-full py-3 rounded-full font-bold mt-4" onclick="alert('Order placed! Seller gets 90-98%')">Checkout →</button>
</div>
</div>

<button onclick="alert('Hi! I am Aarvi AI Bot 24x7')" class="fixed bottom-5 right-5 z-50 gold w-14 h-14 rounded-full text-2xl shadow-2xl btn">🤖</button>

<script>
// THREE.JS 3D BACKGROUND - floating particles + torus
const canvas=document.getElementById('webgl');
const scene=new THREE.Scene(), camera=new THREE.PerspectiveCamera(60,innerWidth/innerHeight,.1,1000), renderer=new THREE.WebGLRenderer({canvas,alpha:true});
renderer.setSize(innerWidth,innerHeight); camera.position.z=8;
const geo=new THREE.BufferGeometry(), count=900, pos=new Float32Array(count*3);
for(let i=0;i<count*3;i++) pos[i]=(Math.random()-.5)*22;
geo.setAttribute('position',new THREE.BufferAttribute(pos,3));
const points=new THREE.Points(geo,new THREE.PointsMaterial({color:0xC9A227,size:.06,transparent:true,opacity:.8}));
scene.add(points);
const torus=new THREE.Mesh(new THREE.TorusGeometry(3.2,.55,16,100),new THREE.MeshBasicMaterial({color:0x0E5A4A,wireframe:true,transparent:true,opacity:.35}));
torus.position.set(3.5,0,-2); scene.add(torus);
let mx=0,my=0; addEventListener('mousemove',e=>{mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5});
(function anim(){requestAnimationFrame(anim); points.rotation.y+=.0012; torus.rotation.x+=.005; torus.rotation.y+=.007; camera.position.x+= (mx*2-camera.position.x)*.05; camera.position.y+= (-my*2-camera.position.y)*.05; camera.lookAt(scene.position); renderer.render(scene,camera)})();
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});

// GSAP ANIMATIONS
gsap.registerPlugin(ScrollTrigger);
gsap.from("#heroText h1",{y:80,opacity:0,duration:1,stagger:.15,ease:"power3.out"});
gsap.from("#stage > div",{y:100,opacity:0,rotate:-6,duration:1.1,stagger:.2,ease:"back.out(1.6)",delay:.3});
document.querySelectorAll('.reveal').forEach(el=>{gsap.to(el,{opacity:1,y:0,duration:1,ease:"power3.out",scrollTrigger:{trigger:el,start:"top 85%"}})});
gsap.to("#stage",{y:-40,scrollTrigger:{trigger:"#shop",start:"top bottom",scrub:1}});

// 3D TILT
document.querySelectorAll('[data-tilt]').forEach(card=>{
card.addEventListener('mousemove',e=>{const r=card.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;card.style.transform=`perspective(900px) rotateY(${x*16}deg) rotateX(${-y*16}deg) scale(1.05)`});
card.addEventListener('mouseleave',()=>card.style.transform='');
});

// SHOP DATA + CART
let products=[
{name:"Eri Silk Shawl",price:2499,usd:29.99,art:"Monika, Assam",img:"https://images.unsplash.com/photo-1558769132-cb1aea458c5e?w=600"},
{name:"Moirang Phee",price:1899,usd:22.99,art:"Rina, Manipur",img:"https://images.unsplash.com/photo-1523381210434-271e8be1f52b?w=600"},
{name:"Puanchei",price:1299,usd:15.99,art:"Lalremi, Mizoram",img:"https://images.unsplash.com/photo-1445205170230-053b83016050?w=600"},
{name:"Wild Honey",price:699,usd:8.99,art:"Bodo, Assam",img:"https://images.unsplash.com/photo-1587049352846-4a222e784d38?w=600"},
];
let cart=[products[0],products[1]];
function render(){
document.getElementById('grid').innerHTML=products.map((p,i)=>`
<div class="card3d glass p-3 reveal" data-tilt onclick="alert('${p.name} - ₹${p.price} / $${p.usd}')">
<img src="${p.img}" class="h-44 w-full object-cover rounded-2xl">
<b class="block mt-3">${p.name}</b><small class="opacity-80">${p.art}</small>
<p class="text-[#C9A227] font-bold">₹${p.price} <span class="text-xs opacity-70">$${p.usd}</span></p>
<button onclick="event.stopPropagation();add(${i})" class="gold w-full py-2 rounded-full font-bold mt-2 btn">Add to Cart</button></div>`).join('');
document.querySelectorAll('#grid .card3d').forEach(c=>{c.addEventListener('mousemove',e=>{const r=c.getBoundingClientRect(),x=(e.clientX-r.left)/r.width-.5,y=(e.clientY-r.top)/r.height-.5;c.style.transform=`perspective(800px) rotateY(${x*14}deg) rotateX(${-y*14}deg) scale(1.04)`});c.addEventListener('mouseleave',()=>c.style.transform='')});
}
function add(i){cart.push(products[i]);update()}
function update(){document.getElementById('cartCount').innerText=cart.length;let t=cart.reduce((a,b)=>a+b.price,0);document.getElementById('cartTotal').innerText='₹'+t.toLocaleString();document.getElementById('cartItems').innerHTML=cart.map((p,i)=>`<div class="flex justify-between border-b pb-2"><span>${p.name}</span><b>₹${p.price}</b><button onclick="cart.splice(${i},1);update()">✕</button></div>`).join('')}
function toggleCart(){document.getElementById('cartBox').classList.toggle('hidden')}
function askBot(){document.getElementById('botMsg').innerText='AI Bot: Done! Listing created, pickup booked, buyer notified for: '+document.getElementById('botIn').value}
function calc(){let a=+document.getElementById('amt').value,l=+document.getElementById('level').value;document.getElementById('amtTxt').innerText='₹'+a.toLocaleString();document.getElementById('sellerAmt').innerText='₹'+Math.round(a-a*l/100).toLocaleString()}
document.getElementById('amt').addEventListener('input',calc);document.getElementById('level').addEventListener('change',calc);
render();update();calc();
</script>
</body>
</html>