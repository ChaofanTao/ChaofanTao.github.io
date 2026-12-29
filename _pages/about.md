---
layout: default
title: About
permalink: /
last_modified_at: 2026-12-29
redirect_from:
  - /about/
  - /about.html
---

<!-- Page-scoped styles are rendered here because the gem's head does not load head/custom.html. -->
{% include site/mobile-nav.liquid %}
<style>
  .home-page {
    --home-muted: #59616b;
    --home-project-label: #900c89;
    --home-action-text: #ffffff;
    padding-bottom: 1rem;
    line-height: 1.65;
  }

  html[data-theme="dark"] .home-page {
    --home-muted: #b5bdc8;
    --home-project-label: #78d6ed;
    --home-action-text: #08191e;
  }

  .home-page *,
  .home-page *::before,
  .home-page *::after {
    box-sizing: border-box;
  }

  .home-page :is(section, h2, [id]) {
    scroll-margin-top: 5.5rem;
  }

  .home-page h1 {
    margin: 0;
    font-size: clamp(1.5rem, 7.4vw, 2.5rem);
    font-weight: 400;
    line-height: 1.2;
    letter-spacing: -0.025em;
  }

  .home-page h2 {
    margin: 0;
    font-size: 1.7rem;
    font-weight: 400;
    line-height: 1.3;
    letter-spacing: -0.02em;
  }

  .home-page h3 {
    margin: 0;
    font-size: 1.12rem;
    font-weight: 600;
    line-height: 1.45;
  }

  .home-page p {
    margin: 0 0 0.9rem;
  }

  .home-page a {
    color: var(--global-theme-color);
    text-underline-offset: 0.2em;
  }

  /* The theme sets strong/span colors explicitly, overriding ordinary link inheritance. */
  .home-page a :is(strong, span, i) {
    color: inherit;
  }

  .home-page a:focus-visible,
  .home-page summary:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: 4px;
    border-radius: 3px;
  }

  .home-section-links {
    display: flex;
    flex-wrap: wrap;
    gap: 1.25rem;
    margin-bottom: 1.5rem;
  }

  .home-section-links[hidden] {
    display: none;
  }

  .home-hero {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 220px;
    column-gap: 2.75rem;
    row-gap: 1.5rem;
    align-items: start;
  }

  .home-heading {
    grid-column: 1;
    grid-row: 1;
  }

  .home-intro {
    grid-column: 1;
    grid-row: 2;
    font-size: 1.04rem;
  }

  .home-photo {
    grid-column: 2;
    grid-row: 2;
    padding-top: 0.3rem;
  }

  .home-photo figure {
    margin: 0;
  }

  .home-photo img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0.65rem;
  }

  .home-actions,
  .home-resources {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.65rem 1rem;
  }

  .home-actions {
    margin-top: 1.25rem;
  }

  .home-page .home-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.55rem;
    min-height: 44px;
    padding: 0.55rem 1.15rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
    font-size: 0.94rem;
    font-weight: 500;
    line-height: 1.4;
    text-decoration: none;
  }

  .home-page .home-primary {
    background: var(--global-theme-color);
    border-color: var(--global-theme-color);
    color: var(--home-action-text);
  }

  .home-button:hover {
    text-decoration: underline;
  }

  .home-section {
    margin-top: 3.75rem;
  }

  .home-section-heading {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: space-between;
    gap: 0.5rem 1rem;
    margin-bottom: 1.2rem;
  }

  .home-section-heading > a {
    font-size: 0.88rem;
  }

  .home-section-description {
    max-width: 46rem;
    margin-bottom: 1.4rem !important;
  }

  .home-project-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }

  .home-project {
    display: flex;
    flex-direction: column;
    padding: 1.3rem 1.4rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.7rem;
    background: var(--global-card-bg-color);
  }

  .home-page .home-project-kind {
    margin-bottom: 0.35rem;
    color: var(--home-project-label);
    font-size: 0.86rem;
    font-weight: 600;
    letter-spacing: 0.015em;
  }

  .home-project h3 {
    margin-bottom: 0.5rem;
  }

  .home-project h3 a {
    text-decoration: underline;
    text-decoration-thickness: 1px;
  }

  .home-project > p:not(.home-project-kind) {
    font-size: 0.94rem;
    line-height: 1.6;
  }

  .home-project .home-resources {
    margin-top: auto;
    padding-top: 0.3rem;
    font-size: 0.82rem;
    font-weight: 500;
  }

  .home-paper-list {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .home-paper {
    padding: 1.25rem 0;
    border-bottom: 1px solid var(--global-divider-color);
  }

  .home-paper:first-child {
    padding-top: 0;
  }

  .home-paper h3 a {
    color: var(--global-text-color);
  }

  .home-paper h3 a:hover {
    color: var(--global-theme-color);
  }

  .home-page .home-paper-meta,
  .home-page .home-paper-authors {
    margin: 0.35rem 0;
    color: var(--home-muted);
    font-size: 0.87rem;
    line-height: 1.55;
  }

  .home-page .home-paper-authors strong {
    color: var(--global-text-color);
    font-weight: 600;
  }

  .home-paper-takeaway {
    margin: 0.6rem 0 !important;
    font-size: 0.94rem;
  }

  .home-paper .home-resources {
    font-size: 0.83rem;
    font-weight: 500;
  }

  .home-page .home-award {
    color: var(--global-theme-color);
    font-weight: 500;
  }

  .home-pub-group + .home-pub-group {
    margin-top: 2.5rem;
  }

  .home-pub-group-heading {
    margin: 0 0 1.15rem !important;
    padding-bottom: 0.45rem;
    border-bottom: 1px solid var(--global-divider-color);
    font-size: 1.3rem !important;
    font-weight: 600 !important;
    letter-spacing: -0.015em;
  }

  .home-publication-group {
    margin-top: 1rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.6rem;
    padding: 0.85rem 1.15rem;
  }

  .home-publication-group > summary {
    cursor: pointer;
    font-weight: 500;
    line-height: 1.55;
  }

  .home-publication-group[open] > summary {
    margin-bottom: 1.3rem;
  }

  .home-page .home-count {
    margin-left: 0.35rem;
    color: var(--home-muted);
    font-size: 0.85rem;
    font-weight: 400;
  }

  .home-paper-details {
    margin-top: 0.7rem;
    font-size: 0.87rem;
  }

  .home-page .home-paper-details > summary {
    width: fit-content;
    color: var(--home-muted);
    cursor: pointer;
    font-size: 0.8rem;
  }

  .home-paper-details[open] > summary {
    margin-bottom: 0.65rem;
  }

  .home-contact {
    padding: 1.6rem 1.8rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.8rem;
    background: var(--global-card-bg-color);
  }

  .home-contact h2 {
    margin-bottom: 1rem;
  }

  .home-contact .home-actions {
    margin: 1.1rem 0 1.5rem;
  }

  .home-page .home-intern-note {
    color: var(--home-muted);
    font-size: 0.87rem;
  }

  .home-socials {
    --link-box: clamp(2.75rem, 14vw, 3.75rem);
    display: grid;
    grid-template-columns: repeat(5, minmax(0, 1fr));
    align-items: start;
    gap: 0.3rem;
    max-width: 27rem;
    margin: 1.5rem auto 0;
    padding-top: 1rem;
    border-top: 1px solid var(--global-divider-color);
  }

  .home-page .home-social-link {
    display: flex;
    flex-direction: column;
    align-items: center;
    min-width: 0;
    border-radius: 0.4rem;
    color: var(--global-text-color);
    text-align: center;
    text-decoration: none;
  }

  .home-social-link:hover {
    background: var(--global-code-bg-color);
  }

  .home-social-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    width: var(--link-box);
    height: var(--link-box);
    line-height: 1;
  }

  /* Preserve the existing optical sizing: each mark has ink height 0.6 × its box. */
  .home-social-icon i {
    display: block;
    font-size: calc(var(--link-box) * 0.8);
    line-height: 1;
  }

  .home-social-email .home-social-icon {
    color: #d93025;
  }

  .home-social-scholar .home-social-icon {
    color: #4285f4;
  }

  .home-social-github i {
    font-size: calc(var(--link-box) * 0.6352);
  }

  .home-social-icon img {
    display: block;
    object-fit: contain;
  }

  .home-social-hf img {
    width: calc(var(--link-box) * 0.7016);
    height: calc(var(--link-box) * 0.7016);
  }

  .home-social-legox img {
    width: var(--link-box);
    height: var(--link-box);
  }
  .home-social-label {
    padding: 0 0.1rem 0.4rem;
    font-size: 0.75rem;
    line-height: 1.35;
  }

  .home-services {
    font-size: 0.9rem;
  }

  .home-services h2 {
    margin-bottom: 0.8rem;
  }

  .home-visitors {
    margin-top: 2.5rem;
    text-align: center;
  }

  .home-visitors a {
    display: inline-block;
    line-height: 0;
  }

  .home-visitors img {
    width: 100%;
    max-width: 300px;
    height: auto;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
  }

  @media (max-width: 640px) {
    .home-hero {
      grid-template-columns: minmax(0, 1fr);
      row-gap: 1rem;
    }

    .home-heading {
      grid-column: 1;
      grid-row: 1;
    }

    .home-photo {
      grid-column: 1;
      grid-row: 2;
      width: 128px;
      padding: 0;
      justify-self: center;
    }

    .home-intro {
      grid-column: 1;
      grid-row: 3;
      font-size: 1rem;
    }

    .home-section {
      margin-top: 2.75rem;
    }

    .home-page h2 {
      font-size: 1.5rem;
    }

    .home-project-grid {
      grid-template-columns: minmax(0, 1fr);
    }

    .home-project {
      padding: 1.1rem 1.15rem;
    }

    .home-actions {
      gap: 0.6rem;
    }

    .home-page .home-button {
      padding-right: 0.9rem;
      padding-left: 0.9rem;
      font-size: 0.88rem;
    }

    .home-publication-group {
      padding: 0.85rem;
    }

    .home-contact {
      padding: 1.2rem 1rem;
    }

    .home-social-label {
      font-size: 0.7rem;
    }  }

  @media (prefers-reduced-motion: no-preference) {
    .home-project {
      transition: border-color 0.15s ease;
    }

    .home-project:hover {
      border-color: var(--global-theme-color);
    }
  }
</style>

{% assign person_id = site.url | append: '/#person' %}
{% assign legox_id = 'https://intellegox.net/#organization' %}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "ProfilePage",
      "@id": "{{ site.url }}/#profilepage",
      "url": "{{ site.url }}/",
      "name": {{ site.title | jsonify }},
      "description": {{ site.description | strip | jsonify }},
      "inLanguage": "en",
      "dateModified": "{{ site.time | date_to_xmlschema }}",
      "isPartOf": { "@id": "{{ site.url }}/#website" },
      "mainEntity": { "@id": "{{ person_id }}" }
    },
    {
      "@type": "WebSite",
      "@id": "{{ site.url }}/#website",
      "url": "{{ site.url }}/",
      "name": {{ site.title | jsonify }},
      "inLanguage": ["en", "zh-Hans"],
      "publisher": { "@id": "{{ person_id }}" }
    },
    {
      "@type": "Person",
      "@id": "{{ person_id }}",
      "name": "Chaofan Tao",
      "alternateName": ["陶超凡", "Tao Chaofan", "C. Tao"],
      "givenName": "Chaofan",
      "familyName": "Tao",
      "url": "{{ site.url }}/",
      "image": "{{ site.url }}/assets/img/prof_pic.png",
      "email": "mailto:tcftrees@gmail.com",
      "jobTitle": "AI Researcher",
      "description": "Chaofan Tao (陶超凡) is an AI researcher at LegoX working on LLM coding agents, agentic reinforcement learning, agentic data and environments, and efficient LLM training and inference. He received his PhD from The University of Hong Kong and an ACL 2022 Outstanding Paper Award.",
      "worksFor": [
        { "@id": "{{ legox_id }}" }
      ],
      "affiliation": [
        { "@id": "{{ legox_id }}" }
      ],
      "alumniOf": [
        { "@type": "CollegeOrUniversity", "name": "The University of Hong Kong", "url": "https://www.hku.hk/" },
        { "@type": "CollegeOrUniversity", "name": "University of Electronic Science and Technology of China", "url": "https://www.uestc.edu.cn/" }
      ],
      "award": "ACL 2022 Outstanding Paper Award",
      "knowsAbout": [
        "Large language models",
        "Coding agents",
        "Software engineering agents",
        "SWE-bench",
        "Agentic reinforcement learning",
        "Agentic data and environments",
        "Terminal agents",
        "Multimodal large language models",
        "Vision-language models",
        "Efficient LLM training and inference",
        "Model quantization and pruning",
        "KV cache compression",
        "Scaling laws"
      ],
      "identifier": {
        "@type": "PropertyValue",
        "propertyID": "ORCID",
        "value": "0000-0002-6093-0854",
        "url": "https://orcid.org/0000-0002-6093-0854"
      },
      "sameAs": [
        "https://orcid.org/0000-0002-6093-0854",
        "https://scholar.google.com/citations?user=gjmfLroAAAAJ",
        "https://openreview.net/profile?id=~Chaofan_Tao1",
        "https://www.semanticscholar.org/author/Chaofan-Tao/144259094",
        "https://dblp.org/pid/239/5831",
        "https://github.com/ChaofanTao",
        "https://huggingface.co/tcftrees",
        "https://www.alphaxiv.org/@chaofan-tao"
      ]
    },
    {
      "@type": "Organization",
      "@id": "{{ legox_id }}",
      "name": "LegoX",
      "url": "https://intellegox.net/",
      "logo": "https://intellegox.net/logo/legox-parallel-pipeline.svg",
      "description": "An open-source effort connecting agentic data, training infrastructure, evaluation, and models for coding agents.",
      "sameAs": ["https://github.com/LegoX", "https://huggingface.co/Lego-X"]
    },
    {% assign projects = "ProgramGen|https://arxiv.org/abs/2612.03336|https://github.com/LegoX/ProgramGen|ProgramGen turns repositories into runnable tasks where agents implement a specification or reproduce a reference program from its behavior.;LegoReview|https://arxiv.org/abs/2612.00862|https://github.com/LegoX/LegoReview|LegoReview uses discussions and edits in past pull requests to verify review findings and build training data for code reviewers.;LegoFlow|https://intellegox.net/blog/legoflow/|https://github.com/LegoX/LegoFlow|An agent-orchestrated framework for building verified coding tasks and training trajectories, from repository discovery to evaluation.;LEGO-RL|https://intellegox.net/blog/lego-rl/|https://github.com/LegoX/Lego-RL|Reinforcement learning inside unmodified coding-agent harnesses, preserving generation-time tokens and MoE routing for faithful training.;UXInteract|https://uxinteract.intellegox.net/||UXInteract uses 141 executable coding tasks to assess how well agents solve problems and adapt to user feedback across turns.|https://huggingface.co/datasets/Lego-X/UXInteract;SWE-Lego|https://arxiv.org/abs/2601.01426|https://github.com/LegoX/SWE-Lego|A supervised fine-tuning recipe for software issue resolution, combining verified data, error masking, and curriculum learning." | split: ";" %}
    {% for project in projects %}
    {% assign p = project | split: "|" %}
    {
      "@type": "{% if p[2] == empty %}Dataset{% else %}SoftwareSourceCode{% endif %}",
      "name": {{ p[0] | jsonify }},
      "url": {{ p[1] | jsonify }},
      {% if p[2] == empty %}"sameAs": {{ p[4] | jsonify }},{% else %}"codeRepository": {{ p[2] | jsonify }},{% endif %}
      "description": {{ p[3] | jsonify }},
      "publisher": { "@id": "{{ legox_id }}" },
      "contributor": { "@id": "{{ person_id }}" }
    },
    {% endfor %}
    {% for paper in site.data.homepage.publications %}
    {% assign names = paper.authors | split: ", " %}
    {
      "@type": "ScholarlyArticle",
      "@id": {{ paper.url | jsonify }},
      "headline": {{ paper.title | jsonify }},
      "url": {{ paper.url | jsonify }},
      "datePublished": "{{ paper.year }}",
      "publication": { "@type": "PublicationEvent", "name": {{ paper.venue | append: " " | append: paper.year | jsonify }} },
      {% if paper.award %}"award": {{ paper.award | jsonify }},{% endif %}
      "abstract": {{ paper.abstract_en | jsonify }},
      "author": [{% for name in names %}{% if name == "Chaofan Tao" %}{ "@id": "{{ person_id }}" }{% else %}{ "@type": "Person", "name": {{ name | strip | jsonify }} }{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}]
    }{% unless forloop.last %},{% endunless %}
    {% endfor %}
  ]
}
</script>

<div class="home-page">
  <nav class="home-section-links" aria-label="Page sections" data-homepage-navigation>
    <a href="{{ '/research/' | relative_url }}">Research</a>
    <a href="#projects">Projects</a>
    <a href="#all-publications">Publications</a>
    <a href="#contact">Contact</a>
  </nav>

  <section class="home-hero" id="about" aria-labelledby="home-name">
    <header class="home-heading">
      <h1 id="home-name">{{ site.title }}</h1>
    </header>
    <div class="home-photo">
      {% include figure.liquid loading="eager" path="assets/img/prof_pic.png" class="img-fluid" sizes="(max-width: 640px) 128px, 220px" alt="Portrait of Chaofan Tao (陶超凡)" cache_bust=true %}
    </div>
    <div class="home-intro" id="biography">
      <p>I work on <strong>coding agents</strong>, <strong>verifiable environments and agentic RL</strong>, and <strong>efficient LLM infrastructure</strong>. A recurring theme in my work is that capability rarely scales on weights alone—it depends on the loop around the model: executable environments that resist shortcuts, faithful post-training inside real harnesses, and systems that make long-horizon compute affordable.</p>
      <p>With collaborators at <a href="https://intellegox.net/">LegoX</a>, we build open-source environments, datasets, and models for coding agents—including 168k verified code-review tasks, 6,100+ long-horizon repository tasks, and open models from 8B to 35B. I received my PhD from <a href="https://www.hku.hk/">The University of Hong Kong</a> (<a href="https://mmlab.hk/">MMLAB@HKU</a>, advised by <a href="https://www.eee.hku.hk/~nwong/">Prof. Ngai Wong</a> and <a href="http://luoping.me/">Prof. Ping Luo</a>) and BEng from UESTC (Yingcai Honors College). My work includes 30+ papers at ICLR (3 in 2027, 1 Oral in 2026), ICML, NeurIPS, ICSE, ACL (<a href="https://aclanthology.org/2022.acl-long.331/">2022 Outstanding Paper Award</a>), EMNLP, and TMLR.</p>
      <div class="home-actions">
        <a class="home-button home-primary" href="{{ '/research/' | relative_url }}">Research essays</a>
        <a class="home-button" href="https://scholar.google.com/citations?user=gjmfLroAAAAJ">Google Scholar</a>
        <a class="home-button" href="mailto:tcftrees@gmail.com"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email me</a>
      </div>
    </div>
  </section>

  <section class="home-section" id="research" aria-labelledby="research-heading">
    <div class="home-section-heading">
      <h2 id="research-heading">Research essays</h2>
      <a href="{{ '/research/' | relative_url }}">Essays &amp; team blogs <span aria-hidden="true">↗</span></a>
    </div>
    <p class="home-section-description">Two living essays distilling empirical lessons, systems trade-offs, and open questions across our work.</p>
    <div class="home-project-grid">
      <article class="home-project">
        <p class="home-project-kind">Essay · Agentic loop</p>
        <h3><a href="{{ '/research/agentic-intelligence/' | relative_url }}">Agentic Intelligence</a></h3>
        <p>Why the harness is part of the environment, why verification—not generation—is the scaling bottleneck, and what it takes to move from hours-long coding tasks to weeks-long agents.</p>
        <div class="home-resources" aria-label="Agentic Intelligence essay links">
          <a href="{{ '/research/agentic-intelligence/' | relative_url }}">Read essay</a>
          <a href="{{ '/research/agentic-intelligence/#open-questions' | relative_url }}">Open questions</a>
        </div>
      </article>
      <article class="home-project">
        <p class="home-project-kind">Essay · Systems &amp; scaling</p>
        <h3><a href="{{ '/research/efficient-ml-ai-infrastructure/' | relative_url }}">Efficient ML &amp; AI Infrastructure</a></h3>
        <p>From vocabulary scaling laws, quantization, and KV-cache compression to fault-tolerant serving and agentic RL systems—why efficiency for agents is measured per verified trajectory.</p>
        <div class="home-resources" aria-label="Efficient ML and AI Infrastructure essay links">
          <a href="{{ '/research/efficient-ml-ai-infrastructure/' | relative_url }}">Read essay</a>
          <a href="{{ '/research/efficient-ml-ai-infrastructure/#open-questions' | relative_url }}">Open questions</a>
        </div>
      </article>
    </div>
  </section>

  <section class="home-section" id="projects" aria-labelledby="projects-heading">
    <div class="home-section-heading">
      <h2 id="projects-heading">Recent projects</h2>
      <a href="https://intellegox.net/">Explore LegoX <span aria-hidden="true">↗</span></a>
    </div>
    <p class="home-section-description">Built with the <a href="https://intellegox.net/"><strong>LegoX</strong></a> team, an open-source effort connecting agentic data, training infrastructure, evaluation, and models.</p>
    <div class="home-project-grid">
      <article class="home-project">
        <p class="home-project-kind">Long-horizon coding agents · ICLR 2027</p>
        <h3><a href="https://arxiv.org/abs/2612.03336">ProgramGen</a></h3>
        <p>Turns real repositories into 6,122 runnable long-horizon tasks where agents implement a specification or reproduce a reference program from behavior, released with ProgramGen-27B.</p>
        <div class="home-resources" aria-label="ProgramGen resources">
          <a href="https://intellegox.net/blog/programgen/">Overview</a>
          <a href="https://arxiv.org/abs/2612.03336">Paper</a>
          <a href="https://github.com/LegoX/ProgramGen">Code</a>
          <a href="https://huggingface.co/datasets/Lego-X/ProgramGen">Data</a>
          <a href="https://huggingface.co/Lego-X/ProgramGen-27B">Model</a>
        </div>
      </article>
      <article class="home-project">
        <p class="home-project-kind">Agentic code review · ICLR 2027</p>
        <h3><a href="https://arxiv.org/abs/2612.00862">LegoReview</a></h3>
        <p>Extracts verification from 556k merged pull requests to build 168k code-review tasks, 60k verified trajectories, and the LegoReview-35B-A3B reviewer model.</p>
        <div class="home-resources" aria-label="LegoReview resources">
          <a href="https://intellegox.net/blog/legoreview/">Overview</a>
          <a href="https://arxiv.org/abs/2612.00862">Paper</a>
          <a href="https://github.com/LegoX/LegoReview">Code</a>
          <a href="https://huggingface.co/datasets/Lego-X/LegoReview-Task">Tasks</a>
          <a href="https://huggingface.co/Lego-X/LegoReview-35B-A3B">Model</a>
        </div>
      </article>
      <article class="home-project">
        <p class="home-project-kind">Data &amp; environments · Open-source</p>
        <h3><a href="https://intellegox.net/blog/legoflow/">LegoFlow</a></h3>
        <p>An agent-orchestrated framework for building verified coding tasks and training trajectories, from repository discovery to evaluation.</p>
        <div class="home-resources" aria-label="LegoFlow resources">
          <a href="https://intellegox.net/blog/legoflow/">Overview</a>
          <a href="https://github.com/LegoX/LegoFlow">Code</a>
          <a href="https://huggingface.co/collections/Lego-X/legoflow">Data</a>
        </div>
      </article>
      <article class="home-project">
        <p class="home-project-kind">Training infrastructure · Open-source</p>
        <h3><a href="https://intellegox.net/blog/lego-rl/">LEGO-RL</a></h3>
        <p>Reinforcement learning inside unmodified coding-agent harnesses, preserving generation-time tokens and MoE routing for faithful training.</p>
        <div class="home-resources" aria-label="LEGO-RL resources">
          <a href="https://intellegox.net/blog/lego-rl/">Overview</a>
          <a href="https://github.com/LegoX/Lego-RL">Code</a>
          <a href="https://huggingface.co/collections/Lego-X/lego-rl">Models &amp; data</a>
        </div>
      </article>
      <article class="home-project">
        <p class="home-project-kind">Human-agent interaction · 141 tasks</p>
        <h3><a href="https://uxinteract.intellegox.net/">UXInteract</a></h3>
        <p>UXInteract uses 141 executable coding tasks to assess how well agents solve problems and adapt to user feedback across turns.</p>
        <div class="home-resources" aria-label="UXInteract resources">
          <a href="https://uxinteract.intellegox.net/">Overview</a>
          <a href="https://huggingface.co/datasets/Lego-X/UXInteract">Data</a>
        </div>
      </article>
      <article class="home-project">
        <p class="home-project-kind">Coding agents · 8B / 32B models</p>
        <h3><a href="https://arxiv.org/abs/2601.01426">SWE-Lego</a></h3>
        <p>A supervised fine-tuning recipe for software issue resolution, combining verified data, error masking, and curriculum learning.</p>
        <div class="home-resources" aria-label="SWE-Lego resources">
          <a href="https://intellegox.net/blog/swe-lego/">Overview</a>
          <a href="https://arxiv.org/abs/2601.01426">Paper</a>
          <a href="https://github.com/LegoX/SWE-Lego">Code</a>
          <a href="https://huggingface.co/collections/Lego-X/swe-lego">Data</a>
        </div>
      </article>
    </div>
  </section>

  <section class="home-section" id="all-publications" aria-labelledby="all-publications-heading">
    <div class="home-section-heading" id="publications"><h2 id="all-publications-heading"><span id="publications-2022">All publications</span> <span class="home-count">{{ site.data.homepage.publications.size }} papers since 2022</span></h2></div>
    <p class="home-section-description">Grouped by theme with core works shown first; expand each group for the full list. Each paper includes its full author list and a Chinese summary under “Authors &amp; 中文摘要”.</p>
    {% for group in site.data.homepage.groups %}
      {% assign papers = site.data.homepage.publications | where: "group", group.id %}
      {% assign remaining = papers.size | minus: 5 %}
      <div class="home-pub-group">
        <h3 class="home-pub-group-heading">{{ group.title | escape }} <span class="home-count">{{ papers.size }} papers</span></h3>
        <ol class="home-paper-list">
          {% for paper in papers limit: 5 %}
            <li class="home-paper">
              <h3><a href="{{ paper.url | escape }}">{{ paper.title | escape }}</a></h3>
              <p class="home-paper-meta">{{ paper.venue | escape }} · {{ paper.year }}{% if paper.award %} · <a class="home-award" href="{{ paper.award_url }}">Outstanding Paper Award</a>{% endif %}</p>
              <p class="home-paper-authors">{{ paper.short_authors | escape | replace: 'Chaofan Tao', '<strong>Chaofan Tao</strong>' }}</p>
              <p class="home-paper-takeaway">{{ paper.abstract_en | escape }}</p>
              <div class="home-resources" aria-label="Resources for {{ paper.title | escape }}">
                <a href="{{ paper.url | escape }}">Paper</a>
                {% if paper.code %}<a href="{{ paper.code | escape }}">Code</a>{% endif %}
                {% if paper.repository %}<a href="{{ paper.repository | escape }}">GitHub</a>{% endif %}
                {% if paper.slides %}<a href="{{ paper.slides | escape }}">Slides</a>{% endif %}
                {% if paper.data %}<a href="{{ paper.data | escape }}">Data</a>{% endif %}
                {% for resource in paper.resources %}<a href="{{ resource.url | escape }}">{{ resource.label | escape }}</a>{% endfor %}
                {% if paper.demo %}<a href="{{ paper.demo | escape }}">Demo</a>{% endif %}
              </div>
              <details class="home-paper-details">
                <summary>Authors &amp; <span lang="zh">中文摘要</span></summary>
                <p>{{ paper.authors | escape | replace: 'Chaofan Tao', '<strong>Chaofan Tao</strong>' }}</p>
                <p lang="zh">{{ paper.abstract_zh | escape }}</p>
              </details>
            </li>
          {% endfor %}
        </ol>
        {% if remaining > 0 %}
          <details class="home-publication-group">
            <summary>Show all {{ papers.size }} {{ group.title | escape }} papers <span class="home-count">(+{{ remaining }} more)</span></summary>
            <ol class="home-paper-list">
              {% for paper in papers offset: 5 %}
                <li class="home-paper">
                  <h3><a href="{{ paper.url | escape }}">{{ paper.title | escape }}</a></h3>
                  <p class="home-paper-meta">{{ paper.venue | escape }} · {{ paper.year }}{% if paper.award %} · <a class="home-award" href="{{ paper.award_url }}">Outstanding Paper Award</a>{% endif %}</p>
                  <p class="home-paper-authors">{{ paper.short_authors | escape | replace: 'Chaofan Tao', '<strong>Chaofan Tao</strong>' }}</p>
                  <p class="home-paper-takeaway">{{ paper.abstract_en | escape }}</p>
                  <div class="home-resources" aria-label="Resources for {{ paper.title | escape }}">
                    <a href="{{ paper.url | escape }}">Paper</a>
                    {% if paper.code %}<a href="{{ paper.code | escape }}">Code</a>{% endif %}
                    {% if paper.repository %}<a href="{{ paper.repository | escape }}">GitHub</a>{% endif %}
                    {% if paper.slides %}<a href="{{ paper.slides | escape }}">Slides</a>{% endif %}
                    {% if paper.data %}<a href="{{ paper.data | escape }}">Data</a>{% endif %}
                    {% for resource in paper.resources %}<a href="{{ resource.url | escape }}">{{ resource.label | escape }}</a>{% endfor %}
                    {% if paper.demo %}<a href="{{ paper.demo | escape }}">Demo</a>{% endif %}
                  </div>
                  <details class="home-paper-details">
                    <summary>Authors &amp; <span lang="zh">中文摘要</span></summary>
                    <p>{{ paper.authors | escape | replace: 'Chaofan Tao', '<strong>Chaofan Tao</strong>' }}</p>
                    <p lang="zh">{{ paper.abstract_zh | escape }}</p>
                  </details>
                </li>
              {% endfor %}
            </ol>
          </details>
        {% endif %}
      </div>
    {% endfor %}
  </section>

  <section class="home-section home-contact" id="contact" aria-labelledby="hiring-and-collaboration">
    <h2 id="hiring-and-collaboration">Let's connect</h2>
    <p>Always glad to connect with researchers, engineers, and builders working on <strong>coding agents</strong>, <strong>agentic data &amp; RL</strong>, and <strong>efficient AI infrastructure</strong>—whether for research collaboration, technical discussion, or exchanging notes on hard open problems.</p>
    <p>I also welcome strong <strong>research and engineering interns</strong>. A brief introduction and 1–2 links to your best work are plenty.</p>
    <div class="home-actions">
      <a class="home-button home-primary" href="mailto:tcftrees@gmail.com"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email me</a>
    </div>
    <p class="home-intern-note">For internship inquiries, please use “[Interest]” in the subject and include your profile and 1–2 representative links: a paper, GitHub repository, blog, or demo.</p>
    <div class="home-socials" id="links" aria-label="Contact and profile links">
      <a class="home-social-link home-social-email" href="mailto:tcftrees@gmail.com" aria-label="Email Chaofan Tao">
        <span class="home-social-icon"><i class="fa-solid fa-envelope" aria-hidden="true"></i></span>
        <span class="home-social-label">Email</span>
      </a>
      <a class="home-social-link home-social-github" href="https://github.com/ChaofanTao" aria-label="Chaofan Tao on GitHub">
        <span class="home-social-icon"><i class="fa-brands fa-github" aria-hidden="true"></i></span>
        <span class="home-social-label">GitHub</span>
      </a>
      <a class="home-social-link home-social-scholar" href="https://scholar.google.com/citations?user=gjmfLroAAAAJ" aria-label="Chaofan Tao on Google Scholar">
        <span class="home-social-icon"><i class="ai ai-google-scholar" aria-hidden="true"></i></span>
        <span class="home-social-label">Scholar</span>
      </a>
      <a class="home-social-link home-social-hf" href="https://huggingface.co/tcftrees" aria-label="Chaofan Tao on Hugging Face">
        <span class="home-social-icon"><img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" alt="" aria-hidden="true" loading="lazy"></span>
        <span class="home-social-label">Hugging Face</span>
      </a>
      <a class="home-social-link home-social-legox" href="https://intellegox.net/" aria-label="LegoX">
        <span class="home-social-icon"><img src="https://intellegox.net/logo/legox-parallel-pipeline.svg" alt="" aria-hidden="true" loading="lazy"></span>
        <span class="home-social-label">LegoX</span>
      </a>
    </div>
  </section>

  <section class="home-section home-services" id="services" aria-labelledby="services-heading">
    <h2 id="services-heading">Service</h2>
    <p>Conference reviewer: ICLR, ICML, NeurIPS, ACL, EMNLP, COLM, ICCV, CVPR, ECCV.<br>Journal reviewer: T-NNLS.</p>
  </section>

  <div class="home-visitors" hidden>
    <a href="https://mapmyvisitors.com/web/1c9f3" title="Visitor map" rel="nofollow noopener" target="_blank">
      <img src="https://mapmyvisitors.com/map.png?d=zKNXdFxLZdPEBCKI2aElWiJ0mk_veWYfZ-aVLLT0K0Q&amp;cl=ffffff&amp;w=600" alt="Map of visitors to this site" width="600" height="317" loading="eager" onerror="this.closest('.home-visitors').hidden = true">
    </a>
  </div>
</div>

<script src="{{ '/assets/js/homepage.js' | relative_url }}" defer></script>
