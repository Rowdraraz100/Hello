# Hello

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fff5f3">

<title>For Oyshi ❤️ | A New Year Letter</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400&family=Poppins:wght@300;400;500&family=Dancing+Script:wght@500;600;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html { scroll-behavior: smooth; }

body {
    background: #fff5f3;
    color: #563b3b;
    font-family: 'Poppins', sans-serif;
    overflow-x: hidden;
}

.page {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 25px 18px;
    text-align: center;
    background: radial-gradient(circle at top, #ffe4e2, #fff8f3 70%);
}

.small-text {
    font-size: 11px;
    letter-spacing: 4px;
    color: #b77b7b;
    margin-bottom: 25px;
}

h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 7vw, 48px);
    font-weight: 500;
    margin-bottom: 12px;
}

.subtitle {
    font-size: 13px;
    color: #a47c7c;
    margin-bottom: 55px;
    line-height: 1.9;
}

/* ENVELOPE */

.envelope {
    width: 280px;
    height: 185px;
    position: relative;
    cursor: pointer;
    perspective: 800px;
    margin-bottom: 35px;
}

.envelope-body {
    position: absolute;
    bottom: 0;
    width: 100%;
    height: 145px;
    background: #d99494;
    border-radius: 5px;
    z-index: 2;
}

.envelope-body:before {
    content: "";
    position: absolute;
    inset: 0;
    background: #e9aaaa;
    clip-path: polygon(0 0, 50% 60%, 100% 0, 100% 100%, 0 100%);
}

.flap {
    position: absolute;
    top: 40px;
    width: 100%;
    height: 145px;
    background: #c77d83;
    clip-path: polygon(0 0, 100% 0, 50% 65%);
    transform-origin: top;
    transition: transform 0.9s ease;
    z-index: 4;
}

.seal {
    position: absolute;
    top: 112px;
    left: 50%;
    transform: translateX(-50%);
    width: 43px;
    height: 43px;
    background: #fff0ed;
    color: #c77d83;
    border-radius: 50%;
    z-index: 5;
    display: grid;
    place-items: center;
    font-size: 22px;
    transition: opacity .4s;
}

.envelope.open .flap {
    transform: rotateX(180deg);
    z-index: 0;
}

.envelope.open .seal { opacity: 0; }

.open-btn {
    border: none;
    padding: 14px 30px;
    border-radius: 40px;
    background: #c77d83;
    color: white;
    font-family: inherit;
    font-size: 13px;
    letter-spacing: 1px;
    cursor: pointer;
    box-shadow: 0 7px 20px #c77d8340;
    transition: .3s;
}

.open-btn:hover {
    transform: translateY(-3px);
    background: #ae626d;
}

/* MAIN CONTENT */

.content {
    display: none;
    width: 100%;
    max-width: 750px;
    margin: auto;
    padding: 45px 18px;
    animation: appear 1.2s ease forwards;
}

/* LETTER */

.letter {
    background: #fffdfa;
    padding: 42px 30px;
    border: 1px solid #f1d9d4;
    box-shadow: 0 12px 40px #a76e6e18;
    text-align: left;
    border-radius: 5px;
    position: relative;
}

.letter:before {
    content: "♡";
    position: absolute;
    top: 12px;
    right: 20px;
    font-size: 25px;
    color: #d99a9a;
}

.letter h2 {
    font-family: 'Dancing Script', cursive;
    font-size: 35px;
    color: #bc747a;
    margin-bottom: 27px;
}

.letter p {
    font-size: 14px;
    line-height: 2;
    color: #695252;
    margin-bottom: 20px;
}

.signature {
    font-family: 'Dancing Script', cursive;
    font-size: 29px;
    color: #bd777d;
    margin-top: 30px;
}

/* ACHIEVEMENTS */

.achievement-section {
    margin-top: 85px;
    text-align: center;
}

.section-label {
    font-size: 10px;
    letter-spacing: 4px;
    color: #bd8585;
    margin-bottom: 15px;
}

.achievement-section h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(27px, 6vw, 36px);
    font-weight: 500;
    color: #704b4b;
    margin-bottom: 12px;
}

.section-subtitle {
    color: #a47c7c;
    font-size: 12px;
    line-height: 1.8;
    margin-bottom: 42px;
}

/* ACHIEVEMENT CARD */

.achievement-card {
    background: #fffdfa;
    border: 1px solid #f1d9d4;
    box-shadow: 0 10px 35px #a76e6e15;
    padding: 15px;
    margin-bottom: 35px;
    border-radius: 8px;
    text-align: left;
    transition: .3s;
}

.achievement-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 15px 35px #a76e6e25;
}

.achievement-card img {
    width: 100%;
    height: auto;
    max-height: 570px;
    object-fit: contain;
    display: block;
    border-radius: 5px;
    background: #f7eeee;
}

.achievement-content {
    padding: 22px 10px 15px;
}

.achievement-number {
    font-size: 10px;
    letter-spacing: 3px;
    color: #c17e83;
    margin-bottom: 12px;
}

.achievement-content h3 {
    font-family: 'Playfair Display', serif;
    font-size: 23px;
    font-weight: 500;
    color: #754e50;
    margin-bottom: 15px;
    line-height: 1.5;
}

.achievement-content p {
    color: #806969;
    font-size: 13px;
    line-height: 2;
    margin-bottom: 12px;
}

.achievement-love {
    font-family: 'Dancing Script', cursive;
    font-size: 24px;
    color: #c17e83;
    margin-top: 18px;
}

/* MOTIVATIONAL MESSAGE */

.proud-message {
    margin-top: 65px;
    padding: 35px 25px;
    background: linear-gradient(145deg, #f9e5e2, #fff0ed);
    border: 1px solid #f0d6d1;
    border-radius: 10px;
    text-align: center;
}

.proud-message .heart-icon {
    font-size: 32px;
    margin-bottom: 15px;
}

.proud-message h2 {
    font-family: 'Playfair Display', serif;
    font-size: 27px;
    font-weight: 500;
    color: #985f65;
    margin-bottom: 22px;
}

.proud-message p {
    color: #765b5b;
    font-size: 13px;
    line-height: 2.1;
    margin-bottom: 17px;
}

.proud-message .highlight {
    font-family: 'Dancing Script', cursive;
    font-size: 25px;
    color: #b66f78;
    margin-top: 25px;
}

/* NEW YEAR WISH */

.future-section {
    text-align: center;
    padding: 75px 10px 30px;
}

.future-section h2 {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    font-weight: 500;
    color: #795255;
    margin-bottom: 20px;
}

.future-section p {
    color: #8b6b6b;
    font-size: 13px;
    line-height: 2.1;
    margin-bottom: 15px;
}

.future-section .big-text {
    font-family: 'Dancing Script', cursive;
    font-size: 31px;
    color: #bd777d;
    margin-top: 30px;
    line-height: 1.5;
}

/* FINAL */

.final-message {
    margin: 65px 0 35px;
    font-family: 'Playfair Display', serif;
    font-size: 23px;
    line-height: 1.8;
    color: #ae6c73;
    text-align: center;
}

.final-heart {
    display: block;
    font-size: 35px;
    margin-top: 15px;
    animation: heartbeat 1.3s infinite;
}

footer {
    font-size: 11px;
    color: #b28c8c;
    padding: 25px 0;
    text-align: center;
}

/* FLOATING HEARTS */

.heart {
    position: fixed;
    bottom: -20px;
    color: #d88e97;
    animation: floatUp 5s linear forwards;
    pointer-events: none;
    z-index: 10;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(30deg);
        opacity: 0;
    }
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes heartbeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.2); }
}

@media(max-width: 500px) {
    .letter { padding: 35px 22px; }
    .letter p { font-size: 13px; }
    .achievement-content h3 { font-size: 21px; }
    .achievement-card { padding: 10px; }
    .proud-message { padding: 30px 20px; }
}
</style>
</head>

<body>

<!-- OPENING PAGE -->

<section class="page" id="intro">

    <div class="small-text">
        A LITTLE SOMETHING FOR YOU
    </div>

    <h1>Happy New Year ❤️</h1>

    <p class="subtitle">
        Hey Oyshi, there's a little letter<br>
        waiting just for you...
    </p>

    <div class="envelope" id="envelope" onclick="openLetter()">
        <div class="envelope-body"></div>
        <div class="flap"></div>
        <div class="seal">♥</div>
    </div>

    <button class="open-btn" id="openBtn" onclick="openLetter()">
        Open Your Letter ♡
    </button>

    <p style="font-size:11px;margin-top:22px;color:#b28c8c">
        Made with love, just for you.
    </p>

</section>


<!-- LETTER AND ACHIEVEMENTS -->

<main class="content" id="mainContent">

    <!-- PERSONAL LETTER -->

    <div class="letter">

        <h2>Happy New Year, Oyshi❤️</h2>

        <p>
            Happy New Year,Oyshi❤️
        </p>

        <p>
            May this new year bring out a better version of us.
            Let's understand each other a little more,fight a
            little less,always stand by each other's side,and
            never forget to love each other.Let's create more
            little moments together,let go of our egos,control
            our anger, and choose each other even on the
            difficult days.
        </p>

        <p>
            Let's promise to always be there for each other,
            no matter what.
        </p>

        <p>
            This New Year,all I wish for is a peaceful
            relationship,less misunderstandings,more love,
            and most importantly, for both of us to be happy
            together. I hope we make lots of beautiful
            memories this year.
        </p>

        <p>
            Here's to growing together, loving each other,
            and making it work.❤️
        </p>

        <div class="signature">
            -Rowdra
        </div>

    </div>


    <!-- ACHIEVEMENT SECTION -->

    <section class="achievement-section">

        <div class="section-label">
            YOUR JOURNEY · YOUR SUCCESS
        </div>

        <h2>I'm So Proud of You, Oyshi ❤️</h2>

        <p class="section-subtitle">
            I want you to remember how far you've come.<br>
            These are just a few beautiful moments from your journey.
        </p>


        <!-- ACHIEVEMENT 1 -->

        <div class="achievement-card">

            <img
                src="oyshi-convocation.jpg"
                alt="Oyshi at her convocation and graduation"
            >

            <div class="achievement-content">

                <div class="achievement-number">
                    ACHIEVEMENT NO. 01
                </div>

                <h3>
                    Congratulations on Your Convocation & Graduation, Oyshi! 🎓
                </h3>

                <p>
                    A beautiful milestone, a journey full of hard work,
                    dedication and countless memories. You've finally
                    reached this special moment, and I hope you take a
                    moment to appreciate how far you've come.
                </p>

                <p>
                    I'm genuinely so happy to see you achieve this.
                    I hope this is just the beginning of many more
                    wonderful things waiting for you.
                </p>

                <div class="achievement-love">
                    So proud of you, graduate! ❤️
                </div>

            </div>

        </div>


        <!-- ACHIEVEMENT 2 -->

        <div class="achievement-card">

            <img
                src="oyshi-research.jpg"
                alt="Oyshi presenting her research poster at a conference"
            >

            <div class="achievement-content">

                <div class="achievement-number">
                    ACHIEVEMENT NO. 02
                </div>

                <h3>
                    Congratulations, Oyshi, on Getting Your Abstract Accepted! 🥳
                </h3>

                <p>
                    Another wonderful achievement! Your research journey
                    is taking you somewhere exciting, and seeing your
                    work get recognized makes me genuinely happy.
                </p>

                <p>
                    Keep exploring, keep learning, keep researching,
                    and never stop being curious. This is another
                    beautiful step towards the amazing things
                    you're capable of achieving.
                </p>

                <div class="achievement-love">
                    More achievements are waiting for you! ❤️
                </div>

            </div>

        </div>

    </section>


    <!-- PERSONAL MOTIVATION -->

    <section class="proud-message">

        <div class="heart-icon">💗</div>

        <h2>A Little Reminder For You</h2>

        <p>
            Oyshi, always believe in yourself and your abilities.
            Never underestimate how much you can achieve.
        </p>

        <p>
            There will be days when things don't go as planned.
            There might be failures, challenges, self-doubt and
            moments when everything feels difficult.
            But please don't let those moments make you forget
            how capable and strong you are.
        </p>

        <p>
            Keep dreaming big, keep working hard, and never
            stop learning. Don't compare your journey with
            anyone else's. Your journey is yours, and you
            have so much potential waiting to be explored.
        </p>

        <p>
            And remember, you don't have to figure everything
            out alone. I'll always be here to support you,
            encourage you, celebrate your wins and stand
            beside you when things get difficult.
        </p>

        <p>
            I genuinely want to see you grow, achieve your
            dreams and become everything you've always
            wanted to be.
        </p>

        <div class="highlight">
            Always believe in yourself.<br>
            I'll always believe in you. ❤️
        </div>

    </section>


    <!-- NEW YEAR FUTURE -->

    <section class="future-section">

        <h2>And This Is Just The Beginning ✨</h2>

        <p>
            A new year means new opportunities, new experiences,
            new challenges and new achievements.
        </p>

        <p>
            I have a feeling that this year is going to bring
            even bigger and more beautiful things into your life.
            More success, more growth, more exciting opportunities
            and many reasons to smile.
        </p>

        <p>
            I hope you get opportunities that take you closer
            to your dreams, meet wonderful people, explore
            new possibilities and make yourself proud.
        </p>

        <p>
            And I hope we get to celebrate many of those
            beautiful moments together.
        </p>

        <div class="big-text">
            Bigger dreams.<br>
            Greater achievements.<br>
            Happier moments.<br>
            An even better year ahead! ❤️
        </div>

    </section>


    <!-- FINAL MESSAGE -->

    <div class="final-message">

        I'm proud of how far you've come.<br>
        Excited for where you're going.<br>
        And always cheering for you.

        <span class="final-heart">❤️</span>

    </div>

    <footer>
        Made with love, by Rowdra · December 31, 2026
    </footer>

</main>


<script>

// OPEN THE LETTER

let isOpened = false;

function openLetter() {

    if (isOpened) return;

    isOpened = true;

    const envelope = document.getElementById("envelope");
    const button = document.getElementById("openBtn");

    envelope.classList.add("open");

    button.disabled = true;
    button.innerText = "Opening your letter... ❤️";

    setTimeout(() => {

        document.getElementById("intro").style.display = "none";

        const content = document.getElementById("mainContent");

        content.style.display = "block";

        window.scrollTo({
            top: 0,
            behavior: "smooth"
        });

    }, 1100);

}


// FLOATING HEARTS

setInterval(() => {

    const heart = document.createElement("div");

    heart.className = "heart";
    heart.innerHTML = "♥";

    heart.style.left = Math.random() * 100 + "vw";

    heart.style.fontSize =
        (12 + Math.random() * 15) + "px";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 5000);

}, 900);

</script>

</body>
</html>
