<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>XEVISIONV1 — Hacker Theme</title>
<meta name="description" content="XEVISIONV1 - Hacker theme template (version 1)"/>

<style>
  :root{
    --bg:#01040a;
    --panel:#07111a;
    --accent:#00ff9f;
    --muted:#7aa3a1;
    --glass: rgba(255,255,255,0.03);
    --mono: "Courier New", Courier, monospace;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:var(--mono);background:linear-gradient(180deg,#001018 0%, #000814 100%);color:var(--muted);}

  /* matrix background */
  canvas#matrixBG{position:fixed;inset:0;z-index:0;opacity:0.12;mix-blend-mode:screen;}

  .app{
    position:relative;
    z-index:5;
    max-width:1100px;
    margin:32px auto;
    padding:22px;
    border-radius:12px;
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    box-shadow: 0 8px 40px rgba(0,0,0,0.75);
    border:1px solid rgba(0,255,159,0.06);
    display:grid;
    grid-template-columns:320px 1fr;
    gap:18px;
  }

  /* left sidebar */
  .sidebar{
    background:linear-gradient(180deg, rgba(255,255,255,0.015), rgba(255,255,255,0.01));
    padding:18px;border-radius:10px;border:1px solid rgba(255,255,255,0.02);
    min-height:380px;
  }

  .brand{display:flex;gap:12px;align-items:center}
  .brand h1{font-size:20px;margin:0;color:var(--accent);letter-spacing:1px}
  .brand p{margin:0;font-size:11px;color:var(--muted)}

  .logo-preview{width:76px;height:76px;border-radius:10px;background:linear-gradient(135deg,#002b32,#001219);display:flex;align-items:center;justify-content:center;border:1px solid rgba(0,255,159,0.05)}

  .actions{margin-top:14px;display:flex;gap:8px;flex-wrap:wrap}
  button, .btn{
    background:transparent;border:1px solid rgba(0,255,159,0.12);color:var(--accent);
    padding:8px 12px;border-radius:8px;cursor:pointer;font-weight:600;
  }
  .btn.ghost{background:transparent;color:var(--muted);border-color:rgba(255,255,255,0.04)}
  .switch{display:flex;gap:8px;align-items:center;margin-top:12px}

  .sticker-list{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap}
  .sticker{
    width:70px;height:70px;border-radius:10px;padding:8px;background:var(--glass);display:flex;align-items:center;justify-content:center;border:1px solid rgba(255,255,255,0.02);
  }

  /* main area */
  .main{
    background:linear-gradient(180deg, rgba(0,0,0,0.15), rgba(255,255,255,0.02));
    border-radius:10px;padding:16px;min-height:380px;border:1px solid rgba(255,255,255,0.02);
  }
  .term{
    background:#000;border-radius:8px;padding:14px;color:#0f0;min-height:220px;overflow:auto;border:1px solid rgba(0,255,159,0.06);
    box-shadow: inset 0 1px 0 rgba(255,255,255,0.02);
  }
  .term .line{font-family:var(--mono);font-size:13px;white-space:pre-wrap;line-height:1.4}
  .controls{display:flex;gap:8px;margin-top:12px;align-items:center}

  .copy-area{width:100%;height:120px;padding:8px;border-radius:6px;background:#07161a;border:1px dashed rgba(0,255,159,0.04);color:var(--muted);font-family:var(--mono);overflow:auto}

  footer{margin-top:18px;color:#4f6b6a;font-size:12px}

  /* responsive */
  @media (max-width:920px){
    .app{grid-template-columns:1fr; padding:12px;}
    .sidebar{order:2}
  }

  /* small accents */
  .badge{background:rgba(0,255,159,0.06);padding:6px 8px;border-radius:999px;color:var(--accent);font-weight:700;font-size:12px}
</style>
</head>
<body>

<canvas id="matrixBG"></canvas>

<div class="app" role="application" aria-label="XEVISION application">
  <aside class="sidebar">
    <div class="brand">
      <div class="logo-preview" id="logoPreview" aria-hidden="true">
        <!-- inline SVG logo: XEVISION wordmark -->
        <svg id="svgLogo" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 60" width="68" height="68">
          <defs>
            <linearGradient id="g1" x1="0" x2="1">
              <stop offset="0" stop-color="#00ff9f"/>
              <stop offset="1" stop-color="#00d0ff"/>
            </linearGradient>
            <filter id="f1" x="-20%" y="-20%" width="140%" height="140%">
              <feDropShadow dx="0" dy="2" stdDeviation="2" flood-color="#00ff9f" flood-opacity="0.08"/>
            </filter>
          </defs>
          <rect rx="8" width="200" height="60" fill="rgba(0,0,0,0.0)"/>
          <g filter="url(#f1)">
            <text x="14" y="40" font-family="Courier New,monospace" font-weight="700" font-size="28" fill="url(#g1)">
              XEVISION
            </text>
            <text x="150" y="47" font-family="Courier New,monospace" font-size="10" fill="#00ff9f">V1</text>
          </g>
        </svg>
      </div>

      <div>
        <h1>XEVISIONV1</h1>
        <p>Hacker theme — Version 1</p>
      </div>
    </div>

    <div class="actions" aria-hidden="false">
      <button class="btn" id="copyLogoBtn">Copy SVG Logo</button>
      <button class="btn ghost" id="downloadZipBtn">Download HTML</button>
      <button class="btn" id="exportIconBtn">Export Icon PNG</button>
    </div>

    <div class="switch">
      <span class="badge">Theme</span>
      <label style="display:flex;align-items:center;gap:8px">
        <input id="themeToggle" type="checkbox" /> Neon
      </label>
    </div>

    <h3 style="margin-top:12px;color:var(--accent)">Stickers</h3>
    <div class="sticker-list">
      <!-- Sticker 1 -->
      <div class="sticker" title="sticker-hex" id="sticker1">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" width="56" height="56">
          <defs>
            <linearGradient id="s1" x1="0" x2="1"><stop offset="0" stop-color="#00ff9f"/><stop offset="1" stop-color="#00d0ff"/></linearGradient>
          </defs>
          <rect x="6" y="6" width="88" height="88" rx="12" fill="#001b1f"/>
          <path d="M50 20 L70 30 L70 60 L50 70 L30 60 L30 30 Z" fill="url(#s1)" opacity="0.95"/>
        </svg>
      </div>

      <!-- Sticker 2 -->
      <div class="sticker" id="sticker2">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" width="56" height="56">
          <circle cx="50" cy="50" r="40" fill="#001219"/>
          <text x="50" y="58" text-anchor="middle" font-size="22" fill="#00ff9f" font-family="Courier">X</text>
        </svg>
      </div>

      <!-- Sticker 3 -->
      <div class="sticker" id="sticker3">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" width="56" height="56">
          <rect x="6" y="6" width="88" height="88" rx="14" fill="#07161a"/>
          <g fill="#00ff9f">
            <rect x="20" y="26" width="60" height="8" rx="4"/>
            <rect x="20" y="44" width="60" height="8" rx="4"/>
            <rect x="20" y="62" width="36" height="8" rx="4"/>
          </g>
        </svg>
      </div>
    </div>

    <p style="margin-top:12px;font-size:12px;color:#5fbfa0">Use the buttons above to copy the logo SVG, export an icon PNG for app stores, or download this page's HTML. All assets are free to use in your AppsGeyser app.</p>

  </aside>

  <main class="main">
    <section>
      <div style="display:flex;align-items:center;justify-content:space-between">
        <div style="display:flex;gap:12px;align-items:center">
          <h2 style="margin:0;color:var(--accent)">XEVISIONV1 • Control</h2>
          <span style="font-size:12px;color:#6fbeb1">Version 1</span>
        </div>
        <div style="font-size:12px;color:#6fbeb1">Built for AppsGeyser</div>
      </div>

      <div class="term" id="terminal" aria-live="polite">
        <div class="line">> initializing x-e-vision subsystem...</div>
        <div class="line">> loading neon shaders — ok</div>
        <div class="line">> network: secure</div>
        <div class="line">> tip: use the "Copy SVG Logo" button to paste the logo into your app assets</div>
      </div>

      <div class="controls">
        <button class="btn" id="runCmd">Simulate Command</button>
        <button class="btn ghost" id="clearTerm">Clear</button>
      </div>

      <h3 style="margin-top:12px;color:var(--accent)">SVG / Sticker Code</h3>
      <div class="copy-area" id="copyArea" contenteditable="true" aria-label="SVG code container">
        <!-- default contains the logo SVG markup for copy/paste -->
        <!-- The "Copy SVG" button will replace this with selected asset code -->
        <!-- Users can edit then copy -->
        Paste or edit SVG here then copy.
      </div>

      <div style="display:flex;gap:8px;margin-top:10px">
        <button class="btn" id="copyAreaBtn">Copy Text</button>
        <button class="btn ghost" id="downloadSVGBtn">Download SVG</button>
      </div>

      <footer>
        <strong>How to use in AppsGeyser:</strong> Zip this HTML (and optionally assets folder) or host it and provide the URL in AppsGeyser. Use the Export Icon button to create a 512×512 PNG for your app icon (the page includes a client-side converter).
      </footer>
    </section>
  </main>
</div>

<script>
/* Simple Matrix-like background */
(function matrix(){
  const canvas = document.getElementById('matrixBG');
  const ctx = canvas.getContext('2d');
  let W = canvas.width = innerWidth;
  let H = canvas.height = innerHeight;
  const cols = Math.floor(W / 14);
  const drops = Array(cols).fill(1);
  const chars = '01▒▓█▌▐░▒▓<>/\\|-=+*';
  function draw(){
    ctx.fillStyle = 'rgba(0,0,0,0.15)';
    ctx.fillRect(0,0,W,H);
    ctx.fillStyle = '#00ff9f';
    ctx.font = '13px monospace';
    for(let i=0;i<drops.length;i++){
      const text = chars[Math.floor(Math.random()*chars.length)];
      ctx.fillText(text, i*14, drops[i]*14);
      if(drops[i]*14 > H && Math.random()>0.975) drops[i]=0;
      drops[i]++;
    }
  }
  let raf;
  function loop(){ draw(); raf=requestAnimationFrame(loop); }
  loop();
  addEventListener('resize', ()=>{
    cancelAnimationFrame(raf);
    W = canvas.width = innerWidth; H = canvas.height = innerHeight;
  });
})();

/* Copy / Export functionality */

// get SVG markup of logo
function getLogoSVG(){
  const svg = document.getElementById('svgLogo');
  return svg ? (new XMLSerializer()).serializeToString(svg) : '';
}

// several sticker elements
function getStickerSVG(id){
  const el = document.getElementById(id);
  if(!el) return '';
  const svg = el.querySelector('svg');
  return svg ? (new XMLSerializer()).serializeToString(svg) : '';
}

document.getElementById('copyLogoBtn').addEventListener('click', ()=>{
  const svgText = getLogoSVG();
  const area = document.getElementById('copyArea');
  area.textContent = svgText;
  area.focus();
  area.select && area.select();
  copyToClipboard(svgText);
  flashTerm("SVG logo copied to clipboard (also placed in editor).");
});

document.getElementById('downloadSVGBtn').addEventListener('click', ()=>{
  const area = document.getElementById('copyArea');
  const blob = new Blob([area.textContent || area.innerText], {type:'image/svg+xml'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'xev_logo.svg';
  document.body.appendChild(a); a.click(); a.remove();
  URL.revokeObjectURL(url);
  flashTerm("SVG downloaded: xev_logo.svg");
});

document.getElementById('copyAreaBtn').addEventListener('click', ()=>{
  const area = document.getElementById('copyArea');
  copyToClipboard(area.textContent || area.innerText).then(()=>flashTerm('Editor text copied'));
});

function copyToClipboard(text){
  if(!text) return Promise.resolve();
  return navigator.clipboard ? navigator.clipboard.writeText(text) : new Promise((res,rej)=>{
    const ta = document.createElement('textarea');
    ta.value = text; document.body.appendChild(ta); ta.select();
    try { document.execCommand('copy'); res(); } catch(e){ rej(e); }
    ta.remove();
  });
}

/* Terminal helpers */
const term = document.getElementById('terminal');
function flashTerm(msg){
  const d = document.createElement('div');
  d.className='line';
  d.textContent = "> " + msg;
  term.appendChild(d);
  term.scrollTop = term.scrollHeight;
}

/* simulate command */
document.getElementById('runCmd').addEventListener('click', ()=>{
  flashTerm('running diagnostics...');
  setTimeout(()=>flashTerm('diagnostics complete — all systems nominal'), 700);
});

/* clear terminal */
document.getElementById('clearTerm').addEventListener('click', ()=>{ term.innerHTML=''; });

/* Toggle neon theme */
document.getElementById('themeToggle').addEventListener('change', function(){
  if(this.checked){
    document.documentElement.style.setProperty('--accent','#00ff9f');
    document.documentElement.style.setProperty('--bg','#001218');
  } else {
    document.documentElement.style.setProperty('--accent','#8ab6b3');
  }
});

/* Export Icon PNG from SVG markup (client-side) */
document.getElementById('exportIconBtn').addEventListener('click', async ()=>{
  // prefer logo svg, fallback first sticker
  const svgMarkup = getLogoSVG() || getStickerSVG('sticker1');
  if(!svgMarkup){ flashTerm('No SVG available to export'); return; }
  try{
    const png = await svgToPng(svgMarkup, 512, 512);
    const a = document.createElement('a');
    a.href = png;
    a.download = 'xevision_icon_512.png';
    document.body.appendChild(a); a.click(); a.remove();
    flashTerm('Exported icon: xevision_icon_512.png');
  }catch(e){
    flashTerm('Export failed: ' + e.message);
  }
});

// convert svg string to png data URL
function svgToPng(svgText, width, height){
  return new Promise((res, rej)=>{
    const img = new Image();
    const svgBlob = new Blob([svgText], {type: 'image/svg+xml;charset=utf-8'});
    const url = URL.createObjectURL(svgBlob);
    img.onload = function(){
      const canvas = document.createElement('canvas');
      canvas.width = width; canvas.height = height;
      const ctx = canvas.getContext('2d');
      // fill with transparent or dark bg
      ctx.fillStyle = 'rgba(0,0,0,0)';
      ctx.fillRect(0,0,canvas.width,canvas.height);
      // center image
      const scale = Math.min(width/img.width, height/img.height);
      const w = img.width * scale, h = img.height * scale;
      ctx.drawImage(img, (width-w)/2, (height-h)/2, w, h);
      const data = canvas.toDataURL('image/png');
      URL.revokeObjectURL(url);
      res(data);
    };
    img.onerror = function(e){ URL.revokeObjectURL(url); rej(new Error('image load error')); };
    img.src = url;
  });
}

/* Download raw HTML (this file) */
document.getElementById('downloadZipBtn').addEventListener('click', ()=>{
  // create a blob from the current HTML markup (serializing DOM)
  const html = '<!doctype html>\\n' + document.documentElement.outerHTML;
  const blob = new Blob([html], {type:'text/html'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a'); a.href = url; a.download = 'xevisionv1.html';
  document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
  flashTerm('HTML exported: xevisionv1.html');
});

/* Populate copy area with default svg */
document.addEventListener('DOMContentLoaded', ()=>{
  document.getElementById('copyArea').textContent = getLogoSVG();
});
</script>

</body>
</html>
