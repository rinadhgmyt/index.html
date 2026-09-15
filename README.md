<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ESP32 Smart Plant Watering</title>
<style>
* { box-sizing: border-box; }
body { margin: 0; font-family: Arial, sans-serif; background: linear-gradient(135deg, #071b2b, #063b35, #102d1b); color: white; min-height: 100vh; }
.container { max-width: 1100px; margin: auto; padding: 20px; }
.header { text-align: center; padding: 20px 10px 25px; }
.header h1 { font-size: 32px; margin: 0; color: #75ff9b; }
.header p { margin-top: 8px; color: #75ff9b; font-weight: bold; font-size: 18px; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 18px; }
.card { background: rgba(255, 255, 255, 0.08); border: 1px solid rgba(255, 255, 255, 0.12); border-radius: 24px; padding: 22px; text-align: center; backdrop-filter: blur(10px); box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25); }
.card h2 { margin-top: 0; font-size: 20px; }
.gauge { width: 155px; height: 155px; margin: 15px auto; border-radius: 50%; display: flex; align-items: center; justify-content: center; background: conic-gradient(var(--gaugeColor) 0deg, var(--gaugeColor) var(--angle), rgba(255, 255, 255, 0.12) var(--angle), rgba(255, 255, 255, 0.12) 360deg); position: relative; }
.gauge::before { content: ""; position: absolute; width: 115px; height: 115px; border-radius: 50%; background: #10242b; }
.gaugeText { position: relative; z-index: 2; font-size: 28px; font-weight: bold; }
.status { font-size: 25px; font-weight: bold; margin: 15px; }
.statusOn { color: #63ff8a; }
.statusOff { color: #ff6870; }
button { border: none; border-radius: 14px; padding: 13px 20px; margin: 5px; font-size: 15px; font-weight: bold; cursor: pointer; color: white; transition: transform 0.15s, opacity 0.15s; }
button:hover { transform: translateY(-2px); opacity: 0.9; }
button:active { transform: scale(0.96); }
.green { background: linear-gradient(135deg, #19c75b, #078f43); }
.red { background: linear-gradient(135deg, #ff5757, #bd2635); }
.blue { background: linear-gradient(135deg, #448aff, #2556cf); }
.orange { background: linear-gradient(135deg, #ffae42, #e46c16); }
.modeBox { padding: 18px; border-radius: 18px; background: rgba(0, 0, 0, 0.20); margin: 10px 0 15px; }
.modeText { font-size: 22px; font-weight: bold; }
.activeMode { border: 2px solid #63ff8a; box-shadow: 0 0 20px rgba(50, 255, 100, 0.20); }
.slider { width: 90%; height: 10px; margin: 20px auto; cursor: pointer; }
.thresholdValue { font-size: 40px; font-weight: bold; color: #75ff9b; margin: 10px; }
.footer { text-align: center; margin-top: 25px; padding: 15px; color: #75ff9b; font-size: 16px; font-weight: bold; }
</style>
<script>
let mockData = {
  moisture: 0,
  temperature: 0,
  humidity: 0,
  pump: false,
  auto: false,
  threshold: 35
};

function renderDashboard() {
  document.getElementById("moisture").innerHTML = mockData.moisture + "%";
  document.getElementById("moistureGauge").style.setProperty("--angle", (mockData.moisture * 3.6) + "deg");
  
  document.getElementById("temperature").innerHTML = mockData.temperature.toFixed(1) + " C";
  let tempPercent = Math.min(Math.max((mockData.temperature / 50) * 100, 0), 100);
  document.getElementById("temperatureGauge").style.setProperty("--angle", (tempPercent * 3.6) + "deg");
  
  document.getElementById("humidity").innerHTML = mockData.humidity.toFixed(1) + "%";
  document.getElementById("humidityGauge").style.setProperty("--angle", (mockData.humidity * 3.6) + "deg");

  let pump = document.getElementById("pumpStatus");
  if (mockData.pump) {
    pump.innerHTML = "PUMP ON";
    pump.className = "status statusOn";
  } else {
    pump.innerHTML = "PUMP OFF";
    pump.className = "status statusOff";
  }

  let currentMode = document.getElementById("currentMode");
  if (mockData.auto) {
    currentMode.innerHTML = "AUTOMATIC MODE";
    currentMode.style.color = "#64a5ff";
  } else {
    currentMode.innerHTML = "MANUAL MODE";
    currentMode.style.color = "#ffb85c";
  }

  document.getElementById("threshold").innerHTML = mockData.threshold + "%";
  document.getElementById("thresholdSlider").value = mockData.threshold;
}

function setPump(state) {
  mockData.pump = state;
  mockData.auto = false;
  renderDashboard();
}

function setMode(auto) {
  mockData.auto = auto;
  if (!auto) mockData.pump = false;
  renderDashboard();
}

function changeThreshold(val) {
  mockData.threshold = val;
  renderDashboard();
}

window.onload = renderDashboard;
</script>
</head>
<body>
<div class="container">
<div class="header">
  <h1>ESP32 Smart Plant Watering</h1>
  <p>Invented by RINADH</p>
</div>
<div class="grid">
  <div class="card">
    <h2>Soil Moisture</h2>
    <div id="moistureGauge" class="gauge" style="--angle:0deg;--gaugeColor:#39e878;">
      <div id="moisture" class="gaugeText">0%</div>
    </div>
  </div>
  <div class="card">
    <h2>Temperature</h2>
    <div id="temperatureGauge" class="gauge" style="--angle:0deg;--gaugeColor:#ff914d;">
      <div id="temperature" class="gaugeText">0 C</div>
    </div>
  </div>
  <div class="card">
    <h2>Air Humidity</h2>
    <div id="humidityGauge" class="gauge" style="--angle:0deg;--gaugeColor:#4da6ff;">
      <div id="humidity" class="gaugeText">0%</div>
    </div>
  </div>
  <div class="card">
    <h2>Water Pump</h2>
    <div id="pumpStatus" class="status statusOff">PUMP OFF</div>
    <button class="green" onclick="setPump(true)">PUMP ON</button>
    <button class="red" onclick="setPump(false)">PUMP OFF</button>
  </div>
  <div class="card">
    <h2>Current Mode</h2>
    <div id="currentModeBox" class="modeBox activeMode">
      <div id="currentMode" class="modeText">MANUAL MODE</div>
    </div>
    <button class="blue" onclick="setMode(true)">AUTO MODE</button>
    <button class="orange" onclick="setMode(false)">MANUAL MODE</button>
  </div>
  <div class="card">
    <h2>Automatic Threshold</h2>
    <div id="threshold" class="thresholdValue">35%</div>
    <input type="range" id="thresholdSlider" class="slider" min="0" max="100" value="35" oninput="changeThreshold(this.value)">
  </div>
</div>
<div class="footer">Invented by RINADH</div>
</div>
</body>
</html>
