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

Hao Wu is a dual Ph.D at Xi'an Jiaotong University and The Hong Kong Polytechnic University from 2025.09, under the supervision of [Prof. Haijun Wang](https://gr.xjtu.edu.cn/en/web/haijunwang) and [Prof. Daniel Xiapu Luo](https://www4.comp.polyu.edu.hk/~csxluo/). Before that, he pursued his M.S. degree at Xi'an Jiaotong University (2023-2025) and received his B.S. degree in Automation from Xi'an Jiaotong University in 2023.

His research interest includes blockchain/smart contract security and program analysis, particularly in combining static/dynamic program analysis with large language models to enhance blockchain security. Nowadays, he is also insterested in Agent security!

💬 emmanuel_wh AT stu.xjtu.edu.cn or hao-comp.wu AT connect.polyu.hk

<!-- I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# 🔥 News
- *2026.10*: &nbsp;🚀🚀 Our paper 📝 "Price is Only the Symptom: Understanding and Analyzing Economic-State Manipulation Vulnerabilities in DeFi" is recently released.

- *2026.07*: &nbsp;🎉🎉 Our paper 📚 "RPHunter: Unveiling Rug Pull Schemes in Crypto Token via Code-and-Transaction Fusion Analysis" has been accepted to TSE.

- *2026.06*: &nbsp;🎉🎉 Our paper 📑 "TrapHunter: Exposing Covert Pathways in Trap Token Contracts" has been accepted to ISSTA2026.

- *2026.04*: &nbsp;🎉🎉 Our paper 📑 "Tracing the Shadows: Automatic Tracking and Analysis of Crypto Money Laundering via Transaction Semantic Analysis" has been accepted to ISSTA2026.

- *2025.06*: &nbsp;🎉🎉 I passed the qualification assessment, and will become a dual Ph.D at XJTU & PolyU from 2025.09.

<details markdown="1">
<summary>Show More</summary>

- *2024.11*: &nbsp;🎉🎉 I won the National Scholarship (China).

- *2024.08*: &nbsp;🎉🎉 Our paper 📑 "AdvSCanner: Generating Adversarial Smart Contracts to Exploit Reentrancy Vulnerabilities Using LLM and Static Analysis" has been accepted to ASE2024.

- *2024.08*: &nbsp;🎉🎉 Our paper 📑 "Skyeye: Detecting Imminent Attacks via Analyzing Adversarial Smart Contracts" has been accepted to ASE2024.

</details>


# 🔍 Curated Repositories

Aim to track recent progress in relevant research areas and collect useful resources for the community. Contributions, suggestions, and discussions are very welcome.

- [SE Research Paper Writing Skill](https://github.com/Emmanuelwh/SE-Research-Paper-Writing-Skills): A skill for writing, polishing, and reviewing software engineering research papers.

- [Agent Security Papers](https://emmanuelwh.github.io/agent-security-paper-summaries/): A curated collection of research papers on agent security.


# 📝 Publications 

^ denotes equal contribution, # denotes corrsponding author(s).
<!-- 📚 journel paper
📝 preprint paper -->

### 2026
- [Pre1] 📝 <strong style="color:#06C0B9">Hao Wu</strong>, Haijun Wang#, Xiapu Luo#, Ming Fan, Ting Liu. *Price is Only the Symptom: Understanding and Analyzing Economic-State Manipulation Vulnerabilities in DeFi.* (arxiv 2026). 🔗[[Paper]](https://arxiv.org/abs/2611.00587)

- [J1] 📚 <strong style="color:#06C0B9">Hao Wu</strong>, Haijun Wang#, Shangwang Li, Yin Wu, Ming Fan, Wuxia Jin, Ting Liu. *RPHunter: Unveiling Rug Pull Schemes in Crypto Token via Code-and-Transaction Fusion Analysis.* IEEE Transactions on Software Engineering (TSE2026, ICSE2027 Journal-first Track, CCF-A). 🔗[[Paper]](https://arxiv.org/abs/2506.18398)

- [C8] 📄 <strong style="color:#06C0B9">Hao Wu</strong>, Haijun Wang#, Shangwang Li, Yin Wu, Ming Fan, Ting Liu, Xiapu Luo. *Tracing the Shadows: Automatic Tracking and Analysis of Crypto Money Laundering via Transaction Semantic Analysis.* In the 35th SIGSOFT International Symposium on Software Testing and Analysis (ISSTA 2026, CCF-A).

- [C9] 📄 Yin Wu, Yixuan Liu, Yi Li, Chenyang Peng, <strong style="color:#06C0B9">Hao Wu</strong>, Ming Fan, Ting Liu, Haijun Wang. *TrapHunter: Exposing Covert Pathways in Trap Token Contracts.*  In the 35th SIGSOFT International Symposium on Software Testing and Analysis (ISSTA 2026, CCF-A).

### 2025

- [C4] 📄 <strong style="color:#06C0B9">Hao Wu</strong>, Haijun Wang#, Shangwang Li, Yin Wu, Ming Fan, Yitao Zhao, Ting Liu. *Detecting State Manipulation Vulnerabilities in Smart Contracts Using LLM and Static Analysis.* In the 16th International Conference on Internetware: New Idea Track (Internetware New Idea 2025).

- [C5] 📄 Chenyang Peng, Haijun Wang#, Yin Wu, <strong style="color:#06C0B9">Hao Wu</strong>, Ming Fan, Yitao Zhao, Ting Liu. *ETrace : Event-Driven Vulnerability Detection in Smart Contracts via LLM-Based Trace Analysis.* In the 16th International Conference on Internetware: New Idea Track (Internetware New Idea 2025).

- [C6] 📄 Shuhao Chang, Xin Li, Jigang Xie, <strong style="color:#06C0B9">Hao Wu#</strong>, Haijun Wang. *LiCoVer: LLM-Powered Automated OSS License Compliance Verification.* In the 29th International Conference on Engineering of Complex Computer Systems (ICECCS 2025).

- [C7] 📄 Shangwang Li, Haijun Wang#, <strong style="color:#06C0B9">Hao Wu</strong>, Yin Wu, Ming Fan, Yitao Zhao, Ting Liu. *TEGuard: Verifying Event Completeness and Consistency in Token Contracts via Static Analysis and LLMs.* In the 5th International Conference on Computer Science and Blockchain (CCSB 2025).


### 2024

- [C1] 📄 Haijun Wang, Yurui Hu, <strong style="color:#06C0B9">Hao Wu</strong>, Dijun Liu, Chenyang Peng, Yin Wu, Ming Fan, Ting Liu#. *Skyeye: Detecting Imminent Attacks via Analyzing Adversarial Smart Contracts.* In the 39th IEEE/ACM International Conference on Automated Software Engineering (ASE2024, CCF-A). 🔗[[Paper]](https://dl.acm.org/doi/10.1145/3691620.3695526)

- [C2] 📄 Yin Wu, Xiaofei Xie, Chenyang Peng, Dijun Liu, <strong style="color:#06C0B9">Hao Wu</strong>, Ming Fan, Ting Liu, Haijun Wang#. *AdvSCanner: Generating Adversarial Smart Contracts to Exploit Reentrancy Vulnerabilities Using LLM and Static Analysis.* In the 39th IEEE/ACM International Conference on Automated Software Engineering (ASE2024, CCF-A). 🔗[[Paper]](https://dl.acm.org/doi/10.1145/3691620.3695482)

- [C3] 📄 Yin Wu, Haijun Wang#, Yuanhui Zhang, Xitao Li, <strong style="color:#06C0B9">Hao Wu</strong>, Ming Fan, Ting Liu. *Business Compliance Detection of Smart Contracts in Electricity and Carbon Trading Scenarios.* In the 35th IEEE International Symposium on Software Reliability Engineering Workshops (ISSRE Workshop 2024). 🔗[[Paper]](https://ieeexplore.ieee.org/document/10771465)




<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div> -->

<!-- - [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->


# 📖 Educations
- *2025.09 - 2029.06*, Ph.D, The Hong Kong Polytechnic University, Supervisor: Prof. Daniel Xiapu Luo (Expected).
- *2025.09 - 2029.06*, Ph.D, Xi'an Jiaotong University, Supervisor: Prof. Haijun Wang (Expected).
- *2023.09 - 2025.06*, M.S., Xi'an Jiaotong University, Supervisor: Prof. Haijun Wang.
- *2019.09 - 2023.06*, B.s., Xi'an Jiaotong University. 

# 💻 Teaching and Academic Services

## Teaching
- *2025.09-2025.12*, COMP5511 Artificial Intelligence Concepts, Teaching Assistant, The Hong Kong Polytechnic University.
- *2026.01-2026.04*, COMP3344 Computer Systems Security, Teaching Assistant, The Hong Kong Polytechnic University.
- *2026.09-2026.11*, COMP1010 Computational Thinking and Problem Solving, Teaching Assistant, The Hong Kong Polytechnic University.

## Academic Services
- Reviewer of IEEE Transactions on Software Engineering (TSE)
- Sub-reviewer of ICSE, FSE, ISSTA, ASE

# 🎖 Honors and Awards

- *2026*: Excellent Graduate Student of Xi'an Jiaotong University
- *2024*: National Scholarship, Ministry of Education, China.
- *2024*: Xiaomi Scholarship.
- *2024*: Excellent Graduate Student of Xi'an Jiaotong University.
- *2023*: Outstanding Graduate of Shaanxi Province.
- *2023*: Outstanding Graduate of Xi'an Jiaotong Univerisity.
- *2023*: National Cybersecurity Attack and Defense Exercise for Educational System.
- *2020,2021,2022*: Merit Student of Xi'an Jiaotong University.
- *2019*: Merit Student of Hefei.
<!-- - *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
<!-- - *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 💬 Talks
- *2026.07*: "Tracing the Shadows: Automatic Tracking and Analysis of Crypto Money Laundering via Transaction Semantic Analysis." PolyU COMP-HIT(SZ) CST Research Student Conference, Shenzhen, China.
- *2025.06*: "PriceSleuth: Detecting DeFi Price Manipulation Attacks in Smart Contracts Using LLM and Static Analysis." The 16th International Conference on Internetware 2025, remote.

<!-- # 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->

# 🐯 Miscellaneous

- I have a deep passion for rhythm music genres like R&B, Soul, and Funk. Some of my favorite artists include Khalil Fong, David Tao, Prince, and Stevie Wonder et al.

- I'm also an avid tennis enthusiast who loves both playing and watching matches. Rafa Nadal is my favorite player. One of my dreams is to watch all four Grand Slam tournaments someday - although my current process on this goal remains at 0/4. 

- SSBoYXZlIGEgc3dlZXQgZ2lybGZyaWVuZA==