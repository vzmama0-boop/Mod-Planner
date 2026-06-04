<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ModPlanner</title>

<style>
body{
    font-family: Arial;
    background:#111;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    margin:0;
}

.container{
    background:#1b1b1b;
    padding:20px;
    border-radius:12px;
    width:320px;
}

input{
    width:100%;
    padding:10px;
    margin:5px 0 10px 0;
    border-radius:6px;
    border:none;
}

button{
    width:100%;
    padding:10px;
    border:none;
    border-radius:6px;
    cursor:pointer;
    background:white;
    color:black;
    font-weight:bold;
}

.result{
    margin-top:15px;
    text-align:center;
    font-size:20px;
}
</style>
</head>

<body>

<div class="container">
    <h2>🚗 ModPlanner</h2>

    <label>Wheels</label>
    <input id="wheels" type="number">

    <label>Suspension</label>
    <input id="suspension" type="number">

    <label>Bodykit</label>
    <input id="bodykit" type="number">

    <label>Paint</label>
    <input id="paint" type="number">

    <label>Exhaust</label>
    <input id="exhaust" type="number">

    <button onclick="calc()">Calculate</button>

    <div class="result" id="result">RM 0</div>
</div>

<script>
function calc(){
    let wheels = Number(document.getElementById("wheels").value || 0);
    let suspension = Number(document.getElementById("suspension").value || 0);
    let bodykit = Number(document.getElementById("bodykit").value || 0);
    let paint = Number(document.getElementById("paint").value || 0);
    let exhaust = Number(document.getElementById("exhaust").value || 0);

    let total = wheels + suspension + bodykit + paint + exhaust;

    document.getElementById("result").innerText = "RM " + total;
}
</script>

</body>
</html>
