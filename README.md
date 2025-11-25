<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>R•Z JOKI — 6 JAM CUMA 5K!</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@900&family=Exo+2:wght@700&family=Bebas+Neue&display=swap');
*{margin:0;padding:0;box-sizing:border-box;}
body{background:#000;color:#0f0;font-family:'Exo 2',sans-serif;overflow-x:hidden;}
#loader{position:fixed;top:0;left:0;width:100%;height:100%;background:#000;z-index:9999;display:flex;align-items:center;justify-content:center;flex-direction:column;transition:opacity 1s;}
.glitch{font-family:'Orbitron';font-size:5.5rem;color:#0f0;text-shadow:0 0 30px #0f0;animation:glitch 2s infinite;}
.glitch::before,.glitch::after{content:"R•Z";position:absolute;top:0;left:0;width:100%;height:100%;}
.glitch::before{animation:glitch1 0.4s infinite;left:4px;text-shadow:-4px 0 #f00;}
.glitch::after{animation:glitch2 0.5s infinite;left:-4px;text-shadow:4px 0 #00f;}
@keyframes glitch{0%,100%{text-shadow:0 0 30px #0f0}50%{text-shadow:0 0 70px #0f0}}
@keyframes glitch1{0%,100%{clip:rect(20px,9999px,80px,0)}25%{clip:rect(80px,9999px,140px,0)}}
@keyframes glitch2{0%,100%{clip:rect(60px,9999px,120px,0)}30%{clip:rect(120px,9999px,40px,0)}}
@keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.05)}}
@keyframes fill{0%{width:0}100%{width:100%}}
nav{background:rgba(0,0,0,0.95);padding:15px 0;position:fixed;top:0;width:100%;z-index:998;border-bottom:5px solid #0f0;box-shadow:0 0 40px #0f0;display:none;}
.nav-logo{font-family:'Bebas Neue';font-size:2.7rem;background:linear-gradient(45deg,#0f0,#0ff,#ff0);-webkit-background-clip:text;color:transparent;}
.nav-menu button{background:#0f0;color:#000;padding:10px 20px;margin:5px;border-radius:12px;font-size:1rem;font-weight:900;cursor:pointer;}
.container{max-width:1100px;margin:100px auto 100px;padding:15px;display:none;}
h1{font-family:'Bebas Neue';font-size:3rem;text-align:center;margin:30px 0;background:linear-gradient(45deg,#0ff,#ff0);-webkit-background-clip:text;color:transparent;}
.card{background:#001100;padding:25px;border-radius:18px;border:3px solid #0f0;margin:25px 0;box-shadow:0 0 40px #0f0;}
.card h2{font-family:'Orbitron';font-size:1.8rem;color:#0ff;text-align:center;margin-bottom:18px;}
.price-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:15px;}
.price-item{background:#001a00;padding:18px;border-radius:15px;border:2px dashed #0ff;text-align:center;cursor:pointer;transition:0.3s;}
.price-item:hover{background:#0f0;color:#000;transform:scale(1.08);}
.price-item strong{font-size:1.1rem;color:#ff0;display:block;margin-bottom:5px;}
.price-item .harga{font-size:1.5rem;font-weight:900;color:#0ff;}
.form{background:#001a00;padding:35px;border-radius:25px;border:4px solid #0f0;box-shadow:0 0 50px #0f0;}
input{width:100%;padding:16px;margin:12px 0;border-radius:12px;background:#000;border:2px solid #0f0;color:#0f0;font-size:1rem;}
input#promo{border:2px dashed #ff0;background:#001100;color:#ff0;font-weight:bold;}
button.kirim{width:100%;padding:18px;background:#0f0;color:#000;font-size:1.5rem;border:none;border-radius:15px;cursor:pointer;font-weight:900;}
.promo-info{background:#001100;padding:20px;border-radius:15px;border:3px dashed #ff0;margin:20px 0;text-align:center;color:#ff0;font-size:1.2rem;}
.noted{background:#000;padding:25px;border-radius:18px;border:5px solid #f00;text-align:center;margin:40px 0;}
.noted p{font-size:1.5rem;color:#f00;line-height:2;}
.tab{display:none;}
.tab.active{display:block;}
.float-btn{position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#0f0;color:#000;padding:16px 50px;border-radius:50px;font-size:1.4rem;font-weight:900;box-shadow:0 0 50px #0f0;cursor:pointer;animation:pulse 1.5s infinite;z-index:999;}
</style>
</head>
<body>

<div id="loader">
  <div class="glitch">R•Z</div>
  <div style="font-size:1.8rem;margin-top:20px;">6 JAM CUMA 5K!</div>
  <div style="width:70%;height:8px;background:#111;border:3px solid #0f0;border-radius:50px;margin:40px 0;overflow:hidden;">
    <div style="height:100%;background:linear-gradient(90deg,#0f0,#0ff);animation:fill 3.5s forwards;"></div>
  </div>
</div>

<nav id="nav">
  <div class="nav-logo">R•Z JOKI</div>
  <div class="nav-menu">
    <button onclick="show('order')">ORDER</button>
    <button onclick="show('harga')">HARGA</button>
    <button onclick="show('antrian')">ANTRIAN</button>
  </div>
</nav>

<div class="container" id="main">

  <div id="order" class="tab active">
    <h1>ORDER R•Z JOKI</h1>
    <div class="promo-info">
      AFK 6 JAM CUMA Rp5.000!!<br>KODE R•001 SAMPAI R•700 = DISKON 5-14%
    </div>
    <div class="form">
      <input type="text" id="client" placeholder="Nama Kamu">
      <input type="text" id="username" placeholder="Username Roblox">
      <input type="text" id="password" placeholder="Password / Cookie">
      <input type="text" id="paket" placeholder="Paket (klik harga dulu)" readonly style="background:#002200;color:#0f0;">
      <input type="text" id="promo" placeholder="KODE R•Z (contoh: R•123)">
      <button class="kirim" onclick="kirimOrder()">KIRIM ORDER</button>
    </div>
  </div>

  <div id="harga" class="tab">
    <h1>HARGA R•Z JOKI</h1>

    <div class="card"><h2>JOKI ROD</h2><div class="price-grid">
      <div class="price-item" onclick="pilih('Astral Rod - Rp15.000')"><strong>Astral</strong><div class="harga">Rp15k</div></div>
      <div class="price-item" onclick="pilih('Hazmat Rod - Rp20.000')"><strong>Hazmat</strong><div class="harga">Rp20k</div></div>
      <div class="price-item" onclick="pilih('Ares Rod - Rp30.000')"><strong>Ares</strong><div class="harga">Rp30k</div></div>
      <div class="price-item" onclick="pilih('Angler Rod - Rp45.000')"><strong>Angler</strong><div class="harga">Rp45k</div></div>
    </div></div>

    <div class="card"><h2>JOKI BOBBER</h2><div class="price-grid">
      <div class="price-item" onclick="pilih('Corrupt Bobber - Rp15.000')"><strong>Corrupt</strong><div class="harga">Rp15k</div></div>
      <div class="price-item" onclick="pilih('Aether Bobber - Rp30.000')"><strong>Aether</strong><div class="harga">Rp30k</div></div>
      <div class="price-item" onclick="pilih('Singularity Bobber - Rp45.000')"><strong>Singularity</strong><div class="harga">Rp45k</div></div>
    </div></div>

    <div class="card"><h2>JOKI COIN</h2><div class="price-grid">
      <div class="price-item" onclick="pilih('1M Coin - Rp15.000')"><strong>1M</strong><div class="harga">Rp15k</div></div>
      <div class="price-item" onclick="pilih('2M Coin - Rp25.000')"><strong>2M</strong><div class="harga">Rp25k</div></div>
      <div class="price-item" onclick="pilih('3M Coin - Rp35.000')"><strong>3M</strong><div class="harga">Rp35k</div></div>
    </div></div>

    <!-- YANG BARU: 6 JAM CUMA 5K! -->
    <div class="card" style="border:6px solid #ff0;box-shadow:0 0 100px #ff0;">
      <h2 style="color:#ff0;">AFK 6 JAM CUMA Rp5.000!!</h2>
      <div class="price-grid">
        <div class="price-item" onclick="pilih('AFK 6 Jam - Rp5.000')"><strong>6 Jam</strong><div class="harga">Rp5k</div></div>
        <div class="price-item" onclick="pilih('AFK 12 Jam - Rp9.000')"><strong>12 Jam</strong><div class="harga">Rp9k</div></div>
        <div class="price-item" onclick="pilih('AFK 24 Jam - Rp17.000')"><strong>24 Jam</strong><div class="harga">Rp17k</div></div>
        <div class="price-item" onclick="pilih('AFK 48 Jam - Rp32.000')"><strong>48 Jam</strong><div class="harga">Rp32k</div></div>
      </div>
    </div>

    <div class="noted">
      <p>Bebas Req Pulau • Anti Buka Tas • Aman 100%</p>
      <p style="color:#0ff;">Payment: QRIS & GOPAY</p>
    </div>
  </div>

  <div id="antrian" class="tab">
    <h1>ANTRIAN R•Z LIVE</h1>
    <table style="width:100%;border-collapse:collapse;color:#0f0;font-size:1.1rem;">
      <thead><tr style="background:#0f0;color:#000;"><th>No</th><th>Client</th><th>Paket</th></tr></thead>
      <tbody id="list-antrian"></tbody>
    </table>
  </div>

</div>

<div class="float-btn" onclick="show('order')">ORDER 6 JAM Rp5K</div>

<script>
// 700 KODE + PENYEMANGAT + SEMUA FIX
const promoDatabase = {};
for(let i=1; i<=700; i++){
  const kode = "R•" + String(i).padStart(3,'0');
  let diskon = 5 + (i % 10);
  if(diskon > 14) diskon = 14;
  promoDatabase[kode] = "Diskon " + diskon + "%";
}
promoDatabase["R•777"] = "Diskon 14%";
promoDatabase["R•999"] = "Diskon 14%";
promoDatabase["R•GACOR"] = "Diskon 14%";

let usedCodes = JSON.parse(localStorage.getItem('rz_promo_used') || '{}');
let antrian = JSON.parse(localStorage.getItem('rz_antrian') || '[]');
const NOMOR = "6285245644564";

const penyemangat = [
  "MANTAP BRO! 6 jam langsung kami gaspol!",
  "KEREN! Akun kamu bakal gacor abis!",
  "GILA! Slot VIP langsung masuk bro!",
  "LEGEND! Prioritas nomor 1 hari ini!",
  "SULTAN DETECTED! Siap naik level cepet!"
];

function pilih(t){document.getElementById('paket').value=t;show('order');document.getElementById('client').focus();}
function show(p){document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));document.getElementById(p).classList.add('active');}

function kirimOrder(){
  const c = document.getElementById('client').value.trim();
  const u = document.getElementById('username').value.trim();
  const p = document.getElementById('password').value.trim();
  const pk = document.getElementById('paket').value.trim();
  const code = document.getElementById('promo').value.trim().toUpperCase();

  if(!c||!u||!p||!pk) return alert('Isi semua dulu bro!');

  let promoText = "";
  if(code && promoDatabase[code] && !usedCodes[code]){
    promoText = "%0AKODE R•Z: " + code + " → " + promoDatabase[code] + " (VALID!)";
    usedCodes[code] = true;
    localStorage.setItem('rz_promo_used', JSON.stringify(usedCodes));
  } else if(code && usedCodes[code]){
    promoText = "%0AKODE R•Z: " + code + " → SUDAH DIPAKAI";
  } else if(code){
    promoText = "%0AKODE R•Z: " + code + " → TIDAK VALID";
  }

  const semangat = penyemangat[Math.floor(Math.random()*penyemangat.length)];

  antrian.unshift({client:c,paket:pk});
  localStorage.setItem('rz_antrian', JSON.stringify(antrian));

  const pesan = "*ORDER R•Z JOKI*%0A" +
                "Nama: " + c + "%0A" +
                "Username: " + u + "%0A" +
                "Password: " + p + "%0A" +
                "Paket: " + pk + promoText + "%0A%0A" + semangat;

  window.open('https://wa.me/'+NOMOR+'?text='+pesan,'_blank');
  alert('Order terkirim bro!');
  document.querySelectorAll('input').forEach(i=>i.value='');
  renderAntrian();
}

function renderAntrian(){
  const t = document.getElementById('list-antrian');
  t.innerHTML = '';
  antrian.slice(0,30).forEach((o,i)=> t.innerHTML += `<tr><td>\( {i+1}</td><td> \){o.client}</td><td>${o.paket}</td></tr>`);
}

setTimeout(()=>{document.getElementById('loader').style.opacity='0';setTimeout(()=>{document.getElementById('loader').style.display='none';document.getElementById('nav').style.display='block';document.getElementById('main').style.display='block';renderAntrian();},1000);},3500);
renderAntrian();
</script>
</body>
</html>
