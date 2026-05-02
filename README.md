<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blue Wave Smart Marine Tour</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      color: #222;
    }

    .container {
      width: 900px;
      margin: 40px auto;
      background: white;
    }

    .hero {
      height: 480px;
      background-image: url("https://images.unsplash.com/photo-1544551763-46a013bb70d5");
      background-size: cover;
      background-position: center;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: white;
      position: relative;
    }

    .hero::after {
      content: "";
      position: absolute;
      inset: 0;
      background: rgba(0, 50, 100, 0.35);
    }

    .hero-content {
      position: relative;
      z-index: 1;
    }

    .hero h1 {
      font-family: Georgia, serif;
      font-size: 52px;
      line-height: 1.1;
      margin: 0;
      letter-spacing: 1px;
    }

    .hero p {
      margin: 25px 0;
      font-size: 16px;
    }

    .btn {
      display: inline-block;
      padding: 14px 45px;
      border: 2px solid white;
      color: white;
      text-decoration: none;
      font-weight: bold;
    }

    .section {
      padding: 35px 45px 50px;
    }

    .section h2 {
      font-family: Georgia, serif;
      color: #2c80a7;
      font-size: 38px;
      line-height: 1.05;
      margin: 0 0 20px;
    }

    .section p {
      font-size: 15px;
      margin-bottom: 45px;
    }

    .features {
      display: flex;
      justify-content: space-between;
      text-align: center;
      gap: 35px;
    }

    .feature {
      width: 33.33%;
    }

    .icon {
      font-size: 70px;
      margin-bottom: 15px;
    }

    .feature h3 {
      font-size: 16px;
      margin-bottom: 18px;
    }

    .feature p {
      font-size: 13px;
      color: #555;
      margin: 0;
      line-height: 1.5;
    }

    .bottom-btn {
      text-align: right;
      margin-top: 55px;
    }

    .bottom-btn a {
      color: #333;
      font-weight: bold;
      text-decoration: underline;
    }
  </style>
</head>

<body>

  <div class="container">

    <div class="hero">
      <div class="hero-content">
        <h1>BLUE WAVE<br>SMART MARINE TOUR</h1>
        <p>For coral reef viewing and a boat tracking<br>system for maximum safety</p>
        <a href="#" class="btn">BOOKING TOUR</a>
      </div>
    </div>

    <div class="section">
      <h2>BETTER BOOKING<br>MANAGEMENT STARTS HERE</h2>

      <p>BlueWave online booking software is designed to help you:</p>

      <div class="features">
        <div class="feature">
          <div class="icon">🗓️</div>
          <h3>Real-time Availability Check</h3>
          <p>Instantly check tour dates and seat availability in real-time.</p>
        </div>

        <div class="feature">
          <div class="icon">📋</div>
          <h3>Seamless Guest Registration</h3>
          <p>Collect and manage essential traveler information efficiently.</p>
        </div>

        <div class="feature">
          <div class="icon">💰</div>
          <h3>Secure Digital Payment</h3>
          <p>Secure payment and booking confirmation.</p>
        </div>
      </div>

      <div class="bottom-btn">
        <a href="#">BOOKING TOUR</a>
      </div>
    </div>

  </div>

</body>
</html>
