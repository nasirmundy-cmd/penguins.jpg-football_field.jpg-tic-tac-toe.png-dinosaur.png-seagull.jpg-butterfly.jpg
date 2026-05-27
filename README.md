<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CSS3 Image Effects</title>

<style>

body{
    background:#e9e9e9;
    font-family:Arial, sans-serif;
    text-align:center;
    padding:30px;
}

h1{
    margin-bottom:40px;
}

.gallery{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:30px;
}

.card{
    width:300px;
    height:200px;
    overflow:hidden;
    position:relative;
    border-radius:20px;
    background:white;
    box-shadow:0 5px 15px rgba(0,0,0,0.3);
}

/* ---------------- PENGUINS ---------------- */

.penguins{
    width:100%;
    height:100%;
    object-fit:cover;

    filter:
        sepia(30%)
        brightness(110%)
        contrast(120%)
        drop-shadow(0 0 10px black);

    border-radius:50%;
}

/* ---------------- FOOTBALL FIELD ---------------- */

.field{
    width:100%;
    height:100%;
    object-fit:cover;
}

.overlay{
    position:absolute;
    top:20px;
    left:50px;
    width:200px;
    opacity:0.7;

    filter:
        invert(100%)
        drop-shadow(0 0 8px yellow);
}

/* ---------------- DINOSAUR ---------------- */

.dino{
    width:100%;
    height:100%;
    object-fit:contain;

    filter:
        hue-rotate(180deg)
        saturate(200%)
        drop-shadow(0 0 15px blue);

    transform:rotate(-8deg) scale(1.1);
}

/* ---------------- BIRD ---------------- */

.bird{
    width:100%;
    height:100%;
    object-fit:cover;

    filter:
        grayscale(100%)
        blur(1px);

    transform:skewX(-10deg);

    border:5px solid white;
}

/* ---------------- BUTTERFLY ---------------- */

.butterfly{
    width:100%;
    height:100%;
    object-fit:cover;

    filter:
        saturate(220%)
        contrast(120%)
        brightness(110%);

    box-shadow:
        0 0 20px purple,
        0 0 40px blue,
        0 0 60px pink;
}

/* ---------------- STAGE ---------------- */

.stage{
    background:
        radial-gradient(circle,
        rgba(255,255,255,0.9) 0%,
        rgba(255,255,255,0) 40%),
        linear-gradient(to bottom,
        darkred,
        black);

    display:flex;
    justify-content:center;
    align-items:center;
}

.stage-text{
    color:white;
    font-size:32px;
    font-weight:bold;

    text-shadow:
        0 0 10px white,
        0 0 20px red,
        0 0 30px red;
}

</style>
</head>

<body>

<h1>CSS3 Image Projects</h1>

<div class="gallery">

    <!-- Penguins -->
    <div class="card">
        <img src="penguins.jpg" class="penguins">
    </div>

    <!-- Football Field -->
    <div class="card">
        <img src="football_field.jpg" class="field">
        <img src="tic-tac-toe.png" class="overlay">
    </div>

    <!-- Dinosaur -->
    <div class="card">
        <img src="dinosaur.png" class="dino">
    </div>

    <!-- Bird -->
    <div class="card">
        <img src="seagull.jpg" class="bird">
    </div>

    <!-- Butterfly -->
    <div class="card">
        <img src="butterfly.jpg" class="butterfly">
    </div>

    <!-- Stage -->
    <div class="card stage">
        <div class="stage-text">Presenting</div>
    </div>

</div>

</body>
</html>
