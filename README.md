# gaming-hot.vn
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>GAMINGHOT.VN</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:'Poppins',sans-serif;
    }

    body{
      background:#020617;
      color:white;
      overflow-x:hidden;
    }

    /* HEADER */
    header{
      position:fixed;
      width:100%;
      display:flex;
      justify-content:space-between;
      padding:20px 50px;
      background:rgba(0,0,0,0.6);
      backdrop-filter:blur(10px);
      z-index:999;
    }

    header h1{
      color:#38bdf8;
      text-shadow:0 0 10px #38bdf8;
      letter-spacing:2px;
    }

    header nav a{
      color:white;
      margin-left:20px;
      text-decoration:none;
      transition:0.3s;
    }

    header nav a:hover{
      color:#38bdf8;
    }

    /* HERO */
    .hero{
      height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      flex-direction:column;
      background:
        linear-gradient(rgba(0,0,0,0.7),rgba(0,0,0,0.7)),
        url('https://images.unsplash.com/photo-1605902711622-cfb43c4437d1');
      background-size:cover;
      background-position:center;
    }

    .hero h2{
      font-size:55px;
      background:linear-gradient(90deg,#38bdf8,#22c55e);
      -webkit-background-clip:text;
      color:transparent;
    }

    .hero p{
      margin:20px 0;
      max-width:600px;
      opacity:0.9;
    }

    .btn{
      padding:15px 35px;
      border-radius:30px;
      background:linear-gradient(90deg,#38bdf8,#22c55e);
      color:black;
      font-weight:bold;
      text-decoration:none;
      transition:0.3s;
    }

    .btn:hover{
      transform:scale(1.1);
      box-shadow:0 0 25px #38bdf8;
    }

    /* FEATURES */
    .features{
      padding:100px 50px;
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:25px;
    }

    .card{
      background:rgba(255,255,255,0.05);
      padding:25px;
      border-radius:20px;
      backdrop-filter:blur(10px);
      transition:0.3s;
      border:1px solid rgba(56,189,248,0.2);
    }

    .card:hover{
      transform:translateY(-10px);
      box-shadow:0 0 25px rgba(56,189,248,0.6);
    }

    /* JOIN */
    .join{
      text-align:center;
      padding:80px 20px;
      background:linear-gradient(135deg,#0f172a,#020617);
    }

    .join h2{
      font-size:40px;
      margin-bottom:20px;
      color:#38bdf8;
    }

    footer{
      text-align:center;
      padding:20px;
      background:#020617;
      opacity:0.7;
    }
  </style>
</head>

<body>

<header>
  <h1>GAMINGHOT.VN</h1>
  <nav>
    <a href="#">Trang chủ</a>
    <a href="#features">Tính năng</a>
    <a href="#join">Tham gia</a>
  </nav>
</header>

<section class="hero">
  <h2>🔥 GAMINGHOT.VN 🔥</h2>
  <p>Cộng đồng livestream & gaming cực cháy – nơi hội tụ anh em đam mê game!</p>
  <a class="btn" href="https://discord.gg/Y8jS5m5rr" target="_blank">🚀 Vào Discord ngay</a>
</section>

<section class="features" id="features">
  <div class="card">
    <h3>🎮 Gaming</h3>
    <p>Tham gia GTA RP, FC Online và nhiều game hot.</p>
  </div>

  <div class="card">
    <h3>📺 Livestream</h3>
    <p>Xem livestream mỗi ngày, tương tác trực tiếp.</p>
  </div>

  <div class="card">
    <h3>🏆 Giải đấu</h3>
    <p>Giải đấu hấp dẫn, phần thưởng giá trị.</p>
  </div>

  <div class="card">
    <h3>👑 Cộng đồng</h3>
    <p>Không toxic – vui vẻ – hỗ trợ nhiệt tình.</p>
  </div>
</section>

<section class="join" id="join">
  <h2>Tham gia ngay hôm nay</h2>
  <p>Click bên dưới để vào Discord chính thức!</p>
  <br><br>
  <a class="btn" href="https://discord.gg/Y8jS5m5rr" target="_blank">🔥 Tham gia Discord</a>
</section>

<footer>
  <p>© 2026 GAMINGHOT.VN | Made by Hao Tấn</p>
</footer>

</body>
</html>