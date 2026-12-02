Muhtasin's portfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Muhtasin Tajammul | Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-base: #070812;
      --bg-elevated: #0e1022;
      --glass: rgba(18, 21, 43, 0.72);
      --glass-strong: rgba(24, 28, 56, 0.9);
      --border-subtle: rgba(255, 255, 255, 0.09);
      --border-glow: rgba(168, 85, 247, 0.45);
      --text-main: #f8fafc;
      --text-muted: #9aa4bf;
      --accent-purple: #a855f7;
      --accent-cyan: #22d3ee;
      --accent-gold: #f5b942;
      --accent-crimson: #f43f5e;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: var(--bg-base);
      color: var(--text-main);
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
      line-height: 1.6;
    }

    /* Layer 1: Subtle Grid Pattern */
    .layer-grid {
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
      background-size: 44px 44px;
      z-index: -3;
      pointer-events: none;
    }

    /* Layer 2: Ambient Glowing Orbs */
    .layer-ambient {
      position: fixed;
      inset: 0;
      z-index: -2;
      pointer-events: none;
      overflow: hidden;
    }

    .orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(110px);
      opacity: 0.45;
    }

    .orb-1 {
      width: 440px;
      height: 440px;
      background: radial-gradient(circle, var(--accent-purple), transparent 70%);
      top: -120px;
      left: -100px;
    }

    .orb-2 {
      width: 400px;
      height: 400px;
      background: radial-gradient(circle, var(--accent-cyan), transparent 70%);
      bottom: -120px;
      right: -80px;
    }

    .orb-3 {
      width: 300px;
      height: 300px;
      background: radial-gradient(circle, var(--accent-gold), transparent 70%);
      top: 42%;
      left: 55%;
      opacity: 0.16;
    }

    /* Layer 3: Main Container */
    .container {
      max-width: 980px;
      margin: 0 auto;
      padding: 48px 20px 72px;
      display: flex;
      flex-direction: column;
      gap: 28px;
    }

    /* Outer Layered Frame */
    .layered-card {
      background: linear-gradient(145deg, rgba(168, 85, 247, 0.22), rgba(34, 211, 238, 0.12) 50%, rgba(245, 185, 66, 0.18));
      padding: 1.5px;
      border-radius: 26px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
    }

    .card-inner {
      background: var(--glass);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border-radius: 24.5px;
      padding: 32px;
    }

    /* Header / Hero Section */
    .hero {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 28px;
    }

    .avatar-ring {
      position: relative;
      width: 138px;
      height: 138px;
      border-radius: 24px;
      padding: 3px;
      background: linear-gradient(135deg, var(--accent-gold), var(--accent-purple), var(--accent-cyan));
      box-shadow: 0 0 32px rgba(168, 85, 247, 0.4);
      flex-shrink: 0;
    }

    .avatar-ring img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 21px;
      display: block;
      background: var(--bg-elevated);
    }

    .hero-info {
      flex: 1;
      min-width: 260px;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
    }

    .badge {
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid transparent;
    }

    .badge-business {
      color: var(--accent-cyan);
      background: rgba(34, 211, 238, 0.12);
      border-color: rgba(34, 211, 238, 0.35);
    }

    .badge-esports {
      color: var(--accent-gold);
      background: rgba(245, 185, 66, 0.12);
      border-color: rgba(245, 185, 66, 0.35);
    }

    h1 {
      font-family: 'Outfit', sans-serif;
      font-size: clamp(1.9rem, 4vw, 2.65rem);
      font-weight: 800;
      letter-spacing: -0.02em;
      background: linear-gradient(90deg, #ffffff 10%, #e9d5ff 55%, var(--accent-cyan) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 6px;
    }

    .subtitle {
      color: var(--text-muted);
      font-size: 0.98rem;
    }

    /* Description Dual Layer Grid */
    .section-title {
      font-family: 'Outfit', sans-serif;
      font-size: 1.25rem;
      font-weight: 700;
      margin-bottom: 18px;
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--text-main);
    }

    .section-title span.dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent-purple), var(--accent-cyan));
      box-shadow: 0 0 12px var(--accent-purple);
    }

    .bio-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 18px;
    }

    .bio-box {
      background: var(--glass-strong);
      border: 1px solid var(--border-subtle);
      border-radius: 18px;
      padding: 20px;
      transition: transform 0.25s ease, border-color 0.25s ease;
    }

    .bio-box:hover {
      transform: translateY(-3px);
      border-color: var(--border-glow);
    }

    .bio-box h3 {
      font-family: 'Outfit', sans-serif;
      font-size: 1.05rem;
      margin-bottom: 8px;
      color: #fff;
    }

    .bio-box.biz h3 { color: var(--accent-cyan); }
    .bio-box.esp h3 { color: var(--accent-gold); }

    .bio-box p {
      color: var(--text-muted);
      font-size: 0.94rem;
    }

    /* Portfolio Table Layer */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      border-radius: 18px;
      border: 1px solid var(--border-subtle);
      background: rgba(9, 11, 24, 0.75);
    }

    table.portfolio-table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      min-width: 540px;
    }

    table.portfolio-table thead th {
      font-family: 'Outfit', sans-serif;
      font-size: 0.82rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--accent-cyan);
      background: rgba(168, 85, 247, 0.14);
      padding: 16px 22px;
      border-bottom: 1px solid var(--border-subtle);
    }

    table.portfolio-table tbody tr {
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
      transition: background 0.2s ease;
    }

    table.portfolio-table tbody tr:last-child {
      border-bottom: none;
    }

    table.portfolio-table tbody tr:hover {
      background: rgba(168, 85, 247, 0.08);
    }

    table.portfolio-table td {
      padding: 15px 22px;
      font-size: 0.96rem;
      vertical-align: middle;
    }

    td.field-col {
      font-weight: 600;
      color: #cbd5e1;
      width: 34%;
    }

    td.value-col {
      color: #ffffff;
      font-weight: 500;
    }

    .pill {
      display: inline-block;
      padding: 4px 12px;
      border-radius: 8px;
      font-size: 0.88rem;
      font-weight: 600;
      background: rgba(245, 185, 66, 0.14);
      color: var(--accent-gold);
      border: 1px solid rgba(245, 185, 66, 0.3);
    }

    .fb-link {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      color: var(--accent-cyan);
      text-decoration: none;
      font-weight: 600;
      padding: 7px 14px;
      border-radius: 10px;
      background: rgba(34, 211, 238, 0.1);
      border: 1px solid rgba(34, 211, 238, 0.3);
      transition: all 0.2s ease;
    }

    .fb-link:hover {
      background: rgba(34, 211, 238, 0.22);
      transform: translateX(2px);
    }

    footer {
      text-align: center;
      color: var(--text-muted);
      font-size: 0.86rem;
      padding-top: 6px;
    }

    @media (max-width: 600px) {
      .card-inner {
        padding: 22px 18px;
      }
      .hero {
        justify-content: center;
        text-align: center;
      }
      .badges {
        justify-content: center;
      }
    }
  </style>
</head>
<body>
  <!-- Background Layer 1: Grid -->
  <div class="layer-grid"></div>

  <!-- Background Layer 2: Ambient Glow Orbs -->
  <div class="layer-ambient">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
  </div>

  <!-- Foreground Layer 3: Content -->
  <main class="container">

    <!-- Layer A: Hero Identity Card -->
    <section class="layered-card">
      <div class="card-inner hero">
        <div class="avatar-ring">
          <img
            src="1000004641.png"
            alt="Muhtasin Tajammul Esports Profile"
            onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22140%22 height=%22140%22 viewBox=%220 0 140 140%22><rect width=%22140%22 height=%22140%22 fill=%22%2314172f%22/><text x=%2250%25%22 y=%2254%25%22 dominant-baseline=%22middle%22 text-anchor=%22middle%22 fill=%22%23f5b942%22 font-family=%22Arial,sans-serif%22 font-size=%2238%22 font-weight=%22bold%22>MT</text></svg>';"
          />
        </div>
        <div class="hero-info">
          <div class="badges">
            <span class="badge badge-business">Business Studies</span>
            <span class="badge badge-esports">Esports Player</span>
          </div>
          <h1>Muhtasin Tajammul</h1>
          <p class="subtitle">
            Class XI (Shimul) &bull; Roll 430 &bull; Rajshahi Cantonment Public School and College
          </p>
        </div>
      </div>
    </section>

    <!-- Layer B: About / Description Section -->
    <section class="layered-card">
      <div class="card-inner">
        <h2 class="section-title"><span class="dot"></span>Description &amp; Dual Focus</h2>
        <div class="bio-grid">
          <div class="bio-box biz">
            <h3>Business Studies Student</h3>
            <p>
              Developing strong foundations in commerce, management, finance, and strategic decision-making while balancing academic discipline at Rajshahi Cantonment Public School and College.
            </p>
          </div>
          <div class="bio-box esp">
            <h3>Competitive Esports Player</h3>
            <p>
              Bringing sharp reflexes, tactical awareness, calm under pressure, and team coordination into competitive gaming—applying strategic thinking from both virtual arenas and business concepts.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Layer C: Portfolio Table Section -->
    <section class="layered-card">
      <div class="card-inner">
        <h2 class="section-title"><span class="dot"></span>Student &amp; Player Portfolio Table</h2>
        <div class="table-wrap">
          <table class="portfolio-table">
            <thead>
              <tr>
                <th>Attribute</th>
                <th>Details</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="field-col">Full Name</td>
                <td class="value-col">Muhtasin Tajammul</td>
              </tr>
              <tr>
                <td class="field-col">Role / Identity</td>
                <td class="value-col">Business Studies Student &amp; Esports Player</td>
              </tr>
              <tr>
                <td class="field-col">Class</td>
                <td class="value-col">XI</td>
              </tr>
              <tr>
                <td class="field-col">Form</td>
                <td class="value-col"><span class="pill">Shimul</span></td>
              </tr>
              <tr>
                <td class="field-col">Roll Number</td>
                <td class="value-col">430</td>
              </tr>
              <tr>
                <td class="field-col">College</td>
                <td class="value-col">Rajshahi Cantonment Public School and College</td>
              </tr>
              <tr>
                <td class="field-col">Facebook Profile</td>
                <td class="value-col">
                  <a
                    class="fb-link"
                    href="https://www.facebook.com/share/1CRvvdQtvv/"
                    target="_blank"
                    rel="noopener noreferrer"
                  >
                    Visit Facebook ID &rarr;
                  </a>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <footer>
      Crafted for Muhtasin Tajammul &bull; Business &amp; Esports Portfolio
    </footer>
  </main>
</body>
</html>
