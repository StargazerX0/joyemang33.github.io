---
layout: about
title: About
display_name: Qiuyang Mang
native_name: 忙秋阳
permalink: /
subtitle: 

profile:
  align: right
  image: profile7.jpg
  second_image: cat.jpg
  second_image_caption: My cute cat &mdash; Peppa
  image_circular: false # crops the image to make it circular
  address: >
    <span class="profile-email">email: qmang AT berkeley.edu</span>


news: false  # includes a list of news items
# latest_posts: false  # includes a list of the newest posts
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

<style>
/* Ensure body text uses Source Serif 4 */
.post article p,
.post article li,
.post article div {
  font-family: 'Source Serif 4', Georgia, serif !important;
}

/* Keep content on the left side, never wrap under the right-aligned profile */
.post article .clearfix {
  max-width: calc(100% - 340px); /* Adjust based on your profile width */
  clear: none !important;
}

.profile .native-name {
  margin-top: 0.9rem;
  text-align: center;
  color: var(--global-text-color);
}

.profile .native-name-zh {
  margin-left: 0.15rem;
  color: var(--global-text-color);
  font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif;
  font-weight: 500;
}

.profile .social {
  display: flex;
  flex-wrap: nowrap;
  justify-content: center;
  align-items: center;
  gap: 0.45rem;
  margin-top: 1.5rem;
  font-size: 2.3rem;
}

/* Every icon in a box of the same height, centered, so glyphs and the image line up */
.profile .social a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 1em;
  line-height: 1;
}

.profile .social a i {
  display: block;
  line-height: 1;
}

.profile .social a img {
  display: block !important;
}

/* Intro text and navbar at the sizes Jiawei Liu's page uses (18px text, 17px nav) */
.post article .clearfix > p,
.post article .clearfix > ul > li {
  font-size: 1.125rem;
}

.profile-flip-front .address {
  margin-top: 0.9rem;
}

.profile-flip-card {
  perspective: 1000px;
  cursor: pointer;
  outline: none;
}

.profile-flip-card:focus-visible {
  outline: 2px solid var(--global-theme-color);
  outline-offset: 4px;
  border-radius: 4px;
}

.profile-flip-card-inner {
  display: grid;
  transform-style: preserve-3d;
  transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
}

.profile-flip-face {
  grid-area: 1 / 1;
  min-width: 0;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}

.profile-flip-face figure {
  margin: 0;
}

.profile-flip-back {
  display: flex;
  flex-direction: column;
  justify-content: center;
  transform: rotateY(180deg);
}

.profile-flip-back .caption {
  margin-bottom: 0;
}

.profile-flip-card.is-flipped .profile-flip-card-inner {
  transform: rotateY(180deg);
}

@media (hover: hover) and (pointer: fine) {
  .profile-flip-card:hover .profile-flip-card-inner {
    transform: rotateY(180deg);
  }
}

@media (prefers-reduced-motion: reduce) {
  .profile-flip-card-inner {
    transition: none;
  }
}

.mentee-section {
  margin: 0.85rem 0 1.35rem;
  text-align: left;
  line-height: 1.5;
}

.mentee-entry {
  white-space: nowrap;
}

@media (max-width: 768px) {
  .post-title {
    font-size: 1.5rem;
  }

  .post article .clearfix {
    max-width: 100%;
    clear: both !important;
  }
  
  /* Force profile images to stack above content on mobile */
  .profile {
    float: none !important;
    margin: 0 auto 2rem auto !important;
    text-align: center !important;
  }
  
  .profile img {
    margin: 0 auto !important;
  }
  
  /* Ensure content starts below images on mobile */
  .post article {
    clear: both;
  }
}

/* Paper link styling */
.paper-link {
  display: inline-block;
  padding: 0.15rem 0.5rem;
  margin-left: 0.3rem;
  background: rgba(138, 43, 226, 0.08);
  color: var(--global-theme-color) !important;
  text-decoration: none !important;
  border: 1px solid rgba(138, 43, 226, 0.25);
  border-radius: 3px;
  font-size: 0.75rem;
  font-weight: 500;
  transition: all 0.3s ease;
  vertical-align: middle;
}

.paper-link:hover {
  background: rgba(138, 43, 226, 0.15);
  border-color: rgba(138, 43, 226, 0.4);
  transform: translateY(-1px);
}

/* Reduce list indentation */
.post article ul {
  padding-left: 1.2rem;
}

.post article li {
  margin-bottom: 0.5rem;
}

/* Ensure bold text works in lists */
.post article li strong,
.post article li b {
  font-weight: 600 !important;
}

.about-featured-publications {
  clear: both;
  margin-top: 2.5rem;
  scroll-margin-top: 4.5rem;
}

.featured-publications-heading {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.25rem 1.2rem;
  margin-bottom: 1.05rem;
}

.about-featured-publications .featured-publications-heading h3 {
  font-size: 1.3rem;
  margin: 0;
}

.about-featured-publications a.featured-scholar-link {
  margin-left: auto;
  color: var(--global-theme-color);
  font-size: 0.95rem;
  text-decoration: none;
  white-space: nowrap;
}

.about-featured-publications a.featured-scholar-link:hover {
  text-decoration: underline;
}

.about-featured-publications a.featured-award-link {
  display: inline-block;
  margin-left: 0.35rem;
  color: #c0266d;
  text-decoration: none;
  white-space: nowrap;
}

.about-featured-publications a.featured-award-link:hover {
  text-decoration: underline;
}

.featured-paper-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 1.1rem;
  color: var(--global-text-color-light);
  margin: 0;
}

.mentee-first-author {
  border-bottom: 1px dashed currentColor;
  padding-bottom: 1px;
}

.featured-paper-list {
  display: grid;
  gap: 1.35rem;
}

.featured-paper {
  display: grid;
  grid-template-columns: minmax(130px, 190px) minmax(0, 1fr);
  gap: 1.5rem;
  align-items: start;
  padding: 0.35rem 0;
}

.featured-paper-visual {
  display: block;
  line-height: 0;
}

.featured-paper-visual img {
  width: 100%;
  aspect-ratio: 2 / 1;
  object-fit: contain;
  background: #fff;
  display: block;
  border-radius: 4px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.11);
}

.featured-paper h4 {
  font-size: 1.2rem;
  line-height: 1.3;
  margin: 0 0 0.25rem;
  font-weight: 600;
}

.featured-paper h4 a {
  color: var(--global-text-color);
  text-decoration: none;
}

.featured-paper h4 a:hover {
  text-decoration: underline;
}

.featured-paper-meta {
  color: #003262;
  font-weight: 600;
  margin: 0 0 0.35rem;
}

.featured-paper-authors {
  color: var(--global-text-color);
  line-height: 1.45;
  margin: 0 0 0.25rem;
}

.featured-paper-authors strong {
  font-weight: 600;
}

.featured-paper-authors .more-authors {
  color: var(--global-theme-color);
  cursor: pointer;
  white-space: normal;
  overflow-wrap: anywhere;
}

.featured-paper-authors .more-authors:hover {
  color: var(--global-hover-color);
  text-decoration: underline;
}

.featured-paper-desc {
  line-height: 1.55;
  margin: 0.25rem 0 0.45rem;
}

.featured-paper-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem 0.65rem;
  font-weight: 600;
}

.featured-paper-links a {
  color: var(--global-text-color-light);
  text-decoration: underline;
}

.featured-paper-links .gh-stars {
  display: inline-block;
  margin-left: 0.2rem;
  font-size: 0.85em;
  text-decoration: none;
}

.featured-paper-links a:hover {
  color: var(--global-text-color);
}

@media (min-width: 769px) {
  .about-featured-publications {
    width: calc(100% + 340px);
    max-width: none;
  }

  .featured-paper-visual {
    transform: translateX(-0.35rem);
  }

  .featured-paper {
    grid-template-columns: minmax(260px, 300px) minmax(0, 1fr);
    gap: 3.25rem;
    padding: 1rem 0;
  }
}

@media (max-width: 768px) {
  .featured-paper {
    grid-template-columns: 1fr;
    gap: 0.75rem;
  }

  .featured-paper-meta span,
  .about-featured-publications a.featured-award-link {
    white-space: normal !important;
  }
}

.post article a {
  text-decoration: underline;
  text-decoration-color: #722F37;
}
</style>


Hi, I’m a CS PhD candidate in the [Sky Computing Lab](https://sky.cs.berkeley.edu/) at UC Berkeley, advised by [Prof. Alvin Cheung](https://people.eecs.berkeley.edu/~akcheung/). I also work closely with [Prof. Joseph E. Gonzalez](https://people.eecs.berkeley.edu/~jegonzal/) on LLM post-training.

I’m particularly interested in scaling **recursive self-improvement (RSI)** across three dimensions: *data*, *post-training algorithms*, and *test-time compute*. I lead [FrontierCS](https://frontier-cs.org/), where we build RSI environments for agents at scale from research papers and algorithmic competitions. I also develop [async](https://sky-posttrain.github.io/score-centering-async-rl/) and [critic-based](https://easyppo.github.io/) RL recipes for LLMs. I believe scaling critics is a better use of post-training compute on future workloads with expensive rollouts and high staleness.

During my undergraduate years at CUHK-Shenzhen and NUS, I worked with [Prof. Pinjia He](https://pinjiahe.github.io/) and [Prof. Manuel Rigger](https://www.manuelrigger.at/). My research during this time and the first year of my PhD spanned programming language & software engineering, databases, theoretical computer science, and machine learning systems.

I was a World Finalist at the 46th International Collegiate Programming Contest (ICPC) 🎈. I’ve also served as a jury member and [problem setter](https://qoj.ac/user/profile/Joyemang) for ICPC contests.

<p class="mentee-section"><strong>Mentees:</strong> <span class="mentee-entry"><a href="https://runyuanhe.github.io/" target="_blank">Runyuan He</a></span>, <span class="mentee-entry"><a href="https://kaiyuanliu04.github.io/" target="_blank">Kaiyuan Liu</a></span>, <span class="mentee-entry"><a href="https://dyxg.github.io/" target="_blank">Xuanyi Zhou</a></span></p>

<div class="about-featured-publications" markdown="1">

<div class="featured-publications-heading">
  <h3>Selected Research</h3>
  <p class="featured-paper-legend"><span>* Equal contribution</span><span class="mentee-first-author">Mentee first author</span></p>
  <a class="featured-scholar-link" href="https://scholar.google.com/citations?user=V2vnJAYAAAAJ" target="_blank" rel="noopener">Full list at Google Scholar &rarr;</a>
</div>

<div class="featured-paper-list">
  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://frontier-cs.org/" aria-label="FrontierCS 2 project webpage">
      <img src="/assets/img/featured-publications/frontiercs2-fig1.webp" alt="FrontierCS 2 benchmark tasks across thirteen computer science domains">
    </a>
    <div>
      <h4><a href="https://frontier-cs.org/">FrontierCS 2: A Benchmark for Computer Science R&amp;D</a></h4>
      <p class="featured-paper-authors"><strong>Qiuyang Mang*</strong>, Wenhao Chai*, <span class="mentee-first-author">Runyuan He</span>*, Dongruixuan Li*, Zihan Zheng*, Yujun He*, Xuanyi Zhou, Hao Wang, and
        <span class="more-authors" title="click to view 50 more authors"
            onclick="
              var element = $(this);
              element.attr('title', '');
              var hiddenText = 'Siddhant Ray, Bo Peng, Ruyi Ji, Shuo Yang, Haocheng Xi, Boru Chen, Xinyang David Han, Melissa Pan, Mayank Mishra, Boxi Yu, Sijia Liu, Kerem Akillioglu, Yi Pan, Zirui Wang, Mert Cemri, Diogo Antunes, Yichuan Wang, Aiwei Ivy Zhang, Zhenyang Chen, Qizheng Zhang, Kaiyuan Liu, Wenyuan Huang, Sherry Ruan, Shu Liu, Dacheng Li, Zerui Cheng, Zeyu Shen, Shang Zhou, Hanfei Chen, Yuzhong Zhang, Bohan Lyu, Qu Ao, Han Zheng, Chonghe Jiang, Jingzhuo Hu, Xiaokun Chen, Kunjun Li, Zhiqing Zhong, Haoye Tian, Tong Zhao, Yunzhong He, Hanchen Li, Ofir Press, Jiantao Jiao, Kunle Olukotun, Karthik R. Narasimhan, Jingbo Shang, Koushik Sen, Matei Zaharia, Alex Dimakis';
              var moreAuthorsText = element.text() == '50 more authors' ? hiddenText : '50 more authors';
              var cursorPosition = 0;
              var textAdder = setInterval(function() {
                element.text(moreAuthorsText.substring(0, cursorPosition + 1));
                if (++cursorPosition == moreAuthorsText.length) {
                  clearInterval(textAdder);
                }
              }, 10);
            "
        >50 more authors</span>, Ion Stoica, Joseph E. Gonzalez, Alvin Cheung</p>
      <p class="featured-paper-meta">Preprint 2026<span style="display: inline-block; margin-left: 0.35rem; color: #c0266d; white-space: nowrap;">Invited Talk @ NVIDIA Nemotron / Kaggle / Arena</span></p>
      <p class="featured-paper-desc">A benchmark that places agents inside real research repositories, asking them to rebuild deleted paper contributions and beat the original code on hidden workloads.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2610.29932">paper</a>
        <a href="https://github.com/FrontierCS/FrontierCS-2">code</a>
        <a href="https://frontier-cs.org/">website</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="/blog/2026/fairness-in-async-rl/" aria-label="Fairness in LLM async RL blog">
      <img src="/assets/img/blog/fairness-async-rl/fig4-workload-fairness.svg" alt="FIFO, LIFO, and LIFO with fairness across workloads in async RL">
    </a>
    <div>
      <h4><a href="/blog/2026/fairness-in-async-rl/">Fairness, Fairness and More Fairness in LLM Async RL</a></h4>
      <p class="featured-paper-authors"><strong>Qiuyang Mang*</strong>, Kunjun Li*</p>
      <p class="featured-paper-meta">Blog 2026</p>
      <p class="featured-paper-desc">Why buffer scheduling matters as much as the off-policy loss in async RL, and how combining between-workload quotas with within-workload clustering and Soft LIFO achieves fresh, unbiased training.</p>
      <div class="featured-paper-links">
        <a href="/blog/2026/fairness-in-async-rl/">blog</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://sky-posttrain.github.io/score-centering-async-rl/" aria-label="Score centering in async RL blog">
      <img src="/assets/img/featured-publications/score-centering-async-rl.svg" alt="Async RL pipeline: samplers, a rollout buffer tagged by policy version, and the trainer">
    </a>
    <div>
      <h4><a href="https://sky-posttrain.github.io/score-centering-async-rl/">Beyond Score Centering: What Else Can We Optimize in Async RL?</a></h4>
      <p class="featured-paper-authors"><strong>Qiuyang Mang*</strong>, Yichuan Wang*</p>
      <p class="featured-paper-meta">Blog 2026</p>
      <p class="featured-paper-desc">What score centering fixes in async RL and what it leaves, plus two further gains: a state-level KL mask and a better buffer strategy.</p>
      <div class="featured-paper-links">
        <a href="https://sky-posttrain.github.io/score-centering-async-rl/">blog</a>
        <a href="https://github.com/yichuan-w/Async-RL-Science">code</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://easyppo.github.io/" aria-label="EasyPPO project webpage">
      <img src="/assets/img/featured-publications/easyppo-teaser.webp" alt="EasyPPO critic gradient norm versus group return standard deviation before and after noise normalization">
    </a>
    <div>
      <h4><a href="https://easyppo.github.io/">EasyPPO: Stabilizing the Critic Is Key</a></h4>
      <p class="featured-paper-authors"><span class="mentee-first-author">Xuanyi Zhou</span>*, <strong>Qiuyang Mang*</strong>, Huanzhi Mao*, Dacheng Li, Wenhao Chai, Mayank Mishra, Yichuan Wang, Karthik Narasimhan, Alvin Cheung, Joseph E. Gonzalez</p>
      <p class="featured-paper-meta">ICLR 2027</p>
      <p class="featured-paper-desc">A practical recipe for stabilizing PPO through critic learning, combining actor-only overlong filtering, noise-normalized critic regression, and smaller critic mini-batches.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2609.36802">paper</a>
        <a href="https://github.com/EasyPPO/EasyPPO">code</a>
        <a href="https://easyppo.github.io/">website</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://agent-tts.github.io/agent-tts/" aria-label="Elo-per-token project webpage">
      <img src="/assets/img/featured-publications/elo-per-token-teaser.png" alt="Elo-per-token agent and human scaling results">
    </a>
    <div>
      <h4><a href="https://agent-tts.github.io/agent-tts/">When Agents Slow Down: Understanding LLM Agents' Test-Time Strategies via Elo-per-token Analysis</a></h4>
      <p class="featured-paper-authors"><span class="mentee-first-author">Kaiyuan Liu</span>*, <strong>Qiuyang Mang*</strong>, Bo Peng, Wenhao Chai, Hanchen Li, Shreyas Pimpalgaonkar, Luke Zettlemoyer, Alex Dimakis, Alvin Cheung</p>
      <p class="featured-paper-meta">NeurIPS 2026 Workshop Meta-Agents</p>
      <p class="featured-paper-desc">An analysis of how agents convert test-time tokens into progress, revealing where their gains fall below independent sampling while expert humans continue improving.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2609.15309">paper</a>
        <a href="https://github.com/agent-tts/Agent-TTS-Code">code</a>
        <a href="https://joyemang33.github.io/blog/2026/humans-dont-just-sample/">blog</a>
        <a href="https://agent-tts.github.io/agent-tts/">website</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://arxiv.org/abs/2605.14445" aria-label="FrontierSmith paper">
      <img src="/assets/img/featured-publications/frontiersmith-pipeline.png" alt="FrontierSmith pipeline overview">
    </a>
    <div>
      <h4><a href="https://arxiv.org/abs/2605.14445">FrontierSmith: Synthesizing Open-Ended Coding Problems at Scale</a></h4>
      <p class="featured-paper-authors"><span class="mentee-first-author">Runyuan He</span>*, <strong>Qiuyang Mang*</strong>, Shang Zhou, Kaiyuan Liu, Hanchen Li, Huanzhi Mao, Qizheng Zhang, Zerui Li, Bo Peng, Lufeng Cheng, Tianfu Fu, Yichuan Wang, Wenhao Chai, Jingbo Shang, Alex Dimakis, Joseph E. Gonzalez, Alvin Cheung</p>
      <p class="featured-paper-meta">NeurIPS 2026<span style="display: inline-block; margin-left: 0.35rem; color: #c0266d; white-space: nowrap;">Spotlight · 0.95%</span></p>
      <p class="featured-paper-desc">A system for synthesizing open-ended coding problems at scale, connecting data generation, validation, and agent evaluation.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2605.14445">paper</a>
        <a href="https://github.com/FrontierCS/FrontierSmith">code</a>
        <a href="/assets/pdf/frontiersmith.pdf">slides</a>
        <a href="https://www.youtube.com/watch?v=NtVIOh5jFSQ">talk</a>
        <a href="https://frontier-cs.org/blog/frontiersmith/">blog</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://frontier-cs.org" aria-label="FrontierCS website">
      <img src="/assets/img/featured-publications/frontiercs-teaser.png" alt="FrontierCS paper teaser">
    </a>
    <div>
      <h4><a href="https://frontier-cs.org">FrontierCS: Evolving Challenges for Evolving Intelligence</a></h4>
      <p class="featured-paper-authors"><strong>Qiuyang Mang*</strong>, Wenhao Chai*, Zhifei Li*, Huanzhi Mao*, Shang Zhou*, Alexander Du*, Hanchen Li*, Shu Liu*, and
        <span class="more-authors" title="click to view 48 more authors"
            onclick="
              var element = $(this);
              element.attr('title', '');
              var hiddenText = 'Edwin Chen, Yichuan Wang, Xieting Chu, Zerui Cheng, Yuan Xu, Tian Xia, Zirui Wang, Tianneng Shi, Jianzhu Yao, Yilong Zhao, Qizheng Zhang, Charlie F. Ruan, Zeyu Shen, Kaiyuan Liu, Zhaoyang Hong, Alex Gu, Ziyi Zhang, Runyuan He, Dong Xing, Zerui Li, Zirong Zeng, Yige Jiang, Lufeng Cheng, Ziyi Zhao, Youran Sun, Suyang Zhong, Junpeng Wang, Donglin Li, Wenyuan Huang, Jialiang Gu, Wesley Kai Zheng, Wangmeiyu Zhang, Ruyi Ji, Xuechang Tu, Zihan Zheng, Zhaozi Wang, Zexing Chen, Jingbang Chen, Jialu Zhang, Aleksandra Korolova, Peter Henderson, Pramod Viswanath, Vijay Ganesh, Saining Xie, Zhuang Liu, Dawn Song, Sewon Min, Ion Stoica';
              var moreAuthorsText = element.text() == '48 more authors' ? hiddenText : '48 more authors';
              var cursorPosition = 0;
              var textAdder = setInterval(function() {
                element.text(moreAuthorsText.substring(0, cursorPosition + 1));
                if (++cursorPosition == moreAuthorsText.length) {
                  clearInterval(textAdder);
                }
              }, 10);
            "
        >48 more authors</span>, Joseph E. Gonzalez, Jingbo Shang, Alvin Cheung</p>
      <p class="featured-paper-meta">ICML 2026<a class="featured-award-link" href="https://www.laude.org/updates/slingshots-three" target="_blank" rel="noopener">Laude Institute Slingshot Award // THREE &rarr;</a></p>
      <p class="featured-paper-desc">A benchmark of unsolved, open-ended, verifiable computer science challenges that can evolve with increasingly capable agents.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2512.15699">paper</a>
        <a href="https://github.com/FrontierCS/Frontier-CS">code</a>
        <a href="/assets/pdf/frontiercs-presentation.pdf">slides</a>
        <a href="https://frontier-cs.org">website</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://arxiv.org/abs/2604.09944" aria-label="PLOP paper">
      <img src="/assets/img/featured-publications/plop-fig1.webp" alt="Push-down, pull-up, and PLOP query plans for a semantic SQL query">
    </a>
    <div>
      <h4><a href="https://arxiv.org/abs/2604.09944">PLOP: Cost-Based Placement of Semantic Operators in Hybrid Query Plans</a></h4>
      <p class="featured-paper-authors"><strong>Qiuyang Mang*</strong>, Yufan Xiang*, Hangrui Zhou, Runyuan He, Jiaxiang Yu, Hanchen Li, Aditya Parameswaran, Alvin Cheung</p>
      <p class="featured-paper-meta">SIGMOD 2027</p>
      <p class="featured-paper-desc">A plan-level optimizer that decides where to place LLM-powered semantic operators among relational operators, balancing LLM calls against relational cost with a dynamic-programming cost model.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2604.09944">paper</a>
        <a href="https://github.com/DMoRanSky/Morrila">code</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://arxiv.org/abs/2510.06663" aria-label="Argus paper">
      <img src="/assets/img/argus-2.png" alt="Argus pipeline overview">
    </a>
    <div>
      <h4><a href="https://arxiv.org/abs/2510.06663">Argus: Automated Discovery of Test Oracles for Database Management Systems Using LLMs</a></h4>
      <p class="featured-paper-authors"><strong>Qiuyang Mang</strong>, Runyuan He, Suyang Zhong, Xiaoxuan Liu, Huanchen Zhang, Alvin Cheung</p>
      <p class="featured-paper-meta">SIGMOD 2026</p>
      <p class="featured-paper-desc">A framework that discovers and verifies DBMS test oracles with LLMs, finding previously unknown logic bugs in widely used databases.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2510.06663">paper</a>
        <a href="https://github.com/joyemang33/Argus">code</a>
        <a href="/assets/pdf/argus.pdf">slides</a>
        <a href="/blog/2026/argus/">blog</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://arxiv.org/abs/2603.08982" aria-label="SVG-EAR paper">
      <img src="/assets/img/featured-publications/svgear-fig2.webp" alt="SVG-EAR attention routing and error comparison">
    </a>
    <div>
      <h4><a href="https://arxiv.org/abs/2603.08982">SVG-EAR: Parameter-Free Linear Compensation for Sparse Video Generation via Error-aware Routing</a></h4>
      <p class="featured-paper-authors"><span class="mentee-first-author">Xuanyi Zhou</span>*, <strong>Qiuyang Mang*</strong>, Shuo Yang, Haocheng Xi, Jintao Zhang, Huanzhi Mao, Joseph E. Gonzalez, Kurt Keutzer, Ion Stoica, Alvin Cheung</p>
      <p class="featured-paper-meta">ECCV 2026</p>
      <p class="featured-paper-desc">A parameter-free linear compensation method that mitigates sparse-attention error, accelerating video generation without retraining.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2603.08982">paper</a>
        <a href="https://github.com/svg-project/Sparse-VideoGen">code</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://arxiv.org/abs/2511.02230" aria-label="Continuum paper">
      <img src="/assets/img/featured-publications/continuum-fig1.webp" alt="Continuum KV-cache eviction and queueing delay failure modes">
    </a>
    <div>
      <h4><a href="https://arxiv.org/abs/2511.02230">Continuum: Efficient and Robust Multi-Turn LLM Agent Scheduling with KV Cache Time-to-Live</a></h4>
      <p class="featured-paper-authors">Hanchen Li*, <span class="mentee-first-author">Runyuan He</span>*, <strong>Qiuyang Mang*</strong>, Qizheng Zhang, Huanzhi Mao, Xiaokun Chen, Hangrui Zhou, Huanchen Zhang, Alvin Cheung, Joseph Gonzalez, Ion Stoica</p>
      <p class="featured-paper-meta">ICLR 2026 LLA Workshop</p>
      <p class="featured-paper-desc">A KV-cache time-to-live and program-level scheduling system for efficient, robust multi-turn LLM agent serving.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2511.02230">paper</a>
        <a href="https://github.com/Hanchenli/vllm-continuum">code</a>
      </div>
    </div>
  </article>

  <article class="featured-paper">
    <a class="featured-paper-visual" href="https://arxiv.org/abs/2312.11873" aria-label="Internal dictionary matching paper">
      <img src="/assets/img/featured-publications/idm-bass.webp" alt="Substring grid of a text and the block structure behind the Basic Substring Structure">
    </a>
    <div>
      <h4><a href="https://arxiv.org/abs/2312.11873">Nearly Optimal Internal Dictionary Matching</a></h4>
      <p class="featured-paper-authors">Jingbang Chen*, Jiangqi Dai*, <strong>Qiuyang Mang*</strong>, Qingyu Shi*, Tingqiang Xu*</p>
      <p class="featured-paper-meta">ESA 2026</p>
      <p class="featured-paper-desc">A linear-size data structure, the Basic Substring Structure, that answers all types of internal dictionary matching queries in nearly optimal query and preprocessing time.</p>
      <div class="featured-paper-links">
        <a href="https://arxiv.org/abs/2312.11873">paper</a>
      </div>
    </div>
  </article>
</div>

</div>

<script>
// Show the GitHub star count next to each paper's code link (cached for 6 hours per visitor).
(function () {
  var links = document.querySelectorAll('.featured-paper-links a[href^="https://github.com/"]');
  var fmt = function (n) { return n >= 1000 ? (n / 1000).toFixed(n >= 10000 ? 0 : 1).replace(/\.0$/, '') + 'k' : String(n); };
  var cache = {};
  try { cache = JSON.parse(localStorage.getItem('gh-stars') || '{}'); } catch (e) {}
  var fresh = Date.now() - (cache._t || 0) < 6 * 3600 * 1000;
  var save = function () { try { cache._t = cache._t || Date.now(); localStorage.setItem('gh-stars', JSON.stringify(cache)); } catch (e) {} };
  var show = function (a, n) {
    if (typeof n !== 'number' || a.querySelector('.gh-stars')) return;
    var s = document.createElement('span');
    s.className = 'gh-stars';
    s.textContent = '\u2605 ' + fmt(n);
    s.title = n + ' GitHub stars';
    a.appendChild(s);
  };
  if (!fresh) cache = {};
  links.forEach(function (a) {
    var m = a.getAttribute('href').match(/^https:\/\/github\.com\/([^\/]+\/[^\/#?]+)/);
    if (!m) return;
    var repo = m[1].replace(/\.git$/, '');
    if (repo in cache) { show(a, cache[repo]); return; }
    fetch('https://api.github.com/repos/' + repo)
      .then(function (r) { return r.ok ? r.json() : null; })
      .then(function (d) { if (d && typeof d.stargazers_count === 'number') { cache[repo] = d.stargazers_count; save(); show(a, d.stargazers_count); } })
      .catch(function () {});
  });
})();
</script>
