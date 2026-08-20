<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Untuk Kamu ❤️</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    min-height: 100vh;
    overflow-x: hidden;
    font-family: "Segoe UI", sans-serif;
    color: white;
    background:
        radial-gradient(circle at top, #ff6b9d 0%, transparent 35%),
        linear-gradient(135deg, #16001f, #4b0b3d, #16001f);
}

/* Background glow */
body::before {
    content: "";
    position: fixed;
    inset: 0;
    pointer-events: none;
    background:
        radial-gradient(circle at 20% 30%, rgba(255,255,255,.12), transparent 20%),
        radial-gradient(circle at 80% 70%, rgba(255,105,180,.15), transparent 25%);
    animation: glow 6s ease-in-out infinite alternate;
}

@keyframes glow {
    from { opacity: .5; }
    to { opacity: 1; }
}

/* Floating hearts */
.heart {
    position: fixed;
    bottom: -50px;
    pointer-events: none;
    animation: floatHeart linear forwards;
    z-index: 1;
}

@keyframes floatHeart {
    0% {
        transform: translateY(0) rotate(0deg) scale(.6);
        opacity: 0;
    }

    15% {
        opacity: 1;
    }

    100% {
        transform:
            translateY(-115vh)
            translateX(var(--move))
            rotate(360deg)
            scale(1.4);
        opacity: 0;
    }
}

/* Main */
.container {
    position: relative;
    z-index: 2;
    width: min(94%, 850px);
    margin: auto;
    padding: 35px 0 60px;
    text-align: center;
}

.badge {
    display: inline-block;
    padding: 8px 18px;
    border: 1px solid rgba(255,255,255,.3);
    border-radius: 999px;
    background: rgba(255,255,255,.1);
    backdrop-filter: blur(10px);
    margin-bottom: 20px;
}

h1 {
    font-size: clamp(2.2rem, 8vw, 5rem);
    text-shadow: 0 0 25px rgba(255,100,180,.8);
    animation: titlePulse 3s infinite;
}

@keyframes titlePulse {
    50% {
        text-shadow:
            0 0 10px #fff,
            0 0 35px #ff4f9a,
            0 0 60px #ff4f9a;
    }
}

.subtitle {
    margin-top: 10px;
    font-size: 1.1rem;
    opacity: .85;
}

/* Photo */
.photo-wrapper {
    width: 260px;
    height: 260px;
    margin: 35px auto 25px;
    position: relative;
}

.photo-wrapper::before {
    content: "";
    position: absolute;
    inset: -12px;
    border-radius: 50%;
    background: linear-gradient(45deg, #ff4f9a, #ffd1e5, #ff4f9a);
    animation: spin 5s linear infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

.photo {
    position: relative;
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 50%;
    border: 7px solid rgba(255,255,255,.9);
    box-shadow:
        0 0 25px rgba(255,70,160,.8),
        0 0 70px rgba(255,70,160,.35);
}

/* Card */
.card {
    padding: 30px;
    border-radius: 25px;
    background: rgba(255,255,255,.10);
    border: 1px solid rgba(255,255,255,.18);
    backdrop-filter: blur(15px);
    box-shadow: 0 20px 60px rgba(0,0,0,.3);
}

.message {
    min-height: 110px;
    font-size: clamp(1.1rem, 3vw, 1.5rem);
    line-height: 1.8;
    margin: 15px 0;
}

.cursor {
    display: inline-block;
    animation: blink .8s infinite;
}

@keyframes blink {
    50% { opacity: 0; }
}

/* Button */
.love-button {
    margin-top: 20px;
    border: none;
    padding: 14px 28px;
    border-radius: 999px;
    font-size: 1rem;
    font-weight: bold;
    color: white;
    cursor: pointer;
    background: linear-gradient(135deg, #ff4081, #ff0066);
    box-shadow: 0 10px 30px rgba(255,0,100,.4);
    transition: .25s;
}

.love-button:hover {
    transform: scale(1.08);
}

.love-button:active {
    transform: scale(.95);
}

/* Music */
.music-box {
    margin-top: 25px;
}

.music-button {
    border: 1px solid rgba(255,255,255,.25);
    background: rgba(255,255,255,.1);
    color: white;
    padding: 12px 20px;
    border-radius: 999px;
    cursor: pointer;
    backdrop-filter: blur(10px);
}

/* Customizer */
.customizer {
    margin-top: 35px;
    text-align: left;
}

.customizer h2 {
    text-align: center;
    margin-bottom: 20px;
}

.field {
    margin-bottom: 16px;
}

.field label {
    display: block;
    margin-bottom: 7px;
    font-weight: bold;
}

.field input,
.field textarea {
    width: 100%;
    border: 1px solid rgba(255,255,255,.2);
    outline: none;
    padding: 12px 14px;
    border-radius: 12px;
    background: rgba(0,0,0,.25);
    color: white;
    font-size: 1rem;
}

.field textarea {
    min-height: 120px;
    resize: vertical;
}

input[type="file"] {
    padding: 10px;
}

.save-button {
    width: 100%;
    padding: 14px;
    border: none;
    border-radius: 12px;
    background: white;
    color: #b00055;
    font-weight: bold;
    cursor: pointer;
}

.footer {
    margin-top: 30px;
    opacity: .6;
    font-size: .85rem;
}

/* Popup */
.popup {
    position: fixed;
    inset: 0;
    display: none;
    align-items: center;
    justify-content: center;
    background: rgba(0,0,0,.65);
    z-index: 100;
    padding: 20px;
}

.popup.show {
    display: flex;
}

.popup-content {
    width: min(90%, 450px);
    padding: 35px;
    text-align: center;
    border-radius: 25px;
    background: linear-gradient(135deg,#ff4f9a,#7d174f);
    box-shadow: 0 20px 80px rgba(0,0,0,.5);
    animation: popup .5s ease;
}

@keyframes popup {
    from {
        transform: scale(.5) rotate(-5deg);
        opacity: 0;
    }

    to {
        transform: scale(1) rotate(0);
        opacity: 1;
    }
}

.close-popup {
    margin-top: 20px;
    border: none;
    padding: 10px 25px;
    border-radius: 999px;
    cursor: pointer;
}

/* Mobile */
@media(max-width:600px) {
    .container {
        padding-top: 25px;
    }

    .photo-wrapper {
        width: 210px;
        height: 210px;
    }

    .card {
        padding: 22px;
    }
}
</style>
</head>

<body>

<div class="container">

    <div class="badge">💌 Sebuah pesan kecil untuk seseorang yang spesial</div>

    <h1>Untuk <span id="partnerName">Sayang</span> ❤️</h1>

    <p class="subtitle">
        Dari seseorang yang selalu memikirkanmu...
    </p>

    <div class="photo-wrapper">
        <img
            id="partnerPhoto"
            class="photo"
            src="https://images.unsplash.com/photo-1518199266791-5375a83190b7?auto=format&fit=crop&w=700&q=80"
            alt="Foto pasangan">
    </div>

    <div class="card">

        <h2>💖 Untukmu</h2>

        <div class="message">
            <span id="typedText"></span>
            <span class="cursor">|</span>
        </div>

        <button class="love-button" onclick="showLove()">
            ❤️ Aku Sayang Kamu
        </button>

        <div class="music-box">
            <button class="music-button" onclick="toggleMusic()">
                🎵 <span id="musicText">Putar Lagu</span>
            </button>

            <audio id="music" loop></audio>
        </div>

    </div>

    <div class="card customizer">

        <h2>⚙️ Customisasi</h2>

        <div class="field">
            <label>💑 Nama pasangan</label>
            <input
                id="nameInput"
                type="text"
                placeholder="Contoh: Aisyah">
        </div>

        <div class="field">
            <label>💌 Kata-kata</label>
            <textarea
                id="messageInput"
                placeholder="Tulis pesan romantismu di sini..."></textarea>
        </div>

        <div class="field">
            <label>📸 Foto pasangan</label>
            <input
                id="photoInput"
                type="file"
                accept="image/*">
        </div>

        <div class="field">
            <label>🎵 Lagu</label>
            <input
                id="musicInput"
                type="file"
                accept="audio/*">
        </div>

        <button class="save-button" onclick="applyCustomization()">
            💾 Terapkan Perubahan
        </button>

    </div>

    <div class="footer">
        Dibuat dengan ❤️ untuk seseorang yang spesial
    </div>

</div>


<!-- Popup -->
<div id="popup" class="popup">

    <div class="popup-content">

        <div style="font-size:4rem">💖</div>

        <h2 id="popupName">Sayang</h2>

        <p style="margin-top:15px;line-height:1.7">
            Kamu adalah salah satu alasan kenapa
            hari-hariku terasa lebih indah.
            <br><br>
            Jangan pernah lupa kalau kamu sangat berarti bagiku. ❤️
        </p>

        <button class="close-popup" onclick="closeLove()">
            🥰 Tutup
        </button>

    </div>

</div>


<script>

/* ==============================
   DATA DEFAULT
============================== */

let partnerName = "Sayang";

let loveMessage =
`Aku mungkin tidak selalu pandai mengungkapkan perasaanku,
tapi ada satu hal yang selalu aku tahu...

Aku bersyukur pernah bertemu denganmu.
Terima kasih sudah menjadi bagian dari hidupku.

Semoga kita selalu punya alasan
untuk tersenyum bersama.

Aku sayang kamu. ❤️`;


/* ==============================
   TYPEWRITER
============================== */

let typingTimer;

function typeMessage(text) {

    clearInterval(typingTimer);

    const output = document.getElementById("typedText");

    output.textContent = "";

    let index = 0;

    typingTimer = setInterval(() => {

        if (index < text.length) {

            output.textContent += text[index];

            index++;

        } else {

            clearInterval(typingTimer);

        }

    }, 35);
}


/* ==============================
   APPLY CUSTOMIZATION
============================== */

function applyCustomization() {

    const name =
        document.getElementById("nameInput").value.trim();

    const message =
        document.getElementById("messageInput").value.trim();

    if (name) {
        partnerName = name;
    }

    if (message) {
        loveMessage = message;
    }

    document.getElementById("partnerName").textContent =
        partnerName;

    document.getElementById("popupName").textContent =
        `Untuk ${partnerName} ❤️`;

    typeMessage(loveMessage);


    /* FOTO */

    const photoFile =
        document.getElementById("photoInput").files[0];

    if (photoFile) {

        const photoURL =
            URL.createObjectURL(photoFile);

        document.getElementById("partnerPhoto").src =
            photoURL;
    }


    /* LAGU */

    const musicFile =
        document.getElementById("musicInput").files[0];

    if (musicFile) {

        const musicURL =
            URL.createObjectURL(musicFile);

        const music =
            document.getElementById("music");

        music.src = musicURL;

        music.load();

        document.getElementById("musicText").textContent =
            "Putar Lagu";
    }

    createHearts(15);

    alert("💖 Customisasi berhasil diterapkan!");
}


/* ==============================
   MUSIC
============================== */

function toggleMusic() {

    const music =
        document.getElementById("music");

    if (!music.src) {

        alert("🎵 Pilih lagu terlebih dahulu.");

        return;
    }

    if (music.paused) {

        music.play();

        document.getElementById("musicText").textContent =
            "Jeda Lagu ⏸️";

    } else {

        music.pause();

        document.getElementById("musicText").textContent =
            "Putar Lagu ▶️";
    }
}


/* ==============================
   LOVE POPUP
============================== */

function showLove() {

    document
        .getElementById("popup")
        .classList.add("show");

    createHearts(40);
}


function closeLove() {

    document
        .getElementById("popup")
        .classList.remove("show");
}


/* ==============================
   FLOATING HEARTS
============================== */

function createHeart() {

    const heart =
        document.createElement("div");

    heart.className = "heart";

    const hearts = [
        "❤️",
        "💖",
        "💕",
        "💗",
        "💓",
        "💘",
        "💝",
        "🥰"
    ];

    heart.textContent =
        hearts[Math.floor(Math.random() * hearts.length)];

    heart.style.left =
        Math.random() * 100 + "vw";

    heart.style.fontSize =
        (15 + Math.random() * 25) + "px";

    heart.style.animationDuration =
        (5 + Math.random() * 7) + "s";

    heart.style.setProperty(
        "--move",
        (Math.random() * 200 - 100) + "px"
    );

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 13000);
}


function createHearts(amount = 1) {

    for (let i = 0; i < amount; i++) {

        setTimeout(
            createHeart,
            i * 100
        );

    }
}


/* ==============================
   AUTO HEARTS
============================== */

setInterval(() => {
    createHeart();
}, 700);


/* ==============================
   INITIALIZE
============================== */

document.getElementById("nameInput").value =
    partnerName;

document.getElementById("messageInput").value =
    loveMessage;

typeMessage(loveMessage);

</script>

</body>
</html>
