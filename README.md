# petsier
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Petstier prototype</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--side:max(18px,calc((100% - 404px)/2));color-scheme:dark;--bg:#121110;--surface:#1D1B17;--ink:#F6F1E0;--muted:#A39D8A;--line:#33302A;--yellow:#FFC700;--on-yellow:#16140F;--ok:#5FD08B;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#121110;--surface:#1D1B17;--ink:#F6F1E0;--muted:#A39D8A;--line:#33302A;--ok:#5FD08B;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#121110;--surface:#1D1B17;--ink:#F6F1E0;--muted:#A39D8A;--line:#33302A;--ok:#5FD08B;color-scheme:dark}
html{background:#121110;scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Bricolage Grotesque',system-ui,-apple-system,Segoe UI,sans-serif;font-size:16px;line-height:1.45}
.app{min-height:100vh;padding-bottom:84px;position:relative}
header{background:var(--yellow);color:var(--on-yellow);padding:18px var(--side) 16px;border-bottom:3px solid #16140F}
.brand{display:flex;justify-content:space-between;align-items:center}
.logo{font-weight:800;font-size:30px;letter-spacing:-1px}
.tag{font-size:14px;margin:2px 0 12px;font-weight:600}
select,input{font:inherit;color:var(--ink);background:var(--surface);border:2px solid #16140F;border-radius:10px;padding:9px 12px;width:100%}
select{width:auto;max-width:150px;font-size:14px;padding:6px 10px;color:#16140F;background:#fff}
input::placeholder{color:var(--muted)}
.chips{display:flex;gap:8px;overflow-x:auto;padding:14px var(--side) 4px;scrollbar-width:none}
.chip{flex:none;border:2px solid var(--ink);background:transparent;color:var(--ink);border-radius:999px;padding:6px 14px;font:inherit;font-weight:600;font-size:14px;cursor:pointer}
.chip[aria-pressed="true"]{background:var(--ink);color:var(--bg)}
main{padding:12px var(--side)}
h2{font-size:20px;margin:6px 0 4px;font-weight:800}
.sub{color:var(--muted);font-size:14px;margin:0 0 12px}
.card{background:var(--surface);border:2px solid var(--ink);border-radius:14px;padding:14px;margin-bottom:12px}
.row{display:flex;justify-content:space-between;gap:10px;align-items:flex-start}
.name{font-weight:800;font-size:17px;margin:0}
.meta{color:var(--muted);font-size:13px;margin:2px 0 8px}
.stock{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:10px}
.stock span{background:var(--bg);border:1px solid var(--line);border-radius:6px;padding:2px 8px;font-size:12.5px}
.open{color:var(--ok);font-weight:600;font-size:13px}
.closed{color:var(--muted);font-size:13px}
.btn{font:inherit;font-weight:800;border:2px solid #16140F;background:var(--yellow);color:#16140F;border-radius:10px;padding:9px 16px;cursor:pointer}
.btn.ghost{background:transparent;color:var(--ink);border-color:var(--ink)}
.btn:active{transform:translateY(1px)}
.price{font-weight:800}
nav{position:fixed;bottom:0;left:0;right:0;background:var(--surface);border-top:3px solid var(--ink);display:flex;padding:8px max(8px,calc((100% - 404px)/2)) calc(8px + env(safe-area-inset-bottom,0px))}
nav button{flex:1;border:0;background:none;color:var(--muted);font:inherit;font-weight:600;font-size:14px;padding:10px 4px;border-radius:10px;cursor:pointer}
nav button[aria-current="page"]{background:var(--yellow);color:#16140F;font-weight:800}
.sheet-bg{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;z-index:20}
.sheet-bg.on{display:block}
.sheet{position:fixed;left:50%;bottom:0;transform:translateX(-50%);width:100%;max-width:440px;background:var(--bg);border:3px solid var(--ink);border-bottom:0;border-radius:20px 20px 0 0;padding:20px 18px calc(20px + env(safe-area-inset-bottom,0px));z-index:21}
.sheet h3{margin:0 0 2px;font-size:20px;font-weight:800}
.lbl{font-weight:600;font-size:14px;margin:14px 0 6px}
.slots{display:flex;flex-wrap:wrap;gap:8px}
.close{float:right;background:none;border:0;color:var(--ink);font:inherit;font-size:15px;font-weight:600;cursor:pointer}
.done{text-align:center;padding:10px 0}
.done b{display:block;font-size:22px;margin:6px 0}
.toast{position:fixed;left:50%;bottom:96px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:10px;font-weight:600;font-size:14px;z-index:30;opacity:0;pointer-events:none;transition:opacity .2s}
.toast.on{opacity:1}
.note{font-size:12.5px;color:var(--muted);text-align:center;margin:18px 0 0}
:focus-visible{outline:3px solid var(--ink);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<div class="app">
<header>
  <div class="brand"><span class="logo">Petsier</span>
    <select id="area" aria-label="Area"><option>All Hyderabad</option><option>Banjara Hills</option><option>Madhapur</option><option>Kondapur</option><option>Gachibowli</option><option>Kukatpally</option><option>Secunderabad</option></select></div>
  <p class="tag">Every pet, one trusted place.</p>
  <input id="q" type="search" placeholder="Search stores, food, fish, birds" aria-label="Search">
</header>
<div class="chips" id="chips"></div>
<main id="view"></main>
<p class="note">Prototype with sample data. Names and prices are made up.</p>
</div>
<nav id="nav"></nav>
<div class="sheet-bg" id="bg"><div class="sheet" id="sheet" role="dialog" aria-modal="true"></div></div>
<div class="toast" id="toast"></div>
<script>
var STORES=[
{n:"Paws & Tails Corner",a:"Banjara Hills",t:["Dogs","Cats"],s:["Royal Canin","Wet food","Toys"],o:1,p:"+91 98480 00001"},
{n:"Blue Fin Aquatics",a:"Madhapur",t:["Aquarium"],s:["Freshwater fish","Tanks","Filters","Plants"],o:1,p:"+91 98480 00002"},
{n:"Feather House",a:"Kukatpally",t:["Birds"],s:["Budgies","Cockatiels","Seed mixes","Cages"],o:0,p:"+91 98480 00003"},
{n:"The Exotic Den",a:"Gachibowli",t:["Exotics","Birds"],s:["Rabbit food","Hamster setups","Reptile heaters"],o:1,p:"+91 98480 00004"},
{n:"Whisker Works",a:"Kondapur",t:["Cats"],s:["Cat food","Litter","Scratchers"],o:1,p:"+91 98480 00005"},
{n:"Secunderabad Pet Mart",a:"Secunderabad",t:["Dogs","Cats","Birds"],s:["Dry food","Leashes","Bird feed"],o:1,p:"+91 98480 00006"},
{n:"Reef & Co.",a:"Banjara Hills",t:["Aquarium","Exotics"],s:["Marine fish","Corals","Aquascaping"],o:0,p:"+91 98480 00007"}];
var VETS=[
{n:"Dr. Anita Rao",d:"Small animals, dogs, cats",a:"Madhapur",f:600,m:"Clinic or home visit"},
{n:"Dr. Imran Qureshi",d:"Birds and exotics",a:"Kondapur",f:800,m:"Clinic or video call"},
{n:"Dr. Sandhya Reddy",d:"Dogs, vaccination",a:"Banjara Hills",f:500,m:"Home visit or video call"},
{n:"Dr. Kiran Varma",d:"Aquarium fish health",a:"Kukatpally",f:400,m:"Video call"}];
var GROOM=[
{n:"Bath and brush",d:"Dogs and cats, at home",f:799,a:"All areas"},
{n:"Full groom with haircut",d:"Dogs, at home",f:1499,a:"All areas"},
{n:"Nail trim and ear clean",d:"Dogs and cats, at home",f:399,a:"All areas"}];
var TYPES=["All","Dogs","Cats","Birds","Aquarium","Exotics"];
var st={tab:"find",type:"All"};
var $=function(i){return document.getElementById(i)};
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
function toast(m){var t=$("toast");t.textContent=m;t.classList.add("on");setTimeout(function(){t.classList.remove("on")},2200)}
function chips(){var c=$("chips");c.style.display=st.tab==="find"?"flex":"none";c.innerHTML=TYPES.map(function(t){return '<button class="chip" aria-pressed="'+(st.type===t)+'" data-t="'+t+'">'+t+'</button>'}).join("")}
function nav(){$("nav").innerHTML=[["find","Find"],["vets","Vets"],["groom","Grooming"]].map(function(x){return '<button data-tab="'+x[0]+'"'+(st.tab===x[0]?' aria-current="page"':'')+'>'+x[1]+'</button>'}).join("")}
function render(){
  var area=$("area").value,q=$("q").value.toLowerCase(),h="";
  if(st.tab==="find"){
    var L=STORES.filter(function(s){return(st.type==="All"||s.t.indexOf(st.type)>-1)&&(area==="All Hyderabad"||s.a===area)&&(!q||(s.n+s.s.join(" ")+s.t.join(" ")).toLowerCase().indexOf(q)>-1)});
    h='<h2>Stores near you</h2><p class="sub">'+L.length+' found. Tap Call to reach the shop directly.</p>';
    if(!L.length)h+='<div class="card"><p class="name">No stores match yet</p><p class="meta">Try another area or pet type. We’re adding stores every week.</p></div>';
    h+=L.map(function(s,i){return '<div class="card"><div class="row"><div><p class="name">'+esc(s.n)+'</p><p class="meta">'+s.a+' &#8226; '+s.t.join(", ")+'</p></div><span class="'+(s.o?'open':'closed')+'">'+(s.o?'Open now':'Closed')+'</span></div><div class="stock">'+s.s.slice(0,3).map(function(x){return '<span>'+esc(x)+'</span>'}).join("")+'</div><button class="btn" data-call="'+esc(s.n)+'|'+s.p+'">Call '+esc(s.n.split(" ")[0])+'</button></div>'}).join("");
  }else if(st.tab==="vets"){
    h='<h2>Book a vet</h2><p class="sub">Verified vets for dogs, cats, birds, fish and exotics.</p>'+VETS.filter(function(v){return area==="All Hyderabad"||v.a===area}).map(function(v,i){return '<div class="card"><div class="row"><div><p class="name">'+esc(v.n)+'</p><p class="meta">'+esc(v.d)+' &#8226; '+v.a+'</p></div><span class="price">&#8377;'+v.f+'</span></div><p class="meta">'+esc(v.m)+'</p><button class="btn" data-book="v|'+i+'">Book appointment</button></div>'}).join("");
  }else{
    h='<h2>Grooming at home</h2><p class="sub">A groomer comes to you. Pick a time that fits your workday.</p>'+GROOM.map(function(g,i){return '<div class="card"><div class="row"><div><p class="name">'+esc(g.n)+'</p><p class="meta">'+esc(g.d)+'</p></div><span class="price">&#8377;'+g.f+'</span></div><button class="btn" data-book="g|'+i+'">Book grooming</button></div>'}).join("");
  }
  $("view").innerHTML=h;chips();nav();
}
var pick={day:"Today",slot:"6:00 pm",pet:"Dog"};
function sheet(kind,i){
  var it=kind==="v"?VETS[i]:GROOM[i];pick={slot:"Today 6:00 pm",it:it};
  var slots=["Today 6:00 pm","Today 8:00 pm","Tomorrow 8:00 am","Tomorrow 6:00 pm"];
  function grp(arr,key){return '<div class="slots">'+arr.map(function(x){return '<button class="chip" data-k="'+key+'" aria-pressed="'+(pick[key]===x)+'">'+x+'</button>'}).join("")+'</div>'}
  $("sheet").innerHTML='<button class="close" data-close="1">Close</button><h3>'+esc(it.n)+'</h3><p class="meta">&#8377;'+it.f+' &#8226; pay after the visit</p><div class="card" style="margin:12px 0 0"><span class="price">&#8377;49 booking deposit</span><p class="meta" style="margin:2px 0 0">Deducted from your final bill after the visit. Kept as a cancellation fee if you cancel late or don’t show up.</p></div><div class="lbl">Pick a time</div>'+grp(slots,"slot")+'<p style="margin:18px 0 0"><button class="btn" style="width:100%" data-confirm="1">Pay &#8377;49 and confirm</button></p>';
  $("bg").classList.add("on");
}
function confirmed(){
  $("sheet").innerHTML='<div class="done"><span class="open">Booked</span><b>'+esc(pick.it.n)+'</b><p class="meta">'+pick.slot+'.<br>We’ll send a reminder on WhatsApp.<br>&#8377;49 deposit paid. It’s deducted from your bill after the visit.</p><button class="btn" data-close="1">Done</button></div>';
}
document.addEventListener("click",function(e){
  var b=e.target.closest("button");if(!b)return;
  if(b.dataset.t){st.type=b.dataset.t;render()}
  else if(b.dataset.tab){st.tab=b.dataset.tab;render();window.scrollTo(0,0)}
  else if(b.dataset.call){var p=b.dataset.call.split("|");toast("Calling "+p[0]+" on "+p[1])}
  else if(b.dataset.book){var p2=b.dataset.book.split("|");sheet(p2[0],+p2[1])}
  else if(b.dataset.k){pick[b.dataset.k]=b.textContent;[].forEach.call(b.parentNode.children,function(c){c.setAttribute("aria-pressed",c===b)})}
  else if(b.dataset.confirm){confirmed()}
  else if(b.dataset.close){$("bg").classList.remove("on")}
});
$("bg").addEventListener("click",function(e){if(e.target===$("bg"))$("bg").classList.remove("on")});
$("area").addEventListener("change",render);$("q").addEventListener("input",function(){st.tab="find";render()});
render();
</script>
</body>
</html>
