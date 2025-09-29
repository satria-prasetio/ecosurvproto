<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Fokusin — To‑Do + Wellbeing</title>
  <style>
    :root{
      --bg:#0f172a; /* slate-900 */
      --panel:#111827; /* gray-900 */
      --muted:#94a3b8; /* slate-400 */
      --text:#e5e7eb; /* gray-200 */
      --brand:#22d3ee; /* cyan-400 */
      --ok:#34d399; /* green-400 */
      --warn:#fbbf24; /* amber-400 */
      --danger:#fb7185; /* rose-400 */
      --card:#1f2937; /* gray-800 */
      --chip:#0ea5e9; /* sky-500 */
    }
    html,body{height:100%;}
    body{
      margin:0; font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji","Segoe UI Emoji";
      background:linear-gradient(160deg, var(--bg), #020617 60%);
      color:var(--text);
    }
    .wrap{max-width:1100px;margin:0 auto;padding:24px 16px 48px;}
    header{display:flex;align-items:center;gap:16px;justify-content:space-between;margin-bottom:16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:36px;height:36px;border-radius:12px;background:radial-gradient(circle at 30% 30%, var(--brand), #0ea5e9 50%, transparent 52%), linear-gradient(135deg, #22c55e, transparent 40%); box-shadow:0 0 0 2px #164e63 inset, 0 10px 30px rgba(34,211,238,.25)}
    .title{font-weight:800; letter-spacing:.4px}
    .subtitle{color:var(--muted); font-size:12px}
    .grid{display:grid;grid-template-columns:1.2fr .8fr;gap:16px}
    @media (max-width: 980px){.grid{grid-template-columns:1fr}}
    .card{background:linear-gradient(180deg, rgba(255,255,255,.02), rgba(255,255,255,.01));border:1px solid rgba(255,255,255,.08);border-radius:16px;padding:16px;box-shadow:0 8px 40px rgba(0,0,0,.25)}
    .card h2{margin:0 0 10px 0;font-size:18px}
    .row{display:flex;gap:10px;flex-wrap:wrap}
    input, select, textarea, button{background:#0b1220;color:var(--text);border:1px solid rgba(255,255,255,.08);padding:10px 12px;border-radius:12px;outline:none}
    input:focus, textarea:focus, select:focus{border-color:var(--brand); box-shadow:0 0 0 3px rgba(34,211,238,.12)}
    button{cursor:pointer; font-weight:600}
    button.primary{background:linear-gradient(180deg, #06b6d4, #0891b2); border-color:#0891b2}
    button.ghost{background:transparent}
    label{font-size:12px;color:var(--muted)}
    .list{display:flex;flex-direction:column;gap:12px;margin-top:10px}
    .task{display:grid;grid-template-columns:auto 1fr auto;gap:10px;align-items:center;background:var(--card);border-radius:14px;padding:10px;border:1px solid rgba(255,255,255,.06)}
    .task time{color:var(--muted);font-size:12px}
    .tag{font-size:11px;padding:4px 8px;border-radius:999px;background:rgba(34,211,238,.15);border:1px solid rgba(34,211,238,.35);color:#a5f3fc}
    .today{display:grid;grid-template-columns:80px 1fr;gap:10px;margin-top:12px}
    .hours{display:flex;flex-direction:column;gap:6px;color:var(--muted);font-size:11px}
    .timeline{position:relative;border-left:1px dashed rgba(255,255,255,.12); padding-left:16px;}
    .block{position:relative;margin:8px 0;padding:8px 10px;border-radius:12px;background:rgba(99,102,241,.15);border:1px solid rgba(99,102,241,.35)}
    .now{position:absolute; left:-8px; width:8px; height:8px; background:#f43f5e; border-radius:50%; box-shadow:0 0 0 4px rgba(244,63,94,.25)}
    .chip{font-size:11px;padding:4px 8px;border-radius:999px;background:rgba(14,165,233,.15);border:1px solid rgba(14,165,233,.35);color:#bae6fd}
    .small{font-size:12px;color:var(--muted)}
    .affirm-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}
    .bubble{background:var(--card);padding:10px;border-radius:12px;border:1px solid rgba(255,255,255,.06)}
    .msg{display:flex;gap:10px;align-items:flex-start}
    .msg .who{font-size:11px;color:var(--muted);}
    .msg p{margin:4px 0 0}
    .right{justify-content:flex-end}
    .danger{color:#fecaca}
    footer{margin-top:18px;color:var(--muted);font-size:12px}
    .sr{position:absolute;left:-9999px}
    .divider{height:1px;background:rgba(255,255,255,.08);margin:8px 0}
    .toggle{display:flex;gap:8px;align-items:center}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div aria-hidden="true" class="logo"></div>
        <div>
          <div class="title">Fokusin</div>
          <div class="subtitle">To‑Do + Wellbeing untuk pekerja-kuliah</div>
        </div>
      </div>
      <div class="toggle">
        <label for="sound">Bunyi alarm</label>
        <input id="sound" type="checkbox" checked />
      </div>
    </header>

    <div class="grid">
      <!-- LEFT: Task & Time blocking -->
      <section class="card">
        <h2>1) To‑Do & Time Blocking</h2>
        <form id="taskForm" class="row" autocomplete="off">
          <div>
            <label>Judul tugas</label><br>
            <input id="tTitle" placeholder="Contoh: Kerjakan laporan QA" required />
          </div>
          <div>
            <label>Mulai</label><br>
            <input id="tStart" type="datetime-local" required />
          </div>
          <div>
            <label>Selesai</label><br>
            <input id="tEnd" type="datetime-local" required />
          </div>
          <div>
            <label>Label</label><br>
            <select id="tLabel">
              <option value="Kerja">Kerja</option>
              <option value="Kuliah">Kuliah</option>
              <option value="Pribadi">Pribadi</option>
            </select>
          </div>
          <div style="flex:1 0 100%;"></div>
          <div style="flex:1 0 100%">
            <label>Catatan</label><br>
            <input id="tNote" placeholder="Detail kecil, link, dsb." />
          </div>
          <button class="primary" type="submit">Tambah & Jadwalkan Alarm</button>
          <button class="ghost" id="clearPast" type="button">Bersihkan yang lewat</button>
        </form>

        <div class="divider"></div>

        <div class="row" style="justify-content:space-between;align-items:center">
          <div>
            <strong>Jadwal Hari Ini</strong>
            <div class="small">Blok waktu membantu mencegah multitasking berlebihan & decision fatigue.</div>
          </div>
          <div class="small" id="todayStr"></div>
        </div>

        <div class="today">
          <div class="hours" id="hours"></div>
          <div class="timeline" id="timeline"></div>
        </div>

        <div class="divider"></div>

        <strong>Semua Tugas</strong>
        <div id="taskList" class="list" aria-live="polite"></div>
      </section>

      <!-- RIGHT: Affirmations & Venting chat -->
      <section class="card">
        <h2>2) Afirmasi Positif</h2>
        <div class="small">Pilih suasana hati. Dapatkan afirmasi yang selaras, singkat, dan realistis.</div>
        <div class="row" style="margin-top:8px">
          <button class="chip" data-mood="senang">Senang</button>
          <button class="chip" data-mood="sedih">Sedih</button>
          <button class="chip" data-mood="marah">Marah</button>
          <button class="chip" data-mood="kecewa">Kecewa</button>
        </div>
        <div id="affirm" class="bubble" style="margin-top:10px"></div>

        <div class="divider"></div>
        <h2>3) Tempat Bercerita (Chat AI ringan)</h2>
        <div class="small">Curhat singkat. Bot akan merespon dengan refleksi & langkah kecil (bukan diagnosis).</div>
        <div id="chat" class="list" style="max-height:300px;overflow:auto">
          <div class="msg">
            <div>
              <div class="who">Bot</div>
              <p>Halo, aku siap mendengar. Apa yang sedang kamu alami hari ini?</p>
            </div>
          </div>
        </div>
        <form id="chatForm" class="row" style="margin-top:8px">
          <label class="sr" for="chatInput">Pesan</label>
          <input id="chatInput" placeholder="Tulis di sini..." />
          <button class="primary" type="submit">Kirim</button>
          <button class="ghost" id="quickSOS" type="button">Butuh bantuan?</button>
        </form>

        <footer>
          <strong>Catatan keselamatan:</strong> Ini bukan pengganti profesional. Jika kamu berada dalam bahaya atau mengalami krisis, segera hubungi layanan darurat setempat atau tenaga kesehatan terdekat.
        </footer>
      </section>
    </div>
  </div>

<script>
  // ===== Utilities =====
  const $ = (q)=>document.querySelector(q);
  const $$ = (q)=>Array.from(document.querySelectorAll(q));
  const store = {
    get(){ try { return JSON.parse(localStorage.getItem('fokusin.tasks')||'[]'); } catch(e){ return [] } },
    set(v){ localStorage.setItem('fokusin.tasks', JSON.stringify(v)); }
  };
  const fmt = (d)=> new Date(d).toLocaleString('id-ID', { dateStyle:'medium', timeStyle:'short' });
  const fmtTime = (d)=> new Date(d).toLocaleTimeString('id-ID', { hour:'2-digit', minute:'2-digit' });

  // ===== Affirmations (CBT-informed, realistic) =====
  const AFF = {
    senang:[
      "Nikmati momen ini. Kamu berhak merayakan kemajuan sekecil apa pun.",
      "Energi baik ini bisa jadi bahan bakar tugas berikutnya—tanpa harus sempurna.",
      "Syukuri diri yang sudah bertahan sejauh ini, itu bukan hal kecil.",
    ],
    sedih:[
      "Perasaan sedih valid. Ambil napas pelan 4-4-6 dan lakukan satu hal kecil saja.",
      "Kamu tidak sendirian. Mengurangi beban bisa dimulai dari langkah 5 menit.",
      "Hari berat bukan berarti kamu lemah; ini tanda kamu butuh jeda yang manusiawi.",
    ],
    marah:[
      "Amarah memberi sinyal nilai yang penting. Tarik jeda 90 detik sebelum merespon.",
      "Kamu boleh marah dan tetap memilih tindakan yang membantu tujuanmu.",
      "Salurkan energi: jalan 5 menit atau tulis draf tanpa kirim, lalu tinjau lagi.",
    ],
    kecewa:[
      "Kekecewaan berarti kamu peduli. Arahkan ke rencana perbaikan kecil yang realistis.",
      "Tidak sesuai harapan itu wajar. Fokus pada hal yang bisa kamu kontrol hari ini.",
      "Ukur kemajuan, bukan kesempurnaan. 1% lebih baik tetap berarti maju.",
    ]
  };

  // ===== Tasks State =====
  let tasks = store.get();
  let timers = new Map();

  function save(){ store.set(tasks); render(); scheduleAll(); }

  // ===== Render Tasks List =====
  function render(){
    // Sort by start time
    tasks.sort((a,b)=> new Date(a.start) - new Date(b.start));
    const list = $('#taskList');
    list.innerHTML = '';
    tasks.forEach((t,i)=>{
      const li = document.createElement('div'); li.className='task';
      const chk = document.createElement('input'); chk.type='checkbox'; chk.checked=!!t.done; chk.title='Tandai selesai';
      chk.addEventListener('change',()=>{ t.done = chk.checked; save(); });
      const mid = document.createElement('div');
      const title = document.createElement('div'); title.innerHTML = `<strong>${t.title}</strong> <span class="tag">${t.label||''}</span>`;
      const time = document.createElement('time'); time.textContent = `${fmtTime(t.start)} → ${fmtTime(t.end)} • ${new Date(t.start).toLocaleDateString('id-ID',{weekday:'long'})}`;
      const note = document.createElement('div'); note.className='small'; note.textContent = t.note||'';
      mid.appendChild(title); mid.appendChild(time); if(t.note) mid.appendChild(note);
      const right = document.createElement('div');
      const del = document.createElement('button'); del.textContent='Hapus'; del.className='ghost';
      del.addEventListener('click',()=>{ tasks.splice(i,1); save(); });
      right.appendChild(del);
      li.appendChild(chk); li.appendChild(mid); li.appendChild(right);
      list.appendChild(li);
    });
    renderToday();
  }

  // ===== Render Timeline (Today) =====
  function renderToday(){
    const now = new Date();
    const startDay = new Date(now); startDay.setHours(0,0,0,0);
    const endDay = new Date(now); endDay.setHours(23,59,59,999);
    $('#todayStr').textContent = now.toLocaleDateString('id-ID', {weekday:'long', year:'numeric', month:'long', day:'numeric'});

    const hours = $('#hours'); hours.innerHTML='';
    for(let h=0; h<24; h++){
      const d = document.createElement('div'); d.textContent = (''+h).padStart(2,'0')+':00'; hours.appendChild(d);
    }

    const tl = $('#timeline'); tl.innerHTML='';

    // Now dot
    const nowDot = document.createElement('div'); nowDot.className='now'; tl.appendChild(nowDot);
    function placeNow(){
      const pct = (now.getHours()*60 + now.getMinutes())/(24*60);
      nowDot.style.top = (pct*tl.clientHeight - 4)+'px';
    }
    const obs = new ResizeObserver(placeNow); obs.observe(tl); placeNow(); setInterval(()=>{placeNow()}, 60000);

    const todayTasks = tasks.filter(t=>{
      const s = new Date(t.start), e=new Date(t.end);
      return s <= endDay && e >= startDay; // overlaps today
    });

    todayTasks.forEach(t=>{
      const s = new Date(t.start), e=new Date(t.end);
      const total = 24*60;
      const top = ((s.getHours()*60 + s.getMinutes())/total)*tl.clientHeight;
      const height = Math.max(36, ((e - s)/60000)/total * tl.clientHeight);
      const b = document.createElement('div'); b.className='block';
      b.style.position='absolute'; b.style.top=top+'px'; b.style.height=height+'px'; b.style.right='8px'; b.style.left='0';
      b.innerHTML = `<strong>${t.title}</strong><div class='small'>${fmtTime(t.start)}–${fmtTime(t.end)} • ${t.label}</div>`;
      tl.appendChild(b);
    });
  }

  // ===== Alarms & Notifications =====
  async function notify(title, body){
    const soundOn = $('#sound').checked;
    if ('Notification' in window){
      if(Notification.permission === 'default'){
        try{ await Notification.requestPermission(); }catch(e){}
      }
      if(Notification.permission === 'granted'){
        new Notification(title, { body });
      }
    }
    if(soundOn){
      try{
        const a = new Audio();
        // Generate short beep
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const o = ctx.createOscillator(); const g = ctx.createGain();
        o.connect(g); g.connect(ctx.destination); o.type='sine'; o.frequency.value=880; g.gain.value=0.001; o.start();
        g.gain.exponentialRampToValueAtTime(0.2, ctx.currentTime+0.02);
        g.gain.exponentialRampToValueAtTime(0.00001, ctx.currentTime+0.8);
        o.stop(ctx.currentTime+0.8);
      }catch(e){ /* ignore */ }
    }
    // Always fallback
    if(!('Notification' in window) || Notification.permission==='denied'){
      alert(title + "\n\n" + body);
    }
  }

  function schedule(task){
    // Clear previous
    if(timers.has(task.id)){ clearTimeout(timers.get(task.id)); }
    const ms = new Date(task.start) - new Date();
    if(ms > 0){
      const tid = setTimeout(()=>{
        notify('Mulai: '+task.title, `${fmtTime(task.start)} • Label: ${task.label}`);
      }, Math.min(ms, 2147483647)); // clamp for long timeouts
      timers.set(task.id, tid);
    }
  }

  function scheduleAll(){ timers.forEach((v,k)=>clearTimeout(v)); timers.clear(); tasks.forEach(schedule); }

  // ===== Forms =====
  $('#taskForm').addEventListener('submit', (e)=>{
    e.preventDefault();
    const title = $('#tTitle').value.trim();
    const start = $('#tStart').value; const end = $('#tEnd').value;
    if(!title || !start || !end){ return; }
    if(new Date(end) <= new Date(start)){
      notify('Waktu tidak valid', 'Waktu selesai harus setelah waktu mulai.');
      return;
    }
    const t = { id: crypto.randomUUID(), title, start, end, label: $('#tLabel').value, note: $('#tNote').value, done:false };
    tasks.push(t); save();
    e.target.reset();
  });

  $('#clearPast').addEventListener('click', ()=>{
    const now = Date.now();
    tasks = tasks.filter(t=> new Date(t.end).getTime() > now || !t.done);
    save();
  });

  // ===== Affirmations UI =====
  $$('.chip').forEach(btn=> btn.addEventListener('click', ()=>{
    const mood = btn.dataset.mood; const list = AFF[mood]||[];
    const pick = list[Math.floor(Math.random()*list.length)]||'Tarik napas. Kamu cukup — satu langkah kecil cukup.';
    $('#affirm').textContent = pick;
  }));

  // ===== Lightweight supportive bot (rule-based) =====
  function botReply(text){
    const t = text.toLowerCase();
    let mood = 'netral';
    if(/sedih|down|murung|nangis/.test(t)) mood='sedih';
    else if(/marah|kesal|kesel|geram|emosi/.test(t)) mood='marah';
    else if(/takut|cemas|anx|panik/.test(t)) mood='cemas';
    else if(/kecewa|menyesal|gagal/.test(t)) mood='kecewa';
    else if(/senang|lega|happy/.test(t)) mood='senang';

    const starters = {
      sedih: "Terima kasih sudah berbagi. Sedih itu valid. Mau coba istirahat 5 menit dan pilih 1 langkah kecil?",
      marah: "Kedengaran menjengkelkan. Boleh coba jeda 90 detik sebelum ambil tindakan? Apa satu hal yang bisa kamu kendalikan?",
      cemas: "Kecemasan bisa terasa nyata. Coba napas 4-4-6 tiga kali, lalu pilih tugas 5 menit untuk meng-grounding.",
      kecewa:"Rasanya berat saat harapan tak sesuai. Apa pelajaran kecil yang bisa kamu bawa ke langkah berikutnya?",
      senang:"Ikut senang mendengarnya! Ingin memanfaatkan momentum ini untuk satu tugas singkat?",
      netral:"Aku mendengar kamu. Bisa ceritakan bagian tersulitnya dalam 1 kalimat?"
    };

    const skills = [
      "• Teknik 4-4-6: tarik 4 dtk, tahan 4 dtk, hembus 6 dtk (×3).",
      "• Atur ekspektasi: cukup 1% lebih baik hari ini.",
      "• Time blocking: jadwalkan slot 25–50 menit + 5–10 menit jeda.",
      "• Catat pikiran otomatis, uji: fakta atau asumsi?",
    ];

    let reply = starters[mood] + "\n" + skills[Math.floor(Math.random()*skills.length)];

    // Safety keyword nudge
    if(/bunuh diri|mengakhiri hidup|tidak mau hidup|self\s*harm|menyakiti diri|suicide|gantung diri/.test(t)){
      reply = "Aku sangat menyesal kamu merasakan ini. Kamu pantas mendapatkan bantuan manusia sekarang juga. Jika kamu berada dalam bahaya atau berpikir untuk melukai diri, segera hubungi layanan darurat setempat atau tenaga kesehatan terdekat. Kamu tidak sendirian.";
    }

    return reply;
  }

  $('#chatForm').addEventListener('submit', (e)=>{
    e.preventDefault();
    const inp = $('#chatInput'); const text = inp.value.trim(); if(!text) return;
    const chat = $('#chat');
    const mine = document.createElement('div'); mine.className='msg right';
    mine.innerHTML = `<div><div class='who'>Kamu</div><p>${text.replace(/</g,'&lt;')}</p></div>`;
    chat.appendChild(mine);
    chat.scrollTop = chat.scrollHeight;
    inp.value='';

    setTimeout(()=>{
      const bot = document.createElement('div'); bot.className='msg';
      bot.innerHTML = `<div><div class='who'>Bot</div><p>${botReply(text).replace(/</g,'&lt;').replace(/\n/g,'<br>')}</p></div>`;
      chat.appendChild(bot); chat.scrollTop = chat.scrollHeight;
    }, 400);
  });

  $('#quickSOS').addEventListener('click', ()=>{
    notify('Butuh bantuan segera?', 'Hubungi layanan darurat setempat atau tenaga kesehatan terdekat.');
  });

  // ===== Init =====
  render(); scheduleAll();
</script>
</body>
</html>
