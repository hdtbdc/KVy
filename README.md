<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Chúc người yêu thi thật tốt ✨</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      min-height: 100vh;
      background: linear-gradient(160deg, #a1c4fd 0%, #c2e9fb 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      position: relative;
      overflow-x: hidden;
    }

    .card {
      background: rgba(255, 255, 255, 0.94);
      border-radius: 26px;
      padding: 32px 24px;
      max-width: 390px;
      width: 100%;
      text-align: center;
      box-shadow: 0 14px 32px rgba(31, 64, 104, 0.14);
      z-index: 2;
    }

    .badge {
      display: inline-block;
      background: #e7f1ff;
      color: #1d5bbf;
      font-size: 13px;
      font-weight: 600;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 16px;
    }

    .icon {
      font-size: 56px;
      margin-bottom: 14px;
      display: block;
    }

    h1 {
      color: #1e293b;
      font-size: 22px;
      line-height: 1.4;
      margin-bottom: 12px;
    }

    .message-box {
      background: #f8fafc;
      border-left: 4px solid #3b82f6;
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 22px;
      text-align: left;
    }

    #cheer-text {
      color: #334155;
      font-size: 15px;
      line-height: 1.65;
      transition: opacity 0.25s ease;
    }

    .note {
      color: #64748b;
      font-size: 13.5px;
      line-height: 1.5;
      margin-bottom: 22px;
    }

    button {
      width: 100%;
      padding: 14px 20px;
      border: none;
      border-radius: 16px;
      background: #2563eb;
      color: #ffffff;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 6px 18px rgba(37, 99, 235, 0.3);
      transition: transform 0.15s ease, background 0.2s ease;
    }

    button:active {
      transform: scale(0.97);
    }

    .sparkle {
      position: fixed;
      top: -20px;
      font-size: 18px;
      pointer-events: none;
      z-index: 1;
      animation: fall linear forwards;
    }

    @keyframes fall {
      to {
        transform: translateY(110vh) rotate(360deg);
        opacity: 0;
      }
    }
  </style>
</head>
<body>

  <div class="card">
    <span class="badge">Gửi ebe chúi 💪</span>
    <span class="icon">🍀</span>
    <h1>Hít thở sâu một cái, mọi thứ sẽ ổn thôi!</h1>

    <div class="message-box">
      <p id="cheer-text">
        Dạo này e đã cố gắng rất nhiều rồi. Vào phòng thi cứ bình tĩnh đọc kỹ đề, câu dễ làm chắc tay trước, câu khó đừng để áp lực làm rối nhịp.
      </p>
    </div>

    <p class="note">
      Dù kết quả ra sao thì a vẫn luôn tự hào vì sự nỗ lực của bé. Thi xong nhớ nhắn tin cho a chúi nì lìn nho!
    </p>

    <button id="btn-next">Bấm để nhận thêm lời chúc ✨</button>
  </div>

  <script>
    const cheerList = [
      "Dạo này e đã cố gắng rất nhiều rồi. Vào phòng thi cứ bình tĩnh đọc kỹ đề, câu dễ làm chắc tay trước, câu khó đừng để áp lực làm rối nhịp.",
      "Nhớ kiểm tra lại giấy tờ, bút thước và đồng hồ trước khi ra khỏi nhà nhé. Đến sớm một chút cho đầu óc thoải mái.",
      "Gặp câu nào hơi lạ cũng đừng hoảng, bỏ qua đánh dấu rồi quay lại sau. Giữ nhịp thở đều là thắng một nửa rồi.",
      "a gửi kèm một cục may mắn nhỏ ở đây. Làm bài thật tự tin và nhớ nghỉ ngơi đủ giấc trước giờ thi nhé!"
    ];

    const cheerText = document.getElementById("cheer-text");
    const btnNext = document.getElementById("btn-next");
    let index = 0;

    function spawnSparkle() {
      const symbols = ["✨", "🍀", "💙", "⭐"];
      const el = document.createElement("span");
      el.className = "sparkle";
      el.innerText = symbols[Math.floor(Math.random() * symbols.length)];
      el.style.left = Math.random() * 100 + "vw";
      el.style.animationDuration = (3.5 + Math.random() * 2.5) + "s";
      document.body.appendChild(el);

      setTimeout(() => {
        el.remove();
      }, 6000);
    }

    // Thả nhẹ vài hạt rơi mỗi 900ms
    setInterval(spawnSparkle, 900);

    btnNext.addEventListener("click", () => {
      index = (index + 1) % cheerList.length;
      cheerText.style.opacity = 0;

      setTimeout(() => {
        cheerText.innerText = cheerList[index];
        cheerText.style.opacity = 1;
      }, 180);

      // Bấm nút thì thả thêm mấy hạt chúc mừng ngay lập tức
      for (let i = 0; i < 6; i++) {
        setTimeout(spawnSparkle, i * 100);
      }
    });
  </script>

</body>
</html>
