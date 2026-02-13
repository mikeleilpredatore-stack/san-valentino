<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<title>San Valentino </title>

<style>
    body {
        background-color: pink;
        text-align: center;
        font-family: Arial, sans-serif;
        margin-top: 100px;
    }

    button {
        padding: 10px 20px;
        font-size: 18px;
        margin: 10px;
        cursor: pointer;
    }

    #no {
        position: absolute;
    }
</style>
</head>

<body>

<h1> Vuoi passare San Valentino con me? </h1>

<button onclick="rispostaSi()">Sì 💖</button>
<button id="no" onmouseover="spostaNo()" onclick="spostaNo()">No 😢</button>

<p id="messaggio"></p>

<script>
function rispostaSi() {
    document.getElementById("messaggio").innerHTML =
        "Ti amo! Ci vediamo sabato ;))";
}

function spostaNo() {
    var x = Math.random() * (window.innerWidth - 100);
    var y = Math.random() * (window.innerHeight - 50);

    var no = document.getElementById("no");
    no.style.left = x + "px";
    no.style.top = y + "px";
}
</script>

</body>
</html>
