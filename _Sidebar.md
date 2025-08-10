New wla page 

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Easy Password Generator — Modern</title>
  <meta name="description" content="Modern, responsive password generator with Urdu & English UI, dark mode, animated gradient background." />
  <style>
    /* Reset & basics */
    :root{
      --bg: #0f1724;
      --card: rgba(255,255,255,0.05);
      --glass: rgba(255,255,255,0.06);
      --muted: rgba(255,255,255,0.7);
      --accent: #7c3aed; /* purple */
      --accent-2: #06b6d4; /* teal */
      --text: #e6eef8;
      --glass-border: rgba(255,255,255,0.06);
    }
    [data-theme="light"]{
      --bg: linear-gradient(180deg,#f7fbff,#eef6ff);
      --card: rgba(10,10,12,0.03);
      --glass: rgba(0,0,0,0.03);
      --muted: rgba(10,10,12,0.75);
      --accent: #6d28d9;
      --accent-2: #0ea5a4;
      --text: #071124;
      --glass-border: rgba(10,10,12,0.06);
    }
    html,body{height:100%}
    body{
      margin:0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: var(--bg);
      color:var(--text);
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      display:flex;
      align-items:center;
      justify-content:center;
      min-height:100vh;
      padding:24px;
      transition:background 0.4s ease,color 0.4s ease;
      overflow:auto;
      background-image: radial-gradient(circle at 10% 20%, rgba(124,58,237,0.12), transparent 10%),
                        radial-gradient(circle at 90% 80%, rgba(6,182,212,0.10), transparent 12%),
                        linear-gradient(135deg, rgba(124,58,237,0.06), rgba(6,182,212,0.06));
    }

    /* animated gradient overlay */
    .bg-anim{
      position:fixed;
      inset:0;
      z-index:-1;
      background: linear-gradient(60deg, rgba(124,58,237,0.12), rgba(6,182,212,0.12), rgba(34,197,94,0.06));
      background-size: 300% 300%;
      animation: gradient 12s ease infinite;
      filter: blur(36px) saturate(110%);
      pointer-events:none;
    }
    @keyframes gradient{
      0%{background-position:0% 50%}
      50%{background-position:100% 50%}
      100%{background-position:0% 50%}
    }

    /* container */
    .wrap{
      width:100%;
      max-width:980px;
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:14px;
      box-shadow: 0 8px 30px rgba(2,6,23,0.6);
      overflow:hidden;
      border:1px solid var(--glass-border);
      backdrop-filter: blur(6px) saturate(120%);
    }
    header{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      padding:18px 20px;
      border-bottom: 1px solid rgba(255,255,255,0.03);
      background: linear-gradient(180deg, rgba(255,255,255,0.01), transparent);
    }
    .brand{
      display:flex;
      align-items:center;
      gap:12px;
    }
    .logo{
      width:44px;
      height:44px;
      background: linear-gradient(135deg,var(--accent),var(--accent-2));
      border-radius:10px;
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
      font-weight:700;
      font-size:18px;
      box-shadow: 0 6px 18px rgba(99,102,241,0.12);
    }
    .brand h1{margin:0;font-size:16px}
    .brand p{margin:0;font-size:12px;color:var(--muted)}

    .controls{display:flex;gap:10px;align-items:center}
    .btn{
      background:transparent;
      border:1px solid rgba(255,255,255,0.06);
      color:var(--text);
      padding:8px 10px;
      border-radius:10px;
      cursor:pointer;
      display:inline-flex;
      gap:8px;
      align-items:center;
      font-size:13px;
    }
    .btn:hover{transform:translateY(-2px);transition:transform 0.15s ease}

    main{
      padding:20px;
      display:grid;
      grid-template-columns: 1fr 380px;
      gap:18px;
    }

    /* left card */
    .card{
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:12px;
      padding:18px;
      box-shadow: inset 0 1px 0 rgba(255,255,255,0.02);
      border:1px solid rgba(255,255,255,0.03);
    }
    .form-row{display:flex;gap:12px;align-items:center;margin-bottom:12px}
    .form-row label{min-width:120px;font-size:14px;color:var(--muted)}
    .checkboxes{display:flex;flex-direction:column;gap:8px;padding:8px 0}
    .option{
      display:flex;gap:8px;align-items:center;
    }
    input[type="range"]{width:100%}
    .slider-wrap{display:flex;gap:12px;align-items:center}
    .value-bubble{
      background:var(--card);
      padding:8px 12px;border-radius:10px;font-weight:600;
      border:1px solid rgba(255,255,255,0.03);
      min-width:48px;text-align:center;
      color:var(--text)
    }

    .generate-row{display:flex;gap:12px;align-items:center;margin-top:10px}
    .primary{
      background: linear-gradient(90deg,var(--accent),var(--accent-2));
      border:none;color:white;padding:10px 14px;border-radius:12px;font-weight:700;cursor:pointer;
      box-shadow: 0 8px 20px rgba(99,102,241,0.12);
    }
    .primary:active{transform:translateY(1px)}
    .secondary{
      background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px 12px;border-radius:12px;cursor:pointer;
    }

    /* right panel (results & preview) */
    .results{
      display:flex;flex-direction:column;gap:12px;
    }
    .preview{
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, "Roboto Mono", monospace;
      padding:12px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));
      border:1px solid rgba(255,255,255,0.02);
      min-height:82px;display:flex;align-items:center;justify-content:center;font-size:16px;color:var(--muted);
      word-break:break-all;
    }
    .pw-list{display:flex;flex-direction:column;gap:10px;max-height:360px;overflow:auto;padding-right:6px}
    .pw-item{
      display:flex;align-items:center;gap:10px;justify-content:space-between;padding:10px;border-radius:10px;
      background: linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.005));
      border:1px solid rgba(255,255,255,0.03);
    }
    .pw-text{
      font-family: ui-monospace, Menlo, monospace;
      font-size:15px;word-break:break-all;flex:1;padding-right:8px;color:var(--text)
    }
    .pw-actions{display:flex;gap:8px;align-items:center}
    .icon-btn{
      background:transparent;border:1px solid rgba(255,255,255,0.04);padding:8px;border-radius:8px;cursor:pointer;
      font-size:14px;
    }

    footer{
      padding:12px 20px;border-top:1px solid rgba(255,255,255,0.02);display:flex;justify-content:space-between;align-items:center;font-size:13px;color:var(--muted)
    }

    /* responsive */
    @media (max-width:940px){
      main{grid-template-columns:1fr; padding:16px}
      .results{order:2}
      .card{order:1}
    }
    @media (max-width:420px){
      header{padding:12px}
      .brand h1{font-size:14px}
      .logo{width:40px;height:40px}
      .btn{padding:7px 8px;font-size:13px}
    }

    /* small helpers */
    .muted{color:var(--muted)}
    .thin{font-weight:500}
    .rtl { direction: rtl; text-align: right; }
  </style>
</head>
<body data-theme="dark">
  <div class="bg-anim" aria-hidden="true"></div>

  <div class="wrap" role="application" aria-label="Password generator app">
    <header>
      <div class="brand">
        <div class="logo" id="logo">YG</div>
        <div>
          <h1 id="brand-title">YourGenerator</h1>
          <p id="brand-sub">Modern password generator</p>
        </div>
      </div>

      <div class="controls" role="toolbar" aria-label="Toolbar">
        <button class="btn" id="langToggle" title="Toggle language">اردو</button>
        <button class="btn" id="themeToggle" title="Toggle theme">🌗</button>
        <button class="btn" id="copyAllBtn" title="Copy all passwords">Copy all</button>
      </div>
    </header>

    <main>
      <!-- Left: options -->
      <section class="card" id="optionsCard" aria-labelledby="optionsTitle">
        <h2 id="optionsTitle">Generator Options</h2>

        <div class="form-row" style="margin-top:12px;">
          <label id="lenLabel">Length</label>
          <div style="flex:1">
            <div class="slider-wrap">
              <input id="length" type="range" min="6" max="64" value="16" />
              <div class="value-bubble" id="lengthValue">16</div>
            </div>
          </div>
        </div>

        <div class="form-row">
          <label id="countLabel">Count</label>
          <div style="flex:1">
            <select id="count" style="padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:var(--text)">
              <option value="1">1</option>
              <option value="3">3</option>
              <option value="6">6</option>
              <option value="10">10</option>
            </select>
          </div>
        </div>

        <div style="margin-top:8px">
          <div class="checkboxes" role="group" aria-labelledby="charsLabel">
            <div class="option"><input type="checkbox" id="lower" checked /><label for="lower" style="font-size:14px;color:var(--muted)"> <span id="lblLower">Lowercase (a-z)</span></label></div>
            <div class="option"><input type="checkbox" id="upper" checked /><label for="upper" style="font-size:14px;color:var(--muted)"><span id="lblUpper">Uppercase (A-Z)</span></label></div>
            <div class="option"><input type="checkbox" id="numbers" checked /><label for="numbers" style="font-size:14px;color:var(--muted)"><span id="lblNumbers">Numbers (0-9)</span></label></div>
            <div class="option"><input type="checkbox" id="symbols" /><label for="symbols" style="font-size:14px;color:var(--muted)"><span id="lblSymbols">Symbols (!@#...)</span></label></div>
          </div>
        </div>

        <div class="generate-row" style="margin-top:10px;">
          <button class="primary" id="generateBtn">Generate</button>
          <button class="secondary" id="randomizeBtn" title="Reset to random options">Randomize</button>
          <div style="flex:1"></div>
        </div>

        <div style="margin-top:14px;color:var(--muted);font-size:13px" id="noteText">Tip: Use longer passwords (16+) and include numbers & symbols for stronger security.</div>
      </section>

      <!-- Right: preview and results -->
      <aside class="card results" aria-labelledby="resultsTitle">
        <h2 id="resultsTitle">Generated Passwords</h2>

        <div class="preview" id="preview">Your passwords will appear here after generation.</div>

        <div style="display:flex;justify-content:space-between;align-items:center">
          <div class="muted thin" id="strengthText">Strength: —</div>
          <div style="display:flex;gap:8px">
            <button class="btn" id="downloadBtn">Download .txt</button>
            <button class="btn" id="clearBtn">Clear</button>
          </div>
        </div>

        <div class="pw-list" id="pwList" aria-live="polite" aria-atomic="true"></div>
      </aside>
    </main>

    <footer>
      <div id="copyright">© <span id="year"></span> YourGenerator</div>
      <div class="muted">Made with ❤️ — Replace logo & text to brand</div>
    </footer>
  </div>

  <script>
    // Simple i18n strings
    const STR = {
      en: {
        brand: "YourGenerator",
        sub: "Modern password generator",
        options: "Generator Options",
        length: "Length",
        count: "Count",
        lower: "Lowercase (a-z)",
        upper: "Uppercase (A-Z)",
        numbers: "Numbers (0-9)",
        symbols: "Symbols (!@#...)",
        generate: "Generate",
        randomize: "Randomize",
        tip: "Tip: Use longer passwords (16+) and include numbers & symbols for stronger security.",
        previewEmpty: "Your passwords will appear here after generation.",
        strength: "Strength",
        copyAll: "Copy all",
        download: "Download .txt",
        clear: "Clear"
      },
      ur: {
        brand: "پاس ورڈ جنریٹر",
        sub: "جدید پاس ورڈ جنریٹر",
        options: "جنریٹر آپشنز",
        length: "لمبائی",
        count: "تعداد",
        lower: "چھوٹے حروف (a-z)",
        upper: "بڑے حروف (A-Z)",
        numbers: "اعداد (0-9)",
        symbols: "علامات (!@#...)",
        generate: "بنائیں",
        randomize: "بے ترتیب کریں",
        tip: "مشورہ: مضبوط پاس ورڈ کے لئے لمبا (16+) اور نمبرز و علامات شامل کریں۔",
        previewEmpty: "پاس ورڈ بنانے کے بعد یہاں دکھائیں گے۔",
        strength: "طاقت",
        copyAll: "سب کو نقل کریں",
        download: ".txt ڈاؤن لوڈ",
        clear: "صاف کریں"
      }
    };

    // DOM
    const body = document.body;
    const langBtn = document.getElementById('langToggle');
    const themeBtn = document.getElementById('themeToggle');
    const copyAllBtn = document.getElementById('copyAllBtn');
    const generateBtn = document.getElementById('generateBtn');
    const randomizeBtn = document.getElementById('randomizeBtn');
    const downloadBtn = document.getElementById('downloadBtn');
    const clearBtn = document.getElementById('clearBtn');

    const lengthEl = document.getElementById('length');
    const lengthValue = document.getElementById('lengthValue');
    const countEl = document.getElementById('count');
    const lowerEl = document.getElementById('lower');
    const upperEl = document.getElementById('upper');
    const numbersEl = document.getElementById('numbers');
    const symbolsEl = document.getElementById('symbols');

    const preview = document.getElementById('preview');
    const pwList = document.getElementById('pwList');
    const strengthText = document.getElementById('strengthText');

    // labels
    const brandTitle = document.getElementById('brand-title');
    const brandSub = document.getElementById('brand-sub');
    const lblLower = document.getElementById('lblLower');
    const lblUpper = document.getElementById('lblUpper');
    const lblNumbers = document.getElementById('lblNumbers');
    const lblSymbols = document.getElementById('lblSymbols');
    const optionsTitle = document.getElementById('optionsTitle');
    const lenLabel = document.getElementById('lenLabel');
    const countLabel = document.getElementById('countLabel');
    const randomizeLabel = randomizeBtn;
    const noteText = document.getElementById('noteText');
    const generateLabel = generateBtn;

    const yearSpan = document.getElementById('year');
    yearSpan.textContent = new Date().getFullYear();

    // state
    let lang = localStorage.getItem('pw_lang') || 'en'; // 'en' or 'ur'
    let theme = localStorage.getItem('pw_theme') || 'dark'; // 'dark' or 'light'

    function applyTheme(){
      document.body.setAttribute('data-theme', theme === 'light' ? 'light' : 'dark');
      themeBtn.textContent = theme === 'light' ? '🌙' : '🌞';
      // small style touch: logo initial color for light theme
      document.getElementById('logo').style.boxShadow = theme === 'light' ? '0 6px 18px rgba(109,40,217,0.12)' : '0 6px 18px rgba(99,102,241,0.12)';
    }

    function applyLang(){
      const s = STR[lang];
      brandTitle.textContent = s.brand;
      brandSub.textContent = s.sub;
      optionsTitle.textContent = s.options;
      lenLabel.textContent = s.length;
      countLabel.textContent = s.count;
      lblLower.textContent = s.lower;
      lblUpper.textContent = s.upper;
      lblNumbers.textContent = s.numbers;
      lblSymbols.textContent = s.symbols;
      generateBtn.textContent = s.generate;
      randomizeBtn.textContent = s.randomize;
      noteText.textContent = s.tip;
      preview.textContent = s.previewEmpty;
      strengthText.textContent = s.strength + ": —";
      copyAllBtn.textContent = s.copyAll;
      downloadBtn.textContent = s.download;
      clearBtn.textContent = s.clear;

      // toggle button label
      langBtn.textContent = lang === 'en' ? 'اردو' : 'EN';

      // RTL for Urdu
      if(lang === 'ur'){
        document.documentElement.lang = 'ur';
        document.body.classList.add('rtl');
      } else {
        document.documentElement.lang = 'en';
        document.body.classList.remove('rtl');
      }
    }

    // initial
    applyTheme();
    applyLang();

    // UI interactions
    lengthEl.addEventListener('input', ()=> lengthValue.textContent = lengthEl.value);

    langBtn.addEventListener('click', ()=>{
      lang = (lang === 'en') ? 'ur' : 'en';
      localStorage.setItem('pw_lang', lang);
      applyLang();
    });

    themeBtn.addEventListener('click', ()=>{
      theme = (theme === 'dark') ? 'light' : 'dark';
      localStorage.setItem('pw_theme', theme);
      applyTheme();
    });

    // helper: character sets
    const LOWER = 'abcdefghijklmnopqrstuvwxyz';
    const UPPER = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
    const NUM = '0123456789';
    const SYM = '!@#$%^&*()_+-=[]{}|;:,.<>/?';

    function generatePassword(length=16, opts={lower:true,upper:true,num:true,sym:false}){
      let chars = '';
      if(opts.lower) chars += LOWER;
      if(opts.upper) chars += UPPER;
      if(opts.num) chars += NUM;
      if(opts.sym) chars += SYM;
      if(!chars) return '';

      // ensure at least one of each selected category for stronger passwords
      const categories = [];
      if(opts.lower) categories.push(LOWER);
      if(opts.upper) categories.push(UPPER);
      if(opts.num) categories.push(NUM);
      if(opts.sym) categories.push(SYM);

      let pw = '';
      // add one guaranteed char from each category first if length permits
      if(length >= categories.length){
        categories.forEach(cat => {
          pw += cat.charAt(Math.floor(Math.random() * cat.length));
        });
      }

      for(let i=pw.length;i<length;i++){
        pw += chars.charAt(Math.floor(Math.random() * chars.length));
      }

      // shuffle characters to avoid predictable patterns
      pw = pw.split('').sort(()=>Math.random()-0.5).join('');
      return pw;
    }

    function strengthEstimate(pw){
      let score = 0;
      if(pw.length >= 8) score += 1;
      if(pw.length >= 12) score += 1;
      if(/[a-z]/.test(pw)) score += 1;
      if(/[A-Z]/.test(pw)) score += 1;
      if(/[0-9]/.test(pw)) score += 1;
      if(/[^A-Za-z0-9]/.test(pw)) score += 1;
      // scale 0-6
      if(score <= 2) return {label: lang==='en'?'Weak':'کمزور', color: '#f97316'};
      if(score <= 4) return {label: lang==='en'?'Good':'اچھا', color: '#facc15'};
      return {label: lang==='en'?'Strong':'مضبوط', color: '#34d399'};
    }

    function renderPasswords(arr){
      pwList.innerHTML = '';
      if(arr.length === 0){
        preview.textContent = STR[lang].previewEmpty;
        strengthText.textContent = STR[lang].strength + ": —";
        return;
      }

      // show first as preview
      preview.textContent = arr[0];

      // show strength of first
      const s = strengthEstimate(arr[0]);
      strengthText.textContent = STR[lang].strength + ": " + s.label;

      arr.forEach(pw=>{
        const item = document.createElement('div');
        item.className = 'pw-item';
        const text = document.createElement('div');
        text.className = 'pw-text';
        text.textContent = pw;

        const actions = document.createElement('div');
        actions.className = 'pw-actions';

        const copyBtn = document.createElement('button');
        copyBtn.className = 'icon-btn';
        copyBtn.title = 'Copy';
        copyBtn.innerHTML = 'Copy';
        copyBtn.addEventListener('click', async ()=>{
          try{
            await navigator.clipboard.writeText(pw);
            copyBtn.textContent = 'Copied';
            setTimeout(()=> copyBtn.textContent = 'Copy',1200);
          }catch(e){
            // fallback
            const ta = document.createElement('textarea');
            ta.value = pw;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            ta.remove();
            copyBtn.textContent = 'Copied';
            setTimeout(()=> copyBtn.textContent = 'Copy',1200);
          }
        });

        const revealBtn = document.createElement('button');
        revealBtn.className = 'icon-btn';
        revealBtn.title = 'Show';
        revealBtn.innerHTML = 'Show';
        revealBtn.addEventListener('click', ()=>{
          if(text.textContent === '••••••••••••') {
            text.textContent = pw;
            revealBtn.textContent = 'Hide';
          } else {
            text.textContent = '••••••••••••';
            revealBtn.textContent = 'Show';
          }
        });

        actions.appendChild(copyBtn);
        actions.appendChild(revealBtn);

        item.appendChild(text);
        item.appendChild(actions);
        pwList.appendChild(item);
      });
    }

    // Generate button logic
    generateBtn.addEventListener('click', ()=>{
      const length = parseInt(lengthEl.value,10);
      const count = parseInt(countEl.value,10);
      const opts = {
        lower: lowerEl.checked,
        upper: upperEl.checked,
        num: numbersEl.checked,
        sym: symbolsEl.checked
      };

      // validation
      if(!opts.lower && !opts.upper && !opts.num && !opts.sym){
        alert(lang === 'en' ? 'Select at least one character set.' : 'کم از کم ایک سیٹ منتخب کریں۔');
        return;
      }
      if(isNaN(length) || length < 1){
        alert(lang === 'en' ? 'Invalid length.' : 'لمبائی درست نہیں۔');
        return;
      }

      const arr = [];
      for(let i=0;i<count;i++){
        arr.push(generatePassword(length,opts));
      }
      // store last generated
      localStorage.setItem('pw_last', JSON.stringify(arr));
      renderPasswords(arr);
    });

    // randomize options
    randomizeBtn.addEventListener('click', ()=>{
      lengthEl.value = Math.floor(Math.random() * (48 - 8 + 1)) + 8;
      lengthValue.textContent = lengthEl.value;
      countEl.value = ['1','3','6'][Math.floor(Math.random()*3)] || '1';
      lowerEl.checked = Math.random() > 0.1;
      upperEl.checked = Math.random() > 0.1;
      numbersEl.checked = Math.random() > 0.1;
      symbolsEl.checked = Math.random() > 0.6;
    });

    // copy all
    copyAllBtn.addEventListener('click', async ()=>{
      const items = Array.from(pwList.querySelectorAll('.pw-text')).map(n => n.textContent).filter(Boolean);
      if(items.length === 0){
        alert(lang==='en' ? 'No passwords to copy.' : 'نقل کرنے کے لئے پاس ورڈز نہیں ہیں۔');
        return;
      }
      try{
        await navigator.clipboard.writeText(items.join('\\n'));
        copyAllBtn.textContent = lang==='en' ? 'Copied' : 'نقل ہوگیا';
        setTimeout(()=> copyAllBtn.textContent = STR[lang].copyAll, 1200);
      }catch(e){
        alert(lang==='en' ? 'Unable to copy.' : 'نقل نہیں ہوسکا۔');
      }
    });

    // download .txt
    downloadBtn.addEventListener('click', ()=>{
      const items = Array.from(pwList.querySelectorAll('.pw-text')).map(n => n.textContent).filter(Boolean);
      if(items.length === 0){
        alert(lang==='en' ? 'No passwords to download.' : 'ڈاؤن لوڈ کرنے کے لئے پاس ورڈز نہیں ہیں۔');
        return;
      }
      const blob = new Blob([items.join('\\n')], {type: 'text/plain;charset=utf-8'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'passwords.txt';
      a.click();
      URL.revokeObjectURL(url);
    });

    // clear
    clearBtn.addEventListener('click', ()=>{
      pwList.innerHTML = '';
      preview.textContent = STR[lang].previewEmpty;
      strengthText.textContent = STR[lang].strength + ": —";
      localStorage.removeItem('pw_last');
    });

    // load last generated if any
    window.addEventListener('load', ()=>{
      const last = localStorage.getItem('pw_last');
      if(last){
        try{
          const arr = JSON.parse(last);
          if(Array.isArray(arr) && arr.length) renderPasswords(arr);
        }catch(e){}
      }

      // apply saved theme & lang
      const savedTheme = localStorage.getItem('pw_theme');
      if(savedTheme) { theme = savedTheme; applyTheme(); }
      const savedLang = localStorage.getItem('pw_lang');
      if(savedLang) { lang = savedLang; applyLang(); }
    });

    // small UX: press Enter to generate when focus on options
    document.addEventListener('keydown', (e)=>{
      if(e.key === 'Enter'){
        const active = document.activeElement;
        if([lengthEl, countEl, lowerEl, upperEl, numbersEl, symbolsEl].includes(active)){
          e.preventDefault();
          generateBtn.click();
        }
      }
    });

    // accessibility: focus styles
    (function addFocusStyles(){
      document.addEventListener('keydown', function(evt){
        if(evt.key === 'Tab') document.documentElement.classList.add('show-focus');
      });
    })();
  </script>
</body>
</html>