<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Happy Birthday Sanjuu ❤️</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Segoe UI', sans-serif;
      overflow: hidden;
    }

    .enter-screen {
      text-align: center;
      color: white;
      animation: fadeIn 2s ease;
    }

    .enter-screen h1 {
      font-size: 42px;
      margin-bottom: 20px;
    }

    .enter-btn {
      padding: 15px 30px;
      font-size: 18px;
      border: none;
      border-radius: 30px;
      cursor: pointer;
      background: white;
      color: #ff4d6d;
      transition: 0.3s;
    }

    .enter-btn:hover {
      transform: scale(1.1);
    }

    .card {
      display: none;
      background: white;
      padding: 40px;
      border-radius: 25px;
      text-align: center;
      box-shadow: 0 25px 50px rgba(0,0,0,0.25);
      animation: zoomIn 1.5s ease;
    }

    .card h1 {
      color: #ff4d6d;
      font-size: 36px;
    }

    .card p {
      font-size: 18px;
      color: #444;
      margin-top: 10px;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    @keyframes zoomIn {
      from { transform: scale(0.7); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }
  </style>
</head>
<body>

  <div class="enter-screen" id="enterScreen">
    <h1>For You, Sanjuu 💖</h1>
    <button class="enter-btn" onclick="enterPage()">Tap to Enter ✨</button>
  </div>

  <div class="card" id="card">
    <h1>Happy Birthday Sanjuu 🎂</h1>
    <p>You are not just my girlfriend,</p>
    <p>you are my happiness, my peace, and my favorite person.</p>
    <p>Thank you for making my life more beautiful just by being in it ❤️</p>
    <p><b>I love you, always.</b></p>
  </div>

  <!-- Background Music -->
  <audio id="music" loop>
    <source src="music.mp3" type="audio/mpeg">
  </audio>

  <script>
    function enterPage() {
      document.getElementById("enterScreen").style.display = "none";
      document.getElementById("card").style.display = "block";
      document.getElementById("music").play();
    }
  </script>

</body>
</html>
