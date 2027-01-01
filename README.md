<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>RakshaRide: crash alerts when you can’t call</title>
<meta name="claude:search" content="A one-page website for a phone-based crash detection and emergency alert app concept. Visitors can try a simulated crash with a 10-second I’m OK countdown and see the alert message. Road-sign styling in green and milestone yellow.">
<link href="https://fonts.googleapis.com/css2?family=Overpass:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#05070d;--ink:#fff;--sign:#1b3a86;--onsign:#fff;--mile:#fff;--onmile:#0a1a3f;--stop:#ff4d4d;--card:#0d1730;--line:#2a3a63;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--ink);font:1.05rem/1.6 Overpass,system-ui,sans-serif}
.wrap{max-width:62rem;margin:auto;padding:0 1.25rem}
circle[fill="#0b5d43"]{fill:#fff}
#amb rect{fill:#fff}
header{background:#0a1a3f;color:var(--onsign);padding:1.25rem 0 3.5rem;border-bottom:.6rem solid var(--mile)}
nav{display:flex;justify-content:space-between;font-weight:800;margin-bottom:2.5rem}
nav a{color:inherit;font-weight:600}
.hero{display:grid;gap:2.5rem;grid-template-columns:repeat(auto-fit,minmax(17rem,1fr));align-items:center}
h1{font-size:clamp(2.2rem,6vw,3.6rem);line-height:1.08;font-weight:800;margin-bottom:1rem}
h2{font-size:1.8rem;line-height:1.2;margin-bottom:1rem}
.demo{background:var(--card);color:var(--ink);border-radius:1.5rem;padding:1.5rem;text-align:center;min-height:22rem;display:flex;flex-direction:column;justify-content:center;gap:1rem}
button,.call{font:800 1.1rem Overpass,system-ui,sans-serif;border:0;border-radius:.6rem;padding:.9rem 1rem;cursor:pointer;background:var(--mile);color:var(--onmile);text-decoration:none;display:block}
button.ok{background:var(--sign);color:var(--onsign);padding:1.4rem}
:focus-visible{outline:3px solid var(--mile);outline-offset:3px}
#count{font-size:6rem;font-weight:800;color:var(--stop);line-height:1}
.sms{text-align:left;border:1px solid var(--line);border-radius:.8rem;padding:.8rem;font-size:.95rem}
[hidden]{display:none!important}
#warn{position:fixed;inset:0;z-index:20;background:var(--card);display:flex;flex-direction:column;justify-content:center;gap:1rem;padding:calc(1.5rem + env(safe-area-inset-top,0px)) 1.5rem calc(1.5rem + env(safe-area-inset-bottom,0px))}
#warn button.ok{min-height:45%;font-size:3rem}
section{padding-top:3.5rem}
ol{list-style:none;padding:0;border-left:.35rem dashed var(--mile)}
li{padding:0 0 1.25rem 1.25rem}
.grid{display:grid;gap:1.5rem;grid-template-columns:repeat(auto-fit,minmax(15rem,1fr))}
.grid div{border-top:.35rem solid var(--sign);padding-top:.75rem}
footer{margin-top:3.5rem;padding:2rem 0;border-top:1px solid var(--line);font-size:.95rem}
.board{display:grid;gap:1.25rem;grid-template-columns:repeat(auto-fit,minmax(17rem,1fr));align-items:start}
svg{width:100%;height:auto;background:var(--card);border:1px solid var(--line);border-radius:1rem}
svg text{font:800 12px Overpass,sans-serif;fill:var(--ink)}
.road{stroke:var(--line);stroke-width:16;fill:none}
.link{stroke:var(--stop);stroke-width:3;stroke-dasharray:7 6;opacity:0}
.on .link{opacity:1;animation:go 1s linear infinite}
@keyframes go{to{stroke-dashoffset:-26}}
.ring{fill:none;stroke:var(--stop);stroke-width:3;opacity:0;transform-origin:180px 150px}
.on .ring{animation:ring 2s ease-out infinite}
@keyframes ring{0%{transform:scale(.2);opacity:1}100%{transform:scale(2.4);opacity:0}}
#amb{transition:transform 9s linear}
@media (prefers-reduced-motion:reduce){.on .link,.on .ring{animation:none}#amb{transition:none}}
.row{display:flex;justify-content:space-between;gap:.5rem;padding:.55rem 0;border-bottom:1px solid var(--line)}
.row b{white-space:nowrap}
.tabs{display:grid;grid-template-columns:repeat(auto-fit,minmax(8rem,1fr));gap:.5rem;margin:1.5rem 0 .75rem}
.tabs button{background:var(--card);color:var(--ink);border:2px solid var(--line)}
.tabs button[aria-pressed=true]{background:var(--sign);color:var(--onsign);border-color:var(--sign)}
#msg{background:var(--card);border-left:.5rem solid var(--mile);border-radius:.8rem;padding:1rem;white-space:pre-line}
</style>
</head>
<body>
<header><div class="wrap">
<nav><span>RakshaRide</span><a href="#how">How it works</a></nav>
<div class="hero">
<div>
<h1>When you can’t call for help, your phone can.</h1>
<p>RakshaRide is a proposed app that detects a likely road crash, alerts your family, nearby volunteers, ambulances and hospitals.</p>
</div>
<div class="demo" aria-live="polite">
<div id="idle"><h2>Try the alert</h2><p style="margin-bottom:1rem">This is a simulation. Nothing is sent and nobody is called.</p><button id="start" style="width:100%">Simulate a crash</button><button id="sensor" style="width:100%;margin-top:.75rem">Use my phone’s motion sensor</button><label style="display:block;margin-top:.5rem">Voice language <select id="lang" style="font:inherit"><option value="ta-IN">தமிழ்</option><option value="en-IN">English</option><option value="hi-IN">हिन्दी</option></select></label><label style="display:block;margin-top:.5rem"><input type="checkbox" id="road"> Road mode: also require a sudden speed drop</label><button id="ride" style="width:100%;margin-top:.5rem">Start ride check-in</button><p id="ridemsg" role="status" style="font-size:.95rem"></p><label style="display:block;margin-top:.5rem"><input type="checkbox" id="nonet"> Demo: no network</label><label style="display:block">Emergency contact <input id="contact" type="tel" style="font:inherit;max-width:100%" placeholder="Phone number"></label><p id="reading" role="status" style="margin-top:.5rem;font-size:.95rem"></p></div>
<div id="warn" hidden><p>Crash detected. Alerting your contacts in</p><div id="count">10</div><p id="voice" role="status"></p><button class="ok" id="ok" style="width:100%">I’m OK</button></div>
<div id="sent" hidden><div id="offline" role="alert" hidden><h2 style="color:var(--stop)">No network: alert not sent yet</h2><p>Retrying. Anyone nearby: this rider may be hurt. Call 112 and stay with them.</p><p class="sms" id="where"></p><button id="pass" style="width:100%;margin-top:.75rem">Simulate a passing driver</button><p id="relay" role="status"></p></div>
<div id="sentok"><h2>Alert sent (demo)</h2>
<p class="sms">Family, volunteers, ambulance and hospital have each received their own message.</p><a class="call" href="#live">See who’s responding</a></div><button class="ok" id="safe">I’m safe, cancel the alert</button><p id="safemsg" role="status"></p></div>
<button id="reset" hidden>Reset demo</button>
</div>
</div>
</div></header>
<main class="wrap">
<section id="live"><h2>Who’s near the crash</h2><p style="margin-bottom:1rem">Sample data. Press “Simulate a crash” and let the countdown finish to watch help respond.</p>
<div class="board" id="board"><svg viewBox="0 0 360 270" role="img" aria-label="Sample map of the crash site, hospitals, volunteers and ambulance"><path class="road" d="M0 150H360M180 0V270M60 60L180 150L310 55"/><path class="link" d="M180 150L60 60"/><path class="link" d="M180 150L310 55"/><path class="link" d="M180 150L270 215"/><path class="link" d="M180 150L100 225"/><circle class="ring" cx="180" cy="150" r="60"/><circle cx="60" cy="60" r="10" fill="#0b5d43"/><text x="60" y="84" text-anchor="middle">Hospital A</text><circle cx="310" cy="55" r="10" fill="#0b5d43"/><text x="310" y="79" text-anchor="middle">Hospital B</text><circle cx="270" cy="215" r="10" fill="#2563c9"/><text x="270" y="239" text-anchor="middle">Volunteer 1</text><circle cx="100" cy="225" r="10" fill="#2563c9"/><text x="100" y="249" text-anchor="middle">Volunteer 2</text><circle cx="180" cy="150" r="10" fill="#c62828"/><text x="180" y="174" text-anchor="middle">Crash</text><g id="amb"><rect x="20" y="138" width="34" height="22" rx="4" fill="#f5c518"/><path d="M37 142v14M30 149h14" stroke="#c62828" stroke-width="4"/></g></svg><div id="list" aria-live="polite"></div></div>
<a class="call" style="margin-top:1rem;text-align:center" href="https://www.google.com/maps/search/?api=1&amp;query=hospitals+near+me" target="_blank" rel="noopener">Find real hospitals on Google Maps</a>
<h2 style="margin-top:2rem">One crash, four different messages</h2><p>Each group gets only what it needs to act.</p>
<div class="tabs" id="tabs"></div><p id="msg"></p></section>
<section id="how"><h2>How it works</h2>
<ol>
<li><strong>Sense.</strong> Phone sensors notice a hard impact followed by a sudden drop in speed.</li>
<li><strong>Check.</strong> You get 10 seconds to tap “I’m OK” and stop a false alarm.</li>
<li><strong>Alert.</strong> Your emergency contacts receive your live location, by SMS if data is weak.</li>
<li><strong>Guide.</strong> The app shows suitable nearby hospitals, ambulance support and the fastest practical route.</li>
</ol></section>
<section><h2>Built for Indian roads</h2>
<div class="grid">
<div><strong>Remote villages</strong><p>SMS needs less than mobile data. With no signal, the alert waits and retries.</p></div>
<div><strong>Crowded cities</strong><p>An exact location saves bystanders and family from guessing, and routing accounts for traffic.</p></div>
<div><strong>Accident victims</strong><p>Under PM RAHAT, eligible victims can get cashless treatment up to ₹1.5 lakh for seven days.</p></div>
</div></section>
<footer>
<p style="margin-bottom:1rem"><strong>In a real emergency, don’t rely on this page.</strong> Call 112.</p>
<a class="call" href="tel:112" style="max-width:12rem;text-align:center">Call 112</a>
<p style="margin-top:1rem">A hackathon concept for Surakshit Bharat, Mobility and Road Safety. By Praveena S.</p>
</footer>
</main>
<script>
const $=id=>document.getElementById(id);let t;
function show(s){['idle','warn','sent'].forEach(i=>$(i).hidden=i!==s);$('reset').hidden=s!=='sent';live(s==='sent')}
$('start').onclick=()=>{let n=10;$('count').textContent=n;show('warn');$('ok').focus();
t=setInterval(()=>{$('count').textContent=--n;if(!n){clearInterval(t);show('sent')}},1000)};
$('ok').onclick=()=>{clearInterval(t);show('idle');$('start').textContent='Cancelled. Simulate again'};
$('reset').onclick=()=>{show('idle');$('start').textContent='Simulate a crash'};

const R=[['Ambulance 1','1.8 km','Available','On the way, 5 min'],['Ambulance 2','4.5 km','Busy','Busy'],['Hospital A, trauma care','3.2 km','Beds free','Preparing a bed'],['Hospital B, no trauma care','2.1 km','Open','Not selected'],['Volunteer 1, first aid','400 m','Available','Coming, 3 min'],['Volunteer 2','900 m','Available','Standing by']];
const L='11.0168° N, 76.9558° E (sample)';
const M={Family:'Praveena may have been in a road crash.\nLocation: '+L+'\nAn ambulance is being arranged. Suggested hospital: Hospital A.',
Volunteers:'Possible crash 400 m from you.\nLocation: '+L+'\nIf it is safe, go there, call 112 and do not move the injured person unless there is danger.\nReply YES if you are going.',
Ambulance:'Pickup request: suspected road crash, 1 person.\nLocation: '+L+'\nDestination: Hospital A (trauma care). Caller contact shared.',
Hospitals:'Incoming: suspected road crash patient.\nEstimated arrival: 14 min.\nBlood group: O+ (sample). Please confirm a trauma bed.'};
function list(a){$('list').innerHTML=R.map(r=>`<div class="row"><span>${r[0]}<br><small>${r[1]}</small></span><b>${r[a?3:2]}</b></div>`).join('')}
function live(a){list(a);$('board').classList.toggle('on',a);$('amb').style.transform=a?'translateX(105px)':''}
Object.keys(M).forEach((k,i)=>{const b=document.createElement('button');b.textContent=k;b.onclick=()=>{$('msg').textContent=M[k];[...$('tabs').children].forEach(c=>c.setAttribute('aria-pressed',c===b))};$('tabs').append(b);if(!i)b.click()});
live(false);
let on=false,got=false,peak=0;
function motion(e){const a=e.acceleration;if(!a||a.x===null)return;got=true;
const g=Math.hypot(a.x,a.y,a.z);peak=Math.max(peak,g);
$('reading').textContent=`Sensor on. Now ${g.toFixed(1)}, highest ${peak.toFixed(1)}, trigger at 25 m/s². Shake the phone firmly.`;
if(g>25&&!$('idle').hidden&&!checking){peak=0;jolt()}}
let speeds=[],checking=false;
function jolt(){if(!$('road').checked)return $('start').click();
const now=Date.now(),before=speeds.filter(s=>now-s.t<10000);
if(!before.length){$('start').click();return}
checking=true;$('reading').textContent='Hard jolt. Checking your speed…';
setTimeout(()=>{checking=false;const last=speeds[speeds.length-1];
if(Math.max(...before.map(s=>s.v))>4&&last.v<1.5&&$('idle').hidden===false)$('start').click();
else $('reading').textContent='Jolt ignored: no sudden stop.'},5000)}
$('sensor').onclick=async()=>{const D=window.DeviceMotionEvent;
try{if(!D||(D.requestPermission&&await D.requestPermission()!=='granted'))throw 0}
catch(e){$('reading').textContent='Motion sensor not allowed here. Open the page file in your phone’s browser over https.';return}
if(!on){on=true;addEventListener('devicemotion',motion);
navigator.geolocation&&navigator.geolocation.watchPosition(p=>{if(p.coords.speed!==null){speeds.push({t:Date.now(),v:p.coords.speed});speeds=speeds.slice(-60)}},()=>{},{enableHighAccuracy:true})}
$('reading').textContent='Waiting for the sensor…';
setTimeout(()=>{if(!got)$('reading').textContent='No sensor data. Use a phone, and open the page file directly over https.'},2000)};
let ac,alarm;
function audio(){try{ac=ac||new (window.AudioContext||window.webkitAudioContext)();ac.resume()}catch(e){}}
function beep(){navigator.vibrate&&navigator.vibrate(600);if(!ac)return;const o=ac.createOscillator();o.type='square';o.frequency.setValueAtTime(700,ac.currentTime);o.frequency.linearRampToValueAtTime(1400,ac.currentTime+.7);o.connect(ac.destination);o.start();o.stop(ac.currentTime+.8)}
function quiet(){clearInterval(alarm);navigator.vibrate&&navigator.vibrate(0)}
$('start').addEventListener('click',audio);$('sensor').addEventListener('click',audio);
const base=show;show=s=>{base(s);quiet();$('safe').hidden=false;$('safemsg').textContent='';
if(s==='warn'){beep();alarm=setInterval(beep,3500)}
if(s==='idle')$('tabs').firstChild.click()};
$('safe').onclick=()=>{live(false);$('safe').hidden=true;
$('safemsg').textContent='Follow-up sent to all four groups (demo).';
$('msg').textContent='False alarm: the rider has confirmed they are safe. Please stand down. No action is needed.'};
let ride,due;
function stopRide(m){clearInterval(ride);ride=null;$('ride').textContent='Start ride check-in';$('ridemsg').textContent=m}
function next(){due=Date.now()+30000;ride=setInterval(()=>{const left=Math.ceil((due-Date.now())/1000);
if(left<=0){stopRide('Check-in missed.');if($('idle').hidden===false)$('start').click();return}
$('ridemsg').textContent=`Tap “I’m riding OK” within ${left} s`;$('ride').textContent='I’m riding OK'},250)}
$('ride').onclick=()=>{audio();clearInterval(ride);next()};
$('start').addEventListener('click',()=>{if(ride)stopRide('')});
const SR=window.SpeechRecognition||window.webkitSpeechRecognition;let rec;
function unlisten(){if(rec){const r=rec;rec=null;r.abort()}}
function listen(){if(!SR){$('voice').textContent='Voice cancel isn’t supported in this browser. Tap the button.';return}
const r=rec=new SR();r.lang=$('lang').value;r.continuous=true;r.interimResults=true;
$('voice').textContent={'ta-IN':'ரத்து செய்ய “நான் நல்லா இருக்கேன்” என்று சொல்லுங்கள்','en-IN':'Say “I’m okay” to cancel','hi-IN':'रद्द करने के लिए “मैं ठीक हूँ” बोलिए'}[r.lang];
r.onresult=e=>{const said=[...e.results].map(x=>x[0].transcript).join(' ').toLowerCase().replace(/’/g,"'");
if(rec===r&&isSafe(said))$('ok').click()};
r.onerror=e=>{if(e.error!=='no-speech'&&e.error!=='aborted'){$('voice').textContent='Microphone unavailable. Tap the button.';rec=null}};
r.onend=()=>{if(rec===r)try{r.start()}catch(e){}};
try{r.start()}catch(e){}}
const base2=show;show=s=>{base2(s);unlisten();if(s==='warn')listen()};
function isSafe(t){t=t.normalize('NFC').replace(/ँ/g,'ं');
return (/\b(i'm|i am|im) (ok|okay|fine|safe)\b/.test(t)&&!/not (ok|okay|fine|safe)/.test(t))
||/(நல்லா|நல்லாத்தான்|நலமா(க)?|சேஃபா|சேப்பா|சேபா|பாதுகாப்பா(க)?|ஓகேவா)\s*(தான்\s*)?இருக்(கேன்|கிறேன்)|நான் ஓகே|(ஒண்ணும்|ஒன்னும்|ஒன்றும்)\s*(இல்ல|ஆகல)/.test(t)
||/(ठीक|सेफ|सुरक्षित|ओके) हूं|मुझे कुछ नहीं हुआ/.test(t)}
let wt,pos;
const off=()=>$('nonet').checked||!navigator.onLine;
function locate(){navigator.geolocation&&navigator.geolocation.getCurrentPosition(p=>{pos=p.coords;where()},()=>{},{enableHighAccuracy:true})}
function where(){$('where').textContent=`Location: ${pos?pos.latitude.toFixed(5)+', '+pos.longitude.toFixed(5)+' (last known)':'not available yet'}\nEmergency contact: ${$('contact').value||'not entered'}`;$('where').style.whiteSpace='pre-line'}
$('start').addEventListener('click',locate);$('sensor').addEventListener('click',locate);
function stopWait(){clearInterval(wt);wt=null;$('offline').hidden=true;$('sentok').hidden=false}
function wait(){live(false);$('offline').hidden=false;$('sentok').hidden=true;where();beep();
wt=setInterval(()=>{if(off())beep();else{stopWait();live(true)}},3500)}
const base3=show;show=s=>{base3(s);stopWait();if(s==='sent'&&off())wait()};
const safeSent=$('safe').onclick;$('safe').onclick=()=>{if(!wt)return safeSent();
stopWait();$('sentok').hidden=true;$('safe').hidden=true;$('safemsg').textContent='Alert cancelled. Nothing had been sent.'};
M['Nearby drivers']='Possible crash close to you.\nSlow down and stop if it is safe. Call 112 as soon as you have signal.\nKeep this app open so it can pass the alert on.';
{const b=document.createElement('button');b.textContent='Nearby drivers';b.onclick=()=>{$('msg').textContent=M['Nearby drivers'];[...$('tabs').children].forEach(c=>c.setAttribute('aria-pressed',c===b))};$('tabs').append(b)}
$('pass').onclick=()=>{const id=wt;$('pass').disabled=true;
$('relay').textContent='1. A passing driver’s phone picks up the alert over Bluetooth (simulated).';
setTimeout(()=>{if(wt!==id)return;$('relay').textContent+=' 2. The driver is carrying it towards network coverage.'},3000);
setTimeout(()=>{if(wt!==id)return;stopWait();live(true);$('safemsg').textContent='Relayed by a passing driver to family, volunteers, ambulance and hospitals (simulated).'},7000)};
const base4=show;show=s=>{$('pass').disabled=false;$('relay').textContent='';base4(s)};
</script>
</body>
</html>
