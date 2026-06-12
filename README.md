<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Food Ordering App</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#6806b3;
}

header{
    background:#614687;
    color:white;
    text-align:center;
    padding:20px;
}

.container{
    width:90%;
    margin:auto;
    padding:20px;
}

.food-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.food-card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

.food-card img{
    width:100%;
    height:180px;
    object-fit:cover;
}

.food-info{
    padding:15px;
}

.food-info h3{
    margin-bottom:10px;
}

.price{
    color:#ff5722;
    font-size:18px;
    font-weight:bold;
    margin-bottom:10px;
}

button{
    background:#ff5722;
    color:white;
    border:none;
    padding:10px 15px;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#e64a19;
}

.cart{
    margin-top:30px;
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

.cart h2{
    margin-bottom:15px;
}

.cart-item{
    display:flex;
    justify-content:space-between;
    margin:10px 0;
    border-bottom:1px solid #ddd;
    padding-bottom:10px;
}

.total{
    margin-top:15px;
    font-size:20px;
    font-weight:bold;
}

.checkout{
    margin-top:15px;
    width:100%;
}

.empty{
    color:gray;
}
</style>
</head>
<body>

<header>
    <h1>🍔 Zing Zing Food App</h1>
    <p>Order your favorite meals</p>
</header>

<div class="container">

    <div class="food-grid" id="foodGrid"></div>

    <div class="cart">
        <h2>🛒 Cart</h2>

        <div id="cartItems">
            <p class="empty">Your cart is empty</p>
        </div>

        <div class="total">
            Total: ₹<span id="total">0</span>
        </div>

        <button class="checkout" onclick="checkout()">
            Place Order
        </button>
    </div>

</div>

<script>

const foods = [
{
    id:1,
    name:"Burger",
    price:149,
    image:"https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600"
},
{
    id:2,
    name:"Pizza",
    price:299,
    image:"https://images.unsplash.com/photo-1513104890138-7c749659a591?w=600"
},
{
    id:3,
    name:"Pasta",
    price:199,
    image:"https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?w=600"
},
{
    id:4,
    name:"Sandwich",
    price:99,
    image:"https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=600"
},
{
    id:5,
    name:"French Fries",
    price:89,
    image:"https://images.unsplash.com/photo-1630384060421-cb20d0e0649d?w=600"
},
{
    id:6,
    name:"Cold Drink",
    price:49,
    image:"https://images.unsplash.com/photo-1629203851122-3726ecdf080e?w=600"
},
{
    id: 7,
    name: "Veg Biryani",
    category: "Veg",
    price: 199,
    image: "https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=600"
},
{
     id: 8,
    name: "Paneer Butter Masala",
    category: "Veg",
    price: 249,
    image: "https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=600"
},
{
     id: 9,
        name: "Masala Dosa",
        category: "Veg",
        price: 129,
        image: "https://images.unsplash.com/photo-1668236543090-82eba5ee5976?w=600"
},
{
    id: 10,
        name: "Veg Fried Rice",
        category: "Veg",
        price: 179,
        image: "https://images.unsplash.com/photo-1512058564366-18510be2db19?w=600"
},
{
    id: 15,
        name: "Cold Coffee",
        category: "Beverages",
        price: 99,
        image: "https://images.unsplash.com/photo-1517701604599-bb29b565090c?w=600"
    },
{
    id: 12,
        name: "Butter Chicken",
        category: "Non-Veg",
        price: 329,
        image: "https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=600"
},
{
    id: 13,
        name: "Chicken Fried Rice",
        category: "Non-Veg",
        price: 229,
        image: "https://images.unsplash.com/photo-1512058564366-18510be2db19?w=600"
},
{
     id: 14,
        name: "Fish Curry",
        category: "Non-Veg",
        price: 349,
        image: "https://images.unsplash.com/photo-1559847844-5315695dadae?w=600"
},
{
    id: 15,
        name: "Chocolate Cake",
        category: "Dessert",
        price: 149,
        image: "https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=600"
},
{
     id: 16,
        name: "Ice Cream",
        category: "Dessert",
        price: 89,
        image: "https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=600"
},
{
    id: 17,
        name: "Samosa",
        category: "Snack Item",
        price: 20,
        image: "https://images.unsplash.com/photo-1601050690597-df0568f70950?w=600"
},
];

const cart = [];

const foodGrid = document.getElementById("foodGrid");
const cartItems = document.getElementById("cartItems");
const totalElement = document.getElementById("total");

function loadFoods() {

foodGrid.innerHTML = foods.map(food => `
<div class="food-card">
    <img src="${food.image}" alt="${food.name}">
    <div class="food-info">
        <h3>${food.name}</h3>
        <p class="price">₹${food.price}</p>
        <button onclick="addToCart(${food.id})">
            Add to Cart
        </button>
    </div>
</div>
`).join("");

}

function addToCart(id){

const item = foods.find(food => food.id === id);

const existing = cart.find(product => product.id === id);

if(existing){
    existing.quantity++;
}else{
    cart.push({...item, quantity:1});
}

updateCart();

}

function removeFromCart(id){

const index = cart.findIndex(item => item.id === id);

if(index > -1){
    cart.splice(index,1);
}

updateCart();

}

function updateCart(){

if(cart.length === 0){
cartItems.innerHTML =
'<p class="empty">Your cart is empty</p>';
totalElement.textContent = "0";
return;
}

let total = 0;

cartItems.innerHTML = cart.map(item => {

total += item.price * item.quantity;

return `
<div class="cart-item">
    <div>
        ${item.name}
        <br>
        Qty: ${item.quantity}
    </div>

    <div>
        ₹${item.price * item.quantity}
        <br><br>
        <button onclick="removeFromCart(${item.id})">
            Remove
        </button>
    </div>
</div>
`;

}).join("");

totalElement.textContent = total;

}

function checkout(){

if(cart.length === 0){
alert("Your cart is empty!");
return;
}

let orderSummary = cart.map(item =>
`${item.name} x ${item.quantity}`
).join("\n");

alert(
`Order Placed Successfully!\n\n${orderSummary}\n\nTotal: ₹${totalElement.textContent}`
);

cart.length = 0;

updateCart();

}

loadFoods();

</script>

</body>
</html>
