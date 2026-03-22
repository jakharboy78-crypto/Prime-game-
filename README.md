# Prime-game-<!DOCTYPE html>
<html>
<head>
  <title>Color Prediction Game</title>
  <style>
    body { text-align: center; font-family: Arial; }
    button { padding: 10px 20px; margin: 10px; }
  </style>
</head>
<body>

<h1>🎮 Color Prediction Game</h1>

<button onclick="play('Red')">Red</button>
<button onclick="play('Green')">Green</button>
<button onclick="play('Blue')">Blue</button>

<h2 id="result"></h2>

<script>
function play(userChoice) {
  const colors = ["Red","Green","Blue"];
  const result = colors[Math.floor(Math.random()*3)];

  if(userChoice === result){
    document.getElementById("result").innerText = "✅ You Win! Result: " + result;
  } else {
    document.getElementById("result").innerText = "❌ You Lose! Result: " + result;
  }
}
</script>

</body>
</html>
