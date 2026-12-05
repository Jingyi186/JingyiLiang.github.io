---
layout: page
---

# About Me

<img src="./images/e806d7b1bdd6bafac66c1a5e143447b8.jpg" class="floatpic">

Here is **Jingyi Liang**.<br>

I hold a **MASTER of Science in Statistics** from the **University of Sydney** and a **Master of Management (Finance)** from the **University of Melbourne**. My academic journey has been shaped by a broad interdisciplinary curiosity, spanning **mathematics, statistics, computer science, physics, economics, finance, psychology, and philosophy**.

Professionally, I have gained experience in **business operations, financial research, and data-driven process optimisation**. My work has involved improving operational efficiency, structuring complex datasets, and applying analytical approaches to real-world business challenges.

Beyond my professional experience, I have a strong interest in **financial markets, quantitative reasoning, and systems thinking**. I enjoy exploring market structures, price behaviour, and technical analysis to better understand uncertainty, risk, and decision-making. More recently, I have also been exploring **AI-assisted coding, automation, and digital design**, experimenting with emerging tools to bring my ideas to life.

Broadly, my interests lie at the intersection of **quantitative reasoning, technology, and the humanities**. I value both analytical rigour and creative expression, and am particularly interested in how interdisciplinary perspectives can help us understand complex problems and develop practical solutions.


## Work Experience
.jl-experience .jl-exp-item {
  display: grid !important;
  grid-template-columns: 112px 44px minmax(0, 1fr) !important;
  column-gap: 16px !important;
  align-items: stretch !important;
}

.jl-experience .jl-exp-date {
  grid-column: 1 !important;
  grid-row: 1 !important;
  text-align: right !important;
}

.jl-experience .jl-exp-track {
  grid-column: 2 !important;
  grid-row: 1 !important;
  display: flex !important;
  position: relative !important;
  justify-content: center !important;
}

.jl-experience .jl-exp-card {
  grid-column: 3 !important;
  grid-row: 1 !important;
  margin: 0 !important;
}

@media (max-width: 600px) {
  .jl-experience .jl-exp-item {
    grid-template-columns: 28px minmax(0, 1fr) !important;
  }

  .jl-experience .jl-exp-date {
    grid-column: 2 !important;
    grid-row: 1 !important;
    text-align: left !important;
  }

  .jl-experience .jl-exp-track {
    grid-column: 1 !important;
    grid-row: 1 / span 2 !important;
  }

  .jl-experience .jl-exp-card {
    grid-column: 2 !important;
    grid-row: 2 !important;
  }
}
<style>
.jl-experience { --navy:#123a72; --red:#9d1733; margin:24px 0 32px; container-type:inline-size; }
.jl-exp-item { --accent:var(--navy); --halo:#e9eef5; --panel:#f8f9fc; --edge:#dfe5ee; display:grid; grid-template-columns:112px 44px minmax(0,1fr); gap:0 16px; position:relative; padding-bottom:26px; }
.jl-exp-item:last-child { --accent:var(--red); --halo:#f6e9ed; --panel:#fdf9fa; --edge:#eadde1; padding-bottom:0; }
.jl-exp-date { text-align:right; padding-top:8px; }
.jl-exp-year { display:block; font: 400 27px/1.15 Georgia,serif; color:var(--accent); }
.jl-exp-month { display:block; margin-top:7px; font-size:10px; letter-spacing:.7px; color:#737b86; text-transform:uppercase; }
.jl-exp-track { position:relative; display:flex; justify-content:center; }
.jl-exp-item:not(:last-child) .jl-exp-track::before { content:""; position:absolute; width:2px; left:50%; transform:translateX(-50%); top:23px; bottom:-49px; background:linear-gradient(180deg,#123a72,#9d1733); }
.jl-exp-node { box-sizing:border-box; position:relative; z-index:1; width:22px; height:22px; margin-top:12px; border:1.5px solid var(--accent); border-radius:50%; background:white; box-shadow:0 0 0 5px var(--halo); transition:transform .2s ease; }
.jl-exp-node::after { content:""; position:absolute; inset:5px; background:var(--accent); border-radius:50%; }
.jl-exp-card { position:relative; min-width:0; padding:20px 22px; border:1px solid var(--edge); border-radius:12px; background:var(--panel); transition:box-shadow .25s ease, transform .25s ease; }
.jl-exp-card::before { content:""; position:absolute; left:-39px; top:22px; width:38px; height:1px; background:var(--accent); opacity:.4; }
.jl-exp-item:hover .jl-exp-node { transform:scale(1.12); }
.jl-exp-card:hover { transform:translateY(-2px); box-shadow:0 8px 24px rgba(18,58,114,.08); }
.jl-exp-company { font:600 23px/1.3 Georgia,serif; color:var(--navy); margin:0 0 5px; }
.jl-exp-role { font-size:15px; font-weight:600; color:#414b5b; }
.jl-exp-location { font-size:12px; color:#737b86; margin-top:4px; }
.jl-exp-metrics { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:12px; border-top:1px solid var(--edge); padding:14px 0 0; margin:16px 0 0; }
.jl-exp-metrics--single { grid-template-columns:1fr; }
.jl-exp-metric strong { display:block; font:600 26px/1.2 Georgia,serif; color:var(--accent); }
.jl-exp-metric span { display:block; font-size:11px; line-height:1.45; color:#65758b; margin-top:4px; }
@container (max-width:600px) {
  .jl-exp-item { grid-template-columns:28px minmax(0,1fr); gap:10px 14px; }
  .jl-exp-date { grid-column:2; text-align:left; padding-top:0; }
  .jl-exp-year { font-size:24px; }
  .jl-exp-month { margin-top:3px; }
  .jl-exp-track { grid-column:1; grid-row:1 / span 2; }
  .jl-exp-card { grid-column:2; padding:16px; }
  .jl-exp-card::before { display:none; }
  .jl-exp-company { font-size:20px; }
  .jl-exp-metrics { gap:8px; }
  .jl-exp-metric strong { font-size:21px; }
}
@container (max-width:360px) { .jl-exp-metrics { grid-template-columns:1fr; } }
@media (prefers-reduced-motion:reduce) { .jl-exp-card,.jl-exp-node { transition:none; transform:none!important; } }
</style>

<div class="jl-experience">
  <article class="jl-exp-item">
    <div class="jl-exp-date">
      <span class="jl-exp-year">2024–25</span>
      <span class="jl-exp-month">Jul. 2024 – Aug. 2025</span>
    </div>
    <div class="jl-exp-track" aria-hidden="true"><span class="jl-exp-node"></span></div>
    <div class="jl-exp-card">
      <div class="jl-exp-company">GMID Australia Pty Ltd</div>
      <div class="jl-exp-role">Business Operations Assistant</div>
      <div class="jl-exp-location">Melbourne, Australia</div>
      <div class="jl-exp-metrics">
        <div class="jl-exp-metric"><strong>80%</strong><span>Invoice time reduction</span></div>
        <div class="jl-exp-metric"><strong>70%</strong><span>SKU turnaround reduction</span></div>
        <div class="jl-exp-metric"><strong>3,000+</strong><span>Product records</span></div>
      </div>
    </div>
  </article>
  <article class="jl-exp-item">
    <div class="jl-exp-date">
      <span class="jl-exp-year">2022</span>
      <span class="jl-exp-month">Jan. – Apr. 2022</span>
    </div>
    <div class="jl-exp-track" aria-hidden="true"><span class="jl-exp-node"></span></div>
    <div class="jl-exp-card">
      <div class="jl-exp-company">Industrial Securities</div>
      <div class="jl-exp-role">Investment Banking Intern</div>
      <div class="jl-exp-location">Shanghai, China</div>
      <div class="jl-exp-metrics jl-exp-metrics--single">
        <div class="jl-exp-metric"><strong>30%</strong><span>Improvement in reporting accuracy</span></div>
      </div>
    </div>
  </article>
</div>

If you are interested in any aspect of me, I am always open to discussions and collaborations. Feel free to reach out to me at - siming_deng_stat [at] 163.com

**<font color="#990000">Seeking Software Engineer and Machine Learning roles — AI Infrastructure, Applied AI / Agents, and ML Systems. Feel free to reach out!</font>**

---

## Publications

<div class="publications-grid">

  <div class="publication-card">
    <div class="publication-thumb">
      <img src="/images/papers/paper1.svg" alt="Innovative covariance-based framework">
      <a href="https://www.tandfonline.com/doi/abs/10.1080/03610918.2026.2635000" class="publication-overlay" target="_blank" rel="noopener">
        <span>View Paper</span>
      </a>
    </div>
    <div class="publication-info">
      <div class="publication-title">
        <a href="https://www.tandfonline.com/doi/abs/10.1080/03610918.2026.2635000" target="_blank" rel="noopener">Innovative covariance-based framework: symmetry assessment and exponentiality testing under multiplicative distortion measurement Errors</a>
      </div>
      <div class="publication-authors"><strong class="author-highlight">Siming Deng</strong>, Jun Zhang, Jiongtao Zhong</div>
      <div class="publication-conference"><span class="pub-venue">Communications in Statistics - Simulation and Computation, 2026</span> <a href="https://www.tandfonline.com/doi/abs/10.1080/03610918.2026.2635000" target="_blank">[paper]</a></div>
      <div class="publication-details">SCI, first author</div>
    </div>
  </div>

  <div class="publication-card">
    <div class="publication-thumb">
      <img src="/images/papers/paper2.svg" alt="A New Logarithmic Multiplicative Distortion">
      <a href="https://onlinelibrary.wiley.com/doi/10.1002/sam.11708" class="publication-overlay" target="_blank" rel="noopener">
        <span>View Paper</span>
      </a>
    </div>
    <div class="publication-info">
      <div class="publication-title">
        <a href="https://onlinelibrary.wiley.com/doi/10.1002/sam.11708" target="_blank" rel="noopener">A New Logarithmic Multiplicative Distortion for Correlation Analysis</a>
      </div>
      <div class="publication-authors"><strong class="author-highlight">Siming Deng</strong>, Jun Zhang</div>
      <div class="publication-conference"><span class="pub-venue">Statistical Analysis and Data Mining, 2024</span> <a href="https://onlinelibrary.wiley.com/doi/10.1002/sam.11708" target="_blank">[paper]</a></div>
      <div class="publication-details">SCI, JCR: Q1, first author, Top Cited Article - WILEY 2025</div>
    </div>
  </div>

  <div class="publication-card">
    <div class="publication-thumb">
      <img src="/images/papers/paper3.svg" alt="A Revisit to Pearson Correlation Coefficient">
      <a href="https://www.tandfonline.com/doi/full/10.1080/03610918.2024.2333352" class="publication-overlay" target="_blank" rel="noopener">
        <span>View Paper</span>
      </a>
    </div>
    <div class="publication-info">
      <div class="publication-title">
        <a href="https://www.tandfonline.com/doi/full/10.1080/03610918.2024.2333352" target="_blank" rel="noopener">A Revisit to Pearson Correlation Coefficient under Multiplicative Distortions</a>
      </div>
      <div class="publication-authors"><strong class="author-highlight">Siming Deng</strong>, Jun Zhang, Yingcong Huang, Jiongtao Zhong & Xiaozhen Yang</div>
      <div class="publication-conference"><span class="pub-venue">Communications in Statistics - Simulation and Computation, 2024</span> <a href="https://www.tandfonline.com/doi/full/10.1080/03610918.2024.2333352" target="_blank">[paper]</a></div>
      <div class="publication-details">SCI, first author, Highly Cited Paper - Web of Science</div>
    </div>
  </div>

  <div class="publication-card">
    <div class="publication-thumb">
      <img src="/images/papers/paper4.svg" alt="Covariance Ratio under Multiplicative Distortion">
      <a href="https://www.tandfonline.com/doi/full/10.1080/03610926.2023.2295240" class="publication-overlay" target="_blank" rel="noopener">
        <span>View Paper</span>
      </a>
    </div>
    <div class="publication-info">
      <div class="publication-title">
        <a href="https://www.tandfonline.com/doi/full/10.1080/03610926.2023.2295240" target="_blank" rel="noopener">Covariance Ratio under Multiplicative Distortion Measurement Errors</a>
      </div>
      <div class="publication-authors">Jiongtao Zhong, <strong class="author-highlight">Siming Deng</strong>, Jun Zhang & Zhenghui Feng</div>
      <div class="publication-conference"><span class="pub-venue">Communications in Statistics - Theory and Methods, 2023</span> <a href="https://www.tandfonline.com/doi/full/10.1080/03610926.2023.2295240" target="_blank">[paper]</a></div>
      <div class="publication-details">SCI, 2nd-author</div>
    </div>
  </div>

  <div class="publication-card">
    <div class="publication-thumb">
      <img src="/images/papers/paper5.svg" alt="Estimation of Correlation Coefficient">
      <a href="https://www.tandfonline.com/doi/full/10.1080/03610926.2023.2288794" class="publication-overlay" target="_blank" rel="noopener">
        <span>View Paper</span>
      </a>
    </div>
    <div class="publication-info">
      <div class="publication-title">
        <a href="https://www.tandfonline.com/doi/full/10.1080/03610926.2023.2288794" target="_blank" rel="noopener">Estimation of Correlation Coefficient with Monotone Transformation and Multiplicative Distortions</a>
      </div>
      <div class="publication-authors">Jun Zhang, Xuan Yu, <strong class="author-highlight">Siming Deng</strong>, Jiongtao Zhong, Yisheng Zhou & Bingqing Lin</div>
      <div class="publication-conference"><span class="pub-venue">Communications in Statistics - Theory and Methods, 2023</span> <a href="https://www.tandfonline.com/doi/full/10.1080/03610926.2023.2288794" target="_blank">[paper]</a></div>
      <div class="publication-details">SCI, 3rd-author</div>
    </div>
  </div>

</div>

<script>
(function() {
  if ('IntersectionObserver' in window) {
    var observer = new IntersectionObserver(function(entries) {
      entries.forEach(function(entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate-in');
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.08, rootMargin: '0px 0px -40px 0px' });
    document.querySelectorAll('.publication-card').forEach(function(card) {
      observer.observe(card);
    });
  } else {
    document.querySelectorAll('.publication-card').forEach(function(card) {
      card.classList.add('animate-in');
    });
  }
})();
</script>

---

## Research Interests

- ML Systems & AI Infrastructure
- Efficient & On-Device Inference (Apple MLX, [SGLang](https://github.com/sgl-project/sglang)<a class="sgl-badge" href="https://github.com/sgl-project/sglang" target="_blank" rel="noopener noreferrer" aria-label="SGLang on GitHub (opens in a new tab)" title="SGLang on GitHub"><img src="/images/sglang-mark.svg" alt="SGLang logo" width="22" height="25" loading="lazy"></a>)
- Agentic AI (multi-agent orchestration & tool use)
- Machine Learning
- Nonparametric Statistics

I currently work at the intersection of **AI infrastructure and applied ML**, building agent runtimes and optimizing LLM inference.

Previously, my research centered on **nonparametric statistics** and **measurement-error modeling**, unobservable-variable estimation under multiplicative distortion frameworks, where I developed calibration methods and simulation studies to improve correlation-coefficient estimation in complex industrial settings, resulting in five SCI publications.
<img src="/images/sunset.jpg">

---

## News and Updates

<div class="news-grid">
  <div class="news-card news-card--milestone news-card--feature">
    <div class="news-meta">
      <span class="news-date">September 2026</span>
      <span class="news-tag news-tag--milestone">Milestone</span>
    </div>
    <p>Apple unveils <strong>iPhone 18 Pro</strong> &amp; <strong>iPhone Duo</strong>. Proud to have contributed to the agentic hardware-testing tooling behind the launch.</p>

    <div class="milestone-gallery">
      <figure class="mtile">
        <img src="/images/milestones/apple-iphone18.jpg" alt="Siming Deng with the iPhone 18 lineup on display at Apple" loading="lazy">
      </figure>

      <!-- iPhone 18 Pro cover: a baked snapshot of apple.com's Open Graph card, links to Apple -->
      <a class="mtile mtile--link mtile--contain" href="https://www.apple.com/iphone-18-pro/" target="_blank" rel="noopener noreferrer" aria-label="iPhone 18 Pro and iPhone 18 Pro Max on apple.com (opens in a new tab)">
        <img src="/images/milestones/iphone-18-pro-cover.png" alt="iPhone 18 Pro and iPhone 18 Pro Max" loading="lazy">
        <span class="mtile__ext" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7"/><path d="M8 7h9v9"/></svg>
        </span>
        <span class="mtile__cap">
          <span class="mtile__cap-title">iPhone 17 Pro</span>
          <span class="mtile__cap-domain">apple.com</span>
        </span>
      </a>

      <!-- iPhone Duo cover: a baked snapshot of apple.com's Open Graph card, links to Apple -->
      <a class="mtile mtile--link" href="https://www.apple.com/iphone-duo/" target="_blank" rel="noopener noreferrer" aria-label="iPhone Duo on apple.com (opens in a new tab)">
        <img src="/images/milestones/iphone-duo-cover.png" alt="iPhone Duo" loading="lazy">
        <span class="mtile__ext" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 17 17 7"/><path d="M8 7h9v9"/></svg>
        </span>
        <span class="mtile__cap">
          <span class="mtile__cap-title">iPhone Duo</span>
          <span class="mtile__cap-domain">apple.com</span>
        </span>
      </a>
    </div>
  </div>

  <div class="news-card news-card--publication">
    <div class="news-meta">
      <span class="news-date">February 2026</span>
      <span class="news-tag news-tag--publication">Publication</span>
    </div>
    <p>First-Author Paper: <a href="https://www.tandfonline.com/doi/abs/10.1080/03610918.2026.2635000"><strong>Innovative covariance-based framework: symmetry assessment and exponentiality testing under multiplicative distortion measurement Errors</strong></a> Now Officially Published in <a href="https://www.tandfonline.com/journals/lssp20">Communications in Statistics - Simulation and Computation</a></p>
  </div>

  <div class="news-card news-card--milestone">
    <div class="news-meta">
      <span class="news-date">Jan 2026</span>
      <span class="news-tag news-tag--milestone">Milestone</span>
    </div>
    <p>Excited to have received an offer from Apple!</p>
  </div>

  <div class="news-card news-card--milestone">
    <div class="news-meta">
      <span class="news-date">March 2025</span>
      <span class="news-tag news-tag--milestone">Milestone</span>
    </div>
    <p>Thrilled to have received an offer from UPenn Engineering!</p>
  </div>

  <div class="news-card news-card--publication">
    <div class="news-meta">
      <span class="news-date">August 2024</span>
      <span class="news-tag news-tag--publication">Publication</span>
    </div>
    <p>First-Author Paper: <a href="https://onlinelibrary.wiley.com/doi/10.1002/sam.11708"><strong>A New Logarithmic Multiplicative Distortion for Correlation Analysis</strong></a> Now Officially Published in <a href="https://onlinelibrary.wiley.com/journal/19321872">Statistical Analysis and Data Mining</a> (JCR Q1)</p>
  </div>
</div>

<script>
(function() {
  if ('IntersectionObserver' in window) {
    var observer = new IntersectionObserver(function(entries) {
      entries.forEach(function(entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate-in');
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.08, rootMargin: '0px 0px -60px 0px' });
    document.querySelectorAll('.news-card').forEach(function(card) {
      observer.observe(card);
    });
  } else {
    document.querySelectorAll('.news-card').forEach(function(card) {
      card.classList.add('animate-in');
    });
  }
})();
</script>
