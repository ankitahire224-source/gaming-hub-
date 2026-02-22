# gaming-hub-
<section id="arcade">
  <h2 style="text-align:center;">Arcade Games</h2>
  <div class="container">
    <div class="game-card">
      <h3>Catch the Stars</h3>
      <p>Move the basket to catch falling stars!</p>
      <canvas id="catchGame" width="300" height="400" style="background:#000; border:2px solid #fff;"></canvas>
      <a href="#" class="btn free" onclick="startGame()">Play Free</a>
    </div>
  </div>
</section>

<script>
  let canvas = document.getElementById("catchGame");
  let ctx = canvas.getContext("2d");
  let basket = { x: 120, y: 350, width: 60, height: 20 };
  let stars = [];
  let score = 0;
  let gameRunning = false;

  function drawBasket() {
    ctx.fillStyle = "orange";
    ctx.fillRect(basket.x, basket.y, basket.width, basket.height);
  }

  function drawStars() {
    ctx.fillStyle = "yellow";
    stars.forEach(star => {
      ctx.beginPath();
      ctx.arc(star.x, star.y, 10, 0, Math.PI * 2);
      ctx.fill();
    });
  }

  function updateStars() {
    stars.forEach(star => {
      star.y += 3;
      if (star.y > canvas.height) {
        star.y = 0;
        star.x = Math.random() * (canvas.width - 20);
      }
      // Collision detection
      if (
        star.y > basket.y &&
        star.x > basket.x &&
        star.x < basket.x + basket.width
      ) {
        score++;
        star.y = 0;
        star.x = Math.random() * (canvas.width - 20);
      }
    });
  }

  function drawScore() {
    ctx.fillStyle = "white";
    ctx.font = "16px Arial";
    ctx.fillText("Score: " + score, 10, 20);
  }

  function gameLoop() {
    if (!gameRunning) return;
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    drawBasket();
    drawStars();
    updateStars();
    drawScore();
    requestAnimationFrame(gameLoop);
  }

  function startGame() {
    if (!gameRunning) {
      gameRunning = true;
      stars = [
        { x: Math.random() * 280, y: 0 },
        { x: Math.random() * 280, y: -100 },
        { x: Math.random() * 280, y: -200 }
      ];
      score = 0;
      gameLoop();
    }
  }

  // Move basket with arrow keys
  document.addEventListener("keydown", e => {
    if (e.key === "ArrowLeft" && basket.x > 0) basket.x -= 20;
    if (e.key === "ArrowRight" && basket.x < canvas.width - basket.width) basket.x += 20;
  });
</script>
