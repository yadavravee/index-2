<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ravi Ads — Meta Ads & Growth Systems</title>
  <style>
    :root {
      --bg-navy: #040914;
      --bg-card: #091326;
      --bg-elevated: #0e1c38;
      --blue-primary: #2563eb;
      --blue-bright: #3b82f6;
      --blue-glow: rgba(37, 99, 235, 0.35);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --border-subtle: rgba(148, 163, 184, 0.16);
      --green-accent: #22c55e;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at 75% 15%, rgba(37, 99, 235, 0.18), transparent 45%),
                  radial-gradient(circle at 15% 80%, rgba(29, 78, 216, 0.12), transparent 50%),
                  var(--bg-navy);
      color: var(--text-main);
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      max-width: 1160px;
      margin: 0 auto;
      padding: 0 20px;
    }

    /* Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(4, 9, 20, 0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border-subtle);
    }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 72px;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      letter-spacing: 0.04em;
      font-size: 1.05rem;
    }

    .brand-badge {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      background: linear-gradient(135deg, var(--blue-bright), #1d4ed8);
      display: grid;
      place-items: center;
      font-weight: 900;
      color: #fff;
      box-shadow: 0 0 20px var(--blue-glow);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 24px;
      color: var(--text-muted);
      font-size: 0.92rem;
    }

    .nav-links a:hover {
      color: var(--text-main);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 20px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.92rem;
      border: 1px solid transparent;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .btn-primary {
      background: var(--blue-primary);
      color: #fff;
      box-shadow: 0 8px 24px var(--blue-glow);
    }

    .btn-primary:hover {
      background: var(--blue-bright);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: rgba(15, 23, 42, 0.8);
      border-color: var(--border-subtle);
      color: var(--text-main);
    }

    .btn-secondary:hover {
      border-color: rgba(59, 130, 246, 0.5);
      background: var(--bg-elevated);
    }

    /* Hero */
    .hero {
      padding: 64px 0 48px;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 36px;
      align-items: center;
    }

    .eyebrow {
      font-size: 0.75rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: #60a5fa;
      font-weight: 700;
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(2.2rem, 4.4vw, 3.6rem);
      line-height: 1.12;
      font-weight: 800;
      margin-bottom: 18px;
    }

    h1 span.accent {
      font-style: italic;
      color: var(--blue-bright);
    }

    .hero-sub {
      color: var(--text-muted);
      font-size: 1.02rem;
      max-width: 560px;
      margin-bottom: 26px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 22px;
    }

    .trust-row {
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--text-muted);
      font-size: 0.88rem;
    }

    .avatars {
      display: flex;
    }

    .avatars span {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: var(--bg-elevated);
      border: 2px solid var(--bg-navy);
      margin-left: -8px;
      display: grid;
      place-items: center;
      font-size: 0.72rem;
      font-weight: 700;
      color: #93c5fd;
    }

    .avatars span:first-child {
      margin-left: 0;
    }

    /* ROAS Card */
    .analytics-card {
      background: linear-gradient(180deg, rgba(14, 28, 56, 0.9), rgba(7, 15, 31, 0.95));
      border: 1px solid rgba(59, 130, 246, 0.28);
      border-radius: 14px;
      padding: 22px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
    }

    .card-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .pill-up {
      background: rgba(34, 197, 94, 0.14);
      color: #4ade80;
      padding: 3px 9px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.75rem;
    }

    .roas-big {
      font-size: 2.3rem;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .roas-big small {
      font-size: 0.95rem;
      font-weight: 500;
      color: var(--text-muted);
    }

    .chart-box {
      width: 100%;
      height: 120px;
      margin: 12px 0 16px;
    }

    .card-metrics {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      border-top: 1px solid var(--border-subtle);
      padding-top: 14px;
    }

    .metric-box small {
      display: block;
      font-size: 0.7rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .metric-box strong {
      font-size: 1.05rem;
    }

    /* Sections */
    section {
      padding: 64px 0;
    }

    .section-head {
      margin-bottom: 32px;
    }

    .section-head h2 {
      font-size: clamp(1.6rem, 3vw, 2.3rem);
      margin-bottom: 8px;
    }

    .section-head p {
      color: var(--text-muted);
      max-width: 640px;
    }

    /* Pricing Grid */
    .pricing-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .price-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .price-card.featured {
      border-color: var(--blue-bright);
      background: linear-gradient(180deg, rgba(37, 99, 235, 0.16), var(--bg-card));
      box-shadow: 0 12px 36px rgba(37, 99, 235, 0.2);
    }

    .tag {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #93c5fd;
      background: rgba(59, 130, 246, 0.15);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 12px;
      width: fit-content;
    }

    .price-card h3 {
      font-size: 1.15rem;
      margin-bottom: 8px;
    }

    .amount {
      font-size: 1.85rem;
      font-weight: 800;
      color: #fff;
      margin-bottom: 10px;
    }

    .amount span {
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--text-muted);
    }

    .price-desc {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 18px;
    }

    .price-list {
      list-style: none;
      margin-bottom: 22px;
      font-size: 0.88rem;
      color: #cbd5e1;
    }

    .price-list li {
      margin-bottom: 8px;
      padding-left: 18px;
      position: relative;
    }

    .price-list li::before {
      content: "✓";
      position: absolute;
      left: 0;
      color: #60a5fa;
      font-weight: 700;
    }

    /* Calculator + Contact */
    .split-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }

    .panel {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 24px;
    }

    label {
      display: block;
      font-size: 0.85rem;
      color: #cbd5e1;
      margin-bottom: 6px;
      margin-top: 12px;
    }

    input, select, textarea {
      width: 100%;
      padding: 11px 13px;
      border-radius: 8px;
      border: 1px solid var(--border-subtle);
      background: var(--bg-navy);
      color: var(--text-main);
      font-size: 0.92rem;
    }

    .calc-result {
      margin-top: 18px;
      padding: 14px;
      border-radius: 10px;
      background: var(--bg-elevated);
      border: 1px solid rgba(59, 130, 246, 0.3);
      font-size: 0.92rem;
    }

    .contact-methods {
      display: grid;
      gap: 14px;
      margin-top: 16px;
    }

    .contact-item {
      padding: 14px;
      border-radius: 10px;
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
    }

    .contact-item small {
      color: var(--text-muted);
      display: block;
      font-size: 0.78rem;
    }

    .contact-item strong {
      font-size: 1rem;
    }

    footer {
      border-top: 1px solid var(--border-subtle);
      padding: 28px 0;
      color: var(--text-muted);
      font-size: 0.86rem;
      text-align: center;
    }

    @media (max-width: 900px) {
      .hero-grid, .pricing-grid, .split-grid {
        grid-template-columns: 1fr;
      }
      .nav-links {
        display: none;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav-wrap">
      <a href="#" class="brand">
        <div class="brand-badge">R</div>
        <span>RAVI ADS</span>
      </a>
      <nav class="nav-links">
        <a href="#pricing">Pricing</a>
        <a href="#calculator">Cost Estimator</a>
        <a href="#contact">Contact</a>
      </nav>
      <a href="#contact" class="btn btn-primary">Book Free Audit →</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow">• Performance Marketing & Meta Ads Systems</div>
          <h1>Your ads should build a <span class="accent">revenue system</span></h1>
          <p class="hero-sub">
            We build Meta Ads systems that generate predictable, profitable growth for D2C brands, local businesses, and startups. Data-driven targeting, creative testing, and clear ROI.
          </p>
          <div class="hero-actions">
            <a href="#contact" class="btn btn-primary">Book Your Free Audit →</a>
            <a href="#pricing" class="btn btn-secondary">See Pricing Plans</a>
          </div>
          <div class="trust-row">
            <div class="avatars">
              <span>R</span>
              <span>M</span>
              <span>S</span>
            </div>
            <span>Flexible plans for Startups, Growth Brands & Agencies</span>
          </div>
        </div>

        <div class="analytics-card">
          <div class="card-top">
            <span>• Meta Ads • Trailing 90 days</span>
            <span class="pill-up">+142%</span>
          </div>
          <div class="roas-big">5.8× <small>avg ROAS</small></div>
          <svg class="chart-box" viewBox="0 0 400 120" preserveAspectRatio="none">
            <defs>
              <linearGradient id="areaGrad" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#3b82f6" stop-opacity="0.45" />
                <stop offset="100%" stop-color="#3b82f6" stop-opacity="0.0" />
              </linearGradient>
            </defs>
            <path d="M 0 105 C 70 102, 120 88, 190 70 C 260 52, 320 34, 400 12 L 400 120 L 0 120 Z" fill="url(#areaGrad)" />
            <path d="M 0 105 C 70 102, 120 88, 190 70 C 260 52, 320 34, 400 12" fill="none" stroke="#3b82f6" stroke-width="3" />
          </svg>
          <div class="card-metrics">
            <div class="metric-box">
              <small>ATTRIBUTED REVENUE</small>
              <strong>₹35Cr+</strong>
            </div>
            <div class="metric-box">
              <small>ACTIVE ACCOUNTS</small>
              <strong>27+</strong>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="pricing">
      <div class="container">
        <div class="section-head">
          <h2>Transparent Service Cost & Plans</h2>
          <p>Choose a plan that fits your business stage—whether you are launching a startup or scaling Meta ad campaigns.</p>
        </div>

        <div class="pricing-grid">
          <div class="price-card">
            <div>
              <span class="tag">Startup Special</span>
              <h3>Startup Ads + Website</h3>
              <div class="amount">₹3,000 <span>/ month</span></div>
              <p class="price-desc">Dedicated Meta Ads management for startups, plus a startup website build option.</p>
              <ul class="price-list">
                <li>Meta Ads management for startups: ₹3,000/month</li>
                <li>Startup website creation: ₹2,000 one-time</li>
                <li>Audience research & campaign setup</li>
                <li>Weekly performance tracking</li>
              </ul>
            </div>
            <a href="#contact" class="btn btn-secondary">Get Startup Plan</a>
          </div>

          <div class="price-card featured">
            <div>
              <span class="tag">Most Popular</span>
              <h3>Standard & 3-Month Plan</h3>
              <div class="amount">₹7,000 <span>1st month</span></div>
              <p class="price-desc">₹7,000 for the first month, ₹15,000/month thereafter—or save with the 3-month bundle.</p>
              <ul class="price-list">
                <li>First month: ₹7,000 • Next months: ₹15,000/mo</li>
                <li>3-Month Plan: ₹36,000 total</li>
                <li>Full funnel optimization & scaling</li>
                <li>Conversion & ROAS reporting</li>
              </ul>
            </div>
            <a href="#contact" class="btn btn-primary">Start With Standard Plan</a>
          </div>

          <div class="price-card">
            <div>
              <span class="tag">Performance Share</span>
              <h3>5% Ad Spend Model</h3>
              <div class="amount">5% <span>of ad spend</span></div>
              <p class="price-desc">Pay 5% based on the total ad budget run—aligned with your active campaign spend.</p>
              <ul class="price-list">
                <li>5% of total Meta ad spend run</li>
                <li>Ideal for variable or scaling ad budgets</li>
                <li>Campaign monitoring & bid/budget tuning</li>
                <li>Direct support via call & WhatsApp</li>
              </ul>
            </div>
            <a href="#contact" class="btn btn-secondary">Choose 5% Model</a>
          </div>
        </div>
      </div>
    </section>

    <section id="calculator">
      <div class="container">
        <div class="split-grid">
          <div class="panel">
            <h2>Quick Cost Estimator</h2>
            <p class="price-desc">Compare the 5% ad-spend model against your monthly ad spend.</p>
            <label for="adSpendInput">Monthly Ad Spend (₹)</label>
            <input id="adSpendInput" type="number" value="100000" min="0" step="5000" />

            <label for="planSelect">Select Plan Type</label>
            <select id="planSelect">
              <option value="percent5">5% of Ad Spend Run</option>
              <option value="startup">Startup Monthly (₹3,000/mo)</option>
              <option value="startupWeb">Startup Website Build (₹2,000)</option>
              <option value="firstMonth">Standard — 1st Month (₹7,000)</option>
              <option value="afterMonth">Standard — After 1st Month (₹15,000/mo)</option>
              <option value="threeMonth">3-Month Plan (₹36,000 for 3 months)</option>
            </select>

            <div class="calc-result" id="calcOutput">
              Estimated Fee: <strong>₹5,000</strong> (5% of ₹1,00,000 ad spend)
            </div>
          </div>

          <div class="panel" id="contact">
            <h2>Direct Contact & Audit Request</h2>
            <p class="price-desc">Reach out directly for Meta Ads management or a ₹2,000 startup website.</p>

            <div class="contact-methods">
              <div class="contact-item">
                <small>PHONE / WHATSAPP</small>
                <strong><a href="tel:7800078551">7800078551</a></strong>
              </div>
              <div class="contact-item">
                <small>EMAIL</small>
                <strong><a href="mailto:ry62661860@gmail.com">ry62661860@gmail.com</a></strong>
              </div>
            </div>

            <form id="inquiryForm">
              <label for="clientName">Your Name</label>
              <input id="clientName" type="text" placeholder="Enter your name" required />

              <label for="clientPhone">Your Phone / WhatsApp</label>
              <input id="clientPhone" type="text" placeholder="Enter your mobile number" required />

              <label for="clientNote">Requirement (Ads Plan / ₹2k Startup Website)</label>
              <textarea id="clientNote" rows="3" placeholder="Tell us about your business and monthly ad budget..."></textarea>

              <div style="margin-top: 14px; display: flex; gap: 10px; flex-wrap: wrap;">
                <button type="submit" class="btn btn-primary">Send via Email</button>
                <a id="waLink" href="https://wa.me/917800078551?text=Hi%20I%20want%20to%20discuss%20Meta%20Ads%20services." target="_blank" rel="noopener" class="btn btn-secondary">WhatsApp 7800078551</a>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      Ravi Ads • Call/WhatsApp: 7800078551 • Email: ry62661860@gmail.com
    </div>
  </footer>

  <script>
    const spendInput = document.getElementById("adSpendInput");
    const planSelect = document.getElementById("planSelect");
    const calcOutput = document.getElementById("calcOutput");
    const inquiryForm = document.getElementById("inquiryForm");
    const waLink = document.getElementById("waLink");

    function updateEstimate() {
      const spend = Math.max(0, Number(spendInput.value) || 0);
      const plan = planSelect.value;
      let text = "";

      if (plan === "percent5") {
        const fee = Math.round(spend * 0.05);
        text = `Estimated Fee: <strong>₹${fee.toLocaleString("en-IN")}</strong> (5% of ₹${spend.toLocaleString("en-IN")} ad spend)`;
      } else if (plan === "startup") {
        text = `Startup Plan: <strong>₹3,000 / month</strong>`;
      } else if (plan === "startupWeb") {
        text = `Startup Website Cost: <strong>₹2,000</strong>`;
      } else if (plan === "firstMonth") {
        text = `First Month Cost: <strong>₹7,000</strong> (₹15,000/month thereafter)`;
      } else if (plan === "afterMonth") {
        text = `Monthly Cost After 1st Month: <strong>₹15,000 / month</strong>`;
      } else if (plan === "threeMonth") {
        text = `3-Month Plan Total: <strong>₹36,000</strong> (₹12,000/month average)`;
      }
      calcOutput.innerHTML = text;
    }

    spendInput.addEventListener("input", updateEstimate);
    planSelect.addEventListener("change", updateEstimate);
    updateEstimate();

    inquiryForm.addEventListener("submit", function (e) {
      e.preventDefault();
      const name = document.getElementById("clientName").value.trim();
      const phone = document.getElementById("clientPhone").value.trim();
      const note = document.getElementById("clientNote").value.trim();
      const subject = encodeURIComponent("Meta Ads / Website Inquiry from " + name);
      const body = encodeURIComponent(`Name: ${name}
Phone: ${phone}
Details: ${note}`);
      window.location.href = `mailto:ry62661860@gmail.com?subject=${subject}&body=${body}`;
    });

    ["clientName", "clientPhone", "clientNote"].forEach((id) => {
      document.getElementById(id).addEventListener("input", () => {
        const name = document.getElementById("clientName").value.trim();
        const note = document.getElementById("clientNote").value.trim();
        const msg = encodeURIComponent(`Hi, I am ${name || "interested"}. ${note || "I want to discuss Meta Ads."}`);
        waLink.href = `https://wa.me/917800078551?text=${msg}`;
      });
    });
  </script>
</body>
</html>
