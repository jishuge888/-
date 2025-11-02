<!DOCTYPE html>
<html lang="zh">
<head>
  <meta charset="UTF-8">
  <title>恐怖的我爱你</title>
  <style>
    body {
      background: #000 url('https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=1200&q=80') center center / cover no-repeat;
      min-height: 100vh;
      margin: 0;
      overflow: hidden;
    }
    .overlay {
      position: fixed;
      top: 0; left: 0;
      width: 100vw; height: 100vh;
      background: rgba(0,0,0,0.7);
      z-index: 1;
      pointer-events: none;
    }
    .message-container {
      position: absolute;
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      font-family: 'Fira Mono', 'Consolas', monospace;
      color: #ff3434;
      font-size: 3em;
      text-shadow: 0 0 30px #ff3434, 0 0 5px #fff;
      letter-spacing: 0.1em;
      z-index: 2;
      animation: flicker 0.3s infinite alternate;
      white-space: pre-line;
      text-align: center;
      opacity: 0.85;
    }
    @keyframes flicker {
      0% { opacity: 0.8; filter: blur(0px);}
      50% { opacity: 0.6; filter: blur(1px);}
      100% { opacity: 1; filter: blur(2px);}
    }
    .typed {
      border-right: 0.19em solid #fff;
      animation: caret-blink 0.5s steps(1) infinite alternate;
    }
    @keyframes caret-blink {
      to { border-color: transparent; }
    }
    /* 恐怖气氛增强：模糊、抖动、晃动 */
    .message-container.shake {
      animation: flicker 0.3s infinite alternate, shake 0.4s infinite alternate;
    }
    @keyframes shake {
      0% { transform: translate(-50%, -50%) rotate(-1deg);}
      50% { transform: translate(-50%, -50%) rotate(2deg);}
      100% { transform: translate(-50%, -50%) rotate(-1deg);}
    }
  </style>
</head>
<body>
  <div class="overlay"></div>
  <div class="message-container" id="msg"></div>
  <audio id="creepy-sound" src="https://cdn.pixabay.com/audio/2022/10/16/audio_12b7b30c5b.mp3" loop autoplay></audio>
  <script>
    const msg = document.getElementById('msg');
    let lines = [];
    let typing = false;
    let interval = 1200; // 新一行“我爱你”出现的间隔（毫秒）

    function typeLine(line, cb) {
      typing = true;
      let i = 0;
      msg.innerHTML += '\n';
      function typeChar() {
        if (i <= line.length) {
          msg.innerHTML = lines.join('\n') + '\n' + '<span class="typed">' + line.slice(0, i) + '</span>';
          i++;
          setTimeout(typeChar, 80 + Math.random()*40);
        } else {
          lines.push(line);
          msg.innerHTML = lines.join('\n');
          typing = false;
          if (cb) cb();
        }
      }
      typeChar();
    }

    function addLine() {
      if (!typing) typeLine('我爱你', () => setTimeout(addLine, interval));
      else setTimeout(addLine, 200);
      // 抖动效果
      msg.classList.toggle('shake');
    }

    addLine();

    // 恐怖音效自动播放（部分浏览器需用户交互）
    window.addEventListener('click', () => {
      const audio = document.getElementById('creepy-sound');
      if (audio.paused) audio.play();
    });
  </script>
</body>
</html>
