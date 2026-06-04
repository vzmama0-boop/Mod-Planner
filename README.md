# Mod-Planner
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ModPlanner</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#111;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    padding:20px;
}

.container{
    width:100%;
    max-width:500px;
    background:#1b1b1b;
    padding:25px;
    border-radius:15px;
}

h1{
    text-align:center;
    margin-bottom:20px;
}

.input-group{
    margin-bottom:15px;
}

label{
    display:block;
    margin-bottom:5px;
}

input{
    width:100%;
    padding:10px;
    border:none;
    border-radius:8px;
}

button{
    width:100%;
    padding:12px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    margin-top:10px;
    font-size:16px;
}

.calculate{
    background:white;
    color:black;
}

.result{
    margin-top:20px;
    text-align:center;
}

.total{
    font-size:28px;
    font-weight:bold;
    margin-top:10px;
}
</style>
</head>
<body>

<div class="container">
    <h1>🚗 ModPlanner</h1>

    <div class="input-group">
        <label>Wheels (RM)</label>
        <input type="number" id="wheels" placeholder="2500">
    </div>

    <div class="input-group">
        <label>Suspension (RM)</label>
        <input type="number" id="suspension" placeholder="1800">
    </div>

    <div class="input-group">
        <label>Bodykit (RM)</label>
        <input type="number" id="bodykit" placeholder="1200">
    </div>

    <div class="input-group">
        <label>Paint (RM)</label>
        <input type="number" id="paint" placeholder="3000">
    </div>

    <div class="input-group">
        <label>Exhaust (RM)</label>
        <input type="number" id="exhaust" placeholder="900">
    </div>

    <button class="calculate" onclick="calculateMods()">
        Calculate Budget
    </button>

    <div class="result">
        <p>Total Build Cost</p>
        <div class="total" id="total">RM 0</div>
    </div>
</div>

<script>
function calculateMods() {
    const wheels = Number(document.getElementById("wheels").value) || 0;
    const suspension = Number(document.getElementById("suspension").value) || 0;
    const bodykit = Number(document.getElementById("bodykit").value) || 0;
    const paint = Number(document.getElementById("paint").value) || 0;
    const exhaust = Number(document.getElementById("exhaust").value) || 0;

    const total = wheels + suspension + bodykit + paint + exhaust;

    document.getElementById("total").innerText =
        "RM " + total.toLocaleString();
}
</script>

</body>
</html>
