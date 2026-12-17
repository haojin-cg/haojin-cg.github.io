---
permalink: /
title: ""
excerpt: ""
author_profile: false
layout_style: academic
redirect_from:
  - /about/
  - /about.html
---

<section id="about-me" class="profile-card">
  <div class="profile-card__main">
    <div class="profile-card__copy">
      <h1>Hao JIN</h1>
      <p class="profile-card__role">Assistant Professor</p>
      <p class="profile-card__affiliation">School of Knowledge Science, Japan Advanced Institute of Science and Technology (JAIST)</p>

      <p>Hi! I am an Assistant Professor in the School of Knowledge Science at the <a href="https://www.jaist.ac.jp/english/"><strong>Japan Advanced Institute of Science and Technology (JAIST)</strong></a>. I received my Ph.D. in Information Science from JAIST, where I was advised by <a href="https://www.jaist.ac.jp/~xie/">Prof. Haoran Xie</a> in the <a href="https://www.jaist.ac.jp/~xie/lab.html">Human-Centered AI Lab</a>. Before that, I earned my M.S. in Computer Science under the supervision of <a href="https://cie.nwsuaf.edu.cn/szdw/fjs/2010110086/index.htm">Prof. Shaojun Hu</a> and my B.S. in Mechanical Engineering from <a href="https://en.nwsuaf.edu.cn/">Northwest A&amp;F University</a>.</p>

      <p>My research focuses on <strong>Computer Graphics and Embodied Intelligence</strong>. I am particularly interested in developing generative and interactive systems that combine visual understanding, physical reasoning, and user control to create expressive, realistic, and physically grounded experiences. My long-term goal is to build intelligent systems that can perceive, generate, and interact with dynamic visual worlds, bridging virtual content creation and real-world embodied applications.</p>

      <p>I am always open to research collaborations and discussions. Please feel free to contact me by email.</p>
    </div>

    <div class="profile-card__photo">
      <img src="{{ '/images/me.png' | relative_url }}" alt="Portrait of Hao Jin">
    </div>
  </div>

  <div class="profile-card__contacts" aria-label="Contact information">
    <span class="profile-contact"><i class="fas fa-envelope" aria-hidden="true"></i>{{ site.author.email | replace: '[AT]', '[AT]<wbr>' }}</span>
    <span class="profile-contact"><i class="fas fa-map-marker-alt" aria-hidden="true"></i>Nomi, Japan</span>
    <a class="profile-contact" href="https://www.jaist.ac.jp/english/"><i class="fas fa-university" aria-hidden="true"></i>JAIST</a>
  </div>
</section>

<section id="news" class="home-section news-section">
  <header class="home-section__header">
    <h2><i class="fas fa-rss" aria-hidden="true"></i>News</h2>
  </header>

  <div class="news-years">
    <div class="news-year">
      <div class="news-year__label">2026</div>
      <div class="news-year__entries">
        <div class="news-entry"><p>Our paper <a href="https://openreview.net/pdf?id=m98RSaPl9d">ScaffoldTree</a> was accepted at <strong>ICLR 2027</strong>.</p><time datetime="2026-12">Dec</time></div>
        <div class="news-entry"><p>Our paper was accepted by <strong>Computational Visual Media (CVMJ)</strong>.</p><time datetime="2026-11">Nov</time></div>
        <div class="news-entry"><p>Appointed as an Assistant Professor at JAIST.</p><time datetime="2026-10">Oct</time></div>
        <div class="news-entry"><p>Received my Ph.D. degree and was honored as an Outstanding Graduate.</p><time datetime="2026-09">Sept</time></div>
        <div class="news-entry"><p>Our paper was accepted by <strong>Computers &amp; Graphics</strong>.</p><time datetime="2026-04">Apr</time></div>
        <div class="news-entry"><p>Our paper was accepted by <strong>Frontiers of Architectural Research</strong>.</p><time datetime="2026-03">Mar</time></div>
        <div class="news-entry"><p>Our paper was accepted by the <strong>IEEE International Conference on Robotics and Automation (ICRA) 2026</strong>.</p><time datetime="2026-01">Jan</time></div>
      </div>
    </div>

    <div class="news-year">
      <div class="news-year__label">2025</div>
      <div class="news-year__entries">
        <div class="news-entry"><p>Our paper was accepted by <strong>CAADRIA 2025</strong>.</p><time datetime="2025-09">Sept</time></div>
      </div>
    </div>

    <div class="news-year">
      <div class="news-year__label">2024</div>
      <div class="news-year__entries">
        <div class="news-entry"><p>Our RA-L work was presented orally at <strong>ICRA 2024</strong>.</p><time datetime="2024-06">June</time></div>
      </div>
    </div>
  </div>
</section>

<section id="publications" class="home-section publications-section">
  <header class="home-section__header publications-section__header">
    <div>
      <h2><i class="fas fa-star" aria-hidden="true"></i>Selected Publications</h2>
      <p>† Equal contribution &nbsp;&middot;&nbsp; * Corresponding author</p>
    </div>
  </header>

  <div class="paper-box">
    <div class="paper-box-image">
      <div class="paper-rank paper-rank--ccf">CCF-A</div>
      <img src="{{ '/images/scaffoldtree.png' | relative_url }}" alt="ScaffoldTree 3D tree generation results" style="object-fit: contain;">
    </div>
    <div class="paper-box-text">
      <a href="https://openreview.net/pdf?id=m98RSaPl9d" class="title">ScaffoldTree: Scaffold-to-Subtree Diffusion for 3D Tree Generation</a>
      <div class="authors"><strong>Hao Jin</strong>, Tianyu Zhang, Xusheng Du, Shaojun Hu, Haoran Xie*</div>
      <div class="venue"><em><strong>International Conference on Learning Representations (ICLR)</strong>, 2027</em></div>
      <div class="links"><a href="https://openreview.net/pdf?id=m98RSaPl9d">[Paper]</a></div>
    </div>
  </div>

  <div class="paper-box">
    <div class="paper-box-image">
      <div class="paper-rank paper-rank--ccf">CCF-B</div>
      <img src="{{ '/images/sketchfluid.jpg' | relative_url }}" alt="Controllable Fluid Motion Synthesis preview">
    </div>
    <div class="paper-box-text">
      <a href="https://arxiv.org/abs/2612.24213" class="title">Controllable Fluid Motion Synthesis with Video Diffusion Model</a>
      <div class="authors"><strong>Hao Jin</strong>, Hengyuan Chang, Zhengyang Wang, Shaojun Hu, Haoran Xie*</div>
      <div class="venue"><em><strong>Computational Visual Media (CVMJ)</strong>, accepted in November 2026</em></div>
      <div class="links"><a href="https://arxiv.org/abs/2612.24213">[arXiv]</a></div>
    </div>
  </div>

  <div class="paper-box">
    <div class="paper-box-image">
      <div class="paper-rank paper-rank--ccf">CCF-C</div>
      <img src="{{ '/images/sketch2cinemagraph.jpg' | relative_url }}" alt="Sketch-guided Stylized Landscape Cinemagraph Synthesis preview">
    </div>
    <div class="paper-box-text">
      <a href="https://www.sciencedirect.com/science/article/pii/S009784932600018X" class="title">Sketch-guided Stylized Landscape Cinemagraph Synthesis</a>
      <div class="authors"><strong>Hao Jin</strong>, Hengyuan Chang, Xiaoxuan Xie, Zhengyang Wang, Xusheng Du, Shaojun Hu, Haoran Xie*</div>
      <div class="venue"><em><strong>Computers &amp; Graphics</strong>, 2026</em></div>
      <div class="links"><a href="https://www.sciencedirect.com/science/article/pii/S009784932600018X">[Paper]</a></div>
    </div>
  </div>

  <div class="paper-box">
    <div class="paper-box-image">
      <div class="paper-rank paper-rank--jcr">JCR Q1</div>
      <img src="{{ '/images/far26.png' | relative_url }}" alt="Controllable Generation of Building Representations preview">
    </div>
    <div class="paper-box-text">
      <a href="https://www.sciencedirect.com/science/article/pii/S2095263526000452" class="title">Controllable Generation of Building Representations: Aligning Campus Building Design Intent with Multi-stage Retrieval-augmented Diffusion Models</a>
      <div class="authors">Zhengyang Wang†, Yuxiao Ren†, <strong>Hao Jin</strong>, Jieli Feng, Xusheng Du, Ye Zhang*, Haoran Xie*</div>
      <div class="venue"><em><strong>Frontiers of Architectural Research</strong>, 2026</em></div>
      <div class="links"><a href="https://www.sciencedirect.com/science/article/pii/S2095263526000452">[Paper]</a></div>
    </div>
  </div>

  <div class="paper-box">
    <div class="paper-box-image">
      <div class="paper-rank paper-rank--ccf">CCF-B</div>
      <img src="{{ '/images/srt26.png' | relative_url }}" alt="Simulation-Ready Tree preview">
    </div>
    <div class="paper-box-text">
      <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=11697473" class="title">Simulation-Ready Tree: High-Quality Dynamic Tree Reconstruction from a Single RGB-D Sensor</a>
      <div class="authors"><strong>Hao Jin†</strong>, Mingxin Jiao†, Haoran Xie, Shaojun Hu*</div>
      <div class="venue"><em><strong>IEEE International Conference on Robotics and Automation (ICRA)</strong>, 2026</em></div>
      <p class="desc">Accepted in January 2026.</p>
      <div class="links"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&amp;arnumber=11697473">[Paper]</a><a href="https://github.com/treeAnimate/Simulation-Ready-Tree/tree/main/">[Code]</a></div>
    </div>
  </div>

  <div class="paper-box">
    <div class="paper-box-image">
      <img src="{{ '/images/asc25.png' | relative_url }}" alt="Architectural Sketch to Conceptual Representation preview">
    </div>
    <div class="paper-box-text">
      <a href="https://arxiv.org/abs/2503.03090" class="title">From Architectural Sketch to Conceptual Representation: Using Structure-aware Diffusion Model to Generate Renderings of School Buildings</a>
      <div class="authors">Zhengyang Wang, <strong>Hao Jin</strong>, Xusheng Du, Yuxiao Ren, Ye Zhang, Haoran Xie*</div>
      <div class="venue"><em><strong>CAADRIA 2025</strong></em></div>
      <div class="links"><a href="https://arxiv.org/abs/2503.03090">[Paper]</a></div>
    </div>
  </div>

  <div class="paper-box">
    <div class="paper-box-image">
      <div class="paper-rank paper-rank--jcr">JCR Q1</div>
      <img src="{{ '/images/oriental23.png' | relative_url }}" alt="Oriental Ink Painting Framework for Robotic Drawing preview">
    </div>
    <div class="paper-box-text">
      <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10238803" class="title">A Semi-Automatic Oriental Ink Painting Framework for Robotic Drawing From 3D Models</a>
      <div class="authors"><strong>Hao Jin</strong>, Minghui Lian, Shicheng Qiu, Xuxu Han, Xizhi Zhao, Long Yang, Zhiyi Zhang, Haoran Xie, Kouichi Konno, Shaojun Hu*</div>
      <div class="venue"><em><strong>IEEE Robotics and Automation Letters</strong>, 2023</em></div>
      <p class="desc">Oral presentation at ICRA 2024.</p>
      <div class="links"><a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10238803">[Paper]</a></div>
    </div>
  </div>
</section>
