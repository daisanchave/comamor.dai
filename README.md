# comamor.dai
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Site Desfuncional (Demo)</title>
<style>
  :root{
    --bg:#fff6fb;
    --pink:#f7d8e9;
    --accent:#ff9ccf;
    --dark:#222;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:Inter,system-ui,Arial,Helvetica,sans-serif;background:linear-gradient(180deg,var(--bg),#fff);color:var(--dark)}
  /* container central */
  .wrap{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;padding:30px;position:relative;overflow:hidden}
  h1{font-size:3rem;margin:0;line-height:1;letter-spacing:1px;color:var(--accent);filter:drop-shadow(0 4px 8px rgba(0,0,0,0.06))}
  p.lead{max-width:640px;text-align:center;margin:0;color:#5b5b5b}
  /* card 'desfuncional' */
  .card{width:min(880px,92%);background:linear-gradient(135deg,var(--pink),#ffeef7);border-radius:18px;padding:22px;box-shadow:0 12px 30px rgba(0,0,0,0.06);position:relative;overflow:visible}
  nav{display:flex;gap:10px;justify-content:center;margin-bottom:12px}
  .btn{padding:8px 14px;border-radius:10px;border:none;background:var(--accent);color:white;cursor:pointer;font-weight:600;transform-origin:center;transition:transform .18s ease}
  .btn:active{transform:scale(.96)}
  /* glitch title */
  .glitch{position:relative;display:inline-block}
  .glitch::before,.glitch::after{
    content:attr(data-text);
    position:absolute;left:0;top:0;
    width:100%;overflow:hidden;
    clip-path: inset(0 0 0 0);
    opacity:.8;
  }
  .glitch::before{transform:translate(2px,-2px);color:#ff5fa1;mix-blend-mode:screen;animation:ghost 2.2s infinite linear}
  .glitch::after{transform:translate(-2px,2px);color:#9b4b7a;mix-blend-mode:multiply;animation:ghost 2.6s infinite linear reverse}
  @keyframes ghost{0%{opacity:.8}50%{opacity:.2}100%{opacity:.8}}
  /* floating floats */
  .floaty{position:absolute;border-radius:999px;opacity:.12;filter:blur(12px)}
  .f1{width:260px;height:260px;background:#ffd3ec;right:-60px;top:-40px}
  .f2{width:160px;height:160px;background:#ffd9f4;left:-40px;bottom:-60px}
  /* broken grid of boxes */
  .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:14px}
  .tile{background:rgba(255,255,255,0.6);padding:18px;border-radius:12px;min-height:86px;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
  .tile.wtf{animation:wiggle 3s infinite linear}
  @keyframes wiggle{0%{transform:rotate(-1deg)}50%{transform:rotate(1deg)}100%{transform:rotate(-1deg)}}
  /* fake broken image */
  .broken-img{width:100%;height:120px;background:repeating-linear-gradient(45deg,#ffdfeff0,#ffdfeff0 4px,#fff 4px,#fff 8px);display:flex;align-items:center;justify-content:center;color:#b04b7a;font-weight:700;border-radius:8px}
  /* tiny cursor chaos */
  .cursor-trail{position:fixed;pointer-events:none;z-index:9999}
  .trail-dot{width:10px;height:10px;border-radius:50%;}
  /* hidden modal */
  .modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.45);opacity:0;pointer-events:none;transition:opacity .2s}
  .modal.show{opacity:1;pointer-events:auto}
  .modal .box{background:white;padding:20px;border-radius:12px;min-width:240px;text-align:center}
  /* normal mode class (conserta) */
  .normal h1{color:#b45b84}
  .normal .tile{transform:none;animation:none}
</style>
</head>
<body>
  <div class="wrap">
    <div class="floaty f1"></div>
    <div class="floaty f2"></div>

    <div class="card" id="card">
      <nav>
        <button class="btn" id="btn-404">Home?</button>
        <button class="btn" id="btn-random">Clique ↷</button>
        <button class="btn" id="btn-consertar">Consertar</button>
      </nav>

      <h1><span class="glitch" data-text="SITE DESFUNCIONAL">SITE DESFUNCIONAL</span></h1>
      <p class="lead">Bem-vinda ao site que faz tudo diferente. Elementos se movem, textos trocam e links acham que são 404. Se não curtir, aperta <b>Consertar</b> — mas e onde está a graça nisso?</p>

      <div class="grid" id="grid">
        <div class="tile wtf">Tile 1 — <small>instável</small></div>
        <div class="tile"><div class="broken-img">IMAGEM CORROMPIDA</div></div>
        <div class="tile wtf">Tile 3 — <small>trem</small></div>

        <div class="tile">Tile 4</div>
        <div class="tile wtf">Tile 5</div>
        <div class="tile">Tile 6</div>
      </div>

      <p style="text-align:center;margin-top:14px">Quer personalizar? Toca qualquer lugar da tela e vê o que acontece.</p>
    </div>
  </div>

  <!-- modal 404 -->
  <div class="modal" id="modal">
    <div class="box">
      <h3>404 — não encontrado (de verdade?)</h3>
      <p>Esse link resolveu ficar tímido. Ou roubou suas meias.</p>
      <div style="margin-top:12px">
        <button class="btn" id="modal-close">Fechar</button>
      </div>
    </div>
  </div>

  <!-- cursor trail container -->
  <div class="cursor-trail" id="trail"></div>

<script>
  // pequenos comportamentos "desfuncionais"
  const modal = document.getElementById('modal');
  const btn404 = document.getElementById('btn-404');
  const btnRandom = document.getElementById('btn-random');
  const btnConsertar = document.getElementById('btn-consertar');
  const modalClose = document.getElementById('modal-close');
  const card = document.getElementById('card');
  const grid = document.getElementById('grid');
  const trail = document.getElementById('trail');

  // 404 fake
  btn404.addEventListener('click', ()=> {
    modal.classList.add('show');
    // pequeno 'bug' visual: piscar título
    const title = document.querySelector('.glitch');
    title.style.animation = 'ghost .18s infinite';
    setTimeout(()=> title.style.animation='', 1200);
  });
  modalClose.addEventListener('click', ()=> modal.classList.remove('show'));

  // Clique randômico: teleporta tiles e troca textos
  btnRandom.addEventListener('click', ()=> {
    const tiles = [...document.querySelectorAll('.tile')];
    // randomiza ordem
    for(let t of tiles){
      t.style.order = Math.floor(Math.random()*10);
      t.style.transform = `translate(${Math.random()*20-10}px, ${Math.random()*20-10}px) rotate(${Math.random()*6-3}deg)`;
    }
    // troca trechos de texto do parágrafo
    const p = document.querySelector('.lead');
    const msgs = [
      'Agora com modo glitter.',
      'Alerta de meias perdidas.',
      'Não é bug, é feature.',
      'Tá vendo! Isso é arte digital.',
      'Sério, aperta Consertar se precisar.'
    ];
    p.textContent = msgs[Math.floor(Math.random()*msgs.length)];
  });

  // Consertar: remove as bizarrices
  btnConsertar.addEventListener('click', ()=> {
    document.body.classList.toggle('normal');
    // reset visual
    const tiles = document.querySelectorAll('.tile');
    tiles.forEach(t => { t.style.transform=''; t.style.order=''; });
    document.querySelector('.lead').textContent = 'Bem-vinda ao site que faz tudo diferente. Elementos se movem, textos trocam e links acham que são 404. Se não curtir, aperta Consertar — mas e onde está a graça nisso?';
  });

  // respingo: cada clique cria uma bolinha rosa que some
  document.addEventListener('click', (e)=>{
    const dot = document.createElement('div');
    dot.style.position='absolute';
    dot.style.width='18px';
    dot.style.height='18px';
    dot.style.left=(e.clientX-9)+'px';
    dot.style.top=(e.clientY-9)+'px';
    dot.style.borderRadius='50%';
    dot.style.background='radial-gradient(circle,#ffb6da,#ff83c9)';
    dot.style.opacity='0.9';
    dot.style.pointerEvents='none';
    document.body.appendChild(dot);
    setTimeout(()=> dot.style.transition='transform .5s, opacity .6s', 10);
    setTimeout(()=> { dot.style.transform='scale(3)'; dot.style.opacity='0'; }, 100);
    setTimeout(()=> dot.remove(), 800);
  });

  // cursor trail: deixa rastro leve e aleatório
  const maxDots = 8;
  const dots = [];
  for(let i=0;i<maxDots;i++){
    const d = document.createElement('div');
    d.className='trail-dot';
    d.style.opacity=String(1 - i*(1/maxDots));
    d.style.transform='translate(-50%,-50%)';
    d.style.position='absolute';
    d.style.pointerEvents='none';
    d.style.width = (6 + i)+'px';
    d.style.height = (6 + i)+'px';
    d.style.background = 'rgba(255,140,180,' + (0.25 + i*0.05) + ')';
    trail.appendChild(d);
    dots.push(d);
  }
  let mouse = {x:-100,y:-100};
  document.addEventListener('mousemove', e => { mouse.x=e.clientX; mouse.y=e.clientY; });
  function animateTrail(){
    for(let i=dots.length-1;i>0;i--){
      const p = dots[i-1].style;
      dots[i].style.left = p.left || mouse.x+'px';
      dots[i].style.top = p.top || mouse.y+'px';
    }
    dots[0].style.left = mouse.x + 'px';
    dots[0].style.top = mouse.y + 'px';
    requestAnimationFrame(animateTrail);
  }
  animateTrail();

  // pequena 'invasão' aleatória: às vezes as tiles tremem mais
  setInterval(()=>{
    const wig = document.querySelectorAll('.wtf');
    wig.forEach(w => {
      w.style.transform = `translate(${Math.random()*8-4}px, ${Math.random()*8-4}px) rotate(${Math.random()*4-2}deg)`;
      setTimeout(()=> w.style.transform='', 700);
    });
  }, 2200);

  // acessibilidade: tecla "d" ativa modo desfuncional extra
  let crazy=false;
  document.addEventListener('keydown', e=>{
    if(e.key.toLowerCase() === 'd'){
      crazy = !crazy;
      if(crazy){
        document.querySelector('.glitch').dataset.text = 'DESTROY MODE';
        // sacode tudo
        document.querySelectorAll('.tile').forEach(t=> t.style.filter='hue-rotate(40deg) saturate(1.4)');
      } else {
        document.querySelector('.glitch').dataset.text = 'SITE DESFUNCIONAL';
        document.querySelectorAll('.tile').forEach(t=> t.style.filter='');
      }
    }
  });
</script>
</body>
</html>
