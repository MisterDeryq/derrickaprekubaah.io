<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Deryq — Full-Stack Mobile Developer Portfolio" />
  <title>Deryq — Mobile Developer Portfolio</title>
  <style>
    :root{
      --bg:#090b10;
      --panel:#11141b;
      --panel2:#151922;
      --text:#f5f7fb;
      --muted:#9ca5b5;
      --line:#252b38;
      --accent:#7c5cff;
      --accent2:#19d3ae;
      --max:1180px;
    }
    *{box-sizing:border-box;margin:0;padding:0}
    html{scroll-behavior:smooth}
    body{
      font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
      background:radial-gradient(circle at 85% 10%,rgba(124,92,255,.14),transparent 28%),var(--bg);
      color:var(--text);line-height:1.6;
    }
    a{color:inherit;text-decoration:none}
    .wrap{width:min(var(--max),92%);margin:auto}
    nav{
      height:72px;display:flex;align-items:center;justify-content:space-between;
      border-bottom:1px solid var(--line);
    }
    .logo{font-size:21px;font-weight:800;letter-spacing:-.04em}
    .logo span{color:var(--accent)}
    .navlinks{display:flex;gap:24px;color:var(--muted);font-size:14px}
    .navlinks a:hover{color:#fff}
    .hero{padding:78px 0 64px;display:grid;grid-template-columns:1.35fr .65fr;gap:60px;align-items:center}
    .eyebrow{
      color:var(--accent2);font-size:13px;font-weight:800;letter-spacing:.12em;
      text-transform:uppercase;margin-bottom:18px;
    }
    h1{font-size:clamp(46px,7vw,82px);line-height:.98;letter-spacing:-.065em;max-width:800px}
    h1 span{color:var(--accent)}
    .hero p{font-size:19px;color:var(--muted);max-width:680px;margin:24px 0 28px}
    .buttons{display:flex;gap:12px;flex-wrap:wrap}
    .btn{
      display:inline-flex;padding:12px 18px;border-radius:10px;border:1px solid var(--line);
      background:var(--panel);font-weight:700;font-size:14px;
    }
    .btn.primary{background:var(--accent);border-color:var(--accent)}
    .stack{display:flex;flex-wrap:wrap;gap:8px;margin-top:22px}
    .tag{padding:7px 10px;border:1px solid var(--line);border-radius:999px;color:#cbd2df;font-size:12px;background:rgba(255,255,255,.025)}
    .phone-wrap{display:flex;justify-content:center}
    .phone{
      width:245px;height:480px;border:8px solid #242a36;border-radius:38px;
      background:linear-gradient(145deg,#171b25,#0c0f15);padding:15px;
      box-shadow:0 30px 80px rgba(0,0,0,.45),0 0 70px rgba(124,92,255,.12);
      transform:rotate(3deg);
    }
    .notch{width:90px;height:22px;background:#080a0e;border-radius:20px;margin:-5px auto 25px}
    .screen-card{background:var(--panel2);border:1px solid var(--line);border-radius:18px;padding:18px;margin-bottom:12px}
    .screen-card small{color:var(--muted)}
    .screen-card strong{display:block;font-size:27px;margin-top:5px}
    .bar{height:9px;border-radius:10px;background:#252b38;margin-top:14px}
    .bar b{display:block;width:72%;height:100%;background:var(--accent);border-radius:10px}
    section{padding:68px 0;border-top:1px solid var(--line)}
    .section-title{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:28px}
    h2{font-size:34px;letter-spacing:-.04em}
    .section-title p{color:var(--muted);max-width:620px}
    .projects{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
    .project{
      background:linear-gradient(145deg,var(--panel),#0e1117);border:1px solid var(--line);
      border-radius:20px;padding:28px;position:relative;overflow:hidden;
    }
    .project:before{
      content:"";position:absolute;width:180px;height:180px;border-radius:50%;
      background:var(--accent);filter:blur(70px);opacity:.12;right:-70px;top:-70px;
    }
    .project .number{color:var(--accent2);font-size:12px;font-weight:800;letter-spacing:.12em}
    .project h3{font-size:28px;margin:8px 0 8px}
    .project p{color:var(--muted);font-size:14px}
    .features{display:flex;flex-wrap:wrap;gap:7px;margin:20px 0}
    .features span{font-size:11px;border:1px solid var(--line);padding:6px 8px;border-radius:7px;color:#c6cedb}
    .project-link{font-size:13px;font-weight:800;color:#fff}
    .columns{display:grid;grid-template-columns:1fr 1fr;gap:18px}
    .card{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:25px}
    .card h3{font-size:19px;margin-bottom:15px}
    .skill-list{display:flex;flex-wrap:wrap;gap:9px}
    .skill{padding:9px 12px;background:var(--panel2);border:1px solid var(--line);border-radius:9px;font-size:13px}
    .arch{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;align-items:center}
    .arch-box{padding:18px 12px;text-align:center;border:1px solid var(--line);background:var(--panel);border-radius:12px;font-size:13px;font-weight:700}
    .arrow{text-align:center;color:var(--accent);font-size:20px}
    .contact{
      background:linear-gradient(135deg,rgba(124,92,255,.16),rgba(25,211,174,.07));
      border:1px solid var(--line);border-radius:24px;padding:40px;
    }
    .contact h2{margin-bottom:12px}
    .contact p{color:var(--muted);max-width:700px;margin-bottom:22px}
    footer{padding:28px 0;color:var(--muted);font-size:12px;text-align:center}
    @media(max-width:850px){
      .hero{grid-template-columns:1fr;padding-top:55px}
      .phone-wrap{display:none}
      .projects,.columns{grid-template-columns:1fr}
      .arch{grid-template-columns:1fr}
      .arrow{transform:rotate(90deg)}
      .navlinks{display:none}
      .section-title{display:block}
      .section-title p{margin-top:8px}
    }
  </style>
</head>
<body>

<header class="wrap">
  <nav>
    <a class="logo" href="#">Deryq<span>.</span></a>
    <div class="navlinks">
      <a href="#projects">Projects</a>
      <a href="#skills">Skills</a>
      <a href="#architecture">Architecture</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>
</header>

<main>
  <section class="wrap hero" style="border-top:0">
    <div>
      <div class="eyebrow">Full-Stack Mobile Developer</div>
      <h1>I build <span>mobile experiences</span> that solve real problems.</h1>
      <p>
        I specialize in Flutter and Dart, building scalable cross-platform mobile
        applications and connecting them to reliable backend systems using modern APIs,
        databases and cloud technologies.
      </p>
      <div class="buttons">
        <a class="btn primary" href="#projects">View My Work</a>
        <a class="btn" href="#contact">Let's Work Together</a>
      </div>
      <div class="stack">
        <span class="tag">Flutter</span><span class="tag">Dart</span><span class="tag">C#</span>
        <span class="tag">ASP.NET Core</span><span class="tag">MSSQL</span>
        <span class="tag">PostgreSQL</span><span class="tag">Firebase</span><span class="tag">Supabase</span>
      </div>
    </div>

    <div class="phone-wrap" aria-label="Mobile app preview">
      <div class="phone">
        <div class="notch"></div>
        <div class="screen-card">
          <small>Portfolio</small>
          <strong>Mobile<br>Developer</strong>
          <div class="bar"><b></b></div>
        </div>
        <div class="screen-card">
          <small>Featured</small>
          <strong style="font-size:18px">ChoisBits</strong>
          <small>Social platform</small>
        </div>
        <div class="screen-card">
          <small>Featured</small>
          <strong style="font-size:18px">Axis Pensions</strong>
          <small>Financial services</small>
        </div>
      </div>
    </div>
  </section>

  <section id="projects">
    <div class="wrap">
      <div class="section-title">
        <h2>Featured Mobile Applications</h2>
        <p>Two production-focused applications demonstrating mobile UI, API integration, business logic and scalable application development.</p>
      </div>

      <div class="projects">
        <article class="project">
          <div class="number">01 / MOBILE APPLICATION</div>
          <h3>ChoisBits</h3>
          <p>
            A modern social media application designed around content sharing,
            user interaction and a smooth mobile-first experience.
          </p>
          <div class="features">
            <span>Flutter</span><span>Dart</span><span>REST APIs</span>
            <span>Authentication</span><span>State Management</span><span>Responsive UI</span>
          </div>
          <a class="project-link" href="https://apps.apple.com/gh/app/choisbits/id6738530090" target="_blank" rel="noopener">Link to Apple store</a>
          <a class="project-link" href="https://play.google.com/store/apps/details?id=com.choisbit.mobile&hl=en" target="_blank" rel="noopener">Link to Google Play</a>
        </article>

        <article class="project">
          <div class="number">02 / MOBILE APPLICATION</div>
          <h3>Axis Pensions</h3>
          <p>
            A professional mobile application for pension services, bringing
            account information and digital services closer to customers.
          </p>
          <a class="project-link" href="https://apps.apple.com/gh/app/axis-pension-app/id1472515642" target="_blank" rel="noopener">Link to Apple store</a>
          <a class="project-link" href="https://play.google.com/store/apps/details?id=app.axispension&hl=en" target="_blank" rel="noopener">Link to Google Play</a>
          <div class="features">
            <span>Flutter</span><span>Dart</span><span>Riverpod</span>
            <span>REST APIs</span><span>ASP.NET Core</span><span>MSSQL</span>
          </div>
          <a class="project-link" href="#contact">Discuss Project →</a>
        </article>
      </div>
    </div>
  </section>

  <section id="skills">
    <div class="wrap">
      <div class="section-title">
        <h2>Technical Expertise</h2>
        <p>From mobile interfaces to backend services and databases, I can work across the full application stack.</p>
      </div>

      <div class="columns">
        <div class="card">
          <h3>Mobile Development</h3>
          <div class="skill-list">
            <span class="skill">Flutter</span><span class="skill">Dart</span>
            <span class="skill">Android</span><span class="skill">iOS</span>
            <span class="skill">Riverpod</span><span class="skill">Responsive UI</span>
            <span class="skill">REST API Integration</span><span class="skill">Firebase</span>
          </div>
        </div>

        <div class="card">
          <h3>Backend & Data</h3>
          <div class="skill-list">
            <span class="skill">C#</span><span class="skill">ASP.NET Core</span>
            <span class="skill">Entity Framework Core</span><span class="skill">REST APIs</span>
            <span class="skill">MSSQL</span><span class="skill">PostgreSQL</span>
            <span class="skill">Supabase</span><span class="skill">Authentication</span>
          </div>
        </div>

        <div class="card">
          <h3>Engineering & DevOps</h3>
          <div class="skill-list">
            <span class="skill">Git</span><span class="skill">GitHub</span>
            <span class="skill">Azure DevOps</span><span class="skill">Docker</span>
            <span class="skill">Jira</span><span class="skill">CI/CD</span>
            <span class="skill">API Security</span><span class="skill">Application Deployment</span>
          </div>
        </div>

        <div class="card">
          <h3>What I Bring</h3>
          <p style="color:var(--muted);font-size:14px">
            I approach mobile development from an end-to-end perspective:
            understanding business requirements, designing the user experience,
            building the application, integrating APIs and databases, and preparing
            the product for real-world deployment.
          </p>
        </div>
      </div>
    </div>
  </section>

  <section id="architecture">
    <div class="wrap">
      <div class="section-title">
        <h2>How I Build</h2>
        <p>A typical architecture for applications requiring a dedicated backend and persistent data.</p>
      </div>

      <div class="arch">
        <div class="arch-box">Flutter<br><small>Mobile App</small></div>
        <div class="arrow">→</div>
        <div class="arch-box">ASP.NET Core<br><small>REST API</small></div>
        <div class="arrow">→</div>
        <div class="arch-box">Business Logic<br><small>Services</small></div>
        <div class="arrow">→</div>
        <div class="arch-box">MSSQL / PostgreSQL<br><small>Data Layer</small></div>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="wrap">
      <div class="contact">
        <h2>Let's build something great.</h2>
        <p>
          Looking for a developer to turn an idea, business process or product
          requirement into a reliable mobile application? I'm available for
          mobile development and full-stack application projects.
        </p>
        <div class="buttons">
          <!-- Replace these with your real links -->
          <a class="btn primary" href="mailto:derrickaprekubaah@gmail.com">Email Me</a>
          <a class="btn" href="https://github.com/MisterDeryq" target="_blank" rel="noopener">GitHub</a>
          <a class="btn" href="https://www.linkedin.com/in/derrick-apreku-baah-6590448b/" target="_blank" rel="noopener">LinkedIn</a>
        </div>
      </div>
    </div>
  </section>
</main>

<footer>
  © 2026 Deryq. Full-Stack Mobile Developer.
</footer>

</body>
</html>
