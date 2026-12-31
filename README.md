# Chess-game
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Chess</title>
<meta name="claude:search" content="A chess game for two players on one screen or one player against a simple bot. It has castling, en passant, pawn promotion, checkmate and draw detection, undo and board flip on a green and boxwood board.">
<link href="https://fonts.googleapis.com/css2?family=Alegreya:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#e8ede9;--ink:#17302a;--light:#e9d9ae;--dark:#4f7a65;--mark:#f2b632;color-scheme:light;box-sizing:border-box;padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10211d;--ink:#e6eee8;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#10211d;--ink:#e6eee8;color-scheme:dark}
body{margin:0;background:var(--bg);color:var(--ink);font:500 17px Alegreya,Georgia,serif}
main{width:min(94vw,max(280px,72vh),600px);margin:auto;padding:14px 0}
h1{margin:0;font-size:1.9rem}
#status{margin:4px 0 10px;min-height:1.4em;font-size:1.15rem}
#board{display:grid;grid-template-columns:repeat(8,1fr);aspect-ratio:1;border:6px solid var(--ink);container-type:inline-size}
.sq{position:relative;border:0;padding:0;min-width:0;min-height:0;background:var(--light);font:9.6cqw/1 "Segoe UI Symbol","DejaVu Sans",serif;cursor:pointer;overflow:hidden}
.sq.d{background:var(--dark)}
.w{color:#fffdf5;text-shadow:0 0 2px #000,0 0 2px #000,0 2px 2px #000}
.b{color:#141414;text-shadow:0 0 1px #fff8}
.last{box-shadow:inset 0 0 0 9cqw #f2b63255}
.sel{box-shadow:inset 0 0 0 .8cqw var(--mark)}
.hint::after{content:"";position:absolute;inset:36%;border-radius:50%;background:#10211d88}
.hint.cap::after{inset:4%;background:none;border:.8cqw solid #10211d88}
.check{background:#c8483c!important}
.sq:focus-visible{outline:3px solid var(--mark);outline-offset:-3px}
.bar{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.bar button,select,#promo button{font:inherit;color:var(--ink);background:var(--bg);border:1.5px solid var(--ink);border-radius:4px;padding:6px 12px;cursor:pointer}
#promo{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
#promo[hidden]{display:none}
#promo button{font-size:2rem}
.bar button,select,#promo button{background:linear-gradient(#5d9279,#376350);color:#fffdf5;border:0;border-radius:999px;padding:9px 18px;box-shadow:0 4px 0 #1f3d31,0 6px 10px #0003;transition:transform .1s,box-shadow .1s,filter .1s}
.bar button:hover,select:hover,#promo button:hover{filter:brightness(1.12)}
.bar button:active,#promo button:active{transform:translateY(3px);box-shadow:0 1px 0 #1f3d31}
.bar button:focus-visible,select:focus-visible,input:focus-visible{outline:3px solid var(--mark);outline-offset:2px}
.bar button.gold{background:linear-gradient(#ffd66b,#e5a21f);color:#3a2800;box-shadow:0 4px 0 #94650b,0 6px 10px #0003}
.bar button:disabled,select:disabled{opacity:.45;cursor:default}
select option{background:#376350}
input{font:inherit;width:8em;padding:8px 14px;border-radius:999px;border:2px solid #4f7a65;background:var(--bg);color:var(--ink);text-transform:uppercase}
.bar[hidden]{display:none}
#log{line-height:1.6;overflow-wrap:anywhere}
.sq.boom{overflow:visible;z-index:2}
.ghost,.ring{position:absolute;inset:0;pointer-events:none}
.ghost{display:grid;place-items:center;animation:out .7s ease-in forwards}
.ring{border-radius:50%;border:1cqw solid #e0412f;animation:ring .6s ease-out forwards}
@keyframes out{25%{transform:scale(1.5) rotate(-15deg);opacity:1}100%{transform:translateY(-90%) scale(.1) rotate(540deg);opacity:0}}
@keyframes ring{from{transform:scale(.3);opacity:1}to{transform:scale(1.8);opacity:0}}
</style>
</head>
<body>
<main>
<h1>Chess</h1>
<div id="status" aria-live="polite"></div>
<div id="board"></div>
<div id="promo" hidden></div>
<div class="bar">
<select id="mode" aria-label="Opponent"><option value="2">Two players</option><option value="bot">Play White against the bot</option></select>
<button id="new">New game</button><button id="undo">Undo</button><button id="flip">Flip board</button>
</div>
<div class="bar" id="lobby">
<button id="create" class="gold">Create online room</button>
<input id="code" maxlength="5" placeholder="Room code" aria-label="Room code">
<button id="join">Join room</button>
</div>
<div class="bar"><button id="leave" hidden>Leave room</button></div>
<p id="net" aria-live="polite"></p>
<div id="log"></div>
</main>
<script>
const G={k:'♚',q:'♛',r:'♜',b:'♝',n:'♞',p:'♟'},NAMES={k:'king',q:'queen',r:'rook',b:'bishop',n:'knight',p:'pawn'};
const DIAG=[[1,1],[1,-1],[-1,1],[-1,-1]],ORTH=[[1,0],[-1,0],[0,1],[0,-1]],KN=[[1,2],[2,1],[-1,2],[-2,1],[1,-2],[2,-1],[-1,-2],[-2,-1]],ALL=DIAG.concat(ORTH);
const isW=p=>p!==''&&p===p.toUpperCase();
const at=(r,f)=>r>=0&&r<8&&f>=0&&f<8?r*8+f:-1;
const name=i=>'abcdefgh'[i%8]+(8-(i>>3));
let S,hist,sel=-1,flipped=false,pending=null,timer;

function attacked(b,sq,w){
  const r=sq>>3,f=sq%8;
  const is=(y,x,t)=>{const i=at(y,x);return i>=0&&b[i]===(w?t.toUpperCase():t)};
  const pr=r+(w?1:-1);
  if(is(pr,f-1,'p')||is(pr,f+1,'p'))return true;
  if(KN.some(([y,x])=>is(r+y,f+x,'n'))||ALL.some(([y,x])=>is(r+y,f+x,'k')))return true;
  return ALL.some(([y,x],n)=>{
    for(let k=1;;k++){
      const i=at(r+y*k,f+x*k);
      if(i<0)return false;
      if(b[i])return isW(b[i])===w&&['q',n<4?'b':'r'].includes(b[i].toLowerCase());
    }
  });
}
const inCheck=(s,w)=>attacked(s.b,s.b.indexOf(w?'K':'k'),!w);

function pseudo(s){
  const out=[],{b,w}=s;
  b.forEach((p,i)=>{
    if(!p||isW(p)!==w)return;
    const t=p.toLowerCase(),r=i>>3,f=i%8;
    const add=(to,extra)=>out.push({from:i,to,...extra});
    if(t==='p'){
      const d=w?-1:1,push=(to,extra)=>{
        if(to>>3===0||to>>3===7)for(const pro of 'qrbn')add(to,{...extra,pro});else add(to,extra);
      };
      const one=at(r+d,f);
      if(one>=0&&!b[one]){
        push(one);
        const two=at(r+2*d,f);
        if(r===(w?6:1)&&!b[two])add(two,{double:true});
      }
      for(const x of[-1,1]){
        const to=at(r+d,f+x);
        if(to<0)continue;
        if(b[to]&&isW(b[to])!==w)push(to);
        else if(to===s.ep)add(to,{enp:true});
      }
      return;
    }
    const dirs=t==='n'?KN:t==='b'?DIAG:t==='r'?ORTH:ALL,slide='bqr'.includes(t);
    for(const[y,x]of dirs)for(let k=1;;k++){
      const to=at(r+y*k,f+x*k);
      if(to<0||(b[to]&&isW(b[to])===w))break;
      add(to);
      if(b[to]||!slide)break;
    }
    const home=w?60:4;
    if(t==='k'&&i===home&&!attacked(b,home,!w)){
      const R=w?'R':'r';
      if(s.c.includes(w?'K':'k')&&b[home+3]===R&&!b[home+1]&&!b[home+2]&&!attacked(b,home+1,!w))add(home+2,{castle:[home+3,home+1]});
      if(s.c.includes(w?'Q':'q')&&b[home-4]===R&&!b[home-1]&&!b[home-2]&&!b[home-3]&&!attacked(b,home-1,!w))add(home-2,{castle:[home-4,home-1]});
    }
  });
  return out;
}
function play(s,m){
  const b=s.b.slice(),p=b[m.from],cap=b[m.to]||m.enp;
  b[m.to]=m.pro?(s.w?m.pro.toUpperCase():m.pro):p;
  b[m.from]='';
  if(m.enp)b[m.to+(s.w?8:-8)]='';
  if(m.castle){b[m.castle[1]]=b[m.castle[0]];b[m.castle[0]]='';}
  let c=s.c;
  for(const[sq,lost]of[[60,'KQ'],[63,'K'],[56,'Q'],[4,'kq'],[7,'k'],[0,'q']])
    if(m.from===sq||m.to===sq)for(const x of lost)c=c.replace(x,'');
  return{b,w:!s.w,c,ep:m.double?(m.from+m.to)/2:-1,half:cap||p.toLowerCase()==='p'?0:s.half+1,last:m};
}
const legal=s=>pseudo(s).filter(m=>!inCheck(play(s,m),s.w));

const key=s=>{
  const ep=legal(s).some(m=>m.enp)?s.ep:-1;
  return s.b.map(p=>p||'.').join('')+s.w+s.c+ep;
};
function result(){
  const side=S.w?'White':'Black',other=S.w?'Black':'White';
  if(!legal(S).length)return inCheck(S,S.w)?`Checkmate. ${other} wins.`:'Stalemate. The game is a draw.';
  const rest=S.b.map((p,i)=>({t:p.toLowerCase(),c:((i>>3)+i)%2})).filter(x=>x.t&&x.t!=='k');
  if(!rest.length||(rest.length===1&&'bn'.includes(rest[0].t))||rest.every(x=>x.t==='b'&&x.c===rest[0].c))return'Draw: not enough material to mate.';
  if(S.half>=100)return'Draw by the fifty-move rule.';
  const k=key(S);
  if(hist.filter(h=>key(h.s)===k).length>=2)return'Draw by threefold repetition.';
  return'';
}

const VAL={p:100,n:320,b:330,r:500,q:900,k:0};
const score=s=>s.b.reduce((sum,p,i)=>{
  if(!p)return sum;
  const t=p.toLowerCase(),centre=7-Math.abs(3.5-i%8)-Math.abs(3.5-(i>>3));
  const adv=t==='p'?(isW(p)?6-(i>>3):(i>>3)-1)*6:0;
  const v=VAL[t]+(t==='k'?0:centre*5)+adv;
  return sum+(isW(p)===s.w?v:-v);
},0);
function search(s,d,a,z){
  if(!d)return score(s);
  const ms=legal(s).sort((x,y)=>!!s.b[y.to]-!!s.b[x.to]);
  if(!ms.length)return inCheck(s,s.w)?-1e5-d:0;
  for(const m of ms){
    a=Math.max(a,-search(play(s,m),d-1,-z,-a));
    if(a>=z)break;
  }
  return a;
}
function botMove(){
  let best=-Infinity,pick;
  for(const m of legal(S).sort(()=>Math.random()-.5)){
    const v=-search(play(S,m),2,-Infinity,-best);
    if(v>best){best=v;pick=m;}
  }
  if(pick)move(pick);
}

const $=id=>document.getElementById(id);
const botTurn=()=>$('mode').value==='bot'&&!S.w;
function notate(m){
  if(m.castle)return m.to%8===6?'O-O':'O-O-O';
  const t=S.b[m.from].toUpperCase();
  return(t==='P'?'':t)+name(m.from)+(S.b[m.to]||m.enp?'x':'–')+name(m.to)+(m.pro?'='+m.pro.toUpperCase():'');
}
function apply(m){
  const text=notate(m);
  hist.push({s:S,text,code:m.from+'-'+m.to+(m.pro||'')});
  S=play(S,m);sel=-1;
  if(inCheck(S,S.w))hist.at(-1).text+=legal(S).length?'+':'#';
}
function move(m){
  const capSq=m.enp?m.to+(S.w?8:-8):m.to,dead=S.b[capSq];
  apply(m);render();
  if(dead)eliminate(capSq,dead);
  if(room)send();
}
function eliminate(sq,p){
  const el=$('board').children[flipped?63-sq:sq];
  el.classList.add('boom');
  const ring=document.createElement('span'),ghost=document.createElement('span');
  ring.className='ring';
  ghost.className='ghost '+(isW(p)?'w':'b');
  ghost.textContent=G[p.toLowerCase()]+'\uFE0E';
  el.append(ring,ghost);
  setTimeout(()=>{ring.remove();ghost.remove();el.classList.remove('boom');},750);
}
function render(){
  const over=result(),moves=over?[]:legal(S),board=$('board');
  board.textContent='';
  for(let n=0;n<64;n++){
    const i=flipped?63-n:n,p=S.b[i],el=document.createElement('button');
    el.className='sq'+(((i>>3)+i)%2?' d':'');
    if(S.last&&(S.last.from===i||S.last.to===i))el.classList.add('last');
    if(i===sel)el.classList.add('sel');
    const hit=moves.find(m=>m.from===sel&&m.to===i);
    if(hit){el.classList.add('hint');if(p||hit.enp)el.classList.add('cap');}
    if(p){
      el.innerHTML=`<span class="${isW(p)?'w':'b'}">${G[p.toLowerCase()]}\uFE0E</span>`;
      if(p.toLowerCase()==='k'&&inCheck(S,isW(p)))el.classList.add('check');
    }
    el.setAttribute('aria-label',name(i)+(p?` ${isW(p)?'white':'black'} ${NAMES[p.toLowerCase()]}`:''));
    el.onclick=()=>click(i);
    board.append(el);
  }
  $('status').textContent=(room?`Room ${room.code}: you are ${{w:'White',b:'Black',x:'watching'}[room.role]}. `+(room.joined?'':'Waiting for a friend. '):'')+(over||(botTurn()?'The bot is thinking…':`${S.w?'White':'Black'} to move${inCheck(S,S.w)?', in check':''}.`));
  for(const id of['new','undo','mode'])$(id).disabled=!!room;
  let log='';
  hist.forEach((h,i)=>log+=(i%2?' ':` ${i/2+1}. `)+h.text);
  $('log').textContent=log;
  clearTimeout(timer);
  if(!over&&botTurn())timer=setTimeout(botMove,800);
}
function click(i){
  if(pending||botTurn()||result()||(room&&room.role!==(S.w?'w':'b')))return;
  const ms=legal(S).filter(m=>m.from===sel&&m.to===i);
  if(ms.length>1){
    pending=ms;
    const box=$('promo');box.hidden=false;box.textContent='Promote to ';
    for(const m of ms){
      const btn=document.createElement('button');
      btn.textContent=G[m.pro]+'\uFE0E';btn.title=NAMES[m.pro];
      btn.onclick=()=>{closePromo();move(m);};
      box.append(btn);
    }
    return;
  }
  if(ms.length)return move(ms[0]);
  sel=S.b[i]&&isW(S.b[i])===S.w&&i!==sel?i:-1;
  render();
}
function closePromo(){pending=null;$('promo').hidden=true;}
function reset(){
  clearTimeout(timer);
  closePromo();
  S={b:[...'rnbqkbnr','pppppppp'].flat().join('').split(''),w:true,c:'KQkq',ep:-1,half:0};
  S.b=[...S.b,...Array(32).fill(''),...'PPPPPPPPRNBQKBNR'];
  hist=[];sel=-1;render();
}
$('new').onclick=reset;
$('flip').onclick=()=>{flipped=!flipped;render();};
$('undo').onclick=()=>{
  if(!hist.length)return;
  closePromo();
  do{S=hist.pop().s;}while(hist.length&&botTurn());
  sel=-1;render();
};
$('mode').onchange=()=>{closePromo();render();};
reset();

let db=null,room=null;
const say=t=>$('net').textContent=t;
const moves=()=>hist.map(h=>h.code).join(',');
function load(str){
  const list=str?str.split(','):[],old=hist.length;
  closePromo();reset();
  let dead,capSq;
  for(const c of list){
    const m=legal(S).find(m=>m.from+'-'+m.to+(m.pro||'')===c);
    if(!m)break;
    capSq=m.enp?m.to+(S.w?8:-8):m.to;dead=S.b[capSq];
    apply(m);
  }
  render();
  if(dead&&list.length===old+1)eliminate(capSq,dead);
}
async function send(){
  const r=room;
  try{await r.ref.update({m:moves()});say('');}
  catch(e){if(room===r){load(r.remote);say('Move not saved. Ask the owner for permission to play, then try again.');}}
}
function enter(code,role,ref){
  room={code,role,ref,joined:false,remote:''};
  $('mode').value='2';$('lobby').hidden=true;$('leave').hidden=false;
  flipped=role==='b';reset();say('');
  try{localStorage.setItem('chess-'+code,role);}catch(e){}
  room.stop=ref.onSnapshot(snap=>{
    if(!room||!snap.exists)return;
    const d=snap.data();
    room.joined=!!d.joined;room.remote=String(d.m||'');
    const n=room.remote?room.remote.split(',').length:0;
    if(room.remote!==moves()&&n>=hist.length)load(room.remote);else render();
  },()=>say('Connection lost. Leave the room and join again.'));
}
$('create').onclick=async()=>{
  if(!db)return say('Online rooms are not available here. Sign in and open the shared link.');
  const code=Math.random().toString(36).slice(2,7).toUpperCase().padEnd(5,'X'),ref=db.doc('rooms/'+code);
  try{await ref.set({m:'',joined:false});enter(code,'w',ref);}
  catch(e){say('Room not created. You need permission to play on this page.');}
};
$('join').onclick=async()=>{
  if(!db)return say('Online rooms are not available here. Sign in and open the shared link.');
  const code=$('code').value.trim().toUpperCase();
  if(!/^[A-Z0-9]{5}$/.test(code))return say('Enter the 5-character room code.');
  const ref=db.doc('rooms/'+code);
  try{
    const snap=await ref.get();
    if(!snap.exists)return say('No room with that code.');
    let role;
    try{role=localStorage.getItem('chess-'+code);}catch(e){}
    if(!role){
      if(snap.data().joined)role='x';
      else{await ref.update({joined:true});role='b';}
    }
    enter(code,role,ref);
  }catch(e){say('Could not join. Ask the owner for permission to play.');}
};
$('leave').onclick=()=>{
  room.stop();room=null;
  $('lobby').hidden=false;$('leave').hidden=true;
  flipped=false;closePromo();reset();say('');
};
window.claude?.use('db').then(d=>db=d);
</script>
</body>
</html>
