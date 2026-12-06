---
layout: academic
permalink: /
title: "Kaifeng Guo"
author_profile: true
excerpt: "PhD student in Data Science at City University of Hong Kong, working on large language models and recommender systems."
redirect_from: 
  - /about/
  - /about.html
---

<section class="academic-section" id="about-me">
  <span class="anchor-alias" id="research" aria-hidden="true"></span>
  <h1><span class="section-emoji" aria-hidden="true">☀️</span> About Me</h1>
  <p>Hi, I am <strong>Kaifeng Guo</strong>, a PhD student in Data Science at <a href="https://www.cityu.edu.hk/">City University of Hong Kong</a>, advised by <a href="https://zhaoxyai.github.io/">Prof. Xiangyu Zhao</a> in the <a href="https://aml-cityu.github.io/">Applied Machine Learning Lab</a>. I started my PhD in January 2026.</p>
  <p>Previously, I received my bachelor's degree from <a href="https://www.fzu.edu.cn/">Fuzhou University</a> in 2025. I have been an algorithm intern at <strong>Kuaishou</strong>, Beijing, since October 2025.</p>
  <p class="research-interests"><strong>Research interests:</strong> Large Language Models, Recommender Systems, and Practical Machine Learning. I am interested in building robust and efficient machine learning systems for real-world applications.</p>
  <p class="inline-links"><a href="mailto:{{ site.author.email }}"><svg class="icon" aria-hidden="true"><use href="#icon-mail"/></svg> Get in touch</a></p>
</section>

<section class="academic-section" id="news">
  <h2><span class="section-emoji" aria-hidden="true">🔥</span> News</h2>
  <ul class="news-list">
    <li><time datetime="2026-11">2026.11</time><span>🎉 Our paper <a href="https://openreview.net/forum?id=CNZYyuXUJu"><strong>From Sessions to Tokens</strong></a> is accepted to <strong>KDD 2027 Research Track</strong>! <a href="https://github.com/Applied-Machine-Learning-Lab/KDD2027-S2TPO">Code <span aria-hidden="true">↗</span></a></span></li>
    <li><time datetime="2026-05">2026.05</time><span>🎉 Our paper <a href="{{ '/publication/2026-05-16-hrpo-kdd2026/' | relative_url }}"><strong>HRPO</strong></a> is accepted to <strong>KDD 2026 Research Track</strong>! <a href="https://arxiv.org/abs/2608.00750">Paper <span aria-hidden="true">↗</span></a> <a href="https://github.com/Applied-Machine-Learning-Lab/KDD2026-HRPO">Code <span aria-hidden="true">↗</span></a></span></li>
    <li><time datetime="2026-01">2026.01</time><span>I started my PhD in Data Science at <strong>City University of Hong Kong</strong>.</span></li>
    <li><time datetime="2025-10">2025.10</time><span>I joined <strong>Kuaishou</strong> in Beijing as an algorithm intern.</span></li>
  </ul>
</section>

<section class="academic-section" id="publications">
  <div class="section-heading">
    <h2><span class="section-emoji" aria-hidden="true">📝</span> Publications</h2>
    <a href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">↗</span></a>
  </div>
  <article class="publication">
    <div class="publication__body">
      <span class="publication__venue">KDD 2026 · Research Track</span>
      <h3><a href="{{ '/publication/2026-05-16-hrpo-kdd2026/' | relative_url }}">Hierarchical Residual Policy Optimization for Generative Recommendations</a></h3>
      <p class="publication__authors"><strong>Kaifeng Guo</strong>, Yiming Yang, Jingtong Gao, Guolei Zeng, Fukang Yang, Yukang Liang, Peng Jiang, Qingpeng Cai, and Xiangyu Zhao.</p>
      <p class="publication__description">A post-training framework that turns item-level feedback into dense, token-aligned residual credits for semantic-ID generative recommenders.</p>
      <div class="publication__links">
        <a href="https://arxiv.org/abs/2608.00750">Paper</a>
        <a href="https://github.com/Applied-Machine-Learning-Lab/KDD2026-HRPO">Code</a>
        <a href="{{ '/publication/2026-05-16-hrpo-kdd2026/' | relative_url }}">Details <span aria-hidden="true">↗</span></a>
        <a href="{{ '/files/hrpo-kdd2026.bib' | relative_url }}" download>Download BibTeX</a>
        <details class="citation">
          <summary>BibTeX</summary>
          <div class="citation__body">
            <button type="button" data-copy-citation hidden>Copy citation</button>
            <span role="status" aria-live="polite"></span>
            <pre>@inproceedings{guo2026hrpo,
  title = {Hierarchical Residual Policy Optimization for Generative Recommendations},
  author = {Guo, Kaifeng and Yang, Yiming and Gao, Jingtong and Zeng, Guolei and Yang, Fukang and Liang, Yukang and Jiang, Peng and Cai, Qingpeng and Zhao, Xiangyu},
  booktitle = {KDD 2026 Research Track},
  year = {2026}
}</pre>
          </div>
        </details>
      </div>
    </div>
  </article>
</section>

<section class="academic-section" id="deployments">
  <h2><span class="section-emoji" aria-hidden="true">🚀</span> Production Deployments</h2>
  <div class="history-list">
    <article class="publication">
      <div class="history-entry__header">
        <h3><a href="{{ '/publication/2026-05-16-hrpo-kdd2026/' | relative_url }}">HRPO</a></h3>
        <span class="history-entry__date">Kuaishou</span>
      </div>
      <div class="history-entry__header publication__description">
        <strong>In-app advertising</strong>
        <time class="history-entry__date" datetime="2026-05">May 2026</time>
      </div>
      <p class="publication__description">HRPO was fully deployed across multiple in-app advertising scenarios. The deployment averaged <strong>over 5 million ad impressions per day</strong>.</p>
      <div class="history-entry__header publication__description">
        <strong>E-commerce</strong>
        <time class="history-entry__date" datetime="2026-10">October 2026</time>
      </div>
      <p class="publication__description">HRPO was fully deployed in Kuaishou’s e-commerce recommendation system. The deployment averaged <strong>over 35 million page impressions</strong>, <strong>over 400,000 paid orders</strong>, and <strong>over RMB 15 million in GMV</strong> per day.</p>
    </article>
    <article class="publication">
      <div class="history-entry__header">
        <h3><a href="https://openreview.net/forum?id=CNZYyuXUJu">S2T-PO</a></h3>
        <span class="history-entry__date">Kuaishou · <time datetime="2026-09">September 2026</time></span>
      </div>
      <p class="publication__description">S2T-PO was fully deployed across multiple advertising scenarios. The deployment served <strong>over 300 million ad retrieval requests per day</strong> on ad inventory with <strong>daily ad spend exceeding RMB 10 million</strong>.</p>
    </article>
    <article class="publication">
      <div class="history-entry__header">
        <h3>RGB</h3>
        <span class="history-entry__date">Kuaishou · <time datetime="2026-08">August 2026</time></span>
      </div>
      <p class="publication__description">RGB was fully deployed for automated bidding in one segment of Kuaishou’s local-services advertising business. The deployment recorded <strong>over 4 billion ad impressions</strong> and <strong>more than RMB 70 million in ad spend</strong> in the three weeks following rollout.</p>
    </article>
  </div>
</section>

<section class="academic-section" id="education">
  <h2><span class="section-emoji" aria-hidden="true">🎓</span> Education</h2>
  <div class="history-list">
    <article class="history-entry">
      <div class="history-entry__mark" aria-hidden="true"><img src="{{ '/images/cityu-logo.svg' | relative_url }}" alt="" width="262" height="147" loading="lazy" decoding="async"></div>
      <div>
        <div class="history-entry__header"><h3><a href="https://www.cityu.edu.hk/">City University of Hong Kong</a></h3><span class="history-entry__date">Jan 2026 – Present</span></div>
        <p>PhD in Data Science</p>
        <p class="history-entry__detail">Advisor: <a href="https://zhaoxyai.github.io/">Prof. Xiangyu Zhao</a> · <a href="https://aml-cityu.github.io/">Applied Machine Learning Lab</a></p>
      </div>
    </article>
    <article class="history-entry">
      <div class="history-entry__mark" aria-hidden="true"><img src="{{ '/images/fuzhou-logo.png' | relative_url }}" alt="" width="316" height="316" loading="lazy" decoding="async"></div>
      <div>
        <div class="history-entry__header"><h3><a href="https://www.fzu.edu.cn/">Fuzhou University</a></h3><span class="history-entry__date">Sep 2021 – Jun 2025</span></div>
        <p>Bachelor's degree</p>
      </div>
    </article>
  </div>
</section>

<section class="academic-section" id="experience">
  <h2><span class="section-emoji" aria-hidden="true">💻</span> Experience</h2>
  <article class="history-entry">
    <div class="history-entry__mark" aria-hidden="true"><img src="{{ '/images/kuaishou-logo.png' | relative_url }}" alt="" width="1024" height="1024" loading="lazy" decoding="async" title="Logo source: kuaishou.com"></div>
    <div>
      <div class="history-entry__header"><h3>Kuaishou</h3><span class="history-entry__date">Oct 2025 – Present</span></div>
      <p>Algorithm Intern · Beijing, China</p>
    </div>
  </article>
</section>

<section class="academic-section" id="contact">
  <h2><span class="section-emoji" aria-hidden="true">✉️</span> Contact</h2>
  <p>The best way to reach me is by email at <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>.</p>
  <p class="inline-links"><a href="https://github.com/{{ site.author.github }}">GitHub <span aria-hidden="true">↗</span></a><a href="{{ site.author.googlescholar }}">Google Scholar <span aria-hidden="true">↗</span></a><a href="{{ site.author.orcid }}">ORCID <span aria-hidden="true">↗</span></a><a href="https://www.kaggle.com/{{ site.author.kaggle }}">Kaggle <span aria-hidden="true">↗</span></a></p>
</section>
