# Page template

The HTML page every knowledge graph is built from. You don't copy or edit this by hand: the build script reads the code block below, fills in the title, subtitle, note and search text, and puts the graph's JSON into the `kgdata` block.

What the page does: draws the graph with D3 7.9.0 from cdnjs.cloudflare.com, loads the Hanken Grotesk font from Google Fonts, and, only when it is published as a Claude artifact with the `sample` and `artifact` capabilities, asks Claude for new nodes (Expand) or answers (Ask Claude) and saves expanded nodes into the page itself. It sends nothing anywhere else.

````html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>__TITLE__</title>
<meta name="claude:search" content="__SEARCH__">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:wght@300;400;500;600&display=swap">
<style>
:root{color-scheme:light dark;--bg:light-dark(#ffffff,#0f1117);--panel:light-dark(#f4f5f8,#181b24);--ink:light-dark(#14161c,#eef0f5);--mute:light-dark(#5b6170,#9aa1b2);--line:light-dark(#d9dce4,#2b3040);--acc:#ff5c8a;--edge:light-dark(#8a90a0,#6d7487)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Hanken Grotesk",system-ui,sans-serif;overflow-x:clip}
button,input{font:inherit;color:inherit}
button:focus-visible,input:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<style>
header{max-width:1240px;margin:0 auto;padding:12px 16px 4px}
.hrow{display:flex;align-items:center;gap:8px}
.htog{flex:none;width:30px;height:30px;border-radius:50%;border:1px solid var(--line);background:transparent;cursor:pointer;font-size:13px;line-height:1;color:var(--mute)}
#hbody{margin-top:4px}
body.hc .stage{height:min(80vh,760px)}
h1{font-weight:600;font-size:17px;line-height:1.35;margin:0}
.sub{color:var(--mute);margin:0;max-width:68ch}
.note{font-size:13px;color:var(--mute);margin:6px 0 0}
.bar{display:flex;flex-wrap:wrap;gap:6px 14px;align-items:center;margin-top:12px}
.grp{display:flex;flex-wrap:wrap;gap:4px;align-items:center}
.grp span{font-size:11px;color:var(--mute);margin-right:2px}
.pill{min-height:28px;padding:0 10px;border-radius:999px;border:1px solid var(--line);background:transparent;cursor:pointer;font-size:12px}
.pill[aria-pressed=true]{background:var(--ink);color:var(--bg);border-color:var(--ink)}
#q{min-height:30px;padding:0 12px;border-radius:999px;border:1px solid var(--line);background:var(--panel);width:180px;font-size:13px}
</style>
<header>
  <div class="hrow"><h1>__HEADING__</h1><button id="htog" class="htog" type="button" aria-expanded="true" aria-controls="hbody" aria-label="Hide description and filters">▾</button></div>
  <div id="hbody">
  <p class="sub">__SUBTITLE__</p>
  <p class="note">__NOTE__</p>
  <div class="bar">
    <div class="grp" role="group" aria-label="Entities" id="entBar"></div>
    <div class="grp" role="group" aria-label="Facet" id="tlBar"></div>
    <div class="grp">
      <input id="q" type="search" placeholder="Find an entity" list="names" aria-label="Find an entity">
      <datalist id="names"></datalist>
    </div>
  </div>
</div>
</header>
<script>{const b=document.getElementById("htog"),h=document.getElementById("hbody");const set=c=>{h.hidden=c;document.body.classList.toggle("hc",c);b.setAttribute("aria-expanded",String(!c));b.setAttribute("aria-label",c?"Show description and filters":"Hide description and filters");b.textContent=c?"▸":"▾";try{localStorage.setItem("kg-header-collapsed",c?"1":"0")}catch(e){}};let c=false;try{c=localStorage.getItem("kg-header-collapsed")==="1"}catch(e){}set(c);b.addEventListener("click",()=>set(!h.hidden))}</script>

<style>
main{max-width:1240px;margin:0 auto;padding:12px 16px 32px;display:grid;grid-template-columns:minmax(0,1fr);gap:16px}
.card .cx{margin:2px 0 4px}.card .cx button{min-height:36px;padding:6px 10px;font-size:13px}
@media(max-width:860px){main{grid-template-columns:minmax(0,1fr)}}
.stage{position:relative;background:var(--panel);border-radius:16px;overflow:hidden;height:min(68vh,640px);min-height:440px}
#g{width:100%;height:100%;display:block;cursor:grab;touch-action:none}
#g:active{cursor:grabbing}
.tools{position:absolute;top:10px;right:10px;display:flex;gap:6px;flex-wrap:wrap;justify-content:flex-end}
.tools button{min-height:30px;padding:0 10px;border-radius:999px;border:1px solid var(--line);background:var(--bg);cursor:pointer;font-size:13px}
.tools button[aria-pressed=true]{border-color:var(--acc);color:var(--acc)}
.node circle{cursor:pointer}
.node.sel circle{stroke:var(--acc)!important;stroke-width:5!important}
.node.pin circle{stroke-dasharray:3 2}
.node .ic{text-anchor:middle;dominant-baseline:central;pointer-events:none;font-family:"Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",sans-serif}
.node .ini{fill:#fff;font-weight:600;font-family:"Hanken Grotesk",system-ui,sans-serif}
.node .lb{font-size:13px;font-weight:500;fill:var(--ink);paint-order:stroke;stroke:var(--panel);stroke-width:4px;stroke-linejoin:round;pointer-events:none;text-anchor:middle}
.node,.link,.elab{transition:opacity .2s}
.link{stroke:var(--edge);stroke-width:1.4;fill:none}
.link.f1{stroke-dasharray:7 5}.link.f2{stroke-dasharray:2 4;stroke-linecap:round}.link.f3{stroke-dasharray:10 3 2 3}
.link.hot{stroke:var(--acc);stroke-width:2.2}
.hit{stroke:transparent;stroke-width:14;fill:none;cursor:help}
.elab{font-size:12px;fill:var(--mute);paint-order:stroke;stroke:var(--panel);stroke-width:4px;stroke-linejoin:round;pointer-events:none;text-anchor:middle}
.elab.hot{fill:var(--ink)}
.dim{opacity:.13}
.card{position:absolute;left:12px;bottom:12px;z-index:3;width:min(380px,calc(100% - 24px));max-height:calc(100% - 24px);overflow:auto;background:var(--bg);border:1px solid var(--line);border-radius:14px;padding:14px 16px 12px;box-shadow:0 8px 28px rgb(0 0 0/.16);font-size:14px;line-height:1.45}
.card[hidden]{display:none}
.card .hd{display:flex;gap:10px;align-items:center;margin-bottom:6px}
.card .ic{font-size:28px;line-height:1;flex:none}
.card h4{margin:0;font-size:17px;font-weight:600;line-height:1.2}
.card .ty{font-size:12px;font-weight:500}
.card .x{margin-left:auto;flex:none;width:32px;height:32px;border-radius:50%;border:1px solid var(--line);background:transparent;cursor:pointer;font-size:16px;line-height:1}
.card .ak{color:var(--mute);margin:0 0 8px}
.card dl{display:grid;grid-template-columns:auto minmax(0,1fr);gap:4px 12px;margin:0 0 8px}
.card dt{color:var(--mute)}.card dd{margin:0;font-weight:500}
.card .sm{margin:0 0 8px}
.card h5{margin:4px 0 4px;font-size:12px;font-weight:600;color:var(--mute)}
.card .ex{margin:0 0 10px}
.card .by{font-size:12px;color:var(--mute);margin:0 0 8px}
.card .acts{display:flex;gap:12px;align-items:center}
.card .ft .xp{background:var(--acc);color:#fff;border-radius:999px;padding:6px 14px;font-weight:600}
.card .ft .xp:disabled{opacity:.6;cursor:progress}
.card .st{margin:8px 0 0;font-size:13px;color:var(--mute)}
.card .st:empty{display:none}
.card .st button{border:0;background:none;color:var(--acc);cursor:pointer;font-size:13px;padding:0 0 0 6px;text-decoration:underline}
.card .mn{flex:none;width:32px;height:32px;border-radius:50%;border:1px solid var(--line);background:transparent;cursor:pointer;font-size:14px;line-height:1}
.card .hd .x{margin-left:0}.card .hd .tt{flex:1;min-width:0;cursor:pointer}
.card.min{padding-bottom:10px}.card.min .hd{margin-bottom:0}
.card details{border-top:1px solid var(--line);padding:4px 0 6px}
.card summary{cursor:pointer;list-style:none;display:flex;justify-content:space-between;align-items:center;min-height:32px;font-size:12px;font-weight:600;color:var(--mute)}
.card summary::-webkit-details-marker{display:none}
.card summary::after{content:"\25BE";font-size:13px}.card details:not([open]) summary::after{content:"\25B8"}
.card summary:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.card .dd{margin:0 0 8px;color:var(--mute)}.card .dd b{font-weight:600;color:var(--ink)}
.card .qa{margin:4px 0 10px}.card .qa .q{font-weight:600;margin:0 0 2px}.card .qa .a{margin:0;white-space:pre-wrap}.card .qa .a.wait{color:var(--mute)}
.card .chips{display:flex;flex-wrap:wrap;gap:6px;margin:2px 0 8px}
.card .chips button{border:1px solid var(--line);background:var(--panel);border-radius:999px;padding:4px 10px;min-height:32px;font-size:13px;cursor:pointer}
.card form{display:flex;gap:6px;margin:4px 0 2px}
.card form input{flex:1;min-width:0;min-height:40px;font-size:16px;border:1px solid var(--line);border-radius:999px;padding:0 12px;background:var(--panel)}
.card form button{flex:none;min-height:40px;border:0;border-radius:999px;background:var(--ink);color:var(--bg);padding:0 14px;font-weight:600;cursor:pointer}
.card form button:disabled{opacity:.5;cursor:progress}
.card .ft{display:flex;justify-content:space-between;align-items:center;gap:8px;border-top:1px solid var(--line);padding-top:8px;color:var(--mute);font-size:13px}
.card .ft button{border:0;background:none;color:var(--acc);cursor:pointer;font-size:13px;padding:6px 0;min-height:32px}
.legend{display:flex;flex-wrap:wrap;gap:6px 16px;font-size:13px;color:var(--mute);margin-top:10px;align-items:center}
.legend i{display:inline-block;width:12px;height:12px;border-radius:50%;margin-right:6px;vertical-align:-1px}
.legend svg{vertical-align:middle;margin-right:6px}
</style>
<section>
  <div class="stage">
    <svg id="g" aria-label="Knowledge graph"></svg>
    <div id="card" class="card" role="dialog" aria-label="Node details" hidden></div>
    <div class="tools">
      <button id="lab" aria-pressed="false">All edge labels</button>
      <button id="fit">Recenter</button>
      <button id="reset">Reset layout</button>
    </div>
  </div>
  <div class="legend" id="legend"></div>
</section>

<style>
aside{background:var(--panel);border-radius:16px;padding:20px;align-self:start}
@media(min-width:861px){aside{position:sticky;top:12px;max-height:calc(100vh - 24px);overflow:auto}}
.tag{display:inline-block;font-size:13px;padding:2px 10px;border-radius:999px;color:#fff;margin-bottom:8px}
aside h2{font-size:26px;font-weight:500;line-height:1.1;margin:0 0 4px}
.aka{color:var(--mute);font-size:14px;margin:0 0 12px}
aside p.d{margin:0 0 18px}
aside h3{font-size:14px;font-weight:600;margin:0 0 8px;color:var(--mute)}
.cx{list-style:none;margin:0;padding:0;display:grid;gap:6px}
.cx button{width:100%;text-align:left;border:1px solid var(--line);background:var(--bg);border-radius:10px;padding:8px 12px;min-height:44px;cursor:pointer;display:grid;gap:2px}
.cx button:hover{border-color:var(--acc)}
.cx b{font-weight:500}
.cx small{font-size:13px;color:var(--mute)}
.empty{color:var(--mute)}
</style>
<aside id="panel" hidden></aside>
</main>

<script id="kgdata" type="application/json">__DATA__</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.9.0/d3.min.js"></script>
<script>
{
const DATA=JSON.parse(document.getElementById("kgdata").textContent);
const GR=DATA.groups;
const FACET=DATA.facet||null;
const FK=FACET?Object.keys(FACET.values):[];
const FLABEL=k=>k==="all"?"All facets":FACET&&FACET.values[k]?FACET.values[k]:"";
const N=DATA.nodes.map(n=>({...n}));
const E=DATA.edges.map((e,i)=>({id:i,s:e.s,t:e.t,l:e.l,tl:e.f||"all"}));
const byId=Object.fromEntries(N.map(n=>[n.id,n]));
const deg={};E.forEach(e=>{deg[e.s]=(deg[e.s]||0)+1;deg[e.t]=(deg[e.t]||0)+1});
const R=n=>Math.round(18+Math.min(12,(deg[n.id]||0)*1.2));
const INI=n=>n.name.split(/\s+/).filter(w=>/^[A-Za-z0-9]/.test(w)).slice(0,2).map(w=>w[0].toUpperCase()).join("");
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const S={ent:0,tl:"all",sel:DATA.start||null,all:false};
{const h=decodeURIComponent(location.hash.slice(1));if(h&&byId[h])S.sel=h}
let eid=E.length;

const ENT=[{key:"all",label:"All",groups:Object.keys(GR)},...(DATA.entityFilters||[])];
document.getElementById("entBar").innerHTML="<span>Entities</span>"+ENT.map((f,i)=>`<button class="pill" data-ent="${i}" aria-pressed="${i===0}">${esc(f.label)}</button>`).join("");
const tlBar=document.getElementById("tlBar");
if(FACET){tlBar.innerHTML=`<span>${esc(FACET.label)}</span><button class="pill" data-tl="all" aria-pressed="true">All</button>`+FK.map(k=>`<button class="pill" data-tl="${esc(k)}" aria-pressed="false">${esc(FACET.values[k])}</button>`).join("")}else tlBar.remove();

const svg=d3.select("#g"),root=svg.append("g");
const gL=root.append("g"),gH=root.append("g"),gT=root.append("g"),gN=root.append("g");
svg.append("defs").html('<marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M1 1L9 5L1 9" fill="none" stroke="context-stroke" stroke-width="1.6"/></marker>');

const dash=["none","7 5","2 4","10 3 2 3"];
document.getElementById("legend").innerHTML=Object.values(GR).map(g=>`<span><i style="background:${esc(g.color)}"></i>${esc(g.label)}</span>`).join("")+
 (FACET?[["all","Applies to all"],...FK.map(k=>[k,FACET.values[k]])].map(([k,l],i)=>`<span><svg width="28" height="8"><line x1="0" y1="4" x2="28" y2="4" stroke="currentColor" stroke-width="1.6" stroke-dasharray="${dash[i]||"none"}" stroke-linecap="round"/></svg>${esc(l)}</span>`).join(""):"");
const fcls=k=>{const i=k==="all"?0:FK.indexOf(k)+1;return i>0?"f"+Math.min(i,3):""};
document.getElementById("names").innerHTML=N.map(n=>`<option value="${esc(n.name)}">`).join("");

const zoom=d3.zoom().scaleExtent([.25,3]).on("zoom",e=>root.attr("transform",e.transform));
svg.call(zoom).on("dblclick.zoom",null);
svg.on("click",e=>{if(e.target===svg.node()){S.sel=null;draw()}});

const sim=d3.forceSimulation(N)
 .force("link",d3.forceLink().id(d=>d.id).distance(d=>70+8*Math.min(deg[d.source.id]||0,deg[d.target.id]||0)+40).strength(.5))
 .force("charge",d3.forceManyBody().strength(-900))
 .force("collide",d3.forceCollide(d=>R(d)+26))
 .force("x",d3.forceX().strength(.05)).force("y",d3.forceY().strength(.07));

const stage=document.querySelector(".stage");
function center(){const w=stage.clientWidth,h=stage.clientHeight;svg.transition().duration(400).call(zoom.transform,d3.zoomIdentity.translate(w/2,h/2).scale(w<560?.6:.82))}
const ro=new ResizeObserver(()=>center());ro.observe(stage);

const drag=d3.drag()
 .on("start",(e,d)=>{if(!e.active)sim.alphaTarget(.25).restart();d.fx=d.x;d.fy=d.y})
 .on("drag",(e,d)=>{d.fx=e.x;d.fy=e.y})
 .on("end",(e,d)=>{if(!e.active)sim.alphaTarget(0);d.pinned=true;draw(false)});

let link,hit,elab,node;
const visibleEdges=()=>E.filter(e=>S.tl==="all"||e.tl===S.tl||e.tl==="all");
const entOk=n=>ENT[S.ent].groups.includes(n.group);

function build(){
  const ve=visibleEdges();
  const ids=new Set(ve.flatMap(e=>[e.s,e.t]));
  const vn=N.filter(n=>ids.has(n.id)||!E.some(e=>e.s===n.id||e.t===n.id));
  if(S.sel&&!vn.some(n=>n.id===S.sel))S.sel=null;
  sim.nodes(vn);
  sim.force("link").links(ve.map(e=>Object.assign(e,{source:e.s,target:e.t})));
  link=gL.selectAll("line").data(ve,d=>d.id).join("line").attr("class",d=>"link "+fcls(d.tl)).attr("marker-end","url(#ah)");
  hit=gH.selectAll("line").data(ve,d=>d.id).join(en=>en.append("line").attr("class","hit").call(s=>s.append("title"))).on("click",(e,d)=>{S.sel=d.s;draw()});
  hit.select("title").text(d=>`${byId[d.s].name} ${d.l} ${byId[d.t].name}${FACET?" ("+(d.tl==="all"?"all":FACET.values[d.tl])+")":""}`);
  elab=gT.selectAll("text").data(ve,d=>d.id).join("text").attr("class","elab").text(d=>d.l);
  node=gN.selectAll("g").data(vn,d=>d.id).join(en=>{
    const g=en.append("g").attr("class","node").attr("tabindex",0).attr("role","button");
    g.append("circle");g.append("text");g.append("text").attr("class","lb");return g})
   .attr("aria-label",d=>d.name).call(drag)
   .on("click",(e,d)=>{e.stopPropagation();S.sel=d.id;draw()})
   .on("keydown",(e,d)=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();S.sel=d.id;draw()}})
   .on("dblclick",(e,d)=>{d.fx=d.fy=null;d.pinned=false;sim.alpha(.3).restart();draw(false)});
  node.select("circle").attr("r",R).style("fill",d=>d.icon?"var(--bg)":GR[d.group].color).attr("stroke",d=>GR[d.group].color).attr("stroke-width",d=>d.icon?3.5:2.5);
  node.select("text:not(.lb)").attr("class",d=>d.icon?"ic":"ic ini").attr("font-size",d=>d.icon?R(d)*1.05:R(d)*.7).text(d=>d.icon||INI(d));
  node.select("text.lb").attr("dy",d=>R(d)+16).text(d=>d.name);
  sim.alpha(.6).restart();
}

sim.on("tick",()=>{
  const end=(a,b,r)=>{const dx=b.x-a.x,dy=b.y-a.y,L=Math.hypot(dx,dy)||1;return[b.x-dx/L*r,b.y-dy/L*r]};
  link.each(function(d){const[x2,y2]=end(d.source,d.target,R(d.target)+5),[x1,y1]=end(d.target,d.source,R(d.source)+2);this.setAttribute("x1",x1);this.setAttribute("y1",y1);this.setAttribute("x2",x2);this.setAttribute("y2",y2)});
  hit.attr("x1",d=>d.source.x).attr("y1",d=>d.source.y).attr("x2",d=>d.target.x).attr("y2",d=>d.target.y);
  elab.attr("x",d=>(d.source.x+d.target.x)/2).attr("y",d=>(d.source.y+d.target.y)/2+4);
  node.attr("transform",d=>`translate(${d.x},${d.y})`);
});

function draw(rebuildPanel=true){
  const inc=e=>S.sel&&(e.s===S.sel||e.t===S.sel);
  const nb=new Set(S.sel?visibleEdges().filter(inc).flatMap(e=>[e.s,e.t]):[]);
  node.classed("sel",d=>d.id===S.sel).classed("pin",d=>!!d.pinned)
      .classed("dim",d=>!entOk(d)||(S.sel&&!nb.has(d.id)&&d.id!==S.sel));
  link.classed("hot",inc).classed("dim",d=>(S.sel&&!inc(d))||(!entOk(byId[d.s])&&!entOk(byId[d.t])));
  elab.classed("hot",inc).style("display",d=>S.all||inc(d)?null:"none").classed("dim",d=>S.all&&S.sel&&!inc(d));
  if(rebuildPanel)panel();
  if(S.sel!==lastSel){lastSel=S.sel;cardOpen=!!S.sel}
  card();
}
let lastSel,cardOpen=false;
const CARD=document.getElementById("card");
function card(){
  if(!S.sel||!cardOpen){CARD.hidden=true;return}
  const n=byId[S.sel],g=GR[n.group];
  const k=visibleEdges().filter(e=>e.s===n.id||e.t===n.id).length;
  const sec=(k,t,body)=>`<details data-k="${k}" ${OPEN[k]?"open":""}><summary>${t}</summary>${body}</details>`;
  const pr=n.props&&Object.keys(n.props).length?sec("kf","Key facts",`<dl>${Object.entries(n.props).map(([a,b])=>`<dt>${esc(a)}</dt><dd>${esc(b)}</dd>`).join("")}</dl>`):"";
  const busyHere=busy===n.id;
  const simple=`<p class="ex">${esc(n.explain||n.desc)}</p>${n.explain&&n.desc&&n.desc!==n.explain?`<p class="dd"><b>In short:</b> ${esc(n.desc)}</p>`:""}`;
  const qs=QA[n.id]||[];
  const cl=visibleEdges().filter(e=>e.s===n.id||e.t===n.id).map(e=>{const out=e.s===n.id,o=byId[out?e.t:e.s];return`<li><button data-go="${esc(o.id)}"><b>${o.icon?esc(o.icon)+" ":""}${esc(o.name)}</b><small>${esc(out?n.name+" "+e.l+" "+o.name:o.name+" "+e.l+" "+n.name)}</small></button></li>`}).join("");
  const cn=cl?sec("cn","Connections",`<ul class="cx">${cl}</ul>`):"";
  const xt=SAMPLE?sec("xt","Expand with your own focus",`<form id="xpf" autocomplete="off"><input id="xpq" type="text" maxlength="200" placeholder="e.g. real-world uses, key people" aria-label="What should Claude add about ${esc(n.name)}?" value="${esc(xDraft[n.id]||"")}" ${busy?"disabled":""}><button type="submit" ${busy?"disabled":""}>${busyHere?"…":"+ Expand"}</button></form>`):"";
  const qa=SAMPLE?sec("qa","Ask Claude",`${qs.map((x,i)=>`<div class="qa"><p class="q">${esc(x.q)}</p><p class="a${x.pending&&!x.a?" wait":""}"${i===qs.length-1&&x.pending?' id="qa-live"':""}>${x.pending&&!x.a?"Thinking…":esc(x.a)}</p></div>`).join("")}${qs.length?"":`<div class="chips">${["Why does it matter?","Give me an example","Explain it more simply"].map(c=>`<button type="button" data-q="${esc(c)}">${esc(c)}</button>`).join("")}</div>`}<form id="askf" autocomplete="off"><input id="askq" type="text" maxlength="300" placeholder="Ask about ${esc(n.name)}" aria-label="Ask Claude a question about ${esc(n.name)}" value="${esc(qDraft[n.id]||"")}"><button type="submit" ${asking?"disabled":""}>${asking?"…":"Ask"}</button></form>`):"";
  const fid=document.activeElement&&document.activeElement.id;const hadFocus=fid==="askq"||fid==="xpq";
  CARD.classList.toggle("min",cardMin);
  CARD.innerHTML=`<div class="hd"><span class="ic" aria-hidden="true">${n.icon?esc(n.icon):""}</span><div class="tt" id="ctt"><h4>${esc(n.name)}</h4><span class="ty" style="color:${esc(g.color)}">${esc(g.label)}</span></div><button class="mn" id="cmin" aria-expanded="${!cardMin}" aria-label="${cardMin?"Expand details":"Collapse details"}">${cardMin?"\u25B4":"\u25BE"}</button><button class="x" id="cx" aria-label="Close details">✕</button></div>${cardMin?"":`${n.aka?`<p class="ak">${esc(n.aka)}</p>`:""}${sec("ex","In simple terms",simple)}${pr}${cn}${qa}${xt}${n.by&&byId[n.by]?`<p class="by">Added by expanding ${esc(byId[n.by].name)}</p>`:""}<div class="ft"><span>${k} connection${k===1?"":"s"}</span><span class="acts">${SAMPLE?`<button id="xp" class="xp" ${busy?"disabled":""}>${busyHere?"Expanding…":"+ Expand"}</button>`:""}</span></div><p class="st" id="xst" aria-live="polite">${stMsg.id===n.id?stMsg.html:""}</p>`}`;
  CARD.hidden=false;
  if(hadFocus&&!cardMin){const i=document.getElementById(fid);if(i&&!i.disabled){i.focus();i.setSelectionRange(i.value.length,i.value.length)}}
}
let SAMPLE=null,ART=null,busy=null,stMsg={},lastAdd=null;
let cardMin=false,asking=false;
const OPEN={ex:true,kf:true,cn:false,qa:true,xt:true},QA={},qDraft={},xDraft={};
async function ask(id,q){
  if(!SAMPLE||asking||!q)return;
  asking=true;qDraft[id]="";OPEN.qa=true;
  const list=QA[id]=QA[id]||[];const item={q,a:"",pending:true};list.push(item);card();
  const n=byId[id];
  const facts=n.props?Object.entries(n.props).map(([a,b])=>a+": "+b).join("; "):"";
  const prior=list.slice(0,-1).slice(-3).map(x=>"Q: "+x.q+"\nA: "+x.a).join("\n");
  const prompt=`You are helping someone explore an interactive knowledge graph titled "${DATA.title}". ${DATA.subtitle||""}
They are looking at the node "${n.name}" (${GR[n.group].label}${n.aka?", "+n.aka:""}).
Summary: ${n.desc||""}
Simple explanation: ${n.explain||""}
Key facts: ${facts||"none"}
Its connections in the graph: ${nbText(n)||"none"}
${prior?"Earlier questions about this node:\n"+prior+"\n":""}
Their question: ${q}

Answer in plain, simple English that a curious 12-year-old could follow, in 2 to 5 short sentences (under 120 words). Be accurate: for a film, book or real event stay true to it, and say so plainly if you are not sure. Plain text only, no markdown, lists or headings.`;
  try{
    const r=await SAMPLE(prompt,{modelTier:"default",onText:({text})=>{item.a=text;const el=document.getElementById("qa-live");if(el){el.textContent=text;el.classList.remove("wait")}}});
    item.a=(r&&r.text)||item.a||"No answer came back. Try asking again.";
  }catch(err){
    const c=err&&err.code;
    item.a=c==="rate_limited"?"Claude is busy right now. Try again in a minute.":c==="not_granted"?"Asking Claude isn't available in this view.":"Couldn't get an answer. Try again.";
    if(c==="not_granted")SAMPLE=null;
  }
  item.pending=false;asking=false;card();
  if(byId[id]&&S.sel===id&&!cardMin){const i=document.getElementById("askq");if(i)i.focus()}
}
const setSt=(id,html)=>{stMsg={id,html};card()};
if(window.claude&&claude.use){
  claude.use("sample").then(s=>{SAMPLE=s||null;card()}).catch(()=>{});
  claude.use("artifact").then(a=>{ART=a||null}).catch(()=>{});
}
const slug=v=>String(v||"").toLowerCase().replace(/[^a-z0-9_-]+/g,"-").replace(/^-+|-+$/g,"").slice(0,40)||"node";
const nbText=n=>E.filter(e=>e.s===n.id||e.t===n.id).map(e=>`${byId[e.s].name} ${e.l} ${byId[e.t].name}`).join("; ");
async function expand(id,focus){
  focus=String(focus||"").trim().slice(0,200);
  if(busy||!SAMPLE)return;
  busy=id;setSt(id,focus?"Asking Claude to expand on: "+esc(focus)+". This can take up to a minute.":"Asking Claude for related ideas. This can take up to a minute.");
  const n=byId[id];
  const prompt=`You are extending an interactive knowledge graph titled "${DATA.title}". ${DATA.subtitle||""}
Node to expand: ${JSON.stringify({id:n.id,name:n.name,group:n.group,aka:n.aka||"",desc:n.desc||""})}
Its current links: ${nbText(n)||"none"}
All existing nodes (id: name): ${N.map(x=>x.id+": "+x.name).join(", ")}
Allowed groups (key: meaning): ${Object.entries(GR).map(([k,g])=>k+": "+g.label).join(", ")}
Allowed values for each edge's "f": ${["all",...FK].join(", ")}${FACET?` (they mean: ${FK.map(k=>k+" = "+FACET.values[k]).join(", ")})`:""}

${focus?`The reader asked to expand this node with a focus: "${focus}". Every new node must be about that focus as it relates to "${n.name}". If the focus has nothing to do with "${n.name}" or this graph, reply with {"nodes":[],"edges":[]}.
`:""}Add 3 to 5 NEW nodes that deepen understanding of "${n.name}"${focus?" along that focus":""}: its parts, examples, causes, effects, steps or key details. Do not repeat or rename existing nodes. Be accurate: for a film, book or real event, stay true to it and invent nothing; for a practical topic, give sound, practical advice.
Reply with JSON only, in this shape:
{"nodes":[{"id":"short-lowercase-id","name":"1 to 3 words","group":"one allowed group key","icon":"one generic emoji","aka":"short alias or role","desc":"1 or 2 plain sentences","explain":"3 or 4 short sentences in very simple words that a 12-year-old would understand","props":{"Label":"short value"}}],"edges":[{"s":"id","t":"id","l":"short verb phrase that reads as a sentence from s to t","f":"allowed value"}]}
Give each node 2 to 4 props (labels of 1 to 3 words, values under 40 characters). Link every new node to "${n.id}", and also to other existing nodes where it truly fits. Use generic emoji only, never one meant to show a real person or a known character.`;
  try{
    const r=await SAMPLE.json(prompt,{modelTier:"default"});
    const added=merge(r,id);
    build();draw();
    stMsg={};busy=null;
    setSt(id,`Added ${added} new node${added===1?"":"s"}. <button id="undo">Undo</button>`);
    save(id);
  }catch(err){
    busy=null;
    const c=err&&err.code;
    if(c==="not_granted"){SAMPLE=null;setSt(id,"Expanding isn't available in this view.")}
    else if(c==="rate_limited")setSt(id,"Claude is busy right now. Try again in a minute.");
    else setSt(id,err&&err.message==="empty"&&focus?"Claude found nothing to add for that focus. Try wording it differently.":"Couldn't expand this node. Try again.");
  }
}
function merge(r,id){
  const p=byId[id],map={},added=[];
  for(const x of (r&&Array.isArray(r.nodes)?r.nodes:[]).slice(0,6)){
    if(!x||!x.name)continue;
    const base=slug(x.id||x.name);let nid=base,i=2;while(byId[nid])nid=base+"-"+i++;
    map[x.id]=nid;map[base]=nid;
    const props={};if(x.props&&typeof x.props==="object")for(const[k,v] of Object.entries(x.props).slice(0,5))props[String(k).slice(0,30)]=String(v).slice(0,60);
    const a=Math.random()*Math.PI*2;
    const nn={id:nid,name:String(x.name).slice(0,40),group:GR[x.group]?x.group:p.group,icon:typeof x.icon==="string"&&x.icon.length<=8?x.icon:"",aka:String(x.aka||"").slice(0,90),desc:String(x.desc||"").slice(0,400),explain:String(x.explain||"").slice(0,700),props,by:id,x:(p.x||0)+Math.cos(a)*90,y:(p.y||0)+Math.sin(a)*90};
    N.push(nn);byId[nid]=nn;added.push(nn);
  }
  if(!added.length)throw new Error("empty");
  const res=k=>map[k]||map[slug(k)]||(byId[k]?k:null);
  const pairs=new Set(E.map(e=>[e.s,e.t].sort().join("|")));
  const newE=[];
  const addE=(s,t,l,f)=>{const key=[s,t].sort().join("|");if(s===t||pairs.has(key))return;pairs.add(key);const e={id:eid++,s,t,l,tl:f};E.push(e);newE.push(e.id);deg[s]=(deg[s]||0)+1;deg[t]=(deg[t]||0)+1};
  const isNew=v=>added.some(a=>a.id===v);
  for(const e of (Array.isArray(r.edges)?r.edges:[])){const s=res(e&&e.s),t=res(e&&e.t);if(!s||!t||!(isNew(s)||isNew(t)))continue;addE(s,t,String(e.l||"relates to").slice(0,70),e.f==="all"||FK.includes(e.f)?e.f:"all")}
  for(const a of added)if(!E.some(e=>(e.s===a.id&&e.t===id)||(e.t===a.id&&e.s===id)))addE(id,a.id,"includes","all");
  lastAdd={id,nodes:added.map(a=>a.id),edges:newE};
  document.getElementById("names").innerHTML=N.map(n=>`<option value="${esc(n.name)}">`).join("");
  return added.length;
}
function undo(){
  if(!lastAdd)return;
  const {id,nodes,edges}=lastAdd;lastAdd=null;
  for(let i=E.length-1;i>=0;i--)if(edges.includes(E[i].id)){const e=E[i];deg[e.s]--;deg[e.t]--;E.splice(i,1)}
  for(let i=N.length-1;i>=0;i--)if(nodes.includes(N[i].id)){delete byId[N[i].id];N.splice(i,1)}
  document.getElementById("names").innerHTML=N.map(n=>`<option value="${esc(n.name)}">`).join("");
  S.sel=id;build();draw();setSt(id,"Removed the added nodes.");save(id);
}
const clean=n=>{const o={};for(const k of ["id","name","group","icon","aka","desc","explain","props","by"])if(n[k]!==undefined&&n[k]!==""&&!(k==="props"&&!Object.keys(n[k]).length))o[k]=n[k];return o};
async function save(id){
  if(!ART){setSt(id,(stMsg.html||"")+" Saved for this visit only.");return}
  try{
    let src="";
    for(const u of ["index.html",location.href.split("#")[0]]){try{const t=await (await fetch(u,{cache:"no-store"})).text();if(t.includes('id="kgdata"')){src=t;break}}catch(e){}}
    if(!src)throw new Error("nosrc");
    const out={...DATA,nodes:N.map(clean),edges:E.map(e=>({s:e.s,t:e.t,l:e.l,f:e.tl}))};
    const json=JSON.stringify(out).replace(/</g,"\\u003c");
    const html=src.replace(/(<script id="kgdata" type="application\/json">)[\s\S]*?(<\/script>)/,(m,a,b)=>a+json+b);
    try{history.replaceState(null,"","#"+id)}catch(e){}
    await ART.publish(html);
  }catch(err){
    const c=err&&err.code;
    if(c==="conflict")return;
    setSt(id,(stMsg.html||"")+(c==="not_writer"||c==="not_granted"?" Shown for you only: you can't save changes to this page.":" Couldn't save, so it will reset when you reload."));
  }
}
CARD.addEventListener("submit",e=>{e.preventDefault();if(e.target.id==="xpf"){const x=document.getElementById("xpq");const f=(x?x.value:"").trim();if(f){xDraft[S.sel]="";expand(S.sel,f)}return}const i=document.getElementById("askq");const v=(i?i.value:"").trim();if(v)ask(S.sel,v)});
CARD.addEventListener("input",e=>{if(e.target.id==="askq")qDraft[S.sel]=e.target.value;else if(e.target.id==="xpq")xDraft[S.sel]=e.target.value});
CARD.addEventListener("toggle",e=>{const k=e.target.dataset&&e.target.dataset.k;if(k)OPEN[k]=e.target.open},true);
CARD.addEventListener("click",e=>{
  const go=e.target.closest("[data-go]");
  if(go){S.sel=go.dataset.go;draw();return}
  const chip=e.target.closest("[data-q]");
  if(chip){ask(S.sel,chip.dataset.q);return}
  if(e.target.closest("#cmin")||e.target.closest("#ctt")){cardMin=!cardMin;card();const b=document.getElementById("cmin");if(b)b.focus();return}
  if(e.target.closest("#xp"))expand(S.sel);
  else if(e.target.closest("#undo"))undo();
  else if(e.target.closest("#cx")){cardOpen=false;CARD.hidden=true}
  else if(e.target.closest("#more")){P.scrollIntoView({behavior:"smooth",block:"start"});P.focus?.()}
});
document.addEventListener("keydown",e=>{if(e.key!=="Escape"||CARD.hidden)return;if(document.activeElement&&(document.activeElement.id==="askq"||document.activeElement.id==="xpq")){document.activeElement.blur();return}cardOpen=false;CARD.hidden=true});

const P=document.getElementById("panel");
function panel(){
  if(!S.sel){
    const ve=visibleEdges();
    P.innerHTML=`<h2>Pick a node</h2><p class="d empty">Click any circle in the graph, or search above, to read about it and see how it connects to everything else.</p><h3>In view</h3><p class="d">${sim.nodes().length} entities and ${ve.length} relationships.</p>`;return}
  const n=byId[S.sel],g=GR[n.group];
  const rows=visibleEdges().filter(e=>e.s===n.id||e.t===n.id).map(e=>{
    const out=e.s===n.id,o=byId[out?e.t:e.s];
    const txt=out?`${n.name} ${e.l} ${o.name}`:`${o.name} ${e.l} ${n.name}`;
    const f=FACET?` · ${e.tl==="all"?"All":FACET.values[e.tl]}`:"";
    return`<li><button data-go="${esc(o.id)}"><b>${esc(o.name)}</b><small>${esc(txt)}${esc(f)}</small></button></li>`}).join("");
  P.innerHTML=`<span class="tag" style="background:${esc(g.color)}">${esc(g.label)}</span><h2>${n.icon?esc(n.icon)+" ":""}${esc(n.name)}</h2>${n.aka?`<p class="aka">${esc(n.aka)}</p>`:""}<p class="d">${esc(n.desc)}</p>${n.explain?`<h3>In simple terms</h3><p class="d">${esc(n.explain)}</p>`:""}<h3>Connections</h3><ul class="cx">${rows||'<li class="empty">None in this view.</li>'}</ul>`;
}
P.addEventListener("click",e=>{const b=e.target.closest("[data-go]");if(b){S.sel=b.dataset.go;draw()}});

document.querySelectorAll("[data-ent]").forEach(b=>b.addEventListener("click",()=>{S.ent=+b.dataset.ent;document.querySelectorAll("[data-ent]").forEach(x=>x.setAttribute("aria-pressed",x===b));draw()}));
document.querySelectorAll("[data-tl]").forEach(b=>b.addEventListener("click",()=>{S.tl=b.dataset.tl;document.querySelectorAll("[data-tl]").forEach(x=>x.setAttribute("aria-pressed",x===b));build();draw()}));
const lab=document.getElementById("lab");
lab.addEventListener("click",()=>{S.all=!S.all;lab.setAttribute("aria-pressed",S.all);draw(false)});
document.getElementById("fit").addEventListener("click",center);
document.getElementById("reset").addEventListener("click",()=>{N.forEach(d=>{d.fx=d.fy=null;d.pinned=false});sim.alpha(.9).restart();center();draw(false)});
const q=document.getElementById("q");
q.addEventListener("input",()=>{const v=q.value.trim().toLowerCase();if(!v)return;const m=N.find(n=>n.name.toLowerCase()===v)||N.find(n=>(n.name+" "+(n.aka||"")).toLowerCase().includes(v));if(m&&sim.nodes().includes(m)){S.sel=m.id;draw()}});

build();draw();center();
}
</script>
</body>
</html>
````
