wew

<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Angela.math()</title>
  <style>
    :root {
      --bg-1: #230918;
      --bg-2: #3d122c;
      --card: rgba(255, 255, 255, 0.07);
      --card-border: rgba(244, 114, 182, 0.24);
      --text: #fdf2f8;
      --muted: #fbcfe8;
      --accent: #f472b6;
      --accent-2: #fbbf24;
      --formula-bg: rgba(35, 9, 24, 0.85);
      --btn-bg: #f472b6;
      --btn-text: #230918;
      --grid-line: rgba(244, 114, 182, 0.08);
    }

    [data-theme="light"] {
      --bg-1: #fce7f3;
      --bg-2: #fff1f2;
      --card: rgba(255, 255, 255, 0.9);
      --card-border: rgba(219, 39, 119, 0.16);
      --text: #4c0519;
      --muted: #831843;
      --accent: #db2777;
      --accent-2: #d97706;
      --formula-bg: #fdf2f8;
      --btn-bg: #db2777;
      --btn-text: #ffffff;
      --grid-line: rgba(219, 39, 119, 0.08);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background-color: var(--bg-1);
      background-image:
        linear-gradient(var(--grid-line) 1px, transparent 1px),
        linear-gradient(90deg, var(--grid-line) 1px, transparent 1px),
        linear-gradient(160deg, var(--bg-1), var(--bg-2));
      background-size: 32px 32px, 32px 32px, 100% 100%;
      color: var(--text);
      min-height: 100vh;
      padding-bottom: 56px;
      transition: background-color 0.3s ease, color 0.3s ease;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 18px;
      backdrop-filter: blur(12px);
      background: rgba(35, 9, 24, 0.72);
      border-bottom: 1px solid var(--card-border);
      transition: background 0.3s ease;
    }

    [data-theme="light"] header {
      background: rgba(252, 231, 243, 0.85);
    }

    .brand {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-weight: 700;
      font-size: 1.05rem;
      cursor: pointer;
    }

    .top-actions { display: flex; gap: 8px; }

    .icon-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      border: 1px solid var(--card-border);
      background: var(--card);
      color: var(--text);
      font-weight: 700;
      font-size: 1rem;
      cursor: pointer;
      display: grid;
      place-items: center;
      transition: transform 0.15s ease, background 0.2s ease;
    }

    .icon-btn:active {
      transform: scale(0.9);
    }

    .container {
      max-width: 480px;
      margin: 0 auto;
      padding: 24px 18px;
    }

    .hero { text-align: center; padding: 14px 0 24px; }

    .avatar-wrap {
      position: relative;
      width: 132px;
      height: 132px;
      margin: 0 auto 18px;
      border-radius: 50%;
      background: linear-gradient(135deg, #ec4899, #be185d);
      display: grid;
      place-items: center;
      font-size: 3.3rem;
      font-weight: 800;
      color: #fff;
      box-shadow: 0 12px 30px rgba(236, 72, 153, 0.4);
    }

    .badge {
      position: absolute;
      right: 2px;
      bottom: 6px;
      background: var(--accent-2);
      color: #230918;
      font-weight: 800;
      font-size: 0.95rem;
      padding: 4px 10px;
      border-radius: 999px;
    }

    .sub-tag {
      font-family: ui-monospace, monospace;
      font-size: 0.8rem;
      letter-spacing: 0.04em;
      color: var(--muted);
      margin-bottom: 8px;
    }

    h1 { font-size: 2.3rem; margin-bottom: 14px; }
    h1 span { color: var(--accent); }

    .bio {
      color: var(--muted);
      line-height: 1.55;
      margin-bottom: 20px;
      font-size: 0.96rem;
    }

    .formula-pill {
      display: inline-block;
      font-family: ui-monospace, monospace;
      font-size: 0.9rem;
      padding: 10px 16px;
      border-radius: 12px;
      border: 1px dashed var(--accent);
      background: var(--card);
      margin-bottom: 22px;
    }

    .primary-btn {
      display: block;
      width: 100%;
      padding: 14px 18px;
      border-radius: 999px;
      border: none;
      background: var(--btn-bg);
      color: var(--btn-text);
      font-weight: 700;
      font-size: 1rem;
      cursor: pointer;
    }

    h2 { text-align: center; font-size: 1.65rem; margin-bottom: 8px; }

    .section-sub {
      text-align: center;
      color: var(--muted);
      margin-bottom: 20px;
      font-size: 0.95rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .topic-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      margin-bottom: 18px;
    }

    .pill-btn {
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid var(--card-border);
      background: var(--card);
      color: var(--text);
      font-size: 0.88rem;
      cursor: pointer;
    }

    .pill-btn.active {
      background: var(--accent);
      color: #ffffff;
      font-weight: 700;
      border-color: transparent;
    }

    .formula-box {
      background: var(--formula-bg);
      border-left: 4px solid var(--accent);
      border-radius: 12px;
      padding: 14px;
      font-family: ui-monospace, monospace;
      margin: 12px 0;
      white-space: pre-line;
      line-height: 1.5;
      font-size: 0.92rem;
    }

    .diagram-box {
      background: var(--formula-bg);
      border-radius: 12px;
      padding: 12px;
      margin-top: 12px;
      display: flex;
      justify-content: center;
    }

    .step-actions {
      display: flex;
      gap: 10px;
      margin-top: 12px;
    }

    .btn-sm {
      padding: 8px 14px;
      border-radius: 999px;
      border: 1px solid var(--card-border);
      background: var(--btn-bg);
      color: var(--btn-text);
      font-weight: 600;
      font-size: 0.85rem;
      cursor: pointer;
    }

    .btn-sm.secondary {
      background: transparent;
      color: var(--text);
    }

    .steps-list {
      margin-top: 14px;
      padding-left: 20px;
      color: var(--muted);
      line-height: 1.55;
      font-size: 0.94rem;
    }

    .steps-list li { margin-bottom: 6px; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <header>
    <div class="brand" id="homeBrand">Angela.math()</div>
    <div class="top-actions">
      <button type="button" class="icon-btn" id="navToggleBtn" title="Go to Topics">Σ</button>
      <button type="button" class="icon-btn" id="themeBtn" title="Switch to Light Mode">☀</button>
    </div>
  </header>

  <main class="container">
    <section id="landingView" class="hero">
      <div class="avatar-wrap">
        A
        <span class="badge">π</span>
      </div>
      <div class="sub-tag">// Grade 10 · Mathematics</div>
      <h1>Hi, I'm <span>Angela.</span></h1>
      <p class="bio">
        I'm a Grade 10 student, and these are my favorite topics in Math. Pick one, and I'll show you the formula, then solve it with you step by step.
      </p>
      <div class="formula-pill">f(Angela) = curiosity + practice</div>
      <button type="button" class="primary-btn" id="startBtn">Start my math journey Σ</button>
    </section>

    <section id="topicsView" class="hidden">
      <h2>What do I want to master?</h2>
      <p class="section-sub">Choose a topic to see its formula and worked samples.</p>
      <div class="topic-pills" id="topicPills"></div>
      <div id="topicContent"></div>
    </section>
  </main>

  <script>
    (function () {
      const TOPICS = [
        {
          id: "sine",
          label: "Laws of Sines",
          term: "1ST TERM · WEEKS 1 & 4",
          formula: "a / sin(A) = b / sin(B) = c / sin(C)",
          note: "Sides a, b, c are opposite angles A, B, C. Useful for AAS, ASA, and SSA (ambiguous case).",
          diagram: `
            <svg width="240" height="130" viewBox="0 0 240 130">
              <polygon points="30,110 210,110 135,22" fill="rgba(244,114,182,0.16)" stroke="#f472b6" stroke-width="2"/>
              <text x="18" y="116" fill="#fbbf24" font-size="12" font-family="monospace">A</text>
              <text x="216" y="116" fill="#fbbf24" font-size="12" font-family="monospace">B</text>
              <text x="131" y="15" fill="#fbbf24" font-size="12" font-family="monospace">C</text>
              <text x="180" y="65" fill="#f472b6" font-size="12" font-family="monospace">a</text>
              <text x="70" y="65" fill="#f472b6" font-size="12" font-family="monospace">b</text>
              <text x="118" y="125" fill="#f472b6" font-size="12" font-family="monospace">c</text>
            </svg>`,
          samples: [
            {
              title: "SAMPLE 1",
              problem: "In △ABC, A = 40°, B = 60° and a = 10. Find side b.",
              steps: [
                "Set up the Law of Sines: 10 / sin(40°) = b / sin(60°).",
                "Solve for b: b = 10 × sin(60°) / sin(40°).",
                "Compute values: b ≈ 10 × 0.8660 / 0.6428 ≈ 13.47."
              ]
            },
            {
              title: "SAMPLE 2",
              problem: "Ambiguous case: a = 8, b = 10, A = 30°. How many triangles can be formed?",
              steps: [
                "Compute h = b · sin(A) = 10 × sin(30°) = 5.",
                "Compare a, h, and b: 5 < 8 < 10 (h < a < b).",
                "Since h < a < b, 2 triangles can be formed."
              ]
            }
          ]
        },
        {
          id: "circle",
          label: "Equation of a Circle",
          term: "2ND TERM · WEEKS 6–10",
          formula: "(x - h)² + (y - k)² = r²\nGeneral: x² + y² + Dx + Ey + F = 0",
          note: "Center is (h, k) and radius is r.",
          diagram: `
            <svg width="240" height="130" viewBox="0 0 240 130">
              <line x1="20" y1="65" x2="220" y2="65" stroke="rgba(244,114,182,0.3)" stroke-width="1"/>
              <line x1="120" y1="10" x2="120" y2="120" stroke="rgba(244,114,182,0.3)" stroke-width="1"/>
              <circle cx="135" cy="55" r="38" fill="rgba(244,114,182,0.16)" stroke="#f472b6" stroke-width="2"/>
              <circle cx="135" cy="55" r="3" fill="#fbbf24"/>
              <line x1="135" y1="55" x2="173" y2="55" stroke="#fbbf24" stroke-width="2" stroke-dasharray="3"/>
              <text x="150" y="49" fill="#fbbf24" font-size="11" font-family="monospace">r</text>
              <text x="115" y="72" fill="#f472b6" font-size="11" font-family="monospace">(h,k)</text>
            </svg>`,
          samples: [
            {
              title: "SAMPLE 1",
              problem: "A circle has center (3, -2) and radius 5. Write its equation in center-radius and general form.",
              steps: [
                "Substitute h = 3, k = -2, r = 5: (x - 3)² + (y + 2)² = 25.",
                "Expand squares: x² - 6x + 9 + y² + 4y + 4 = 25.",
                "General form: x² + y² - 6x + 4y - 12 = 0."
              ]
            },
            {
              title: "SAMPLE 2",
              problem: "The endpoints of a diameter are (-2, 1) and (6, 5). Find the equation of the circle.",
              steps: [
                "Midpoint (center): ((-2 + 6)/2, (1 + 5)/2) = (2, 3).",
                "Radius r = √((6 - 2)² + (5 - 3)²) = √(16 + 4) = √20.",
                "Equation: (x - 2)² + (y - 3)² = 20."
              ]
            }
          ]
        },
        {
          id: "interest",
          label: "Compound Interest",
          term: "3RD TERM · WEEKS 3–6",
          formula: "A = P(1 + r/n)^(nt)\nDepreciation: V = P(1 - r)^t",
          note: "P = principal, r = annual rate (decimal), n = compounds/year, t = years.",
          diagram: `
            <svg width="240" height="130" viewBox="0 0 240 130">
              <line x1="30" y1="110" x2="215" y2="110" stroke="rgba(244,114,182,0.45)" stroke-width="1.5"/>
              <line x1="30" y1="15" x2="30" y2="110" stroke="rgba(244,114,182,0.45)" stroke-width="1.5"/>
              <line x1="30" y1="95" x2="205" y2="65" stroke="#fbbf24" stroke-width="1.5" stroke-dasharray="4"/>
              <path d="M 30 95 Q 130 85 205 22" fill="none" stroke="#f472b6" stroke-width="2.5"/>
              <text x="135" y="25" fill="#f472b6" font-size="11" font-family="monospace">Compound</text>
              <text x="145" y="60" fill="#fbbf24" font-size="11" font-family="monospace">Simple</text>
            </svg>`,
          samples: [
            {
              title: "SAMPLE 1",
              problem: "Angela invests ₱10,000 at 5% compounded annually for 3 years. Find the final amount.",
              steps: [
                "Identify values: P = 10000, r = 0.05, n = 1, t = 3.",
                "Substitute: A = 10000(1 + 0.05/1)^(3).",
                "Calculate: A = 10000(1.05)³ = ₱11,576.25."
              ]
            },
            {
              title: "SAMPLE 2",
              problem: "A savings account has ₱20,000 at 6% compounded monthly for 2 years. Find the amount.",
              steps: [
                "Identify values: P = 20000, r = 0.06, n = 12, t = 2.",
                "Substitute: A = 20000(1 + 0.06/12)^(24) = 20000(1.005)²⁴.",
                "Calculate: A ≈ ₱22,543.20."
              ]
            }
          ]
        }
      ];

      let activeTopicId = TOPICS[0].id;
      let isTopicsOpen = false;
      const revealedSteps = {};

      const landingView = document.getElementById("landingView");
      const topicsView = document.getElementById("topicsView");
      const topicPills = document.getElementById("topicPills");
      const topicContent = document.getElementById("topicContent");
      const navToggleBtn = document.getElementById("navToggleBtn");
      const themeBtn = document.getElementById("themeBtn");

      function showLanding() {
        isTopicsOpen = false;
        topicsView.classList.add("hidden");
        landingView.classList.remove("hidden");
        navToggleBtn.textContent = "Σ";
        navToggleBtn.title = "Go to Topics";
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function showTopics(id) {
        if (id) activeTopicId = id;
        isTopicsOpen = true;
        landingView.classList.add("hidden");
        topicsView.classList.remove("hidden");
        navToggleBtn.textContent = "←";
        navToggleBtn.title = "Back to Home";
        renderPills();
        renderTopic();
        window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function renderPills() {
        topicPills.innerHTML = "";
        TOPICS.forEach(function (t) {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "pill-btn" + (t.id === activeTopicId ? " active" : "");
          btn.textContent = t.label;
          btn.addEventListener("click", function () {
            showTopics(t.id);
          });
          topicPills.appendChild(btn);
        });
      }

      function renderTopic() {
        const topic = TOPICS.find(function (t) { return t.id === activeTopicId; });
        topicContent.innerHTML = "";

        const formulaCard = document.createElement("div");
        formulaCard.className = "card";
        formulaCard.innerHTML =
          '<div class="sub-tag">' + topic.term + '</div>' +
          '<div class="formula-box">' + topic.formula + '</div>' +
          '<p class="bio" style="margin-bottom:0">' + topic.note + '</p>' +
          '<div class="diagram-box">' + topic.diagram + '</div>';
        topicContent.appendChild(formulaCard);

        topic.samples.forEach(function (s, idx) {
          const key = topic.id + "-" + idx;
          const count = revealedSteps[key] || 0;

          const card = document.createElement("div");
          card.className = "card";

          const tag = document.createElement("div");
          tag.className = "sub-tag";
          tag.textContent = s.title;

          const prob = document.createElement("p");
          prob.style.marginBottom = "10px";
          prob.textContent = s.problem;

          const actions = document.createElement("div");
          actions.className = "step-actions";

          const nextBtn = document.createElement("button");
          nextBtn.type = "button";
          nextBtn.className = "btn-sm";
          nextBtn.textContent = "Show next step";
          nextBtn.addEventListener("click", function () {
            revealedSteps[key] = Math.min((revealedSteps[key] || 0) + 1, s.steps.length);
            renderTopic();
          });

          const allBtn = document.createElement("button");
          allBtn.type = "button";
          allBtn.className = "btn-sm secondary";
          allBtn.textContent = "Show all";
          allBtn.addEventListener("click", function () {
            revealedSteps[key] = s.steps.length;
            renderTopic();
          });

          actions.appendChild(nextBtn);
          actions.appendChild(allBtn);

          card.appendChild(tag);
          card.appendChild(prob);
          card.appendChild(actions);

          if (count > 0) {
            const ol = document.createElement("ol");
            ol.className = "steps-list";
            s.steps.slice(0, count).forEach(function (stepText) {
              const li = document.createElement("li");
              li.textContent = stepText;
              ol.appendChild(li);
            });
            card.appendChild(ol);
          }

          topicContent.appendChild(card);
        });
      }

      document.getElementById("homeBrand").addEventListener("click", showLanding);
      document.getElementById("startBtn").addEventListener("click", function () { showTopics(); });

      // Toggle between Home (landing) and Topics using the Σ / ← button
      navToggleBtn.addEventListener("click", function () {
        if (isTopicsOpen) {
          showLanding();
        } else {
          showTopics();
        }
      });

      // Toggle Dark / Light pink mode and update Sun / Moon icon
      themeBtn.addEventListener("click", function () {
        const html = document.documentElement;
        const isDark = html.getAttribute("data-theme") === "dark";
        if (isDark) {
          html.setAttribute("data-theme", "light");
          themeBtn.textContent = "🌙";
          themeBtn.title = "Switch to Dark Mode";
        } else {
          html.setAttribute("data-theme", "dark");
          themeBtn.textContent = "☀";
          themeBtn.title = "Switch to Light Mode";
        }
      });
    })();
  </script>
</body>
</html>

