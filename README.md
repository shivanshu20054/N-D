# N-D
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Dr. Niti & Dishant | Wedding Invitation</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Great+Vibes&family=Tiro+Devanagari+Hindi&display=swap" rel="stylesheet">
<!--
MY DETAILS (exactly as supplied)
Bride: Dr. Niti | Groom: Dishant | Order: Dr. Niti & Dishant | Seal: N & D
Blessing: ॥ श्री गणेशाय नमः ॥ | Subtitle: You're Invited | Tagline: Two hearts, one beautiful journey.
Countdown: 19 January 2027, 8:00 P.M. IST
Venue: The Opulence Hotel & Banquets, D4, Peera Gharhi, Udyog Nagar, Mangolpuri, Delhi - 110041
Maps: https://share.google/ur2I5Q00uulKA6aaW
Footer: Your Moments. Our Art. Forever Yours.
Families: Vij Family | Narula Family | Sethi Family | Khanna Family
RSVP: Prateek Vij; Dr. Swati Vij Sethi; Ankit Sethi
Sagan Ceremony | 18 January 2027 | Monday | Sagan & Ring Ceremony: 7:00 P.M. Onwards; Followed By Dinner | Blissful Ball, Ground Floor
Wedding Ceremony | 19 January 2027 | Tuesday | Reception of Barat: 8:00 P.M.; Dinner: 9:00 P.M.; Doli: Taaron Ki Chhaon Mein | Blossom Hall, 3rd Floor
Optional files in same folder: shaadilovers-logo.png (official logo), wedding-instrumental.mp3 (music)
-->
<style>
:root{--bg:#0a2218;--bg2:#0f2e22;--card:#12372a;--gold:#c9a24b;--gold2:#e8d08a;--ivory:#f3ead3;--deep:#06150e;--line:rgba(201,162,75,.45)}
*{box-sizing:border-box;margin:0;padding:0}
html,body{overflow-x:clip}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ivory);font:400 17px/1.65 "Cormorant Garamond",Georgia,serif;padding:env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
body.lock{overflow:hidden}
h1,h2,h3{font-family:Cinzel,serif;font-weight:400;color:var(--gold2);letter-spacing:.08em}
a{color:var(--gold2)}
:focus-visible{outline:2px solid var(--gold2);outline-offset:3px}
.btn{display:inline-flex;align-items:center;justify-content:center;min-height:48px;padding:0 28px;border:1px solid var(--gold);background:linear-gradient(180deg,#d6b25a,#a98031);color:var(--deep);font:600 15px Cinzel,serif;letter-spacing:.1em;border-radius:2px;text-decoration:none;cursor:pointer}
.btn.ghost{background:transparent;color:var(--gold2)}
section{position:relative;padding:80px 22px;max-width:960px;margin:0 auto;text-align:center}
.pat{background-image:radial-gradient(circle at 50% 0,rgba(201,162,75,.08),transparent 60%)}
.rule{display:block;margin:14px auto 28px;width:180px;height:14px}
.rv{opacity:0;transform:translateY(22px);transition:opacity .9s ease,transform .9s ease;transition-delay:var(--d,0s)}
.rv.in{opacity:1;transform:none}

/* INTRO */
#intro{position:fixed;inset:0;z-index:100;background:radial-gradient(circle at 50% 40%,#12372a,#06150e);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:22px;transition:opacity 1s ease}
#intro .lg{height:48px}
.env{position:relative;width:min(86vw,420px);aspect-ratio:1.45;background:linear-gradient(135deg,#0f3326,#0a2419);border:1px solid var(--gold);border-radius:4px;box-shadow:0 0 0 6px var(--deep),0 0 0 7px var(--line);perspective:900px}
.env svg.emb{position:absolute;inset:0;width:100%;height:100%;opacity:.55}
.flap{position:absolute;left:0;right:0;top:0;height:58%;background:linear-gradient(#134030,#0c2a1e);clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform 1.2s cubic-bezier(.6,0,.2,1)}
.flap::after{content:"";position:absolute;inset:0;background:var(--gold);clip-path:polygon(0 0,100% 0,50% 100%,50% 98%,0 1.5%);opacity:.5}
.rope{position:absolute;left:0;right:0;top:56%;height:3px;background:repeating-linear-gradient(90deg,var(--gold),var(--gold) 4px,#8a6a25 4px,#8a6a25 7px);transition:transform 1s ease .2s,opacity 1s ease .2s}
.bow{position:absolute;left:50%;top:56%;width:90px;margin:-26px 0 0 -45px;transition:transform .9s ease,opacity .9s ease}
.seal{position:absolute;left:50%;top:56%;width:84px;height:84px;margin:-42px 0 0 -42px;border-radius:50%;border:2px solid var(--gold2);background:radial-gradient(circle at 35% 30%,#e8d08a,#a98031 70%);color:var(--deep);font:600 17px Cinzel,serif;cursor:pointer;transition:transform .6s ease,opacity .8s ease;box-shadow:0 0 22px rgba(232,208,138,.5)}
.tap{font:400 14px Cinzel,serif;letter-spacing:.3em;color:var(--gold2)}
#intro.go .seal{transform:scale(1.4);opacity:0;box-shadow:0 0 60px #e8d08a}
#intro.go .rope,#intro.go .bow{opacity:0;transform:translateY(10px)}
#intro.go .flap{transform:rotateX(180deg)}
#flash{position:fixed;inset:0;z-index:101;background:radial-gradient(circle,#f2dc95,#c9a24b);opacity:0;pointer-events:none;transition:opacity .8s ease}
#flash.on{opacity:1}

/* HERO */
#hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;max-width:none}
#hero .bg{position:absolute;inset:-10% 0;background:radial-gradient(ellipse at 50% 30%,#17442f,transparent 65%);will-change:transform}
#hero>*{position:relative}
.hlogo{height:54px;margin-bottom:10px}
.bless{font:400 22px "Tiro Devanagari Hindi",serif;color:var(--gold2)}
.names{font:400 clamp(52px,15vw,120px)/1.05 "Great Vibes",cursive;color:var(--gold2);text-shadow:0 2px 24px rgba(201,162,75,.35)}
.sub{font:400 18px Cinzel,serif;letter-spacing:.3em}
.tag{font-style:italic;font-size:20px;opacity:.9;margin-bottom:18px}
.date{font:400 20px Cinzel,serif;letter-spacing:.14em;margin-bottom:14px}
.hint{margin-top:26px;font-size:14px;letter-spacing:.2em;opacity:.7}

/* COUPLE */
.pair{display:grid;gap:22px}
.cc{border:1px solid var(--gold);outline:1px solid var(--line);outline-offset:6px;background:linear-gradient(160deg,var(--card),var(--bg2));padding:34px 18px;position:relative}
.cc svg{width:84px;height:84px;margin-bottom:6px}
.cc small{display:block;font:400 14px Cinzel,serif;letter-spacing:.28em;color:var(--gold)}
.cc b{display:block;font:400 34px "Great Vibes",cursive;color:var(--gold2);margin-top:6px;font-weight:400}

/* COUNTDOWN */
.cd{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;max-width:520px;margin:0 auto}
.cd div{border:1px solid var(--line);padding:16px 4px;background:var(--bg2)}
.cd b{display:block;font:400 clamp(28px,8vw,44px) Cinzel,serif;color:var(--gold2)}
.cd span{font-size:14px;letter-spacing:.15em}
#jm{font:400 44px "Great Vibes",cursive;color:var(--gold2)}

/* VENUE */
.cards{display:grid;gap:14px;margin-bottom:26px}
.vc{border:1px solid var(--line);background:var(--bg2);padding:20px}
.vc small{display:block;font:600 14px Cinzel,serif;letter-spacing:.2em;color:var(--gold)}
.acts{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;margin-bottom:26px}
.map{display:block;border:1px solid var(--gold);background:#0d291e;text-decoration:none}
.map svg{display:block;width:100%;height:auto}

/* EVENTS */
.tl{position:relative;text-align:left;max-width:640px;margin:0 auto;padding-left:62px}
.tl::before{content:"";position:absolute;left:21px;top:10px;bottom:10px;width:1px;background:var(--gold)}
.ev{position:relative;margin-bottom:34px;border:1px solid var(--line);background:linear-gradient(160deg,var(--card),var(--bg2));padding:24px 20px}
.ev .n{position:absolute;left:-62px;top:20px;width:44px;height:44px;border-radius:50%;border:1px solid var(--gold);background:var(--bg);display:flex;align-items:center;justify-content:center;font:600 16px Cinzel,serif;color:var(--gold2)}
.ev h3{font-size:22px;margin-bottom:4px}
.ev p{margin-top:8px}
.ev .k{color:var(--gold);font:600 14px Cinzel,serif;letter-spacing:.14em}
.ev .btn{margin-top:14px}
.msg{max-width:640px;margin:0 auto;font-style:italic;font-size:19px}

/* MOTIFS */
.mot{display:flex;justify-content:center;gap:20px;flex-wrap:wrap}
.mot svg{width:96px;height:96px}

/* FOOTER */
footer{padding:70px 22px 90px;text-align:center;background:linear-gradient(transparent,var(--deep));position:relative}
footer .lg{height:60px;margin-bottom:14px}
.fn{font:400 54px "Great Vibes",cursive;color:var(--gold2)}
.fm{font-size:21px;font-style:italic;margin:16px 0}
.fam,.rs{margin:10px 0}
.fam{letter-spacing:.06em}
.rs b{display:block;font:400 14px Cinzel,serif;letter-spacing:.25em;color:var(--gold);margin-bottom:4px}
.logofb{font:600 20px Cinzel,serif;color:var(--gold2);letter-spacing:.14em}

/* FX */
#mute{position:fixed;right:max(14px,env(safe-area-inset-right));bottom:max(14px,env(safe-area-inset-bottom));z-index:60;width:48px;height:48px;border-radius:50%;border:1px solid var(--gold);background:var(--deep);color:var(--gold2);cursor:pointer;display:none;align-items:center;justify-content:center}
#plane{position:absolute;left:0;top:0;width:100%;pointer-events:none;z-index:5;overflow:visible}
#cur{position:fixed;inset:0;z-index:70;pointer-events:none}
.pt,.sp,.ln{position:fixed;pointer-events:none;z-index:40}
.pt{top:-30px;width:12px;height:16px;border-radius:70% 0 70% 0;background:linear-gradient(135deg,var(--gold2),#8a6a25);opacity:.7;animation:fall linear infinite}
@keyframes fall{from{transform:translate(0,-30px) rotate(0)}50%{transform:translate(40px,55vh) rotate(180deg)}to{transform:translate(-20px,112vh) rotate(360deg)}}
.sp{width:10px;height:10px;background:var(--gold2);clip-path:polygon(50% 0,60% 40%,100% 50%,60% 60%,50% 100%,40% 60%,0 50%,40% 40%);opacity:0;animation:tw ease-in-out infinite}
@keyframes tw{0%,100%{opacity:0;transform:scale(.4)}50%{opacity:.85;transform:scale(1)}}
.ln{bottom:-60px;width:26px;height:34px;border-radius:40% 40% 30% 30%;background:radial-gradient(circle at 50% 70%,#fff3b8,#e8a93c);box-shadow:0 0 24px 8px rgba(255,200,90,.6);animation:up 9s ease-in forwards}
@keyframes up{to{transform:translate(30px,-115vh);opacity:0}}
@media(min-width:700px){.pair{grid-template-columns:1fr 1fr}.cards{grid-template-columns:repeat(3,1fr)}body{font-size:18px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}#intro,#flash,.pt,.sp,#cur{display:none!important}}
</style>
</head>
<body class="lock">

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
<defs>
<symbol id="lotus" viewBox="0 0 100 100"><g fill="none" stroke="#c9a24b" stroke-width="1.6"><path d="M50 18C38 36 38 58 50 76 62 58 62 36 50 18Z"/><path d="M50 76C30 70 16 54 14 36 32 40 46 54 50 76ZM50 76C70 70 84 54 86 36 68 40 54 54 50 76Z"/><path d="M50 80C36 82 24 80 16 74M50 80C64 82 76 80 84 74"/><circle cx="50" cy="48" r="3" fill="#c9a24b"/></g></symbol>
<symbol id="orn" viewBox="0 0 180 14"><g fill="none" stroke="#c9a24b" stroke-width="1"><path d="M4 7H72M108 7H176"/><path d="M90 1l6 6-6 6-6-6Z"/><circle cx="78" cy="7" r="2"/><circle cx="102" cy="7" r="2"/></g></symbol>
<symbol id="mono" viewBox="0 0 100 100"><circle cx="50" cy="50" r="44" fill="none" stroke="#c9a24b" stroke-width="1.5"/><circle cx="50" cy="50" r="38" fill="none" stroke="#c9a24b" stroke-width="0.6"/><text x="50" y="58" text-anchor="middle" font-family="Cinzel,serif" font-size="22" fill="#e8d08a">N&amp;D</text></symbol>
</defs></svg>

<!-- OPENING REVEAL -->
<div id="intro">
  <img class="lg" src="shaadilovers-logo.png" alt="The Shaadilovers logo" onerror="this.outerHTML='<span class=logofb>The Shaadilovers</span>'">
  <div class="env" aria-hidden="false">
    <svg class="emb" viewBox="0 0 420 290" aria-hidden="true"><g fill="none" stroke="#c9a24b" stroke-width="1.2"><path d="M20 270C60 230 40 190 80 170M400 270C360 230 380 190 340 170M20 20C60 60 40 100 80 120M400 20C360 60 380 100 340 120"/><circle cx="80" cy="170" r="5"/><circle cx="340" cy="170" r="5"/><circle cx="80" cy="120" r="5"/><circle cx="340" cy="120" r="5"/></g></svg>
    <div class="rope"></div>
    <svg class="bow" viewBox="0 0 90 50" aria-hidden="true"><path d="M45 25C28 2 6 6 8 24 10 42 30 40 45 25ZM45 25C62 2 84 6 82 24 80 42 60 40 45 25Z" fill="#c9a24b" stroke="#8a6a25"/><path d="M45 25L32 48M45 25L58 48" stroke="#c9a24b" stroke-width="3"/></svg>
    <div class="flap"></div>
    <button class="seal" id="seal" aria-label="Tap to Open the invitation">N &amp; D</button>
  </div>
  <div class="tap">Tap to Open</div>
</div>
<div id="flash"></div>

<main>
<!-- HERO -->
<section id="hero" class="pat">
  <div class="bg" id="herobg"></div>
  <img class="hlogo" src="shaadilovers-logo.png" alt="The Shaadilovers logo" onerror="this.outerHTML='<span class=logofb>The Shaadilovers</span>'">
  <div class="bless">॥ श्री गणेशाय नमः ॥</div>
  <h1 class="names">Dr. Niti &amp; Dishant</h1>
  <div class="sub">You're Invited</div>
  <p class="tag">Two hearts, one beautiful journey.</p>
  <div class="date">19 January 2027</div>
  <a class="btn" href="#count">Save the Date</a>
  <div class="hint">Scroll</div>
</section>

<!-- COUPLE -->
<section class="pat">
  <h2 class="rv">The Couple</h2><svg class="rule"><use href="#orn"/></svg>
  <div class="pair">
    <div class="cc rv"><svg><use href="#mono"/></svg><small>The Bride</small><b>Dr. Niti</b></div>
    <div class="cc rv" style="--d:.15s"><svg><use href="#mono"/></svg><small>The Groom</small><b>Dishant</b></div>
  </div>
</section>

<!-- COUNTDOWN -->
<section id="count">
  <h2 class="rv">Counting Down</h2><svg class="rule"><use href="#orn"/></svg>
  <div class="cd rv" id="cd"><div><b id="d">0</b><span>Days</span></div><div><b id="h">0</b><span>Hours</span></div><div><b id="m">0</b><span>Minutes</span></div><div><b id="s">0</b><span>Seconds</span></div></div>
  <div id="jm" hidden>Just Married</div>
</section>

<!-- VENUE -->
<section class="pat">
  <h2 class="rv">Venue Details</h2><svg class="rule"><use href="#orn"/></svg>
  <div class="cards">
    <div class="vc rv"><small>Date</small>19 January 2027</div>
    <div class="vc rv" style="--d:.1s"><small>Time</small>Reception of Barat: 8:00 P.M.</div>
    <div class="vc rv" style="--d:.2s"><small>Venue</small>The Opulence Hotel &amp; Banquets<br>D4, Peera Gharhi, Udyog Nagar, Mangolpuri, Delhi - 110041</div>
  </div>
  <div class="acts">
    <button class="btn" id="ics">Add to Calendar</button>
    <a class="btn ghost" href="https://share.google/ur2I5Q00uulKA6aaW" target="_blank" rel="noopener">Get Directions</a>
  </div>
  <a class="map rv" href="https://share.google/ur2I5Q00uulKA6aaW" target="_blank" rel="noopener" aria-label="Open The Opulence Hotel &amp; Banquets in Google Maps">
    <svg viewBox="0 0 400 220"><rect width="400" height="220" fill="#0d291e"/><g stroke="#c9a24b" stroke-opacity=".5" fill="none" stroke-width="6"><path d="M-10 60L410 90M60 -10L120 230M250 -10L300 230M-10 170L410 150"/></g><g stroke="#c9a24b" stroke-opacity=".25" fill="none" stroke-width="2"><path d="M-10 120L410 130M180 -10L190 230M330 -10L360 230"/></g><path d="M200 70c-16 0-28 12-28 27 0 20 28 46 28 46s28-26 28-46c0-15-12-27-28-27Z" fill="#c9a24b"/><circle cx="200" cy="97" r="9" fill="#0d291e"/><text x="200" y="176" text-anchor="middle" font-family="Cinzel,serif" font-size="14" fill="#e8d08a">The Opulence Hotel &amp; Banquets</text></svg>
  </a>
</section>

<!-- EVENTS -->
<section id="events">
  <h2 class="rv">Celebrations</h2><svg class="rule"><use href="#orn"/></svg>
  <div class="tl">
    <article class="ev rv"><div class="n">1</div>
      <h3>Sagan Ceremony</h3>
      <div class="k">18 January 2027 &middot; Monday</div>
      <p>Sagan &amp; Ring Ceremony: 7:00 P.M. Onwards<br>Followed By Dinner</p>
      <p>The Opulence Hotel &amp; Banquets<br>(Blissful Ball, Ground Floor)<br>D4, Peera Gharhi, Udyog Nagar, Mangolpuri, Delhi - 110041</p>
      <a class="btn ghost" href="https://share.google/ur2I5Q00uulKA6aaW" target="_blank" rel="noopener">Get Directions</a>
    </article>
    <article class="ev rv"><div class="n">2</div>
      <h3>Wedding Ceremony</h3>
      <div class="k">19 January 2027 &middot; Tuesday</div>
      <p>Reception of Barat: 8:00 P.M.<br>Dinner: 9:00 P.M.<br>Doli: Taaron Ki Chhaon Mein</p>
      <p>The Opulence Hotel &amp; Banquets<br>(Blossom Hall, 3rd Floor)<br>D4, Peera Gharhi, Udyog Nagar, Mangolpuri, Delhi - 110041</p>
      <a class="btn ghost" href="https://share.google/ur2I5Q00uulKA6aaW" target="_blank" rel="noopener">Get Directions</a>
    </article>
  </div>
  <p class="msg rv">Meri Maassi Ki Shadi Mein Jarur-Jarur Aana....<br>Saanvi</p>
</section>

<!-- MOTIFS -->
<section class="pat" aria-hidden="true">
  <div class="mot rv"><svg><use href="#lotus"/></svg><svg><use href="#mono"/></svg><svg><use href="#lotus"/></svg></div>
</section>
</main>

<!-- FOOTER -->
<footer>
  <img class="lg" src="shaadilovers-logo.png" alt="The Shaadilovers logo" onerror="this.outerHTML='<div class=logofb>The Shaadilovers</div>'">
  <div class="fn">Dr. Niti &amp; Dishant</div>
  <div>19 January 2027 &middot; The Opulence Hotel &amp; Banquets</div>
  <p class="fm">Your Moments. Our Art. Forever Yours.</p>
  <p class="fam">Vij Family | Narula Family | Sethi Family | Khanna Family</p>
  <div class="rs"><b>R.S.V.P.</b>Prateek Vij<br>Dr. Swati Vij Sethi<br>Ankit Sethi</div>
  <button class="btn" id="lant" style="margin-top:20px">Release a Wish Lantern</button>
</footer>

<svg id="plane" aria-hidden="true"></svg>
<canvas id="cur" aria-hidden="true"></canvas>
<button id="mute" aria-label="Mute or unmute music" aria-pressed="false">&#9835;</button>
<audio id="aud" src="wedding-instrumental.mp3" loop preload="none"></audio>

<script>
(function(){
"use strict";
var $=function(s){return document.querySelector(s)};
var RM=matchMedia("(prefers-reduced-motion:reduce)").matches;
var mobile=innerWidth<700;

/* ---------- OPENING ---------- */
var intro=$("#intro"),opened=false,fxOn=false;
function open(){
  if(opened)return;opened=true;
  intro.classList.add("go");
  var a=$("#aud"),mb=$("#mute");mb.style.display="flex";
  a.volume=.35;a.play().catch(function(){});
  setTimeout(function(){$("#flash").classList.add("on")},1300);
  setTimeout(function(){intro.style.opacity=0;document.body.classList.remove("lock");startFX();buildPath()},2100);
  setTimeout(function(){$("#flash").classList.remove("on");intro.remove()},2900);
}
$("#seal").addEventListener("click",open);
addEventListener("keydown",function(e){if(!opened&&(e.key==="Enter"||e.key===" ")){e.preventDefault();open()}});
if(RM){intro.remove();$("#flash").remove();document.body.classList.remove("lock");$("#mute").style.display="none"}

/* ---------- MUSIC ---------- */
$("#mute").addEventListener("click",function(){
  var a=$("#aud");
  if(a.paused){a.play().catch(function(){});this.setAttribute("aria-pressed","false");this.textContent="\u266B"}
  else{a.pause();this.setAttribute("aria-pressed","true");this.textContent="\u00D7"}
});

/* ---------- COUNTDOWN (fixed IST +05:30) ---------- */
var target=new Date("2027-01-19T20:00:00+05:30").getTime();
function tick(){
  var t=target-Date.now();
  if(t<=0){$("#cd").hidden=true;$("#jm").hidden=false;return}
  $("#d").textContent=Math.floor(t/864e5);
  $("#h").textContent=Math.floor(t%864e5/36e5);
  $("#m").textContent=Math.floor(t%36e5/6e4);
  $("#s").textContent=Math.floor(t%6e4/1e3);
}
tick();setInterval(tick,1000);

/* ---------- CALENDAR (.ics) ---------- */
$("#ics").addEventListener("click",function(){
  var loc="The Opulence Hotel & Banquets, D4, Peera Gharhi, Udyog Nagar, Mangolpuri, Delhi - 110041".replace(/,/g,"\\,");
  function ev(n,s,d,hall){return["BEGIN:VEVENT","UID:"+n.replace(/\W/g,"")+"@shaadilovers","DTSTAMP:20261219T000000Z","DTSTART;TZID=Asia/Kolkata:"+s,"SUMMARY:"+n+" - Dr. Niti & Dishant","DESCRIPTION:"+d,"LOCATION:"+hall+"\\, "+loc,"URL:https://share.google/ur2I5Q00uulKA6aaW","END:VEVENT"].join("\r\n")}
  var s=["BEGIN:VCALENDAR","VERSION:2.0","PRODID:-//Shaadilovers//Invite//EN",
   ev("Sagan Ceremony","20270118T190000","Sagan & Ring Ceremony: 7:00 P.M. Onwards; Followed By Dinner","Blissful Ball\\, Ground Floor"),
   ev("Wedding Ceremony","20270119T200000","Reception of Barat: 8:00 P.M.; Dinner: 9:00 P.M.; Doli: Taaron Ki Chhaon Mein","Blossom Hall\\, 3rd Floor"),
   "END:VCALENDAR"].join("\r\n");
  var a=document.createElement("a");a.href=URL.createObjectURL(new Blob([s],{type:"text/calendar"}));a.download="niti-dishant-wedding.ics";document.body.appendChild(a);a.click();a.remove();
});

/* ---------- SCROLL REVEAL ---------- */
var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add("in");io.unobserve(e.target)}})},{threshold:.15});
document.querySelectorAll(".rv").forEach(function(el){RM?el.classList.add("in"):io.observe(el)});

/* ---------- PAPER-PLANE PATH ---------- */
var svg=$("#plane"),NS="http://www.w3.org/2000/svg",samples=[],total=0,H=0,base,trail,clipR,planeG,heart;
function mk(n,a,p){var e=document.createElementNS(NS,n);for(var k in a)e.setAttribute(k,a[k]);(p||svg).appendChild(e);return e}
function buildPath(){
  H=document.documentElement.scrollHeight;var W=innerWidth;
  svg.setAttribute("viewBox","0 0 "+W+" "+H);svg.setAttribute("height",H);svg.innerHTML="";
  var step=Math.max(420,H/9),d="M"+W*.5+" 0",x0=W*.5,y=0,left=true;
  while(y<H){var y2=Math.min(H,y+step),x1=left?W*.1:W*.9;
    d+=" C"+x0+" "+(y+step*.55)+" "+x1+" "+(y+step*.45)+" "+x1+" "+(y+step*.5)+" S"+(left?W*.9:W*.1)+" "+(y2-step*.1)+" "+(left?W*.9:W*.1)+" "+y2;
    x0=left?W*.9:W*.1;left=!left;y+=step}
  var defs=mk("defs",{}),cp=mk("clipPath",{id:"tc"},defs);clipR=mk("rect",{x:0,y:0,width:W,height:0},cp);
  base=mk("path",{d:d,fill:"none",stroke:"#c9a24b","stroke-width":3.4,"stroke-linecap":"round","stroke-dasharray":"0.1 15",opacity:.4});
  trail=mk("path",{d:d,fill:"none",stroke:"#e8d08a","stroke-width":2,"stroke-dasharray":"12 8",opacity:.7,"clip-path":"url(#tc)"});
  total=base.getTotalLength();samples=[];
  for(var i=0;i<=600;i++){var l=total*i/600,p=base.getPointAtLength(l);samples.push([l,p.y])}
  planeG=mk("g",{opacity:.6});
  mk("path",{d:"M-34 4L34 -6L8 6L-4 18L-8 8Z",fill:"#e8d08a",stroke:"#c9a24b","stroke-width":1.5},planeG);
  mk("path",{d:"M-34 4L8 6L-8 8Z",fill:"#c9a24b"},planeG);
  heart=mk("path",{d:"M-46 8c-3-5-9 0-5 4l5 4 5-4c4-4-2-9-5-4Z",fill:"#e8d08a",opacity:.8},planeG);
  place();
}
function place(){
  if(!planeG)return;
  var ty=scrollY+innerHeight*.42,lo=0,hi=samples.length-1;
  while(lo<hi){var mid=(lo+hi)>>1;samples[mid][1]<ty?lo=mid+1:hi=mid}
  var L=samples[lo][0],p=base.getPointAtLength(L),q=base.getPointAtLength(Math.min(total,L+6)),r=base.getPointAtLength(Math.max(0,L-6));
  var ang=Math.atan2(q.y-r.y,q.x-r.x)*180/Math.PI;
  planeG.setAttribute("transform","translate("+p.x+","+p.y+") rotate("+ang+")");
  clipR.setAttribute("height",p.y);
}

/* ---------- SCROLL (parallax + plane) ---------- */
var ticking=false;
addEventListener("scroll",function(){if(ticking)return;ticking=true;requestAnimationFrame(function(){
  if(!RM)$("#herobg").style.transform="translate3d(0,"+(scrollY*.35)+"px,0)";
  place();ticking=false})},{passive:true});
var rz;addEventListener("resize",function(){clearTimeout(rz);rz=setTimeout(buildPath,200)});
addEventListener("load",function(){if(opened||RM)buildPath()});
if(RM)buildPath();
if(window.ResizeObserver)new ResizeObserver(function(){if(document.documentElement.scrollHeight!==H&&(opened||RM))buildPath()}).observe(document.body);

/* ---------- PETALS + GLITTER ---------- */
function startFX(){
  if(fxOn||RM)return;fxOn=true;
  var n=mobile?10:18,i,e;
  for(i=0;i<n;i++){e=document.createElement("i");e.className="pt";e.style.left=Math.random()*100+"vw";e.style.animationDuration=(14+Math.random()*10)+"s";e.style.animationDelay=(-Math.random()*20)+"s";document.body.appendChild(e)}
  for(i=0;i<(mobile?20:32);i++){e=document.createElement("i");e.className="sp";e.style.left=Math.random()*100+"vw";e.style.top=Math.random()*100+"vh";e.style.animationDuration=(3+Math.random()*4)+"s";e.style.animationDelay=(-Math.random()*6)+"s";document.body.appendChild(e)}
}

/* ---------- CANDLE-GLOW CURSOR / TAP RIPPLE ---------- */
if(!RM){
  var cv=$("#cur"),cx=cv.getContext("2d"),dpr=Math.min(devicePixelRatio||1,2),pts=[],run=false,fine=matchMedia("(pointer:fine)").matches;
  function rs(){cv.width=innerWidth*dpr;cv.height=innerHeight*dpr;cx.setTransform(dpr,0,0,dpr,0,0)}rs();addEventListener("resize",rs);
  function draw(){
    cx.clearRect(0,0,innerWidth,innerHeight);var now=performance.now();
    pts=pts.filter(function(p){return now-p.t<(p.r?900:450)});
    pts.forEach(function(p){var a=1-(now-p.t)/(p.r?900:450),rad=p.r?20+(1-a)*60:26*(.8+Math.random()*.25);
      var g=cx.createRadialGradient(p.x,p.y,0,p.x,p.y,rad);g.addColorStop(0,"rgba(255,214,120,"+a*.35+")");g.addColorStop(1,"rgba(201,162,75,0)");cx.fillStyle=g;cx.beginPath();cx.arc(p.x,p.y,rad,0,7);cx.fill()});
    if(pts.length)requestAnimationFrame(draw);else run=false;
  }
  function kick(){if(!run){run=true;requestAnimationFrame(draw)}}
  if(fine)addEventListener("mousemove",function(e){pts.push({x:e.clientX,y:e.clientY,t:performance.now()});kick()},{passive:true});
  addEventListener("pointerdown",function(e){if(e.pointerType!=="mouse"){pts.push({x:e.clientX,y:e.clientY,t:performance.now(),r:1});kick()}},{passive:true});
}

/* ---------- WISH LANTERNS ---------- */
$("#lant").addEventListener("click",function(){
  for(var i=0;i<3;i++)(function(i){setTimeout(function(){var l=document.createElement("i");l.className="ln";l.style.left=(18+i*28+Math.random()*10)+"vw";document.body.appendChild(l);setTimeout(function(){l.remove()},9200)},i*700)})(i);
});
})();
</script>
</body>
</html>
