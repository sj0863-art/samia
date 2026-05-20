<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Survive Middle School Simulator</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <div id="game">
    <h1>🏫 Survive Middle School Simulator</h1>

    <div id="stats">
      <p>Stress: <span id="stress">0</span></p>
      <p>Sleep: <span id="sleep">100</span></p>
    </div>

    <div id="hallway"></div>

    <div id="buttons">
      <button onclick="explore()">Explore Hallway</button>
      <button onclick="rest()">Sleep in Class</button>
      <button onclick="runAway()">Run</button>
    </div>

    <p id="message">The school feels... wrong.</p>
  </div>

  <script src="script.js"></script>
</body>
</html>body {
  margin: 0;
  padding: 0;
  background: black;
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
}

#game {
  padding: 20px;
}

h1 {
  color: red;
  text-shadow: 0 0 10px red;
}

#hallway {
  width: 80%;
  height: 300px;
  margin: 20px auto;
  background: url('https://images.unsplash.com/photo-1509062522246-3755977927d7?q=80&w=1200&auto=format&fit=crop') center/cover;
  border: 4px solid white;
  box-shadow: 0 0 20px red;
}

button {
  padding: 12px 20px;
  margin: 10px;
  border: none;
  background: darkred;
  color: white;
  cursor: pointer;
  font-size: 16px;
  transition: 0.2s;
}

button:hover {
  background: red;
  transform: scale(1.05);
}

#message {
  margin-top: 20px;
  font-size: 20px;
  color: lightgray;
}let stress = 0;
  if (stress >= 100) {
    document.getElementById("message").innerText = "YOU LOST YOUR MIND. GAME OVER.";
    document.body.style.background = "darkred";
  }

  if (sleep <= 0) {
    document.getElementById("message").innerText = "You collapsed from exhaustion.";
  }
}

function explore() {
  let randomMessage = messages[Math.floor(Math.random() * messages.length)];

  stress += Math.floor(Math.random() * 20) + 5;
  sleep -= 10;

  document.getElementById("message").innerText = randomMessage;

  flashScreen();
  updateStats();
}

function rest() {
  sleep += 20;
  stress -= 10;

  if (sleep > 100) sleep = 100;
  if (stress < 0) stress = 0;

  document.getElementById("message").innerText = "You pretended to listen in class while sleeping.";

  updateStats();
}

function runAway() {
  document.getElementById("message").innerText = "You run through the hallway while something chases you.";

  stress += 15;
  sleep -= 15;

  shakeScreen();
  updateStats();
}

function flashScreen() {
  document.body.style.background = "white";

  setTimeout(() => {
    document.body.style.background = "black";
  }, 100);
}

function shakeScreen() {
  document.body.classList.add("shake");

  setTimeout(() => {
    document.body.classList.remove("shake");
  }, 500);
}
