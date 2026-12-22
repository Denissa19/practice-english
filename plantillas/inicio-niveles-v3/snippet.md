# Snippet inicio niveles v3

## CSS
```css
/* Inicio niveles v3 (20261222-nivelesv3): compacto, paleta azul marino/blanco/rojo,
   patrón de puntos sutil y avance real por nivel. */
.hero.compact .hero-in{padding:clamp(24px,3.6vw,42px)}
.hero.compact h1{font-size:clamp(34px,4.6vw,54px);margin-top:0}
.hero.compact p{margin:12px 0 20px}
.levelgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:18px}
.levelcard{position:relative;overflow:hidden;display:flex;flex-direction:column;text-align:left;width:100%;min-height:196px;border-radius:24px;padding:24px;color:#fff;isolation:isolate;box-shadow:0 16px 36px rgba(7,22,51,.22);transition:.22s cubic-bezier(.25,.8,.35,1)}
.levelcard:hover{transform:translateY(-2px)}
.levelcard::before{content:"";position:absolute;inset:0;z-index:-1;background-image:radial-gradient(rgba(255,255,255,.17) 1.2px,transparent 1.35px);background-size:18px 18px}
.levelcard::after{content:"";position:absolute;right:-58px;bottom:-92px;width:190px;height:190px;border:26px solid rgba(255,255,255,.12);border-radius:50%;z-index:-1}
.lvl-tag{font-size:11px;font-weight:800;letter-spacing:.15em;text-transform:uppercase;opacity:.92}
.lvl-name{font-family:var(--disp);font-size:46px;font-weight:800;line-height:1;margin:8px 0}
.lvl-sub{font-size:14.5px;line-height:1.45;color:rgba(255,255,255,.92);max-width:300px}
.lvl-prog{margin-top:auto;padding-top:22px}
.lvl-track{height:8px;border-radius:99px;background:rgba(255,255,255,.28);overflow:hidden}
.lvl-track i{display:block;height:100%;background:#fff;border-radius:99px}
.levelcard:not(.red) .lvl-track i{background:var(--red)}
.lvl-meta{display:flex;align-items:center;gap:10px;margin-top:9px;font-size:13px;font-weight:800}
.lvl-meta .arr{margin-left:auto;display:flex}
.homeacc{margin-top:12px;background:#fff;border:1px solid var(--line);border-radius:20px;box-shadow:var(--shadow);overflow:hidden}
.homeacc>button{width:100%;display:flex;align-items:center;gap:14px;text-align:left;padding:18px 20px;color:var(--navy)}
.homeacc>button b{font-family:var(--disp);font-size:19px;display:block}
.homeacc>button span{font-size:13px;color:var(--mut);display:block;margin-top:2px}
.homeacc .accarr{margin-left:auto;flex:none;width:36px;height:36px;border-radius:50%;background:var(--navy);color:#fff;display:grid;place-items:center;transition:transform .35s cubic-bezier(.25,.8,.35,1)}
.homeacc.open .accarr{transform:rotate(90deg)}
.homeacc-panel{padding:0 18px 18px;animation:focus .3s cubic-bezier(.25,.8,.35,1) both}
.homeacc-panel>*{margin-top:0!important}
.backtop{position:fixed;top:18px;right:18px;z-index:70;display:inline-flex;align-items:center;gap:7px;background:#fff;color:var(--navy);border:1.5px solid var(--line);border-radius:99px;padding:10px 16px;font-weight:800;font-size:13.5px;box-shadow:0 12px 30px rgba(7,22,51,.22);min-height:42px}
.backtop:hover{border-color:var(--red);color:var(--red2)}
.backtop .ic{width:16px;height:16px}
.view.hasback{padding-top:54px}
html[data-theme="dark"] .homeacc{background:#0e1d3d;border-color:var(--line)}
html[data-theme="dark"] .homeacc>button{color:#fff}
html[data-theme="dark"] .backtop{background:#0e1d3d;color:#fff;border-color:var(--line)}
@media(max-width:900px){.levelgrid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:560px){.levelgrid{grid-template-columns:1fr}.levelcard{min-height:176px}.backtop{top:10px;right:10px;padding:9px 13px}}
```

## JS
```js
const LEVEL_LABELS={A1:"Principiante",A2:"Elemental",B1:"Intermedio",B2:"Intermedio alto",C1:"Avanzado",C2:"Avanzado"};
function levelCards(){return `<div class="levelgrid">${COURSE.map(l=>{
 const total=l.units.length,done=UNITS.filter(u=>u.lvl===l&&S.done.has(u.uid)).length,pct=total?Math.round(done/total*100):0;
 return `<button class="levelcard ${l.id[0]==="C"?"red":""}" style="background:${l.g}" data-act="go" data-a0="s:course" data-a1="s:${l.id}" aria-label="Nivel ${l.n}, ${LEVEL_LABELS[l.id]}, ${done} de ${total} unidades, ${pct}%">
  <span class="lvl-tag">${LEVEL_LABELS[l.id]}</span><span class="lvl-name">${l.n}</span>
  <span class="lvl-sub">${esc(l.sub)}</span>
  <span class="lvl-prog"><span class="lvl-track" role="progressbar" aria-valuenow="${pct}" aria-valuemin="0" aria-valuemax="100" aria-label="Avance ${l.n}: ${pct}%"><i style="width:${pct}%"></i></span>
  <span class="lvl-meta"><span>${done} de ${total} unidades · ${pct}%</span><span class="arr">${ic("arr",17)}</span></span></span></button>`}).join("")}</div>`}
function homeAcc(id,title,sub,body,open=false){return `<section class="homeacc ${open?"open":""}">
 <button data-act="toggleHomeAcc" data-a0="s:${id}" data-a1="t:" aria-expanded="${open}" aria-controls="homeacc-${id}">
  <span><b>${title}</b><span>${sub}</span></span><span class="accarr">${ic("arr",16)}</span></button>
 <div class="homeacc-panel" id="homeacc-${id}" role="region" aria-label="${title}" ${open?"":"hidden"}>${body}</div></section>`}
function toggleHomeAcc(id,btn){
 const panel=document.getElementById("homeacc-"+id);if(!panel||!btn)return;
 const willOpen=panel.hidden;
 if(willOpen){
  const open=[...document.querySelectorAll(".homeacc.open")];
  if(open.length>=2){const first=open[0],fb=first.querySelector("button"),fp=first.querySelector(".homeacc-panel");
   first.classList.remove("open");if(fb)fb.setAttribute("aria-expanded","false");if(fp)fp.hidden=true}
 }
 panel.hidden=!willOpen;btn.setAttribute("aria-expanded",String(willOpen));
 btn.closest(".homeacc").classList.toggle("open",willOpen)}
function courseBackTop(){showSectionPage("course",0)}
```

## Uso en inicio
```js
${levelCards()}
${homeAcc("vocab","Vocabulario","Más de 10.000 palabras, de A1 a C2",vocabHomeBand())}
${homeAcc("hard","Gramática · Lo que más cuesta","9 temas en pasos cortos",hardSection())}
```

## Volver arriba a la derecha
```html
<button class="backtop" data-act="go" data-a0="s:course" data-a1="s:A1">← Volver</button>
```
En nivel del curso: `courseBackTop()` vuelve a la portada del curso y el botón se oculta en esa portada.
