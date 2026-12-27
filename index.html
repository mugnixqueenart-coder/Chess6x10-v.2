<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101326">
<title>Chess6x10 — By Mugni</title>
<style>
:root{--bg:#101326;--panel:#1b2039;--panel2:#222945;--line:#46527c;--accent:#9f8cff;--gold:#f0c978;--text:#f4f2ff;--muted:#b9bfd8;--light:#eee5d5;--dark:#6e7896}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% -20%,#34345d 0,#101326 52%);color:var(--text);font:15px/1.5 system-ui,-apple-system,Segoe UI,sans-serif}
main{max-width:1120px;margin:auto;padding:24px 18px 55px}
header{padding:28px 4px 24px;border-bottom:1px solid var(--line);margin-bottom:22px}
.eyebrow{color:var(--gold);font-size:.78rem;font-weight:800;letter-spacing:.2em}
h1{font-size:clamp(2.8rem,9vw,5.6rem);line-height:.98;letter-spacing:-.055em;margin:10px 0;color:#fff}
h1 span{color:var(--accent)}.subtitle{color:var(--muted);font-size:1.05rem;margin:14px 0}
.tags{display:flex;gap:8px;flex-wrap:wrap}.tag{border:1px solid var(--line);color:#d9d2ff;border-radius:99px;padding:5px 11px;font-size:.8rem}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:20px 0}
.tab{border:1px solid var(--line);border-radius:12px;background:#1a1f36;color:var(--muted);padding:10px 15px;font-weight:750;cursor:pointer}
.tab.active{background:#594a91;color:white;border-color:#a99bff}
.page{display:none}.page.active{display:block}
.layout{display:grid;grid-template-columns:minmax(300px,620px) minmax(260px,1fr);gap:18px;align-items:start}
.card{background:linear-gradient(150deg,#202642,#191e35);border:1px solid var(--line);border-radius:20px;padding:17px;box-shadow:0 14px 35px #0003}
.card h2{font-size:1.1rem;margin:0 0 12px}.muted{color:var(--muted)}
.board-shell{max-width:590px;margin:auto}
.files{display:grid;grid-template-columns:repeat(6,1fr);margin-left:26px;text-align:center;color:var(--muted);font-size:.8rem;font-weight:700}
.board-row{display:grid;grid-template-columns:22px 1fr;gap:4px;align-items:stretch}
.ranks{display:grid;grid-template-rows:repeat(10,1fr);color:var(--muted);font-size:.8rem;font-weight:700;align-items:center;text-align:center}
.board{display:grid;grid-template-columns:repeat(6,1fr);grid-template-rows:repeat(10,1fr);aspect-ratio:6/10;border:4px solid #414b70;border-radius:8px;overflow:hidden;touch-action:manipulation}
.square{border:0;border-radius:0;min-width:0;min-height:0;display:grid;place-items:center;position:relative;padding:0;font-family:"DejaVu Sans","Segoe UI Symbol",serif;font-size:clamp(23px,5.4vw,48px);cursor:pointer}
.square.light{background:var(--light)}.square.dark{background:var(--dark)}
.square.selected{box-shadow:inset 0 0 0 4px #f2cb68}
.square.target:after{content:"";position:absolute;width:22%;height:22%;border-radius:50%;background:#222b;pointer-events:none}
.square.capture:after{content:"";position:absolute;inset:3px;border:4px solid #d95d73;border-radius:50%;pointer-events:none}
.glyph.white{color:#fff;text-shadow:0 1px 2px #171727,1px 1px 2px #171727}
.glyph.black{color:#171727;text-shadow:0 1px 1px #fff8}
.coord{position:absolute;left:3px;top:1px;font:9px system-ui;color:#24243b88}
.status{font-weight:800;color:var(--gold);margin:13px 0 5px}
.controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
button{font:inherit}
.action{border:1px solid #a99bff;background:#6654a8;color:#fff;border-radius:11px;padding:9px 14px;font-weight:750;cursor:pointer}
.action.secondary{background:transparent;color:var(--text);border-color:var(--line)}
.action:disabled{opacity:.35;cursor:not-allowed}
.legend{display:flex;gap:7px;flex-wrap:wrap;margin-top:12px}
.legend span{background:#171c31;border:1px solid var(--line);border-radius:8px;padding:5px 8px;color:var(--muted);font-size:.82rem}
.move-log{max-height:190px;overflow:auto;background:#14192c;border:1px solid var(--line);border-radius:10px;padding:10px;font-family:ui-monospace,monospace;color:#d8d3ef;font-size:.88rem;white-space:pre-wrap}
.rules-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.rule{background:#1c223b;border:1px solid var(--line);border-radius:15px;padding:15px}
.rule h3{margin:0 0 7px;color:#d5caff;font-size:1rem}
.rule p,.rule li{color:var(--muted);margin-top:5px}
.rule ul{padding-left:19px;margin:7px 0}
.setup{font-family:ui-monospace,monospace;background:#13182a;border:1px solid var(--line);border-radius:12px;padding:12px;line-height:1.9;color:#f0eaff;overflow:auto}
.notation{font-family:ui-monospace,monospace;background:#13182a;padding:12px;border-radius:12px;color:#e8ddff;overflow-wrap:anywhere}
footer{text-align:center;color:#8790b2;font-size:.83rem;margin-top:28px}
.modal{position:fixed;inset:0;background:#080a14c9;display:none;place-items:center;padding:18px;z-index:5}
.modal.show{display:grid}.modalbox{background:#222945;border:1px solid var(--accent);border-radius:18px;padding:20px;max-width:360px;width:100%}
.modalbox h3{margin-top:0}.promos{display:flex;gap:10px}.promos button{flex:1;padding:12px}
@media(max-width:780px){main{padding:17px 11px 40px}.layout{grid-template-columns:1fr}.rules-grid{grid-template-columns:1fr}.card{padding:13px}.square{font-size:clamp(21px,7vw,42px)}}
</style>
</head>
<body>
<main>
<header>
 <div class="eyebrow">VARIAN CATUR ORISINAL</div>
 <h1>CHESS<span>6×10</span></h1>
 <p class="subtitle">Diciptakan oleh Mugni · Papan 6 kolom × 10 baris · 12 bidak per pemain</p>
 <div class="tags"><span class="tag">60 kotak</span><span class="tag">King Capture</span><span class="tag">Custom pieces</span><span class="tag">By Mugni</span></div>
</header>

<nav class="tabs" aria-label="Navigasi website">
 <button class="tab active" data-page="play">Papan bermain</button>
 <button class="tab" data-page="rules">Peraturan</button>
 <button class="tab" data-page="notation">Notasi</button>
</nav>

<section class="page active" id="play">
 <div class="layout">
  <section class="card">
   <h2>Papan Chess6x10</h2>
   <p class="muted">Mode dua pemain lokal · Putih di bawah · Pilih bidak, lalu pilih kotak tujuan.</p>
   <div class="board-shell">
    <div class="files"><span>A</span><span>B</span><span>C</span><span>D</span><span>E</span><span>F</span></div>
    <div class="board-row"><div class="ranks"><span>10</span><span>9</span><span>8</span><span>7</span><span>6</span><span>5</span><span>4</span><span>3</span><span>2</span><span>1</span></div><div id="board" class="board"></div></div>
   </div>
   <div id="status" class="status">Giliran Putih</div>
   <p id="hint" class="muted">Pilih salah satu bidak untuk melihat langkah yang tersedia.</p>
   <div class="controls">
    <button class="action secondary" id="undo">↶ Urungkan</button>
    <button class="action secondary" id="reset">Mulai ulang</button>
   </div>
   <div class="legend"><span>P Prajurit</span><span>K Raja</span><span>Q Ratu</span><span>A Archer</span><span>N Knight</span></div>
  </section>
  <aside class="card">
   <h2>Riwayat langkah</h2>
   <div id="log" class="move-log">Belum ada langkah.</div>
   <div class="rule" style="margin-top:14px"><h3>Tujuan permainan</h3><p>Menangkan permainan dengan memakan Raja lawan. Jika hanya dua Raja tersisa di papan, hasilnya seri.</p></div>
   <div class="rule" style="margin-top:12px"><h3>Ingat!</h3><p>Di Chess6x10 tidak ada skak atau skakmat. Raja boleh berada dalam ancaman; permainan berakhir ketika Raja benar-benar dimakan.</p></div>
  </aside>
 </div>
</section>

<section class="page" id="rules">
 <div class="rules-grid">
  <article class="rule"><h3>1. Papan & susunan awal</h3><p>Papan memiliki 6 kolom (A–F) dan 10 baris (1–10). Setiap pemain memiliki 12 bidak.</p>
   <div class="setup">Hitam: A N Q K N A<br>        P P P P P P<br><br>Putih: P P P P P P<br>        A N Q K N A</div>
   <p>Susunan belakang dari kiri ke kanan: Archer, Knight, Ratu, Raja, Knight, Archer.</p>
  </article>
  <article class="rule"><h3>2. Gerakan bidak</h3><ul>
   <li><b>Prajurit (P):</b> maju 1 petak; menangkap 1 petak diagonal. Langkah pertama juga hanya 1 petak.</li>
   <li><b>Raja (K):</b> 1 petak ke segala arah.</li>
   <li><b>Ratu (Q):</b> gabungan gerakan Ratu standar dan Knight.</li>
   <li><b>Archer (A):</b> seperti Ratu standar: lurus dan diagonal sejauh mungkin.</li>
   <li><b>Knight (N):</b> seperti Rook standar: lurus horizontal atau vertikal sejauh mungkin.</li>
  </ul></article>
  <article class="rule"><h3>3. Menang & seri</h3><ul>
   <li>Menang jika Raja lawan dimakan.</li>
   <li>Tidak ada skak maupun skakmat.</li>
   <li>Raja boleh tetap berada dalam ancaman.</li>
   <li>Seri jika hanya tersisa dua Raja di papan.</li>
  </ul></article>
  <article class="rule"><h3>4. Promosi</h3><p>Ketika Prajurit mencapai baris terakhir lawan, Prajurit wajib dipromosikan menjadi:</p><p><b>Knight (N)</b> atau <b>Archer (A)</b>.</p><p>Ratu tidak termasuk pilihan promosi.</p></article>
  <article class="rule"><h3>5. Rokade khusus Chess6x10</h3><ul>
   <li>Raja belum pernah bergerak.</li>
   <li>Ada dua petak kosong di antara Raja dan Knight.</li>
   <li>Raja bergerak dua petak ke arah Knight, lalu Knight berpindah ke petak di sebelah Raja.</li>
   <li>Petak yang akan ditempati Raja harus kosong dan tidak terancam.</li>
  </ul><p class="muted">Rokade khusus mengikuti aturan yang ditentukan pencipta Chess6x10.</p></article>
  <article class="rule"><h3>6. Aturan tambahan</h3><p>En passant tidak digunakan. Prajurit tidak memiliki langkah awal dua petak. Tidak ada batas jumlah langkah yang ditentukan dalam aturan saat ini.</p></article>
 </div>
</section>

<section class="page" id="notation">
 <div class="rules-grid">
  <article class="rule"><h3>Simbol notasi</h3><ul>
   <li>Prajurit: tanpa huruf</li><li>K = Raja</li><li>Q = Ratu</li><li>A = Archer</li><li>N = Knight</li><li>x = memakan bidak</li><li># = menang (Raja lawan dimakan)</li><li>+ = seri</li>
  </ul></article>
  <article class="rule"><h3>Contoh notasi</h3><div class="notation">Kxb10+</div><p>Raja memakan Prajurit di petak B10 dan permainan berakhir seri.</p><div class="notation">AxKa10#</div><p>Archer memakan Raja di petak A10 dan pemain menang.</p></article>
  <article class="rule"><h3>Koordinat papan</h3><p>Kolom menggunakan huruf A sampai F. Baris menggunakan angka 1 sampai 10. Contoh petak: A1, C5, F10.</p></article>
  <article class="rule"><h3>Tentang Chess6x10</h3><p>Chess6x10 adalah varian catur buatan Mugni. Lima jenis bidaknya memiliki pola gerakan yang berbeda dari catur standar.</p></article>
 </div>
</section>
<footer>CHESS6x10 BY MUGNI · 6×10 · 60 SQUARES · DESIGNED FOR STRATEGY</footer>
</main>
<div class="modal" id="promotion"><div class="modalbox"><h3>Promosi Prajurit</h3><p class="muted">Pilih bidak promosi:</p><div class="promos"><button class="action" data-promote="N">N · Knight</button><button class="action" data-promote="A">A · Archer</button></div></div></div>
<script>
const glyph={K:"♔",Q:"♕",A:"♗",N:"♜",P:"♟",k:"♚",q:"♛",a:"♝",n:"♜",p:"♟"};
const initial=[
 ..."anqkna", ..."pppppp",
 ...Array(36).fill("."),
 ..."PPPPPP", ..."ANQKNA"
];
let board=initial.slice(),turn="w",selected=-1,legal=[],history=[],log=[],gameOver=false,pending=null;
const files="ABCDEF";
const idx=(r,c)=>r*6+c, rc=i=>[Math.floor(i/6),i%6], coord=i=>files[rc(i)[1]]+(10-rc(i)[0]);
const side=p=>p==="."?null:(p===p.toUpperCase()?"w":"b");
const inside=(r,c)=>r>=0&&r<10&&c>=0&&c<6;
function rayMoves(from,dirs){let [r,c]=rc(from),out=[];for(const [dr,dc] of dirs){let y=r+dr,x=c+dc;while(inside(y,x)){let t=idx(y,x);if(side(board[t])===turn)break;out.push(t);if(board[t]!==".")break;y+=dr;x+=dc;}}return out;}
const queenDirs=[[-1,0],[1,0],[0,-1],[0,1],[-1,-1],[-1,1],[1,-1],[1,1]];
const rookDirs=[[-1,0],[1,0],[0,-1],[0,1]];
const knightJumps=[[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]];
function getMoves(from){const p=board[from],kind=p.toUpperCase(),[r,c]=rc(from),out=[];if(side(p)!==turn)return out;
 if(kind==="P"){let dr=turn==="w"?-1:1,fr=r+dr;if(inside(fr,c)&&board[idx(fr,c)]===".")out.push(idx(fr,c));for(const dc of [-1,1]){let y=r+dr,x=c+dc;if(inside(y,x)&&side(board[idx(y,x)])=== (turn==="w"?"b":"w"))out.push(idx(y,x));}}
 if(kind==="K"){for(const [dr,dc] of queenDirs){let y=r+dr,x=c+dc;if(inside(y,x)&&side(board[idx(y,x)])!==turn)out.push(idx(y,x));}}
 if(kind==="A")out.push(...rayMoves(from,queenDirs));
 if(kind==="N")out.push(...rayMoves(from,rookDirs));
 if(kind==="Q"){out.push(...rayMoves(from,queenDirs));for(const [dr,dc] of knightJumps){let y=r+dr,x=c+dc;if(inside(y,x)&&side(board[idx(y,x)])!==turn)out.push(idx(y,x));}}
 return [...new Set(out)];
}
function render(){const el=document.getElementById("board");el.innerHTML="";for(let i=0;i<60;i++){let [r,c]=rc(i),b=document.createElement("button");b.className="square "+((r+c)%2===0?"light":"dark");b.setAttribute("aria-label",coord(i)+" "+(board[i]==="."?"kosong":board[i]));if(i===selected)b.classList.add("selected");if(legal.includes(i))b.classList.add(board[i]==="."?"target":"capture");let co=document.createElement("span");co.className="coord";co.textContent=(c===0?10-r:"")+(r===9?files[c]:"");b.append(co);if(board[i]!=="."){let sp=document.createElement("span");sp.className="glyph "+(side(board[i])==="w"?"white":"black");sp.textContent=glyph[board[i]];b.append(sp);}b.onclick=()=>clickSquare(i);el.append(b);}
 document.getElementById("status").textContent=gameOver?"Permainan selesai":`Giliran ${turn==="w"?"Putih":"Hitam"}`;
 document.getElementById("hint").textContent=gameOver?"Raja lawan telah dimakan. Tekan Mulai ulang untuk bermain lagi.":selected>=0?`Bidak ${coord(selected)} dipilih. Pilih petak tujuan yang ditandai.`:"Pilih salah satu bidak untuk melihat langkah yang tersedia.";
 document.getElementById("log").textContent=log.length?log.join("\n"):"Belum ada langkah.";
 document.getElementById("undo").disabled=!history.length;
}
function clickSquare(i){if(gameOver||pending)return;if(selected>=0&&legal.includes(i)){movePiece(selected,i);return;}if(side(board[i])===turn){selected=i;legal=getMoves(i);}else{selected=-1;legal=[];}render();}
function movePiece(from,to,promote=null){history.push({board:board.slice(),turn,log:log.slice(),gameOver});const piece=board[from],captured=board[to],capture=captured!==".";board[to]=piece;board[from]=".";let notation=(piece.toUpperCase()==="P"?"":piece.toUpperCase())+(capture?"x":"")+coord(to);if(captured.toUpperCase()==="K"){notation+="#";gameOver=true;}
 let [r]=rc(to);if(piece.toUpperCase()==="P"&&((turn==="w"&&r===0)||(turn==="b"&&r===9))){pending={to,notation};document.getElementById("promotion").classList.add("show");selected=-1;legal=[];render();return;}
 finishMove(notation,promote);
}
function finishMove(notation,promote){if(promote)board[pending.to]=turn==="w"?promote:promote.toLowerCase();log.push(`${log.length+1}. ${notation}${promote?"="+promote:""}`);turn=turn==="w"?"b":"w";selected=-1;legal=[];pending=null;let kings=board.filter(p=>p==="K"||p==="k").length;if(kings===2){let nonKings=board.filter(p=>p!=="."&&p.toUpperCase()!=="K").length;if(nonKings===0){gameOver=true;log.push("Hasil: + (seri)");}}render();}
document.querySelectorAll("[data-promote]").forEach(btn=>btn.onclick=()=>{let p=btn.dataset.promote;document.getElementById("promotion").classList.remove("show");let n=pending.notation;finishMove(n,p);});
document.getElementById("undo").onclick=()=>{if(!history.length)return;let h=history.pop();board=h.board;turn=h.turn;log=h.log;gameOver=h.gameOver;selected=-1;legal=[];pending=null;document.getElementById("promotion").classList.remove("show");render();};
document.getElementById("reset").onclick=()=>{board=initial.slice();turn="w";selected=-1;legal=[];history=[];log=[];gameOver=false;pending=null;document.getElementById("promotion").classList.remove("show");render();};
document.querySelectorAll(".tab").forEach(t=>t.onclick=()=>{document.querySelectorAll(".tab").forEach(x=>x.classList.toggle("active",x===t));document.querySelectorAll(".page").forEach(x=>x.classList.toggle("active",x.id===t.dataset.page));});
render();
</script>
</body>
</html>
