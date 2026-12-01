# -movie-recap-creator-
<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#10101c">
  <meta name="description" content="AI Myanmar Movie Recap Creator">
  <title>Movie Recap Creator AI</title>
  <link rel="manifest" href="manifest.json">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="top">
    <div class="logo">🎬</div>
    <div>
      <h2>Movie Recap AI</h2>
      <small>Myanmar Cinematic Creator</small>
    </div>
    <span class="status">AI READY</span>
  </header>

  <main>
    <section class="hero">
      <p class="tag">YOUR AI VIDEO STUDIO</p>
      <h1>Create Your<br><span>Movie Recap</span></h1>
      <p>ရုပ်ရှင်ဇာတ်လမ်းတွေကို မြန်မာအသံနဲ့ ပြန်လည်ဖန်တီးပါ။</p>
    </section>

    <section class="panel">
      <h3>📖 Movie Story</h3>
      <label for="title">Video ခေါင်းစဉ်</label>
      <input id="title" placeholder="ဥပမာ - The Lost World">

      <label for="story">ဇာတ်လမ်းအကျဉ်း / Plot</label>
      <textarea id="story" rows="7"
        placeholder="ရုပ်ရှင်ဇာတ်လမ်းအကြောင်း ရေးထည့်ပါ..."></textarea>

      <label for="duration">Video ကြာချိန်</label>
      <select id="duration">
        <option value="30">30 မိနစ်</option>
        <option value="40" selected>40 မိနစ်</option>
        <option value="50">50 မိနစ်</option>
        <option value="60">60 မိနစ်</option>
      </select>

      <label for="voice">Narration အသံ</label>
      <select id="voice">
        <option value="onyx">မြန်မာအမျိုးသားအသံ</option>
      </select>

      <button id="generateBtn" class="primary">
        ✨ AI Script ဖန်တီးမယ်
      </button>
    </section>

    <section class="panel">
      <h3>📝 AI Recap Script</h3>
      <textarea id="script" rows="10"
        placeholder="AI ရေးပေးမယ့် ဇာတ်ညွှန်း ဒီနေရာမှာ ပေါ်လာပါမယ်..."></textarea>
      <button id="copyBtn" class="secondary">📋 Script Copy</button>
    </section>

    <section class="panel">
      <h3>🎥 Movie Video Upload</h3>
      <input id="videoFile" type="file" accept="video/mp4,video/quicktime,video/*">
      <p class="hint">အသုံးပြုခွင့်ရှိသော Video ဖိုင်ကို ရွေးပါ။</p>
      <button id="renderBtn" class="primary">
        🎬 Myanmar Voice Video ဖန်တီးမယ်
      </button>
      <div id="downloadArea"></div>
    </section>

    <section class="panel">
      <h3>📊 Progress</h3>
      <div class="progress"><div id="progressBar"></div></div>
      <p id="message">စတင်အသုံးပြုနိုင်ပါပြီ။</p>
    </section>
  </main>

  <footer>Movie Recap Creator AI · Version 1.0</footer>
  <script src="app.js"></script>
</body>
</html>

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #0c0c16;
  color: #fff;
  font-family: Arial, sans-serif;
}

.top {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  background: #171727;
  border-bottom: 1px solid #34334b;
}

.logo {
  font-size: 30px;
}

.top h2 {
  margin: 0;
  font-size: 18px;
}

.top small {
  color: #aaa;
}

.status {
  margin-left: auto;
  font-size: 10px;
  color: #5df0ac;
}

main {
  max-width: 650px;
  margin: auto;
  padding: 15px;
}

.hero {
  padding: 30px 5px;
}

.tag {
  color: #b99aff;
  letter-spacing: 3px;
  font-size: 11px;
}

.hero h1 {
  font-size: 38px;
  line-height: 1.2;
}

.hero h1 span {
  color: #ae83ff;
}

.hero p {
  color: #aaa;
  line-height: 1.7;
}

.panel {
  background: #191927;
  border: 1px solid #34334a;
  border-radius: 16px;
  padding: 18px;
  margin-bottom: 18px;
}

.panel h3 {
  margin-top: 0;
  margin-bottom: 20px;
}

label {
  display: block;
  margin: 14px 0 8px;
  color: #c5b6e8;
  font-size: 14px;
}

input, textarea, select {
  width: 100%;
  padding: 13px;
  color: white;
  background: #10101c;
  border: 1px solid #41415c;
  border-radius: 9px;
  font-size: 15px;
}

textarea {
  resize: vertical;
  line-height: 1.7;
}

button {
  width: 100%;
  padding: 15px;
  margin-top: 15px;
  border: 0;
  border-radius: 10px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
}

.primary {
  background: linear-gradient(90deg,#8050e8,#b36aff);
  color: white;
}

.secondary {
  background: #34304b;
  color: white;
}

button:disabled {
  opacity: .5;
}

.hint, #message {
  color: #aaa;
  font-size: 13px;
  line-height: 1.6;
}

.progress {
  height: 9px;
  background: #303044;
  border-radius: 10px;
  overflow: hidden;
}

#progressBar {
  width: 0%;
  height: 100%;
  background: #a77aff;
  transition: width .3s;
}

footer {
  text-align: center;
  padding: 25px;
  color: #777;
  font-size: 12px;
}

#downloadArea a {
  display: block;
  margin-top: 15px;
  color: #b99aff;
  text-align: center;
}

/*
 Movie Recap Creator AI
 Backend URL ကို နောက်အဆင့်မှာ ထည့်ပါ။
*/
const API_BASE = "https://YOUR-BACKEND-URL";

const $ = (id) => document.getElementById(id);

function message(text, percent = 0) {
  $("message").textContent = text;
  $("progressBar").style.width = percent + "%";
}

// Generate AI Burmese script
$("generateBtn").addEventListener("click", async () => {
  const story = $("story").value.trim();
  const duration = Number($("duration").value);

  if (story.length < 20) {
    alert("ဇာတ်လမ်းအကျဉ်း အနည်းဆုံး စာလုံး ၂၀ ရေးထည့်ပါ။");
    return;
  }

  $("generateBtn").disabled = true;
  message("AI ဇာတ်ညွှန်း ရေးသားနေပါသည်...", 25);

  try {
    const response = await fetch(
      API_BASE + "/generate-script",
      {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({
          story_idea: story,
          target_minutes: duration,
          style: "cinematic"
        })
      }
    );

    if (!response.ok) {
      throw new Error(await response.text());
    }

    const data = await response.json();
    $("script").value = data.script;

    message("AI Script အောင်မြင်စွာ ရရှိပါပြီ။", 100);

  } catch (error) {
    message("AI Server ချိတ်ဆက်မှု မအောင်မြင်ပါ။", 0);
    alert("Backend URL ကို စစ်ဆေးပါ။ " + error.message);
  } finally {
    $("generateBtn").disabled = false;
  }
});

// Copy script
$("copyBtn").addEventListener("click", async () => {
  const script = $("script").value;

  if (!script) {
    alert("Copy လုပ်ရန် Script မရှိသေးပါ။");
    return;
  }

  await navigator.clipboard.writeText(script);
  alert("Script Copy လုပ်ပြီးပါပြီ။");
});

// Upload video and create MP4
$("renderBtn").addEventListener("click", async () => {
  const file = $("videoFile").files[0];
  const script = $("script").value.trim();

  if (!file || !script) {
    alert("Video နဲ့ Script နှစ်ခုလုံး ထည့်ပေးပါ။");
    return;
  }

  $("renderBtn").disabled = true;
  $("downloadArea").innerHTML = "";
  message("Video နှင့် မြန်မာအသံ ဖန်တီးနေပါသည်...", 35);

  try {
    const form = new FormData();

    form.append("video", file);
    form.append("script", script);
    form.append("title", $("title").value || "movie-recap");

    const response = await fetch(API_BASE + "/render", {
      method: "POST",
      body: form
    });

    if (!response.ok) {
      throw new Error(await response.text());
    }

    const blob = await response.blob();
    const url = URL.createObjectURL(blob);

    const link = document.createElement("a");
    link.href = url;
    link.download = "my-movie-recap.mp4";
    link.textContent = "⬇ MP4 Video Download လုပ်ရန်";

    $("downloadArea").appendChild(link);
    message("Video ဖန်တီးပြီးပါပြီ။", 100);

  } catch (error) {
    message("Video ဖန်တီးမှု မအောင်မြင်ပါ။", 0);
    alert("Error: " + error.message);
  } finally {
    $("renderBtn").disabled = false;
  }
});

// Register PWA service worker
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("./sw.js")
      .catch(error => console.error("PWA error:", error));
  });
}

{
  "name": "Movie Recap Creator AI",
  "short_name": "Movie Recap",
  "description": "Myanmar AI Movie Recap Creator",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#0c0c16",
  "theme_color": "#10101c"
}

const CACHE_NAME = "movie-recap-v1";

const FILES = [
  "./",
  "./index.html",
  "./style.css",
  "./app.js",
  "./manifest.json"
];

self.addEventListener("install", event => {
  event.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(FILES))
  );
  self.skipWaiting();
});

self.addEventListener("activate", event => {
  event.waitUntil(
    caches.keys().then(keys =>
      Promise.all(
        keys.filter(key => key !== CACHE_NAME)
          .map(key => caches.delete(key))
      )
    )
  );
  self.clients.claim();
});

self.addEventListener("fetch", event => {
  if (event.request.method !== "GET") return;

  event.respondWith(
    fetch(event.request).catch(() =>
      caches.match(event.request)
    )
  );
});
python3 -m http.server 8000 --bind 0.0.0.0
