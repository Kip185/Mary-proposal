<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>For Mary ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #ff758c, #ff7eb3);
      color: white;
      text-align: center;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .card {
      background: rgba(0,0,0,0.3);
      padding: 30px;
      border-radius: 20px;
      max-width: 500px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.3);
    }
    h1 {
      font-size: 2.5em;
      margin-bottom: 10px;
    }
    p {
      font-size: 1.2em;
      line-height: 1.6;
    }
    .heart {
      font-size: 3em;
      animation: beat 1s infinite;
    }
    @keyframes beat {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.2); }
    }
    button {
      margin-top: 20px;
      padding: 12px 25px;
      font-size: 1.1em;
      border: none;
      border-radius: 25px;
      background: #ff3366;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background: #ff1f5a;
    }
  </style>
</head>
<body>

  <div class="card">
    <div class="heart">❤️</div>
    <h1>Mary</h1>
    <p>
      From the moment you came into my life, everything felt brighter and more meaningful.
      Your smile, your kindness, and the way you make me feel happy mean more to me than words can say.
    </p>
    <p>
      I don’t want to imagine my days without you, and I’d love to keep creating beautiful memories together.
    </p>
    <h2>Mary, will you be my girlfriend?</h2>
    <button onclick="alert('I hope your answer is YES ❤️')">Yes 💕</button>
  </div>

</body>
</html>
