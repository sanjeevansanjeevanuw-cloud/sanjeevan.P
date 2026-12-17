
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Yamaha Bikes Showroom</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #101010;
    color: white;
}

header {
    background: #e60000;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 32px;
}

nav {
    background: #222;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}

.hero {
    text-align: center;
    padding: 45px 15px;
    background: linear-gradient(120deg, #222, #555);
}

.hero h2 {
    color: #ff3333;
    font-size: 30px;
}

.bikes {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    padding: 35px 15px;
}

.card {
    background: #252525;
    width: 320px;
    border-radius: 15px;
    overflow: hidden;
    text-align: center;
    box-shadow: 0 5px 15px #000;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
}

.card img {
    width: 100%;
    height: 220px;
    object-fit: contain;
    background: white;
}

.card h2 {
    color: #ff3333;
    margin: 15px;
}

.card p {
    margin: 12px;
    font-size: 17px;
}

.price {
    color: #00ff88;
    font-size: 22px;
    font-weight: bold;
}

button {
    background: #e60000;
    color: white;
    border: none;
    padding: 12px 25px;
    margin: 15px;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #ff3333;
}

footer {
    background: #222;
    text-align: center;
    padding: 25px;
    color: white;
}
</style>
</head>

<body>

<header>
    <h1>YAMAHA MOTORCYCLES</h1>
    <p>Feel The Power - Ride The Style</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#bikes">Bikes</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
    <h2>Welcome To Yamaha Bikes</h2>
    <p>Explore Yamaha MT, RX100 and R15 Bikes</p>
</section>

<section class="bikes" id="bikes">

    <!-- MT 15 -->
    <div class="card">
        <img src="https://www.yamaha-motor-india.com/theme/v4/images/webp_images/mt_series/mt15v2/color/color_06.webp"
        alt="Yamaha MT 15">

        <h2>Yamaha MT-15 V2</h2>
        <p>Engine: 155 CC</p>
        <p>Mileage: 47-56 KM/L</p>
        <p class="price">₹1,67,880 onwards</p>
        <button onclick="alert('Yamaha MT-15 V2')">
            View Details
        </button>
    </div>

    <!-- RX 100 -->
    <div class="card">
        <img src="https://www.jagranimages.com/images/newimg/12122022/12_12_2022-yamaha_rx100_23254736.jpg"
        alt="Yamaha RX100">

        <h2>Yamaha RX100</h2>
        <p>Engine: 98 CC</p>
        <p>Mileage: Around 35-40 KM/L</p>
        <p class="price">Discontinued Model</p>
        <button onclick="alert('Yamaha RX100 - Old Model')">
            View Details
        </button>
    </div>

    <!-- R15 -->
    <div class="card">
        <img src="https://cloud.jpnn.com/photo/arsip/normal/2021/09/25/yamaha-r15-v4-foto-yamaha-2wwnz-ozgr.jpg"
        alt="Yamaha R15 V4">

        <h2>Yamaha R15 V4</h2>
        <p>Engine: 155 CC</p>
        <p>Mileage: 45-46 KM/L</p>
        <p class="price">₹1,77,120 onwards</p>
        <button onclick="alert('Yamaha R15 V4')">
            View Details
        </button>
    </div>

</section>

<footer id="contact">
    <h2>YAMAHA SHOWROOM</h2>
    <p>Thank You For Visiting Our Website!</p>
    <p>© 2026 Yamaha Bikes Information</p>
</footer>

</body>
</html>

