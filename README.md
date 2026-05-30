 Anniversary
3 years
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy 3rd Anniversary ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff4d6d,#ff758f,#ffb3c1);
    overflow:hidden;
}

.container{
    perspective:1000px;
}

.card{
    width:350px;
    height:500px;
    position:relative;
    transform-style:preserve-3d;
    animation:rotate 10s infinite linear;
}

@keyframes rotate{
    from{transform:rotateY(0deg);}
    to{transform:rotateY(360deg);}
}

.front{
    position:absolute;
    width:100%;
    height:100%;
    background:rgba(255,255,255,0.15);
    backdrop-filter:blur(10px);
    border-radius:20px;
    text-align:center;
    padding:20px;
    color:white;
    box-shadow:0 0 30px rgba(255,255,255,0.4);
}

.front img{
    width:200px;
    height:200px;
    border-radius:50%;
    object-fit:cover;
    border:4px solid white;
    margin-top:20px;
}

h1{
    margin-top:20px;
    font-size:32px;
}

h2{
    margin-top:10px;
    color:#fff8dc;
}

p{
    margin-top:20px;
    line-height:1.6;
    font-size:18px;
}

/* Floating Hearts */

.heart{
    position:absolute;
    color:white;
    font-size:25px;
    animation:float 6s linear infinite;
}

@keyframes float{
    0%{
        transform:translateY(100vh);
        opacity:1;
    }
    100%{
        transform:translateY(-100px);
        opacity:0;
    }
}
</style>
</head>
<body>

<div class="container">
    <div class="card">
        <div class="front">

            <!-- Replace image URL with your photo -->
            <img src="https://images.unsplash.com/photo-1516589178581-6cd7833ae3b2?w=500" alt="Couple">

            <h1>❤️ Happy Anniversary ❤️</h1>
            <h2>3 Years Together</h2>

            <p>
                Three beautiful years of love,
                trust, laughter and unforgettable memories.
                Thank you for being the best part of my life.
                Forever and Always ❤️
            </p>

        </div>
    </div>
</div>

<!-- Background Music -->
<audio autoplay loop>
    <source src="yourmusic.mp3" type="audio/mpeg">
</audio>

<script>

// Floating Hearts
function createHeart(){
    const heart=document.createElement('div');
    heart.classList.add('heart');
    heart.innerHTML='❤️';

    heart.style.left=Math.random()*100+'vw';
    heart.style.animationDuration=(Math.random()*3+3)+'s';

    document.body.appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },6000);
}

setInterval(createHeart,300);

</script>

</body>
</html>
