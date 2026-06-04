<!DOCTYPE html>
<html>
<head>
<title>ModPlanner</title>

<style>
body{
    font-family: Arial;
    background:#111;
    color:white;
    display:flex;
    justify-content:center;
    padding:20px;
}

.container{
    width:320px;
    background:#1b1b1b;
    padding:20px;
    border-radius:10px;
}

input{
    width:100%;
    padding:10px;
    margin:5px 0 10px 0;
    border:none;
    border-radius:6px;
}

button{
    width:100%;
    padding:10px;
    border:none;
    border-radius:6px;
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
    let wheels = document.getElementById("wheels").value || 0;
    let suspension = document.getElementById("suspension").value || 0;
    let bodykit = document.getElementById("bodykit").value || 0;
    let paint = document.getElementById("paint").value || 0;
    let exhaust = document.getElementById("exhaust").value || 0;

    let total =
        Number(wheels) +
        Number(suspension) +
        Number(bodykit) +
        Number(paint) +
        Number(exhaust);

    document.getElementById("result").innerText = "RM " + total;
}
</script>

</body>
</html>
