# for-artem
A little New Year's surprise for Artem under the same sky 
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>A little piece of my universe</title>
<style>
:root{--night:#090d25;--violet:#25204d;--pink:#f5c7dc;--gold:#f8dfaa}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:#fff7f4;font-family:Georgia,'Times New Roman',serif;background:radial-gradient(ellipse at 18% 18%,#34305f 0,transparent 35%),radial-gradient(ellipse at 80% 75%,#3b214e 0,transparent 32%),linear-gradient(145deg,#080d25,#171532 55%,#090d25);overflow-x:hidden}
#stars{position:fixed;inset:0;pointer-events:none;overflow:hidden}
.star{position:absolute;width:2px;height:2px;background:#fff8df;border-radius:50%;box-shadow:0 0 8px 2px #d9d5ff;animation:twinkle 2.8s infinite ease-in-out alternate}
@keyframes twinkle{from{opacity:.25;transform:scale(.7)}to{opacity:1;transform:scale(1.35)}}
.moon{position:fixed;top:7%;right:12%;width:92px;height:92px;border-radius:50%;background:#fff0c9;box-shadow:0 0 25px #ffe6b4,0 0 75px #d9c7ff88;opacity:.92}
.moon:after{content:"";position:absolute;top:-8px;left:25px;width:86px;height:86px;border-radius:50%;background:#11132f}
main{position:relative;width:min(92%,680px);margin:0 auto;padding:14vh 0 8vh;text-align:center}
.eyebrow{letter-spacing:.28em;text-transform:uppercase;font:11px Arial,sans-serif;color:#e8cce4}
h1{font-size:clamp(34px,8vw,60px);font-weight:normal;line-height:1.08;margin:18px 0 12px;color:#fff1df;text-shadow:0 0 24px #e6b9dc55}
.subtitle{font-size:17px;color:#e8d8e9;line-height:1.7;margin:0 auto 34px;max-width:440px}
.envelope-wrap{margin:35px auto 18px;min-height:180px;display:grid;place-items:center}
.envelope{position:relative;width:210px;height:138px;border:1px solid #e8c8d6aa;border-radius:5px;background:linear-gradient(145deg,#b96c88,#713c68);box-shadow:0 12px 45px #0008;cursor:pointer;transition:transform .35s}
.envelope:hover{transform:translateY(-5px)}
.envelope:before{content:"";position:absolute;inset:0;background:linear-gradient(32deg,transparent 49%,#e9b9c9 50%,transparent 51%),linear-gradient(-32deg,transparent 49%,#d99ab3 50%,transparent 51%);opacity:.75}
.flap{position:absolute;top:-1px;left:0;width:0;height:0;border-left:104px solid transparent;border-right:104px solid transparent;border-top:76px solid #e4a9bd;transform-origin:top;transition:transform .7s;z-index:3;filter:drop-shadow(0 2px 2px #51284955)}
.seal{position:absolute;z-index:4;top:58px;left:88px;width:34px;height:34px;border-radius:50%;display:grid;place-items:center;background:#f4d8dc;color:#8b4969;font-size:19px;box-shadow:0 2px 8px #4c244d88}
.envelope.open .flap{transform:rotateX(180deg);z-index:1}
.envelope.open .seal{opacity:0}
.hint{font:12px Arial,sans-serif;letter-spacing:.12em;color:#e8cce4;text-transform:uppercase}
.letter{display:none;text-align:left;margin:32px auto 0;padding:clamp(25px,6vw,42px);max-width:560px;background:linear-gradient(145deg,#fff1e9,#f4dce4);color:#55364d;border:1px solid #f8d9dc;box-shadow:0 18px 60px #0008;position:relative}
.letter:before{content:"✦  ✧  ✦";display:block;text-align:center;color:#a86b91;letter-spacing:.5em;margin-bottom:22px}
.letter h2{text-align:center;font-size:27px;font-weight:normal;margin:0 0 22px;color:#7e456d}
.letter p{font-size:17px;line-height:1.8;margin:0 0 16px}
.sign{text-align:right;margin-top:24px!important;font-style:italic}
.letter.show{display:block;animation:rise .8s ease both}
@keyframes rise{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}}
.wish{margin:28px auto 0;border:1px solid #e9c6df;background:#ffffff0b;color:#f8e9f2;border-radius:30px;padding:13px 22px;font:13px Arial,sans-serif;letter-spacing:.08em;cursor:pointer}
.wish:hover{background:#ffffff1a}
#wishText{min-height:28px;color:#f5d9b8;font-style:italic;margin-top:16px}
footer{margin-top:52px;color:#c9bddc;font:11px Arial,sans-serif;letter-spacing:.16em}
@media(max-width:480px){.moon{width:65px;height:65px;right:7%;top:5%}.moon:after{width:61px;height:61px;left:19px;top:-6px}main{padding-top:17vh}}
</style>
</head>
<body>
<div id="stars"></div><div class="moon" aria-hidden="true"></div>
<main>
  <div class="eyebrow">a little new year's surprise</div>
  <h1>A little piece<br>of my universe</h1>
  <p class="subtitle">For you, Artem — from somewhere under the same sky. ✨</p>
  <div class="envelope-wrap">
    <div class="envelope" id="envelope" role="button" tabindex="0" aria-label="Open your letter">
      <div class="flap"></div><div class="seal">♥</div>
    </div>
  </div>
  <div class="hint" id="hint">tap the envelope to open your letter</div>
  <article class="letter" id="letter">
    <h2>To Artem, with love</h2>
    <p>My dear Artem,</p>
    <p>Even though we're far away from each other, I'm happy that I got to know you.</p>
    <p>I hope this new year brings you happiness, peaceful days, and countless reasons to smile.</p>
    <p>If I could, I would give you this little gift in person, along with a warm hug.</p>
    <p>Until then, imagine that we're looking at the same stars. 🌙</p>
    <p>Happy New Year! ❤️</p>
    <p class="sign">With affection,<br>Ayda ✨</p>
  </article>
  <button class="wish" id="wish">Make a wish ✨</button>
  <div id="wishText" aria-live="polite"></div>
  <footer>MADE UNDER THE SAME SKY · 2027</footer>
</main>
<script>
const starField=document.getElementById('stars');
for(let i=0;i<115;i++){const s=document.createElement('i');s.className='star';s.style.left=Math.random()*100+'%';s.style.top=Math.random()*100+'%';s.style.animationDelay=(Math.random()*3)+'s';s.style.opacity=.3+Math.random()*.7;const z=1+Math.random()*2;s.style.width=z+'px';s.style.height=z+'px';starField.appendChild(s)}
const env=document.getElementById('envelope'),letter=document.getElementById('letter'),hint=document.getElementById('hint');
function openLetter(){env.classList.add('open');letter.classList.add('show');hint.textContent='a little note, just for you';}
env.addEventListener('click',openLetter);env.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();openLetter()}});
document.getElementById('wish').addEventListener('click',()=>{document.getElementById('wishText').textContent='I wish the coming year is gentle with you, and brings you all the happiness you deserve. ✨'});
</script>
</body>
</html>