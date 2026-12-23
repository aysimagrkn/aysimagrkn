<div align="center">

```aura width=800 height=420
(() => {
  // Sabit tohumlu rastgelelik: her build ayni sahneyi uretir. Tohumu degistirirsen yeni bir manzara cikar.
  let seed = 11;
  const rnd = () => { seed = (seed * 16807) % 2147483647; return seed / 2147483647; };
  const between = (a, b) => a + rnd() * (b - a);
  const n1 = (v) => Math.round(v * 10) / 10;

  // Ucu centikli gercek sakura yapragi (taban 0,0 / uc yukari)
  const PETAL = 'M0 0C-4.4 -2.3 -5.4 -6.9 -2 -10.2C-1.2 -9.9 -0.5 -9.3 0 -8.5C0.5 -9.3 1.2 -9.9 2 -10.2C5.4 -6.9 4.4 -2.3 0 0Z';
  // Merkezden cikan isin: ercik ve damarlar tek path'te toplanir, animasyon akici kalir
  const ray = (deg, len) => `${(Math.sin(deg * Math.PI / 180) * len).toFixed(2)} ${(-Math.cos(deg * Math.PI / 180) * len).toFixed(2)}`;
  const VEINS = [0, 72, 144, 216, 288].map((d) => `M${ray(d, 1.6)}L${ray(d, 6.4)}M${ray(d - 20, 1.8)}L${ray(d - 18, 5.9)}M${ray(d + 20, 1.8)}L${ray(d + 18, 5.9)}`).join('');
  const TIPS = [18, 58, 96, 130, 168, 205, 246, 282, 322].map((d, i) => ray(d, i % 2 ? 3.8 : 4.7));
  const FALLING = 'M0 5C-4.4 2.7 -5.4 -1.9 -2 -5.2C-1.2 -4.9 -0.5 -4.3 0 -3.5C0.5 -4.3 1.2 -4.9 2 -5.2C5.4 -1.9 4.4 2.7 0 5Z';

  // Kalindan inceye dal: noktalardan gecen egriyi iki kenarli bir sekle cevirir
  const limb = (pts, w0, w1) => {
    const line = [];
    for (let i = 0; i < pts.length - 1; i++) {
      const [a, b, c, d] = [pts[i - 1] || pts[i], pts[i], pts[i + 1], pts[i + 2] || pts[i + 1]];
      for (let s = 0; s < 8; s++) {
        const t = s / 8;
        line.push([0, 1].map((k) => 0.5 * (2 * b[k] + (c[k] - a[k]) * t + (2 * a[k] - 5 * b[k] + 4 * c[k] - d[k]) * t * t + (3 * b[k] - a[k] - 3 * c[k] + d[k]) * t * t * t)));
      }
    }
    line.push(pts[pts.length - 1]);
    const up = [], down = [];
    line.forEach((p, i) => {
      const q = line[Math.min(i + 1, line.length - 1)], o = line[Math.max(i - 1, 0)];
      const len = Math.hypot(q[0] - o[0], q[1] - o[1]) || 1;
      const w = (w0 + (w1 - w0) * (i / line.length)) / 2 * (1 + 0.16 * Math.sin(i * 1.9));
      const nx = -(q[1] - o[1]) / len * w, ny = (q[0] - o[0]) / len * w;
      up.push(`${n1(p[0] - nx)} ${n1(p[1] - ny)}`);
      down.unshift(`${n1(p[0] + nx)} ${n1(p[1] + ny)}`);
    });
    return { shape: `M${up.join('L')}L${down.join('L')}Z`, rim: `M${up.join('L')}` };
  };

  // Cicek kumesi: [x, y, adet, yayilim, boyut]
  const cluster = ([x, y, count, spread, size]) => Array.from({ length: count }, (_, i) => {
    const a = i * 2.4 + rnd() * 1.2, r = spread * Math.sqrt((i + 0.3) / count);
    const kind = rnd() < 0.24 ? '#side' : '#bloom';
    return <use href={kind} transform={`translate(${n1(x + Math.cos(a) * r)} ${n1(y + Math.sin(a) * r * 0.8)}) rotate(${n1(between(-50, 50))}) scale(${n1(size * between(0.85, 1.2))} ${n1(size * between(0.72, 1.12))})`} />;
  });
  const shade = ([x, y, count, spread, size]) => Array.from({ length: count }, (_, i) => (
    <use href="#shade" transform={`translate(${n1(x + Math.cos(i * 2.1) * spread * 1.15)} ${n1(y + Math.sin(i * 2.1) * spread)}) rotate(${n1(between(0, 72))}) scale(${n1(size * 1.05)})`} />
  ));

  const LEFT = [
    limb([[-24, 142], [30, 108], [88, 84], [150, 72], [222, 50], [292, 42], [362, 26]], 17, 2),
    limb([[70, 90], [96, 60], [132, 38], [160, 14]], 6, 1.6),
    limb([[112, 78], [132, 104], [138, 134], [128, 160]], 4.6, 1.2),
    limb([[196, 58], [226, 72], [262, 76]], 3.4, 1),
    limb([[20, 114], [34, 146], [32, 180], [44, 208]], 6, 1.2),
    limb([[262, 44], [286, 24], [308, 6]], 3, 1),
  ];
  const RIGHT = [
    limb([[826, 214], [780, 236], [736, 240], [690, 256], [648, 252]], 12, 1.6),
    limb([[762, 238], [742, 266], [712, 286]], 4.4, 1.2),
    limb([[790, 230], [768, 204], [752, 182]], 4, 1.2),
  ];
  const LEFT_BLOOMS = [
    [16, 92, 5, 24, 1.9], [62, 74, 5, 20, 1.5], [44, 208, 4, 13, 1.2], [34, 160, 4, 14, 1.3], [128, 160, 4, 12, 1.1],
    [138, 122, 3, 11, 1.1], [110, 48, 5, 16, 1.4], [160, 16, 5, 17, 1.3], [152, 74, 5, 17, 1.3], [222, 50, 4, 14, 1.2],
    [262, 78, 3, 10, 1], [300, 40, 4, 12, 1.1], [308, 8, 3, 10, 1], [360, 26, 3, 9, 0.9],
  ];
  const RIGHT_BLOOMS = [
    [792, 216, 5, 19, 1.6], [752, 184, 4, 13, 1.2], [742, 244, 4, 15, 1.3], [710, 286, 4, 13, 1.1], [690, 254, 4, 12, 1.1], [648, 252, 3, 9, 0.9],
  ];
  const BUDS = [[374, 20, 40], [326, 30, 10], [276, 84, 120], [122, 178, 190], [52, 226, 170], [184, 34, 60], [632, 246, -70], [696, 300, -140], [738, 166, -20], [240, 34, 20]];

  // Sehir silueti: tek path icinde cok bina, dosya kucuk kalir
  const tower = (step, minH, maxH) => {
    const list = [];
    for (let x = -8; x < 800; ) { const w = between(step * 0.6, step * 1.3); list.push([x, 420 - between(minH, maxH), w]); x += w + between(-3, 5); }
    return list;
  };
  const FAR = tower(26, 52, 128), MID = tower(38, 34, 96), NEAR = tower(58, 16, 54);
  const mass = (list) => list.map(([x, y, w], i) => {
    const s = w * 0.22, mast = i % 3 === 0 ? `M${n1(x + w / 2 - 0.6)} ${n1(y - 26)}h1.2v18h-1.2Z` : '';
    return `M${n1(x)} 420V${n1(y)}h${n1(s)}v${i % 2 ? -8 : 0}h${n1(w - 2 * s)}v${i % 2 ? 8 : 0}h${n1(s)}V420Z${mast}`;
  }).join('');
  const lights = (list, chance, size) => {
    let d = '';
    list.forEach(([x, y, w]) => { for (let yy = y + 7; yy < 416; yy += 6) for (let xx = x + 4; xx < x + w - 4; xx += 5) if (rnd() < chance) d += `M${n1(xx)} ${n1(yy)}h${size}v${size}h-${size}Z`; });
    return d;
  };

  // Uc derinlikte dusen yapraklar: [adet, min boyut, max boyut, sure, opaklik]
  const petals = [[16, 0.6, 0.95, 17, 0.7], [15, 1.1, 1.6, 12, 0.95], [5, 2.2, 3, 8.5, 0.55]].flatMap(([count, s0, s1, dur, op], layer) =>
    Array.from({ length: count }, (_, i) => {
      const t = dur * between(0.88, 1.18);
      return (
        <g transform={`translate(${n1(((i + rnd()) / count) * 900 + 10)} -24)`} opacity={op}>
          <g class="fall" style={{ animationDuration: `${n1(t)}s`, animationDelay: `${n1(-t * ((i * 0.618 + rnd() * 0.2) % 1))}s` }}>
            <g class="sway" style={{ animationDuration: `${n1(between(2.6, 4.4))}s`, animationDelay: `${n1(-between(0, 4))}s` }}>
              <g transform={`scale(${n1(between(s0, s1) * 10) / 10})`}>
                <g class={i % 2 ? 'flip' : 'flop'} style={{ animationDuration: `${n1(between(3.4, 6.4))}s`, animationDelay: `${n1(-between(0, 6))}s` }}>
                  <path d={FALLING} fill={layer === 2 ? 'url(#petal-near)' : 'url(#petal-fall)'} />
                  <path d="M0 4.2L0 -1.6" stroke="#c65fc9" strokeWidth="0.35" opacity="0.55" />
                </g>
              </g>
            </g>
          </g>
        </g>
      );
    }));

  const name = { fontSize: 60, fontWeight: 700, letterSpacing: -1.8, lineHeight: 1.05 };
  const pill = (bg, color, border) => ({ padding: '7px 16px', background: bg, color, borderRadius: 100, fontSize: 12, border: `1px solid ${border}` });

  return (
    <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', background: 'linear-gradient(160deg, #050714 0%, #170b2e 55%, #0a1730 100%)', borderRadius: 18, fontFamily: 'Inter, sans-serif' }}>
      <style>{`
        .fall { animation: fall 12s linear infinite; }
        .sway { animation: sway 3.4s ease-in-out infinite alternate; }
        .flip { animation: flip 5s linear infinite; }
        .flop { animation: flop 5s linear infinite; }
        .twinkle { animation: twinkle 3.6s ease-in-out infinite; }
        .beacon { animation: beacon 2.4s ease-in-out infinite; }
        .win-a { animation: win 7s steps(1) infinite; }
        .win-b { animation: win 9s steps(1) infinite -4s; }
        #branch-l { transform-origin: -20px 140px; animation: breeze 7s ease-in-out infinite alternate; }
        #branch-r { transform-origin: 826px 214px; animation: breeze 8.5s ease-in-out infinite alternate-reverse; }
        #reticle { transform-origin: 704px 92px; animation: spin 48s linear infinite; }
        #reticle-in { transform-origin: 704px 92px; animation: spin 30s linear infinite reverse; }
        #sign { animation: neon 8s linear infinite; }
        #skycar { animation: skycar 13s linear infinite; }
        #skycar-b { animation: skycar-b 17s linear infinite -6s; }
        path[fill="#22d3ef"] { animation: glitch-c 6.5s steps(1) infinite; }
        path[fill="#ff4fd9"] { animation: glitch-m 6.5s steps(1) infinite; }
        @keyframes fall { 0% { transform: translate(0, 0); opacity: 0; } 6% { opacity: 1; } 90% { opacity: 1; } 100% { transform: translate(-190px, 462px); opacity: 0; } }
        @keyframes sway { from { transform: translate(-13px, 3px); } to { transform: translate(15px, -3px); } }
        @keyframes flip { 0% { transform: rotate(0deg) scale(1, 1); } 25% { transform: rotate(80deg) scale(1, 0.22); } 50% { transform: rotate(170deg) scale(1, 0.95); } 75% { transform: rotate(265deg) scale(0.3, 1); } 100% { transform: rotate(360deg) scale(1, 1); } }
        @keyframes flop { 0% { transform: rotate(40deg) scale(1, 0.9); } 30% { transform: rotate(-60deg) scale(0.25, 1); } 60% { transform: rotate(-190deg) scale(1, 1); } 80% { transform: rotate(-250deg) scale(1, 0.25); } 100% { transform: rotate(-320deg) scale(1, 0.9); } }
        @keyframes breeze { from { transform: rotate(-0.7deg); } to { transform: rotate(0.9deg); } }
        @keyframes twinkle { 0%, 100% { opacity: 0.2; } 50% { opacity: 1; } }
        @keyframes beacon { 0%, 60%, 100% { opacity: 0.15; } 75% { opacity: 1; } }
        @keyframes win { 0%, 100% { opacity: 1; } 34% { opacity: 0.35; } 41% { opacity: 1; } 72% { opacity: 0.5; } 80% { opacity: 1; } }
        @keyframes spin { to { transform: rotate(360deg); } }
        @keyframes neon { 0%, 61%, 64%, 67%, 100% { opacity: 1; } 62%, 65.5% { opacity: 0.25; } }
        @keyframes skycar { from { transform: translate(-60px, 318px); } to { transform: translate(860px, 296px); } }
        @keyframes skycar-b { from { transform: translate(860px, 336px); } to { transform: translate(-60px, 350px); } }
        @keyframes glitch-c { 0%, 100% { transform: translate(0, 0); } 88% { transform: translate(-7px, 2px); } 90% { transform: translate(5px, -2px); } 92% { transform: translate(-3px, 0); } 94% { transform: translate(0, 0); } }
        @keyframes glitch-m { 0%, 100% { transform: translate(0, 0); } 88% { transform: translate(8px, -2px); } 90% { transform: translate(-4px, 2px); } 92% { transform: translate(4px, 1px); } 94% { transform: translate(0, 0); } }
        @media (prefers-reduced-motion: reduce) { * { animation-play-state: paused !important; } }
      `}</style>

      <svg width="800" height="420" style={{ position: 'absolute', top: 0, left: 0 }}>
        <defs>
          <radialGradient id="violet"><stop offset="0%" stopColor="#a855f7" stopOpacity="0.5" /><stop offset="100%" stopColor="#a855f7" stopOpacity="0" /></radialGradient>
          <radialGradient id="gold"><stop offset="0%" stopColor="#facc15" stopOpacity="0.3" /><stop offset="100%" stopColor="#facc15" stopOpacity="0" /></radialGradient>
          <radialGradient id="cyan"><stop offset="0%" stopColor="#22d3ee" stopOpacity="0.3" /><stop offset="100%" stopColor="#22d3ee" stopOpacity="0" /></radialGradient>
          <radialGradient id="rose"><stop offset="0%" stopColor="#f472d0" stopOpacity="0.3" /><stop offset="100%" stopColor="#f472d0" stopOpacity="0" /></radialGradient>
          <linearGradient id="petal-a" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="0" y2="-10"><stop offset="0%" stopColor="#d556bd" /><stop offset="38%" stopColor="#f6a6de" /><stop offset="100%" stopColor="#fff1fb" /></linearGradient>
          <linearGradient id="petal-b" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="0" y2="-10"><stop offset="0%" stopColor="#b243b5" /><stop offset="45%" stopColor="#e98ed6" /><stop offset="100%" stopColor="#f9d3f3" /></linearGradient>
          <linearGradient id="petal-back" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="0" y2="-10"><stop offset="0%" stopColor="#3d1660" /><stop offset="100%" stopColor="#8a4aa8" /></linearGradient>
          <linearGradient id="petal-fall" gradientUnits="userSpaceOnUse" x1="0" y1="5" x2="0" y2="-5"><stop offset="0%" stopColor="#e879c9" /><stop offset="100%" stopColor="#ffeafa" /></linearGradient>
          <radialGradient id="petal-near"><stop offset="0%" stopColor="#ffd9f4" stopOpacity="0.95" /><stop offset="70%" stopColor="#f3a4de" stopOpacity="0.7" /><stop offset="100%" stopColor="#f3a4de" stopOpacity="0.1" /></radialGradient>
          <linearGradient id="bark" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#8d5a8f" /><stop offset="45%" stopColor="#5a3365" /><stop offset="100%" stopColor="#24112f" /></linearGradient>
          <linearGradient id="far" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#2c1a5e" /><stop offset="100%" stopColor="#4a2390" /></linearGradient>
          <linearGradient id="mid" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#150d38" /><stop offset="100%" stopColor="#2b1663" /></linearGradient>
          <linearGradient id="fog" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#c084fc" stopOpacity="0" /><stop offset="100%" stopColor="#c084fc" stopOpacity="0.34" /></linearGradient>
          <linearGradient id="trail" x1="0" y1="0" x2="1" y2="0"><stop offset="0%" stopColor="#22d3ee" stopOpacity="0" /><stop offset="100%" stopColor="#cffafe" /></linearGradient>
          <linearGradient id="trail-b" x1="1" y1="0" x2="0" y2="0"><stop offset="0%" stopColor="#ff4fd8" stopOpacity="0" /><stop offset="100%" stopColor="#ffd6f5" /></linearGradient>

          {/* Tam acmis cicek: 5 yaprak, damarlar, ercikler */}
          <g id="bloom">
            {[0, 72, 144, 216, 288].map((r, i) => <path d={PETAL} transform={`rotate(${r})`} fill={i % 2 ? 'url(#petal-b)' : 'url(#petal-a)'} stroke="#a63fae" strokeWidth="0.22" />)}
            <path d={VEINS} stroke="#c04fb8" strokeWidth="0.2" opacity="0.55" />
            <path d={TIPS.map((t) => `M0 0L${t}`).join('')} stroke="#ffe3f6" strokeWidth="0.26" />
            <path d={TIPS.map((t) => `M${t}h0.01`).join('')} stroke="#fde68a" strokeWidth="1.05" strokeLinecap="round" />
            <circle r="1.15" fill="#9d2f96" /><circle r="0.55" fill="#fde68a" />
          </g>
          {/* Yandan gorunen cicek */}
          <g id="side">
            <path d="M0 2L1.4 8" stroke="#6b3a74" strokeWidth="0.7" />
            <path d={PETAL} transform="rotate(-24) scale(0.9 0.95)" fill="url(#petal-b)" /><path d={PETAL} transform="rotate(26) scale(0.9 0.95)" fill="url(#petal-b)" />
            <path d={PETAL} transform="rotate(-62) scale(0.86 0.94)" fill="url(#petal-a)" stroke="#a63fae" strokeWidth="0.2" /><path d={PETAL} transform="rotate(62) scale(0.86 0.94)" fill="url(#petal-a)" stroke="#a63fae" strokeWidth="0.2" />
            <path d={PETAL} transform="scale(1.05 0.82)" fill="url(#petal-a)" stroke="#a63fae" strokeWidth="0.2" />
            <path d="M-2.1 0.4C-1.4 3 1.4 3 2.1 0.4L0 -1.6Z" fill="#8c2f7f" />
          </g>
          <g id="bud"><path d="M0 0L0 7" stroke="#6b3a74" strokeWidth="0.8" /><path d="M0 1C-3 -0.8 -2.8 -5 0 -7.4C2.8 -5 3 -0.8 0 1Z" fill="url(#petal-b)" /><path d="M0 1C-1.2 -1.4 -0.8 -4.6 0.7 -6.6" stroke="#ffe3f6" strokeWidth="0.4" fill="none" /><path d="M-1.9 -0.6C-1.2 2 1.2 2 1.9 -0.6L0 -2.2Z" fill="#8c2f7f" /></g>
          <g id="shade">{[0, 72, 144, 216, 288].map((r) => <path d={PETAL} transform={`rotate(${r})`} fill="url(#petal-back)" stroke="#2a1145" strokeWidth="0.3" />)}<circle r="1.3" fill="#35124f" /></g>
          {/* overflow: hidden yerine clipPath: Satori maskesi animasyonu yavaslatiyor */}
          <clipPath id="card"><rect x="0.5" y="0.5" width="799" height="419" rx="17.5" /></clipPath>
        </defs>
        <g clipPath="url(#card)">

        <ellipse cx="120" cy="350" rx="300" ry="200" fill="url(#violet)" />
        <ellipse cx="704" cy="92" rx="220" ry="170" fill="url(#gold)" />
        <ellipse cx="430" cy="420" rx="300" ry="130" fill="url(#cyan)" />
        <ellipse cx="90" cy="90" rx="240" ry="130" fill="url(#rose)" />

        {Array.from({ length: 34 }, (_, i) => <circle class={i % 2 ? 'twinkle' : ''} style={{ animationDelay: `${n1(-between(0, 4))}s` }} cx={n1(between(190, 790))} cy={n1(between(10, 220))} r={n1(between(0.6, 1.5))} fill={['#ffffff', '#e9d5ff', '#a5f3fc', '#fde68a'][i % 4]} opacity="0.75" />)}

        {/* Hilal ve hedefleme halkasi */}
        <g fill="none" stroke="#fde68a">
          <circle id="reticle" cx="704" cy="92" r="52" strokeWidth="1" strokeDasharray="2 7" opacity="0.6" />
          <g id="reticle-in" stroke="#22d3ee"><path d="M704 50A42 42 0 0 1 746 92" strokeWidth="1.2" opacity="0.75" /><path d="M704 134A42 42 0 0 1 662 92" strokeWidth="1.2" opacity="0.75" /></g>
          <path d="M704 32V24M704 152V160M644 92H636M764 92H772" strokeWidth="1.2" opacity="0.8" />
        </g>
        <path d="M699 64A28.5 28.5 0 1 0 730 105A24 24 0 0 1 699 64Z" fill="#fde68a" />

        {/* Neon sehir */}
        <path d={mass(FAR)} fill="url(#far)" opacity="0.62" />
        <path class="win-a" d={lights(FAR, 0.13, 1.4)} fill="#c4b5fd" opacity="0.75" />
        <g id="skycar"><rect x="-34" y="-0.8" width="34" height="1.6" fill="url(#trail)" /><circle r="1.8" fill="#ecfeff" /></g>
        <path d={mass(MID)} fill="url(#mid)" />
        <path d={lights(MID, 0.15, 1.8)} fill="#fde68a" opacity="0.8" />
        <path class="win-b" d={lights(MID, 0.09, 1.8)} fill="#22d3ee" opacity="0.9" />
        <g id="skycar-b"><rect x="0" y="-1" width="42" height="2" fill="url(#trail-b)" /><circle r="2.1" fill="#fff1fb" /></g>
        {MID.filter((_, i) => i % 3 === 0).map(([x, y, w], i) => <circle class="beacon" style={{ animationDelay: `${-0.7 * i}s` }} cx={n1(x + w / 2)} cy={n1(y - 27)} r="1.7" fill="#ff5c8a" />)}
        {MID.filter((_, i) => i % 4 === 1).map(([x, y, w], i) => <path d={`M${n1(x + w - 2.5)} ${n1(y + 3)}V414`} stroke={i % 2 ? '#22d3ee' : '#e879f9'} strokeWidth="1.3" opacity="0.8" />)}
        <rect y="320" width="800" height="100" fill="url(#fog)" />
        <path d={mass(NEAR)} fill="#0a0820" />
        <path class="win-a" d={lights(NEAR, 0.13, 2)} fill="#f0abfc" opacity="0.8" />

        {/* Neon tabela: yozakura, "gece sakurasi" */}
        <g transform="translate(600 340)">
          <ellipse cx="0" cy="11" rx="46" ry="60" fill="url(#rose)" />
          <rect x="-16" y="-15" width="32" height="56" rx="4" fill="#12071f" stroke="#ff4fd8" strokeWidth="1.4" />
          <g id="sign" fill="#ffb3ec">
            <path d="M1.2 1.2C1.9 1.8 2.7 2.7 3.1 3.2L4.6 2C4.2 1.4 3.3 0.6 2.6 0.1ZM1.6 -0.3H5.8C5.1 1.7 4.1 3.3 2.9 4.6C1.9 3.6 1.1 2.5 0.5 1.3C0.9 0.8 1.3 0.3 1.6 -0.3ZM-1.3 -8.2V-6.2H-8.9V-3.9H-4.8C-5.9 -1.3 -7.7 1.1 -9.7 2.7C-9.2 3.1 -8.3 4.1 -8 4.6C-7.4 4.1 -6.9 3.6 -6.4 3V10.6H-4V-0.2C-3.4 -1.3 -2.8 -2.4 -2.4 -3.4L-4 -3.9H0.8C-0.1 -1.7 -1.8 1 -3.9 2.6C-3.4 3 -2.6 3.7 -2.2 4.2C-1.8 3.9 -1.3 3.5 -0.9 3C-0.3 4.1 0.4 5.2 1.2 6.1C-0.2 7.2 -1.9 8 -3.7 8.6C-3.2 9 -2.4 10 -2.2 10.6C-0.3 9.9 1.4 9 2.9 7.8C4.4 9 6.1 10 8 10.6C8.4 10 9.1 9 9.6 8.5C7.7 8 6.1 7.2 4.6 6.1C6.4 4.1 7.8 1.6 8.6 -1.6L7 -2.3L6.6 -2.2H2.7C2.9 -2.6 3.1 -3.1 3.3 -3.5L1.8 -3.9H9V-6.2H1.2V-8.2Z" />
            <path d="M-2.6 15.2C-2 16.7 -1.4 18.6 -1.3 19.8L0.9 19.1C0.8 17.9 0.2 16.1 -0.5 14.6ZM1.6 14.3C2 15.9 2.3 17.9 2.3 19.1L4.6 18.7C4.5 17.5 4.2 15.5 3.7 14ZM6.9 14.3C6.5 16.2 5.6 18.7 4.8 20.3L6.9 21C7.7 19.5 8.6 17.2 9.4 15.1ZM-6.6 13.8V17.9H-9.1V20.2H-6.7C-7.3 22.6 -8.4 25.3 -9.6 26.9C-9.2 27.5 -8.7 28.4 -8.5 29.1C-7.8 28.1 -7.1 26.6 -6.6 25.1V32.6H-4.3V24.2C-3.9 25.1 -3.4 26 -3.1 26.7L-1.8 24.9L-1.9 24.8H-0.2C-0.7 26 -1.3 27.2 -1.7 28.1L0.4 29L0.7 28.5L2 29.2C0.8 29.9 -0.8 30.3 -2.8 30.5C-2.3 31.1 -1.8 32 -1.6 32.6C0.8 32.2 2.7 31.5 4.2 30.5C5.4 31.2 6.4 32 7.2 32.6L9.1 30.9C8.3 30.3 7.1 29.6 5.9 28.8C6.7 27.8 7.3 26.5 7.7 24.8H9.5V22.6H3.3L4.1 20.6L1.7 20.2C1.4 21 1.1 21.8 0.7 22.6H-2.6V23.7C-3.2 22.8 -4 21.6 -4.3 21.2V20.2H-2.2V17.9H-4.3V13.8ZM2.4 24.8H5.3C5 26 4.5 26.9 3.8 27.7C3.1 27.3 2.3 26.9 1.6 26.6Z" />
          </g>
        </g>

        {/* Sakura dallari */}
        <g id="branch-r">
          {RIGHT_BLOOMS.map(shade)}
          {RIGHT.map((l) => <path d={l.shape} fill="url(#bark)" />)}
          {RIGHT.map((l) => <path d={l.rim} fill="none" stroke="#d8b4fe" strokeWidth="0.7" opacity="0.5" />)}
          {BUDS.filter((b) => b[0] > 500).map(([x, y, r]) => <use href="#bud" transform={`translate(${x} ${y}) rotate(${r}) scale(1.25)`} />)}
          {RIGHT_BLOOMS.map(cluster)}
        </g>
        <g id="branch-l">
          {LEFT_BLOOMS.map(shade)}
          {LEFT.map((l) => <path d={l.shape} fill="url(#bark)" />)}
          {LEFT.map((l) => <path d={l.rim} fill="none" stroke="#d8b4fe" strokeWidth="0.8" opacity="0.7" />)}
          {BUDS.filter((b) => b[0] < 500).map(([x, y, r]) => <use href="#bud" transform={`translate(${x} ${y}) rotate(${r}) scale(1.25)`} />)}
          {LEFT_BLOOMS.map(cluster)}
        </g>

        <g>{petals}</g>

        {/* Cyberpunk HUD koseleri */}
        <g stroke="#fde68a" strokeWidth="1.2" fill="none" opacity="0.75">
          <path d="M778 46V22H744M22 374V398H56" />
          <path d="M732 22H645" stroke="#d8b4fe" strokeWidth="0.9" /><path d="M68 398H155" stroke="#22d3ee" strokeWidth="0.9" />
        </g>
        </g>
        <rect x="0.5" y="0.5" width="799" height="419" rx="17.5" fill="none" stroke="#d8b4fe" strokeOpacity="0.4" />
      </svg>

      <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', marginTop: -14 }}>
        <span style={{ fontSize: 11, color: '#22d3ee', letterSpacing: 4.5, marginBottom: 12 }}>NIGHT CITY // INF-SEC UNIT 05</span>
        <div style={{ position: 'relative', display: 'flex' }}>
          <span style={{ ...name, color: '#22d3ef', position: 'absolute', left: -1.8, top: 0 }}>Aysima Gorkan</span>
          <span style={{ ...name, color: '#ff4fd9', position: 'absolute', left: 1.8, top: 0 }}>Aysima Gorkan</span>
          <span style={{ ...name, color: '#ffffff' }}>Aysima Gorkan</span>
        </div>
        <span style={{ fontSize: 13, color: '#fde68a', marginTop: 14, letterSpacing: 3.6 }}>CYBERSECURITY · NETWORKS · CRYPTOGRAPHY</span>
        <div style={{ display: 'flex', gap: 10, marginTop: 22 }}>
          <span style={pill('rgba(60, 24, 104, 0.88)', '#ffffff', 'rgba(216, 180, 254, 0.55)')}>infosec student</span>
          <span style={pill('rgba(10, 52, 74, 0.88)', '#cffafe', 'rgba(34, 211, 238, 0.5)')}>honeypots & qa</span>
          <span style={pill('rgba(62, 48, 22, 0.88)', '#fef08a', 'rgba(250, 204, 21, 0.5)')}>linux · c · python</span>
        </div>
      </div>
    </div>
  );
})()
```

</div>

<p align="center">
  <img src="./assets/neon-sakura.gif" width="800" alt="Anime-style cyberpunk night: a girl with headphones works on her laptop under a cherry blossom tree above a neon city" />
</p>

```aura width=400 height=204 inline align=center
(() => {
  // Bal petegi: merkeze gelen istekler yakalanir, altta log satirlari akar
  const hex = (x, y, r) => `M${[0, 1, 2, 3, 4, 5].map((i) => `${(x + r * Math.sin(i * Math.PI / 3)).toFixed(1)} ${(y - r * Math.cos(i * Math.PI / 3)).toFixed(1)}`).join('L')}Z`;
  const ring = [0, 1, 2, 3, 4, 5].map((i) => [64 + 29.5 * Math.cos(i * Math.PI / 3), 56 + 29.5 * Math.sin(i * Math.PI / 3)]);
  const tag = { padding: '4px 10px', borderRadius: 100, fontSize: 10.5, color: '#cffafe', background: 'rgba(34,211,238,0.12)', border: '1px solid rgba(34,211,238,0.4)' };
  return (
    <div style={{ display: 'flex', width: '100%', height: '100%', padding: 6, fontFamily: 'Inter, sans-serif' }}>
      <style>{`
        .hit { animation: hit 3.6s ease-in infinite; }
        .cell { animation: cell 3.6s ease-out infinite; }
        .log { transform-box: fill-box; transform-origin: left; animation: log 6s ease-out infinite; }
        #core { animation: core 3.6s ease-out infinite; }
        @keyframes hit { 0% { transform: translate(0, 0); opacity: 0; } 15% { opacity: 1; } 55% { transform: var(--to); opacity: 1; } 60%, 100% { transform: var(--to); opacity: 0; } }
        @keyframes cell { 0%, 48% { fill-opacity: 0.08; } 58% { fill-opacity: 0.5; } 100% { fill-opacity: 0.08; } }
        @keyframes core { 0%, 52% { fill-opacity: 0.35; } 60% { fill-opacity: 1; } 100% { fill-opacity: 0.35; } }
        @keyframes log { 0% { transform: scaleX(0); } 14%, 88% { transform: scaleX(1); opacity: 1; } 100% { transform: scaleX(1); opacity: 0; } }
        @media (prefers-reduced-motion: reduce) { .hit, .cell, .log, #core { animation: none !important; } }
      `}</style>
      <div style={{ position: 'relative', display: 'flex', flex: 1, borderRadius: 16, background: 'linear-gradient(145deg, #070b1e, #1b0f3b)', border: '1px solid rgba(216,180,254,0.4)' }}>
        <svg width="388" height="192" style={{ position: 'absolute', top: 0, left: 0 }}>
          <g transform="translate(246 2)">
            {ring.map(([x, y], i) => <path class="cell" style={{ animationDelay: `${i * 0.12}s` }} d={hex(x, y, 15.5)} fill="#a855f7" fillOpacity="0.14" stroke="#c084fc" strokeWidth="1" strokeOpacity="0.75" />)}
            <path id="core" d={hex(64, 56, 15.5)} fill="#facc15" fillOpacity="0.55" stroke="#fde68a" strokeWidth="1.4" />
            <path d="M59 55V51.5A5 5 0 0 1 69 51.5V55M57 55H71V64H57Z" fill="none" stroke="#1b0f3b" strokeWidth="1.8" />
            {[[8, 14, '52px, 38px'], [122, 26, '-54px, 27px'], [14, 104, '46px, -44px']].map(([x, y, to], i) => <circle class="hit" style={{ '--to': `translate(${to})`, animationDelay: `${i * 0.18}s` }} cx={x} cy={y} r="2.6" fill={['#ff5cc8', '#22d3ee', '#ff5cc8'][i]} />)}
            {[[92, '#22d3ee'], [58, '#ff5cc8'], [78, '#22d3ee'], [44, '#fde68a']].map(([w, c], i) => (
              <g transform={`translate(16 ${125 + i * 12})`}><circle cx="0" cy="2" r="1.8" fill={c} /><rect class="log" style={{ animationDelay: `${i * 0.5}s` }} x="7" y="0.4" width={w} height="3.2" rx="1.6" fill={c} opacity="0.7" /></g>
            ))}
          </g>
        </svg>
        <div style={{ display: 'flex', flexDirection: 'column', width: 244, padding: '20px 0 18px 20px' }}>
          <span style={{ fontSize: 10.5, color: '#22d3ee', letterSpacing: 2 }}>SYS-01 // DEMO CENTER</span>
          <span style={{ fontSize: 18, fontWeight: 700, color: '#ffffff', marginTop: 10, letterSpacing: -0.4 }}>Demo Center Developer</span>
          <span style={{ fontSize: 13, color: '#e9d5ff', marginTop: 8, lineHeight: 1.5 }}>Developing a demo center platform</span>
          <div style={{ display: 'flex', gap: 4, marginTop: 'auto' }}><span style={tag}>Go</span><span style={tag}>React</span><span style={tag}>PostgreSQL</span><span style={tag}>Git</span></div>
        </div>
      </div>
    </div>
  );
})()
```

```aura width=400 height=204 inline align=center
(() => {
  // 32 bitlik IPv4 adresi: ilk 26 hucre ag (altin), son 6 hucre host. PREFIX'i degistirip deneyebilirsin.
  const PREFIX = 26;
  const tag = { padding: '4px 10px', borderRadius: 100, fontSize: 10.5, color: '#fef08a', background: 'rgba(250,204,21,0.12)', border: '1px solid rgba(250,204,21,0.42)' };
  return (
    <div style={{ display: 'flex', width: '100%', height: '100%', padding: 6, fontFamily: 'Inter, sans-serif' }}>
      <style>{`
        .net { animation: net 4.8s ease-in-out infinite; }
        .host { animation: host 2.4s steps(1) infinite; }
        @keyframes net { 0%, 30%, 100% { fill-opacity: 0.5; } 10% { fill-opacity: 1; } }
        @keyframes host { 0%, 100% { fill-opacity: 0.1; } 50% { fill-opacity: 0.6; } }
        @media (prefers-reduced-motion: reduce) { .net, .host { animation: none !important; } }
      `}</style>
      <div style={{ position: 'relative', display: 'flex', flex: 1, borderRadius: 16, background: 'linear-gradient(145deg, #070b1e, #1b0f3b)', border: '1px solid rgba(250,204,21,0.42)' }}>
        <svg width="388" height="192" style={{ position: 'absolute', top: 0, left: 0 }}>
          <g transform="translate(246 2)">
            {Array.from({ length: 32 }, (_, i) => {
              const net = i < PREFIX, x = 9 + (i % 8) * 13.4, y = 28 + Math.floor(i / 8) * 23;
              return <rect class={net ? 'net' : 'host'} style={{ animationDelay: `${net ? (i * 0.1).toFixed(1) : -((i * 0.7) % 2.4).toFixed(1)}s` }} x={x.toFixed(1)} y={y} width="10.4" height="16" rx="2.6" fill={net ? '#facc15' : '#22d3ee'} fillOpacity={net ? 0.6 : 0.2} stroke={net ? '#fde68a' : '#22d3ee'} strokeWidth="0.9" />;
            })}
          </g>
        </svg>
        <div style={{ position: 'absolute', right: 26, bottom: 34, width: 104, display: 'flex', justifyContent: 'space-between', fontSize: 12, fontWeight: 700 }}>
          <span style={{ color: '#fde68a' }}>{`/${PREFIX}`}</span>
          <span style={{ color: '#67e8f9' }}>{`${2 ** (32 - PREFIX) - 2} hosts`}</span>
        </div>
        <div style={{ display: 'flex', flexDirection: 'column', width: 244, padding: '20px 0 18px 20px' }}>
          <span style={{ fontSize: 10.5, color: '#fde68a', letterSpacing: 2 }}>SYS-02 // NET-CLI</span>
          <span style={{ fontSize: 21, fontWeight: 700, color: '#fde68a', marginTop: 10, letterSpacing: -0.4 }}>SubNetra</span>
          <span style={{ fontSize: 13, color: '#e9d5ff', marginTop: 8, lineHeight: 1.5, maxWidth: 205 }}>IPv4 / IPv6 network & subnet calculator CLI</span>
          <div style={{ display: 'flex', gap: 6, marginTop: 'auto' }}><span style={tag}>IPv4</span><span style={tag}>IPv6</span><span style={tag}>CLI</span></div>
        </div>
      </div>
    </div>
  );
})()
```

```aura width=400 height=204 inline align=center
(() => {
  // Kok sunucudan kayda inen DNS sorgusu
  const wires = ['M65 34C65 56 28 52 28 74', 'M65 34V74', 'M65 34C65 56 102 52 102 74', 'M65 90C65 112 24 108 24 128', 'M65 90C65 112 51 110 51 128', 'M65 90C65 112 79 110 79 128', 'M65 90C65 112 106 108 106 128'];
  const live = [1, 5];
  const tag = { padding: '4px 10px', borderRadius: 100, fontSize: 10.5, color: '#cffafe', background: 'rgba(34,211,238,0.12)', border: '1px solid rgba(34,211,238,0.4)' };
  return (
    <div style={{ display: 'flex', width: '100%', height: '100%', padding: 6, fontFamily: 'Inter, sans-serif' }}>
      <style>{`
        .q { stroke-dasharray: 12 70; animation: query 3.2s linear infinite; }
        #answer { animation: answer 3.2s ease-out infinite; }
        @keyframes query { from { stroke-dashoffset: 82; } to { stroke-dashoffset: 0; } }
        @keyframes answer { 0%, 70% { fill-opacity: 0.15; } 80% { fill-opacity: 0.9; } 100% { fill-opacity: 0.15; } }
        @media (prefers-reduced-motion: reduce) { .q, #answer { animation: none !important; } }
      `}</style>
      <div style={{ position: 'relative', display: 'flex', flex: 1, borderRadius: 16, background: 'linear-gradient(145deg, #070b1e, #1b0f3b)', border: '1px solid rgba(34,211,238,0.42)' }}>
        <svg width="388" height="192" style={{ position: 'absolute', top: 0, left: 0 }}>
          <g transform="translate(246 2)">
            {wires.map((d, i) => <path d={d} fill="none" stroke={live.includes(i) ? '#22d3ee' : '#7c5cc4'} strokeWidth="1.2" opacity={live.includes(i) ? 0.55 : 0.6} />)}
            {live.map((w, i) => <path class="q" style={{ animationDelay: `${i * 0.7 - 3}s` }} d={wires[w]} fill="none" stroke="#cffafe" strokeWidth="2.4" strokeLinecap="round" />)}
            <circle cx="65" cy="26" r="9" fill="#130a2c" stroke="#fde68a" strokeWidth="1.5" /><circle cx="65" cy="26" r="2.6" fill="#fde68a" />
            {[28, 65, 102].map((x) => <rect x={x - 13} y="74" width="26" height="16" rx="5" fill="#130a2c" stroke={x === 65 ? '#22d3ee' : '#8b6bd6'} strokeWidth="1.3" />)}
            {[28, 65, 102].map((x) => <path d={`M${x - 6} 82H${x + 6}`} stroke={x === 65 ? '#cffafe' : '#b79cf0'} strokeWidth="2" strokeLinecap="round" />)}
            {[24, 51, 79, 106].map((x, i) => <rect id={i === 2 ? 'answer' : `r${i}`} x={x - 12.3} y="128" width="24.6" height="20" rx="5" fill={i === 2 ? '#22d3ee' : '#a855f7'} fillOpacity="0.15" stroke={i === 2 ? '#22d3ee' : '#8b6bd6'} strokeWidth="1.2" />)}
          </g>
        </svg>
        {['A', 'AAAA', 'MX', 'TXT'].map((t, i) => <div style={{ position: 'absolute', left: 246 + [24, 51, 79, 106][i] - 14.8, top: 134, width: 30, display: 'flex', justifyContent: 'center', fontSize: t.length > 3 ? 7.2 : 9, fontWeight: 700, color: '#ffffff' }}>{t}</div>)}
        <div style={{ display: 'flex', flexDirection: 'column', width: 244, padding: '20px 0 18px 20px' }}>
          <span style={{ fontSize: 10.5, color: '#22d3ee', letterSpacing: 2 }}>SYS-03 // DNS</span>
          <span style={{ fontSize: 21, fontWeight: 700, color: '#ffffff', marginTop: 10, letterSpacing: -0.4 }}>NETICE DNS</span>
          <span style={{ fontSize: 13, color: '#e9d5ff', marginTop: 8, lineHeight: 1.5, maxWidth: 205 }}>DNS lookup, records & user management</span>
          <div style={{ display: 'flex', gap: 6, marginTop: 'auto' }}><span style={tag}>lookup</span><span style={tag}>records</span><span style={tag}>users</span></div>
        </div>
      </div>
    </div>
  );
})()
```

```aura width=400 height=204 inline align=center
(() => {
  // Radar taramasi: isin gecerken dugumler parlar
  const peers = [[92, 52, 40], [104, 92, 88], [72, 122, 152], [32, 104, 210], [38, 58, 292], [66, 40, 5]];
  const tag = { padding: '4px 10px', borderRadius: 100, fontSize: 10.5, color: '#fbe3ff', background: 'rgba(245,208,254,0.12)', border: '1px solid rgba(245,208,254,0.42)' };
  return (
    <div style={{ display: 'flex', width: '100%', height: '100%', padding: 6, fontFamily: 'Inter, sans-serif' }}>
      <style>{`
        #sweep { transform-origin: 65px 82px; animation: sweep 5s linear infinite; }
        .peer { animation: peer 5s linear infinite; }
        .wave { transform-box: fill-box; transform-origin: center; animation: wave 5s ease-out infinite; }
        @keyframes sweep { to { transform: rotate(360deg); } }
        @keyframes peer { 0% { opacity: 1; } 55%, 98% { opacity: 0.3; } 100% { opacity: 1; } }
        @keyframes wave { 0% { transform: scale(0.4); opacity: 0.9; } 30%, 100% { transform: scale(1.7); opacity: 0; } }
        @media (prefers-reduced-motion: reduce) { #sweep, .peer, .wave { animation: none !important; } }
      `}</style>
      <div style={{ position: 'relative', display: 'flex', flex: 1, borderRadius: 16, background: 'linear-gradient(145deg, #070b1e, #1b0f3b)', border: '1px solid rgba(245,208,254,0.42)' }}>
        <svg width="388" height="192" style={{ position: 'absolute', top: 0, left: 0 }}>
          <g transform="translate(246 6)">
            <defs><linearGradient id="beam" gradientUnits="userSpaceOnUse" x1="28" y1="40" x2="65" y2="28"><stop offset="0%" stopColor="#f5a8e6" stopOpacity="0" /><stop offset="100%" stopColor="#f5a8e6" stopOpacity="0.55" /></linearGradient></defs>
            {[54, 36, 18].map((r) => <circle cx="65" cy="82" r={r} fill="none" stroke="#c084fc" strokeWidth="1" opacity="0.5" />)}
            <path d="M65 28V136M11 82H119" stroke="#c084fc" strokeWidth="0.8" opacity="0.35" />
            <g id="sweep"><path d="M65 82L22 49.5A54 54 0 0 1 65 28Z" fill="url(#beam)" /><path d="M65 82V28" stroke="#ffe3f9" strokeWidth="1.4" /></g>
            <path d={`M${peers.map(([x, y]) => `${x} ${y}`).join('L')}Z`} fill="none" stroke="#22d3ee" strokeWidth="0.8" strokeDasharray="2 4" opacity="0.6" />
            {peers.map(([x, y, deg], i) => <circle class="wave" style={{ animationDelay: `${(deg / 72 - 5).toFixed(2)}s` }} cx={x} cy={y} r="8" fill="none" stroke={i % 2 ? '#22d3ee' : '#ff7ad9'} strokeWidth="1.2" opacity="0" />)}
            {peers.map(([x, y, deg], i) => <circle class="peer" style={{ animationDelay: `${(deg / 72 - 5).toFixed(2)}s` }} cx={x} cy={y} r="3.2" fill={i % 2 ? '#67e8f9' : '#ff9ae2'} />)}
            <circle cx="65" cy="82" r="3" fill="#fde68a" />
          </g>
        </svg>
        <div style={{ display: 'flex', flexDirection: 'column', width: 244, padding: '20px 0 18px 20px' }}>
          <span style={{ fontSize: 10.5, color: '#f5d0fe', letterSpacing: 2 }}>SYS-04 // GAME</span>
          <span style={{ fontSize: 19, fontWeight: 700, color: '#f5d0fe', marginTop: 10, letterSpacing: -0.4 }}>Horror Visual Novel</span>
          <span style={{ fontSize: 13, color: '#e9d5ff', marginTop: 8, lineHeight: 1.5, maxWidth: 205 }}>2D horror story game prototype, built with Flask</span>
          <div style={{ display: 'flex', gap: 6, marginTop: 'auto' }}><span style={tag}>Flask</span><span style={tag}>2D</span><span style={tag}>horror</span><span style={tag}>prototype</span></div>
        </div>
      </div>
    </div>
  );
})()
```

<div align="center">

```aura width=800 height=340
(() => {
  // Acmis cicek = kullandiklarim, tomurcuk = ogrendiklerim
  const PETAL = 'M0 0C-4.4 -2.3 -5.4 -6.9 -2 -10.2C-1.2 -9.9 -0.5 -9.3 0 -8.5C0.5 -9.3 1.2 -9.9 2 -10.2C5.4 -6.9 4.4 -2.3 0 0Z';
  // Merkezden cikan isin: ercik ve damarlar tek path'te toplanir, animasyon akici kalir
  const ray = (deg, len) => `${(Math.sin(deg * Math.PI / 180) * len).toFixed(2)} ${(-Math.cos(deg * Math.PI / 180) * len).toFixed(2)}`;
  const VEINS = [0, 72, 144, 216, 288].map((d) => `M${ray(d, 1.6)}L${ray(d, 6.4)}M${ray(d - 20, 1.8)}L${ray(d - 18, 5.9)}M${ray(d + 20, 1.8)}L${ray(d + 18, 5.9)}`).join('');
  const TIPS = [18, 58, 96, 130, 168, 205, 246, 282, 322].map((d, i) => ray(d, i % 2 ? 3.8 : 4.7));
  const CORE = [
    ['LANGUAGES', '#22d3ee', ['Python', 'C', 'JavaScript']],
    ['SYSTEMS', '#c084fc', ['Linux (Kali / Ubuntu / Pardus)', 'Git']],
    ['SECURITY', '#ff8ad8', ['Wireshark', 'Nmap', 'Burp Suite']],
    ['DATA & WEB', '#a5b4fc', ['SQL & MariaDB', 'React & Vite']],
  ];
  const LEARNING = ['Rust', 'Go', 'TypeScript', 'Low-Level Crypto', 'Assembly'];
  let seed = 29;
  const rnd = () => { seed = (seed * 16807) % 2147483647; return seed / 2147483647; };
  // [x, y, cicek sayisi, yayilim, boyut]
  const CLUSTERS = [[776, 300, 6, 24, 1.75], [716, 306, 5, 17, 1.35], [662, 314, 4, 12, 1.1], [622, 320, 2, 7, 0.9], [776, 244, 5, 19, 1.55], [722, 226, 5, 17, 1.35], [690, 206, 3, 10, 1.05], [788, 182, 4, 15, 1.4], [734, 178, 3, 11, 1.1], [702, 152, 5, 16, 1.25], [668, 134, 3, 9, 0.95], [764, 122, 5, 16, 1.35], [752, 84, 4, 12, 1.1], [776, 62, 3, 9, 0.95]];
  const spread = (list, grow, k) => list.flatMap(([x, y, n, r, s]) => Array.from({ length: n }, (_, i) => {
    const a = i * 2.4 + rnd() * k, d = r * grow * Math.sqrt((i + 0.4) / n);
    return `translate(${(x + Math.cos(a) * d).toFixed(1)} ${(y + Math.sin(a) * d * 0.85).toFixed(1)}) rotate(${Math.round(rnd() * 72)}) scale(${(s * (0.85 + rnd() * 0.3)).toFixed(2)} ${(s * (0.72 + rnd() * 0.35)).toFixed(2)})`;
  }));
  const flower = <g id="bloom">{[0, 72, 144, 216, 288].map((r) => <path d={PETAL} transform={`rotate(${r})`} fill="url(#pa)" stroke="#a63fae" strokeWidth="0.22" />)}<path d={VEINS} stroke="#c04fb8" strokeWidth="0.2" opacity="0.55" /><path d={TIPS.map((t) => `M0 0L${t}`).join('')} stroke="#ffe3f6" strokeWidth="0.26" /><path d={TIPS.map((t) => `M${t}h0.01`).join('')} stroke="#fde68a" strokeWidth="1.05" strokeLinecap="round" /><circle r="1.1" fill="#9d2f96" /></g>;
  const bud = <g id="bud"><path d="M0 0V7" stroke="#8d5a8f" strokeWidth="0.9" /><path d="M0 1C-3 -0.8 -2.8 -5 0 -7.4C2.8 -5 3 -0.8 0 1Z" fill="url(#pa)" /><path d="M-1.9 -0.6C-1.2 2 1.2 2 1.9 -0.6L0 -2.2Z" fill="#8c2f7f" /></g>;
  const back = <g id="back">{[0, 72, 144, 216, 288].map((r) => <path d={PETAL} transform={`rotate(${r})`} fill="#5f2d84" stroke="#2a1145" strokeWidth="0.3" />)}<circle r="1.3" fill="#35124f" /></g>;
  const grad = <linearGradient id="pa" gradientUnits="userSpaceOnUse" x1="0" y1="0" x2="0" y2="-10"><stop offset="0%" stopColor="#d556bd" /><stop offset="38%" stopColor="#f6a6de" /><stop offset="100%" stopColor="#fff1fb" /></linearGradient>;
  return (
    <div style={{ position: 'relative', display: 'flex', width: '100%', height: '100%', borderRadius: 18, fontFamily: 'Inter, sans-serif', background: 'linear-gradient(135deg, #060919 0%, #150c33 70%, #241046 100%)' }}>
      <style>{`
        #tree { transform-origin: 800px 340px; animation: breeze 7s ease-in-out infinite alternate; }
        .drop { animation: drop 11s linear infinite; }
        .turn { animation: turn 4.6s linear infinite; }
        @keyframes breeze { from { transform: rotate(-0.8deg); } to { transform: rotate(0.9deg); } }
        @keyframes drop { 0% { transform: translate(0, 0); opacity: 0; } 8%, 85% { opacity: 0.95; } 100% { transform: translate(-150px, 300px); opacity: 0; } }
        @keyframes turn { 0% { transform: rotate(0deg) scale(1.2, 1.2); } 25% { transform: rotate(80deg) scale(1.2, 0.3); } 50% { transform: rotate(180deg) scale(1.2, 1.1); } 75% { transform: rotate(265deg) scale(0.35, 1.2); } 100% { transform: rotate(360deg) scale(1.2, 1.2); } }
        @media (prefers-reduced-motion: reduce) { * { animation-play-state: paused !important; } }
      `}</style>
      <svg width="800" height="340" style={{ position: 'absolute', top: 0, left: 0 }}>
        <defs>{grad}{flower}{bud}{back}
          <radialGradient id="glow"><stop offset="0%" stopColor="#f472d0" stopOpacity="0.28" /><stop offset="100%" stopColor="#f472d0" stopOpacity="0" /></radialGradient>
          <linearGradient id="bark" x1="1" y1="0" x2="0" y2="0"><stop offset="0%" stopColor="#3a1d47" /><stop offset="100%" stopColor="#7d4d82" /></linearGradient>
          {/* overflow: hidden yerine clipPath: Satori maskesi animasyonu yavaslatiyor */}
          <clipPath id="card"><rect x="0.5" y="0.5" width="799" height="339" rx="17.5" /></clipPath>
        </defs>
        <g clipPath="url(#card)">
        <ellipse cx="752" cy="220" rx="210" ry="210" fill="url(#glow)" />
        <use href="#bloom" transform="translate(42 42.5) scale(0.95)" />
        <use href="#bud" transform="translate(41 260) rotate(18) scale(1.25)" />
        <g id="tree">
          {spread(CLUSTERS, 1.45, 0.6).map((t) => <use href="#back" transform={t} />)}
          <path d="M814 348C788 318 770 288 763 252C756 214 768 170 770 112C770 92 774 76 778 58L781 59C778 78 776 94 777 112C778 168 772 212 778 248C786 280 800 300 826 322Z" fill="url(#bark)" />
          <path d="M770 264C752 246 730 236 684 204L686 201C734 226 756 236 774 250ZM768 200C742 178 712 158 660 130L661 127C716 148 748 166 771 188ZM770 224C780 210 788 194 796 166L799 167C796 196 790 216 776 236ZM775 130C768 112 760 98 748 80L750 78C764 92 772 104 779 118ZM790 316C752 310 704 312 612 324L612 321C700 304 752 300 786 302Z" fill="url(#bark)" />
          {[[652, 124, -60], [676, 194, -70], [742, 68, -30], [606, 322, -84], [784, 48, 14], [688, 226, -130], [690, 172, -120], [640, 300, -20]].map(([x, y, r]) => <use href="#bud" transform={`translate(${x} ${y}) rotate(${r}) scale(1.3)`} />)}
          {spread(CLUSTERS, 1, 1.2).map((t) => <use href="#bloom" transform={t} />)}
        </g>
        {[[742, 60, 0, 11], [690, 40, 3.1, 13], [782, 90, 6.2, 12], [650, 20, 8.4, 14], [716, 120, 5, 10]].map(([x, y, d, t]) => (
          <g transform={`translate(${x} ${y})`}><g class="drop" style={{ animationDelay: `-${d}s`, animationDuration: `${t}s` }}><g class="turn" style={{ animationDelay: `-${d / 2}s` }}><path d={PETAL} transform="translate(0 5)" fill="url(#pa)" /></g></g></g>
        ))}
        </g>
        <rect x="0.5" y="0.5" width="799" height="339" rx="17.5" fill="none" stroke="#d8b4fe" strokeOpacity="0.4" />
      </svg>
      <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', padding: '34px 0 0 32px', width: 660 }}>
        <div style={{ display: 'flex', alignItems: 'center', gap: 10, marginBottom: 14 }}>
          <div style={{ width: 16 }} />
          <span style={{ fontSize: 12, color: '#fde68a', letterSpacing: 3.2 }}>CORE STACK & SECURITY TOOLS</span>
        </div>
        {CORE.map(([label, color, items]) => (
          <div style={{ display: 'flex', alignItems: 'center', marginBottom: 11 }}>
            <span style={{ width: 112, fontSize: 10.5, color, letterSpacing: 1.8 }}>{label}</span>
            <div style={{ display: 'flex', gap: 8 }}>
              {items.map((t) => <span style={{ padding: '6px 14px', background: 'rgba(168,85,247,0.2)', color: '#ffffff', borderRadius: 100, fontSize: 12.5, border: '1px solid rgba(216,180,254,0.4)' }}>{t}</span>)}
            </div>
          </div>
        ))}
        <div style={{ display: 'flex', width: 590, height: 1, background: 'linear-gradient(90deg, rgba(253,230,138,0.45), rgba(253,230,138,0))', marginTop: 8, marginBottom: 17 }} />
        <div style={{ display: 'flex', alignItems: 'center', gap: 10, marginBottom: 12 }}>
          <div style={{ width: 16 }} />
          <span style={{ fontSize: 12, color: '#22d3ee', letterSpacing: 3.2 }}>LEARNING & EXPLORING</span>
        </div>
        <div style={{ display: 'flex', gap: 8 }}>
          {LEARNING.map((t) => <span style={{ padding: '6px 14px', background: 'rgba(58,44,20,0.85)', color: '#fef08a', borderRadius: 100, fontSize: 12.5, border: '1px solid rgba(250,204,21,0.45)' }}>{t}</span>)}
        </div>
      </div>
    </div>
  );
})()
```

</div>
