```
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
```
```
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Screen – Your library &amp; live TV</title>
<meta name="claude:search" content="A personal streaming app in an Apple TV style. Keep movies and TV seasons from uploaded files or links, play them in a built-in video player, and browse live TV channel playlists. Dark interface with posters, season lists and a library you can add to and delete from. Similar to Plex or Jellyfin.">
<style>
:root{--bg:#000;--fg:#f5f5f7;--mut:#98989f;--glass:rgba(60,60,67,.55);--line:rgba(255,255,255,.12);--acc:#0a84ff;--red:#ff453a}
*{box-sizing:border-box;margin:0;-webkit-tap-highlight-color:transparent}
html,body{background:var(--bg);color:var(--fg);font:16px/1.4 -apple-system,"SF Pro Display","Helvetica Neue",system-ui,sans-serif}
body{padding-bottom:60px}
button,input,select,textarea{font:inherit;color:inherit}
button{background:var(--glass);border:0;border-radius:999px;padding:10px 20px;cursor:pointer;backdrop-filter:blur(20px)}
button:hover{background:rgba(120,120,128,.6)}
button:focus-visible,.card:focus-visible,.ep:focus-visible{outline:3px solid #fff;outline-offset:3px}
.pri{background:#fff;color:#000;font-weight:600}.pri:hover{background:#e5e5ea}
.dng{color:var(--red)}.arm{background:var(--red)!important;color:#fff!important}
small{color:var(--mut)}
#top{position:sticky;top:0;z-index:20;display:flex;gap:12px;align-items:center;padding:14px 4vw;padding-top:calc(14px + env(safe-area-inset-top,0px));background:linear-gradient(#000c,#0000);overflow-x:auto}
#top .logo{font-weight:700;font-size:20px;letter-spacing:-.02em;margin-right:8px}
#tabs{display:flex;gap:4px;background:var(--glass);border-radius:999px;padding:4px;backdrop-filter:blur(30px);margin:0 auto}
.tab{background:none;padding:8px 18px;white-space:nowrap}.tab.on{background:rgba(255,255,255,.92);color:#000;font-weight:600}
#main{padding:0 4vw}
.ttl{font-size:34px;letter-spacing:-.02em;margin:24px 0 16px}
.hero{position:relative;min-height:56vh;border-radius:28px;display:flex;align-items:flex-end;padding:5vw;margin-top:8px;overflow:hidden}
.hero:after{content:"";position:absolute;inset:0;background:linear-gradient(0deg,#000a,#0000 60%)}
.hero>div{position:relative;z-index:1;max-width:620px}
.hero h1{font-size:clamp(36px,7vw,76px);letter-spacing:-.035em;line-height:1;margin:6px 0 10px}
.hero .btns,.dh .btns{display:flex;gap:10px;flex-wrap:wrap;margin-top:18px}
h3.rt{font-size:22px;margin:34px 0 12px}
.rowx{display:flex;gap:18px;overflow-x:auto;padding:10px 4px 24px;scroll-snap-type:x proximity}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:22px;padding:10px 4px}
.card{position:relative;cursor:pointer;flex:0 0 190px;scroll-snap-align:start;transition:transform .2s}
.grid .card{flex:auto}
.card:hover,.card:focus-visible{transform:scale(1.06)}
.poster{aspect-ratio:2/3;border-radius:16px;display:flex;align-items:flex-end;padding:14px;box-shadow:0 12px 30px #0008;overflow:hidden}
.poster b{font-size:20px;line-height:1.1;letter-spacing:-.02em;word-break:break-word}
.card small{display:block;margin-top:8px}
.chan .poster{aspect-ratio:16/10;background:#1c1c1e;align-items:center;justify-content:center;padding:10px}
.chan img{max-width:80%;max-height:80%;object-fit:contain}
.chan .poster b{font-size:15px}
.x{display:none;position:absolute;top:8px;right:8px;z-index:2;background:#000b;border-radius:999px;padding:4px 10px;font-size:13px}
.edit .x{display:block}.x.arm{background:var(--red)!important}
.lbar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}
.lbar input,.lbar select,.f input,.f select,.f textarea{background:var(--glass);border:1px solid var(--line);border-radius:12px;padding:10px 14px;min-width:0}
.lbar input{flex:1 1 180px}.lbar select{background:#2c2c2e}
.note{color:var(--mut);font-size:14px;margin-top:18px;max-width:680px}
#dlg,#add{position:fixed;inset:0;z-index:40;background:#000b;backdrop-filter:blur(24px);display:flex;align-items:flex-start;justify-content:center;overflow-y:auto;padding:4vh 3vw}
[hidden]{display:none!important}
.box{position:relative;width:min(760px,100%);background:#1c1c1e;border-radius:28px;overflow:hidden;animation:pop .25s ease}
@keyframes pop{from{transform:scale(.96);opacity:0}}
@media(prefers-reduced-motion:reduce){.box{animation:none}.card{transition:none}}
.close{position:absolute;top:14px;right:14px;z-index:3;padding:8px 13px}
.dh{padding:60px 28px 26px}.dh h2{font-size:38px;letter-spacing:-.03em;line-height:1.05}
.seas{display:flex;gap:8px;flex-wrap:wrap;padding:14px 28px}.seas .on{background:#fff;color:#000}
.ep{display:flex;gap:16px;align-items:center;padding:14px 28px;border-top:1px solid var(--line);cursor:pointer}
.ep:hover{background:#ffffff0f}.ep>span{color:var(--mut);width:28px}.ep>div{flex:1}.ep small{display:block}
.f{padding:28px;display:grid;gap:14px}.f h2{font-size:28px;letter-spacing:-.02em}
.f label{display:grid;gap:6px;color:var(--mut);font-size:14px}.f textarea{min-height:110px;resize:vertical}
.f .r{display:flex;gap:10px;justify-content:flex-end}
#pl{position:fixed;inset:0;z-index:60;background:#000}
#v{width:100%;height:100%;object-fit:contain;background:#000}
#ct{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:space-between;padding:calc(18px + env(safe-area-inset-top,0px)) 4vw calc(18px + env(safe-area-inset-bottom,0px));background:linear-gradient(#000a,#0000 25%,#0000 65%,#000b);transition:opacity .3s}
#pl.idle #ct{opacity:0;cursor:none}
#bar{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
#seek{flex:1 1 100%;accent-color:#fff;height:20px}
#pl.live #seek,#pl.live .vod{display:none}
#vol{width:90px;accent-color:#fff}
#pl button,#pl input{backdrop-filter:none}
#perr{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);background:#1c1c1ee6;padding:18px 24px;border-radius:18px;max-width:min(440px,86vw);text-align:center}
#toast{position:fixed;left:50%;bottom:calc(24px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:#fff;color:#000;padding:10px 20px;border-radius:999px;z-index:90;font-weight:500}
</style>
<script src="https://cdn.jsdelivr.net/npm/hls.js@1.5.17/dist/hls.min.js"></script>
</head><body>
<div id="top">
 <span class="logo">Screen</span>
 <div id="tabs">
  <button class="tab" data-t="home">Home</button><button class="tab" data-t="movies">Movies</button><button class="tab" data-t="shows">TV Shows</button><button class="tab" data-t="live">Live TV</button>
 </div>
 <button onclick="$('#qf').click()">Play file</button><input id="qf" type="file" accept="video/*,.mkv,.avi,.mov,.mp4,.m4v,.webm,.ts" hidden onchange="quickFile(this.files[0]);this.value=''"><button onclick="quickLink()">Play link</button><button id="editBtn">Edit</button><button class="pri" onclick="addDlg()">Add</button>
</div>
<main id="main"></main>

<div id="dlg" hidden onclick="if(event.target==this)closeD()"><div class="box"></div></div>

<div id="add" hidden onclick="if(event.target==this)closeAdd()"><div class="box f">
 <h2>Add to library</h2>
 <label>Type<select id="aType"><option value="show">TV show (season)</option><option value="movie">Movie</option></select></label>
 <label>Title<input id="aTitle" placeholder="Show or movie name"></label>
 <label id="aSL">Season number<input id="aSeason" type="number" min="1" value="1"></label>
 <label>Links, one per line. Each line is one episode. Use "Name | link" to name it.<textarea id="aLinks" placeholder="https://drive.google.com/file/d/…/view&#10;https://www.dropbox.com/s/…/ep2.mp4?dl=0"></textarea></label>
 <label>Or upload from this device. Any video format works, and files your browser can't play are converted to MP4 as they're added. Pick a whole season at once.<input id="aFiles" type="file" accept="video/*,audio/*,.mkv,.avi,.wmv,.flv,.mp4,.m4v,.webm,.mov,.ts,.m2ts,.mts,.mpg,.mpeg,.3gp,.ogv,.divx,.vob" multiple></label>
 <small>Adding a title and season that already exist adds the new files as more episodes, numbered after the last one. Files are sorted by name, so S01E01 comes before S01E02.</small>
 <div class="r"><button onclick="closeAdd()">Cancel</button><button class="pri" id="aGo" onclick="submitAdd()">Add to library</button></div>
</div></div>

<div id="ql" hidden style="position:fixed;inset:0;z-index:70;background:#000b;display:flex;align-items:center;justify-content:center;padding:20px"><div class="box f"><h2>Play a link</h2><label>Direct video link<input id="qlu" placeholder="https://…/video.mp4"></label><div class="r"><button onclick="$('#ql').hidden=true">Cancel</button><button class="pri" onclick="quickGo()">Play</button></div></div></div>
<div id="pl" hidden>
 <video id="v" playsinline></video>
 <div id="ct">
  <div style="display:flex;gap:12px;align-items:center"><button onclick="closeP()">Close</button><b id="ptitle"></b></div>
  <div id="bar">
   <input id="seek" type="range" min="0" max="0" step="any" value="0">
   <button id="pp">Pause</button><button class="vod" onclick="skip(-10)">−10s</button><button class="vod" onclick="skip(10)">+10s</button>
   <button class="vod" id="nx" onclick="nextEp()">Next</button>
   <small id="tm" class="vod"></small><span style="flex:1"></span>
   <input id="vol" type="range" min="0" max="1" step=".05" value="1" aria-label="Volume"><button id="fs">Full screen</button>
  </div>
 </div>
 <div id="perr" hidden></div>
</div>
<div id="toast" hidden></div>

<script>
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let db,lib=[],tab='home',edit=false,liveList=[],liveSrc='categories/news',liveQ='',Q=null,qi=0,hls=null,objUrl=null;

/* ---------- storage (IndexedDB: items + uploaded video files) ---------- */
function openDB(){return new Promise((ok,no)=>{const r=indexedDB.open('screen-lib',1);r.onupgradeneeded=()=>{r.result.createObjectStore('items',{keyPath:'id'});r.result.createObjectStore('blobs')};r.onsuccess=()=>ok(r.result);r.onerror=()=>no(r.error)})}
function tx(store,mode,fn){return new Promise((ok,no)=>{const t=db.transaction(store,mode),r=fn(t.objectStore(store));t.oncomplete=()=>ok(r&&r.result);t.onerror=()=>no(t.error)})}
const save=i=>tx('items','readwrite',s=>s.put(i));
function toast(m){const t=$('#toast');t.textContent=m;t.hidden=false;clearTimeout(toast.h);toast.h=setTimeout(()=>t.hidden=true,6000)}

/* ---------- helpers ---------- */
function hue(s){let h=0;for(const c of s)h=(h*31+c.charCodeAt(0))%360;return h}
const grad=t=>{const h=hue(t);return `background:linear-gradient(145deg,hsl(${h} 62% 46%),hsl(${(h+45)%360} 70% 18%))`};
const meta=i=>i.type=='movie'?'Movie':`${i.seasons.length} season${i.seasons.length>1?'s':''}, ${i.seasons.reduce((a,s)=>a+s.eps.length,0)} episodes`;
function fix(u){u=u.trim();const m=u.match(/drive\.google\.com\/file\/d\/([^/?#]+)/)||u.match(/drive\.google\.com\/(?:open|uc)\?[^#]*?id=([^&#]+)/);
 if(m)return 'https://drive.usercontent.google.com/download?id='+m[1]+'&export=download&confirm=t';
 if(/dropbox\.com/.test(u)){u=u.replace('www.dropbox.com','dl.dropboxusercontent.com').replace(/([?&])dl=0/,'$1raw=1');if(!/[?&](raw|dl)=1/.test(u))u+=(u.includes('?')?'&':'?')+'raw=1'}
 return u}
const clean=n=>n.replace(/\.[^.]+$/,'').replace(/[._]+/g,' ').trim();
function arm(b,fn){if(b.dataset.a){fn();return}b.dataset.a=1;const o=b.textContent;b.textContent=b.classList.contains('x')?'Delete?':'Tap again to confirm';b.classList.add('arm');setTimeout(()=>{delete b.dataset.a;b.textContent=o;b.classList.remove('arm')},3000)}

/* ---------- views ---------- */
function card(i){return `<div class="card" tabindex="0" onclick="openD('${i.id}')" onkeydown="if(event.key=='Enter')openD('${i.id}')"><button class="x" onclick="event.stopPropagation();arm(this,()=>delItem('${i.id}'))">✕</button><div class="poster" style="${grad(i.title)}"><b>${esc(i.title)}</b></div><small>${meta(i)}</small></div>`}
const row=(t,a)=>a.length?`<h3 class="rt">${t}</h3><div class="rowx">${a.map(card).join('')}</div>`:'';
function render(){
 document.querySelectorAll('.tab').forEach(b=>b.classList.toggle('on',b.dataset.t==tab));
 document.body.classList.toggle('edit',edit);$('#editBtn').textContent=edit?'Done':'Edit';
 const m=$('#main');if(tab=='live')return liveView(m);
 const mv=lib.filter(i=>i.type=='movie'),sh=lib.filter(i=>i.type=='show');let h='';
 if(tab=='home'){
  const f=[...lib].sort((a,b)=>b.added-a.added)[0];
  h+=f?`<div class="hero" style="${grad(f.title)}"><div><small style="color:#fffc">Recently added</small><h1>${esc(f.title)}</h1><p>${meta(f)}</p><div class="btns"><button class="pri" onclick="playItem('${f.id}',${f.seasons[0].n},0)">Play</button><button onclick="openD('${f.id}')">Details</button></div></div></div>`
   :`<div class="hero" style="background:linear-gradient(145deg,#1d3b8a,#14052e)"><div><h1>Your library is empty</h1><p>Add a season from Google Drive or Dropbox links, or upload files from this device. Live TV works right away.</p><div class="btns"><button class="pri" onclick="addDlg()">Add your first title</button><button onclick="go('live')">Watch live TV</button></div></div></div>`;
  h+=row('Movies',mv)+row('TV Shows',sh)}
 else{const a=tab=='movies'?mv:sh;h=`<h1 class="ttl">${tab=='movies'?'Movies':'TV Shows'}</h1>`+(a.length?`<div class="grid">${a.map(card).join('')}</div>`:`<p class="note">Nothing here yet. Use Add to put something in your library.</p>`)}
 m.innerHTML=h}
function go(t){tab=t;render();scrollTo(0,0)}

function openD(id,sn){
 const i=lib.find(x=>x.id==id);if(!i)return;const s=i.seasons.find(x=>x.n==sn)||i.seasons[0];
 let h=`<button class="close" onclick="closeD()">✕</button><div class="dh" style="${grad(i.title)}"><h2>${esc(i.title)}</h2><p>${meta(i)}</p><div class="btns"><button class="pri" onclick="playItem('${i.id}',${s.n},0)">Play</button>${i.type=='show'?`<button onclick="addDlg('${i.id}')">Add season</button>`:''}<button class="dng" onclick="arm(this,()=>delItem('${i.id}'))">Delete ${i.type=='show'?'show':'movie'}</button></div></div>`;
 if(i.type=='show')h+=`<div class="seas">${i.seasons.map(x=>`<button class="${x.n==s.n?'on':''}" onclick="openD('${i.id}',${x.n})">Season ${x.n}</button>`).join('')}<button onclick="addDlg('${i.id}',${s.n})">Add episodes</button><button class="dng" onclick="arm(this,()=>delSeason('${i.id}',${s.n}))">Delete season ${s.n}</button></div>`;
 h+=s.eps.map((e,k)=>`<div class="ep" tabindex="0" onclick="playItem('${i.id}',${s.n},${k})" onkeydown="if(event.key=='Enter')playItem('${i.id}',${s.n},${k})"><span>${k+1}</span><div>${esc(e.t)}<small>${e.b?'Uploaded from this device':'Linked file'}</small></div><small>Play</small></div>`).join('');
 $('#dlg .box').innerHTML=h;$('#dlg').hidden=false}
function closeD(){$('#dlg').hidden=true}

/* ---------- add / delete ---------- */
let addCtx=null;
function addDlg(id,sn){
 const i=id&&lib.find(x=>x.id==id);$('#aType').value=i?i.type:'show';$('#aTitle').value=i?i.title:'';
 $('#aSeason').value=i?(sn||Math.max(...i.seasons.map(s=>s.n))+1):1;$('#aLinks').value='';$('#aFiles').value='';
 $('#aSL').hidden=$('#aType').value=='movie';addCtx=i?{id:i.id,sn:+$('#aSeason').value}:null;closeD();$('#add').hidden=false}
$('#aType').onchange=()=>$('#aSL').hidden=$('#aType').value=='movie';
function closeAdd(){$('#add').hidden=true;$('#aLinks').value='';$('#aFiles').value='';const c=addCtx;addCtx=null;if(c)openD(c.id,c.sn)}
/* ---- make every uploaded file playable ---- */
const playable=f=>new Promise(ok=>{const t=document.createElement('video'),u=URL.createObjectURL(typed(f));let d=0;
 const end=r=>{if(d)return;d=1;clearTimeout(tm);t.onerror=t.onloadedmetadata=null;t.removeAttribute('src');t.load();URL.revokeObjectURL(u);ok(r)};
 const tm=setTimeout(()=>end(true),6000);t.preload='metadata';t.muted=true;t.playsInline=true;t.onloadedmetadata=()=>end(t.videoWidth>0);t.onerror=()=>end(false);t.src=u});
let ffm=null;
async function getFF(){
 if(ffm)return ffm;const B='https://cdn.jsdelivr.net/npm/@ffmpeg/';
 if(!window.FFmpegWASM)await new Promise((ok,no)=>{const e=document.createElement('script');e.src=B+'ffmpeg@0.12.10/dist/umd/ffmpeg.js';e.onload=ok;e.onerror=no;document.head.appendChild(e)});
 const bu=async(u,t)=>URL.createObjectURL(new Blob([await(await fetch(u)).arrayBuffer()],{type:t}));
 const ff=new FFmpegWASM.FFmpeg();ff.on('progress',({progress})=>ff.cb&&ff.cb(progress));
 await ff.load({classWorkerURL:await bu(B+'ffmpeg@0.12.10/dist/umd/814.ffmpeg.js','text/javascript'),coreURL:await bu(B+'core@0.12.6/dist/umd/ffmpeg-core.js','text/javascript'),wasmURL:await bu(B+'core@0.12.6/dist/umd/ffmpeg-core.wasm','application/wasm')});
 return ffm=ff}
async function toMp4(f,full,cb){
 const ff=await getFF();ff.cb=p=>cb&&cb(Math.round(Math.min(1,Math.max(0,p))*100));
 await ff.writeFile('in',new Uint8Array(await f.arrayBuffer()));
 const a=full?['-c:v','libx264','-preset','ultrafast','-crf','26','-c:a','aac']:['-c:v','copy','-c:a','aac'];
 const code=await ff.exec(['-i','in',...a,'-movflags','+faststart','out.mp4']);
 if(code!==0){await ff.deleteFile('in').catch(()=>0);throw new Error('ffmpeg')}
 const d=await ff.readFile('out.mp4');await ff.deleteFile('in').catch(()=>0);await ff.deleteFile('out.mp4').catch(()=>0);
 return new File([d],clean(f.name||'video')+'.mp4',{type:'video/mp4'})}
async function loadMB(){
 if(window.Mediabunny)return window.Mediabunny;
 for(const u of ['mediabunny@1.65.2/dist/bundles/mediabunny.cjs','mediabunny@1.65.2/dist/bundles/mediabunny.min.cjs']){
  try{await new Promise((ok,no)=>{const e=document.createElement('script');e.src='https://cdn.jsdelivr.net/npm/'+u;e.onload=ok;e.onerror=no;document.head.appendChild(e)});if(window.Mediabunny)return window.Mediabunny}catch(e){}}
 throw new Error('mediabunny')}
async function remux(f,cb){
 const M=await loadMB();
 const input=new M.Input({source:new M.BlobSource(f),formats:M.ALL_FORMATS});
 const output=new M.Output({format:new M.Mp4OutputFormat({fastStart:'in-memory'}),target:new M.BufferTarget()});
 const c=await M.Conversion.init({input,output});
 if(!c.isValid)throw new Error('invalid');
 c.onProgress=p=>cb&&cb(Math.round(Math.min(1,p)*100));
 await c.execute();
 return new File([output.target.buffer],clean(f.name||'video')+'.mp4',{type:'video/mp4'})}
async function convertFile(f,cb){
 try{const o=await remux(f,cb);if(await playable(o))return o}catch(e){}
 let o=await toMp4(f,false,cb);if(!(await playable(o)))o=await toMp4(f,true,cb);return o}
async function fixEp(){
 const x=Q&&Q[qi];if(!x||!x.e.b)return;const key=x.e.b;
 try{perr('Converting to MP4… this can take a minute.');
  const f=await tx('blobs','readonly',q=>q.get(key));
  const o=await convertFile(f,n=>perr('Converting… '+n+'%'));
  await tx('blobs','readwrite',q=>q.put(o,key));start();
 }catch(e){perr('Conversion failed. The file may be too big for this device\'s memory, or use a codec this browser can\'t handle. Convert it to MP4 on a computer (VLC or HandBrake) and add it again.',`<div style="margin-top:14px"><button onclick="fixEp()">Try again</button></div>`)}}
async function submitAdd(){
 const type=$('#aType').value,title=$('#aTitle').value.trim();
 const links=$('#aLinks').value.split('\n').map(x=>x.trim()).filter(Boolean);
 const files=[...$('#aFiles').files].sort((a,b)=>a.name.localeCompare(b.name,undefined,{numeric:true}));
 if(!title)return toast('Enter a title');if(!links.length&&!files.length)return toast('Add links or choose video files');
 const b=$('#aGo');b.disabled=true;b.textContent='Saving…';
 try{
  const n0=type=='movie'?1:Math.max(1,parseInt($('#aSeason').value)||1),ex=lib.find(x=>x.type==type&&x.title.toLowerCase()==title.toLowerCase()),off=((ex&&ex.seasons.find(x=>x.n==n0))||{eps:[]}).eps.length,eps=[];
  for(const l of links){let t=null,u=l;if(l.includes('|')){const p=l.split('|');t=p[0].trim();u=p.slice(1).join('|')}eps.push({t:t||(type=='movie'?(eps.length?'Part '+(eps.length+1):title):'Episode '+(off+eps.length+1)),u:fix(u)})}
  const bad=[];
  for(const f of files){
   let blob=f;
   if(!(await playable(f))){
    try{b.textContent='Preparing converter…';
     blob=await convertFile(f,n=>b.textContent=`Converting ${clean(f.name)} ${n}%`);
    }catch(e){bad.push(f.name);continue}}
   b.textContent='Saving…';const k=crypto.randomUUID();await tx('blobs','readwrite',s=>s.put(blob,k));eps.push({t:clean(f.name),b:k})}
  if(!eps.length){toast(bad.length?`Couldn't add ${bad.join(', ')}. The format isn't supported here and it couldn't be converted. Use the downloadable file, or convert to MP4 first.`:'Nothing to add');b.disabled=false;b.textContent='Add to library';return}
  const n=type=='movie'?1:Math.max(1,parseInt($('#aSeason').value)||1);
  let it=lib.find(x=>x.type==type&&x.title.toLowerCase()==title.toLowerCase());
  if(!it){it={id:crypto.randomUUID(),type,title,added:Date.now(),seasons:[]};lib.push(it)}
  const s=it.seasons.find(x=>x.n==n);if(s)s.eps.push(...eps);else it.seasons.push({n,eps});
  it.seasons.sort((a,c)=>a.n-c.n);it.added=Date.now();await save(it);
  $('#add').hidden=true;const c=addCtx;addCtx=null;if(c)setTimeout(()=>openD(it.id,n),0);toast(`Added ${eps.length} ${eps.length>1?'files':'file'} to ${title}`+(bad.length?`. Skipped ${bad.join(', ')}: unsupported format that couldn't be converted.`:''));render();
 }catch(e){toast('Could not save. Your browser may be out of storage space.')}
 b.disabled=false;b.textContent='Add to library'}
async function dropBlobs(eps){for(const e of eps)if(e.b)await tx('blobs','readwrite',s=>s.delete(e.b))}
async function delItem(id){const i=lib.find(x=>x.id==id);if(!i)return;for(const s of i.seasons)await dropBlobs(s.eps);await tx('items','readwrite',s=>s.delete(id));lib=lib.filter(x=>x.id!=id);closeD();render();toast(`Deleted ${i.title}`)}
async function delSeason(id,n){const i=lib.find(x=>x.id==id),s=i.seasons.find(x=>x.n==n);if(i.seasons.length==1)return delItem(id);await dropBlobs(s.eps);i.seasons=i.seasons.filter(x=>x.n!=n);await save(i);openD(id);render();toast(`Deleted season ${n}`)}

/* ---------- live TV (iptv-org playlists) ---------- */
const CATS=['general','news','sports','movies','entertainment','kids','music','documentary','comedy','series','culture','science','education','lifestyle','weather'];
const CTRY=[['us','United States'],['gb','United Kingdom'],['ca','Canada'],['au','Australia'],['in','India'],['de','Germany'],['fr','France'],['es','Spain'],['it','Italy'],['br','Brazil'],['mx','Mexico'],['jp','Japan'],['kr','South Korea'],['za','South Africa'],['ng','Nigeria'],['ae','UAE']];
function parseM3U(t){const o=[],L=t.split(/\r?\n/);for(let i=0;i<L.length;i++){if(L[i].startsWith('#EXTINF')){const n=L[i].split(',').pop().trim(),logo=(L[i].match(/tvg-logo="([^"]*)"/)||[])[1]||'',g=(L[i].match(/group-title="([^"]*)"/)||[])[1]||'';let j=i+1;while(L[j]!==undefined&&L[j].startsWith('#'))j++;if(L[j])o.push({n,logo,g,u:L[j].trim()})}}return o}
function liveView(m){
 m.innerHTML=`<h1 class="ttl">Live TV</h1><div class="lbar"><select id="lsrc"><optgroup label="Categories">${CATS.map(c=>`<option value="categories/${c}">${c[0].toUpperCase()+c.slice(1)}</option>`).join('')}</optgroup><optgroup label="Countries">${CTRY.map(c=>`<option value="countries/${c[0]}">${c[1]}</option>`).join('')}</optgroup></select><button onclick="loadLive()">Load channels</button><input id="lq" type="search" placeholder="Search channels" value="${esc(liveQ)}"></div><div class="lbar"><input id="lcu" placeholder="Or paste any .m3u playlist link"><button onclick="loadLive(true)">Load link</button></div><div id="lst" class="grid"></div><p class="note">Channels come from the free iptv-org playlists. Some streams are offline or block browsers. If one doesn't start, try another.</p>`;
 $('#lsrc').value=liveSrc;$('#lsrc').onchange=e=>{liveSrc=e.target.value;loadLive()};$('#lq').oninput=e=>{liveQ=e.target.value;liveGrid()};
 liveList.length?liveGrid():loadLive()}
async function loadLive(custom){
 const u=custom?$('#lcu').value.trim():`https://iptv-org.github.io/iptv/${liveSrc}.m3u`;if(!u)return;
 $('#lst').innerHTML='<p class="note">Loading channels…</p>';
 try{const r=await fetch(u);if(!r.ok)throw 0;liveList=parseM3U(await r.text());liveGrid()}
 catch(e){$('#lst').innerHTML='<p class="note">Couldn\'t load that playlist. Check your connection, or the link allows browser access.</p>'}}
function liveGrid(){
 const q=liveQ.toLowerCase(),a=liveList.map((c,i)=>({c,i})).filter(x=>!q||x.c.n.toLowerCase().includes(q)).slice(0,300);
 $('#lst').innerHTML=a.length?a.map(({c,i})=>`<div class="card chan" tabindex="0" onclick="playLive(${i})" onkeydown="if(event.key=='Enter')playLive(${i})"><div class="poster">${c.logo?`<img src="${esc(c.logo)}" alt="" loading="lazy" onerror="this.replaceWith(document.createTextNode(''))">`:''}<b ${c.logo?'hidden':''}>${esc(c.n)}</b></div><small>${esc(c.n)}${c.g?' · '+esc(c.g):''}</small></div>`).join(''):'<p class="note">No channels match.</p>'}

/* ---------- player ---------- */
let v=$('#v');const pl=$('#pl');let tok=0,back=null;
function mkVideo(){const o=v,n=document.createElement('video');n.id='v';n.playsInline=true;o.onerror=o.onended=o.onplay=o.onpause=o.ontimeupdate=o.onclick=null;o.pause();o.removeAttribute('src');o.load();o.replaceWith(n);v=n;bind();v.volume=+$('#vol').value}
function cleanup(){if(hls){hls.destroy();hls=null}mkVideo();if(objUrl){URL.revokeObjectURL(objUrl);objUrl=null}}
function perr(m,h){const e=$('#perr');e.hidden=!m;e.textContent=m||'';if(h)e.insertAdjacentHTML('beforeend',h)}
function load(src,live){
 tok++;cleanup();perr('');pl.classList.toggle('live',!!live);
 if(live||/\.m3u8(\?|$)/i.test(src)){
  if(window.Hls&&Hls.isSupported()){hls=new Hls();hls.loadSource(src);hls.attachMedia(v);hls.on(Hls.Events.ERROR,(_,d)=>{if(d.fatal)perr('This stream isn\'t available right now. Try another channel.')})}
  else v.src=src}
 else v.src=src;
 v.play().catch(()=>{})}
function bind(){v.onerror=onVErr;v.ontimeupdate=onTime;v.onended=()=>nextEp();v.onplay=v.onpause=()=>$('#pp').textContent=v.paused?'Play':'Pause';v.onclick=tog}
function onVErr(){if(hls||!v.getAttribute('src'))return;
 const x=Q&&Q[qi];
 if(x&&x.e.b&&!x.tried){x.tried=1;fixEp();return}
 if(x&&x.e.b)perr('This file is in a format your browser can\'t play.',`<div style="margin-top:14px"><button class="pri" onclick="fixEp()">Convert this file to MP4</button></div>`);
 else if(objUrl)perr('This browser can\'t play this file. Add it to the library and it will be converted, or convert it to MP4 with VLC or HandBrake.');
 else perr('This link can\'t be played. Make sure it is shared as "Anyone with the link" and points to the video file itself. Links can\'t be converted, so use MP4 or WebM.')}
const typed=b=>{const t={mp4:'video/mp4',m4v:'video/mp4',mov:'video/mp4',webm:'video/webm',mkv:'video/webm',ogv:'video/ogg'}[(b.name||'').split('.').pop().toLowerCase()];return new Blob([b],{type:t||b.type||'video/mp4'})};
/* quick play: no library needed */
function quickFile(f){if(!f)return;Q=null;pl.hidden=false;$('#ptitle').textContent=clean(f.name);$('#nx').hidden=true;const u=URL.createObjectURL(typed(f));load(u,false);objUrl=u;wake()}
function quickLink(){$('#qlu').value='';$('#ql').hidden=false;$('#qlu').focus()}
function quickGo(){const u=$('#qlu').value.trim();if(!u)return;$('#ql').hidden=true;Q=null;pl.hidden=false;$('#ptitle').textContent='Link';$('#nx').hidden=true;load(fix(u),false);wake()}
function playItem(id,sn,k){
 const i=lib.find(x=>x.id==id),flat=[];
 i.seasons.forEach(s=>s.eps.forEach((e,j)=>flat.push({e,s:s.n,j,t:i.type=='show'?`${i.title}, S${s.n} E${j+1}: ${e.t}`:(s.eps.length>1?`${i.title}: ${e.t}`:i.title)})));
 back={id,sn};Q=flat;qi=Math.max(0,flat.findIndex(x=>x.s==sn&&x.j==k));start()}
async function start(){
 const my=++tok,x=Q[qi];if(back)back.sn=x.s;pl.hidden=false;closeD();$('#ptitle').textContent=x.t;$('#nx').hidden=qi>=Q.length-1;let src=x.e.u&&fix(x.e.u);
 if(x.e.b){const b=await tx('blobs','readonly',s=>s.get(x.e.b));if(my!=tok)return;if(!b){pl.classList.remove('live');return perr('This uploaded file is missing from storage.')}src=URL.createObjectURL(typed(b))}
 load(src,false);if(x.e.b)objUrl=src;wake()}
function playLive(i){const c=liveList[i];Q=null;pl.hidden=false;$('#ptitle').textContent=c.n;$('#nx').hidden=true;load(c.u,true);wake()}
function nextEp(){if(Q&&qi<Q.length-1){qi++;start()}}
function closeP(){const b=Q&&back;tok++;if(document.fullscreenElement)document.exitFullscreen().catch(()=>{});cleanup();perr('');pl.hidden=true;pl.classList.remove('idle','live');$('#seek').value=0;$('#tm').textContent='';$('#pp').textContent='Pause';clearTimeout(idle);if(b)openD(b.id,b.sn)}
const skip=d=>v.currentTime=Math.max(0,Math.min(v.duration||1e9,v.currentTime+d));
const tf=s=>{s=Math.floor(s||0);const h=Math.floor(s/3600),m=Math.floor(s%3600/60),c=s%60;return(h?h+':'+String(m).padStart(2,'0'):m)+':'+String(c).padStart(2,'0')};
function onTime(){const s=$('#seek');s.max=v.duration||0;s.value=v.currentTime;$('#tm').textContent=`${tf(v.currentTime)} / ${tf(v.duration)}`}
$('#seek').oninput=e=>v.currentTime=e.target.value;$('#vol').oninput=e=>v.volume=e.target.value;
const tog=()=>v.paused?v.play():v.pause();$('#pp').onclick=tog;
$('#fs').onclick=()=>{if(document.fullscreenElement)document.exitFullscreen();else if(pl.requestFullscreen)pl.requestFullscreen();else if(v.webkitEnterFullscreen)v.webkitEnterFullscreen()};
bind();$('#ct').onclick=e=>{if(e.target.id=='ct')tog()};
var idle;function wake(){pl.classList.remove('idle');clearTimeout(idle);idle=setTimeout(()=>{if(!v.paused)pl.classList.add('idle')},3000)}
['mousemove','touchstart','keydown'].forEach(e=>pl.addEventListener(e,wake));
document.addEventListener('keydown',e=>{
 if(pl.hidden||/INPUT|TEXTAREA/.test(e.target.tagName)&&e.key!='Escape')return;
 if(e.key==' '||e.key=='k'){e.preventDefault();tog()}else if(e.key=='ArrowRight')skip(10);else if(e.key=='ArrowLeft')skip(-10);
 else if(e.key=='f')$('#fs').click();else if(e.key=='n')nextEp();else if(e.key=='Escape'&&!document.fullscreenElement)closeP()});

/* ---------- boot ---------- */
document.querySelectorAll('.tab').forEach(b=>b.onclick=()=>go(b.dataset.t));
$('#editBtn').onclick=()=>{edit=!edit;render()};
openDB().then(async d=>{db=d;lib=await tx('items','readonly',s=>s.getAll());render()})
 .catch(()=>{render();toast('Library storage is unavailable in this browser mode.')});
</script>
</body></html>
```
  
![Sketch](Attachments/7201B2B8-AEB7-4F88-BB22-3DF10E7D215D.png)  
