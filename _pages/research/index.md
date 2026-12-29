---
layout: default
title: "Research"
description: "Research by Chaofan Tao (陶超凡) in two themes: agentic intelligence, from multimodal reasoning to coding agents built in the open at LegoX; and efficient ML and AI infrastructure, from model compression to systems for training agents."
permalink: /research/
research_lang: en
last_modified_at: 2026-12-29
og_image: /assets/img/og-image.png
about:
  - Agentic intelligence
  - Coding agents
  - Efficient machine learning
  - AI infrastructure
  - Multi-agent systems
  - AI for AI
---

{% include research/styles.liquid %}
{% include research/jsonld.liquid %}

<div class="research-page">
  <nav class="research-breadcrumb" aria-label="Breadcrumb">
    <a href="{{ '/' | relative_url }}">Chaofan Tao</a><span aria-hidden="true">/</span>
    <span>Research</span>
  </nav>

  <h1>Research</h1>
  <p class="research-lead">I study how AI systems interact with real environments, learn from verifiable feedback, and stay affordable at scale. My work has moved from compressing language models and vocabulary scaling, through multimodal reasoning, to coding agents and agentic infrastructure.</p>

  <h2>Research essays</h2>
  <p class="research-meta">Personal living essays synthesizing findings, systems trade-offs, and open questions across my work with collaborators.</p>

  <div class="research-cards">
    <article class="research-card">
      <h2><a href="{{ '/research/agentic-intelligence/' | relative_url }}">Agentic Intelligence</a></h2>
      <p>From reasoning to agentic reasoning: verified environments, SFT and RL inside unmodified harnesses, and agentic code review. Perspectives on ultra-long-horizon agents, verification-first teams, evaluation security, AI for AI, and AI for Science.</p>
    </article>
    <article class="research-card">
      <h2><a href="{{ '/research/efficient-ml-ai-infrastructure/' | relative_url }}">Efficient ML &amp; AI Infrastructure</a></h2>
      <p>Vocabulary scaling, quantization and pruning, KV-cache compression, asynchronous test-time scaling, distillation, and resilient serving. Perspectives on agentic data infrastructure and trajectory-level efficiency.</p>
    </article>
  </div>

  <h2 id="team-blogs">Selected team blogs (LegoX)</h2>
  <p class="research-meta">Collaborative engineering and research write-ups co-authored with the <a href="https://intellegox.net/blog/">LegoX team</a>.</p>
  <ul class="research-blog-list">
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/legoreview/">LegoReview: Scaling Code Review Data with Verification from Pull Request Histories</a></h3>
        <span class="research-blog-date">Dec 2026</span>
      </div>
      <p>Turning discussions and revisions in 556k merged PRs into 168k code-review tasks, 60k verified trajectories, and LegoReview-35B-A3B.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/programgen/">ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents</a></h3>
        <span class="research-blog-date">Dec 2026</span>
      </div>
      <p>Converting real repositories into 6,122 verified forward/reverse long-horizon environments, 2,585 trajectories, and ProgramGen-27B.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/lego-rl-sao/">Single-Rollout Asynchronous Optimization for Coding Agents: Practice in Lego-RL</a></h3>
        <span class="research-blog-date">Oct 2026</span>
      </div>
      <p>Making single-rollout agentic RL practical with a learned critic, critic warmup, and advantage whitening.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/lego-rl-cross-harness/">How Can Coding-Agent RL Generalize Across Harnesses?</a></h3>
        <span class="research-blog-date">Oct 2026</span>
      </div>
      <p>Comparing mixed-harness RL, single-harness training, and model merging across OpenHands SDK, Claude Code, and OpenCode.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/legoflow-experiments/">Lessons Learned from LegoFlow-SWE</a></h3>
        <span class="research-blog-date">Sep 2026</span>
      </div>
      <p>Empirical findings on task quality, anti-hacking defenses, and reasoning depth when building coding-agent training data.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/legoflow/">LegoFlow: Easy and Interactive Code Data Engineering</a></h3>
        <span class="research-blog-date">Sep 2026</span>
      </div>
      <p>An agent-operable pipeline connecting task curation, trajectory collection, training, and evaluation.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/lego-rl/">Lego-RL: Harness-Native Reinforcement Learning for Coding Agents</a></h3>
        <span class="research-blog-date">Aug 2026</span>
      </div>
      <p>Faithful RL inside unmodified coding-agent harnesses with token-level proxying and MoE routing replay (+6.4 / +5.8 / +9.4 on SWE-bench Verified).</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/swe-review/">SWE-Review: Closing the Loop on Issue Resolution with Agentic Code Review</a></h3>
        <span class="research-blog-date">Jul 2026</span>
      </div>
      <p>Independent repository-level code review that improves patch quality and makes test-time scaling cheaper.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/terminal-lego/">What Makes Interaction Trajectories Effective for Training Terminal Agents?</a></h3>
        <span class="research-blog-date">Jun 2026</span>
      </div>
      <p>Why the strongest solver is not always the best teacher, and how environment-grounded traces improve transfer. Featured in Hugging Face's <a href="https://huggingface.co/blog/rl-environments">RL Environments on the Hub</a> post.</p>
    </li>
    <li class="research-blog-item">
      <div class="research-blog-head">
        <h3><a href="https://intellegox.net/blog/swe-lego/">SWE-Lego: Pushing the Limits of Supervised Fine-Tuning for Software Issue Resolving</a></h3>
        <span class="research-blog-date">Jan 2026</span>
      </div>
      <p>Verified real and synthetic tasks, step-level error masking, difficulty curriculum, and verifier-guided patch selection.</p>
    </li>
  </ul>

  <p>All {{ site.data.homepage.publications.size }} publications, with English and Chinese summaries, are on the <a href="{{ '/#all-publications' | relative_url }}">homepage</a>.</p>
</div>
