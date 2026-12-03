<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LUMINA - Digital Clock</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #09091f, #25104b, #101d40);
    color: white;
    overflow: hidden;
}

body::before {
    content: "";
    position: fixed;
    width: 350px;
    height: 350px;
    background: #a855f7;
    filter: blur(130px);
    opacity: .5;
    top: -100px;
    left: -100px;
}

body::after {
    content: "";
    position: fixed;
    width: 350px;
    height: 350px;
    background: #06b6d4;
    filter: blur(130px);
    opacity: .4;
    bottom: -100px;
    right: -100px;
}

.clock-box {
    position: relative;
    z-index: 1;
    width: 90%;
    max-width: 520px;
    padding: 45px 25px;
    text-align: center;
    border: 1px solid rgba(255,255,255,.2);
    border-radius: 25px;
    background: rgba(255,255,255,.08);
    backdrop-filter: blur(20px);
    box-shadow: 0 0 40px rgba(168,85,247,.2);
}

.logo {
    color: #c4b5fd;
    letter-spacing: 8px;
    font-size: 14px;
    margin-bottom: 25px;
}

#greeting {
    color: #c4b5fd;
    font-size: 18px;
    margin-bottom: 15px;
}

#clock {
    font-size: clamp(42px, 10vw, 65px);
    font-weight: bold;
    letter-spacing: 3px;
    text-shadow: 0 0 20px #a855f7;
}

#ampm {
    font-size: 18px;
    color: #67e8f9;
}

#date {
    margin-top: 20px;
    color: #ddd6fe;
    font-size: 17px;
}

#day {
    margin-top: 8px;
    color: #67e8f9;
    letter-spacing: 3px;
}

.controls {
    margin-top: 30px;
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
}

button {
    padding: 12px 18px;
    border: 1px solid #a78bfa;
    border-radius: 25px;
    color: white;
    background: rgba(168,85,247,.2);
    cursor: pointer;
    transition: .3s;
}

button:hover {
    background: #7c3aed;
    transform: translateY(-3px);
}

.footer {
    margin-top: 30px;
    font-size: 12px;
    color: #aaa;
    letter-spacing: 2px;
}

.light {
    background: linear-gradient(135deg,#fce7f3,#ddd6fe,#cffafe);
    color: #25104b;
}

.light .clock-box {
    background: rgba(255,255,255,.6);
}

.light #date,
.light .logo,
.light #greeting {
    color: #6d28d9;
}

.light .footer {
    color: #555;
}
</style>
</head>

<body>

<div class="clock-box">

    <div class="logo">✦ L U M I N A ✦</div>

    <div id="greeting">Welcome!</div>

    <div>
        <span id="clock">00:00:00</span>
        <span id="ampm">AM</span>
    </div>

    <div id="date"></div>
    <div id="day"></div>

    <div class="controls">
        <button onclick="changeFormat()">
            12H / 24H
        </button>

        <button onclick="changeTheme()">
            ☀ Theme
        </button>
    </div>

    <div class="footer">
        TIME IS YOURS • MAKE IT COUNT
    </div>

</div>

<script>

let is24Hour = false;

function updateClock() {

    let now = new Date();

    let hours = now.getHours();
    let minutes = now.getMinutes();
    let seconds = now.getSeconds();

    let ampm = hours >= 12 ? "PM" : "AM";

    let displayHours = is24Hour
        ? hours
        : (hours % 12 || 12);

    let h = String(displayHours).padStart(2, "0");
    let m = String(minutes).padStart(2, "0");
    let s = String(seconds).padStart(2, "0");

    document.getElementById("clock").textContent =
        `${h}:${m}:${s}`;

    document.getElementById("ampm").textContent =
        is24Hour ? "" : ampm;

    let greeting = "Good Evening!";

    if (hours < 12) {
        greeting = "Good Morning! ☀";
    } else if (hours < 17) {
        greeting = "Good Afternoon! 🌸";
    } else {
        greeting = "Good Evening! 🌙";
    }

    document.getElementById("greeting").textContent =
        greeting;

    document.getElementById("date").textContent =
        now.toLocaleDateString("en-IN", {
            day: "numeric",
            month: "long",
            year: "numeric"
        });

    document.getElementById("day").textContent =
        now.toLocaleDateString("en-IN", {
            weekday: "long"
        }).toUpperCase();
}

function changeFormat() {
    is24Hour = !is24Hour;
    updateClock();
}

function changeTheme() {
    document.body.classList.toggle("light");
}

updateClock();
setInterval(updateClock, 1000);

</script>

</body>
</html>
