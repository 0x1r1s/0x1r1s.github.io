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

  /* ── Timeline with logo ── */
  .timeline-item-header {
    display: flex;
    align-items: center;
    gap: .8em;
    margin-bottom: .3em;
  }
  .org-logo {
    width: 36px;
    height: 36px;
    border-radius: 6px;
    object-fit: contain;
    background: #fff;
    padding: 3px;
    flex-shrink: 0;
  }
  .org-logo-badge {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    border-radius: 6px;
    font-weight: bold;
    font-size: .7em;
    font-family: 'Courier New', monospace;
    flex-shrink: 0;
    letter-spacing: -.5px;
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
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1em;
  }
  .cert-card {
    background: #1a1a2e;
    border: 1px solid #333;
    border-radius: 6px;
    padding: 1.2em;
    text-align: center;
    transition: border-color .2s;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: .6em;
  }
  .cert-card:hover { border-color: #39ff14; }
  .cert-logo {
    width: 56px;
    height: 56px;
    object-fit: contain;
    border-radius: 8px;
  }
  .cert-logo-badge {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 56px;
    height: 56px;
    border-radius: 8px;
    font-weight: bold;
    font-family: 'Courier New', monospace;
    font-size: .8em;
    line-height: 1.2;
    letter-spacing: -.5px;
  }
  .cert-card .cert-name {
    font-size: 1.3em;
    color: #39ff14;
    font-family: 'Courier New', monospace;
    font-weight: bold;
  }
  .cert-card .cert-full {
    color: #888;
    font-size: .85em;
  }
  .cert-card .cert-issuer {
    color: #555;
    font-size: .78em;
    font-style: italic;
  }

  /* ── School logos strip ── */
  .school-logos {
    display: flex;
    flex-wrap: wrap;
    gap: 1.2em;
    align-items: center;
    margin-top: 1em;
    justify-content: center;
  }
  .school-logo-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: .4em;
    font-size: .75em;
    color: #888;
  }
  .school-logo-item img {
    height: 40px;
    width: auto;
    max-width: 100px;
    object-fit: contain;
    filter: brightness(0) invert(1);
    opacity: .75;
    transition: opacity .2s;
  }
  .school-logo-item img:hover { opacity: 1; }
</style>

<!-- ════════════════════════ HERO ════════════════════════ -->
<div class="hero">
  <h1>~/0x1r1s</h1>
  <p class="tagline">Antoine Breton — Cybersecurity Engineer &amp; Researcher</p>
  <p class="subtitle">Pentester · Offensive Security · Stanford Visiting Researcher</p>

  <div class="badges">
    <span class="badge">OSCP</span>
    <span class="badge">CRTP</span>
    <span class="badge">Pentester</span>
    <span class="badge">CTF Player</span>
  </div>

  <div class="links-row">
    <a href="https://de.linkedin.com/in/antoine-breton-665a13220" target="_blank" rel="noopener">💼 LinkedIn</a>
    <a href="https://www.root-me.org/0x1r1s" target="_blank" rel="noopener">🏴 Root Me</a>
    <a href="https://medium.com/@0x1r1s" target="_blank" rel="noopener">📝 Medium</a>
    <a href="https://github.com/0x1r1s" target="_blank" rel="noopener">💻 GitHub</a>
    <a href="mailto:antoine.breton@telecom-paris.fr">✉️ Email</a>
  </div>
</div>

<!-- ════════════════════════ ABOUT ════════════════════════ -->
<div class="cv-section">
  <h2>$ whoami</h2>
  <p>
    Cybersecurity engineer with <strong>3+ years of professional experience</strong> in penetration testing.
    Currently a <strong>Visiting Researcher at Stanford University</strong>, exploring advanced offensive-security topics.
    Dual master's degree holder from <strong>Télécom Paris</strong> and <strong>TUM (Technical University of Munich)</strong>, specialised in cybersecurity.
  </p>
  <div class="school-logos">
    <div class="school-logo-item">
      <img src="https://upload.wikimedia.org/wikipedia/fr/thumb/7/72/IP_Paris_logo.svg/320px-IP_Paris_logo.svg.png"
           onerror="this.style.display='none';this.nextElementSibling.style.display='inline-flex';"
           alt="Institut Polytechnique de Paris (Télécom Paris)">
      <span style="display:none;background:#003189;color:#fff;" class="org-logo-badge">IP<br>Paris</span>
      <span>Télécom Paris</span>
    </div>
    <div class="school-logo-item">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/Logo_of_the_Technical_University_of_Munich.svg/320px-Logo_of_the_Technical_University_of_Munich.svg.png"
           onerror="this.style.display='none';this.nextElementSibling.style.display='inline-flex';"
           alt="Technical University of Munich">
      <span style="display:none;background:#0065BD;color:#fff;" class="org-logo-badge">TUM</span>
      <span>TU Munich</span>
    </div>
    <div class="school-logo-item">
      <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Stanford_University_seal_2003.svg/240px-Stanford_University_seal_2003.svg.png"
           onerror="this.style.display='none';this.nextElementSibling.style.display='inline-flex';"
           alt="Stanford University"
           style="filter:none;opacity:.85;">
      <span style="display:none;background:#8C1515;color:#fff;" class="org-logo-badge">Stan<br>ford</span>
      <span>Stanford</span>
    </div>
  </div>
</div>

<!-- ════════════════════════ EXPERIENCE ════════════════════════ -->
<div class="cv-section">
  <h2>$ cat experience.log</h2>
  <div class="timeline">

    <div class="timeline-item">
      <span class="date">2024 – Present</span>
      <div class="timeline-item-header">
        <img class="org-logo"
             src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b5/Stanford_University_seal_2003.svg/240px-Stanford_University_seal_2003.svg.png"
             onerror="this.style.display='none';this.nextElementSibling.style.display='inline-flex';"
             alt="Stanford University">
        <span style="display:none;background:#8C1515;color:#fff;" class="org-logo-badge">SU</span>
        <h3 style="margin:0;">Visiting Researcher — Stanford University</h3>
      </div>
      <p>Security research in an academic environment at the intersection of offensive security and systems research, collaborating with leading researchers in the field.</p>
    </div>

    <div class="timeline-item">
      <span class="date">2022 – 2025 · 3 years</span>
      <div class="timeline-item-header">
        <span class="org-logo-badge" style="background:#1a1a2e;border:1px solid #39ff14;color:#39ff14;">PT</span>
        <h3 style="margin:0;">Penetration Tester</h3>
      </div>
      <p>
        Conducted offensive security assessments including network, web application, and Active Directory penetration testing.
        Performed red team engagements, social engineering campaigns, and physical security assessments.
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
      <span class="date">2020 – 2023 · Master of Engineering</span>
      <div class="timeline-item-header">
        <img class="org-logo"
             src="https://upload.wikimedia.org/wikipedia/fr/thumb/7/72/IP_Paris_logo.svg/320px-IP_Paris_logo.svg.png"
             onerror="this.style.display='none';this.nextElementSibling.style.display='inline-flex';"
             alt="Télécom Paris"
             style="background:#003189;">
        <span style="display:none;background:#003189;color:#fff;" class="org-logo-badge">TP</span>
        <h3 style="margin:0;">Télécom Paris — Institut Polytechnique de Paris</h3>
      </div>
      <p>Grande École engineering programme — specialisation in cybersecurity. Member of Institut Polytechnique de Paris (IP Paris), one of France's top engineering institutions.</p>
    </div>

    <div class="timeline-item">
      <span class="date">2021 – 2023 · Master of Science</span>
      <div class="timeline-item-header">
        <img class="org-logo"
             src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/Logo_of_the_Technical_University_of_Munich.svg/320px-Logo_of_the_Technical_University_of_Munich.svg.png"
             onerror="this.style.display='none';this.nextElementSibling.style.display='inline-flex';"
             alt="Technical University of Munich"
             style="background:#0065BD;">
        <span style="display:none;background:#0065BD;color:#fff;" class="org-logo-badge">TUM</span>
        <h3 style="margin:0;">Technical University of Munich (TUM)</h3>
      </div>
      <p>Double degree — specialisation in cybersecurity and information security. One of Germany's leading technical universities (TU9 / Excellence Initiative).</p>
    </div>

    <div class="timeline-item">
      <span class="date">2018 – 2020 · Classes Préparatoires</span>
      <div class="timeline-item-header">
        <span class="org-logo-badge" style="background:#1a1a2e;border:1px solid #39ff14;color:#39ff14;">MP*</span>
        <h3 style="margin:0;">Classes Préparatoires aux Grandes Écoles (CPGE)</h3>
      </div>
      <p>Intensive two-year preparatory programme in mathematics and physics (filière MP*) leading to admission to the Grandes Écoles entrance exams.</p>
    </div>

  </div>
</div>

<!-- ════════════════════════ CERTIFICATIONS ════════════════════════ -->
<div class="cv-section">
  <h2>$ gpg --list-keys certs</h2>
  <div class="cert-grid">

    <div class="cert-card">
      <img class="cert-logo"
           src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0a/OffSec_logo.svg/320px-OffSec_logo.svg.png"
           onerror="this.style.display='none';this.nextElementSibling.style.display='flex';"
           alt="Offensive Security">
      <div class="cert-logo-badge" style="display:none;background:#d62b2b;color:#fff;">OFF<br>SEC</div>
      <div class="cert-name">OSCP</div>
      <div class="cert-full">Offensive Security Certified Professional</div>
      <div class="cert-issuer">Offensive Security (OffSec)</div>
    </div>

    <div class="cert-card">
      <div class="cert-logo-badge" style="background:#1e1e2e;border:1px solid #b5e853;color:#b5e853;">CRTP</div>
      <div class="cert-name">CRTP</div>
      <div class="cert-full">Certified Red Team Professional</div>
      <div class="cert-issuer">Altered Security (PentesterAcademy)</div>
    </div>

  </div>
</div>

<!-- ════════════════════════ SKILLS ════════════════════════ -->
<div class="cv-section">
  <h2>$ cat skills.txt</h2>
  <ul>
    <li><strong>Offensive Security:</strong> Penetration Testing, Red Teaming, Active Directory attacks, Privilege Escalation</li>
    <li><strong>Web Security:</strong> Web application penetration testing, OWASP Top 10, API testing</li>
    <li><strong>Network Security:</strong> Network penetration testing, protocol analysis, firewall bypass</li>
    <li><strong>Tools:</strong> Metasploit, Burp Suite, BloodHound, Impacket, Cobalt Strike, Nmap, Wireshark</li>
    <li><strong>CTF:</strong> Capture the Flag competitions — Root-Me, HackTheBox, TryHackMe</li>
    <li><strong>Programming:</strong> Python, Bash, PowerShell</li>
  </ul>
</div>

<!-- ════════════════════════ LINKS ════════════════════════ -->
<div class="cv-section">
  <h2>$ curl -L links</h2>
  <ul>
    <li><a href="https://de.linkedin.com/in/antoine-breton-665a13220" target="_blank" rel="noopener">LinkedIn — Antoine Breton</a></li>
    <li><a href="https://www.root-me.org/0x1r1s" target="_blank" rel="noopener">Root Me — 0x1r1s</a></li>
    <li><a href="https://medium.com/@0x1r1s" target="_blank" rel="noopener">Medium — @0x1r1s</a></li>
    <li><a href="https://github.com/0x1r1s" target="_blank" rel="noopener">GitHub — 0x1r1s</a></li>
    <li><a href="mailto:antoine.breton@telecom-paris.fr">antoine.breton@telecom-paris.fr</a></li>
  </ul>
</div>
