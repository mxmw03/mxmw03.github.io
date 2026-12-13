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

Welcome to my homepage! 👋🏻 I am **Mingwei Xu**, an M.S. student in Electrical and Computer Engineering at the **University of Washington (UW)**. I am happy to be working with [Hao Fang](https://scholar.google.com/citations?user=hMD5ojgAAAAJ&hl=en).

Before joining UW, I received my B.S. in Automation from **Zhejiang University of Technology**, where I was advised by [Prof. Fanghong Guo](https://scholar.google.com/citations?user=M-dHZGIAAAAJ&hl=en) and worked on automatic control, robotics, and hardware system design. I have also worked with [Prof. Yina Wei](https://scholar.google.com/citations?user=o6NB0FwAAAAJ&hl=en) at **Zhejiang Lab** on brain-inspired intelligence.

I study how AI agents learn from feedback. My research combines **large language model post-training** and **reinforcement learning** to improve reasoning over many steps. In mathematics, I explore how models can learn from their own correct solutions. For agents that use tools, I study how verifying intermediate results can reveal useful progress even when the final answer is wrong.

My current work in **embodied AI** brings together **multimodal reasoning** and **world models**. In autonomous driving, for example, I study how agents can predict and compare the outcomes of different maneuvers before choosing one. I am also exploring **recursive self-improvement (RSI)**, particularly how agents can refine their own methods for learning from experience. My long-term goal is to build reliable agents that can act in the physical world and contribute to scientific discovery.

<span style="color: red;">I am actively seeking 27 Fall PhD and internship opportunities!</span>


# 🔥 News
- *2026.11* 🎉: *HACI-I: Effects of a Human-AI Co-Intelligence Interaction Approach on Learning Outcomes, Metacognition and Higher-Order Thinking* is accepted by **AERA 2027 Annual Meeting**.
- *2026.09* 🎉: *Do Joint Audio-Video Generation Models Understand Physics?* is accepted by **NeurIPS 2026**.
- *2026.08* 🎉: *Improving Reasoning Ability via Asynchronous On-Policy Self-Distillation under Positive Rollouts* is accepted by **ICONIP 2026**.
- *2026.08* 🎉: *Do Large Language Models Suffer from Cognitive Overload? A Benchmark and Orchestration Framework* is accepted by **ICIC 2026**.
- *2026.05* 🎉: *Improve Reasoning Ability by Reinforcing Only from Positive Rollouts （POPO）* is accepted by **ICML 2026 Workshop DEMO**.
- *2025.12* 🎉: [JCR Q2] *Task-Dependent Cortical Oscillatory Dynamics in Functional Constipation* is accepted by **Sensors**.

# 📖 Educations
- *2025.09 - Present*, University of Washington, M.S. in Electrical and Computer Engineering, College of Electrical and Computer Engineering
- *2021.09 - 2025.06*, Zhejiang University of Technology, B.S. in Automation, College of Information Engineering


# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><img src='images/SuperGlance.png' alt="SuperGlance overview and benchmark results" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**SuperGlance: Driving at a Glance with a Vision-Language Model**](https://arxiv.org/pdf/2611.19138)

Jieyuan Pei, Xin Yan, **Mingwei Xu**, Haiyi Zhang, Siyu Zou, Zhangyi Hu, Zhuoxuan Li, Yuguang Yang, Rongjunchen Zhang, Cheng Chi, Hui Xiong, Yan Wang \| <a href="https://arxiv.org/abs/2611.19138"><i class="ai ai-fw ai-arxiv" aria-hidden="true"></i> arXiv</a> \| <a href="https://github.com/GuobaPei/SuperGlance"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a> \| <a href="https://guobapei.github.io/SuperGlance/"><i class="fas fa-fw fa-external-link-alt" aria-hidden="true"></i> Website</a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/PlugAndPlayVerifier.png' alt="Plug-and-Play Verifier overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Plug-and-Play Verifier for Decoupling Process Reward in Stabilizing Long-Horizon Agentic Reasoning**](https://arxiv.org/pdf/2611.10305)

**Mingwei Xu**, Jieyuan Pei, Binghao Tu, Hao Fang \| <a href="https://arxiv.org/abs/2611.10305"><i class="ai ai-fw ai-arxiv" aria-hidden="true"></i> arXiv</a> \| <a href="https://github.com/momo1443/plug-and-play-verification"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/World4Scorer.webp' alt="World4Scorer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**World4Scorer: Outcome-Grounded World Modeling for Autonomous Driving**](https://arxiv.org/pdf/2609.36438)

Jieyuan Pei, Meiyi Lu, Sining Ang, Yubo Zhao, Zhangyi Hu, **Mingwei Xu**, Haokai Ding, Wei Li, Zihan You, Jianwei Zheng, Li Yu, Yifeng Pan, Ji Tao, Rongjunchen Zhang, Yan Wang \| <a href="https://arxiv.org/abs/2609.36438"><i class="ai ai-fw ai-arxiv" aria-hidden="true"></i> arXiv</a> \| <a href="https://github.com/World4Scorer/World4Scorer"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a> \| <a href="https://world4scorer.github.io/"><i class="fas fa-fw fa-external-link-alt" aria-hidden="true"></i> Website</a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/CogniLoad.png' alt="CogniLoad" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Do Large Language Models Suffer from Cognitive Overload? A Benchmark and Orchestration Framework**](https://doi.org/10.1007/978-981-92-3557-5_2)

*ICIC 2026*


Binghao Tu, Zengyi Yu, Sheng Jin, Yao Zhang, **Mingwei Xu**, Mingzi Zhang, Yilin Jiang, Xiaoqing Zhang, Jidong Weng, Xiaoyang Han \| <a href="https://doi.org/10.1007/978-981-92-3557-5_2"><i class="fas fa-fw fa-external-link-alt" aria-hidden="true"></i> Paper</a> \| <a href="https://cogniload.github.io/"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/POPO.png' alt="POPO" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Improving Reasoning Ability via Asynchronous On-Policy Self-Distillation under Positive Rollouts**](https://arxiv.org/pdf/2605.06650)

*ICONIP 2026*

**Mingwei Xu**, Hao Fang \| <a href="https://arxiv.org/abs/2605.06650"><i class="ai ai-fw ai-arxiv" aria-hidden="true"></i> arXiv</a> \| <a href="https://github.com/momo1443/colm2026-POPO"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/Vedio.png' alt="AV-Phys" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Do Joint Audio-Video Generation Models Understand Physics?**](https://arxiv.org/pdf/2605.07061)

*NeurIPS 2026*


Zijun Cui, Xiulong Liu, Hao Fang, **Mingwei Xu**, Jiageng Liu，Zexin Xu，Weiguo Pian，Shijian Deng，Feiyu Du，Chenming Ge，Yapeng Tian \| <a href="https://arxiv.org/abs/2605.07061"><i class="ai ai-fw ai-arxiv" aria-hidden="true"></i> arXiv</a> \| <a href="https://zijuncui.com/AV-Phys/"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='images/Brain.png' alt="POPO" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Task-Dependent Cortical Oscillatory Dynamics in Functional Constipation**](https://www.mdpi.com/1424-8220/26/1/211)

*Sensors 2026 (JCR Q2; IF 4)*


Jianhua Li, Hui Yang, **Mingwei Xu**, Yiman Wu，Xiaokai Shou，Zhihui Huang，Yan Hao，Fangchao Wu，Weishuyi Ruan，Ying Zhang，Zhengzhe Cui，Yina Wei \| <a href="https://www.mdpi.com/1424-8220/26/1/211"><i class="fas fa-fw fa-external-link-alt" aria-hidden="true"></i> Paper</a> \| <a href="https://github.com/mxmw03/EEG_Functional_constipation"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a>

</div>
</div>

# 💡 Patents
- M. Xu, "Automatic Warehouse Discharging Device for Bottle-Cultivated Edible Fungi," Chinese Utility Model Patent, No. ZL 2023 2 3189247.6.
- M. Xu, "Enoki Mushroom Light-Shield Cover Removal Device," Chinese Utility Model Patent, No. ZL 2023 2 3189248.0.

# 🎖 Honors and Awards
- *2025* Meritorious Winner, Mathematical Contest in Modeling / Interdisciplinary Contest in Modeling (MCM/ICM)
- *2025* Outstanding Graduate, Zhejiang University of Technology
- *2024* National First Prize & 2nd Place, National Undergraduate Intelligent Car Competition
- *2024* National Third Prize, China Robot Competition and RoboCup China Open -- Underwater Track
- *2024* Provincial First Prize, Zhejiang Provincial Undergraduate Intelligent Car Competition
- *2023* National Third Prize, National Undergraduate Electronics Design Contest
- *2023* Provincial Third Prize, Zhejiang Provincial Undergraduate Electronics Design Contest
- *2023* Provincial Second Prize, Zhejiang Provincial Undergraduate Smart Car Competition
- *2022* National Second Prize, National Undergraduate Mathematics Competition 
- *2022* Provincial Second Prize, Zhejiang Provincial Undergraduate Physics Competition
- *2021* National Third Prize, National Undergraduate Mathematics Competition 
- *2023 - 2024* Innovation and Entrepreneurship Scholarship 
- *2023 - 2024* First-Class Outstanding Student Scholarship
- *2022 - 2023* Zhejiang Provincial Government Scholarship
- *2022 - 2023* Innovation and Entrepreneurship Scholarship 
- *2022 - 2023* First-Class Outstanding Student Scholarship
- *2021 - 2022* Zhejiang Provincial Government Scholarship

# 💻 Internships
- *2026.07 - 2026.09*, Zhejiang Lab, Research Intern, GeoGPT Scientific Hypothesis Generation and Deep Research 
- *2025.07 - 2025.09*, Zhejiang Lab, Research Intern, LLM Post-Traninig and Alignment
- *2025.03 - 2025.06*, Hangzhou Hikvision Digital Technology Co., Ltd., Hardware Development Engineer
- *2024.05 - 2024.07*, Hangzhou Closeli Technology Co., Ltd., Automation Software Engineer

# 🚀 Selected Projects
- **Self Distillation RLVR POPO** \| [GitHub](https://github.com/momo1443/self-distillation-rlvr-popo): A self-distillation integrated RLVR framework that learning occurs exclusively on online positive rollouts, designed for Reinforcement Learning with Verifiable Rewards (RLVR) in mathematical reasoning.
- **Paper Scraper Pro** \| [GitHub](https://github.com/momo1443/paperscraper): Built a pluggable, multi-source literature retrieval system that unifies APIs and web sources, orchestrates concurrent searches, merges duplicate records by DOI or title, retrieves full text and PDFs via Chrome CDP and exports curated results to JSON or BibTeX.
- **FinTech Agentic QA** \| [GitHub](https://github.com/mxmw03/fintech-agentic-qa): Designed single-agent and multi-agent financial QA systems with an orchestrator that coordinates market, fundamentals, and sentiment agents. Integrated yfinance, local SQLite databases, Streamlit, and LLM-as-judge evaluation.
- **Reasoning Memory Workspace** \| [GitHub](https://github.com/momo1443/rwm): Built a bilingual, three-condition research platform for studying reasoning recovery across a fixed evidence task, interruption protocol, and recovery support, with an evidence-grounded AI tutor and secure participant-data collection.
- **Databricks Grounded Reasoning Cup**: Built a grounded reasoning agent that combines retrieval, multimodal evidence, Python, and MCP tools for evidence-grounded reasoning; ranked 2nd among four Google-sponsored teams in the University of Washington track.

# 🛠 Skills
- **Programmng Languages**: Python (Pytorch, Tensorflow, Sklearn, NumPy, Scipy), MATLAB, C++, C, Java
- **Tools**: Git, Linux, Altium Designer, FSDP, vLLM, Adobe Illustrator, Latex, Github, Microsoft Office
- **Platforms**: STM32, Raspberry Pi, Infineon TC264, Embedded Systems
- **Languages**: Mandarin (native), English (fluent)
- **Reviewer**: Conference on Language Modeling (COLM 2026); International Conference on Neural Information Processing (ICONIP 2026);International Conference on Artificial Intelligence in Education (AIED 2026).
