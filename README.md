# toonreel
Add ToonReel app
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ToonReel – Animated Video Maker</title>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#f6f4ff;--card:#fff;--tx:#1d1b2e;--mu:#6b6885;--ac:#6c4cf1;--bd:#e3dffa}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14122a;--card:#1f1c3a;--tx:#f1efff;--mu:#a9a5cc;--ac:#8b72ff;--bd:#352f63}}
:root[data-theme="dark"]{--bg:#14122a;--card:#1f1c3a;--tx:#f1efff;--mu:#a9a5cc;--ac:#8b72ff;--bd:#352f63}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",sans-serif;padding:16px;max-width:680px;margin-inline:auto}
.logo{display:flex;align-items:center;gap:10px;margin:2px 0 4px}
.logo b{font-size:24px;letter-spacing:-.5px}.logo b span{color:var(--ac)}
.tag{color:var(--mu);margin:0 0 14px;font-size:14px}
h2{font-size:13px;text-transform:uppercase;letter-spacing:.08em;color:var(--mu);margin:16px 0 6px}
textarea,input[type=text]{width:100%;border:1px solid var(--bd);border-radius:12px;padding:12px;font:inherit;background:var(--card);color:var(--tx)}
textarea{min-height:76px;resize:vertical}
button{font:inherit;border:0;border-radius:12px;padding:12px 14px;background:var(--ac);color:#fff;font-weight:600;cursor:pointer}
button.g{background:var(--card);color:var(--tx);border:1px solid var(--bd)}
.chips{display:flex;gap:8px;flex-wrap:wrap}
.chips button{padding:9px 14px;border-radius:999px}
.chips button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
.row{display:flex;gap:8px;margin:10px 0;flex-wrap:wrap}.row button{flex:1;min-width:110px}
canvas{width:100%;aspect-ratio:16/9;border-radius:14px;background:#000;display:block}
.bar{height:6px;background:var(--bd);border-radius:3px;margin:8px 0;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:var(--ac)}
.sc{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:10px 12px;margin:8px 0}
.sc.on{border-color:var(--ac);box-shadow:0 0 0 2px var(--ac) inset}
.sc header{display:flex;justify-content:space-between;align-items:center;font-size:13px;margin-bottom:6px}
.sc header b{color:var(--ac)}.sc header button{padding:4px 10px;font-size:12px}
.sc textarea{min-height:52px;font-size:14px}
label{font-size:13px;color:var(--mu);display:flex;gap:6px;align-items:center}
.note{font-size:12px;color:var(--mu);margin-top:16px;line-height:1.5}
#out{display:none}#st{font-size:13px;color:var(--mu);min-height:18px}
</style>
</head>
<body>
<div class="logo">
<svg width="40" height="40" viewBox="0 0 40 40" aria-label="ToonReel logo"><defs><linearGradient id="lg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#8b72ff"/><stop offset="1" stop-color="#ff6fa5"/></linearGradient></defs><rect width="40" height="40" rx="11" fill="url(#lg)"/><circle cx="20" cy="20" r="11" fill="none" stroke="#fff" stroke-width="2" opacity=".5"/><path d="M17 14.5v11l9-5.5z" fill="#fff"/><circle cx="31" cy="9" r="2.4" fill="#ffe27a"/></svg>
<b>Toon<span>Reel</span></b>
</div>
<p class="tag">Type an idea. Get an animated, scene-by-scene video preview.</p>

<div id="acct" class="row"></div><div id="msg" class="note" style="margin:0 0 8px"></div>
<h2>Your idea</h2>
<textarea id="p" placeholder="e.g. A tiny robot finds its way home">A tiny robot finds its way home</textarea>

<h2>Genre</h2>
<div class="chips" id="gen">
<button class="on" data-g="adventure">🌄 Adventure</button>
<button class="g" data-g="space">🚀 Space</button>
<button class="g" data-g="fantasy">🧙 Fantasy</button>
<button class="g" data-g="comedy">😄 Comedy</button>
</div>
<h2>Character (change anytime)</h2>
<div class="chips" id="chr"><button class="on" data-c="kid">🧒 Boy</button><button class="g" data-c="girl">👧 Girl</button><button class="g" data-c="robot">🤖 Robot</button><button class="g" data-c="wizard">🧙 Wizard</button></div>
<h2>Length (Pro)</h2>
<div class="row"><select id="n" style="flex:1;padding:12px;border-radius:12px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font:inherit"><option value="6">6 scenes</option><option value="8">8 scenes</option><option value="10">10 scenes</option><option value="12">12 scenes</option></select></div>
<div class="row"><button id="go">✨ Generate video</button></div>

<div id="out">
<canvas id="c" width="640" height="360"></canvas>
<div class="bar"><i id="pg"></i></div>
<div class="row"><button id="pl">▶ Play</button><button class="g" id="rs">⟲ Restart</button><button class="g" id="ex">⬇ Download</button></div>
<div id="st"></div>
<label><input type="checkbox" id="vo" checked> Voice-over (device voice)</label>
<h2>Scenes (edit any caption)</h2>
<div id="list"></div>
</div>
<p class="note">Demo build: scripts come from story templates and everything runs inside your browser, so it costs nothing. The Download button records the animation as a video file (WebM, no audio). A full version would add AI-written scripts, AI images and real voices.</p>

<script>
const D=4,W=640,H=360;
const $=id=>document.getElementById(id);
const P=(a,b,c,s,t)=>({sky:[a,b],h:c,sun:s,stars:t||0});
const G={
adventure:{ch:"kid",beats:[p=>p,()=>"Our hero sets out on a brand-new journey.",()=>"Along the way, a friendly surprise appears.",()=>"Then a big challenge blocks the path.",()=>"With courage and clever thinking, the hero finds a way.",()=>"Everyone celebrates. The end."],
pal:[P("#ffb36b","#ffe29a",["#5aa86a","#478f57","#357545"],1),P("#5fb8ff","#d8f1ff",["#4fbf7a","#3ba466","#2c8753"],1),P("#7fd0ff","#fff1b8",["#6bbf5a","#55a649","#418a3a"],1),P("#3a3f6b","#8a6a9e",["#3d5a6b","#2f4757","#233845"],0),P("#ff9a8b","#ffd3a5",["#6bb36b","#559c58","#40844a"],1),P("#0f1b3d","#2a3f7a",["#27456b","#1d3555","#142640"],0,1)]},
space:{ch:"robot",beats:[p=>p,()=>"Engines on. The mission begins far above the clouds.",()=>"A glowing planet appears with a strange signal.",()=>"Asteroids! The path ahead is dangerous.",()=>"A smart move and a lucky boost save the day.",()=>"Mission complete. Home sweet home."],
pal:[P("#0b1030","#2b2a6b",["#4a4a7a","#3a3a66","#2c2c52"],0,1),P("#120a3a","#4b2a7a",["#5a4a8a","#463a73","#352c5c"],0,1),P("#0a2a4a","#2f6fa0",["#3f6a8a","#30566f","#234257"],0,1),P("#2a0a2a","#7a2a4b",["#6a3a5a","#552c47","#412235"],0,1),P("#1a1050","#c0547a",["#6a4a7a","#543a66","#412c50"],0,1),P("#050818","#1d2a5a",["#2a3a6a","#1f2c55","#162044"],0,1)]},
fantasy:{ch:"wizard",beats:[p=>p,()=>"In a land of floating lights, a young wizard wakes up.",()=>"A hidden door glows at the edge of the forest.",()=>"A grumpy shadow guards the magic gate.",()=>"One kind spell turns the shadow into a friend.",()=>"The kingdom sparkles. And they all lived happily."],
pal:[P("#ffc2e6","#fff0c9",["#8fd19e","#6fb985","#529e6c"],1),P("#c9a7ff","#ffe1f3",["#7ccf9a","#5fb883","#459d6b"],1),P("#6a4cc7","#d68fe0",["#4f8a7a","#3f7366","#305a50"],0,1),P("#2a1a4a","#6a3a8a",["#3a4a6a","#2e3b57","#222d44"],0,1),P("#ffa6d0","#ffe9a8",["#86d49c","#69bc83","#4fa06b"],1),P("#120a35","#3b2a7a",["#3a4f8a","#2d3f72","#22305a"],0,1)]},
comedy:{ch:"kid",beats:[p=>p,()=>"Chaos starts the moment our hero wakes up.",()=>"Things get silly. Very silly.",()=>"Oops! The plan goes completely wrong.",()=>"A ridiculous idea somehow works.",()=>"Big laughs all around. The end!"],
pal:[P("#ffe066","#fff3b0",["#7bdc6a","#5fc450","#47a83c"],1),P("#ff9acb","#ffe2f1",["#6cd68a","#52be72","#3da45c"],1),P("#7fe0ff","#e2fbff",["#8be06a","#6ec950","#55b03c"],1),P("#ff8a5c","#ffd1a8",["#7acb62","#61b44d","#499b3a"],1),P("#a58bff","#e5dcff",["#79d58a","#5fbd72","#47a35b"],1),P("#ffd23f","#ff9a5c",["#74cc64","#5bb44e","#439a3b"],1)]}
};
let g="adventure",sc=[],cur=0,t=0,playing=false,last=0,rec=null,chunks=[];
const cv=$("c"),x=cv.getContext("2d");
function wrap(s,mw){const w=s.split(" ");let l="",r=[];for(const a of w){const n=l?l+" "+a:a;if(x.measureText(n).width>mw&&l){r.push(l);l=a}else l=n}r.push(l);return r}
function hero(cx,cy,lt,type){
 const sw=Math.sin(lt*6)*10;
 x.fillStyle="rgba(0,0,0,.25)";x.beginPath();x.ellipse(cx,292,26,6,0,0,7);x.fill();
 x.strokeStyle="#333";x.lineWidth=5;x.lineCap="round";
 x.beginPath();x.moveTo(cx-8,cy+22);x.lineTo(cx-8+sw,292);x.moveTo(cx+8,cy+22);x.lineTo(cx+8-sw,292);x.stroke();
 x.fillStyle=type=="robot"?"#9aa7c7":type=="wizard"?"#5a3fc0":type=="girl"?"#ff6fa5":"#6c4cf1";
 x.beginPath();x.roundRect(cx-18,cy-20,36,44,type=="robot"?4:10);x.fill();
 if(type=="robot"){x.fillStyle="#cfd8f0";x.beginPath();x.roundRect(cx-17,cy-52,34,30,6);x.fill();
  x.fillStyle="#2ad4ff";x.beginPath();x.arc(cx-6,cy-38,4,0,7);x.arc(cx+6,cy-38,4,0,7);x.fill();
  x.strokeStyle="#cfd8f0";x.lineWidth=3;x.beginPath();x.moveTo(cx,cy-52);x.lineTo(cx,cy-62);x.stroke();
  x.fillStyle=Math.sin(lt*8)>0?"#ff4d6d":"#ffd166";x.beginPath();x.arc(cx,cy-64,4,0,7);x.fill();
  x.fillStyle="#ffd166";x.beginPath();x.arc(cx,cy,5,0,7);x.fill();return}
 x.fillStyle="#ffd9b0";x.beginPath();x.arc(cx,cy-34,17,0,7);x.fill();
 x.fillStyle="#222";x.beginPath();x.arc(cx+5,cy-36,2.5,0,7);x.arc(cx-5,cy-36,2.5,0,7);x.fill();
 x.strokeStyle="#222";x.lineWidth=2;x.beginPath();x.arc(cx,cy-30,5,.2,Math.PI-.2);x.stroke();
 if(type=="wizard"){x.fillStyle="#3b2a9a";x.beginPath();x.moveTo(cx-20,cy-44);x.lineTo(cx,cy-88);x.lineTo(cx+20,cy-44);x.fill();
  x.fillStyle="#ffe27a";x.beginPath();x.arc(cx+Math.sin(lt*4)*3,cy-70,3,0,7);x.fill()}
 else if(type=="girl"){x.fillStyle="#4a2c1a";x.beginPath();x.arc(cx,cy-36,19,Math.PI,0);x.fill();x.fillRect(cx-19,cy-37,6,28);x.fillRect(cx+13,cy-37,6,28)}else{x.fillStyle="#ff5d73";x.beginPath();x.arc(cx,cy-44,17,Math.PI,0);x.fill()}
}
function draw(i,lt){
 const s=sc[i],th=s.th;
 x.save();const z=1+0.08*lt/D;x.translate(W/2,H/2);x.scale(z,z);x.translate(-W/2,-H/2);
 const gr=x.createLinearGradient(0,0,0,H);gr.addColorStop(0,th.sky[0]);gr.addColorStop(1,th.sky[1]);x.fillStyle=gr;x.fillRect(0,0,W,H);
 if(th.stars){x.fillStyle="#fff";for(let k=0;k<50;k++){x.globalAlpha=.3+.7*Math.abs(Math.sin(lt*2+k));x.fillRect((k*97)%W,(k*53)%170,2,2)}x.globalAlpha=1}
 if(g=="space"){x.fillStyle="#ff9f5a";x.beginPath();x.arc(500-lt*6,100,38,0,7);x.fill();x.strokeStyle="#ffd9a8";x.lineWidth=4;x.beginPath();x.ellipse(500-lt*6,100,64,12,-.3,0,7);x.stroke()}
 else{const sg=x.createRadialGradient(100+lt*18,80,10,100+lt*18,80,140);sg.addColorStop(0,th.sun?"rgba(255,240,160,.75)":"rgba(200,210,255,.4)");sg.addColorStop(1,"rgba(255,255,255,0)");x.fillStyle=sg;x.fillRect(0,0,W,H);x.fillStyle=th.sun?"#fff3a0":"#e8ecff";x.beginPath();x.arc(100+lt*18,80,th.sun?34:26,0,7);x.fill()}
 if(!th.stars){x.fillStyle="rgba(255,255,255,.75)";for(let k=0;k<3;k++){const cx=(k*260+lt*(14+k*6))%800-100;x.beginPath();x.ellipse(cx,60+k*28,56,16,0,0,7);x.ellipse(cx+28,52+k*28,34,14,0,0,7);x.fill()}}
 for(let l=0;l<3;l++){x.fillStyle=th.h[l];x.beginPath();x.moveTo(0,H);const b=200+l*38,o=lt*(12+l*22);
  for(let px=0;px<=W;px+=8)x.lineTo(px,b+Math.sin((px+o)/(70-l*14))*(18-l*3));x.lineTo(W,H);x.fill()}
 if(i==3&&g!="space"){x.fillStyle="#3a3a4a";x.beginPath();x.moveTo(380,300);x.lineTo(430,210);x.lineTo(490,300);x.fill()}
 if(g=="space"&&i==3){x.fillStyle="#8a8aa0";for(let k=0;k<4;k++){x.beginPath();x.arc((520-lt*90+k*120)%700-40,140+k*30,14+k*3,0,7);x.fill()}}
 {const hx=140+lt*70;x.save();x.translate(hx,262);x.scale(1.7,1.7);x.translate(-hx,-292);hero(hx,262-Math.abs(Math.sin(lt*6))*8,lt,ch);x.restore()}
 if(th.stars){x.fillStyle="#ffe27a";for(let k=0;k<8;k++){x.globalAlpha=.5+.5*Math.sin(lt*3+k);x.beginPath();x.arc((k*83+lt*20)%W,250+Math.sin(lt*2+k)*30,2.5,0,7);x.fill()}x.globalAlpha=1}
 x.restore();
 const vg=x.createRadialGradient(W/2,H/2,H*.35,W/2,H/2,H*.85);vg.addColorStop(0,"rgba(0,0,0,0)");vg.addColorStop(1,"rgba(0,0,0,.35)");x.fillStyle=vg;x.fillRect(0,0,W,H);
 if(i==0){x.fillStyle="rgba(0,0,0,.35)";x.fillRect(0,0,W,H)}
 const f=Math.min(1,lt/.5);if(f<1){x.fillStyle="rgba(0,0,0,"+(1-f)+")";x.fillRect(0,0,W,H)}
 x.textAlign="center";
 if(i==0){x.fillStyle="#fff";x.font="700 30px system-ui,sans-serif";const ls=wrap(s.c,W-80).slice(0,3);ls.forEach((r,k)=>x.fillText(r,W/2,130+k*38-(ls.length-1)*19));x.font="13px system-ui";x.fillStyle="rgba(255,255,255,.8)";x.fillText("Made with ToonReel",W/2,H-20)}
 else{x.fillStyle="rgba(0,0,0,.55)";x.fillRect(0,H-78,W,78);x.fillStyle="#fff";x.font="600 18px system-ui,sans-serif";
  wrap(s.c,W-40).slice(0,3).forEach((r,k)=>x.fillText(r,W/2,H-50+k*24))}
 x.textAlign="left";x.font="12px system-ui";x.fillStyle="rgba(255,255,255,.85)";x.fillText("Scene "+(i+1)+"/"+sc.length,10,18);
}
function speak(){try{speechSynthesis.cancel();if(!$("vo").checked)return;const u=new SpeechSynthesisUtterance(sc[cur].c);u.lang="en-US";u.rate=.95;speechSynthesis.speak(u)}catch(e){}}
function ui(){document.querySelectorAll(".sc").forEach((e,k)=>e.classList.toggle("on",k==cur));$("pg").style.width=((cur*D+t)/(sc.length*D)*100)+"%"}
function done(){playing=false;$("pl").textContent="▶ Play";if(rec){rec.stop();rec=null}}
function tick(ts){
 if(ts-last<30){requestAnimationFrame(tick);return}
 if(playing){t+=Math.min((ts-last)/1000,.1);
  if(t>=D){t=0;cur++;if(cur>=sc.length){cur=sc.length-1;t=D-.01;done()}else speak()}}
 last=ts;if(sc.length){draw(cur,t);ui()}requestAnimationFrame(tick)}
function jump(i){cur=i;t=0;playing=true;$("pl").textContent="⏸ Pause";speak()}
function build(){
 const p=$("p").value.trim()||"An amazing story";const B=G[g];
 const ex=["New friends join the journey.","A surprising twist changes everything.","The hero learns something important.","Danger and excitement grow louder.","A quiet moment brings new hope.","The journey reaches a turning point."];
 const n=pro()?+$("n").value:6;const L=B.beats.slice(0,5).map(f=>f(p));
 for(let k=0;k<n-6;k++)L.splice(2+k,0,ex[k%6]);L.push(B.beats[5](p));
 sc=L.map((c,i)=>({c,th:B.pal[i==L.length-1?5:i%5]}));
 $("list").innerHTML=sc.map((s,i)=>'<div class="sc"><header><b>Scene '+(i+1)+'</b><button class="g" data-i="'+i+'">▶ Play from here</button></header><textarea data-e="'+i+'"></textarea></div>').join("");
 document.querySelectorAll("textarea[data-e]").forEach(e=>{e.value=sc[+e.dataset.e].c;e.oninput=()=>sc[+e.dataset.e].c=e.value});
 document.querySelectorAll(".sc button").forEach(e=>e.onclick=()=>jump(+e.dataset.i));
}
$("gen").onclick=e=>{const b=e.target.closest("button");if(!b)return;g=b.dataset.g;document.querySelectorAll("#gen button").forEach(k=>{k.className=k==b?"on":"g"})};
$("go").onclick=()=>{if(!gate())return;build();$("out").style.display="block";$("st").textContent="";jump(0);$("out").scrollIntoView({behavior:"smooth"})};
$("pl").onclick=()=>{if(!sc.length)return;if(!playing&&cur==sc.length-1&&t>=D-.1){jump(0);return}
 playing=!playing;$("pl").textContent=playing?"⏸ Pause":"▶ Play";if(playing)speak();else try{speechSynthesis.cancel()}catch(e){}};
$("rs").onclick=()=>jump(0);
/* ACCOUNT + LIMITS (demo: stored in this browser only). For real enforcement use Firebase Auth + Firestore, or Cloudflare Workers + KV, and verify payments on the server. */
var ch="kid";
const K="toonreel_v1",FREE=3,PRO=50;
function ld(){try{return JSON.parse(localStorage.getItem(K))||{}}catch(e){return{}}}
const S=ld();function sv(){try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}}
const day=()=>new Date().toISOString().slice(0,10),used=()=>S.d==day()?S.u||0:0,pro=()=>!!(S.user&&S.pro),lim=()=>pro()?PRO:FREE;
function acct(){const a=$("acct");
 if(!S.user){a.innerHTML='<input type="text" id="em" placeholder="Your email to log in" style="flex:2"><button id="li">Log in</button>';
  $("li").onclick=()=>{const v=$("em").value.trim();if(!/^\S+@\S+\.\S+$/.test(v)){$("msg").textContent="Enter a valid email.";return}S.user=v;sv();$("msg").textContent="";acct()}}
 else{a.innerHTML='<span style="flex:2;align-self:center;font-size:13px">'+S.user.replace(/</g,"&lt;")+' · <b>'+(pro()?"PRO":"FREE")+'</b> · '+Math.max(0,lim()-used())+' of '+lim()+' left today</span>'+(pro()?"":'<button id="up">⭐ Get Pro (soon)</button>')+'<button class="g" id="lo">Log out</button>';
  if($("up"))$("up").onclick=()=>{const WAITLIST_URL="";/* paste your Google Form link between the quotes */if(WAITLIST_URL)window.open(WAITLIST_URL,"_blank");else $("msg").textContent="Pro is coming soon! Waitlist link not added yet."};
  $("lo").onclick=()=>{S.user=null;sv();acct()}}
 $("n").disabled=!pro();if(!pro())$("n").value="6"}
function gate(){if(!S.user){$("msg").textContent="Please log in first.";return false}
 if(used()>=lim()){$("msg").textContent=pro()?"Daily limit reached. Come back tomorrow.":"Free daily limit reached. Upgrade for "+PRO+" videos a day, longer videos and downloads.";return false}
 const u=used()+1;S.d=day();S.u=u;sv();acct();$("msg").textContent="";return true}
$("chr").onclick=e=>{const b=e.target.closest("button");if(!b)return;ch=b.dataset.c;document.querySelectorAll("#chr button").forEach(k=>{k.className=k==b?"on":"g"})};
acct();
$("ex").onclick=()=>{if(!pro()){$("st").textContent="Download is a Pro feature. Upgrade to save videos.";return}
 if(!sc.length)return;
 try{
  const st=cv.captureStream(30);rec=new MediaRecorder(st);chunks=[];
  rec.ondataavailable=e=>chunks.push(e.data);
  rec.onstop=()=>{const b=new Blob(chunks,{type:rec&&rec.mimeType||"video/webm"});const a=document.createElement("a");a.href=URL.createObjectURL(b);a.download="toonreel-video.webm";a.click();$("st").textContent="Video saved to your downloads."};
  $("st").textContent="Recording… the video downloads when playback ends.";rec.start();jump(0);
 }catch(err){rec=null;$("st").textContent="Video export is not supported in this browser. Try Chrome."}
};
requestAnimationFrame(tick);
</script>
</body>
</html>
