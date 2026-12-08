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

# 👋 About Me
I am a Ph.D. student in Artificial Intelligence at Beihang University (BUAA), advised by Prof. [Bo Li](https://iai.buaa.edu.cn/info/1013/1089.htm) and Prof. [Xingxing Wei](https://sites.google.com/site/xingxingwei1988/). My research interests include **multimodal learning**, **perception**, **understanding**, and **reasoning**.

My work focuses on multimodal perception and understanding for real-world vision systems, especially RGB-infrared learning, cross-spectral fusion, and robust visual grounding under challenging environments. I am open to academic collaborations, research discussions, internships, and full-time opportunities in related areas.
<i style="color: red; display: inline;"><b>Please feel free to contact me by email for potential collaboration, internship, or professional opportunities.</b></i>

# 🔥 News

- *2026.12:* 📝 I accepted an invitation to serve as a reviewer for IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI).
- *2026.12:* 🎉 One paper was accepted to AAAI 2027 (<b>CCF A, <a href="https://arxiv.org/abs/2611.19493">RelMLLM-4B/8B</a></b>).
- *2026.11:* 🎉 <a href="https://ieeexplore.ieee.org/document/11278552">RSDet</a> is recognized as an <b><span style="color: red;">ESI Highly Cited Paper</span></b> and an <b><span style="color: red;">ESI Hot Paper</span></b>.
- *2026.11:* 📝 Journal reviewing service to date includes IEEE Transactions on Multimedia (TMM) and Pattern Recognition (PR).
- *2026.06:* 🎉 One paper was accepted to ECCV 2026 (<b>CCF B</b>, <a href="https://arxiv.org/abs/2512.24561">RGBT-GroundBench</a>).
- *2026.05:* 🚀 <a href="https://ieeexplore.ieee.org/document/11278552">RSDet</a> becomes <b><font color="red">Popular Article</font></b> of T-ITS (<b>CCF B, SCI Q1 Top</b>).
- *2026.02:* 🎉 One paper was accepted to CVPR 2026 (<b>CCF A</b>, <a href="https://arxiv.org/abs/2508.06878">NS-FPN</a>).
- *2026.01:* 🌐 My personal website went live.
- *2025.12:* 🎉 One paper was accepted to IEEE T-ITS (<b>CCF B, SCI Q1 Top</b>, <a href="https://ieeexplore.ieee.org/document/11278552">RSDet</a>).
- *2025.07:* 🎉 One paper was accepted to Journal of Computer-Aided Design and Computer Graphics (<b>CCF A</b>).
- *2025.07:* 🎉 One paper was accepted to ACM MM 2025 (<b>CCF A</b>, <a href="https://dl.acm.org/doi/10.1145/3746027.3754806">UniRGB-IR</a>).
- *2025.06:* 🎉 One paper was accepted to ICCV 2025 (<b>CCF A</b>, <a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Zhao_Rethinking_Multi-modal_Object_Detection_from_the_Perspective_of_Mono-Modality_Feature_ICCV_2025_paper.pdf">M2D-LIF</a>).

# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='https://arxiv.org/html/2611.19493v1/figure4.png' alt="RelMLLM" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond Paired Inputs: Learning to Leverage RGB-T Cross-Modal Relations in Multimodal Large Language Models](https://arxiv.org/abs/2611.19493)

**<u>Tianyi Zhao</u>**, Qihao Xu, Jiawen Xi, Duanni Meng, Bo Zhao, Maoxun Yuan, Xingxing Wei, Bo Li.

_AAAI Conference on Artificial Intelligence (**AAAI**), 2027_

📃[**Paper**](https://arxiv.org/abs/2611.19493)     💾[**Code**](https://github.com/Zhao-Tian-yi/RelMLLM) ![img](https://img.shields.io/github/stars/Zhao-Tian-yi/RelMLLM?style=social) 🤗 **Models:** [**4B**](https://huggingface.co/tyy1850819840/RelMLLM-4B) / [**8B**](https://huggingface.co/tyy1850819840/RelMLLM-8B) <strong><span class='show_paper_citations' data-title='Beyond Paired Inputs: Learning to Leverage RGB-T Cross-Modal Relations in Multimodal Large Language Models'></span></strong>
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/RGBT-VGNet.png' alt="RGBT-GroundBench" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[RGBT-GroundBench: Visual Grounding Beyond RGB in Complex Real-World Scenarios](https://arxiv.org/abs/2512.24561)

**<u>Tianyi Zhao</u>**, Jiawen Xi, Linhui Xiao, Junnan Li, Xue Yang, Maoxun Yuan, Xingxing Wei.

_European Conference on Computer Vision (**ECCV**), 2026_

📃[**Paper**](https://arxiv.org/abs/2512.24561)     💾[**Code**](https://github.com/crazyxiaoxi/RGBTVG) ![img](https://img.shields.io/github/stars/crazyxiaoxi/RGBTVG?style=social) <strong><span class='show_paper_citations' data-title='RGBT-GroundBench: Visual Grounding Beyond RGB in Complex Real-World Scenarios'></span></strong>
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/NS-FPN5.png' alt="NS-FPN" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Seeing Through the Noise: Improving Infrared Small Target Detection and Segmentation from Noise Suppression Perspective](https://arxiv.org/abs/2508.06878)

Maoxun Yuan, Duanni Meng, Ziteng Xi, **<u>Tianyi Zhao</u>**, Shiji Zhao, Yimian Dai, Xingxing Wei.

_IEEE/CVF Conference on Computer Vision and Pattern Recognition (**CVPR**), 2026_

📃[**Paper**](https://arxiv.org/abs/2508.06878)     💾[**Code**](https://github.com/mengduann/NS-FPN) ![img](https://img.shields.io/github/stars/mengduann/NS-FPN?style=social) <strong><span class='show_paper_citations' data-title='Seeing Through the Noise: Improving Infrared Small Target Detection and Segmentation from Noise Suppression Perspective'></span></strong>
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/M2D-LIF.png' alt="M2D-LIF" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Rethinking Multi-modal Object Detection from the Perspective of Mono-Modality Feature Learning](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhao_Rethinking_Multi-modal_Object_Detection_from_the_Perspective_of_Mono-Modality_Feature_ICCV_2025_paper.pdf)

**<u>Tianyi Zhao</u>**, Boyang Liu, Yanglei Gao, Yiming Sun, Maoxun Yuan, Xingxing Wei.

_IEEE/CVF International Conference on Computer Vision (**ICCV**), 2025_

📃[**Paper**](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhao_Rethinking_Multi-modal_Object_Detection_from_the_Perspective_of_Mono-Modality_Feature_ICCV_2025_paper.pdf)     💾[**Code**](https://github.com/Zhao-Tian-yi/M2D-LIF) ![img](https://img.shields.io/github/stars/Zhao-Tian-yi/M2D-LIF?style=social) <strong><span class='show_paper_citations' data='mJlOsyYAAAAJ:9yKSN-GCB0IC' data-title='Rethinking Multi-modal Object Detection from the Perspective of Mono-Modality Feature Learning'></span></strong>
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TITS 2025</div><img src='images/RSDet.png' alt="RSDet" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[Removal then Selection: A Coarse-to-Fine Fusion Perspective for RGB-Infrared Object Detection](https://ieeexplore.ieee.org/document/11278552)

**<u>Tianyi Zhao</u>**, Maoxun Yuan, Feng Jiang, Nan Wang, Xingxing Wei.

_IEEE Transactions on Intelligent Transportation Systems (**T-ITS**), 2025_

<a href="https://webofscience.clarivate.cn/wos/woscc/full-record/WOS:001632075500001"><strong><span style="color: #c62828;">🏆 ESI Highly Cited Paper · 🔥 ESI Hot Paper</span></strong></a>

📃[**Paper**](https://ieeexplore.ieee.org/document/11278552)     💾[**Code**](https://github.com/Zhao-Tian-yi/RSDet) ![img](https://img.shields.io/github/stars/Zhao-Tian-yi/RSDet?style=social) <strong><span class='show_paper_citations' data='mJlOsyYAAAAJ:YsMSGLbcyi4C' data-title='Removal then Selection: A Coarse-to-Fine Fusion Perspective for RGB-Infrared Object Detection'></span></strong>
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2025</div><img src='images/UniRGB-IR.jpg' alt="UniRGB-IR" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[UniRGB-IR: A Unified Framework for Visible-Infrared Semantic Tasks via Adapter Tuning](https://dl.acm.org/doi/10.1145/3746027.3754806)

Maoxun Yuan, Bo Cui, **<u>Tianyi Zhao</u>**, Jiayi Wang, Shan Fu, Xue Yang, Xingxing Wei.

_ACM International Conference on Multimedia (**ACM MM**), 2025_

📃[**Paper**](https://dl.acm.org/doi/10.1145/3746027.3754806)     💾[**Code**](https://github.com/PoTsui99/UniRGB-IR) ![img](https://img.shields.io/github/stars/PoTsui99/UniRGB-IR?style=social) <strong><span class='show_paper_citations' data='mJlOsyYAAAAJ:2osOgNQ5qMEC' data-title='UniRGB-IR: A Unified Framework for Visible-Infrared Semantic Tasks via Adapter Tuning'></span></strong>
</div>
</div>

<span class='anchor' id='academic-service'></span>

# 🤝 Academic Service

**Reviewer**

- **Journals:** IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI); IEEE Transactions on Multimedia (TMM); Pattern Recognition (PR).
- **Conferences and review venues:** ICLR, AAAI, IJCAI, CVPR, ECCV, ACL Rolling Review (ARR), ICME, and ICASSP.

# 🎖 Honors and Awards
- 2026 Beihang Youth May Fourth Medal, Nomination Award.
- 2025 National Scholarship.
- 2023 Beijing Outstanding Graduate.
- 2023 Beijing Merit Student.



# 📖 Education
- *2023.09 - Present*, Ph.D. student in Artificial Intelligence, Institute of Artificial Intelligence, Beihang University.
- *2019.09 - 2023.06*, B.Eng. in Artificial Intelligence, Institute of Artificial Intelligence, Beihang University.
