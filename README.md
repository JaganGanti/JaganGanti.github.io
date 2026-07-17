[Uploading jagan-ganti-onepager.html…]()
# JaganGanti.github.io<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Jagan Ganti — Infrastructure Finance & Advisory</title>
  <meta name="description" content="Jagan Ganti is a senior infrastructure finance and advisory professional based in Sydney, Australia, with 17+ years of experience across government advisory, project finance, and sustainable finance." />
  <meta name="author" content="Jagan Ganti" />
  <meta property="og:title" content="Jagan Ganti — Infrastructure Finance & Advisory" />
  <meta property="og:description" content="Senior infrastructure finance professional based in Sydney, with experience across NSW Treasury, Housing Australia, and NAB." />
  <meta property="og:type" content="website" />

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --slate:     #1C2B3A;
      --slate-mid: #2E4157;
      --sage:      #6B8F71;
      --sage-light:#A8C4AC;
      --parchment: #F0EDE6;
      --warm-grey: #9BA8A0;
      --rule:      rgba(107,143,113,0.22);
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--slate);
      color: var(--parchment);
      font-family: 'Inter', sans-serif;
      font-weight: 300;
      font-size: 16px;
      line-height: 1.7;
      -webkit-font-smoothing: antialiased;
    }

    /* ── NAV ── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.25rem 3rem;
      background: rgba(28,43,58,0.88);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--rule);
    }
    .nav-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.15rem;
      font-weight: 400;
      letter-spacing: 0.04em;
      color: var(--parchment);
      text-decoration: none;
    }
    .nav-links {
      display: flex;
      gap: 2.5rem;
      list-style: none;
    }
    .nav-links a {
      font-size: 0.75rem;
      font-weight: 400;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--warm-grey);
      text-decoration: none;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--sage-light); }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      padding-top: 72px;
    }
    .hero-left {
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 5rem 4rem 5rem 3rem;
    }
    .hero-eyebrow {
      font-size: 0.7rem;
      font-weight: 500;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--sage);
      margin-bottom: 1.5rem;
    }
    h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(3.2rem, 5.5vw, 5.5rem);
      font-weight: 300;
      line-height: 1.0;
      letter-spacing: -0.01em;
      color: var(--parchment);
      margin-bottom: 0.25rem;
    }
    h1 em {
      font-style: italic;
      color: var(--sage-light);
    }
    .hero-tagline {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.3rem;
      font-weight: 300;
      font-style: italic;
      color: var(--warm-grey);
      margin: 1.75rem 0 2.5rem;
      line-height: 1.4;
    }
    .hero-credentials {
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }
    .credential {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      font-size: 0.82rem;
      letter-spacing: 0.03em;
      color: var(--warm-grey);
    }
    .credential::before {
      content: '';
      display: block;
      width: 18px;
      height: 1px;
      background: var(--sage);
      flex-shrink: 0;
    }
    .hero-right {
      position: relative;
      overflow: hidden;
      background: var(--slate-mid);
    }
    /* Generative nature-pattern background using SVG — no external image needed */
    .hero-nature {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .hero-nature svg {
      width: 100%;
      height: 100%;
      opacity: 0.18;
    }
    .hero-nature-caption {
      position: absolute;
      bottom: 3rem;
      left: 3rem;
      right: 3rem;
    }
    .hero-nature-caption p {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1rem;
      font-style: italic;
      font-weight: 300;
      color: var(--sage-light);
      opacity: 0.7;
    }
    .flickr-link {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      margin-top: 0.6rem;
      font-size: 0.72rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--sage);
      text-decoration: none;
      transition: color 0.2s;
    }
    .flickr-link:hover { color: var(--sage-light); }
    .flickr-link::after {
      content: '→';
      font-style: normal;
    }

    /* ── SECTIONS ── */
    section {
      max-width: 860px;
      margin: 0 auto;
      padding: 7rem 3rem;
    }
    .section-label {
      font-size: 0.68rem;
      font-weight: 500;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--sage);
      margin-bottom: 2.5rem;
    }
    h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2rem, 3.5vw, 3rem);
      font-weight: 300;
      line-height: 1.2;
      color: var(--parchment);
      margin-bottom: 1.75rem;
    }
    h2 em { font-style: italic; color: var(--sage-light); }
    p {
      color: var(--warm-grey);
      font-size: 0.96rem;
      line-height: 1.85;
      margin-bottom: 1.25rem;
    }
    p:last-child { margin-bottom: 0; }

    .divider {
      width: 100%;
      height: 1px;
      background: var(--rule);
    }

    /* ── EXPERTISE GRID ── */
    .expertise-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0;
      margin-top: 3rem;
      border: 1px solid var(--rule);
    }
    .expertise-cell {
      padding: 2rem 2.25rem;
      border-bottom: 1px solid var(--rule);
      border-right: 1px solid var(--rule);
    }
    .expertise-cell:nth-child(even) { border-right: none; }
    .expertise-cell:nth-last-child(-n+2) { border-bottom: none; }
    .expertise-cell h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.15rem;
      font-weight: 400;
      color: var(--parchment);
      margin-bottom: 0.6rem;
    }
    .expertise-cell p {
      font-size: 0.82rem;
      line-height: 1.7;
      margin-bottom: 0;
    }

    /* ── CREDENTIALS BAR ── */
    .cred-bar {
      background: var(--slate-mid);
      padding: 3.5rem 3rem;
      border-top: 1px solid var(--rule);
      border-bottom: 1px solid var(--rule);
    }
    .cred-bar-inner {
      max-width: 860px;
      margin: 0 auto;
      display: flex;
      gap: 4rem;
      flex-wrap: wrap;
    }
    .cred-item { flex: 1; min-width: 140px; }
    .cred-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2.8rem;
      font-weight: 300;
      color: var(--sage-light);
      line-height: 1;
      margin-bottom: 0.3rem;
    }
    .cred-desc {
      font-size: 0.75rem;
      letter-spacing: 0.06em;
      color: var(--warm-grey);
      line-height: 1.5;
    }

    /* ── COMMUNITY ── */
    .community-section {
      background: linear-gradient(180deg, #131f2a 0%, var(--slate) 100%);
      padding: 7rem 0;
    }
    .community-section > .section-inner {
      max-width: 860px;
      margin: 0 auto;
      padding: 0 3rem;
    }
    .community-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.5rem;
      margin-top: 3rem;
    }
    .community-card {
      padding: 2rem 2.25rem;
      border: 1px solid var(--rule);
      background: rgba(107,143,113,0.04);
      transition: border-color 0.2s;
    }
    .community-card:hover { border-color: var(--sage); }
    .community-card.full-width {
      grid-column: 1 / -1;
    }
    .community-card-eyebrow {
      font-size: 0.65rem;
      font-weight: 500;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--sage);
      margin-bottom: 0.75rem;
    }
    .community-card h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem;
      font-weight: 400;
      color: var(--parchment);
      margin-bottom: 0.75rem;
      line-height: 1.3;
    }
    .community-card p {
      font-size: 0.83rem;
      line-height: 1.75;
      margin-bottom: 0.75rem;
    }
    .community-card p:last-child { margin-bottom: 0; }
    .tag-row {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-top: 1.1rem;
    }
    .tag {
      font-size: 0.65rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--sage);
      border: 1px solid var(--rule);
      padding: 0.2rem 0.65rem;
    }

    /* ── PHOTOGRAPHY ── */
    .photo-section {
      background: linear-gradient(180deg, var(--slate) 0%, #131f2a 100%);
      padding: 7rem 0;
    }
    .photo-section > .section-inner {
      max-width: 860px;
      margin: 0 auto;
      padding: 0 3rem;
    }
    .photo-note {
      margin-top: 2rem;
      padding: 1.5rem 2rem;
      border-left: 2px solid var(--sage);
      background: rgba(107,143,113,0.06);
    }
    .photo-note p {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.05rem;
      font-style: italic;
      font-weight: 300;
      color: var(--parchment);
      opacity: 0.75;
      margin: 0;
    }

    /* ── CONTACT ── */
    .contact-section {
      max-width: 860px;
      margin: 0 auto;
      padding: 7rem 3rem;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4rem;
      align-items: start;
    }
    .contact-left h2 { margin-bottom: 1rem; }
    .contact-links {
      display: flex;
      flex-direction: column;
      gap: 1rem;
      margin-top: 2.5rem;
    }
    .contact-link {
      display: flex;
      align-items: center;
      gap: 1rem;
      text-decoration: none;
      color: var(--warm-grey);
      font-size: 0.85rem;
      padding: 0.9rem 1.25rem;
      border: 1px solid var(--rule);
      transition: border-color 0.2s, color 0.2s;
    }
    .contact-link:hover {
      border-color: var(--sage);
      color: var(--parchment);
    }
    .contact-link-label {
      font-size: 0.65rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--sage);
      display: block;
      margin-bottom: 0.1rem;
    }
    .location-block {
      padding: 2rem;
      border: 1px solid var(--rule);
    }
    .location-block .section-label { margin-bottom: 1.25rem; }
    .location-block p { font-size: 0.88rem; margin-bottom: 0.5rem; }

    /* ── FOOTER ── */
    footer {
      border-top: 1px solid var(--rule);
      padding: 1.75rem 3rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    footer p {
      font-size: 0.72rem;
      color: var(--warm-grey);
      opacity: 0.5;
      margin: 0;
    }

    /* ── SCROLL REVEALS ── */
    .reveal {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 768px) {
      nav { padding: 1rem 1.5rem; }
      .nav-links { gap: 1.5rem; }
      .hero { grid-template-columns: 1fr; }
      .hero-left { padding: 5rem 1.5rem 3rem; }
      .hero-right { display: none; }
      section { padding: 5rem 1.5rem; }
      .expertise-grid { grid-template-columns: 1fr; }
      .expertise-cell { border-right: none; }
      .expertise-cell:nth-last-child(-n+2) { border-bottom: 1px solid var(--rule); }
      .expertise-cell:last-child { border-bottom: none; }
      .cred-bar-inner { gap: 2rem; }
      .contact-section { grid-template-columns: 1fr; gap: 3rem; padding: 5rem 1.5rem; }
      .community-section > .section-inner { padding: 0 1.5rem; }
      .community-grid { grid-template-columns: 1fr; }
      .community-card.full-width { grid-column: 1; }
      footer { flex-direction: column; gap: 0.5rem; text-align: center; }
    }

    @media (prefers-reduced-motion: reduce) {
      .reveal { opacity: 1; transform: none; transition: none; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <a class="nav-logo" href="#">Jagan Ganti</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#expertise">Expertise</a></li>
    <li><a href="#community">Community</a></li>
    <li><a href="#photography">Photography</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<div class="hero">
  <div class="hero-left">
    <p class="hero-eyebrow">Infrastructure Finance &amp; Advisory · Sydney, Australia</p>
    <h1>Jagan<br><em>Ganti</em></h1>
    <p class="hero-tagline">Structuring complex infrastructure transactions<br>and sustainable finance solutions.</p>
    <div class="hero-credentials">
      <span class="credential">17+ years in infrastructure finance and advisory</span>
      <span class="credential">NSW Government · Housing Australia · NAB</span>
      <span class="credential">MBA (Finance) · Green Star Associate</span>
      <span class="credential">CFA Level I · FRM Level II candidate</span>
    </div>
  </div>
  <div class="hero-right" aria-hidden="true">
    <div class="hero-nature">
      <!-- Generative botanical SVG pattern — no external asset needed -->
      <svg viewBox="0 0 600 700" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
        <defs>
          <radialGradient id="rg1" cx="50%" cy="40%" r="60%">
            <stop offset="0%" stop-color="#6B8F71" stop-opacity="0.6"/>
            <stop offset="100%" stop-color="#1C2B3A" stop-opacity="0"/>
          </radialGradient>
        </defs>
        <!-- Abstract botanical forms -->
        <g fill="none" stroke="#6B8F71" stroke-width="0.8">
          <!-- Branch 1 -->
          <path d="M300 700 Q290 580 310 460 Q320 380 285 300"/>
          <path d="M310 460 Q340 430 370 400"/>
          <path d="M310 460 Q280 440 250 410"/>
          <path d="M300 540 Q330 510 360 490"/>
          <path d="M300 540 Q270 520 240 500"/>
          <path d="M295 380 Q320 350 345 330"/>
          <path d="M295 380 Q265 360 240 340"/>
          <!-- Branch 2 -->
          <path d="M150 700 Q160 600 140 500 Q130 430 155 350"/>
          <path d="M140 500 Q110 475 80 460"/>
          <path d="M140 500 Q165 480 185 465"/>
          <path d="M150 580 Q120 560 95 545"/>
          <!-- Branch 3 -->
          <path d="M450 700 Q440 620 460 530 Q470 460 445 390"/>
          <path d="M460 530 Q490 505 515 490"/>
          <path d="M460 530 Q435 512 410 498"/>
          <path d="M450 610 Q480 590 505 578"/>
          <!-- Leaf clusters (ellipses) -->
          <ellipse cx="370" cy="397" rx="18" ry="9" transform="rotate(-30 370 397)"/>
          <ellipse cx="250" cy="407" rx="16" ry="8" transform="rotate(25 250 407)"/>
          <ellipse cx="360" cy="487" rx="15" ry="7" transform="rotate(-20 360 487)"/>
          <ellipse cx="240" cy="497" rx="14" ry="7" transform="rotate(30 240 497)"/>
          <ellipse cx="345" cy="327" rx="14" ry="6" transform="rotate(-15 345 327)"/>
          <ellipse cx="240" cy="337" rx="13" ry="6" transform="rotate(20 240 337)"/>
          <ellipse cx="80" cy="457" rx="12" ry="6" transform="rotate(15 80 457)"/>
          <ellipse cx="185" cy="462" rx="13" ry="6" transform="rotate(-25 185 462)"/>
          <ellipse cx="95" cy="542" rx="11" ry="5" transform="rotate(10 95 542)"/>
          <ellipse cx="515" cy="487" rx="13" ry="6" transform="rotate(-20 515 487)"/>
          <ellipse cx="410" cy="495" rx="12" ry="6" transform="rotate(25 410 495)"/>
          <ellipse cx="505" cy="575" rx="12" ry="5" transform="rotate(-15 505 575)"/>
          <!-- Bird silhouette (subtle) -->
          <path d="M200 180 Q215 170 230 175 Q220 165 210 162 Q215 155 225 158 Q215 150 200 158 Q185 165 185 175 Q192 168 200 180Z" fill="#6B8F71" stroke="none"/>
          <path d="M240 165 Q248 160 256 163 Q250 157 244 155 Q248 150 254 153 Q247 147 238 153 Q230 160 232 167 Q236 162 240 165Z" fill="#6B8F71" stroke="none" opacity="0.6"/>
        </g>
        <rect width="600" height="700" fill="url(#rg1)"/>
      </svg>
    </div>
    <div class="hero-nature-caption">
      <p>Photographer of Australian wildlife and natural landscapes</p>
      <a class="flickr-link" href="https://www.flickr.com/people/gvs_jagan" target="_blank" rel="noopener noreferrer">View on Flickr</a>
    </div>
  </div>
</div>

<!-- ABOUT -->
<div class="divider"></div>
<section id="about" class="reveal">
  <p class="section-label">About</p>
  <h2>Finance at the scale<br>of <em>public infrastructure</em></h2>
  <p>
    Jagan Ganti is a senior infrastructure finance and advisory professional with over 17 years of experience working across government, banking, and community housing sectors in Australia and internationally. He is based in Sydney, New South Wales.
  </p>
  <p>
    His advisory work has centred on major public infrastructure transactions, including roles as lead commercial advisor on the Sydney Metro City and Southwest project and the Western Sydney Airport, both delivered through the NSW Treasury Major Projects Division. He has held transaction structuring and portfolio management responsibilities at Housing Australia (formerly NHFIC) and project finance banking roles at NAB, where his portfolio included the Reliance Rail Sustainability-Linked Loan and the Intellihub green loan.
  </p>
  <p>
    Jagan brings deep financial modelling expertise to infrastructure and housing transactions. At NSW Treasury, he independently designed and delivered a project finance model to evaluate housing projects under the Ground Lease Model (GLM) program — a complex structured finance mechanism used to deliver social and affordable housing at scale across New South Wales. The model was built to assess project viability, debt serviceability, and ground lease economics across a pipeline of transactions, and has been independently estimated at over $200,000 in external replacement value.
  </p>
  <p>
    Jagan holds an MBA with a major in Finance, a B.Tech in Mechanical Engineering, and has passed CFA Level I. He holds the Green Star Associate accreditation and is a current FRM Level II candidate. He brings particular depth to infrastructure PPPs, social and affordable housing finance, green and sustainability-linked lending, and ESG advisory.
  </p>
</section>

<!-- EXPERTISE GRID -->
<div class="divider"></div>
<section id="expertise" style="padding-bottom: 0;" class="reveal">
  <p class="section-label">Areas of Expertise</p>
  <h2>Where finance meets<br><em>public purpose</em></h2>
</section>
<div style="max-width:860px; margin: 2rem auto 0; padding: 0 3rem 7rem;" class="reveal">
  <div class="expertise-grid">
    <div class="expertise-cell">
      <h3>Infrastructure Advisory</h3>
      <p>Commercial advice on major PPP transactions, consent assessments, and project finance structuring across transport, energy, and social infrastructure.</p>
    </div>
    <div class="expertise-cell">
      <h3>Sustainable Finance</h3>
      <p>Green loans, sustainability-linked lending, ESG frameworks, and Green Star accreditation. Practical experience structuring sustainability KPIs into financing agreements.</p>
    </div>
    <div class="expertise-cell">
      <h3>Community &amp; Social Housing</h3>
      <p>Transaction structuring and financial modelling for affordable housing programs, including the Social and Affordable Housing Fund (SAHF) and the Ground Lease Model (GLM) — including an independently built project finance model delivered for NSW Treasury.</p>
    </div>
    <div class="expertise-cell">
      <h3>Project Finance Banking</h3>
      <p>Debt structuring, credit analysis, and portfolio management for large-scale infrastructure and renewable energy projects in Australia and international markets.</p>
    </div>
  </div>
</div>

<!-- CREDENTIALS BAR -->
<div class="cred-bar reveal">
  <div class="cred-bar-inner">
    <div class="cred-item">
      <div class="cred-number">17+</div>
      <div class="cred-desc">Years in infrastructure<br>finance and advisory</div>
    </div>
    <div class="cred-item">
      <div class="cred-number">$bn</div>
      <div class="cred-desc">Transaction value across<br>major infrastructure programs</div>
    </div>
    <div class="cred-item">
      <div class="cred-number">GSA</div>
      <div class="cred-desc">Green Star Associate<br>accreditation</div>
    </div>
    <div class="cred-item">
      <div class="cred-number">MBA</div>
      <div class="cred-desc">Finance · B.Tech Engineering<br>CFA I · FRM II candidate</div>
    </div>
  </div>
</div>

<!-- COMMUNITY -->
<div class="divider"></div>
<div class="community-section" id="community">
  <div class="section-inner reveal">
    <p class="section-label">Community Engagement &amp; Advocacy</p>
    <h2>Beyond the<br><em>professional brief</em></h2>
    <p>
      Alongside a professional career in infrastructure finance, Jagan has sustained a parallel commitment to community, advocacy, and governance — as a Scout Leader, a disability support navigator, and a strata community representative. These roles share a common thread: applying structured thinking and practical persistence to situations where people need someone to engage seriously on their behalf.
    </p>

    <div class="community-grid">

      <!-- SCOUTS -->
      <div class="community-card full-width">
        <p class="community-card-eyebrow">Volunteering · NSW Scouts</p>
        <h3>Scout Leader — NSW Scouts</h3>
        <p>
          Jagan is a registered Scout Leader with NSW Scouts, holding a current Working With Children Check. His involvement centres on mentoring young people in outdoor leadership, bushcraft, navigation, and teamwork — skills that mirror the practical, structured, and values-driven approach he brings to professional work.
        </p>
        <p>
          Scouting develops self-reliance and collective problem-solving in environments that don't allow for shortcuts. The same disposition — patience, preparation, and attention to what's actually happening on the ground — carries directly into how he approaches complex infrastructure transactions and community advisory work.
        </p>
        <div class="tag-row">
          <span class="tag">Working With Children Check</span>
          <span class="tag">Outdoor Leadership</span>
          <span class="tag">Youth Mentoring</span>
          <span class="tag">NSW Scouts</span>
        </div>
      </div>

      <!-- NDIS -->
      <div class="community-card">
        <p class="community-card-eyebrow">Disability Advocacy · NDIS</p>
        <h3>NDIS Plan Administration &amp; Advocacy</h3>
        <p>
          Jagan has five years of hands-on experience administering an NDIS plan for a participant with complex needs — managing provider engagement across multiple allied health disciplines, budget tracking across Core and Capacity Building categories, claiming, acquittal, and progress reporting at scheduled plan reviews.
        </p>
        <p>
          He has navigated both tiers of merits review under the NDIS Act 2013 without legal or advocacy support: a successful internal review (s.100) and external review proceedings before the Administrative Appeals Tribunal, managed end-to-end over approximately twelve months, with funding reinstated. This participant-side experience directly complements his professional engagement with the scheme — his transaction work at Housing Australia included projects supporting Specialist Disability Accommodation and Supported Independent Living outcomes.
        </p>
        <div class="tag-row">
          <span class="tag">NDIS Plan Administration</span>
          <span class="tag">AAT Review</span>
          <span class="tag">s.100 Internal Review</span>
          <span class="tag">SDA &amp; SIL</span>
        </div>
      </div>

      <!-- STRATA -->
      <div class="community-card">
        <p class="community-card-eyebrow">Community Governance · Strata</p>
        <h3>Treasurer &amp; Committee Member — Owners Corporation</h3>
        <p>
          Since 2023, Jagan has served as Treasurer and committee member of a 24-lot residential strata scheme in Homebush West, NSW — a voluntary governance role spanning financial stewardship, strata law compliance, procurement, and oversight of a $2M+ remedial works program.
        </p>
        <p>
          He identified sustained maladministration by the incumbent managing agent, built the evidence base for action, instructed specialist strata counsel (Sarvaas Ciappara Lawyers), and led the negotiated early termination of the agency agreement — concluded four months ahead of expiry, with a fee concession to owners and without tribunal proceedings. He also commissioned an independent review of a $2M+ remedial works tender that surfaced material pricing irregularities and established independent project management over the delivery program.
        </p>
        <div class="tag-row">
          <span class="tag">Strata Schemes Management Act 2015</span>
          <span class="tag">NCAT</span>
          <span class="tag">Procurement</span>
          <span class="tag">Financial Oversight</span>
        </div>
      </div>

    </div>
  </div>
</div>

<!-- PHOTOGRAPHY -->
<div class="photo-section" id="photography">
  <div class="section-inner reveal">
    <p class="section-label">Photography</p>
    <h2>Wildlife &amp; natural<br><em>landscapes</em></h2>
    <p>
      Away from professional and community commitments, Jagan is an amateur wildlife and nature photographer. He has spent considerable time observing and documenting Australian wildlife in natural habitats across New South Wales — native birds, mammals, and landscapes that reward patience over persistence.
    </p>
    <p>
      His photographic work is published on Flickr Pro, where he maintains a growing portfolio. He is also a yoga practitioner of over 25 years, currently working towards trainer credentials — a practice that has underpinned both physical resilience and the quality of focused attention that characterises his professional approach.
    </p>
    <div class="photo-note">
      <p>"The discipline of waiting for the right moment — in wildlife photography, in yoga, and in finance — is the same skill."</p>
    </div>
    <a class="flickr-link" href="https://www.flickr.com/people/gvs_jagan" target="_blank" rel="noopener noreferrer" style="margin-top: 2rem; font-size: 0.8rem;">
      View photography portfolio on Flickr
    </a>
  </div>
</div>

<!-- CONTACT -->
<div class="divider"></div>
<div class="contact-section reveal" id="contact">
  <div class="contact-left">
    <p class="section-label">Contact</p>
    <h2>Professional<br><em>enquiries</em></h2>
    <p>Open to advisory, consulting, and senior finance roles across infrastructure, sustainable finance, and community housing sectors in Australia.</p>
    <div class="contact-links">
      <a class="contact-link" href="https://www.linkedin.com/in/jagangvs" target="_blank" rel="noopener noreferrer">
        <div>
          <span class="contact-link-label">LinkedIn</span>
          Jagan Ganti
        </div>
      </a>
      <a class="contact-link" href="https://www.flickr.com/people/gvs_jagan" target="_blank" rel="noopener noreferrer">
        <div>
          <span class="contact-link-label">Photography</span>
          Flickr Portfolio
        </div>
      </a>
    </div>
  </div>
  <div class="contact-right">
    <div class="location-block">
      <p class="section-label">Location</p>
      <p>Sydney, New South Wales<br>Australia</p>
      <p style="margin-top: 1rem; font-size: 0.78rem; color: var(--warm-grey); opacity: 0.7;">Available for roles and advisory engagements<br>in Sydney and nationally.</p>
    </div>
  </div>
</div>

<!-- FOOTER -->
<div class="divider"></div>
<footer>
  <p>Jagan Ganti · Sydney, Australia</p>
  <p>Infrastructure Finance &amp; Advisory · Community · Photography</p>
</footer>

<script>
  // Scroll-triggered reveals
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        observer.unobserve(e.target);
      }
    });
  }, { threshold: 0.12, rootMargin: '0px 0px -40px 0px' });
  reveals.forEach(el => observer.observe(el));
</script>

</body>
</html>
