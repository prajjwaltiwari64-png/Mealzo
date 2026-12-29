
<!DOCTYPE html>
<html lang="en">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>FoodRush</title>
<style>
body{margin:0;font-family:Arial;background:#fff8f3;color:#252525}
header{background:#ef5425;color:white;padding:22px}
h1{margin:0;font-size:28px}
main{padding:18px}
input{width:90%;padding:14px;border:1px solid #ddd;border-radius:12px}
.categories{display:flex;gap:10px;overflow:auto;margin:20px 0}
.cat{background:white;padding:14px;border-radius:12px;white-space:nowrap}
.products{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.item{background:white;padding:12px;border-radius:14px}
.food{font-size:40px}
.price{font-weight:bold}
button{background:#ef5425;color:white;border:0;padding:11px;border-radius:9px}
#cart{background:white;padding:16px;margin-top:20px;border-radius:12px}
</style>
</head>
<body>
<header>
<h1>FoodRush 🍔</h1>
<p>Local Food. Fast Delivery.</p>
</header>
<main>
<h2>Order food near you</h2>
<input id="search" placeholder="Search food..." oninput="show()">
<div class="categories">
<div class="cat">🍕 Pizza</div>
<div class="cat">🍔 Burger</div>
<div class="cat">🍜 Chinese</div>
<div class="cat">🍛 Biryani</div>
</div>
<h3>Popular food</h3>
<div class="products" id="products"></div>
<div id="cart">
<h3>Your Cart 🛒</h3>
<div id="items">Cart is empty</div>
<h3 id="total">Total: ₹0</h3>
<button onclick="order()">Place test order</button>
</div>
</main>
<script>
const foods=[
{name:"Veg Pizza",price:149,emoji:"🍕"},
{name:"Burger",price:99,emoji:"🍔"},
{name:"Veg Biryani",price:129,emoji:"🍛"},
{name:"Hakka Noodles",price:119,emoji:"🍜"},
{name:"Momos",price:89,emoji:"🥟"},
{name:"Sandwich",price:79,emoji:"🥪"}
];
let cart=[];
function show(){
let q=document.getElementById("search").value.toLowerCase();
document.getElementById("products").innerHTML=foods
.filter(f=>f.name.toLowerCase().includes(q))
.map(f=>`<div class="item">
<div class="food">${f.emoji}</div>
<b>${f.name}</b>
<p class="price">₹${f.price}</p>
<button onclick="add('${f.name}')">Add +</button>
</div>`).join("");
}
function add(name){
cart.push(foods.find(f=>f.name===name));
update();
}
function update(){
document.getElementById("items").innerHTML=cart.length?
cart.map(f=>f.name+" - ₹"+f.price).join("<br>"):"Cart is empty";
document.getElementById("total").innerText=
"Total: ₹"+cart.reduce((s,f)=>s+f.price,0);
}
function order(){
if(!cart.length){alert("Please add food first");return;}
alert("Demo only! Real ordering will be connected later.");
}
show();
</script>
</body>
</html>
# Mealzo