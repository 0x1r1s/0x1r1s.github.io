---
layout: default
title: 0x1r1s — Cybersecurity Engineer & Researcher
---

<style>
  /* ── Global tweaks ── */
  .cv-section { margin-bottom: 2.4em; }
  .cv-section h2 {
    border-bottom: 2px solid #39ff14;
    padding-bottom: .3em;
    margin-bottom: .8em;
    color: #39ff14;
    font-family: 'Courier New', monospace;
    text-transform: uppercase;
    letter-spacing: 2px;
  }
  .cv-section h3 { color: #b5e853; margin-bottom: .2em; }
  .cv-section p, .cv-section li { color: #ccc; }
  .cv-section ul { list-style: none; padding-left: 0; }
  .cv-section ul li::before { content: "▸ "; color: #39ff14; }

  /* ── Header / Hero ── */
  .hero {
    text-align: center;
    padding: 2em 0 1.6em;
    border-bottom: 1px solid #333;
    margin-bottom: 2em;
  }
  .hero h1 {
    font-size: 2.6em;
    color: #39ff14;
    margin-bottom: .15em;
    font-family: 'Courier New', monospace;
  }
  .hero .tagline {
    font-size: 1.15em;
    color: #b5e853;
    margin-bottom: .6em;
  }
  .hero .subtitle {
    color: #888;
    font-size: .95em;
  }

  /* ── Badges ── */
  .badges {
    display: flex;
    flex-wrap: wrap;
    gap: .6em;
    justify-content: center;
    margin-top: 1em;
  }
  .badge {
    display: inline-block;
    background: #1a1a2e;
    border: 1px solid #39ff14;
    color: #39ff14;
    padding: .35em .9em;
    border-radius: 4px;
    font-family: 'Courier New', monospace;
    font-size: .85em;
    text-decoration: none;
    transition: background .2s, color .2s;
  }
  .badge:hover { background: #39ff14; color: #0d1117; }

  /* ── Timeline ── */
  .timeline { position: relative; padding-left: 1.6em; }
  .timeline::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    width: 2px;
    background: #39ff14;
  }
  .timeline-item {
    position: relative;
    margin-bottom: 1.6em;
  }
  .timeline-item::before {
    content: '';
    position: absolute;
    left: -1.85em;
    top: .35em;
    width: 10px;
    height: 10px;
    background: #39ff14;
    border-radius: 50%;
  }
  .timeline-item .date {
    font-size: .82em;
    color: #39ff14;
    font-family: 'Courier New', monospace;
  }

  /* ── Links row ── */
  .links-row {
    display: flex;
    flex-wrap: wrap;
    gap: 1em;
    justify-content: center;
    margin-top: 1.2em;
  }
  .links-row a {
    color: #39ff14;
    border: 1px solid #39ff14;
    padding: .45em 1.1em;
    border-radius: 4px;
    text-decoration: none;
    font-family: 'Courier New', monospace;
    font-size: .9em;
    transition: background .2s, color .2s;
  }
  .links-row a:hover { background: #39ff14; color: #0d1117; }

  /* ── Certifications grid ── */
  .cert-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1em;
  }
  .cert-card {
    background: #1a1a2e;
    border: 1px solid #333;
    border-radius: 6px;
    padding: 1.2em;
    text-align: center;
    transition: border-color .2s;
  }
  .cert-card:hover { border-color: #39ff14; }
  .cert-card .cert-name {
    font-size: 1.3em;
    color: #39ff14;
    font-family: 'Courier New', monospace;
    font-weight: bold;
  }
  .cert-card .cert-full {
    color: #888;
    font-size: .85em;
    margin-top: .3em;
  }
</style>

<!-- ════════════════════════ HERO ════════════════════════ -->
<div class="hero">
  <h1>~/0x1r1s</h1>
  <p class="tagline">Cybersecurity Engineer &amp; Researcher</p>
  <p class="subtitle">Pentester · Offensive Security · Stanford Visiting Researcher</p>

  <div class="badges">
    <span class="badge">OSCP</span>
    <span class="badge">CRTP</span>
    <span class="badge">Pentester</span>
    <span class="badge">CTF Player</span>
  </div>

  <div class="links-row">
    <a href="https://www.root-me.org/0x1r1s" target="_blank" rel="noopener">🏴 Root Me</a>
    <a href="https://medium.com/@0x1r1s" target="_blank" rel="noopener">📝 Medium Articles</a>
    <a href="https://github.com/0x1r1s" target="_blank" rel="noopener">💻 GitHub</a>
  </div>
</div>

<!-- ════════════════════════ CURRENT POSITION ════════════════════════ -->
<div class="cv-section">
  <h2>$ whoami</h2>
  <p>
    Cybersecurity engineer with <strong>3+ years of professional experience</strong> in penetration testing.
    Currently a <strong>Visiting Researcher at Stanford University</strong>, exploring advanced offensive-security topics.
    Dual master's degree holder from <strong>Télécom Paris</strong> and <strong>TUM (Technical University of Munich)</strong>, specialised in cybersecurity.
  </p>
</div>

<!-- ════════════════════════ EXPERIENCE ════════════════════════ -->
<div class="cv-section">
  <h2>$ cat experience.log</h2>
  <div class="timeline">
    <div class="timeline-item">
      <span class="date">2024 – Present</span>
      <h3>Visiting Researcher — Stanford University</h3>
      <p>Security research in an academic environment, collaborating with leading researchers in the field.</p>
    </div>
    <div class="timeline-item">
      <span class="date">3 years of experience</span>
      <h3>Penetration Tester</h3>
      <p>
        Conducted offensive security assessments including network, web application, and Active Directory penetration testing.
        Delivered detailed remediation reports and worked closely with engineering teams to harden infrastructure.
      </p>
    </div>
  </div>
</div>

<!-- ════════════════════════ EDUCATION ════════════════════════ -->
<div class="cv-section">
  <h2>$ ls education/</h2>
  <div class="timeline">
    <div class="timeline-item">
      <span class="date">Master of Engineering</span>
      <h3>Télécom Paris</h3>
      <p>Grande École engineering programme — cybersecurity focus.</p>
    </div>
    <div class="timeline-item">
      <span class="date">Master of Science</span>
      <h3>Technical University of Munich (TUM)</h3>
      <p>Specialisation in cybersecurity.</p>
    </div>
  </div>
</div>

<!-- ════════════════════════ CERTIFICATIONS ════════════════════════ -->
<div class="cv-section">
  <h2>$ gpg --list-keys certs</h2>
  <div class="cert-grid">
    <div class="cert-card">
      <div class="cert-name">OSCP</div>
      <div class="cert-full">Offensive Security Certified Professional</div>
    </div>
    <div class="cert-card">
      <div class="cert-name">CRTP</div>
      <div class="cert-full">Certified Red Team Professional</div>
    </div>
  </div>
</div>

<!-- ════════════════════════ LINKS ════════════════════════ -->
<div class="cv-section">
  <h2>$ curl -L links</h2>
  <ul>
    <li><a href="https://www.root-me.org/0x1r1s" target="_blank" rel="noopener">Root Me — 0x1r1s</a></li>
    <li><a href="https://medium.com/@0x1r1s" target="_blank" rel="noopener">Medium — @0x1r1s</a></li>
    <li><a href="https://github.com/0x1r1s" target="_blank" rel="noopener">GitHub — 0x1r1s</a></li>
    <li><a href="mailto:antoine.breton@telecom-paris.fr">antoine.breton@telecom-paris.fr</a></li>
  </ul>
</div>
