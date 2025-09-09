<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Charity: water — Be the Difference</title>
  <meta name="description" content="Your donation to Charity: water provides more than hydration; it creates health, education, and opportunity." />
  <style>
    :root{
      --yellow: #ffc907;
      --blue-dark: #003366;
      --blue-light: #77a8bb;
      --brown: #bf6c46;
      --text: #fff7e1;
      --text-dim: rgba(255, 247, 225, .85);
      --maxw: 1200px;
      --radius: 28px;
      --shadow: 0 10px 30px rgba(0,0,0,.35);
    }
    *,*::before,*::after{box-sizing:border-box}
    html,body{margin:0;padding:0;height:100%}
    img{max-width:100%;display:block}
    body{
      font-family: "Proxima Nova", "Montserrat", Arial, sans-serif;
      color: var(--text);
      background: #000;
      line-height: 1.55;
    }
    .hero{
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
      padding-left: 5%;
      background: #000 url('https://images.unsplash.com/photo-1509099836639-18ba1795216d?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat fixed;
    }
    .hero::before{
      content: "";
      position: absolute; inset: 0;
      background: linear-gradient(to right, rgba(0,0,0,.65) 0%, rgba(0,0,0,.35) 40%, rgba(0,0,0,.1) 100%);
      z-index: 0;
    }
    .content{
      position: relative; z-index: 1;
      max-width: 600px;
      text-align: left;
    }
    .headline{
      font-weight: 800;
      font-size: clamp(2rem, 4vw + 1rem, 3.25rem);
      margin: 0 0 .25rem 0;
      text-shadow: 0 2px 8px rgba(0,0,0,.45);
    }
    .sub{
      font-size: clamp(1.05rem, 1.1vw + .9rem, 1.55rem);
      color: var(--text-dim);
      margin: 0 0 1.25rem 0;
    }
    .cta{
      display: inline-flex; align-items: center; gap: .6rem;
      padding: .95rem 1.35rem;
      border-radius: var(--radius);
      background: var(--yellow);
      color: #1a1a1a;
      font-weight: 700;
      text-decoration: none;
      box-shadow: var(--shadow);
    }
    .cta:hover{ filter: brightness(1.02); }
    .brandbar{
      margin-top: 2rem;
      position: relative;
      z-index: 1;
    }
    .brand img{
      width: 200px;
      height: auto;
    }
    .section{ padding: clamp(2.5rem, 6vw, 5rem) 1.25rem; }
    .wrap{ max-width: var(--maxw); margin: 0 auto; }
    .eyebrow{ text-transform: uppercase; letter-spacing:.12em; font-weight:700; color: var(--blue-dark); font-size:.9rem; }
    .h2{ font-weight:800; font-size: clamp(1.6rem, 1.2vw + 1.4rem, 2.2rem); color: var(--brown); margin:.35rem 0 1rem; }
    .lead{ max-width: 65ch; color:#1a1a1a; font-size:1.05rem; }
    .grid{ display:grid; gap: clamp(16px, 2vw, 24px); grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
    .card{ background:#fff7e1; border-radius: 20px; box-shadow: 0 8px 28px rgba(0,0,0,.08); padding: 1.1rem 1.2rem; }
    .stat{ font-size: clamp(1.8rem, 2.5vw + 1rem, 2.6rem); font-weight:800; color: var(--brown); }
    .muted{ color:#1a1a1a; }
    .how{ background: linear-gradient(180deg, #fff7e1 0%, #f7fbff 100%); }
    .pill{ display:inline-block; padding:.4rem .7rem; border-radius:999px; background: var(--blue-light); color: var(--blue-dark); font-weight:600; }
    .projects{ background:#0f1417; color:#f2f6fa; }
    .projects .card{ background:#12191d; }
    .projects .card h3{ color:#eaf3ff; }
    .projects .card p{ color:#c9d7e6; }
    .footer{ background:#0b0d0f; color:#9fb3c8; text-align:center; padding:2rem 1rem; }
    .footer a{ color:#77a8bb; }
  </style>
</head>
<body>
  <header class="hero">
    <div class="content">
      <h1 class="headline">Be the Difference Between Thirst and Hope</h1>
      <p class="sub">Your donation to Charity: water provides more than hydration; it creates health, education, and opportunity.</p>
      <a class="cta" href="https://www.charitywater.org/donate" target="_blank">Donate</a>
      <div class="brandbar">
        <a href="https://www.charitywater.org" target="_blank">
          <img src="https://i.imgur.com/c5Grdmx.png" alt="charity: water logo" />
        </a>
      </div>
    </div>
  </header>
  <main style="background:#fff7e1;color:#1a1a1a">
    <section class="section">
      <div class="wrap">
        <div class="eyebrow">Your impact</div>
        <h2 class="h2">Clean water transforms communities</h2>
        <p class="lead">Donations fund sustainable water solutions—from hand-dug wells to rainwater catchments—bringing health, education, and opportunity.</p>
        <div class="grid">
          <div class="card"><div class="stat">$40</div><p class="muted">can give clean water to one person</p></div>
          <div class="card"><div class="stat">20,000+</div><p class="muted">water projects funded worldwide</p></div>
          <div class="card"><div class="stat">100%</div><p class="muted">of public donations fund water projects*</p></div>
        </div>
      </div>
    </section>
    <section class="section how">
      <div class="wrap">
        <span class="pill">How it works</span>
        <h2 class="h2">From your gift to flowing water</h2>
        <div class="grid">
          <div class="card"><h3>1. Give</h3><p>Your donation goes directly to fieldwork that identifies the right water solution for each community.</p></div>
          <div class="card"><h3>2. Build</h3><p>Local partners lead planning, construction, and training for long-term success.</p></div>
          <div class="card"><h3>3. Track</h3><p>Receive updates and GPS maps so you can see progress and impact as projects come online.</p></div>
        </div>
      </div>
    </section>
    <section class="section projects">
      <div class="wrap">
        <div class="eyebrow" style="color:#77a8bb">Featured projects</div>
        <h2 class="h2" style="color:#eaf3ff">Where your help flows</h2>
        <div class="grid">
          <article class="card"><h3>Rural well — Ethiopia</h3><p>Bringing a shallow drilled well to a remote village serving 350 people, cutting daily water walks by 4 hours.</p></article>
          <article class="card"><h3>Rain catchment — Cambodia</h3><p>Household rooftop systems that store safe water for the dry season and reduce waterborne illness.</p></article>
          <article class="card"><h3>Solar pump — Malawi</h3><p>Replacing a broken hand pump with a solar-powered system that fills a high tank and gravity-feeds taps.</p></article>
        </div>
      </div>
    </section>
    <footer class="footer">
      <div class="wrap">
        <p>Want to do more? <a href="https://www.charitywater.org/donate" target="_blank">Donate now</a> or <a href="#" aria-disabled="true">start a fundraiser</a>.</p>
        <p>© <span id="year"></span> charity: water — Replace with your organization’s info.</p>
      </div>
    </footer>
  </main>
  <script>document.getElementById('year').textContent=new Date().getFullYear();</script>
</body>
</html>
