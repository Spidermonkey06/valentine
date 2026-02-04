<!DOCTYPE html>
<html>
<head>
  <title>Be My Valentine</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(to bottom, #ffd1dc, #ffe6f0);
      text-align: center;
      padding: 40px 10px;
      overflow: hidden;
      margin: 0;
    }

    h1 {
      color: #d10068;
      font-size: 32px;
    }

    #container {
      margin-top: 30px;
    }

    button {
      font-size: 20px;
      padding: 12px 22px;
      margin: 8px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    #yesBtn {
      background: #ff4da6;
      color: white;
    }

    #noBtn {
      background: #aaa;
      color: white;
      position: absolute;
    }

    #message {
      font-size: 20px;
      margin-top: 20px;
      color: #b30059;
    }

    .heart {
      position: fixed;
      top: -10px;
      font-size: 22px;
      animation: fall linear infinite;
    }

    @keyframes fall {
      to { transform: translateY(100vh); }
    }

    .gif {
      width: 180px;
      max-width: 90%;
      margin: 10px;
    }
  </style>
</head>
<body>

<h1>💘 Will you be my Valentine, <span id="crush"></span>? 💘</h1>

<div id="container">
  <button id="yesBtn">Yes ❤️</button>
  <button id="noBtn">No 😢</button>
</div>

<p id="message"></p>

<audio id="music" loop>
  <source src="https://www.bensound.com/bensound-music/bensound-love.mp3" type="audio/mp3">
</audio>

<script>
  const yourName = "Ishant";
  const crushName = "Smita";

  document.getElementById("crush").innerText = crushName;

  let noCount = 0;
  const messages = [
    "Why you don't love me? 😢",
    "Are you sure? 💔",
    "Think again... 😔",
    "Please don't say no 🥺",
    `${crushName}, my heart is breaking 💔`
  ];

  const noBtn = document.getElementById("noBtn");
  const yesBtn = document.getElementById("yesBtn");
  const message = document.getElementById("message");
  const music = document.getElementById("music");

  function moveNo() {
    const x = Math.random() * (window.innerWidth - 100);
    const y = Math.random() * (window.innerHeight - 60);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  }

  noBtn.onclick = () => {
    noCount++;
    message.innerText = messages[noCount % messages.length];

    if (noCount >= 3) {
      noBtn.style.transform = `scale(${1 - noCount * 0.1})`;
      yesBtn.style.transform = `scale(${1 + noCount * 0.15})`;
    }

    if (noCount >= 2) moveNo();

    if (noCount >= 6) {
      noBtn.style.display = "none";
      message.innerText = "Only YES is left now 😍💖";
    }
  };

  function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerText = "💖";
    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.animationDuration = Math.random() * 3 + 2 + "s";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 5000);
  }

  setInterval(createHeart, 300);

  yesBtn.onclick = () => {
    music.play();
    document.body.innerHTML = `
      <h1 style="color:#ff0066;font-size:40px;">${crushName} said YES!! 💖😍</h1>
      <p style="font-size:26px;">${yourName} & ${crushName} forever 💕</p>
      <p style="font-size:22px;">Best Valentine ever 💘</p>
      <div style="font-size:22px;">💕 💕 💕 💕 💕 💕 💕 💕 💕</div>
      <img class="gif" src="https://media.tenor.com/7VvZ4wZ5q6YAAAAC/dudu-bubu-hug.gif">
      <img class="gif" src="https://media.tenor.com/YGm8fM5QpQkAAAAC/dudu-bubu-kiss.gif">
    `;
  };
</script>

</body>
</html>
