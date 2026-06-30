<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Bachyyyyy 🎀</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Quicksand:wght@300;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --pink-light: #fce4ec;
            --pink-main: #f06292;
            --pink-dark: #ad1457;
            --aesthetic-bg: linear-gradient(135deg, #fdfcfb 0%, #e2d1c3 100%);
        }

        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            width: 100%;
            font-family: 'Quicksand', sans-serif;
            overflow: hidden;
            background: var(--pink-light);
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        .container {
            width: 90%;
            max-width: 400px;
            position: relative;
        }

        .page {
            display: none;
            animation: fadeIn 1s ease-in-out forwards;
        }

        .page.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            color: var(--pink-dark);
            font-size: 2.5rem;
        }

        p {
            color: #555;
            font-size: 1.2rem;
            line-height: 1.6;
        }

        .btn {
            margin-top: 20px;
            padding: 12px 25px;
            background: white;
            border: 2px solid var(--pink-main);
            color: var(--pink-main);
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .btn:hover {
            background: var(--pink-main);
            color: white;
        }

        /* Flower Animation */
        .flower {
            font-size: 80px;
            display: block;
            margin-bottom: 20px;
            animation: heartBeat 1.5s infinite;
        }

        @keyframes heartBeat {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* Envelope / Card Styles */
        .envelope-wrapper {
            cursor: pointer;
            perspective: 1000px;
            margin-top: 50px;
        }

        .card {
            background: white;
            padding: 30px 20px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            border: 1px solid #eee;
            position: relative;
            max-height: 70vh;
            overflow-y: auto;
        }

        .urdu-text {
            font-size: 1.3rem;
            line-height: 2;
            color: #333;
            direction: rtl;
            margin-bottom: 20px;
            border-bottom: 1px dashed #ffc1e3;
            padding-bottom: 20px;
        }

        .roman-urdu {
            font-size: 1rem;
            color: #666;
            font-style: italic;
        }

        .floating-hearts {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        /* Teasy aesthetic bits */
        .ribbon {
            color: var(--pink-main);
            font-size: 1.5rem;
        }

    </style>
</head>
<body>

    <div class="container">
        
        <!-- Page 1: Intro -->
        <div id="page1" class="page active">
            <h1>I have something for you Bachyyyyy💗🎀</h1>
            <button class="btn" onclick="nextPage(2)">Click here 🫣</button>
        </div>

        <!-- Page 2: The Flower -->
        <div id="page2" class="page">
            <span class="flower">🌺</span>
            <p>this is for the prettiest girl in the world😭🎀</p>
            <button class="btn" onclick="nextPage(3)">Next? 🎀</button>
        </div>

        <!-- Page 3: The Tease -->
        <div id="page3" class="page">
            <h1>I have something for you...</h1>
            <p>Wait for it... 🫣✨</p>
            <button class="btn" onclick="nextPage(4)">Open Gift 🎁</button>
        </div>

        <!-- Page 4: The Letter/Gift Card -->
        <div id="page4" class="page">
            <div class="card">
                <div class="ribbon">🎀✨🎀</div>
                <div class="urdu-text">
                    سحر کے لیے<br><br>
                    سحر، تم وہ لڑکی ہو جس کی باتوں میں مجھے اپنا آپ دکھتا ہے 😭…<br>
                    تمہاری باتیں، تمہارا ہر چھوٹی سی بات پر منہ بنانا مجھے بہت پسند ہے۔ اس لیے نہیں کہ میں تمہیں جان بوجھ کر ناراض کروں، بلکہ اس لیے کہ مجھے تمہیں منانا بہت اچھا لگتا ہے 🫠💗🎀<br><br>
                    اصل میں تم مجھے بہت اچھی لگتی ہو، اور میں اس پاگل سی لڑکی کے لیے ایسا محسوس کرتا ہوں جیسے آج سے پہلے کسی کے لیے نہیں کیا۔ میں بس اتنا چاہتا ہوں کہ تم ہمیشہ مسکراتی رہو 😭💗<br><br>
                    مجھ سے ہمیشہ ہر قسم کی باتیں شیئر کرو۔ میں وعدہ کرتا ہوں کہ میں ہمیشہ تمہیں سنوں گا، تمہیں کبھی جج نہیں کروں گا 🥹💗<br><br>
                    اور آخر میں... تم جیسی پاگل لڑکی کے لیے میرا سب کچھ قربان 🤧🎀
                </div>
                
                <div class="roman-urdu">
                    "Sehar tum wo lrki ho jis ki baaton mein muje apna aap dikhta hai😭….tumhari baatein tumhari choti choti bt prrr mu bnana muje bhot psnd hai is liye nai ke mein tumhein jaan pooch krrr nrz kroon balke is liye ke muje tumhein mnana bhot Acha lagta🫠🫠💗🎀….Actually muje tum bhot achi lgti and mein is pagal si lrki ke لیے aisa feel krta hun shaid jese mein ne aj se pehle Kis ke liye b feel nai kra mein basss itna chahta ke tum hamesha muskurati rho😭😭💗….muj se hamesha harrrr kisam ki baatein share kro mein Promise deta hun ke mein hamesha tumhein sunu ga tumhein kabi b judge nai kroon ga🥹💗at the end tum jesi pagal lrki ke liye mera sab kuch Qurban 🤧🎀"
                </div>
                <p style="font-family: 'Dancing Script'; font-size: 1.5rem; margin-top: 20px;">~ Yours Always ✨</p>
            </div>
        </div>

    </div>

    <script>
        function nextPage(pageNumber) {
            // Hide all pages
            const pages = document.querySelectorAll('.page');
            pages.forEach(page => page.classList.remove('active'));

            // Show selected page
            document.getElementById('page' + pageNumber).classList.add('active');

            // Add some background floating emoji effect if it's the last page
            if(pageNumber === 4) {
                createHearts();
            }
        }

        function createHearts() {
            for (let i = 0; i < 15; i++) {
                const heart = document.createElement('div');
                heart.innerHTML = '💗';
                heart.style.position = 'fixed';
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.top = '100vh';
                heart.style.fontSize = Math.random() * 20 + 10 + 'px';
                heart.style.opacity = Math.random();
                heart.style.transition = 'transform 4s linear, opacity 4s';
                document.body.appendChild(heart);

                setTimeout(() => {
                    heart.style.transform = `translateY(-120vh) rotate(${Math.random() * 360}deg)`;
                    heart.style.opacity = '0';
                }, 100);

                setTimeout(() => {
                    heart.remove();
                }, 4000);
            }
        }
    </script>
</body>
</html>
