[index.html](https://github.com/user-attachments/files/26333318/index.html)
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- ✅ Google xác minh (đã gắn cho bạn) -->
  <meta name="google-site-verification" content="4zQlWvGLgU_-K-VmdaBLi0MGkXI0cQhFn6t9G9BtUkA" />

  <!-- SEO -->
  <title>789BET - Nhà cái uy tín | Nhận 58K miễn phí</title>
  <meta name="description" content="789BET nhà cái uy tín hàng đầu, đăng ký nhận 58K miễn phí, chơi casino, thể thao, xổ số online.">

  <!-- Facebook share -->
  <meta property="og:title" content="789BET - Nhận 58K miễn phí">
  <meta property="og:description" content="Đăng ký 789BET nhận ngay 58K, chơi game cực đã, rút tiền nhanh.">
  <meta property="og:image" content="banner1.jpg">
  <meta property="og:type" content="website">

  <style>
    body {
      margin: 0;
      font-family: Arial;
      background: #0b1a2f;
      color: white;
    }

    header {
      background: #0f2a44;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 40px;
    }

    .logo {
      color: orange;
      font-size: 24px;
      font-weight: bold;
    }

    nav a {
      margin: 0 15px;
      color: white;
      text-decoration: none;
    }

    .btn {
      background: orange;
      padding: 8px 15px;
      border-radius: 20px;
      margin-left: 10px;
      color: white;
    }

    /* Banner */
    .slider {
      position: relative;
      width: 100%;
      height: 420px;
      overflow: hidden;
    }

    .slider img {
      width: 100%;
      height: 420px;
      object-fit: cover;
      display: none;
    }

    .slider img.active {
      display: block;
    }

    /* Nút giữa banner */
    .buttons {
      position: absolute;
      top: 55%;
      left: 50%;
      transform: translate(-50%, -50%);
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .buttons a {
      background: red;
      color: white;
      padding: 12px 25px;
      border-radius: 8px;
      text-align: center;
      text-decoration: none;
      font-weight: bold;
    }

    /* Card */
    .cards {
      display: flex;
      gap: 20px;
      padding: 40px;
    }

    .card {
      background: #16263c;
      border-radius: 10px;
      overflow: hidden;
      width: 25%;
    }

    .card img {
      width: 100%;
    }

    .card p {
      padding: 10px;
    }
  </style>
</head>

<body>

<header>
  <div class="logo">789BET</div>
  <nav>
    <a href="#">Trang chủ</a>
    <a href="#">Casino</a>
    <a href="#">Thể thao</a>
  </nav>
  <div>
    <a class="btn" href="#">ĐĂNG NHẬP</a>
    <a class="btn" href="#">ĐĂNG KÝ</a>
  </div>
</header>

<!-- Slider -->
<div class="slider">
  <img src="banner1.jpg" class="active">
  <img src="banner2.jpg">
  <img src="banner3.jpg">
  <img src="banner4.jpg">

  <div class="buttons">
    <a href="#">CHƠI NGAY</a>
    <a href="#">NHẬN QUÀ</a>
    <a href="#">NHẬN 58K</a>
    <a href="#">KIẾM TIỀN NGAY</a>
  </div>
</div>

<!-- Card -->
<div class="cards">
  <div class="card">
    <img src="banner1.jpg">
    <p>Chương trình ưu đãi mới nhất</p>
  </div>
  <div class="card">
    <img src="banner2.jpg">
    <p>Xóc đĩa thần tài 2025</p>
  </div>
  <div class="card">
    <img src="banner3.jpg">
    <p>Hướng dẫn đăng ký nhận thưởng</p>
  </div>
  <div class="card">
    <img src="banner4.jpg">
    <p>Điều kiện nhận khuyến mãi</p>
  </div>
</div>

<script>
let index = 0;
const slides = document.querySelectorAll(".slider img");

setInterval(() => {
  slides[index].classList.remove("active");
  index = (index + 1) % slides.length;
  slides[index].classList.add("active");
}, 3000);
</script>

</body>
</html>
