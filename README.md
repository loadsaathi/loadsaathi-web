<!DOCTYPE html>
<html>
<head>
<title>LoadSaathi</title>

<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
body { font-family: Arial; margin:0; background:#f5f5f5; }

.header {
  background: orange;
  color: white;
  padding: 20px;
  text-align: center;
}

.section { padding:15px; }

button {
  background: orange;
  color: white;
  padding: 12px;
  border: none;
  width: 100%;
  margin-top: 10px;
  border-radius: 8px;
}

input, select, textarea {
  width: 100%;
  padding: 10px;
  margin-top: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

img {
  width: 100%;
  border-radius: 10px;
  margin-top:10px;
}

.card {
  background:white;
  padding:15px;
  border-radius:10px;
  margin-top:10px;
}

.rating-box {
  background:#eee;
  padding:10px;
  margin-top:10px;
  border-radius:10px;
}
</style>
</head>

<body>

<div class="header">
  🚚 <h1>LoadSaathi</h1>
  <p>Safe & Fast Transport Service</p>
</div>

<div class="section">

<div class="card">
<h2>Book Your Transport</h2>

<input id="name" placeholder="Name">
<input id="from" placeholder="From City">
<input id="to" placeholder="To City">
<input id="items" placeholder="Kitna saman hai">
<input type="date" id="date">

<button onclick="sendWhatsApp()">Submit Booking</button>
</div>

<div class="card">
<h2>Contact</h2>

<a href="tel:7877860196"><button>📞 Call 1</button></a>
<a href="tel:8696230735"><button>📞 Call 2</button></a>

<a href="https://wa.me/917877860196"><button>💬 WhatsApp 1</button></a>
<a href="https://wa.me/918696230735"><button>💬 WhatsApp 2</button></a>
</div>

<div class="card">
<h2>Track Your Delivery 📍</h2>

<input id="trackFrom" placeholder="From">
<input id="trackTo" placeholder="To">

<button onclick="openMap()">Track on Map</button>

<p id="status"></p>
</div>

<div class="card">
<h2>Our Services</h2>

<img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c">
<img src="https://images.unsplash.com/photo-1581578731548-c64695cc6952">
<img src="https://images.unsplash.com/photo-1601972599720-36938d4ecd31">
</div>

<div class="card">
<h2>Give Rating ⭐</h2>

<select id="stars">
  <option>⭐</option>
  <option>⭐⭐</option>
  <option>⭐⭐⭐</option>
  <option>⭐⭐⭐⭐</option>
  <option>⭐⭐⭐⭐⭐</option>
</select>

<textarea id="review" placeholder="Your review"></textarea>

<button onclick="saveReview()">Submit Review</button>
</div>

<div class="card">
<h2>Customer Reviews</h2>
<div id="reviews"></div>
</div>

</div>

<script>

function sendWhatsApp(){
  let name = document.getElementById("name").value;
  let from = document.getElementById("from").value;
  let to = document.getElementById("to").value;
  let items = document.getElementById("items").value;
  let date = document.getElementById("date").value;

  let msg = `New Booking:%0AName: ${name}%0AFrom: ${from}%0ATo: ${to}%0AItems: ${items}%0ADate: ${date}`;

  window.open(`https://wa.me/917877860196?text=${msg}`);
}

function openMap(){
  let from = document.getElementById("trackFrom").value;
  let to = document.getElementById("trackTo").value;

  document.getElementById("status").innerText = "📦 Parcel in transit...";

  window.open(`https://www.google.com/maps/dir/${from}/${to}`);
}

function saveReview(){
  let stars = document.getElementById("stars").value;
  let text = document.getElementById("review").value;

  let reviews = JSON.parse(localStorage.getItem("reviews")) || [];

  reviews.push({stars, text});

  localStorage.setItem("reviews", JSON.stringify(reviews));

  alert("Review saved!");
  loadReviews();
}

function loadReviews(){
  let reviews = JSON.parse(localStorage.getItem("reviews")) || [];
  let box = document.getElementById("reviews");

  box.innerHTML = "";

  reviews.forEach(r=>{
    box.innerHTML += `<div class="rating-box">${r.stars}<br>${r.text}</div>`;
  });
}

loadReviews();

</script>

</body>
</html># loadsaathi-web
