`<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Hcoinx Drive – Web3 Racing Game</title>

<!-- Web3 -->
<script src="https://cdn.jsdelivr.net/npm/web3@1.10.0/dist/web3.min.js"></script>

<style>
body {
  font-family: Arial, sans-serif;
  background: linear-gradient(to right, #1d4350, #a43931);
  color: #fff;
  margin: 0;
  padding: 0;
}

header {
  background: #111;
  padding: 20px;
  text-align: center;
}

section {
  padding: 20px;
}

.container {
  max-width: 1200px;
  margin: auto;
}

.dashboard, .game-panel {
  background: rgba(255,255,255,0.06);
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

h1, h2 {
  color: #ffcc00;
}

canvas {
  display: block;
  margin: auto;
  background: #000;
  border-radius: 10px;
}

footer {
  background: #111;
  padding: 15px;
  text-align: center;
  font-size: 0.9em;
  color: #bbb;
}

.stat {
  font-size: 1.2em;
  color: #00ffcc;
}
</style>
</head>

<body>

<header>
  <h1>🏎️ Hcoinx Drive</h1>
  <p>Unlimited Stages · Web3 Powered · Racing Simulation</p>
</header>

<section class="container">

  <!-- WEB3 DASHBOARD -->
  <div class="dashboard">
    <h2>🔗 Web3 Token Dashboard</h2>
    <p><strong>Total Supply:</strong> <span id="supply" class="stat">Loading...</span></p>
    <p><strong>ETH Balance:</strong> <span id="ethBalance" class="stat">Loading...</span></p>
    <p><strong>Smart Contract:</strong><br/>
      <code id="contractAddress">0xYourContractAddress</code>
    </p>
  </div>

  <!-- GAME PANEL -->
  <div class="game-panel">
    <h2>🎮 Hcoinx Drive – Race Simulation</h2>
    <p>Controls: Arrow Keys to drive | Press <b>N</b> for next stage</p>
    <canvas id="gameCanvas" width="800" height="600"></canvas>
  </div>

</section>

<footer>
  Created by <strong>@hopdot</strong> (Howard Mosely) <br/>
  Contact: <a href="mailto:gmo.hc93@gmail.com" style="color:#ccc;">gmo.hc93@gmail.com</a>
</footer>

<script>
/* =========================
   HCOINX DRIVE GAME ENGINE
========================= */

const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let car = {
  x: 100, y: 300, width: 50, height: 30,
  speed: 0, acceleration: 0.25, friction: 0.05, angle: 0
};

let stage = 1;

const themes = {
  1: { name: "City Day", track: "#ddd", bg: "#f0f0f0", border: "#555" },
  2: { name: "Night Neon", track: "#222", bg: "#000", border: "#0ff" },
  3: { name: "Desert Run", track: "#e6c07b", bg: "#fceabb", border: "#8b5a2b" },
  4: { name: "Cyber Grid", track: "#111", bg: "#05021d", border: "#ff00ff" }
};

let keys = {};
document.addEventListener("keydown", e => {
  keys[e.key] = true;
  if (e.key === "n") stage++;
});
document.addEventListener("keyup", e => keys[e.key] = false);

function update() {
  if (keys.ArrowUp) car.speed += car.acceleration;
  if (keys.ArrowDown) car.speed -= car.acceleration;
  if (keys.ArrowLeft) car.angle -= 0.05;
  if (keys.ArrowRight) car.angle += 0.05;

  car.speed *= (1 - car.friction);
  car.x += Math.cos(car.angle) * car.speed;
  car.y += Math.sin(car.angle) * car.speed;
}

function drawTrack() {
  const theme = themes[((stage - 1) % 4) + 1];
  ctx.fillStyle = theme.bg;
  ctx.fillRect(0,0,800,600);

  ctx.strokeStyle = theme.border;
  ctx.lineWidth = 10;
  ctx.strokeRect(50,50,700,500);

  ctx.fillStyle = theme.track;
  ctx.fillRect(55,55,690,490);

  ctx.fillStyle = "#fff";
  ctx.font = "18px Arial";
  ctx.fillText(`Stage ${stage} – ${theme.name}`, 20, 30);
}

function drawCar() {
  ctx.save();
  ctx.translate(car.x, car.y);
  ctx.rotate(car.angle);
  ctx.fillStyle = "red";
  ctx.fillRect(-25, -15, 50, 30);
  ctx.restore();
}

function gameLoop() {
  drawTrack();
  update();
  drawCar();
  requestAnimationFrame(gameLoop);
}

gameLoop();

/* =========================
   WEB3 TOKEN DASHBOARD
========================= */

const contractAddress = "0xYourContractAddress";
const walletAddress = "0x95e3442699f4e3c8d9fdf78d2a3918203c9d7cf2";
const apiKey = "YourEtherscanAPIKey";

document.getElementById("contractAddress").innerText = contractAddress;

const abi = [{
  constant: true,
  inputs: [],
  name: "totalSupply",
  outputs: [{name:"", type:"uint256"}],
  type: "function"
}];

async function fetchETHBalance() {
  try {
    const res = await fetch(
      `https://api.etherscan.io/api?module=account&action=balance&address=${walletAddress}&tag=latest&apikey=${apiKey}`
    );
    const data = await res.json();
    document.getElementById("ethBalance").innerText =
      (data.result / 1e18).toFixed(4) + " ETH";
  } catch {
    document.getElementById("ethBalance").innerText = "Error";
  }
}

window.addEventListener("load", async () => {
  if (window.ethereum) {
    const web3 = new Web3(window.ethereum);
    await ethereum.request({ method: "eth_requestAccounts" });
    const contract = new web3.eth.Contract(abi, contractAddress);
    const supply = await contract.methods.totalSupply().call();
    document.getElementById("supply").innerText =
      web3.utils.fromWei(supply, "ether") + " TOKEN";
  } else {
    document.getElementById("supply").innerText = "MetaMask Required";
  }
  fetchETHBalance();
});
</script>

</body>
</html>
Welcome to the userid wiki!'
