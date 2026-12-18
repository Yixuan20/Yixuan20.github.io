---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am an M.S. student in **Electronic Information at Tsinghua University** and am studying **Informatics at the Technical University of Munich** as an exchange student from 2026 to 2027. I hold a B.A. in Product Design with a minor in Computer Art from Beijing Forestry University.

With a background in **Electrical Engineering** and **Product Design**, I focus on embodied generative AI, tangible interaction, and human-centered AI. I work with Prof. April Yi Wang at the [PEACH Lab at ETH Zurich](https://peachlab.inf.ethz.ch/). I have also worked with Prof. Liang He at the [DE4M Lab at UT Dallas](https://www.de4m.xyz/), Prof. Xin Tong at the [ARK Lab at HKUST (GZ)](https://arkxlab.github.io/), and Dr. Yang Jiao at the [Future Laboratory at Tsinghua University](https://thfl.tsinghua.edu.cn/en/).

In October 2026, I joined BMW Group in Germany as an HCI research intern, where I study gaze-based interaction for augmented reality head-up displays (AR HUDs) and analyze user interaction data.

<!-- Intro image temporarily hidden.
<img src="https://i.ibb.co/N6qSyWR9/Frame-1410125407.png" alt="Frame 1410125407" border="0" style="width: 100%; height: auto;" />
-->

# 📰 News

- 12/2026 — One paper was accepted at CHI ’27 (acceptance rate 19%)🎉
- 6/2026 — One co-author paper was accepted at UIST ’26.
- 2/2026 — A first-author poster was accepted at CHI ’26!
- 1/2026 — One paper was accepted at CHI ’26; another was rejected in Round 2 😭.
- 12/2025 — SofiBuddy won the SIGGRAPH Asia ’25 Audience Choice Award!

# 📝 Publications 

<div class="publication-list publication-list--no-last-divider">
    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/hanoch.gif" alt="HanoCH cultural heritage accessibility interaction system" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">ACM CHI ’27 <span class="publication-acceptance">(acceptance rate 19%)</span></div>
            <div class="publication-title">HanoCH: Supporting BLV Users in Active Exploration of Cultural Heritage through Modular Multimodal Interaction</div>
            <p><b>Yixuan Li</b>, Pingting Chen, Ziqi Gong, Kerui Chen, Jiayong Xie, Liang He, Xin Tong</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--multimodal">Multimodal Interaction &amp; AI</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/genrole.gif" alt="GenRole personalized role-play system" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">ACM CHI ’26 <span class="publication-acceptance">(acceptance rate 25.3%)</span></div>
            <div class="publication-title">GenRole: Personalizing Role Play for Educators Supporting Autistic Students’ Social Interaction Learning</div>
            <p><b>Yixuan Li</b>, Keyi Zeng, Jiaqi Zong, Yingying Zhang, Hongzhu Deng, Li Wang, Xin Tong∗</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--collaboration">Human–AI Collaboration</span>
                <span class="publication-keywords">Interactive Systems · AI-Assisted Creative Tools</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <div class="publication-thumb publication-thumb--compact publication-thumb--semantictap">
            <img src="https://s2.loli.net/2024/11/22/SwoF3c1CXb6TPp7.jpg" alt="SemanticTap web interface and example of redesigned smartphone vibration">
        </div>
        <div class="publication-list-content">
            <div class="publication-venue">ACM ICMI '24</div>
            <a class="publication-title" href="https://dl.acm.org/doi/abs/10.1145/3678957.3685739">SemanticTap: A Haptic Toolkit for Vibration Semantic Design of Smartphone</a>
            <p>Rui Zhang∗, <b>Yixuan Li∗</b>, Zihuang Wu, Yong Zhang, Jie Zhao, Yang Jiao†</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--multimodal">Multimodal Interaction &amp; AI</span>
                <span class="publication-keywords">Haptic Experience · Vibration Design Toolkit</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/HapticMetric.png" alt="HapticMetric vibration waveform features">
        <div class="publication-list-content">
            <div class="publication-venue">ACM ChineseCHI '24 · International Chinese Association of Computer Human Interaction</div>
            <div class="publication-title">HapticMetric: A Smartphone Haptic Experience Computing System [J]</div>
            <p><b>Yixuan Li∗</b>, Rui Zhang∗, Yang Jiao</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--multimodal">Multimodal Interaction &amp; AI</span>
                <span class="publication-keywords">Haptic Experience · Vibration Metrics</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb publication-thumb--compact" src="https://i.ibb.co/R4syvHQM/Screenshot-2026-06-06-at-13-13-22.png" alt="Glitter LLM virtual agent">
        <div class="publication-list-content">
            <div class="publication-venue">IJHCI '26 <span class="publication-acceptance">(acceptance rate 16%)</span></div>
            <div class="publication-title">Glitter: Exploring an LLM Virtual Agent for Supporting Practitioners in Behavioral Interventions of Autistic Children</div>
            <p>Xin Tong, Liwen He, Zhaowen Deng, Weibo Li, Ziheng Tang, <b>Yixuan Li</b>, Yutong Ren, Matthew Louis Mauriello, Ming Li</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--collaboration">Human–AI Collaboration</span>
                <span class="publication-keywords">LLM Virtual Agent · Behavioral Interventions</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/vhook.gif" alt="V-Hook vibration-driven locomotion design interface" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">ACM UIST '26 · Paper <span class="publication-acceptance">(acceptance rate 19.9%)</span> &amp; Demo</div>
            <a class="publication-title" href="https://programs.sigchi.org/uist/2026/program/session/278204">V-Hook: Morphology-Mediated Vibration-Driven Locomotion through 3D-Printed Hook Structures</a>
            <p>Shuai Wang, Xichun Wang, Junzhe Ji, Xiaoyang Zhu, Shuyang Ji, Yue Tao, Yue Chen, <b>Yixuan Li</b>, Zonglin Lai, Ye Tao, Guanyun Wang</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--embodied">Embodied &amp; Robotic Interfaces</span>
                <span class="publication-keywords">Co-author · Vibration-Driven Locomotion · Computational Fabrication</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/fabforge.gif?v=2" alt="FabForge AI-assisted fabrication research ideation system" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">In submission</div>
            <div class="publication-title">FabForge: AI-Assisted Fabrication Research Ideation through Cross-Discipline Exploration</div>
            <p><b>Yixuan Li</b>, Zimai Qin, Liang He</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--collaboration">Human–AI Collaboration</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/move2motion.gif" alt="Move2Motion embodied 3D motion design system" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">In submission</div>
            <div class="publication-title">Move2Motion: 3D Motion Design Using Embodied Motion Gesturing and Prompt-Based Movement Description</div>
            <p>Ke Huang∗, <b>Yixuan Li∗</b>, Yimo Xu∗, RAY LC</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--multimodal">Multimodal Interaction &amp; AI</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/tactio.gif" alt="Tactio distributed haptic interface for virtual reality" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">In submission</div>
            <div class="publication-title">Tactio: A Distributed Haptic Interface for On-Demand Contact Feedback in Virtual Reality</div>
            <p><b>Yixuan Li</b>, Aezaz Ali, Yifan Jia, Liang He</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--embodied">Embodied &amp; Robotic Interfaces</span>
            </div>
        </div>
    </div>
</div>

## Peer-Reviewed Extended Abstracts

<div class="publication-list">
    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/redfox.gif" alt="CAREFox embodied learning companion system" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">ACM MM '26 Demo</div>
            <div class="publication-title">CAREFox: An LLM-Assisted Embodied Multimodal Companion for Care-Based EFL Learning with Children</div>
            <p><b>Yixuan Li</b>, Zixuan Gui, Yutian Lu, Shuai Wang, Mingyue Qu, Shiguang Ni</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--embodied">Embodied &amp; Robotic Interfaces</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/plastic.png" alt="From Waste to Worth furniture upcycling system">
        <div class="publication-list-content">
            <div class="publication-venue">ACM CHI '26 Poster</div>
            <div class="publication-title">From Waste to Worth: A Participatory Service System for Furniture Upcycling with Recycled Plastics</div>
            <p><b>Yixuan Li</b>, Peixuan Liu, Jie Zhang, Xin Tong</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--multimodal">Multimodal Interaction &amp; AI</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/sofibudy.gif" alt="SofiBuddy soft on-body interface" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">ACM SIGGRAPH Asia '25 Poster</div>
            <a class="publication-title" href="https://dl.acm.org/doi/10.1145/3757374.3771432">SofiBuddy: Soft mobile Interface for On-Body Interaction</a>
            <p><b>Yixuan Li</b>, Jie Yu, Chenwan Zhong, Zhaowen Deng, Teng Han, Yi Cai, Xin Tong†</p>
            <div class="publication-note">🏅 Audience Choice Award</div>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--embodied">Embodied &amp; Robotic Interfaces</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb" src="/images/project-gifs/emopus.gif" alt="EmoPus AI desk companion octopus" loading="lazy">
        <div class="publication-list-content">
            <div class="publication-venue">ACM UIST '24 SIC</div>
            <a class="publication-title" href="https://dl.acm.org/doi/abs/10.1145/3672539.3686730">EmoPus: Providing Emotional and Tactile Comfort with an AI Desk Companion Octopus</a>
            <p><b>Yixuan Li∗</b>, Zhaowen Deng∗, Yanying Zhu · <a href="https://www.youtube.com/watch?v=6pnTmdU3NJw&t=12s">Video</a></p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--embodied">Embodied &amp; Robotic Interfaces</span>
            </div>
        </div>
    </div>

    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb publication-thumb--compact publication-thumb--contain" src="/images/realm.png" alt="Testing behavioral adaptation in repeated LLM agent interactions">
        <div class="publication-list-content">
            <div class="publication-venue">EMNLP 2026 Workshop REALM</div>
            <a class="publication-title" href="https://openreview.net/forum?id=PDQxtrrHVs">Testing Behavioral Adaptation in Repeated Interactions Between LLM Agents</a>
            <p>Lixin Liu, <b>Yixuan Li</b>, Yutian Lu, Shiguang Ni</p>
            <div class="publication-tags">
                <span class="publication-topic publication-topic--collaboration">Human–AI Collaboration</span>
            </div>
        </div>
    </div>
</div>

# 🗃️ Open Source

<div class="publication-list open-source-list">
    <div class="publication-list-item publication-list-item--featured">
        <img class="publication-thumb publication-thumb--compact" src="https://i.ibb.co/3yy9B9ty/Screenshot-2026-01-01-at-23-26-17-1.png" alt="Easy-Vibe open-source learning project">
        <div class="publication-list-content">
            <div class="publication-venue">GitHub · Open Source</div>
            <a class="publication-title" href="https://github.com/datawhalechina/easy-vibe">Easy-Vibe — Learn Vibe Coding by Building</a>
            <p><i>Core member · 2026</i></p>
            <div class="publication-keywords">Project-based tutorials for building AI-native applications with Datawhale.</div>
        </div>
    </div>
</div>
# 💻 Experience

## ◻️ Research 

- *2026.09 - Present* — [PEACH Lab, ETH Zurich](https://peachlab.inf.ethz.ch/) — Human–robot interaction and physical interfaces for interacting with robots.
- *2026.10 - Present* — BMW Group, **Research Intern** — Gaze interaction for AR-HUDs; data analysis.
- *2025.12 - 2026.09* — [DE4M Lab, The University of Texas at Dallas](https://www.de4m.xyz/), **Visiting Scholar** — Swarm robots for on-demand haptic feedback in virtual reality.
- *2024.07 - 2025.09* — [ARK Lab, HKUST (GZ)](https://arkxlab.github.io/), **Full-time Research Assistant** — Embodied AI and multimodal human–robot interaction, with a focus on soft robotic interfaces.
- *2024.01 - 2024.05* — University of Rochester, Department of Computer Science, **Research Intern** — Social interaction in asynchronous VR.
- *2023.05 - 2023.12* — [Southern University of Science and Technology, School of Design](https://designschool.sustech.edu.cn/), **Visiting Student** — Human peripheral vision in complex environments.
- *2022.11 - 2024.05* — [Future Laboratory, Tsinghua University](https://thfl.tsinghua.edu.cn/en/), **Research Assistant** — Vibrotactile feedback and haptic perception.

## ◻️ Internships

- *2026.04 - 2026.06* — Alibaba International AI Talent Incubation Center — **AI Experience Design Intern**
- *2025.11 - 2026.03* — Takway.ai (Shenzhen Lingdong Future Technology Co., Ltd.) — **Interaction Design Intern**
- *2023.12 - 2024.05* — [BMW (China) Service Co., Ltd., R&D Center](https://www.bmwgroup.com/en/news/general/2019/china-fe.html) — **Electric Vehicle & User Research Intern**
- *2022.10 - 2023.07* — Guangzhou Yuanwukong Technology Co. — **UI Designer**

# 🎨 Design

<div class="design-grid">

  <div class='paper-box'>
<div class='paper-box-image'>
    <div>
        <div class="badge">Commercial Products</div>
         <img src="/images/project-gifs/sweekar.gif" alt="Sweekar AI pocket pet" loading="lazy">
    </div>
</div>
<div class='paper-box-text'>
    <span class="design-title">
       Sweekar — AI Pocket Pet
    </span>
    <p>
          <i><b>Core member 2025</b></i>
         </p>
  <p class="design-summary">An AI companion combining nurturing play, multisensory interaction, and expressive hardware; featured at CES 2026.</p>
     </div></div>

  <div class='paper-box'>
<div class='paper-box-image'>
    <div>
        <div class="badge">Commercial Products</div>
        <img src="/images/project-gifs/redfox.gif" alt="RedFOX language-learning companion" loading="lazy">
    </div>
</div>
<div class='paper-box-text'>
    <span class="design-title">
       RedFOX — Language-Learning Companion
    </span>
<p>
      <i><b>Core member 2025</b></i>
     </p>
 <p class="design-summary">An embodied AI learning companion with expressive motion and child-friendly voice interaction; Global 3rd Place in Baidu's AI + Hardware track.</p>
     </div></div>

  <div class='paper-box'>
<div class='paper-box-image'>
    <div>
        <div class="badge">Commercial Products</div>
         <img src='https://i.ibb.co/pj5dHqjM/Group-2090052059.jpg' alt="sym" width="100%">
    </div>
</div>
<div class='paper-box-text'>
    <a href="https://www.mi.com/xiaomi-14">
      Xiaomi 14/14 Pro Haptic Design
    </a>
    <p>
        <i><b>Yixuan Li</b>, Rui Zhang, Zihuang Wu, Yang Jiao 2023 </i>
         </p>
   <p class="design-summary">Data-driven vibration waveforms developed through user research, signal analysis, and algorithmic optimization for Xiaomi flagship phones.</p>
     </div></div>

  <div class='paper-box'>
<div class='paper-box-image'>
    <div>
        <div class="badge">Art Exhibition</div>
         <img src="https://i.ibb.co/gMNVWXhV/image-1475.jpg" alt="image 1475" width="100%">
    </div>
</div>
<div class='paper-box-text'>
    <span class="design-title">
       Mycelium Spectrum — “See Diversity”
    </span>
    <p>
          <i><b>Yixuan Li</b>, Hongni Ye, Yinghao Gao 2025</i>
         </p>
   <p class="design-summary">A tactile digital-media installation translating children's artworks into a connected, living ecosystem.</p>
     </div></div>

<div class='paper-box'>
    <div class='paper-box-image'>
        <div>
            <div class="badge">Art Exhibition</div>
            <img src="/images/project-gifs/eispace.gif" alt="IKEA × LIVAT Healing Space installation" loading="lazy">
        </div>
    </div>
    <div class='paper-box-text'>
        <a href="https://www.ingkacentres.com/zh-cn/where-we-are/china/livat-beijing">
           IKEA × LIVAT Healing Space
        </a>
        <p>
            <i><b>Yixuan Li</b>, Xiaoli Zhou, Peixuan Liu 2024</i>
          </p>
        <p class="design-summary">A restorative parent–child spatial installation created with IKEA and INGKA Group for Beijing LIVAT.</p>
<p style="color: rgba(97, 97, 97, 0.7); font-size: 14px;">
  <a href="https://www.youtube.com/watch?v=L3EMBTZAKxc" target="_blank" rel="noopener noreferrer">
    ▶ Watch the project video
  </a>
</p>
</div>
</div>

<div class='paper-box'>
    <div class='paper-box-image'>
        <div>
            <div class="badge">Art Exhibition</div>
             <img src='https://i.ibb.co/21PTt2kr/Group-2090052058.jpg' alt="sym" width="100%">
        </div>
    </div>
    <div class='paper-box-text'>
        <a href="https://mp.weixin.qq.com/s/iMmlwcnNrE4ovLfAIlNTmg">
        Plastic Response — Recycled Art Installation
        </a>
        <p>
            <i><b>Yixuan Li</b>, Peixuan Liu 2024</i>
             </p>
        <p class="design-summary">A recycled-plastic installation exhibited at the Infinity × City Children's Art Festival in Beijing.</p>
</div>
</div>

</div>

# 📖 Education

- *2026.09 - 2027.04*, <img src="https://upload.wikimedia.org/wikipedia/commons/c/c8/Logo_of_the_Technical_University_of_Munich.svg" alt="Technical University of Munich" style="zoom:10%;" /> Exchange Student in Informatics at the Technical University of Munich.
- *2025.09 - Now*, <img src="https://s2.loli.net/2024/11/22/nyLrt4gP86W2u9S.png" alt="Tsinghua University" style="zoom:10%;" /> M.S. in Electronic Information at Tsinghua University (**GPA 4.0/4.0, Ranked 1/1428**).
- *2021.09 - 2025.06*, <img src="https://s2.loli.net/2024/11/22/qA7LrlcBRwZQj8z.png" alt="Beijing Forestry University" style="zoom:10%;" /> B.A. in Product Design, Beijing Forestry University (**GPA 3.88/4.0, Ranked 1/33**).
- *2021.09 - 2022.09*, <img src="https://s2.loli.net/2024/11/22/qA7LrlcBRwZQj8z.png" alt="Beijing Forestry University" style="zoom:10%;" /> Minor in Computer Art, School of Information Science and Technology, Beijing Forestry University.

# 🎖 Scholarships

- *2026* DAAD STIBET Scholarship, German Federal Foreign Office
- *2026* Tsinghua University First-Class Scholarship and Outstanding Student, BYD Scholarship (awarded to one student in the degree program)
- *2025* [Baosteel Outstanding Student Scholarship](http://www.bsef.baosteel.com/#/) (awarded annually to ~500 students in China)
- *2025, 2024* China National Scholarship (Top 1%)
- *2025, 2024, 2023* BJFU Outstanding Student First Class Scholarship (Top 2%)
- *2025, 2024, 2023* BJFU Scholarship for Academic Excellence

# 🏆 Awards

<ul class="awards-highlights">
  <li><em>2023</em> <a href="https://www.shobserver.com/sgh/detail?id=1227897">The Ninth “Creativity - Made in China” Automobile Design Competition</a>, National 2nd Prize (3%)</li>
  <li><em>2022</em> <a href="http://news.bjfu.edu.cn/lsxy/404279.html">The 5th China University Student Research English Speech Contest</a>, National Grand Prize (14th in China)</li>
  <li><em>2024</em> The 1st Youth Green Science and Technology Innovation Competition, National Bronze Prize</li>
</ul>

<details class="awards-details">
<summary>Expand all awards <span aria-hidden="true">↓</span></summary>

<h3>◻️ Design Awards</h3>
<ul>
  <li><em>2024</em> NCDA Future Designer Competition, Beijing 3rd Prize</li>
  <li><em>2023</em> The 7th Beijing Cultural Creativity Competition, Finalist Award</li>
  <li><em>2023</em> Beijing Industrial Design Competition for College Students, 2nd, 3rd Prize and Excellence Award</li>
  <li><em>2023</em> DiD Award Dongguan Cup International Industrial Design Competition, Excellence Award</li>
  <li><em>2023</em> The 11th International Art &amp; Design Competition Mutual Arts Award, Excellence Award</li>
  <li><em>2023</em> Venice International Art and Design Award, Student Group Nomination Award</li>
  <li><em>2023</em> USDA Design Competition, Second Prize</li>
  <li><em>2023</em> G CROSS Design Competition, Silver Award</li>
  <li><em>2023</em> HK Contemporary Design Competition, Silver Prize</li>
</ul>

<h3>◻️ Entrepreneurship Awards</h3>
<ul>
  <li><em>2024</em> The First National Student Career Planning Competition, Second Prize of Beijing Region Employment Track</li>
  <li><em>2023</em> “Youth Creating Beijing” “Challenge Cup” Capital University Students Science and Technology Competition, Second Prize</li>
  <li><em>2022</em> The 8th China International Innovation and Entrepreneurship Competition for College Students, Provincial Excellence Award</li>
  <li><em>2022</em> Computer Application Competition of Five Provinces in North China, Second Prize</li>
  <li><em>2022</em> China Hainan Free Trade Port High School Main Track, Excellence Award</li>
</ul>

</details>
