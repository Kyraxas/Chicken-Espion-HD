// Chicken Espion HD : matières fabriquées par la carte graphique au démarrage (bois, paille, pierre, métal, plumes, terre, neige).
import * as THREE from './three.module.min.js';
export { THREE };
export const LAY = { paint: 0, wood: 1, straw: 2, stone: 3, metal: 4, roof: 5, bark: 6, leaf: 7, feather: 8, cloth: 9, snow: 10, rubber: 11, plaster: 12, iron: 13, skin: 14, smooth: 15, soil: 16, turf: 17, gravel: 18, scale: 19 };
export const NL = 20, SZ = 512;
/* Taille réelle (en mètres) couverte par une tuile de chaque matière. */
export const TS = [1.1, 1, .75, 1.3, 1, 1.5, .9, .5, 1, .22, 1.6, .5, 1.8, 1.2, .5, 1, 2.2, 1.6, 1.1, .12];
const GL = `precision highp float; varying vec2 v; uniform int B;
float h1(vec2 p){vec3 q=fract(vec3(p.xyx)*.1031);q+=dot(q,q.yzx+33.33);return fract((q.x+q.y)*q.z);}
vec2 h2(vec2 p){vec3 q=fract(vec3(p.xyx)*vec3(.1031,.1030,.0973));q+=dot(q,q.yzx+33.33);return fract((q.xx+q.yz)*q.zy);}
float pn(vec2 p,vec2 r){vec2 i=floor(p),f=fract(p);f=f*f*f*(f*(f*6.-15.)+10.);float a=h1(mod(i,r)),b=h1(mod(i+vec2(1,0),r)),c=h1(mod(i+vec2(0,1),r)),d=h1(mod(i+vec2(1,1),r));return mix(mix(a,b,f.x),mix(c,d,f.x),f.y);}
float fb(vec2 p,vec2 r){float s=0.,a=.5;for(int i=0;i<6;i++){s+=a*pn(p,r);p*=2.;r*=2.;a*=.5;}return s/.984;}
vec3 vo(vec2 p,vec2 r){vec2 i=floor(p),f=fract(p);float a=9.,b=9.;float id=0.;for(int y=-1;y<=1;y++)for(int x=-1;x<=1;x++){vec2 g=vec2(x,y),o=h2(mod(i+g,r));float d=length(g+o-f);if(d<a){b=a;a=d;id=h1(mod(i+g,r)+7.);}else if(d<b)b=d;}return vec3(a,b-a,id);}
float grain(vec2 u,out float crack){float w=fb(u*vec2(3.,1.),vec2(3.,1.))*.35;float kn=0.;for(int k=0;k<3;k++){vec2 c=vec2(h1(vec2(k,3.)),h1(vec2(k,9.)));vec2 d=fract(u-c+.5)-.5;d.y*=.35;kn+=exp(-dot(d,d)*900.)*1.;w+=exp(-dot(d,d)*260.)*.28;}
 float a=pn(vec2(u.x*26.+w*16.,u.y*2.),vec2(26.,2.)*1.);a=fract(u.x*9.+w*4.);a=abs(a-.5)*2.;float f=pn(vec2(u.x*150.,u.y*7.),vec2(150.,7.));float g=pn(vec2(u.x*64.+w*6.,u.y*3.),vec2(64.,3.));crack=smoothstep(.79,.9,pn(vec2(u.x*34.+w*3.,u.y*2.),vec2(34.,2.)))*smoothstep(.35,.6,g);return clamp(.32*a+.3*f+.38*g-kn*.5,0.,1.);}
void S(vec2 u,out vec3 c,out float h,out float r,out float m){c=vec3(.5);h=.5;r=.8;m=1.;float k,cr;
#if L==0
 {k=grain(u,cr);float pe=fb(u*vec2(16.,3.),vec2(16.,3.))*.62+.38*fb(u*vec2(48.,14.),vec2(48.,14.));float pk=smoothstep(.255,.3,pe+k*.09-cr*.16);float chip=smoothstep(.0,.5,abs(pe-.28)*14.);vec3 wd=mix(vec3(.20,.135,.085),vec3(.42,.32,.22),k);vec3 pt=vec3(.5)*(.86+.2*k+.22*(fb(u*3.,vec2(3.))-.5))*(1.-.55*cr);c=mix(wd,pt,pk);h=k*.35+pk*.4-cr*.55+.2;r=mix(.9,.52+.2*k,pk);m=pk;c*=mix(.82,1.,chip);}
#endif
#if L==1
 {k=grain(u,cr);c=vec3(.5)*(.62+.72*k)*(1.-.62*cr)*(.85+.3*fb(u*2.,vec2(2.)));c*=mix(vec3(1.),vec3(.94,1.,1.07),fb(u*4.+3.,vec2(4.)));h=k*.55+.3-cr*.7;r=.82-.12*k;}
#endif
#if L==3
 {vec3 q=vo(u*3.,vec2(3.));k=fb(u*8.,vec2(8.));float g=fb(u*40.,vec2(40.));c=vec3(.5)*(.72+.4*k+.3*(g-.5))*mix(vec3(1.05,1.,.93),vec3(.92,.98,1.04),fb(u*3.,vec2(3.)));float mo=smoothstep(.58,.72,fb(u*5.+9.,vec2(5.)));c=mix(c,vec3(.34,.42,.2),mo*.45);h=k*.6+g*.3;r=.88;}
#endif
#if L==4
 {k=pn(u*vec2(4.,300.),vec2(4.,300.));float s=smoothstep(.78,.95,pn(vec2(u.x*220.+u.y*40.,u.y*6.),vec2(220.,6.)));float d=fb(u*5.,vec2(5.));c=vec3(.5)*(.9+.12*k-.3*smoothstep(.55,.8,d)+s*.25);h=.5+.04*k+s*.06-.1*d;r=.3+.25*d+.1*k;}
#endif
#if L==5
 {vec2 q=vec2(u.x*6.,u.y*7.);float ro=floor(q.y);q.x+=.5*mod(ro,2.);vec2 f=fract(q);vec2 id=vec2(mod(floor(q.x),6.),mod(ro,7.));float e=h1(id);k=grain(vec2(u.x+e,u.y),cr);float ga=smoothstep(.0,.05,f.x)*smoothstep(1.,.95,f.x);c=vec3(.5)*(.62+.6*e)*(.75+.4*k)*mix(.35,1.,ga)*mix(.45,1.,smoothstep(1.,.86,f.y));float mo=smoothstep(.6,.75,fb(u*5.,vec2(5.)));c=mix(c,vec3(.33,.4,.2),mo*.35);h=(1.-f.y)*.0+f.y*.62*ga+.2*k*ga+e*.1;h=mix(0.,h+.1,ga);r=.86;}
#endif
#if L==6
 {vec2 q=u*vec2(7.,3.);q.x+=fb(u*vec2(4.,4.),vec2(4.))*1.4;vec3 z=vo(q,vec2(7.,3.));k=fb(u*vec2(24.,10.),vec2(24.,10.));c=vec3(.5)*(.35+1.1*smoothstep(.0,.35,z.y))*(.7+.6*k);h=smoothstep(0.,.4,z.y)*.75+k*.25;r=.93;}
#endif
#if L==7
 {float x=abs(fract(u.x)-.5);float ve=smoothstep(.02,.0,abs(fract(u.y*7.+x*5.)-.5)*.2);c=vec3(.5)*(.85+.3*fb(u*8.,vec2(8.))+.18*ve+.25*smoothstep(.04,0.,x));h=.5+.2*ve;r=.52;}
#endif
#if L==8
 {float x=u.x-.5;float ba=.5+.5*sin((u.y*46.-abs(x)*34.)*6.2831*.5);float ti=pn(vec2(abs(x)*30.,u.y*60.),vec2(30.,60.));float ra=smoothstep(.055,.0,abs(x));float sp=smoothstep(.72,.95,pn(vec2(u.x*9.,u.y*14.-abs(x)*9.),vec2(9.,14.)));c=vec3(.5)*(.82+.2*ba+.14*ti+.35*ra-.18*sp);h=.45+.18*ba+.5*ra-abs(x)*.5;r=.62;}
#endif
#if L==9
 {vec2 q=u*64.;float w=mod(floor(q.x)+floor(q.y),2.);vec2 f=fract(q)-.5;float t=w>.5?1.-abs(f.x)*1.6:1.-abs(f.y)*1.6;float n=fb(u*10.,vec2(10.));c=vec3(.5)*(.62+.34*t+.5*(n-.35));c=mix(c,vec3(.62),.12*w);h=t*.7;r=.92;}
#endif
#if L==10
 {k=fb(u*4.,vec2(4.));float g=fb(u*60.,vec2(60.));c=vec3(.5)*(.94+.08*k+.07*(g-.5));h=k*.7+g*.22;r=.62+.25*g;}
#endif
#if L==11
 {k=fb(u*20.,vec2(20.));vec2 q=u*vec2(4.,10.);float t=smoothstep(.08,.16,abs(fract(q.y+abs(fract(q.x)-.5))-.5));c=vec3(.5)*(.75+.4*k)*mix(.6,1.,t);c=mix(c,vec3(.36,.29,.2),smoothstep(.5,.75,fb(u*4.,vec2(4.)))*.4);h=t*.7+k*.1;r=.85;}
#endif
#if L==12
 {k=fb(u*6.,vec2(6.));float g=fb(u*50.,vec2(50.));float cr2=smoothstep(.03,.0,vo(u*3.+fb(u*6.,vec2(6.))*.4,vec2(3.)).y)*step(.5,fb(u*2.,vec2(2.)));c=vec3(.5)*(.84+.24*k+.1*g)*(1.-.4*cr2);h=k*.4+g*.35-cr2*.4;r=.92;}
#endif
#if L==13
 {float w=.5+.5*cos(u.x*16.*6.2831);k=fb(u*7.,vec2(7.));float ru=smoothstep(.54,.7,k+.08*w);c=mix(vec3(.5)*(.85+.25*w),vec3(.30,.145,.07)*(.7+.8*fb(u*30.,vec2(30.))),ru);h=w*.8+ru*.06;r=mix(.38,.93,ru);m=1.-ru;}
#endif
#if L==14
 {k=fb(u*12.,vec2(12.));c=vec3(.5)*(.82+.36*k);h=k*.4;r=.42+.2*k;}
#endif
#if L==15
 {k=fb(u*24.,vec2(24.));c=vec3(.5)*(.96+.08*k);h=.5;r=.55;}
#endif
#if L==16
 {k=fb(u*5.,vec2(5.));float g=fb(u*34.,vec2(34.));vec3 z=vo(u*22.,vec2(22.));float pe=smoothstep(.36,.12,z.x)*step(.87,z.z);vec3 y=vo(u*7.,vec2(7.));float ck=0.;c=vec3(.5)*(.62+.5*k+.35*(g-.4));c=mix(c,vec3(.5,.47,.42)*(.7+.5*z.z),pe*.85);c*=1.-.45*ck;h=k*.35+g*.3+pe*.3-ck*.4;r=mix(.95,.7,pe);}
#endif
#if L==18
 {vec3 z=vo(u*14.,vec2(14.));vec3 y=vo(u*30.+3.,vec2(30.));float a=smoothstep(.02,.22,z.y);float b=smoothstep(.02,.2,y.y);c=mix(vec3(.2,.165,.12)+b*.08,vec3(.36,.335,.295)*(.5+.8*z.z)*mix(vec3(1.05,1.,.9),vec3(.95,1.,1.08),h1(vec2(z.z,2.))),a);h=mix(b*.25,.35+(1.-z.x)*.65,a);r=.86;}
#endif
#if L==19
 {vec2 q=u*vec2(5.,9.);q.x+=.5*mod(floor(q.y),2.);vec2 f=abs(fract(q)-.5);float t=smoothstep(.5,.3,max(f.x,f.y));c=vec3(.5)*(.65+.45*t);h=t*.8;r=.5;}
#endif
}
void main(){vec3 c;float h,r,m;S(v,c,h,r,m);gl_FragColor=B==0?vec4(clamp(c,0.,1.),clamp(h,0.,1.)):vec4(r,m,0.,1.);}`;

/* Brins dessinés à la main : paille et tapis d'herbe */
function strands(kind) {
  const c = document.createElement('canvas'); c.width = c.height = SZ; const g = c.getContext('2d', { willReadFrequently: true }), R = Math.random;
  g.fillStyle = kind === 'straw' ? '#3a2c14' : '#1c2410'; g.fillRect(0, 0, SZ, SZ); const n = kind === 'straw' ? 2600 : 5200;
  for (let i = 0; i < n; i++) {
    const t = i / n, x = R() * SZ, y = R() * SZ, l = kind === 'straw' ? 50 + R() * 130 : 14 + R() * 34, a = kind === 'straw' ? Math.PI / 2 + (R() - .5) * (R() < .25 ? 2.6 : .75) : R() * 6.28, w = kind === 'straw' ? 1.6 + R() * 3 : 1.1 + R() * 2.1, dx = Math.cos(a) * l, dy = Math.sin(a) * l, b = (.42 + .58 * t) * (.72 + R() * .5);
    const h = kind === 'straw' ? [214 * b, 172 * b, 88 * b] : R() < .12 ? [165 * b, 148 * b, 78 * b] : [92 * b, 124 * b, 44 * b];
    for (const ox of [0, -SZ, SZ]) for (const oy of [0, -SZ, SZ]) { if (x + ox + l < 0 || x + ox - l > SZ || y + oy + l < 0 || y + oy - l > SZ) continue; g.lineWidth = w; g.strokeStyle = `rgb(${h.map(v => v * .55 | 0)})`; g.beginPath(); g.moveTo(x + ox + 1, y + oy + 1); g.quadraticCurveTo(x + ox + dx / 2 + 5, y + oy + dy / 2, x + ox + dx + 1, y + oy + dy + 1); g.stroke(); g.lineWidth = w * .72; g.strokeStyle = `rgb(${h.map(v => Math.min(255, v) | 0)})`; g.beginPath(); g.moveTo(x + ox, y + oy); g.quadraticCurveTo(x + ox + dx / 2 + 4, y + oy + dy / 2, x + ox + dx, y + oy + dy); g.stroke(); }
  }
  return g.getImageData(0, 0, SZ, SZ).data;
}
export function buildTextures(rd) {
  const A = new Uint8Array(SZ * SZ * 4 * NL), N = new Uint8Array(SZ * SZ * 4 * NL), rt = new THREE.WebGLRenderTarget(SZ, SZ, { depthBuffer: false }), sc = new THREE.Scene(), cm = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
  const mt0 = l => new THREE.ShaderMaterial({ defines: { L: l }, uniforms: { B: { value: 0 } }, vertexShader: 'varying vec2 v;void main(){v=uv;gl_Position=vec4(position.xy,0.,1.);}', fragmentShader: GL, depthTest: false, depthWrite: false, blending: THREE.NoBlending });
  const qd = new THREE.Mesh(new THREE.PlaneGeometry(2, 2)); sc.add(qd); const pa = new Uint8Array(SZ * SZ * 4), pb = new Uint8Array(SZ * SZ * 4), old = rd.getRenderTarget(), tm = rd.toneMapping; rd.toneMapping = THREE.NoToneMapping;
  const str = [0, 2.2, 3.2, 2.6, .5, 4.5, 4, .6, 1.4, 1.2, 1.6, 2.4, 1.4, 3, .8, 0, 3, 3.4, 4.4, 2]; str[0] = 2;
  for (let l = 0; l < NL; l++) {
    const o = l * SZ * SZ * 4;
    if (l === LAY.straw || l === LAY.turf) { const d = strands(l === LAY.straw ? 'straw' : 'turf'), k = l === LAY.straw ? [214, 172, 88] : [92, 124, 44]; for (let i = 0; i < pa.length; i += 4) { const y = (d[i] * .4 + d[i + 1] * .5 + d[i + 2] * .1); pa[i] = Math.min(255, d[i] / k[0] * 128 * 1.12); pa[i + 1] = Math.min(255, d[i + 1] / k[1] * 128 * 1.12); pa[i + 2] = Math.min(255, d[i + 2] / k[2] * 128 * 1.12); pa[i + 3] = Math.min(255, y * 1.25); pb[i] = l === LAY.straw ? 175 : 205; pb[i + 1] = 255; } }
    else { const mt = qd.material = mt0(l); mt.uniforms.B.value = 0; rd.setRenderTarget(rt); rd.render(sc, cm); rd.readRenderTargetPixels(rt, 0, 0, SZ, SZ, pa); mt.uniforms.B.value = 1; rd.render(sc, cm); rd.readRenderTargetPixels(rt, 0, 0, SZ, SZ, pb); mt.dispose(); }
    A.set(pa, o); const s = str[l] * .0095, M = SZ - 1;
    for (let y = 0; y < SZ; y++) for (let x = 0; x < SZ; x++) { const i = (y * SZ + x) * 4, hx = pa[(y * SZ + ((x + 1) & M)) * 4 + 3] - pa[(y * SZ + ((x - 1) & M)) * 4 + 3], hy = pa[(((y + 1) & M) * SZ + x) * 4 + 3] - pa[(((y - 1) & M) * SZ + x) * 4 + 3], nx = -hx * s, ny = -hy * s, q = 1 / Math.sqrt(nx * nx + ny * ny + 1); N[o + i] = (nx * q * .5 + .5) * 255; N[o + i + 1] = (ny * q * .5 + .5) * 255; N[o + i + 2] = pb[i]; N[o + i + 3] = pb[i + 1]; }
  }
  rd.setRenderTarget(old); rd.toneMapping = tm; rt.dispose();
  const mk = d => { const t = new THREE.DataArrayTexture(d, SZ, SZ, NL); t.format = THREE.RGBAFormat; t.wrapS = t.wrapT = THREE.RepeatWrapping; t.minFilter = THREE.LinearMipmapLinearFilter; t.magFilter = THREE.LinearFilter; t.generateMipmaps = true; t.anisotropy = 8; t.needsUpdate = true; return t; };
  return { tA: mk(A), tN: mk(N) };
}
/* ---------- Images à découper : feuillage, aiguilles, fumée, impacts, éclair de bouche ---------- */
const cv = (w, h = w) => { const c = document.createElement('canvas'); c.width = w; c.height = h; return [c, c.getContext('2d')]; };
const tx = (c, srgb = true) => { const t = new THREE.CanvasTexture(c); if (srgb) t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 4; return t; };
export function leafTex(kind) {
  const [c, g] = cv(256), R = Math.random; g.translate(128, 128);
  if (kind === 'fir') {
    g.translate(0, 124); g.lineCap = 'round'; const tw = (x, y, a, l, d) => { const x2 = x + Math.cos(a) * l, y2 = y + Math.sin(a) * l; g.strokeStyle = '#5a4630'; g.lineWidth = 3 - d; g.beginPath(); g.moveTo(x, y); g.lineTo(x2, y2); g.stroke(); for (let i = 0; i < l / 1.6; i++) { const t = i / (l / 1.6), px = lerpN(x, x2, t), py = lerpN(y, y2, t); for (const s of [-1, 1]) { const b = 105 + R() * 75; g.strokeStyle = `rgb(${b * .42 | 0},${b * .82 | 0},${b * .5 | 0})`; g.lineWidth = 1.7; const q = a + s * (.75 + R() * .3), n = 10 + R() * 5; g.beginPath(); g.moveTo(px, py); g.lineTo(px + Math.cos(q) * n, py + Math.sin(q) * n); g.stroke(); } } };
    tw(0, 0, -Math.PI / 2, 236, 0); for (let i = 0; i < 8; i++) for (const s of [-1, 1]) tw(0, -24 - i * 25, -Math.PI / 2 + s * .95, 88 - i * 8.500, 1);
  } else {
    const leaf = (x, y, a, s, v) => { g.save(); g.translate(x, y); g.rotate(a); const b = v, gr = g.createLinearGradient(-s * .4, 0, s * .4, 0); gr.addColorStop(0, `rgb(${b * .8 | 0},${b * .82 | 0},${b * .72 | 0})`); gr.addColorStop(.49, `rgb(${b | 0},${b | 0},${b * .85 | 0})`); gr.addColorStop(.51, `rgb(${b * .72 | 0},${b * .75 | 0},${b * .66 | 0})`); gr.addColorStop(1, `rgb(${b * .9 | 0},${b * .92 | 0},${b * .8 | 0})`); g.fillStyle = gr; g.beginPath(); g.moveTo(0, s); g.bezierCurveTo(s * .62, s * .45, s * .5, -s * .5, 0, -s); g.bezierCurveTo(-s * .5, -s * .5, -s * .62, s * .45, 0, s); g.fill(); g.strokeStyle = 'rgba(255,255,225,.35)'; g.lineWidth = 1.4; g.beginPath(); g.moveTo(0, s); g.lineTo(0, -s * .9); g.stroke(); g.restore(); };
    for (let i = 0; i < 34; i++) { const a = R() * 6.28, d = Math.sqrt(R()) * 92; leaf(Math.cos(a) * d, Math.sin(a) * d, a + Math.PI / 2 + (R() - .5) * 1.5, 19 + R() * 13, 150 + i * 2.600 + R() * 20); }
  }
  // on étale la couleur sous les bords transparents, sinon ils deviennent noirs au loin
  const im = g.getImageData(0, 0, 256, 256), d = im.data; let r = 0, q = 0, b = 0, n = 0; for (let i = 0; i < d.length; i += 4) if (d[i + 3] > 200) { r += d[i]; q += d[i + 1]; b += d[i + 2]; n++; } r /= n; q /= n; b /= n; for (let i = 0; i < d.length; i += 4) { if (d[i + 3] < 8) { d[i] = r; d[i + 1] = q; d[i + 2] = b; d[i + 3] = 1; } } g.setTransform(1, 0, 0, 1, 0, 0); g.putImageData(im, 0, 0);
  const t = tx(c); t.premultiplyAlpha = false; return t;
}
const lerpN = (a, b, t) => a + (b - a) * t;
export function spriteAtlas() { // 4 cases : fumée A, fumée B, flamme, étincelle/éclair
  const [c, g] = cv(1024), R = Math.random; g.clearRect(0, 0, 1024, 1024);
  const puff = (ox, oy, n, s0) => { for (let i = 0; i < n; i++) { const a = R() * 6.28, d = Math.pow(R(), .7) * 150, s = s0 * (.4 + R() * .8), x = ox + 256 + Math.cos(a) * d, y = oy + 256 + Math.sin(a) * d, b = 150 + R() * 105 - (y - oy - 256) * .22, gr = g.createRadialGradient(x - s * .2, y - s * .25, 0, x, y, s); gr.addColorStop(0, `rgba(${b | 0},${b | 0},${b | 0},.16)`); gr.addColorStop(.6, `rgba(${b * .85 | 0},${b * .85 | 0},${b * .85 | 0},.07)`); gr.addColorStop(1, 'rgba(120,120,120,0)'); g.fillStyle = gr; g.beginPath(); g.arc(x, y, s, 0, 7); g.fill(); } };
  g.save(); g.beginPath(); g.rect(0, 0, 512, 512); g.clip(); puff(0, 0, 150, 90); g.restore(); g.save(); g.beginPath(); g.rect(512, 0, 512, 512); g.clip(); puff(512, 0, 230, 62); g.restore();
  g.save(); g.beginPath(); g.rect(0, 512, 512, 512); g.clip(); for (let i = 0; i < 130; i++) { const a = R() * 6.28, d = Math.pow(R(), .8) * 150, s = 30 + R() * 66, x = 256 + Math.cos(a) * d, y = 768 + Math.sin(a) * d, k = 1 - d / 170, gr = g.createRadialGradient(x, y, 0, x, y, s); gr.addColorStop(0, `rgba(255,${120 + k * 125 | 0},${30 + k * 130 | 0},.26)`); gr.addColorStop(1, 'rgba(180,40,0,0)'); g.fillStyle = gr; g.beginPath(); g.arc(x, y, s, 0, 7); g.fill(); } g.restore();
  g.save(); g.translate(768, 768); const c0 = g.createRadialGradient(0, 0, 0, 0, 0, 230); c0.addColorStop(0, 'rgba(255,255,240,1)'); c0.addColorStop(.12, 'rgba(255,235,170,.95)'); c0.addColorStop(.35, 'rgba(255,160,50,.35)'); c0.addColorStop(1, 'rgba(255,90,10,0)'); g.fillStyle = c0; g.fillRect(-250, -250, 500, 500); for (let i = 0; i < 9; i++) { g.rotate(6.283 / 9 + (R() - .5) * .4); const l = 130 + R() * 110; const q = g.createLinearGradient(0, 0, l, 0); q.addColorStop(0, 'rgba(255,250,220,.95)'); q.addColorStop(1, 'rgba(255,140,30,0)'); g.fillStyle = q; g.beginPath(); g.moveTo(0, -17); g.lineTo(l, 0); g.lineTo(0, 17); g.fill(); } g.restore();
  return tx(c);
}
export function decalAtlas() { // trou dans le bois, éclat sur métal/pierre, brûlure, terre
  const [c, g] = cv(512), R = Math.random;
  const star = (x, y, r0, r1, n, col) => { g.fillStyle = col; g.beginPath(); for (let i = 0; i <= n; i++) { const a = i / n * 6.283, r = i % 2 ? r0 : r1 * (.55 + R() * .6); g.lineTo(x + Math.cos(a) * r * (i % 4 < 2 ? .7 : 1), y + Math.sin(a) * r); } g.fill(); };
  star(128, 128, 30, 96, 26, 'rgba(196,160,112,.95)'); star(128, 128, 24, 62, 22, 'rgba(120,84,50,.95)'); const h = g.createRadialGradient(128, 128, 4, 128, 128, 34); h.addColorStop(0, 'rgba(4,3,2,1)'); h.addColorStop(.8, 'rgba(16,10,6,1)'); h.addColorStop(1, 'rgba(30,18,10,0)'); g.fillStyle = h; g.beginPath(); g.arc(128, 128, 34, 0, 7); g.fill();
  star(384, 128, 40, 88, 24, 'rgba(205,205,205,.75)'); const m = g.createRadialGradient(384, 128, 2, 384, 128, 40); m.addColorStop(0, 'rgba(18,18,20,1)'); m.addColorStop(.7, 'rgba(70,70,74,.95)'); m.addColorStop(1, 'rgba(210,210,214,.5)'); g.fillStyle = m; g.beginPath(); g.arc(384, 128, 40, 0, 7); g.fill();
  for (let i = 0; i < 260; i++) { const a = R() * 6.28, d = Math.pow(R(), .6) * 112, s = 8 + R() * 30, x = 128 + Math.cos(a) * d, y = 384 + Math.sin(a) * d, q = g.createRadialGradient(x, y, 0, x, y, s); q.addColorStop(0, `rgba(12,9,7,${.3 * (1 - d / 124)})`); q.addColorStop(1, 'rgba(12,9,7,0)'); g.fillStyle = q; g.fillRect(x - s, y - s, 2 * s, 2 * s); }
  for (let i = 0; i < 90; i++) { const a = R() * 6.28, d = Math.pow(R(), .7) * 90, s = 6 + R() * 18, x = 384 + Math.cos(a) * d, y = 384 + Math.sin(a) * d; g.fillStyle = `rgba(${60 + R() * 40 | 0},${42 + R() * 26 | 0},${26 + R() * 16 | 0},.3)`; g.beginPath(); g.arc(x, y, s, 0, 7); g.fill(); }
  return tx(c);
}
