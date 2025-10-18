<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Em có yêu anh không? 💝</title>
<style>
  body {
    background: linear-gradient(135deg, #ffb6c1, #ff69b4);
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    font-family: 'Comic Sans MS', cursive;
    color: #fff;
    overflow: hidden;
  }

  .gift {
    font-size: 60px;
    cursor: pointer;
    animation: bounce 1.2s infinite;
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
  }

  .question {
    display: none;
    text-align: center;
    font-size: 28px;
    margin-top: 20px;
  }

  .buttons {
    margin-top: 25px;
  }

  button {
    font-size: 20px;
    padding: 10px 25px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    margin: 10px;
    transition: 0.3s;
  }

  #yes {
    background-color: #ff1493;
    color: white;
  }

  #no {
    background-color: #ff4500;
    color: white;
    position: absolute;
  }

  /* Tim bay */
  .heart {
    position: fixed;
    color: #ff1493;
    font-size: 24px;
    animation: fly 3s linear forwards;
    user-select: none;
    pointer-events: none;
  }

  @keyframes fly {
    from {
      transform: translateY(0) scale(1);
      opacity: 1;
    }
    to {
      transform: translateY(-100vh) scale(1.5);
      opacity: 0;
    }
  }
</style>
</head>
<body>

<div class="gift" id="giftBox">🎁</div>
<div class="question" id="question">
  <p>Em có yêu anh không? 💘</p>
  <div class="buttons">
    <button id="yes">Có 💖</button>
    <button id="no">Không 😝</button>
  </div>
</div>

<script>
  const gift = document.getElementById("giftBox");
  const question = document.getElementById("question");
  const noBtn = document.getElementById("no");
  const yesBtn = document.getElementById("yes");

  // Khi nhấn vào hộp quà
  gift.addEventListener("click", () => {
    gift.style.display = "none";
    question.style.display = "block";
  });

  // Khi nhấn "Có"
  yesBtn.addEventListener("click", () => {
    question.innerHTML = "<h2>🥰 Anh cũng yêu em 💞</h2>";
    // Tạo hiệu ứng tim bay
    setInterval(() => {
      const heart = document.createElement("div");
      heart.classList.add("heart");
      heart.textContent = "💖";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.top = "100vh";
      heart.style.fontSize = Math.random() * 20 + 20 + "px";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 3000);
    }, 200);
  });

  // Khi di chuột vào "Không" thì nút chạy trốn
  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
    const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  });
</script>

</body>
</html>
