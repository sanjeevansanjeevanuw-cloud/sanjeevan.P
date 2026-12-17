<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Oreo World 🍪</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg, #001d52, #0879d9);
    color: white;
    overflow-x: hidden;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
}

.logo {
    font-size: 35px;
    font-weight: bold;
    color: white;
    letter-spacing: 3px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 16px;
}

nav a:hover {
    color: #aeeaff;
}

.hero {
    min-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 40px 8%;
    flex-wrap: wrap;
}

.content {
    max-width: 500px;
}

.content h1 {
    font-size: 65px;
    margin-bottom: 20px;
}

.content h1 span {
    color: #7ddcff;
}

.content p {
    font-size: 18px;
    line-height: 1.8;
    margin-bottom: 30px;
}

.btn {
    padding: 15px 35px;
    background: white;
    color: #004b9b;
    border: none;
    border-radius: 30px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
    transition: .3s;
}

.btn:hover {
    background: #7ddcff;
    transform: scale(1.1);
}

.oreo {
    font-size: 230px;
    animation: rotate 8s linear infinite;
    filter: drop-shadow(0 15px 25px #00122e);
}

@keyframes rotate {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.cards {
    display: flex;
    justify-content: center;
    gap: 25px;
    padding: 50px 8%;
    flex-wrap: wrap;
}

.card {
    background: rgba(255,255,255,.13);
    padding: 30px;
    width: 250px;
    text-align: center;
    border-radius: 20px;
    backdrop-filter: blur(10px);
    transition: .4s;
}

.card:hover {
    transform: translateY(-15px);
    background: rgba(255,255,255,.25);
}

.card h2 {
    margin: 15px 0;
}

.card p {
    line-height: 1.6;
}

.card .emoji {
    font-size: 65px;
}

footer {
    text-align: center;
    padding: 25px;
    background: #001638;
    margin-top: 40px;
}

@media(max-width:600px) {
    .content h1 { font-size: 43px; }
    .oreo { font-size: 140px; }
    nav a { margin-left: 8px; }
}
</style>
</head>

<body>

<header>
    <div class="logo">OREO.</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#flavours">Flavours</a>
        <a href="#about">About</a>
    </nav>
</header>

<section class="hero" id="home">

    <div class="content">
        <h1>Twist It.<br>
        <span>Love It.</span><br>
        Dunk It!</h1>

        <p>
            Experience the magical world of Oreo!
            A delicious combination of crunchy
            chocolate cookies and creamy filling.
            Make every moment special!
        </p>

        <button class="btn" onclick="showMessage()">
            Explore Oreo 🍪
        </button>
    </div>

    <div class="oreo">🍪</div>

</section>

<section class="cards" id="flavours">

    <div class="card">
        <div class="emoji">🍪</div>
        <h2>Classic Oreo</h2>
        <p>The original chocolate cookie
        with delicious vanilla cream.</p>
    </div>

    <div class="card">
        <div class="emoji">🍫</div>
        <h2>Chocolate Oreo</h2>
        <p>A chocolate lover's dream
        with extra chocolate flavour.</p>
    </div>

    <div class="card">
        <div class="emoji">🥛</div>
        <h2>Oreo Milkshake</h2>
        <p>A creamy and refreshing
        Oreo milkshake experience.</p>
    </div>

</section>

<footer id="about">
    <h2>OREO WORLD 🍪</h2>
    <p>Stay Sweet. Stay Crunchy!</p>
    <p>© 2026 Oreo Fan Website</p>
</footer>

<script>
function showMessage() {
    alert("Welcome to the Delicious Oreo World! 🍪💙");
}
</script>

</body>
</html>
