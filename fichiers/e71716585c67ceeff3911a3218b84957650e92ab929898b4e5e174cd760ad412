// Chicken Espion HD : formes biseautées et matériaux réalistes.
import { THREE, LAY, NL, TS } from './tex.js';
export { THREE, LAY };
export function rng(seed) { let a = seed >>> 0; return () => { a = (a + 0x6D2B79F5) | 0; let t = Math.imul(a ^ (a >>> 15), 1 | a); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; }; }
export const clamp = (v, a, b) => v < a ? a : v > b ? b : v, lerp = (a, b, t) => a + (b - a) * t;
const COL = new THREE.Color(), V = new THREE.Vector3(), NM = new THREE.Matrix3();

/* ---------- Formes ---------- */
export function boxShape(w, h, d, bev) {
  const s = [w / 2, h / 2, d / 2], b = bev === undefined ? Math.min(.014, Math.min(w, h, d) * .22) : bev, p = [], n = [], u = [], i = [], id = {};
  for (let c = 0; c < 8; c++) { const q = [c & 1 ? 1 : -1, c & 2 ? 1 : -1, c & 4 ? 1 : -1]; for (let a = 0; a < 3; a++) { id[c * 3 + a] = p.length / 3; const e = [0, 1, 2].map(k => q[k] * (k === a ? s[k] : s[k] - b)); p.push(...e); n.push(a === 0 ? q[0] : 0, a === 1 ? q[1] : 0, a === 2 ? q[2] : 0); const o = [0, 1, 2].filter(k => k !== a), lo = s[o[0]] > s[o[1]] ? 0 : 1; u.push(e[o[1 - lo]], e[o[lo]]); } }
  const quad = (a, b2, c, d2, nx) => { const A = a * 3, B = b2 * 3, C = c * 3, ux = p[B] - p[A], uy = p[B + 1] - p[A + 1], uz = p[B + 2] - p[A + 2], vx = p[C] - p[A], vy = p[C + 1] - p[A + 1], vz = p[C + 2] - p[A + 2]; const k = (uy * vz - uz * vy) * nx[0] + (uz * vx - ux * vz) * nx[1] + (ux * vy - uy * vx) * nx[2]; k > 0 ? i.push(a, b2, c, a, c, d2) : i.push(a, c, b2, a, d2, c); };
  for (let a = 0; a < 3; a++) { const x = 1 << (a + 1) % 3, y = 1 << (a + 2) % 3, z = 1 << a; for (const q of [0, 1]) { const o = q * z, m = [0, 0, 0]; m[a] = q ? 1 : -1; quad(id[o * 3 + a], id[(o | x) * 3 + a], id[(o | x | y) * 3 + a], id[(o | y) * 3 + a], m); } if (b > 0) for (const q of [0, 1]) for (const r of [0, 1]) { const o = q * x + r * y, m = [0, 0, 0]; m[(a + 1) % 3] = q ? 1 : -1; m[(a + 2) % 3] = r ? 1 : -1; quad(id[o * 3 + (a + 1) % 3], id[(o | z) * 3 + (a + 1) % 3], id[(o | z) * 3 + (a + 2) % 3], id[o * 3 + (a + 2) % 3], m); } }
  if (b > 0) for (let c = 0; c < 8; c++) { const m = [c & 1 ? 1 : -1, c & 2 ? 1 : -1, c & 4 ? 1 : -1]; (m[0] * m[1] * m[2] > 0) ? i.push(id[c * 3], id[c * 3 + 1], id[c * 3 + 2]) : i.push(id[c * 3], id[c * 3 + 2], id[c * 3 + 1]); }
  return { p, n, u, i };
}
const cyc = {};
export function cylShape(rt, rb, h, seg = 14, cap = true) {
  const k = [rt, rb, h, seg, cap].join(); if (cyc[k]) return cyc[k]; const p = [], n = [], u = [], i = [], sl = (rb - rt) / h, q = 1 / Math.hypot(1, sl);
  for (let a = 0; a <= seg; a++) { const t = a / seg * Math.PI * 2, s = Math.sin(t), c = Math.cos(t); p.push(s * rb, -h / 2, c * rb, s * rt, h / 2, c * rt); n.push(s * q, sl * q, c * q, s * q, sl * q, c * q); const w = a / seg * Math.PI * 2 * Math.max(rt, rb); u.push(w, 0, w, h); if (a < seg) { const o = a * 2; i.push(o, o + 2, o + 1, o + 1, o + 2, o + 3); } }
  if (cap) for (const [y, r, d] of [[h / 2, rt, 1], [-h / 2, rb, -1]]) { if (r < .004) continue; const o = p.length / 3; p.push(0, y, 0); n.push(0, d, 0); u.push(0, 0); for (let a = 0; a <= seg; a++) { const t = a / seg * Math.PI * 2; p.push(Math.sin(t) * r, y, Math.cos(t) * r); n.push(0, d, 0); u.push(Math.sin(t) * r, Math.cos(t) * r); if (a < seg) d > 0 ? i.push(o, o + 1 + a, o + 2 + a) : i.push(o, o + 2 + a, o + 1 + a); } }
  return cyc[k] = { p, n, u, i };
}
const spc = {};
export function ballShape(ws = 16, hs = 12) { const k = ws + '_' + hs; if (spc[k]) return spc[k]; const g = new THREE.SphereGeometry(1, ws, hs), a = g.attributes, u = []; for (let j = 0; j < a.uv.count; j++) u.push(a.uv.getX(j) * 5, a.uv.getY(j) * 3); return spc[k] = { p: [...a.position.array], n: [...a.normal.array], u, i: [...g.index.array] }; }
/* Caillou ou motte : boule bosselée */
export function rockShape(r, amp = .28, ws = 9, hs = 7) { const b = ballShape(ws, hs), p = [...b.p], o = r() * 99; for (let j = 0; j < p.length; j += 3) { const f = 1 + amp * (Math.sin(p[j] * 3.1 + o) * Math.cos(p[j + 1] * 2.7 + o * 2) + .6 * Math.sin(p[j + 2] * 4.3 + o * 3)); p[j] *= f; p[j + 1] *= f; p[j + 2] *= f; } const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.Float32BufferAttribute(p, 3)); g.setIndex(b.i); g.computeVertexNormals(); return { p, n: [...g.attributes.normal.array], u: b.u, i: b.i }; }
/* Tube qui suit une courbe (branches, câbles, crochets) */
export function tubeShape(pts, rad, seg = 8) {
  const p = [], n = [], u = [], i = [], up = new THREE.Vector3(0, 1, .01), T = new THREE.Vector3(), A = new THREE.Vector3(), B = new THREE.Vector3(); let L = 0;
  pts.forEach((q, k) => { const a = pts[Math.max(0, k - 1)], b = pts[Math.min(pts.length - 1, k + 1)]; T.set(b[0] - a[0], b[1] - a[1], b[2] - a[2]).normalize(); A.crossVectors(T, Math.abs(T.y) > .95 ? new THREE.Vector3(1, 0, 0) : up).normalize(); B.crossVectors(T, A); const r = Array.isArray(rad) ? rad[k] : rad; if (k) L += Math.hypot(q[0] - pts[k - 1][0], q[1] - pts[k - 1][1], q[2] - pts[k - 1][2]); for (let s = 0; s <= seg; s++) { const t = s / seg * Math.PI * 2, c = Math.cos(t), d = Math.sin(t), nx = A.x * c + B.x * d, ny = A.y * c + B.y * d, nz = A.z * c + B.z * d; p.push(q[0] + nx * r, q[1] + ny * r, q[2] + nz * r); n.push(nx, ny, nz); u.push(t * Math.max(.03, r), L); if (k < pts.length - 1 && s < seg) { const o = k * (seg + 1) + s; i.push(o, o + seg + 1, o + 1, o + 1, o + seg + 1, o + seg + 2); } } });
  // sens des faces vers l'extérieur
  const a = i[0] * 3, b = i[1] * 3, c = i[2] * 3, x = [p[b] - p[a], p[b + 1] - p[a + 1], p[b + 2] - p[a + 2]], y = [p[c] - p[a], p[c + 1] - p[a + 1], p[c + 2] - p[a + 2]]; if ((x[1] * y[2] - x[2] * y[1]) * n[a] + (x[2] * y[0] - x[0] * y[2]) * n[a + 1] + (x[0] * y[1] - x[1] * y[0]) * n[a + 2] < 0) for (let k = 0; k < i.length; k += 3) [i[k + 1], i[k + 2]] = [i[k + 2], i[k + 1]];
  return { p, n, u, i };
}
export class Geo {
  constructor(r) { this.p = []; this.n = []; this.c = []; this.u = []; this.l = []; this.i = []; this.r = r || Math.random; }
  get v() { return this.p.length / 3; }
  add(sh, m, color, L = LAY.smooth, jit = .07, uvo = true) {
    const o = this.v, r = this.r, k = 1 + (r() - .5) * 2 * jit, hx = (r() - .5) * jit * .35; COL.set(color); const cr = COL.r * k * (1 + hx), cg = COL.g * k, cb = COL.b * k * (1 - hx), ou = uvo ? r() * 7 : 0, ov = uvo ? r() * 7 : 0, t = TS[L % NL]; NM.getNormalMatrix(m);
    for (let j = 0; j < sh.p.length; j += 3) { V.set(sh.p[j], sh.p[j + 1], sh.p[j + 2]).applyMatrix4(m); this.p.push(V.x, V.y, V.z); V.set(sh.n[j], sh.n[j + 1], sh.n[j + 2]).applyMatrix3(NM).normalize(); this.n.push(V.x, V.y, V.z); this.c.push(cr, cg, cb); this.l.push(L); } for (let j = 0; j < sh.u.length; j += 2) this.u.push(sh.u[j] / t + ou, sh.u[j + 1] / t + ov);
    const flip = m.determinant() < 0; for (let j = 0; j < sh.i.length; j += 3) flip ? this.i.push(sh.i[j] + o, sh.i[j + 2] + o, sh.i[j + 1] + o) : this.i.push(sh.i[j] + o, sh.i[j + 1] + o, sh.i[j + 2] + o); return [o, this.v];
  }
  build() { const g = new THREE.BufferGeometry(), f = (n, a, s) => g.setAttribute(n, new THREE.Float32BufferAttribute(a, s)); f('position', this.p, 3); f('normal', this.n, 3); f('color', this.c, 3); f('uv', this.u, 2); f('lay', this.l, 1); g.setIndex(this.v > 65535 ? new THREE.Uint32BufferAttribute(this.i, 1) : new THREE.Uint16BufferAttribute(this.i, 1)); return g; }
}
export const mat4 = (x, y, z, rx = 0, ry = 0, rz = 0, sx = 1, sy = 1, sz = 1) => new THREE.Matrix4().compose(new THREE.Vector3(x, y, z), new THREE.Quaternion().setFromEuler(new THREE.Euler(rx, ry, rz)), new THREE.Vector3(sx, sy, sz));

/* ---------- Le matériau commun : une seule matière pour tout le décor, choisie sommet par sommet ---------- */
export const U = { tA: { value: null }, tN: { value: null }, uT: { value: 0 }, uSnow: { value: 0 }, uWet: { value: 0 }, uSoil: { value: new THREE.Color('#6d4c2e') }, uMe: { value: new THREE.Vector4(0, 0, 0, 0) }, uWind: { value: 1 }, uGl: { value: 0 }, uEau: { value: 0 }, uLm: { value: null }, uIn: { value: new THREE.Vector4(1, 1, 3, 0) }, uIk: { value: new THREE.Vector4(.3, .5, .3, 1) } };
/* Lumière des pièces : une carte vue de dessus remplace la lumière du ciel à l'intérieur. uIn = demi-taille, hauteur, actif ; uIk = ciel restant, reflets, sol ciré, saleté du sol. */
export const LITU = 'uniform sampler2D uLm; uniform vec4 uIn,uIk; ', LIT = (P, N, spec = true) => `if(uIn.w>.5){vec3 gN=normalize(${N}); float ins=step(abs(${P}.x),uIn.x+.62)*step(abs(${P}.z),uIn.y+.62)*step(${P}.y,uIn.z+.02); vec2 lq=(${P}.xz+gN.xz*.3)/(uIn.xy+1.)*.5+.5; vec3 lm=texture2D(uLm,lq).rgb; vec3 pN=inverseTransformDirection(normal,viewMatrix); float lf=.6+.4*dot(pN,normalize(vec3(.22,1.,.16)))+.16*dot(pN-gN,vec3(.5,.7,.4)); lf*=mix(1.,.86,smoothstep(.0,uIn.z,${P}.y)*step(gN.y,.5)); reflectedLight.indirectDiffuse=mix(reflectedLight.indirectDiffuse,reflectedLight.indirectDiffuse*uIk.x+lm*max(lf,.12)*diffuseColor.rgb${spec ? '*(1.-metalnessFactor)' : ''},ins); ${spec ? 'reflectedLight.indirectSpecular*=mix(1.,uIk.y*min(1.6,.35+dot(lm,vec3(.45))),ins);' : ''}}\n`;
/* Sous l'eau : le soleil dessine un filet mouvant sur tout ce qu'il touche. */
export const CAUS = 'uniform float uEau; float caus(vec2 p){float t=uT; float s=0.; for(int i=0;i<2;i++){float a=sin(p.x*1.7+sin(p.y*1.3+t*.7)*1.2+t*.5),b=sin(p.y*1.9+sin(p.x*1.1-t*.6)*1.3-t*.45),c=sin((p.x+p.y)*1.25+sin(p.x*1.9-p.y*.7+t*.4)+t*.35); s+=pow(1.-min(1.,abs(a+b+c)*.55),3.)*(i==0?1.:.6); p=mat2(1.5,.9,-.9,1.5)*p+3.7;} return s;}\n', EAU = P => `if(uEau>.5){float cz=.5+caus(${P}.xz*.85+${P}.y*.5)*1.9; reflectedLight.directDiffuse*=cz; reflectedLight.directSpecular*=cz;}\n`;
export function uber(kind = 'world', o = {}) {
  const m = new THREE.MeshStandardMaterial({ vertexColors: true, roughness: 1, metalness: 0, envMapIntensity: 1, ...o }), hen = kind === 'hen', deb = kind === 'debris', w = kind === 'world';
  m.onBeforeCompile = s => {
    Object.assign(s.uniforms, { tA: U.tA, tN: U.tN, uSnow: U.uSnow, uSoil: U.uSoil, uLm: U.uLm, uIn: U.uIn, uIk: U.uIk, uEau: U.uEau, uT: U.uT, uGl: U.uGl }); if (hen) s.uniforms.uBr = m.userData.br;
    s.vertexShader = s.vertexShader.replace('#include <common>', `#include <common>
attribute float lay; varying vec2 vU; flat varying float vL; varying vec3 vWp; varying vec3 vWn; ${hen ? 'attribute float iBr; flat varying float vB;' : ''} ${deb ? 'attribute vec4 iUv;' : ''}`).replace('#include <begin_vertex>', `#include <begin_vertex>
vU=uv; vL=lay; ${hen ? 'vB=iBr;' : ''} ${deb ? 'vU=uv*iUv.xy+iUv.z; vL=iUv.w;' : ''} vec4 wq=vec4(transformed,1.); vec3 wn=objectNormal;
#ifdef USE_INSTANCING
wq=instanceMatrix*wq; wn=mat3(instanceMatrix)*wn;
#endif
vWp=(modelMatrix*wq).xyz; vWn=mat3(modelMatrix)*wn;`);
    s.fragmentShader = s.fragmentShader.replace('#include <common>', `#include <common>
precision highp sampler2DArray; uniform sampler2DArray tA,tN; ${LITU} uniform float uT; ${CAUS} uniform float uSnow,uGl; uniform vec3 uSoil; varying vec2 vU; flat varying float vL; varying vec3 vWp; varying vec3 vWn; ${hen ? 'uniform vec3 uBr[18]; flat varying float vB;' : ''}`)
      .replace('#include <map_fragment>', `float lz=floor(vL/20.+.01); float li=vL-lz*20.; vec4 dA=texture(tA,vec3(vU,li)); vec4 dN=texture(tN,vec3(vU,li)); if(uIn.w>.5){float pr=li<.5||abs(li-12.)<.5?.95:li<1.5?.52:abs(li-3.)<.5?.5:0.; dA=mix(dA,vec4(.5,.5,.5,.72),pr); dN.rg=mix(dN.rg,vec2(.5),pr*.85); dN.a=mix(dN.a,1.,pr); if(li<.5||abs(li-12.)<.5) dN.b=.62;} // chez soi, la peinture n'est ni fissurée ni usée`)
      .replace('#include <color_fragment>', `vec3 vc=vColor.rgb; ${hen ? `if(li>7.5&&li<8.5){int b=int(vB+.5),z=int(lz+.5); vec3 q=uBr[b*3+z]; float e=abs(vU.x-.5);
 if(b==3){float br=smoothstep(.42,.58,.5+.5*sin((vU.y*2.1+.15)*6.2831)); q=mix(vec3(.035,.035,.045),vec3(.62,.61,.6),br);}
 if(b==4&&z<2){float ed=max(smoothstep(.34,.5,e),smoothstep(.8,1.,vU.y)); q=mix(q,q*vec3(.38,.3,.25),ed*.8);}
 if(b==1){q*=mix(1.,.62,smoothstep(.2,.48,e));} if(b==5&&z==1){q=mix(q,vec3(.03,.02,.02),smoothstep(.14,.0,e));} vc*=q;}` : ''}
 diffuseColor.rgb=mix(dA.rgb,vc*dA.rgb*2.,dN.a);
 ${w ? `float gr=smoothstep(.6,-.05,vWp.y+(dA.a-.5)*.35)*.5*(1.-uSnow)*uIk.w; diffuseColor.rgb=mix(diffuseColor.rgb,uSoil*(.35+dA.a*.7),gr);
 float sn=uSnow*smoothstep(.42,.78,normalize(vWn).y+(dA.a-.5)*.35)*step(li,15.5)*(abs(li-10.)<.5?0.:1.); diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.8,.85,.92),sn);` : 'float sn=0.;'}`)
      .replace('#include <emissivemap_fragment>', hen ? '' : `if(uGl>.5&&li>14.5&&li<15.5&&vc.b>vc.r*1.12){vec3 gp=vWp*vec3(1.1,.7,1.1); float gc=texture(tA,vec3(gp.xz*.3+gp.y*.21,16.)).a*.6+texture(tA,vec3(gp.zy*.45+gp.x*.13,10.)).a*.4; float gr2=pow(1.-saturate(abs(dot(normalize(vViewPosition),normal))),2.2); diffuseColor.rgb*=.72+.5*gc; totalEmissiveRadiance+=vc*(.05+.16*gc*gc+.34*gr2); }`)
      .replace('#include <roughnessmap_fragment>', 'float roughnessFactor=mix(dN.b,.62,sn); if(uIn.w>.5&&vWp.y<.004&&abs(li-9.)>.5) roughnessFactor=mix(roughnessFactor,uIk.z,.85);').replace('#include <metalnessmap_fragment>', 'float metalnessFactor=(abs(li-4.)<.5||abs(li-13.)<.5)?dN.a*.8*(1.-sn):0.;')
      .replace('#include <normal_fragment_maps>', `{vec3 mn=vec3(dN.rg*2.-1.,0.); mn.xy*=1.-.6*sn; mn.z=sqrt(max(0.,1.-dot(mn.xy,mn.xy))); vec3 a0=dFdx(-vViewPosition),a1=dFdy(-vViewPosition); vec2 b0=dFdx(vU),b1=dFdy(vU); vec3 N=normal,c1=cross(a1,N),c0=cross(N,a0); vec3 T=c1*b0.x+c0*b1.x,B=c1*b0.y+c0*b1.y; float dt=max(dot(T,T),dot(B,B)); float sc=dt==0.?0.:inversesqrt(dt)*faceDirection; normal=normalize(T*mn.x*sc+B*mn.y*sc+N*mn.z);}`)
      .replace('#include <aomap_fragment>', `${LIT('vWp', 'vWn')} ${EAU('vWp')} float cav=mix(.5,1.,smoothstep(.02,.5,dA.a)); reflectedLight.indirectDiffuse*=cav; reflectedLight.indirectSpecular*=cav*cav; reflectedLight.directDiffuse*=mix(.72,1.,cav);
 ${hen ? 'if(vB>1.5&&vB<2.5&&li>7.5&&li<8.5){float f=pow(1.-saturate(dot(normal,normalize(vViewPosition))),2.); totalEmissiveRadiance+=0.; reflectedLight.directSpecular+=vec3(.05,.24,.19)*f*(.3+dA.a)*(reflectedLight.directDiffuse+reflectedLight.indirectDiffuse*.6);} if(li>7.5&&li<8.5){vec3 Lh=directionalLights[0].direction; float bk=pow(saturate(dot(normalize(vViewPosition),-Lh)),3.); reflectedLight.directDiffuse+=directionalLights[0].color*diffuseColor.rgb*bk*.22*pow(1.-saturate(dot(normal,normalize(vViewPosition))),1.5);}' : ''}`);
  };
  m.customProgramCacheKey = () => 'uber' + kind; return m;
}
const WIND = `uniform float uT; uniform float uWind; vec3 gust(vec3 w){float a=sin(uT*1.1+w.x*.35+w.z*.22)+.5*sin(uT*2.3+w.x*.9-w.z*.6); return vec3(a*.6+.35*sin(uT*5.+w.x*3.),0.,a*.35+.25*cos(uT*4.3+w.z*3.1))*uWind;}`;
/* Feuillage découpé, traversé par la lumière */
export function foliage(map, tint = '#ffffff', sway = .05) {
  const m = new THREE.MeshStandardMaterial({ map, color: tint, alphaTest: .42, side: THREE.DoubleSide, roughness: .72, vertexColors: true, envMapIntensity: .75 });
  m.onBeforeCompile = s => {
    Object.assign(s.uniforms, { uT: U.uT, uWind: U.uWind, uSnow: U.uSnow, uLm: U.uLm, uIn: U.uIn, uIk: U.uIk, uEau: U.uEau });
    s.vertexShader = s.vertexShader.replace('#include <common>', `#include <common>\nvarying vec3 vWn; varying vec3 vWp;${WIND}`).replace('#include <begin_vertex>', `#include <begin_vertex>\nvWn=mat3(modelMatrix)*normal; {vec3 w=(modelMatrix*vec4(position,1.)).xyz; transformed+=gust(w)*${sway.toFixed(3)}*smoothstep(.0,3.,w.y);}`).replace('#include <project_vertex>', '#include <project_vertex>\n{vec4 wq=vec4(transformed,1.);\n#ifdef USE_INSTANCING\nwq=instanceMatrix*wq;\n#endif\nvWp=(modelMatrix*wq).xyz;}');
    s.fragmentShader = s.fragmentShader.replace('#include <common>', '#include <common>\nvarying vec3 vWn; varying vec3 vWp; uniform float uSnow; uniform float uT; ' + CAUS + LITU).replace('#include <normal_fragment_begin>', 'float faceDirection=gl_FrontFacing?1.:-1.; vec3 normal=normalize(vNormal); vec3 nonPerturbedNormal=normal;')
      .replace('#include <color_fragment>', '#include <color_fragment>\n {float nd=length(vViewPosition); if(nd<1.&&nd<.4+.6*fract(sin(dot(gl_FragCoord.xy,vec2(12.9898,78.233)))*43758.5453)) discard;} float sf=uSnow*smoothstep(.15,.75,normalize(vWn).y); diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.82,.87,.94),sf*.9);')
      .replace('#include <lights_fragment_end>', '#include <lights_fragment_end>\n{vec3 Lh=directionalLights[0].direction,Vv=normalize(vViewPosition); float bk=pow(saturate(dot(Vv,-Lh)),4.)*1.1+.22*saturate(dot(-normal,Lh)); reflectedLight.directDiffuse+=directionalLights[0].color*diffuseColor.rgb*vec3(1.05,1.1,.5)*bk*.32*(1.-uSnow*.7);}').replace('#include <aomap_fragment>', LIT('vWp', 'vec3(0.,1.,0.)', false) + EAU('vWp'));
  };
  m.customProgramCacheKey = () => 'fol' + sway; return m;
}
/* Herbe : chaque brin est une instance qui plie sous le vent et sous les pattes */
export function grassMat() {
  const m = new THREE.MeshStandardMaterial({ side: THREE.DoubleSide, roughness: .78, envMapIntensity: .8 });
  m.onBeforeCompile = s => {
    Object.assign(s.uniforms, { uT: U.uT, uWind: U.uWind, uMe: U.uMe });
    s.vertexShader = s.vertexShader.replace('#include <common>', `#include <common>\nattribute vec4 aO; attribute vec4 aC; varying vec3 vG; varying float vH; uniform vec4 uMe; ${WIND}`)
      .replace('#include <beginnormal_vertex>', 'float gc=cos(aO.z),gs=sin(aO.z); vec3 objectNormal=normalize(vec3(gs*.45+position.x*9.*gc,.9,gc*.45-position.x*9.*gs));')
      .replace('#include <begin_vertex>', `float t=position.y; vec3 transformed=vec3(position.x*gc,0.,-position.x*gs)*(1.+aO.w*.6); vec3 rt=vec3(aO.x,0.,aO.y); float ln=aC.w; vec3 bend=vec3(gs,0.,gc)*ln*t*t*aO.w; vec3 g=gust(rt)*t*t*aO.w*.32; vec2 dv=rt.xz-uMe.xz; float dd=length(dv); float ps=smoothstep(.42,.08,dd)*step(uMe.y,.35)*uMe.w; bend.xz+=normalize(dv+.0001)*ps*t*aO.w*.8; transformed+=rt+bend+g+vec3(0.,t*aO.w*(1.-ps*.55)-dot(bend.xz,bend.xz)*.6,0.); vG=aC.rgb; vH=t;`);
    s.fragmentShader = s.fragmentShader.replace('#include <common>', '#include <common>\nvarying vec3 vG; varying float vH;').replace('#include <color_fragment>', 'diffuseColor.rgb=vG*mix(.34,1.25,vH);')
      .replace('#include <normal_fragment_begin>', 'float faceDirection=1.; vec3 normal=normalize(vNormal); vec3 nonPerturbedNormal=normal;').replace('#include <lights_fragment_end>', '#include <lights_fragment_end>\n{vec3 Lh=directionalLights[0].direction,Vv=normalize(vViewPosition); float bk=pow(saturate(dot(Vv,-Lh)),3.); reflectedLight.directDiffuse+=directionalLights[0].color*diffuseColor.rgb*vec3(1.1,1.15,.4)*bk*.3*vH; reflectedLight.indirectDiffuse*=mix(.35,1.,vH);}');
  };
  m.customProgramCacheKey = () => 'grass'; return m;
}
export const bladeGeo = () => { const g = new THREE.InstancedBufferGeometry(), p = [], i = []; for (let k = 0; k < 4; k++) { const t = k / 3.6, w = .0056 * (1 - Math.pow(t, 1.8)); p.push(-w, t, 0, w, t, 0); if (k) { const o = (k - 1) * 2; i.push(o, o + 1, o + 2, o + 1, o + 3, o + 2); } } p.push(0, 1, 0); i.push(6, 7, 8); g.setAttribute('position', new THREE.Float32BufferAttribute(p, 3)); g.setAttribute('normal', new THREE.Float32BufferAttribute(new Array(p.length).fill(0).map((_, j) => j % 3 === 2 ? 1 : 0), 3)); g.setIndex(i); return g; };
