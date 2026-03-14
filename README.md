<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>غيم ♥ مشمش</title>
<style>
/* ---------- الخلفية ---------- */
body {
  margin:0;
  overflow:hidden;
  background: radial-gradient(ellipse at bottom, #0b0c1b 0%, #020111 100%);
  font-family: 'Segoe UI', sans-serif;
  color:white;
}

/* ---------- النجوم ---------- */
.star {
  position:absolute;
  width:2px;
  height:2px;
  background:white;
  border-radius:50%;
  animation:twinkle 2s infinite alternate;
}
@keyframes twinkle{
  from{opacity:0.2}
  to{opacity:1}
}

/* ---------- الغيوم ---------- */
.cloud {
  position:absolute;
  background:white;
  opacity:0.06;
  border-radius:50px;
  filter:blur(20px);
  animation:cloudMove linear infinite;
}
@keyframes cloudMove{
  from{transform:translateX(-300px);}
  to{transform:translateX(120vw);}
}

/* ---------- القلوب ---------- */
.heart{
  position:absolute;
  font-size:20px;
  animation:float 6s linear infinite;
}
@keyframes float{
  0%{transform:translateY(100vh); opacity:1;}
  100%{transform:translateY(-10vh); opacity:0;}
}

/* ---------- المحتوى ---------- */
.container{
  position:absolute;
  top:50%;
  left:50%;
  transform:translate(-50%,-50%);
  text-align:center;
  background:rgba(0,0,0,0.45);
  padding:50px;
  border-radius:25px;
  backdrop-filter:blur(15px);
}
h1{
  font-size:60px;
  margin:0;
  text-shadow:0 0 20px #ff3b6f, 0 0 30px #ff69b4;
}
#message{
  font-size:23px;
  margin-top:20px;
  min-height:140px;
  line-height:1.8;
  text-shadow:0 0 8px #ff69b4;
}
button{
  margin-top:30px;
  padding:18px 40px;
  font-size:19px;
  border:none;
  border-radius:50px;
  background:#ff3b6f;
  color:white;
  cursor:pointer;
  transition:0.3s;
}
button:hover{
  transform:scale(1.1);
  box-shadow:0 0 15px #ff69b4;
}

/* ---------- نجمة ساقطة ---------- */
.shooting{
  position:absolute;
  width:3px;
  height:3px;
  background:white;
  box-shadow:0 0 12px white;
  animation:shoot 1s linear forwards;
}
@keyframes shoot{
  0%{transform:translate(0,0);}
  100%{transform:translate(400px,200px); opacity:0;}
}
</style>
</head>
<body>

<!-- الحاوية -->
<div class="container">
  <h1>غيم ☁️</h1>
  <div id="message"></div>
  <button onclick="showLove()">مفاجأة لك 💖</button>
</div>

<!-- الموسيقى -->
<audio autoplay loop>
  <source src="love.mp3" type="audio/mpeg">
</audio>

<script>
// ---------- توليد النجوم ----------
for(let i=0;i<250;i++){
  let s=document.createElement("div");
  s.className="star";
  s.style.top=Math.random()*100+"vh";
  s.style.left=Math.random()*100+"vw";
  s.style.animationDuration=(Math.random()*3+1)+"s";
  document.body.appendChild(s);
}

// ---------- الغيوم ----------
for(let i=0;i<8;i++){
  let c=document.createElement("div");
  c.className="cloud";
  c.style.width=200+Math.random()*300+"px";
  c.style.height="80px";
  c.style.top=Math.random()*50+"vh";
  c.style.animationDuration=70+Math.random()*60+"s";
  document.body.appendChild(c);
}

// ---------- القلوب ----------
function heart(){
  let h=document.createElement("div");
  h.className="heart";
  h.innerHTML="♥";
  h.style.left=Math.random()*100+"vw";
  h.style.fontSize=20+Math.random()*20+"px";
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),6000);
}
setInterval(heart,400);

// ---------- نص الحب بتأثير Typewriter ----------
let loveText=`غيم ☁️
في بحر النجوم هذا، لا توجد سوى واحدة سكنت قلبي… أنتِ.
كل نجمة تلمع تهمس باسمك، وكل غيمة تمر تحمل همساتك.
أحيانًا أناديك مشمش 🍑، ليس مجرد دلع، بل لأنك تنيرين عالمي كله.
وعد مني، سأكون هنا دائمًا، أحرس كل لحظة، كل حلم، وكل ضحكة لأجلك وحدك.`;
let i=0;
function typeWriter(){
  if(i<loveText.length){
    document.getElementById("message").innerHTML+=loveText.charAt(i);
    i++;
    setTimeout(typeWriter,40);
  }
}
typeWriter();

// ---------- رسالة مفاجأة عند الضغط ----------
function showLove(){
  alert("💌 مفاجأة: غيم ♥ مشمش… كل النجوم في السماء تشهد على حبي لك!");
}

// ---------- نجمة ساقطة عند الضغط ----------
document.addEventListener("click",function(e){
  let star=document.createElement("div");
  star.className="shooting";
  star.style.left=e.clientX+"px";
  star.style.top=e.clientY+"px";
  document.body.appendChild(star);
  setTimeout(()=>star.remove(),1000);
});
</script>
</body>
</html>
