<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Valentine 💖</title>

<style>
body {
  margin: 0;
  height: 100vh;
  background: pink;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

.container {
  text-align: center;
}

h1 {
  font-size: 40px;
  color: #b30059;
}

button {
  font-size: 22px;
  padding: 12px 30px;
  margin: 20px;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  transition: 0.3s;
}

#yesBtn {
  background: #ff3366;
  color: white;
}

#noBtn {
  background: white;
  color: #ff3366;
  position: absolute;
}

canvas {
  position: fixed;
  top: 0;
  left: 0;
  display: none;
}

.thankyou {
  display: none;
  color: white;
  font-size: 50px;
  text-align: center;
  z-index: 2;
}
</style>
</head>

<body>

<div class="container" id="main">
  <h1>Neha, will you be my Valentine? 💖</h1>
  <button id="yesBtn">Yes</button>
  <button id="noBtn">No</button>
</div>

<canvas id="canvas"></canvas>

<div class="thankyou" id="thanks">
  🎆 Thank You 💕 🎆
</div>

<!-- Romantic background music -->
<audio id="bgMusic" loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_9b6cbb9e75.mp3" type="audio/mpeg">
</audio>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const main = document.getElementById("main");
const canvas = document.getElementById("canvas");
const thanks = document.getElementById("thanks");
const music = document.getElementById("bgMusic");

const texts = [
  "Are you sure?",
  "Really?",
  "Try again!",
  "Haha nice try 😏",
  "No escape!",
  "You can't escape love ♥"
];

let index = 0;

// Move No button
function moveNo() {
  noBtn.innerText = texts[index % texts.length];
  index++;
  const x = Math.random() * (window.innerWidth - 150);
  const y = Math.random() * (window.innerHeight - 100);
  noBtn.style.left = x + "px";
  noBtn.style.top = y + "px";
}

noBtn.addEventListener("click", moveNo);
noBtn.addEventListener("mouseover", moveNo);

// Canvas hearts
const ctx = canvas.getContext("2d");
let hearts = [];

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
resizeCanvas();
window.addEventListener("resize", resizeCanvas);

function createHeart() {
  hearts.push({
    x: Math.random() * canvas.width,
    y: canvas.height + 20,
    size: Math.random() * 20 + 10,
    speed: Math.random() * 2 + 1
  });
}

function drawHearts() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.fillStyle = "red";

  hearts.forEach((h, i) => {
    ctx.beginPath();
    ctx.moveTo(h.x, h.y);
    ctx.arc(h.x - h.size / 2, h.y, h.size / 2, 0, Math.PI);
    ctx.arc(h.x + h.size / 2, h.y, h.size / 2, 0, Math.PI);
    ctx.lineTo(h.x, h.y + h.size);
    ctx.fill();

    h.y -= h.speed;
    if (h.y < -50) hearts.splice(i, 1);
  });

  requestAnimationFrame(drawHearts);
}

// Yes button
yesBtn.addEventListener("click", () => {
  main.style.display = "none";
  canvas.style.display = "block";
  thanks.style.display = "block";

  music.volume = 0.6;
  music.play();

  setInterval(createHeart, 200);
  drawHearts();
});
</script>

</body>
</html>
<audio id="bgMusic" loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_9b6cbb9e75.mp3" type="audio/mpeg">
</audio>
