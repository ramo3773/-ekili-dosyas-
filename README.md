# -ekili-dosyas-
Çekiliş dosyası 1. Deneme 
<!DOCTYPE html><html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Çekiliş Uygulaması</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f3f4f6;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .container {
      background: white;
      padding: 20px;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
      width: 95%;
      max-width: 400px;
    }
    h1 {
      text-align: center;
    }
    input {
      width: 70%;
      padding: 8px;
      border-radius: 10px;
      border: 1px solid #ccc;
    }
    button {
      padding: 8px 12px;
      border-radius: 10px;
      border: none;
      cursor: pointer;
      margin-top: 5px;
    }
    .primary {
      background: #2563eb;
      color: white;
      width: 100%;
      margin-top: 10px;
    }
    .secondary {
      background: #e5e7eb;
      width: 100%;
      margin-top: 10px;
    }
    .list {
      max-height: 120px;
      overflow-y: auto;
      margin-top: 10px;
    }
    .list-item {
      background: #f1f5f9;
      padding: 6px;
      border-radius: 8px;
      margin-bottom: 5px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .winner {
      text-align: center;
      font-weight: bold;
      font-size: 18px;
      margin-top: 15px;
    }
  </style>
</head>
<body><div class="container">
  <h1>🎉 Çekiliş</h1>  <div style="display:flex; gap:5px;">
    <input type="text" id="nameInput" placeholder="İsim gir">
    <button onclick="addName()">Ekle</button>
  </div>  <div class="list" id="nameList"></div><button class="primary" onclick="draw()">Çekiliş Yap 🎲</button>

  <div class="winner" id="winner"></div>
  <button class="secondary" onclick="resetAll()">Sıfırla</button>
</div><script>
  let names = [];

  function addName() {
    const input = document.getElementById('nameInput');
    const name = input.value.trim();
    if (name === '') return;
    names.push(name);
    input.value = '';
    renderList();
  }

  function renderList() {
    const list = document.getElementById('nameList');
    list.innerHTML = '';
    names.forEach((n, i) => {
      list.innerHTML += `<div class="list-item">${n} <button onclick="removeName(${i})">❌</button></div>`;
    });
  }

  function removeName(index) {
    names.splice(index, 1);
    renderList();
  }

  function draw() {
    if (names.length === 0) return;
    let count = 0;
    const winnerDiv = document.getElementById('winner');
    const interval = setInterval(() => {
      const random = Math.floor(Math.random() * names.length);
      winnerDiv.innerText = "Seçiliyor... " + names[random];
      count++;
      if (count > 15) {
        clearInterval(interval);
        const final = names[Math.floor(Math.random() * names.length)];
        winnerDiv.innerText = "🏆 Kazanan: " + final;
      }
    }, 100);
  }

  function resetAll() {
    names = [];
    document.getElementById('winner').innerText = '';
    renderList();
  }
</script></body>
</html>
