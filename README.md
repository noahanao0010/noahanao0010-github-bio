<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Northeast To World - From Hills To Global Homes</title>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
body{font-family:'Inter',sans-serif;background:#F7F1DE;color:#0B3D2E}
h1,h2,h3{font-family:'Playfair Display',serif}
.gold{background:#C9A227;color:#0B3D2E}
.green{background:#0B3D2E;color:#F7F1DE}
.card{background:white;border-radius:16px;overflow:hidden;box-shadow:0 4px 20px rgba(0,0,0,.08)}
</style>
</head>
<body>

<!-- TOP BAR -->
<div class="green text-center text-sm py-2 px-4">Handwoven with pride • Free Shipping above ₹999 • Track Order • INR ₹ • English</div>

<!-- NAV -->
<nav class="bg-white sticky top-0 z-50 shadow flex justify-between items-center px-4 md:px-10 py-3">
<div class="font-bold text-xl">🌿 Northeast <span style="color:#C9A227">To World</span></div>
<div class="hidden md:flex gap-6 font-medium"><a href="#shop">Shop</a><a href="#profile">Artisans</a><a href="#story">Stories</a><a href="#dashboard">Seller</a></div>
<div class="flex gap-2 items-center">
<input id="search" placeholder="Search shawl, honey, bamboo..." class="border rounded-full px-4 py-2 hidden md:block w-56">
<button onclick="toggleCart()" class="relative text-xl">🛒 <span id="cartCount" class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full px-1">2</span></button>
<button onclick="openLogin()" class="border px-4 py-2 rounded-full">Login</button>
<button onclick="document.getElementById('shop').scrollIntoView()" class="gold px-4 py-2 rounded-full font-bold">Sell</button>
</div>
</nav>

<!-- HERO -->
<section class="grid md:grid-cols-2 gap-6 px-4 md:px-10 py-10 items-center max-w-7xl mx-auto">
<div>
<p class="tracking-widest text-sm font-bold" style="color:#C9A227">ASSAM • MANIPUR • MIZORAM • NAGALAND • ARUNACHAL • TRIPURA • MEGHALAYA</p>
<h1 class="text-5xl md:text-6xl leading-tight mt-3">From Hills<br>To <span style="color:#0E5A4A">Global</span> Homes</h1>
<p class="mt-4 text-lg">Handwoven. Homegrown. Handmade with pride.</p>
<p class="mt-2 font-semibold">Seller keeps 90-98% • Platform earns only 2-10%</p>
<div class="flex gap-3 mt-6">
<button onclick="document.getElementById('shop').scrollIntoView()" class="gold px-6 py-3 rounded-full font-bold">Shop Now →</button>
<button onclick="document.getElementById('story').scrollIntoView()" class="border-2 px-6 py-3 rounded-full font-bold">Meet Makers</button>
</div>
<div class="flex gap-6 mt-8 text-center"><div><b>1,240+</b><br><small>Artisans</small></div><div><b>8,500+</b><br><small>Products</small></div><div><b>28</b><br><small>Countries</small></div></div>
</div>
<img src="