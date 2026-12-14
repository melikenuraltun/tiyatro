# tiyatro
tiyatro sitesi
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tirat Sahnesi | Tiyatro Dünyası</title>
<style>
:root {
 --bordo:#741c32;
 --altin:#bd8140;
 --krem:#fff8f1;
 --pembe:#f8e8e2;
 --yazi:#401b25;
 --soluk:#806b68;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--krem);color:var(--yazi);font-family:Georgia,serif}
a{text-decoration:none;color:inherit}
header{background:#fffaf5;position:sticky;top:0;z-index:10;border-bottom:1px solid #ecd5cb}
nav{max-width:1200px;margin:auto;padding:15px 22px;display:flex;justify-content:space-between;align-items:center;gap:20px;flex-wrap:wrap}
.logo{display:flex;align-items:center;gap:12px;color:var(--bordo)}
.logo span{font-size:40px}
.logo strong{font-size:25px;letter-spacing:2px}
.logo small{display:block;font-size:13px;font-style:italic;color:var(--soluk)}
.links{display:flex;gap:20px;flex-wrap:wrap;font-size:15px}
.links a:hover{color:var(--altin)}
.hero{min-height:430px;background:linear-gradient(90deg,#fff2e9 5%,#fff0e6d9 48%,#32101955),url('https://images.unsplash.com/photo-1503095396549-807759245b35?auto=format&fit=crop&w=1800&q=85') center/cover;display:flex;align-items:center}
.hero-content{max-width:1200px;width:100%;margin:auto;padding:65px 25px}
.hero h1{font-size:clamp(45px,7vw,82px);line-height:1;color:var(--bordo);margin:12px 0}
.hero h2{font-size:25px;font-weight:normal;font-style:italic}
.hero p{max-width:520px;font-size:18px}
.eyebrow{color:var(--altin);letter-spacing:3px;text-transform:uppercase;font: bold 12px Arial}
.btn{display:inline-block;background:var(--bordo);color:white;padding:12px 23px;border-radius:30px;border:0;cursor:pointer;font-size:15px;margin-top:12px}
.btn:hover{background:#982d47}
.container{max-width:1200px;margin:auto;padding:35px 22px}
.quick{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}
.quick a{background:#fff0e9;border:1px solid #ecd5cb;border-radius:17px;padding:18px;text-align:center;color:var(--bordo)}
.quick span{font-size:32px;display:block}
.quick b{display:block;margin-top:7px}
h2.heading{font-size:34px;color:var(--bordo);font-weight:normal;margin:5px 0 12px}
.muted{color:var(--soluk)}
.featured{display:grid;grid-template-columns:1.6fr 1fr;gap:20px}
.panel{background:#fff5ef;padding:20px;border:1px solid #ecd5cb;border-radius:20px}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}
.photo-card{height:260px;position:relative;border-radius:15px;overflow:hidden;color:white;background:#321019}
.photo-card img{width:100%;height:100%;object-fit:cover;position:absolute}
.photo-card:after{content:"";position:absolute;inset:0;background:linear-gradient(transparent,#160c0deF)}
.photo-card .info{position:absolute;bottom:15px;left:18px;z-index:2}
.photo-card h3{font-size:27px;margin:0}
.photo-card button{background:white;color:var(--bordo);border:0;border-radius:20px;padding:9px 16px;cursor:pointer}
.program-img{width:100%;height:170px;object-fit:cover;border-radius:12px}
.search{display:flex;gap:10px;flex-wrap:wrap;margin:20px 0}
.search input{flex:1;min-width:200px;padding:13px;border:1px solid #ecd5cb;border-radius:10px;font-size:16px}
.filters{display:flex;gap:8px;flex-wrap:wrap}
.filter{border:1px solid #ecd5cb;background:white;color:var(--bordo);border-radius:20px;padding:10px 16px;cursor:pointer}
.filter.active{background:var(--bordo);color:white}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.card{background:white;border:1px solid #ecd5cb;border-radius:16px;padding:20px;box-shadow:0 8px 24px #5b273010}
.card h3{font-size:23px;color:var(--bordo);font-weight:normal;margin:12px 0 5px}
.card p{color:var(--soluk);font-size:14px}
.tag{font: bold 11px Arial;color:var(--altin);text-transform:uppercase;letter-spacing:1px}
.card-top{display:flex;justify-content:space-between;align-items:center}
.heart{border:0;background:#fff0ed;color:var(--bordo);border-radius:50%;width:38px;height:38px;font-size:22px;cursor:pointer}
.heart.saved{background:var(--bordo);color:white}
.read{background:none;border:0;color:var(--bordo);font-weight:bold;cursor:pointer;padding:8px 0}
.empty{grid-column:1/-1;text-align:center;padding:25px;border:1px dashed #d9b9ac;color:var(--soluk)}
.theatre{background:linear-gradient(120deg,#f8e6df,#fff5ed);border-block:1px solid #ecd5cb}
.theatre-inner{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:center}
.theatre img{width:100%;height:280px;object-fit:cover;border-radius:17px}
.theatre-links{display:flex;gap:10px;flex-wrap:wrap}
footer{background:#421b28;color:white;text-align:center;padding:30px 15px}
.modal{display:none;position:fixed;inset:0;background:#1d0d13dd;z-index:30;padding:20px;overflow:auto;align-items:center;justify-content:center}
.modal.show{display:flex}
.modal-box{background:#fffaf5;border-radius:18px;padding:30px;max-width:720px;width:100%;position:relative}
.modal-box h2{color:var(--bordo);font-weight:normal}
.modal-box .script{white-space:pre-line;line-height:1.9;color:#51363a}
.close{position:absolute;right:15px;top:10px;border:0;background:none;font-size:30px;color:var(--bordo);cursor:pointer}
@media(max-width:850px){
.quick{grid-template-columns:repeat(2,1fr)}
.featured,.theatre-inner{grid-template-columns:1fr}
.grid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:550px){
nav{justify-content:center}
.links{justify-content:center;gap:12px;font-size:13px}
.grid,.cards{grid-template-columns:1fr}
.hero{min-height:400px}
.hero-content{padding:45px 20px}
.quick{gap:8px}
.container{padding:28px 15px}
}
</style>
</head>
<body>

<header>
<nav>
<a href="#anasayfa" class="logo">
<span>🎭</span>
<div><strong>TİRAT SAHNESİ</strong><small>Sahne seninle başlar...</small></div>
</a>
<div class="links">
<a href="#anasayfa">⌂ Ana Sayfa</a>
<a href="#tiratlar">🎭 Tiratlar</a>
<a href="#favoriler">★ Favorilerim</a>
<a href="#tiyatro">İstanbul Devlet Tiyatroları</a>
</div>
</nav>
</header>

<main id="anasayfa">

<section class="hero">
<div class="hero-content">
<div class="eyebrow">Oyuncunun dijital kütüphanesi</div>
<h1>TİRAT<br>SAHNESİ</h1>
<h2>Tiyatroya gönül verenler için...</h2>
<p>Özel tiratlar, tiyatro metinleri ve İstanbul Devlet Tiyatroları bilgileriyle sahnenin büyüsünü keşfet!</p>
<a class="btn" href="#tiratlar">Tiratları keşfet →</a>
</div>
</section>

<div class="container">
<div class="quick">
<a href="#kadin"><span>👩🏻</span><b>Kadın Tiratları</b><small>Lysistrata ve daha fazlası</small></a>
<a href="#erkek"><span>👨🏻</span><b>Erkek Tiratları</b><small>Hamlet ve daha fazlası</small></a>
<a href="#tiyatro"><span>🏛️</span><b>Devlet Tiyatroları</b><small>Oyunlar ve biletler</small></a>
<a href="#favoriler"><span>⭐</span><b>Favorilerim</b><small>Kaydettiğin tiratlar</small></a>
</div>
</div>

<section class="container">
<div class="featured">
<div class="panel">
<div class="eyebrow">Sahnenin yıldızları</div>
<h2 class="heading">Öne Çıkan Tiratlar</h2>
<div class="cards">
<div class="photo-card">
<img src="https://images.unsplash.com/photo-1531058020387-3be344556be6?auto=format&fit=crop&w=700&q=80" alt="Tiyatro sahnesi">
<div class="info"><h3>Lysistrata</h3><p>Kadın tiradı</p><button onclick="openTirat('lysistrata')">Detayları gör →</button></div>
</div>
<div class="photo-card">
<img src="https://images.unsplash.com/photo-1507676184212-d03ab07a01bf?auto=format&fit=crop&w=700&q=80" alt="Tiyatro oyuncusu">
<div class="info"><h3>Hamlet</h3><p>Erkek tiradı</p><button onclick="openTirat('hamlet')">Detayları gör →</button></div>
</div>
</div>
</div>
<div class="panel">
<div class="eyebrow">Perde hiç kapanmasın</div>
<h2 class="heading">İstanbul Devlet Tiyatroları</h2>
<img class="program-img" src="https://images.unsplash.com/photo-1503095396549-807759245b35?auto=format&fit=crop&w=800&q=80" alt="Tiyatro salonu">
<p class="muted">Güncel oyunları, temsil tarihlerini ve biletleri keşfet.</p>
<a class="btn" href="https://www.devtiyatro.gov.tr/genel-program" target="_blank">Programı gör →</a>
<a class="btn" href="https://biletinial.com/" target="_blank">Bilet al →</a>
</div>
</div>
</section>

<section class="container" id="tiratlar">
<div class="eyebrow">Metin arşivi</div>
<h2 class="heading">Tirat Kütüphanesi</h2>
<p class="muted">İstediğin tiradı bul, metni oku ve favorilerine ekle.</p>
<div class="search">
<input id="search" type="search" placeholder="Tirat veya oyun adı ara...">
<div class="filters">
<button class="filter active" data-filter="all">Tümü</button>
<button class="filter" data-filter="female">Kadın</button>
<button class="filter" data-filter="male">Erkek</button>
</div>
</div>
<div class="grid" id="allGrid"></div>
</section>

<section class="container" id="kadin">
<div class="eyebrow">Kadın oyuncular için</div>
<h2 class="heading">Kadın Tiratları</h2>
<div class="grid" id="femaleGrid"></div>
</section>

<section class="container" id="erkek">
<div class="eyebrow">Erkek oyuncular için</div>
<h2 class="heading">Erkek Tiratları</h2>
<div class="grid" id="maleGrid"></div>
</section>

<section class="container" id="favoriler">
<div class="eyebrow">Kişisel koleksiyonun</div>
<h2 class="heading">Favorilerim ⭐</h2>
<p class="muted">Kaydettiğin tiratlar burada görünecek.</p>
<div class="grid" id="favoriteGrid"></div>
</section>

<section class="theatre" id="tiyatro">
<div class="container theatre-inner">
<div>
<div class="eyebrow">Tiyatro takvimi</div>
<h2 class="heading">İstanbul'da tiyatro zamanı!</h2>
<p class="muted">İstanbul Devlet Tiyatroları'nın güncel oyun programını ve temsil tarihlerini resmî sayfadan takip edebilirsin. Tarihler değişebileceğinden bilet almadan önce güncel programı kontrol et.</p>
<div class="theatre-links">
<a class="btn" href="https://www.devtiyatro.gov.tr/genel-program" target="_blank">Oyun programı →</a>
<a class="btn" href="https://www.devtiyatro.gov.tr/" target="_blank">Resmî site →</a>
<a class="btn" href="https://biletinial.com/" target="_blank">Biletinial →</a>
</div>
</div>
<img src="https://images.unsplash.com/photo-1507676184212-d03ab07a01bf?auto=format&fit=crop&w=1000&q=85" alt="Tiyatro binası ve sahnesi">
</div>
</section>

</main>

<footer>
<h2>🎭 TİRAT SAHNESİ</h2>
<p>Sahne seninle başlar...</p>
<small>Bağımsız tiyatro çalışma arşivi. Resmî Devlet Tiyatroları sitesi değildir.</small>
</footer>

<div class="modal" id="modal">
<div class="modal-box">
<button class="close" onclick="closeModal()">×</button>
<div class="eyebrow" id="modalTag"></div>
<h2 id="modalTitle"></h2>
<p class="muted" id="modalInfo"></p>
<div class="script" id="modalScript"></div>
<button class="btn" id="modalFav" onclick="toggleCurrent()">☆ Favorilere ekle</button>
<button class="btn" onclick="window.print()">Yazdır</button>
</div>
</div>

<script>
const tiratlar=[
{
id:"lysistrata",title:"Lysistrata",gender:"female",
type:"Kadın · Komedi",play:"Lysistrata · Aristophanes",
desc:"Savaşa karşı birleşen kadınların kararlı sesi.",
text:`Yeter artık! Kaç yıldır aynı sözleri duyuyoruz: zafer, şeref, toprak, güç... Peki bütün bunların sonunda geriye ne kalıyor? Boş evler, yarım kalmış hayatlar ve kapı önünde bekleyen insanlar.

Bize hep susmamız söylendi. Beklememiz, kabullenmemiz, kararları başkalarına bırakmamız... Ama bugün burada susmayacağız. Çünkü savaşın bedelini yalnızca meydanda kılıç tutanlar ödemez. Biz de ödüyoruz. Çocuklarımız ödüyor, evlerimiz ödüyor, geleceğimiz ödüyor.

Ben artık korkunun bizi yönetmesine izin vermeyeceğim. Bir araya gelirsek sesimiz duyulur. Birlik olursak bu düzeni değiştirebiliriz. Barış istemek zayıflık değildir. Asıl cesaret, yıkmayı değil yaşatmayı seçmektir.

Şimdi söyleyin: Daha kaç hayat kaybolsun diye bekleyeceğiz?`
},
{
id:"hamlet",title:"Hamlet – Olmak ya da olmamak",gender:"male",
type:"Erkek · Trajedi",play:"Hamlet · William Shakespeare",
desc:"Kararsızlık, varoluş ve korkuyla yüzleşme.",
text:`Olmak... ya da olmamak. İşte bütün mesele bu. İnsan, kaderin önüne koyduğu acılara sessizce katlanmalı mı, yoksa karşısına dikilip onları değiştirmeye mi çalışmalı?

Zihnimde binlerce düşünce dönüyor. Bir adım atsam her şey değişebilir; ama ya o adım beni bilmediğim bir karanlığa götürürse? İnsan bilinmeyenden korkar. Bizi olduğumuz yerde tutan da çoğu zaman budur: Acı değil yalnızca, acının ötesinde ne olduğunu bilememek.

Düşünceler büyür, cesaret küçülür. Yapmam gerekeni biliyor gibiyim, ama bilmek yetmiyor. Çünkü insan bazen kendi zihninin içinde kaybolur.

Ve şimdi kendime soruyorum: Yaşamak, yalnızca nefes almak mıdır? Yoksa insanın kendi gerçeğiyle yüzleşmeye cesaret etmesi mi?`
},
{
id:"medea",title:"Medea – İhanetin ardından",gender:"female",
type:"Kadın · Trajedi",play:"Medea · Euripides",
desc:"Öfke, kırgınlık ve gurur üzerine.",
text:`Bana unut demeyin. İnsan kalbinin ortasına saplanan bir ihaneti nasıl unutur? Birlikte kurduğumuz hayalleri, verdiğim emekleri, inandığım sözleri nasıl yok sayarım?

Beni güçlü olduğum için alkışladılar; şimdi acı çektiğim için susmamı bekliyorlar. Hayır. Benim sesim de var, öfkem de. Beni yaralayanların karşısında başımı eğmeyeceğim.

Şimdi önümde yalnızca kendimle yüzleşmek var. Ve bu kez kimsenin benim yerime karar vermesine izin vermeyeceğim.`
},
{
id:"antigone",title:"Antigone – Vicdanın sesi",gender:"female",
type:"Kadın · Klasik trajedi",play:"Antigone · Sophokles",
desc:"İnanç ve otorite arasında kalan bir karakter.",
text:`Benden korkmamı istiyorsun. Bir emrin, vicdanımdan daha güçlü olduğuna inanmamı... Ama insanın içindeki doğru duygusu susturulabilir mi?

Ben yasaları inkâr etmiyorum. Yalnızca her yazılı kuralın adalet olmadığını söylüyorum. Bir insanın son görevini yerine getirmek suçsa, o suçu kabul ediyorum.

Beni cezalandırabilirsin. Sesimi susturabilirsin. Ama yaptığım şeyin nedenini benden alamazsın.`
},
{
id:"prospero",title:"Prospero – Affetmek",gender:"male",
type:"Erkek · Klasik",play:"Fırtına · William Shakespeare",
desc:"Güç, kayıp ve bağışlama üzerine.",
text:`Yıllarca öfkemi bir zırh gibi taşıdım. Her hatırayı yeniden düşündüm, her ihaneti yeniden yaşadım. Gücüm vardı; istersem herkesi cezalandırabilirdim.

Ama şimdi anlıyorum: İnsanı özgürleştiren şey intikam değil. Birini cezalandırmak geçmişi değiştirmiyor. Yalnızca bizi o geçmişe bağlı tutuyor.

Ben artık fırtınayı dindirmek istiyorum. Çünkü gerçek güç, her şeyi kontrol etmek değil; bırakmayı da bilmektir.`
},
{
id:"donkisot",title:"Don Kişot – Hayalin peşinde",gender:"male",
type:"Erkek · Dram",play:"Don Kişot · Miguel de Cervantes",
desc:"Hayal ve gerçeklik çatışması.",
text:`Bana deli diyorlar. Çünkü onların göremediği şeyleri görüyorum. Onlar yel değirmeni görüyor; ben mücadele edilecek devler. Onlar sıradan bir yol görüyor; ben bir maceranın başlangıcını.

Belki dünya benim hayal ettiğim gibi değil. Belki adalet her zaman kazanmayacak. Ama insan hayal kurmayı bırakırsa geriye ne kalır?

Ben düşsem de yeniden kalkacağım. Çünkü yenilmek, inandığın şeyden vazgeçtiğin gün başlar.`
}
];

let favorites=JSON.parse(localStorage.getItem("tirat-fav")||"[]");
let current=null;
let filter="all";
const $=id=>document.getElementById(id);

function saved(id){return favorites.includes(id)}

function card(t){
return `<article class="card">
<div class="card-top">
<span class="tag">${t.type}</span>
<button class="heart ${saved(t.id)?"saved":""}" onclick="toggleFav('${t.id}')">${saved(t.id)?"★":"☆"}</button>
</div>
<h3>${t.title}</h3>
<p>${t.play}<br>${t.desc}</p>
<button class="read" onclick="openTirat('${t.id}')">Metni oku →</button>
</article>`;
}

function render(){
let q=$("search").value.toLocaleLowerCase("tr");
let list=tiratlar.filter(t=>
(filter==="all"||t.gender===filter)&&
(t.title+" "+t.play+" "+t.desc).toLocaleLowerCase("tr").includes(q)
);
$("allGrid").innerHTML=list.length?list.map(card).join(""):'<div class="empty">Aradığın tirat bulunamadı.</div>';
$("femaleGrid").innerHTML=tiratlar.filter(t=>t.gender==="female").map(card).join("");
$("maleGrid").innerHTML=tiratlar.filter(t=>t.gender==="male").map(card).join("");
let favs=tiratlar.filter(t=>saved(t.id));
$("favoriteGrid").innerHTML=favs.length?favs.map(card).join(""):'<div class="empty">Henüz favori tiradın yok. Bir tiradın yanındaki ☆ işaretine bas.</div>';
}

function toggleFav(id){
favorites=saved(id)?favorites.filter(x=>x!==id):[...favorites,id];
localStorage.setItem("tirat-fav",JSON.stringify(favorites));
render();
if(current===id)updateModalFav();
}

function openTirat(id){
let t=tiratlar.find(x=>x.id===id);
if(!t)return;
current=id;
$("modalTag").textContent=t.type;
$("modalTitle").textContent=t.title;
$("modalInfo").textContent=t.play+" · Çalışma metni";
$("modalScript").textContent=t.text;
updateModalFav();
$("modal").classList.add("show");
}

function updateModalFav(){
$("modalFav").textContent=saved(current)?"★ Favorilerden çıkar":"☆ Favorilere ekle";
}

function toggleCurrent(){if(current)toggleFav(current)}
function closeModal(){$("modal").classList.remove("show")}

$("search").addEventListener("input",render);

document.querySelectorAll(".filter").forEach(btn=>{
btn.addEventListener("click",()=>{
document.querySelectorAll(".filter").forEach(x=>x.classList.remove("active"));
btn.classList.add("active");
filter=btn.dataset.filter;
render();
});
});

$("modal").addEventListener("click",e=>{
if(e.target===$("modal"))closeModal();
});

document.addEventListener("keydown",e=>{
if(e.key==="Escape")closeModal();
});

render();
</script>
</body>
</html>

