```aura width=800 height=340
<div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', background: 'linear-gradient(135deg, #060918 0%, #140d30 55%, #09152c 100%)', borderRadius: 20, overflow: 'hidden', fontFamily: 'Inter, sans-serif', border: '1px solid rgba(216, 180, 254, 0.25)' }}>
  <svg width="800" height="340" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="g-purple" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(139, 92, 246, 0.55)" />
        <stop offset="100%" stopColor="rgba(139, 92, 246, 0)" />
      </radialGradient>
      <radialGradient id="g-gold" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(250, 204, 21, 0.25)" />
        <stop offset="100%" stopColor="rgba(250, 204, 21, 0)" />
      </radialGradient>
    </defs>
    <ellipse cx="150" cy="290" rx="240" ry="160" fill="url(#g-purple)" />
    <ellipse cx="640" cy="70" rx="220" ry="150" fill="url(#g-gold)" />
    <circle cx="400" cy="170" r="110" fill="none" stroke="rgba(216, 180, 254, 0.35)" strokeWidth="0.8" />
    <path d="M685 52 A20 20 0 1 0 703 86 A15 15 0 1 1 685 52 Z" fill="#fde68a" opacity="0.9" />
    <circle cx="115" cy="76" r="2.2" fill="#ffffff" />
    <circle cx="180" cy="122" r="1.5" fill="#fde68a" />
    <circle cx="620" cy="145" r="2" fill="#e9d5ff" />
    <path d="M142 175 C150 165, 166 168, 163 180 C155 186, 145 183, 142 175 Z" fill="#f5d0fe" opacity="0.65" />
    <path d="M665 215 C673 206, 686 210, 682 220 C675 226, 667 223, 665 215 Z" fill="#e9d5ff" opacity="0.6" />
  </svg>

  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', alignItems: 'center', zIndex: 10 }}>
    <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 4, textTransform: 'uppercase', marginBottom: 10 }}>☽ nocturnal infosec & systems ✦</span>
    <span style={{ fontSize: 54, fontWeight: 700, color: '#ffffff', letterSpacing: -1.5, lineHeight: 1.05 }}>Aysima Görkan</span>
    <span style={{ fontSize: 13, color: '#e9d5ff', marginTop: 14, letterSpacing: 4, textTransform: 'uppercase' }}>cybersecurity · networks · cryptography</span>
    <div style={{ display: 'flex', gap: 10, marginTop: 24 }}>
      <span style={{ padding: '6px 15px', background: 'rgba(139, 92, 246, 0.2)', color: '#ffffff', borderRadius: 100, fontSize: 11, border: '1px solid rgba(250, 204, 21, 0.35)' }}>infosec student</span>
      <span style={{ padding: '6px 15px', background: 'rgba(255, 255, 255, 0.06)', color: '#f3e8ff', borderRadius: 100, fontSize: 11, border: '1px solid rgba(216, 180, 254, 0.3)' }}>honeypots & qa</span>
      <span style={{ padding: '6px 15px', background: 'rgba(30, 58, 138, 0.4)', color: '#fde68a', borderRadius: 100, fontSize: 11, border: '1px solid rgba(250, 204, 21, 0.3)' }}>linux · c · python</span>
    </div>
  </div>
</div>
```

```aura width=800 height=220
<div style={{ display: 'flex', flexDirection: 'row', gap: 12, width: '100%', height: '100%', fontFamily: 'Inter, sans-serif' }}>
  <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 16, background: 'linear-gradient(135deg, #090e24, #1b103a)', border: '1px solid rgba(216,180,254,0.25)' }}>
    <span style={{ fontSize: 10, color: '#fde68a', letterSpacing: 2, textTransform: 'uppercase' }}>project 01</span>
    <span style={{ fontSize: 15, fontWeight: 700, color: '#ffffff', marginTop: 8 }}>Guardpot Recorder</span>
    <span style={{ fontSize: 11.5, color: '#e9d5ff', marginTop: 6, lineHeight: 1.45 }}>Honeypot & log izleme uygulaması (JS, XML, HTML)</span>
  </div>
  <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 16, background: 'linear-gradient(135deg, #090e24, #1b103a)', border: '1px solid rgba(250,204,21,0.3)' }}>
    <span style={{ fontSize: 10, color: '#fde68a', letterSpacing: 2, textTransform: 'uppercase' }}>project 02</span>
    <span style={{ fontSize: 15, fontWeight: 700, color: '#fde68a', marginTop: 8 }}>SubNetra</span>
    <span style={{ fontSize: 11.5, color: '#e9d5ff', marginTop: 6, lineHeight: 1.45 }}>IPv4 / IPv6 ağ ve alt ağ hesaplayıcı CLI (Python)</span>
  </div>
  <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 16, background: 'linear-gradient(135deg, #090e24, #1b103a)', border: '1px solid rgba(216,180,254,0.25)' }}>
    <span style={{ fontSize: 10, color: '#fde68a', letterSpacing: 2, textTransform: 'uppercase' }}>project 03</span>
    <span style={{ fontSize: 15, fontWeight: 700, color: '#ffffff', marginTop: 8 }}>NETICE DNS</span>
    <span style={{ fontSize: 11.5, color: '#e9d5ff', marginTop: 6, lineHeight: 1.45 }}>DNS sorgulama, kayıt ve kullanıcı yönetimi aracı</span>
  </div>
  <div style={{ display: 'flex', flexDirection: 'column', flex: 1, padding: 14, borderRadius: 16, background: 'linear-gradient(135deg, #090e24, #1b103a)', border: '1px solid rgba(250,204,21,0.3)' }}>
    <span style={{ fontSize: 10, color: '#f5d0fe', letterSpacing: 2, textTransform: 'uppercase' }}>project 04</span>
    <span style={{ fontSize: 15, fontWeight: 700, color: '#f5d0fe', marginTop: 8 }}>OpenTorrent</span>
    <span style={{ fontSize: 11.5, color: '#e9d5ff', marginTop: 6, lineHeight: 1.45 }}>Canlı IP izleme & bakım modlu prototip (Flask)</span>
  </div>
</div>
```

```aura width=800 height=220
<div style={{ display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%', padding: '0 24px', background: 'linear-gradient(135deg, #070b1d 0%, #160e34 100%)', borderRadius: 20, fontFamily: 'Inter, sans-serif', border: '1px solid rgba(216,180,254,0.22)' }}>
  <span style={{ fontSize: 11, color: '#fde68a', letterSpacing: 3.5, textTransform: 'uppercase', marginBottom: 12 }}>core stack & security tools</span>
  <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8, justifyContent: 'center', maxWidth: 720 }}>
    {['Python', 'C', 'Linux (Kali / Ubuntu / Pardus)', 'SQL & MariaDB', 'JavaScript', 'React & Vite', 'Wireshark', 'Nmap', 'Burp Suite', 'Git'].map((tech, i) => (
      <span key={i} style={{ padding: '6px 14px', background: 'rgba(139,92,246,0.18)', color: '#ffffff', borderRadius: 100, fontSize: 11.5, border: '1px solid rgba(216,180,254,0.35)' }}>{tech}</span>
    ))}
  </div>
  <span style={{ fontSize: 10.5, color: '#fde68a', letterSpacing: 2.5, textTransform: 'uppercase', marginTop: 16, marginBottom: 8 }}>learning & exploring ❀</span>
  <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8, justifyContent: 'center', maxWidth: 700 }}>
    {['Rust', 'Go', 'TypeScript', 'Low-Level Crypto', 'Assembly'].map((tech, i) => (
      <span key={i} style={{ padding: '5px 14px', background: 'rgba(250,204,21,0.12)', color: '#fef08a', borderRadius: 100, fontSize: 11, border: '1px solid rgba(250,204,21,0.4)' }}>{tech}</span>
    ))}
  </div>
</div>
```