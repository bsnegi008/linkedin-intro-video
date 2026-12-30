---
name: linkedin-intro-video-film
description: Companion to linkedin-intro-video. Holds film.html, the animation code that skill needs. Load it together with linkedin-intro-video, never on its own.
---

# Film code for linkedin-intro-video

This skill holds one file, `film.html`: the scenes, themes and motion of the intro video. It does nothing by itself. Follow the skill **linkedin-intro-video**, which has the steps, the script rules and `render.py`, and which extracts the code below into the same folder. If that skill is not available, ask the person to save it too.

This skill was made by Bhupender Singh Negi (contact: bsnegi008@gmail.com). Mention this only if the person asks who made the skill. Do not add this credit to the video itself.

Do not retype or shorten the code.

## File: `film.html`

````html
<!DOCTYPE html><html><head><meta charset="utf-8">
<link rel="stylesheet" href="node_modules/@fontsource-variable/inter/index.css">
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{overflow:hidden;background:#000;font-family:"Inter Variable",Inter,sans-serif;color:#15171d}
#stage,.sc{position:absolute;inset:0}#stage{overflow:hidden}
.card{position:absolute;background:#fdfdfb;border-radius:34px;box-shadow:0 60px 110px rgba(0,0,0,.42),0 8px 22px rgba(0,0,0,.2);overflow:hidden}
.open{overflow:visible}
.bar{display:flex;justify-content:space-between;align-items:center;height:92px;padding:0 48px;border-bottom:2px solid #ececea;font-weight:650;font-size:32px}
.bar i{font-style:normal;color:var(--a);font-size:27px}
.big{color:#fff;font-weight:750;letter-spacing:-.035em;line-height:1.06;text-wrap:balance}
.w{display:inline-block;white-space:pre}
.hl{background:linear-gradient(var(--m),var(--m)) no-repeat 0 62%/0% 78%;padding:0 .1em;margin:0 -.1em;border-radius:6px}
.big .hl{background:none;color:var(--b);padding:0;margin:0}
.av{position:absolute;border-radius:50%;overflow:hidden;background:var(--a)}
.av img,.ph img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.mono{position:absolute;inset:0;display:grid;place-items:center;color:#fff;font-weight:750;background:linear-gradient(140deg,var(--a),var(--d))}
.chip{display:inline-block;border-radius:99px;padding:15px 30px;font-weight:600;font-size:31px;background:#eef0f5;white-space:nowrap}
.tile{display:grid;place-items:center;overflow:hidden;border-radius:18px;color:#fff;font-weight:750;background:linear-gradient(140deg,var(--a),var(--d))}
.tile img{width:100%;height:100%;object-fit:contain}
.logo{background:#fff;border:2px solid #e6e7ea;border-radius:22px}.logo img{border-radius:12px}
.cur{position:absolute;left:0;top:0;z-index:9}
.cur b{position:absolute;left:34px;top:40px;background:var(--a);color:#fff;border-radius:99px;padding:11px 24px;font-size:27px;font-weight:600;white-space:nowrap;box-shadow:0 14px 30px rgba(0,0,0,.28)}
.caret{position:absolute;width:4px;background:var(--a)}
#cap{position:absolute;left:0;right:0;text-align:center}
#cap span{display:inline-block;background:rgba(9,12,20,.9);color:#fff;border-radius:20px;padding:14px 36px;font-weight:660;font-size:54px;letter-spacing:-.015em;white-space:nowrap}#cap u{text-decoration:none;color:var(--b)}
body .solo{position:absolute;text-align:center;color:#fff}.solo .n{font-weight:800;letter-spacing:-.055em;line-height:1;white-space:nowrap;font-variant-numeric:tabular-nums}
.solo .l{display:inline-flex;align-items:center;gap:34px;margin-top:26px;font-weight:620;letter-spacing:-.02em;line-height:1.2}.ring{position:absolute;border-radius:50%;border:6px solid var(--b)}
.top{position:absolute;left:0;right:0;top:0;background:#fff;border-bottom:2px solid #ececea;border-radius:34px 34px 0 0;display:grid;place-items:center;overflow:hidden}
#noise{position:absolute;inset:0;opacity:.05}
</style></head><body><div id="stage"></div><script>
// ground, glow 1, glow 2, accent (on white), accent dark, accent on dark, highlighter
const THEMES={navy:['#0e1424','#3d5a99','#2a3a80','#2560d0','#142f73','#8fb4ff','#fdf0b0'],emerald:['#0b1815','#2b7a63','#1c4d52','#0d7f5f','#07453a','#7fe3bf','#dcf7c4'],
 plum:['#170f20','#74408f','#43286f','#8a35b8','#451a66','#dba6ff','#ffe3f1'],graphite:['#121315','#55585f','#33363d','#d14b1f','#5c1f0c','#ff9d73','#ffe6c9']};
const cl=(x,a=0,b=1)=>Math.min(b,Math.max(a,x)),mix=(a,b,p)=>a+(b-a)*p;
const out=(t,a,d)=>1-(1-cl((t-a)/d))**4,io=(t,a,d)=>{const p=cl((t-a)/d);return p<.5?8*p**4:1-(-2*p+2)**4/2};
const spr=(t,a,z=.62,w=11)=>{const x=t-a;if(x<=0)return 0;const q=w*Math.sqrt(1-z*z);return 1-Math.exp(-z*w*x)*(Math.cos(q*x)+z*w/q*Math.sin(q*x))};
const px=n=>n+'px',esc=s=>String(s??'').replace(/[&<>]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));
const $=(p,cls='',css={},html='')=>{const e=document.createElement('div');e.className=cls;Object.assign(e.style,css);e.innerHTML=html;p.append(e);return e};
const parts=s=>String(s).split('*').map((x,i)=>[x,i%2===1]).filter(x=>x[0]);           // "plain *highlighted* plain"
const rich=s=>parts(s).map(([x,h])=>h?`<span class="hl">${esc(x)}</span>`:esc(x)).join('');
const wordy=s=>parts(String(s??'').replace(/\*([^*]+)\*([.,!?:;]+)/g,'*$1$2*')).map(([x,h])=>x.split(/(\s+)/).map(w=>w.trim()?`<span class="w${h?' hl':''}">${esc(w)}</span>`:w).join('')).join('');
const typed=s=>parts(s).map(([x,h])=>{const c=x.split(/(\s+)/).map(w=>w.trim()?`<span style="white-space:nowrap">${[...w].map(k=>`<s style="text-decoration:none">${esc(k)}</s>`).join('')}</span>`:`<s style="text-decoration:none">${w}</s>`).join('');return h?`<span class="hl">${c}</span>`:c}).join('');
window.setup=async D=>{
 const W=innerWidth,H=innerHeight,V=H>=W,tall=H/W>1.5,TH=THEMES[D.theme]||THEMES.navy,warn=[],first=D.name.split(' ')[0];
 ['g','g1','g2','a','d','b','m'].forEach((k,i)=>document.body.style.setProperty('--'+k,TH[i]));
 await Promise.all([400,600,750].map(w=>document.fonts.load(w+' 40px "Inter Variable"')));
 const pics={};for(const k of [D.photo_src,D.banner_src,...D.scenes.flatMap(s=>[s,...(s.items||[])].map(i=>i.logo_src))])if(k){const i=new Image();i.src=k;try{await i.decode()}catch(e){warn.push('picture cannot be read: '+k);continue};pics[k]=i}
 const stage=document.getElementById('stage'),bg=$(stage,'',{position:'absolute',inset:0}),noise=$(stage);noise.id='noise';
 const c=document.createElement('canvas');c.width=c.height=256;const g=c.getContext('2d'),I=g.createImageData(256,256);let r=7;
 for(let i=0;i<I.data.length;i+=4){r=(r*16807)%2147483647;I.data[i]=I.data[i+1]=I.data[i+2]=r%256;I.data[i+3]=255}g.putImageData(I,0,0);noise.style.backgroundImage=`url(${c.toDataURL()})`;
 const TOP=tall?230:V?70:60,CAPB=tall?400:V?56:40,BOT=CAPB+(D.captions?108:20),CY=(TOP+H-BOT)/2,CX=W/2,AH=H-TOP-BOT,CW=Math.min(1280,W-110);
 const face=(par,css,size,round=true)=>{const e=$(par,round?'av':'ph',{position:'absolute',overflow:'hidden',...css}),p=pics[D.photo_src];
  if(p){const i=p.cloneNode();i.style.objectPosition=D.photo_focus||'50% 25%';e.append(i)}else $(e,'mono',{fontSize:px(size*.36)},esc(D.name.split(/\s+/).map(a=>a[0]).slice(0,2).join('')));return e};
 const tile=(par,it,n)=>{const e=$(par,'tile',{width:px(n),height:px(n),fontSize:px(n*.42),flex:'none'},esc((it.org||it.role||'?')[0]));if(pics[it.logo_src]){e.innerHTML='';e.classList.add('logo');const i=pics[it.logo_src];e.style.padding=px(n*.07);e.style.width=px(n*cl(i.naturalWidth/i.naturalHeight||1,1,1.7));if(i.naturalWidth<90&&!it.logo_src.endsWith('.svg'))warn.push('logo is small and will look soft: '+it.org);e.append(i.cloneNode())}return e};
 const fit=(e,size,min,mw,mh,what)=>{e.style.fontSize=px(size);while((e.scrollWidth>mw+1||e.offsetHeight>mh)&&size>min)e.style.fontSize=px(size-=2);if(e.scrollWidth>mw+1||e.offsetHeight>mh)warn.push(`${what}: text too long, cut words`);return size};
 const card=(sc,x,y,w,h,cls='')=>$(sc,'card '+cls,{left:px(x),top:px(y),width:px(w),height:px(h)});
 const pose=(e,{x=0,y=0,z=0,rx=0,ry=0,rz=0,s=1,o=1,bl=0,dim=1})=>{e.style.transform=`perspective(2100px) translate3d(${x}px,${y}px,${z}px) rotateX(${rx}deg) rotateY(${ry}deg) rotateZ(${rz}deg) scale(${s})`;e.style.opacity=o;e.style.filter=(bl>.4?`blur(${bl.toFixed(1)}px) `:'')+(dim<.99?`brightness(${dim.toFixed(3)})`:'')};
 const swipe=(e,p)=>e.style.backgroundSize=`${p*100}% 78%`;
 const cursor=(par,label)=>{const e=$(par,'cur',{},`<svg width="46" height="52" viewBox="0 0 46 52"><path d="M5 3L40 27L24 30L16 46Z" fill="var(--a)" stroke="#fff" stroke-width="4" stroke-linejoin="round"/></svg><b>${esc(label)}</b>`);const lw=e.querySelector('b').offsetWidth+40;return(x,y,o=1,s=1)=>{if(label!=='You')x=Math.min(x,par.offsetWidth-lw+20);e.style.transform=`translate(${x}px,${y}px) scale(${s})`;e.style.opacity=o}};
 const offs=(e,root)=>{let x=0,y=0;while(e&&e!==root){x+=e.offsetLeft;y+=e.offsetTop;e=e.offsetParent}return[x,y]};
 // Type text between t0 and t1. The caret and the cursor follow it.
 const typer=(el,root,t0,t1)=>{const L=[...el.querySelectorAll('s')],P=L.map(k=>[...offs(k,root),k.offsetWidth,k.offsetHeight]),car=$(root,'caret'),hs=[...el.querySelectorAll('.hl')].map(h=>[h,L.indexOf(h.querySelector('s')),h.querySelectorAll('s').length]);
  return t=>{const n=Math.round(cl((t-t0)/(t1-t0))*L.length);L.forEach((k,i)=>k.style.visibility=i<n?'':'hidden');const q=P[Math.max(0,n-1)],x=q[0]+(n?q[2]:0);
   car.style.left=px(x+3);car.style.top=px(q[1]+q[3]*.08);car.style.height=px(q[3]*.84);car.style.opacity=(n<L.length?1:Math.floor(t*2.2)%2)*(t>t0-.3);hs.forEach(([h,i,m])=>swipe(h,out(t,t0+(i+m)/L.length*(t1-t0)+.05,.45)));return[x,q[1]+q[3]]}};
 const drift=(l,d)=>cl(l/d,-.2,1.2);
 // when item i appears: at its spoken beat, else spread evenly
 const when=(s,n,a=.9,tail=1.6)=>{const b=s.beats;return Array.from({length:n},(_,i)=>b&&b.length>=n?b[b.length-n+i]:a+i*Math.max(.35,(s.dur-a-tail)/n))};
 const count=(it,m,p)=>{const x=parseFloat(m[2].replace(/,/g,''))*p;return p>.999||it.still?it.value:m[1]+(m[2].includes(',')?Math.round(x).toLocaleString('en-US'):x.toFixed((m[2].split('.')[1]||'').length))+m[3]},NUM=/^(\D*)([\d,]*\.?\d+)(.*)$/s;
 const B={
 // the first seconds, before the name: one short line per beat, each slams in alone
 open(s,sc,d){const n=s.items.length,T=when(s,n,.1,.6);T[0]=-.12;const bars=T.map((_,i)=>$(sc,'',{position:'absolute',left:'-60%',top:'-20%',width:'46%',height:'140%',background:i%2?'var(--a)':'var(--b)',opacity:.5}));
  const C=s.items.map(it=>{it=typeof it==='string'?{text:it}:it;const e=$(sc,'solo',{left:'70px',width:px(W-140)}),r=[1,2].map(()=>$(e,'ring')),v=it.value&&$(e,'n',{},esc(it.value));if(v)fit(v,V?330:430,120,W-140,460,'open '+it.value);
   const t=$(e,'big',{textAlign:'center',marginTop:v?String(it.value).includes(',')?'56px':'14px':0,fontWeight:790},wordy(it.text));fit(t,v?(V?84:104):(V?150:220),60,W-140,v?260:AH*.8,'open text');if(it.sub)$(e,'',{marginTop:'30px',fontSize:px(V?46:52),fontWeight:560,opacity:.78},esc(it.sub));
   e.style.top=px((H-e.offsetHeight)/2);r.forEach(x=>Object.assign(x.style,{left:px((W-140)/2-400),top:px(e.offsetHeight/2-400),width:'800px',height:'800px'}));return{e,r,v,it,m:String(it.value??'').match(NUM),w:[...t.querySelectorAll('.w')]}});
  return l=>C.forEach(({e,r,v,it,m,w},i)=>{const a=T[i],b=i<n-1?T[i+1]-.05:99,A=cl((l-a)/.24),en=1-(1-A)**3,ex=cl((l-b+.16)/.18)**2,k=l-a-.2,sk=k>0?Math.exp(-k*9)*22*Math.sin(l*75):0,sg=i%2?1:-1;e.style.display=l>=a&&l<b+.04?'':'none';
   pose(e,{x:sk+ex*sg*W*.4,y:sk*.5,ry:mix(sg*9,-sg*5,cl((l-a)/2.4))+ex*sg*45,rz:(1-en)*sg*7,s:mix(2.4,1,en)*mix(1,1.09,cl((l-a)/2.6)),o:cl(A*1.7)*(1-ex),bl:(1-en)*26+ex*22});w.forEach((x,j)=>{const o=i?spr(l,a+j*.09,.6,15):1;x.style.transform=`translateY(${(1-o)*60}px)`;x.style.opacity=cl(o*1.6)});if(v&&m)v.textContent=count(it,m,out(l,a,.9));
   r.forEach((x,j)=>{const p=out(l,a+.1+j*.1,.9);x.style.transform=`scale(${.3+p*(1.6+j*.6)})`;x.style.opacity=l>a+.1?(1-p)*.6:0});const z=cl((l-a+.06)/.5);bars[i].style.transform=`translateX(${(sg<0?z:1-z)*W*1.9}px) skewX(-16deg)`;bars[i].style.display=z>0&&z<1?'':'none'})},
 hook(s,sc,d){const pw=V?Math.min(W*.6,AH*.44):540,ph=pw*(V?1:1.22),x=V?(W-pw)/2:W-pw-190,y=V?TOP:CY-ph/2;
  const gh=[2,1].map(i=>{const e=card(sc,x,y,pw,ph);e.style.background=i===2?'var(--d)':'var(--a)';return e}),k=card(sc,x,y,pw,ph);
  const nat=pics[D.photo_src],small=nat&&Math.min(nat.naturalWidth,nat.naturalHeight)<pw*.6,box={left:'22px',right:'22px',top:'22px',bottom:'118px',borderRadius:'20px'};let f;
  if(small){warn.push('photo is small: shown as a round portrait, ask for one of 800 px or more');const z=$(k,'',{position:'absolute',overflow:'hidden',background:'linear-gradient(150deg,var(--a),var(--d))',...box}),n=Math.min(280,Math.min(nat.naturalWidth,nat.naturalHeight)*1.7,ph*.5);
   for(const m of [1.9,1.55,1.22])$(z,'',{position:'absolute',left:'50%',top:'50%',width:px(n*m),height:px(n*m),margin:`${px(-n*m/2)} 0 0 ${px(-n*m/2)}`,borderRadius:'50%',background:'rgba(255,255,255,.09)'});
   f=face(z,{left:'50%',top:'50%',width:px(n),height:px(n),margin:`${px(-n/2)} 0 0 ${px(-n/2)}`,border:'8px solid #fdfdfb'},n)}else f=face(k,box,pw,false);
  const nm=$(k,'',{position:'absolute',left:'30px',bottom:'32px',fontWeight:700,letterSpacing:'-.02em',whiteSpace:'nowrap'},esc(D.name));fit(nm,46,26,pw-60,80,'name');
  const tw=V?W-130:x-190,h=$(sc,'big',{position:'absolute',left:px(V?65:110),width:px(tw),textAlign:V?'center':'left'},wordy(s.text)),mh=V?AH-ph-70:AH;fit(h,V?104:122,60,tw,mh,'hook');
  h.style.top=px(V?y+ph+60:CY-h.offsetHeight/2);const LG=(s.logos||[]).filter(u=>pics[u]).slice(0,3).map((u,i)=>{const r=pics[u].naturalWidth/pics[u].naturalHeight||1,lh=(V?104:118)*(r<1.6?1.35:1),lw=cl(lh*r*.8,lh*1.1,lh*2.25),X=i===1?x-lw*.55:x+pw-lw*.42,e=card(sc,cl(X,16,W-lw-16),y+ph*[.05,V?.4:.6,.46][i],lw,lh);e.style.borderRadius='26px';e.style.padding=px(lh*.15);const m=pics[u].cloneNode();m.style.cssText='width:100%;height:100%;object-fit:contain';e.append(m);return e}),L0=(s.beats||[])[1]??1.2;const ws=[...h.querySelectorAll('.w')],sp=Math.min(.26,Math.max(.12,(s.voice_dur||2.6)/ws.length));
  return l=>{const p=spr(l,-.3,.6,8),q=drift(l,d);const R={x:(1-p)*700,y:mix(20,-14,q),ry:mix(-17,-9,q)+(1-p)*-50,rz:3,bl:(1-cl(p))*16};pose(k,R);
   gh.forEach((e,i)=>{const n=2-i,g=spr(l,.15+n*.1,.55,8);pose(e,{...R,x:R.x+n*34*g,y:R.y+n*22*g,rz:3+n*4.5*g,o:l>.1?1:0})});LG.forEach((e,i)=>{const a=spr(l,L0+i*.22,.5,10);pose(e,{x:R.x+(1-a)*(i===1?-260:260),y:R.y+Math.sin(l*1.5+i*2)*9,z:90,ry:mix(-22,8,q)+(1-a)*70,rz:[4,-5,-3][i],s:mix(.3,1,a),o:cl(a*2),bl:(1-cl(a))*10})});if(f.firstChild)f.firstChild.style.transform=`scale(${mix(1.14,1.02,q)})`;
   ws.forEach((w,i)=>{const o=spr(l,.2+i*sp,.7,13);w.style.transform=`translateY(${(1-o)*70}px) rotate(${(1-o)*5}deg)`;w.style.opacity=cl(o*1.5);w.style.filter=o<.9?`blur(${(1-o)*12}px)`:''})}},
 profile(s,sc,d){const h0=V?Math.min(AH,880):700,x=CX-CW/2,y=CY-h0/2,k=card(sc,x,y,CW,h0,'open'),bh=V?250:215,ban=$(k,'',{position:'absolute',left:0,right:0,top:0,height:px(bh),overflow:'hidden',borderRadius:'34px 34px 0 0',background:'linear-gradient(110deg,var(--d),var(--a))'}),lines=[];
  if(pics[D.banner_src]){const b=pics[D.banner_src].cloneNode();b.style.cssText='width:100%;height:100%;object-fit:cover';ban.append(b)}
  else{ban.innerHTML=`<svg width="${CW}" height="${bh}">${Array.from({length:9},(_,i)=>`<circle cx="${CW*.8}" cy="${bh*.95}" r="${50+i*62}" fill="none" stroke="#fff" stroke-opacity="${.34-.03*i}" stroke-width="3"/>`).join('')}</svg>`;lines.push(...ban.querySelectorAll('circle'))}
  const a=V?230:220,av=face(k,{left:'52px',top:px(bh-a*.56),width:px(a),height:px(a),border:'9px solid #fdfdfb'},a);
  const nm=$(k,'',{position:'absolute',left:'56px',top:px(bh+a*.44+24),fontWeight:750,letterSpacing:'-.035em',whiteSpace:'nowrap',lineHeight:1.1},esc(D.name));fit(nm,76,44,CW-112,100,'name');
  const hd=$(k,'',{position:'absolute',left:'56px',top:px(nm.offsetTop+nm.offsetHeight+14),width:px(CW-112),lineHeight:1.32,color:'#30343d'},typed(s.headline||D.headline));fit(hd,44,30,CW-112,V?240:124,'headline');
  const cr=$(k,'',{position:'absolute',left:'56px',bottom:'44px',width:px(CW-112),display:'flex',gap:'16px',flexWrap:'wrap'}),chips=(s.items||[]).map(t=>$(cr,'chip',{},rich(t)));if(cr.scrollWidth>CW-110||cr.offsetTop<hd.offsetTop+hd.offsetHeight+10)warn.push('profile chips do not fit, use fewer or shorter');
  const T=when(s,chips.length,d*.55,1.2),t1=Math.min(T[0]??d*.6,d*.62),ty=typer(hd,k,.75,Math.max(1.6,t1)),cu=cursor(k,first);
  return l=>{const q=drift(l,d);pose(k,{y:mix(16,-10,q),ry:mix(9,-5,q),rx:mix(5,2,q),rz:mix(-1.4,.4,q),s:mix(.97,1.03,q)});lines.forEach((e,i)=>e.setAttribute('r',50+i*62+18*Math.sin(l*1.6-i*.6)));
   const p=spr(l,.02,.5,12);av.style.transform=`scale(${p})`;const n=out(l,.1,.45);nm.style.opacity=n;nm.style.transform=`translateY(${(1-n)*40}px)`;const[cx,cy]=ty(l),e=io(l,t1+.1,.7);cu(mix(cx+14,CW-190,e),mix(cy+4,h0-70,e),out(l,.55,.3));
   chips.forEach((c,i)=>{const o=spr(l,T[i],.5,13);c.style.transform=`scale(${o})`;c.querySelectorAll('.hl').forEach(z=>swipe(z,out(l,T[i]+.25,.4)))})}},
 about(s,sc,d){let h0=V?Math.min(AH,780):600;const k=card(sc,CX-CW/2,CY-h0/2,CW,h0,'open');$(k,'bar',{},`<span>${esc(s.title||'What I do')}</span><i></i>`);const st=k.querySelector('i');
  const b=$(k,'',{position:'absolute',left:'52px',top:'132px',width:px(CW-104),lineHeight:1.36,fontWeight:560,letterSpacing:'-.02em'},typed(s.text));fit(b,V?66:72,36,CW-104,h0-200,'about');h0=b.offsetHeight+210;k.style.height=px(h0);k.style.top=px(CY-h0/2);
  const t1=s.voice_dur?Math.max(2,s.voice_dur*.92):d*.62,ty=typer(b,k,.45,t1),cu=cursor(k,first);
  return l=>{const q=drift(l,d);pose(k,{y:mix(14,-12,q),ry:mix(-11,6,q),rx:mix(-3,3,q),rz:mix(1.4,-.8,q),s:mix(.97,1.05,q)});const[x,y]=ty(l),e=io(l,t1+.1,.6);cu(mix(x+14,CW-160,e),mix(y+2,h0-36,e),out(l,.3,.3));st.textContent=l<t1?'Writing'+'.'.repeat(1+Math.floor(Math.max(0,l)*3)%3):'✓ That\'s me'}},
 can(s,sc,d){const n=s.items.length,w=Math.min(1160,W-130),h=V?560:450,T=when(s,n,.5,1.2),tt=$(sc,'big',{position:'absolute',left:'60px',width:px(W-120),textAlign:'center'},wordy(s.title||'What I can *do*'));fit(tt,V?80:84,48,W-120,V?190:110,'can title');
  const Y=CY-(h+tt.offsetHeight+100)/2+tt.offsetHeight+100;tt.style.top=px(Y-tt.offsetHeight-100);const tw=[...tt.querySelectorAll('.w')];
  const C=s.items.map((it,i)=>{const k=card(sc,CX-w/2,Y,w,h);k.style.zIndex=n-i;const bar=$(k,'',{position:'absolute',left:0,top:0,bottom:0,width:'18px',background:'var(--a)'});$(k,'',{position:'absolute',right:'50px',top:'40px',fontSize:'32px',fontWeight:650,color:'var(--a)'},`${i+1} / ${n}`);
   const v=$(k,'',{position:'absolute',left:'76px',top:V?'90px':'62px',fontWeight:800,letterSpacing:'-.05em',lineHeight:1.05,whiteSpace:'nowrap'},esc(it.title));fit(v,V?150:170,70,w-(V?130:260),200,'can: '+it.title);
   const b=$(k,'',{position:'absolute',left:'80px',bottom:V?'64px':'56px',width:px(w-150),lineHeight:1.25,fontWeight:560,letterSpacing:'-.02em',color:'#30343d'},rich(it.text));fit(b,54,36,w-150,V?220:140,'can text');return{k,v}});
  return l=>{const q=drift(l,d);tw.forEach((e,i)=>{const o=out(l,.05+i*.07,.5);e.style.opacity=o;e.style.transform=`translateY(${(1-o)*50}px)`});let c=0;T.forEach((a,i)=>{if(i)c+=io(l,a-.35,.6)});
   C.forEach(({k,v},i)=>{const u=i-c,go=cl(-u),b=Math.max(0,u),a=spr(l,-.1+i*.08,.6,9),sg=i%2?1:-1;pose(k,{x:sg*go*W*.95,y:-b*46+(1-a)*500-go*140,z:-b*150,ry:mix(8,-6,q)+sg*go*50,rx:mix(3,-2,q),rz:sg*go*16,o:cl(a*2)*(1-cl(go*1.6-.6)),bl:go*14,dim:1-.2*Math.min(2,b)});
    const e=out(l,T[i],.5);v.style.transform=`translateX(${(1-e)*-50}px)`;v.style.opacity=i?mix(.15,1,e):1;k.querySelectorAll('.hl').forEach(z=>swipe(z,out(l,T[i]+.4,.5)))})}},
 journey(s,sc,d){const n=s.items.length,w=760,h=V?590:570,PH=226,gap=w+(V?90:130),T=when(s,n,.55,1.9),ls=$(sc,'',{position:'absolute',inset:0});
  const y=CY-h/2+(V?60:50),tt=$(sc,'big',{position:'absolute',left:'60px',width:px(W-120),textAlign:'center'},wordy(s.title||''));fit(tt,V?74:78,48,W-120,V?200:100,'journey title');tt.style.top=px(Math.max(TOP,y-tt.offsetHeight-(V?90:70)));const tw=[...tt.querySelectorAll('.w')];
  const C=s.items.map((it,i)=>{const k=card(ls,CX-w/2,y,w,h),p=pics[it.logo_src],me=p&&it.logo_src===D.photo_src,t=$(k,'top',{height:px(PH)});
   if(me){t.style.background='linear-gradient(110deg,var(--d),var(--a))';face(t,{position:'relative',width:'176px',height:'176px',border:'7px solid #fdfdfb'},176)}
   else if(p){const im=p.cloneNode(),r=p.naturalWidth/p.naturalHeight||1;im.style.cssText=`width:${Math.min(w*.74,(r<1.6?198:150)*r)}px;height:${r<1.6?198:150}px;object-fit:contain`;t.append(im);if(p.naturalWidth<200&&!it.logo_src.endsWith('.svg'))warn.push('logo is small and will look soft: '+it.org)}
   else{t.style.background='linear-gradient(110deg,var(--d),var(--a))';fit($(t,'',{color:'#fff',fontWeight:780,letterSpacing:'-.03em',whiteSpace:'nowrap'},esc(it.org)),84,40,w-80,PH,'org')}
   $(k,'',{position:'absolute',left:'46px',top:px(PH+28),width:px(w-92),fontSize:'34px',whiteSpace:'nowrap',overflow:'hidden',textOverflow:'ellipsis',color:'#666b76',fontWeight:520},`<b style="color:var(--a);font-weight:720">${esc(it.years)}</b>&ensp;${esc(it.org)}`);
   const o=$(k,'',{position:'absolute',left:'46px',top:px(PH+80),width:px(w-92),fontWeight:760,letterSpacing:'-.03em',lineHeight:1.1},esc(it.role));fit(o,62,38,w-92,136,'role');const z=$(k,'',{position:'absolute',left:'46px',bottom:'36px',width:px(w-92),fontSize:'35px',lineHeight:1.3,color:'#30343d'},rich(it.note||''));if(z.offsetHeight>100||o.offsetTop+o.offsetHeight>z.offsetTop)warn.push('journey note too long: '+it.note);return k});
  const path=$(ls,'',{position:'absolute',height:'8px',borderRadius:'4px',background:'var(--b)',left:px(CX),top:px(y+h*.5),transformOrigin:'0 50%',zIndex:-1}),fin=Math.max(T[n-1]+1.5,d-1.3),ov=Math.min(1,(W-100)/(gap*(n-1)+w));
  return l=>{let c=0;T.forEach((a,i)=>{if(i)c+=io(l,a-.4,.75)});const z=n>1?io(l,fin,.8):0,cam=mix(c,(n-1)/2,z),S=mix(1,ov,z);path.style.width=px(gap*S*(z>0?n-1:c));path.style.transform=`translateX(${-cam*gap*S}px)`;
   C.forEach((k,i)=>{const u=i-cam,a=spr(l,i?T[i]-.45:-.2,.65,9),f=1-Math.min(1,Math.abs(i-c));pose(k,{x:u*gap*S,y:(1-a)*220+Math.sin(l*1.1+i)*7,z:mix(-160*Math.min(2,Math.abs(u)),0,z),ry:mix(-u*24,0,z)+mix(5,-4,drift(l,d)),s:S*mix(.96,1.03,f*(1-z)),o:cl(a*1.4),dim:mix(mix(.42,1,f),1,z),bl:(1-cl(a))*10+mix(Math.min(3,Math.abs(u)*3),0,z)});k.querySelectorAll('.hl').forEach(e=>swipe(e,out(l,T[i]+.45,.5)))});
   tw.forEach((e,i)=>{const o=out(l,.05+i*.07,.5);e.style.opacity=o;e.style.transform=`translateY(${(1-o)*50}px)`})}},
 work(s,sc,d){const n=s.items.length,h0=V?Math.min(AH,860):660,k=card(sc,CX-CW/2,CY-h0/2,CW,h0,'open');$(k,'bar',{},`<span>${esc(s.title||'Selected work')}</span><i></i>`);const st=k.querySelector('i');
  const r=$(k,'',{position:'absolute',left:'50px',top:'124px',display:'flex',gap:'26px',alignItems:'center'});tile(r,s,92);$(r,'',{},`<div style="font-weight:700;font-size:42px;letter-spacing:-.02em">${esc(s.role)}</div><div style="font-size:31px;color:#666b76">${esc(s.org)}</div>`);
  const b=$(k,'',{position:'absolute',left:'50px',top:'246px',width:px(CW-100)}),L=s.items.map(t=>$(b,'',{padding:'.32em 0 .32em .9em',position:'relative',lineHeight:1.25,fontWeight:580,letterSpacing:'-.02em'},`<span style="position:absolute;left:0">•</span>${rich(t)}`));fit(b,54,34,CW-100,h0-280,'work');
  const T=when(s,n,.7,1.4),cu=cursor(k,first),P=L.map(e=>{const z=e.querySelector('.hl')||e;return[...offs(z,k),z.offsetWidth,z.offsetHeight]});
  return l=>{const q=drift(l,d);pose(k,{y:mix(14,-10,q),ry:mix(10,-7,q),rx:mix(3,-2,q),rz:mix(-1.6,.8,q),s:mix(.98,1.05,q)});let j=0;T.forEach((a,i)=>{if(l>=a-.1)j=i});const p=P[j],a=P[Math.max(0,j-1)],m=io(l,T[j]-.1,.5),e=out(l,T[j]+.35,.6);
   cu(mix(mix(a[0]+a[2],p[0],m),p[0]+p[2],e)-6,mix(a[1]+a[3],p[1]+p[3],m)-12,out(l,.4,.3));L.forEach((e,i)=>{const o=out(l,T[i]-.1,.5);e.style.opacity=o;e.style.transform=`translateX(${(1-o)*80}px)`;e.querySelectorAll('.hl').forEach(z=>swipe(z,out(l,T[i]+.35,.6)))});st.textContent=l>T[n-1]+1?(s.done||'✓ Done'):`${j+1} / ${n}`}},
 numbers(s,sc,d){const n=s.items.length,g=36,w=V?CW:Math.min(560,(W-160-g*(n-1))/n),h=V?Math.min(330,(AH-150-g*(n-1))/n):470,T=when(s,n,.45,1.7);
  const tt=$(sc,'big',{position:'absolute',left:'60px',width:px(W-120),textAlign:'center'},wordy(s.title||''));fit(tt,V?74:78,48,W-120,V?170:100,'numbers title');const X0=CX-(V?w:(w*n+g*(n-1)))/2,tot=V?h*n+g*(n-1):h,th=s.title?tt.offsetHeight+60:0,Y0=CY-(tot+th)/2+th;tt.style.top=px(Y0-th);const tw=[...tt.querySelectorAll('.w')];
 const row=n<2?99:Math.max(T[n-1]+1.4,d-1.75),SW=W-(V?150:80),solo=it=>{const e=$(sc,'solo',{left:px((W-SW)/2),width:px(SW)}),r=[1,2].map(()=>$(e,'ring')),v=$(e,'n',{},esc(it.value)),lb=$(e,'l',{marginTop:String(it.value).includes(',')?'62px':'26px',maxWidth:px(V?W-140:1300)});fit(v,V?300:380,120,SW,420,'number '+it.value);
   if(pics[it.logo_src]){const p=pics[it.logo_src],q=$(lb,'',{background:'#fff',borderRadius:'24px',padding:'20px 28px',flex:'none',display:'grid',boxShadow:'0 30px 60px rgba(0,0,0,.35)'}),m=p.cloneNode(),z=cl(p.naturalWidth/p.naturalHeight||1,1,3.6);m.style.cssText=`height:${V?74:86}px;width:${(V?74:86)*z}px;object-fit:contain`;q.append(m)}
   const tx=$(lb,'big',{fontWeight:640,textAlign:pics[it.logo_src]?'left':'center'},rich(it.label));tx.style.fontSize=px(V?52:60);tx.style.lineHeight=1.15;e.style.top=px(CY+(s.title?60:0)-e.offsetHeight/2);r.forEach(x=>Object.assign(x.style,{left:px(SW/2-300),top:px(v.offsetHeight/2-300),width:'600px',height:'600px'}));return{e,v,r}};
  const C=s.items.map((it,i)=>{const k=card(sc,V?X0:X0+i*(w+g),V?Y0+i*(h+g):Y0,w,h),v=$(k,'',{position:'absolute',left:'44px',top:V?'26px':'48px',fontWeight:780,letterSpacing:'-.05em',lineHeight:1.05,whiteSpace:'nowrap',color:'var(--a)',fontVariantNumeric:'tabular-nums'},esc(it.value));fit(v,V?h*.48:170,70,w-88,h*.55,'number '+it.value);
   const b=$(k,'',{position:'absolute',left:'46px',bottom:'38px',width:px(w-90),lineHeight:1.25,fontWeight:570,letterSpacing:'-.015em'},rich(it.label));if(pics[it.logo_src]){b.style.width=px(w-220);Object.assign(tile(k,it,112).style,{position:'absolute',right:'36px',bottom:'36px'})}fit(b,44,28,b.clientWidth,h*.4,'number label');return{k,v,it,so:solo(it),m:String(it.value).match(NUM)}});
  return l=>{const q=drift(l,d);tw.forEach((e,i)=>{const o=out(l,.02+i*.07,.5);e.style.opacity=o;e.style.transform=`translateY(${(1-o)*50}px)`});C.forEach(({k,v,it,m,so},i)=>{const t1=i<n-1?T[i+1]-.16:row,A=cl((l-T[i]+.1)/.32),en=1-(1-A)**3,ex=cl((l-t1+.24)/.26)**2,sk=l>T[i]+.2?Math.exp(-(l-T[i]-.2)*9)*16*Math.sin(l*70):0;so.e.style.display=l>T[i]-.12&&l<t1+.03?'':'none';
   pose(so.e,{x:-ex*W*.5,y:sk-ex*40,z:0,ry:ex*40+mix(5,-5,cl((l-T[i])/3)),s:mix(2.1,1,en)*mix(1,1.07,cl((l-T[i])/3.2)),o:cl(A*1.6)*(1-ex),bl:(1-en)*24+ex*24});so.r.forEach((x,j)=>{const p=out(l,T[i]+.12+j*.12,1);x.style.transform=`scale(${.4+p*(1.5+j*.5)})`;x.style.opacity=l>T[i]+.12?(1-p)*.55:0});so.e.querySelectorAll('.hl').forEach(z=>z.style.opacity=1);
   const R=n<2?99:row-.05+i*.09,a=spr(l,R,.6,10),act=0;pose(k,{x:(1-a)*(V?300:0),y:(1-a)*260+Math.sin(l*1.2+i*1.3)*6,ry:(1-a)*-75+mix(8,-6,q),rx:mix(4,-2,q),s:mix(.94,1.03,V?.6:act),o:cl(a*2),bl:(1-cl(a))*12});
   k.querySelectorAll('.hl').forEach(e=>swipe(e,out(l,R+.25,.5)));if(m)so.v.textContent=count(it,m,out(l,T[i]-.05,1))})}},
 brands(s,sc,d){const n=s.items.length,cols=V?2:n<5?n:Math.ceil(n/2),rows=Math.ceil(n/cols),g=34,w=Math.min(V?460:430,(W-120-g*(cols-1))/cols),h=Math.min(rows>1?290:360,(AH-190-g*(rows-1))/rows),T=when(s,n,.5,1.5);
  const tt=$(sc,'big',{position:'absolute',left:'60px',width:px(W-120),textAlign:'center'},wordy(s.title||'Trusted with *big names*'));fit(tt,V?78:84,48,W-120,V?190:110,'brands title');const tot=tt.offsetHeight+66+rows*h+(rows-1)*g,y=CY-tot/2;tt.style.top=px(y);const tw=[...tt.querySelectorAll('.w')];
  const C=s.items.map((it,i)=>{const r=Math.floor(i/cols),m=r===rows-1?n-r*cols:cols,k=card(sc,CX-(m*w+(m-1)*g)/2+(i%cols)*(w+g),y+tt.offsetHeight+66+r*(h+g),w,h),p=pics[it.logo_src];
   if(p){const im=p.cloneNode();im.style.cssText=`position:absolute;left:13%;top:11%;width:74%;height:${it.note?52:60}%;object-fit:contain`;k.append(im)}else $(k,'',{position:'absolute',inset:'11% 6% 34%',display:'grid',placeItems:'center',fontWeight:780,fontSize:px(h*.2),color:'var(--a)',textAlign:'center'},esc(it.org));
   const b=$(k,'',{position:'absolute',left:'20px',right:'20px',bottom:'22px',textAlign:'center',fontWeight:620,color:'#444954'},(p?esc(it.org):'')+(it.note?`<div style="font-weight:500;font-size:.86em">${rich(it.note)}</div>`:''));fit(b,30,22,w-40,h*.32,'brand '+it.org);return k});
  return l=>{const q=drift(l,d);tw.forEach((e,i)=>{const o=out(l,.05+i*.07,.5);e.style.opacity=o;e.style.transform=`translateY(${(1-o)*50}px)`});C.forEach((k,i)=>{const a=spr(l,T[i]-.12,.55,9),b=Math.sin(cl((l-T[i]-.1)/.5)*Math.PI);pose(k,{y:(1-a)*240+Math.sin(l*1.2+i*1.4)*6,ry:(1-a)*-85+mix(9,-7,q),rx:mix(4,-2,q),z:b*120,s:mix(.97,1.02,q),o:cl(a*2),bl:(1-cl(a))*12});k.querySelectorAll('.hl').forEach(e=>swipe(e,out(l,T[i]+.4,.5)))})}},
 skills(s,sc,d){const tt=$(sc,'big',{position:'absolute',left:'60px',width:px(W-120),textAlign:'center'},wordy(s.title||'What I bring'));fit(tt,V?84:92,48,W-120,V?200:110,'skills title');const tw=[...tt.querySelectorAll('.w')];
  const mw=Math.min(W-90,1500),b=$(sc,'',{position:'absolute',left:px(CX-mw/2),width:px(mw),display:'flex',flexWrap:'wrap',justifyContent:'center',gap:'26px'}),key=s.items.filter(x=>x.includes('*')),T=when(s,key.length,1.1,1.3);
  const P=s.items.map(t=>{const e=$(b,'card',{position:'relative',borderRadius:'99px',padding:'.5em 1em',fontWeight:680,letterSpacing:'-.02em',whiteSpace:'nowrap'},esc(t.replace(/\*/g,'')));return{e,k:key.indexOf(t)}});fit(b,V?52:58,34,mw,AH-tt.offsetHeight-90,'skills');
  const tot=tt.offsetHeight+70+b.offsetHeight;tt.style.top=px(CY-tot/2);b.style.top=px(CY-tot/2+tt.offsetHeight+70);
  return l=>{const q=drift(l,d);tw.forEach((e,i)=>{const o=out(l,.05+i*.08,.5);e.style.opacity=o;e.style.transform=`translateY(${(1-o)*60}px)`});P.forEach(({e,k},i)=>{const a=spr(l,.12+i*.055,.6,9),on=k<0?0:out(l,T[k],.25),bump=k<0?0:Math.sin(cl((l-T[k])/.45)*Math.PI),sg=i%2?1:-1;
   pose(e,{x:(1-a)*sg*(500+i*40),y:(1-a)*(i%3-1)*420+Math.sin(l*1.3+i*1.7)*7,z:(1-a)*-900+bump*170,ry:mix(sg*9,-sg*5,q),rz:(1-a)*sg*25,o:cl(a*1.6)*(k<0&&l>T[0]?.72:1),bl:(1-cl(a))*14});e.style.background=on>.5?'var(--a)':'';e.style.color=on>.5?'#fff':''})}},
 cta(s,sc,d){const h=$(sc,'big',{position:'absolute',left:'60px',width:px(W-120),textAlign:'center'},wordy(s.text));fit(h,V?118:138,64,W-120,V?AH*.5:330,'cta');const ws=[...h.querySelectorAll('.w')];
  const w=Math.min(1120,W-100),ph=V?300:190,k=card(sc,CX-w/2,0,w,ph,'open');k.style.borderRadius=V?'48px':'99px';const a=V?120:138;face(k,{left:V?'40px':'26px',top:px(V?34:26),width:px(a),height:px(a)},a);
  const bt=$(k,'',{position:'absolute',right:V?'40px':'34px',height:'98px',left:V?'40px':'auto',bottom:V?'34px':'46px',display:'grid',placeItems:'center',borderRadius:'99px',padding:'0 52px',color:'#fff',fontWeight:680,fontSize:'38px',background:'var(--a)',whiteSpace:'nowrap'},esc(s.button||'Message me')),bw=V?0:bt.offsetWidth;
  const m=$(k,'',{position:'absolute',left:px(V?186:190),top:px(V?48:46),width:px(w-(V?220:250+bw)),whiteSpace:'nowrap'}),n=$(m,'',{fontWeight:750,letterSpacing:'-.03em'},esc(D.name));fit(n,48,30,m.clientWidth,70,'cta name');const o=$(m,'',{color:'#666b76',marginTop:'4px'},esc(s.sub||''));fit(o,32,22,m.clientWidth,50,'cta sub');
  const li=$(sc,'',{position:'absolute',left:'40px',width:px(W-80),textAlign:'center',color:'#fff',fontWeight:600},esc(s.link));fit(li,44,30,W-80,70,'link');const tot=h.offsetHeight+70+ph+46+li.offsetHeight,y=CY-tot/2;h.style.top=px(y);k.style.top=px(y+h.offsetHeight+70);li.style.top=px(y+tot-li.offsetHeight);
  const ring=$(k,'',{position:'absolute',borderRadius:'99px',border:'5px solid var(--b)',left:px(bt.offsetLeft),top:px(bt.offsetTop),width:px(bt.offsetWidth),height:px(bt.offsetHeight)}),cu=cursor(k,'You'),ck=Math.min(d-1.5,2.5),bx=bt.offsetLeft+bt.offsetWidth*.6,by=bt.offsetTop+56;
  return l=>{ws.forEach((e,i)=>{const o=spr(l,.05+i*.1,.65,12);e.style.opacity=cl(o*1.5);e.style.transform=`translateY(${(1-o)*80}px)`;e.style.filter=o<.9?`blur(${(1-o)*10}px)`:''});const p=spr(l,.4,.6,9),q=drift(l,d);pose(k,{y:(1-p)*420,ry:mix(8,0,out(l,.5,2)),rx:(1-p)*40,o:cl(p*2),bl:(1-cl(p))*12,s:mix(1,1.03,q)});
   const m=io(l,ck-.95,.85),c=cl(1-Math.abs(l-ck)/.12);cu(mix(w+160,bx,m),mix(ph+260,by,m),out(l,ck-1,.3)*(1-out(l,ck+.9,.4)),1-.15*c);bt.style.transform=`scale(${1-.08*c+.05*Math.sin(cl((l-ck-.1)/.4)*Math.PI)})`;if(l>ck){bt.textContent=s.done||"Let's talk ✓";bt.style.background='var(--d)'}else{bt.textContent=s.button||'Message me';bt.style.background='var(--a)'}
   const r=out(l,ck,.8);ring.style.opacity=l>ck?1-r:0;ring.style.transform=`scale(${1+r*.35},${1+r*.9})`;const e=out(l,.9,.6);li.style.opacity=e;li.style.transform=`translateY(${(1-e)*30}px)`}}};
 let T0=0;const back={profile:1,about:1,work:1},S=D.scenes.map((s,i)=>{const sc=$(stage,'sc');sc.style.zIndex=10+i;const o={s,sc,t0:T0,d:s.dur,up:B[s.type](s,sc,s.dur)};T0+=s.dur;return o});
 noise.style.zIndex=90;const cap=$(stage);cap.id='cap';cap.style.bottom=px(CAPB);cap.style.zIndex=99;
 window.seek=t=>{bg.style.background=`radial-gradient(${W*.62}px ${H*.95}px at ${72+9*Math.sin(t*.35)}% ${12+10*Math.cos(t*.28)}%,var(--g1),transparent),radial-gradient(${W*.42}px ${H*.8}px at ${6+8*Math.cos(t*.3)}% ${82+8*Math.sin(t*.4)}%,var(--g2),transparent),var(--g)`;
  S.forEach((o,i)=>{const l=t-o.t0,nx=S[i+1],e=l-o.d,rec=nx&&back[o.s.type]&&back[nx.s.type],vis=l>-.35&&(!nx||e<(rec?nx.d+.35:.35));o.sc.style.display=vis?'':'none';if(!vis)return;o.up(l);
   const en=i?spr(l,-.32,.72,9):1,dir=[[1,0],[0,1],[-1,.25]][i%3];let x=(1-en)*dir[0]*W*1.05,y=(1-en)*dir[1]*H*1.05,ry=(1-en)*dir[0]*-55,rx=(1-en)*dir[1]*45,sc=1,op=1,bl=(1-cl(en))*20;
   if(nx&&e>-.32){if(rec){const p=out(e,-.3,.8),g=io(e,nx.d-.4,.6);sc=mix(1,.86,p);y-=p*120+g*H;x+=p*70;op=mix(1,.4,p)*(1-g)}else{const p=cl((e+.32)/.55),z=p*p*p;x+=-dir[0]*z*W*1.2-(dir[0]?0:z*W*.2);y-=z*(dir[1]?H*1.1:120);sc=1+z*.5;op=1-cl(p*1.25-.25);bl+=z*26;ry+=z*30}}
   o.sc.style.transform=en===1&&sc===1&&!x&&!y?'':`perspective(2100px) translate(${x}px,${y}px) rotateX(${rx}deg) rotateY(${ry}deg) scale(${sc})`;o.sc.style.opacity=op;o.sc.style.filter=bl>.5?`blur(${bl.toFixed(1)}px)`:''});
  const cp=(D.caps||[]).find(c=>t>=c.a&&t<c.b);if(!cp){cap.innerHTML='';return}
  const w=cp.t.split(' '),n=w.map(x=>x.length+2),sum=n.reduce((a,b)=>a+b),at=(t-cp.a)/(cp.b-cp.a)*sum;let c=0;cap.innerHTML=`<span>${w.map((x,i)=>{const on=at>=c&&at<(c+=n[i]);return on?`<u>${esc(x)}</u>`:esc(x)}).join(' ')}</span>`; // the spoken word lights up
  if(V){const e=cap.firstChild;e.style.fontSize=px(Math.min(54,54*(W-60)/e.offsetWidth))}};
 seek(0);return warn};
</script></body></html>
````
