<section>
<style>
  @keyframes pulse-ring { 0%,100%{transform:scale(1)} 50%{transform:scale(1.03)} }
  @keyframes slide-up { from{transform:translateY(6px);opacity:0} to{transform:translateY(0);opacity:1} }
  @keyframes pop { 0%{transform:scale(1)} 50%{transform:scale(1.15)} 100%{transform:scale(1)} }
  * { box-sizing: border-box; }
  .tw { padding: 1rem 0.5rem 1.5rem; max-width: 620px; margin: 0 auto; font-family: var(--font-sans); }

  .top-row { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 0.75rem; flex-wrap: wrap; }
  .phase-banner { font-size: 11px; font-weight: 500; letter-spacing: 0.12em; text-transform: uppercase; padding: 4px 14px; border-radius: 99px; transition: background 0.4s, color 0.4s; white-space: nowrap; }
  .config-inline { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; }
  .cfg { display: flex; flex-direction: column; align-items: center; background: var(--color-background-secondary); border-radius: 8px; padding: 4px 8px; min-width: 52px; }
  .cfg-label { font-size: 9px; font-weight: 500; letter-spacing: 0.08em; text-transform: uppercase; color: var(--color-text-tertiary); margin-bottom: 1px; }
  .cfg-input { width: 100%; text-align: center; font-size: 13px; font-weight: 500; border: none; background: transparent; color: var(--color-text-primary); outline: none; padding: 0; }
  .cfg-unit { font-size: 9px; color: var(--color-text-tertiary); }

  .main-area { display: flex; align-items: center; justify-content: center; gap: 12px; }

  .round-display { text-align: center; min-width: 70px; }
  .round-label-text { font-size: 9px; font-weight: 500; letter-spacing: 0.1em; text-transform: uppercase; color: var(--color-text-tertiary); margin-bottom: 2px; }
  .round-num { font-size: 56px; font-weight: 500; line-height: 1; transition: color 0.4s; }
  .round-of { font-size: 10px; color: var(--color-text-secondary); }

  .ring-wrap { position: relative; flex-shrink: 0; }
  .ring-wrap.pulse { animation: pulse-ring 0.5s ease-in-out; }

  .countdown-col { display: flex; flex-direction: column; align-items: center; gap: 5px; min-width: 32px; }
  .countdown-label { font-size: 9px; font-weight: 500; text-transform: uppercase; letter-spacing: 0.08em; color: var(--color-text-tertiary); text-align: center; line-height: 1.3; }
  .pip { width: 22px; height: 22px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 10px; font-weight: 500; border: 1.5px solid var(--color-border-secondary); color: var(--color-text-tertiary); transition: background 0.15s, color 0.15s, border-color 0.15s, transform 0.15s; }
  .pip.lit { background: #EF9F27; border-color: #EF9F27; color: #412402; transform: scale(1.2); }
  .pip.spent { background: var(--color-background-secondary); border-color: var(--color-border-tertiary); }

  .bottom-row { display: flex; align-items: center; justify-content: space-between; margin-top: 0.75rem; gap: 8px; flex-wrap: wrap; }
  .round-dots { display: flex; gap: 5px; flex-wrap: wrap; }
  .dot { width: 9px; height: 9px; border-radius: 50%; border: 1.5px solid var(--color-border-secondary); background: transparent; transition: background 0.3s, border-color 0.3s, transform 0.2s; }
  .dot.done { background: var(--color-text-secondary); border-color: var(--color-text-secondary); }
  .dot.active-ex { background: #1D9E75; border-color: #1D9E75; transform: scale(1.3); }
  .dot.active-rest { background: #7F77DD; border-color: #7F77DD; transform: scale(1.15); }
  .dot.active-warmup { background: #EF9F27; border-color: #EF9F27; }

  .btn-row { display: flex; gap: 6px; align-items: center; }
  .btn-start { font-size: 12px; font-weight: 500; padding: 7px 22px; border-radius: 99px; border: none; cursor: pointer; transition: opacity 0.15s, transform 0.1s; letter-spacing: 0.04em; }
  .btn-start:hover { opacity: 0.85; }
  .btn-start:active { transform: scale(0.96); }
  .btn-reset { font-size: 11px; padding: 7px 14px; border-radius: 99px; cursor: pointer; border: 1.5px solid var(--color-border-secondary); background: transparent; color: var(--color-text-secondary); transition: background 0.15s; }
  .btn-reset:hover { background: var(--color-background-secondary); }

  .status-line { font-size: 11px; font-weight: 500; color: var(--color-text-secondary); min-height: 16px; animation: slide-up 0.3s ease; }
  .done-banner { display: none; font-size: 12px; font-weight: 500; padding: 8px 16px; border-radius: 10px; background: #E1F5EE; color: #085041; border: 1.5px solid #5DCAA5; animation: pop 0.4s ease; }
</style>

<div class="tw">
  <h2 class="sr-only">Hype interval exercise timer</h2>

  <div class="top-row">
    <span class="phase-banner" id="phaseBanner" style="background:#FAEEDA;color:#633806;">Get Ready</span>
    <div class="config-inline">
      <div class="cfg">
        <span class="cfg-label">Warmup</span>
        <input class="cfg-input" id="warmupTime" type="number" min="0" max="300" value="30" />
        <span class="cfg-unit">sec</span>
      </div>
      <div class="cfg">
        <span class="cfg-label">Exercise</span>
        <input class="cfg-input" id="exTime" type="number" min="1" max="3600" value="30" />
        <span class="cfg-unit">sec</span>
      </div>
      <div class="cfg">
        <span class="cfg-label">Rest</span>
        <input class="cfg-input" id="restTime" type="number" min="1" max="3600" value="15" />
        <span class="cfg-unit">sec</span>
      </div>
      <div class="cfg">
        <span class="cfg-label">Rounds</span>
        <input class="cfg-input" id="rounds" type="number" min="1" max="99" value="5" />
        <span class="cfg-unit">rds</span>
      </div>
    </div>
  </div>

  <div class="main-area">
    <div class="round-display">
      <div class="round-label-text">round</div>
      <div class="round-num" id="roundNum" style="color:#888780;">–</div>
      <div class="round-of" id="roundOf">of 5</div>
    </div>

    <div class="ring-wrap" id="ringWrap">
      <svg width="280" height="280" viewBox="0 0 280 280">
        <circle cx="140" cy="140" r="120" fill="none" stroke="var(--color-border-tertiary)" stroke-width="10"/>
        <circle id="progressRing" cx="140" cy="140" r="120" fill="none" stroke="#EF9F27" stroke-width="10"
          stroke-linecap="round" stroke-dasharray="753.98" stroke-dashoffset="0"
          transform="rotate(-90 140 140)" style="transition:stroke-dashoffset 0.5s linear,stroke 0.5s;"/>
        <text id="timeText" style="text-anchor:middle;dominant-baseline:middle;font-size:72px;font-weight:500;fill:var(--color-text-primary);font-family:var(--font-sans);" x="140" y="140">0:30</text>
      </svg>
    </div>

    <div class="countdown-col">
      <div class="countdown-label">rest<br>in</div>
      <div class="pip" id="pip5">5</div>
      <div class="pip" id="pip4">4</div>
      <div class="pip" id="pip3">3</div>
      <div class="pip" id="pip2">2</div>
      <div class="pip" id="pip1">1</div>
    </div>
  </div>

  <div class="bottom-row">
    <div class="round-dots" id="dots"></div>
    <div class="btn-row">
      <div class="done-banner" id="doneBanner">Done! Great work!</div>
      <div class="status-line" id="statusLine"></div>
      <button class="btn-start" id="startBtn" onclick="startPause()" style="background:#1D9E75;color:#fff;">Start</button>
      <button class="btn-reset" onclick="reset()">Reset</button>
    </div>
  </div>
</div>

<script>
  let ival = null, running = false;
  let phase = 'warmup', currentRound = 1, timeLeft = 0;
  let totalRounds = 5, warmupSec = 30, exSec = 30, restSec = 15;
  let halfwayFired = false;
  let audioCtx = null;
  const CIRC = 2 * Math.PI * 120;

  const THEMES = {
    warmup:   { ring:'#EF9F27', banner:'#FAEEDA', bannerText:'#633806', bannerLabel:'Get ready', roundColor:'#888780', startBg:'#EF9F27' },
    exercise: { ring:'#1D9E75', banner:'#E1F5EE', bannerText:'#085041', bannerLabel:'Exercise!', roundColor:'#1D9E75', startBg:'#1D9E75' },
    rest:     { ring:'#7F77DD', banner:'#EEEDFE', bannerText:'#26215C', bannerLabel:'Rest',       roundColor:'#7F77DD', startBg:'#7F77DD' },
  };

  function ac() { if (!audioCtx) audioCtx = new (window.AudioContext||window.webkitAudioContext)(); return audioCtx; }

  function tone(freq, dur, vol, type) {
    try {
      const ctx=ac(), o=ctx.createOscillator(), g=ctx.createGain();
      o.connect(g); g.connect(ctx.destination);
      o.type = type||'sine';
      o.frequency.setValueAtTime(freq, ctx.currentTime);
      g.gain.setValueAtTime(vol||0.4, ctx.currentTime);
      g.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime+dur);
      o.start(ctx.currentTime); o.stop(ctx.currentTime+dur);
    } catch(e) {}
  }

  function beepRoundStart() {
    try {
      const ctx=ac(), t=ctx.currentTime;
      [[0,523],[0.18,784]].forEach(([off,f]) => {
        const o=ctx.createOscillator(), g=ctx.createGain();
        o.connect(g); g.connect(ctx.destination);
        o.type='square'; o.frequency.setValueAtTime(f, t+off);
        g.gain.setValueAtTime(0.25, t+off);
        g.gain.exponentialRampToValueAtTime(0.001, t+off+0.15);
        o.start(t+off); o.stop(t+off+0.15);
      });
    } catch(e) {}
  }

  function beepHalfway() {
    try {
      const ctx=ac(), t=ctx.currentTime;
      [0, 0.22, 0.44].forEach((off, i) => {
        const o=ctx.createOscillator(), g=ctx.createGain();
        o.connect(g); g.connect(ctx.destination);
        o.type = 'triangle';
        o.frequency.setValueAtTime(i === 1 ? 698 : 587, t+off);
        g.gain.setValueAtTime(0.3, t+off);
        g.gain.exponentialRampToValueAtTime(0.001, t+off+0.18);
        o.start(t+off); o.stop(t+off+0.18);
      });
    } catch(e) {}
  }

  function beepWarmupTick() { tone(440, 0.08, 0.18); }
  function beepWarning()    { tone(880, 0.18, 0.32); }
  function beepCountdown()  { tone(660, 0.10, 0.38); }
  function beepFinal()      { tone(1046, 0.28, 0.48); }

  function fmt(s) {
    const m=Math.floor(s/60), sec=s%60;
    return m>0 ? `${m}:${String(sec).padStart(2,'0')}` : `0:${String(sec).padStart(2,'0')}`;
  }

  function getInputs() {
    warmupSec   = Math.max(0, parseInt(document.getElementById('warmupTime').value)||0);
    exSec       = Math.max(1, parseInt(document.getElementById('exTime').value)||30);
    restSec     = Math.max(1, parseInt(document.getElementById('restTime').value)||15);
    totalRounds = Math.max(1, parseInt(document.getElementById('rounds').value)||5);
  }

  function buildDots() {
    const c=document.getElementById('dots'); c.innerHTML='';
    for(let i=1;i<=totalRounds;i++){const d=document.createElement('div');d.className='dot';d.id=`dot-${i}`;c.appendChild(d);}
  }

  function updateDots() {
    for(let i=1;i<=totalRounds;i++){
      const d=document.getElementById(`dot-${i}`); if(!d) continue;
      d.className='dot';
      if(phase==='warmup') d.classList.add('active-warmup');
      else if(i<currentRound) d.classList.add('done');
      else if(i===currentRound) d.classList.add(phase==='exercise'?'active-ex':'active-rest');
    }
  }

  function updatePips(n) {
    for(let i=1;i<=5;i++){
      const p=document.getElementById(`pip${i}`); p.className='pip';
      if(n!==null){if(i===n)p.classList.add('lit');else if(i>n)p.classList.add('spent');}
    }
  }

  function applyTheme(p) {
    const T=THEMES[p];
    const b=document.getElementById('phaseBanner');
    b.style.background=T.banner; b.style.color=T.bannerText; b.textContent=T.bannerLabel;
    document.getElementById('progressRing').style.stroke=T.ring;
    document.getElementById('roundNum').style.color=T.roundColor;
    document.getElementById('startBtn').style.background=T.startBg;
  }

  function popRing() {
    const w=document.getElementById('ringWrap');
    w.classList.remove('pulse'); void w.offsetWidth; w.classList.add('pulse');
    setTimeout(()=>w.classList.remove('pulse'), 600);
  }

  function setStatus(txt) {
    const el=document.getElementById('statusLine');
    el.style.animation='none'; void el.offsetWidth; el.style.animation='slide-up 0.3s ease';
    el.textContent=txt;
  }

  function updateUI() {
    const dur = phase==='warmup' ? warmupSec : (phase==='exercise' ? exSec : restSec);
    const frac = dur>0 ? timeLeft/dur : 0;
    document.getElementById('progressRing').style.strokeDashoffset = CIRC*(1-frac);
    document.getElementById('timeText').textContent = fmt(timeLeft);
    document.getElementById('roundNum').textContent = phase==='warmup' ? '–' : currentRound;
    document.getElementById('roundOf').textContent = `of ${totalRounds}`;
    updateDots();
    if(phase==='exercise' && timeLeft<=5 && timeLeft>0) updatePips(timeLeft);
    else updatePips(null);
  }

  function tick() {
    if(timeLeft<=0){
      updatePips(null); halfwayFired=false;
      if(phase==='warmup'){
        phase='exercise'; timeLeft=exSec; currentRound=1;
        applyTheme('exercise'); popRing(); beepRoundStart(); setStatus('Round 1 — go!');
      } else if(phase==='exercise'){
        phase='rest'; timeLeft=restSec;
        applyTheme('rest'); setStatus('Take a breather...');
      } else {
        if(currentRound>=totalRounds){
          clearInterval(ival); running=false;
          document.getElementById('startBtn').textContent='Start';
          document.getElementById('doneBanner').style.display='block';
          document.getElementById('progressRing').style.strokeDashoffset=0;
          for(let i=1;i<=totalRounds;i++){const d=document.getElementById(`dot-${i}`);if(d)d.className='dot done';}
          setStatus(''); beepFinal(); return;
        }
        currentRound++; phase='exercise'; timeLeft=exSec; halfwayFired=false;
        applyTheme('exercise'); popRing(); beepRoundStart(); setStatus(`Round ${currentRound} — let's go!`);
      }
    }

    if(phase==='warmup' && timeLeft<=5 && timeLeft>0) {
      beepWarmupTick();
    } else if(phase==='exercise') {
      const halfway = Math.ceil(exSec/2);
      if(!halfwayFired && timeLeft===halfway && exSec>10) {
        beepHalfway(); halfwayFired=true; setStatus('Halfway there!');
      } else if(timeLeft===10 && exSec>10) {
        beepWarning(); setStatus('10 seconds left!');
      } else if(timeLeft<=5 && timeLeft>0) {
        timeLeft===1 ? beepFinal() : beepCountdown();
        setStatus(`Rest in ${timeLeft}...`);
      } else if(timeLeft>10) {
        setStatus('');
      }
    }

    updateUI();
    timeLeft--;
  }

  function startPause() {
    if(running){
      clearInterval(ival); running=false;
      document.getElementById('startBtn').textContent='Resume';
      setStatus('Paused');
    } else {
      getInputs(); buildDots();
      document.getElementById('doneBanner').style.display='none';
      if(timeLeft===0){
        currentRound=1; halfwayFired=false;
        if(warmupSec>0){
          phase='warmup'; timeLeft=warmupSec; applyTheme('warmup'); setStatus('Warmup — get loose!');
        } else {
          phase='exercise'; timeLeft=exSec; applyTheme('exercise'); beepRoundStart(); setStatus('Round 1 — go!');
        }
      } else {
        applyTheme(phase);
        setStatus(phase==='warmup'?'Warmup — get loose!':phase==='exercise'?`Round ${currentRound} — go!`:'Rest up...');
      }
      updateUI();
      ival=setInterval(tick,1000); running=true;
      document.getElementById('startBtn').textContent='Pause';
      document.querySelectorAll('.cfg-input').forEach(el=>el.disabled=true);
    }
  }

  function reset() {
    clearInterval(ival); running=false; halfwayFired=false;
    getInputs(); currentRound=1;
    phase=warmupSec>0?'warmup':'exercise';
    timeLeft=0; updatePips(null);
    document.getElementById('startBtn').textContent='Start';
    document.getElementById('doneBanner').style.display='none';
    document.querySelectorAll('.cfg-input').forEach(el=>el.disabled=false);
    applyTheme(phase);
    document.getElementById('progressRing').style.strokeDashoffset=0;
    document.getElementById('timeText').textContent=fmt(warmupSec>0?warmupSec:exSec);
    document.getElementById('roundNum').textContent=warmupSec>0?'–':'1';
    document.getElementById('roundOf').textContent=`of ${totalRounds}`;
    setStatus('');
    buildDots(); updateDots();
  }

  getInputs(); buildDots();
  document.getElementById('timeText').textContent=fmt(warmupSec);
  document.getElementById('roundOf').textContent=`of ${totalRounds}`;
  applyTheme('warmup'); updateDots();

  ['warmupTime','exTime','restTime','rounds'].forEach(id=>{
    document.getElementById(id).addEventListener('change',()=>{if(!running){getInputs();reset();}});
  });
</script>
</section>
