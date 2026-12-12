---
layout: page
title: About
permalink: /about/
---

<div class="about-me">
  <a href="https://github.com/and/" aria-label="ānand on GitHub"><img src="https://avatars.githubusercontent.com/u/24557?v=4&amp;s=176" alt="ānand" width="88" height="88"></a>
  <div>
    <p class="about-name">ānand</p>
    <p class="about-link"><a href="https://github.com/and/">github.com/and</a></p>
    <p class="about-link"><a href="mailto:anands.www.email@gmail.com">anands.www.email@gmail.com</a></p>
    <p class="about-link"><a href="https://www.linkedin.com/in/anandhms/">linkedin.com/in/anandhms</a></p>
    <p class="about-link"><a href="https://calendly.com/anands-www-email/15-minute-meeting">Book a 15-minute call</a></p>
  </div>
</div>

This is my log book, where I write up what I learn, build, and discover.

## Play me at Dots and Boxes

Take turns joining two dots. Close a box to win it and go again. I'm blue. The board fills your screen, so a bigger window gives a longer game.

<div class="dab wide">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caveat:wght@400;700&display=swap">
  <style>
    /* pencil on graph paper: graphite ink, two coloured pencils, hand-drawn edges */
    .dab { --dab-ink:#3a3a3a; --dab-soft:#9a958c; --dab-you:#c8551b; --dab-cpu:#1f68b5;
           display:flex; flex-direction:column; align-items:center; gap:2px;
           margin:0 0 24px; padding:0 0 18px; color:var(--dab-ink);
           font-family:"Caveat","Segoe Print","Comic Sans MS",cursive; font-size:21px; line-height:1.2;
           }
    /* dark mode: lighter pencil colours on the dark page */
    @media (prefers-color-scheme:dark) { :root:not([data-theme="light"]) .dab { --dab-ink:#e6e3dc; --dab-soft:#76726a; --dab-you:#f08a55; --dab-cpu:#7aa8ff; } }
    :root[data-theme="dark"] .dab { --dab-ink:#e6e3dc; --dab-soft:#76726a; --dab-you:#f08a55; --dab-cpu:#7aa8ff; }
    .dab p { margin:0; }
    .dab-bar { display:flex; gap:4px 16px; align-items:baseline; flex-wrap:wrap; justify-content:center; }
    .dab input, .dab select, .dab button { font:inherit; color:var(--dab-ink); background:transparent; }
    /* the name is typed where it shows, beside the score; the field grows with the name */
    .dab input { width:5.5em; field-sizing:content; min-width:3em; max-width:9em; padding:0 2px; color:var(--dab-you); border:0; border-bottom:2px dashed var(--dab-soft); border-radius:0; }
    @supports (field-sizing:content) { .dab input { width:auto; } }
    .dab input::placeholder { color:var(--dab-you); opacity:.6; }
    .dab input:focus { outline:none; border-bottom:2px solid var(--dab-you); }
    .dab select, .dab button { padding:0 10px; border:2px solid var(--dab-ink); border-radius:14px 4px 12px 5px/5px 12px 4px 14px; }
    .dab button { cursor:pointer; transition:transform .15s; }
    .dab button:hover { transform:rotate(-2deg); }
    .dab select:focus-visible, .dab button:focus-visible { outline:2px dashed var(--dab-you); outline-offset:3px; }
    .dab-score b { font-size:1.5em; font-weight:700; }
    .dab-you { color:var(--dab-you); } .dab-cpu { color:var(--dab-cpu); }
    .dab-status { min-height:1.2em; margin-bottom:4px; font-size:.9em; font-weight:700; }
    /* the result: larger, with room around it, in the winner's colour */
    .dab-status.done { margin:10px 0 14px; font-size:1.7em; line-height:1.1; }
    .dab-status.won { color:var(--dab-you); } .dab-status.lost { color:var(--dab-cpu); }
    .dab svg { max-width:100%; height:auto; touch-action:manipulation; overflow:visible; }
    .dab .edge, .dab .edge2 { fill:none; stroke-linecap:round; }
    .dab .edge.free { stroke:var(--dab-soft); stroke-width:3.4; stroke-dasharray:1 12; }
    .dab .edge.free.hover { stroke:var(--dab-ink); stroke-width:5; stroke-dasharray:none; opacity:.45; }
    .dab .edge.you { stroke:var(--dab-you); stroke-width:7; } .dab .edge.cpu { stroke:var(--dab-cpu); stroke-width:7; }
    .dab .edge.last { stroke-width:10.5; }
    .dab .edge2 { stroke-width:2.6; opacity:.55; } .dab .edge2.you { stroke:var(--dab-you); } .dab .edge2.cpu { stroke:var(--dab-cpu); }
    .dab .box { opacity:.8; }
    .dab .lbl { font:700 56px "Caveat","Segoe Print",cursive; text-anchor:middle; dominant-baseline:central; pointer-events:none; }
    .dab .lbl.you { fill:var(--dab-you); } .dab .lbl.cpu { fill:var(--dab-cpu); }
    .dab .dot { fill:var(--dab-ink); }
  </style>
  <div class="dab-bar">
    <span class="dab-score dab-you"><input id="dab-name" maxlength="20" placeholder="Your name" aria-label="Your name" autocomplete="off"> <b id="dab-sy">0</b></span>
    <span class="dab-score dab-cpu">ānand <b id="dab-sc">0</b></span>
    <select id="dab-level" aria-label="Difficulty">
      <option value="hard">Hard</option>
      <option value="easy">Easy</option>
    </select>
    <button id="dab-reset" type="button">New game</button>
  </div>
  <div class="dab-status" id="dab-status"></div>
  <svg id="dab-board" viewBox="0 0 360 360" role="img" aria-label="Dots and boxes board"></svg>
</div>

<script>
(function(){
/* ---------- Board model ----------
   R rows and C columns of boxes, chosen to fit the screen when a game starts.
   Horizontal edge H(r,c): r*C+c            (r 0..R, c 0..C-1)
   Vertical   edge V(r,c): HN+r*(C+1)+c     (r 0..R-1, c 0..C)
   taken[e] is 1 when edge e is drawn.                                        */
let R, C, HN, E, edgesOf, boxesOf;
function setup(rows, cols) {
  R = rows; C = cols; HN = (R+1)*C; E = HN + R*(C+1);
  const H = (r,c) => r*C+c, V = (r,c) => HN+r*(C+1)+c;
  edgesOf = []; boxesOf = Array.from({length:E}, () => []);
  for (let r=0;r<R;r++) for (let c=0;c<C;c++) {
    const sides = [H(r,c),H(r+1,c),V(r,c),V(r,c+1)];
    sides.forEach(e => boxesOf[e].push(edgesOf.length));
    edgesOf.push(sides);
  }
}
const sidesDrawn = (t,b) => { let n=0; for (const e of edgesOf[b]) n+=t[e]; return n; };
// How many boxes does drawing edge e close?
function closes(t, e) { let n=0; for (const b of boxesOf[e]) if (sidesDrawn(t,b)===3) n++; return n; }
// Does drawing edge e hand the other player a box (a box left with three sides)?
const givesBox = (t,e) => boxesOf[e].some(b => sidesDrawn(t,b)===2);
const freeEdges = t => { const a=[]; for (let e=0;e<E;e++) if (!t[e]) a.push(e); return a; };
const pick = a => a[Math.floor(Math.random()*a.length)];
// Take every box that can be taken, one after another. Changes t; returns how many.
function takeAll(t) {
  let total=0, found=true;
  while (found) { found=false; for (let e=0;e<E;e++) if (!t[e]) { const g=closes(t,e); if (g) { t[e]=1; total+=g; found=true; } } }
  return total;
}
// The fewest boxes the other player can take after any one move, and the moves that give that.
function cheapest(t) {
  let low=Infinity, moves=[];
  for (const e of freeEdges(t)) {
    const s=t.slice(); s[e]=1; const n=takeAll(s);
    if (n<low) { low=n; moves=[e]; } else if (n===low) moves.push(e);
  }
  return { low, moves };
}

/* ---------- Computer ----------
   Easy: take a box if possible; else avoid giving one away; else any move.
   Hard: the same while safe moves remain. When none remain it gives away the shortest
   chain, and when it takes a chain it may leave the last two boxes, so that the other
   player has to open the next chain.                                        */
function easyMove(t) {
  const fm = freeEdges(t), take = fm.filter(e => closes(t,e));
  if (take.length) return pick(take);
  const safe = fm.filter(e => !givesBox(t,e));
  return pick(safe.length ? safe : fm);
}
function hardMove(t) {
  const fm = freeEdges(t), take = fm.filter(e => closes(t,e)), safe = fm.filter(e => !closes(t,e) && !givesBox(t,e));
  if (take.length) {
    if (safe.length || take.length>1 || closes(t,take[0])!==1) return pick(take);
    const s=t.slice(), n=takeAll(s);
    if (n===2 && s.includes(0) && cheapest(s).low>=3) {
      // Two boxes left in this chain and only long chains after it: leave the two.
      const next = boxesOf[take[0]].find(b => sidesDrawn(t,b)===2);
      const far = next===undefined ? -1 : edgesOf[next].find(e => !t[e] && e!==take[0]);
      if (far>=0) return far;
    }
    return take[0];
  }
  if (safe.length) return pick(safe);
  return pick(cheapest(t).moves);
}

/* ---------- UI / game flow ---------- */
const svg = document.getElementById('dab-board'), NS = 'http://www.w3.org/2000/svg';
const $ = id => document.getElementById(id);
let taken, owner, boxOwner, turn, over, lastEdge, busy;

// Box size on screen, and the board that fits: as many boxes as the page width and the
// window height allow, up to 12 by 8.
const cellPx = () => svg.parentElement.clientWidth < 480 ? 54 : 64;
function fitBoard() {
  const cell = cellPx(), w = svg.parentElement.clientWidth, h = window.innerHeight - 190;
  const fit = (px,lo,hi) => Math.max(lo, Math.min(hi, Math.floor((px - 0.6*cell)/cell)));
  return [fit(h,3,8), fit(w,3,12)];
}
function sizeBoard() {
  svg.setAttribute('viewBox', '0 0 '+(60+100*C)+' '+(60+100*R));
  svg.style.width = Math.round((60+100*C)*cellPx()/100)+'px';
}

const dotXY = (r,c) => [30+100*c, 30+100*r];
function edgeEnds(e) {
  if (e < HN) { const r=Math.floor(e/C), c=e%C; return [dotXY(r,c), dotXY(r,c+1)]; }
  const k=e-HN, r=Math.floor(k/(C+1)), c=k%(C+1); return [dotXY(r,c), dotXY(r+1,c)];
}
function mk(tag, attrs) { const el=document.createElementNS(NS,tag); for (const k in attrs) el.setAttribute(k,attrs[k]); return el; }

// Pencil look: a wobble filter with paper grain, hatched boxes, and each line drawn twice.
const DEFS = '<defs>' +
  '<filter id="dab-pencil" x="-5%" y="-5%" width="110%" height="110%">' +
    '<feTurbulence type="fractalNoise" baseFrequency="0.04" numOctaves="2" seed="3" result="warp"/>' +
    '<feDisplacementMap in="SourceGraphic" in2="warp" scale="4" xChannelSelector="R" yChannelSelector="G" result="wobbly"/>' +
    '<feTurbulence type="fractalNoise" baseFrequency="0.8" numOctaves="1" seed="7" result="grain"/>' +
    '<feColorMatrix in="grain" type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  -1.4 0 0 0 1.35" result="grainAlpha"/>' +
    '<feComposite in="wobbly" in2="grainAlpha" operator="in"/>' +
  '</filter>' +
  '<pattern id="dab-hatch-you" width="11" height="11" patternUnits="userSpaceOnUse" patternTransform="rotate(35)"><line x1="0" y1="0" x2="0" y2="11" style="stroke:var(--dab-you)" stroke-width="2.6"/></pattern>' +
  '<pattern id="dab-hatch-cpu" width="11" height="11" patternUnits="userSpaceOnUse" patternTransform="rotate(-35)"><line x1="0" y1="0" x2="0" y2="11" style="stroke:var(--dab-cpu)" stroke-width="2.6"/></pattern>' +
  '</defs>';

// A slightly bent stroke. The bend is fixed per edge so lines don't jump between renders.
function sketch(seed, x1, y1, x2, y2) {
  const s = Math.sin(seed * 12.9898) * 43758.5453, j = s - Math.floor(s) - 0.5;
  const mx = (x1+x2)/2, my = (y1+y2)/2, horiz = y1 === y2;
  const cx = mx + j*(horiz ? 4 : 7), cy = my + j*(horiz ? 7 : 4);
  return 'M'+(x1+j*3)+' '+(y1-j*2)+' Q'+cx+' '+cy+' '+(x2-j*2)+' '+(y2+j*3);
}

const score = who => boxOwner.filter(b => b===who).length;
function render() {
  svg.innerHTML = DEFS;
  const ink = mk('g', {filter:'url(#dab-pencil)'});
  svg.append(ink);
  boxOwner.forEach((who,i) => {
    if (!who) return;
    const [x,y] = dotXY(Math.floor(i/C), i%C);
    ink.append(mk('rect',{x:x+10,y:y+10,width:80,height:80,fill:'url(#dab-hatch-'+who+')',class:'box'}));
    const t=mk('text',{x:x+50,y:y+48,class:'lbl '+who}); t.textContent = who==='you' ? initial() : 'a'; ink.append(t);
  });
  for (let e=0;e<E;e++) {
    const [[x1,y1],[x2,y2]] = edgeEnds(e);
    const l = mk('path',{d:sketch(e+1,x1,y1,x2,y2),class:'edge '+(taken[e]?owner[e]:'free')+(e===lastEdge?' last':'')});
    ink.append(l);
    if (taken[e]) {
      ink.append(mk('path',{d:sketch(e+1.37,x1+1.5,y1+1.5,x2+1.5,y2+1.5),class:'edge2 '+owner[e]}));
    } else {
      // wider invisible hit area for fingers, kept clear of the dots so neighbours don't overlap
      const dx=Math.sign(x2-x1)*16, dy=Math.sign(y2-y1)*16;
      const hit = mk('line',{x1:x1+dx,y1:y1+dy,x2:x2-dx,y2:y2-dy,stroke:'transparent','stroke-width':46,class:'hit',style:'cursor:pointer'});
      hit.addEventListener('click', () => humanMove(e));
      hit.addEventListener('pointerenter', () => l.classList.add('hover'));
      hit.addEventListener('pointerleave', () => l.classList.remove('hover'));
      svg.append(hit);
    }
  }
  for (let r=0;r<=R;r++) for (let c=0;c<=C;c++) { const [x,y]=dotXY(r,c); ink.append(mk('circle',{cx:x+((r-c)%3)*0.6,cy:y+((c-r)%3)*0.5,r:8,class:'dot'})); }
  $('dab-sy').textContent = score('you');
  $('dab-sc').textContent = score('cpu');
}

function play(e, who) {            // returns number of boxes closed
  const g = closes(taken,e);
  taken[e] = 1; owner[e] = who; lastEdge = e;
  if (g) boxesOf[e].forEach(b => { if (!boxOwner[b] && sidesDrawn(taken,b)===4) boxOwner[b]=who; });
  return g;
}

function finishIfOver() {
  if (taken.includes(0)) return false;
  over = true;
  const y=score('you'), c=score('cpu');
  $('dab-status').textContent = y>c ? 'You win, '+y+'–'+c+'! 🎉' : y<c ? 'ānand wins, '+c+'–'+y+'.' : "It's a draw ("+y+'–'+c+').';
  $('dab-status').className = 'dab-status done' + (y>c ? ' won' : y<c ? ' lost' : '');
  return true;
}

function humanMove(e) {
  if (over || busy || turn!=='you' || taken[e]) return;
  const g = play(e,'you'); render();
  if (finishIfOver()) { saveGame(); return; }
  if (g) { $('dab-status').textContent = 'Box! Go again.'; saveGame(); return; }
  turn = 'cpu'; saveGame(); setTimeout(cpuTurn, 450);
}

function cpuTurn() {
  busy = true; $('dab-status').textContent = 'ānand is thinking…';
  const step = () => {
    const e = $('dab-level').value==='hard' ? hardMove(taken) : easyMove(taken);
    const g = play(e,'cpu'); render();
    if (finishIfOver()) { busy=false; saveGame(); return; }
    if (g) { saveGame(); setTimeout(step, 350); return; }      // closed a box -> moves again
    turn='you'; busy=false; saveGame(); $('dab-status').textContent = 'Your turn.';
  };
  setTimeout(step, 400);
}

function newGame() {
  setup(...fitBoard()); sizeBoard();
  taken=Array(E).fill(0); owner=Array(E).fill(null); boxOwner=Array(R*C).fill(null);
  turn='you'; over=false; busy=false; lastEdge=-1; $('dab-status').className='dab-status';
  $('dab-status').textContent='Your turn. Click a gap between two dots.'; render(); saveGame();
}

/* ---------- the game in progress, kept in this browser ---------- */
const GAME_KEY = 'and-log-dab-game-2';
function saveGame() {
  try { localStorage.setItem(GAME_KEY, JSON.stringify({ R, C, taken, owner, boxOwner, turn, over, lastEdge, level: $('dab-level').value })); } catch (err) {}
}
function loadGame() {
  try {
    const g = JSON.parse(localStorage.getItem(GAME_KEY));
    if (!g || !Number.isInteger(g.R) || !Number.isInteger(g.C) || g.R<1 || g.R>8 || g.C<1 || g.C>12) return null;
    const edges = (g.R+1)*g.C + g.R*(g.C+1);
    if (Array.isArray(g.taken) && g.taken.length === edges && Array.isArray(g.owner) && g.owner.length === edges && Array.isArray(g.boxOwner) && g.boxOwner.length === g.R*g.C) return g;
  } catch (err) {}
  return null;
}
$('dab-level').addEventListener('change', saveGame);
$('dab-reset').addEventListener('click', newGame);
// A window of another size: a board nobody has played on yet is drawn again to fit it.
let resizeTimer;
window.addEventListener('resize', () => {
  clearTimeout(resizeTimer);
  resizeTimer = setTimeout(() => { if (!taken.includes(1)) newGame(); else sizeBoard(); }, 200);
});

/* ---------- player name, kept in this browser ---------- */
const NAME_KEY = 'and-log-dab-name', nameInput = $('dab-name');
const playerName = () => nameInput.value.trim() || 'You';
const initial = () => [...playerName()][0].toUpperCase();
try { nameInput.value = localStorage.getItem(NAME_KEY) || ''; } catch (err) {}
function showName() { render(); }
nameInput.addEventListener('input', () => {
  try { localStorage.setItem(NAME_KEY, nameInput.value.trim()); } catch (err) {}
  showName();
});
const saved = loadGame();
if (saved) {
  setup(saved.R, saved.C); sizeBoard();
  ({ taken, owner, boxOwner, turn, over, lastEdge } = saved);
  busy = false;
  if (saved.level) $('dab-level').value = saved.level;
  render();
  if (!finishIfOver()) {
    if (turn === 'cpu') cpuTurn();
    else $('dab-status').textContent = 'Your turn.';
  }
} else newGame();
showName();
})();
</script>
