<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy Birthday Sayang ❤️</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
      font-family: 'Arial', sans-serif;
      text-align: center;
      color: white;
      overflow: hidden;
    }
    .container {
      padding-top: 50px;
    }
    h1 {
      font-size: 2.5em;
      animation: detak 1.5s infinite;
      text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
    }
    @keyframes detak {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.1); }
    }
    .card {
      background: rgba(255, 255, 255, 0.2);
      padding: 30px;
      border-radius: 20px;
      width: 85%;
      max-width: 500px;
      margin: 20px auto;
      backdrop-filter: blur(10px);
      box-shadow: 0 8px 32px rgba(0,0,0,0.2);
    }
    button {
      background: #ff4d6d;
      color: white;
      border: none;
      padding: 15px 30px;
      font-size: 1.1em;
      border-radius: 50px;
      cursor: pointer;
      margin-top: 20px;
    }
    .balon {
      position: absolute;
      bottom: -100px;
      font-size: 3em;
      animation: naik 6s infinite;
    }
    @keyframes naik {
      to { bottom: 110%; transform: rotate(360deg); }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Happy Birthday [Zahra sayang]! 🎉🎂</h1>
    <div class="card">
      <p>Selamat ulang tahun ke-[19] ya sayang ❤️</p>
      <p>Di hari spesial ini aku mau bilang makasih...</p>
      <p>Makasih udah jadi <b>semangat</b> aku tiap hari.</p>
      <p>Makasih udah bertahan dan berjuang sejauh ini. Aku bangga banget sama kamu.</p>
      <p>Semoga di umur baru ini semua doa dan kerja keras kamu dibalas indah.</p>
      <p>Aku bakal selalu ada buat support kamu, apapun yang terjadi.</p>
      <p><b>I LOVE YOU 3000</b></p>
    </div>
    <button onclick="alert('Peluk dari jauh ❤️ Muach!')">Klik buat peluk aku</button>
  </div>

  <script>
    // Bikin balon terbang
    for(let i=0; i<10; i++){
      let balon = document.createElement('div');
      balon.className = 'balon';
      balon.innerHTML = '🎈';
      balon.style.left = Math.random() * 100 + '%';
      balon.style.animationDelay = Math.random() * 5 + 's';
      document.body.appendChild(balon);
    }
  </script>
</body>
</html>
