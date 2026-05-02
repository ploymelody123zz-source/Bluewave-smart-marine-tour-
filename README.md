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
</html><section class="calendar-section">
  <div class="calendar-box">
    <h1>Calenber</h1>

    <div class="month">May 2026</div>

    <div class="calendar">
      <div class="day-name">Sun</div>
      <div class="day-name">Mon</div>
      <div class="day-name">Tue</div>
      <div class="day-name">Wed</div>
      <div class="day-name">Thu</div>
      <div class="day-name">Fri</div>
      <div class="day-name">Sat</div>

      <div></div><div></div><div></div><div></div><div></div>
      <div class="date almost">1</div>
      <div class="date almost">2</div>

      <div class="date almost">3</div>
      <div class="date almost">4</div>
      <div class="date">5</div>
      <div class="date">6</div>
      <div class="date">7</div>
      <div class="date">8</div>
      <div class="date">9</div>

      <div class="date">10</div>
      <div class="date">11</div>
      <div class="date">12</div>
      <div class="date">13</div>
      <div class="date">14</div>
      <div class="date almost">15</div>
      <div class="date almost">16</div>

      <div class="date full">17</div>
      <div class="date full">18</div>
      <div class="date full">19</div>
      <div class="date full">20</div>
      <div class="date">21</div>
      <div class="date">22</div>
      <div class="date">23</div>

      <div class="date">24</div>
      <div class="date">25</div>
      <div class="date">26</div>
      <div class="date">27</div>
      <div class="date">28</div>
      <div class="date full">29</div>
      <div class="date full">30</div>

      <div class="date">31</div>
    </div>

    <div class="legend">
      <div><span class="full-line"></span> Full</div>
      <div><span class="almost-line"></span> Almost Full</div>
    </div>

    <div class="arrows">
      <button>‹</button>
      <button>›</button>
    </div>
  </div>
</section>

<style>
  .calendar-section {
    background: #f7f7f7;
    padding: 50px 20px;
    font-family: Arial, sans-serif;
  }

  .calendar-box {
    max-width: 850px;
    margin: auto;
    background: #fff;
    padding-bottom: 30px;
    position: relative;
  }

  .calendar-box h1 {
    background: #008b8b;
    color: white;
    text-align: center;
    font-family: Georgia, serif;
    font-size: 42px;
    padding: 18px;
    margin: 0;
  }

  .month {
    display: inline-block;
    background: #e5e5e5;
    color: #444;
    margin: 12px 0 20px 15px;
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 16px;
  }

  .calendar {
    width: 70%;
    margin: auto;
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 12px 8px;
    text-align: center;
  }

  .day-name {
    background: #777;
    color: white;
    padding: 8px 0;
    font-size: 13px;
  }

  .date {
    height: 35px;
    line-height: 35px;
    font-size: 14px;
    position: relative;
  }

  .date.full::before,
  .date.almost::before {
    content: "";
    position: absolute;
    left: 8px;
    right: 8px;
    top: 15px;
    height: 8px;
    border-radius: 10px;
    z-index: 0;
  }

  .date.full::before {
    background: #d84b5b;
  }

  .date.almost::before {
    background: #eee9b8;
  }

  .date {
    z-index: 1;
  }

  .date::after {
    content: attr(class);
  }

  .date {
    color: #222;
  }

  .legend {
    position: absolute;
    left: 18px;
    bottom: 55px;
    font-size: 13px;
    color: #333;
  }

  .legend div {
    margin: 8px 0;
  }

  .full-line,
  .almost-line {
    display: inline-block;
    width: 65px;
    height: 9px;
    border-radius: 10px;
    margin-right: 8px;
  }

  .full-line {
    background: #d84b5b;
  }

  .almost-line {
    background: #eee9b8;
  }

  .arrows {
    display: flex;
    justify-content: space-between;
    margin: 25px 25px 0;
  }

  .arrows button {
    width: 38px;
    height: 38px;
    border: none;
    border-radius: 50%;
    background: #008b8b;
    color: white;
    font-size: 30px;
    cursor: pointer;
  }
</style>
