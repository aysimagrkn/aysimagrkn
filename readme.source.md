```aura width=800 height=360
<div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', background: 'linear-gradient(135deg, #060918 0%, #120c2b 55%, #091329 100%)', borderRadius: 20, overflow: 'hidden', fontFamily: 'Inter, sans-serif', border: '1px solid rgba(216, 180, 254, 0.22)' }}>
  <style>{`
    @keyframes orb-a { 0%, 100% { transform: translate(0, 0); opacity: 0.65; } 50% { transform: translate(24px, -18px); opacity: 0.95; } }
    @keyframes orb-b { 0%, 100% { transform: translate(0, 0); opacity: 0.5; } 50% { transform: translate(-20px, 16px); opacity: 0.8; } }
    @keyframes ring-pulse { 0%, 100% { opacity: 0.12; } 50% { opacity: 0.32; } }
    @keyframes petal-drift { 0%, 100% { transform: translate(0, 0) rotate(0deg); opacity: 0.55; } 50% { transform: translate(-14px, 18px) rotate(18deg); opacity: 0.9; } }
    #hero-o1 { animation: orb-a 9s ease-in-out infinite; }
    #hero-o2 { animation: orb-b 11s ease-in-out infinite 0.8s; }
    #hero-o3 { animation: orb-a 10s ease-in-out infinite 1.6s; }
    #hr1 { animation: ring-pulse 7s ease-in-out infinite; }
    #hr2 { animation: ring-pulse 8.5s ease-in-out infinite 1.4s; }
    #hr3 { animation: ring-pulse 10s ease-in-out infinite 2.8s; }
    #sakura-1 { animation: petal-drift 8s ease-in-out infinite; }
    #sakura-2 { animation: petal-drift 10s ease-in-out infinite 2s; }
  `}</style>

  <svg width="800" height="360" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="hg-purple" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(139, 92, 246, 0.55)" />
        <stop offset="100%" stopColor="rgba(139, 92, 246, 0)" />
      </radialGradient>
      <radialGradient id="hg-lilac" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(216, 180, 254, 0.42)" />
        <stop offset="100%" stopColor="rgba(216, 180, 254, 0)" />
      </radialGradient>
      <radialGradient id="hg-gold" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(250, 204, 21, 0.25)" />
        <stop offset="100%" stopColor="rgba(250, 204, 21, 0)" />
      </radialGradient>
      <radialGradient id="hg-navy" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(30, 58, 138, 0.45)" />
        <stop offset="100%" stopColor="rgba(30, 58, 138, 0)" />
      </radialGradient>
    </defs>

    <ellipse id="hero-o1" cx="130" cy="310" rx="250" ry="180" fill="url(#hg-purple)" />
    <ellipse id="hero-o2" cx="680" cy="75" rx="230" ry="170" fill="url(#hg-lilac)" />
    <ellipse id="hero-o3" cx="420" cy="45" rx="210" ry="130" fill="url(#hg-gold)" />
    <ellipse cx="640" cy="320" rx="220" ry="150" fill="url(#hg-navy)" />

    <circle id="hr1" cx="400" cy="180" r="88" fill="none" stroke="rgba(253, 224, 71, 0.65)" strokeWidth="0.8" />
    <circle id="hr2" cx="400" cy="180" r="145" fill="none" stroke="rgba(216, 180, 254, 0.55)" strokeWidth="0.8" />
    <circle id="hr3" cx="400" cy="180" r="215" fill="none" stroke="rgba(255, 255, 255, 0.35)" strokeWidth="0.7" />

    {/* Hilal (Ay) */}
    <path d="M695 54 A22 22 0 1 0 715 92 A17 17 0 1 1 695 54 Z" fill="#fde68a" opacity="0.92" />

    {/* Yıldızlar */}
    <circle cx="110" cy="74" r="2.2" fill="#ffffff" opacity="0.9" />
    <circle cx="172" cy="118" r="1.5" fill="#fde68a" opacity="0.85" />
    <circle cx="628" cy="126" r="1.8" fill="#e9d5ff" opacity="0.9" />
    <circle cx="728" cy="242" r="2" fill="#ffffff" opacity="0.8" />
    <circle cx="94" cy="248" r="1.6" fill="#fde68a" opacity="0.75" />

    {/* Sakura yaprakları */}
    <g id="sakura-1">
      <path d="M148 164 C156 152, 174 156, 172 170 C164 178, 152 174, 148 164 Z" fill="#f5d0fe" opacity="0.65" />
      <path d="M668 192 C676 182, 690 186, 686 198 C678 204, 670 200, 668 192 Z" fill="#e9d5ff" opacity="0.6" />
    </g>
    <g id="sakura-2">
      <path d="M224 294 C232 284, 246 288, 242 299 C234 306, 226 302, 224 294 Z" fill="#f5d0fe" opacity="0.5" />
      <path d="M578 72 C586 64, 598 68, 594 78 C588 84, 580 80, 578 72 Z" fill="#fde68a" opacity="0.45" />
    </g>
  </svg>

  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', zIndex: 10 }}>
    <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 4, textTransform: 'uppercase', marginBottom: 10, opacity: 0.9 }}>☽ nocturnal infosec & systems ✦</span>
    <span style={{ fontSize: 56, fontWeight: 700, color: '#ffffff', letterSpacing: -1.5, lineHeight: 1.05 }}>Aysima Görkan</span>
    <span style={{ fontSize: 13, color: '#e9d5ff', marginTop: 14, letterSpacing: 4.5, textTransform: 'uppercase', fontWeight: 400, opacity: 0.85 }}>cybersecurity · networks · cryptography</span>
    <div style={{ display: 'flex', gap: 10, marginTop: 26 }}>
      <span style={{ padding: '6px 16px', background: 'rgba(139, 92, 246, 0.18)', color: '#f3e8ff', borderRadius: 100, fontSize: 11, border: '1px solid rgba(250, 204, 21, 0.35)', letterSpacing: 1 }}>infosec student</span>
      <span style={{ padding: '6px 16px', background: 'rgba(255, 255, 255, 0.06)', color: '#ffffff', borderRadius: 100, fontSize: 11, border: '1px solid rgba(216, 180, 254, 0.3)', letterSpacing: 1 }}>honeypots & qa</span>
      <span style={{ padding: '6px 16px', background: 'rgba(30, 58, 138, 0.38)', color: '#fde68a', borderRadius: 100, fontSize: 11, border: '1px solid rgba(250, 204, 21, 0.28)', letterSpacing: 1 }}>linux & c/python</span>
    </div>
  </div>
</div>
```

```aura width=800 height=220
<div style={{ display: 'flex', flexDirection: 'row', gap: 16, width: '100%', height: '100%', fontFamily: 'Inter, sans-serif' }}>
  <div style={{ position: 'relative', display: 'flex', flex: 1, height: '100%', background: 'linear-gradient(145deg, #090e24 0%, #1a1038 100%)', borderRadius: 16, overflow: 'hidden', border: '1px solid rgba(216, 180, 254, 0.22)' }}>
    <svg width="100%" height="220" style={{ position: 'absolute', top: 0, left: 0 }}>
      <defs>
        <radialGradient id="ab-p" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stopColor="rgba(168, 85, 247, 0.45)" />
          <stop offset="100%" stopColor="rgba(168, 85, 247, 0)" />
        </radialGradient>
        <radialGradient id="ab-g" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stopColor="rgba(250, 204, 21, 0.25)" />
          <stop offset="100%" stopColor="rgba(250, 204, 21, 0)" />
        </radialGradient>
      </defs>
      <ellipse cx="470" cy="45" rx="160" ry="120" fill="url(#ab-p)" />
      <ellipse cx="90" cy="195" rx="140" ry="100" fill="url(#ab-g)" />
      <path d="M495 36 A14 14 0 1 0 508 60 A11 11 0 1 1 495 36 Z" fill="#fde68a" opacity="0.85" />
    </svg>
    <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'center', padding: '0 28px', zIndex: 10 }}>
      <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 3, textTransform: 'uppercase', marginBottom: 8 }}>about · ankara</span>
      <span style={{ fontSize: 21, fontWeight: 600, color: '#ffffff', lineHeight: 1.3 }}>Information Security Technology</span>
      <span style={{ fontSize: 14, color: '#e9d5ff', lineHeight: 1.5, marginTop: 6, opacity: 0.9 }}>Ostim Teknik Üniversitesi · Ağ güvenliği, kriptografi, log analizi ve zafiyet/QA testleri.</span>
      <div style={{ display: 'flex', alignItems: 'center', marginTop: 12 }}>
        <span style={{ fontSize: 12, color: '#fde68a', fontFamily: 'monospace' }}>{'> guardpot · subnetra · netice-dns'}</span>
      </div>
    </div>
  </div>

  <div style={{ display: 'flex', flexDirection: 'column', gap: 16, width: 220, flexShrink: 0 }}>
    <div style={{ position: 'relative', display: 'flex', flex: 1, background: 'linear-gradient(135deg, #120d2e, #24144c)', borderRadius: 16, overflow: 'hidden', alignItems: 'center', justifyContent: 'center', border: '1px solid rgba(216, 180, 254, 0.25)' }}>
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center' }}>
        <span style={{ fontSize: 26, color: '#fde68a' }}>✦ ☽ ✦</span>
        <span style={{ fontSize: 11, color: '#f3e8ff', letterSpacing: 2, textTransform: 'uppercase', marginTop: 6 }}>defense & craft</span>
      </div>
    </div>
    <div style={{ position: 'relative', display: 'flex', flex: 1, background: 'linear-gradient(135deg, #0b1433, #1b123b)', borderRadius: 16, overflow: 'hidden', alignItems: 'center', justifyContent: 'center', border: '1px solid rgba(250, 204, 21, 0.28)' }}>
      <div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center' }}>
        <span style={{ fontSize: 26, color: '#f5d0fe' }}>❀</span>
        <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 2, textTransform: 'uppercase', marginTop: 6 }}>always learning</span>
      </div>
    </div>
  </div>
</div>
```

```aura width=800 height=230
<div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'center', width: '100%', height: '100%', padding: '0 24px', background: 'linear-gradient(135deg, #070b1d 0%, #120c2b 100%)', borderRadius: 20, overflow: 'hidden', fontFamily: 'Inter, sans-serif', border: '1px solid rgba(216, 180, 254, 0.2)' }}>
  <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 3.5, textTransform: 'uppercase', marginBottom: 14 }}>selected projects</span>
  <div style={{ display: 'flex', flexDirection: 'row', gap: 12, width: '100%' }}>
    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 14, background: 'rgba(255,255,255,0.04)', border: '1px solid rgba(216,180,254,0.22)' }}>
      <span style={{ fontSize: 14, fontWeight: 700, color: '#ffffff' }}>Guardpot Recorder</span>
      <span style={{ fontSize: 11, color: '#e9d5ff', marginTop: 6, lineHeight: 1.4 }}>Honeypot & log izleme uygulaması (JS, XML, HTML)</span>
    </div>
    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 14, background: 'rgba(255,255,255,0.04)', border: '1px solid rgba(250,204,21,0.25)' }}>
      <span style={{ fontSize: 14, fontWeight: 700, color: '#fde68a' }}>SubNetra</span>
      <span style={{ fontSize: 11, color: '#e9d5ff', marginTop: 6, lineHeight: 1.4 }}>IPv4 / IPv6 ağ ve alt ağ hesaplayıcı CLI (Python)</span>
    </div>
    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 14, background: 'rgba(255,255,255,0.04)', border: '1px solid rgba(216,180,254,0.22)' }}>
      <span style={{ fontSize: 14, fontWeight: 700, color: '#ffffff' }}>NETICE DNS</span>
      <span style={{ fontSize: 11, color: '#e9d5ff', marginTop: 6, lineHeight: 1.4 }}>DNS sorgulama, kayıt ve kullanıcı yönetimi aracı</span>
    </div>
    <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 14, background: 'rgba(255,255,255,0.04)', border: '1px solid rgba(250,204,21,0.25)' }}>
      <span style={{ fontSize: 14, fontWeight: 700, color: '#f5d0fe' }}>OpenTorrent</span>
      <span style={{ fontSize: 11, color: '#e9d5ff', marginTop: 6, lineHeight: 1.4 }}>Canlı IP izleme & bakım modlu prototip (Flask)</span>
    </div>
  </div>
</div>
```

```aura width=800 height=225
<div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', padding: '0 28px', background: 'linear-gradient(135deg, #080c20 0%, #170e36 100%)', borderRadius: 20, overflow: 'hidden', fontFamily: 'Inter, sans-serif', border: '1px solid rgba(216, 180, 254, 0.2)' }}>
  <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 3.5, textTransform: 'uppercase', marginBottom: 12 }}>languages & security stack</span>
  <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8, justifyContent: 'center', maxWidth: 720 }}>
    {['Python', 'C', 'Linux (Kali / Ubuntu / Pardus)', 'SQL & MariaDB', 'JavaScript', 'React & Vite', 'Wireshark', 'Nmap', 'Burp Suite', 'Git'].map((tech, i) => (
      <span key={i} style={{ padding: '6px 14px', background: 'rgba(139, 92, 246, 0.16)', color: '#ffffff', borderRadius: 100, fontSize: 11.5, border: '1px solid rgba(216, 180, 254, 0.35)' }}>{tech}</span>
    ))}
  </div>
  <span style={{ fontSize: 10.5, color: '#fde68a', letterSpacing: 2.5, textTransform: 'uppercase', marginTop: 16, marginBottom: 8 }}>learning & exploring</span>
  <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8, justifyContent: 'center', maxWidth: 700 }}>
    {['Rust', 'Go', 'TypeScript', 'Low-Level Crypto', 'Assembly'].map((tech, i) => (
      <span key={i} style={{ padding: '5px 14px', background: 'rgba(250, 204, 21, 0.1)', color: '#fef08a', borderRadius: 100, fontSize: 11, border: '1px solid rgba(250, 204, 21, 0.4)' }}>{tech}</span>
    ))}
  </div>
</div>
```

```aura width=128 height=44 link="[https://github.com/aysimagrkn](https://github.com/aysimagrkn)" inline align=center
<SocialMediaButton '#d8b4fe' '#fde68a' '#ffffff' '0%', '100%', '50%', ]} backgroundColor="#120c2b" color: gradientStops="{[" height="{44}" icon="[https://cdn.simpleicons.org/github/ffffff](https://cdn.simpleicons.org/github/ffffff)" offset: text="GitHub" width="{128}" { },/>
```

```aura width=136 height=44 link="mailto:aysimagorkan@gmail.com" inline align=center
<SocialMediaButton '#d8b4fe' '#fde68a' '#ffffff' '0%', '100%', '50%', ]} backgroundColor="#091329" color: gradientStops="{[" height="{44}" icon="[https://cdn.simpleicons.org/gmail/fde68a](https://cdn.simpleicons.org/gmail/fde68a)" offset: text="Email" width="{136}" { },/>
```
