<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Annapoorna 💖</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Rationale&display=swap');

*{margin:0;padding:0;box-sizing:border-box}

body{
  height:100vh;
  overflow:hidden;
  font-family:'Rationale', sans-serif; /* using rollo-like thin font */
  color:#fff;
  background:radial-gradient(#1a0a2e,#3b0a45,#0a1a2e);
  position:relative;
}

/* PAGE SETUP */
.page{
  display:none;
  height:100vh;
  width:100%;
  padding:40px;
  text-align:center;
}

.page.active{
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  animation:pageFade 1.8s ease;
}

@keyframes pageFade{
  from{opacity:0;transform:translateY(30px)}
  to{opacity:1;transform:translateY(0)}
}

/* HEADINGS */
h1{
  font-family:'Rationale',sans-serif;
  font-size:42px;
  color:#ffd6e8;
  margin-bottom:16px;
  text-shadow:0 0 18px rgba(255,214,232,.6);
}

/* QUOTES */
.quote{
  font-family:'Rationale',sans-serif;
  font-size:28px;
  margin:22px 0;
}

/* TEXT PARAGRAPHS */
p{
  font-size:21px;
  line-height:2;
  max-width:720px;
}

/* BUTTONS */
button{
  margin-top:42px;
  padding:14px 42px;
  font-size:15px;
  border-radius:50px;
  border:none;
  cursor:pointer;
  background:rgba(255,255,255,.18);
  color:white;
  backdrop-filter:blur(8px);
  border:1px solid rgba(255,255,255,.35);
  transition:.3s;
}

button:hover{
  background:rgba(255,255,255,.28);
  transform:scale(1.06);
}

/* BACKGROUND ANIMATIONS */
.star{
  position:fixed;
  width:3px;
  height:3px;
  background:white;
  border-radius:50%;
  opacity:0.6;
  animation:twinkle linear infinite;
}

@keyframes twinkle{
  0%{transform:translateY(110vh) scale(0.5); opacity:0.3;}
  50%{opacity:0.9;}
  100%{transform:translateY(-10vh) scale(1); opacity:0;}
}

.glow{
  position:fixed;
  width:15px;
  height:15px;
  border-radius:50%;
  background:rgba(255,200,255,0.3);
  filter:blur(8px);
  animation:floatUp linear infinite;
}

@keyframes floatUp{
  from{transform:translateY(110vh);}
  to{transform:translateY(-10vh);}
}

.emoji{
  position:fixed;
  font-size:16px;
  opacity:0.6;
  animation:floatEmoji linear infinite;
}

@keyframes floatEmoji{
  from{transform:translateY(110vh) rotate(0deg);}
  to{transform:translateY(-10vh) rotate(360deg);}
}
</style>
</head>

<body>

<!-- PAGE 1 -->
<div class="page active" id="p1">
  <h1>Annapoorna 💕</h1>
  <p>This isn’t just a website ✨<br>It’s a little piece of how I feel 🤍</p>
  <button onclick="next(1)">Begin 🌸</button>
</div>

<!-- PAGE 2 -->
<div class="page" id="p2">
  <p class="quote">Some people don’t just come into our lives. They quietly become a part of us. 🤍</p>
  <button onclick="next(2)">Next ✨</button>
</div>

<!-- PAGE 3 -->
<div class="page" id="p3">
  <p class="quote">You feel like calm in a loud world. 🌙</p>
  <p class="quote">With you, even silence feels warm. 💫</p>
  <button onclick="next(3)">Next 🌸</button>
</div>

<!-- PAGE 4 -->
<div class="page" id="p4">
  <p class="quote">I don’t love you for big reasons. I love you for the small ones. 🤍</p>
  <button onclick="next(4)">Next ✨</button>
</div>

<!-- PAGE 5 -->
<div class="page" id="p5">
  <p>There’s something about you…<br>that makes ordinary moments feel special 💖</p>
  <button onclick="next(5)">Next 🌙</button>
</div>

<!-- PAGE 6 -->
<div class="page" id="p6">
  <p class="quote">You feel like home, not a destination. 🏡</p>
  <p class="quote">Even on ordinary days, you matter. ✨</p>
  <p class="quote">You are my favorite kind of always. 💕</p>
  <button onclick="next(6)">Next 🌸</button>
</div>

<!-- PAGE 7 -->
<div class="page" id="p7">
  <h1>Annapoorna 💍</h1>
  <p>Will you be my Valentine? 💖</p>

  <div style="margin-top:45px;position:relative;height:180px;width:100%;">
    <button onclick="yes()">Yes 🥰</button>
    <button id="noBtn">No 🙈</button>
  </div>
</div>

<!-- PAGE 8 FINAL -->
<div class="page" id="p8">
  <h1>Happy Valentine’s Day ❤️</h1>
  <p>What I feel for you…<br>stays forever 🤍</p>
</div>

<script>
function next(n){
  document.getElementById("p"+n).classList.remove("active");
  document.getElementById("p"+(n+1)).classList.add("active");
}
function yes(){
  next(7);
}

/* NO BUTTON */
const noBtn=document.getElementById("noBtn");
const noTexts=["Really? Are you sure? 😢","Please don’t do that 🥺","Think again 🙈","That would break my heart 💔","Come on… just say yes 😭","You’re just teasing, right? 😅","I’ll wait… 🫶"];
let noIndex=0;
function moveAndChangeNo(){
  noBtn.style.position="absolute";
  noBtn.style.left=Math.random()*75+"%";
  noBtn.style.top=Math.random()*75+"%";
  noBtn.innerText=noTexts[noIndex];
  noIndex=(noIndex+1)%noTexts.length;
}
["click","mouseover","touchstart"].forEach(e=>{
  noBtn.addEventListener(e,moveAndChangeNo);
});

/* CREATE BACKGROUND STARS */
for(let i=0;i<120;i++){
  let s=document.createElement("div");
  s.className="star";
  s.style.left=Math.random()*100+"vw";
  s.style.animationDuration=(Math.random()*15+10)+"s";
  document.body.appendChild(s);
}

/* CREATE FLOATING GLOWS */
for(let i=0;i<50;i++){
  let g=document.createElement("div");
  g.className="glow";
  g.style.left=Math.random()*100+"vw";
  g.style.background=`rgba(255,200,255,${Math.random()*0.4+0.2})`;
  g.style.width=(Math.random()*15+10)+"px";
  g.style.height=g.style.width;
  g.style.animationDuration=(Math.random()*15+10)+"s";
  document.body.appendChild(g);
}

/* CREATE FLOATING EMOJIS */
const emojis=["✨","💫","🌸","🤍","💖","🌙"];
for(let i=0;i<50;i++){
  let e=document.createElement("div");
  e.className="emoji";
  e.innerText=emojis[Math.floor(Math.random()*emojis.length)];
  e.style.left=Math.random()*100+"vw";
  e.style.fontSize=(Math.random()*18+12)+"px";
  e.style.animationDuration=(Math.random()*15+10)+"s";
  document.body.appendChild(e);
}
</script>

</body>
</html>
