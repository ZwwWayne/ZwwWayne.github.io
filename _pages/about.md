---
layout: research-home
permalink: /
title: "Wenwei Zhang，张文蔚"
excerpt: "Sr. Staff Research Scientist at XPENG Robotics, working on scalable oversight of physical agents."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section class="research-hero" aria-labelledby="profile-title">
  <div class="research-hero__copy">
    <h1 id="profile-title">Wenwei Zhang <span lang="zh">张文蔚</span></h1>
    <p class="research-role">Sr. Staff Research Scientist · XPENG Robotics</p>
    <p class="research-hero__lead">My research focuses on <strong>scalable oversight of agents in the physical world</strong> at <a href="https://xpeng-robotics.github.io/">XPENG Robotics</a>.</p>
    <p class="research-hero__context">Previously, at <a href="https://www.shlab.org.cn/">Shanghai AI Laboratory</a>, I was responsible for the post-training of the InternLM and Intern-S model series and conducted research on scalable oversight of digital agents. As a core member of <a href="https://openmmlab.com/">OpenMMLab</a> since 2019, I built and released <a href="https://github.com/open-mmlab/mmdetection3d">MMDetection3D</a> and have led the development of <a href="https://github.com/open-mmlab/mmdetection">MMDetection</a> and <a href="https://github.com/open-mmlab/mmdetection3d">MMDetection3D</a> since 2020. I received my Ph.D. from Nanyang Technological University, Singapore, where I worked at <a href="https://www.mmlab-ntu.com/">MMLab</a> under the supervision of Professor <a href="https://www.mmlab-ntu.com/person/ccloy/">Chen Change (Cavan) Loy</a>. I have also collaborated with <a href="https://chenkai.site/">Kai Chen</a>, <a href="https://oceanpang.github.io/">Jiangmiao Pang</a>, and <a href="https://shijianping.me/">Jianping Shi</a>.</p>
    <div class="research-actions" aria-label="Primary links">
      <a class="primary" href="/publications/">Selected publications <span aria-hidden="true">↗</span></a>
      <a href="/files/resume.pdf">CV <span aria-hidden="true">↗</span></a>
      <a href="mailto:wayne.zw@outlook.com">Get in touch <span aria-hidden="true">↗</span></a>
    </div>
    <div class="research-social" aria-label="Social profiles">
      <a href="https://scholar.google.com/citations?user=QDXADSEAAAAJ&amp;hl=zh-CN">Google Scholar</a>
      <a href="https://github.com/ZwwWayne">GitHub</a>
      <a href="https://www.linkedin.com/in/wenweizhang-b9769a124/">LinkedIn</a>
      <a href="https://twitter.com/wenweiz97">Twitter</a>
    </div>
  </div>
  <figure class="research-portrait">
    <img src="/images/profile-mine.png" alt="Wenwei Zhang" width="320" height="320" fetchpriority="high">
  </figure>
</section>
<aside class="research-opening"><span class="opening-dot" aria-hidden="true"></span><p><strong>We’re hiring.</strong> Internships and full-time roles to build physical agents for <a href="https://www.xpeng.com/technology/ai_robot_iron">IRON</a>.</p><a href="mailto:wayne.zw@outlook.com">Let’s talk <span aria-hidden="true">↗</span></a></aside>

<section id="research" class="research-section research-area" aria-labelledby="oversight-title">
  <header class="research-area__intro">
    <div>
      <p class="research-kicker">Research Direction</p>
      <h2 id="oversight-title">Scalable Oversight</h2>
    </div>
    <div class="research-area__summary">
      <p>Since 2023, my research has focused on scalable oversight of foundation-model-based agents, extending from the digital world to the physical world. Reinforcement learning offers a key mechanism for agents to develop their capabilities through a closed loop of interaction, feedback, and policy improvement.</p>
      <p>My approach centers on scalable oversight: providing reliable feedback at scale for reinforcement learning while keeping people involved in guiding agents’ progress and working alongside them. I view self-improvement and recursive self-improvement (RSI) as natural outcomes of making this learning loop reliable and scalable.</p>
      <p>Specifically, I study the following two questions:</p>
    </div>
  </header>

  <article class="research-topic" aria-labelledby="intelligence-title">
    <div class="research-topic__question">
      <h3 id="intelligence-title">Cognitive and Physical Intelligence</h3>
      <p>How can machines model, learn, and continually evolve cognitive and physical capabilities in the human world, both digital and physical?</p>
    </div>
    <dl class="research-work-list">
      <div class="research-work">
        <dt>Modeling</dt>
        <dd>
          <p>Studying the representations and computational structures that support perception, reasoning, and interaction.</p>
          <nav class="research-work-links" aria-label="Representative work on modeling">
            <a href="https://arxiv.org/abs/2503.24388">RIG</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_Exploring_Visual_Pretraining_for_Learning_Language_Intelligence_CVPR_2026_paper.html">Visual Pre-training</a><span class="research-link-separator" aria-hidden="true">·</span>
            <span class="research-work-project">
              <a href="https://github.com/InternLM/MindSearch">MindSearch</a>
              {% include project-metric.html key="mindsearch" %}
            </span>
          </nav>
        </dd>
      </div>
      <div class="research-work">
        <dt>Learning</dt>
        <dd>
          <p>Developing training data, learning objectives, and feedback mechanisms for reliable model and agent capabilities.</p>
          <nav class="research-work-links" aria-label="Representative work on learning">
            <a href="https://arxiv.org/abs/2403.12881">Agent-FLAN</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2503.02846">Mask-DPO</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2502.06781">OREAL</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2607.16850">GEPO</a>
          </nav>
        </dd>
      </div>
      <div class="research-work">
        <dt>Evolving</dt>
        <dd>
          <p>Improving model capabilities through experience generated by agent exploration.</p>
          <nav class="research-work-links" aria-label="Representative work on evolving">
            <a href="https://arxiv.org/abs/2512.10739">Intern-S1-MO</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2611.26132">Sage-Evolve</a>
          </nav>
        </dd>
      </div>
    </dl>
  </article>

  <article class="research-topic" aria-labelledby="collaboration-title">
    <div class="research-topic__question">
      <h3 id="collaboration-title">Human-Machine Collaboration</h3>
      <p>How can evolving machine cognition assist complex human activities while keeping humans valuable in an increasingly automated world?</p>
    </div>
    <div class="research-case">
      <h4>Resolving Ghys’s conjecture with CoForest</h4>
      <p>The conjecture was resolved in complex dimension three through human–AI collaboration, with mathematicians guiding and assessing extended model exploration to develop the proof.</p>
      <div class="research-case-resources">
        <a class="research-resource-button" href="https://zenodo.org/records/24488914">CoForest <span aria-hidden="true">↗</span></a>
        <a href="https://www.shlab.org.cn/shlab-s2-ghys">Research report</a>
        <a class="project-metric" href="http://finance.people.com.cn/n1/2026/1017/c1004-40816542.html" title="Media coverage of the three-dimensional Ghys conjecture"><span>Ghys · People’s Daily Online</span><span aria-hidden="true">↗</span></a>
      </div>
    </div>
  </article>

  <div id="projects" class="research-applications" aria-labelledby="applications-title">
    <h3 id="applications-title">Application to Foundation Models</h3>
    <div>
      <p>Methods from this research have been applied to the post-training of the InternLM and Intern-S foundation model series.</p>
      <div class="research-applications__models">
        <article class="research-model">
          <h4><a href="https://github.com/InternLM/InternLM">InternLM <span aria-hidden="true">↗</span></a></h4>
          {% include project-metric.html key="internlm" kind="downloads" %}
        </article>
        <article class="research-model">
          <h4><a href="https://github.com/InternLM/Intern-S1">Intern-S <span aria-hidden="true">↗</span></a></h4>
          {% include project-metric.html key="intern_s" kind="downloads" %}
        </article>
      </div>
    </div>
  </div>
</section>

<section id="perception" class="research-section research-area" aria-labelledby="perception-title">
  <header class="research-area__intro">
    <div>
      <p class="research-kicker">Earlier research</p>
      <h2 id="perception-title">General-purpose Visual Perception</h2>
    </div>
    <p>My earlier research focused on general-purpose visual perception, spanning algorithms that generalize across modalities, tasks, and vocabularies, and open-source systems that support their development and use.</p>
  </header>

  <article class="research-topic" aria-labelledby="algorithms-title">
    <div class="research-topic__question"><h3 id="algorithms-title">Algorithms</h3></div>
    <dl class="research-work-list research-work-list--perception">
      <div class="research-work">
        <dt>Multi-modal perception</dt>
        <dd>
          <p>Integrating complementary information across sensor modalities for robust perception.</p>
          <nav class="research-work-links" aria-label="Representative work on multi-modal perception">
            <a href="https://arxiv.org/abs/1909.03850">mmMOT</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2012.12741">MoCa</a>
          </nav>
        </dd>
      </div>
      <div class="research-work">
        <dt>Unified perception across tasks</dt>
        <dd>
          <p>Developing shared architectures for semantic, instance, panoptic, and video segmentation.</p>
          <nav class="research-work-links" aria-label="Representative work on unified perception">
            <a href="https://arxiv.org/abs/2106.14855">K-Net</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2204.04656">Video K-Net</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2303.12782">Tube-Link</a>
          </nav>
        </dd>
      </div>
      <div class="research-work">
        <dt>Open-vocabulary generalization</dt>
        <dd>
          <p>Transferring vision–language knowledge to recognize categories beyond a fixed training vocabulary.</p>
          <nav class="research-work-links" aria-label="Representative work on open-vocabulary generalization">
            <a href="https://arxiv.org/abs/2302.13996">BARON</a><span class="research-link-separator" aria-hidden="true">·</span>
            <a href="https://arxiv.org/abs/2310.01403">CLIPSelf</a>
          </nav>
        </dd>
      </div>
    </dl>
  </article>

  <article class="research-topic" aria-labelledby="systems-title">
    <div class="research-topic__question"><h3 id="systems-title">Systems</h3></div>
    <div class="research-systems">
      <p>Alongside these algorithms, I have developed open-source infrastructure for perception research through <a href="https://openmmlab.com/">OpenMMLab</a>. My work on <a href="https://github.com/open-mmlab/mmdetection">MMDetection</a> and <a href="https://github.com/open-mmlab/mmdetection3d">MMDetection3D</a> supports modular algorithm development, reproducible experimentation, and extensions across 2D and 3D perception tasks.</p>
      <div class="research-system-links">
        <article class="research-model">
          <h4><a href="https://github.com/open-mmlab/mmdetection">MMDetection <span aria-hidden="true">↗</span></a></h4>
          {% include project-metric.html key="mmdetection" %}
        </article>
        <article class="research-model">
          <h4><a href="https://github.com/open-mmlab/mmdetection3d">MMDetection3D <span aria-hidden="true">↗</span></a></h4>
          {% include project-metric.html key="mmdetection3d" %}
        </article>
      </div>
    </div>
  </article>
</section>

<section id="news" class="research-section">
  <p class="research-kicker">Recent News</p>
  <h2>Selected updates</h2>
  <ol class="research-timeline">
    <li>
      <time datetime="2026-10">Oct. 2026</time>
      <p>Joined <strong>XPENG Robotics</strong> as a Sr. Staff Research Scientist and Sr. Manager, leading the Physical Agents team.</p>
    </li>
    <li>
      <time datetime="2026-10">Oct. 2026</time>
      <p><strong>Intern-S2</strong> supported a human–AI collaboration that proved the three-dimensional Ghys conjecture. Coverage in <a href="http://finance.people.com.cn/n1/2026/1017/c1004-40816542.html">People’s Daily Online</a>.</p>
    </li>
    <li>
      <time datetime="2026-07">July 2026</time>
      <p>Appointed <strong>Head of the Large Model Center</strong> at <a href="https://www.shlab.org.cn/">Shanghai AI Laboratory</a>.</p>
    </li>
    <li>
      <time datetime="2026-02">Feb. 2026</time>
      <p>We released <a href="https://www.shlab.org.cn/news/5444227"><strong>Intern-S1-Pro</strong></a>, an open-source trillion-parameter multimodal foundation model for general and scientific reasoning. <a href="https://arxiv.org/abs/2603.25040">Technical report</a>.</p>
    </li>
    <li>
      <time>Dec. 2025</time>
      <p><a href="https://arxiv.org/abs/2512.10739">Intern-S1-MO</a> achieved <strong>gold-medal-level performance</strong>, ranking <strong>3rd among human competitors</strong> and <strong>1st among AI competitors</strong> in the Chinese Olympiad in Mathematics (CMO2025).</p>
    </li>
    <li>
      <time>July 2025</time>
      <p>Intern-S1, state-of-the-art open-source multi-modal foundation model has been released. See <a href="https://huggingface.co/collections/internlm/intern-s1-6882e325e8ac1c58ba108aa5">Intern-S1 Collections</a> and <a href="https://arxiv.org/abs/2508.15763">tech report</a>.</p>
    </li>
  </ol>
  <details class="research-archive"><summary>Earlier updates <span>2025–2019</span></summary>
  <ol class="research-timeline">
    <li>
      <time datetime="2025-07">July 2025</time>
      <p><a href="https://arxiv.org/abs/2410.15700">InternLM2.5-StepProver</a> received a <a href="https://sites.google.com/view/ai4mathworkshopicml2025/awards"><strong>Best Paper Honorable Mention</strong></a> at the ICML 2025 AI4Math Workshop.</p>
    </li>

    <li>
      <time>July 2024</time>
      <p>InternLM2.5-Chat, state-of-the-art open-source LLMs in <a href="https://rank.opencompass.org.cn/home">opencompass</a> and <a href="https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/">huggingface leadboard</a>, have been released. See <a href="https://github.com/InternLM/InternLM?tab=readme-ov-file#model-zoo">InternLM2.5 Model Zoo</a>.</p>
    </li>
    <li>
      <time>Jan. 2024</time>
      <p>InternLM2-Chat, state-of-the-art open-source LLMs in <a href="https://rank.opencompass.org.cn/home">opencompass</a> and <a href="https://tatsu-lab.github.io/alpaca_eval/">AlpacaEval2</a>, have been released. See <a href="https://github.com/InternLM/InternLM?tab=readme-ov-file#model-zoo">InternLM2 Model Zoo</a>.</p>
    </li>
    <li>
      <time>Jan. 2024</time>
      <p>2 papers (<a href="https://github.com/wusize/CLIPSelf">CLIPSelf</a> and <a href="https://github.com/OpenRobotLab/UniHSI">UniHSI</a>) are accepted as <strong>spotlights</strong> by ICLR2024.</p>
    </li>
    <li>
      <time>Sept. 2022</time>
      <p>We release <a href="https://openmmlab.com/">OpenMMLab 2.0</a> with a new core, <a href="https://github.com/open-mmlab/mmengine">MMEngine</a>.</p>
    </li>
    <li>
      <time>May 2022</time>
      <p><a href="https://arxiv.org/abs/2204.04656">Video K-Net</a> is accepted by CVPR 2022 (<strong>oral</strong>).</p>
    </li>
    <li>
      <time>Oct. 2021</time>
      <p><a href="https://www.mmlab-ntu.com/project/knet/index.html">K-Net</a> is accepted by NeurIPS 2021. Code has been released at <a href="https://github.com/ZwwWayne/K-Net">here</a>.</p>
    </li>
    <li>
      <time>Dec. 2020</time>
      <p>MMDet3D team obtains <strong>Best PKL Award</strong> and best vision-only results in the 3rd nuScenes detection challenge of 5th AI Driving Olympics, NeurIPS 2020. Paper of our multi-modality method is released in <a href="https://arxiv.org/abs/2012.12741">arxiv</a>.</p>
    </li>
    <li>
      <time>2020</time>
      <p>Second runner up in <a href="https://www.lvisdataset.org/challenge_2020">LVIS2020 Challenge</a>. Paper can be found <a href="https://arxiv.org/abs/2008.10032">in arxiv</a>.</p>
    </li>
    <li>
      <time>July 2020</time>
      <p>We release <a href="https://github.com/open-mmlab/mmdetection3d">MMDetection3D</a>, OpenMMLab's next-generation platform for general 3D object detection.</p>
    </li>
    <li>
      <time>2019</time>
      <p>Win the <strong>1st prize</strong> in <a href="http://cocodataset.org/workshop/coco-mapillary-iccv-2019.html">COCO 2019 Object Detection Challenge</a> (no external data). (Team: MMDet)</p>
    </li>
  </ol>
  </details>
</section>

<section class="research-section">
  <p class="research-kicker">Academic Service</p>
  <h2>Community roles</h2>
  <ul class="research-service">
    <li><strong>Area Chair:</strong> CVPR2026/2027, ICLR2027.</li>
    <li><strong>Conference Reviewer:</strong> CVPR/ECCV since 2020, ICCV/NeurIPS since 2021, ICLR since 2022, ICML since 2023.</li>
    <li><strong>Committee member and speaker</strong> of OpenMMLab Tutorials in CVPR <a href="https://openmmlab.com/community/cvpr2021-tutorial">2021</a>/<a href="https://openmmlab.com/community/cvpr2022-tutorial">2022</a>/2023, and <a href="https://openmmlab.com/community/aaai2023-lab">AAAI2023</a>.</li>
  </ul>
</section>
