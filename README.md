<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Stopwatch (HH:MM:SS + Laps)</title>
  <style>
    :root{
      --bg1:#0b1020; --bg2:#101733; --glass:rgba(255,255,255,.08);
      --primary:#3a7bd5; --primary2:#00d2ff; --text:#eaf2ff; --muted:#b8c4e3;
      --good:#22c55e; --warn:#f59e0b; --danger:#ef4444;
    }
    *{box-sizing:border-box}
    html,body{height:100%; margin:0}
    body{
      font:16px/1.5 system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial;
      color:var(--text);
      background:
        radial-gradient(800px 800px at -10% -10%, rgba(0,210,255,.20), transparent 60%),
        radial-gradient(900px 900px at 110% 10%, rgba(58,123,213,.18), transparent 55%),
        linear-gradient(180deg, var(--bg1), var(--bg2));
      display:grid; place-items:center; padding:24px;
    }

    .card{
      width:min(700px,90vw); padding:28px; border-radius:20px;
      background:var(--glass); border:1px solid rgba(255,255,255,.10);
      backdrop-filter: blur(8px) saturate(120%);
      box-shadow: 0 20px 60px rgba(0,0,0,.35);
    }
    h1{margin:0 0 6px; font-weight:800; letter-spacing:.3px}
    .sub{margin:0 0 22px; color:var(--muted)}

    .display{font-size:clamp(36px,7vw,64px); font-weight:800; letter-spacing:2px; text-align:center;}
    .display span{display:inline-block; min-width:2ch}

    .controls{display:flex; flex-wrap:wrap; gap:10px; justify-content:center; margin:18px 0 8px}
    button{
      appearance:none; border:0; cursor:pointer; padding:10px 16px; border-radius:12px;
      color:#fff; font-weight:700; letter-spacing:.3px; transition:transform .08s ease, filter .15s ease, background .2s ease;
      background:linear-gradient(135deg, var(--primary2), var(--primary));
    }
    button:hover{filter:brightness(1.07)}
    button:active{transform:translateY(1px)}
    .btn-start{background:linear-gradient(135deg, #34d399, #059669)}
    .btn-pause{background:linear-gradient(135deg, #f59e0b, #d97706)}
    .btn-reset{background:linear-gradient(135deg, #ef4444, #b91c1c)}
    .btn-lap{background:linear-gradient(135deg, #60a5fa, #2563eb)}

    .grid{display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-top:16px}
    .panel{
      padding:14px; border-radius:14px; background:rgba(255,255,255,.06);
      border:1px solid rgba(255,255,255,.10);
    }
    .panel h3{margin:0 0 8px; font-size:14px; text-transform:uppercase; letter-spacing:.12em; color:var(--muted)}

    ul#laps{list-style:none; margin:0; padding:0; max-height:240px; overflow:auto}
    #laps li{display:flex; justify-content:space-between; gap:12px; padding:8px 10px; border-radius:10px; background:rgba(255,255,255,.05); margin-bottom:8px; font-weight:600}
    #laps li small{color:var(--muted); font-weight:500}

    .shapes{position:fixed; inset:0; pointer-events:none; z-index:-1}
    .square{position:absolute; width:180px; height:180px; left:40px; top:40px; border-radius:18px; background:linear-gradient(135deg, var(--primary), var(--primary2)); opacity:.25; filter:blur(1px)}
    .circle{position:absolute; width:220px; height:220px; right:40px; bottom:40px; border-radius:50%; background:radial-gradient(circle at 35% 35%, #bfe6ff, var(--primary)); opacity:.22}

    @media (max-width:700px){ .grid{grid-template-columns:1fr} }
  </style>
</head>
<body>
  <div class="shapes" aria-hidden="true">
    <div class="square"></div>
    <div class="circle"></div>
  </div>

  <div class="card" role="application" aria-label="Stopwatch">
    <h1>Stopwatch</h1>
    <p class="sub">Start • Pause • Reset • Track Lap Times (HH:MM:SS)</p>

    <div class="display" id="display" aria-live="polite" aria-atomic="true">
      <span id="hh">00</span>:<span id="mm">00</span>:<span id="ss">00</span>
    </div>

    <div class="controls">
      <button class="btn-start" id="startBtn">Start</button>
      <button class="btn-pause" id="pauseBtn">Pause</button>
      <button class="btn-lap" id="lapBtn">Lap</button>
      <button class="btn-reset" id="resetBtn">Reset</button>
    </div>

    <div class="grid">
      <div class="panel">
        <h3>Elapsed</h3>
        <div id="elapsedText">0 laps • 00:00:00</div>
      </div>
      <div class="panel">
        <h3>Laps</h3>
        <ul id="laps"></ul>
      </div>
    </div>
  </div>

  <script>
    // High-accuracy HH:MM:SS using timestamps
    let startTime = null;    // when the current run started (ms)
    let accumulated = 0;     // total time from previous runs (ms)
    let ticking = null;      // interval id

    const $hh = document.getElementById('hh');
    const $mm = document.getElementById('mm');
    const $ss = document.getElementById('ss');
    const $elapsedText = document.getElementById('elapsedText');
    const $laps = document.getElementById('laps');

    const $start = document.getElementById('startBtn');
    const $pause = document.getElementById('pauseBtn');
    const $reset = document.getElementById('resetBtn');
    const $lap   = document.getElementById('lapBtn');

    function formatHMS(ms){
      const totalSec = Math.floor(ms/1000);
      const h = Math.floor(totalSec/3600);
      const m = Math.floor((totalSec%3600)/60);
      const s = totalSec%60;
      return [h,m,s].map(v=>String(v).padStart(2,'0')).join(':');
    }

    function render(ms){
      const totalSec = Math.floor(ms/1000);
      const h = Math.floor(totalSec/3600);
      const m = Math.floor((totalSec%3600)/60);
      const s = totalSec%60;
      $hh.textContent = String(h).padStart(2,'0');
      $mm.textContent = String(m).padStart(2,'0');
      $ss.textContent = String(s).padStart(2,'0');
      $elapsedText.textContent = `${$laps.children.length} laps • ${formatHMS(ms)}`;
    }

    function now(){ return Date.now(); }

    function start(){
      if (ticking) return; // already running
      startTime = now();
      ticking = setInterval(()=>{
        render(accumulated + (now()-startTime));
      }, 250); // refresh 4x a second for snappy UI while showing seconds
      // immediate paint
      render(accumulated + (now()-startTime));
    }

    function pause(){
      if (!ticking) return;
      accumulated += (now()-startTime);
      clearInterval(ticking); ticking = null; startTime = null;
      render(accumulated);
    }

    function reset(){
      clearInterval(ticking); ticking = null; startTime = null; accumulated = 0;
      $laps.innerHTML = '';
      render(0);
    }

    function lap(){
      const current = ticking ? accumulated + (now()-startTime) : accumulated;
      const li = document.createElement('li');
      const idx = $laps.children.length + 1;
      li.innerHTML = `<span>Lap ${idx}</span><span><small>at</small> ${formatHMS(current)}</span>`;
      $laps.prepend(li); // newest on top
      render(current);
    }

    // wire up
    $start.addEventListener('click', start);
    $pause.addEventListener('click', pause);
    $reset.addEventListener('click', reset);
    $lap.addEventListener('click', lap);

    // initial state
    render(0);
  </script>
</body>
</html>
