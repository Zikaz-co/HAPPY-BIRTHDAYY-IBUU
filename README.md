<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Happy Birthday, Mom! 🎂💕</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: "Segoe UI", sans-serif;
            background: linear-gradient(135deg, #ffd6e7, #fff5f8, #ffe5cc);
            color: #6b3b4d;
            text-align: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* ---------- OPENING SCREEN ---------- */

        #opening {
            position: fixed;
            inset: 0;
            background: linear-gradient(135deg, #ffc8dd, #ffe8f0);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 100;
            transition: 1s;
        }

        #opening h1 {
            font-size: 42px;
            color: #d95780;
            margin-bottom: 10px;
        }

        #opening p {
            font-size: 20px;
        }

        .gift {
            font-size: 100px;
            animation: giftBounce 1.5s infinite;
        }

        @keyframes giftBounce {
            0%, 100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-15px);
            }
        }

        .open-button {
            margin-top: 25px;
            padding: 15px 35px;
            border: none;
            border-radius: 30px;
            background: #e96b91;
            color: white;
            font-size: 18px;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(200, 80, 120, 0.25);
            transition: 0.3s;
        }

        .open-button:hover {
            transform: scale(1.08);
            background: #d95780;
        }


        /* ---------- MAIN PAGE ---------- */

        #mainContent {
            display: none;
            padding: 40px 20px;
            animation: fadeIn 1.5s;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }

            to {
                opacity: 1;
            }
        }

        .container {
            max-width: 700px;
            margin: auto;
            background: rgba(255,255,255,0.9);
            padding: 40px 25px;
            border-radius: 30px;
            box-shadow: 0 10px 40px rgba(180,100,130,0.2);
        }

        h1 {
            font-size: 42px;
            color: #d95780;
        }

        .subtitle {
            font-size: 20px;
        }


        /* ---------- CAKE ---------- */

        .cake {
            font-size: 100px;
            margin: 20px;
            animation: cakeBounce 2s infinite;
        }

        @keyframes cakeBounce {
            0%, 100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-12px);
            }
        }


        /* ---------- MESSAGE ---------- */

        .message {
            font-size: 18px;
            line-height: 1.8;
            margin: 25px auto;
            max-width: 600px;
        }


        /* ---------- MUSIC ---------- */

        .music-button {
            border: none;
            background: #f5a6bd;
            color: white;
            padding: 12px 25px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            margin: 10px;
        }


        /* ---------- CAT MEMES ---------- */

        .cat-section {
            margin-top: 50px;
        }

        .cat-section h2 {
            color: #d95780;
            font-size: 30px;
        }

        .cat-meme {
            display: none;
            margin-top: 25px;
            animation: memeAppear 0.8s ease;
        }

        .cat-meme img {
            width: 100%;
            max-width: 450px;
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }

        .cat-caption {
            font-size: 19px;
            font-weight: bold;
            margin: 15px;
        }

        @keyframes memeAppear {
            from {
                opacity: 0;
                transform: scale(0.8);
            }

            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .meme-button {
            border: none;
            background: #e96b91;
            color: white;
            padding: 13px 25px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
        }


        /* ---------- FINAL MESSAGE ---------- */

        .final-message {
            margin-top: 50px;
            padding: 30px;
            background: #fff0f5;
            border-radius: 25px;
        }

        .final-message h2 {
            color: #d95780;
        }


        /* ---------- CONFETTI ---------- */

        .confetti {
            position: fixed;
            top: -20px;
            font-size: 25px;
            animation: fall 4s linear forwards;
            z-index: 200;
            pointer-events: none;
        }

        @keyframes fall {
            from {
                transform: translateY(-20px) rotate(0deg);
            }

            to {
                transform: translateY(110vh) rotate(720deg);
            }
        }


        /* ---------- FLOATING HEARTS ---------- */

        .heart {
            position: fixed;
            bottom: -30px;
            font-size: 25px;
            animation: floatUp 6s linear infinite;
            opacity: 0.7;
            pointer-events: none;
        }

        @keyframes floatUp {
            from {
                transform: translateY(0);
                opacity: 0;
            }

            20% {
                opacity: 0.8;
            }

            to {
                transform: translateY(-110vh) rotate(360deg);
                opacity: 0;
            }
        }


        /* ---------- MOBILE ---------- */

        @media (max-width: 600px) {

            #opening h1 {
                font-size: 32px;
            }

            .gift {
                font-size: 80px;
            }

            h1 {
                font-size: 32px;
            }

            .cake {
                font-size: 75px;
            }

            .message {
                font-size: 16px;
            }
        }

    </style>
</head>


<body>


<!-- ================================================= -->
<!-- OPENING SCREEN -->
<!-- ================================================= -->

<div id="opening">

    <div class="gift">🎁</div>

    <h1>A Little Surprise For Mom 💕</h1>

    <p>Someone very special has a birthday today...</p>

    <button class="open-button" onclick="openSurprise()">
        💝 Click To Open
    </button>

</div>



<!-- ================================================= -->
<!-- MAIN CONTENT -->
<!-- ================================================= -->

<div id="mainContent">

    <div class="container">


        <!-- Birthday Title -->

        <h1>
            🎂 Happy Birthday, Mom! 🎂
        </h1>

        <p class="subtitle">
            To the most amazing mother in the world 💕
        </p>


        <!-- Cake -->

        <div class="cake">
            🎂
        </div>


        <!-- Birthday Message -->

        <div class="message">

            Happy Birthday, Mom! 🌷💕

            <br><br>

            Thank you for all the love, care,
            patience and sacrifices you have given me.

            <br><br>

            I might not always say it,
            but I appreciate everything you do for me.

            <br><br>

            I hope today brings you lots of happiness,
            laughter and beautiful memories.

            <br><br>

            You deserve all the love in the world. ❤️

            <br><br>

            <strong>
                I love you so much, Mom! 💕
            </strong>

        </div>


        <!-- Music -->

        <button class="music-button" onclick="toggleMusic()">
            🎵 Play Birthday Music
        </button>

        <!--
        PUT YOUR MUSIC FILE HERE

        Example:

        <audio id="birthdayMusic" src="birthday-song.mp3"></audio>

        -->

        <audio id="birthdayMusic">
            <source src="birthday-song.mp3" type="audio/mpeg">
        </audio>



        <!-- ================================================= -->
        <!-- CAT MEMES -->
        <!-- ================================================= -->

        <div class="cat-section">

            <h2>
                🐱 A Very Important Cat Message 🐱
            </h2>

            <p>
                Because every birthday needs some cats. 😂
            </p>


            <!-- MEME 1 -->

            <div class="cat-meme" id="meme1">

                <img src="cat1.jpg">

                <div class="cat-caption">
                    🐱 "Mom said she doesn't want a birthday present."
                    <br>
                    Also Mom: 👀🎁
                </div>

            </div>


            <!-- MEME 2 -->

            <div class="cat-meme" id="meme2">

                <img src="cat2.jpg">

                <div class="cat-caption">
                    🐱 "Me pretending I didn't eat the birthday cake."
                    <br>
                    👀🍰
                </div>

            </div>


            <!-- MEME 3 -->

            <div class="cat-meme" id="meme3">

                <img src="cat3.jpg">

                <div class="cat-caption">
                    🐱 "When Mom says she's going to sleep early..."
                    <br>
                    3 hours later: 👁️👄👁️
                </div>

            </div>


            <button class="meme-button" onclick="nextMeme()">
                🐱 Show Me A Cat!
            </button>

        </div>



        <!-- ================================================= -->
        <!-- FINAL MESSAGE -->
        <!-- ================================================= -->

        <div class="final-message">

            <h2>
                💕 One Last Thing...
            </h2>

            <p>
                No matter how old I get,
                I will always be your child.
            </p>

            <p>
                Thank you for being my mom,
                my comfort and one of the most important
                people in my life.
            </p>

            <h2>
                I LOVE YOU, MOM! ❤️
            </h2>

            <div style="font-size:40px;">
                🌷🌸💐🌸🌷
            </div>

        </div>


    </div>

</div>



<!-- ================================================= -->
<!-- JAVASCRIPT -->
<!-- ================================================= -->

<script>


/* ---------- OPEN SURPRISE ---------- */

function openSurprise() {

    const opening = document.getElementById("opening");
    const mainContent = document.getElementById("mainContent");

    opening.style.opacity = "0";

    setTimeout(function() {

        opening.style.display = "none";
        mainContent.style.display = "block";

        startConfetti();

        /*
        Music starts after the user clicks.
        Some browsers allow this because
        the music is triggered by a button click.
        */

        const music = document.getElementById("birthdayMusic");

        music.play().catch(function() {
            console.log("Music needs to be started manually.");
        });

    }, 1000);

}



/* ---------- MUSIC ---------- */

function toggleMusic() {

    const music = document.getElementById("birthdayMusic");

    if (music.paused) {

        music.play();

    } else {

        music.pause();

    }

}



/* ---------- CAT MEMES ---------- */

let currentMeme = 0;

function nextMeme() {

    currentMeme++;

    if (currentMeme > 3) {
        currentMeme = 1;
    }


    // Hide all memes

    document.getElementById("meme1").style.display = "none";
    document.getElementById("meme2").style.display = "none";
    document.getElementById("meme3").style.display = "none";


    // Show selected meme

    document.getElementById("meme" + currentMeme).style.display = "block";

}



/* ---------- CONFETTI ---------- */

function startConfetti() {

    const emojis = ["🎉", "🎊", "💕", "💖", "🌸", "✨", "🎂"];

    for (let i = 0; i < 60; i++) {

        const confetti = document.createElement("div");

        confetti.className = "confetti";

        confetti.innerHTML =
            emojis[Math.floor(Math.random() * emojis.length)];

        confetti.style.left =
            Math.random() * 100 + "vw";

        confetti.style.animationDuration =
            (Math.random() * 3 + 2) + "s";

        confetti.style.animationDelay =
            Math.random() * 2 + "s";

        document.body.appendChild(confetti);


        setTimeout(function() {
            confetti.remove();
        }, 6000);

    }

}

</script>

</body>
</html>