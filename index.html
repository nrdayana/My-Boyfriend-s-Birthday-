<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday — Surprise</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #14080c;
      --bg-grad: radial-gradient(circle at 50% 25%, #2b0f18 0%, #16080d 55%, #0d0407 100%);
      --card-bg: rgba(255, 255, 255, 0.04);
      --card-border: rgba(243, 182, 198, 0.16);
      --rose-soft: #f2b8c6;
      --rose-bright: #ffcad8;
      --berry-btn: #7d2943;
      --berry-hover: #963352;
      --text-main: #f9eef1;
      --text-muted: rgba(249, 238, 241, 0.72);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100dvh;
      background: var(--bg-grad);
      color: var(--text-main);
      font-family: 'Plus Jakarta Sans', sans-serif;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 18px;
      overflow-x: hidden;
      position: relative;
    }

    /* Ambient floating sparkles / hearts */
    .ambient-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .floating-dot {
      position: absolute;
      bottom: -20px;
      border-radius: 50%;
      background: rgba(242, 184, 198, 0.25);
      animation: floatUp linear infinite;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) scale(0.8);
        opacity: 0;
      }
      15% {
        opacity: 0.7;
      }
      85% {
        opacity: 0.4;
      }
      100% {
        transform: translateY(-108vh) scale(1.2);
        opacity: 0;
      }
    }

    .app-container {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 460px;
      min-height: 78dvh;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    /* Pages */
    .page {
      display: none;
      flex-direction: column;
      align-items: center;
      text-align: center;
      animation: pageFadeIn 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .page.active {
      display: flex;
    }

    @keyframes pageFadeIn {
      from {
        opacity: 0;
        transform: translateY(18px) scale(0.985);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    /* PAGE 1: Matching the reference style */
    .eyebrow {
      font-size: 0.72rem;
      letter-spacing: 0.28em;
      text-transform: uppercase;
      color: rgba(242, 184, 198, 0.78);
      margin-bottom: 22px;
      font-weight: 500;
    }

    .hero-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.5rem, 9vw, 3.35rem);
      font-weight: 600;
      line-height: 1.08;
      color: var(--rose-soft);
      letter-spacing: 0.01em;
    }

    .hero-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.15rem, 8vw, 2.9rem);
      font-weight: 600;
      line-height: 1.25;
      color: var(--rose-soft);
      margin-top: 10px;
      display: inline-flex;
      align-items: center;
      gap: 10px;
    }

    .heart-outline {
      font-size: 1.65rem;
      color: var(--rose-soft);
      display: inline-block;
      animation: pulseHeart 2.2s ease-in-out infinite;
    }

    @keyframes pulseHeart {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.14); }
    }

    .subtitle {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.22rem;
      color: rgba(249, 238, 241, 0.86);
      margin-top: 26px;
      margin-bottom: 34px;
      line-height: 1.45;
    }

    /* Pill Buttons */
    .btn-primary {
      background: var(--berry-btn);
      color: #fff3f6;
      border: 1px solid rgba(255, 202, 216, 0.25);
      padding: 15px 30px;
      border-radius: 999px;
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 0.92rem;
      font-weight: 500;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      box-shadow: 0 10px 28px rgba(125, 41, 67, 0.45);
      transition: transform 0.2s ease, background 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-primary:hover {
      background: var(--berry-hover);
      transform: translateY(-2px);
      box-shadow: 0 14px 32px rgba(150, 51, 82, 0.55);
    }

    .btn-primary:active {
      transform: scale(0.98);
    }

    .btn-ghost {
      background: transparent;
      color: var(--text-muted);
      border: 1px solid var(--card-border);
      padding: 11px 20px;
      border-radius: 999px;
      font-size: 0.84rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .btn-ghost:hover {
      color: var(--text-main);
      border-color: rgba(242, 184, 198, 0.4);
      background: rgba(255, 255, 255, 0.04);
    }

    /* Inner Pages (Page 2 & Page 3) */
    .top-bar {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .step-indicator {
      font-size: 0.75rem;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--rose-soft);
    }

    .card {
      width: 100%;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      backdrop-filter: blur(12px);
      border-radius: 24px;
      padding: 26px 22px;
      text-align: left;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.35);
    }

    .card-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.9rem;
      color: var(--rose-soft);
      margin-bottom: 12px;
      font-weight: 600;
    }

    .letter-text {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.24rem;
      line-height: 1.65;
      color: rgba(249, 238, 241, 0.92);
    }

    .letter-text p + p {
      margin-top: 14px;
    }

    .signature {
      margin-top: 20px;
      font-style: italic;
      color: var(--rose-bright);
      font-size: 1.2rem;
    }

    /* Reasons / Memories list */
    .reasons-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-top: 14px;
    }

    .reason-item {
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(242, 184, 198, 0.12);
      border-radius: 16px;
      padding: 14px 16px;
      display: flex;
      align-items: flex-start;
      gap: 12px;
    }

    .reason-num {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--rose-soft);
      line-height: 1.2;
    }

    .reason-body strong {
      display: block;
      font-size: 0.92rem;
      color: var(--rose-bright);
      margin-bottom: 3px;
    }

    .reason-body span {
      font-size: 0.84rem;
      color: var(--text-muted);
      line-height: 1.45;
    }

    /* Interactive Wish Box */
    .wish-box {
      margin-top: 18px;
      padding-top: 16px;
      border-top: 1px dashed rgba(242, 184, 198, 0.2);
      text-align: center;
    }

    .wish-result {
      margin-top: 12px;
      min-height: 24px;
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem;
      font-style: italic;
      color: var(--rose-bright);
    }

    .nav-footer {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-top: 22px;
    }
  </style>
</head>
<body>
  <div class="ambient-layer" id="ambientLayer"></div>

  <main class="app-container">
    <!-- PAGE 1: COVER / WELCOME -->
    <section class="page active" id="page-1">
      <p class="eyebrow">A Special Day For You</p>
      <h1 class="hero-title">Happy Birthday</h1>
      <div class="hero-name">
        <span id="boyfriendName">Firdaus Sufian</span>
        <span class="heart-outline" aria-hidden="true">♡</span>
      </div>
      <p class="subtitle">Someone special deserves something special.</p>
      <button class="btn-primary" type="button" onclick="goToPage(2)">
        Open Your Surprise <span>→</span>
      </button>
    </section>

    <!-- PAGE 2: BIRTHDAY LETTER -->
    <section class="page" id="page-2">
      <div class="top-bar">
        <button class="btn-ghost" type="button" onclick="goToPage(1)">← Back</button>
        <span class="step-indicator">Page 02 / 03</span>
      </div>

      <article class="card">
        <h2 class="card-title">For You, On Your Day</h2>
        <div class="letter-text">
          <p>
            Happy birthday to my favourite person. Thank you for always being my safe place, my laughter, and my best part of every ordinary day.
          </p>
          <p>
            May this new chapter bring you calm mornings, big wins, good health, and every single thing your heart has been quietly wishing for.
          </p>
        </div>
        <p class="signature">Always cheering for you ♡</p>
      </article>

      <div class="nav-footer">
        <button class="btn-ghost" type="button" onclick="goToPage(1)">Start Over</button>
        <button class="btn-primary" type="button" onclick="goToPage(3)">
          Next Page <span>→</span>
        </button>
      </div>
    </section>

    <!-- PAGE 3: LITTLE THINGS & WISH -->
    <section class="page" id="page-3">
      <div class="top-bar">
        <button class="btn-ghost" type="button" onclick="goToPage(2)">← Back</button>
        <span class="step-indicator">Page 03 / 03</span>
      </div>

      <article class="card">
        <h2 class="card-title">Little Things I Love About You</h2>
        <div class="reasons-list">
          <div class="reason-item">
            <span class="reason-num">01</span>
            <div class="reason-body">
              <strong>Your Warmth & Care</strong>
              <span>The way you check in and make me feel heard even on busy days.</span>
            </div>
          </div>
          <div class="reason-item">
            <span class="reason-num">02</span>
            <div class="reason-body">
              <strong>Your Humour</strong>
              <span>How you can turn a stressful mood into a smile in seconds.</span>
            </div>
          </div>
          <div class="reason-item">
            <span class="reason-num">03</span>
            <div class="reason-body">
              <strong>Your Effort</strong>
              <span>Every small detail you remember and every plan you show up for.</span>
            </div>
          </div>
        </div>

        <div class="wish-box">
          <button class="btn-primary" type="button" onclick="revealWish()">
            Tap For A Birthday Wish ✨
          </button>
          <p class="wish-result" id="wishResult"></p>
        </div>
      </article>

      <div class="nav-footer">
        <button class="btn-ghost" type="button" onclick="goToPage(2)">← Letter</button>
        <button class="btn-ghost" type="button" onclick="goToPage(1)">Back To Cover</button>
      </div>
    </section>
  </main>

  <script>
    function goToPage(pageNumber) {
      const pages = document.querySelectorAll('.page');
      pages.forEach((p) => p.classList.remove('active'));

      const target = document.getElementById(`page-${pageNumber}`);
      if (target) {
        target.classList.add('active');
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
    }

    const wishes = [
      "May your year ahead be filled with peace, success, and endless reasons to smile.",
      "Here’s to more late-night talks, shared food, and memories we haven't made yet.",
      "You deserve the world and more — happy birthday once again!"
    ];
    let wishIndex = 0;

    function revealWish() {
      const el = document.getElementById('wishResult');
      el.textContent = wishes[wishIndex % wishes.length];
      wishIndex++;
    }

    // Create subtle floating dots in the background
    (function createAmbientDots() {
      const layer = document.getElementById('ambientLayer');
      const count = 18;
      for (let i = 0; i < count; i++) {
        const dot = document.createElement('span');
        dot.className = 'floating-dot';
        const size = Math.floor(Math.random() * 6) + 3;
        dot.style.width = `${size}px`;
        dot.style.height = `${size}px`;
        dot.style.left = `${Math.random() * 100}%`;
        dot.style.animationDuration = `${Math.random() * 9 + 8}s`;
        dot.style.animationDelay = `${Math.random() * 8}s`;
        layer.appendChild(dot);
      }
    })();
  </script>
</body>
</html>
