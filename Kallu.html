<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Rock Jump Game</title>
<style>
  body {
    margin: 0;
    font-family: sans-serif;
    text-align: center;
    background: #87CEEB;
    overflow: hidden;
    touch-action: none;
  }
  h1 { margin: 10px 0 5px; font-size: 24px; }
  #score { font-size: 20px; font-weight: bold; }
  #game {
    position: relative;
    width: 100%;
    height: 320px;
    background: linear-gradient(#87CEEB, #e0f7ff);
    border-top: 3px solid #555;
    border-bottom: 5px solid #5b3a1a;
    overflow: hidden;
  }
  #ground {
    position: absolute;
    bottom: 0;
    width: 100%;
    height: 30px;
    background: #8B5A2B;
  }
  #rock {
    position: absolute;
    bottom: 30px;
    left: 50px;
    font-size: 55px;
    transition: bottom 0.15s;
  }
  #obstacle {
    position: absolute;
    bottom: 30px;
    right: -60px;
    font-size: 45px;
  }
  #msg {
    font-size: 22px;
    font-weight: bold;
    margin-top: 12px;
    min-height: 30px;
  }
  #jumpBtn {
    font-size: 22px;
    padding: 15px 50px;
    border: none;
    border-radius: 15px;
    background: #ff4757;
    color: white;
    margin-top: 15px;
  }
  #startBtn {
    font-size: 18px;
    padding: 12px 30px;
    border: none;
    border-radius: 12px;
    background: #2ed573;
    color: white;
    margin-top: 10px;
  }
</style>
</head>
<body>

<h1>🪨 Rock Jump Game</h1>
<div id="score">Score: 0 | Best: 0</div>

<div id="game" onclick="jump()">
  <div id="rock">🪨</div>
  <div id="obstacle">🌵</div>
  <div id="ground"></div>
</div>

<div id="msg">Start nu click pannu!</div>
<button id="startBtn" onclick="startGame()">▶ Start Game</button><br>
<button id="jumpBtn" onclick="jump()">⬆️ JUMP</button>
<p>Space / Screen-a touch panna jump aagum</p>

<script>
  let rock = document.getElementById("rock");
  let obstacle = document.getElementById("obstacle");
  let scoreEl = document.getElementById("score");
  let msg = document.getElementById("msg");

  let isJumping = false;
  let gameOver = true;
  let score = 0;
  let best = 0;
  let obstaclePos = -60;
  let speed = 5;

  function jump() {
    if (gameOver || isJumping) return;
    isJumping = true;
    let up = 0;
    let upInterval = setInterval(() => {
      up += 8;
      rock.style.bottom = (30 + up) + "px";
      if (up >= 110) {
        clearInterval(upInterval);
        let downInterval = setInterval(() => {
          up -= 8;
          rock.style.bottom = (30 + up) + "px";
          if (up <= 0) {
            clearInterval(downInterval);
            rock.style.bottom = "30px";
            isJumping = false;
          }
        }, 18);
      }
    }, 18);
  }

  function startGame() {
    gameOver = false;
    score = 0;
    speed = 5;
    obstaclePos = window.innerWidth;
    msg.innerText = "Odidu! 🏃";
    gameLoop();
  }

  function gameLoop() {
    if (gameOver) return;

    obstaclePos -= speed;
    if (obstaclePos < -60) {
      obstaclePos = window.innerWidth;
      score++;
      if (score % 5 === 0) speed += 0.7;
      if (score > best) best = score;
      scoreEl.innerText = `Score: ${score} | Best: ${best}`;
    }
    obstacle.style.right = (window.innerWidth - obstaclePos - 60) + "px";
    obstacle.style.left = "auto";
    // obstacle position fix
    obstacle.style.right = "";
    obstacle.style.left = obstaclePos + "px";

    let rockBottom = parseInt(rock.style.bottom) || 30;
    let rockLeft = 50;
    let rockRight = 110;

    if (obstaclePos > rockLeft - 40 && obstaclePos < rockRight && rockBottom < 75) {
      gameOver = true;
      msg.innerText = `Game Over! 💥 Score: ${score}`;
      return;
    }

    requestAnimationFrame(gameLoop);
  }

  document.addEventListener("keydown", (e) => {
    if (e.code === "Space") {
      e.preventDefault();
      jump();
    }
  });
</script>

</body>
</html>
