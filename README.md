<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>رسالة بينك لك ✨</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --pink-bg-1: #fff2f7;
      --pink-bg-2: #ffe3ee;
      --card-bg: #ffffff;
      --pink-soft: #ffd6e7;
      --pink-border: #f7b5d1;
      --pink-accent: #d94885;
      --pink-accent-hover: #be336e;
      --text-main: #4a152b;
      --text-muted: #7d3b56;
      --shadow: 0 14px 35px rgba(217, 72, 133, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Cairo', sans-serif;
      min-height: 100vh;
      background: linear-gradient(155deg, var(--pink-bg-1) 0%, var(--pink-bg-2) 100%);
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .container {
      width: 100%;
      max-width: 540px;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      border: 2px solid var(--pink-soft);
      border-radius: 28px;
      padding: 28px 22px;
      box-shadow: var(--shadow);
    }

    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 18px;
      flex-wrap: wrap;
    }

    .badge {
      background: var(--pink-soft);
      color: var(--pink-accent);
      font-weight: 700;
      font-size: 0.85rem;
      padding: 6px 14px;
      border-radius: 999px;
    }

    .audio-control {
      background: #fff;
      border: 1.5px solid var(--pink-border);
      color: var(--text-main);
      font-family: 'Cairo', sans-serif;
      font-size: 0.85rem;
      font-weight: 700;
      padding: 6px 14px;
      border-radius: 999px;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .audio-control:hover {
      background: var(--pink-bg-1);
    }

    .progress-wrap {
      width: 100%;
      height: 8px;
      background: var(--pink-soft);
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 24px;
    }

    .progress-bar {
      height: 100%;
      width: 25%;
      background: linear-gradient(90deg, #f48fb1, var(--pink-accent));
      border-radius: 999px;
      transition: width 0.35s ease;
    }

    .step {
      display: none;
      animation: fadeIn 0.35s ease;
    }

    .step.active {
      display: block;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    h1, h2 {
      font-size: 1.35rem;
      line-height: 1.6;
      margin-bottom: 10px;
      color: var(--text-main);
      text-align: center;
    }

    .subtitle {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 22px;
      line-height: 1.7;
    }

    .options {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      margin-bottom: 18px;
    }

    .options-single-col {
      grid-template-columns: 1fr;
    }

    @media (max-width: 440px) {
      .options {
        grid-template-columns: 1fr;
      }
    }

    .btn-option {
      background: #fff;
      border: 2px solid var(--pink-border);
      border-radius: 20px;
      padding: 16px 14px;
      font-family: 'Cairo', sans-serif;
      font-size: 1rem;
      font-weight: 700;
      color: var(--text-main);
      cursor: pointer;
      transition: all 0.22s ease;
      box-shadow: 0 6px 16px rgba(247, 181, 209, 0.25);
    }

    .btn-option:hover {
      background: var(--pink-bg-1);
      border-color: var(--pink-accent);
      transform: translateY(-2px);
    }

    .btn-option.selected {
      background: var(--pink-soft);
      border-color: var(--pink-accent);
      color: var(--pink-accent);
    }

    .reaction-box {
      background: var(--pink-bg-1);
      border: 1.5px dashed var(--pink-accent);
      border-radius: 20px;
      padding: 16px;
      text-align: center;
      margin-top: 14px;
      display: none;
    }

    .reaction-box.show {
      display: block;
      animation: fadeIn 0.3s ease;
    }

    .reaction-text {
      font-size: 1.1rem;
      font-weight: 800;
      color: var(--pink-accent);
      margin-bottom: 12px;
      line-height: 1.7;
    }

    .now-playing {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .btn-primary {
      background: var(--pink-accent);
      color: #fff;
      border: none;
      border-radius: 16px;
      padding: 12px 22px;
      font-family: 'Cairo', sans-serif;
      font-size: 0.98rem;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.2s ease, transform 0.2s ease;
      display: inline-block;
    }

    .btn-primary:hover {
      background: var(--pink-accent-hover);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: #fff;
      color: var(--pink-accent);
      border: 2px solid var(--pink-accent);
      border-radius: 16px;
      padding: 10px 18px;
      font-family: 'Cairo', sans-serif;
      font-size: 0.92rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
      display: inline-block;
    }

    .btn-secondary:hover {
      background: var(--pink-soft);
    }

    .action-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .final-card {
      background: linear-gradient(160deg, #fff5f9 0%, #ffe6f0 100%);
      border: 2px solid var(--pink-border);
      border-radius: 24px;
      padding: 24px 20px;
      box-shadow: 0 12px 28px rgba(217, 72, 133, 0.12);
    }

    .final-tag {
      display: inline-block;
      background: #fff;
      color: var(--pink-accent);
      border: 1px solid var(--pink-border);
      font-size: 0.82rem;
      font-weight: 700;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    .final-title {
      font-size: 1.3rem;
      font-weight: 800;
      color: var(--pink-accent);
      margin-bottom: 14px;
      text-align: center;
    }

    .message-box {
      background: rgba(255, 255, 255, 0.85);
      border: 1.5px dashed var(--pink-accent);
      border-radius: 18px;
      padding: 18px;
      min-height: 150px;
      line-height: 1.9;
      font-size: 0.98rem;
      color: var(--text-main);
      white-space: pre-line;
    }

    .song-banner {
      margin-top: 14px;
      background: #fff;
      border-radius: 14px;
      padding: 10px 14px;
      font-size: 0.88rem;
      color: var(--text-muted);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      border: 1px solid var(--pink-soft);
    }

    .song-name {
      font-weight: 700;
      color: var(--pink-accent);
    }

    .lyrics-toggle-wrap {
      text-align: center;
      margin-top: 14px;
    }

    .lyrics-box {
      display: none;
      margin-top: 12px;
      background: rgba(255, 255, 255, 0.9);
      border: 1.5px solid var(--pink-border);
      border-radius: 18px;
      padding: 16px;
      max-height: 240px;
      overflow-y: auto;
      line-height: 1.85;
      font-size: 0.9rem;
      color: var(--text-main);
      white-space: pre-line;
      text-align: left;
      direction: ltr;
    }

    .lyrics-box.show {
      display: block;
      animation: fadeIn 0.3s ease;
    }

    .lyrics-header {
      font-family: 'Cairo', sans-serif;
      direction: rtl;
      text-align: center;
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--pink-accent);
      margin-bottom: 10px;
      padding-bottom: 6px;
      border-bottom: 1px dashed var(--pink-border);
    }

    .restart-wrap {
      text-align: center;
      margin-top: 18px;
    }

    .status-note {
      margin-top: 12px;
      font-size: 0.8rem;
      color: var(--text-muted);
      text-align: center;
      min-height: 20px;
    }
  </style>
</head>
<body>
  <main class="container">
    <div class="top-bar">
      <span class="badge">🌸 بينك &amp; موسيقى</span>
      <button type="button" class="audio-control" id="toggleAudioBtn">⏸ إيقاف الصوت</button>
    </div>

    <div class="progress-wrap">
      <div class="progress-bar" id="progressBar"></div>
    </div>

    <!-- السؤال الأول -->
    <section class="step active" id="step1">
      <h1>وش تختار تسمع أول شيء؟ 🎧</h1>
      <p class="subtitle">اختاري واحدة من الأغنيتين عشان نبدأ</p>

      <div class="options">
        <button type="button" class="btn-option" id="btnEarrings" onclick="chooseSong('earrings', 'Earrings')">
          ✨ Earrings
        </button>
        <button type="button" class="btn-option" id="btnNotion" onclick="chooseSong('notion', 'Notion')">
          🌙 Notion
        </button>
      </div>

      <div class="reaction-box" id="songReaction">
        <div class="now-playing" id="nowPlayingText">جاري تشغيل الأغنية...</div>
        <div class="reaction-text" id="songReactionText">هتحبهم قريبا وهتشوف 🤌🏿</div>
        <div class="action-row" id="songActions">
          <button type="button" class="btn-primary" onclick="goToStep(2)">التالي ⬅️</button>
        </div>
      </div>
    </section>

    <!-- السؤال الثاني -->
    <section class="step" id="step2">
      <h2>لو خيروك تحب مصر أو جهنم؟ 🤔</h2>
      <p class="subtitle">جاوبي بصراحة</p>

      <div class="options">
        <button type="button" class="btn-option" id="btnEgypt" onclick="choosePlace('egypt')">
          🇪🇬 مصر
        </button>
        <button type="button" class="btn-option" id="btnHell" onclick="choosePlace('hell')">
          🔥 جهنم
        </button>
      </div>

      <div class="reaction-box" id="placeReaction">
        <div class="reaction-text" id="placeReactionText"></div>
        <div id="nextToStep3Wrap" style="display: none;">
          <button type="button" class="btn-primary" onclick="goToStep(3)">التالي ⬅️</button>
        </div>
      </div>
    </section>

    <!-- السؤال الثالث -->
    <section class="step" id="step3">
      <h2>مين ساره؟ 👀</h2>
      <p class="subtitle">جرّب الخيارات وشوف وش يطلع لك</p>

      <div class="options options-single-col">
        <button type="button" class="btn-option" id="btnSara1" onclick="chooseSara('sara1')">
          طيزي يا لارا
        </button>
        <button type="button" class="btn-option" id="btnSara2" onclick="chooseSara('sara2')">
          معرفش
        </button>
        <button type="button" class="btn-option" id="btnSara67" style="display: none;" onclick="chooseSara('sara67')">
          67
        </button>
      </div>

      <div class="reaction-box" id="saraReaction">
        <div class="reaction-text" id="saraReactionText"></div>
        <div id="nextToFinalWrap" style="display: none;">
          <button type="button" class="btn-primary" onclick="openFinalCard()">افتح الرسالة النهائية 💌</button>
        </div>
      </div>
    </section>

    <!-- البطاقة النهائية -->
    <section class="step" id="step4">
      <div class="final-card">
        <span class="final-tag">💌 الرسالة النهائية</span>
        <div class="final-title">رسالتي لك 🌸</div>

        <div class="message-box" id="finalMessageText">كركومييي بيسيتييي
ممكن تلاقي كثير اخطاء في هذا الموقع  بس هذي تجربتي الاولى احاول اعمل اي شي عشان اعبر عن شكري للاشياء  الي تعملها ليا كل يوم وكل ابتسامه وكسم كل شي

وانا مستعده  اتعلم البرمجه خصيصا عشانك وهذي تجربتي الاولى
I just want to say thank you Bestie  for making me happy all the time
بدي احكيلك برضو انو لا تخليني سبب في تضييع دراستك ومستواك
ركز بدرساتك وانا عمري ما زعلت بسبب تافه زي تأخيرك بالعكس رح اتفهمك وانا بنفسي احيكلك ان  كسم دراستك اهم 

وبس يعني قلت هجرب اول تجربه ليا في صنع شي خاص ليك او اي شي يسعدك زي ما تسعدني  كل يوم</div>

        <div class="song-banner">
          <span>🎵 الأغنية الحالية:</span>
          <span class="song-name">I Thought I Saw Your Face Today</span>
        </div>

        <div class="lyrics-toggle-wrap">
          <button type="button" class="btn-secondary" id="toggleLyricsBtn" onclick="toggleLyrics()">
            🎶 عرض كلمات الأغنية
          </button>
        </div>

        <div class="lyrics-box" id="lyricsBox">
          <div class="lyrics-header">🎶 كلمات أغنية: I Thought I Saw Your Face Today</div>
        </div>

        <div class="restart-wrap">
          <button type="button" class="btn-primary" onclick="restartExperience()">إعادة من البداية</button>
        </div>
      </div>
    </section>

    <div class="status-note" id="statusNote"></div>
  </main>

  <audio id="player" preload="auto"></audio>

  <script>
    const player = document.getElementById('player');
    const toggleAudioBtn = document.getElementById('toggleAudioBtn');
    const progressBar = document.getElementById('progressBar');
    const statusNote = document.getElementById('statusNote');

    const TRACKS = {
      earrings: { src: 'earrings_clean.mp3', startFromHalf: true },
      notion: { src: 'notion.mp3', startFromHalf: false },
      face: { src: 'face_clean.mp3', startFromHalf: true }
    };

    let triedSara1 = false;
    let triedSara2 = false;

    function setStatus(msg) {
      statusNote.textContent = msg || '';
    }

    function playTrack(trackKey, labelText) {
      const track = TRACKS[trackKey];
      if (!track) return;

      toggleAudioBtn.textContent = '⏸ إيقاف الصوت';
      player.pause();
      player.removeAttribute('src');
      player.load();
      player.src = track.src;

      const startPlayback = () => {
        if (track.startFromHalf && Number.isFinite(player.duration) && player.duration > 0) {
          try {
            player.currentTime = player.duration / 2;
          } catch (_) {}
        } else {
          try {
            player.currentTime = 0;
          } catch (_) {}
        }

        const playPromise = player.play();
        if (playPromise !== undefined) {
          playPromise
            .then(() => {
              setStatus(labelText ? `يتم الآن تشغيل: ${labelText}` : '');
            })
            .catch(() => {
              setStatus('تعذر تشغيل ' + track.src + ' — تأكدي أن الملف مرفوع بنفس الاسم في المستودع');
            });
        }
      };

      if (player.readyState >= 1) {
        startPlayback();
      } else {
        const onMeta = () => {
          player.removeEventListener('loadedmetadata', onMeta);
          startPlayback();
        };
        const onErr = () => {
          player.removeEventListener('error', onErr);
          setStatus('تعذر تحميل الملف ' + track.src + ' — تأكدي من رفعه بصيغة MP3 نظيفة');
        };
        player.addEventListener('loadedmetadata', onMeta, { once: true });
        player.addEventListener('error', onErr, { once: true });
        player.load();
      }
    }

    function chooseSong(key, title) {
      document.getElementById('btnEarrings').classList.toggle('selected', key === 'earrings');
      document.getElementById('btnNotion').classList.toggle('selected', key === 'notion');

      document.getElementById('nowPlayingText').textContent = `تشغيل الآن: ${title}`;
      const reactionText = document.getElementById('songReactionText');
      const songActions = document.getElementById('songActions');

      if (key === 'earrings') {
        reactionText.textContent = 'ما تحبها صح ؟ اسمع الثانيه';
        songActions.innerHTML = `
          <button type="button" class="btn-primary" onclick="chooseSong('notion', 'Notion')">🌙 اسمع الثانية (Notion)</button>
          <button type="button" class="btn-secondary" onclick="goToStep(2)">التالي ⬅️</button>
        `;
      } else {
        reactionText.textContent = 'هتحبهم قريبا وهتشوف 🤌🏿';
        songActions.innerHTML = `
          <button type="button" class="btn-primary" onclick="goToStep(2)">التالي ⬅️</button>
        `;
      }

      document.getElementById('songReaction').classList.add('show');
      playTrack(key, title);
    }

    function choosePlace(choice) {
      const btnEgypt = document.getElementById('btnEgypt');
      const btnHell = document.getElementById('btnHell');
      const reactionBox = document.getElementById('placeReaction');
      const reactionText = document.getElementById('placeReactionText');
      const nextWrap = document.getElementById('nextToStep3Wrap');

      btnEgypt.classList.toggle('selected', choice === 'egypt');
      btnHell.classList.toggle('selected', choice === 'hell');
      reactionBox.classList.add('show');

      if (choice === 'hell') {
        reactionText.textContent = 'صح صح';
        nextWrap.style.display = 'block';
      } else {
        reactionText.textContent = 'متأكدة؟ جرّبي تفكرين ثاني 😉';
        nextWrap.style.display = 'none';
      }
    }

    function chooseSara(choice) {
      const btnSara1 = document.getElementById('btnSara1');
      const btnSara2 = document.getElementById('btnSara2');
      const btnSara67 = document.getElementById('btnSara67');
      const reactionBox = document.getElementById('saraReaction');
      const reactionText = document.getElementById('saraReactionText');
      const nextWrap = document.getElementById('nextToFinalWrap');

      btnSara1.classList.toggle('selected', choice === 'sara1');
      btnSara2.classList.toggle('selected', choice === 'sara2');
      btnSara67.classList.toggle('selected', choice === 'sara67');
      reactionBox.classList.add('show');

      if (choice === 'sara1') {
        triedSara1 = true;
        reactionText.textContent = 'اه يا عرص🖕🏿';
        nextWrap.style.display = 'none';
      } else if (choice === 'sara2') {
        triedSara2 = true;
        reactionText.textContent = 'اه يا عفوي 🖕🏿';
        nextWrap.style.display = 'none';
      } else if (choice === 'sara67') {
        reactionText.textContent = '67 هو الصح ✨';
        nextWrap.style.display = 'block';
      }

      if (triedSara1 && triedSara2) {
        btnSara67.style.display = 'block';
      }
    }

    function toggleLyrics() {
      const box = document.getElementById('lyricsBox');
      const btn = document.getElementById('toggleLyricsBtn');
      const isOpen = box.classList.toggle('show');
      btn.textContent = isOpen ? '🙈 إخفاء كلمات الأغنية' : '🎶 عرض كلمات الأغنية';
    }

    function goToStep(stepNumber) {
      document.querySelectorAll('.step').forEach((el) => el.classList.remove('active'));
      document.getElementById(`step${stepNumber}`).classList.add('active');

      if (stepNumber === 1) progressBar.style.width = '25%';
      if (stepNumber === 2) progressBar.style.width = '50%';
      if (stepNumber === 3) progressBar.style.width = '75%';
      if (stepNumber === 4) progressBar.style.width = '100%';
    }

    function openFinalCard() {
      goToStep(4);
      playTrack('face', 'I Thought I Saw Your Face Today');
    }

    function restartExperience() {
      player.pause();
      player.currentTime = 0;

      triedSara1 = false;
      triedSara2 = false;

      document.getElementById('btnEarrings').classList.remove('selected');
      document.getElementById('btnNotion').classList.remove('selected');
      document.getElementById('btnEgypt').classList.remove('selected');
      document.getElementById('btnHell').classList.remove('selected');
      document.getElementById('btnSara1').classList.remove('selected');
      document.getElementById('btnSara2').classList.remove('selected');
      document.getElementById('btnSara67').classList.remove('selected');
      document.getElementById('btnSara67').style.display = 'none';

      document.getElementById('songReaction').classList.remove('show');
      document.getElementById('placeReaction').classList.remove('show');
      document.getElem
